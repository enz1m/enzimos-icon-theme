# enzimOS Icon Theme

`enzim` is the Linux icon theme for enzimOS. It provides scalable icons for
applications, folders, devices, file types, status indicators and emblems. The
theme inherits from Adwaita and hicolor for icons outside its collection.

<p align="center">
  <a href="docs/screenshots/icons.png"><img src="docs/screenshots/icons.png" width="800" alt="A sample of the theme: twenty application icons, folders and devices, and file type icons such as PDF, JSON, ZIP and Markdown"></a>
  <br><sub>Applications, places and devices, and file types</sub>
</p>

## Install

From the repository root, copy the `enzim` directory to your user icon directory:

```sh
icons_dir="${XDG_DATA_HOME:-$HOME/.local/share}/icons"
mkdir -p "$icons_dir"
cp -a enzim "$icons_dir/"
```

Select **enzimOS** in your desktop's icon theme settings. On GNOME, you can also
select it with `gsettings set org.gnome.desktop.interface icon-theme enzim`.
System packages can install the same directory at `/usr/share/icons/enzim`.
Preserve the relative symlinks when copying or packaging the theme.

## Community

Questions, ideas or something to show? Join the [enzimOS forum](https://forum.enzim.dev).

## License

The original artwork is [MIT licensed](LICENSE). Some SVGs contain glyph
outlines from [Archivo](https://github.com/Omnibus-Type/Archivo), copyright
2020 The Archivo Project Authors, under the
[SIL Open Font License 1.1](licenses/Archivo-OFL.txt).
