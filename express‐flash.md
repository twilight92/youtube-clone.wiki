# express-flash란?
[공식 문서](https://www.npmjs.com/package/express-flash)<br>
사용자에게 flash 메세지를 남길 수 있게 해주는 미들웨어
<br><br>

# install
Works with Express 3.x.x
```js
npm install git://github.com/RGBboy/express-flash.git
```
<br>

# Usage
## set up
```js
// server.js
import express from "express";
import flash from "express-flash";

const app = express();
app.use(flash());
```
<br>

## use in middleware or controller
`req.flash()` 함수를 호출한 메세지 생성<br>
메세지 타입과 내용을 인자로 받는다.

```js
// middlewares.js
export const protectorMiddleware = (req, res, next) => {
  if (req.session.loggedIn) {
    next();
  } else {
    // flash message 생성(메세지 타입, 내용)
    req.flash("error", "Not authorized");

    return res.redirect("/login");
  }
};
```