## How to install lato fonts for Latex on Windows

Mainly followed the instructions in [this](https://tex.stackexchange.com/a/95456) Stack response. 

Assuming this is the first time you've added fonts: 
- created `C:\Computing\texmf`
- added as a "root" in miktex settings 
- ran "refresh FNDB" on main settings tab

Download the font files. 
- for lato, get `lado.zip` from [here](https://ctan.org/tex-archive/fonts/lato?lang=en) 
- copied directories from `lato.zip` directly into this new directory (not the readme's)

- open up cmd terminal (needed admin privileges)
```
initexmf --admin --edit-config-file updmap
```
then add the line to the file that pops up:

```
Map lado.map
```
and save. Afterwards, run
```
initexmf -u  
initexmf --mkmaps
```

Finally ran refresh FNDB again

Test MWE
```
\documentclass{standalone}
\usepackage{helvet}
\usepackage[default]{lato}

\begin{document}
Hello World
\end{document}
```

**Update**: Newer (?) MiKTeX install have replaced the Settings app with Miktex Console. 
Instructions for how to add a texmf root and refresh the name database are [here](https://miktex.org/howto/miktex-console).