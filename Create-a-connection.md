# How to create a connection

On this page, there will be explained all the instructions about how to create a connection to the server with different circunstances.

## Basic connection
The simplest case. On this case the Pi-hole server usually is installed on a Raspberry Pi and the web administration panel is on the default port (80).
* **IP address:** your Pi-hole server IP
* **Subroute:** empty
* **Port:** empty
* **HTTP/HTTPS:** HTTP

## Basic connection with custom port
On this case, the Pi-hole server is usually installed on a Docker container or virtual machine.
* **IP address:** your Pi-hole server IP
* **Subroute:** empty
* **Port:** the port you are using for the web administration panel
* **HTTP/HTTPS:** HTTP

## HTTPS connection 
You have enabled HTTPS connections on your Pi-hole server config, but you access it using the default HTTPS port (443).
* **IP address:** your Pi-hole server IP or domain
* **Subroute:** empty
* **Port:** empty
* **HTTP/HTTPS:** HTTPS

## HTTPS connection with custom port (or exposed port)
You have enabled HTTPS connections on your Pi-hole server config and you have an exposed port on your router to access it.
* **IP address:** your Pi-hole server IP or domain
* **Subroute:** empty
* **Port:** the port you are exposing for the web administration panel
* **HTTP/HTTPS:** HTTPS