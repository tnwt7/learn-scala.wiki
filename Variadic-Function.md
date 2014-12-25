คือ function ที่สามารถรับ parameter กี่ตัวก็ได้
```
def apply[A](as: A*): List[A] =
  if (as.isEmpty) Nil
  else Cons(as.head, apply(as.tail: _*))
```
ใน variadic function เราสามารถใช้ parameter ในลักษณะของ `Seq` ได้

>`_*` ทำให้เราสามารถส่ง `Seq` เข้าไปใน variadic function ได้
