*This project has been created as part of the 42 curriculum by <miwehbe>.*

# libft

## Description

libft is the very first project at 42, and honestly one of the most important ones. The goal is simple: rewrite a bunch of standard C library functions from scratch, without using the originals. No `strlen`, no `memcpy`, no `atoi` — you implement all of it yourself.

It might sound tedious at first, but it forces you to actually understand what these functions do under the hood instead of just calling them blindly. By the end, you have your own personal C library (`libft.a`) that you'll carry with you and reuse in almost every future project at 42.

The library is split into two parts:

- **Part 1** — reimplementations of standard libc functions (string manipulation, memory, character checks, etc.)
- **Part 2** — additional utility functions not found in libc, or that work differently (substring, split, join, itoa, etc.)

---

## Function List

### Part 1 — Libc functions

These are reimplementations of standard C library functions. They behave exactly like the originals, just prefixed with `ft_`.

Character checks: `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower`

String functions: `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_atoi`, `ft_strdup`

Memory functions: `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc`

### Part 2 — Additional functions

Functions that either don't exist in libc or work in a slightly different way. Most of them allocate memory with `malloc`.

- `ft_substr` — extracts a substring from a string starting at a given index
- `ft_strjoin` — joins two strings into a newly allocated one
- `ft_strtrim` — removes characters from a given set at both ends of a string
- `ft_split` — splits a string using a delimiter and returns an array of strings
- `ft_itoa` — converts an integer to its string representation, handles negatives
- `ft_strmapi` — applies a function to each character and returns a new string
- `ft_striteri` — applies a function to each character in place, passing index and address
- `ft_putchar_fd` — writes a character to a given file descriptor
- `ft_putstr_fd` — writes a string to a given file descriptor
- `ft_putendl_fd` — writes a string followed by a newline to a given file descriptor
- `ft_putnbr_fd` — writes an integer to a given file descriptor

---

## Instructions

### Compilation

Clone the repo and run `make` at the root:

```bash
git clone <your_repo_url>
cd libft
make
```

This will compile all the `.c` files and create `libft.a` at the root of the repository.

### Available make rules

```bash
make        # builds libft.a
make clean  # removes object files
make fclean # removes object files and libft.a
make re     # fclean + make
```

## Resources

- [cppreference — C standard library](https://en.cppreference.com/w/c) — good for understanding types and edge cases


**How AI was used:** AI was used occasionally to double-check my understanding of certain function behaviors (like edge cases in `memmove` with overlapping memory).

---

"The code is clean. Norminette said so. I trust norminette more than myself at this point <3."