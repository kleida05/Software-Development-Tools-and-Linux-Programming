# Software Development Tools & Linux Programming

Projects focused on Python software development, Linux command-line programming, Bash scripting, and operating system fundamentals.

The projects explore software development practices, application profiling and optimization, automated text processing, and process management through Python and Linux system calls.

## Projects

### 1. Twitter Viewer & Editor – Python Software Development

- Developed a command-line Twitter Viewer & Editor in Python, supporting tweet creation, retrieval, updating, deletion, navigation, and file persistence.
- Implemented structured logging using Python's `logging` module and configurable loggers, handlers, and formatters.
- Profiled execution time and memory consumption to identify performance bottlenecks using profiling tools.
- Analyzed profiling results and refactored the application following Python coding conventions and best practices, improving code readability and maintainability.
- Evaluated different data structures for tweet storage, considering mutability, memory usage, and application requirements.
- Implemented unit tests to verify individual application functions and validate expected behavior.

### 2. Linux Programming, Bash Scripting & Process Management

**Linux Command-Line Programming**
- Applied Linux command-line utilities for text processing and file manipulation.
- Implemented operations such as line extraction, insertion, deletion, filtering, sorting, and word counting.
- Used command chaining, pipes, input/output redirection, and tools such as `grep`, `cut`, `sort`, `head`, `tail`, and `wc`.
- Managed file organization and permissions using `mkdir`, `mv`, and `chmod`.

**Bash Scripting**
- Implemented a Twitter Viewer & Editor in Bash, supporting tweet creation, retrieval, updating, deletion, navigation, and file persistence.
- Developed a dictionary-based sentiment analyzer to classify tweets as positive, negative, or neutral.
- Processed tweet data using Bash arrays and positive/negative word dictionaries.
- Optimized sentiment dictionary lookups by grouping words according to their initial characters.

**Python Process Programming**
- Implemented a Zig Zag Process Generator using `os.fork()` to create hierarchical parent-child process structures.
- Managed process creation and termination based on hierarchy levels and branching patterns.
- Implemented inter-process communication using Unix pipes, allowing a parent process to transmit messages to two child processes.
- Managed file descriptors and process synchronization using `os.pipe()`, `os.dup2()`, `os.read()`, `os.write()`, and `os.wait()`.

## Technologies & Concepts

- **Programming Languages:** Python, Bash, Linux Shell
- **Operating System:** Linux
- **Python Modules & Tools:** `os`, `sys`, `logging`, `memory_profiler`
- **Development Practices:** Logging, Profiling, Refactoring, Unit Testing
- **Linux Utilities:** `grep`, `cut`, `sort`, `head`, `tail`, `wc`, `chmod`
- **Process Management:** `fork()`, Process Hierarchies, PID/PPID, Process Synchronization
- **Inter-Process Communication:** Unix Pipes, File Descriptors, `dup2()`

## Key Learning Outcomes

- Applying software engineering practices throughout the software development lifecycle.
- Developing and maintaining command-line applications using Python and Bash.
- Identifying performance bottlenecks through execution-time and memory profiling.
- Improving application structure and maintainability through refactoring and unit testing.
- Automating file manipulation and text processing using Linux utilities.
- Understanding operating system processes, process creation, and synchronization.
- Implementing inter-process communication using Unix pipes and file descriptors.
