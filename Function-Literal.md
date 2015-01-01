การประกาศ Function ไม่จำเป็นต้องใส่ชนิดข้อมูลให้ parameter ถ้าสามารถ infer ได้
```
args.foreach(arg => println(arg))
# complete signature
args.foreach((arg: String) => println(arg))
# shortcut
args.foreach(println)
```
สามารถใช้ shortcut ได้ในกรณีที่ function รับ parameter แค่ตัวเดียวและมีแค่คำสั่งเดียว
>shorthand แบบนี้เรียกว่า partially applied function
