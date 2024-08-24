# multer란?
[공식 문서](https://www.npmjs.com/package/multer)<br>
파일 업로드 처리를 위한 node.js 미들웨어

# 사용법
중요한 것은 form에 `enctype ="multipart/form-data"`을 잊지 않는 것
```html
<form action="/profile" method="post" enctype ="multipart/form-data">
  <input type="file" name="avatar">
</form>
```

# API
## `.single(fieldname)`
단일 파일을 수락<br>
단일 파일은 `req.file`에 저장된다.

## `.array(fieldname[, maxCount])`
파일 배열을 수락(다수의 영상이나 사진)<br>
선택적으로 파일이 업로드 된 경우 오류 발생

## `.fields(fields)`
지정된 파일의 혼합을 허용<br>
이 배열에는 우리가 업로드 하고 싶은 것들의 이름을 특정할 수 있다.<br><br>

`req.file`이 아닌 `req.files`을 사용해야한다.<br>
파일 배열이 있는 객체는 `req.files`에 저장된다.

```js
[
  { name: 'avatar', maxCount: 1 },
  { name: 'gallery', maxCount: 8 }
]
```

`req.files`를 콘솔로 찍었을 때 예시<br>
![image](https://github.com/user-attachments/assets/9be2a96c-436a-49e5-bf4d-6765d613163f)

