*This project has been created as part of the 42 curriculum by jpadilha.*

# Get Next Line

## Description

Get Next Line is a project from the 42 curriculum that consists of developing a function capable of reading and returning one line at a time from a file descriptor.

The main purpose of this project is to understand static variables, file descriptors, dynamic memory allocation, and data persistence between function calls.

## Function Prototype

```c
char *get_next_line(int fd);
```

The function returns the next line read from the given file descriptor, including the newline character (`\n`) when present. It returns `NULL` when there is nothing left to read or an error occurs.

## Project Structure

| File | Description |
|---|---|
| `get_next_line.c` | Main function and reading algorithm. |
| `get_next_line_utils.c` | String manipulation helper functions. |
| `get_next_line.h` | Function prototypes, libraries, and buffer configuration. |

## Algorithm

The implementation uses a static pointer called `stash` to preserve characters that have already been read but have not yet been returned.

The algorithm is divided into four main functions:

- `ft_read_file`: reads data in chunks of `BUFFER_SIZE` bytes and accumulates it in the stash until a newline is found or the end of the file is reached.
- `ft_extract_line`: allocates a new string and copies the first line from the stash, including the newline character when present.
- `ft_update_stash`: preserves the remaining characters for the next function call and frees the previous stash.
- `get_next_line`: coordinates the helper functions, handles validation, and returns the extracted line.

### Algorithm Justification

The static variable allows the function to preserve unread portions of previously retrieved data without using global variables or repositioning the file descriptor.

Separating the algorithm into smaller functions improves readability, maintainability, and memory management. Reading in configurable chunks also avoids intentionally reading the entire file before returning the first line.

The returned line is stored in an independent memory allocation, allowing the stash to be updated or freed without affecting the returned string.

## Instructions

Clone the repository and compile the source files with your own test program:

```bash
cc -Wall -Wextra -Werror get_next_line.c get_next_line_utils.c main.c -o gnl
```

To specify a custom buffer size:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl
```

If no buffer size is specified, the default value is `42`.

Execute the program:

```bash
./gnl
```

The caller is responsible for freeing each line returned by `get_next_line`.

## Testing

The mandatory implementation was tested using Norminette, Valgrind, and Francinette.

The tested scenarios include:

- Empty files.
- Invalid file descriptors.
- Single and multiple lines.
- Lines with and without a final newline.
- Multiple consecutive newline characters.
- Very long lines.
- Standard input.
- Read errors.
- Memory leaks.

The implementation passed the reported Francinette tests with buffer sizes of `1`, `10`, `42`, `1000000`, and `10000000`.

## Resources

- `man 2 read`
- `man 2 open`
- `man 2 close`
- `man 3 malloc`
- `man 3 free`
- [C Storage Duration — cppreference](https://en.cppreference.com/w/c/language/storage_duration.html)
- [Francinette](https://github.com/xicodomingues/francinette)

### AI Usage

ChatGPT was used as a learning and debugging assistant throughout the project, particularly to understand file descriptors, static variables, buffer management, and memory allocation.
