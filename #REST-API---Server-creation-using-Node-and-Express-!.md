# REST API / RESTFUL API

### **R**epresentational **S**tate **T**ransfer

is server side solution . It is a stateless backend, it doesn't care about which client connected to it.
It exposes a couple of URL called paths to which you can send request to.

### **C**reating server using http core module
`const http = require('http')`

`const server = http.createServer((req, res) => {`

    `res.end('latest server response created..')`

`});`

`server.listen(process.env.PORT || 3000);`

### Adding express to help us with server creation

