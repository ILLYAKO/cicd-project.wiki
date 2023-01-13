Welcome to the cicd-project wiki!

## Create a structure
 - frontend - reactjs
 - backend - nodejs
 - nginx - nginx web server

## Init git repository

## Create react-app "frontend"
```
npm uninstall -g create-react-app
npx clear-npx-cache
npx create-react-app@latest frontend
cd frontend
npm start
```
OR
```
npx create-react-app frontend
cd frontend
npm start
```
### Delete frontend/node-modules

## Create Nodejs "backend"
`cd backend`<br/>
`npm init -y`<br/>
`npm install express`<br/>

### Delete backend/node-modules

### create file backend/server.js
```js
const express = require('express')
const server = express()
const port = 5000

server.get('/', (req, res) => {
  res.send('Hello World!')
})

appserver.listen(port, () => {
  console.log(`Server is listening on port ${port}`)
})
```
### Add start script in package.json
```js
...
  "scripts": {
    "start": "node server.js"
  },
...
```

### Run Node Express server
`node server.js` OR `npm start`

## Create Dockerfile 

### Create .dockerignore
The .dockerignore should be created in the directories **backend** **frontend** 

.dockerignore<br/>
```
/node_modules
```

### Create frontend/Dockerfile
```dockerfile

FROM node:alpine

WORKDIR /app

COPY package.json ./

RUN npm install

COPY . ./

EXPOSE 3000

CMD ["npm", "start"]

```

### Create backend/Dockerfile
```dockerfile
FROM node:alpine

WORKDIR /app

COPY package.json ./

RUN npm install

COPY . ./

EXPOSE 5000

CMD ["npm", "start"]

```

### Create nginx-web-server/Dockerfile
with multi-stage Docker builds
```dockerfile
# build environment
FROM node AS build
WORKDIR /app
COPY package.json ./
RUN npm install
COPY . ./
# RUN npm test - if you want to test before to build
RUN npm run build

# production environment
FROM nginx:alpine AS prod
WORKDIR /usr/share/nginx/html
COPY --from=build /app/build .
EXPOSE 80
# run nginx with global directives and daemon off
# ENTRYPOINT ["nginx", "-g", "daemon off;"]
CMD ["nginx", "-g", "daemon off;"]

```

#### Check the image and container
`docker build --tag frontend ./frontend`<br/>
`docker run -d --rm --name frondend-container --publish 3000:3000 frontend`<br/>
http://localhost:3000/<br/>
`docker stop frondend-container`<br/>
`docker rmi frontend`<br/>

`docker build --tag backend ./backend`<br/>
`docker run -d --rm --name backend-container --publish 5000:5000 backend`<br/>
http://localhost:5000/<br/>
`docker stop backend-container`<br/>
`docker rmi backend`<br/>

~~docker build --tag nginx-web-server ./nginx-web-server~~<br/>
`docker build --tag nginx-web-server -f nginx-web-server/Dockerfile .`<br/>
`docker run -d --rm --name nginx-container --publish 80:80 nginx-web-server`<br/>
http://localhost:80/<br/>
`docker stop nginx-container`<br/>
`docker rmi nginx-web-server`<br/>

## Create Docker-compose
```yaml
version: "3"
services:
  frontend:
    # image: frontend
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    networks:
      - mern-app

  backend:
    # image: backend
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "5000:5000"
    networks:
      - mern-app
    depends_on:
      - mongo

  nginx-web-server:
    # image: nginx
    build:
      context: ./
      dockerfile: ./nginx-web-server/Dockerfile
    ports:
      - "80:80"
    networks:
      - mern-app
    depends_on:
      - frontend

  mongo:
    image: mongo
    ports:
      - "27017:27017"
    networks:
      - mern-app
    volumes:
      - mongo-data:/data/db

networks:
  mern-app:
    driver: bridge

volumes:
  mongo-data:
    driver: local

```

### Run Docker-compose
`docker-compose up`

### Check running containers
`docker-compose ps`

#### Check in the browser
http://localhost/       // nginx web server <br/>
http://localhost:3000/  // frontend <br/>
http://localhost:5000/  // backend <br/>

### Down Docker-compose
`docker-compose down`

~~const connectionString = 'mongodb://mongo:27017/mydbname~~


***

## Run Jenkins in the docker container with CLI 
> Docker is required

### First Time run
~~docker run --rm --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts~~<br/>
```
docker run --name my-jenkins --rm \
-u 0 --privileged -p 8080:8080 -p 50000:50000 \
-v /var/run/docker.sock:/var/run/docker.sock \
-v $(which docker):/usr/bin/docker \
-v jenkins_home:/var/jenkins_home \
jenkins/jenkins:lts
```
#### Copy and use the password from the log to proceed to the installation.<br/>
#### Install suggested plugins
#### Create First Admin User - _admin_ & _admin_
#### Jenkins URL: ~~http://localhost:8080/~~ http://Jenkins_Controler_container_IP_in_docker_network:8080/
##### List of docker network
`docker network ls`  Our docker container is in "jenkins" network.
##### Search for the container IP of the Jenkins controller in the "jenkins" network`
`docker network inspect jenkins`
```
...
"Containers: {
          ...
         "Name": "jenkins-blueocean",
          ...
         "IPv4Address": "172.18.0.2/16" <------
...
```
#### Add Docker Pipeline plugin<br/>
Dashboard->Manage Jenkins->Manage Plugins->Anailabe plugins<br/>
Search for Docker Pipeline, pin the check box, and click Install without restart and Restart.

### Add node<br/>
Dashboard->Mange Jenkins->Manage Nodes and Clouds-> + New Node-> Add Node name(agent1) and chose Permanent Agent-> Create<br/>
Name: agent1<br/>
Description: the dockerized agent<br/>
Number of executions: 1(or more)<br/>
Remote root directory: /var/jenkins<br/>
Labels: Linux agent1<br/>
Usage: Use this node as much as possible<br/>
Launch method: Launch agent by connecting it to the controller<br/>
...<br/>
Save<br/>
### Built-in Node. Reduce Number of executors to 0
### Next Time run
~~docker run --rm --name jenkins -p 8080:8080 -p 50000:50000 -d -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts~~
```
docker run -d --name my-jenkins --rm \
-u 0 --privileged -p 8080:8080 -p 50000:50000 \
-v /var/run/docker.sock:/var/run/docker.sock \
-v $(which docker):/usr/bin/docker \
-v jenkins_home:/var/jenkins_home \
jenkins/jenkins:lts
```
### Jenkinsfile
#### Create Jenkinsfile in the project root directory
```jenkinsfile
pipeline {
    agent any
    stages {
        stage("build") {
            steps {
                echo 'building the application...'
            }
        }
        stage("test") {
            steps {
                echo 'testing the application...'
            }
        }
        stage("deploy") {
            steps {
                echo 'deploying the application...'
            }
        }
    }
}

```
#### Go to Jenkins Dashboard (http://localhost:8080/) and Add New Item
##### Enter an item name is should be equal to the project name ("cicd-project") or other.
##### Choose Multibranch Pipeline
##### Click OK
##### Pipeline configuration
Display name: ci-cd project<br/>
Description: The CI/CD project<br/>
Branch Sources: Add source -> Git -> Project Repository: https://github.com/ILLYAKO/cicd-project.git<br/>
               Behaviors: Discover branches<br/>
Click Apply and Save<br/>
Wait for the process to finish and reload the web page
***





***


-----<br/>
----<br/>
How to Run Jenkins on Docker<br/>
https://youtu.be/QNZNfvrFBMo<br/>
docker run --rm --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts<br/>
---<br/>
How to Setup Docker Containers As Build Agents for Jenkins<br/>
https://youtu.be/ymI02j-hqpU<br/>
1. Add plugins<br/>
Manage Jenkins->Manage Plugins->Available->Search:"Docker Pipeline"->Download now and install after restart->Restart Jenkins<br/>

Jenkinsfile-1<br/>
```
pipeline {
  agent {
    docker { image 'node:16-alpine' }
  }
  stages {
    stage('Test') {
      steps {
        sh 'node --version'
      }
    }
  }
}
```

Jenkinsfile-2
```
pipeline {
  agent none
  stages {
    stage('Back-end') {
      agent {
        docker { image 'maven:3.8.1-adoptopenjdk-11' }
      }
      steps {
        sh 'mvn --version'
      }
    }
    stage('Front-end') {
      agent {
        docker { image 'node:16-alpine' }
      }
      steps {
        sh 'node --version'
      }
    }
  }
}
```

Jenkinsfile-3
```
pipeline {
  agent { dockerfile true }
  stages {
    stage('Test') {
      steps {
        sh '''
          node --version
          git --version
          curl --version
        '''
      }
    }
  }
}
```

Dockerfile
```
FROM node:16-alpine

RUN apk add -U git curl
```

