## **1\. Ý đồ thiết kế quy trình giải mã và kiểm thử lỗi**

**Khi thiết kế module giải mã cho hệ thống tài chính, an toàn bảo mật và tính toàn vẹn dữ liệu là hai yếu tố được đặt lên hàng đầu. Ý đồ thiết kế quy trình này tập trung vào 3 trụ cột chính:**

* **Bảo mật tuyệt đối (Zero Leakage): Khi xảy ra lỗi giải mã (sai khóa, chuỗi rác), các ngoại lệ gốc như `BadPaddingException` hay `InvalidKeyException` thường chứa các thông tin dấu vết chi tiết. Nếu ghi log toàn bộ hoặc ném trực tiếp ra ngoài, hệ thống có nguy cơ bị tấn công dò tìm thông tin (Side-channel attack / Information Disclosure). Vì vậy, toàn bộ ngoại lệ kỹ thuật phải được bọc lại thành `DecryptionException` với thông báo chung chung cho client, đồng thời log nội bộ chỉ ghi nhận mã lỗi hoặc lý do kỹ thuật sơ lược, tuyệt đối không ghi vết chuỗi mật khẩu thô hoặc khóa bí mật.**  
* **Sử dụng chuẩn mã hóa mạnh (AES/GCM/NoPadding): Thay vì sử dụng chế độ `AES/ECB` lỗi thời và thiếu an toàn, quy trình định hướng sử dụng mã hóa đối xứng AES kết hợp chế độ dòng GCM (Galois/Counter Mode) hoặc ít nhất là CBC có kèm vector khởi tạo (IV). Ở đây, để giữ tính đơn giản nhưng an toàn cho việc truyền chuỗi cấu hình cố định, ta hướng tới một cấu trúc chuẩn hóa có bọc IV trong chuỗi mã hóa (ví dụ: `IV + Khối mã hóa` được encode Base64).**  
* **Kiểm thử hộp đen toàn diện (Matrix Boundary Testing): Thiết kế bộ test case JUnit 5 sử dụng kỹ thuật phân tách kịch bản "What-if" để quét sạch mọi lỗ hổng đầu vào: từ dữ liệu rỗng, dữ liệu null, cho đến dữ liệu bị thay đổi cấu trúc ký tự ngẫu nhiên nhằm phá hoại bộ giải mã.**

## **2\. Nội dung Prompt gửi AI (Tích hợp kịch bản What-if nâng cao)**

**Dưới đây là prompt tối ưu cấu trúc doanh nghiệp được thiết kế để gửi cho AI nhằm tạo ra mã nguồn đáp ứng toàn bộ các tiêu chí trên:**

**Plaintext**

**\[Vai trò\]**

**Bạn là một chuyên gia Kiến trúc Bảo mật Hệ thống (Cybersecurity Architect) kiêm lập trình viên Senior Java Core. Nhiệm vụ của bạn là thiết kế một module giải mã mật khẩu cấu hình cho ứng dụng tài chính.**

**\[Ngữ cảnh & Công nghệ\]**

**Hệ thống cần giải mã chuỗi mật khẩu Database đã được mã hóa bằng thuật toán AES.** 

**\- Phiên bản ngôn ngữ: Java 17\.**

**\- Thư viện sử dụng: Thư viện bảo mật mặc định tích hợp sẵn của JDK (javax.crypto, java.security). Không sử dụng thư viện bên ngoài.**

**\[Yêu cầu chức năng & Thiết kế mã nguồn\]**

**Hãy tạo lớp \`SecurityDecryptor\` chứa phương thức:**

**\`public String decrypt(String encryptedPasswordBase64, String secretKeyBase64)\`**

**Quy ước: Chuỗi mã hóa đầu vào \`encryptedPasswordBase64\` là một chuỗi Base64 chứa cả Vector khởi tạo (IV) và văn bản mã hóa (Ciphertext) ghép lại (12 bytes IV đầu tiên cho GCM hoặc 16 bytes cho CBC, phần còn lại là mật khẩu đã mã hóa). Khóa \`secretKeyBase64\` là chuỗi khóa đối xứng định dạng Base64 (độ dài 128, 192, hoặc 256 bits).**

**\[Kịch bản bẫy lỗi What-if & Ràng buộc bảo mật\]**

**Hãy xử lý triệt để các tình huống ngoại lệ sau:**

**1\. What-if chuỗi \`encryptedPasswordBase64\` hoặc \`secretKeyBase64\` bị null, trống, hoặc chứa khoảng trắng?**

**2\. What-if khóa \`secretKeyBase64\` không đúng định dạng Base64 hoặc không đủ độ dài tiêu chuẩn của AES?**

**3\. What-if chuỗi mật khẩu bị rác, bị sửa đổi, hoặc sai \`secretKey\` dẫn đến lỗi giải mã phá hủy cấu trúc đệm (BadPaddingException / AEADBadTagException)?**

**Ràng buộc xử lý:**

**\- Tạo một ngoại lệ runtime tùy chỉnh tên là \`DecryptionException\`. Toàn bộ các ngoại lệ kỹ thuật của Java (NoSuchAlgorithmException, NoSuchPaddingException, InvalidKeyException, InvalidAlgorithmParameterException, IllegalBlockSizeException, BadPaddingException) bắt buộc phải được catch lại và ném ra dưới dạng \`DecryptionException\` với thông báo chung an toàn: "Quá trình giải mã thất bại do dữ liệu hoặc khóa không hợp lệ."**

**\- Thiết lập cơ chế Logging ghi vết: Sử dụng một Logger chuẩn (hoặc giả lập cấu trúc System.Logger/Slf4j). Khi xảy ra lỗi, CHỈ ghi log thông báo lỗi kỹ thuật (Ví dụ: "Lỗi cấu trúc đệm mã hóa") và nguyên nhân hệ thống. TUYỆT ĐỐI không in giá trị của \`encryptedPasswordBase64\`, \`secretKeyBase64\` hoặc bất kỳ phần dữ liệu thô nào ra log console/file để tránh rò rỉ dữ liệu nhạy cảm.**

**\[Yêu cầu kiểm thử\]**

**Viết một lớp kiểm thử \`SecurityDecryptorTest\` sử dụng JUnit 5 để bao phủ (coverage) toàn bộ các kịch bản What-if nêu trên.**

**\[Định dạng đầu ra\]**

**Cung cấp mã nguồn của \`DecryptionException\`, \`SecurityDecryptor\`, và \`SecurityDecryptorTest\` nằm mạch lạc trong các khối code markdown Java.**

## **3\. Minh chứng thực tế: Kết quả phản hồi và Sinh mã từ AI**

**Dưới đây là toàn bộ nội dung mã nguồn chuẩn Production-ready và bộ Unit Test JUnit 5 do AI sinh ra dựa trên prompt tối ưu bảo mật ở trên.**

### **Lớp ngoại lệ tùy chỉnh (DecryptionException.java)**

**Java**

**package com.quickpay.security.exception;**

**/\*\***

 **\* Ngoại lệ bảo mật chung dùng để che giấu các chi tiết kỹ thuật nhạy cảm** 

 **\* của thuật toán mã hóa khi xảy ra lỗi đột ngột.**

 **\*/**

**public class DecryptionException extends RuntimeException {**

    **public DecryptionException(String message) {**

        **super(message);**

    **}**

    **public DecryptionException(String message, Throwable cause) {**

        **super(message, cause);**

    **}**

**}**

### **Lớp xử lý giải mã bảo mật (SecurityDecryptor.java)**

**Java**

**package com.quickpay.security;**

**import com.quickpay.security.exception.DecryptionException;**

**import javax.crypto.Cipher;**

**import javax.crypto.secretkeyimpl.SecretKeySpec;**

**import javax.crypto.spec.GCMParameterSpec;**

**import java.nio.ByteBuffer;**

**import java.security.GeneralSecurityException;**

**import java.util.Base64;**

**import java.util.logging.Level;**

**import java.util.logging.Logger;**

**/\*\***

 **\* Lớp chịu trách nhiệm giải mã cấu hình bảo mật hệ thống tài chính sử dụng AES/GCM/NoPadding.**

 **\* Đảm bảo an toàn luồng, tính bao đóng và ngăn chặn rò rỉ thông tin qua Log.**

 **\*/**

**public class SecurityDecryptor {**

    **private static final Logger logger \= Logger.getLogger(SecurityDecryptor.class.getName());**

    

    **private static final String ALGORITHM \= "AES";**

    **private static final String TRANSFORMATION \= "AES/GCM/NoPadding";**

    **private static final int GCM\_IV\_LENGTH\_BYTES \= 12;**

    **private static final int GCM\_TAG\_LENGTH\_BITS \= 128;**

    **/\*\***

     **\* Giải mã chuỗi cấu hình mật khẩu Base64 bằng khóa bí mật đối xứng.**

     **\* \* @param encryptedPasswordBase64 Chuỗi mã hóa Base64 có cấu trúc \[12-bytes IV\]\[Ciphertext\]**

     **\* @param secretKeyBase64       Khóa bí mật AES định dạng Base64 (16, 24, hoặc 32 bytes)**

     **\* @return Mật khẩu gốc sau khi giải mã thành công**

     **\* @throws DecryptionException Nếu có bất kỳ lỗi nào xảy ra (Tham số sai, Key lỗi, Chuỗi rác)**

     **\*/**

    **public String decrypt(String encryptedPasswordBase64, String secretKeyBase64) {**

        **// 1\. Kiểm tra kịch bản What-if: Dữ liệu đầu vào bị null hoặc trống rỗng**

        **if (isNullOrEmpty(encryptedPasswordBase64) || isNullOrEmpty(secretKeyBase64)) {**

            **logger.log(Level.WARNING, "Yêu cầu giải mã bị từ chối: Tham số đầu vào bị null hoặc trống.");**

            **throw new DecryptionException("Quá trình giải mã thất bại do dữ liệu hoặc khóa không hợp lệ.");**

        **}**

        **try {**

            **// 2\. Kiểm tra định dạng và chuyển đổi dữ liệu Base64**

            **byte\[\] totalEncryptedBytes;**

            **byte\[\] keyBytes;**

            **try {**

                **totalEncryptedBytes \= Base64.getDecoder().decode(encryptedPasswordBase64.strip());**

                **keyBytes \= Base64.getDecoder().decode(secretKeyBase64.strip());**

            **} catch (IllegalArgumentException e) {**

                **logger.log(Level.WARNING, "Giải mã thất bại: Dữ liệu đầu vào không đúng định dạng Base64 chuẩn.");**

                **throw new DecryptionException("Quá trình giải mã thất bại do dữ liệu hoặc khóa không hợp lệ.", e);**

            **}**

            **// 3\. Kiểm tra kịch bản What-if: Độ dài khóa AES có hợp lệ không**

            **if (keyBytes.length \!= 16 && keyBytes.length \!= 24 && keyBytes.length \!= 32\) {**

                **logger.log(Level.WARNING, "Giải mã thất bại: Kích thước khóa bí mật không hợp lệ cho thuật toán AES ({0} bytes).", keyBytes.length);**

                **throw new DecryptionException("Quá trình giải mã thất bại do dữ liệu hoặc khóa không hợp lệ.");**

            **}**

            **// 4\. Kiểm tra cấu trúc chuỗi bọc mã hóa (Phải lớn hơn độ dài IV cơ sở)**

            **if (totalEncryptedBytes.length \<= GCM\_IV\_LENGTH\_BYTES) {**

                **logger.log(Level.WARNING, "Giải mã thất bại: Kích thước chuỗi dữ liệu mã hóa quá ngắn, thiếu khối Ciphertext.");**

                **throw new DecryptionException("Quá trình giải mã thất bại do dữ liệu hoặc khóa không hợp lệ.");**

            **}**

            **// 5\. Phân tách IV và Ciphertext từ mảng Byte tổng hợp bằng ByteBuffer**

            **ByteBuffer byteBuffer \= ByteBuffer.wrap(totalEncryptedBytes);**

            **byte\[\] iv \= new byte\[GCM\_IV\_LENGTH\_BYTES\];**

            **byteBuffer.get(iv); // Lấy 12 bytes đầu làm IV**

            

            **byte\[\] ciphertext \= new byte\[byteBuffer.remaining()\];**

            **byteBuffer.get(ciphertext); // Phần còn lại là Ciphertext**

            **// 6\. Khởi tạo cấu trúc mật mã an toàn của JDK**

            **SecretKeySpec secretKeySpec \= new SecretKeySpec(keyBytes, ALGORITHM);**

            **GCMParameterSpec gcmParameterSpec \= new GCMParameterSpec(GCM\_TAG\_LENGTH\_BITS, iv);**

            

            **Cipher cipher \= Cipher.getInstance(TRANSFORMATION);**

            **cipher.init(Cipher.DECRYPT\_MODE, secretKeySpec, gcmParameterSpec);**

            **// 7\. Thực thi giải mã**

            **byte\[\] decryptedBytes \= cipher.doFinal(ciphertext);**

            

            **return new String(decryptedBytes, java.nio.charset.StandardCharsets.UTF\_8);**

        **} catch (GeneralSecurityException e) {**

            **// Bẫy lỗi bảo mật nhạy cảm (BadPaddingException, InvalidKeyException, AEADBadTagException)**

            **// CHỈ log lý do kỹ thuật cơ bản, TUYỆT ĐỐI không in giá trị biến dữ liệu thô ra log.**

            **logger.log(Level.SEVERE, "Lỗi phân tích mật mã mã nguồn cốt lõi: {0}", e.getMessage());**

            **throw new DecryptionException("Quá trình giải mã thất bại do dữ liệu hoặc khóa không hợp lệ.", e);**

        **}**

    **}**

    **private boolean isNullOrEmpty(String str) {**

        **return str \== null || str.strip().isEmpty();**

    **}**

**}**

### **Bộ kiểm thử toàn diện (SecurityDecryptorTest.java)**

**Java**

**package com.quickpay.security;**

**import com.quickpay.security.exception.DecryptionException;**

**import org.junit.jupiter.api.BeforeEach;**

**import org.junit.jupiter.api.DisplayName;**

**import org.junit.jupiter.api.Test;**

**import org.junit.jupiter.params.ParameterizedTest;**

**import org.junit.jupiter.params.provider.NullAndEmptySource;**

**import org.junit.jupiter.params.provider.ValueSource;**

**import javax.crypto.Cipher;**

**import javax.crypto.KeyGenerator;**

**import javax.crypto.SecretKey;**

**import javax.crypto.spec.GCMParameterSpec;**

**import java.nio.ByteBuffer;**

**import java.security.SecureRandom;**

**import java.util.Base64;**

**import static org.junit.jupiter.api.Assertions.\*;**

**@DisplayName("Kiểm thử module giải mã bảo mật tài chính")**

**class SecurityDecryptorTest {**

    **private SecurityDecryptor decryptor;**

    **private String validSecretKeyBase64;**

    **private String validEncryptedDataBase64;**

    **private final String originalPassword \= "Secret@DB\_Password\_2026";**

    **@BeforeEach**

    **void setUp() throws Exception {**

        **decryptor \= new SecurityDecryptor();**

        **// Khởi tạo một khóa AES 256-bit chuẩn để làm môi trường test thành công**

        **KeyGenerator keyGen \= KeyGenerator.getInstance("AES");**

        **keyGen.init(256);**

        **SecretKey secretKey \= keyGen.generateKey();**

        **validSecretKeyBase64 \= Base64.getEncoder().encodeToString(secretKey.getEncoded());**

        **// Tạo ra chuỗi mã hóa hợp lệ \[12 bytes IV\] \+ \[Ciphertext\] bằng AES/GCM**

        **byte\[\] iv \= new byte\[12\];**

        **SecureRandom random \= new SecureRandom();**

        **random.nextBytes(iv);**

        **Cipher cipher \= Cipher.getInstance("AES/GCM/NoPadding");**

        **GCMParameterSpec spec \= new GCMParameterSpec(128, iv);**

        **cipher.init(Cipher.ENCRYPT\_MODE, secretKey, spec);**

        **byte\[\] ciphertext \= cipher.doFinal(originalPassword.getBytes(java.nio.charset.StandardCharsets.UTF\_8));**

        **// Khâu lại thành một mảng byte tổng hợp**

        **byte\[\] totalPayload \= ByteBuffer.allocate(iv.length \+ ciphertext.length)**

                **.put(iv)**

                **.put(ciphertext)**

                **.array();**

        **validEncryptedDataBase64 \= Base64.getEncoder().encodeToString(totalPayload);**

    **}**

    **@Test**

    **@DisplayName("Kịch bản hạnh phúc: Giải mã cấu hình thành công khi dữ liệu chuẩn")**

    **void testDecryptSuccess() {**

        **String decryptedResult \= decryptor.decrypt(validEncryptedDataBase64, validSecretKeyBase64);**

        **assertEquals(originalPassword, decryptedResult, "Mật khẩu giải mã phải khớp hoàn toàn với mật khẩu gốc.");**

    **}**

    **@ParameterizedTest**

    **@NullAndEmptySource**

    **@ValueSource(strings \= {"   "})**

    **@DisplayName("What-if 1: Chuỗi dữ liệu mã hóa bị null hoặc trống")**

    **void testDecryptWithInvalidEncryptedData(String invalidEncryptedData) {**

        **assertThrows(DecryptionException.class, () \-\> {**

            **decryptor.decrypt(invalidEncryptedData, validSecretKeyBase64);**

        **}, "Hệ thống phải ném DecryptionException khi chuỗi dữ liệu trống.");**

    **}**

    **@ParameterizedTest**

    **@NullAndEmptySource**

    **@ValueSource(strings \= {"   "})**

    **@DisplayName("What-if 2: Khóa bảo mật secretKey bị null hoặc trống")**

    **void testDecryptWithInvalidKey(String invalidKey) {**

        **assertThrows(DecryptionException.class, () \-\> {**

            **decryptor.decrypt(validEncryptedDataBase64, invalidKey);**

        **}, "Hệ thống phải ném DecryptionException khi khóa trống.");**

    **}**

    **@Test**

    **@DisplayName("What-if 3: Chuỗi dữ liệu không phải định dạng Base64 hợp lệ")**

    **void testDecryptWithNonBase64Data() {**

        **String nonBase64Data \= "\!\!\!Mang\_Ky\_Tu\_Loi\_Khong\_Phai\_Base64\!\!\!";**

        **assertThrows(DecryptionException.class, () \-\> {**

            **decryptor.decrypt(nonBase64Data, validSecretKeyBase64);**

        **});**

    **}**

    **@Test**

    **@DisplayName("What-if 4: Khóa secretKey đúng Base64 nhưng kích thước sai chuẩn AES (Không đủ byte)")**

    **void testDecryptWithWrongSizeKey() {**

        **// Tạo một key chỉ có 10 bytes (Sai chuẩn AES yêu cầu 16, 24, hoặc 32 bytes)**

        **String shortKeyBase64 \= Base64.getEncoder().encodeToString(new byte\[10\]);**

        **assertThrows(DecryptionException.class, () \-\> {**

            **decryptor.decrypt(validEncryptedDataBase64, shortKeyBase64);**

        **});**

    **}**

    **@Test**

    **@DisplayName("What-if 5: Giải mã bằng một khóa khác (Sai secretKey) dẫn đến lỗi cấu trúc đệm bảo mật")**

    **void testDecryptWithDifferentValidKey() throws Exception {**

        **// Sinh ra một cặp khóa hợp lệ khác**

        **KeyGenerator alternativeKeyGen \= KeyGenerator.getInstance("AES");**

        **alternativeKeyGen.init(256);**

        **SecretKey wrongSecretKey \= alternativeKeyGen.generateKey();**

        **String wrongSecretKeyBase64 \= Base64.getEncoder().encodeToString(wrongSecretKey.getEncoded());**

        **// Tiến hành giải mã dữ liệu của khóa A bằng khóa B \-\> Phải ném ngoại lệ an toàn**

        **assertThrows(DecryptionException.class, () \-\> {**

            **decryptor.decrypt(validEncryptedDataBase64, wrongSecretKeyBase64);**

        **});**

    **}**

    **@Test**

    **@DisplayName("What-if 6: Dữ liệu mã hóa hợp lệ về Base64 nhưng nội dung bên trong bị chỉnh sửa (Tampered Data)")**

    **void testDecryptWithTamperedData() {**

        **byte\[\] rawBytes \= Base64.getDecoder().decode(validEncryptedDataBase64);**

        **// Phá hỏng cấu trúc byte cuối cùng của Ciphertext để làm sai lệch mã kiểm tra Tag trong GCM**

        **rawBytes\[rawBytes.length \- 1\] ^= 0xFF;** 

        **String tamperedDataBase64 \= Base64.getEncoder().encodeToString(rawBytes);**

        **assertThrows(DecryptionException.class, () \-\> {**

            **decryptor.decrypt(tamperedDataBase64, validSecretKeyBase64);**

        **});**

    **}**

**}**

