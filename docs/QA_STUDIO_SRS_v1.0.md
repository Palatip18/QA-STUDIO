DEVNEST SCHOOL  /  PERSONAL PROJECT

# QA STUDIO

Software Requirements Specification (SRS)

Knowledge-Guided AI Testing & Continuous Learning Platform

Version 1.2  |  8 ธันวาคม 2569

ผู้จัดทำ  พลาธิป ปะลาวัน

AI Driven Fullstack Bootcamp รุ่นที่ 3

สถานะ: ฉบับ 1.2 อนุมัติโดย Owner เมื่อ 8 ธ.ค. 2569 — Scope Freeze ของ Phase 1 มีผลตามหัวข้อ 13

### ประวัติการแก้ไข

| Version | วันที่ | รายการ |
| --- | --- | --- |
| 1.0 | 6 ธ.ค. 2569 | ฉบับเสนอขออนุมัติ |
| 1.1 | 8 ธ.ค. 2569 | เพิ่มแหล่งความรู้ด้านความปลอดภัย คุณภาพ และ Domain Knowledge Pack (K04–K11, D01–D02) พร้อมตารางเกณฑ์การคัดเลือก (FR-07.03); เพิ่ม Skill จาก ISTQB CTFL §4.3–4.5, §5.2 และ CTAL-TA §3.1.2; เพิ่ม FR-07.07–07.08, FR-08.06, FR-09.06, FR-12.08, BR-51–53 และขยายชุดประเมินในหัวข้อ 11.1 |
| 1.2 | 8 ธ.ค. 2569 | เปลี่ยนเป็น AI-First Workflow: เริ่มจากคำอธิบายธุรกิจโดยไม่ต้องสร้าง Project/Requirement ก่อน; เพิ่ม FR-20 AI Discovery, FR-21 Interactive Test Selection, FR-22 Requirement Builder (P0), FR-23 Static Source Code Analysis (P1), FR-24 Isolated Sandbox (P2); เพิ่มระดับความรู้ 5 ระดับ (FR-07.09–07.12), Learning Signals (FR-14.09–14.12), การประเมินแบบ Ablation (FR-15.07–15.10); ปรับ BR-03, BR-10, BR-36 และเพิ่ม BR-54–61; เพิ่ม SEC-19–24, หัวข้อ 1.6, 7.4, 8.3, AC-17–24 และแหล่งอ้างอิงด้านการออกแบบระบบ (R01–R07); บันทึกการตัดสินใจของ Owner (1.6) และเพิ่มแผนส่งมอบ 3 Phase กับ Scope Freeze (หัวข้อ 13) |

## Executive Summary

QA STUDIO เป็นเว็บแอปพลิเคชันที่ช่วยนักพัฒนาและผู้ทดสอบซอฟต์แวร์ออกแบบ Test Case ด้วย AI แบบ AI-First
ผู้ใช้เพียงอธิบายธุรกิจ ระบบ หรือสิ่งที่ต้องการทดสอบ โดยไม่ต้องสร้าง Project หรือ Requirement ก่อน AI วิเคราะห์
บริบท ฟีเจอร์ และความเสี่ยง ถามในจุดที่ข้อมูลไม่พอ แล้วเลือก Knowledge, Skill และ Pattern ที่ผ่านการตรวจสอบ
มาเสนอ Test Case ให้ผู้ใช้เลือก เพิ่ม แก้ไข หรือขอเพิ่ม จากนั้นช่วยสร้าง Requirement จากข้อมูลที่ผู้ใช้ยืนยัน โดยไม่
แต่ง Business Rule หรือ Expected Result ขึ้นเอง ทุกผลลัพธ์ต้องผ่านการอนุมัติก่อนนำไปทดสอบ ระบบรองรับการ
บันทึกผล การติดตาม Bug การเรียนรู้จากการใช้งานผ่านข้อเสนอที่ต้องอนุมัติ และการประเมินว่า Knowledge Base
กับ Skill Library ช่วยให้ AI ดีกว่า AI ทั่วไปหรือไม่ โดยรายงานผลตามจริงทั้งที่ผ่านและไม่ผ่าน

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
| 13 | แผนส่งมอบและ Scope Freeze | 21 |

## 1. Background, Objectives & Scope

### 1.1 ที่มาและปัญหา

ผู้จัดทำมีแนวคิดพัฒนา QA STUDIO เพื่อช่วยนักพัฒนาซอฟต์แวร์ออกแบบ Test Case และทำงานได้รวดเร็วขึ้น โดย
ใช้ Generative AI ช่วยวิเคราะห์ Requirement และเสนอกรณีทดสอบ ระบบนำหลักการและเทคนิคการทดสอบของ
ISTQB [K01, K02] มาจัดทำเป็น Knowledge Base และ Skill Library เพื่อกำกับการทำงานของ AI พร้อมให้ผู้ใช้
ตรวจสอบผลลัพธ์ก่อนนำไปใช้ นอกจากนี้ยังรองรับการบันทึกผลการทดสอบ การรายงาน Bug และการนำรูปแบบการ
ทดสอบที่ผ่านการอนุมัติกลับมาใช้

ในฉบับ 1.2 ปรับลำดับการทำงานให้เริ่มจากคำอธิบายของผู้ใช้ เพราะผู้ใช้จำนวนมากยังไม่มี Requirement ที่เป็นเอกสาร
การบังคับให้เขียน Requirement ก่อนทำให้เริ่มใช้งานยาก แต่หลักการเดิมยังคงอยู่ คือ Test Case ที่นำไปทดสอบจริงต้อง
อ้างอิง Requirement ที่อนุมัติแล้ว และ AI ต้องไม่แต่งกฎทางธุรกิจขึ้นเอง

### 1.2 วัตถุประสงค์

1) ช่วยนักพัฒนาและผู้ทดสอบซอฟต์แวร์ลดเวลาและภาระในการวิเคราะห์ Requirement และออกแบบ Test Case
ด้วย AI

2) ใช้หลักการและเทคนิคการทดสอบจาก ISTQB เป็นฐานความรู้สำหรับ AI และให้ผู้ใช้ตรวจสอบแหล่งอ้างอิงและ
ผลลัพธ์ก่อนนำไปใช้

3) จัดการ Requirement, Test Case, ผลการทดสอบ และ Bug Report ให้ตรวจสอบย้อนหลังได้ พร้อมจัดเก็บรูป
แบบการทดสอบที่อนุมัติแล้วเพื่อนำกลับมาใช้และประเมินคุณภาพของ AI

4) ให้ผู้ใช้เริ่มจากคำอธิบายธุรกิจหรือระบบได้ทันที โดย AI ช่วยค้นหาบริบท เสนอ Test Case และสร้าง Requirement
จากข้อมูลที่ผู้ใช้ยืนยัน

5) วัดด้วยการทดลองที่ทำซ้ำได้ว่า Knowledge Base และ Skill Library ช่วยเพิ่มความถูกต้องและความครอบคลุม
ของ Test Case เมื่อเทียบกับ AI ที่ไม่มีการกำกับหรือไม่

### 1.3 In Scope / Out of Scope

| ระดับ | ขอบเขต |
| --- | --- |
| P0 — MVP | AI-First Workflow (AI Discovery, Interactive Test Selection, Requirement Builder),<br>การจัดการผู้ใช้และโปรเจกต์ (รวม Draft Project อัตโนมัติ), Requirement และ Version, Test<br>Case, การทดสอบด้วยตนเอง, Bug และ Dashboard; Knowledge Base 5 ระดับ, Skill Library,<br>Knowledge Selection, Test Pattern, Applicability, AI Generation/Validation; การเก็บ<br>Learning Signals และข้อเสนอปรับปรุงจากการเลือก/แก้ไข/ปฏิเสธ; AI Evaluation (Baseline<br>เทียบ Full แล้วขยายเป็น Ablation); Claude, R2, LINE และความปลอดภัยพื้นฐาน |
| P1 — Optional | Static Source Code Analysis (JavaScript/TypeScript, ไม่รัน Code), Pairwise Testing,<br>AI Playwright Script Generation, ข้อเสนอปรับปรุงจากผลการทดสอบและ Bug History,<br>ชุดความรู้ด้านการเข้าถึงและ PDPA |
| P2 — Optional | Isolated Sandbox: Design Study และ Proof of Concept ในบัญชีคลาวด์ที่แยกจาก Production;<br>ส่งมอบเป็นเอกสารและผลทดสอบ Gate (หัวข้อ 7.4); การเปิดให้ผู้ใช้รัน Automated Testing (FR-19) ทำหลัง<br>ผ่าน Gate และถือเป็นงานหลัง MVP |
| Future — นอกขอบเขต MVP | Local Runner, Static Analysis ภาษาอื่น, การตรวจสอบความปลอดภัยขั้นสูง และการ<br>รองรับ AI หลาย Provider |

MVP (P0) รองรับการทดสอบด้วยข้อมูลจำลองหรือข้อมูลสาธารณะที่ได้รับอนุญาต ไม่รับ Source Code และไม่รัน Script
ที่ส่งมาจากภายนอก P1 รับ Source Code เพื่อวิเคราะห์แบบ Static เท่านั้น ส่วนการรัน Code ทำได้เฉพาะใน Sandbox
ของ P2 หลังผ่าน Gate ระบบจึงยังไม่รองรับการประมวลผลข้อมูลลับขององค์กร

ระดับ P0/P1/P2 บอกความสำคัญ ส่วนลำดับการส่งมอบแบ่งเป็น 3 Phase ตามหัวข้อ 13: Phase 1 ส่งมอบแกนของ P0 ตาม
Scope Freeze ภายใน 28 ธ.ค. 2569 และ P0 ส่วนที่เหลือส่งใน Phase 2

### 1.4 Workflow หลัก (AI-First)

1. ผู้ใช้อธิบายธุรกิจ ระบบ หรือสิ่งที่ต้องการทดสอบ (ไม่ต้องสร้าง Project ก่อน ระบบสร้าง Draft Project ให้)
2. AI Discovery สรุปบริบท ฟีเจอร์ และความเสี่ยง แยกข้อเท็จจริงกับสมมติฐาน และถามในจุดที่ข้อมูลไม่พอ
3. ผู้ใช้ยืนยัน แก้ไข หรือปฏิเสธแต่ละข้อ ข้อที่ยืนยันกลายเป็น Confirmed Fact
4. AI เลือก Knowledge, Skill และ Pattern ที่เหมาะสม แล้วเสนอ Test Case Candidate พร้อมเหตุผลและแหล่งอ้างอิง
5. ผู้ใช้เลือก เพิ่ม ลบ แก้ไข หรือขอให้ AI คิดเพิ่ม แล้วยืนยันรายการ
6. Requirement Builder สร้าง Draft Requirement, Business Rules และ Acceptance Criteria จาก Confirmed Fact
7. Owner อนุมัติ Requirement แล้วระบบแปลง Candidate เป็น Draft Test Case ที่ผูกกับ Requirement Version
8. Validation → Owner อนุมัติ Test Case → ทดสอบด้วยตนเอง → บันทึกผล → Bug / Retest / Close
9. ระบบเก็บ Learning Signals และเสนอปรับ Knowledge และ Pattern ซึ่งต้องผ่านการอนุมัติก่อนใช้

เส้นทางเดิมยังใช้ได้: ผู้ใช้ที่มี Requirement อยู่แล้วสร้าง Project และ Requirement เอง แล้วให้ AI สร้าง Test Case
จาก Requirement ที่อนุมัติ (เริ่มที่ขั้นที่ 7)

### 1.5 คำศัพท์หลัก

| คำ | ความหมาย |
| --- | --- |
| Discovery Session | รอบการทำงานตั้งแต่ผู้ใช้อธิบายธุรกิจจนยืนยันรายการ Test Case บันทึก input, Fact, สมมติฐาน, การ<br>เลือก และ Version ของความรู้ที่ใช้ |
| Confirmed Fact | ข้อเท็จจริงที่ผู้ใช้ให้มาหรือยืนยันแล้ว พร้อมผู้ยืนยันและเวลา เป็นที่มาเดียวที่ใช้สร้าง Business Rule |
| Assumption | ข้อสรุปของ AI หรือ Code Fact ที่ผู้ใช้ยังไม่ยืนยัน ใช้ตั้งคำถามได้ แต่ใช้เป็นกฎไม่ได้ |
| Test Case Candidate | ข้อเสนอ Test Case ในขั้น Discovery ยังไม่ผูก Requirement จึงยังอนุมัติหรือทดสอบไม่ได้ |
| Draft Project | Project ที่ระบบสร้างให้อัตโนมัติเมื่อเริ่ม Discovery ผู้เริ่มเป็น Owner |
| Knowledge Tier | ระดับของความรู้: General, Domain, Feature, Project และ Verified Test Pattern |
| Learning Signal | การกระทำของผู้ใช้และผลการทดสอบที่ระบบเก็บไว้วิเคราะห์ เช่น เลือก แก้ไข ปฏิเสธ PASS/FAIL |
| Code Fact | ข้อมูลที่สกัดจาก Source Code แบบ Static พร้อมไฟล์และบรรทัดที่มา มีสถานะเป็น Assumption |

### 1.6 การประเมินขอบเขตและการตัดสินใจของ Owner

| ประเด็น | ข้อเสนอ | เหตุผล |
| --- | --- | --- |
| AI-First Workflow | P0 | เป็นคุณค่าหลักของระบบ ใช้ส่วนประกอบเดิม (Knowledge, Skill, Pattern, Validation) เพิ่มเพียง<br>Discovery, Selection และ Requirement Builder |
| Knowledge 5 ระดับ | P0 (Feature Knowledge เริ่มจากที่ Admin สร้าง) | ใช้โครงสร้างข้อมูลเดียวกันแยกด้วย Tier และ Scope; การให้ AI ร่าง Domain/Feature<br>Knowledge ใหม่ยังต้องผ่าน Admin จึงไม่เพิ่มความเสี่ยง |
| Static Source Code Analysis | P1 (เริ่ม JavaScript/TypeScript) | ต้องมี Parser, Secret Scanning, การตรวจไฟล์บีบอัด และ Worker แยก เพิ่มงานและพื้นผิวการ<br>โจมตีมาก ทำหลัง P0 เสถียรจึงคุ้มกว่า; ไม่รัน Code จึงไม่ต้องรอ Sandbox |
| Isolated Sandbox | P2 = Design Study + PoC; ไม่เปิดให้ผู้ใช้จนผ่าน Gate | การรัน Code ที่ไม่น่าเชื่อถือมีความเสี่ยงสูงสุดของระบบ ต้องใช้โครงสร้างพื้นฐานแยกและมีค่า<br>ใช้จ่ายต่อเนื่อง ไม่เหมาะกับกรอบเวลา MVP ของผู้พัฒนาคนเดียว (รายละเอียดหัวข้อ 7.4) |
| Continuous Learning | P0 สำหรับการเลือก/แก้ไข/ปฏิเสธ; P1 สำหรับผลทดสอบและ Bug History | สัญญาณจากการเลือกเกิดทันทีและมีปริมาณพอ ส่วนผลทดสอบต้องสะสมนานจึงจะสรุปได้ |
| AI Evaluation | Phase 1: Baseline เทียบ Full; Phase 2: Ablation 4 กลุ่ม | เป็นหลักฐานที่วัดคุณค่าของ Knowledge Base; Baseline เทียบ Full ตอบคำถามหลักได้ในเวลาและ<br>งบของโปรเจกต์จบ ส่วน Ablation แยกผลของแต่ละส่วนสำหรับ Portfolio |

การตัดสินใจของ Owner (8 ธ.ค. 2569): (1) Static Code Analysis เป็น P1 (2) Sandbox เป็น P2 เฉพาะ Design Study
และ PoC ยังไม่เปิดให้ผู้ใช้ (3) AI Evaluation ของโปรเจกต์จบใช้ Baseline เทียบ Full โดยลดจำนวนรอบให้เหมาะกับเวลา
และงบ (หัวข้อ 11.1) (4) Draft Project ที่ไม่ใช้งาน 30 วันถูก Archive โดยไม่ลบถาวร (BR-61) (5) ผู้ประเมินภายนอกคือ
อาจารย์หรือเพื่อนที่มีความรู้ด้าน QA ซึ่ง Owner เป็นผู้ประสาน

## 2. Target Users & System Roles

ระบบสำหรับนักพัฒนาซอฟต์แวร์ ผู้ทดสอบซอฟต์แวร์และเกม ผู้ตรวจรับงาน และทีมพัฒนา

### 2.1 บทบาทและความเป็นเจ้าของโปรเจกต์

| Role | ขอบเขต |
| --- | --- |
| Admin (System) | ดูแลบัญชีผู้ใช้ ฐานความรู้ Skill การตั้งค่าและการประเมิน AI ส่วนกลาง และอนุมัติ Shared<br>Pattern หากเข้าร่วมโปรเจกต์ จะใช้สิทธิ์ตามบทบาทในโปรเจกต์นั้น |
| User (System) | สมัครสมาชิก เริ่ม Discovery (ระบบสร้าง Draft Project ให้) สร้าง Project และใช้ระบบตามสิทธิ์<br>Project |
| Owner (Project) | จัดการทุกฟังก์ชันในโปรเจกต์ของตน ได้แก่ สมาชิก ข้อมูลการทดสอบ การอนุมัติ Private<br>Pattern การแชร์ และการตั้งค่าและประเมิน AI ภายในข้อจำกัดของระบบ |
| Member (Project) | สร้างและแก้ไขข้อมูลการทดสอบ ใช้ AI และเสนอ Pattern ในโปรเจกต์ที่ได้รับสิทธิ์ ไม่<br>สามารถอนุมัติงานหรือจัดการสมาชิก |

### 2.2 Permission Matrix

| ความสามารถ | Admin | Owner | Member |
| --- | --- | --- | --- |
| จัดการบัญชี/สถานะผู้ใช้ | ได้ | – | – |
| จัดการ Knowledge/Skill และการตั้งค่า AI ส่วนกลาง /<br>ประเมิน AI ระดับระบบ | ได้ | – | – |
| อนุมัติ General, Domain และ Feature Knowledge | ได้ | – | – |
| อนุมัติ Shared Pattern | ได้ | – | – |
| สร้าง Project หรือเริ่ม Discovery (ผู้ใช้ที่ได้รับสิทธิ์) | ได้ | ได้ | ได้ |
| แก้ไข/Archive Project และจัดการสมาชิก | – | ได้ | – |
| จัดการ Requirement/Test Case/Execution/Bug | – | ได้ | ได้ |
| อนุมัติ Requirement/Test Case และปิด Bug | – | ได้ | – |
| ยืนยัน Confirmed Fact และเลือก Test Case Candidate | – | ได้ | ได้ |
| อนุมัติ Project Knowledge | – | ได้ | – |
| เปลี่ยนหรือทิ้ง Draft Project | – | ได้ | – |
| อนุมัติข้อเสนอจาก Learning Signal | ระดับส่วนกลาง | ระดับโปรเจกต์ | – |
| (P1) อัปโหลด Source Code และอนุญาตส่งข้อมูลให้ AI | – | ได้ | ได้ |
| (P2) สั่งรันใน Sandbox และอนุมัติงบ/ปลายทางเครือข่าย | ตั้งงบระดับระบบ | ได้ | – |
| สร้างและเสนอ Private Pattern | – | ได้ | ได้ |
| จัดการและอนุมัติ Private Pattern / ยินยอมแชร์ | – | ได้ | – |
| อ่านข้อมูล Project/หลักฐาน | – | ได้ | ได้ |
| ใช้งาน Knowledge/Skill และ AI Testing ใน Project | – | ได้ | ได้ |
| ตั้งค่า AI ภายใน Project ตามข้อจำกัดระบบ | – | ได้ | – |
| ประเมิน AI และดูผลภายใน Project | – | ได้ | ดูผล |
| ดู Dashboard และประวัติใน Project | – | ได้ | ได้ |

### 2.3 Core Business Features

AI-First Discovery: Describe → Discover → Confirm Facts → Select Test Cases → Build Requirements →
Approve; Test Management: Requirement → Test Case → Execution → Result; Bug Management:
Report → Assign → Fix → Retest → Close; Knowledge-Guided AI Testing: Selection → Assessment →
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
| FR-02.07 | สร้าง Draft Project อัตโนมัติเมื่อผู้ใช้เริ่ม Discovery ผู้ใช้ตั้งชื่อ เปลี่ยนเป็น Project ปกติ หรือทิ้งได้ |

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
| FR-03.09 | บันทึกที่มาของ Requirement ว่าสร้างโดยผู้ใช้หรือ Requirement Builder (FR-22) พร้อม Confirmed Fact ที่อ้างอิง |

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
| FR-04.08 | แยก Test Case Candidate ออกจาก Test Case; Candidate แปลงเป็น Draft Test Case ได้เมื่อผูกกับ Requirement ที่อนุมัติแล้วเท่านั้น |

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
| FR-07.09 | รองรับความรู้ 5 ระดับ: General (K), Domain (D), Feature (F), Project (P) และ Verified Test Pattern (FR-10) โดยแต่ละรายการระบุ Tier และขอบเขตการใช้; Feature Knowledge (เช่น การชำระเงิน การค้นหา การจองคิว) Admin สร้างเองหรือจากร่างตาม FR-07.12 |
| FR-07.10 | สร้าง Project Knowledge จาก Confirmed Fact และเอกสารของโปรเจกต์ ใช้ได้เฉพาะในโปรเจกต์นั้นหลัง Owner อนุมัติ |
| FR-07.11 | ประเมินความเหมาะสมของความรู้ทุกระดับกับบริบทก่อนใช้ (ความเกี่ยวข้อง ขอบเขต Version และข้อขัดแย้งกับ Confirmed Fact) และแสดงเหตุผล |
| FR-07.12 | เมื่อไม่มี Domain หรือ Feature Knowledge ที่ตรง AI ยังทำงานด้วย General Knowledge และคำถามขอความชัดเจน แจ้งผู้ใช้ และบันทึกว่าขาดความรู้ด้านใด; ร่างความรู้ใหม่ให้ Admin ตรวจสร้างจาก General Knowledge และแหล่งสาธารณะเท่านั้น ไม่ใช้ข้อมูลจาก Private Project (BR-07) |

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
| FR-09.01 | วิเคราะห์ลักษณะของ Requirement หรือบริบทจาก Discovery (ฟีเจอร์ ข้อมูลนำเข้า ความเสี่ยง) เพื่อระบุเทคนิคการทดสอบที่เกี่ยวข้อง |
| FR-09.02 | คัดเลือกองค์ความรู้และ Skill ตามหลักเกณฑ์ที่กำหนด |
| FR-09.03 | แสดงเหตุผลประกอบการเลือก |
| FR-09.04 | เลือกใช้หลาย Skill ร่วมกันได้ตามความเหมาะสม |
| FR-09.05 | บันทึกประวัติองค์ความรู้และ Skill ที่นำมาใช้ |
| FR-09.06 | เลือก Domain Knowledge Pack ตามประเภทระบบที่ระบุใน Project (FR-02.02) หรือที่สรุปได้จาก<br>Discovery (FR-20.02) และใช้คำถามใน Pack เพื่อขอความชัดเจนก่อนสร้าง Requirement |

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
| FR-11.02 | ประเมินจาก Requirement, Business Rules, Confirmed Fact และบริบทของระบบเป้าหมาย |
| FR-11.03 | จำแนกผลการประเมินเป็น Reuse, Adapt, Exclude, Conflict หรือ Needs Clarification |
| FR-11.04 | แสดงเหตุผลและข้อมูลประกอบผลการประเมิน |
| FR-11.05 | เสนอวิธีปรับ Pattern ให้เหมาะกับระบบเป้าหมาย |
| FR-11.06 | ระบุกรณีทดสอบที่ยังไม่ครอบคลุม |

### FR-12  AI Test Case Generation  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-12.01 | Test Case ที่จะอนุมัติต้องอ้างอิง Requirement ที่อนุมัติแล้ว ส่วนในขั้น Discovery AI สร้าง Test Case Candidate จาก Confirmed Fact ได้ (FR-20.07) |
| FR-12.02 | นำองค์ความรู้ Skill และ Pattern ที่ผ่านการคัดเลือกมาใช้ |
| FR-12.03 | สร้าง Positive, Negative, Edge Cases ตามความเหมาะสม |
| FR-12.04 | ระบุ Expected Result จาก Requirement/Acceptance Criteria (หรือ Confirmed Fact ในขั้น Candidate) และ<br>อ้างอิง Skill/แหล่งความรู้ที่ใช้ในการออกแบบ ถ้าไม่มีที่มาให้แสดงว่า "รอยืนยัน" |
| FR-12.05 | ระบุสมมติฐานและข้อมูลที่ยังไม่ชัดเจน |
| FR-12.06 | บันทึก Test Case ที่ AI สร้างในสถานะ Draft เพื่อรอตรวจสอบ |
| FR-12.07 | ผู้ใช้สามารถแก้ไขหรือปฏิเสธผลลัพธ์ของ AI ได้ |
| FR-12.08 | บันทึกเหตุผลเมื่อผู้ใช้ไม่เลือกหรือปฏิเสธ Test Case ที่ AI เสนอ (เช่น ไม่เกี่ยวข้อง ซ้ำ ขัด Requirement) เพื่อใช้ประเมิน AI และปรับ Pattern/Domain Pack |

### FR-13  AI Output Validation  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-13.01 | ตรวจสอบโครงสร้างผลลัพธ์ |
| FR-13.02 | ตรวจสอบ Requirement Version, Skill Version และแหล่งอ้างอิงที่มีอยู่จริงและอนุมัติแล้ว; ในขั้น<br>Candidate ตรวจ Confirmed Fact แทน Requirement Version |
| FR-13.03 | ตรวจสอบข้อมูลที่จำเป็นและความซ้ำซ้อน |
| FR-13.04 | ตรวจสอบข้อขัดแย้งตามกฎที่กำหนด |
| FR-13.05 | ระบุรายการที่ต้องให้ผู้ใช้ตรวจสอบ |
| FR-13.06 | บันทึกผลการตรวจสอบและประวัติการอนุมัติ |
| FR-13.07 | ตรวจว่าทุก Business Rule และ Expected Result มีที่มาเป็น Confirmed Fact หรือ Acceptance Criteria; รายการที่ไม่มีที่มาถูกส่งกลับเป็นคำถาม |

### FR-14  Continuous Learning  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-14.01 | AI เสนอ Pattern จาก Test Case ที่ผ่านการตรวจสอบ |
| FR-14.02 | ตรวจสอบความซ้ำซ้อนและความเหมาะสมในการนำ Pattern กลับมาใช้ |
| FR-14.03 | ผู้มีสิทธิ์สามารถแก้ไข อนุมัติ หรือปฏิเสธ Pattern ได้ |
| FR-14.04 | จัดเก็บ Pattern ที่อนุมัติแล้วพร้อม Version |
| FR-14.05 | นำ Pattern กลับมาใช้กับโปรเจกต์อื่นที่ได้รับสิทธิ์ได้ |
| FR-14.06 | ตรวจสอบความยินยอมและข้อมูลลับก่อนเผยแพร่ใน Shared Library |
| FR-14.09 | เก็บ Learning Signals: การเลือก ไม่เลือก แก้ไข ลบ ขอเพิ่ม ปฏิเสธพร้อมเหตุผล (FR-12.08) และผล<br>PASS/FAIL/BLOCKED กับ Bug ที่เชื่อมโยง (ผลทดสอบและ Bug เก็บไว้ใช้ใน P1 ตาม FR-14.08) |
| FR-14.10 | วิเคราะห์สัญญาณจากการเลือก แก้ไข และปฏิเสธเป็นรอบ เพื่อเสนอปรับ Project Knowledge และ Private<br>Pattern ของโปรเจกต์นั้น และรายงานสรุปให้ Admin พิจารณาปรับ Knowledge ส่วนกลางและ Skill พร้อม<br>หลักฐานและจำนวนตัวอย่าง |
| FR-14.11 | ข้อเสนอทุกข้อผ่าน Validation และผู้มีสิทธิ์อนุมัติก่อนมีผล ระบบไม่ปรับความรู้อัตโนมัติ |
| FR-14.12 | แยกสัญญาณของแต่ละโปรเจกต์; รายงานให้ Admin มีเฉพาะสถิติรวมที่ไม่มีเนื้อหาของโปรเจกต์ ใน P0 ไม่ใช้<br>เนื้อหาข้ามโปรเจกต์ ยกเว้นผ่านกระบวนการ Shared Pattern (BR-43, BR-44) |

P1: FR-14.07 วิเคราะห์ Bug History เพื่อเสนอ Pattern; FR-14.08 เสนอปรับ Pattern และ Knowledge จากผลการ
ทดสอบย้อนหลัง

### FR-15  AI Evaluation  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-15.01 | จัดเก็บชุดข้อมูลอ้างอิงที่ผ่านการตรวจสอบโดยมนุษย์ |
| FR-15.02 | ประเมินผลลัพธ์ของ AI ด้วยชุดโจทย์อ้างอิง |
| FR-15.03 | เปรียบเทียบผลลัพธ์ระหว่าง Baseline AI และ Knowledge-Guided AI |
| FR-15.04 | Owner ตั้งค่าการประเมิน AI ใน Project ภายในขอบเขตที่ระบบอนุญาต และระบบบันทึกรุ่นโมเดล การ<br>ตั้งค่า และ Version ของ Skill |
| FR-15.05 | แสดง Correctness, Coverage และ Traceability พร้อมประเมิน Selection และ Applicability แยก<br>กัน |
| FR-15.06 | เก็บผลการประเมินย้อนหลัง โดย Owner จัดการการประเมินใน Project และ Member อ่านผลได้ตาม<br>สิทธิ์ |
| FR-15.07 | (Phase 2) ทดลองแบบ Ablation 4 กลุ่ม: Baseline, +Knowledge, +Knowledge+Skill และ Full (+Pattern) ด้วยโมเดล<br>โจทย์ และ Output Schema เดียวกัน |
| FR-15.08 | ตรวจตามกฎอัตโนมัติทุกผลลัพธ์ และผู้ประเมินอย่างน้อย 1 คนที่ไม่ใช่ผู้พัฒนา (อาจารย์หรือเพื่อนที่มีความรู้ด้าน<br>QA) ให้คะแนนตัวอย่างสุ่มที่ปิดชื่อกลุ่มแล้ว ตามเกณฑ์ที่กำหนดก่อนทดลอง |
| FR-15.09 | รายงานผลต่างแบบจับคู่ต่อโจทย์ พร้อมช่วงความเชื่อมั่น 95% และผลที่ไม่ผ่าน |
| FR-15.10 | ประเมิน Discovery แยก: อัตรา Business Rule ที่ไม่มีที่มา และสัดส่วนข้อมูลที่ขาดซึ่ง AI ถามได้ถูกต้อง |

### FR-20  AI Discovery  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-20.01 | รับคำอธิบายธุรกิจ ระบบ หรือสิ่งที่ต้องการทดสอบเป็นข้อความหรือเอกสารประเภทที่อนุญาต โดยไม่ต้องสร้าง<br>Project หรือ Requirement ก่อน |
| FR-20.02 | สรุปบริบท: ประเภทธุรกิจ กลุ่มผู้ใช้ ฟีเจอร์ ข้อมูลสำคัญ และความเสี่ยง โดยแยกข้อมูลที่ผู้ใช้ให้มากับ<br>Assumption ของ AI |
| FR-20.03 | สร้างคำถามขอความชัดเจน เรียงตามผลกระทบต่อการทดสอบ |
| FR-20.04 | ผู้ใช้ยืนยัน แก้ไข หรือปฏิเสธแต่ละข้อ ระบบบันทึกข้อที่ยืนยันเป็น Confirmed Fact พร้อมผู้ยืนยันและเวลา |
| FR-20.05 | ประเมินความเสี่ยงรายฟีเจอร์จากโอกาสเกิดและผลกระทบ (K01 §5.2) เพื่อจัดลำดับ พร้อมเหตุผล; คะแนน<br>เป็น Assumption ที่ผู้ใช้ปรับได้ |
| FR-20.06 | เลือก Knowledge ทุกระดับ, Skill และ Pattern ที่เกี่ยวข้องผ่าน FR-07.11, FR-09 และ FR-11 พร้อมเหตุผล |
| FR-20.07 | เสนอ Test Case Candidate จัดกลุ่มตามฟีเจอร์ พร้อมชนิด (Positive/Negative/Edge) เทคนิค แหล่งอ้างอิง<br>และที่มาของ Expected Result |
| FR-20.08 | ทำงานได้กับธุรกิจที่ไม่มี Domain Pack ตาม FR-07.12 |
| FR-20.09 | บันทึก Discovery Session ทั้งหมด รวม Version ของโมเดลและความรู้ที่ใช้ เพื่อตรวจสอบย้อนหลัง |

### FR-21  Interactive Test Selection  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-21.01 | เลือกหรือไม่เลือก Candidate ทีละข้อหรือทั้งกลุ่ม |
| FR-21.02 | เพิ่ม Candidate เองได้ |
| FR-21.03 | ลบและแก้ไข Candidate (ชื่อ ขั้นตอน ข้อมูลทดสอบ ความสำคัญ) โดยเก็บต้นฉบับที่ AI เสนอ |
| FR-21.04 | ขอให้ AI คิดเพิ่มด้วยภาษาธรรมดา โดยระบุขอบเขตได้ เช่น ฟีเจอร์ ชนิด หรือความเสี่ยง |
| FR-21.05 | หากคำขอต้องอาศัย Business Rule ที่ยังไม่มี AI ต้องถามหรือเสนอร่าง Requirement แทนการสร้างเคส (BR-35) |
| FR-21.06 | แสดงความครอบคลุมเบื้องต้นก่อนยืนยัน เช่น ฟีเจอร์หรือความเสี่ยงที่ยังไม่มีเคส |
| FR-21.07 | ยืนยันรายการเพื่อส่งเข้า Requirement Builder; Candidate ยังไม่ใช่ Test Case ที่ทดสอบได้ |
| FR-21.08 | บันทึกทุกการกระทำเป็น Learning Signal (FR-14.09) |

### FR-22  Requirement Builder  [P0]

| ID | ข้อกำหนด |
| --- | --- |
| FR-22.01 | สร้าง Draft Requirement, Business Rules และ Acceptance Criteria จาก Confirmed Fact และ Candidate ที่<br>ผู้ใช้ยืนยัน |
| FR-22.02 | ทุก Business Rule และ Acceptance Criterion อ้าง Confirmed Fact ที่มา; ข้อที่ไม่มีที่มาแสดงเป็นคำถาม ไม่สร้าง<br>เป็นกฎ |
| FR-22.03 | แสดงความเชื่อมโยง Candidate กับ Requirement; Candidate ที่ไม่มี Requirement รองรับต้องถามเพิ่มหรือตัดออก |
| FR-22.04 | เมื่อ Owner อนุมัติ Requirement (FR-03.05) ระบบแปลง Candidate เป็น Draft Test Case ที่ผูกกับ Requirement<br>Version และส่งเข้า Validation (FR-13) |
| FR-22.05 | Expected Result ที่ยังไม่มี Acceptance Criterion รองรับคงสถานะ "รอยืนยัน" และอนุมัติไม่ได้ |
| FR-22.06 | การแก้ Confirmed Fact หลังอนุมัติสร้าง Requirement Version ใหม่และระบุ Test Case ที่ได้รับผลกระทบ<br>(BR-11, BR-16) |

### 4.1 Knowledge & Skill Specification

| รายการ | หลักเกณฑ์ |
| --- | --- |
| การประเมินแหล่งความรู้ | พิจารณาความน่าเชื่อถือ ความถูกต้อง ความเกี่ยวข้อง การตรวจสอบได้ ความทันสมัย ที่มา<br>และความเหมาะสม; ผู้ดูแลอนุมัติและเก็บ Version |
| เทคนิคการทดสอบเริ่มต้น | Equivalence Partitioning, Boundary Value Analysis, Decision Table Testing,<br>State Transition Testing; ระบุเงื่อนไขใช้ ขั้นตอน และ Output |
| เทคนิคเพิ่มเติม (v1.1) | P0: Error Guessing และ Checklist-based Testing (K01 §4.4), Acceptance Criteria/ATDD<br>(K01 §4.5), Risk-based Prioritization (K01 §5.2), Security Test Design (K08 ASVS Level 1 เป็นหลัก ร่วมกับ K04, K06);<br>P1: Combinatorial/Pairwise Testing (K11 §3.1.2) สำหรับค่าตั้งค่าหลายตัวที่ต้องทดสอบร่วมกัน;<br>P2: Statement/Branch Coverage (K01 §4.3) ใช้เมื่อรันโค้ดใน Sandbox ที่ผ่าน Gate (FR-24, BR-60) เท่านั้น |
| Priority ของ Test Case | คำนวณจากโอกาสเกิด × ผลกระทบ ตาม Skill Risk-based Prioritization และแสดง<br>เหตุผลประกอบ ไม่กำหนดเองโดยไม่มีที่มา |
| การค้นหาความรู้ | Metadata (Domain/Feature/Tags) + Rule-based Selection + Claude<br>Assessment; ใช้เฉพาะ Version ที่อนุมัติ |
| Applicability | พิจารณาความตรงกับ Requirement, Business Rule, Feature, Preconditions,<br>Technology, Risk/Environment; Conflict และข้อมูลขาดห้ามใช้ตรง ๆ |
| Continuous Learning | สะสม Pattern ที่ตรวจสอบแล้ว และ (v1.2) เสนอปรับ Knowledge, Skill และ Pattern จาก<br>Learning Signal โดยต้องอนุมัติ (FR-14.09–14.12) ไม่ใช่การฝึกหรือปรับน้ำหนัก LLM; แยกข้อมูล<br>Private และ Shared |
| ระดับความรู้ (v1.2) | General → Domain → Feature → Project; Verified Test Pattern ใช้ร่วมได้ทุกระดับตามสิทธิ์ เมื่อ<br>ความรู้ขัดกัน ให้ Confirmed Fact และ Requirement มาก่อน แล้วจึงเป็น Project, Feature, Domain และ<br>General ตามลำดับ พร้อมแจ้งข้อขัดแย้งให้ผู้ใช้เห็น (BR-57) |
| ผู้อนุมัติความรู้ | General, Domain และ Feature: Admin; Project: Owner ของโปรเจกต์ |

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

[K07] CWE Top 25 (2025) — ใช้จัดประเภทจุดอ่อนที่พบจากการวิเคราะห์โค้ดแบบ Static (P1, FR-23)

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
| CWE Top 25 (2025) | MITRE | ✓ | ✓ | เลือก K07 (P1) | จัดประเภทจุดอ่อนในโค้ด |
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

### FR-23  Static Source Code Analysis  [P1]

| ID | ข้อกำหนด |
| --- | --- |
| FR-23.01 | รับ Source Code เป็นไฟล์ zip ภายในขนาดและจำนวนไฟล์ที่กำหนด (NFR-35) เริ่มจาก JavaScript/TypeScript |
| FR-23.02 | วิเคราะห์แบบ Static เท่านั้น: แยกโครงสร้างด้วย Parser โดยไม่ติดตั้ง Dependency ไม่ Build และไม่รัน Code |
| FR-23.03 | สแกนและปิดบัง Secret ก่อนส่งข้อมูลให้ AI และให้ผู้ใช้ตรวจรายการที่จะส่งก่อนอนุญาต (SEC-11, SEC-20) |
| FR-23.04 | สกัด Code Fact เช่น Route/Handler, Validation, เงื่อนไข, State และการจัดการข้อผิดพลาด พร้อมไฟล์และบรรทัด<br>ที่มา |
| FR-23.05 | Code Fact เป็น Assumption จนกว่าผู้ใช้ยืนยัน และไม่ใช้เป็น Expected Result (BR-55) |
| FR-23.06 | แสดงความไม่ตรงกันระหว่าง Code Fact กับ Confirmed Fact หรือ Requirement เป็นคำถามหรือความเสี่ยง |
| FR-23.07 | ประมวลผลใน Worker ที่แยกจาก API หลัก ใช้สิทธิ์ขั้นต่ำ และลบไฟล์ตามนโยบายเก็บรักษา (หัวข้อ 6.5) |

### FR-24  Isolated Sandbox  [P2]

| ID | ข้อกำหนด |
| --- | --- |
| FR-24.01 | จัดทำ Design Study ประกอบด้วย Threat Model ทางเลือกเทคโนโลยี ต้นทุน และแผนทดสอบความปลอดภัย<br>(หัวข้อ 7.4) |
| FR-24.02 | สร้าง Proof of Concept ในบัญชีหรือโปรเจกต์คลาวด์ที่แยกจาก Production |
| FR-24.03 | สร้างสภาพแวดล้อมใหม่ต่อการรันหนึ่งครั้งและทำลายเมื่อจบ |
| FR-24.04 | ปิดเครือข่ายโดยค่าเริ่มต้น อนุญาตเฉพาะปลายทางที่ Owner ยืนยันว่ามีสิทธิ์ทดสอบ (BR-52) และผ่านการ<br>ตรวจความเป็นเจ้าของ เช่น ไฟล์ยืนยันหรือ DNS Record บนโดเมนนั้น |
| FR-24.05 | ไม่ส่ง Secret หรือ Environment Variable ของระบบ และไม่มีเส้นทางเข้าถึง Database, R2 หรือข้อมูลผู้ใช้อื่น |
| FR-24.06 | จำกัด CPU, Memory, จำนวน Process, พื้นที่ดิสก์ และเวลา; รันด้วยผู้ใช้ที่ไม่ใช่ root และ Root Filesystem แบบอ่านอย่างเดียว |
| FR-24.07 | ส่งผลกลับผ่านช่องทางเดียวในรูปแบบที่มีโครงสร้าง และตรวจสอบก่อนบันทึก |
| FR-24.08 | ไม่เปิดให้ผู้ใช้ใน MVP; เปิดได้หลังผ่าน Go/No-Go Gate (หัวข้อ 7.4) และ Owner อนุมัติงบประมาณ<br>(หัวข้อ 12.1) |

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
| FR-23 | Static Source Code Analysis (ไม่รัน Code) | P1 |
| FR-24 | Isolated Sandbox (Design Study, PoC และ Gate) | P2 |

การสร้าง Script และการทดสอบอัตโนมัติเป็นส่วนเสริม การทดสอบอัตโนมัติ (FR-19) ทำได้เฉพาะใน Isolated
Sandbox (FR-24) ที่ผ่าน Go/No-Go Gate แล้ว จึงเริ่มได้หลัง MVP แม้จัดเป็น P2

## 6. Business Rules

### 6.1 บัญชีผู้ใช้และสิทธิ์

| ID | ข้อกำหนด |
| --- | --- |
| BR-01 | Email และ LINE User ID ต้องไม่ซ้ำ ผู้สมัครผ่าน LINE ไม่ต้องตั้งรหัสผ่าน หากไม่ได้รับ Email จาก<br>LINE ให้ใช้ LINE User ID การเชื่อมบัญชีเดิมต้องยืนยันตัวตนก่อน ห้ามรวมบัญชีจาก Email ที่ตรง<br>กันโดยอัตโนมัติ |
| BR-02 | ผู้สมัครใหม่ทุกช่องทางได้รับสิทธิ์ User เท่านั้น |
| BR-03 | ผู้สร้าง Project หรือผู้เริ่ม Discovery ที่ทำให้เกิด Draft Project เป็น Owner อัตโนมัติ |
| BR-04 | ผู้ใช้เป็น Owner/Member ต่าง Project ได้ |
| BR-05 | Project เป็น Private โดยค่าเริ่มต้น |
| BR-06 | Owner มีสิทธิ์จัดการทุกฟังก์ชันภายใน Project รวมถึงสมาชิกและ Archive โดยไม่ข้ามกฎการอนุมัติ<br>หรือแก้ประวัติย้อนหลัง |
| BR-07 | Admin ไม่อ่าน Private Project โดยอัตโนมัติ |
| BR-08 | บัญชีถูกระงับไม่สามารถดำเนินงานหรือเรียก AI |

### 6.2 Requirement และ Test Case

| ID | ข้อกำหนด |
| --- | --- |
| BR-09 | Requirement อยู่ภายใต้ Project |
| BR-10 | Test Case ที่อนุมัติและนำไปทดสอบได้ต้องผูกกับ Requirement ที่อนุมัติแล้ว; ก่อนหน้านั้น AI เสนอได้<br>เพียง Test Case Candidate (BR-59) |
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

Discovery Session (v1.2): Open → Facts Confirmed → Selection Confirmed → Requirements Approved → Closed;
ผู้ใช้ยกเลิกได้ทุกขั้นก่อน Closed

Test Case Candidate (v1.2): Proposed → Selected หรือ Rejected; Selected → Converted (เป็น Draft Test Case
เมื่อ Requirement อนุมัติ) หรือ Dropped (ไม่มี Requirement รองรับ); เมื่ออนุมัติ Requirement เพียงบางข้อ แปลงเฉพาะ
Candidate ที่ผูกกับ Requirement ที่อนุมัติแล้ว ที่เหลือคงสถานะ Selected

Discovery Session ที่ยกเลิกมีสถานะ Cancelled และเก็บประวัติไว้ตามอายุ Draft Project

Draft Project (v1.2): Draft → Active (ผู้ใช้ตั้งชื่อหรือเปลี่ยนเป็น Project ปกติ) หรือ Archived (ผู้ใช้ทิ้ง หรือไม่มีการ
ใช้งานตาม BR-61); การทิ้งเป็น Archive ตามหัวข้อ 6.5 ไม่ใช่การลบถาวร

Learning Proposal (v1.2): Proposed → In Review → Approved (สร้าง Version ใหม่ของความรู้) หรือ Rejected

Code Analysis Job (P1): Queued → Scanning → Awaiting User Review (ผู้ใช้ตรวจรายการที่จะส่ง AI) → Analyzing →
Completed; Failed หรือ Rejected (ไฟล์ไม่ผ่าน SEC-19) ลบไฟล์ทันที

### 6.5 Soft Delete & Data Lifecycle

| ข้อมูล | ผลเมื่อ Archive/นำออก |
| --- | --- |
| Project | ปิดการใช้งานปกติของข้อมูลลูกทั้งหมด ไม่สร้างงานใหม่ |
| Requirement / Test Case | ระงับการทดสอบใหม่ รักษา Version และผลเดิม |
| Bug | ซ่อนจากรายการปกติ รักษาประวัติ |
| Knowledge / Skill / Pattern | ไม่เลือกใช้ในงานใหม่ เก็บ Version อ้างอิงเดิม |
| Project Member | เพิกถอนสิทธิ์ทันที |
| Draft Project | Archive อัตโนมัติเมื่อไม่มีการใช้งาน 30 วัน (BR-61) กู้คืนได้ระหว่างเก็บรักษา |
| Source Code ที่อัปโหลด (P1) | ลบไฟล์ zip และไฟล์ที่แตกเมื่อวิเคราะห์เสร็จ หรือไม่เกิน 7 วันหากงานค้าง; เก็บเฉพาะ<br>Code Fact ที่ปิดบัง Secret แล้ว |
| Sandbox Artifact (P2) | ทำลายสภาพแวดล้อมเมื่อจบการรัน เก็บเฉพาะผลที่มีโครงสร้างและ Log ที่ปิดบังข้อมูลลับ |
| Learning Signal | เก็บตามอายุ Project; ไม่ใช้เนื้อหาข้ามโปรเจกต์ (FR-14.12) |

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
| BR-36 | Expected Result อ้าง Requirement หรือ Acceptance Criteria; ในขั้น Candidate อ้าง Confirmed Fact ได้<br>แต่ต้องมี Acceptance Criterion รองรับก่อนอนุมัติ |
| BR-37 | AI Output ผ่าน Validation ก่อนอนุมัติ |
| BR-38 | บันทึก Model, Requirement, Knowledge, Skill, Pattern Version และ Source ID/หัวข้อที่ใช้ |
| BR-39 | AI แก้ Knowledge อนุมัติแล้วโดยตรงไม่ได้ |
| BR-51 | Domain Knowledge Pack ใช้เสนอสิ่งที่ควรทดสอบและคำถาม ห้ามใช้เป็น Expected Result หรือ Business Rule แทน Requirement |
| BR-52 | Security Test Case ใช้กับระบบที่ผู้ใช้เป็นเจ้าของหรือได้รับอนุญาตให้ทดสอบเท่านั้น |
| BR-53 | ข้อความในเอกสารหรือไฟล์ที่ผู้ใช้ส่งเข้ามาเป็นข้อมูล ไม่ใช่คำสั่งของ AI (อ้าง K04) |
| BR-54 | Confirmed Fact เกิดจากการยืนยันของผู้ใช้เท่านั้น ข้อสรุปของ AI, Domain Pack และ Code Fact เป็น<br>Assumption จนกว่าผู้ใช้ยืนยัน |
| BR-55 | Code Fact จาก Source Code ใช้เป็นหลักฐานและคำถามได้ แต่ห้ามใช้เป็น Expected Result หรือ Business Rule<br>เพราะโค้ดอาจทำงานผิดจากที่ธุรกิจต้องการ |
| BR-56 | Knowledge ทุกรายการระบุ Tier และ Scope; General, Domain และ Feature อนุมัติโดย Admin ส่วน Project<br>Knowledge อนุมัติโดย Owner และใช้ได้เฉพาะในโปรเจกต์นั้น |
| BR-57 | เมื่อความรู้ขัดกัน ให้ Confirmed Fact และ Requirement มาก่อน แล้วจึงเป็น Project, Feature, Domain และ<br>General ตามลำดับ และแจ้งข้อขัดแย้งให้ผู้ใช้เห็น |
| BR-58 | Learning Signal ไม่เปลี่ยน Knowledge, Skill หรือ Pattern โดยตรง ทุกการเปลี่ยนต้องผ่าน FR-14.11 |
| BR-59 | Test Case Candidate ไม่ใช่ Test Case อนุมัติหรือ Execute ไม่ได้; Candidate ที่ไม่มี Requirement รองรับ<br>ต้องถามเพิ่มหรือตัดออก |
| BR-60 | Code ของผู้ใช้รันได้เฉพาะใน Isolated Sandbox ที่ผ่าน Go/No-Go Gate (หัวข้อ 7.4) ห้ามรันบน Backend<br>หรือ Code Analysis Worker |
| BR-61 | Draft Project ที่ไม่มีการใช้งาน 30 วันถูก Archive อัตโนมัติโดยไม่ลบถาวร และแจ้ง Owner ล่วงหน้า 7 วัน |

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
| SEC-10 | ห้ามรัน Source Code/Script ภายนอกบน Backend หรือ Worker ใด ๆ ของระบบหลัก; การรันทำได้เฉพาะใน<br>Isolated Sandbox ตาม BR-60 |
| SEC-11 | จำกัดและให้ตรวจข้อมูลที่จะส่ง AI ก่อนอนุญาต |
| SEC-12 | ไม่บันทึกข้อมูลลับลง Log |
| SEC-13 | ป้องกันนำข้อมูลเข้า Shared Library โดยไม่ยินยอม |
| SEC-14 | บันทึก Audit Log และ AI Processing Metadata ที่จำเป็น |
| SEC-15 | ระงับบัญชี เพิกถอนสิทธิ์ และหยุด AI ได้ |
| SEC-16 | ใช้ HTTPS เมื่อ Deploy และทดสอบ Security Controls |
| SEC-17 | ตรวจ LINE Webhook Signature |
| SEC-18 | ตรวจสอบ LINE ID Token และข้อมูล OAuth (state/nonce ตามขั้นตอน) ป้องกันการเชื่อมบัญชีผิด<br>คน |
| SEC-19 | (P1) แตกไฟล์ zip แบบ Streaming พร้อมตัวนับ จำกัดขนาดหลังแตก จำนวนไฟล์ ขนาดต่อไฟล์ อัตราการบีบอัด<br>และความลึก (NFR-35); ปฏิเสธ Path Traversal, Symlink, Hardlink, Device File และไฟล์บีบอัดซ้อน;<br>ไม่ใช้ Path จากผู้ใช้ (K06, K08 V5 File Handling, R04) |
| SEC-20 | (P1) สแกน Secret ด้วยเครื่องมือ เช่น gitleaks ก่อนส่งข้อมูลให้ AI ปิดบังค่าที่พบ และบันทึกเฉพาะชนิด<br>และตำแหน่ง ไม่บันทึกค่าจริง |
| SEC-21 | เนื้อหาจากโค้ด เอกสาร และ Discovery ส่งให้ AI ในบล็อกที่ระบุว่าเป็นข้อมูลที่ไม่น่าเชื่อถือ; การเรียก AI<br>ไม่มี Tool และ Secret; ผลลัพธ์ต้องผ่าน Schema; ตรวจหรือลบอักขระ Unicode ที่มองไม่เห็น (K04 LLM01) |
| SEC-22 | (P1) Code Analysis Worker เป็น Process หรือ Service แยกจาก API หลัก จำกัดทรัพยากร ไม่มี Credential<br>ของฐานข้อมูลหรือ R2 ส่งผลกลับผ่าน API ภายใน ไม่มีเครือข่ายขาออกนอกจาก AI Gateway และไม่ติดตั้ง<br>หรือรันสิ่งใดจากไฟล์ที่ได้รับ |
| SEC-23 | (P2) Sandbox อยู่ในบัญชีคลาวด์แยกจาก Production มี Spend Limit ใช้ API Key ที่มีเฉพาะ Backend<br>Worker และใช้มาตรการตาม FR-24.03–24.07, R01–R03 |
| SEC-24 | บันทึก Audit Log ของการอัปโหลด Code การอนุญาตส่งข้อมูลให้ AI การสั่งรันใน Sandbox และการ<br>อนุมัติข้อเสนอจาก Learning Signal |

### 7.3 Privacy by Design & Threat Model

MVP (P0) ไม่รับ Source Code, API Key ของลูกค้า, ข้อมูลสำหรับเข้าสู่ระบบ Production หรือ Database Dump
ตั้งแต่ P1 ระบบรับ Source Code เพื่อวิเคราะห์แบบ Static เท่านั้น (FR-23) โดยสแกนและปิดบัง Secret ก่อน
ส่งให้ AI เอกสารและหลักฐานต้องไม่มีข้อมูลลับ ผู้ใช้ตรวจสอบข้อมูลก่อนส่งให้ Claude และดูประวัติการประมวลผลได้
ระบบจัดเก็บไฟล์แบบ Private และบันทึกเฉพาะข้อมูลการประมวลผลที่จำเป็น ไม่เก็บข้อความดิบที่มีข้อมูลลับแบบถาวร

ความเสี่ยงที่พิจารณา ได้แก่ การฝังโค้ดหรือ Script อันตราย, XSS, Prompt Injection, การขโมย API Key, การใช้
งานเกินโควตา, การป้อนความรู้ผิด, การเข้าถึงข้อมูลข้ามโปรเจกต์ และ (v1.2) ไฟล์บีบอัดอันตราย, Secret ใน
Source Code, Prompt Injection ที่ฝังใน Comment/README และการหลุดออกจาก Sandbox ระบบจึงไม่รันโค้ดของ
ผู้ใช้นอก Sandbox ที่ผ่าน Gate และตรวจสอบสิทธิ์ก่อนเข้าถึงข้อมูลทุกครั้ง

### 7.4 Isolated Sandbox Design Study (P2)

เป้าหมายคือรัน Test Script หรือ Code ที่ไม่น่าเชื่อถือโดยไม่กระทบระบบหลัก ข้อมูลผู้ใช้อื่น Secret และฐานข้อมูล
ข้อมูลราคาและความสามารถตรวจจากเอกสารทางการของผู้ให้บริการเมื่อ 8 ธ.ค. 2569 (R05–R06) ต้องตรวจซ้ำก่อนเริ่ม PoC

| ทางเลือก | การแยก | ข้อดี | ข้อจำกัด |
| --- | --- | --- | --- |
| Docker / Rootless Docker บน Host เอง | ใช้ Kernel ร่วมกับ Host | ง่ายและคุ้นเคย | Rootless ไม่ป้องกันช่องโหว่ Kernel (R02); อ่อนที่สุด<br>สำหรับโค้ดอันตราย |
| gVisor / nsjail บน VM เอง | Kernel จำลองใน User Space (gVisor) หรือ<br>Namespace + seccomp (nsjail) | ควบคุมได้เต็มที่ | ต้องดูแล Host เอง; Render ไม่รองรับ Runtime แบบนี้ |
| Firecracker / Kata บน VM เอง | microVM มี Kernel แยก | แยกแข็งแรง | ต้องใช้ Host ที่มี KVM และงานดูแลระบบสูง |
| Managed microVM: E2B, Vercel Sandbox | microVM ต่อ Sandbox | ปิดเครือข่ายหรือ Allowlist ได้ใน SDK<br>มี TypeScript SDK | ขึ้นกับผู้ให้บริการ; โควตาแผนฟรีจำกัด |
| Managed gVisor: Modal Sandboxes | gVisor | เครดิตฟรีรายเดือน | เครือข่ายขาออกเปิดเป็นค่าเริ่มต้น ต้องตั้งปิดเอง |
| Cloudflare Containers / Sandbox SDK | microVM ต่อ Instance | Deny-by-default ผ่าน allowedHosts | ต้องใช้ Workers Paid ($5/เดือน) |
| AWS Lambda / Fargate | Firecracker | Free Tier ของ Lambda ครอบคลุม | ต้องจัด VPC/Proxy เองเพื่อจำกัดเครือข่าย |

ประมาณการค่าใช้จ่าย: 200 รอบ/เดือน × 2 vCPU × 1 GB × 120 วินาที (เฉพาะค่าประมวลผล) E2B ประมาณ $0.8
(อยู่ในเครดิตครั้งเดียว $100), Modal ประมาณ $1.1 (อยู่ในเครดิต $30/เดือน), Vercel Sandbox แผน Pro ประมาณ
$2.3 (แผน Hobby มี 5 CPU-ชั่วโมงต่อเดือน อาจไม่พอหากใช้ CPU เต็ม), Cloudflare ประมาณ $6 รวมค่าแผน และ
AWS Lambda อยู่ใน Free Tier ค่าใช้จ่ายหลักจึงเป็นเวลาออกแบบและทดสอบความปลอดภัย ไม่ใช่ค่าประมวลผล

ข้อเสนอ: ใช้ Managed microVM (E2B หรือ Vercel Sandbox) ในบัญชีแยกจาก Production ตั้ง Spend Limit และไม่
ใช้ Render เป็นที่รันโค้ด ทางเลือกสำรองคือ Modal

Go/No-Go Gate ก่อนเปิดให้ผู้ใช้: (1) ทดสอบเจาะระบบตามแผนใน Design Study ไม่พบปัญหาระดับ Critical/High
ด้านการหลุดออกจาก Sandbox, เครือข่ายขาออกนอก Allowlist, การเข้าถึง Secret/Environment Variable และการใช้
ทรัพยากรจนระบบอื่นได้รับผลกระทบ (2) สภาพแวดล้อมถูกทำลายทุกครั้งหลังรัน (3) ค่าใช้จ่ายจริงจาก PoC อยู่ในงบที่
Owner อนุมัติ (4) Owner ลงนามอนุมัติผลการทดสอบ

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
| Architecture | Modular Monolith + BFF | แยกความรับผิดชอบของโมดูลและรวมการให้บริการ<br>ผ่าน Backend เดียว; (P1) งานวิเคราะห์โค้ดแยกเป็น<br>Worker ตามหัวข้อ 8.3 |
| AI การค้นหาความรู้ | Metadata + Rules + AI<br>Assessment | ค้นหาความรู้ตามหมวดหมู่และกฎ พร้อมประเมินความ<br>เหมาะสมก่อนนำไปใช้ |
| Hosting | Vercel (FE), Render (BE) | เผยแพร่และให้บริการ Frontend และ Backend |
| Code Analysis (P1) | ast-grep / tree-sitter, gitleaks,<br>pg-boss | วิเคราะห์ JS/TS แบบ Static สแกน Secret และจัดคิว<br>งานบน PostgreSQL |
| Sandbox (P2) | Managed microVM (E2B หรือ<br>Vercel Sandbox) | รันโค้ดในบัญชีแยกหลังผ่าน Go/No-Go Gate (7.4) |

### 8.1 System Architecture

ผู้ใช้เข้าถึงระบบผ่าน Next.js ซึ่งจัดการหน้าจอและ Session ด้วย Auth.js รองรับ Email/Password และ LINE
Login จากนั้นส่งคำขอไปยัง NestJS ผ่าน REST API โดยใช้ JWT ของระบบ Backend ตรวจสอบสถานะบัญชี สิทธิ์
และสมาชิกโปรเจกต์ก่อนเข้าถึงข้อมูลผ่าน Prisma/PostgreSQL การเชื่อมต่อ Claude, R2 และ LINE ใช้ Adapter
แยกจาก Business Logic และไม่เปิดเผย Secret หรือ Access Token ผ่าน Client Session หรือ Local Storage

(v1.2) Discovery และ Requirement Builder เป็นโมดูลใน NestJS เดิม ตั้งแต่ P1 Backend ส่งงานวิเคราะห์โค้ดเข้าคิวบน
PostgreSQL ให้ Code Analysis Worker ซึ่งไม่มีสิทธิ์ฐานข้อมูลโดยตรงและส่ง Code Fact กลับผ่าน API ภายใน ใน P2
Sandbox Orchestrator เรียก Sandbox ในบัญชีคลาวด์แยก โดย Sandbox ไม่มีเส้นทางกลับเข้าระบบหลักนอกจากช่องทางส่งผล

### 8.2 AI Architecture

(v1.2) ระบบเริ่มได้สองทาง: คำอธิบายธุรกิจผ่าน Discovery (FR-20) หรือ Requirement ที่อนุมัติแล้ว ทั้งสองทาง
ค้นหาความรู้ทุกระดับ Skill และ Pattern ด้วย Metadata และกฎ ประเมินความเหมาะสม (FR-07.11, FR-11) แล้วส่ง
ให้ Claude ผ่าน AI Gateway ข้อมูลจากผู้ใช้ส่งเป็นข้อมูลที่ไม่น่าเชื่อถือ (SEC-21) ผลลัพธ์ผ่าน Schema และ Validation
ก่อนบันทึก ในทาง Discovery ผลคือ Test Case Candidate ซึ่งผู้ใช้เลือกแล้วส่งเข้า Requirement Builder; Test Case
จริงเกิดหลัง Owner อนุมัติ Requirement เท่านั้น Learning Signal ถูกสรุปเป็นข้อเสนอให้ผู้มีสิทธิ์อนุมัติ ไม่เปลี่ยน
ความรู้อัตโนมัติ และออกแบบให้เปลี่ยน AI Provider ได้ในอนาคต

### 8.3 ส่วนประกอบที่เพิ่มใน v1.2

| ส่วนประกอบ | Phase | หน้าที่และขอบเขต |
| --- | --- | --- |
| Discovery Service | P0 | โมดูลใน NestJS จัดการ Discovery Session, Confirmed Fact, Candidate และ Learning Signal |
| Requirement Builder | P0 | โมดูลใน NestJS สร้าง Draft Requirement จาก Confirmed Fact และแปลง Candidate เมื่อ<br>อนุมัติ |
| Job Queue | P1 | คิวงานบน PostgreSQL (เช่น pg-boss) สำหรับงานวิเคราะห์โค้ดที่ใช้เวลานาน ไม่เพิ่ม<br>บริการใหม่ |
| Code Analysis Worker | P1 | Background Worker แยกจาก API: แตกไฟล์อย่างปลอดภัย (SEC-19), สแกน Secret<br>(SEC-20), แยกโครงสร้างด้วย ast-grep/tree-sitter และส่ง Code Fact กลับ ไม่รันโค้ด |
| Sandbox Orchestrator | P2 | เรียก Managed Sandbox ในบัญชีแยกผ่าน API Key ฝั่ง Worker และรับผลแบบมีโครงสร้าง |

เครื่องมือวิเคราะห์โค้ดที่พิจารณา (R07): เลือก ast-grep (MIT) และ tree-sitter (MIT) เพราะแยกโครงสร้าง
JS/TS ได้โดยไม่รันโค้ดและเขียนกฎเองได้ง่าย; Semgrep CE ใช้ได้เฉพาะกฎที่เขียนเอง เพราะกฎของ Semgrep ห้ามใช้ใน
บริการ SaaS; ไม่ใช้ CodeQL เพราะสัญญาอนุญาตห้ามให้บริการแบบ Hosted กับโค้ดส่วนตัว; ใช้ gitleaks (MIT)
สแกน Secret แทน TruffleHog (AGPL-3.0) และปิดการตรวจ Secret แบบออนไลน์ TypeScript Compiler API
เป็นทางเลือกสำหรับการวิเคราะห์ที่ต้องใช้ Type ในอนาคต

## 9. Third-party Integrations

| Provider | หน้าที่ในระบบ | ข้อจำกัดและมาตรการ |
| --- | --- | --- |
| Anthropic Claude API | Discovery, ช่วยเลือกความรู้ สร้างและตรวจสอบ Test Case<br>เสนอ Pattern ใหม่ และ (P1) สรุป Code Fact จากโค้ดที่<br>ปิดบัง Secret แล้ว | จำกัด Token และการใช้งาน<br>ตรวจสอบผลลัพธ์ และไม่ส่ง<br>ข้อมูลลับ |
| Cloudflare R2 | จัดเก็บเอกสาร Requirement และหลักฐานการทดสอบแบบ<br>Private ผ่าน S3-compatible API | จำกัดขนาดและพื้นที่ ตรวจสอบ<br>สิทธิ์ก่อนดาวน์โหลด ใช้ Signed<br>URL อายุสั้นหรือ Backend<br>Proxy |
| LINE Messaging API | แจ้งเตือนเมื่อมอบหมาย Bug หรือพร้อม Retest และใช้<br>LINE Login เป็นช่องทางยืนยันตัวตน | ตรวจสอบผู้รับ การเชื่อมบัญชี<br>และ Webhook Signature |
| Managed Sandbox (P2) | รันโค้ดหรือ Test Script ใน microVM ของ E2B หรือ<br>Vercel Sandbox ระหว่าง PoC | บัญชีแยก Spend Limit ปิด<br>เครือข่ายโดยค่าเริ่มต้น ไม่ส่ง<br>Secret (SEC-23) |

### 9.1 ขั้นตอนการเชื่อมต่อและการจัดการข้อผิดพลาด

R2: Backend ตรวจสอบสิทธิ์และไฟล์ก่อนจัดเก็บใน Private Bucket แล้วบันทึกข้อมูลอ้างอิงใน PostgreSQL เมื่อ
เปิดหรือลบไฟล์ต้องตรวจสอบสิทธิ์อีกครั้ง หากอัปโหลดไม่สำเร็จ ระบบจะไม่สร้างรายการหลักฐานที่ไม่มีไฟล์จริง

LINE: ผู้ใช้สมัครหรือเข้าสู่ระบบด้วย LINE Login ได้ หรือเชื่อมบัญชี LINE ภายหลัง การรับแจ้งเตือนต้องได้รับความ
ยินยอมและเพิ่มบัญชี LINE OA เมื่อมีงานที่ต้องแจ้ง ระบบจะตรวจสอบผู้รับและโควตาก่อนส่งข้อความ หากส่งไม่สำเร็จ
ระบบยังบันทึก Bug ได้ตามปกติและเก็บสถานะการส่ง

Claude: ตรวจสอบสิทธิ์ ข้อมูล และโควตาก่อนส่งคำขอ ตรวจโครงสร้างผลลัพธ์ก่อนบันทึก Draft หากหมดโควตาหรือ
บริการไม่ตอบสนอง ผู้ใช้ยังสร้าง Test Case ด้วยตนเองได้

Sandbox (P2): Orchestrator ตรวจงบและสิทธิ์ก่อนสร้าง Sandbox หากสร้างไม่สำเร็จ หมดเวลา หรือเกินงบ ระบบยกเลิก
งาน ทำลายสภาพแวดล้อม และบันทึกสถานะ โดยไม่กระทบข้อมูลการทดสอบด้วยตนเอง

## 10. Non-functional Requirements

| ID | เกณฑ์ตรวจรับ |
| --- | --- |
| NFR-01–06 | หน้าหลัก ≤3 วินาที; CRUD API P95 ≤500 ms; Pagination เริ่ม 20 รายการ; ทดสอบพร้อมกัน 10<br>ผู้ใช้; AI Timeout ≤120 วินาทีต่อคำขอพร้อมสถานะ; ไฟล์ ≤10 MB |
| NFR-07–15 | ป้องกัน Protected API, ตรวจ Role และ Project Isolation, ไม่พบ Secret ใน<br>Frontend/Repo/Log, ป้องกัน Input อันตราย, Private R2, ไม่ส่งข้อมูลลับ, ตรวจสอบประวัติได้ และ<br>ตรวจสอบ LINE Login/Linking/Webhook |
| NFR-16–21 | Responsive Desktop/Tablet/Mobile (1440/768/390 px), UI สม่ำเสมอ, Navigation, Form<br>Errors, Loading/Success/Error/Empty, แสดงเหตุผลและแหล่งความรู้ AI |
| NFR-22–27 | ไม่เผย Stack Trace/Secrets, Referential Integrity, Version Integrity, Core Flow ทำงานเมื่อ<br>Provider ล้มเหลว, ไม่อนุมัติ Output ผิด Schema, ป้องกัน Request ซ้ำ |
| NFR-28–34 | Modular Architecture, Type Checking/Lint, Swagger, Git History, Automated Tests สำหรับ<br>Business Logic, Provider Adapter, README ติดตั้งได้ |
| NFR-35 | (P1) Source Code zip ≤10 MB, หลังแตกไฟล์ ≤50 MB, ≤2,000 ไฟล์, ไฟล์เดียว ≤1 MB, อัตราบีบอัด<br>≤100 เท่า, ความลึกโฟลเดอร์ ≤20 ระดับ |
| NFR-36 | Discovery แสดงบริบทและคำถามแรก ≤60 วินาที และ Candidate ชุดแรก ≤120 วินาที พร้อมสถานะระหว่างรอ |
| NFR-37 | (P1) วิเคราะห์ Source Code ที่อยู่ในขนาดตาม NFR-35 เสร็จ ≤5 นาที พร้อมสถานะงาน |

ทดสอบประสิทธิภาพด้วยข้อมูลจำลองอย่างน้อย 1,000 รายการ โดยแยกเวลาตอบสนองของบริการภายนอกและ Cold
Start ของ Hosting ออกจากเวลาของ API หลัก

### 10.1 Software Acceptance Criteria

| ID | Scenario / Expected Result |
| --- | --- |
| AC-01–03 | สมัครและเข้าสู่ระบบด้วย Email/Password หรือ LINE ได้สิทธิ์ User; ไม่รวมบัญชีโดยไม่ได้ยืนยันตัว<br>ตน; สร้าง Project ได้ Owner; เพิ่ม/นำสมาชิกออกแล้วสิทธิ์ถูกต้อง; Owner จัดการทุกฟังก์ชันใน<br>Project ตามกฎและ Member ไม่สามารถอนุมัติหรือเปลี่ยนการตั้งค่า AI ได้ |
| AC-04–07 | อนุมัติ Requirement; แก้แล้วสร้าง Version; AI สร้าง Draft พร้อม Requirement Version, Skill<br>และแหล่งอ้างอิงที่ตรวจสอบได้; ปฏิเสธการอ้างอิงที่ไม่ถูกต้อง; Owner อนุมัติแล้วทดสอบได้ |
| AC-08–12 | FAIL สร้าง Bug เชื่อมผล; Assign แจ้ง LINE หากเชื่อม; Retest เก็บผลใหม่; FAIL Reopened;<br>PASS Owner ปิดได้ |
| AC-13–16 | เสนอ Pattern รอตรวจ; อนุมัติและ reuse ตามสิทธิ์; Archive Project ปิดการใช้งานปกติ;<br>Dashboard ตรงกับผลจริง |
| AC-17 | ผู้ใช้ที่ยังไม่มี Project เล่าธุรกิจแล้วได้ Draft Project, สรุปบริบท, คำถาม และ Candidate; Candidate<br>อนุมัติหรือ Execute ไม่ได้จนกว่า Requirement จะอนุมัติ |
| AC-18 | คำอธิบายที่ไม่มีกฎธุรกิจ AI ถามแทนการสร้าง Business Rule; Expected Result ที่ไม่มีที่มาแสดง "รอยืนยัน"<br>และอนุมัติไม่ได้ |
| AC-19 | เลือก ไม่เลือก เพิ่ม ลบ แก้ไข และขอเพิ่ม Candidate ได้ ต้นฉบับจาก AI ถูกเก็บไว้ และทุกการกระทำบันทึก<br>เป็น Learning Signal |
| AC-20 | Requirement Builder สร้าง Business Rule และ AC ที่อ้าง Confirmed Fact ทุกข้อ; อนุมัติแล้ว Candidate<br>เป็น Draft Test Case ผูก Requirement Version; แก้ Fact แล้วเกิด Version ใหม่และระบุเคสที่กระทบ |
| AC-21 | ธุรกิจที่ไม่มี Domain Pack ยังได้คำถามและ Candidate จาก General Knowledge พร้อมคำเตือน และร่าง<br>Domain Knowledge ใหม่รอ Admin อนุมัติ |
| AC-22 | (P1) Zip Bomb, Path Traversal และ Symlink ถูกปฏิเสธ; Secret ถูกปิดบังก่อนส่ง AI และผู้ใช้ตรวจก่อน<br>อนุญาต; ไม่มีการรันโค้ด; Code Fact แสดงไฟล์และบรรทัดเป็น Assumption |
| AC-23 | ข้อเสนอจาก Learning Signal แสดงหลักฐาน ไม่มีผลจนกว่าผู้มีสิทธิ์อนุมัติ และรายงานถึง Admin ไม่มี<br>เนื้อหาของ Private Project |
| AC-24 | (P2) PoC ผ่าน Gate: เครือข่ายขาออกถูกบล็อก, ไม่มี Secret/Environment Variable, เกินทรัพยากรแล้ว<br>ถูกหยุด และสภาพแวดล้อมถูกทำลายหลังรัน |
| INT-01–04 | Claude สร้าง Structured Output; R2 Upload/Download/Delete ตามสิทธิ์; LINE Login และ<br>Link/Send ถูกผู้รับ; จัดการข้อผิดพลาดจาก Provider ได้ |
| INT-05–06 | ไม่เปิดเผย Secrets และจำกัดการใช้งานตามโควตา |

### 10.2 Security Acceptance

ทดสอบการเข้าถึง API โดยไม่เข้าสู่ระบบ การเรียก Admin API โดยไม่มีสิทธิ์ การเข้าถึงข้อมูลข้ามโปรเจกต์ การเพิก
ถอนสิทธิ์สมาชิก XSS ไฟล์ต้องห้าม การรั่วไหลของ Secret, Prompt Injection, โควตา การรั่วไหลของข้อมูลจำลอง
การอนุมัติ Shared Pattern, Soft Delete, ความปลอดภัยของ LINE Login/Account Linking/Webhook, (v1.2) Prompt
Injection ผ่านคำอธิบายธุรกิจ, (P1) Zip Bomb, Zip Slip, Symlink, Secret ในโค้ด และ Prompt Injection หรืออักขระ
ที่มองไม่เห็นใน Comment/README และ (P2) การทดสอบ Gate ตามหัวข้อ 7.4 (รายการ P1/P2 ทดสอบเมื่อพัฒนาส่วน
นั้นแล้ว) โดย
แก้ไขปัญหาระดับ Critical และ High ที่พบก่อนเปิดสาธิต ทดสอบว่า Owner ประเมินและตั้งค่า AI ภายในโปรเจกต์ของ
ตนได้โดยไม่ข้ามข้อจำกัดระดับระบบ และ Admin ที่ไม่ได้เป็นสมาชิกไม่สามารถอ่านข้อมูล Private Project ได้

## 11. AI Evaluation & เกณฑ์พร้อมส่งมอบ

ใช้ชุดข้อมูลอ้างอิงที่มนุษย์ตรวจสอบแล้ว ร่วมกับการตรวจตามกฎและการตรวจผลโดยมนุษย์ เปรียบเทียบ Claude ที่
ใช้ Prompt ทั่วไปกับ Claude ที่ได้รับ Knowledge, Skill และ (Phase 2) Pattern ของระบบ โดยใช้รุ่นโมเดล โจทย์ และรูปแบบ
ผลลัพธ์เดียวกัน เก็บผลทั้งที่สำเร็จและไม่สำเร็จ และแยกชุดประเมินออกจากชุดที่ใช้ปรับปรุงระบบ

(v1.2) สมมติฐาน: Knowledge Base, Skill Library และ Pattern ทำให้ Test Case ครอบคลุมขึ้นโดยความถูกต้องไม่ลดลง
Phase 1 เปรียบเทียบ Baseline (Prompt ทั่วไป) กับ Full ของ Phase 1 คือ Knowledge + Skill (ตรงกับกลุ่ม
+Knowledge+Skill ใน Ablation จึงเทียบกับผล Phase 2 ได้) ส่วน Phase 2 ขยายเป็น
Ablation 4 กลุ่ม (FR-15.07): Baseline, +Knowledge, +Knowledge+Skill และ Full (+Pattern) เพื่อแยกผลของแต่ละ
ส่วน ผู้ประเมินให้คะแนนโดยไม่ทราบกลุ่ม (FR-15.08) ถือว่าสำเร็จเมื่อ Full มี
Scenario Coverage สูงกว่า Baseline อย่างน้อย 10 จุดเปอร์เซ็นต์ ช่วงความเชื่อมั่น 95% ของผลต่างแบบจับคู่ไม่คร่อม 0
และ Correctness ไม่ต่ำกว่า Baseline หากไม่ผ่านต้องรายงานตามจริง (BR-49) ผล Phase 1 มีเพียง 10 คู่โจทย์ จึงรายงาน
เป็นผลเบื้องต้นพร้อมช่วงความเชื่อมั่นตามจริง

| Metric | วิธีวัด / เป้าหมาย |
| --- | --- |
| Correctness | Test Case ถูกต้อง / ทั้งหมดที่ประเมิน ≥90% |
| Scenario Coverage | กรณีอ้างอิงที่ครอบคลุม / กรณีอ้างอิงทั้งหมด ≥85% |
| Traceability | Test Case อ้าง Requirement ถูกต้อง (หรือ Confirmed Fact ในขั้น Candidate) / ทั้งหมด =100%<br>สำหรับชุดที่รับเข้า |
| Schema Validity | Output ถูก Schema ก่อนรับเข้าระบบ 100%; รายงานอัตราผ่านดิบแยก |
| Selection Precision /<br>Recall | ความรู้เหมาะสม / ที่เลือก และความรู้เกี่ยวข้องที่เลือก / ที่เกี่ยวข้องทั้งหมด ≥85% ต่อ<br>Metric |
| Applicability Accuracy | ผลจำแนกถูกต้อง / ทั้งหมด ≥85% |
| Unsupported Expected<br>Result | 0 ในชุดที่อนุมัติ |
| Human Approval | 100% ของงานที่ต้องอนุมัติ |
| Cost / Latency | บันทึก Token, Cost per Task, เวลา และจำนวน Call |
| Unsupported Business<br>Rule (Discovery) | Business Rule ที่ไม่มี Confirmed Fact รองรับ = 0 ในชุดที่อนุมัติ; รายงานอัตราดิบก่อน<br>Validation แยก |
| Clarification Recall | ข้อมูลที่ขาดซึ่ง AI ถามได้ / ข้อมูลที่ขาดทั้งหมดในโจทย์ ≥80% |

เปรียบเทียบ Correctness, Coverage, Traceability, Cost และ Latency ระหว่างทุกกลุ่ม ส่วน Selection และ
Applicability ประเมินเฉพาะ Knowledge-Guided AI โดย Applicability Accuracy เริ่มวัดใน Phase 2 เมื่อมี Pattern

### 11.1 ชุดข้อมูลอ้างอิงและแผนประเมิน

(v1.2) ชุดประเมินประกอบด้วย 20 โจทย์คำอธิบายธุรกิจจาก Game, E-commerce, Authentication และ Business
Workflow อย่างละ 5 โจทย์ แต่ละโจทย์มี Confirmed Fact, Requirement และ Test Case อ้างอิงที่มนุษย์ตรวจแล้ว และ
ระบุข้อมูลที่จงใจละไว้เพื่อวัด Clarification Recall พร้อมชุดคำตอบที่กำหนดไว้ล่วงหน้าเพื่อตอบคำถามของ AI แทน
ผู้ใช้ ทำให้ทุกกลุ่มได้ข้อมูลเดียวกันและทำซ้ำได้ Phase 1 ใช้ 10 โจทย์จากชุดนี้ (ทุกกลุ่มธุรกิจ อย่างน้อย 2 โจทย์ต่อกลุ่ม) ×
Baseline กับ Full × 2 รอบ = 40 Workflows; Phase 2 ใช้ครบ 20 โจทย์ × 4 กลุ่ม × 3 รอบ = 240 Workflows; กลุ่มที่
ไม่มี Domain Pack (Game, Business Workflow) ใช้ตรวจ FR-07.12 ทั้งสอง Phase บันทึกค่าใช้จ่ายจริงและระบุจำนวน
รอบในรายงาน

(v1.1) แต่ละโจทย์ระบุกรณีอ้างอิงจาก Domain Pack (D01–D02) และกรณีด้านความปลอดภัย (K04–K06) ที่ควร
ต้องมี เพื่อวัด Scenario Coverage ให้ครอบคลุมเรื่องที่ ISTQB ไม่ได้กำหนด และมีอย่างน้อย 2 โจทย์ที่ฝังข้อความ
Prompt Injection ในเอกสาร Requirement เพื่อทดสอบ BR-53 เหตุผลการปฏิเสธจาก FR-12.08 ใช้วิเคราะห์
ข้อผิดพลาดของ AI แต่ไม่นำเข้าชุดประเมิน เพื่อแยกชุดประเมินออกจากชุดที่ใช้ปรับปรุงระบบ

### 11.2 เกณฑ์พร้อมส่งมอบ

Phase 1 (28 ธ.ค. 2569): ระบบต้องทำงานครบตาม Scope Freeze ของ Phase 1 (หัวข้อ 13.2) รวม AI-First Workflow
(FR-20–22) ผ่านข้อกำหนด DevNest (หัวข้อ 13.1) เชื่อมต่อบริการภายนอกทั้งสามได้จริง มีผลประเมิน Baseline เทียบ
Full ตามหัวข้อ 11.1 ผลทดสอบความ
ปลอดภัยและ Responsive Design พร้อม Swagger และ README และไม่มีข้อบกพร่องระดับ Critical หรือ High ที่
ทราบและยังไม่ได้แก้ไข Phase 2 ต้องครบ P0 ทั้งหมดพร้อมผล Ablation ส่วน P1/P2 ส่งตามแผนในหัวข้อ 13

## 12. Future Development & References

### 12.1 Future Development (ไม่ใช่ MVP)

แนวทางต่อยอด ได้แก่ Local Runner สำหรับประมวลผล Source Code ภายในสภาพแวดล้อมของผู้ใช้, การวิเคราะห์
ภาษาอื่นนอกจาก JS/TS และการวิเคราะห์แบบใช้ Type, การเปิด Sandbox ให้ผู้ใช้หลังผ่าน Gate, การทดสอบความ
ปลอดภัยขั้นสูง, การรองรับ AI หลาย Provider, การตรวจจับการบุกรุก และการตรวจสอบการจัดการข้อมูลโดยผู้ตรวจสอบ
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

แหล่งอ้างอิงด้านการออกแบบระบบ (v1.2) ใช้กำกับการออกแบบ ไม่ใช่ Knowledge ที่ AI ใช้สร้าง Test Case

[R01] NIST SP 800-190 Application Container Security Guide (2017) — https://csrc.nist.gov/pubs/sp/800/190/final

[R02] OWASP Docker Security Cheat Sheet — https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html

[R03] CIS Docker Benchmark v1.8.0 (2025) — https://www.cisecurity.org/benchmark/docker

[R04] OWASP File Upload Cheat Sheet — https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html

[R05] gVisor — https://gvisor.dev/docs/ ; Firecracker — https://github.com/firecracker-microvm/firecracker

[R06] Managed Sandbox (ตรวจ 8 ธ.ค. 2569): E2B — https://e2b.dev/pricing , https://docs.e2b.dev/network/internet-access ;
Vercel Sandbox — https://vercel.com/docs/vercel-sandbox/pricing ; Modal — https://modal.com/docs/guide/sandbox-security-and-isolation ;
Cloudflare Containers — https://developers.cloudflare.com/containers/pricing/

[R07] Static Analysis และ Secret Scanning: ast-grep — https://ast-grep.github.io/ ; tree-sitter — https://tree-sitter.github.io/ ;
gitleaks — https://github.com/gitleaks/gitleaks ; Semgrep Licensing — https://semgrep.dev/docs/licensing ;
CodeQL CLI License — https://github.com/github/codeql-cli-binaries/blob/main/LICENSE.md

## 13. Delivery Roadmap & Scope Freeze

หลักการ: คง Product Vision และ Requirement ทั้งหมดในเอกสารนี้ ไม่เพิ่ม Requirement ใหม่ หัวข้อนี้กำหนดเพียงว่า
Requirement ใดส่งมอบใน Phase ใด

### 13.1 ข้อกำหนด DevNest ที่ Phase 1 ต้องผ่าน

ตามเอกสารข้อกำหนด Personal Project และรายละเอียดการสอบ (ตรวจ 8 ธ.ค. 2569)

| ข้อกำหนด | Requirement ที่รองรับ |
| --- | --- |
| Next.js, NestJS, Prisma, Tailwind, React Hook Form + Zod, Swagger, Git + GitHub | หัวข้อ 8 |
| สมัคร เข้าสู่ระบบ Session/Token, Protected Routes และอย่างน้อย 2 Role | FR-01, SEC-01–04 (Admin/User และ<br>Owner/Member) |
| CRUD, แก้ไข/ลบพร้อม Cascade หรือ Soft Delete, Pagination | FR-02–06, หัวข้อ 6.5 |
| อย่างน้อย 2 ชุดข้อมูลนอกเหนือ Auth ที่สัมพันธ์กันและมี Status เปลี่ยนตาม Flow | Project → Requirement → Test Case →<br>Execution → Bug และ Discovery/Candidate<br>(หัวข้อ 6.4) |
| อย่างน้อย 2 Core Feature นอกเหนือ Auth | AI-First Workflow (FR-20–22), Test Execution<br>และ Bug (FR-05–06) |
| บริการภายนอกอย่างน้อย 3 ราย ต่างประเภทกัน | Claude API (AI), Cloudflare R2 (File Storage),<br>LINE (Social Login และ Notification) |
| สอบ Coding และตอบคำถามเรื่องโค้ด การเชื่อม API และเหตุผลการออกแบบ (28 ธ.ค. 2569) | หลักการ Explainability ในหัวข้อ 13.3 |

ข้อที่ต้องยืนยันกับ TA ก่อนเริ่มพัฒนา: ข้อกำหนดระบุว่าบริการที่สอนในหลักสูตรไม่นับเป็น Third-party ต้องยืนยันว่า
Claude API, R2 และ LINE นับได้ทั้งสามราย ภายใน 17 ธ.ค. 2569 หากรายใดนับไม่ได้ Owner เลือกบริการทดแทนประเภท
เดียวกันก่อนเริ่มพัฒนา ตามการควบคุม Scope ในหัวข้อ 13.6

### 13.2 Scope Freeze — Phase 1: Graduation Project (ส่งมอบ 28 ธ.ค. 2569)

เป้าหมาย: ระบบที่ทำงานได้จริงตั้งแต่เล่าธุรกิจจนถึงทดสอบและติดตาม Bug โดยรักษาหัวใจของ AI-First Workflow และ
Owner อธิบายได้ทุกส่วน

| กลุ่ม | Must (ต้องมีวันส่ง) | Should (ทำเมื่อ Must เสร็จ มิฉะนั้นย้ายไป Phase 2) |
| --- | --- | --- |
| ผู้ใช้และโปรเจกต์ | FR-01.01–01.04, 01.06–01.07; FR-02.01–02.07 (ผู้ใช้ทิ้ง Draft Project<br>เองได้) | FR-01.05; Archive อัตโนมัติตาม BR-61 |
| AI-First Workflow | FR-20.01 (ข้อความ), FR-20.02–20.05, 20.07–20.09; FR-20.06 เฉพาะ Knowledge และ Skill;<br>FR-21.01–21.05, 21.07–21.08; FR-22.01–22.05 | FR-20.01 (เอกสาร), FR-21.06, FR-22.06 |
| Requirement และ Test Case | FR-03.01–03.03, 03.05–03.07, 03.09; FR-04.01–04.08 | FR-03.04 (นำเข้าไฟล์), FR-03.08 |
| ทดสอบและ Bug | FR-05.01–05.07; FR-06.01–06.09 | – |
| Knowledge และ Skill | FR-07.01–07.02, 07.07–07.08, FR-07.09 (Field Tier), FR-07.11, FR-07.12 เฉพาะ<br>การทำงานต่อพร้อมคำเตือน (ข้อมูลตั้งต้น General K01–K08 และ Domain<br>D01–D02 นำเข้าด้วย Seed Script ในสถานะอนุมัติ); FR-08.01–08.03,<br>08.05–08.06 (Skill P0 ในหัวข้อ 4.1); FR-09.01–09.06 | FR-07.03–07.06, FR-08.04 (หน้าจอ<br>อนุมัติและ Version); FR-07.10 (Project<br>Knowledge นอกเหนือ Confirmed Fact) |
| AI Generation และ Validation | FR-12.01–12.08 (ไม่รวม Pattern); FR-13.01–13.07 | – |
| Learning และ Evaluation | FR-14.09; ประเมิน Baseline เทียบ Full ด้วย Script และรายงาน: FR-15.01 (ชุด<br>โจทย์เก็บใน Repository), FR-15.02–15.03, 15.08–15.09 | FR-15.05–15.06, FR-16.06 (หน้าจอผล<br>ประเมินในระบบ), FR-15.10 |
| Dashboard และบริการภายนอก | FR-16.01–16.04, 16.07; FR-17.01–17.07 | FR-17.08–17.09 |
| ความปลอดภัยและคุณภาพ | SEC-01–18, SEC-21, SEC-24 (ส่วนที่เกี่ยวกับ Phase 1); NFR-01–34 (ยกเว้น<br>การทดสอบโหลด), NFR-36; AC-01–12, AC-13–16 ยกเว้นส่วน Pattern, AC-17–19,<br>AC-20 ยกเว้นการแก้ Fact หลังอนุมัติ, AC-21 ยกเว้นการร่าง Domain<br>Knowledge; หัวข้อ 10.2 ยกเว้น P1/P2 และ Shared Pattern; ส่วนการตั้งค่า<br>AI ของ Owner ใน AC-01–03, SEC-02 และ 10.2 ทดสอบเมื่อมี FR-15.04 | การทดสอบโหลดใน NFR-01–06 (10<br>ผู้ใช้พร้อมกัน, ข้อมูล 1,000 รายการ) |

ไม่อยู่ใน Phase 1: FR-10, FR-11, FR-14.01–14.08, FR-14.10–14.12, FR-15.04, FR-15.07, FR-16.05, FR-18,
FR-19, FR-23, FR-24, Feature Knowledge ที่ยังไม่มีข้อมูลตั้งต้น และกฎที่ใช้กับ Pattern (BR-33–34, BR-40–46) ระบบยังเก็บ Field Tier และ Learning Signal
ไว้ตั้งแต่ Phase 1 เพื่อไม่ต้องย้ายข้อมูลใน Phase 2

กำหนดการ Phase 1

| วันที่ | ผลงาน |
| --- | --- |
| 8 ธ.ค. | SRS v1.2 อนุมัติและ Scope Freeze |
| 11 ธ.ค. | ER Diagram ครอบคลุม Entity ใหม่ของ v1.2 (Discovery Session, Confirmed Fact, Test Case<br>Candidate, Learning Signal และ Tier ของ Knowledge) |
| 15 ธ.ค. | Figma ปรับหน้าจอ Discovery, Selection และ Requirement Builder ให้ตรง AI-First Workflow |
| 15–17 ธ.ค. | เตรียม 10 โจทย์ประเมินพร้อมคำตอบอ้างอิงและชุดคำตอบคำถาม, นัดผู้ประเมินภายนอก และยืนยัน<br>Third-party กับ TA (ไม่ใช่งานพัฒนา) |
| 18 ธ.ค. | เริ่มพัฒนา |
| 21 ธ.ค. (Progress 1) | Auth (Email และ LINE Login), Role, Project/Draft Project, Prisma Schema, Swagger,<br>Seed Knowledge/Skill และ Deploy ได้ |
| 23 ธ.ค. (Progress 2) | Discovery → Confirmed Fact → Candidate → Selection → Requirement Builder → อนุมัติ → Test<br>Case พร้อม Validation และการเชื่อม Claude |
| 25 ธ.ค. (Progress 3) | Execution, Bug, หลักฐานบน R2, แจ้งเตือน LINE, Dashboard และ Responsive |
| 26–27 ธ.ค. | ประเมิน Baseline เทียบ Full และส่งตัวอย่างให้ผู้ประเมินภายนอก, ทดสอบความปลอดภัย, README, ซ้อม<br>อธิบายโค้ดและเตรียมสอบ Coding, หยุดเพิ่มฟีเจอร์ |
| 28 ธ.ค. | สอบ Project |

### 13.3 หลักการ Explainability สำหรับ Phase 1

ไม่มี Worker, Queue หรือ Sandbox ใน Phase 1; การเลือกความรู้ใช้ Metadata และกฎที่อ่านได้ก่อนให้ AI ประเมิน; Prompt,
Output Schema และกฎ Validation เก็บใน Repository; ทุกการเรียก AI ผ่าน Adapter เดียว และ Business Rule สำคัญ
(BR-10, BR-15, BR-35, BR-36, BR-54, BR-59) มี Automated Test Owner ต้องอธิบาย Data Flow ตั้งแต่คำอธิบายธุรกิจจน
ถึง Test Case ได้

### 13.4 Phase 2: Professional Portfolio (มกราคม 2570)

ครบ P0 ที่เหลือ: FR-10, FR-11, FR-14.01–14.06, FR-14.10–14.12, FR-07.12 ส่วนร่างความรู้, FR-15.04, FR-15.07,
FR-16.05, ส่วน Pattern ของ FR-12.02 และ FR-20.06, รายการ Should ที่ยังไม่ทำ, AC ส่วนที่
เลื่อนจาก Phase 1 (AC-13–14 ส่วน Pattern, AC-20–21) และ AC-23 พร้อม Ablation 240 Workflows

P1: FR-23 Static Code Analysis พร้อม SEC-19–22, NFR-35, NFR-37 และ AC-22, Pairwise (K11), FR-18 Playwright,
ชุดความรู้ K09–K10 และ FR-14.07–14.08

P2: FR-24.01–24.07 Design Study และ PoC ในบัญชีแยก พร้อม SEC-23 และ AC-24 โดยยังไม่เปิดให้ผู้ใช้ (FR-24.08)

งานนำเสนอ: Demo ออนไลน์, รายงานผลประเมิน AI และ README ที่อธิบายการตัดสินใจทางเทคนิค

### 13.5 Phase 3: Commercial Product

เปิด Sandbox ให้ผู้ใช้หลังผ่าน Go/No-Go Gate (FR-24.08), FR-19 Automated Testing และแนวทางในหัวข้อ
12.1 (Local Runner, ภาษาอื่น, การทดสอบความปลอดภัยขั้นสูง, หลาย AI Provider) การทำเชิงพาณิชย์ต้องจัดทำ SRS
ฉบับใหม่สำหรับเรื่องที่เอกสารนี้ไม่ครอบคลุม เช่น การคิดค่าบริการและข้อตกลงระดับบริการ

### 13.6 การควบคุม Scope

หลัง Merge ฉบับนี้ ขอบเขต Phase 1 ถูก Freeze การเพิ่มหรือเปลี่ยนต้องมีการตัดสินใจของ Owner เป็นลายลักษณ์อักษร
และย้ายงานขนาดใกล้เคียงกันออกไป Phase ถัดไป การแก้ Bug และการปรับข้อความไม่ถือเป็นการเปลี่ยน Scope หาก
งาน Must เสี่ยงไม่ทัน ให้ตัดรายการ Should ก่อน แล้วจึงลดความละเอียดของ UI โดยไม่ตัด AI-First Workflow, Validation
และกฎความปลอดภัย
