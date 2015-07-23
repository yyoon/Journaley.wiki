Some advanced users might want to customize the exact look and feel of the entries in the view mode. For those users, Journaley accepts a custom CSS file which can override the default CSS rules provided by Journaley.

To provide the custom CSS file, create `Custom.css` file in the following location.

`%APPDATA%\Journaley\Custom.css`

Journaley will automatically read this file and give the custom rules higher priority than the default rules.

For example, you can increase the main text size by including the following block in the `Custom.css` file.

    body {
      font-size: 2em;
    }
