### Build Documentation

Elasticsearch is an open-source search and analytics engine. It is a popular SIEM used by many companies. Elasticsearch is basically the brain and organizer of the popular ELK stack build. In this project, we simply setup Elasticsearch by itself, but it is commonly paired with Kibana and Logstash for best utilization and completion of a full security stack that can ingest logs, organize those logs and execute rules, and then display on a web interface. 


### Installation Guide

sudo docker pull docker.elastic.co/elasticsearch/elasticsearch 8.12.2

Explanation: This command simply installs Elasticsearch modified for docker and specifies the version being installed. It is important to install a stable version, as the recent release for Elasticsearch installs without a configuration file.

<img width="837" height="288" alt="Screenshot 2026-02-08 135331" src="https://github.com/user-attachments/assets/47601e35-9a0b-476e-956f-b6b9a8f20e4d" />



docker network create elastic || true

Explanation: This creates a new docker network called “elastic”.

<img width="598" height="34" alt="Screenshot 2026-02-08 135342" src="https://github.com/user-attachments/assets/505b3482-b713-442b-b107-442a705c126a" />



docker run -d --name elasticsearch \
  --network elastic \
  -p 9200:9200 -p 9300:9300 \
  -e "discovery.type=single-node" \
  -e "ELASTIC_PASSWORD=ChangeMe123!" \
  -e "xpack.security.enabled=true" \
  -e "xpack.security.http.ssl.enabled=false" \
  -e "ES_JAVA_OPTS=-Xms1g -Xmx1g" \
  -v esdata:/usr/share/elasticsearch/data \
  docker.elastic.co/elasticsearch/elasticsearch:8.12.2

Explanation: This command runs an Elasticsearch 8.12.2 Docker container with security enabled and configured as a single node. It also sets the RAM usage to 1GB, and enables persistent storage and open ports.

<img width="608" height="210" alt="Screenshot 2026-02-08 135402" src="https://github.com/user-attachments/assets/3848ad62-de9f-433d-814a-1c572ef80889" />


docker ps -a –filter “name=elasticsearch”

Explanation: This command verifies that elasticsearch is installed and running.

<img width="1248" height="97" alt="Screenshot 2026-02-08 135422" src="https://github.com/user-attachments/assets/697546fd-c54f-4447-84e6-a7b1705f7201" />



curl -u elastic:ChangeMe123! http://127.0.0.1:9200/

Explanation: This command utilizes the username and password for the default elastic user that was set up in the configuration file crafted above. This returns the web results to the command line, so we now know we can access Elasticsearch from a web browser.

<img width="593" height="341" alt="Screenshot 2026-02-08 135442" src="https://github.com/user-attachments/assets/1a787e8c-7ba1-40a0-b08d-e87f8fdeb573" />




Elasticsearch operates on port 9200, so to access elasticsearch and verify connectivity and installation, go to http://IP_ADDRESS:9200 on another workstation within your LAN. This shows a successful installation by displaying the version and other essential information.


<img width="476" height="337" alt="Screenshot 2026-02-08 135512" src="https://github.com/user-attachments/assets/46fb595f-0210-49aa-8261-00b7c788746f" />



