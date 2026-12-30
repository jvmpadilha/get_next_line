
# Get Next Line

![Language](https://img.shields.io/badge/Language-C-00599C?style=flat-square&logo=c&logoColor=white)
![42](https://img.shields.io/badge/42-Porto-000000?style=flat-square&logo=42&logoColor=white)

*This project has been created as part of the 42 curriculum by jpadilha.*

## Overview

Get Next Line is a C programming project developed as
part of the 42 Porto Common Core curriculum.

Its goal is to implement a function capable of reading
and returning one line at a time from a file descriptor.

The project focuses on static variables, dynamic memory
allocation, file descriptors, buffer management, and
data persistence between function calls.

## Function Prototype

```c
char *get_next_line(int fd);
```

The function returns the next line from a file descriptor,
including the newline character when present.

It returns `NULL` when the end of the file is reached
and no data remains, or when an error occurs.

The caller is responsible for freeing each returned line.

## Implementation

The implementation uses a static pointer called `stash`
to preserve unread data between function calls.

The algorithm is divided into four main functions:

| Function | Description |
|---|---|
| `ft_read_file` | Reads data in chunks until a newline or EOF is reached |
| `ft_extract_line` | Extracts the next line from the stash |
| `ft_update_stash` | Preserves remaining data for subsequent calls |
| `get_next_line` | Coordinates reading, extraction and memory management |

Reading in configurable chunks allows the function to
process files incrementally without intentionally loading
the entire file before returning the first line.

## Project Structure

| File | Description |
|---|---|
| `get_next_line.c` | Main function and reading algorithm |
| `get_next_line_utils.c` | String manipulation helper functions |
| `get_next_line.h` | Function prototypes and buffer configuration |
| `README.md` | Project documentation |

## Compilation

Requires a C compiler and a Linux or compatible Unix
environment.

Clone the repository:

```bash
git clone https://github.com/jvmpadilha/get_next_line.git
cd get_next_line
```

Compile with a custom test program:

```bash
cc -Wall -Wextra -Werror get_next_line.c \
get_next_line_utils.c main.c -o gnl
```

To specify a custom buffer size:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=10 \
get_next_line.c get_next_line_utils.c main.c -o gnl
```

The default buffer size is 42.

## Usage Example

Create a `main.c` file:

```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int main(void)
{
    int fd;
    char *line;

    fd = open("example.txt", O_RDONLY);
    if (fd < 0)
        return (1);
    line = get_next_line(fd);
    while (line)
    {
        printf("%s", line);
        free(line);
        line = get_next_line(fd);
    }
    close(fd);
    return (0);
}
```

Create an `example.txt` file containing:

```text
Hello, World!
Welcome to Get Next Line.
```

Compile and execute:

```bash
cc -Wall -Wextra -Werror get_next_line.c \
get_next_line_utils.c main.c -o gnl

./gnl
```

Expected output:

```text
Hello, World!
Welcome to Get Next Line.
```

## Testing

Functional checks included:

- Empty files
- Invalid file descriptors
- Multiple lines
- Consecutive newline characters
- Files with and without a final newline
- Long lines
- Repeated calls after EOF

The implementation was also checked with the following
buffer sizes:

`1`, `10`, `42`, `1000000`, `10000000`.

## Concepts Practiced

- Static variables and storage duration
- File descriptors
- Dynamic memory allocation
- Buffer management
- String manipulation
- Data persistence
- Error handling
- Memory management

## Limitations

This repository contains the mandatory implementation
of Get Next Line.

Independent state for multiple file descriptors is not
implemented.

Repeated string concatenation may reduce performance
when processing extremely long lines with small buffers.

## Resources

- C manual pages: `read`, `open`, `close`, `malloc`, `free`
- 42 Get Next Line project subject
- [Francinette](https://github.com/xicodomingues/francinette)

## AI Usage

AI was used as a learning assistant
to clarify static variables, file descriptors, buffer
management, dynamic memory allocation, and memory leaks.

It was also used to review the implementations.

## Author

**João Vitor Martins Padilha**

42 Porto | Information Systems undergraduate

[GitHub](https://github.com/jvmpadilha) |
[LinkedIn](https://www.linkedin.com/in/joao-vitor-padilha-26a070250/)
