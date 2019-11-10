1. Clone the repository: `git clone https://github.com/Keeran10/CMS.git`

2. Open in IDE and execute `mvn clean install` in the IDE terminal. Make sure you have a `target/cms-api.jar` in `root`.

3. Download Docker for your respective OS (if you don't have Windows 10 pro, download **Docker-Toolbox**).

4. Open **Docker Terminal** inside our project root.

5. Run the following commands:
- `docker-compose build`: runs the docker-compose.yml in root to create docker images <br>
![compose-build](https://user-images.githubusercontent.com/19395031/63628454-98496500-c5da-11e9-8ea8-742fc7e7c073.png)
- `docker-compose up`: creates the containers from the docker images <br>
![compose-up](https://user-images.githubusercontent.com/19395031/63628404-515b6f80-c5da-11e9-8cbd-5d108f184bae.png)

- `docker-compose down` or `Ctrl + C`: closes down the containers. <br>
![compose-down](https://user-images.githubusercontent.com/19395031/63628422-6df7a780-c5da-11e9-833c-8ada9bdc9102.png)

6. When docker is running, you can access the ports here (use `192.168.99.100:` instead of `localhost:` for Docker-Toolbox):
- `localhost:8080`: access to Spring back-end.<br>
![8080](https://user-images.githubusercontent.com/19395031/63628247-6edc0980-c5d9-11e9-8881-3b9deee0164c.png)
- `localhost:4200`: access to Angular front-end.<br>
![angular](https://user-images.githubusercontent.com/19395031/65375345-61f71800-dc62-11e9-8ffb-356d322afa76.png)
- `hostname:port=localhost:3306; username=soen490; pw=soen490`: access to MySQL in Workbench<br>
![workbench_connection](https://user-images.githubusercontent.com/19395031/63640692-51f31500-c671-11e9-93e5-caab86782452.png)<br>
![workbench_connected](https://user-images.githubusercontent.com/19395031/65375365-9a96f180-dc62-11e9-9f23-ead0877e7069.png)

7. Other useful Docker commands:
- `docker images`: displays all your images.
- `docker ps -a`: displays all your containers.
- `docker rm container_id`: removes container with given id.
- `docker rmi image_id`: removes image with given id.
- `docker rm -vf $(docker ps -a -q)`: remove all containers & its volumes.    
- `docker rmi -f $(docker images -a -q)`: remove all images.