# Shell, I/O Redirections and filters

Bash scripts that practice I/O redirection, pipes and text filters
(`echo`, `cat`, `head`, `tail`, `find`, `wc`, `sort`, `uniq`, `grep`, `tr`, `rev`, `cut`).

| File | Description |
| --- | --- |
| `0-hello_world` | Prints `Hello, World` followed by a new line. |
| `1-confused_smiley` | Prints the confused smiley `"(Ôo)'`. |
| `2-hellofile` | Displays the content of `/etc/passwd`. |
| `3-twofiles` | Displays the content of `/etc/passwd` and `/etc/hosts`. |
| `4-lastlines` | Displays the last 10 lines of `/etc/passwd`. |
| `5-firstlines` | Displays the first 10 lines of `/etc/passwd`. |
| `6-third_line` | Displays the third line of the file `iacta`. |
| `7-file` | Creates the file `\*\\'"Best School"\'\\*$\?\*\*\*\*\*:)` containing `Best School`. |
| `8-cwd_state` | Writes the output of `ls -la` into `ls_cwd_content` (overwriting it). |
| `9-duplicate_last_line` | Duplicates the last line of the file `iacta`. |
| `10-no_more_js` | Deletes every regular `.js` file in the current directory and its subfolders. |
| `11-directories` | Counts the directories and sub-directories (hidden ones included) in the current directory. |
| `12-newest_files` | Displays the 10 newest files in the current directory, newest first. |
| `13-unique` | Prints, sorted, only the words from the input that appear exactly once. |
| `14-findthatword` | Displays the lines of `/etc/passwd` that contain `root`. |
| `15-countthatword` | Displays the number of lines of `/etc/passwd` that contain `bin`. |
| `16-whatsnext` | Displays the lines of `/etc/passwd` that contain `root` and the 3 lines after each. |
| `17-hidethisword` | Displays the lines of `/etc/passwd` that do not contain `bin`. |
| `18-letteronly` | Displays the lines of `/etc/ssh/sshd_config` that start with a letter. |
| `19-AZ` | Replaces every `A` with `Z` and every `c` with `e` in the input. |
| `20-hiago` | Removes every `c` and `C` from the input. |
| `21-reverse` | Reverses its input. |
| `22-users_and_homes` | Displays every user and their home directory from `/etc/passwd`, sorted by user. |
