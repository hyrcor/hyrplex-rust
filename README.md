# Hyrplex Rust

Release builds of **Hyrplex Rust**, a native terminal workbench, and **Hyrplex Terminal** (`hyrplex-terminal`), its standalone terminal daemon and CLI, for macOS (Apple silicon) and Windows (x64).

Download from [Releases](https://github.com/hyrcor/hyrplex-rust/releases). Every release lists the SHA-256 of each file. These are early builds: expect frequent releases.

- **macOS:** the build is not notarized yet, so macOS blocks a downloaded copy ("can't be opened"). Unzip it, then either open it once and choose **System Settings › Privacy & Security › Open Anyway**, or run:

  ```
  xattr -dr com.apple.quarantine "/Applications/Hyrplex Rust.app"
  ```

  (use the folder you put it in). Updates the app installs itself are not blocked.
- **Windows:** unzip and run `Hyrplex Rust.exe`. The build is not code-signed yet: SmartScreen may ask you to confirm.

The installed app checks this repository for updates and installs only files signed with the Hyrplex Rust release key.

The source code will be published here later.
