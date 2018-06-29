- Markdown of Git's wiki : https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet
- linux cheatseet : http://sites.tufts.edu/cbi/files/2013/01/linux_cheat_sheet.pdf
- linux manual  : http://www.bioinformatics.babraham.ac.uk/training/Introduction%20to%20unix.pdf
- Install .deb files
```
.deb files are installed using the dpkg command. So use the following command:

sudo dpkg -i GP6.deb
-i tells dpkg to install
If it gives you errors about other packages/dependencies, run the following to fix it:

sudo apt-get install -f
-f tells apt-get to fix missing dependencies
```
- accessing a node : 
do a qrsh -l hostname=nodeX or ssh nodeX in the master
- sizes : of the files and folders 
du -bsh * (files and folders)
du -ah (files and the total)

- 