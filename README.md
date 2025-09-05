# Libft

Libft is a custom C library that reimplements standard C library functions and extends them with additional utilities.  
It serves as a foundation for later projects, ensuring a deep understanding of low-level operations like memory management, string handling, and data structures.

---

## 📖 Project Overview
The goal of this project is to create a personal library (`libft.a`) containing:
- Reimplemented **libc functions** (e.g. `memcpy`, `strlen`, `strchr`).
- Additional **utility functions** (e.g. `ft_split`, `ft_itoa`, `ft_strjoin`).
- **Bonus part**: linked list manipulation functions (e.g. `ft_lstnew`, `ft_lstmap`).

This library will be reused across future C projects at 42.

---

## ⚙️ Features

### Mandatory Part
- Functions from `<ctype.h>`:  
  `isalpha`, `isdigit`, `isalnum`, `isascii`, `isprint`
- Functions from `<string.h>`:  
  `strlen`, `memset`, `bzero`, `memcpy`, `memmove`, `strlcpy`, `strlcat`, `strchr`, `strrchr`, `strncmp`, `memchr`, `memcmp`, `strnstr`
- Conversion functions:  
  `atoi`, `toupper`, `tolower`
- Memory allocation:  
  `calloc`, `strdup`

### Additional Functions
- String handling:  
  `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`
- Numeric conversions:  
  `ft_itoa`
- Functional mapping:  
  `ft_strmapi`, `ft_striteri`
- File descriptor utilities:  
  `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`

### Bonus Part
- Linked list utilities:  
  `ft_lstnew`, `ft_lstadd_front`, `ft_lstsize`, `ft_lstlast`,  
  `ft_lstadd_back`, `ft_lstdelone`, `ft_lstclear`, `ft_lstiter`, `ft_lstmap`

---

## 🛠️ Build

Compile the library with:
```sh
make
```

This produces libft.a archive that you can link when compiling your own C program ( gcc myprogram.c -L. -lft -o myprogram)
-in this case, do not forget to include the corresponding header file, #include "libft.h", in your c  source code-
