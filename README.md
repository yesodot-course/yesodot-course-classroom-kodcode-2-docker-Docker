<h1 id="docker">Docker :whale:</h1>

Now that we have completed the cycle by learning both **Backend** and **Frontend**, as well writing our own **Fullstack** application, it's time to learn some tools that will help us in deploying our application.

In this section we will learn about **Docker**. :whale: :whale: :whale:

<img src="assets/docker.svg" align="left" alt="docker logo" height="50"/>

**Docker** is a tool that allows us to deploy our applications in an efficient and isolated manner. Meaning, we can deploy our application in a way that it will run the same on any machine, regardless of the operating system, and without the need to install any dependencies.

**Docker** works by creating a **container** for our application. A **container** is a virtual environment that contains our application and all of its dependencies. This **container** can then be deployed on any machine that has **Docker** installed on it.

<h2 id="table-of-contents">:scroll: Table of Contents</h2>

- [Docker :whale:](#docker)
  - [Table of Contents](#table-of-contents)

<h2 id="resources">:books: Resources</h2>

- [Introduction to Containers](https://www.digitalocean.com/community/conceptual-articles/introduction-to-containers)
- [Why Containers over VMs?](https://www.vmware.com/il/topics/glossary/content/vms-vs-containers.html)
- [Basics of Containerization](https://medium.com/geekculture/introduction-to-containers-basics-of-containerization-bb60503df931)
- [Docker Architecture - Javatpoint](https://www.javatpoint.com/docker-architecture)
- [Docker overview](https://docs.docker.com/get-started/overview/) - Official Docker documentation
- [Full Beginner's Tutorial Video Guide](https://www.youtube.com/watch?v=gAkwW2tuIqE) - A basic docker overview
- [Dockerfile Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/) - Official Docker documentation for Dockerfile best practices
- [Multi-stage Dockerfile](https://docs.docker.com/build/building/multi-stage/) - Official Docker documentation for multi-stage builds
- [Use Docker Compose](https://docs.docker.com/get-started/08_using_compose/#:~:text=Docker%20Compose%20is%20a%20tool,or%20tear%20it%20all%20down.) - Official Docker documentation for Docker Compose
- [Introduction to Docker Compose](https://www.baeldung.com/ops/docker-compose) - Another Docker Compose tutorial
- [Docker Compose Video Tutorial](https://www.youtube.com/watch?v=MVIcrmeV_6c)

★ *Even though I highly recommend using the above resources, feel free to use any other resource you find online. Just make sure it is up to date and covers the [**topics**](#topics) listed below.*

<h2 id="topics">:clipboard: Topics</h2>

- :mortar_board: General Concepts
  - Virtual Machines
  - Virtualization
  - Containerization

- :whale: Docker
  - Docker Architecture
  - Images
  - Containers
  - Volumes
  - Networks
  - Docker Registry
  - Docker Hub
  - Dockerfile
    - `FROM`
    - `WORKDIR`
    - `COPY`
    - `RUN`
    - `CMD`
    - `ENV`
    - Multi-stage builds
  - Docker Compose

- :computer: Docker Commands
  - `docker run`
  - `docker ps`
  - `docker images`
  - `docker build`
  - `docker exec`
  - `docker commit`
  - `docker stop`
  - `docker rm`
  - `docker rmi`
  - `docker pull`
  - `docker push`
  - `docker system prune`
  - `docker-compose up`
  - `docker-compose down`

<h2 id="installation">:computer: Installation</h2>

You can follow the official [Docker installation guide](https://docs.docker.com/engine/install/ubuntu/) for Ubuntu. Or you can simply run the following commands:

```bash
# Uninstall old versions
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done

# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

# Install Latest Docker Version:
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Allow current user to run Docker commands without sudo (after restart):
sudo gpasswd -a $USER docker
```

Restart your pc and run the following command to check if Docker is installed correctly:

```bash
docker run hello-world
```
  
<h2 id="tips-and-tricks">:bulb: Tips and Tricks</h2>

<h3 id="extensions">:pushpin: Install the following VSCode extensions to make your life easier</h3>

- VS Code Extensions:
  - [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker)
  - [Docker Compose](https://marketplace.visualstudio.com/items?itemName=p1c2u.docker-compose)

<h3 id="volumes">:pushpin: Make sure you delete unused volumes</h3>

Sometimes volumes may persist even after removing the container. Make sure to remove them so they don't take up space on your machine.

You can run the following command to remove all unused volumes:

```bash
docker volume prune -af
```

<h3 id="build-in-dockerfile">:pushpin: Build your application in the Dockerfile</h3>

When creating a Dockerfile, make sure to build your application in the Dockerfile itself, then run it with `npm start` or `node index.js` instead of building the application in runtime using `tsc` or `ts-node`.

<h2 id="assignments">:dart: Assignments</h2>

<h2 id="assignment-1"> :dart: Assignment 1 - Creating a simple UI container</h2>

In this assignment we will create a simple UI container that will show an HTML page with the text "Hello World".

The container will serve simple static files, and will be accessible on port 80. The server will be running on Nginx. Read about Nginx [here](https://www.nginx.com/resources/glossary/nginx/).

1. Create a new directory called `assignment-1`.
2. Create a simple HTML file called `index.html` inside the `assignment-1` directory and Add the text "Hello World" to it (You can style it if you want).
3. Create a new file called `Dockerfile` inside the `assignment-1` directory. Write the logic, base it on the `nginx:latest` image, then copy your own `index.html` file to the `/usr/share/nginx/html` directory.
4. Build the image and run it on port 80.
5. Open your browser and go to `http://localhost` to see the result.

<h2 id="assignment-2"> :dart: Assignment 2 - Deploying the Midterm exercise</h2>

Deploy the midterm exercise using Docker.

1. Create a new directory called `assignment-2`.
2. Copy the backend and frontend exercises to the `assignment-2` directory as two separate folders.
3. In each folder, create a new file called `Dockerfile` and write the logic for each one. (Build both the backend and the frontend in the Dockerfile, Deploy the FrontEnd with `nginx:latest`, and the backend with `node:20-alpine`).
4. Create a new file called `docker-compose.yml` in the `assignment-2` directory and write the logic for it. It will include 3 services:
   - `frontend` - The frontend service, build it from the `frontend` directory.
   - `backend` - The backend service, build it from the `backend` directory.
   - `mongo` - The db service, find the image on Docker Hub.
5. Pass the correct environment variables to the backend service. And make sure to expose the correct ports.
6. Run `docker-compose up` to start the application.

:information_source: You may need to change the ports in the frontend to access the backend correctly.

*⚠️ Make sure to cleanup when you are done with the exercise.*

<h2 id="assignment-bonus">:dart: ★ Assignment 3 (Bonus) - Adding Single Entrypoint for the application</h2>

In the previous assignment we used `docker-compose` to deploy our application. We ran 3 different services, one for the frontend, one for the backend, and one for the database. While exposing each on a different port.

What if we wanted to expose our application on a single port? For example, we want to expose our application on port 80, and when we go to `http://localhost` we will see the frontend, and when we go to `http://localhost/api` we will access the backend.

In this assignment we will do just that.

1. In the `assignment-2` directory, create a new folder called `nginx`.
2. In the `nginx` folder, place a new file called `default.conf`
3. In the `default.conf` file, write the following configuration:

    ```nginx
    server {
        listen 80;

        location /api {
            proxy_pass http://<FRONTEND_SERVICE_NAME>:<FRONTEND_SERVICE_PORT>/api;
        }

        location / {
            # proxy_pass http://<BACKEND_SERVICE_NAME>:<FRONTEND_SERVICE_PORT>;
        }
    }
    ```

4. In the `docker-compose.yml` file, add a new service called `nginx`, based on the `nginx:latest` image.
5. Expose port 80 on the `nginx` service. While not exposing any ports on the `frontend` and `backend` services.
6. Mount the `nginx` folder to the `/etc/nginx/conf.d` directory in the `nginx` service.

    ```yaml
    volumes:
      - ./nginx:/etc/nginx/conf.d
    ```


7. Add appropriate `depends_on` fields to each service.
8. Run `docker-compose up` to start the application.

:information_source: You need to make sure all your backend routes start with `/api` or edit the `default.conf` file to match your routes.
