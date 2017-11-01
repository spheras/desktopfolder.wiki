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

Once it's working, [[see this page|using uncrustify]] to learn how to use it!

To run uncrustify on the source files, navigate to `src/` and run uncrustify like this:
```bash
uncrustify --replace --no-backup -c ../etc/uncrustify-elementary-vala.cfg */*.vala *.vala
```

Run uncrustify on the code with the above command before you commit your changes! This helps keeps the commit noise down.

### Make sure you don't end comment lines with a \ (backslash)!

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