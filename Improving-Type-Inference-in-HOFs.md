HOF ส่วนใหญ่จะรับ parameter เป็น anonymous function ยกตัวอย่างกรณีของ `dropWhile`
```
def dropWhile[A](as: List[A], f: (A) => Boolean): List[A]
```
ทำให้ตอนเรียกใช้ เราต้องประกาศ type ของ parameter ใน anonymous function ด้วย
```
val xs: List[Int] = List(1,2,3)
val ex1: List[Int] = dropWhile(xs, (x: Int) => x > 2)
```
เราสามารถ **curry** dropWhile เพื่อให้ Scala สามารถทำ Type Inference ได้เองดังนี้
```
def dropWhile(as: List[A])(f: (A) => Boolean): List[A] =
  as match {
    case Cons(h,t) if (f(h)) => dropWhile(t)(f)
    case _ => as
  }
```
จะทำให้เราสามารถใช้งาน `dropWhile` ได้ดังนี้
```
val xs: List[Int] = List(1,2,3)
val ex1: List[Int] = dropWhile(xs)((x) => x > 2)
```
