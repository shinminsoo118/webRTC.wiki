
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
