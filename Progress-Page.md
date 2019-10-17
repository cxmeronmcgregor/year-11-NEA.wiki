Current progress:

![save2file.py example](https://i.imgur.com/rCh2Wdg.png)
**File:** save2.py

**Code:**

> import sys
> import time

> dicewinner = "Player 2"

> f = open ("winner.txt", "w")
> f = open ("winner.txt", "a")
> f.write(dicewinner)

> f.close()