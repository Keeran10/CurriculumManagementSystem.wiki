1. Clone the repository: `git clone https://github.com/Keeran10/CMS.git`

2. Download Docker for your respective OS (if you don't have Windows 10 pro, download **Docker-Toolbox**).

3. Open **Docker Terminal** inside our project root.

4. Run the following commands:

* 4.1 `docker pull mysql:5.7`: adds a MySQL 5.7 image to your docker.

* 4.2 `docker images`: verify that MySQL 5.7 has been installed.

* 4.3 `docker run -p 3306:3306 --name database -e MYSQL_ROOT_PASSWORD=soen490 -d mysql:5.7`: Runs a MySQL container named "database". 

* 4.4 `docker ps -a`: Verify that you have a running "database" container. If this step doesn't work, try stopping your local MySQL as it might hijack port 3306. Since most of us are using docker-toolbox, this shouldn't be an issue as the port is on 192.168.99.100:3306 instead of localhost:3306. 

* 4.5 toggle your backend `application.properties` to the docker settings:
 ![image](https://user-images.githubusercontent.com/19395031/71220125-7d8bb200-2295-11ea-8934-22d0f2506e90.png)

* 4.6 toggle these lines in `controllers` package to use Docker endpoint:
![image](https://user-images.githubusercontent.com/19395031/71264091-52df3f00-2311-11ea-8d72-274d6a0c3a1a.png)

* 4.7 Run your IntelliJ app and verify that the startup is successful.

5. Execute `mvn clean install` in the IDE terminal. Make sure you have a `target/cms-api.jar` in `root` afterwards.

6. Flip the following into the docker variables for the Angular client in VS Code:

* 6.1 inside `backend-api.service.ts`: switch localhost to 192.168.99.100 by commenting them out.
![image](https://user-images.githubusercontent.com/19395031/71220478-9b0d4b80-2296-11ea-8199-4ad530842ed3.png)

* 6.2 inside `search-page.component.html`: comment out the following lines to use 192.168.99.100 instead (right below).
![image](https://user-images.githubusercontent.com/19395031/71220450-7dd87d00-2296-11ea-9a6f-485d8a55b124.png) 

7. Remove the "database" container as it will intefere with your docker-compose file. Note that step 4 served its purpose when step 5 was successful. Therefore, remove that container by doing the following:

* 7.1 `docker ps -a`: copy the container_id presented for "database"

* 7.2 `docker container stop container_id`: paste the container_id from above to stop the working "database" container.

* 7.3 `docker rm container_id`: paste the container_id from above to remove the container.

8. Run the following commands:

* 8.1 `docker-compose build`: runs the docker-compose.yml in root to create docker images <br>
![compose-build](https://user-images.githubusercontent.com/19395031/63628454-98496500-c5da-11e9-8ea8-742fc7e7c073.png)

* 8.2 `docker-compose up`: creates the containers from the docker images <br>
![compose-up](https://user-images.githubusercontent.com/19395031/63628404-515b6f80-c5da-11e9-8cbd-5d108f184bae.png)

* 8.3 `Ctrl + C` followed by `docker-compose down`: closes down the containers. <br>
![compose-down](https://user-images.githubusercontent.com/19395031/63628422-6df7a780-c5da-11e9-833c-8ada9bdc9102.png)

9. When docker is running, you can access the ports here (use `192.168.99.100:` instead of `localhost:` for Docker-Toolbox):
* 9.1 `localhost:8080`: access to Spring back-end.<br>
![8080](https://user-images.githubusercontent.com/19395031/63628247-6edc0980-c5d9-11e9-8881-3b9deee0164c.png)
* 9.2 `localhost:4200`: access to Angular front-end.<br>
![angular](https://user-images.githubusercontent.com/19395031/65375345-61f71800-dc62-11e9-8ffb-356d322afa76.png)
* 9.3 `hostname:port=localhost:3306; username=soen490; pw=soen490`: access to MySQL in Workbench<br>
![workbench_connection](https://user-images.githubusercontent.com/19395031/63640692-51f31500-c671-11e9-93e5-caab86782452.png)<br>
![workbench_connected](https://user-images.githubusercontent.com/19395031/65375365-9a96f180-dc62-11e9-9f23-ead0877e7069.png)

10. Other useful Docker commands:
- `docker images`: displays all your images.
- `docker ps -a`: displays all your containers.
- `docker rm container_id`: removes container with given id.
- `docker rmi image_id`: removes image with given id.
- `docker rm -vf $(docker ps -a -q)`: remove all containers & its volumes.    
- `docker rmi -f $(docker images -a -q)`: remove all images.