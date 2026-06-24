Phân tích lỗi Clean Code
- Tên biến quá ngắn: f, out, r, l, t, p.
- Một hàm làm quá nhiều việc, vi phạm SRP.
- Không xử lý NumberFormatException.
- Không xử lý IOException an toàn.
- Hardcode logic trong cùng một phương thức.
- Đóng tài nguyên thủ công bằng close().
- Dùng System.out.println thay vì logging.
- Code khó đọc và khó bảo trì.
Vòng 1 - Robustness
Hãy refactor đoạn code sau theo hướng tăng độ ổn định.

Yêu cầu:
- Kiểm tra dữ liệu null hoặc rỗng.
- Xử lý IOException.
- Xử lý NumberFormatException.
- Nếu một dòng dữ liệu lỗi thì bỏ qua dòng đó và tiếp tục xử lý.
- Sử dụng try-with-resources.
- Không làm thay đổi nghiệp vụ hiện tại.
Vòng 2 - Clean Code & SRP
Tiếp tục cải tiến mã nguồn ở vòng trước.

Yêu cầu:
- Áp dụng nguyên tắc Single Responsibility Principle.
- Tách chức năng đọc file, xử lý dữ liệu và ghi file thành các phương thức hoặc lớp riêng.
- Đổi toàn bộ tên biến theo quy ước CamelCase.
- Tăng khả năng đọc hiểu và bảo trì mã nguồn.
- Giữ nguyên kết quả đầu ra.
Vòng 3 - Logging & Context Tuning
Tiếp tục cải tiến mã nguồn ở vòng trước.

Yêu cầu:
- Sử dụng Lombok @Slf4j.
- Thay thế System.out.println bằng log.info hoặc log.error.
- Loại bỏ giá trị hardcode.
- Truyền tham số động hoặc cấu hình từ bên ngoài.
- Mã nguồn phải đạt tiêu chuẩn doanh nghiệp.
Mã nguồn sau tối ưu
import lombok.extern.slf4j.Slf4j;

import java.io.*;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class ReportGenerator {

    public void generateReport(String inputFilePath,
                               String outputFilePath) {

        List<String> completedOrderIds = new ArrayList<>();
        double totalAmount = 0;

        try (BufferedReader reader =
                     new BufferedReader(
                             new FileReader(inputFilePath))) {

            String line;

            while ((line = reader.readLine()) != null) {

                try {

                    String[] parts = line.split(",");

                    if (parts.length < 3) {
                        continue;
                    }

                    String orderId = parts[0];
                    double amount =
                            Double.parseDouble(parts[1]);
                    String status = parts[2];

                    if ("COMPLETED".equals(status)
                            && amount > 100) {

                        totalAmount += amount;
                        completedOrderIds.add(orderId);
                    }

                } catch (NumberFormatException e) {
                    log.warn("Bỏ qua dòng lỗi: {}", line);
                }
            }

            writeReport(
                    outputFilePath,
                    totalAmount,
                    completedOrderIds);

            log.info("Hoàn thành xử lý file {}",
                    inputFilePath);

        } catch (IOException e) {
            log.error("Lỗi đọc file", e);
        }
    }

    private void writeReport(String outputFilePath,
                             double totalAmount,
                             List<String> orderIds)
            throws IOException {

        try (PrintWriter writer =
                     new PrintWriter(
                             new FileWriter(outputFilePath))) {

            writer.println("Total: " + totalAmount);

            for (String orderId : orderIds) {
                writer.println("Order ID: " + orderId);
            }
        }
    }
}