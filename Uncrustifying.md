## Installing uncrustify

To easily install uncrustify 0.65, run the following in the terminal:

```bash
cd ~/Downloads # or wherever you want it
wget https://github.com/uncrustify/uncrustify/archive/uncrustify-0.65.tar.gz
tar -xf uncrustify-0.65.tar.gz
cd uncrustify-uncrustify-0.65/cmake/
cmake ..
sudo make install
```

All of that in one line:
```bash
cd ~/Downloads && wget https://github.com/uncrustify/uncrustify/archive/uncrustify-0.65.tar.gz && tar -xf uncrustify-0.65.tar.gz && cd uncrustify-uncrustify-0.65/cmake/ && cmake .. && sudo make install
```

Test it with `uncrustify --version`. It should output `Uncrustify-0.65_f`.

## Using uncrustify
### Setting up the pre-commit hook

The pre-commit hook runs uncrustify for you automatically when you commit. This removes the need to manually run it.

To set it up, simply run these commands from the base repository folder:

```bash
cp pre-commit .git/hooks/
chmod +x .git/hooks/pre-commit
```

uncrustify should now run automatically when you commit.

*NOTE: The hook has not yet been verified to work. (This will be removed when it's been tested.)*


### Manually running uncrustify

The above pre-commit hook should remove the need to run it manually. But if you need to for some reason, navigate to `src/` and run uncrustify like this:
```bash
uncrustify --replace --no-backup -c ../etc/uncrustify-elementary-vala.cfg */*.vala *.vala
```

Run uncrustify on the code with the above command before you commit your changes! This helps keeps the commit noise down.

## Important note

**Make sure you don't end comment lines with a \ (backslash)!**

Otherwise uncrustify turns the next line into a comment as well:

```vala
// This prints a \
my_function ();
```
```vala
// This prints a
// my_function ();
```
It's okay if you put any character after it though:
```vala
// This prints a \ character.
// (or) This prints a \.
my_function ();
```