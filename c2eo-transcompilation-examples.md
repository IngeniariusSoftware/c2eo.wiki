## 1. c_bool

```java
+package c2eo.ctypes

+alias org.eolang.txt.sprintf

[] > c_bool

  memory > @

  sprintf "%b" $ > toString

  "bool" > type
```

## 2. c_float64

```java
+package c2eo.ctypes

+alias org.eolang.txt.sprintf

[] > c_float64

  memory > @

  sprintf "%f" $ > toString

  "float64" > type

  8 > bytes
```

## 3. c_int16

```java
+package c2eo.ctypes

+alias org.eolang.txt.sprintf

[] > c_int16

  memory > @

  [value] > write
    -32768 > min
    32767 > max
    65536 > range

    if. > @
      value.greater max
      ^.@.write (((value.add min).mod range).add min)
      if.
        value.less min
        ^.@.write (((value.add 32769).mod range).add max)
        ^.@.write value

  sprintf "%d" $ > toString

  "int16" > type

  4 > bytes

  32767 > max

  -32768 > min
```

## 4. c_int32

```java
+package c2eo.ctypes

+alias org.eolang.txt.sprintf

[] > c_int32

  memory > @

  [value] > write
    -2147483648 > min
    2147483647 > max
    4294967296 > range

    if. > @
      value.greater max
      ^.@.write (((value.add min).mod range).add min)
      if.
        value.less min
        ^.@.write (((value.add 2147483649).mod range).add max)
        ^.@.write value

  sprintf "%d" $ > toString

  "int32" > type

  4 > bytes

  -2147483648 > min

  2147483647 > max
```

## 5. c_int64

```java
+package c2eo.ctypes

+alias org.eolang.txt.sprintf

[] > c_int64

  memory > @

  sprintf "%d" $ > toString

  "int64" > type

  8 > bytes

  -9223372036854775808 > min

  9223372036854775807 > max
```

## 6. enumc2

```java
+package c2eo.examples

+alias org.eolang.io.stdout
+alias org.eolang.txt.sprintf

+alias c2eo.ctypes.c_int32

[args] > enumC2

  6 > currentDay
  c_int32 > someday
  c_int32 > anotherDay

  currentDay > getSomeDay

  seq > main
    someday.write 2
    stdout (sprintf "enum2 someday = %d\n" someday)
    anotherDay.write getSomeDay
    stdout (sprintf "enum2 another day = %d\n" anotherDay)
```

## 7. complexreturn

<table>
<tr>
<th>C</th>
<th>EO</th>
</tr>

<tr>
<td><pre lang="c"><code>
#include <stdio.h>
#include <stdlib.h>
&nbsp;
int f(int a) {
&nbsp;
&nbsp;&nbsp;if (a == 1)
&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;a = a + 1;
&nbsp;&nbsp;}
&nbsp;
&nbsp;&nbsp;if (a == 2)
&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a = a + 2;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return 2;
&nbsp;&nbsp;}
&nbsp;&nbsp;else if (a == 3)
&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a = a + 3;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return 3;
&nbsp;&nbsp;}
&nbsp;
&nbsp;&nbsp;if (a == 4)
&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;a = a + 4;
&nbsp;&nbsp;}
&nbsp;
&nbsp;&nbsp;a = a + 5;
&nbsp;&nbsp;return a;
}
&nbsp;
int main(int argc, char** argv) {
&nbsp;&nbsp;&nbsp;&nbsp;int a = atoi(argv[1]);
&nbsp;&nbsp;&nbsp;&nbsp;int result = f(a);
&nbsp;&nbsp;&nbsp;&nbsp;printf("complexReturn[%d] = %d", a, result);
}
<code></pre></td>

<td><pre lang="java"><code>
+package c2eo.examples
&nbsp;
+alias org.eolang.io.stdout
+alias org.eolang.txt.sprintf
&nbsp;
+alias c2eo.ctypes.c_int32
+alias c2eo.ctypes.c_bool
&nbsp;
[args] > complexReturnC
&nbsp;
&nbsp;&nbsp;[a] > f
&nbsp;&nbsp;&nbsp;&nbsp;c_int32 > result
&nbsp;&nbsp;&nbsp;&nbsp;c_bool > isReturn
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;if. > @
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;isReturn.write false
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.eq 1
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.write (a.add 1)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.eq 2
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.write (a.add 2)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;isReturn.write true
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result.write 2
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.eq 3
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.write (a.add 3)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;isReturn.write true
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result.write 3
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;isReturn
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.eq 4
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.write (a.add 4)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.write (a.add 5)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;isReturn.write true
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result.write a
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;error "Unexpected behavior"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;error "Unexpected behavior"
&nbsp;
&nbsp;&nbsp;[] > main
&nbsp;&nbsp;&nbsp;&nbsp;c_int32 > a
&nbsp;&nbsp;&nbsp;&nbsp;c_int32 > result
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;seq > @
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.write (^.args.get 0).toInt
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result.write (^.f a)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout (sprintf "complexReturn[%d] = %d\n" a result)
<code></pre></td>

</tr>
</table>

## 8. dowhile

<table>
<tr>
<th>C</th>
<th>EO</th>
</tr>

<tr>
<td><pre lang="c"><code>
#include <stdio.h>
#include <stdlib.h>
&nbsp;
int main(int argc, char** argv) {
&nbsp;&nbsp;&nbsp;&nbsp;int a = atoi(argv[1]);
&nbsp;&nbsp;&nbsp;&nbsp;int i = 0;
&nbsp;&nbsp;&nbsp;&nbsp;do
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("do while[%d] ", i);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i++;
&nbsp;&nbsp;&nbsp;&nbsp;} while (i < a);
}
<code></pre></td>

<td><pre lang="java"><code>
+package c2eo.examples
&nbsp;
+alias org.eolang.io.stdout
+alias org.eolang.txt.sprintf
&nbsp;
+alias c2eo.ctypes.c_int32
&nbsp;
[args] > dowhileC
&nbsp;
&nbsp;&nbsp;c_int32 > a
&nbsp;&nbsp;c_int32 > i
&nbsp;
&nbsp;&nbsp;[] > cycle_body
&nbsp;&nbsp;&nbsp;&nbsp;seq > @
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout (sprintf "dowhile[%d] " (^.i))
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;^.i.write (^.i.add 1)
&nbsp;
&nbsp;&nbsp;seq > main
&nbsp;&nbsp;&nbsp;&nbsp;a.write (args.get 0).toInt
&nbsp;&nbsp;&nbsp;&nbsp;i.write 0
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;cycle_body
&nbsp;&nbsp;&nbsp;&nbsp;while.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i.less a
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[x]
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;^.cycle_body > @
<code></pre></td>

</tr>
</table>

## 9. enum

<table>
<tr>
<th>C</th>
<th>EO</th>
</tr>

<tr>
<td><pre lang="c"><code>
#include <stdio.h>
#include <stdlib.h>
&nbsp;
&nbsp;
enum week { Mon, Tue, Wed, Thur, Fri, Sat, Sun};
&nbsp;
enum week currentDay = Sun;
&nbsp;
enum week getSomeDay() {
&nbsp;&nbsp;&nbsp;&nbsp;return currentDay;
}
&nbsp;
int main(int argc, char** argv) {
&nbsp;&nbsp;enum week someday, anotherDay;
&nbsp;&nbsp;someday = Wed;
&nbsp;&nbsp;printf("enum someday = %d\n", someday);
&nbsp;&nbsp;anotherDay = getSomeDay();
&nbsp;&nbsp;printf("enum another day = %d\n", anotherDay);
&nbsp;&nbsp;return 0;
}
<code></pre></td>

<td><pre lang="java"><code>
+package c2eo.examples
&nbsp;
+alias org.eolang.io.stdout
+alias org.eolang.txt.sprintf
&nbsp;
+alias c2eo.ctypes.c_int32
&nbsp;
0 > mon
1 > tue
2 > wed
3 > thur
4 > fri
5 > sat
6 > sun
&nbsp;
[args] > enumC1
&nbsp;
&nbsp;&nbsp;sun > currentDay
&nbsp;&nbsp;c_int32 > someday
&nbsp;&nbsp;c_int32 > anotherDay
&nbsp;
&nbsp;&nbsp;currentDay > getSomeDay
&nbsp;
&nbsp;&nbsp;seq > main
&nbsp;&nbsp;&nbsp;&nbsp;someday.write 2
&nbsp;&nbsp;&nbsp;&nbsp;stdout (sprintf "enum1 someday = %d\n" someday)
&nbsp;&nbsp;&nbsp;&nbsp;anotherDay.write getSomeDay
&nbsp;&nbsp;&nbsp;&nbsp;stdout (sprintf "enum1 another day = %d\n" anotherDay)
<code></pre></td>

</tr>
</table>

## 10. factorial

<table>
<tr>
<th>C</th>
<th>EO</th>
</tr>

<tr>
<td><pre lang="c"><code>
#include <stdio.h>
#include <stdlib.h>
&nbsp;
int n;
int result = 1;
&nbsp;
void factorial() {
&nbsp;&nbsp;&nbsp;&nbsp;if(n < 2) {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return;
&nbsp;&nbsp;&nbsp;&nbsp;} else {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result = result * n;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;n = n - 1;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;factorial();
&nbsp;&nbsp;&nbsp;&nbsp;}
}
&nbsp;
int main(int argc, char** argv) {
&nbsp;&nbsp;&nbsp;&nbsp;n = atoi(argv[1]);
&nbsp;&nbsp;&nbsp;&nbsp;printf("%d! = ", n);
&nbsp;&nbsp;&nbsp;&nbsp;factorial();
&nbsp;&nbsp;&nbsp;&nbsp;printf("%d\n", result);
}
<code></pre></td>

<td><pre lang="java"><code>
+package c2eo.examples
&nbsp;
+alias org.eolang.txt.sprintf
+alias org.eolang.io.stdout
&nbsp;
+alias c2eo.ctypes.c_int32
&nbsp;
[args] > factorialC
&nbsp;
&nbsp;&nbsp;c_int32 > n
&nbsp;&nbsp;c_int32 > result
&nbsp;
&nbsp;&nbsp;if. > factorial
&nbsp;&nbsp;&nbsp;&nbsp;n.less 2
&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result.write (n.mul result)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;n.write (n.sub 1)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;factorial
&nbsp;
&nbsp;&nbsp;seq > main
&nbsp;&nbsp;&nbsp;&nbsp;result.write 1
&nbsp;&nbsp;&nbsp;&nbsp;n.write (args.get 0).toInt
&nbsp;&nbsp;&nbsp;&nbsp;stdout (sprintf "%d! = " n)
&nbsp;&nbsp;&nbsp;&nbsp;factorial
&nbsp;&nbsp;&nbsp;&nbsp;stdout (sprintf "%d\n" result)
<code></pre></td>

</tr>
</table>

## 11. fibonacci

<table>
<tr>
<th>C</th>
<th>EO</th>
</tr>

<tr>
<td><pre lang="c"><code>
#include <stdio.h>
#include <stdlib.h>
&nbsp;
int n;
int result = 1;
int lastResult = 0;
int tmp;
&nbsp;
void fibonacci() {
&nbsp;&nbsp;&nbsp;&nbsp;if(n < 1) {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return;
&nbsp;&nbsp;&nbsp;&nbsp;} else {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tmp = result;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result = result + lastResult;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lastResult = tmp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;n = n - 1;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fibonacci();
&nbsp;&nbsp;&nbsp;&nbsp;}
}
&nbsp;
int main(int argc, char** argv) {
&nbsp;&nbsp;&nbsp;&nbsp;n = atoi(argv[1]);
&nbsp;&nbsp;&nbsp;&nbsp;printf("fibonacci[%d] = ", n);
&nbsp;&nbsp;&nbsp;&nbsp;fibonacci();
&nbsp;&nbsp;&nbsp;&nbsp;printf("%d\n", lastResult);
}
<code></pre></td>

<td><pre lang="java"><code>
+package c2eo.examples
&nbsp;
+alias org.eolang.txt.sprintf
+alias org.eolang.io.stdout
&nbsp;
+alias c2eo.ctypes.c_int32
&nbsp;
[args] > fibonacciC
&nbsp;
&nbsp;&nbsp;c_int32 > n
&nbsp;&nbsp;c_int32 > result
&nbsp;&nbsp;c_int32 > lastResult
&nbsp;&nbsp;c_int32 > tmp
&nbsp;
&nbsp;&nbsp;if. > fibonacci
&nbsp;&nbsp;&nbsp;&nbsp;n.less 1
&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tmp.write result
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result.write (result.add lastResult)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;lastResult.write tmp
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;n.write (n.sub 1)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fibonacci
&nbsp;
&nbsp;&nbsp;seq > main
&nbsp;&nbsp;&nbsp;&nbsp;result.write 1
&nbsp;&nbsp;&nbsp;&nbsp;lastResult.write 0
&nbsp;&nbsp;&nbsp;&nbsp;n.write (args.get 0).toInt
&nbsp;&nbsp;&nbsp;&nbsp;stdout (sprintf "fibonacci[%d] = " n)
&nbsp;&nbsp;&nbsp;&nbsp;fibonacci
&nbsp;&nbsp;&nbsp;&nbsp;stdout (sprintf "%d\n" result)
<code></pre></td>

</tr>
</table>

## 12. for

<table>
<tr>
<th>C</th>
<th>EO</th>
</tr>

<tr>
<td><pre lang="c"><code>
#include <stdio.h>
#include <stdlib.h>
&nbsp;
int main(int argc, char** argv) {
&nbsp;&nbsp;&nbsp;&nbsp;int a = atoi(argv[1]);
&nbsp;&nbsp;&nbsp;&nbsp;for(int i = 0; i < a; i++) {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("for[%d] ", i);
&nbsp;&nbsp;&nbsp;}
}
<code></pre></td>

<td><pre lang="java"><code>
+package c2eo.examples
&nbsp;
+alias org.eolang.io.stdout
+alias org.eolang.txt.sprintf
&nbsp;
+alias c2eo.ctypes.c_int32
&nbsp;
[args] > forC
&nbsp;
&nbsp;&nbsp;c_int32 > a
&nbsp;&nbsp;c_int32 > i
&nbsp;
&nbsp;&nbsp;seq > main
&nbsp;&nbsp;&nbsp;&nbsp;a.write (args.get 0).toInt
&nbsp;&nbsp;&nbsp;&nbsp;i.write 0
&nbsp;&nbsp;&nbsp;&nbsp;while.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i.less a
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[x]
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq > @
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout (sprintf "for[%d] " (^.i))
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;^.i.write (^.i.add 1)
<code></pre></td>

</tr>
</table>

## 13. if

<table>
<tr>
<th>C</th>
<th>EO</th>
</tr>

<tr>
<td><pre lang="c"><code>
#include <stdio.h>
#include <stdlib.h>
&nbsp;
int main(int argc, char** argv) {
&nbsp;&nbsp;&nbsp;&nbsp;int a = atoi(argv[1]);
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;if (a == 5)
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("IF work\n");
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;if (a == 5)
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("IF-else work\n");
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;else
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("if-ELSE work\n");
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;if (a == 5)
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("IF-else_if work\n");
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;else if(a == 6)
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("if-ELSE_IF work\n");
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;if (a == 5)
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("IF-else_if-else work\n");
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;else if (a == 6)
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("if-ELSE_IF-else work\n");
&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;else
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("if-else_if_ELSE work\n");
&nbsp;&nbsp;&nbsp;&nbsp;}
}
<code></pre></td>

<td><pre lang="java"><code>
+package c2eo.examples
&nbsp;
+alias org.eolang.io.stdout
+alias org.eolang.txt.sprintf
&nbsp;
+alias c2eo.ctypes.c_int32
&nbsp;
[args] > ifC
&nbsp;
&nbsp;&nbsp;c_int32 > a
&nbsp;
&nbsp;&nbsp;seq > main
&nbsp;&nbsp;&nbsp;&nbsp;a.write (args.get 0).toInt
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.eq 5
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout "IF work\n"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.eq 5
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout "IF-else work\n"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout "if-ELSE work\n"
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.eq 5
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout "IF-else_if work\n"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.eq 6
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout "if-ELSE_IF work\n"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.eq 5
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout "IF-else_if-else work\n"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.eq 6
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout "if-ELSE_IF-else work\n"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout "if-else_if_ELSE work\n"
<code></pre></td>

</tr>
</table>

## 14. pi

<table>
<tr>
<th>C</th>
<th>EO</th>
</tr>

<tr>
<td><pre lang="c"><code>
#include <stdio.h>
#include <stdlib.h>
&nbsp;
int n;
int i = 0;
float divider = 1.0;
float result = 0;
&nbsp;
void pi() {
&nbsp;&nbsp;&nbsp;&nbsp;if(i < n) {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result = result + (1.0 / ((i % 2 == 0) ? divider : -divider));
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;divider = divider + 2.0;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i = i + 1;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pi();
&nbsp;&nbsp;&nbsp;&nbsp;} else {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result = result * 4.0;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return;
&nbsp;&nbsp;&nbsp;&nbsp;}
}
&nbsp;
int main(int argc, char** argv) {
&nbsp;&nbsp;&nbsp;&nbsp;n = atoi(argv[1]);
&nbsp;&nbsp;&nbsp;&nbsp;printf("pi[%d] = ", n);
&nbsp;&nbsp;&nbsp;&nbsp;pi();
&nbsp;&nbsp;&nbsp;&nbsp;printf("%f\n", result);
}
<code></pre></td>

<td><pre lang="java"><code>
+package c2eo.examples
&nbsp;
+alias org.eolang.txt.sprintf
+alias org.eolang.io.stdout
&nbsp;
+alias c2eo.ctypes.c_int32
+alias c2eo.ctypes.c_float64
&nbsp;
[args] > piC
&nbsp;
&nbsp;&nbsp;c_int32 > n
&nbsp;&nbsp;c_int32 > i
&nbsp;&nbsp;c_float64 > divider
&nbsp;&nbsp;c_float64 > result
&nbsp;
&nbsp;&nbsp;if. > pi
&nbsp;&nbsp;&nbsp;&nbsp;i.less n
&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result.write
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result.add
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.0.div
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(i.mod 2).eq 0
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;divider
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;divider.neg
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;divider.write (divider.add 2.0)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i.write (i.add 1)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pi
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result.write (result.mul 4.0)
&nbsp;
&nbsp;&nbsp;seq > main
&nbsp;&nbsp;&nbsp;&nbsp;n.write (args.get 0).toInt
&nbsp;&nbsp;&nbsp;&nbsp;i.write 0
&nbsp;&nbsp;&nbsp;&nbsp;divider.write 1.0
&nbsp;&nbsp;&nbsp;&nbsp;result.write 0.0
&nbsp;&nbsp;&nbsp;&nbsp;stdout (sprintf "pi[%d] = " n)
&nbsp;&nbsp;&nbsp;&nbsp;pi
&nbsp;&nbsp;&nbsp;&nbsp;stdout (sprintf "%f\n" result)
<code></pre></td>

</tr>
</table>

## 15. simplereturn

<table>
<tr>
<th>C</th>
<th>EO</th>
</tr>

<tr>
<td><pre lang="c"><code>
#include <stdio.h>
#include <stdlib.h>
&nbsp;
int f(int a, int b) {
&nbsp;&nbsp;int c = a + b;
&nbsp;&nbsp;return c;
}
&nbsp;
int main(int argc, char** argv) {
&nbsp;&nbsp;&nbsp;&nbsp;int a = atoi(argv[1]);
&nbsp;&nbsp;&nbsp;&nbsp;int result = f(a, a);
&nbsp;&nbsp;&nbsp;&nbsp;printf("simpleReturn[%d] = %d \n", a, result);
}
<code></pre></td>

<td><pre lang="java"><code>
+package c2eo.examples
&nbsp;
+alias org.eolang.io.stdout
+alias org.eolang.txt.sprintf
&nbsp;
+alias c2eo.ctypes.c_int32
&nbsp;
[args] > simpleReturnC
&nbsp;
&nbsp;&nbsp;[a b] > f
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;c_int32 > c
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;if. > @
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;c.write (a.add b)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;c
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;error "Unexpected behavior"
&nbsp;
&nbsp;&nbsp;[] > main
&nbsp;&nbsp;&nbsp;&nbsp;c_int32 > a
&nbsp;&nbsp;&nbsp;&nbsp;c_int32 > result
&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;seq > @
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.write (^.args.get 0).toInt
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;result.write (^.f a a)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout (sprintf "simpleReturn[%d] = %d \n" a result)
<code></pre></td>

</tr>
</table>

## 16. switch

<table>
<tr>
<th>C</th>
<th>EO</th>
</tr>

<tr>
<td><pre lang="c"><code>
#include <stdio.h>
#include <stdlib.h>
&nbsp;
int main(int argc, char** argv) {
&nbsp;&nbsp;&nbsp;&nbsp;a = atoi(argv[1]);
&nbsp;&nbsp;&nbsp;&nbsp;printf("switch[%d] = ", a);
&nbsp;&nbsp;&nbsp;&nbsp;switch (a) {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;case 0:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("0");
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;case 1:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("1");
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;case 5:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("5");
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;default:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("default");
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;
&nbsp;&nbsp;&nbsp;}
}
<code></pre></td>

<td><pre lang="java"><code>
+package c2eo.examples
&nbsp;
+alias org.eolang.io.stdout
+alias org.eolang.txt.sprintf
&nbsp;
+alias c2eo.ctypes.c_int32
&nbsp;
[args] > switchC
&nbsp;
&nbsp;&nbsp;c_int32 > a
&nbsp;
&nbsp;&nbsp;seq > main
&nbsp;&nbsp;&nbsp;&nbsp;a.write (args.get 0).toInt
&nbsp;&nbsp;&nbsp;&nbsp;stdout (sprintf "switch[%d] = " a)
&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.eq 0
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout "0"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.eq 1
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout "1"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a.eq 5
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout "5"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout "default"
<code></pre></td>

</tr>
</table>

## 17. while

<table>
<tr>
<th>C</th>
<th>EO</th>
</tr>

<tr>
<td><pre lang="c"><code>
#include <stdio.h>
#include <stdlib.h>
&nbsp;
int main(int argc, char** argv) {
&nbsp;&nbsp;&nbsp;&nbsp;int a = atoi(argv[1]);
&nbsp;&nbsp;&nbsp;&nbsp;int i = 0;
&nbsp;&nbsp;&nbsp;&nbsp;while (i < a)
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;printf("while[%d] ", i);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i++;
&nbsp;&nbsp;&nbsp;&nbsp;}
}
<code></pre></td>

<td><pre lang="java"><code>
+package c2eo.examples
&nbsp;
+alias org.eolang.io.stdout
+alias org.eolang.txt.sprintf
&nbsp;
+alias c2eo.ctypes.c_int32
&nbsp;
[args] > whileC
&nbsp;
&nbsp;&nbsp;c_int32 > a
&nbsp;&nbsp;c_int32 > i
&nbsp;
&nbsp;&nbsp;seq > main
&nbsp;&nbsp;&nbsp;&nbsp;a.write (args.get 0).toInt
&nbsp;&nbsp;&nbsp;&nbsp;i.write 0
&nbsp;&nbsp;&nbsp;&nbsp;while.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i.less a
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[x]
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;seq > @
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;stdout (sprintf "while[%d] " (^.i))
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;^.i.write (^.i.add 1)
<code></pre></td>

</tr>
</table>

