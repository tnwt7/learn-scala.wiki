เราสามารถเขียน `(x,y) => x + y` เป็น `_ + _` ได้ ถ้า `x` กับ `y` สามารถถูก infer type ได้

syntax นี้มีประโยชน์ในกรณีที่เราใช้ parameter ใน function เพียงครั้งเดียว โดย `_` จะแทน parameter ทีละตัวจากซ้ายไปขวา

###Example###
```
_ + _ # (x,y) => x + y
_ * 2 # (x) => x * 2
_.head # xs => xs.head
_ drop _ # (xs,n) => xs.drop(n)
```
