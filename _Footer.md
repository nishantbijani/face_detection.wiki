http://stackoverflow.com/questions/14884126/build-so-file-from-c-file-using-gcc-command-line
- javac -compile
- janah -make Header
- keep same name in .c as of generated .h using javah
- make .so as of above.
- put .so in /usr/lib(Load Library Path)
- java -XshowSettings:properties --> to know loadlibraryPath
-java HelloWorld