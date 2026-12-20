<div align="center">

# 🖨️ ft_printf

**My own version of `printf`, written from scratch in C**

![C](https://img.shields.io/badge/C-4F86B0?style=flat-square&logo=c&logoColor=white)
![Variadic functions](https://img.shields.io/badge/Variadic%20functions-7BAFD4?style=flat-square)
![Static library](https://img.shields.io/badge/Static%20library-7BAFD4?style=flat-square)
![42 Madrid](https://img.shields.io/badge/42-Madrid-4F86B0?style=flat-square)

<img src="assets/printf.svg" alt="Animation: ft_printf reads Hi %s, %d in hex is %x%c; plain text is copied, each conversion takes the next argument, and the output Hi Manu, 42 in hex is 2a! is printed with a return value of 25" width="880" />

[🔤 Conversions](#-conversions) · [🚀 Usage](#-usage) · [🧠 How it works](#-how-it-works) · [📚 What I learned](#-what-i-learned)

</div>

---

## 🔤 Conversions

```c
int ft_printf(const char *format, ...);
```

It prints the text in `format`, replacing each conversion with the next argument, and **returns the number of characters printed**, like the real `printf`.

| Conversion | Prints | Example | Output |
|---|---|---|---|
| `%c` | a character | `ft_printf("%c", 'A')` | `A` |
| `%s` | a string (`(null)` for `NULL`) | `ft_printf("%s", "hello")` | `hello` |
| `%p` | a pointer, in hexadecimal | `ft_printf("%p", ptr)` | `0x16f3529f8` |
| `%d` / `%i` | a signed integer | `ft_printf("%d", -42)` | `-42` |
| `%u` | an unsigned integer | `ft_printf("%u", 3000000000u)` | `3000000000` |
| `%x` / `%X` | hexadecimal, lower / upper case | `ft_printf("%x %X", 255, 255)` | `ff FF` |
| `%%` | a percent sign | `ft_printf("100%%")` | `100%` |

---

## 🚀 Usage

```bash
git clone https://github.com/manuelcuesta2005/printf.git
cd printf
make                 # builds libftprintf.a
```

```c
#include "ft_printf.h"

int main(void)
{
    int n = ft_printf("Hi %s, %d in hex is %x%c", "Manu", 42, 42, '!');
    // Hi Manu, 42 in hex is 2a!      n = 25
    return (0);
}
```

```bash
cc main.c libftprintf.a -o demo && ./demo
```

---

## 🧠 How it works

<details open>
<summary><b>1️⃣ Read the format, one character at a time</b></summary>
<br/>

Plain characters are written as they are. When a `%` appears, the next character says which conversion to do:

```c
while (format[i])
{
    if (format[i] == '%' && format[i + 1] != '\0')
    {
        length += case_print(&args, format[i + 1]);   // a conversion
        i++;
    }
    else
        length += ft_putchar(format[i]);              // plain text
    i++;
}
```
</details>

<details>
<summary><b>2️⃣ Take the next argument from the <code>va_list</code></b></summary>
<br/>

`ft_printf` doesn't know how many arguments it will get, so it reads them one by one with `<stdarg.h>`: `va_start`, then `va_arg` with the type each conversion expects, then `va_end`. The `va_list` is passed **by pointer** to the helper, so every conversion moves on to the next argument.
</details>

<details>
<summary><b>3️⃣ Turn numbers into text</b></summary>
<br/>

- **Decimal:** `ft_putnbr` prints the digits recursively, and handles `INT_MIN` on its own because `-2147483648` can't be made positive in an `int`.
- **Hexadecimal:** `ft_puthexa` takes the number apart with `% 16`, maps each part to `0-9a-f`, and prints the digits in reverse order. `%p` does the same on the pointer's address, after `0x`.

Each helper returns how many characters it printed, and `ft_printf` adds them up for the return value.
</details>

---

## ✅ Tested

The output and the return value were compared with the real `printf` for `0`, `INT_MIN`, `INT_MAX`, `UINT_MAX`, empty strings, `NULL` strings, pointers and `%%`: **all equal**.

---

## 🗂️ Project structure

```text
printf/
├── ft_printf.c      # reads the format and picks the conversion
├── ft_putchar.c     # %c and %%
├── ft_putstr.c      # %s
├── ft_putnbr.c      # %d, %i and %u
├── ft_puthexa.c     # %x and %X
├── ft_putptr.c      # %p
└── ft_printf.h
```

---

## 📚 What I learned

- 🎛️ **Variadic functions:** `va_start`, `va_arg`, `va_end`, and how to pass a `va_list` safely to other functions.
- 🔢 **Number bases:** printing in decimal and hexadecimal by hand.
- 🧪 **Edge cases:** `INT_MIN`, `NULL` strings and pointers.
- 📦 **Static libraries:** building `libftprintf.a` with `ar`, to reuse it in later projects.

---

## 👤 Author

<div align="center">

<a href="https://github.com/manuelcuesta2005"><img src="assets/author-manuelcuesta2005.svg" alt="Manuel Cuesta (@manuelcuesta2005)" width="462" /></a>

Made at **42 Madrid**.

</div>
