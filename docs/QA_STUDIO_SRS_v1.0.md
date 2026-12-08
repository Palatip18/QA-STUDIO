DEVNEST SCHOOL  /  PERSONAL PROJECT

# QA STUDIO

Software Requirements Specification (SRS)

Knowledge-Guided AI Testing & Continuous Learning Platform

Version 1.1  |  8 ธันวาคม 2569

ผู้จัดทำ  พลาธิป ปะลาวัน

AI Driven Fullstack Bootcamp รุ่นที่ 3

สถานะ: ฉบับเสนอเพื่อขออนุมัติ SRS

### ประวัติการแก้ไข

| Version | วันที่ | รายการ |
| --- | --- | --- |
| 1.0 | 6 ธ.ค. 2569 | ฉบับเสนอขออนุมัติ |
| 1.1 | 8 ธ.ค. 2569 | เพิ่มแหล่งความรู้ด้านความปลอดภัย คุณภาพ และ Domain Knowledge Pack (K04–K11, D01–D02) พร้อมตารางเกณฑ์การคัดเลือก (FR-07.03); เพิ่ม Skill จาก ISTQB CTFL §4.3–4.5, §5.2 และ CTAL-TA §3.1.2; เพิ่ม FR-07.07–07.08, FR-08.06, FR-09.06, FR-12.08, BR-51–53 และขยายชุดประเมินในหัวข้อ 11.1 |

## Executive Summary

QA STUDIO เป็นเว็บแอปพลิเคชันสำหรับช่วยนักพัฒนาและผู้ทดสอบซอฟต์แวร์ลดเวลาในการออกแบบ Test Case
โดยใช้ AI วิเคราะห์ Requirement และเลือกเทคนิคการทดสอบจากฐานความรู้ที่อ้างอิง ISTQB ผู้ใช้ตรวจสอบและ
อนุมัติผลลัพธ์ก่อนนำไปทดสอบ ระบบรองรับการบันทึกผล การติดตาม Bug และการนำรูปแบบการทดสอบที่ผ่านการ
ตรวจสอบกลับมาใช้

## สารบัญ

| บท | หัวข้อ | หน้า |
| --- | --- | --- |
| 01 | ที่มา วัตถุประสงค์ และขอบเขต | 3 |
| 02 | ผู้ใช้งานและสิทธิ์ | 4 |
| 03 | ข้อกำหนดด้านแพลตฟอร์มและการทดสอบ | 5 |
| 04 | ข้อกำหนดด้าน AI และแหล่งความรู้ | 7 |
| 05 | ข้อกำหนดสนับสนุนและส่วนเสริม | 11 |
| 06 | กฎทางธุรกิจและวงจรข้อมูล | 12 |
| 07 | ความปลอดภัยและความเป็นส่วนตัว | 15 |
| 08 | เทคโนโลยีและสถาปัตยกรรม | 16 |
| 09 | การเชื่อมต่อบริการภายนอก | 17 |
| 10 | ข้อกำหนดคุณภาพและเกณฑ์ตรวจรับ | 18 |
| 11 | การประเมิน AI และเกณฑ์ส่งมอบ | 19 |
| 12 | แนวทางต่อยอดและแหล่งอ้างอิง | 20 |

## 1. Background, Objectives & Scope

### 1.1 ที่มาและปัญหา

ผู้จัดทำมีแนวคิดพัฒนา QA STUDIO เพื่อช่วยนักพัฒนาซอฟต์แวร์ออกแบบ Test Case และทำงานได้รวดเร็วขึ้น โดย
ใช้ Generative AI ช่วยวิเคราะห์ Requirement และเสนอกรณีทดสอบ ระบบนำหลักการและเทคนิคการทดสอบของ
ISTQB [K01, K02] มาจัดทำเป็น Knowledge Base และ Skill Library เพื่อกำกับการทำงานของ AI พร้อมให้ผู้ใช้
ตรวจสอบผลลัพธ์ก่อนนำไปใช้ นอกจากนี้ยังรองรับการบันทึกผลการทดสอบ การรายงาน Bug และการนำรูปแบบการ
ทดสอบที่ผ่านการอนุมัติกลับมาใช้

### 1.2 วัตถุประสงค์

1) ช่วยนักพัฒนาและผู้ทดสอบซอฟต์แวร์ลดเวลาและภาระในการวิเคราะห์ Requirement และออกแบบ Test Case
ด้วย AI

2) ใช้หลักการและเทคนิคการทดสอบจาก ISTQB เป็นฐานความรู้สำหรับ AI และให้ผู้ใช้ตรวจสอบแหล่งอ้างอิงและ
ผลลัพธ์ก่อนนำไปใช้

3) จัดการ Requirement, Test Case, ผลการทดสอบ และ Bug Report ให้ตรวจสอบย้อนหลังได้ พร้อมจัดเก็บรูป
แบบการทดสอบที่อนุมัติแล้วเพื่อนำกลับมาใช้และประเมินคุณภาพของ AI

### 1.3 In Scope / Out of Scope

| ระดับ | ขอบเขต |
| --- | --- |
| P0 — MVP | การจัดการผู้ใช้และโปรเจกต์, Requirement และ Version, Test Case, การทดสอบด้วย<br>ตนเอง, Bug และ Dashboard; Knowledge Base, Skill Library, Knowledge<br>Selection, Test Pattern, Applicability, AI Generation/Validation, Continuous<br>Learning และ AI Evaluation; Claude, R2, LINE และความปลอดภัยพื้นฐาน |
| P1 — Optional | AI Playwright Script Generation, วิเคราะห์ Bug History และเสนอปรับ Pattern |
| P2 — Optional | Structured Automated Testing ใน Sandbox ที่ได้รับอนุญาตและมีการควบคุมความ<br>ปลอดภัย |
| Future — นอกขอบเขต MVP | Local Runner, Source Code Analysis, การแยกสภาพแวดล้อมทดสอบ, การตรวจสอบ<br>ความปลอดภัยขั้นสูง และการรองรับ AI หลาย Provider |

MVP รองรับการทดสอบด้วยข้อมูลจำลองหรือข้อมูลสาธารณะที่ได้รับอนุญาต ไม่รับ Source Code และไม่รัน Script ที่
ส่งมาจากภายนอก จึงยังไม่รองรับการประมวลผลข้อมูลลับขององค์กร

### 1.4 Workflow หลัก

สร้าง Project → สร้าง/อนุมัติ Requirement → เลือก Knowledge และ Skill → ค้นหาและประเมิน Pattern → AI
สร้าง Draft Test Case → Validation → Owner อนุมัติ
ทดสอบด้วยตนเอง
บันทึกผล
รายงาน
→
→
→
Bug /
Retest / Close → เสนอและอนุมัติ Pattern → นำกลับมาใช้

## 2. Target Users & System Roles

ระบบสำหรับนักพัฒนาซอฟต์แวร์ ผู้ทดสอบซอฟต์แวร์และเกม ผู้ตรวจรับงาน และทีมพัฒนา

### 2.1 บทบาทและความเป็นเจ้าของโปรเจกต์

| Role | ขอบเขต |
| --- | --- |
| Admin (System) | ดูแลบัญชีผู้ใช้ ฐานความรู้ Skill การตั้งค่าและการประเมิน AI ส่วนกลาง และอนุมัติ Shared<br>Pattern หากเข้าร่วมโปรเจกต์ จะใช้สิทธิ์ตามบทบาทในโปรเจกต์นั้น |
| User (System) | สมัครสมาชิก สร้าง Project และใช้ระบบตามสิทธิ์ Project |
| Owner (Project) | จัดการทุกฟังก์ชันในโปรเจกต์ของตน ได้แก่ สมาชิก ข้อมูลการทดสอบ การอนุมัติ Private<br>Pattern การแชร์ และการตั้งค่าและประเมิน AI ภายในข้อจำกัดของระบบ |
| Member (Project) | สร้างและแก้ไขข้อมูลการทดสอบ ใช้ AI และเสนอ Pattern ในโปรเจกต์ที่ได้รับสิทธิ์ ไม่<br>สามารถอนุมัติงานหรือจัดการสมาชิก |

### 2.2 Permission Matrix

| ความสามารถ | Admin | Owner | Member |
| --- | --- | --- | --- |
| จัดการบัญชี/สถานะผู้ใช้ | ได้ | – | – |
| จัดการ Knowledge/Skill และการตั้งค่า AI ส่วนกลาง /<br>ประเมิน AI ระดับระบบ | ได้ | – | – |
| อนุมัติ Shared Pattern | ได้ | – | – |
| สร้าง Project (ผู้ใช้ที่ได้รับสิทธิ์) | ได้ | ได้ | ได้ |
| แก้ไข/Archive Project และจัดการสมาชิก | – | ได้ | – |
| จัดการ Requirement/Test Case/Execution/Bug | – | ได้ | ได้ |
| อนุมัติ Requirement/Test Case และปิด Bug | – | ได้ | – |
| สร้างและเสนอ Private Pattern | – | ได้ | ได้ |
| จัดการและอนุมัติ Private Pattern / ยินยอมแชร์ | – | ได้ | – |
| อ่านข้อมูล Project/หลักฐาน | – | ได้ | ได้ |
| ใช้งาน Knowledge/Skill และ AI Testing ใน Project | – | ได้ | ได้ |
| ตั้งค่า AI ภายใน Project ตามข้อจำกัดระบบ | – | ได้ | – |
| ประเมิน AI และดูผลภายใน Project | – | ได้ | ดูผล |
| ดู Dashboard และประวัติใน Project | – | ได้ | ได้ |

### 2.3 Core Business Features

Test Management: Requirement → Test Case → Execution → Result; Bug Management: Report →
Assign → Fix → Retest → Close; Knowledge-Guided AI Testing: Selection → Assessment →
Generation → Validation → Learning

## 3. Functional Requirements — Platform & QA

### FR-01  Authentication & User Management  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-01.01 | สมัครสมาชิกด้วย Email/Password หรือบัญชี LINE (LINE Login) |
| FR-01.02 | เข้าสู่ระบบด้วย Email/Password หรือ LINE และออกจากระบบได้ |
| FR-01.03 | ตรวจสอบ Session และ Token ของระบบ รวมถึงยืนยันตัวตนจาก LINE ฝั่ง Server |
| FR-01.04 | จำกัดการเข้าถึงหน้าส่วนตัวและ API เฉพาะผู้ที่เข้าสู่ระบบและมีสิทธิ์ |
| FR-01.05 | แก้ไขข้อมูล Profile และจัดการการเชื่อมบัญชี LINE |
| FR-01.06 | รองรับ System Role Admin/User |
| FR-01.07 | Admin จัดการสถานะบัญชี |

### FR-02  Project & Member Management  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-02.01 | สร้าง อ่าน แก้ไข และ Archive (Soft Delete) Project |
| FR-02.02 | กำหนดชื่อ ประเภท และรายละเอียดของระบบที่ต้องการทดสอบ |
| FR-02.03 | ค้นหา กรอง และแบ่งหน้ารายการโปรเจกต์ได้ |
| FR-02.04 | Owner สามารถเพิ่มหรือนำสมาชิกออกจากโปรเจกต์ได้ |
| FR-02.05 | กำหนดสิทธิ์ Owner และ Member โดย Owner จัดการทุกฟังก์ชันภายใน Project ตามกฎของระบบ |
| FR-02.06 | ผู้ใช้เข้าถึงได้เฉพาะโปรเจกต์ที่ตนได้รับอนุญาต |

### FR-03  Requirement Management  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-03.01 | สร้าง อ่าน แก้ไข และ Archive Requirement |
| FR-03.02 | ระบุกฎทางธุรกิจ (Business Rules) และเกณฑ์การยอมรับ (Acceptance Criteria) |
| FR-03.03 | ระบุแหล่งที่มาของ Requirement |
| FR-03.04 | ป้อน Requirement เป็นข้อความหรือนำเข้าเอกสารประเภทที่อนุญาต |
| FR-03.05 | Owner สามารถอนุมัติหรือปฏิเสธ Requirement ได้ |
| FR-03.06 | จัดเก็บ Version และประวัติการแก้ไข Requirement |
| FR-03.07 | ค้นหา กรอง และแบ่งหน้ารายการ Requirement ได้ |
| FR-03.08 | ระบุ Test Case ที่ได้รับผลกระทบเมื่อ Requirement เปลี่ยน |

### FR-04  Test Case Management  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-04.01 | สร้าง อ่าน แก้ไข และ Archive Test Case |
| FR-04.02 | ระบุเงื่อนไขก่อนทดสอบ ขั้นตอนการทดสอบ และผลที่คาดหวัง |
| FR-04.03 | กำหนดประเภทและความสำคัญของ Test Case |
| FR-04.04 | เชื่อม Requirement และ Version พร้อมรักษา Test Case Version ที่ใช้ในการ Execution |
| FR-04.05 | ระบุว่า Test Case มาจากผู้ใช้ AI หรือ Test Pattern |
| FR-04.06 | Owner สามารถตรวจสอบและอนุมัติ Test Case ได้ |
| FR-04.07 | ค้นหา กรอง และแบ่งหน้ารายการ Test Case ได้ |

### FR-05  Test Execution  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-05.01 | ผู้ใช้ทดสอบระบบด้วยตนเองตาม Test Case ที่อนุมัติแล้ว |
| FR-05.02 | บันทึกผลที่เกิดขึ้นจริง (Actual Result) |
| FR-05.03 | บันทึก PASS/FAIL/BLOCKED |
| FR-05.04 | แนบไฟล์หลักฐานประกอบผลการทดสอบ |
| FR-05.05 | ระบุ Device, Browser, Environment และ Software Version |
| FR-05.06 | Retest โดยไม่เขียนทับผลเดิม |
| FR-05.07 | ดูประวัติการทดสอบย้อนหลังได้ |

### FR-06  Bug Management  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-06.01 | สร้าง อ่าน แก้ไข และ Archive Bug Report |
| FR-06.02 | ระบุระดับความรุนแรง (Severity) และลำดับความสำคัญ (Priority) |
| FR-06.03 | ระบุขั้นตอนที่ทำให้เกิดปัญหา ผลที่คาดหวัง และผลที่เกิดขึ้นจริง |
| FR-06.04 | แนบหลักฐานและเชื่อมโยงผลการทดสอบที่เกี่ยวข้อง (หากมี) |
| FR-06.05 | มอบหมาย Bug ให้ผู้รับผิดชอบในโปรเจกต์ |
| FR-06.06 | เปลี่ยนสถานะ Bug ตามขั้นตอนที่กำหนด |
| FR-06.07 | รองรับการทดสอบซ้ำ การเปิด Bug อีกครั้ง และการปิด Bug |
| FR-06.08 | บันทึกประวัติการเปลี่ยนสถานะ |
| FR-06.09 | ค้นหา กรอง และแบ่งหน้ารายการ Bug ได้ |

## 4. Functional Requirements — Core Intelligence

### FR-07  Knowledge Base  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-07.01 | จัดเก็บองค์ความรู้ด้าน Software Testing |
| FR-07.02 | บันทึก Source ID, ผู้เผยแพร่, URL, Version, หัวข้อ และวันที่ตรวจสอบขององค์ความรู้ |
| FR-07.03 | บันทึกเกณฑ์และเหตุผลการเลือกแหล่งความรู้ |
| FR-07.04 | ตรวจสอบและอนุมัติองค์ความรู้ก่อนนำไปใช้ |
| FR-07.05 | แสดงความเชื่อมโยงระหว่างองค์ความรู้และ Skill |
| FR-07.06 | รักษาประวัติ Version ขององค์ความรู้ |
| FR-07.07 | จำแนกประเภทแหล่งความรู้เป็น Technique, Security, Quality และ Domain เพื่อใช้คัดเลือกตามลักษณะงาน |
| FR-07.08 | จัดเก็บ Domain Knowledge Pack แยกตามประเภทธุรกิจ ประกอบด้วยรายการสิ่งที่ควรทดสอบ จุดเสี่ยงที่พบบ่อย และคำถามขอความชัดเจน โดยทุกรายการระบุที่มาและผ่านการอนุมัติก่อนใช้ |

### FR-08  Skill Library  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-08.01 | จัดเก็บเทคนิคการทดสอบ (Skill) และขั้นตอนที่ AI ต้องปฏิบัติ |
| FR-08.02 | ระบุข้อมูลนำเข้า กฎ และผลลัพธ์ที่ต้องการของแต่ละ Skill |
| FR-08.03 | เชื่อมโยง Skill กับ Source ID, Version และหัวข้อของแหล่งความรู้ต้นฉบับ |
| FR-08.04 | จัดเก็บ Version และสถานะการอนุมัติของ Skill |
| FR-08.05 | แสดงรายละเอียดและเหตุผลที่เลือกใช้ Skill |
| FR-08.06 | ระบุหมวดของ Skill (Black-box, Experience-based, Collaboration-based, Risk-based, Security, White-box) และระดับ Priority ที่เปิดใช้ |

### FR-09  Knowledge & Skill Selection  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-09.01 | วิเคราะห์ลักษณะของ Requirement เพื่อระบุเทคนิคการทดสอบที่เกี่ยวข้อง |
| FR-09.02 | คัดเลือกองค์ความรู้และ Skill ตามหลักเกณฑ์ที่กำหนด |
| FR-09.03 | แสดงเหตุผลประกอบการเลือก |
| FR-09.04 | เลือกใช้หลาย Skill ร่วมกันได้ตามความเหมาะสม |
| FR-09.05 | บันทึกประวัติองค์ความรู้และ Skill ที่นำมาใช้ |
| FR-09.06 | เลือก Domain Knowledge Pack ตามประเภทระบบที่ระบุใน Project (FR-02.02) และใช้คำถามใน Pack เพื่อขอความชัดเจนก่อนสร้าง Requirement |

### FR-10  Test Pattern Library  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-10.01 | จัดเก็บรูปแบบการทดสอบที่สามารถนำกลับมาใช้ได้ |
| FR-10.02 | จัดหมวดหมู่ตาม Domain, Feature และ Tags |
| FR-10.03 | ค้นหา Pattern ที่เกี่ยวข้อง |
| FR-10.04 | บันทึกแหล่งที่มา Version และประวัติการอนุมัติ |
| FR-10.05 | แยกรูปแบบการทดสอบส่วนตัว (Private) และรูปแบบที่ใช้ร่วมกัน (Shared) |
| FR-10.06 | Archive Pattern และย้อนกลับไปใช้ Version ที่ผ่านการอนุมัติได้ |

### FR-11  Applicability Assessment  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-11.01 | ประเมินความเหมาะสมของ Test Pattern ก่อนนำกลับมาใช้ |
| FR-11.02 | ประเมินจาก Requirement, Business Rules และบริบทของระบบเป้าหมาย |
| FR-11.03 | จำแนกผลการประเมินเป็น Reuse, Adapt, Exclude, Conflict หรือ Needs Clarification |
| FR-11.04 | แสดงเหตุผลและข้อมูลประกอบผลการประเมิน |
| FR-11.05 | เสนอวิธีปรับ Pattern ให้เหมาะกับระบบเป้าหมาย |
| FR-11.06 | ระบุกรณีทดสอบที่ยังไม่ครอบคลุม |

### FR-12  AI Test Case Generation  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-12.01 | ใช้ Requirement ที่ผ่านการอนุมัติแล้วเป็นข้อมูลอ้างอิง |
| FR-12.02 | นำองค์ความรู้ Skill และ Pattern ที่ผ่านการคัดเลือกมาใช้ |
| FR-12.03 | สร้าง Positive, Negative, Edge Cases ตามความเหมาะสม |
| FR-12.04 | ระบุ Expected Result จาก Requirement/Acceptance Criteria และอ้างอิง Skill/แหล่งความรู้ที่ใช้<br>ในการออกแบบ |
| FR-12.05 | ระบุสมมติฐานและข้อมูลที่ยังไม่ชัดเจน |
| FR-12.06 | บันทึก Test Case ที่ AI สร้างในสถานะ Draft เพื่อรอตรวจสอบ |
| FR-12.07 | ผู้ใช้สามารถแก้ไขหรือปฏิเสธผลลัพธ์ของ AI ได้ |
| FR-12.08 | บันทึกเหตุผลเมื่อผู้ใช้ไม่เลือกหรือปฏิเสธ Test Case ที่ AI เสนอ (เช่น ไม่เกี่ยวข้อง ซ้ำ ขัด Requirement) เพื่อใช้ประเมิน AI และปรับ Pattern/Domain Pack |

### FR-13  AI Output Validation  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-13.01 | ตรวจสอบโครงสร้างผลลัพธ์ |
| FR-13.02 | ตรวจสอบ Requirement Version, Skill Version และแหล่งอ้างอิงที่มีอยู่จริงและอนุมัติแล้ว |
| FR-13.03 | ตรวจสอบข้อมูลที่จำเป็นและความซ้ำซ้อน |
| FR-13.04 | ตรวจสอบข้อขัดแย้งตามกฎที่กำหนด |
| FR-13.05 | ระบุรายการที่ต้องให้ผู้ใช้ตรวจสอบ |
| FR-13.06 | บันทึกผลการตรวจสอบและประวัติการอนุมัติ |

### FR-14  Continuous Learning  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-14.01 | AI เสนอ Pattern จาก Test Case ที่ผ่านการตรวจสอบ |
| FR-14.02 | ตรวจสอบความซ้ำซ้อนและความเหมาะสมในการนำ Pattern กลับมาใช้ |
| FR-14.03 | ผู้มีสิทธิ์สามารถแก้ไข อนุมัติ หรือปฏิเสธ Pattern ได้ |
| FR-14.04 | จัดเก็บ Pattern ที่อนุมัติแล้วพร้อม Version |
| FR-14.05 | นำ Pattern กลับมาใช้กับโปรเจกต์อื่นที่ได้รับสิทธิ์ได้ |
| FR-14.06 | ตรวจสอบความยินยอมและข้อมูลลับก่อนเผยแพร่ใน Shared Library |

P1: FR-14.07 วิเคราะห์ Bug History เพื่อเสนอ Pattern; FR-14.08 เสนอปรับ Pattern จากผลย้อนหลัง

### FR-15  AI Evaluation  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-15.01 | จัดเก็บชุดข้อมูลอ้างอิงที่ผ่านการตรวจสอบโดยมนุษย์ |
| FR-15.02 | ประเมินผลลัพธ์ของ AI ด้วยชุดโจทย์อ้างอิง |
| FR-15.03 | เปรียบเทียบผลลัพธ์ระหว่าง Baseline AI และ Knowledge-Guided AI |
| FR-15.04 | Owner ตั้งค่าการประเมิน AI ใน Project ภายในขอบเขตที่ระบบอนุญาต และระบบบันทึกรุ่นโมเดล การ<br>ตั้งค่า และ Version ของ Skill |
| FR-15.05 | แสดง Correctness, Coverage และ Traceability พร้อมประเมิน Selection และ Applicability แยก<br>กัน |
| FR-15.06 | เก็บผลการประเมินย้อนหลัง โดย Owner จัดการการประเมินใน Project และ Member อ่านผลได้ตาม<br>สิทธิ์ |

### 4.1 Knowledge & Skill Specification

| รายการ | หลักเกณฑ์ |
| --- | --- |
| การประเมินแหล่งความรู้ | พิจารณาความน่าเชื่อถือ ความถูกต้อง ความเกี่ยวข้อง การตรวจสอบได้ ความทันสมัย ที่มา<br>และความเหมาะสม; ผู้ดูแลอนุมัติและเก็บ Version |
| เทคนิคการทดสอบเริ่มต้น | Equivalence Partitioning, Boundary Value Analysis, Decision Table Testing,<br>State Transition Testing; ระบุเงื่อนไขใช้ ขั้นตอน และ Output |
| เทคนิคเพิ่มเติม (v1.1) | P0: Error Guessing และ Checklist-based Testing (K01 §4.4), Acceptance Criteria/ATDD<br>(K01 §4.5), Risk-based Prioritization (K01 §5.2), Security Test Design (K08 ASVS Level 1 เป็นหลัก ร่วมกับ K04, K06);<br>P1: Combinatorial/Pairwise Testing (K11 §3.1.2) สำหรับค่าตั้งค่าหลายตัวที่ต้องทดสอบร่วมกัน;<br>P2: Statement/Branch Coverage (K01 §4.3) ใช้เมื่อเปิด Sandbox ตาม FR-19 เท่านั้น |
| Priority ของ Test Case | คำนวณจากโอกาสเกิด × ผลกระทบ ตาม Skill Risk-based Prioritization และแสดง<br>เหตุผลประกอบ ไม่กำหนดเองโดยไม่มีที่มา |
| การค้นหาความรู้ | Metadata (Domain/Feature/Tags) + Rule-based Selection + Claude<br>Assessment; ใช้เฉพาะ Version ที่อนุมัติ |
| Applicability | พิจารณาความตรงกับ Requirement, Business Rule, Feature, Preconditions,<br>Technology, Risk/Environment; Conflict และข้อมูลขาดห้ามใช้ตรง ๆ |
| Continuous Learning | สะสม Pattern ที่ตรวจสอบแล้ว ไม่ใช่การฝึกหรือปรับน้ำหนัก LLM; แยกข้อมูล Private และ<br>Shared |

### 4.2 แหล่งความรู้ที่ใช้กำกับ AI

ระบบใช้หลักการทดสอบจากเอกสารอ้างอิงที่ผ่านการตรวจสอบและจัดเก็บเป็น Knowledge และ Skill สำหรับ AI

### แหล่งอ้างอิงหลักและหน้าที่

[K01] ISTQB CTFL v4.0.1 — หัวข้อ 1.3–1.4 และ 4.2 ใช้เป็นพื้นฐานด้านหลักการทดสอบ การเชื่อมโยงข้อกำหนด
กับกรณีทดสอบ และเทคนิค Black-box Testing

[K02] ISTQB CT-GenAI v1.1 — ใช้เป็นแนวทางออกแบบ Prompt ประเมินผลลัพธ์ และลดความเสี่ยงจากข้อมูลที่
AI สร้างขึ้นโดยไม่มีหลักฐาน

[K03] NIST AI 600-1 — ใช้ประกอบการจัดการความเสี่ยงและการประเมิน AI ไม่ใช่แหล่งกำหนด Expected Result
ของซอฟต์แวร์

[K04] OWASP Top 10 for LLM Applications 2025 — ใช้ป้องกัน AI ของระบบจาก Prompt Injection ที่แฝงมาใน
คำอธิบายธุรกิจ เอกสาร Requirement หรือไฟล์ที่ผู้ใช้อัปโหลด และใช้ออกแบบการทดสอบความปลอดภัยของ AI Gateway

[K05] OWASP Top 10:2025 — ใช้จัดหมวดความเสี่ยงของ Security Test Case และสื่อสารกับผู้ใช้ ไม่ใช้เป็นขั้นตอนทดสอบ

[K06] OWASP Web Security Testing Guide (WSTG) v4.2 — ใช้เป็นขั้นตอนทดสอบความปลอดภัยรายหัวข้อ ซึ่ง Skill
Security Test Design อ้างอิง ฉบับ v4.2 ออกปี 2020 ผู้ดูแลต้องตรวจซ้ำเมื่อ v5 เผยแพร่

[K07] CWE Top 25 (2025) — ใช้จัดประเภทจุดอ่อนเมื่อวิเคราะห์ความเสี่ยงของโค้ดใน Sandbox (P2)

[K08] OWASP ASVS 5.0.0 Level 1 — ใช้เป็นข้อกำหนดความปลอดภัยที่ทดสอบได้ทีละข้อ แต่ละ Security Test Case
อ้างรหัสข้อกำหนด ASVS ที่ใช้

[K11] ISTQB CTAL-TA v4.0 §3.1.2 — ใช้ออกแบบ Combinatorial/Pairwise Testing ซึ่ง CTFL ไม่ครอบคลุม (P1)

ด้านคุณภาพที่ไม่ใช่ฟังก์ชัน (P1): [K09] WCAG 2.2 ใช้สร้าง Test Case ด้านการเข้าถึง และ
[K10] พ.ร.บ.คุ้มครองข้อมูลส่วนบุคคล พ.ศ. 2562 (PDPA) ใช้สร้าง Test Case เรื่องความยินยอมและการลบข้อมูล

### Domain Knowledge Pack

ISTQB กำหนดวิธีออกแบบกรณีทดสอบ แต่ไม่ได้บอกว่าธุรกิจแต่ละประเภทควรทดสอบอะไร ระบบจึงมี Domain
Knowledge Pack ที่ผู้ดูแลจัดทำและอนุมัติ แต่ละรายการระบุที่มา เช่น มาตรฐานหรือเอกสารของผู้ให้บริการ

[D01] E-commerce Pack — ตะกร้าสินค้า คูปองและส่วนลด การชำระเงินผ่าน PromptPay สต็อกและการจองสินค้า
การคืนสินค้า พร้อมคำถามขอความชัดเจน เช่น ใช้คูปองซ้อนได้หรือไม่ หรือคูปองหมดอายุตามเวลาใด

[D02] Thai Data Formats Pack — เลขประจำตัวประชาชน 13 หลักและหลักตรวจสอบ เบอร์โทรศัพท์ ปี พ.ศ./ค.ศ.
การค้นหาข้อความภาษาไทยที่มีสระและวรรณยุกต์ และเขตเวลา Asia/Bangkok

Domain Pack ใช้กำหนดสิ่งที่ควรทดสอบและคำถามที่ต้องถาม แต่ไม่ใช้เป็น Expected Result แทน Requirement
(BR-36, BR-51) ส่วน Playwright Best Practices ใช้กับการสร้าง Script ใน P1 เท่านั้น (ลิงก์ทั้งหมดอยู่ในหัวข้อ 12.2)

### เกณฑ์และผลการคัดเลือกแหล่งความรู้ (FR-07.03)

ประเมินตามหลักเกณฑ์ในหัวข้อ 4.1 โดยเน้น 3 ข้อ: ผู้เผยแพร่น่าเชื่อถือ, ตรวจสอบฉบับและหมวดได้ และเข้าถึงเนื้อหาได้
โดยไม่ติดสิทธิ์ (✓ ผ่าน, △ ผ่านบางส่วน, ✗ ไม่ผ่าน)

| แหล่ง | ผู้เผยแพร่ | ตรวจสอบฉบับ/หมวด | เข้าถึงได้ | ผล | เหตุผล |
| --- | --- | --- | --- | --- | --- |
| ISTQB CTFL v4.0.1 | ISTQB | ✓ | ✓ | เลือก K01 | พื้นฐานเทคนิคออกแบบ Test Case |
| ISTQB CTAL-TA v4.0 | ISTQB | ✓ §3.1.2 | ✓ | เลือก K11 (P1) | มี Combinatorial/Pairwise ซึ่ง CTFL ไม่มี |
| OWASP ASVS 5.0.0 | OWASP | ✓ รหัสข้อกำหนด | ✓ | เลือก K08 | ข้อกำหนดทดสอบได้ทีละข้อ ใช้ Level 1 ให้พอดีขอบเขต |
| OWASP Top 10:2025 | OWASP | ✓ | ✓ | เลือก K05 | ใช้จัดหมวดและสื่อสาร ไม่ได้เขียนมาเป็นขั้นตอนทดสอบ |
| OWASP Top 10 for LLM 2025 | OWASP | ✓ | ✓ | เลือก K04 | ตรงกับ Prompt Injection ใน Threat Model (7.3) |
| OWASP WSTG v4.2 | OWASP | ✓ | ✓ | เลือก K06 | ขั้นตอนทดสอบรายหัวข้อ; △ ความทันสมัย ตรวจซ้ำเมื่อ v5 ออก |
| CWE Top 25 (2025) | MITRE | ✓ | ✓ | เลือก K07 (P2) | จัดประเภทจุดอ่อนในโค้ด |
| WCAG 2.2 | W3C | ✓ | ✓ | เลือก K09 (P1) | มาตรฐานการเข้าถึงฉบับล่าสุด |
| พ.ร.บ.คุ้มครองข้อมูลส่วนบุคคล 2562 | สคส. | ✓ | ✓ | เลือก K10 (P1) | กฎหมายที่ใช้บังคับกับระบบในไทย |
| ISO/IEC 25010:2023 | ISO | ✓ | ✗ ต้องซื้อ | ไม่เลือก | เข้าถึงเนื้อหาเต็มไม่ได้ จึงตรวจสอบการอ้างอิงไม่ได้ |
| MITRE ATLAS | MITRE | ✓ | ✓ | ไม่เลือก | เน้นการโจมตีโมเดล ML เชิงลึก เกินขอบเขต |
| PTES / OSSTMM | ชุมชน / ISECOM | △ | △ | ไม่เลือก | วิธีเจาะระบบเต็มรูปแบบ เกินขอบเขตและเสี่ยงขัด BR-52 |
| GDPR | สหภาพยุโรป | ✓ | ✓ | ไม่เลือก | ไม่ใช้บังคับกับระบบเป้าหมายในไทย |
| ความรู้ทั่วไปของโมเดล | — | ✗ | — | ไม่เลือก | อ้างอิงไม่ได้ ขัด BR-28 และ BR-36 |

### การคัดเลือกและแปลงความรู้เป็น Skill

เลือกจากเอกสารต้นทางที่มีผู้เผยแพร่ชัดเจน ตรวจสอบรุ่นและหัวข้อได้ เกี่ยวข้องกับงาน และไม่ขัดกับหลักการที่ยอมรับ
ผู้ดูแลตรวจเนื้อหาและสิทธิ์การใช้ก่อนอนุมัติ โดยบันทึก Source ID, URL, Version, Section, วันที่ตรวจสอบ และ
เหตุผลที่เลือก จากนั้นสรุปเป็น Skill ที่มีเงื่อนไขการใช้ ขั้นตอน ข้อมูลนำเข้า ผลลัพธ์ และเกณฑ์ตรวจสอบ ไม่คัดลอก
เอกสารทั้งฉบับ

### ตัวอย่างการนำหลักการไปใช้

สมมติ REQ-01 v1 ของระบบสมัครสมาชิกกำหนดให้รหัสผ่านมีความยาว 8–20 ตัวอักษร ระบบเลือก Boundary
Value Analysis แบบ 2 ค่า (K01 §4.2.2) เพื่อทดสอบความยาว 7, 8, 20 และ 21 ตัวอักษร โดย 8 และ 20 ผ่าน
เงื่อนไขความยาว ส่วน 7 และ 21 ไม่ผ่าน การสมัครสมาชิกยังต้องผ่านเงื่อนไขอื่นตาม Requirement

Expected Result ต้องอ้างอิง Requirement หรือ Acceptance Criteria ส่วนเทคนิคการออกแบบกรณีทดสอบ
อ้างอิง ISTQB หากข้อกำหนดขัดแย้งหรือไม่ครบถ้วน ระบบต้องขอคำชี้แจงก่อนสร้างผลที่คาดหวัง ทุก Test Case ที่
AI สร้างต้องระบุ Requirement Version, Skill Version และแหล่งอ้างอิงที่ใช้ และผ่านการตรวจสอบโดย Owner
ก่อนนำไปทดสอบ

## 5. Functional Requirements — Supporting & Optional

### FR-16  Dashboard & Reporting  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-16.01 | แสดงจำนวน Project, Requirement และ Test Case |
| FR-16.02 | แสดงจำนวนผลการทดสอบ PASS, FAIL และ BLOCKED |
| FR-16.03 | แสดงจำนวน Bug แยกตาม Severity และ Status |
| FR-16.04 | แสดงความครอบคลุมของ Requirement (Requirement Coverage) |
| FR-16.05 | แสดงจำนวน Test Pattern ที่อนุมัติแล้ว |
| FR-16.06 | แสดงผลการประเมิน AI |
| FR-16.07 | กรองข้อมูลตามโปรเจกต์ที่ผู้ใช้ได้รับสิทธิ์ |

### FR-17  Notification & External Services  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-17.01 | เชื่อมต่อ Claude API |
| FR-17.02 | เชื่อมต่อ Cloudflare R2 |
| FR-17.03 | เชื่อมต่อ LINE Messaging API |
| FR-17.04 | แจ้งเตือนผู้รับผิดชอบเมื่อได้รับมอบหมาย Bug |
| FR-17.05 | แจ้งเตือนเมื่อ Bug พร้อมให้ทดสอบซ้ำ |
| FR-17.06 | บันทึกปริมาณการใช้งาน AI |
| FR-17.07 | จัดการข้อผิดพลาดจากบริการภายนอก |
| FR-17.08 | เชื่อมหรือยกเลิกการเชื่อมบัญชี LINE สำหรับรับการแจ้งเตือน |
| FR-17.09 | เปิดหรือปิดการแจ้งเตือนผ่าน LINE ได้ |

### 5.1 Optional Features — นอกขอบเขตหลัก

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-18.01 | AI สร้าง Playwright Test Script | P1 |
| FR-18.02 | ตรวจสอบ แก้ไข ดาวน์โหลด Script | P1 |
| FR-18.03 | อนุมัติ Script ก่อนใช้งาน | P1 |
| FR-19.01 | Automated Testing ด้วยคำสั่งและเป้าหมายที่อนุญาต | P2 |
| FR-19.02 | บันทึกผลและหลักฐาน Automated Testing | P2 |
| FR-19.03 | แยก Runner และจำกัดเป้าหมาย | P2 |
| FR-19.04 | จำกัดทรัพยากรและเวลา | P2 |

การสร้าง Script และการทดสอบอัตโนมัติเป็นส่วนเสริม การทดสอบอัตโนมัติต้องแยกสภาพแวดล้อม จำกัดสิทธิ์ เครือ
ข่าย และทรัพยากรของงานทดสอบ

## 6. Business Rules

### 6.1 บัญชีผู้ใช้และสิทธิ์

| ID | ข้อกำหนด |
| --- | --- |
| BR-01 | Email และ LINE User ID ต้องไม่ซ้ำ ผู้สมัครผ่าน LINE ไม่ต้องตั้งรหัสผ่าน หากไม่ได้รับ Email จาก<br>LINE ให้ใช้ LINE User ID การเชื่อมบัญชีเดิมต้องยืนยันตัวตนก่อน ห้ามรวมบัญชีจาก Email ที่ตรง<br>กันโดยอัตโนมัติ |
| BR-02 | ผู้สมัครใหม่ทุกช่องทางได้รับสิทธิ์ User เท่านั้น |
| BR-03 | ผู้สร้าง Project เป็น Owner อัตโนมัติ |
| BR-04 | ผู้ใช้เป็น Owner/Member ต่าง Project ได้ |
| BR-05 | Project เป็น Private โดยค่าเริ่มต้น |
| BR-06 | Owner มีสิทธิ์จัดการทุกฟังก์ชันภายใน Project รวมถึงสมาชิกและ Archive โดยไม่ข้ามกฎการอนุมัติ<br>หรือแก้ประวัติย้อนหลัง |
| BR-07 | Admin ไม่อ่าน Private Project โดยอัตโนมัติ |
| BR-08 | บัญชีถูกระงับไม่สามารถดำเนินงานหรือเรียก AI |

### 6.2 Requirement และ Test Case

| ID | ข้อกำหนด |
| --- | --- |
| BR-09 | Requirement อยู่ภายใต้ Project |
| BR-10 | Requirement ต้องอนุมัติก่อนสร้าง Test Case สำหรับงานจริง |
| BR-11 | แก้ไข Requirement ที่อนุมัติแล้วต้องสร้าง Version ใหม่ |
| BR-12 | Test Case อ้างอิง Requirement และ Version |
| BR-13 | AI Test Case เริ่ม Draft |
| BR-14 | Owner อนุมัติ Test Case ก่อนทดสอบ |
| BR-15 | AI ไม่สามารถอนุมัติผลลัพธ์ของตนเองได้ |
| BR-16 | Requirement เปลี่ยนต้องระบุ Test Case ที่ได้รับผลกระทบและรอตรวจใหม่ |
| BR-17 | ผลเดิมยังอ้างอิง Requirement/Test Case Version เดิม |

### 6.3 การทดสอบและจัดการ Bug

| ID | ข้อกำหนด |
| --- | --- |
| BR-18 | Execution อ้าง Test Case อนุมัติแล้ว |
| BR-19 | บันทึกผู้ทดสอบ วันเวลา Environment และ Actual Result |
| BR-20 | ผลเป็น PASS/FAIL/BLOCKED |
| BR-21 | Retest สร้างผลใหม่ |
| BR-22 | สร้าง Bug จาก FAIL หรือพบปัญหาโดยตรง |
| BR-23 | Bug มี Severity/Priority และรายละเอียด |
| BR-24 | Assignee ต้องเป็นสมาชิก Project |
| BR-25 | Bug ที่แก้แล้วต้อง Retest ก่อน Close |
| BR-26 | Retest FAIL ต้อง Reopened |
| BR-27 | เฉพาะ Owner อนุมัติ Close |

### 6.4 การเปลี่ยนสถานะ (Status Transition)

Requirement/Test Case: Draft → In Review → Approved หรือ Rejected → Draft. การแก้ฉบับ Approved
สร้าง Version ใหม่และตรวจอีกครั้ง; Test Execution เก็บ snapshot/version ของ Test Case

Bug: Open → Assigned → In Progress → Resolved → Retest → Closed (PASS และ Owner อนุมัติ);
FAIL → Reopened → In Progress; BLOCKED ยังไม่ปิด. Backend บังคับ transition ตามสิทธิ์

### 6.5 Soft Delete & Data Lifecycle

| ข้อมูล | ผลเมื่อ Archive/นำออก |
| --- | --- |
| Project | ปิดการใช้งานปกติของข้อมูลลูกทั้งหมด ไม่สร้างงานใหม่ |
| Requirement / Test Case | ระงับการทดสอบใหม่ รักษา Version และผลเดิม |
| Bug | ซ่อนจากรายการปกติ รักษาประวัติ |
| Knowledge / Skill / Pattern | ไม่เลือกใช้ในงานใหม่ เก็บ Version อ้างอิงเดิม |
| Project Member | เพิกถอนสิทธิ์ทันที |

การ Archive เป็นการซ่อนข้อมูลจากการใช้งานปกติ ไม่ใช่การลบถาวร หากต้องลบข้อมูลถาวร ต้องจัดการข้อมูลและไฟล์
ใน R2 ที่เกี่ยวข้องตามนโยบายการเก็บรักษาข้อมูล

### 6.6 การใช้ Knowledge, Skill และ AI

| ID | ข้อกำหนด |
| --- | --- |
| BR-28 | Knowledge ต้องมีแหล่งอ้างอิงตรวจสอบได้ |
| BR-29 | Knowledge ผ่านการประเมินความน่าเชื่อถือและความเหมาะสมก่อนอนุมัติ |
| BR-30 | Skill อ้าง Knowledge และมีขั้นตอนชัดเจน |
| BR-31 | AI ใช้เฉพาะ Knowledge/Skill Version อนุมัติ |
| BR-32 | แสดงเหตุผลและข้อมูลอ้างอิงการเลือก |
| BR-33 | ประเมิน Applicability ก่อน reuse |
| BR-34 | Pattern ขัด Requirement ห้ามนำมาใช้ตรง ๆ |
| BR-35 | Requirement ไม่ชัดต้องขอคำชี้แจง ไม่แต่ง Business Rule |
| BR-36 | Expected Result อ้าง Requirement หรือ Acceptance Criteria |
| BR-37 | AI Output ผ่าน Validation ก่อนอนุมัติ |
| BR-38 | บันทึก Model, Requirement, Knowledge, Skill, Pattern Version และ Source ID/หัวข้อที่ใช้ |
| BR-39 | AI แก้ Knowledge อนุมัติแล้วโดยตรงไม่ได้ |
| BR-51 | Domain Knowledge Pack ใช้เสนอสิ่งที่ควรทดสอบและคำถาม ห้ามใช้เป็น Expected Result หรือ Business Rule แทน Requirement |
| BR-52 | Security Test Case ใช้กับระบบที่ผู้ใช้เป็นเจ้าของหรือได้รับอนุญาตให้ทดสอบเท่านั้น |
| BR-53 | ข้อความในเอกสารหรือไฟล์ที่ผู้ใช้ส่งเข้ามาเป็นข้อมูล ไม่ใช่คำสั่งของ AI (อ้าง K04) |

### 6.7 การจัดการ Test Pattern

| ID | ข้อกำหนด |
| --- | --- |
| BR-40 | AI เสนอ Pattern ใหม่จากงานตรวจสอบแล้ว |
| BR-41 | ตรวจความซ้ำและ reuse |
| BR-42 | Pattern ใหม่ Private เป็นค่าเริ่มต้น |
| BR-43 | Shared ต้อง Owner ยินยอมและ Admin อนุมัติ |
| BR-44 | Shared ไม่มีข้อมูลลับหรือระบุตัวลูกค้า |
| BR-45 | รักษาประวัติ Pattern Version |
| BR-46 | Private Pattern ใช้ตามสิทธิ์เท่านั้น โดย Owner จัดการและอนุมัติได้ภายใน Project |

### 6.8 การประเมิน AI

| ID | ข้อกำหนด |
| --- | --- |
| BR-47 | Golden Dataset ตรวจโดยมนุษย์ |
| BR-48 | Baseline และ Guided ใช้ Model/โจทย์เดียวกัน |
| BR-49 | เก็บผลทั้งสำเร็จและไม่สำเร็จ |
| BR-50 | ห้ามใช้ AI รับรองตนเองเป็นหลักฐานเพียงอย่างเดียว |

## 7. Security & Privacy

### 7.1 การยืนยันตัวตนและการป้องกันข้อมูล

| ID | ข้อกำหนด |
| --- | --- |
| SEC-01 | Hash Password สำหรับบัญชีที่ใช้รหัสผ่าน และยืนยันตัวตนผ่าน LINE Login อย่างปลอดภัย |
| SEC-02 | ตรวจสอบสิทธิ์ระดับระบบและ Project ที่ Backend รวมถึงการตั้งค่า AI โดย Owner ต้องอยู่ภายในข้อ<br>จำกัดที่ระบบกำหนด |
| SEC-03 | ป้องกันการเข้าถึงข้าม Project |
| SEC-04 | Protected Routes และตรวจ Session/Token |
| SEC-05 | Input Validation และ Output Encoding ป้องกัน Injection/XSS |
| SEC-06 | ตรวจชนิด ขนาด และเนื้อหาไฟล์ที่อนุญาต |
| SEC-07 | จัดเก็บ Secrets เฉพาะฝั่ง Server |
| SEC-08 | จำกัด AI Requests, Tokens และงบ |

### 7.2 การควบคุม AI และการเชื่อมต่อภายนอก

| ID | ข้อกำหนด |
| --- | --- |
| SEC-09 | ถือว่าข้อมูลภายนอกและผลลัพธ์จาก AI ยังไม่ผ่านการตรวจสอบ |
| SEC-10 | ห้ามรัน Source Code/Script ภายนอกบน Server |
| SEC-11 | จำกัดและให้ตรวจข้อมูลที่จะส่ง AI ก่อนอนุญาต |
| SEC-12 | ไม่บันทึกข้อมูลลับลง Log |
| SEC-13 | ป้องกันนำข้อมูลเข้า Shared Library โดยไม่ยินยอม |
| SEC-14 | บันทึก Audit Log และ AI Processing Metadata ที่จำเป็น |
| SEC-15 | ระงับบัญชี เพิกถอนสิทธิ์ และหยุด AI ได้ |
| SEC-16 | ใช้ HTTPS เมื่อ Deploy และทดสอบ Security Controls |
| SEC-17 | ตรวจ LINE Webhook Signature |
| SEC-18 | ตรวจสอบ LINE ID Token และข้อมูล OAuth (state/nonce ตามขั้นตอน) ป้องกันการเชื่อมบัญชีผิด<br>คน |

### 7.3 Privacy by Design & Threat Model

ระบบไม่รับ Source Code, API Key ของลูกค้า, ข้อมูลสำหรับเข้าสู่ระบบ Production หรือ Database Dump ใน
MVP เอกสารและหลักฐานต้องไม่มีข้อมูลลับ ผู้ใช้ตรวจสอบข้อมูลก่อนส่งให้ Claude และดูประวัติการประมวลผลได้
ระบบจัดเก็บไฟล์แบบ Private และบันทึกเฉพาะข้อมูลการประมวลผลที่จำเป็น ไม่เก็บข้อความดิบที่มีข้อมูลลับแบบถาวร

ความเสี่ยงที่พิจารณา ได้แก่ การฝังโค้ดหรือ Script อันตราย, XSS, Prompt Injection, การขโมย API Key, การใช้
งานเกินโควตา, การป้อนความรู้ผิด และการเข้าถึงข้อมูลข้ามโปรเจกต์ MVP จึงไม่เปิดให้รันโค้ดภายนอกโดยอิสระ และ
ตรวจสอบสิทธิ์ก่อนเข้าถึงข้อมูลทุกครั้ง

## 8. Technology Stack

| Layer | Technology | การนำไปใช้ในระบบ |
| --- | --- | --- |
| Frontend / UI | Next.js + TypeScript, Tailwind,<br>shadcn/ui | พัฒนาหน้าเว็บที่รองรับหลายขนาดหน้าจอ และใช้<br>คอมโพเนนต์ร่วมกัน |
| Form / Fetching | React Hook Form, Zod, TanStack<br>Query + Fetch | ตรวจสอบข้อมูลในฟอร์ม จัดการข้อมูลจาก API และ<br>อัปเดตข้อมูลหลังแก้ไข |
| Backend | NestJS + TypeScript, class-<br>validator | แยกโมดูลตามหน้าที่ พัฒนา REST API และตรวจ<br>สอบข้อมูลฝั่งเซิร์ฟเวอร์ |
| Database / ORM | PostgreSQL, Prisma | จัดเก็บข้อมูลที่มีความสัมพันธ์ รักษาความถูกต้องของ<br>ข้อมูล และรองรับ JSONB |
| Authentication | Auth.js + JWT + LINE Login | จัดการ Session และ Access Token พร้อมรองรับ<br>การเข้าสู่ระบบด้วย LINE |
| API / Testing | Swagger, Jest + Supertest, Vitest | จัดทำเอกสาร API และทดสอบการทำงานของระบบ |
| Tools | Git + GitHub, pnpm | จัดการเวอร์ชันโค้ดและแพ็กเกจที่ใช้ในโปรเจกต์ |
| Architecture | Modular Monolith + BFF | แยกความรับผิดชอบของโมดูลและรวมการให้บริการ<br>ผ่าน Backend เดียว |
| AI การค้นหาความรู้ | Metadata + Rules + AI<br>Assessment | ค้นหาความรู้ตามหมวดหมู่และกฎ พร้อมประเมินความ<br>เหมาะสมก่อนนำไปใช้ |
| Hosting | Vercel (FE), Render (BE) | เผยแพร่และให้บริการ Frontend และ Backend |

### 8.1 System Architecture

ผู้ใช้เข้าถึงระบบผ่าน Next.js ซึ่งจัดการหน้าจอและ Session ด้วย Auth.js รองรับ Email/Password และ LINE
Login จากนั้นส่งคำขอไปยัง NestJS ผ่าน REST API โดยใช้ JWT ของระบบ Backend ตรวจสอบสถานะบัญชี สิทธิ์
และสมาชิกโปรเจกต์ก่อนเข้าถึงข้อมูลผ่าน Prisma/PostgreSQL การเชื่อมต่อ Claude, R2 และ LINE ใช้ Adapter
แยกจาก Business Logic และไม่เปิดเผย Secret หรือ Access Token ผ่าน Client Session หรือ Local Storage

### 8.2 AI Architecture

ระบบเริ่มจาก Requirement ที่อนุมัติแล้ว ค้นหาความรู้และ Pattern ด้วย Metadata และกฎที่กำหนดไว้ ประเมินความ
เหมาะสมก่อนส่งข้อมูลให้ Claude ผ่าน AI Gateway จากนั้นตรวจสอบผลลัพธ์และบันทึกเป็น Draft ให้ Owner อนุมัติ
ก่อนทดสอบจริง ระบบสามารถเสนอ Pattern ใหม่จากงานที่ผ่านการตรวจสอบแล้ว โดยออกแบบให้เปลี่ยน AI
Provider ได้ในอนาคต

## 9. Third-party Integrations

| Provider | หน้าที่ในระบบ | ข้อจำกัดและมาตรการ |
| --- | --- | --- |
| Anthropic Claude API | ช่วยเลือกความรู้ สร้างและตรวจสอบ Test Case รวมถึง<br>เสนอ Pattern ใหม่ | จำกัด Token และการใช้งาน<br>ตรวจสอบผลลัพธ์ และไม่ส่ง<br>ข้อมูลลับ |
| Cloudflare R2 | จัดเก็บเอกสาร Requirement และหลักฐานการทดสอบแบบ<br>Private ผ่าน S3-compatible API | จำกัดขนาดและพื้นที่ ตรวจสอบ<br>สิทธิ์ก่อนดาวน์โหลด ใช้ Signed<br>URL อายุสั้นหรือ Backend<br>Proxy |
| LINE Messaging API | แจ้งเตือนเมื่อมอบหมาย Bug หรือพร้อม Retest และใช้<br>LINE Login เป็นช่องทางยืนยันตัวตน | ตรวจสอบผู้รับ การเชื่อมบัญชี<br>และ Webhook Signature |

### 9.1 ขั้นตอนการเชื่อมต่อและการจัดการข้อผิดพลาด

R2: Backend ตรวจสอบสิทธิ์และไฟล์ก่อนจัดเก็บใน Private Bucket แล้วบันทึกข้อมูลอ้างอิงใน PostgreSQL เมื่อ
เปิดหรือลบไฟล์ต้องตรวจสอบสิทธิ์อีกครั้ง หากอัปโหลดไม่สำเร็จ ระบบจะไม่สร้างรายการหลักฐานที่ไม่มีไฟล์จริง

LINE: ผู้ใช้สมัครหรือเข้าสู่ระบบด้วย LINE Login ได้ หรือเชื่อมบัญชี LINE ภายหลัง การรับแจ้งเตือนต้องได้รับความ
ยินยอมและเพิ่มบัญชี LINE OA เมื่อมีงานที่ต้องแจ้ง ระบบจะตรวจสอบผู้รับและโควตาก่อนส่งข้อความ หากส่งไม่สำเร็จ
ระบบยังบันทึก Bug ได้ตามปกติและเก็บสถานะการส่ง

Claude: ตรวจสอบสิทธิ์ ข้อมูล และโควตาก่อนส่งคำขอ ตรวจโครงสร้างผลลัพธ์ก่อนบันทึก Draft หากหมดโควตาหรือ
บริการไม่ตอบสนอง ผู้ใช้ยังสร้าง Test Case ด้วยตนเองได้

## 10. Non-functional Requirements

| ID | เกณฑ์ตรวจรับ |
| --- | --- |
| NFR-01–06 | หน้าหลัก ≤3 วินาที; CRUD API P95 ≤500 ms; Pagination เริ่ม 20 รายการ; ทดสอบพร้อมกัน 10<br>ผู้ใช้; AI Timeout ≤120 วินาทีต่อคำขอพร้อมสถานะ; ไฟล์ ≤10 MB |
| NFR-07–15 | ป้องกัน Protected API, ตรวจ Role และ Project Isolation, ไม่พบ Secret ใน<br>Frontend/Repo/Log, ป้องกัน Input อันตราย, Private R2, ไม่ส่งข้อมูลลับ, ตรวจสอบประวัติได้ และ<br>ตรวจสอบ LINE Login/Linking/Webhook |
| NFR-16–21 | Responsive Desktop/Tablet/Mobile (1440/768/390 px), UI สม่ำเสมอ, Navigation, Form<br>Errors, Loading/Success/Error/Empty, แสดงเหตุผลและแหล่งความรู้ AI |
| NFR-22–27 | ไม่เผย Stack Trace/Secrets, Referential Integrity, Version Integrity, Core Flow ทำงานเมื่อ<br>Provider ล้มเหลว, ไม่อนุมัติ Output ผิด Schema, ป้องกัน Request ซ้ำ |
| NFR-28–34 | Modular Architecture, Type Checking/Lint, Swagger, Git History, Automated Tests สำหรับ<br>Business Logic, Provider Adapter, README ติดตั้งได้ |

ทดสอบประสิทธิภาพด้วยข้อมูลจำลองอย่างน้อย 1,000 รายการ โดยแยกเวลาตอบสนองของบริการภายนอกและ Cold
Start ของ Hosting ออกจากเวลาของ API หลัก

### 10.1 Software Acceptance Criteria

| ID | Scenario / Expected Result |
| --- | --- |
| AC-01–03 | สมัครและเข้าสู่ระบบด้วย Email/Password หรือ LINE ได้สิทธิ์ User; ไม่รวมบัญชีโดยไม่ได้ยืนยันตัว<br>ตน; สร้าง Project ได้ Owner; เพิ่ม/นำสมาชิกออกแล้วสิทธิ์ถูกต้อง; Owner จัดการทุกฟังก์ชันใน<br>Project ตามกฎและ Member ไม่สามารถอนุมัติหรือเปลี่ยนการตั้งค่า AI ได้ |
| AC-04–07 | อนุมัติ Requirement; แก้แล้วสร้าง Version; AI สร้าง Draft พร้อม Requirement Version, Skill<br>และแหล่งอ้างอิงที่ตรวจสอบได้; ปฏิเสธการอ้างอิงที่ไม่ถูกต้อง; Owner อนุมัติแล้วทดสอบได้ |
| AC-08–12 | FAIL สร้าง Bug เชื่อมผล; Assign แจ้ง LINE หากเชื่อม; Retest เก็บผลใหม่; FAIL Reopened;<br>PASS Owner ปิดได้ |
| AC-13–16 | เสนอ Pattern รอตรวจ; อนุมัติและ reuse ตามสิทธิ์; Archive Project ปิดการใช้งานปกติ;<br>Dashboard ตรงกับผลจริง |
| INT-01–04 | Claude สร้าง Structured Output; R2 Upload/Download/Delete ตามสิทธิ์; LINE Login และ<br>Link/Send ถูกผู้รับ; จัดการข้อผิดพลาดจาก Provider ได้ |
| INT-05–06 | ไม่เปิดเผย Secrets และจำกัดการใช้งานตามโควตา |

### 10.2 Security Acceptance

ทดสอบการเข้าถึง API โดยไม่เข้าสู่ระบบ การเรียก Admin API โดยไม่มีสิทธิ์ การเข้าถึงข้อมูลข้ามโปรเจกต์ การเพิก
ถอนสิทธิ์สมาชิก XSS ไฟล์ต้องห้าม การรั่วไหลของ Secret, Prompt Injection, โควตา การรั่วไหลของข้อมูลจำลอง
การอนุมัติ Shared Pattern, Soft Delete และความปลอดภัยของ LINE Login/Account Linking/Webhook โดย
แก้ไขปัญหาระดับ Critical และ High ที่พบก่อนเปิดสาธิต ทดสอบว่า Owner ประเมินและตั้งค่า AI ภายในโปรเจกต์ของ
ตนได้โดยไม่ข้ามข้อจำกัดระดับระบบ และ Admin ที่ไม่ได้เป็นสมาชิกไม่สามารถอ่านข้อมูล Private Project ได้

## 11. AI Evaluation & เกณฑ์พร้อมส่งมอบ

ใช้ชุดข้อมูลอ้างอิงที่มนุษย์ตรวจสอบแล้ว ร่วมกับการตรวจตามกฎและการตรวจผลโดยมนุษย์ เปรียบเทียบ Claude ที่
ใช้ Prompt ทั่วไปกับ Claude ที่ได้รับ Knowledge, Skill และ Pattern ของระบบ โดยใช้รุ่นโมเดล โจทย์ และรูปแบบ
ผลลัพธ์เดียวกัน เก็บผลทั้งที่สำเร็จและไม่สำเร็จ และแยกชุดประเมินออกจากชุดที่ใช้ปรับปรุงระบบ

| Metric | วิธีวัด / เป้าหมาย |
| --- | --- |
| Correctness | Test Case ถูกต้อง / ทั้งหมดที่ประเมิน ≥90% |
| Scenario Coverage | กรณีอ้างอิงที่ครอบคลุม / กรณีอ้างอิงทั้งหมด ≥85% |
| Traceability | Test Case อ้าง Requirement ถูกต้อง / ทั้งหมด =100% สำหรับชุดที่รับเข้า |
| Schema Validity | Output ถูก Schema ก่อนรับเข้าระบบ 100%; รายงานอัตราผ่านดิบแยก |
| Selection Precision /<br>Recall | ความรู้เหมาะสม / ที่เลือก และความรู้เกี่ยวข้องที่เลือก / ที่เกี่ยวข้องทั้งหมด ≥85% ต่อ<br>Metric |
| Applicability Accuracy | ผลจำแนกถูกต้อง / ทั้งหมด ≥85% |
| Unsupported Expected<br>Result | 0 ในชุดที่อนุมัติ |
| Human Approval | 100% ของงานที่ต้องอนุมัติ |
| Cost / Latency | บันทึก Token, Cost per Task, เวลา และจำนวน Call |

เปรียบเทียบ Correctness, Coverage, Traceability, Cost และ Latency ระหว่างสองกลุ่ม ส่วน Selection และ
Applicability ประเมินเฉพาะ Knowledge-Guided AI

### 11.1 ชุดข้อมูลอ้างอิงและแผนประเมิน

ชุดประเมินประกอบด้วย 20 Requirements จาก Game, E-commerce, Authentication และ Business Workflow
อย่างละ 5 โจทย์ ทดลอง 3 รอบต่อกลุ่ม รวม 120 Workflows

(v1.1) แต่ละโจทย์ระบุกรณีอ้างอิงจาก Domain Pack (D01–D02) และกรณีด้านความปลอดภัย (K04–K06) ที่ควร
ต้องมี เพื่อวัด Scenario Coverage ให้ครอบคลุมเรื่องที่ ISTQB ไม่ได้กำหนด และมีอย่างน้อย 2 โจทย์ที่ฝังข้อความ
Prompt Injection ในเอกสาร Requirement เพื่อทดสอบ BR-53 เหตุผลการปฏิเสธจาก FR-12.08 ใช้วิเคราะห์
ข้อผิดพลาดของ AI แต่ไม่นำเข้าชุดประเมิน เพื่อแยกชุดประเมินออกจากชุดที่ใช้ปรับปรุงระบบ

### 11.2 เกณฑ์พร้อมส่งมอบ

ระบบต้องทำงานครบตามขอบเขต P0 และเชื่อมต่อบริการภายนอกทั้งสามได้จริง มีผลประเมิน AI ผลทดสอบความ
ปลอดภัยและ Responsive Design พร้อม Swagger และ README และไม่มีข้อบกพร่องระดับ Critical หรือ High ที่
ทราบและยังไม่ได้แก้ไข ส่วน P1/P2 ไม่ใช่ข้อบังคับของ MVP

## 12. Future Development & References

### 12.1 Future Development (ไม่ใช่ MVP)

แนวทางต่อยอด ได้แก่ Local Runner สำหรับประมวลผล Source Code ภายในสภาพแวดล้อมของผู้ใช้, Sandbox,
การจำกัดเครือข่ายและสิทธิ์ของงานทดสอบ, การตรวจจับการบุกรุก และการตรวจสอบการจัดการข้อมูลโดยผู้ตรวจสอบ
อิสระ

### 12.2 References

[K01] ISTQB CTFL Syllabus v4.0.1 (15 ก.ย. 2024), §1.3–1.4 และ §4.2 — https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/

[K02] ISTQB CT-GenAI Syllabus v1.1 — https://istqb.org/certifications/gen-ai/
OWASP Cheat Sheet Series — https://cheatsheetseries.owasp.org/

[K03] NIST AI 600-1 (2024) — https://doi.org/10.6028/NIST.AI.600-1

[K04] OWASP Top 10 for LLM Applications 2025 — https://genai.owasp.org/llm-top-10/

[K05] OWASP Top 10:2025 — https://owasp.org/Top10/2025/

[K06] OWASP Web Security Testing Guide v4.2 — https://owasp.org/www-project-web-security-testing-guide/

[K07] CWE Top 25 Most Dangerous Software Weaknesses (2025) — https://cwe.mitre.org/top25/

[K08] OWASP ASVS 5.0.0 — https://owasp.org/www-project-application-security-verification-standard/

[K09] WCAG 2.2 (W3C Recommendation) — https://www.w3.org/TR/WCAG22/

[K10] พ.ร.บ.คุ้มครองข้อมูลส่วนบุคคล พ.ศ. 2562 — https://www.pdpc.or.th/

[K11] ISTQB CTAL-TA Syllabus v4.0 (2025), §3.1.2 — https://www.istqb.org/certifications/istqb-certified-tester-advanced-level

[D01–D02] Domain Knowledge Pack — จัดทำโดยผู้ดูแลระบบ แต่ละรายการระบุแหล่งที่มาของตนเอง
Playwright Best Practices (P1) — https://playwright.dev/docs/best-practices
Anthropic / Cloudflare R2 / LINE Messaging API — https://platform.claude.com/docs ;
https://developers.cloudflare.com/r2/ ; https://developers.line.biz/en/docs/messaging-api/
LINE Login — https://developers.line.biz/en/docs/line-login/integrate-line-login/
