# Zen Coding And Netbeans Templates

The objective is to write code quickly and efficiently.This tip focuses on HTML code, because it can be tedious to write, however, the technique can be applied to other languages using code editor plugins and different utilities.

## [Zen Coding](https://code.google.com/p/zen-coding)

The main principle behind then coding is not to repeat yourself. It provides a short syntax to write HTML code.

For netbeans, you can find the plugin under `Tools > Plugins > Available Plugins > Zen Coding`.
After installation and restarting Netbeans, you can start testing in any HTML context files like `index.html` or `index.xhtml` and test the following code

    html:5
    (header>ul>li>a.item-$*3)+.container>.col-md-6.col-xs-12>p*2

Hit `Alt`+`Ctr`+`n` shortcut to start converting the sample to actual HTML code

```html
<!DOCTYPE HTML>
<html lang="en-US">
  <head>
    <meta charset="UTF-8">
    <title></title>
  </head>
  <body>

  </body>
</html
```
And
```html
<header>
    <ul>
        <li>
            <a href="" class="item-1"></a>
            <a href="" class="item-2"></a>
            <a href="" class="item-3"></a>
        </li>
    </ul>
</header>
<div class="container">
    <div class="col-md-6 col-xs-12">
        <p></p>
        <p></p>
    </div>
</div>
```

For more details check [Zen Coding cheat sheet - PDF](https://code.google.com/p/zen-coding/downloads/detail?name=ZenCodingCheatSheet.pdf)

---
## Netbeans Code Templates

Netbeans (and most IDEs) provide a mechanism for writing code templates, that can be expanded.
To check available templates in netbeans or create new ones, check `Tools > Options > Editor > Code Templates`.

Code templates are grouped under different languages in the `Language` select list.

Code templates are accessed by typing the Abbreviation letters in the editor and hitting `Tab` key for text expansion.
Try one or two of the available abbreviations, and come back to try new helpful *Drupal* one.

Add a new abbreviation like `vdd` (var dump die), and write the following code for expanded text.
    var_dump(${selection}${cursor};die;

After hitting `Apply`, you can go a head and try writing `vdd`[`Tab`] and you'll see the expanded code.

For a really helpful *Drupal* logging abbreviation try the new code.

    watchdog(__FUNCTION__, 'Your variable(s) at Line:(%line) File:(%file) is: <pre>%var</pre>',
        array(
          '%line' => (__LINE__ - 2),
          '%file' => __FILE__,
          '%var' => array(${selection}${cursor}),
        )
    );

This simple snippet can be easily used for logging and amount of variables by just selecting the variable and hitting `ALT` + `Enter` and selecting "Surround with watchdog..."

---

These tools are here to help, but don't try to overload yourself with their details. Just keep it simple and enjoy coding with speed.