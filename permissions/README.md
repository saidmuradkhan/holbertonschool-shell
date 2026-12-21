# Shell, permissions

Scripts about Linux users, groups and file permissions (`chmod`, `chown`, `chgrp`, `su`, `whoami`, `groups`).

| File | Description |
|------|-------------|
| `0-iam_betty` | Switches the current user to `betty`. |
| `1-who_am_i` | Prints the effective username of the current user. |
| `2-groups` | Prints all the groups the current user is part of. |
| `3-new_owner` | Changes the owner of the file `hello` to `betty`. |
| `4-empty` | Creates an empty file called `hello`. |
| `5-execute` | Adds execute permission for the owner of `hello`. |
| `6-multiple_permissions` | Adds execute permission for the owner and group, and read permission for others, to `hello`. |
| `7-everybody` | Adds execute permission for the owner, the group and others to `hello`. |
| `8-James_Bond` | Sets the mode of `hello` to `007` (only others have all permissions). |
| `9-John_Doe` | Sets the mode of `hello` to `-rwxr-x-wx` (`753`). |
| `10-mirror_permissions` | Sets the mode of `hello` to the same mode as `olleh`. |
| `11-directories_permissions` | Adds execute permission for everyone to all subdirectories of the current directory. |
| `12-directory_permissions` | Creates the directory `my_dir` with permissions `751`. |
| `13-change_group` | Changes the group owner of `hello` to `school`. |
| `14-change_owner_and_group` | Changes the owner to `vincent` and the group to `staff` for all files and directories in the working directory. |
| `15-symbolic_link_permissions` | Changes the owner and group of the symbolic link `_hello` itself to `vincent` and `staff`. |
| `16-if_only` | Changes the owner of `hello` to `vincent` only if it is owned by `guillaume`. |
