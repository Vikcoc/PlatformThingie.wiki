## Command to build image
sudo docker build . -f Dockerfile.Dockerfile -t container_name

## Commands to reload container from tarball

sudo docker stop container_name\
sudo docker container remove container_name\
sudo docker save --output container_name.tar container_name\
sudo docker load -i container_name.tar\
sudo docker create --name container_name -p 5432:5432 --restart unless-stopped container_name\
sudo docker start container_name\
sudo docker exec -it container_name sh
