# Time Complexity & Big-O Notation

Big-O ไม่ได้วัดเป็น "วินาที" แต่วัด **อัตราการเพิ่มขึ้นของจำนวน operations เมื่อข้อมูล (N) เพิ่มขึ้น**

---

## สรุปภาพรวม (เร็ว → ช้า)

| Notation | ชื่อ        | ระดับ         |
| -------- | ----------- | ------------- |
| O(1)     | Constant    | ⚡ เร็วที่สุด |
| O(log n) | Logarithmic | ⚡⚡ เร็วมาก  |
| O(N)     | Linear      | 🟢 ปานกลาง    |
| O(N²)    | Quadratic   | 🔴 ช้า        |
| O(2ⁿ)    | Exponential | ❌ ช้าวิกฤต   |

---

## O(1) — Constant Time

ไม่ว่าข้อมูลจะมีกี่ตัว ทำงานแค่ **ครั้งเดียวเสมอ**

```js
function getFirstItem(items) {
  return items[0]; // พุ่งตรงไปที่ index 0 ทันที
}
```

**ทำไม O(1)?** — ไม่สนใจขนาดของ Array เลย แค่เข้าถึง index ที่ระบุโดยตรง

---

## O(N) — Linear Time

ข้อมูล N ตัว → ทำงาน N รอบ (แปรผันตรง)

```js
function findNumber(items, target) {
  for (let i = 0; i < items.length; i++) {
    if (items[i] === target) return true;
  }
  return false;
}
```

**ทำไม O(N)?** — Worst case คือเป้าหมายอยู่ท้ายสุดหรือไม่มีเลย loop จึงรันครบ N รอบ

---

## O(N²) — Quadratic Time

ส่วนใหญ่เกิดจาก **nested loop** — ข้อมูลเพิ่ม 10x → งานเพิ่ม 100x

```js
function hasDuplicatePairs(items) {
  for (let i = 0; i < items.length; i++) {
    for (let j = 0; j < items.length; j++) {
      if (i !== j && items[i] === items[j]) return true;
    }
  }
  return false;
}
```

**ทำไม O(N²)?** — loop นอกรัน N รอบ × loop ในรัน N รอบ = N × N = N²

---

## O(log n) — Logarithmic Time

ทุก 1 รอบ **ตัดข้อมูลที่เหลือออกครึ่งหนึ่ง (Divide and Conquer)** — ข้อมูลเพิ่มเป็นล้านเท่า งานเพิ่มแค่ไม่กี่รอบ

```js
function binarySearch(array, target) {
  let low = 0;
  let high = array.length - 1;

  while (low <= high) {
    let mid = Math.floor((low + high) / 2);
    if (array[mid] === target) return true;
    if (array[mid] < target)
      low = mid + 1; // ตัดซ้ายทิ้ง
    else high = mid - 1; // ตัดขวาทิ้ง
  }
  return false;
}
```

**ทำไม O(log n)?** — ข้อมูล 8 ตัว ใช้แค่ 3 รอบ (2³ = 8) เพราะแต่ละรอบตัดครึ่ง → inverse ของ exponentiation คือ logarithm

---

## O(2ⁿ) — Exponential Time

ข้อมูลเพิ่ม 1 ตัว → งานเพิ่ม **2 เท่า** — ส่วนใหญ่เกิดจาก recursion ที่แตกเป็น 2 branch ทุกชั้น

```js
function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2); // แตก 2 สาขาทุกรอบ
}
```

**ทำไม O(2ⁿ)?** — N=5 รันสิบกว่าครั้ง แต่ N=40 รันเป็นพันล้านครั้ง ในงานจริงควรหลีกเลี่ยงและใช้ **Dynamic Programming** แทน
