คือ function ที่สามารถรับ parameter กี่ตัวก็ได้
```
def apply[A](as: A*): List[A] =
  if (as.isEmpty) Nil
  else Cons(as.head, apply(as.tail: _*))
```
