# ft_printf

A re-implementation of C's `printf`, built as a static library (42 / 1337 project). It uses variadic arguments and writes with `write(2)`.

## Supported conversions

| Specifier | Output |
|---|---|
| `%c` | character |
| `%s` | string |
| `%p` | pointer address in hexadecimal |
| `%d` `%i` | signed integer |
| `%u` | unsigned integer |
| `%x` `%X` | hexadecimal, lower or upper case |
| `%%` | percent sign |

Flags, field width and precision are not supported.

## Build

```bash
make fclean && make    # builds libftprintf.a
```

## Usage

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("%s is %d years old (0x%x)\n", "Ada", 36, 36);
    return (0);
}
```

```bash
cc main.c libftprintf.a -o demo
```
