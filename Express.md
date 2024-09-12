# Express
[공식 문서](https://expressjs.com/ko/4x/api.html)

## Request
request를 받으면 응답해야한다.<br>
html 또는 텍스트 또는 종료 또는 status code
```js
const handleHome = (req, res) = > res.end();
// const handleHome = (req, res) = > res.send("I love you");

app.get("/", handleHome);
```
<br>

## Response
<br><br>


# Middlewares