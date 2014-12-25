การทำ pattern matching เริ่มด้วย expression(เช่น `ints`, `ds`) ตามด้วย `match` แล้วครอบ case ต่างๆด้วย `{}`

ในแต่ละ case จะอยู่ใน format: `pattern => result`
```
def sum(ints: List[Int]): Int = ints match {
  case Nil => 0
  case Cons(x, xs) => x + sum(xs)
}

def product(ds: List[Double]): Double = ds match {
  case Nil => 1.0
  case Cons(0.0, _) => 0.0
  case Cons(x, xs) => x * product(xs)
}
```
>ในกรณีที่มีหลาย pattern ที่ match จะเลือก pattern แรก

##Example##
ตัวแปร `_` จะ match ทุก expression
```
List(1,2,3) match {
  case _ => 42
}
# result => 42

List(1,2,3) match {
  case Cons(h, _) => h
}
# result => 1

List(1,2,3) match {
  case Cons(_, t) => t
}
# result List(2,3)

List(1,2,3) match {
  case Nil => 42
}
# runtime MatchError
```
