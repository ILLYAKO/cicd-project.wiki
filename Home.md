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

## Create Nodejs "backend"
`cd backend`<br/>
`npm init -y`<br/>
`npm install express`<br/>
create file backend/server.js
```js
const express = require('express')
const server = express()
const port = 3000

server.get('/', (req, res) => {
  res.send('Hello World!')
})

appserver.listen(port, () => {
  console.log(`Server is listening on port ${port}`)
})
```
Run Node Express server
`node server.js`



