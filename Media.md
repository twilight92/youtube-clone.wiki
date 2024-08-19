# mediaDevices: getUserMedia() 메서드
[공식 문서](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)<br>
mediaDevices는 카메라, 마이크와 같은 미디어 장치에 접근하게 한다.<br>
getUserMedia() 메서드는 미디어 입력을 사용할 수 있는 권한을 요청하며,<br>
이를 통해 [MediaStream](https://developer.mozilla.org/en-US/docs/Web/API/MediaStream)요청된 유형의 미디어가 포함된 트랙이 생성

## Syntax
```javascript
getUserMedia(constraints)
```
<br>

## Parameters
매개변수 [constraints](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia#constraints)는 `video`및 `audio`로 이루어진 객체<br>
`video`및 `audio`의 값은 `boolean` 또는 `object`
```javascript
const stream = await navigator.mediaDevices.getUserMedia({
  audio: true,
  video: true,
  // video: { width: 300, height: 100},
});
```
<br><br>
# MediaRecorder
[공식 문서](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder)<br>
비디오/오디오의 녹화 기능 제공
<br>
## Constructor
```javascript
MediaRecorder()
```
<br>

## 유용한 이벤트
- `dataavailable` `MediaRecorder.stop()`시 발생되는 이벤트<br>
event로 data property를 가진 BlobEvent를 받게 된다.<br>
(data를 받으면 사용자가 다운로드 받게 만들 수 있다.)
```javascript
// addEventListener() 하거나
addEventListener("dataavailable", (event) => {});

// 이벤트 핸들러 속성을 설정
ondataavailable = (event) => {};
```
<br>

## 유용한 메서드
- `MediaRecorder.start()` 녹화 시작
- `MediaRecorder.stop()` 녹화 종료/종료시 최종 video를 담은 dataavailable event가 발생된다.
<br>

## 참고
![image](https://github.com/user-attachments/assets/adf25f20-6724-40a8-9dbf-a0928e35782c)<br>
<br>

## 같이 살펴보면 좋은 내용
### createObjectURL
브라우저 메모리에서만 가능한 URL을 만들어준다.
```javascript
recorder.ondataavailable = (event) => {
  const videoFile = URL.createObjectURL(event.data);
  video.src = videoFile;
};
```

이 URL은 파일을 가리킨다.<br>
이 URL은 웹사이트 상에 존재하는 URL처럼 보이지만 실제로는 없다.<br>
단지 브라우저의 메모리를 가리키기만 하는 URL일 뿐이다.<br>
![image](https://github.com/user-attachments/assets/6fdb5cd7-a26e-446f-895f-a9dcc5dedea8)<br>
<br>
이 URL은 브라우저에 의해 만들어졌고 브라우저에서만 존재한다.<br><br>

### a 태그의 download 속성
[공식 문서](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a#download)<br>
URL을 다운로드 해준다.<br>
값은 `filename`값과 함께 또는 값 없이 사용할 수 있다.<br>
`a.download = "MyRecoding.webm";` (.webm은 모든 컴퓨터에서 동작함)<br><br>
몇몇 컴퓨터에서는 mp4를 사용할 수 있는데 이 경우
```javascript
// webm
recorder = new MediaRecorder(stream);

// mp4도 지원하려면(지정하더라도 지원하지 않는 컴퓨터에서는 콘솔에서 mp4 비디오는 지원하지 않는다는 에러가 뜰 것)
recorder = new MediaRecorder(stream, { mimeType: "video/webm" });
```
<br>

### FFmpeg
[공식 문서](https://www.ffmpeg.org/)<br>
그러나 .webm은 영상길이가 없고 움직임도 없는 등의 문제가 있어 mp4로 변환이 필요함<br>
(iOS에서는 webm 비디오를 볼 수 없을 수도 있다.)<br>
비디오와 관련된 모든 것을 할 수 있는 FFmpeg 프레임워크 사용<br>
- 비디오의 스크린샷
- 비디오를 통한 gif 생성
- 오디오 추출
- 오디오 형식 변경
- 오디오 제거
- 자막 추가 등

문제는 백엔드에서 실행해야 하는데 이것은 서버를 이용한만큼 비용이 든다.(메모리, 그래픽 장치 등)<br>
FFmpeg는 C프로그램이다.<br>
그러나 웹어셈블리를 이용하면 브라우저에서 FFmpeg를 실행시킬 수 있다.
```js
npm install @ffmpeg/ffmpeg @ffmpeg/core
```
<br>

[ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm)는 비디오를 변환하기 위해 사용자의 컴퓨터를 사용한다.<br>
※ 유튜브의 경우 업로드 된 비디오를 그들의 비싼 서버에서 변환<br>
※ 우리가 할 것은 사용자의 브라우저에서 비디오를 변환<br>
<br>

### WebAssembly
[공식 문서](https://webassembly.org/)<br>
그래서 필요한 WebAssembly.<br>
개방형 표준으로 프론트엔드에서 매우 빠른 코드를 실행할 수 있게 해준다.<br>
실행 비용이 큰 프로그램들을 브라우저에서 실행할 수 있다.<br>
FFmpeg와 결합하여 사용한다.



