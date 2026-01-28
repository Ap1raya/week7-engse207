# 📋 API Contract - Contact Manager

**Version:** 1.0  
**ตกลงเมื่อ:** Phase 0 (ก่อนเริ่มพัฒนา)

## Response Format

### Success Response
```json
{ "success": true, "data": <any>, "message": "...", "count": <number> }
{ "success": false, "error": "ข้อความ error" }
{ "success": true, "data": [...], "count": 3 }

📢 **สมศักดิ์:** "API Contract ตกลงเรียบร้อย ผมจะสร้าง repo ก่อน"

---

## 📅 Day 1: แต่ละคนพัฒนางานของตัวเอง

### 🚀 Step 1.1: สมศักดิ์ - สร้าง Repository

> 👤 **ผู้ทำ:** สมศักดิ์  
> ⏸️ **สมชาย + สมหญิง:** รอจนกว่าจะเสร็จ

```bash
# สร้างโฟลเดอร์
mkdir -p ~/docker-workshop/contact-manager
cd ~/docker-workshop/contact-manager

# Init Git
git init
cat > .gitignore << 'EOF'
# Dependencies
node_modules/

# Environment
.env
.env.local

# Logs
*.log
npm-debug.log*

# Database
*.db

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db
