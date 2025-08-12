- install docker desktop
- install rabbitmq image for docker via rabbitmq or docker site
- install management console image via
`docker pull rabbitmq:3-management`
- run the container
 ```docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management```
