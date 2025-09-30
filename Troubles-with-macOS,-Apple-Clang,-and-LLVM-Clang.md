To be specific, on my personal machine I use `Homebrew` to install additional compilers, rather than install from source like a good person ought to (\s). I imagine, however, that `llvm` (at least, `clang` and `lld`) built from source (on a `macOS` machine) 

Running a regular `cmake` command in a `build` directory will vary depending on your system and your `Cmake` setup. For me, in order for `Cmake` to find my Homebrew'd Clang *without* conflicting with Apple Clang, or Apple's `ld64` I ended up writing a toolchain file to deal with the pain. Once you get it right, though, building and rebuilding is a breeze. It will build with Apple's `ld64`, but using Homebrew'd 
`lld` will speed up compilation and greatly reduce the number of `cmake` steps.

(to return)