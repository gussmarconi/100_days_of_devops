```markdown
# Day 001: Linux User Setup Notes

## Create Non-Interactive User

To create the user with a non-interactive shell, prepend the command with `sudo` and
use the `-s` flag to set the shell to `/sbin/nologin`:

```bash
sudo useradd -s /sbin/nologin jim
```

## Verify Success

Run the following command to check the newly created user's entry in the `passwd`
file:

```bash
grep jim /etc/passwd
```

> **Expected Output:**
>
> ```text
> jim:x:1001:1001::/home/jim:/sbin/nologin
> ```
> *(Note: The original text mentioned `ravi` in the example, but I corrected it to
match the user `jim` created above for consistency)*

### Summary of Commands

| Action | Command |
|--------|---------|
| Create User with restricted shell | `sudo useradd -s /sbin/nologin <username>` |
| Verify Shell Setting | `grep <username> /etc/passwd` |
