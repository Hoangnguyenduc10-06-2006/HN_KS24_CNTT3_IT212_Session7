**Phần phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu:**

1. Tên biến không rõ ràng: f, out, l, p, amt, t, list - gây khó hiểu về mục đích
2. Vi phạm SRP: Lớp vừa đọc file, phân tích dữ liệu, tính toán, ghi file và log - đảm nhận quá nhiều trách nhiệm
3. Hardcode: Tên file, thông điệp log, ký tự phân cách được cứng hóa
4. Xử lý ngoại lệ kém: Không kiểm tra null, thiếu catch cụ thể, không xử lý lỗi khi parse số
5. Thiếu logging: System.out.println() không ghi vết, khó theo dõi lỗi
6. Đóng resource không an toàn: Không dùng try-with-resources, có thể gây rò rỉ
7. Magic string: "COMPLETED", "," được dùng trực tiếp không định nghĩa hằng số
8. Thiếu khả năng mở rộng: Logic cố định, khó thay đổi điều kiện lọc hay định dạng đầu ra

---

**Chi tiết nội dung 3 lượt Prompt cải tiến:**

**Vòng 1 - Robustness (Prompt tăng cường độ bền vững):**

```
Vai trò: Bạn là chuyên gia về Robustness và Exception Handling trong Java.

Ngữ cảnh: Tôi có mã nguồn ReportGenerator cũ đang có nhiều rủi ro về lỗi runtime. Hãy refactor đoạn code để tăng cường độ bền vững.

Yêu cầu cụ thể:
1. Bổ sung kiểm tra null và rỗng cho tất cả tham số đầu vào (đường dẫn file, dữ liệu dòng)
2. Xử lý ngoại lệ an toàn: IOException, NumberFormatException, FileNotFoundException
3. Sử dụng try-with-resources để tự động đóng resource
4. Khi gặp dòng dữ liệu không parse được (sai định dạng, số không hợp lệ), ghi log cảnh báo và bỏ qua dòng đó, không làm sập chương trình
5. Đảm bảo nếu file đầu vào rỗng hoặc không tồn tại, chương trình báo lỗi rõ ràng và không ném exception không kiểm soát

Hãy viết lại mã nguồn với các cải tiến về robustness, vẫn giữ nguyên cấu trúc một class duy nhất.
```

**Vòng 2 - Clean Code & SRP (Prompt tái cấu trúc):**

```
Vai trò: Bạn là chuyên gia Clean Code và thiết kế phần mềm.

Ngữ cảnh: Tiếp tục với lớp ReportGenerator đã được cải tiến về robustness ở vòng 1. Đoạn mã vẫn vi phạm SRP và các nguyên tắc Clean Code.

Yêu cầu refactor sâu hơn:
1. Áp dụng SRP: Tách lớp ReportGenerator thành các thành phần riêng biệt:
   - FileReaderService: Chịu trách nhiệm đọc file và parse dữ liệu thô
   - OrderProcessor: Chịu trách nhiệm lọc và tính toán dữ liệu đơn hàng hợp lệ
   - ReportWriter: Chịu trách nhiệm ghi báo cáo ra file đầu ra
   - ReportGenerator: Điều phối các thành phần trên (Facade)

2. Đổi tên biến rõ nghĩa theo quy ước CamelCase:
   - f -> inputFilePath
   - out -> outputFilePath
   - l -> line
   - p -> parts
   - amt -> amount
   - t -> totalAmount
   - list -> validOrderIds

3. Thay thế hardcode bằng hằng số hoặc tham số hóa:
   - "COMPLETED" -> STATUS_COMPLETED
   - "," -> CSV_DELIMITER
   - Ngưỡng amount > 100 -> THRESHOLD_AMOUNT

4. Đảm bảo mỗi phương thức chỉ làm một việc duy nhất và có tên rõ ràng

Hãy viết lại toàn bộ mã nguồn với cấu trúc đã tách lớp và tuân thủ Clean Code.
```

**Vòng 3 - Logging & Context Tuning (Prompt tích hợp logging và cấu hình):**

```
Vai trò: Bạn là chuyên gia về Logging và Cấu hình doanh nghiệp.

Ngữ cảnh: Lớp ReportGenerator đã được refactor theo SRP và Clean Code. Cần tích hợp logging chuyên nghiệp và linh hoạt hóa tham số.

Yêu cầu hoàn thiện:
1. Tích hợp Lombok và sử dụng @Slf4j để logging:
   - Thay thế System.out.println() bằng log.info(), log.warn(), log.error()
   - Log chi tiết số lượng dòng xử lý thành công, tổng tiền tính được

2. Trích xuất các tham số hardcode ra ngoài:
   - Tạo class Configuration để quản lý tham số: STATUS_COMPLETED, CSV_DELIMITER, THRESHOLD_AMOUNT
   - Cho phép truyền cấu hình động qua constructor hoặc setter

3. Bổ sung phương thức main() mẫu để minh họa cách sử dụng

4. Thêm annotation @Slf4j cho tất cả các class cần logging

Hãy đưa ra mã nguồn hoàn chỉnh, bao gồm cấu trúc package, các class, và file cấu hình.
```

---

**Mã nguồn Java hoàn chỉnh sau tối ưu do AI sinh ra:**

```java
package com.report.generator;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import java.io.*;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class ReportGenerator {
    private final FileReaderService fileReaderService;
    private final OrderProcessor orderProcessor;
    private final ReportWriter reportWriter;
    private final Configuration configuration;

    public ReportGenerator(Configuration configuration) {
        this.configuration = configuration;
        this.fileReaderService = new FileReaderService();
        this.orderProcessor = new OrderProcessor(configuration);
        this.reportWriter = new ReportWriter(configuration);
    }

    public void generateReport(String inputFilePath, String outputFilePath) {
        log.info("Starting report generation from: {}", inputFilePath);

        try {
            List<RawOrderData> rawDataList = fileReaderService.readFile(inputFilePath);
            log.info("Read {} records from input file", rawDataList.size());

            OrderSummary summary = orderProcessor.processOrders(rawDataList);
            log.info("Processed orders: {} valid, total amount: {}",
                     summary.getOrderIds().size(), summary.getTotalAmount());

            reportWriter.writeReport(outputFilePath, summary);
            log.info("Report successfully generated at: {}", outputFilePath);

        } catch (IOException e) {
            log.error("Failed to generate report from file: {}", inputFilePath, e);
            throw new ReportGenerationException("Cannot generate report: " + e.getMessage(), e);
        }
    }

    public static void main(String[] args) {
        Configuration config = new Configuration("COMPLETED", ",", 100.0);
        ReportGenerator generator = new ReportGenerator(config);

        if (args.length >= 2) {
            generator.generateReport(args[0], args[1]);
        } else {
            log.error("Usage: ReportGenerator <inputFile> <outputFile>");
        }
    }
}

@Slf4j
class FileReaderService {
    public List<RawOrderData> readFile(String inputFilePath) throws IOException {
        if (inputFilePath == null || inputFilePath.trim().isEmpty()) {
            throw new IllegalArgumentException("Input file path cannot be null or empty");
        }

        List<RawOrderData> rawDataList = new ArrayList<>();
        int lineNumber = 0;

        try (BufferedReader reader = new BufferedReader(new FileReader(inputFilePath))) {
            String line;
            while ((line = reader.readLine()) != null) {
                lineNumber++;
                String[] parts = line.split(",");

                if (parts.length >= 3) {
                    try {
                        String orderId = parts[0].trim();
                        double amount = Double.parseDouble(parts[1].trim());
                        String status = parts[2].trim();

                        if (!orderId.isEmpty()) {
                            rawDataList.add(new RawOrderData(orderId, amount, status));
                        } else {
                            log.warn("Line {}: Skipped - empty order ID", lineNumber);
                        }
                    } catch (NumberFormatException e) {
                        log.warn("Line {}: Skipped - invalid amount format: {}", lineNumber, parts[1], e);
                    }
                } else {
                    log.warn("Line {}: Skipped - invalid format, expected 3 fields but got {}",
                             lineNumber, parts.length);
                }
            }
        } catch (FileNotFoundException e) {
            log.error("Input file not found: {}", inputFilePath);
            throw e;
        }

        log.info("Successfully read {} lines, valid records: {}", lineNumber, rawDataList.size());
        return rawDataList;
    }
}

@Slf4j
class OrderProcessor {
    private final Configuration configuration;

    public OrderProcessor(Configuration configuration) {
        this.configuration = configuration;
    }

    public OrderSummary processOrders(List<RawOrderData> rawDataList) {
        double totalAmount = 0.0;
        List<String> validOrderIds = new ArrayList<>();

        for (RawOrderData order : rawDataList) {
            if (configuration.getCompletedStatus().equals(order.getStatus())
                && order.getAmount() > configuration.getThresholdAmount()) {
                totalAmount += order.getAmount();
                validOrderIds.add(order.getOrderId());
                log.debug("Valid order: {}, amount: {}", order.getOrderId(), order.getAmount());
            }
        }

        return new OrderSummary(totalAmount, validOrderIds);
    }
}

@Slf4j
class ReportWriter {
    private final Configuration configuration;

    public ReportWriter(Configuration configuration) {
        this.configuration = configuration;
    }

    public void writeReport(String outputFilePath, OrderSummary summary) throws IOException {
        if (outputFilePath == null || outputFilePath.trim().isEmpty()) {
            throw new IllegalArgumentException("Output file path cannot be null or empty");
        }

        try (PrintWriter writer = new PrintWriter(new FileWriter(outputFilePath))) {
            writer.println("Total Amount: " + summary.getTotalAmount());
            writer.println("Total Orders: " + summary.getOrderIds().size());
            writer.println("Order IDs:");

            for (String orderId : summary.getOrderIds()) {
                writer.println("  - " + orderId);
            }

            log.info("Wrote report with {} orders to {}", summary.getOrderIds().size(), outputFilePath);
        }
    }
}

@Data
@AllArgsConstructor
@NoArgsConstructor
class RawOrderData {
    private String orderId;
    private double amount;
    private String status;
}

@Data
@AllArgsConstructor
class OrderSummary {
    private double totalAmount;
    private List<String> orderIds;
}

@Data
@AllArgsConstructor
class Configuration {
    private String completedStatus;
    private String csvDelimiter;
    private double thresholdAmount;
}

class ReportGenerationException extends RuntimeException {
    public ReportGenerationException(String message, Throwable cause) {
        super(message, cause);
    }
}
```
