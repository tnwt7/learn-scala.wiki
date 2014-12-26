##Declaration##
ประกาศชนิดข้อมูลใหม่โดยใช้ `trait`
```
sealed trait List[+A]
```
ใช้ `sealed` เพื่อบังคับให้ประกาศ implementation ทั้งหมดของ `List` ในไฟล์เดียวกัน

##Implementations##
```
case object Nil extends List[Nothing]
case class Cons[+A](head: A, tail: List[A]) extends List[A]
```
ใช้ `case` เพื่อประกาศ implementation ที่เป็นไปได้

ในกรณีนี้จะสามารถใช้งาน `List` แบบนี้ได้
```
val l1: List[Double] = Nil
val l2: List[Int] = Cons(1, Nil)
val l3: List[String] = Cons("a", Cons("b", Nil))
```
###Covariant###
เครื่องหมาย `+` ใน `List[+A]` เป็น variance annotation ที่บอกว่า A เป็น **covariant** หรือเรียกอีกแบบว่า **positive parameter** ของชนิดข้อมูล `List`

หมายความว่า ถ้า `X` เป็น subtype ของ `Y` จะทำให้ `List[X]` เป็น subtype ของ `List[Y]` ด้วย

>`Nothing` เป็น subtype ของทุก type ทำให้ในกรณีของ `List` นั้น `Nil` จึงเป็น subtype ของ `List[Int]`, `List[Double]` หรืออื่นๆด้วย

##Companion Object##
เรามักจะประกาศ **companion object** ควบคู่ไปกับการประกาศชนิดข้อมูลเสมอ
```
object List {
  def sum() ...
  def product() ...
}
```
ประกาศ companion object ได้โดยประกาศ object ชื่อเดียวกันกับชนิดข้อมูล(`List`) แล้วประกาศ function สำหรับสร้างหรือทำงานกับชนิดข้อมูลนั้นๆเอาไว้
##Object-oriented Style##
เราสามารถใช้ definition block แทน Companion Object เพื่อให้สามารถเรียก function ในแบบ `obj.fn()` แทนที่จะเป็น `fn(obj)`
```
trait Option[+A] {
  def map(...)
  def flatMap(...)
}
```

##apply()##
เรามักจะสร้าง function `apply()` เอาไว้ใน companion object ด้วยเสมอ function นี้เป็น variadic function ช่วยให้สามารถสร้างใช้ชนิดข้อมูลนั้นๆในแบบ `List(1,2,3)` หรือ `List("Hi", "Hello")` ได้
```
def apply[A](as: A*): List[A] =
  if (as.isEmpty) Nil
  else Cons(as.head, apply(as.tail: _*))
```
