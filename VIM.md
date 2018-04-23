## VIM Replace String_1 to String_2

`#vim /tmp/testfile.txt`

Press 「Esc」 →  Enter 「:1,$s/123/456/g」 → Press 「Enter」, then finish the replace action.

For this example that is to replace string "123" to string "456" in the whole document.

1,% means from head to tail of the document.  

## Looking for specific string
In c-mode, press / then you will see the / in the bottom. After that, type the string what you would like to look for. Finally, just press ENTER.

? and / are the same feature. The / searches strings from top to bottom. The ? searches strings from bottom to top.

n means continue to search for.

N also means continue to search for, but reverse.