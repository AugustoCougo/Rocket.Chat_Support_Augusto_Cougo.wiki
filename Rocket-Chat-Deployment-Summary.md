# Welcome to the Rocket.Chat_Support_Augusto_Cougo wiki:

### **Deploying my own Rocket.Chat server instance with Docker & Docker Compose:**

Document accessed: https://docs.rocket.chat/quick-start/deploying-rocket.chat/rapid-deployment-methods/docker-and-docker-compose

**1.** Saved into files `Docker.Official.Image/compose.yml`

https://github.com/RocketChat/Docker.Official.Image/blob/master/compose.yml
	
**2.** Opened terminal at Windows Power Shell and ran `curl -L https://get.docker.com/ | sh`

**3.** PS C:\Users\windows\documents> `cd C:\Users\windows\OneDrive\Documentos\Rocket.chat`

**4.** PS C:\Users\windows\OneDrive\Documentos\Rocket.chat> `ls`
	
	    Diretório: C:\Users\windows\OneDrive\Documentos\Rocket.chat
	
	Mode                 LastWriteTime         Length Name
	----                 -------------         ------ ----
	-a---l        14/08/2022     17:30           1876 compose.yml
	
	
**5.** [+] Running 23/23ws\OneDrive\Documentos\Rocket.chat> `docker compose up -d`

	 - rocketchat Pulled                                                                                             298.6s
	   - b85a868b505f Pull complete                                                                                   85.6ss
	   - 4bc2eda9354f Pull complete                                                                                   85.7s
	   - 14d2b3b5c1e5 Pull complete                                                                                  124.5s
	   - a031c4b79948 Pull complete                                                                                  124.6s
	   - 508f7e9b7b17 Pull complete                                                                                  124.7s
	   - 107c9041bd9f Pull complete                                                                                  125.2s
	   - 7bbb6121e601 Pull complete                                                                                  291.9s
	   - 95785e371f2f Pull complete                                                                                  292.3s
	 - mongodb Pulled                                                                                                231.4s
	   - fb7104aeaae7 Pull complete                                                                                   46.5s
	   - e26dd7af2d9c Pull complete                                                                                   46.5s
	   - ba6183ce7f3b Pull complete                                                                                   46.8s
	   - 3a5f1a3b97b3 Pull complete                                                                                   67.0s
	   - 2090d56b0713 Pull complete                                                                                   67.2s
	   - d4f232eb3fab Pull complete                                                                                   67.3s
	   - 5e40ac1fbeb7 Pull complete                                                                                   67.4s
	   - a297f00fc847 Pull complete                                                                                  227.8s
	   - 69007df9d9b1 Pull complete                                                                                  227.9s
	   - 57fbe5f31afd Pull complete                                                                                  227.9s
	   - 5fe0ef0f6380 Pull complete                                                                                  228.0s
	   - 171c11113e79 Pull complete                                                                                  228.0s
	   - d81acf1c0f2d Pull complete                                                                                  228.1s
	[+] Running 4/4
	 - Network rocketchat_default         Created                                                                      0.0s
	 - Volume "rocketchat_mongodb_data"   Created                                                                      0.0s
	 - Container rocketchat-mongodb-1     Started                                                                      0.5s
     - Container rocketchat-rocketchat-1  Started                                                                      0.6s

**6.** Search for `http://localhost:3000` and configured Rocket.chat account

### **Deploying my own Rocket.Chat server instance with Google Compute Engine:**

Document accessed: https://docs.rocket.chat/quick-start/deploying-rocket.chat/cloud-deployments/google-compute-engine

**1.** Created a Google Cloud Platform Account

**2.** Created an instance

* Name: rocketest
* Machine type: e2-standard-2
* Operational system: ubuntu-1804-bionic-v20220810
* Allowed HTTP/S Traffic

**3.** SSH to the Instance

**4.** Ran the following to install Docker
`sudo wget -qO- https://get.docker.com/ | sh`

**5.** Created a container network
`docker network create chatNetwork`

**6.** Installed a docker image for MongoDB
`sudo docker run --name mongo --network chatNetwork -d mongo \`

> Response: bf47ec977aad7466b438239a6213b8224f7e5602281e2a28405bf54abdf70397

**7.** Configured a MongoDB Replica set

`sudo docker exec -it mongo mongo`

`rs.initiate({ _id: 'rs0', members: [ { _id: 0, host: 'localhost:27017' } ]})`

**8.** Installed a Docker Image for Rocket.Chat

`docker run --name rocketchat -d -p 80:3000 \`

`--network chatNetwork --env PORT=3000 \`

`--env ROOT_URL=http://localhost:3000 \`

`--env MONGO_URL=mongodb://mongo:27017/rocketchat \`

`--env MONGO_OPLOG_URL=mongodb://mongo:27017/local rocket.chat:latest`

> Response: d7a4b1bbcfefe04b6105ac4891543f552bee1801cf84c82d3664d3935e5e4319

URL: http://34.125.208.135:80

User: lucascampos

Password: teste@lucas 

Rocket.Chat APIs test: 
https://github.com/AugustoCougo/Rocket.Chat_Support_Augusto_Cougo