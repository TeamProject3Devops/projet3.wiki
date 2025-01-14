When using Docker to manage containers, it is important to be able to keep the Docker engine up-to-date.< br / >

Relevant Documentation
https://docs.docker.com/install/linux/docker-ce/ubuntu/#upgrade-docker-ce

Downgrade to a previous version:
sudo systemctl stop docker< br / >
sudo apt-get remove -y docker-ce docker-ce-cli< br / >
sudo apt-get update < br / >
sudo apt-get install -y docker-ce=5:18.09.4~3-0~ubuntu-bionic docker-ce-cli=5:18.09.4~3-0~ubuntu-bionic< br / >
docker version< br / >
Upgrade to a new version:< br / >
sudo apt-get install -y docker-ce=5:18.09.5~3-0~ubuntu-bionic docker-ce-cli=5:18.09.5~3-0~ubuntu-bionic< br / >
docker version< br / >