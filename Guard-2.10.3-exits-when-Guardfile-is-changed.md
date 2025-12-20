## Problem: Guard no longer reevaluates files

### Option 1: Nice/Better/Recommended Workaround (for projects)

Just like you create binstubs, you can have a `bin/guard` file that reloads automatically.

[Just download this gist](https://gist.github.com/e2/b39b406d0f3309261558) as `bin/guard`.

### Option 2: The Quick-And-Dirty Workaround

Run Guard with this shell one-liner:

```bash
while bundle exec guard; echo "Restarting guard..."; do echo; done
```
And now, every time you change the file, Guard exits and gets restarted by the shell script. The extra `echo` in the while condition is needed as otherwise Guard exits with a non-zero status, breaking the loop.
**Note**: Ctrl-D will no longer close Guard. You can use Ctrl-C to exit Guard.

100% bullet proof, as opposed to how reevaluating was implemented up till now.

### Problems

If guard isn't responding to changes to your Guardfile - you may need to move you `Guardfile` to another directory, and symlink it.