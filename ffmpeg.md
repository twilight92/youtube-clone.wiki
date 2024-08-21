# ffmpeg란?
영상을 변환해서 오디오파일을 만들거나, 포맷을 변환해주는 도구<br>
무겁고 보통은 백엔드에서도 사용하지만, webassembly 덕분에 프론트엔드에서도 사용할 수 있게 됨<br>
유저의 컴퓨터를 통해 영상을 변환하고 변환된 영상과 썸네일을 업로드 할 수 있다.<br>
[공식 문서](https://github.com/ffmpegwasm/ffmpeg.wasm#usage)
<br><br>

# why?
Transcode Video(webm → mp4)<br><br>
webm은 대부분의 최신 웹 브라우저에서 네이티브로 지원하며, HTML5와의 호환성이 뛰어나지만<br>
재생 시간을 조절할 수 없는 등의 문제가 있어 mp4로의 변환이 필요함
<br><br>

# install
```js
npm install @ffmpeg/ffmpeg @ffmpeg/core
```
<br>

# What to do?
1. ffmpeg를 생성하고 불러온다.<br>
2. 프로그램을 사용하는 거라 load시 시간이 걸리기 때문에 await를 사용해준다.<br>
3. 상상의 파일 시스템(FS)에 파일을 작성하는데 videoFile로 부터 파일 정보를 가져온다.<br>(videoFile변수는 영상이 녹화 됐을 때 만들어진 objectUrl로 우리가 파일에 접근할 수 있도록 브라우저가 제공한 마법의 url)<br>`ffmpeg.FS("writeFile", "파일명.확장자", awaitFile(videoFile));`
4. mp4 파일 생성을 위해 ffmpeg의 명령어를 실행시킨다.<br>`파일명.확장자`파일을 input으로 영상의 초당 프레임은 60으로 아웃풋은 mp4<br>`await ffmpeg.run("-i", "파일명.확장자", "-r", "60", "output.mp4");`<br>mp4 파일은 생성하였으나 아직 사용하진 않는 상태
5. recording.webm을 인풋으로 받고 영상의 1초로 가서, 1장의 스크린샷을 찍는다.<br>그 스크린샷은 thumbnail.jpg에 저장한다.<br>`await ffmpeg.run( "-i", "recording.webm", "-ss", "00:00:01", "-frames:v", "1", "thumbnail.jpg" );`
6. 위에서 만든 파일을 읽어들인다(uint8Arry).<br>`const testFile = ffmpeg.FS("readFile", "파일명.확장자");`
7. 진짜 필요한 것은 0과 1로 이루어진 binary 파일이다. 이는 uint8Arry.buffer를 통해서 얻을 수 있다.<br>new Blob은 자바스크립트의 파일과 같은(file-like) 객체를 만들어 준다.<br>이를 위해서 blob에 binary data를 줘야한다.<br>`const testBlob = newBlob(testFile.buffer, {type: "video/mp4"});`
8. blob 파일을 가지고 objectURL(링크)을 만든다.<br>`const testUrl = URL.createObjectURL(testBlob);`
9. a 태그 href 속성에 위 URL을 넣어준다.<br>`a.href = testUrl;`
<br>

## 속도 개선을 위한 추가 작업
- 파일 링크 해제(파일을 계속 들고 있으면 브라우저가 느려짐)<br>`ffmpeg.FS("unlink", "파일명.확장자");`
- URL 객체에서 제거<br>`ffmpeg.FS("unlink", "URL.revokeObjectURL(testFile);");`
<br>
콘솔로 unlink 확인<br>

![image](https://github.com/user-attachments/assets/15666c7e-fe5f-4393-b8de-69254415a939)


<br>

# 발생했던 오류와 해결
```js
Uncaught (in promise) TypeError: (0 , _ffmpeg_ffmpeg__WEBPACK_IMPORTED_MODULE_0__.createFFmpeg) is not a function 
```
해결 방법:  기존 ffmpeg를 삭제하고 다운그레이드 된 버전으로 설치<br>
`npm i @ffmpeg/ffmpeg@0.9.7 @ffmpeg/core@0.8.5`
<br><br>

```js
Uncaught (in promise) ReferenceError: SharedArrayBuffer is not defined
```
오류 원인:  SharedArrayBuffer는 cross-origin isolated된 페이지에서만 사용할 수 있습니다.<br>따라서 ffmpeg.wasm을 사용하려면 Cross-Origin-Embedder-Policy: require-corp 및 Cross-Origin-Opener-Policy: same-origin를 header에 설정해<br>자체 서버를 호스팅해야 합니다.<br>

해결 방법:  server.js에 app.set()아래에 다음 함수 작성
```js
// server.js
app.use((req, res, next) => {
  res.header("Cross-Origin-Embedder-Policy", "require-corp");
  res.header("Cross-Origin-Opener-Policy", "same-origin");
  next();
});
```