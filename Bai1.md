# Bài 1: Phân tích & Lựa chọn — Cấu hình đa môi trường (Profiles)

## Đáp án: Phương án B

```
# application.local.properties (tên file thật: application-local.properties)
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b

# application-cloud.properties
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.base-url=https://openrouter.ai/api/v1
spring.ai.openai.chat.options.model=google/gemini-2.5-flash

# application.properties
spring.profiles.active=local
```

---

## 1. Cơ chế hoạt động của Spring Profiles (nền tảng của đáp án B)

- Spring Boot hỗ trợ **profile-specific property files**: `application-{profile}.properties`. Khi profile `local` được kích hoạt, Spring Boot tự động load files theo thứ tự:
  1. `application.properties` (cấu hình gốc, luôn được load),
  2. `application-local.properties` (được load **thêm vào** và **override** các giá trị trùng key ở file gốc).
- Profile được kích hoạt bằng `spring.profiles.active=local` trong `application.properties`, hoặc qua biến môi trường `SPRING_PROFILES_ACTIVE`, hoặc qua tham số CLI `--spring.profiles.active=cloud`. Cơ chế này cho phép **chuyển môi trường chỉ bằng thay đổi properties, không cần sửa code Java**.
- Kết hợp với annotation `@Profile("local")` / `@Profile("cloud")` trên các `@Bean`/`@Configuration`, Spring chỉ đăng ký **đúng một bean ChatModel của môi trường đang active** — đây là điểm mấu chốt làm cho Phương án B vừa đúng cơ chế, vừa tránh được xung đột bean.

### Lý do chọn B cụ thể:

| Tiêu chí | Đánh giá với B |
|---|---|
| **Đúng cơ chế Spring Profiles** | Tận dụng tối đa profile-specific files, `spring.profiles.active=local` làm mặc định an toàn cho dev |
| **Tính đóng gói (Encapsulation)** | Mỗi môi trường gói riêng các property của nó; key OpenRouter chỉ tồn tại ở `application-cloud.properties`, không bị lẫn vào cấu hình dev |
| **Tính dễ bảo trì** | Muốn thêm môi trường mới chỉ cần thêm 1 file `application-staging.properties`; việc đổi môi trường chỉ là đổi 1 dòng `spring.profiles.active` |
| **Không sinh xung đột bean** | Ở profile `local`, chỉ có property của Ollama → chỉ autoconfig Ollama tạo bean; kết hợp `@Profile` trên bean thì chắc chắn chỉ 1 bean ChatModel tồn tại |
| **Không sửa code Java** | Chuyển đổi hoàn toàn bằng properties (đúng yêu cầu đề bài) |

---

## 2. Nhược điểm và lỗi kỹ thuật của Phương án A

```
spring.profiles.active=local
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.base-url=https://openrouter.ai/api/v1
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

**Lỗi 1 — Nạp chồng bean ChatModel (Ambiguous Bean Definition):**
Cả bộ property Ollama VÀ OpenAI cùng nằm trong `application.properties`, nên chúng tồn tại **đồng thời trên mọi môi trường**. Spring AI thấy đủ cấu hình cho cả hai starter:
- `OllamaChatAutoConfiguration` tạo bean `OllamaChatModel`
- `OpenAiChatAutoConfiguration` tạo bean `OpenAiChatModel`

Khi Service inject `ChatModel`, Spring không biết chọn bean nào → lỗi
`NoUniqueBeanDefinitionException: expected single matching bean but found 2`.
Trong thực tế ứng dụng có thể **khởi động thất bại** hoặc phải viết thêm code `@Qualifier` — vi phạm yêu cầu "không sửa code Java".

**Lỗi 2 — `spring.profiles.active=local` không "tắt" được autoconfig của OpenAI:**
Việc kích hoạt profile chỉ quyết định file profile nào được load; nó **không ngăn** autoconfiguration OpenAI tạo bean miễn là các property `spring.ai.openai.*` vẫn có mặt trong file gốc. Nghĩa là "local" hay "cloud" chạy ra đều dính cả 2 bean.

**Lỗi 3 — Vỡ tính đóng gói & bảo mật:**
Secret `OPENROUTER_API_KEY` nằm chung file với cấu hình dev, dễ bị commit nhầm lên Git, dễ bị leak sang developer không có quyền dùng cloud; không thể tùy chỉnh riêng từng môi trường (ví dụ URL Ollama khác nhau giữa máy dev và CI cũng phải sửa chung 1 file).

**Lỗi 4 — Khó bảo trì:**
Mọi thay đổi cấu hình của bất kỳ môi trường nào đều đụng vào file chung → rủi ro conflict, khó review diff, khó scale lên thêm môi trường (staging, production...).

---

## 3. Nhược điểm và lỗi kỹ thuật của Phương án C

```
spring.ai.active-model-type=ollama
spring.ai.ollama.url=http://localhost:11434
spring.ai.openai.url=https://openrouter.ai/api/v1
```

**Lỗi 1 — Cấu hình sai key chuẩn của Spring AI (sai tên property):**
Các key do Phương án C "tự đặt" **không tồn tại** trong Spring AI:
- Sai: `spring.ai.ollama.url` → **Đúng**: `spring.ai.ollama.base-url`
- Sai: `spring.ai.openai.url` → **Đúng**: `spring.ai.openai.base-url`
- Sai: `spring.ai.active-model-type` → không phải property hợp lệ của Spring AI (Spring AI không có key `active-model-type`; để chọn nhà cung cấp phải dùng cơ chế Profiles/`@Primary` hoặc property `spring.ai.model.chat` ở các phiên bản mới).

Timeout mặc định của Spring Boot là **fail-fast với binding nghiêm ngặt** (không có key "thoải mái") → các giá trị này bị bỏ qua im lặng, autoconfiguration không kích hoạt (vì thiếu `base-url`/`api-key` hợp lệ) → **ứng dụng khởi động thành công nhưng không kết nối được bất kỳ model nào**, hoặc lỗi khi gọi API.

**Lỗi 2 — Tự phát minh cơ chế switch, bỏ qua Spring Profiles:**
Phương án C không dùng Profiles mà đặt "biến cờ" `active-model-type`. Để cờ này có tác dụng, lập trình viên **bắt buộc phải viết code Java** (đọc property, cấu trúc `if/else` hoặc `@ConditionalOnProperty` tự chế) để chọn bean — **trực tiếp vi phạm yêu cầu: "chuyển đổi linh hoạt ... mà không cần sửa đổi bất kỳ dòng mã nguồn Java nào"**.

**Lỗi 3 — Thiếu các property bắt buộc và bảo mật kém:**
- Không có `api-key` (dù qua env var) cho OpenRouter → gọi cloud chắc chắn lỗi 401.
- Không có `chat.options.model` → không xác định model nào được gọi (mặc định không đúng yêu cầu `google/gemini-2.5-flash` / `qwen2.5-coder:7b`).
- Cấu hình mọi môi trường gộp chung 1 file → hạn chế đóng gói/bảo mật như Phương án A.

---

## 4. Quyết định cuối cùng

Chọn **Phương án B** vì nó vận hành đúng theo cơ chế Spring Profiles (profile-specific files + `spring.profiles.active`), tách bạch cấu hình từng môi trường (đóng gói), dễ bảo trì (thêm môi trường = thêm file), và kết hợp với `@Profile`/`@Primary` trên bean để đảm bảo chỉ có đúng 1 bean ChatModel trong context — không đụng đến mã nguồn Java.