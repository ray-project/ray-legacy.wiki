# Profiling the Photon backend

Add the following to `scheduler.cc` (or `objstore.cc` if you want to profile that):

```C++
// other headers

#include <dlfcn.h>
#include <stdio.h>
#include <unistd.h>

// scheduler code

void exit_hook(int sig) {
  fprintf(stderr, "Exiting on SIGUSR1\n");
  void (*_mcleanup)(void);
  _mcleanup = (void (*)(void))dlsym(RTLD_DEFAULT, "_mcleanup");
  if (_mcleanup == NULL)
       fprintf(stderr, "Unable to find gprof exit hook\n");
  else _mcleanup();
  _exit(0);
}

int main(int argc, char** argv) {
  signal(SIGUSR1, exit_hook);
  if (argc != 2)
    return 1;
  start_scheduler_service(argv[1]);
  return 0;
}
```

You also have to add the following line to ``CMakeLists.txt``:

```
target_link_libraries(scheduler dl)
```

and compile photon using

```
cmake -DCMAKE_CXX_FLAGS=-pg ..
```

Run the scheduler and the workers as usual and once you are done, send SIGUSR1 to scheduler:

```
killall -s SIGUSR1 scheduler
```

This creates a file `gmon.out` in the working directory of the scheduler, which can be inspected with `gprof`.