Key Strokes
- to get into insert mode are `a` and `i`
- to get out of it by hitting the `escape` key
- you can hit escape two times in a row and `VI` would definitely be in `command` mode
- to **quit** out of `VI` is `:q` [type `colon`, and `q`]
- to **quit** out of VI without saving is `:q!`
- to **save** the contents of the editor is `:w`
- to **save** the contents and **quit** is `:wq`
- to specify a different file name to save by specifying the name after the `:w filename` like `:w example2` and hit `return`
- to enter `insert` mode in a **new line _below_ the current cursor position** hit `**o**` key
- to enter `insert` mode in a **new line _above_ the current cursor position** hit `**O**` key
- Cutting and/or yanking and pasting a line: 
  + to **delete** or **cut** the line from current cursor position hit `dd` key
  + hit `p` key to **paste** the deleted line after the cursor position
  + commands to paste are `p` and `P`
  + `P` pastes the **specified** or **general buffer** before the cursor position unlike `p` key
  + to move the cursor to the end of the current line hit `$` key
  + and press `a` to append to the current line, type something then hit `escape` key and type `:w example3` to save this file as **example3** file
  + `y` command which operates similarly to the `dd` command which take text from the file **without deleting** the text.  
  + hit `yy` key to yank the current line rather than deleting the line, then hit **p** to paste the yanked line below the line of the current cursor position.
- Yanking and pasting multiple lines: Before we yank and paste multiple lines, let's move the cursor to the beginning of the first line. Hitting `k` key `k` will move the cursor up one line, thus, please hit the `k` key twice, which will bring the cursor to the first line since the cursor was on the third line
  + `h` moves the cursor to the left one character position.
  + `j` moves the cursor down one line.
  + `k` moves the cursor up one line.
  + `l` moves the cursor to the right one character position.
  + `w` moves the cursor forward one word. If the cursor is in the middle of a word, move the cursor to the first character of the next word.
  + to yank three lines from current cursor position downwards, hit the keys `3yy`, then hit `p` key to paste the 3 lines below the line of the current cursor position and save the file as example5 via executing `:w example5` command. 
  + hit `u` key to undo the pasting 
  + to move the cursor to the last line of the file hit `G` key, 
  + if `no` line number specified before executing the command, i.e. `4G` will move the cursor to the forth line of the file, and paste the yanked 3 lines by hitting `p` key
- Searching for text of characters
  + `/` key searches the file downwards for the string specified after the `/` like `/very` and hit `enter`
  + `?` key searches the file upwards for the string specified after the `?`
  + `n` repeats last search given by `'/'` or `'?'`
- Replacing strings of text
  + A word that occurs in a file more than several times can be replaced by using the command `:1,$ s/word/word to replace/g`. For example, executing `:1,$ s/EASY/easy/g` will replace words **EASY** to easy from 1st till the end of the line, which can be changed to any line number by changing "`1`" and/or "`$`" right after the colon.
- to edit a read-only copy of a file, you can use the command `view` like `view example7`
- `man vi` or `view` from the unix prompt to enter the VI editor manual




