## Integrity Checking in Linux

### ขั้นตอนการทดลอง

#### 1. สร้างไฟล์และเขียนข้อความลงในไฟล์

```bash
echo "Hello LN" > Chettha.txt
```

#### 2. แสดงเนื้อหาภายในไฟล์

```bash
cat Chettha.txt
```

**ผลลัพธ์**

```text
Hello LN
```

#### 3. ตรวจสอบค่า Hash ก่อนแก้ไขไฟล์

```bash
sha256sum Chettha.txt
```

**ผลลัพธ์**

```text
b2bebeaf03b40f614a890e8c26f0ea7672e6a710f5e3dff2fd4ef6da95a5186a  Chettha.txt
```

#### 4. แก้ไขเนื้อหาภายในไฟล์

```bash
echo Chettha > Chettha.txt
```

#### 5. แสดงเนื้อหาหลังแก้ไขไฟล์

```bash
cat Chettha.txt
```

**ผลลัพธ์**

```text
Chettha
```

#### 6. ตรวจสอบค่า Hash หลังแก้ไขไฟล์

```bash
sha256sum Chettha.txt
```

**ผลลัพธ์**
```text
c64c0ea5c931ea4c16d37ea9b30a621058e215386249eab3f2d2f7c5995dc3fa  Chettha.txt
```

<img width="722" height="485" alt="image" src="https://github.com/user-attachments/assets/682e9104-f6e9-4942-a1e5-7b5905e78895" />
