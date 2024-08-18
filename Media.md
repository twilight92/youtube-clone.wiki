# 미디어 장치: getUserMedia() 메서드
[공식 문서](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)<br>
미디어 입력을 사용할 수 있는 권한을 요청하며,<br>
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
![image](https://github.com/user-attachments/assets/adf25f20-6724-40a8-9dbf-a0928e35782c)

## 같이 살펴보면 좋은 내용
