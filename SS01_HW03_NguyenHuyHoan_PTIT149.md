1. Prompt mới được thiết kế (Tối ưu nghiệp vụ biên)
   Prompt: > "Bạn là một chuyên gia Kiểm thử dữ liệu (QA/Tester) và Backend Developer. Hãy kiểm tra hàm calculateVAT trong đoạn code Java dưới đây.

Bối cảnh & Rủi ro: Hiện tại hàm này đang tính thuế VAT (10%) bằng cách lấy amount \* 0.1. Tuy nhiên, hệ thống sẽ gặp lỗi logic nghiêm trọng nếu giá trị hóa đơn đầu vào là số âm hoặc bằng 0 (amount <= 0), vì giá trị hóa đơn không thể nhỏ hơn hoặc bằng không trong thực tế.

Yêu cầu: > 1. Hãy chỉnh sửa lại đoạn code Java này để chặn lỗi trên bằng cách kiểm tra dữ liệu đầu vào (Validation). Nếu amount <= 0, hãy ném ra một ngoại lệ IllegalArgumentException kèm thông báo lỗi rõ ràng. 2. Đảm bảo code viết tường minh, sạch sẽ và tuân thủ chuẩn Java."

Java
public class TaxCalculator {
public static double calculateVAT(double amount) {
return amount \* 0.1;
}
} 2. Đoạn code Java đã được sửa đổi (AI Generated)
Java
public class TaxCalculator {
public static double calculateVAT(double amount) {
// Kiểm tra điều kiện biên: hóa đơn phải lớn hơn 0
if (amount <= 0) {
throw new IllegalArgumentException("Giá trị hóa đơn (amount) phải lớn hơn 0.");
}

        // Tính toán VAT 10% sau khi dữ liệu đã hợp lệ
        return amount * 0.1;
    }

}
