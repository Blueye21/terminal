This is my attempt to create a Fallout style terminal, in the browser. I made this to combine all terminal entries into a single place to look at, but you can use this for anything you want. terminals.json is what controls the text displayed. 
To run it simply host it on a local server, which can be done in a command prompt:
```
cd path\to\project
python3 -m http.server 8000
```

This will run the server at `http://[::1]:8000/terminal.html`.
Some of the sounds will require the webpage to be given sound autoplay permission.

Controls:
`Tab: Back one page`,
`ESC: Exit terminal`
