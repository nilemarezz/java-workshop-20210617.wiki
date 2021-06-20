## ปัญหา
 การใช้ switch case เมื่อต้องการเพื่มเคส อาจส่งผลกระทบกับส่วนอื่นๆ 

## วิธีการแก้ไข
 * ให้แยก method ในแต่ละเคสที่เรียกใช้ 
 * ใช้เทคนิค polymorphism แทน condition 
![code](https://www.img.in.th/images/0d6f55c573388be48f912014550b9c0e.png)
 * หากไม่มีเงื่อนไขมากเกินไป และทั้งหมดเรียกเมธอดเดียวกันโดยใช้พารามิเตอร์ต่างกัน ให้แบ่ง method เป็นหลายๆ method
![code2](https://www.img.in.th/images/64fd6c016777c128dc5519c924cc0d93.md.png)