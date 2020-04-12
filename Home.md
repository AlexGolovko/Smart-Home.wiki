# IoT Attempt Two
## Chapter One

* The main Idea: send an SOS message in Telegram when temperature, humidity, smoke or/and fire is not normal.  
* The second idea: have the ability to ask telegram bot about the microclimate at home.  
* The third idea: improve skills in java using Spring, MongoDB, Docker

### Realisation

Esp32 measures and sends data to CloudMqtt broker with time measuring.  
The first microservice subscribes to the topics and receive in a callback data from the cloud MQTT broker. Names him "Subscriber". Collected data pack in JSON and sends to the second microservice, names him "Facade".  
Facade stores data in mongodb and check the received message on the alarm level of temperature, humidity, smoke, and fire. If any data higher than then alarm level then an SOS message send in Telegram with all measured fields.

## Steps
### Controller
* used [micropython](https://docs.micropython.org/en/latest/esp32/quickref.html#pins-and-gpio) and [Pycharm micro plugin](https://github.com/vlasovskikh/intellij-micropython)
* [Pins configuration](http://medesign.seas.upenn.edu/index.php/Guides/ESP32-pins)
*
