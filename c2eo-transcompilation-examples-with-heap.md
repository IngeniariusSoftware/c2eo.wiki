## 1. arrays

### 1.0 array

```java
```

### 1.1 without initializing
- C

```c
#include <stdio.h>
long long a[5];
int main() {
    a[0] = 1;
    a[1] = 2;
    a[1] = 5;
    printf("%d\n", a[0]);
    a[0];
    printf("%d\n", a[1]);
    a[1];
    return 0;
}
```

- EO

```java
[arg...] > global

  heap 1024 > g-mem

  array (ptr g-mem 0 8) 5 > a

  [arg] > main

    seq > @
      write (get a 0) 1
      write (get a 1) 2
      write (get a 1) 5
      printf "%d\n" (get a 0)
      printf "%d\n" (get a 1)
      TRUE

  main arg > @
```

### 1.2 initializing a part of an array
- C

```c
#include <stdio.h>
long long a[5] = {1, 5};
int main() {
    printf("%d\n", a[0]);
    a[0];
    printf("%d\n", a[1]);
    a[1];
    return 0;
}
```

- EO

```java
[arg...] > global

  heap 1024 > g-mem

  array (ptr g-mem 0 8) 5 1 5 > a

  [arg] > main

    seq > @
      printf "%d\n" (get a 0)
      printf "%d\n" (get a 1)
      TRUE

  main arg > @
```

### 1.3 full initializing
- C

```c
#include <stdio.h>
long long a[2] = {1, 5};
int main() {
    printf("%d\n", a[0]);
    a[0];
    printf("%d\n", a[1]);
    a[1];
    return 0;
}
```

- EO

```java
[arg...] > global

  heap 1024 > g-mem

  array (ptr g-mem 0 8) 2 1 5 > a

  [arg] > main

    seq > @
      printf "%d\n" (get a 0)
      printf "%d\n" (get a 1)
      TRUE

  main arg > @
```

### 1.4 initializing without length
- C

```c
#include <stdio.h>
long long a[] = {1, 5};
int main() {
    printf("%d\n", a[0]);
    a[0];
    printf("%d\n", a[1]);
    a[1];
    return 0;
}
```

- EO

```java
[arg...] > global

  heap 1024 > g-mem

  array (ptr g-mem 0 8) 2 1 5 > a

  [arg] > main

    seq > @
      printf "%d\n" (get a 0)
      printf "%d\n" (get a 1)
      TRUE

  main arg > @
```

## 2. Array examples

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

  heap 2048 > g-mem

  array (ptr g-mem 0 8) 100 > a

  c_int64 (ptr g_mem 800 8) > tmp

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

  heap 2048 > g-mem

  array (ptr g-mem 0 8) 100 > a

  c_int64 (ptr g_mem 800 8) > tmp

  c_int64 (ptr g_mem 808 8) 0 > i

  c_int64 (ptr g_mem 816 8) 1 > j

  [arg] > main

    seq > @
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

  heap 2048 > g-mem

  array (ptr g-mem 0 8) 100 > a

  c_int64 (ptr g_mem 800 8) > tmp

  c_int64 (ptr g_mem 808 8) 0 > i

  [arg] > main

    seq > @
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