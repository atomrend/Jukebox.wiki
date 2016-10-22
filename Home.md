This is an MP3 player that runs as a daemon on a Linux server. A playlist XML file contains a list of available songs along with metadata such as title, album, artist, genre, comment, year, and whether it is a favorite. Albums of songs are also organized within the playlist file. The daemon is controlled by a client, such as the jukeboxClient. Communication happens through a unix domain socket.

Filtering of songs is possible for an album. Example: artist == SomeBand && year < 2000

The Makefile for the libmpg123 library was set up for my Ubuntu server. Depending on the operating system and server hardware, the Makefile may not work for the user. To determine which assembly files should be compiled into the library, the user should compile mpg123.
* Download the mpg123-1.23.8.tar.bz2 archive from the mpg123 website.
* Uncompress the archive: tar xjf mpg123-1.23.8.tar.bz2
* navigate into the directory: cd mpg123-1.23.8
* execute the configure script: ./configure
* build mpg123 and pipe the output to a file: make >& tmp.txt
* Note which assembly files (the .S files) and also which compile options (the -D..., such as -DOPT_X86_64)
* Modify the Makefile in the ASSEMBLY section to have the .S files needed and the DEFINES section to have the -D... options