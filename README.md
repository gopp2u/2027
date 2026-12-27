# New Year Party 2027

เว็บคาราโอเกะสำหรับงานปาร์ตี้ปีใหม่ ใช้มือถือสแกน QR Code เพื่อเพิ่มเพลง YouTube เข้า shared queue แบบเรียลไทม์ และเล่นเพลงบนจอหลัก

## Features
- Guest เพิ่มเพลงด้วย YouTube URL หรือค้นหาชื่อเพลง
- Shared queue แบบ real-time ผ่าน Server-Sent Events (SSE)
- Host screen สำหรับจอทีวี พร้อม QR Code
- Admin remote สำหรับจัดคิว เล่น/หยุด ข้ามเพลง และจำกัดจำนวนเพลง
- UI ภาษาไทย/อังกฤษ
- Festival theme สำหรับงานฉลอง

## Run locally
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
WATERMUSIC_PUBLIC_URL=http://localhost:8080 python3 server.py
```
เปิด http://localhost:8080

## Production
ต้องใช้ HTTPS reverse proxy และ persistent storage สำหรับ `rooms.json` รวมถึง key ที่อยู่ใน `$XDG_STATE_HOME/watermusic/` (ค่าเริ่มต้น `~/.local/state/watermusic/`). ห้ามใช้ ephemeral filesystem สำหรับ production

## YouTube
ไม่จำเป็นต้องตั้ง YouTube Data API key สำหรับการเพิ่มเพลงด้วย URL และ metadata สาธารณะ YouTube อาจจำกัดการฝังหรือเล่นวิดีโอบางรายการ และ autoplay พร้อมเสียงอาจต้องให้ Host กดเริ่มเล่นครั้งแรก

## Upstream and license
Based on [WaterMusic](https://github.com/Tonwalter888/WaterMusic) by Tonwalter888. Licensed under **GNU GPL v3.0 or later**. The original license is retained in [LICENSE](LICENSE). Changes include New Year Party 2027 branding and Festival visual theme.
