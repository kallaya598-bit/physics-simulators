# ห้องรวมสื่อการสอนฟิสิกส์

คลังสื่อจำลองฟิสิกส์แบบ HTML สำหรับใช้สอนในห้องเรียน เปิดได้บน iPad, iPhone, คอมพิวเตอร์ และ GitHub Pages

## ลิงก์ใช้งาน

```text
https://kallaya598-bit.github.io/physics-simulators/
```

## ไฟล์สำคัญ

- `index.html` - หน้าเมนูห้องรวมสื่อการสอนฟิสิกส์
- `galvanometer-meter-simulator.html` - สื่อเรื่องแกลวานอมิเตอร์ แอมมิเตอร์ และโวลต์มิเตอร์
- `chapters/08-dc-electricity/meter-3d/index.html` - แบบจำลอง 3D เครื่องวัดไฟฟ้ากระแส
- `chapters/` - โฟลเดอร์จัดหมวดตามบทเรียน

## หมวดบทเรียน

- `01-measurement-vectors` - การวัดและเวกเตอร์
- `02-mechanics` - กลศาสตร์
- `03-equilibrium-machines` - สมดุลและเครื่องกล
- `04-fluids` - ของไหล
- `05-heat-gas` - ความร้อนและแก๊ส
- `06-waves-sound` - คลื่นและเสียง
- `07-light-optics` - แสงและทัศนศาสตร์
- `08-dc-electricity` - ไฟฟ้ากระแสตรง
- `09-magnetism-ac` - แม่เหล็กและไฟฟ้ากระแสสลับ
- `10-modern-physics` - ฟิสิกส์ยุคใหม่

## วิธีเพิ่มสื่อใหม่

1. สร้างสื่อเป็นไฟล์ `.html`
2. ตั้งชื่อไฟล์เป็นอังกฤษสั้น ๆ เช่น `dc-circuit-simulator.html`
3. อัปโหลดไฟล์เข้า repo นี้ จะวางที่ root หรือในโฟลเดอร์บทเรียนก็ได้
4. แก้ `index.html` เพื่อเพิ่มการ์ดลิงก์ในบทที่เกี่ยวข้อง
5. Commit changes
6. รอ GitHub Pages อัปเดต แล้วเปิดจากหน้าเมนูได้เลย

## ตัวอย่างลิงก์สื่อ

```html
<a class="media-link" href="ชื่อไฟล์.html">ชื่อสื่อ <span>เปิด</span></a>
```

ถ้าวางในโฟลเดอร์บทเรียน ให้ใส่ path เช่น

```html
<a class="media-link" href="chapters/08-dc-electricity/dc-circuit-simulator.html">วงจรไฟฟ้ากระแสตรง <span>เปิด</span></a>
```

## สื่อที่เพิ่มล่าสุด

- แบบจำลอง 3D เครื่องวัดไฟฟ้ากระแส: `chapters/08-dc-electricity/meter-3d/index.html`
