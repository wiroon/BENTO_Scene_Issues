# BENTO Scene: แจ้งปัญหาและข้อเสนอแนะ / Issues and Feedback

BENTO Suite by BDH · Part of the TESAIoT Foundation ecosystem

ที่นี่คือที่แจ้งปัญหา ถามคำถาม และเสนอแนะเกี่ยวกับ **BENTO Scene** และการใช้ Scene ร่วมกับ BENTO IDE, Smart HMI และบอร์ด (Eva Kit, TESAIoT Dev Kit, reTerminal)
This is the place to report problems, ask questions and suggest improvements for **BENTO Scene**, and for using Scene together with BENTO IDE, Smart HMI examples and boards (Eva Kit, TESAIoT Dev Kit, reTerminal).

ซอร์สโค้ดของ Scene ไม่ได้อยู่ใน repo นี้ ทีม BENTO จะรับเรื่องจากที่นี่ แก้ แล้วแจ้งกลับใน issue เดิม
Scene's source code is not in this repository. The BENTO team picks up reports here, fixes them and replies in the same issue.

---

## ก่อนแจ้ง / Before you report

1. ใช้ Scene รุ่นล่าสุด (ดูรุ่นที่เมนู About) ตัวอย่าง Smart HMI ใน BENTO IDE ปัจจุบันต้องใช้ BENTO Scene 0.6.8 ขึ้นไป
   Use the latest Scene (see the version under About). The Smart HMI examples in the current BENTO IDE need BENTO Scene 0.6.8 or later.
2. ค้นหาใน [Issues](../../issues) ก่อนว่ามีคนแจ้งเรื่องเดียวกันแล้วหรือยัง ถ้ามี ให้เพิ่มข้อมูลในเรื่องเดิม
   Search the [Issues](../../issues) first. If someone has reported the same thing, add your details there.
3. ปัญหาการจับคู่บอร์ดที่พบบ่อย ดูหัวข้อ "ปัญหาที่พบบ่อย" ด้านล่าง
   For common board pairing problems, see "Common problems" below.

## แจ้งเรื่องใหม่ / Open a new issue

กด [New issue](../../issues/new/choose) แล้วเลือกแบบฟอร์มที่ตรงที่สุด
Press [New issue](../../issues/new/choose) and pick the closest form:

| แบบฟอร์ม / Form | ใช้เมื่อ / Use it when |
|---|---|
| ภารกิจไม่ผ่าน / Mission problem | ภารกิจใน Scene ไม่ผ่านทั้งที่โปรแกรมน่าจะทำถูก หรือผ่านทั้งที่ไม่ควรผ่าน / A mission fails although the program seems right, or passes when it should not |
| จับคู่และการเชื่อมต่อ / Pairing and connection | บอร์ดหรือ Emulator ต่อ Scene ไม่ได้ ถูกตัดการเชื่อมต่อ หรือไม่เห็นค่าจาก Scene / A board or the Emulator cannot connect, is disconnected, or sees no values from Scene |
| Scene ทำงานผิด / Scene bug | ตัวโปรแกรม Scene ค้าง ปิดเอง แสดงผลผิด หรือทำงานไม่ตรงที่ควร / Scene itself freezes, closes, shows something wrong or misbehaves |
| ข้อเสนอแนะ / Suggestion | อยากได้ความสามารถใหม่ ภารกิจใหม่ หรือปรับปรุงสิ่งที่มีอยู่ / You want a new feature, a new mission or an improvement |

เรื่องที่ดีมีสามอย่าง: **รุ่นของ Scene**, **ขั้นตอนที่ทำซ้ำได้**, และ **สิ่งที่เห็นจริงเทียบกับสิ่งที่ควรเป็น**
A good report has three things: **the Scene version**, **steps someone else can repeat**, and **what you saw against what you expected**.

## ห้ามใส่ข้อมูลเหล่านี้ / Never post these

repo นี้เป็นสาธารณะ ทุกคนอ่านได้ ก่อนแนบรูปหรือ log ให้ลบหรือเบลอ:
This repository is public. Before you attach a picture or a log, remove or blur:

- รหัสผ่าน PIN รหัสจับคู่ และ secret ทุกชนิด / passwords, PINs, pairing codes and any secret
- IP address หรือชื่อเครือข่าย Wi-Fi / IP addresses and Wi-Fi network names
- ชื่อ หน้า หรือข้อมูลส่วนตัวของคนอื่น / other people's names, faces or personal data

ถ้าพบช่องโหว่ด้านความปลอดภัย อย่าแจ้งเป็น issue สาธารณะ ดู [SECURITY.md](SECURITY.md)
If you find a security weakness, do not open a public issue. See [SECURITY.md](SECURITY.md).

## ปัญหาที่พบบ่อย / Common problems

**"Scene ปิดการเชื่อมต่อ ... ส่งข้อความนอกพื้นที่ที่ได้รับอนุญาต" หรือบอร์ดขึ้น SIM NO BROKER**
**"Scene closed the connection ... outside the area it is allowed", or the board shows SIM NO BROKER**

บอร์ดส่งหรือรับหัวข้อที่ยังไม่ได้รับสิทธิ์ ให้จับคู่บอร์ดใหม่ในแผ่นจับคู่ของ Scene:
The board sent or asked for a topic it has no permission for. Pair the board again on Scene's pairing sheet:

1. เลือกบทบาท **ผู้ควบคุม (สั่งงานได้)** / choose the role **Operator (can send commands)**
2. คงติ๊ก **ให้บอร์ดอ่านค่าของระบบนี้ได้** / keep **Let the board read this system's values** ticked
3. ติ๊กหัวข้อสถานะ (`.../gateway/status`) และหัวข้อคำสั่งที่ตัวอย่างนั้นส่ง / tick the status topic (`.../gateway/status`) and the command topics the example sends

บอร์ดที่จับคู่ไว้กับ Scene รุ่นก่อนยังใช้สิทธิ์เดิม ให้จับคู่ใหม่
Boards paired with an earlier Scene keep their old permissions: pair them again.

**บอร์ดขึ้น "Set SCENE_IP first" / The board shows "Set SCENE_IP first"**

ใส่ที่อยู่ของเครื่องที่รัน Scene ใน `SCENE_IP` ก่อนกด Program to Device ถ้า Scene ใช้พอร์ตอื่นให้แก้ `BROKER_PORT` ด้วย
Type the address of the computer running Scene into `SCENE_IP` before Program to Device. If Scene uses another port, set `BROKER_PORT` too.

## Pull request

ยินดีรับ pull request สำหรับเอกสารใน repo นี้ ตัวอย่างโปรแกรมที่ทำให้ปัญหาเกิดซ้ำได้ และข้อเสนอภารกิจใหม่ (เขียนเป็นไฟล์ markdown ใน `proposals/`) การแก้โค้ดของ Scene ทีม BENTO เป็นผู้ทำ
Pull requests are welcome for the documents in this repository, for small programs that reproduce a problem, and for new mission proposals (as a markdown file under `proposals/`). Changes to Scene's code are made by the BENTO team.

## เอกสาร / Documentation

- คู่มือ BENTO / BENTO guide: https://ide.tesaiot.com/

## การดูแลเรื่องที่แจ้ง / How reports are handled

ทีมจะติดป้ายให้แต่ละเรื่อง (เช่น `mission`, `pairing`, `needs-info`) ถ้าต้องการข้อมูลเพิ่มจะถามในเรื่องนั้น เรื่องที่ไม่มีการตอบกลับ 14 วันหลังติดป้าย `needs-info` อาจถูกปิด และเปิดใหม่ได้เสมอ
The team labels each report (for example `mission`, `pairing`, `needs-info`) and asks in the issue when more detail is needed. An issue with no reply 14 days after `needs-info` may be closed; it can always be reopened.
