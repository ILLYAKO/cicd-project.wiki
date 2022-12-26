Welcome to the cicd-project wiki!

## Create a structure
 - frontend - reactjs
 - backend - nodejs
 - nginx - nginx web server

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

### Create frontend/Dockerfile
```dockerfile

FROM node:alpine

WORKDIR: /app

COPY package.json package-lock.json ./

RUN npm install

COPY . ./

EXPOSE 3000

CMD ["npm", "start"]

```

### Create backend/Dockerfile
```dockerfile
FROM node:alpine

WORKDIR: /app

COPY package.json package-lock.json ./

RUN npm install

COPY . ./

EXPOSE 5000

CMD ["npm", "start"]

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

  nginx:
    image: nginx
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
`docker-conpose ps`

#### Check in the browser
http://localhost/       // nginx web server
http://localhost:3000/  // frontend
http://localhost:5000/  // backend

### Down Docker-compose
`docker-compose down`



const connectionString = 'mongodb://mongo:27017/mydbname




