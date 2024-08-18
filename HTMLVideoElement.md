# HTMLMediaElement 인터페이스란?
[공식 문서](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement)<br>
오디오와 비디오에 통용되는 미디어 관련 확장성을 제공하기 위해<br>[HTMLElement](https://developer.mozilla.org/ko/docs/Web/API/HTMLElement)에 메소드와 프로퍼티를 추가한 인터페이스<br><br>
[HTMLVideoElement](https://developer.mozilla.org/ko/docs/Web/API/HTMLVideoElement) 와 [HTMLAudioElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLAudioElement) 는 이 인터페이스를 상속<br><br>
# 유용한 속성들
- [HTMLMediaElement.currentTime](https://developer.mozilla.org/ko/docs/Web/API/HTMLMediaElement/currentTime)<br>
현재 재생 시점을 초 단위로 표현한 `double`값. 이 값을 세팅하여 재생 시점을 변경할 수 있다.
- [HTMLMediaElement.duration](https://developer.mozilla.org/ko/docs/Web/API/HTMLMediaElement/duration) `읽기전용`<br>
미디어의 전체 길이를 초 단위로 `double` 값으로 반환. 재생 가능한 미디어가 없을 경우 0을 반환.
- [HTMLMediaElement.muted](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/muted)<br>
오디오 음소거 여부를 `Boolean` 값으로 반환합니다. 음소거라면 `true` 반대는 `false` 를 반환
- [HTMLMediaElement.paused](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/paused) `읽기전용`<br>
미디어 일시 정지 여부를 `Boolean` 값으로 반환<br>
- [HTMLMediaElement.defaultMuted](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/defaultMuted)<br>
`Boolean` 기본적으로 음소거 상태인지 표시하는 [muted](https://developer.mozilla.org/ko/docs/Web/HTML/Element/video#muted) HTML 속성 값을 `Boolean`으로 반환
<br><br>
# 유용한 메소드들
- [HTMLMediaElement.play()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/play)<br>
미디어 재생
- [HTMLMediaElement.pause()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/pause)<br>
미디어 재생 일시정지<br><br>
# 유용한 이벤트들
- [pause](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/pause_event)<br>
미디어 일시 정지를 요청하고 paused 상태로 진입하는 시점에 발생.<br>
일반적으로 [HTMLMediaElement.pause()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/pause) 메소드가 호출되는 시점.<br>
`video.addEventListener("pause", handlePause);`
- [play](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/play_event)<br>
[HTMLMediaElement.play()](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/play) 메소드 호출이나 `autoplay` 속성에 의해<br>`paused` 프로퍼티가 `true` 에서 `false`로 전환되는 시점에 발생.
- [loadedmetadata](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/loadedmetadata_event)<br>
metadata가 로드 된 시점에 발생.<br>
`video.addEventListener("loadedmetadata", handleLoadedMetadata);`
  * metadata란? 비디오를 제외한 모든 것.<br>
비디오의 시간, 가로/세로 크기 등 
- [timeupdate](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/timeupdate_event)<br>
currentTime 속성이 변경되는 시점에 발생<br>
`video.addEventListener("timeupdate", handleTimeUpdate);`
- [ended](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/ended)<br>
미디어 재생 완료 여부를 `Boolean` 값으로 반환.
<br><br>
# 같이 살펴보면 좋은 내용
## `<input type="range">`
[공식 문서](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/range)<br>
![image](https://github.com/user-attachments/assets/e0aac92d-b14f-4bce-ac42-6c77adfd4b74)

비디오 시간(timeline)이나 볼륨 설정에 사용
<br><br>
### 사용 가능한 이벤트
* `change`<br>
드래그를 마쳤을 때 변경
* `input`<br>
실시간으로 변경
<br><br>
## 시간 formatting 트릭
```javascript
const formatTime = (seconds) =>
  new Date(seconds * 1000).toISOString().substring(11, 19);
```
![image](https://github.com/user-attachments/assets/0e3f1c49-3388-446f-bd3b-eb8c917788aa)

밀리초만큼을 인자로 받고,<br>
포매팅된 시간을 문자열로 잘라옴
<br><br>
## KeyboardEvent: code property
[공식 문서](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/code)<br>
엔터 눌렀을 때 일시정지/재생과 같은 키보드를 통한 영상 컨트롤
```javascript
window.addEventListener("keydown", (event) => {
  if (event.code == "Enter") {
    handlePlayClick();
  }
});
```
<br>

## Fullscreen API
[공식 문서](https://developer.mozilla.org/en-US/docs/Web/API/Fullscreen_API)<br>
비디오 풀스크린

### 유용한 Instance methods
- `Element.requestFullscreen();`<br>
풀스크린
- `document.exitFullscreen();`<br>
풀스크린 해제

### 유용한 Instance properties
- `document.fullscreenElement`<br>
현재 풀스크린 모드로 보여지고 있는 element를 알려줌<br>
null을 반환하는 경우 documnet는 풀스크린 모드가 아니다.<br>
즉, 현재 풀스크린 모드인지 확인이 가능하다.