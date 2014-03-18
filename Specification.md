All documentation and comments should be written in English.

### Terms

- Constant Form: all upper case letters and underscore to separate words(e.g. `HTTP_PORT = 3000`).

### Configuration

- All options should be put in `conf/app.ini` file in INI format.
- All keys' name should use *Constant Form* except sections' name.

### Source Code

- All files should have LICENSE notification in the first line.
- All variables(block), constants(block), functions, methods, types(block) should have comments.
- All constants should use *Constant Form* with prefix of certain type(e.g. `UT_INDIVIDUAL` for user type of individual).
- Each file should **ONLY** have one import block, and the block has 4 parts in order: Go Standard Library, Third-party packages, packages in same organization but not same repository, sub-packages of same repository. Use a blank line to separate them.
- To mark to do, must start with `// TODO:`.