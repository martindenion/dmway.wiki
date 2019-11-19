#### Format of the message to send

Your JSON message must contain at least these three fields :
* mac
* device
* type

It can also contain these following fields :
* temperature
* humidity
* pressure
* luminosity
* loudness
* gas
* iaq

Example of json_message : 
```
{"mac":"00:12:4b:00:18:d6:f8:9e","device":"zolertia00:12:4b:00:18:d6:f8:9e","type":"remote","ts":1483228800000,"loudness":3228,"luminosity":212,"temperature":24,"humidity":27,"pressure":9899}
```
#### Format of the topic

To publish from your shell, the format of the topic must be "/dev/+/data", replacing '+' with what you want.  

Example of topic : 
```
/dev/temperature/data
```

For the moment, dmway subscribes to all topics in the following format  : 
```
/dev/+/data
```

#### Example of mosquitto_pub

Considering the previous format resctrictions, here is an example of mosquitto_pub command line :

```
$ mosquitto_pub -h localhost -m "{\"mac\":\"1234\",\"device\":\"zolertia1234\",\"type\":\"remote\",\"temperature\":25}" -t "/dev/temperature/data"
```