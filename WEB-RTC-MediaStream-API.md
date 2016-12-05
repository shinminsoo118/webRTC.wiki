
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
여기에서 우리는 WebRTC가 지원 여부 확인하는 hasUserMedia()함수를 만들 수 있습니다. 두 번째 매개 변수는 사용자의 장치에서 나오는 스트림을 받는 콜백이고 그 다음 우리는  getUserMedia기능에 엑세스 할 수 있습니다. 그 다음 우리는 매개 변수에 지정된 개체를 나타내는 URL을 생성 window.URL.createObjectURL를 사용하여 비디오 요소로 우리의 스트림을 연결합니다.


#### <h3>MediaStream API</h3> <br />
 - MediaStream.active
 - MediaStream.ended : 종료된 MediaStream id (객체에 대한 고유 식별자입니다.)
 - MediaStream.label : 사용자 에이전트에 의해 할당 된 고유 식별자

#### <h3>event Handler </h3><br />
MediaStream.onactive : MediaStream 객체가 활성화 될 때 시작합니다. MediaStream.onaddtrack,MediaStream.onended 스트리밍이 종료 될때 시작됩니다.
 - MediaStream.addTrack : MediaStream에 인수로 주어진 트랙이 이미 추가 된 경우 아무 일도 발생하지 않습니다.
 - MediaStream.clone : 새로운 ID와의 MediaStream 객체의 복제를 돌려줍니다.
 - MediaStream.getTraces : MediaStream.getVideoTraces(),MediaStream.removeTrack는 MediaStream에서 인수로 주어진 트랙이 미지 제거 된 경우 아무 일도 발생하지 않는다.

```html
<!DOCTYPE html> 
<html lang = "en">
 
   <head> 
      <meta charset = "utf-8" /> 
   </head>
	
   <body> 
      <video autoplay></video> 
      <div><button id = "btnGetAudioTracks">getAudioTracks()
         </button></div> 
      <div><button id = "btnGetTrackById">getTrackById()
         </button></div> 
      <div><button id = "btnGetTracks">getTracks()</button></div> 
      <div><button id = "btnGetVideoTracks">getVideoTracks()
         </button></div> 
      <div><button id = "btnRemoveAudioTrack">removeTrack() - audio
         </button></div> 
      <div><button id = "btnRemoveVideoTrack">removeTrack() - video
         </button></div> 
      <script src = "client.js"></script> 
   </body> 
	
</html>
```
우리는 몇 가지의 MediaStream API를 사용해 몇 가지 버튼을 추가했습니다. 그 다음 우리는 새로 만든 버튼에 대한 이벤트 처리기를 추가해야 합니다. client.js 생성

```javascript

var stream;
  
function hasUserMedia() { 
   //check if the browser supports the WebRTC 
   return !!(navigator.getUserMedia || navigator.webkitGetUserMedia || 
      navigator.mozGetUserMedia); 
} 
 
if (hasUserMedia()) {
   navigator.getUserMedia = navigator.getUserMedia || navigator.webkitGetUserMedia
      || navigator.mozGetUserMedia; 
		
   //enabling video and audio channels 
   navigator.getUserMedia({ video: true, audio: true }, function (s) { 
      stream = s; 
      var video = document.querySelector('video'); 
		
      //inserting our stream to the video tag     
      video.src = window.URL.createObjectURL(stream); 
   }, function (err) {}); 
	
} else { 
   alert("WebRTC is not supported"); 
}
  
btnGetAudioTracks.addEventListener("click", function(){ 
   console.log("getAudioTracks"); 
   console.log(stream.getAudioTracks()); 
});
  
btnGetTrackById.addEventListener("click", function(){ 
   console.log("getTrackById"); 
   console.log(stream.getTrackById(stream.getAudioTracks()[0].id)); 
});
  
btnGetTracks.addEventListener("click", function(){ 
   console.log("getTracks()"); 
   console.log(stream.getTracks()); 
});
 
btnGetVideoTracks.addEventListener("click", function(){ 
   console.log("getVideoTracks()"); 
   console.log(stream.getVideoTracks()); 
});

btnRemoveAudioTrack.addEventListener("click", function(){ 
   console.log("removeAudioTrack()"); 
   stream.removeTrack(stream.getAudioTracks()[0]); 
});
  
btnRemoveVideoTrack.addEventListener("click", function(){ 
   console.log("removeVideoTrack()"); 
   stream.removeTrack(stream.getVideoTracks()[0]); 
});
```
