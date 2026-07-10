# BÀI 5: Thiết kế Cổng Kiểm toán đối soát giao dịch (Reconciliation System)

## 1. Ý đồ thiết kế quy trình đối soát giao dịch

Với vai trò là Kỹ sư hệ thống (System Designer), tôi thiết kế chuỗi 3 bước tương tác (Refinement Chain) để dẫn dắt AI xây dựng hệ thống Đối soát (Reconciliation) theo chuẩn tư duy từ tổng thể kiến trúc đến chi tiết mã nguồn:
- **Bước 1 (Architecture & Trade-offs):** Bắt AI phải tư duy ở cấp độ hệ thống trước khi gõ code. Việc yêu cầu so sánh In-memory và Database Join với khối lượng 5 triệu giao dịch giúp xác định giới hạn phần cứng (RAM) và định hình giải pháp phân mảnh (chunking) hoặc xử lý theo lô.
- **Bước 2 (Domain Complexity - What-if):** Đưa ra bài toán thực tế cực kỳ phổ biến trong Fintech: lệch múi giờ. Việc ép AI dùng `ZonedDateTime` để chuẩn hóa về UTC giúp loại bỏ hoàn toàn các lỗi sai lệch do môi trường máy chủ.
- **Bước 3 (Implementation & CoT):** Sau khi đã chốt được rủi ro kiến trúc và rủi ro thời gian, mới yêu cầu AI sinh mã nguồn với kỹ thuật suy nghĩ từng bước (CoT - Chain of Thought). Lúc này, mã nguồn sinh ra sẽ giải quyết tận gốc các bài toán ở bước 1 và 2.

---

## 2. Các Prompt Thiết kế và Minh chứng chạy thực tế (AI Log)

Dưới đây là nội dung 3 lượt Prompt tôi gửi cho AI và log phản hồi trực tiếp của AI cho từng lượt:

### LƯỢT 1: TƯ VẤN GIẢI PHÁP ĐỐI SOÁT

**[Prompt Bước 1]**
> Hãy đóng vai trò là Kiến trúc sư Phần mềm (Software Architect). Tôi đang thiết kế hệ thống Đối soát giao dịch (Reconciliation) giữa Core Banking và thẻ Visa. Mỗi ngày có khoảng 5 triệu giao dịch. Hãy so sánh cho tôi 2 phương án: 
> 1. In-memory: Nạp 2 danh sách giao dịch vào Java Collection để đối soát trong RAM.
> 2. Database-level: Lưu cả 2 tệp vào cơ sở dữ liệu và dùng câu lệnh SQL JOIN để đối soát.
> 
> Yêu cầu: Lập bảng so sánh 3 tiêu chí: Hiệu năng (Performance), Mức tiêu thụ RAM (Memory Footprint) và Khả năng mở rộng (Scalability). Rút ra kết luận.

**[AI Response Lượt 1]**
Chào bạn, với tư cách là Software Architect, đối với khối lượng 5 triệu giao dịch (tương đương khoảng 1-2GB dữ liệu thô mỗi bên), đây là phân tích của tôi:

| Tiêu chí | Phương án 1: In-memory (Java Collection) | Phương án 2: Database-level (SQL JOIN) |
| :--- | :--- | :--- |
| **Mức tiêu thụ RAM** | **Rất cao.** Nạp 10 triệu object (5M x 2) vào Heap memory có thể ngốn 4-8GB RAM. Dễ dẫn đến rủi ro `OutOfMemoryError` và áp lực lớn lên Garbage Collector (GC). | **Rất thấp.** Hệ quản trị CSDL sẽ tự động quản lý bộ đệm và sử dụng ổ cứng (Disk I/O) khi cần thiết. RAM ứng dụng Java gần như không bị ảnh hưởng. |
| **Hiệu năng (Performance)** | **Rất nhanh (nếu đủ RAM).** Việc lookup dữ liệu bằng `HashMap` (O(1)) trong bộ nhớ diễn ra với tốc độ mili-giây. Tuy nhiên, thời gian để parse file vào RAM khá lâu. | **Chậm hơn (Phụ thuộc I/O).** Mất thời gian Insert/Bulk Insert dữ liệu vào bảng tạm (Temp table). Tốc độ JOIN phụ thuộc vào việc đánh Index có chuẩn hay không. |
| **Khả năng mở rộng** | **Kém.** Nếu số lượng tăng lên 10 triệu hoặc 50 triệu, phương pháp này sẽ phá vỡ giới hạn dọc (Vertical Scaling) của máy chủ JVM. | **Rất tốt.** Cơ sở dữ liệu dễ dàng xử lý hàng chục triệu dòng. Hỗ trợ tốt nếu nâng cấp lên các hệ thống phân tán (Sharding, Data Warehouse). |

**Kết luận:** Với 5 triệu giao dịch, **Phương án 2 (Database-level) là lựa chọn an toàn và tối ưu nhất**. Tuy nhiên, nếu bắt buộc phải dùng Phương án 1 (In-memory), chúng ta không được nạp toàn bộ một lúc mà phải sử dụng kỹ thuật xử lý theo lô nhỏ (Batch Chunking / Streaming API) kết hợp với HashMap để lookup.

---

### LƯỢT 2: PHÂN TÍCH KỊCH BẢN LỆCH MÚI GIỜ (WHAT-IF)

**[Prompt Bước 2]**
> Chuyện gì xảy ra nếu hệ thống Core Banking ghi nhận thời gian giao dịch theo múi giờ Việt Nam (GMT+7), trong khi đối tác Visa ghi nhận theo múi giờ quốc tế (GMT+0)? Nếu cứ để nguyên mà so sánh ngày tháng thì sẽ dẫn đến sai lệch đối soát (discrepancy). 
> Hãy đề xuất cách giải quyết vấn đề này bằng Java 8 Date Time API, cụ thể là sử dụng `ZonedDateTime` để chuẩn hóa thời gian về cùng một múi giờ chuẩn (UTC) trước khi thực hiện đối soát.

**[AI Response Lượt 2]**
**Vấn đề:** Nếu một giao dịch xảy ra lúc `01:00 AM ngày 02/10` tại London (GMT+0), Core Banking ở Việt Nam sẽ ghi nhận nó là `08:00 AM ngày 02/10` (GMT+7). Nếu so sánh chuỗi (String) hoặc `LocalDateTime` thuần túy, thuật toán sẽ báo hai giao dịch này bị lệch thời gian, dẫn tới báo cáo đối soát thất bại toàn hệ thống.

**Đề xuất giải quyết bằng Java 8 ZonedDateTime:**
Cách duy nhất và an toàn tuyệt đối là quy đổi tất cả mốc thời gian về mốc `UTC (Zulu time)` làm chuẩn chung trước khi đối chiếu.

*Thuật toán chuẩn hóa:*
1. Parse chuỗi thời gian của Core Banking thành `LocalDateTime`, sau đó gắn múi giờ `ZoneId.of("Asia/Ho_Chi_Minh")` vào để tạo thành `ZonedDateTime`.
2. Gắn múi giờ `ZoneId.of("UTC")` cho thời gian của Visa.
3. Sử dụng phương thức `.withZoneSameInstant(ZoneOffset.UTC)` để ép kiểu mốc thời gian của Core Banking về chuẩn UTC.
4. Cuối cùng, thực hiện phép so sánh `isEqual()`.

Ví dụ mã giả:
```java
ZonedDateTime coreTime = LocalDateTime.parse(coreDateStr).atZone(ZoneId.of("Asia/Ho_Chi_Minh"));
ZonedDateTime visaTime = LocalDateTime.parse(visaDateStr).atZone(ZoneOffset.UTC);

// Chuyển đổi coreTime về UTC để so sánh
ZonedDateTime normalizedCoreTime = coreTime.withZoneSameInstant(ZoneOffset.UTC);

if (!normalizedCoreTime.isEqual(visaTime)) {
    // Báo lỗi lệch thời gian
}
```

---

### LƯỢT 3: SINH MÃ NGUỒN ĐỐI SOÁT CÓ SUY LUẬN (CoT)

**[Prompt Bước 3]**
> Hãy đóng vai trò là Senior Backend Developer. Vận dụng kiến thức từ 2 bước trên, hãy áp dụng cấu trúc Suy nghĩ từng bước (CoT) để viết mã nguồn Java Spring Boot cho `ReconciliationService` với phương thức `public void reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns)`. 
> 
> **Ràng buộc:**
> 1. Chuẩn hóa tất cả thời gian về UTC (như bước 2).
> 2. Chuyển đổi `partnerTxns` thành một `Map` để tìm kiếm tốc độ cao theo ID.
> 3. Nếu số tiền (amount) hoặc trạng thái (status) hoặc thời gian bị lệch, hãy tạo một bản ghi `ReconciliationError` lưu vào danh sách lỗi và dùng `@Slf4j` ghi log cảnh báo chi tiết.

**[AI Response Lượt 3]**
Chào bạn, dưới đây là luồng suy luận và mã nguồn hoàn chỉnh cho `ReconciliationService`.

**Luồng suy luận (Chain of Thought - CoT):**
1. **Tiền xử lý (Pre-processing):** `partnerTxns` là một `List`. Việc tìm kiếm ID trong `List` tốn `O(N)` thời gian, lồng 2 vòng lặp sẽ là `O(N^2)`, cực kỳ chậm với danh sách lớn. Tôi sẽ chuyển `partnerTxns` thành `HashMap<String, Transaction>` với Key là `transactionId`. Độ phức tạp giảm xuống `O(1)`.
2. **Quét dữ liệu (Iteration):** Duyệt qua từng giao dịch `coreTxn` trong danh sách Core Banking. Dùng ID của `coreTxn` để tra cứu trong `HashMap` của đối tác.
3. **Phân nhánh đối soát (Branching):**
   - *Luồng 1 (Lệch ID):* Nếu không tìm thấy ID trong Map, đánh dấu là "Giao dịch thiếu bên đối tác".
   - *Luồng 2 (So sánh chi tiết):* Nếu tìm thấy, thực hiện chuẩn hóa múi giờ cả 2 giao dịch về `UTC`. Sau đó so sánh `amount`, `status` và `thời gian chuẩn hóa`.
   - *Luồng 3 (Ghi nhận):* Nếu có bất kỳ sự sai lệch nào, tạo đối tượng `ReconciliationError` đưa vào danh sách tổng kết và văng log cảnh báo.

**Mã nguồn Java (Spring Boot):**

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.time.ZoneId;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

@Slf4j
@Service
public class ReconciliationService {

    private static final ZoneId CORE_BANKING_ZONE = ZoneId.of("Asia/Ho_Chi_Minh");

    public void reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns) {
        log.info("Bắt đầu đối soát. Giao dịch Core: {}, Giao dịch Đối tác: {}", coreTxns.size(), partnerTxns.size());
        
        List<ReconciliationError> errorRecords = new ArrayList<>();

        // Bước 1: Chuyển list đối tác thành HashMap để tra cứu O(1)
        Map<String, Transaction> partnerMap = partnerTxns.stream()
                .collect(Collectors.toMap(Transaction::getId, txn -> txn, (existing, replacement) -> existing));

        // Bước 2: Duyệt từng giao dịch Core để đối soát
        for (Transaction coreTxn : coreTxns) {
            Transaction partnerTxn = partnerMap.get(coreTxn.getId());

            if (partnerTxn == null) {
                // Rủi ro: Có bên Core nhưng đối tác không có (Missing Transaction)
                log.warn("Lệch dữ liệu: Giao dịch ID [{}] tồn tại ở Core nhưng không có phía Đối tác.", coreTxn.getId());
                errorRecords.add(new ReconciliationError(coreTxn.getId(), "MISSING_IN_PARTNER"));
                continue;
            }

            // Bước 3: Chuẩn hóa toàn bộ thời gian về múi giờ UTC (What-if Timezone)
            ZonedDateTime coreUtcTime = coreTxn.getTransactionDate()
                    .atZone(CORE_BANKING_ZONE)
                    .withZoneSameInstant(ZoneOffset.UTC);
                    
            ZonedDateTime partnerUtcTime = partnerTxn.getTransactionDate()
                    .atZone(ZoneOffset.UTC);

            // Bước 4: Khớp lệnh (Matching logic)
            boolean isAmountMatch = Double.compare(coreTxn.getAmount(), partnerTxn.getAmount()) == 0;
            boolean isStatusMatch = coreTxn.getStatus().equals(partnerTxn.getStatus());
            boolean isTimeMatch = coreUtcTime.isEqual(partnerUtcTime);

            if (!isAmountMatch || !isStatusMatch || !isTimeMatch) {
                log.error("Lệch dữ liệu tại ID [{}]. Lệch tiền: {}, Lệch trạng thái: {}, Lệch giờ: {}", 
                          coreTxn.getId(), !isAmountMatch, !isStatusMatch, !isTimeMatch);
                
                errorRecords.add(new ReconciliationError(coreTxn.getId(), "DATA_DISCREPANCY"));
            }
        }

        // Tổng kết
        log.info("Hoàn tất đối soát. Phát hiện {} giao dịch bị lệch hoặc bất thường.", errorRecords.size());
        
        // TODO: Lưu errorRecords vào Database để vận hành viên (Operation Team) xử lý thủ công
    }
}

// Các class DTO / Stub để code compile
class Transaction {
    private String id;
    private double amount;
    private String status;
    private java.time.LocalDateTime transactionDate;

    public String getId() { return id; }
    public double getAmount() { return amount; }
    public String getStatus() { return status; }
    public java.time.LocalDateTime getTransactionDate() { return transactionDate; }
}

class ReconciliationError {
    private String transactionId;
    private String errorType;

    public ReconciliationError(String transactionId, String errorType) {
        this.transactionId = transactionId;
        this.errorType = errorType;
    }
}
```
