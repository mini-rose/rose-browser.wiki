Rose is a clean and minimal browser, built on top of WebKit2 and GTK4. We made this
browser because the previous webkit & GTK based thing was surf, which still to this
day uses GTK3 + and the old webkit, which is terribly slow on Linux machines.

- [Use](#Build--use)
- [Features](#Features)
- [Images](#Images)
- [FAQ](#Images)
- [Contact](#Contact)

## Packages
AUR: `yay -S rose-browser`

## Build & use

Compile & install the web browser using:
```
$ make && sudo make install
```

Then, you can just run the browser using the terminal:
```
$ rose https://google.com
```

In order to configure the **default homepage** and **keybindings**, you can edit the `config.h` file,
and then recompile it. Don't worry, a hot-reload editable config file is coming soon. 

## Features
- CLI support
- Tabs 

## Images
<img width="50%" src="https://github.com/mini-rose/rose/blob/master/.github/screenshots/homepage.png?raw=true">
<img width="50%" src="https://github.com/mini-rose/rose/blob/master/.github/screenshots/youtube.png?raw=true">

## FAQ
Q: _Are tabs here yet?_ <br>
A: Yes.

Q: _I don't want to edit C code to configure the browser. Is there any other way?_ <br>
A: Hot-reloaded config files are coming soon.

Q: _How is this different from xyz browser?_ <br>
A: New webkit and gtk for most of the time.

## Contact
- Send a mail to: <contact@fenze.dev>