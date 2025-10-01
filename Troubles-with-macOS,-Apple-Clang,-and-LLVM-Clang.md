To be specific, on my personal machine I use Homebrew to install additional compilers (as well as `cmake`), rather than install from source like a good person ought to (\s). I imagine, however, that `llvm` (at least, `clang` and `lld`) built from source (on a `macOS` machine) may suffer some of the same issues I encountered. 

Running a regular `cmake` command in a `build` directory will vary depending on your system and your `cmake` setup. For me, in order for `cmake` to find my Homebrew'd Clang *without* conflicting with Apple Clang, or Apple's `ld64` I ended up writing a toolchain file to deal with the pain. Once you get it right, though, building and rebuilding is a breeze. It will build with Apple's `ld64`, but using Homebrew'd 
`lld` (or from-source) is nice to have.

### Make sure `cmake` knows where to find `libc++.modules.json`
Before getting to the toolchain file, this is a common problem I have encountered, which seems to be exclusive to Homebrew given the way it installs `llvm`: 

```bash
CMake Error in CMakeLists.txt:
  The "CXX_MODULE_STD" property on the target "polynomial_nttp"
  requires that the "__CMAKE::CXX23" target exist, but it was not provided by
  the toolchain.  Reason:

    `libc++.modules.json` resource does not exist
```

Of course it does, we just have to point `cmake` to where `libc++.modules.json` is located. Whether `cmake` is installed from source, via `brew`, or e.g. the bundled version that comes with CLion, this error is likely to arise when trying to use `clang` installed via `brew`. We are looking for a file called `Clang-CXX-CXXImportStd.cmake`. Minor warning, if performing this on an application such as CLion, please do so after dealing with `macOS` permissions... prematurely updating the `cmake` file in CLion (say, after one of those common updates) to find `libc++.modules.json` will cause `macOS` to dislike the corrupted, tampered application, and you will have to change it back and go through the permissions process to open the app... onward!

1. Go to your `cmake` installation directory. Installed via `brew`, this is likely in
   * `/usr/local/opt/cmake` on Intel / x86_64 machines
   * `/opt/homebrew/cmake` on Arm64 machines
   * `/Applications/CLion.app/Contents/bin/cmake` if using the `cmake` bundled with CLion
2. Once in your `cmake` installation directory, find `/share/cmake/Modules/Compiler`
   * `/usr/local/opt/cmake/share/cmake/Modules/Compiler` is the full path on my Intel-based Mac
   * `/opt/homebrew/cmake/share/cmake/Modules/Compiler` is my _**guess**_ for ARM64-based Macs
   * `/Applications/CLion.app/Contents/bin/cmake/mac/x64/share/cmake/Modules/Compiler` is the full path for the version of `cmake` bundled with CLion, on my Intel-based Mac (I do not know at this time circa October 1, 2025 if this path changes for ARM64-based Macs)
3. Locate and open the file `Clang-CXX-CXXImportStd.cmake`
4. Locate the first `execute_process(...` command, which should be within the first 20 lines of the file. It will look something like:
    ```cmake
    execute_process(
        COMMAND
            "${CMAKE_CXX_COMPILER}"
            ${CMAKE_CXX_COMPILER_ID_ARG1}
            -print-file-name=libc++.modules.json
        ...
    ```
    although there may be a slight difference with newer `cmake` versions, e.g. `${_clang_modules_json_impl}.modules.json`. 
5. The problem stems from `cmake` not finding `libc++.modules.json`, because it expects a more traditional installation of `clang`, presumably build-from-source; `brew` places `libc++.modules.json` in a different directory. 
   * I believe `cmake` is looking in the directory `/llvm/lib/cmake/clang`, but `brew` places it in `/llvm/lib/c++`. Confirm where your `libc++.modules.json` file is.
   * Prepend `../../c++/` to `libc++.modules.json` in the above snippet, i.e. it should now look like
   ```cmake
    execute_process(
        COMMAND
            "${CMAKE_CXX_COMPILER}"
            ${CMAKE_CXX_COMPILER_ID_ARG1}
            -print-file-name=../../c++/libc++.modules.json
        ...
    ```
6. Clear `cmake` cache and rerun the command that landed us with the Cmake Error above, `libc++.modules.json resource does not exist` to see if this properly fixed the issue.

Hopefully this clears up the issue of finding the `.json` file. Sadly, every time you update CLion, you will likely need to perform this same hack, for the time being (circa October 1, 2025). Now let's visit the toolchain.

### Toolchain for `brew install llvm` and `brew install lld` 

Full disclosure, __*unlike with the `cpp` files in this project, this `cmake` toolchain was created with the help of Google's AI Mode*__, i.e. vibe-coded with great thanks to the Google-bot.
(to return)