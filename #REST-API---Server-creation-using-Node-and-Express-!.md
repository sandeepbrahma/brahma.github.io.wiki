# REST API / RESTFUL API

### **R**epresentational **S**tate **T**ransfer

is server side solution . It is a stateless backend, it doesn't care about which client connected to it.
It exposes a couple of URL called paths to which you can send request to.

### **C**reating server using http core module .
create a file server.js.

`const http = require('http')`

`const server = http.createServer((req, res) => {`

    `res.end('latest server response created..')`

`});`

`server.listen(process.env.PORT || 3000);`

## Adding express to help us with server creation. 
### npm i --save express

After installation , create a file app.js (we can name it anything) . Then we import it using require finction.
`const express = require('express');`

Then we create an app through which the incoming request will go through. It will be like a funnel through which the incoming request will go through.

instantiate using express function, express() . Then use use() to create a series of middlewares through which the request will be passing through.
use() finction takes 3 arguemnts, req, res, and next function . next() will pass the request ahead.

`const app = express();`

//First middleware//

`app.use((req, res, next)=> {`

`console.log('First middleware');`

`next();`

`});`

// if we do not call next() it will not be passed to any other middleware and it will be end of the funnel we were talking about

`app.use((req, res, next) => {`

    res.send('Hello from Express');

`});`

// to be able to use it in our server.js we need to export it.

`module.exports = app;`


Now, we update the server.js to use the Express app we just created.

`const http = require('http')`

`const app = require('./backend/app');`

`const port = process.env.PORT || 3000;`

//Set the port of the express app and use app as an arguement in createServer() instead of req, res

`app.set('port', port);`

`const server = http.createServer((app) => {`

    `res.end('latest server response created..')`

`});`

`server.listen(port);`



