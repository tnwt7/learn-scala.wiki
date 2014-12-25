##Variables##
ตัวแปรถูกประกาศด้วย `var`

ชนิดข้อมูลของตัวแปรนั้นสามารถละได้ เพราะ Scala สามารถทำ type inference ได้ แต่ก็สามารถระบุชนิดข้อมูลของตัวแปรได้เช่นกัน

```
var x = 1;
var y:Int = 2;
```
##Final Variables##
ถ้าประกาศตัวแปรด้วย `val` จะไม่สามารถเปลี่ยนแปลงค่าของตัวแปรนั้นได้อีก
```
val x = 1 + 2 //val instead of var  
println(x)  
x = 3 * 4 //error: reassignment to val  
println(x)
```
