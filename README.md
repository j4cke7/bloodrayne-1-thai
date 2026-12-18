<a href="https://store.steampowered.com/app/1373510/BloodRayne:_Terminal_Cut/"><img src="https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1373510/library_hero.jpg" alt="BloodRayne: Terminal Cut บน Steam" width="100%"></a>

<h1 align="center">BloodRayne: Terminal Cut ภาษาไทย | Thai Mod</h1>

<p align="center">ม็อดแปลไทยจากแฟนเกม เปลี่ยนภาษาอังกฤษในเกมเป็นภาษาไทย พร้อมซับไตเติลบทสนทนาระหว่างเล่นและวิดีโอที่มีเสียงพูด ถอนม็อดแล้วกลับเป็นภาษาอังกฤษเหมือนเดิม<br>
<sub>Fan-made Thai translation mod for BloodRayne: Terminal Cut on Steam (Windows). It replaces the game's English text with Thai, adds subtitles to in-game conversations and to the movies with speech, and uninstalling brings the English back.</sub></p>

<h2 align="center"><a href="https://github.com/j4cke7/bloodrayne-1-thai/releases/download/v1.0.0-build9872371/BloodRayne-1-Thai-build9872371-v1.0.0.zip">⬇️ ดาวน์โหลดม็อด (.zip, 123 KiB)</a></h2>

<p align="center">
<b>รุ่น 1.0.0</b> · อัปเดต 18 ธ.ค. 2569 · ใช้กับ Steam (Windows) build 9872371<br>
<sub>ใช้ลิงก์นี้เท่านั้น ปุ่ม Code สีเขียวของ GitHub ไม่ใช่ไฟล์ม็อด</sub>
</p>

<p align="center">
<a href="#ติดตั้ง">วิธีติดตั้ง</a> · <a href="https://github.com/j4cke7/bloodrayne-1-thai/releases/tag/v1.0.0-build9872371">มีอะไรใหม่</a> · <a href="https://store.steampowered.com/app/1373510/BloodRayne:_Terminal_Cut/">หน้าเกมบน Steam</a> · <a href="https://github.com/j4cke7/bloodrayne-1-thai/issues">แจ้งปัญหา</a> · <a href="https://github.com/j4cke7">ม็อดเกมอื่น</a>
</p>

## ติดตั้ง

1. ปิดเกม แล้วแตกไฟล์ ZIP ทั้งหมดไว้ที่ไหนก็ได้ อย่าเปิด `Install.cmd` จากในไฟล์ ZIP โดยตรง
2. ดับเบิลคลิก `Install.cmd` แล้วรอจนขึ้นว่าเสร็จ ถ้าตัวติดตั้งหาเกมไม่เจอ จะเปิดหน้าต่างให้เลือกโฟลเดอร์เกม
3. ตัวติดตั้งตั้งเกมเป็นภาษาไทยให้เอง ในเมนูตัวเลือกภาษาไทยจะใช้ชื่อ **English** ถ้าเกมยังแสดงภาษาอื่น ให้เลือก **English** ในเมนูตัวเลือก

## ถอนม็อด

ปิดเกม แล้วดับเบิลคลิก `Uninstall.cmd` ในโฟลเดอร์ที่แตกไว้ จึงควรเก็บโฟลเดอร์นี้ไว้

<details>
<summary><b>ปัญหาที่รู้แล้ว</b></summary>

- ระหว่างที่ติดตั้งม็อด เล่นเป็นภาษาอังกฤษไม่ได้ เพราะภาษาไทยใส่แทนช่องภาษาอังกฤษ ถอนม็อดแล้วจะกลับมาเหมือนเดิม
- ภาษาฝรั่งเศส อิตาลี และสเปนใช้ฟอนต์ชุดเดียวกับภาษาอังกฤษ ระหว่างที่ติดตั้งม็อด ตัวอักษรที่มีเครื่องหมายบางตัวของภาษาเหล่านี้อาจแสดงเป็นอักษรไทย

</details>

<details>
<summary><b>ติดตั้งไม่ได้?</b></summary>

- Windows ขึ้นหน้าต่างเตือนตอนเปิด `Install.cmd`: กด **More info** แล้ว **Run anyway** ตัวติดตั้งเป็นสคริปต์ที่อ่านได้ในหัวข้อตรวจไฟล์ด้านล่าง
- ม็อดนี้ทำมาสำหรับเกมบน Steam (Windows) เท่านั้น
- Steam อัปเดตเกมแล้ว: รอม็อดรุ่นใหม่ `Uninstall.cmd` ยังถอนได้
- แจ้งว่าไฟล์เกมถูกแก้ไข: ใน Steam คลิกขวาที่เกม > **Properties > Installed Files > Verify integrity of game files** แล้วติดตั้งใหม่
- ยังไม่หาย: [แจ้งปัญหา](https://github.com/j4cke7/bloodrayne-1-thai/issues)

</details>

<details>
<summary><b>ตรวจไฟล์และสัญญาอนุญาต</b></summary>

- ตัวติดตั้งเป็นสคริปต์ PowerShell ที่อ่านได้: [Patch.ps1](source/Patch.ps1)
- SHA-256 ของ ZIP: `9f86c3ead29042dd62cfceec1eddadf275ceac8acfdbc3490b49334e95dda1c1`
- [สัญญาอนุญาตฟอนต์](licenses/): Noto Serif Thai ใช้ SIL OFL 1.1 วาดเป็นตัวอักษรในฟอนต์ของเกม

</details>

---

<p align="center"><a href="https://github.com/j4cke7"><b>ดูม็อดภาษาไทยของเกมอื่น</b></a></p>

<p align="center"><sub>ม็อดนี้เป็นงานแปลโดยแฟนเกม ไม่มีส่วนเกี่ยวข้องกับผู้พัฒนาหรือผู้จัดจำหน่าย BloodRayne: Terminal Cut</sub></p>
