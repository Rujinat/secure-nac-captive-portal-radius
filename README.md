# Captive Portal & Central Authentication Lab (pfSense + FreeRADIUS + PostgreSQL)

โปรเจกต์จำลองระบบเครือข่ายองค์กรสำหรับควบคุมการเข้าถึงอินเทอร์เน็ตด้วย **Captive Portal** เชื่อมต่อกับระบบยืนยันตัวตนส่วนกลาง (**Centralized AAA: Authentication, Authorization, Accounting**) โดยจำลองการทำงานทั้งหมดบน **VMware Workstation** พร้อมประยุกต์ใช้แนวคิดด้าน **Cybersecurity** ตั้งแต่การแบ่งแยกวงเครือข่าย การเข้ารหัสรหัสผ่าน ไปจนถึงการวิเคราะห์ Packet จริง

---

## 🎯 เป้าหมายของโปรเจกต์
1. **กั้นสิทธิ์การเข้าถึงอินเทอร์เน็ต:** อุปกรณ์ที่เชื่อมต่อเข้ามาในวง Guest/Client จะยังไม่สามารถออกอินเทอร์เน็ตได้ จนกว่าจะผ่านหน้า Login ของ Captive Portal
2. **ยืนยันตัวตนจากฐานข้อมูลกลาง:** ตรวจสอบ Username และ Password ผ่านโปรโตคอล RADIUS (`UDP 1812`) กับฐานข้อมูล PostgreSQL
   - ข้อมูลถูกต้อง -> ตอบกลับ `Access-Accept` และเปิดสิทธิ์ให้ออกเน็ตได้
   - ข้อมูลผิดหรือไม่มีในระบบ -> ตอบกลับ `Access-Reject` และปฏิเสธการเข้าถึง
3. **เก็บบันทึกการใช้งาน (Accounting & Audit Log):** บันทึกประวัติการล็อกอิน (`radpostauth`) รวมถึงระยะเวลาและปริมาณการใช้งานอินเทอร์เน็ต (`radacct`) ผ่านพอร์ต `UDP 1813`

---

## 🏗️ แผนผังเครือข่าย (Network Topology)

ออกแบบแยกโซนเครือข่ายออกเป็น 3 วงอย่างชัดเจน เพื่อไม่ให้เครื่อง Client ที่ยังไม่ผ่านการยืนยันตัวตนสามารถเข้าถึง Auth Server ได้โดยตรง:

```mermaid
flowchart TB
    Internet["🌐 Internet"]
    
    subgraph VM1["VM1: pfSense CE 2.7.2 (Gateway / Firewall / Captive Portal)"]
        WAN["WAN (em0 - VMnet8 NAT)<br/>DHCP Client"]
        LAN["LAN (em1 - VMnet3 Host-Only)<br/>192.168.10.1/24<br/>Captive Portal + DHCP (.20-.220)"]
        OPT1["OPT1 (em2 - VMnet4 Host-Only)<br/>192.168.20.1/24<br/>Firewall: Allow OPT1 to Any"]
    end

    VM3["💻 VM3: Client (Ubuntu Desktop 26.04)<br/>IP: 192.168.10.x (DHCP)"]
    VM2["🗄️ VM2: Auth Server (Ubuntu Server 26.04)<br/>FreeRADIUS 3.2.8 + PostgreSQL 18<br/>Static IP: 192.168.20.10/24"]
    Host["🖥️ Admin PC (Windows Host)<br/>VMnet4 IP: 192.168.20.254<br/>(WebGUI / SSH / Wireshark)"]

    Internet <--> WAN
    LAN <-->|"Client Network (VMnet3)"| VM3
    OPT1 <-->|"RADIUS UDP 1812/1813 (VMnet4)"| VM2
    OPT1 <-->|"Management (VMnet4)"| Host
```

### สรุปเครื่องจำลองและวงเครือข่าย
| เครื่อง / วงเครือข่าย | ระบบปฏิบัติการ / หน้าที่ | VMware Network | IP Address |
| :--- | :--- | :--- | :--- |
| **VM1-pfSense** | pfSense CE 2.7.2 (Router, DHCP, DNS, Captive Portal) | `VMnet8` (WAN)<br/>`VMnet3` (LAN)<br/>`VMnet4` (OPT1) | WAN: NAT DHCP<br/>LAN: `192.168.10.1/24`<br/>OPT1: `192.168.20.1/24` |
| **VM2-AuthServer** | Ubuntu Server 26.04.1 (FreeRADIUS 3.2.8 + PostgreSQL 18) | `VMnet4` (Host-Only) | `192.168.20.10/24` |
| **VM3-Client** | Ubuntu Desktop 26.04.1 (เครื่องทดสอบฝั่งผู้ใช้งาน) | `VMnet3` (Host-Only) | `192.168.10.20 - .220` |

---

## ⚙️ ขั้นตอนการทำงานของระบบ (Authentication & Accounting Flow)
1. **VM3 (Client)** เชื่อมต่อวง LAN และได้รับ IP พร้อม DNS (`192.168.10.1`) จาก pfSense
2. เมื่อเปิดเว็บ (เช่น `http://neverssl.com`) pfSense จะกั้นการออกเน็ตและส่งหน้า **Captive Portal** ขึ้นมาให้กรอก Username/Password
3. เมื่อกด Login ตัว pfSense จะส่ง Packet **`Access-Request`** (พอร์ต `UDP 1812`, โปรโตคอล `PAP`) ข้ามไปยัง **VM2 (FreeRADIUS)** พร้อมแนบ **Shared Secret**
4. **FreeRADIUS** ค้นหาข้อมูลผู้ใช้ในตาราง `radcheck` ของ **PostgreSQL** แล้วนำรหัสผ่านที่ผู้ใช้กรอกมาเข้าสูตร **`bcrypt`** เทียบกับค่า Hash + Salt ที่เก็บไว้
5. หากตรงกัน FreeRADIUS จะส่ง **`Access-Accept`** กลับไปยัง pfSense (พร้อมจดลง `radpostauth`) จากนั้น pfSense จะเปิด Firewall ให้ Client เล่นเน็ตได้ และส่ง **`Accounting-Request`** (พอร์ต `UDP 1813`) มาจดสถิติการใช้งานลงตาราง `radacct` เป็นระยะ

---

## 🛡️ จุดเด่นด้านความปลอดภัย (Cybersecurity Highlights)
* **Password Hashing (`bcrypt $2b$12$` + Salt):** ไม่เก็บรหัสผ่านเป็นตัวหนังสือธรรมดา (Plaintext) ในฐานข้อมูล แต่ใช้ `bcrypt` ผ่าน `Crypt-Password` ที่มี Salt สุ่มเฉพาะแต่ละบัญชีและมี Cost Factor สูงเพื่อชะลอการ Brute-force
* **Network Segmentation:** แยกวง Client (`192.168.10.0/24`) ออกจากวง Auth Server (`192.168.20.0/24`) ป้องกันไม่ให้ Client สแกนหรือโจมตี Database/RADIUS Server โดยตรง
* **Shared Secret & Encrypted AVP:** กำหนด Shared Secret ระหว่าง pfSense กับ FreeRADIUS เพื่อป้องกันการปลอมแปลงคำขอ (Spoofing) และเข้ารหัส `User-Password` AVP ระหว่างส่งผ่านเครือข่าย
* **Least Privilege Database User:** สร้างบัญชี `radius` แยกสำหรับใช้งานเฉพาะฐานข้อมูล `radius` ไม่ใช้บัญชีแอดมินสูงสุด (`postgres`)
* **Brute-force Mitigation:** FreeRADIUS หน่วงเวลาการตอบกลับ `Access-Reject` (`reject_delay = 1s`) เพื่อลดความเร็วในการสุ่มเดารหัสผ่าน

---

## 🛠️ ปัญหาที่พบระหว่างทำ Lab และวิธีแก้ไข (Troubleshooting)
1. **เข้าหน้าเว็บ pfSense (`192.168.20.1`) ไม่ได้ (`ERR_CONNECTION_REFUSED`):**
   * **สาเหตุ:** เมื่อเปิด Host virtual adapter บน `VMnet4` (`192.168.20.0/24`) ตัว VMware ได้จ่าย IP `192.168.20.1` ให้เครื่อง Windows ทำให้ IP ชนกับขา `OPT1` ของ pfSense
   * **วิธีแก้:** เปลี่ยน IP ของการ์ดแลนจำลอง `VMnet4` บน Windows เป็น `192.168.20.254` และเพิ่ม Firewall Rule บนขา `OPT1` ให้ Source เป็น `OPT1 subnets` (ไม่ใช่ `OPT1 address`)
2. **ติดตั้ง Ubuntu Server ล้มเหลวตรงขั้นตอน `dracut: Generating /boot/initrd.img`:**
   * **สาเหตุ:** ตั้งขนาด Virtual Disk ไว้ 15 GB และเปิดใช้งาน LVM ซึ่งแบ่งพื้นที่ใช้งานจริงให้ `/` เพียงครึ่งเดียว (~6.5 GB) ทำให้พื้นที่ไม่พอ
   * **วิธีแก้:** ขยายขนาด Virtual Disk ของ `VM2` เป็น `25 GB`
3. **Client ขึ้น `Server Not Found` และโหลดช้าก่อนหน้า Captive Portal เด้ง:**
   * **สาเหตุ:** DHCP แจก DNS `8.8.8.8` ซึ่งถูก Captive Portal บล็อกไว้ก่อนล็อกอิน และ DNS Resolver ค่าเริ่มต้นของ pfSense ค้นหาผ่าน Root Hints โดยตรง
   * **วิธีแก้:** ตั้งค่า DHCP ให้แจก DNS เป็น `192.168.10.1` (ตัว pfSense เอง) และเปิด `Enable Forwarding Mode` ใน `Services -> DNS Resolver`

---

## 📸 หลักฐานการทำงานจริง (Screenshots)

### 1. การแบ่งวงเครือข่ายใน VMware Workstation (`VMnet3` & `VMnet4`)
![VMware Virtual Network](screenshots/01-vmware-network.png)

### 2. การเชื่อมโยง Authentication Server และตั้งค่า Captive Portal บน pfSense
![pfSense Authentication Servers](screenshots/02-Authentication-Servers-AAA.png)
![pfSense Captive Portal Config](screenshots/03-pfsense-captive-config.png)

### 3. การเก็บรหัสผ่านแบบ `bcrypt` ในฐานข้อมูล PostgreSQL (`radcheck`)
![PostgreSQL bcrypt radcheck](screenshots/04-postgresql-bcrypt.png)

### 4. ทดสอบ Login ฝั่ง Client: กรอกรหัสผิด (Reject) vs กรอกรหัสถูก (Accept)
![Captive Portal Reject](screenshots/05-captive-portal-reject.png)
![Captive Portal Accept](screenshots/06-captive-portal-accept.png)

### 5. ตรวจสอบ Log การเข้าใช้งาน (`radpostauth` & `radacct`) ใน PostgreSQL
![PostgreSQL Logs](screenshots/07-postgresql-logs.png)

### 6. วิเคราะห์ Packet โปรโตคอล RADIUS ด้วย Wireshark
> สังเกตเห็น `Access-Request`, `Access-Reject`, `Access-Accept`, `Accounting-Request` และฟิลด์ `User-Password` ที่ถูกเข้ารหัสซ่อนไว้
![Wireshark RADIUS Capture](screenshots/08-wireshark-radius.png)
