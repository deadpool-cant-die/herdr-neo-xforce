# Neo-XForce

A high-contrast, electric cyan theme for Herdr. The palette is still evolving.

![Neo-XForce preview with a sample project and the 16 ANSI colors](preview.png)

Neo-XForce pairs a deep navy terminal with white text and a cyan cursor. Blue borders separate panels under bright overhead lighting. Amber marks blocked tasks and green marks completed ones.

The preview shows a sample workspace. The theme changes colors in Herdr and its terminal palette. Your layout, key bindings, and installed mods stay in place.

## Install

On macOS or Linux, run these commands while Herdr is open. They download the theme file and select it for the current layout.

```sh
dir="${HERDR_APP_HOME:-$HOME/.config/herdr-app}/themes"
mkdir -p "$dir"
curl -fL https://github.com/deadpool-cant-die/herdr-neo-xforce/releases/download/v0.1.0/neo-xforce.json -o "$dir/neo-xforce.json"
herdr-app do app.theme --name neo-xforce
```

You can also download [neo-xforce.json](neo-xforce.json), put it in the `themes` folder inside your Herdr app directory, and select **neo-xforce** in Settings.

Look for the cyan cursor and navy background. Programs that set their own RGB colors may look the same as before.

## Remove

Select another theme in Settings, then remove the file.

```sh
rm "${HERDR_APP_HOME:-$HOME/.config/herdr-app}/themes/neo-xforce.json"
```

## License

[MIT](LICENSE)
