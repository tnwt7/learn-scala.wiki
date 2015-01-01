จุดประสงค์หลักของ Option คือใช้เป็น return type เพื่อช่วยในการจัดการกับข้อผิดพลาดของระบบที่เขียนในแบบ functional แทนที่การใช้ exception ซึ่งทำให้ function สูญเสียคุณสมบัติ referencial transparency
```
sealed trait Option[+A]
case class Some[+A](get: A) extends Option[A]
case object None extends Options[Nothing]
```
function ที่สำคัญๆของ Option:
```
trait Option[+A] {
  def map[B](f: A => B): Option[B]
  def flatMap[B](f: A => Option[B]): Option[B]
  def getOrElse[B >: A](default: => B): B
  def orElse[B >: A](ob: => Option[B]): Option[B]
  def filter(f: A => Boolean): Option[A]
}
```
>`[B >: A]` หมายความว่า B ต้องเป็น supertype ของ A เท่านั้น

##Usage##
`map[B](f: A => B): Option[B]`

เราใช้ `map` เพื่อ transform ผลลัพธ์ใน Option ในกรณีที่ไม่เป็น None
```
case class Employee(name:String, department:String)

def lookupByName(name:String): Option[Employee] = ...

val joeDeparment = lookupByName("Joe")
  .map(_.department)
```
จากตัวอย่างเรา transform `Option[Employee]` ที่ได้จาก `lookupByName()` ให้กลายเป็น `Option[String]`

ในกรณีที่ `lookupByName()` ส่ง `None` ออกมา จะไม่มีการเรียก `_.department` และ function อื่นๆต่ออีกเลย

###Common Pattern###
```
val dept: String =
  lookupByName("Joe")
    .map(_.department)
    .filter(_ != "Development")
    .getOrElse("Default Dept")
```
##Lifting Function###
ใช้สำหรับเปลี่ยน f: A => B ให้เป็น f: Option[A] => Option[B]
```
def lift[A,B](f: A => B): Option[A] => Option[B]
