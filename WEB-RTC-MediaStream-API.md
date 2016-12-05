
## WebRTC의 MediaStream API

 MediaStream api는 지역의 카메라와 마이크에서 미디어 스트림을 쉽게 접근 할 수 있도록 설계되었다.
 getUserMedia() 메소드는 로컬 입력 장치에 의해 엑세스하기 위해 주로 사용하는 방법이다.
 API는 몇 가지 주요 포인트가 있습니다.
 
 - 실시간 미디어 스트림은 비디오나 오디오의 형태로 스트림 오브젝트에 의해 표한된다.
 - 이 스트림을 패치 시작할 수 있는 웹 어플리케이션 전에 사용자에게 요구하는 사용자 권한을 보안 수준을 제공한다.
 - 입력 장치의 선택은 API의 MediaStream에 의해 처리  

각각의 MediaStream 객체는 여러 MediaStreamTrack 개체가 포함되어 있다. 서로 다른 입력 디바이스들로부터의 비디오 및 오디오를 나타낸다.
각 MediaStreamTrack 개체는 여러 채널을 포함할 수 있다.

출력의 MediaStream 개체에 대한 두가지 방법이 있습니다.

 - 첫째, 우리는 비디오 또는 오디오 요소로 출략을 렌더링 할 수 있습니다.
 - 둘째, 우리는 그 다음 원격 피어에 보내는 RTCPeerConnection 개체로 출력을 보낼 수 있습니다.

```html
<!DOCTYPE html> 
<html lang = "en">
 
   <head> 
      <meta charset = "utf-8" /> 
   </head> 
	
   <body> 
      <video autoplay></video> 
      <script src = "client.js"></script> 
   </body>
	
</html>
```

그런 다음에 client.js파일을 만들고 다음을 추가하자.
```javascript

function hasUserMedia() { 
   //check if the browser supports the WebRTC 
   return !!(navigator.getUserMedia || navigator.webkitGetUserMedia || 
      navigator.mozGetUserMedia); 
} 

if (hasUserMedia()) { 
   navigator.getUserMedia = navigator.getUserMedia || navigator.webkitGetUserMedia
      || navigator.mozGetUserMedia; 
		
   //enabling video and audio channels 
   navigator.getUserMedia({ video: true, audio: true }, function (stream) { 
      var video = document.querySelector('video'); 
		
      //inserting our stream to the video tag     
      video.src = window.URL.createObjectURL(stream); 
   }, function (err) {}); 
} else { 
   alert("WebRTC is not supported"); 
}
```