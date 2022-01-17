## 1. arrays

### 1.1 without initializing
- C

```c
#include <stdio.h>

long long a[5];

int main() {
  a[0] = 1;
  a[1] = 2;
  a[1] = 5;
  printf("a[%d] = %d\n", 0, a[0]);
  printf("a[%d] = %d\n", 1, a[1]);
}
```

- EO

```java
```

### 1.2 initializing a part of an array
- C

```c
#include "stdio.h"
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
```

### 1.3 full initializing
- C

```c
#include "stdio.h"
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
```

### 1.4 initializing without length
- C

```c
#include "stdio.h"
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
```
