```
sealed trait List[+A]
```
We use `trait` to introduce a data type. Adding `sealed` in front to indicate that all implementations of the `trait` **must** be declared in this file.