```python3
# Aug 2024 - hacked this together to (somewhat) convert LaTeX to HTML.

import re
import os
from os.path import join
from glob import glob

def translate(latex):
    latex = re.sub(r"(\\textit{)(.*?)\}", r"*\2*", latex)
    latex = re.sub(r"(\\textbf{)(.*?)\}", r"**\2**", latex)
    latex = re.sub(r"(\\texttt{)(.*?)\}", r"`\2`", latex)
    latex = re.sub(r"\$(.*?)\$", r"$$\1$$", latex)
    latex = re.sub(r"\\\&", "&", latex)
    latex = re.sub(r"``(.*?)''", r'"\1"', latex)
    return(latex)


# Put all files you want to fix in a subdirectory called "fix."
# Works recursively (e.g. /fix/sub/file.tex will get translated).

# File tree:
#  convert
#     convert.py
#     fix
#       file.tex
#       file.tex
#       file.tex
#       sub
#         file.tex

PATH = "fix"
files = [y for x in os.walk(PATH) for y in glob(os.path.join(x[0], '*.md'))]

for f in files:

    with open(f, 'rt', encoding="utf8") as in_file:
        latex = in_file.read()    

    markdown = translate(latex)

    with open(f, 'w', encoding="utf8") as out_file:
        out_file.write(markdown)
```