mkdir mask-detection-app
cd mask-detection-app

//เริ่มสร้างโปรเจกต์ npm
npm init -y

//ติดตั้ง CapacitorJS (Core และ CLI)
npm install @capacitor/core @capacitor/cli @capacitor/android

//Initial Capacitor โปรเจกต์
npx cap init

//ตั้งค่า Capacitor และ Android (Configuration)
npx cap add android

//เปิด Android Studio ทดสอบและ Build (Run)
npx cap open android

//ต้องใช้คำสั่งนี้ทุกครั้งที่แก้ไฟล์ html/js
npx cap sync 