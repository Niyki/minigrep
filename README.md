# minigrep

Simple Rust CLI that, when given a query, returns all the lines of a given file that contain the query.

## How to Use

To run, use:

`cargo run -- {query} {file_path}`

Where `{query}` is the word you want to match and `{file_path}` is the relative file path to the file you want to search.

### Case Sensitivity

Case sensitivity can be changed using setting the environment variable `IGNORE_CASE=1`:

#### General Shells

`IGNORE_CASE=1 cargo run -- to poem.txt`

#### PowerShell

If you’re using PowerShell, you will need to set the environment variable and run the program as separate commands:

`PS> $Env:IGNORE_CASE=1; cargo run -- to poem.txt`

This will make IGNORE_CASE persist for the remainder of your shell session. It can be unset with the Remove-Item cmdlet:

`PS> Remove-Item Env:IGNORE_CASE`
