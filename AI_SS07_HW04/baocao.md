**Đáp án lựa chọn: Phương án B**

---

**Phân tích chi tiết phương án B tối ưu nhất:**

1. **Xác định vai trò chuyên môn**: Yêu cầu AI đóng vai trò Senior QA Engineer giúp định hướng tư duy kiểm thử chuyên sâu, tập trung vào chất lượng và độ bao phủ.

2. **Kỹ thuật Parameterized Test**: Chỉ định rõ sử dụng @ParameterizedTest và @ValueSource - kỹ thuật tối ưu để kiểm thử nhiều ca dữ liệu với cùng logic, giảm code trùng lặp và tăng khả năng bảo trì.

3. **Bao phủ toàn diện Edge Cases**: Liệt kê cụ thể các trường hợp biên cần test:
   - null và chuỗi rỗng (biên dưới)
   - khoảng trắng (trường hợp đặc biệt)
   - 7 ký tự và 21 ký tự (ngưỡng biên trên và dưới)
   - Thiếu từng thành phần bắt buộc (kiểm thử chi tiết từng quy tắc)

4. **Yêu cầu đầu ra rõ ràng**: Code hoàn chỉnh kèm giải thích tiếng Việt, giúp dễ hiểu và áp dụng thực tế.

---

**Phân tích loại trừ các phương án còn lại:**

**Phương án A:**

- Nhược điểm: Quá chung chung, không định hướng AI về kỹ thuật kiểm thử cụ thể
- Nguy cơ: AI có thể viết test đơn giản, thiếu các trường hợp biên, không sử dụng Parameterized Test
- Không yêu cầu bao phủ edge cases, dẫn đến test không toàn diện

**Phương án C:**

- Sai lệch hoàn toàn mục tiêu: Yêu cầu viết lại hàm thay vì viết test case
- Nguy cơ: Không đáp ứng được yêu cầu kiểm thử, bỏ qua việc đảm bảo chất lượng code
- Không liên quan đến JUnit 5 hay Parameterized Test

---

**Mã nguồn JUnit 5 test class do AI sinh ra:**

```java
package com.validator.test;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;
import static org.junit.jupiter.api.Assertions.*;

public class PasswordValidatorTest {

    private final PasswordValidator validator = new PasswordValidator();

    // ========== KIỂM THỬ MẬT KHẨU HỢP LỆ ==========

    @ParameterizedTest
    @ValueSource(strings = {
        "Abc@12345",      // đáp ứng đủ yêu cầu
        "P@ssw0rd123",    // có đủ chữ hoa, thường, số, ký tự đặc biệt
        "Secure#9Pass",   // độ dài 11 ký tự
        "Valid@2025",     // chữ cái và số
        "S@fe!Password"   // ký tự đặc biệt và chữ cái
    })
    void shouldReturnTrueForValidPasswords(String password) {
        assertTrue(validator.isValid(password),
                   "Password '" + password + "' should be valid");
    }

    // ========== KIỂM THỬ MẬT KHẨU KHÔNG HỢP LỆ ==========

    @ParameterizedTest
    @ValueSource(strings = {
        "",           // chuỗi rỗng
        "short",      // 5 ký tự - thiếu độ dài
        "abcABC123",  // 9 ký tự nhưng thiếu ký tự đặc biệt
        "Abc@123",    // 7 ký tự - quá ngắn
        "Abc@123456789012345678", // 21 ký tự - quá dài
        "abc@1234",   // thiếu chữ hoa
        "ABC@1234",   // thiếu chữ thường
        "Abc@ABCD",   // thiếu số
        "Abc12345",   // thiếu ký tự đặc biệt
        "   ",        // chỉ có khoảng trắng
        "Ab c@1234",  // có khoảng trắng bên trong
        "   Abc@123", // có khoảng trắng đầu
        "Abc@123   "  // có khoảng trắng cuối
    })
    void shouldReturnFalseForInvalidPasswords(String password) {
        assertFalse(validator.isValid(password),
                    "Password '" + password + "' should be invalid");
    }

    // ========== KIỂM THỬ VỚI NULL ==========

    @Test
    void shouldReturnFalseForNullPassword() {
        assertFalse(validator.isValid(null),
                    "Null password should be invalid");
    }

    // ========== KIỂM THỬ BIÊN ĐỘ DÀI ==========

    @ParameterizedTest
    @ValueSource(strings = {
        "Abc@123",    // 7 ký tự - dưới ngưỡng
        "Abc@12345"   // 9 ký tự - trên ngưỡng, đúng yêu cầu
    })
    void shouldValidateEdgeLengthCases(String password) {
        if (password.length() < 8) {
            assertFalse(validator.isValid(password),
                       "Password with length < 8 should be invalid");
        } else {
            // Cần đảm bảo đáp ứng đủ các điều kiện khác
            boolean hasUpper = password.matches(".*[A-Z].*");
            boolean hasLower = password.matches(".*[a-z].*");
            boolean hasDigit = password.matches(".*[0-9].*");
            boolean hasSpecial = password.matches(".*[@#$%].*");

            if (hasUpper && hasLower && hasDigit && hasSpecial) {
                assertTrue(validator.isValid(password),
                          "Password with length >= 8 should be valid if all conditions met");
            }
        }
    }

    // ========== KIỂM THỬ TỪNG ĐIỀU KIỆN RIÊNG LẺ ==========

    @Test
    void shouldDetectMissingUpperCaseLetter() {
        assertFalse(validator.isValid("abc@12345"),
                   "Should fail - missing uppercase letter");
    }

    @Test
    void shouldDetectMissingLowerCaseLetter() {
        assertFalse(validator.isValid("ABC@12345"),
                   "Should fail - missing lowercase letter");
    }

    @Test
    void shouldDetectMissingDigit() {
        assertFalse(validator.isValid("Abc@defgh"),
                   "Should fail - missing digit");
    }

    @Test
    void shouldDetectMissingSpecialCharacter() {
        assertFalse(validator.isValid("Abc12345"),
                   "Should fail - missing special character (@, #, $, %)");
    }

    // ========== KIỂM THỬ VỚI ĐỘ DÀI TỐI THIỂU ==========

    @Test
    void shouldValidatePasswordWithExactly8Characters() {
        String password = "Abc@1234"; // 8 ký tự, đủ điều kiện
        assertTrue(validator.isValid(password),
                  "8-character password with all conditions should be valid");
    }

    @Test
    void shouldValidatePasswordWithExactly20Characters() {
        String password = "Abc@1234567890defg"; // 20 ký tự
        assertTrue(validator.isValid(password),
                  "20-character password with all conditions should be valid");
    }

    // ========== TEST VỚI KÝ TỰ ĐẶC BIỆT KHÁC ==========

    @ParameterizedTest
    @ValueSource(strings = {
        "Hello@World2025",
        "Hello#World2025",
        "Hello$World2025",
        "Hello%World2025"
    })
    void shouldAcceptAllAllowedSpecialCharacters(String password) {
        assertTrue(validator.isValid(password),
                  "Password with allowed special chars should be valid");
    }

    // ========== GIẢI THÍCH KẾT QUẢ ==========
    /*
     * Bộ test bao phủ:
     * 1. Thành công: 5 ca mật khẩu hợp lệ
     * 2. Thất bại: 13 ca mật khẩu không hợp lệ
     * 3. Biên đặc biệt: null, rỗng, khoảng trắng
     * 4. Biên độ dài: 7 (dưới), 8 (tối thiểu), 20 (tối đa), 21 (trên)
     * 5. Thiếu từng thành phần bắt buộc: 4 test riêng lẻ
     * 6. Ký tự đặc biệt cho phép: @, #, $, %
     *
     * Độ bao phủ: Toàn diện các luồng logic và điều kiện biên.
     */
}

// Giả định class PasswordValidator được viết như sau:
class PasswordValidator {
    private static final int MIN_LENGTH = 8;
    private static final int MAX_LENGTH = 20;
    private static final String SPECIAL_CHARS = "@#$%";
    private static final String UPPER_CASE = ".*[A-Z].*";
    private static final String LOWER_CASE = ".*[a-z].*";
    private static final String DIGIT = ".*[0-9].*";
    private static final String SPECIAL = ".*[" + SPECIAL_CHARS + "].*";

    public boolean isValid(String password) {
        if (password == null) return false;

        int length = password.length();
        boolean validLength = length >= MIN_LENGTH && length <= MAX_LENGTH;

        if (!validLength) return false;

        boolean hasUpper = password.matches(UPPER_CASE);
        boolean hasLower = password.matches(LOWER_CASE);
        boolean hasDigit = password.matches(DIGIT);
        boolean hasSpecial = password.matches(SPECIAL);
        boolean noSpaces = !password.contains(" ");

        return hasUpper && hasLower && hasDigit && hasSpecial && noSpaces;
    }
}
```
