# BÀI 4: Tích hợp - Thiết kế ChatMemory bền vững (Persistent Memory) cho Booking Agent

**1. Giải pháp thiết kế và phân tách phiên chat**

Vấn đề cốt lõi của `InMemoryChatMemory` khi chạy trên môi trường Microservices phân tán (như Kubernetes) là nó lưu trữ lịch sử trực tiếp trên bộ nhớ RAM nội bộ của một instance (JVM) duy nhất. Khi Load Balancer điều hướng Request của người dùng vào Pod A, Pod A lưu lịch sử. Nếu Request thứ hai bị điều hướng sang Pod B, Pod B hoàn toàn trống trơn không có thông tin lịch sử đó, dẫn đến hiện tượng AI "mất trí nhớ".
Để khắc phục, thiết kế chuyển sang mô hình **Externalized State (Trạng thái ngoại vi)**:
- Sử dụng Database quan hệ (MySQL/PostgreSQL) làm trung tâm lưu trữ chung (Single Source of Truth) cho toàn bộ cụm Server.
- Thay thế `InMemoryChatMemory` bằng `JdbcChatMemory` của Spring AI kết hợp với Spring Data JDBC.
- **Phân tách phiên (Session-safety):** Để tránh việc các khách hàng bị lẫn lộn lịch sử của nhau, mỗi phiên chat sẽ gắn với một chuỗi định danh duy nhất (`conversationId`). Bất cứ Request nào gửi lên từ Client cũng phải kèm theo ID này để Server truy vấn đúng ngữ cảnh. Nếu là người dùng mới, hệ thống tự động cấp phát một mã UUID ngẫu nhiên làm ID phòng thủ và trả về cho Client lưu giữ (trên LocalStorage của trình duyệt hoặc App).

**2. Mã nguồn Java cấu hình và Controller (tích hợp JdbcChatMemory)**

**Lớp cấu hình DatabaseChatMemoryConfig:**
```java
import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.ai.chat.memory.jdbc.JdbcChatMemory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.core.JdbcTemplate;

@Configuration
public class DatabaseChatMemoryConfig {

    @Bean
    public ChatMemory chatMemory(JdbcTemplate jdbcTemplate) {
        // JdbcChatMemory sẽ tự động khởi tạo bảng (nếu chưa có) 
        // và lưu trữ lịch sử hội thoại vào CSDL quan hệ thay vì lưu trên RAM.
        return new JdbcChatMemory(jdbcTemplate);
    }
}
```

**Lớp BookingController:**
```java
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.MessageChatMemoryAdvisor;
import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.web.bind.annotation.*;

import java.util.HashMap;
import java.util.Map;
import java.util.UUID;

@RestController
@RequestMapping("/api/booking")
public class BookingController {

    private final ChatClient chatClient;

    // Inject ChatMemory (lúc này Spring Boot sẽ tự động map với JdbcChatMemory vừa khai báo)
    public BookingController(ChatClient.Builder builder, ChatMemory chatMemory, BookingService bookingService) {
        this.chatClient = builder
                .defaultSystem("Bạn là trợ lý ảo đặt phòng khách sạn R-Hotels.")
                // Gắn Advisor quản lý bộ nhớ, cấu hình giữ lại 10 tin nhắn gần nhất để AI hiểu ngữ cảnh
                .defaultAdvisors(new MessageChatMemoryAdvisor(chatMemory, 10))
                .defaultTools(bookingService)
                .build();
    }

    @PostMapping("/chat")
    public Map<String, Object> chat(@RequestParam String message, 
                                    @RequestParam(required = false) String conversationId) {
        // Logic phòng thủ: Khởi tạo Session ID mới nếu client gọi lần đầu tiên (conversationId = null)
        String finalConversationId = (conversationId == null || conversationId.trim().isEmpty()) 
                                     ? UUID.randomUUID().toString() 
                                     : conversationId;

        // Gọi ChatClient và truyền động conversationId vào thuộc tính của Advisor
        String responseMessage = this.chatClient.prompt()
                .user(message)
                .advisors(a -> a.param("chat_memory_conversation_id", finalConversationId))
                .call()
                .content();

        // Đóng gói dữ liệu trả về kèm theo conversationId để Frontend lưu lại 
        // và tái sử dụng cho các Request gửi lên tiếp theo.
        Map<String, Object> response = new HashMap<>();
        response.put("conversationId", finalConversationId);
        response.put("answer", responseMessage);

        return response;
    }
}
```

**3. Thuyết minh kiến trúc đồng bộ dữ liệu**

Cơ chế `JdbcChatMemory` giải quyết trọn vẹn bài toán Scale-Out đa máy chủ của hệ thống R-Hotels dựa trên 3 trụ cột cơ bản:
1. **Đồng bộ hóa quy mô ngang (Horizontal Scaling):** Khi Load Balancer điều hướng Request số 1 vào Backend Node A, Node A gọi AI và lưu tin nhắn xuống bảng MySQL. Khi Request số 2 của khách hàng đó bị ném sang Backend Node B, Node B chỉ việc kết nối chung một Database đó, SELECT lịch sử chat có ID tương ứng. Vì Database đóng vai trò là kho trung tâm, mọi Node đều thấy chung một bộ dữ liệu đồng nhất. AI duy trì sự tỉnh táo xuyên suốt.
2. **Kháng lỗi khởi động lại (Persistence & Fault Tolerance):** Với RAM nội bộ, khi Deploy bản code mới, các Container restart sẽ xóa sổ sạch lịch sử khách hàng. Với `JdbcChatMemory`, dữ liệu chat được lưu vĩnh viễn trên đĩa cứng (Disk-based) của hệ thống CSDL độc lập. Sau khi hệ thống Backend khởi động xong, lịch sử của hàng ngàn khách hàng đang online vẫn còn nguyên vẹn trong DB, quá trình chat diễn ra liên tục, không bị đứt đoạn.
3. **Tiết kiệm tải RAM cho JVM (Statelessness):** Nắm giữ bộ nhớ RAM cho hàng triệu khách hàng trực tuyến sẽ nhanh chóng bào mòn bộ nhớ JVM, gây ra tràn RAM (OutOfMemoryError) trên container. Đẩy tác vụ lưu trữ xuống cho Database chuyên dụng giúp các Pod của ứng dụng Java Spring trở nên "phi trạng thái" (Stateless worker). Nhờ đó, máy chủ có dung lượng bộ nhớ nhỏ, chạy cực nhẹ, phản hồi nhanh và dễ dàng mở rộng Auto-Scaling theo lưu lượng truy cập.
