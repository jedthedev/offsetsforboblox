# CastArgs

you have two methods to find this either segs or string 

# Seg method

Do Alt+B then paste in `40 55 53 56 57 41 56 48 8D 6C 24 D1 48 81 EC C0 00 00 00 48 8B 05 ?? ?? ?? ?? 48 33 C4 48 89 45 1F 45 0F B6 D1 4D 8B F0 48 63 FA 48 8B F1` scroll to the top and u should find sub_1F67860 then add 0x then 1F67860 the offset is `0x1F67860`


# String Method

Shift+F12 then search for `Failed to get value for insertion into SharedTable`  click the string then click X then double click on the code that uses that string scroll to the top to sub_1F95EB0 open it look for the second call then open it  you should find `sub_1F67860` add 0x then 1F67860 the offset is `0x1F67860`
