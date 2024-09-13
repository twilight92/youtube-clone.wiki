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
const testMiddleware = (req, res, next) => {
  console.log(`Someone is going to: ${req.url}`);
  next();
};

const handleHome = (req, res) => {
  return res.send("I love middlewares");
};

app.get("/", testMiddleware, handleHome);
```
<br>
