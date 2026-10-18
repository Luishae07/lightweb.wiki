# Downloads

A page can offer a file that the site itself hosts, with one line directly under `page`:

```
page "My program"
  download_hosted_file=/thing.exe

  column gap=16
    h1 "My program"
    text "Press the button at the top to download it."
```

The browser shows a card at the top of the page with a **Download** button. Clicking it saves the file in the Downloads folder.

## Rules

- The file is **only saved**. The browser never opens it or runs it, and the saved file is not marked as executable.
- It must be on the **same site**: a path like `/thing.exe`. An address on another site, or a path with `..` in it, is ignored.
- Put the file in the site's folder. With [lwserve](lwserve), the file `thing.exe` in the folder is the path `/thing.exe`.
- The file can be up to **32 MB**. Several `download_hosted_file` lines offer several files.
- Files that look like programs or installers (`.exe` `.msi` `.bat` `.sh` `.app` `.dmg` `.pkg` `.jar` `.apk` and similar) show a warning and need a **second click**.
- In the terminal browser the button is a numbered entry; the file is saved to `~/Downloads`, and program-like files need the same number typed twice.

## Try it

Open `sfadocs.nerd/downloadtest.sf` in the Light.web browser. It offers a plain text file and a harmless file named `thing.exe`, so you can see the button, the saving and the warning.
