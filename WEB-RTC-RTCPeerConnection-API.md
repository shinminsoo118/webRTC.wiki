
## WEB RTC RTCPeerConnection API

RTCPeerConnection의 API는 각 브라우저 사이의 P2P 연결의 핵심이다. RTCPeerConnection객체는 단순히 쓰기 만들려면

```javascript
   var pc = RTCPeerConnection(config)
```
RTCPeerConnection 객체는 각각의 연결면에 약간 다른 방식으로 사용된다
 - onicecandidate 핸들러를 등록합니다. 그들이 받는 것처럼 , 다른 피어에 어떤 ICE후보를 보냅니다.
 - onaddstream 핸들러를 등록합니다. 이 원격 피어로부터 수신되면 그것은 비디오 스트림의 표시를 처리한다.
 - 메세지 핸들러를 등록합니다. 귀하의 신호 서버는 다른 피어로부터 수신 된 메세지에 대한 처리를 해야 한다. 메세지가 RTCSessionDescription 개체를 포함하는 경우는 setRemoteDescription()메소드를 사용하여 RTCPeerConnection객체에 추가해야 한다.
메세지가 RTCIceeCandidate 객체를 포함하는 경우는 addIceCandidate() 메소드를 사용하여 RTCPeerConnection 객체에 추가해야 합니다.
 - getUserMedia()를 활용. 해당 지역의 미디어 스트림을 설정하고 addStream() 메소드를 사용하여 RTCPeerConnection객체에 추가 할 수 있다.
 - 제공/응답 협상 과정을 시작합니다. 이것은 호출자의 흐름이 피 호출자의 것과 다른 유일한 단계이며, 호출자는 createOffer() 메소드를 사용하여 협상을 시작하고 RTCSessionDescription 객체를 수신하는 콜백을 등록합니다. 그런 다음에 콜백 setLocalDescription를 사용하여 RTCPeerConnection객체에서 RTCSessionDescription 객체를 추가해야 합니다.그리고 마지막으로 호출 시 시그널링 서버를 통해 원격 피어
RTCSessionDescription를 전송한다. 피 호출자는 다른 한편 같은 콜백을 등록하지만 createAnswer() 메소드이다.

#### <h3>RTCPeerConnection API 속성 </h3><br />
RTCPeerConnection.iceConnectionState : 연결의 상태를 설명하는 RTCIceConnectionState 열거를 돌려줍니다. iceconnectionstatechange이벤트 오면 값이 변경을 발생합니다.

RTCPeerConnection.signalingState : 로컬 연경의 신호 상태를 설명하는 RTCSingnalingState 열거를 돌려줍니다. 이 상태는 SDP의 서비스를 설명합니다.
 - stable : 초기상태, 진행중인 SDP 제안/응답 교환이 없습니다.
 - have-local-offer : 연결의 로컬측이 로컬SDP서비스를 적용하고 있다.
 - have-remote-offer : 연결의 원격측이 로컬SDP서비스를 적용하고 있다.
 - have-local-pranswer : 원격SDP 제안이 SDP pranwser로컬로 적용했다.
 - have-remote-pranswer : 로컬SDP 제안이 SDP pranswer원격인가
 - closed : 연결이 닫힙니다.

#### <h3>Event Handler</h3><br />
 - RTCPeerConnection.onaddstream : addstream 이벤트가 발생 될 때에 핸들러가 호출됩니다.MediaStream 원격 피어하여야 연결에 추가될 때에 이벤트가 송신됩니다.
 - RTCPeerConnection.ondatachannel : datachannel이 이벤트가 발생 될때 핸들러가 호출됩니다. RTCDataChannel이 연결에 추가 될때 이벤트가 송신됩니다.
 - RTCPeerConnection.onicecandidate : icecandidate 이벤트가 발생 될때 핸들러가 호출됩니다. RTCIceCandidate 객체가 스크립트에 추가 될 때 이벤트가 송신됩니다.
 - RICPeerConnection.oniceconnectionstatechange : iceconnectionstatechange 이벤트가 발생 될 때 핸들러가 호출됩니다. iceConnectionState의 값이 변경 될 때 이벤트가 송신됩니다.
 - RTCPeecConnection.onidentityresult : identityresult 이벤트가 발생 될 때 핸들러가 호출됩니다. getIdentityAssertion를 통해 결과가 생성 될 때의 이벤트가 송신됩니다.
 - RTCPeerConnection.onidpassertionerror : idpassertionerror 이벤트가 발생 될 때의 핸들러가 호출됩니다. ID/PW 을 생성하는 동안 ID/PW의 오류를 발견하면 이벤트가 송신됩니다.
 - RTCPeerConnection.onidpvalidation : idpvalidationneded 이벤트가 발생 될 때 핸들러가 호출됩니다. ID/PW의 유효성을 검사하는 동안 ID/PW의 오류를 발견하면 이벤트가 송신됩니다.
 - RTCPeerConnection.onnegotiationneeded : regotiationneeded 이벤트가 발생 될 때 핸들러가 호출됩니다. 이 이벤트는 미래의 어떤 시점에서 요구되는 협상을 알리기 위해 브라우저로 전송됩니다.
 - RTCPeerConnection.onpperidentity : peeridentity 이벤트가 발생 될 때 핸들러가 호출됩니다. 피어 ID가 설정하고 연결이 확인되면 이벤트가 송신됩니다.
 - RTCPeerConnection.onremovestream : signalingstatechange 이벤트가 발생 될 때의 핸들러가 호출됩니다. signalingstatechange의 값이 변경 될 때의 이벤트가 송신됩니다.
 - RTCPeerConnection.onsignnalingstatechange : removestream 이벤트가 발생 될 때의 핸들러가 호출됩니다. MediaStream이 연결에서 제거 될 때의 이벤트가 송신됩니다.

 ####<h3>API 사용방법</h3><br />

 - RTCPeerConnection() : 새로운 RTCPeerConnection 오브젝트를 돌려줍니다.
 - RTCPeerConnection.createOffer() : 원격 피어를 찾을 수 있는 요청을 생성합니다. 이 방법의 두가지 첫번째 매개 변수는 성공 및 오류의 콜백입니다. 선택사양인 세번째 매개 변수는 오디오 또는 비디오 스트림을 가능하게 하는 옵션입니다.
 - RTCPeerConnection.createAnswer() : 요청/응답 과정에서 원격 피어에 의해 수신된 요청에 대한 응답을 작성합니다. 이 방법의 첫번째 매개 변수는 성공 및 오류의 콜백입니다. 응답이 생성 될 때까지 선택사양인 세번째 매개 변수는 옵션입니다.
 - RTCPeerConnection.setLocalDescription() : 로컬 연결의 설명을 변경합니다. 설명은 연결의 속성을 정의합니다. 연결이 모두 이전 및 신규 설명을 지원할 수 있어야 합니다. 설명의 변화가 실패할 경우 설명의 변화가 콜백을 성공하면 세 개의 매개변수 RTCSessionDescription객체, 콜백을 합니다.
 - RTCPeerConnection.setRemoteDescription() : 원격 연결의 설명을 변경합니다. 설명은 연결의 속성을 정의합니다. 연결이 모두 이전 및 신규 설명을 지원할 수 있어야 합니다. 설명의 변화가 실패 할 경우 설명의 변화가 콜백을 성공화면 방법은 세 개의 매개 변수 RTCSessionDescription객체 , 콜백을 합니다.
 - RTCPeerConnection.updateIce() : 원격 후보를 ping 및 지역 후보자를 수집하는 ICE 에이전트 프로세스를 업데이트 합니다.
 - RTCPeerConnection.addIceCandidate() : ICE 에이전트의 대한 원격 후보를 제공합니다.
 - RTCPeerConnection.getConfiguration() : RTCConfiguration 오브젝트를 돌려줍니다. 그것은 RTCPeerConnection 개체의 구성을 나타냅니다.
 - RTCPeerConnection.getLocalStream() : RTCPeerConnection.getLocalStreams() : 지역의 MediaStream 연결의 배열을 돌려줍니다.
 - RTCPeerConnection.getRemoteStream() : 원격의 MediaStream 연결의 배열을 돌려줍니다.
 - RTCPeerConnection.getStreamById() : 지정된 ID로 로컬 또는 원격의 MediaStream을 돌려줍니다.
 - RTCPeerConnection.addStream() : MediaStream 비디오 또는 오디오의 로컬 소스로 추가합니다.
 - RTCPeerConnection.removeStream() : 비디오 또는 오디오의 로컬 소스로의 MediaStream를 제거합니다.
 - RTCPeerConnection.close() : 연결을 닫습니다.
 - RTCPeerConnection.createDataChannel() : 새로운 RTCDateChannel를 작성합니다.
 - RTCPeerConnection.createDTMFSender() : 특정 MediaStreamTrack에 관련된 새로운 RTCDTMFSender를 작성합니다. DTMF(다중 주파수) 연경을 통해 전화 신호를 보낼 수 있습니다.
 - RTCPeerConnection.getState() : 연결에 관한 통계를 포함하는 새 RTCStatsReport를 작성합니다.
 - RTCPeerConnection.setIdentityProvider() : ID/PW를 설정합니다. 이름, 통신에 사용되는 프로토콜 및 옵션 사용자 이름 세 개의 매개 변수를 사용합니다.
 - RTCPeerConnection.getIdentityAssetion() : ID/PW를 수집합니다. 응용 프로그램에서 이 방법을 처리 할 것으로 예상되지 않는다.
명시적으로 호출 할 수 있도록 단지의 필요성을 예상합니다.

####<h3>연결을 설정</h3> <br />
예제 응용 프로그램. 노드 서버를 통해 시그널링 서버를 실행합니다.
페이지에 두 개의 텍스트 입력,로그인을 위한 하나의 우리가 연결하려는 사용자 이름 하나가 될 것입니다. 

```html
<html lang = "en"> 
   <head> 
      <meta charset = "utf-8" /> 
   </head>
	
   <body> 
	
      <div> 
         <input type = "text" id = "loginInput" /> 
         <button id = "loginBtn">Login</button> 
      </div> 
	
      <div> 
         <input type = "text" id = "otherUsernameInput" />
         <button id = "connectToOtherUsernameBtn">Establish connection</button> 
      </div> 
		
      <script src = "client2.js"></script>
		
   </body>
	
</html>
```
로그인에 대한 텍스트 입력, 로그인 다른 피어 사용자 이름에 대한 텍스트 입력 및 연결/ 버튼을 추가한다.

```javascript
var connection = new WebSocket('ws://localhost:9090'); 
var name = ""; 
 
var loginInput = document.querySelector('#loginInput'); 
var loginBtn = document.querySelector('#loginBtn'); 
var otherUsernameInput = document.querySelector('#otherUsernameInput'); 
var connectToOtherUsernameBtn = document.querySelector('#connectToOtherUsernameBtn'); 
var connectedUser, myConnection;
  
//when a user clicks the login button 
loginBtn.addEventListener("click", function(event){ 
   name = loginInput.value; 
	
   if(name.length > 0){ 
      send({ 
         type: "login", 
         name: name 
      }); 
   } 
	
});
  
//handle messages from the server 
connection.onmessage = function (message) { 
   console.log("Got message", message.data);
   var data = JSON.parse(message.data); 
	
   switch(data.type) { 
      case "login": 
         onLogin(data.success); 
         break; 
      case "offer": 
         onOffer(data.offer, data.name); 
         break; 
      case "answer": 
         onAnswer(data.answer); 
         break; 
      case "candidate": 
         onCandidate(data.candidate); 
         break; 
      default: 
         break; 
   } 
};
  
//when a user logs in 
function onLogin(success) { 

   if (success === false) { 
      alert("oops...try a different username"); 
   } else { 
      //creating our RTCPeerConnection object 
		
      var configuration = { 
         "iceServers": [{ "url": "stun:stun.1.google.com:19302" }] 
      }; 
		
      myConnection = new webkitRTCPeerConnection(configuration); 
      console.log("RTCPeerConnection object was created"); 
      console.log(myConnection); 
  
      //setup ice handling
      //when the browser finds an ice candidate we send it to another peer 
      myConnection.onicecandidate = function (event) { 
		
         if (event.candidate) { 
            send({ 
               type: "candidate", 
               candidate: event.candidate 
            }); 
         } 
      }; 
   } 
};
  
connection.onopen = function () { 
   console.log("Connected"); 
};
  
connection.onerror = function (err) { 
   console.log("Got error", err); 
};
  
// Alias for sending messages in JSON format 
function send(message) { 

   if (connectedUser) { 
      message.name = connectedUser; 
   } 
	
   connection.send(JSON.stringify(message)); 
};
```

```javascript
//setup a peer connection with another user 
connectToOtherUsernameBtn.addEventListener("click", function () { 
 
   var otherUsername = otherUsernameInput.value; 
   connectedUser = otherUsername;
	
   if (otherUsername.length > 0) { 
      //make an offer 
      myConnection.createOffer(function (offer) { 
         console.log(); 
         send({ 
            type: "offer", 
            offer: offer 
         });
			
         myConnection.setLocalDescription(offer); 
      }, function (error) { 
         alert("An error has occurred."); 
      }); 
   } 
}); 
 
//when somebody wants to call us 
function onOffer(offer, name) { 
   connectedUser = name; 
   myConnection.setRemoteDescription(new RTCSessionDescription(offer)); 
	
   myConnection.createAnswer(function (answer) { 
      myConnection.setLocalDescription(answer); 
		
      send({ 
         type: "answer", 
         answer: answer 
      }); 
		
   }, function (error) { 
      alert("oops...error"); 
   }); 
}
  
//when another user answers to our offer 
function onAnswer(answer) { 
   myConnection.setRemoteDescription(new RTCSessionDescription(answer)); 
} 
 
//when we got ice candidate from another user 
function onCandidate(candidate) { 
   myConnection.addIceCandidate(new RTCIceCandidate(candidate)); 
}
```