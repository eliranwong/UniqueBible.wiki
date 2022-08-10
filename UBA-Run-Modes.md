UniqueBibleApp is able to run in various modes:

* [Binary mode](https://github.com/eliranwong/UniqueBible/releases) - Run UBA without needing to pre-install Python.  Currently only available for Windows.

* Webtop mode - [Run UBA using docker](https://github.com/eliranwong/UniqueBible/wiki/Webtop-Version---RECOMMENDED)

* GUI mode - A desktop application using the [Qt library](https://www.qt.io/).  Runs on Windows / macOS / Linux / Chrome OS platforms.  

   `python uba.py` 
   
   `python uba.py gui`

* HTTP/Web mode - UBA acts as a web server and can be accessed by browsers.  Runs on Windows / macOS / Linux / Chrome OS / Android / iOS platforms.

   `python uba.py http-server`

* CLI mode - A command line mode where all input and output is text based.

   `python uba.py cli`

* Telnet mode - UBA acts as a telnet server and can be accessed by telnet clients.

   `python uba.py telnet-server`

* Macro mode - Run a macro command.

   `python uba.py execute-macro macro.ubam`


More info:

https://github.com/eliranwong/UniqueBible/wiki/Remote-CLI
