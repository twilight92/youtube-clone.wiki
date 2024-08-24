# express-flash란?
[공식 문서](https://www.npmjs.com/package/express-flash)<br>
사용자에게 flash 메세지를 남길 수 있게 해준다.

# 사용법
## set up
```js
// server.js
import express from "express";
import flash from "express-flash";

const app = express();
app.use(flash());
```

## use in middleware or controller(메세지 생성)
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