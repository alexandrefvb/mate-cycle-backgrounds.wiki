# Welcome to the mate-cycle-backgrounds wiki!

### Installation and usage :

execute the commands below
```
$ cd
$ git clone https://github.com/alexandrefvb/mate-cycle-backgrounds
$ mv mate-cycle-backgrounds/cycle-backgrounds.py ./
$ python cycle-backgrounds.py
```
with the options

```
-h, --help              Show the help (equivalent of this page)
-d DIR, --dir=DIR       Directory with background images to cycle (required)
-t TRANSITION_TIME, --transition=TRANSITION_TIME
                        Transition time in seconds (defaults to 5 seconds)
-s STATIC_TIME, -static=STATIC_TIME
                        Static time in seconds (defaults to 60 seconds)
-o BACKGROUND_XML, --output=BACKGROUND_XML
                        Background XML file name (defaults to background.xml)
-r, --random            Automatically randomize file list (default false)
```
So a normal call could be ```$ python cycle-backgrounds.py -d Pictures/Backgrounds_to_cycle -t 10 -s 300```.
Then change your background with the XML file made by this script (default background.xml in the directory you give to -d)