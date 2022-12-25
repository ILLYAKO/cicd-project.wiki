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
`cd backend`
`npm init -y`
`npm install express`
create file backend/app.js
```js
const express = require('express')
const app = express()
const port = 3000

app.get('/', (req, res) => {
  res.send('Hello World!')
})

app.listen(port, () => {
  console.log(`Example app listening on port ${port}`)
})
```



