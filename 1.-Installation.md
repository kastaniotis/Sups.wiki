## Installation

There are a few options

### Manual

You can find the executable binary in the last release of the github repo. 

https://github.com/kastaniotis/sups/releases

Just untar it and move it to the /usr/local/bin folder so that it is in your path

``` bash
tar -xvzf ./sups.tar.gz
sudo mv ./sups /usr/local/bin
```
The releases provide precompiled executables for linux x64 and arm64


### Compilation

You can clone the repo or download a release's source code, and compile it with dotnet (since the app is written in C#) 

Please note that you will also need clang installed, since the project is configured for Ahead of Time compilation.

There are a few scripts that do that for you

```bash
./publish.all.sh
```

or if you just want x64 or an arm variant, you can run

```bash
./publish.x64.sh
#or
./publish.arm64.sh
#or
./publish.arm32.sh
```

Keep in mind that you need a properly configured environment for cross-compiling arm and x86 on the same machine. Also keep in mind that dotnet does not currently support ahead of time compilation for arm32.