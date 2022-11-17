- [Use](#Build--use)
- [Features](#Features)
- [Images](#Images)
- [FAQ](#Images)
- [Contact](#Contact)

## Dependencies
- gtk3
- webkit2gtk

## Build & use

Compile & install the web browser using:
```
$ <sudo/doas> ./install.sh
```

Then, you can just run the browser using the terminal:
```
$ rose https://google.com
```

In order to configure the **default homepage** and **keybindings**, you can edit the `config.h` file,
and then recompile it. Don't worry, a hot-reload editable config file is coming soon. 

## Additional features
 * video: gst-libav, gst-plugins-good

## Features
- CLI support
- Tabs 

## FAQ
Q: _Are tabs here yet?_ <br>
A: Yes.

Q: _I don't want to edit C code to configure the browser. Is there any other way?_ <br>
A: Hot-reloaded config files are coming 

## Contact
- Send a mail to: <contact@fenze.dev>