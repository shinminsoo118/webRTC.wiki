
## RTCDataChannel API 속성

 - RTCDataChannel.label : 데이터 채널의 이름이 포함 된 문자열을 반환합니다.
 - RTCDataChannel.ordered : 보장되지 않을 경우 메시지 전달의 순서가 보장 또는 false경우 true을 돌려줍니다.
 - RTCDataChannel.protocol : 이 채널에 사용되는 문자열을 포함하는 서브 프로토콜 명을 돌려줍니다.
 - RTCDataChannel.id : RTCDataChannel 객체의 생성시 설정한 채널에 대한 고유ID를 돌려줍니다.
 - RTCDataChannel.readyState : 연결의 상태를 표현하는 RTCDataChannelState열거를 돌려줍니다.<br />
   //1. 연결하기 : 연결이 아직 활성화되지 않은 것을 나타냅니다. 이 초기 상태이다.<br />
   //2. 개방 : 연결이 실행되고 있읆을 나타낸다.<br />
   //3. 폐쇄 : 연결이 종료하는 과정에 있음을 나타냅니다. 캐시 메세지를 전송하거나 수신하지만 새로 만든 작업이 허용되지 않습니다. <br />
   //4. 폐쇄는 연결을 설정할 수 없습니다. 즉 종료 의미<br />