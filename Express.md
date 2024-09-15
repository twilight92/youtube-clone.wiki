# Express
[공식 문서](https://expressjs.com/ko/4x/api.html)
<br><br>
## Server
서버는 인터넷에 연결되어 있으며 24시간 꺼지지 않는 컴퓨터이다.<br>
서버는 클라이언트(여기서는 브라우저)에서 보낸 request 를 받고 response 보낸다.<br><br>

## Request/Response
클라이언트와 서버는 개방된 포트를 통해 request 와 response 를 주고받는다.<br>
서버는 request 를 받으면 반드시 response(html 또는 텍스트 또는 종료 또는 status code)를 해주어야 한다.<br>(그렇지 않으면 브라우저 무한 로딩)<br>

```js
const handleHome = (req, res, next) => res.end();
// const handleHome = (req, res) => res.send("I love you");

app.get("/", handleHome);
```
HTTP request 는 어떤 route(url) 에 대한 HTTP Method 요청이고 서버는 그 요청에 대한 response 를 해주어야한다.<br>여기서 중요한 것이 controller 이다.
<br><br>

## Controller
컨트롤러는 전달받은 request를 처리하고 response를 전달하기 위한 콜백함수이다.<br>
컨트롤러는 request 와 response 오브젝트를 전달받는다.
<br><br>

## Middlewares
Middle software<br>
middleware는 request와 response 사이에 있다.<br><br>
미들웨어는 컨트롤러가 request 처리 작업을 완료하고 response를 전달하기 전에 request 처리를 도와주는 콜백함수이다.<br>
미들웨어는 request 오브젝트와, response 오브젝트 말고도 next 파라미터를 갖는다.<br>
next 파라미터는 다음으로 request 를 처리할 콜백함수를 담고있다.

※ 실질적으로 controller가 middleware 그 자체이다.(모든 것이 middleware)<br>
※ request에 관련된 모든 controller가 middleware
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
