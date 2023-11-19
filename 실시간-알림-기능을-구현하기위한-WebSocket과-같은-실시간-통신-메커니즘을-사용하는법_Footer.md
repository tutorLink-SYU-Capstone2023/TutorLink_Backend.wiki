1. 의존성 추가
// Gradle
implementation 'org.springframework.boot:spring-boot-starter-websocket'

2.WebSocket Configuration 클래스 생성: WebSocket을 활성화하고 WebSocket 핸들러를 등록하는 설정 클래스를 만듭니다.
import org.springframework.context.annotation.Configuration;
import org.springframework.messaging.simp.config.MessageBrokerRegistry;
import org.springframework.web.socket.config.annotation.EnableWebSocketMessageBroker;
import org.springframework.web.socket.config.annotation.StompEndpointRegistry;
import org.springframework.web.socket.config.annotation.WebSocketMessageBrokerConfigurer;

@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void configureMessageBroker(MessageBrokerRegistry config) {
        config.enableSimpleBroker("/topic");  // 메시지를 구독하는 클라이언트에게 전송할 주제(prefix)
        config.setApplicationDestinationPrefixes("/app");  // 메시지를 수신하는 클라이언트의 엔드포인트(prefix)
    }

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").withSockJS();  // WebSocket 연결을 설정
    }
}


3.WebSocket 핸들러 생성: WebSocket 핸들러를 만들어서 클라이언트와 서버 간의 통신을 처리합니다.

import org.springframework.messaging.handler.annotation.MessageMapping;
import org.springframework.messaging.handler.annotation.SendTo;
import org.springframework.stereotype.Controller;

@Controller
public class LikeNotificationController {

    @MessageMapping("/likeNotification")  // 클라이언트에서 메시지를 보낼 때의 엔드포인트
    @SendTo("/topic/likeNotifications")  // 메시지를 구독하는 클라이언트에게 전송할 주제(prefix)
    public LikeNotification sendLikeNotification(LikeNotification likeNotification) {
        // 실제로는 좋아요 알림을 처리하고, 새로운 알림을 생성하거나 데이터베이스에 저장합니다.
        return likeNotification;
    }
}

4.LikeNotification 클래스 생성: 알림 메시지를 전달하기 위한 클래스를 만듭니다.
public class LikeNotification {

    private int senderMemberNo;
    private int receiverMemberNo;
    private String message;

    // 생성자, 게터, 세터 등 필요한 메서드 추가
}


5.클라이언트에서 WebSocket 사용: 클라이언트에서는 JavaScript 또는 다른 언어를 사용하여 WebSocket을 활용합니다. 여기서는 JavaScript와 STOMP를 사용하는 예시를 보여줍니다.

const socket = new SockJS('/ws');
const stompClient = Stomp.over(socket);

stompClient.connect({}, function (frame) {
    console.log('Connected: ' + frame);
    stompClient.subscribe('/topic/likeNotifications', function (likeNotification) {
        // 실시간 알림을 처리하는 코드 작성
        console.log('Received like notification: ' + likeNotification);
    });
});
