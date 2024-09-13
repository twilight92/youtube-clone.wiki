# Express
[공식 문서](https://expressjs.com/ko/4x/api.html)

## Request/Response
Request를 받으면 Response해야한다.<br>
html 또는 텍스트 또는 종료 또는 status code
```js
const handleHome = (req, res, next) => res.end();
// const handleHome = (req, res) => res.send("I love you");

app.get("/", handleHome);
```
<br>



# Middlewares
Middle software<br>
middleware는 request와 response 사이에 있다.
```js
const logger = (req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();
};

const privateMiddleware = (req, res, next) => {
  const url = req.url;
  if (url === "/protected") {
    return res.send("<h1>Not Allowed</h1>");
  }
  console.log("Allowed, you may continue.");
  next();
};

const handleHome = (req, res) => {
  return res.send("I love middlewares");
};

const handleProtected = (req, res) => {
  return res.send("welcome to the private lounge");
};

app.use(logger);
app.use(privateMiddleware);
app.get("/", testMiddleware, handleHome);
app.get("/protected", handleProtected);
```
<br>
