To run the eip-docker-compose.yml setup, use the command 
docker compose -p eip_project -f eip-docker-compose.yml up -d. 
This will start the three images defined in the Compose file and create several volumes prefixed with eip_project_. 
You can check all volumes using docker volume ls, and it is important to ensure that there are no dangling or anonymous volumes remaining. 
Before running the Compose file, make sure the required network exists; the network used in this setup is kafka-net, which can be created beforehand using docker network create kafka-net. 
All containers in the Compose setup should be connected to this network to enable proper communication.