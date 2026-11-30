
# Certificate Authority (CA)

## 1. Keyword

**Certificate Authority (CA)** (เซอร์ทิฟิเคต ออธอริตี) - หน่วยงานออกใบรับรองดิจิทัล


## 2. นิยามตาม CISSP Glossary (ISC2)

**Original Definition**

> An entity trusted by one or more users as an authority that issues, revokes, and manages digital certificates to bind individuals and entities to their public keys.

**คำแปลภาษาไทย**

Certificate Authority (CA) หมายถึง หน่วยงานที่ได้รับความไว้วางใจจากผู้ใช้งานให้ทำหน้าที่เป็นผู้มีอำนาจในการออก เพิกถอน และจัดการใบรับรองดิจิทัล เพื่อเชื่อมโยงตัวตนของบุคคลหรือองค์กรเข้ากับกุญแจสาธารณะของบุคคลหรือองค์กรนั้น

Source: [ISC2 – CISSP Student Glossary](https://www.isc2.org/Certifications/CISSP/CISSP-Student-Glossary)

## 3. นิยามจากแหล่งข้อมูลอื่น

**National Institute of Standards and Technology (NIST) – Computer Security Resource Center**

**Original Definition**

> A trusted entity that issues and revokes public key certificates.

**คำแปลภาษาไทย**

Certificate Authority (CA) หมายถึง หน่วยงานที่ได้รับความไว้วางใจให้ทำหน้าที่ออกและเพิกถอนใบรับรองกุญแจสาธารณะ (Public Key Certificate) โดยมีบทบาทสำคัญในการสร้างความน่าเชื่อถือให้กับระบบโครงสร้างพื้นฐานกุญแจสาธารณะ (Public Key Infrastructure: PKI)

Source: [NIST – Certificate Authority (CA)](https://csrc.nist.gov/glossary/term/certificate_authority)

## 4. คำแปลด้วย GenAI (Generative AI)

### 4.1 ChatGPT

Certificate Authority (CA) หมายถึง หน่วยงานหรือองค์กรที่ได้รับความไว้วางใจให้ทำหน้าที่ออก จัดการ และเพิกถอนใบรับรองดิจิทัล โดยใบรับรองดังกล่าวใช้ยืนยันความสัมพันธ์ระหว่างตัวตนของบุคคล องค์กร หรือเว็บไซต์กับกุญแจสาธารณะ ช่วยให้ระบบต่าง ๆ สามารถตรวจสอบตัวตนและสร้างความน่าเชื่อถือในการติดต่อสื่อสารผ่านเครือข่ายอินเทอร์เน็ตได้

### 4.2 Google Gemini

Certificate Authority (CA) หมายถึง หน่วยงานกลางที่ทำหน้าที่รับรองความถูกต้องของตัวตนในโลกดิจิทัล โดยดำเนินการตรวจสอบข้อมูลของผู้ขอใบรับรองก่อนออกใบรับรองดิจิทัล (Digital Certificate) เพื่อยืนยันว่ากุญแจสาธารณะนั้นเป็นของบุคคล องค์กร หรือเว็บไซต์ที่ระบุไว้จริง นอกจากนี้ยังมีหน้าที่จัดการอายุการใช้งานและเพิกถอนใบรับรองเมื่อพบว่ามีความเสี่ยงหรือไม่สามารถเชื่อถือได้อีกต่อไป

## 5. ตัวอย่าง Certificate Authority ในโลกความเป็นจริง

### ตัวอย่างที่ 1: การเข้าใช้งานเว็บไซต์ HTTPS

เมื่อผู้ใช้งานเข้าเว็บไซต์ที่มี HTTPS เบราว์เซอร์จะตรวจสอบใบรับรองดิจิทัลของเว็บไซต์ว่ามีความถูกต้องและออกโดย Certificate Authority ที่ได้รับความไว้วางใจหรือไม่ เพื่อช่วยยืนยันว่าเว็บไซต์เป็นเว็บไซต์ที่ระบุไว้จริง และช่วยป้องกันการแอบอ้างตัวตนของเว็บไซต์

### ตัวอย่างที่ 2: การออกใบรับรองให้กับพนักงานในองค์กร

องค์กรสามารถใช้ Certificate Authority เพื่อออกใบรับรองดิจิทัลให้กับพนักงาน สำหรับใช้ยืนยันตัวตนก่อนเข้าสู่ระบบภายในองค์กร เช่น ระบบเครือข่าย ระบบอีเมล หรือระบบจัดการข้อมูล ช่วยลดความเสี่ยงจากการเข้าถึงระบบโดยบุคคลที่ไม่ได้รับอนุญาต

### ตัวอย่างที่ 3: การลงลายมือชื่อดิจิทัล (Digital Signature)

เมื่อบุคคลต้องการลงลายมือชื่อดิจิทัลในเอกสารอิเล็กทรอนิกส์ สามารถใช้ใบรับรองดิจิทัลที่ออกโดย Certificate Authority เพื่อยืนยันตัวตนของผู้ลงนาม และช่วยให้ผู้รับสามารถตรวจสอบความถูกต้องของลายมือชื่อและเอกสารได้

## 6. แหล่งอ้างอิง

1. ISC2, "CISSP Student Glossary – Certificate Authority (CA)." [Online]. Available: https://www.isc2.org/Certifications/CISSP/CISSP-Student-Glossary

2. National Institute of Standards and Technology (NIST), "Certificate Authority (CA) – CSRC Glossary." [Online]. Available: https://csrc.nist.gov/glossary/term/certificate_authority

3. Internet Engineering Task Force (IETF), "Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile," RFC 5280. [Online]. Available: https://www.rfc-editor.org/rfc/rfc5280.html

4. ChatGPT – Generative AI.

5. Google Gemini – Generative AI.
