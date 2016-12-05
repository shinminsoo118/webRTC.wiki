
## RTCDataChannel API 속성

 - RTCDataChannel.label : 데이터 채널의 이름이 포함 된 문자열을 반환합니다.
 - RTCDataChannel.ordered : 보장되지 않을 경우 메시지 전달의 순서가 보장 또는 false경우 true을 돌려줍니다.
 - RTCDataChannel.protocol : 이 채널에 사용되는 문자열을 포함하는 서브 프로토콜 명을 돌려줍니다.
 - RTCDataChannel.id : RTCDataChannel 객체의 생성시 설정한 채널에 대한 고유ID를 돌려줍니다.
 - RTCDataChannel.readyState : 연결의 상태를 표현하는 RTCDataChannelState열거를 돌려줍니다.<br />
   1. 연결하기 : 연결이 아직 활성화되지 않은 것을 나타냅니다. 이 초기 상태이다.<br />
   2. 개방 : 연결이 실행되고 있읆을 나타낸다.<br />
   3. 폐쇄 : 연결이 종료하는 과정에 있음을 나타냅니다. 캐시 메세지를 전송하거나 수신하지만 새로 만든 작업이 허용되지 않습니다. <br />
   4. 폐쇄는 연결을 설정할 수 없습니다. 즉 종료 의미<br />
 - RTCDataChannel.bufferedAmount : 전송을 위해 대기중인 바이트의 양을 돌려줍니다. 이 RTCDataChannel을 통해 아직 전송되지 않은 데이터의 양이다.
 - RTCDataChannel.bufferedAmountLowThreshold : RTCDataChannel.bufferedAmount가 낮은 흡수되는 바이트 수를 돌려줍니다.
 - RTCDataChannel.binaryType : 연결에 의해 전송된 이진 데이터이 형태를 돌려줍니다.
 - RTCDataChannel.maxPacketLifeType : 신뢰할 수 없는 모드로 가는 메시징때 원도우의 밀리 초 단위로 길이를 나타내는 부호 없음.short반환
 - RTCDataChannel.maxRetransmits : 전달되지 않는 경우 채널이 데이터를 재전송 최대 횟수를 나타내는 부호
 - RTCDataChannel.negotiated : 채널은 사용자 에이전트에 의해 협상 또는 응용 프로그램이 된 경우를 나타내는 boolean을 반환합니다.
 - RTCDataChannel.reliable : 신뢰할 수 없는 모드로 메시지를 보낼 수 있는 연결을 나타내는 boolean을 반환합니다.

####<h3>Event Handler</h3><br />

 - RTCDataChannel.onopen : open 이벤트가 시작되면서 이벤트 핸들러가 호출됩니다. 데이터 연결이 설정되면서 이벤트가 송신됩니다.
 - RTCDataChannel.onmessage : 메시지 이벤트가 발생할 때의 이벤트 핸들러가 호출됩니다. 메시지가 데이터 채널에 사용할 수 있을 때 전송됩니다.
 - RTCDataChannel.onbufferedamountlow : bufferedmountlow 이벤트가 발생될 때 이벤트 핸들거가 호출됩니다. RTCDataChannel.bufferedAmount가 RTCDataChannel.bufferedAmountLowThreshold 속성 이하로 감소 할 때의 이벤트가 송신됩니다.
 - RTCDataChannel.onclose : close 이벤트가 트리거 될 때 이벤트 핸들러가 호출됩니다. 데이터 연결이 종료되었을 때의 이벤트가 송신됩니다.
 - RTCDataChannel.onerror : 오류 이벤트가 발생할 때의 이벤트 핸들러가 호출됩니다. 오류가 발생 된 경우에 이벤트가 송신됩니다.

####<h3>API 사용방법</h3><br />

 - RTCDataChannel.close() : 데이터 채널을 닫습니다.
 - RTCDataChannel.send() : 채널을 통해 매개 변숭의 데이터를 전송합니다. 데이터는 BLOB,문자열,ArrayBuffer 또는 ArrayBufferView 될 수 있습니다.