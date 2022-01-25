## 1. types

### 1.0 long long, *, **
```java
// ram - базовый объект для работы с памятью,
// в нем же будет храниться индекс, полученный от allocator


stack > allocator  // Структура для хранения и индексирования областей памяти

ram 1024 allocator > g-ram // Память для глобальных переменных

ram 1024 allocator > s-ram // Память для статических переменных 

c_int64 (ptr g-ram 0) > a // Указываем тип, указатель в нужной памяти
                          // а также позицию старта в ней. Кол-во байт прописано в самом типе
                          // Инициализиация значениями происходит отдельно

c_ptr (c_int64) (ptr g-ram 8) > b // Указатель на c_int64 (8 байт на индекс памяти, 8 байт на адрес)

c_ptr (c_ptr c_int64) (ptr g-ram 24) > с // Указатель на указатель на c_int64
```

### 1.1 +, -, /, *
```java
...

c_int64 (ptr g-ram 0) > a
c_int64 (ptr g-ram 8) > b

[arg] > main
  seq > @
    write a 1
    write b 2
    write a (add a b)
    write a (mul a b)
    write a (sub a b)
    write a (div a b)
    ...
```

## 2. Examples

### 2.1
- C

```c
#include <stdio.h>
typedef long long i64;
i64 a[100];
i64 tmp;

int main() {
  a[0] = 300;
  a[1] = 200;

  // Обмен 2-х элементов
  // Основная идея - отработать перемещение через имитацию индексов
  printf("a[0] = %lld\n", a[0]);
  printf("a[1] = %lld\n", a[1]);

  tmp = a[1];
  a[1] = a[0];
  a[0] = tmp;

  printf("a[0] = %lld\n", a[0]);
  printf("a[1] = %lld\n", a[1]);

  return 0;
}
```

- EO

```java
[arg...] > global

  stack > allocator

  ram 2048 allocator > g-ram

  array (c_int64) (ptr g-ram 0) 100 > a

  c_int64 (ptr g-ram 800) > tmp

  [arg] > main

    seq > @
      write (get a 0) 300
      write (get a 1) 200

      printf "a[0] = %d\n" (get a 0)
      printf "a[1] = %d\n" (get a 1)

      write tmp (get a 1)
      write (get a 1) (get a 0)
      write (get a 0) tmp

      printf "a[0] = %d\n" (get a 0)
      printf "a[1] = %d\n" (get a 1)

      TRUE

  main arg > @
```

### 2.2
- C

```c
// Обмен 2-х элементов
// Основная идея - отработать перемещение через имитацию индексов
// Индексы задаются через переменные
#include <stdio.h>
typedef long long i64;
i64 a[100];
i64 tmp;
i64 i = 0;
i64 j = 1;

int main() {
  a[i] = 300;
  a[j] = 200;

  printf("a[0] = %lld\n", a[i]);
  printf("a[1] = %lld\n", a[j]);

  tmp  = a[j];
  a[j] = a[i];
  a[i] = tmp;

  printf("a[0] = %lld\n", a[i]);
  printf("a[1] = %lld\n", a[j]);

  return 0;
}
```

- EO

```java
[arg...] > global

  stack > allocator

  ram 2048 allocator > g-mem

  array (c_int64) (ptr g-mem 0) 100 > a

  c_int64 (ptr g_mem 800) > tmp

  c_int64 (ptr g_mem 808) > i

  c_int64 (ptr g_mem 816) > j

  [arg] > main

    seq > @
      write i 0
      write j 1
      write (get a i) 300
      write (get a j) 200

      printf "a[0] = %d\n" (get a i)
      printf "a[1] = %d\n" (get a j)

      write tmp (get a i)
      write (get a j) (get a j)
      write (get a i) tmp

      printf "a[0] = %d\n" (get a i)
      printf "a[1] = %d\n" (get a j)

      TRUE

  main arg > @
```

### 2.3
- C

```c
// Обмен 2-х элементов
// Основная идея - отработать перемещение через имитацию индексов
// Индексы задаются через переменные
#include <stdio.h>
typedef long long i64;
i64 a[100];
i64 tmp;
i64 i = 0;

int main() {
  a[i] = 300;
  a[i+1] = 200;

  printf("a[0] = %lld\n", a[i]);
  printf("a[1] = %lld\n", a[i+1]);

  tmp  = a[i+1];
  a[i+1] = a[i];
  a[i] = tmp;

  printf("a[0] = %lld\n", a[i]);
  printf("a[1] = %lld\n", a[i+1]);

  return 0;
}
```

- EO

```java
[arg...] > global

  stack > allocator

  ram 2048 allocator > g-mem

  array (c_int64) (ptr g-mem 0) 100 > a

  c_int64 (ptr g_mem 800) > tmp

  c_int64 (ptr g_mem 808) > i

  [arg] > main

    seq > @
      write i 0
      write (get a i) 300
      write (get a (add i 1)) 200

      printf "a[0] = %d\n" (get a i)
      printf "a[1] = %d\n" (get a (add i 1))

      write tmp (get a (add i 1))
      write (get a (add i 1)) (get a i)
      write (get a i) tmp

      printf "a[0] = %d\n" (get a i)
      printf "a[1] = %d\n" (get a (add i 1))

      TRUE

  main arg > @
```

### 2.4
- C

```c
#include <stdio.h>

typedef long long i64;
typedef struct R {i64 x, y;} R;
typedef struct T {i64 a, b, c;} T;

R r;
T t;

i64 p;

int main() {
  // Работа со структурами
  r.x = 5;
  r.y = 6;

  t.a = 3;
  t.b = 4;
  t.c = 5;

  printf("r = {%lld, %lld}\n", r.x, r.y);
  printf("t = {%lld, %lld, %lld}\n", t.a, t.b, t.c);

  p = 2 * (r.x + r.y);
  printf("pr = %lld\n", p);

  p = t.a + t.b + t.c;
  printf("pt = %lld\n", p);

  return 0;
}
```

- EO

```java
[arg...] > global

  stack > allocator

  ram 2048 allocator > g-mem

  [ptr] > R
    c_int64 (ptr) > x
    c_int64 (add ptr 8) > y
    ...

  [ptr] > T
    c_int64 (ptr) > a
    c_int64 (add ptr 8) > b
    c_int64 (add ptr 16) > c
    ...

  R (ptr g-mem 0) > r

  T (ptr g-mem 16) > t

  c_int64 (ptr g_mem 40) > p

  [arg] > main

    seq > @
      write (r.x) 5
      write (r.y) 6

      write (t.a) 3
      write (t.b) 4
      write (t.c) 5

      printf "r = {%d, %d}\n" (r.x) (r.y)
      printf "t = {%d, %d, %d}\n", (t.a) (t.b) (t.c)

      write p (mul 2 (add (r.x) (r.y)))
      printf "pt = %d\n" p

      write p (add (r.a) (add (r.b) (r.c)))
      printf "pt = %d\n" p

      TRUE

  main arg > @
```
### 2.5
- C

```c
#include <stdio.h>

typedef long long i64;
typedef struct R {i64 x, y;} R;
typedef struct T {i64 a, b, c;} T;
typedef union F {R r; T t;} F;

F f;

i64 p;

int main() {
  // Работа с объединением
  f.r.x = 10;
  f.t.b = 20;
  f.t.c = 25;

  printf("fr = {%lld, %lld}\n", f.r.x, f.r.y);
  printf("ft = {%lld, %lld, %lld}\n", f.t.a, f.t.b, f.t.c);

  p = 2 * (f.r.x + f.r.y);
  printf("pfr = %lld\n", p);

  p = f.t.a + f.t.b + f.t.c;
  printf("pft = %lld\n", p);

  return 0;
}
```

- EO

```java
[arg...] > global

  stack > allocator

  ram 2048 allocator > g-mem

  [ptr] > R
    c_int64 (ptr) > x
    c_int64 (add ptr 8) > y
    ...

  [ptr] > T
    c_int64 (ptr) > a
    c_int64 (add ptr 8) > b
    c_int64 (add ptr 16) > c
    ...

  [ptr] > F
    R (ptr) > r
    T (ptr) > t
    ...

  F (ptr g-mem 0) > f

  c_int64 (ptr g-mem 24) > p

  [arg] > main

    seq > @
      write (f.r.x) 10
      write (f.t.b) 20
      write (f.t.c) 25

      printf "fr = {%d, %d}\n" (f.r.x) (f.r.y)
      printf "ft = {%d, %d, %d}\n" (f.t.a) (f.t.b) (f.t.c)

      write p (mul 2 (add (f.r.x) (f.r.y)))
      printf "pt = %d\n" p

      write p (add (f.t.a) (add (f.t.b) (f.t.c)))
      printf "pt = %d\n" p

      TRUE

  main arg > @
```

### 2.6
- C

```c
#include <stdio.h>

typedef long long i64;
i64 a[100];
i64 *ptr1, *ptr5;

int main() {
  a[0] = 300;
  a[1] = 200;
  a[5] = 500;


  ptr1 = &a[1];
  ptr5 = a + 5;

  *ptr1 += 1000;

  printf("a[1] = %lld\n", *ptr1);
  printf("a[5] = %lld\n", *ptr5);

  return 0;
}

```

- EO

```java
[arg...] > global

  stack > allocator

  ram 2048 allocator > g-mem

  array (c_int64) (ptr g-mem 0) 100 > a

  c_ptr (c_int64) (ptr g-mem 808) > ptr1
  
  c_ptr (c_int64) (ptr g-mem 824) > ptr5

  [arg] > main

    seq > @
      write (get a 0) 300
      write (get a 1) 200
      write (get a 2) 500

      write ptr1 (addr (get a 1))
      write ptr5 (add a 5)

      write (inder ptr1) (add (inder ptr1) 1000)

      printf "a[1] = %d\n" (inder ptr1)
      printf "a[5] = %d\n" (inder ptr5)

      TRUE

  main arg > @
```
