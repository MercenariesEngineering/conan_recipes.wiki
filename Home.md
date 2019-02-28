# Profile file

For windows, you need this ```~/.conan/prpfile/default``` profile file :
```
[build_requires]
[settings]
os=Windows
arch=x86_64
compiler=Visual Studio
compiler.version=14
build_type=Release
arch_build=x86_64
os_build=Windows
[options]
[env]
CONAN_CMAKE_GENERATOR="Visual Studio 14 2015 Win64"
```

# Build a lib

To build portaudio on windows release :
```
conan create portaudio_2018-12-24.py tdelame/stable -s compiler.runtime=MD -s build_type=Release
```

To build portaudio on windows debug :
```
conan create portaudio_2018-12-24.py tdelame/stable -s compiler.runtime=MDd -s build_type=Debug
```