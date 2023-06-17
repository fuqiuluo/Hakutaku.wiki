# Preface

Reading memory is a normal and necessary operation, otherwise this project is meaningless. This project provides three ways to read/write memory, including directly operating the/proc/pid/mem file after package selection and injection, and using syscall.

# Plan

Provide kernel model block external memory operation interface to avoid detection (Gu Gu Gu). If necessary, please provide an issue reminder.

# Example

### Using **Reader**

```c++
#include "process.h"
#include "reader.h"

using namespace hak;

pid_t pid = 123456;
auto process = std::make_shared<hak::process>(pid);
process->set_memory_mode(memory_mode::SYSCALL); // set mode
auto reader = hak::memory_reader(process);
```

### Simple reading method

```c++
#include "process.h"

using namespace hak;

pid_t pid = 123456;
auto process = std::make_shared<hak::process>(pid);
process->set_memory_mode(memory_mode::SYSCALL); // set mode

int data;
pointer address = 0x1234567;
process->read(address, &data, sizeof(data));
```
