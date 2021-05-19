# Running http-server or telnet-server on iOS

## Initial setup

1) Download "iSH" from App store.

2) Open "iSH" app

3) Run the following commands:

> apk add git

> apk add python3
 
> git clone https://github.com/eliranwong/UniqueBible

## Running telnet-server

> cd UniqueBible

> python uba.py telnet-server

> telnet localhost 8888

You can also access it from another computer/device by running:

`telnet <ip> <port>`

# Running http-server

> cd UniqueBible

> python uba.py http-server



