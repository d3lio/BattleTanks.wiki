1. Clone the repo somewhere.
2. Provide the `glfw3` to the executable.  
    2.1. **Windows** users should download the latest dll binary from [glfw.org](http://www.glfw.org/download.html), move it in `game/target/debug/deps` and compile the project with the MSVC Rust compiler.  
    2.2. **Linux** users should use their package manager to fetch glfw3.
3. Run `cargo build` inside `game` directory.