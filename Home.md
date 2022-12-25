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




