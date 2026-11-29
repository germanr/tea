# Tea para ti

A personal tea journal for the menu of the Stone Leaf Teahouse in Middlebury, Vermont.

https://germanr.github.io/tea/

The page lists every tea on the menu with the teahouse's descriptions and prices, as photographed in November 2026. We mark the teas we have tried and what we thought of them.

## How it works

- `index.html` is the whole page: markup, styles, the menu (the `MENU` array) and the script.
- `plates/` holds public-domain botanical plates from Wikimedia Commons. The sources are listed under "Pictures" below.
- The notes are not in this repository. They are one file, `notes.json`, in the public repository `germanr/tea-notes`. The page reads and saves that file through the GitHub API, and each save is one commit there. Anyone who opens the page can read the notes.
- A device needs a key to add or change notes. The key is a fine-grained personal access token with read and write access to the contents of `tea-notes` and nothing else. The page asks for it once and keeps it in the browser.
- Without a key, GitHub answers 60 API requests an hour for each network address. Past that limit the page reads the copy of the file on `raw.githubusercontent.com`, which can be five minutes old.
- A tea that is not on the menu is added from the page with the button "Add a tea that is off the menu". It is stored under `extras` in `notes.json`, and its `id` starts with `x-`.

## Changing the menu

Edit the `MENU` array in `index.html`. Each tea has an `id`, and the notes are stored under that `id`, so keep the ids of the teas that are already there. If a new entry uses a Chinese or Japanese character that the page does not use yet, add the character to the `text=` list in the LXGW WenKai TC font link.

Glare covered a few words and prices in the photos. The prices that were hard to read have `u:1` in the `MENU` array, and the page shows them with a question mark.

## Pictures

The botanical plates are in the public domain and come from Wikimedia Commons: Köhler's *Medizinal-Pflanzen* (1887–1898), Thomé's *Flora von Deutschland* (1885), Blanco's *Flora de Filipinas* (about 1880), Siebold and Zuccarini's *Flora Japonica*, Curtis's *Botanical Magazine* (1796), and the U.S. Department of Agriculture Pomological Watercolor Collection, National Agricultural Library (A. A. Newton, 1905). The colors of the cups on the page are illustrations.

This is a personal page. The teahouse did not make it and is not responsible for it.
