# Example

```c++
#include "process.h"
#include "proc.h"

using namespace hak;

TEST(GetMaps, Main) {
    std::string packageName = "bin.mt.plus";
    try {
        auto pid = hak::find_process(packageName);
        std::cout << "pid: " << pid << "\n";
        auto process = std::make_shared<hak::process>(pid);
        process->set_memory_mode(memory_mode::SYSCALL);

        auto maps = process->get_maps();
    } catch (std::exception& e) {
        std::cout << "error: " << e.what() << "\n";
    }
}
```

## If you want to specify a memory range, you can do this

```c++
#include "process.h"
#include "proc.h"

using namespace hak;

TEST(GetMaps, Main) {
    std::string packageName = "bin.mt.plus";
    try {
        auto pid = hak::find_process(packageName);
        std::cout << "pid: " << pid << "\n";
        auto process = std::make_shared<hak::process>(pid);
        process->set_memory_mode(memory_mode::SYSCALL);

        auto maps = process->get_maps(memory_range::AS | memory_range::JH);
    } catch (std::exception& e) {
        std::cout << "error: " << e.what() << "\n";
    }
}
```