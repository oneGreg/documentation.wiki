
https://github.com/arminkz/BluetoothChat.git

Einrichten einer RFCOMM seriellen Schnittstelle unter Linux
http://www.koehlers.de/wiki/doku.php?id=pc:bluetooth

https://www.javaguides.net/2019/07/javafx-jdbc-mysql-tutorial.html
https://github.com/RameshMF/javafx-registration-form-mysql-tutorial.git

https://www.swtestacademy.com/database-operations-javafx/
https://github.com/swtestacademy/javafxexample.git

https://github.com/lusalome/javafx-ensemble8
https://github.com/Oliver-Loeffler/FXSamples
https://www.sosy-lab.org/Teaching/2018-WS-SEP/slides/12-javafx.pdf
https://github.com/xerial/sqlite-jdbc

Sample JavaFX application with MySQL JDBC operation.
https://gist.github.com/julianjupiter/407352f2c8623c9a1854a73488afd50e




[https://openjfx.io/openjfx-docs/#maven](https://openjfx.io/openjfx-docs/#maven)


https://github.com/dlsc-software-consulting-gmbh/FormsFX

https://openjfx.io/openjfx-docs/modular

https://aboullaite.me/javafx-docker/

https://github.com/mviereck/x11docker

http://wiki.ros.org/docker/Tutorials/GUI#The_safer_way


`sudo apt-get install openjdk-17-jdk`



https://news.ycombinator.com/item?id=30810410


```
    # Dockerfile
    FROM debian:11-slim
    RUN apt-get -y update && apt-get -y install firefox-esr 
    CMD ["firefox"]


    # docker-compose.yaml
    services:
      firefox:
        image: firefox
        build: .
        environment:
          DISPLAY: ${DISPLAY}
        network_mode: host
        volumes:
          - ${XAUTHORITY}:/root/.Xauthority
          - /tmp/.X11-unix:/tmp.X11-unix

This way you can run it with just:
    docker-compose up
```


