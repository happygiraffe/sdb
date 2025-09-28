## Building a Debugger

My working through of Sy Brand's
[Building a Debugger](https://nostarch.com/building-a-debugger).

### vcpkg

Setup:

```sh
% cd ..
% git clone https://github.com/microsoft/vcpkg.git
% vcpkg/bootstrap-vcpkg.sh
% cd -
% cmake -S $PWD -B $PWD/build -DCMAKE_TOOLCHAIN_FILE=$PWD/../vcpkg/scripts/buildsystems/vcpkg.cmake
```
