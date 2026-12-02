# LAB 1: คู่มือการทำแลปใน Cisco Packet Tracer

คู่มือฉบับนี้สรุปขั้นตอนการสร้างและตั้งค่าเครือข่ายพื้นฐานสำหรับ **LAB 1** (วง Network `192.168.1.0/24`) ในโปรแกรม Cisco Packet Tracer

---

## ข้อมูลเครือข่ายและ Addressing Table

- **Network:** `192.168.1.0/24`
- **Usable Host Range:** `192.168.1.1 - 192.168.1.254`
- **Broadcast:** `192.168.1.255`

| Device | Interface | IP Address | Subnet Mask | Default Gateway | MAC (Dynamic - ตัวอย่าง) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | `G0/0` | `192.168.1.1` | `255.255.255.0` | `N/A` | `0001.9643.AC01` |
| **S1** | `VLAN 1` | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` | `0002.1745.8B02` |
| **PC1** | `NIC` | `192.168.1.10` | `255.255.255.0` | `192.168.1.1` | `0050.7966.6803` |
| **PC2** | `NIC` | `192.168.1.11` | `255.255.255.0` | `192.168.1.1` | `0090.2B14.7C04` |

---

## ขั้นตอนที่ 1: เลือกอุปกรณ์มาวางบนพื้นที่ทำงาน

1. **Router:** เลือก **Network Devices > Routers > 1941** (หรือ `2911`) วาง 1 ตัว แล้วเปลี่ยน Display Name เป็น `R1`
2. **Switch:** เลือก **Network Devices > Switches > 2960** (`2960-24TT`) วาง 1 ตัว แล้วเปลี่ยน Display Name เป็น `S1`
3. **PC:** เลือก **End Devices > PC** วาง 2 เครื่อง ตั้งชื่อเป็น `PC1` และ `PC2`

---

## ขั้นตอนที่ 2: เชื่อมต่อสายสัญญาณ (Connections)

เลือกสาย **Copper Straight-Through** (สายตรงสีดำทึบ) เชื่อมต่อตามพอร์ตดังนี้:

- `R1 (GigabitEthernet0/0)` $\leftrightarrow$ `S1 (GigabitEthernet0/1)`
- `S1 (FastEthernet0/1)` $\leftrightarrow$ `PC1 (FastEthernet0)`
- `S1 (FastEthernet0/2)` $\leftrightarrow$ `PC2 (FastEthernet0)`

> **หมายเหตุ:** ช่วงแรกสายระหว่าง Router กับ Switch จะเป็นสีแดง เพราะพอร์ต Router ยังปิดอยู่ (`shutdown` โดยค่าเริ่มต้น) ส่วนสายระหว่าง Switch กับ PC จะเป็นสีส้มสักครู่แล้วเปลี่ยนเป็นสีเขียว

---

## ขั้นตอนที่ 3: ตั้งค่า IP Address ให้ PC1 และ PC2

คลิกที่ตัวเครื่อง PC $\rightarrow$ แถบ **Desktop** $\rightarrow$ **IP Configuration** แล้วเลือก **Static**

### สำหรับ PC1
- **IPv4 Address:** `192.168.1.10`
- **Subnet Mask:** `255.255.255.0`
- **Default Gateway:** `192.168.1.1`

### สำหรับ PC2
- **IPv4 Address:** `192.168.1.11`
- **Subnet Mask:** `255.255.255.0`
- **Default Gateway:** `192.168.1.1`

---

## ขั้นตอนที่ 4: ตั้งค่า Router (`R1`) ผ่าน CLI

คลิกที่ `R1` $\rightarrow$ แถบ **CLI** (หากขึ้นถาม `Continue with configuration dialog? [yes/no]:` ให้พิมพ์ `no` แล้วกด Enter) จากนั้นพิมพ์คำสั่งตามนี้:

```ios
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# end
R1# write memory
```

*(เมื่อพิมพ์ `no shutdown` ไฟที่พอร์ต `G0/0` จะเปลี่ยนเป็นสีเขียว)*

---

## ขั้นตอนที่ 5: ตั้งค่า Switch (`S1`) ผ่าน CLI

คลิกที่ `S1` $\rightarrow$ แถบ **CLI** กด Enter แล้วพิมพ์คำสั่งเพื่อตั้ง IP บน `VLAN 1` และ `Default Gateway`:

```ios
Switch> enable
Switch# configure terminal
Switch(config)# hostname S1
S1(config)# interface vlan 1
S1(config-if)# ip address 192.168.1.2 255.255.255.0
S1(config-if)# no shutdown
S1(config-if)# exit
S1(config)# ip default-gateway 192.168.1.1
S1(config)# end
S1# write memory
```

---

## ขั้นตอนที่ 6: ทดสอบการเชื่อมต่อ (Verification)

### 1. ทดสอบ Ping จาก PC1
คลิก `PC1` $\rightarrow$ แถบ **Desktop** $\rightarrow$ **Command Prompt** แล้วทดสอบ ping ไปหาทุกอุปกรณ์:

```cmd
ping 192.168.1.11
ping 192.168.1.1
ping 192.168.1.2
```

*(แพ็กเกจแรกอาจจะขึ้น `Request timed out` เพื่อรอ ARP ก่อน แล้วแพ็กเกจถัดไปจะ Reply ปกติ)*

### 2. ตรวจสอบตาราง MAC Address และ ARP
- บน `S1` ใช้คำสั่ง: `show mac address-table`
- บน `PC1` ใช้คำสั่ง: `arp -a`

> **หมายเหตุ:** ค่า **MAC (Dynamic)** ในตารางด้านบนเป็นค่าตัวอย่างที่สุ่มขึ้นในตอนสร้างแลป เมื่อสร้างอุปกรณ์ใหม่ใน Packet Tracer เลข MAC Address ที่แสดงจริงจะไม่ตรงกับค่าตัวอย่างซึ่งถือเป็นเรื่องปกติ
