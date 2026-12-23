# COSMIC TASK
React + Vite personal mission manager. No backend required. 
Run `npm install` then `npm run dev`. For production, `npm run build`.
Mission data is browser-local (LocalStorage key cosmic-task-v1); it does not sync between devices. The example contains five demo tasks and can be cleared in Settings. Completed missions equal captured cows. Reopening or deleting a completed mission reduces the counter. All original pixel art is rendered on a canvas.

The field displays one cow per Pending or In Progress mission, independent of list filtering. Completing a task abducts its cow once and removes it; adding or reopening a task creates a cow. Deleting an unfinished mission removes its cow without an abduction.

## Getting started (Windows, macOS, Linux)

Install Node.js (a current LTS release), extract this archive, then open a terminal in the COSMIC-TASK folder:
```sh
npm ci
npm run dev
```
Open the local URL displayed by Vite.

To verify a production build:
```sh
npm run build
npm run preview
```

## Push your own GitHub repository

Create an empty repository in your own GitHub account. Choose Private if you want to keep the code private. Open a terminal inside this folder:
```sh
git init
git add .
git commit -m "Initial COSMIC TASK project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the placeholder URL with your repository's URL. This archive contains source, not user task data. The ChatGPT hosting manifest, Git metadata, dependencies and generated build are intentionally excluded. Uploading to GitHub does not itself deploy the web app; GitHub Pages hosting requires its own build/deployment configuration.

เย้! สำเร็จแล้ววว 🎉👽

ตอนนี้โปรเจกต์ **ALIEN-TASK-FORCE** ของยูอยู่บน GitHub เรียบร้อยแล้วครับ

ครั้งต่อไปเมื่อยูแก้ไขโค้ดและต้องการอัปเดต Repository ก็ใช้เพียง 3 คำสั่งนี้

```bash
git add .
git commit -m "Update project"
git push
```

ไม่ต้องสร้าง Repository หรือตั้งค่า Remote ใหม่แล้วนะครับ 🛸
