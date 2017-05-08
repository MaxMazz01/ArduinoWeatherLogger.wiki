# Arduino Weather Logger

Versions:

TestLib - Just a test library, for experimenting with OOP. This is not part of the final project. I am using it to learn Object-Oriented Programming, which will make the final product cleaner, and help when combining the Server and Thingspeak modes.

Arduino Web Server - This version is written to serve an HTML page with temperature sensor data.

Sensor Values to Thingspeak - This version takes sensor values (temperature) and sends it to Thingspeak. In thingspeak, the values are graphed, and are also converted to Celcius

AWS_V1rev1 - The first full Arduino Weather Station. This version sends temperature values to Thingspeak as well as responding to HTTP requests with an HTML page including the current temperature. This version is currently untested.