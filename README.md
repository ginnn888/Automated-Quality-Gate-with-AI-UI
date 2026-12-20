# Automated Quality Gate · Web UI

ระบบช่วยตรวจคุณภาพโค้ดในGithub Pull Request ประกอบด้วย Web UI สำหรับเชื่อมต่อ GitHub และตั้งค่า กับ GitHub Action สำหรับตรวจโค้ด สร้างและรัน tests วัด coverage และรายงานผล รองรับ ภาษาJavaScript

## Directory Tree

```text
├── docs/                               # เอกสารและภาพประกอบ
├── src/
│   ├── app/                            # หน้าเว็บและ API routes
│   ├── components/                     # ส่วนประกอบและแบบฟอร์มของ UI
│   └── lib/                            # GitHub, session, config และการติดตั้ง
├── tests/                              # Tests ของ Web UI
├── package.json
│ 
├── final_reports                           # รายงานฉบับสมบูรณ์เเละบทคัดย่อ
│   ├── 69-1_CS403_68-2_21_ssr-s2
│   ├── final_reports/69-1_CS403_68-2_21_ssr-s2_abstract_th.txt
│   ├── 69-1_CS403_68-2_21_ssr-s2I_abstract_en
├── Demo                                    # ตัวอย่างการติดตั้งเเละใช้ระบบ
│   ├── 69-1_CS403_68-2_21_ssr-s2_demo_link.txt
├   ├── Example files for demo.zip          # ตัวอย่างไฟล์jsเเละspecเพื่อใช้ทดสอบระบบ
├── README.md                               # คู่มือการใช้งาน

```

## ซอฟต์แวร์และบัญชีที่จำเป็น

สำหรับผู้ใช้งานระบบ:

- เว็บเบราว์เซอร์และอินเทอร์เน็ต
- บัญชี GitHub ที่มีสิทธิ์ดูแล repository เป้าหมาย
- API key จาก Gemini
- (optional)Sonar project key,Sonar organization,Sonar token ใน sonar ให้ปิดfunction Automatic analysis **Project → administration → Analysis method → turn off Automatic analysis**

## วิธีติดตั้ง Web UI บนเครื่อง (Local)

หัวข้อนี้ใช้สำหรับเปิด Web UI บนเครื่องของผู้พัฒนา โดยส่วนตรวจโค้ดและรัน tests จริงยังทำงานผ่าน GitHub Actions ใน repository เป้าหมาย

### 1. เตรียมเครื่อง

- ติดตั้ง Node.js 22 ขึ้นไป (มาพร้อม npm)
- มีบัญชี GitHub และสิทธิ์ดูแล repository ที่ต้องการเชื่อมต่อ
- clone github repo ของกลุ่มเรา
- เปิด PowerShell แล้วเข้าโฟลเดอร์ ที่ clone repository มา:

```powershell
npm ci
```

### 2. สร้าง GitHub App สำหรับเครื่อง local

ใน GitHub เปิด **Settings → Developer settings → GitHub Apps → New GitHub App** 
 แล้วกรอกค่าต่อไปนี้:

| ช่อง | ค่า |
| --- | --- |
| Homepage URL | `http://localhost:3000` |
| Redirect URI | `http://localhost:3000/api/auth/callback` |
| Setup URL | `http://localhost:3000/api/github/return` |
| Redirect on update | เปิด |

ในส่วน **Repository permissions** ตั้งค่าดังนี้:

| Permission | Access |
| --- | --- |
| Contents | Read and write |
| Pull requests | Read and write |
| Secrets | Read and write |
| Workflows | Read and write |
| Metadata | Read-only (บังคับ) |

จากนั้นกด **Create GitHub App** หรือ **Save changes** ตามหน้าที่แสดง

### 3. คัดลอกค่าจาก GitHub App

เปิดหน้า Settings ของ App แล้วนำค่าต่อไปนี้ไปใช้:

- `GITHUB_CLIENT_ID`: ค่า **Client ID** ของ App (ไม่ใช่ App ID)
- `GITHUB_CLIENT_SECRET`: ในหัวข้อ **Client secrets** กด **Generate a new client secret** แล้วคัดลอกค่าที่แสดง
- `GITHUB_APP_SLUG`: คือส่วนท้ายของ URL Github App เช่น `https://github.com/settings/apps/automated-code-quality-gate-app` ให้ใช้ `automated-code-quality-gate-app`


### 4. ตั้งค่า `.env.local`

สร้างไฟล์ `.env.local` แล้วกรอกค่าเหล่านี้หรือcopyจากไฟล์ `.env.example` :

```dotenv
APP_URL=http://localhost:3000
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GITHUB_APP_SLUG=
SESSION_SECRET=
```

ใส่ Client ID, Client Secret และ App slug จากขั้นก่อนหน้า หลัง `SESSION_SECRET=` ต้องใส่ค่าสุ่มที่สร้างจากคำสั่งใน PowerShell ด้านล่าง ไม่ใช่ใส่ตัวคำสั่งลงในไฟล์:

```powershell
node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"
```

คัดลอกผลลัพธ์ที่พิมพ์ออกมาไปใส่ใน `SESSION_SECRET` 

### 5. เปิด Web UI และเชื่อมต่อ

กลับไปที่ PowerShell ในโฟลเดอร์ Web UI แล้วรัน:

```powershell
npm run dev
```

เปิด `http://localhost:3000` แล้วกด Sign in with GitHub


## เตรียม Private Repository และข้อกำหนดสำหรับสร้าง Unit Tests

ก่อนติดตั้ง Quality Gate ให้เตรียม *private* repository ของโปรเจกต์ดังนี้:


- ไฟล์ JavaScript ที่ต้องการตรวจสอบให้วางไว้ใต้โฟลเดอร์ `src/` เช่น `src/math.js` (สามารถดาวน์โหลดไฟล์ตัวอย่างได้จากไฟล์ zip ที่ folder Demo)

### เตรียม spec ให้ AI ใช้สร้าง tests (optional)

เขียน spec เป็นไฟล์ Markdown ใน `docs/specs/` โดยใช้รูปแบบต่อไปนี้:

- `docs/specs/project.md` เป็นข้อกำหนดร่วมที่ใช้กับ source ทุกไฟล์ เช่น รูปแบบข้อมูล มาตรฐานร่วม หรือพฤติกรรมที่ทุก module ต้องรักษา
- ข้อกำหนดเฉพาะไฟล์ให้วางตาม path ของ source โดยเปลี่ยนนามสกุล `.js` เป็น `.md` เช่น `src/math.js` ใช้ `docs/specs/src/math.md`
- ระบบส่งทั้ง spec ร่วมและ spec เฉพาะไฟล์ให้ AI เมื่อมีไฟล์นั้น โดย spec เฉพาะไฟล์มีผลกับ source ที่ตรงกันเท่านั้น แต่ละไฟล์ spec ควรมีขนาดไม่เกิน 20 KB

ตัวอย่างโครงสร้าง:

```text
my-project/
├── src/
│   ├── math.js
│    
└── docs/
    └── specs/
        ├── project.md
        └── src/
            ├── math.md
```

ใน spec ให้ระบุพฤติกรรมที่คาดหวังให้ชัดเจน เช่น requirement, input/output, เงื่อนไขผิดพลาด และ edge cases ตัวอย่างสำหรับ `src/math.js`:

```markdown
# Specification: src/math.js

1. [REQ-MATH-001] add(a, b) ต้องคืนผลบวกของตัวเลขสองจำนวน
   - add(2, 3) ต้องได้ 5
   - add(-2, 3) ต้องได้ 1
   - หาก argument ไม่ใช่ตัวเลข ให้ throw TypeError
2. [REQ-MATH-002] divide(a, b) ต้อง throw Error เมื่อ b เป็น 0
```

การใส่รหัส requirement เช่น `REQ-MATH-001` ช่วยให้ระบุข้อกำหนดในชื่อ tests และตรวจย้อนกลับได้ ระบุผลลัพธ์และกรณีขอบเขตที่ต้องการแทนการเขียนคำกว้าง ๆ เช่น “ต้องทำงานถูกต้อง” หากไม่มี spec ระบบยังสร้าง tests จาก source code ได้ แต่ผลลัพธ์อาจไม่ครอบคลุมกฎทางธุรกิจที่ไม่ได้ระบุไว้

## วิธีติดตั้งโปรแกรมลงใน repository ที่ต้องการตรวจ

1. เปิด Web UI เเล้วเข้าสู่ระบบด้วย GitHub
2. อนุญาต GitHub App ให้เข้าถึง repository เป้าหมาย โดยให้สิทธิ์ที่จำเป็นต่อการอ่านโค้ด สร้าง Pull Request และตั้งค่า repository
3. เลือก repository ที่ต้องการติดตั้ง
4. กำหนด coverage threshold แล้วกรอก API key ในขั้นเชื่อมต่อบริการ ระบบจะบันทึก key เป็น GitHub repository secret
5. หากต้องการใช้ SonarCloud ให้เปิดตัวเลือกและกรอก Project key, Organization และ token
6. กด **Install / อัปเดต** เพื่อให้ระบบสร้าง Pull Request ที่มี workflow และไฟล์ตั้งค่าที่จำเป็นไปที่ repository ที่เลือก
7. เปิด Pull Request ที่สร้างขึ้น ตรวจสอบการเปลี่ยนแปลง แล้ว merge ด้วยตนเอง เพียงเท่านี้ GitHub Action จะถูกติดตั้งใน repository

## ไฟล์ที่ระบบติดตั้งและหน้าที่ของแต่ละไฟล์

เมื่อกด **Install / อัปเดต** เว็บไซต์จะสร้าง Pull Request สำหรับติดตั้งไฟล์ที่จำเป็น โดยรายการจริงขึ้นกับชนิดโปรเจกต์และไฟล์ที่มีอยู่แล้ว:

| ไฟล์/โฟลเดอร์ | หน้าที่ |
| --- | --- |
| `.github/workflows/quality-gate.yml` | สั่ง GitHub Actions ให้เริ่มตรวจเมื่อมี Pull Request หรือมีการอัปเดตโค้ด โดยการทำงานของระบบจะอิงจาก repository Automate-Code-Quality-Gate-with-AI ที่ถูกเผยเเพร่ผ่าน github marketplace|
| `config_cov.json` | กำหนด coverage ขั้นต่ำทั้งโปรเจกต์และรายไฟล์ |
| `jest.config.cjs` | กำหนดได้ว่า Jest จะหาไฟล์ทดสอบที่ไหน |
| `audit-resolve.json` | บันทึกข้อยกเว้นช่องโหว่ npm audit ที่อนุมัติไว้อย่างมีเหตุผลและวันหมดอายุ |
| `package.json`, `package-lock.json` | เพิ่มหรือเตรียม Jest และ dependencies ที่จำเป็นสำหรับ JavaScript เมื่อยังไม่มีค่าที่ใช้ได้ ระบบจะรักษา dependencies เดิมและไม่เขียนทับโดยไม่จำเป็น |
| `sonar-project.properties` | ตั้งค่า SonarCloud เพิ่มเมื่อเปิดใช้ SonarCloud |

ระหว่างตรวจ Pull Request งาน Action จะสร้างไฟล์ tests เพื่อให้ review ได้พร้อมกับ source: JavaScript tests จะอยู่ใต้ `Test/quality-gate/` ตาม path ของ source ไฟล์ tests เหล่านี้อยู่ใน Pull Request การทำงานหลังจากติดตั้งระบบ ไม่ใช่ Pull Request ติดตั้งครั้งแรก

### อนุญาตรายการจาก npm audit ด้วย audit-resolve.json

โดยปกติ Quality Gate จะไม่ผ่านเมื่อ `npm audit` พบช่องโหว่ระดับ High หรือ Critical หากตรวจสอบแล้วต้องการยอมรับความเสี่ยงของ advisory รายการใดชั่วคราว ให้ระบุชื่อที่ต้องการยกเว้นใน `audit-resolve.json` ที่ root ของ repository:

เพิ่มรายการใน `decisions` ตัวอย่าง:

```json
{
  "decisions": [
    "minimatch",
    "undici"
  ]
}
```

### ปรับ coverage ด้วย config_cov.json

ไฟล์ `config_cov.json` อยู่ที่ root ของ repository และใช้กำหนดเกณฑ์ coverage ของ **statements** เป็นจำนวนเต็มตั้งแต่ 1 ถึง 100:

```json
{
  "global": 80,
  "complexity": {
    "global": 10,
    "files": {}
  },
  "files": {
    "src/math.js": 90
  }
}
```

- `global` คือ coverage ขั้นต่ำรวมของ source ทั้งหมดใน `src/`; ตัวอย่างนี้กำหนด 80%
- `files` คือเกณฑ์เฉพาะไฟล์ โดยใช้ path จาก root ของ repository เช่น `src/math.js`; ตัวอย่างกำหนด `src/math.js` อย่างน้อย 90%
- ถ้าไม่ระบุไฟล์ใน `files` ระบบใช้เกณฑ์ `global` กับไฟล์นั้น
- ค่าเฉพาะไฟล์ที่กำหนดจะต้องผ่านพร้อมกับเกณฑ์รวม หากต่ำกว่าเกณฑ์ข้อใดข้อหนึ่ง Quality Gate จะไม่ผ่าน

แก้ตัวเลขให้ตรงนโยบายของโปรเจกต์ แล้ว commit การเปลี่ยนแปลง `config_cov.json` ใน Pull Request การติดตั้งหรือกดอัปเดตจะปรับค่า `global` ตามที่เลือกบนเว็บ และคงเกณฑ์รายไฟล์เดิมที่มีอยู่ไว้

## วิธีใช้งาน

1. หลัง merge Pull Request ติดตั้งแล้ว ให้สร้างbranchใหม่ขึ้นมาเเละลองเเก้ไขไฟล์javascript ในfolder src ของbranchใหม่ที่สร้าง หลังจากนั้นให้เปิด Pull Request จาก branch ใหม่ที่มีการแก้ไขโค้ด ขอ pullrequest มาที่ main
2. GitHub Actions จะเริ่ม workflow เพื่อตรวจโค้ด สร้างและรัน tests และวัด coverage ตามค่าที่ตั้งไว้ วัดความซับซ้อนของโค้ด ตรวจสอบlibrary เเละ Ai code review
3. ตรวจผลในหน้า Pull Request จะมี comment ผลลัพธ์เเสดง 
4. เมื่อ review โค้ดและผลตรวจเรียบร้อย จึง merge Pull Request ด้วยตนเอง
5. หากพบปัญหาของcodeให้แก้ไขปัญหาตามผลตรวจ แล้วเปิด pull request ใหม่
