### Building .deb
Once you're ready to distribute, run this from the root directory of the project:
```
debuild -uc -us
```

Once it's finished, you will find the .deb file one directory above the root directory (`cd ..`).

To execute the rules:
```
./debian/rules install
```

### Snap creation
Install snap if you don't already have it:
```
sudo apt install snapcraft
```

*Help: What does the below do?*

```
sudo docker pull snapcore/snapcraft
```

```
sudo docker run -v $PWD:$PWD -w $PWD snapcore/snapcraft snapcraft
```