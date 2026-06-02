# libft

A C library that reimplements selected libc functions and adds helpers for
strings, memory, file-descriptor output, and linked lists.

## Build

```sh
make
```

This creates `libft.a` at the repository root using `cc`, `-Wall`, `-Wextra`,
and `-Werror`.

## Makefile Rules

- `make`: build the library
- `make clean`: remove object files
- `make fclean`: remove object files and `libft.a`
- `make re`: rebuild from scratch

## Checks

```sh
norminette *.c libft.h
make fclean && make
```
