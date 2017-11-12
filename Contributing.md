Thank you for considering contributing to Desktop Folder!

<!-- TODO
# Submitting issues
Issues are how we track things like enhancements/features, bug reports, errors and crashes.

See [[Submitting Issues]] for information about creating issues.
-->

# Coding
## Code style
We loosely follow [elementary's code style guidelines](https://elementary.io/docs/code/reference#code-style).

We use [[uncrustify|uncrustifying]] in order to keep the code style consistent and readable. We use a configuration file that's available in `etc/`.

**Do not use `sudo apt install uncrustify`!** In order to keep the uncrustify output consistent, everyone must use the same version. We currently use uncrustify 0.65. The version available on apt can vary (elementary's is outdated).

A pre-commit hook is available that automatically runs uncrustify when committing. This makes it extremely easy to use uncrustify.

See the [[Uncrustifying|uncrustifying]] page for installing and using uncrustify (it's super easy).

## Coding
Once you've set up uncrustify, see [[Building and Running]].

# Translating
See [[Translating]].