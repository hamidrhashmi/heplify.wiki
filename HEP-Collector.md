### What is HEP Collector?
HEP Collector is a service that takes HEP packets as input and forwards them to HEP Server. It's like a proxy for HEP traffic.

### How to Use HEP Collector?

![image](https://user-images.githubusercontent.com/14875110/175228207-ed8e3845-d468-4191-aad1-b0715bc64791.png)


### How to run heplify as HEP Collector?

we can use param `-hin` as HEP collector
```
heplify -e -hs HEPServer1:9063,HEPserver2:9063 -hin tcp:0.0.0.0:9060
```


