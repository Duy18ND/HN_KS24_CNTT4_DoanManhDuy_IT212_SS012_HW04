# BÀI TẬP 04: Sinh Test Case và dữ liệu kiểm thử tự động (Mock Data) (SS12)

## PHẦN 1: FILE TEXT CHỨA PROMPT (TƯƠNG ĐƯƠNG FILE 01)

```text
[Vai trò] Hãy đóng vai trò là một Senior QA Automation Engineer và Java SDET.
[Bối cảnh] Mã nguồn API "Đăng ký mở tài khoản cơ bản" của hệ thống eKYC (Input: fullName, phone, email, citizenId; Output: accountId, accountNumber, status) đã hoàn thành. 
[Nhiệm vụ] Hãy thực hiện 3 tác vụ sau để chuẩn bị cho quá trình kiểm thử tự động:
1. Sinh Test Case: Lập bảng phân tích Test Case (định dạng Markdown) bao gồm các kịch bản Positive, Negative và Boundary cho các trường dữ liệu đầu vào.
2. Sinh Mock Data: Cung cấp đúng 50 dòng dữ liệu giả lập định dạng CSV chứa thông tin khách hàng ngẫu nhiên nhưng phải khớp với định dạng Việt Nam (Tên tiếng Việt, đầu số mạng VN, CCCD đúng 12 số).
3. Sinh Mã nguồn Unit Test: Viết một class `AccountServiceImplTest.java` sử dụng JUnit 5 và Mockito để kiểm thử phương thức `registerAccount`. Phải có ít nhất 1 test case thành công và 1 test case ném ngoại lệ (Ví dụ: Trùng CCCD).
[Định dạng] Trình bày rõ ràng theo từng phần. Dữ liệu CSV và Code Java phải được đặt trong các khối code (code blocks) riêng biệt.
```

---

## PHẦN 2: BẢNG DANH SÁCH TEST CASE (TƯƠNG ĐƯƠNG FILE 02)

| Test Case ID | Tên Kịch Bản (Test Scenario) | Loại Kiểm Thử (Test Type) | Dữ Liệu Đầu Vào (Input Data) | Kết Quả Mong Đợi (Expected Output) |
| :--- | :--- | :--- | :--- | :--- |
| **TC_01** | Đăng ký thành công với thông tin hợp lệ | Positive | `fullName`: Nguyễn Văn A, `phone`: 0987654321, `email`: a@gmail.com, `citizenId`: 001099123456 | Trả về HTTP 201 Created. Sinh `accountId`, `accountNumber` và `status`="PENDING" |
| **TC_02** | Đăng ký thất bại do bỏ trống `fullName` | Negative | `fullName`: "", (các trường khác hợp lệ) | Trả về HTTP 400 Bad Request. Lỗi: "Họ và tên không được để trống" |
| **TC_03** | Đăng ký thất bại do sai định dạng `phone` | Negative | `phone`: 0123456 (chỉ có 7 số) | Trả về HTTP 400 Bad Request. Lỗi: "Số điện thoại không đúng định dạng" |
| **TC_04** | Đăng ký thất bại do sai định dạng `email` | Negative | `email`: nguyenvana_gmail.com (thiếu @) | Trả về HTTP 400 Bad Request. Lỗi: "Email không đúng định dạng" |
| **TC_05** | Đăng ký thất bại do `citizenId` chứa chữ cái | Negative | `citizenId`: 00109912345A | Trả về HTTP 400 Bad Request. Lỗi: "Số CCCD phải bao gồm đúng 12 chữ số" |
| **TC_06** | Đăng ký thất bại do trùng lặp `citizenId` | Negative | `citizenId`: 001099123456 (Đã tồn tại trong DB) | Trả về HTTP 409 Conflict hoặc 400. Lỗi: "CCCD đã tồn tại trong hệ thống" |
| **TC_07** | Đăng ký thất bại do độ dài `citizenId` không đủ | Boundary | `citizenId`: 12345678901 (11 số) | Trả về HTTP 400 Bad Request. Lỗi validation 12 chữ số |
| **TC_08** | Đăng ký thất bại do tên quá dài (Vượt ngưỡng DB) | Boundary | `fullName`: [Chuỗi ký tự dài 256 ký tự] | Trả về HTTP 400 Bad Request. Lỗi: "Họ và tên vượt quá độ dài cho phép" |

---

## PHẦN 3: FILE DỮ LIỆU KIỂM THỬ (TƯƠNG ĐƯƠNG FILE 03 - `mock_customers.csv`)

```csv
fullName,phone,email,citizenId
Huỳnh Thanh Anh,0987425047,huynhthanhanh79@gmail.com,019155232428
Phạm Quang Nam,0792555923,phamquangnam56@gmail.com,095082416167
Đặng Hữu An,0327234317,danghuuan89@gmail.com,076078193337
Trần Thanh Long,0322416906,tranthanhlong47@gmail.com,053090574198
Huỳnh Thu Hương,0796129911,huynhthuhuong16@gmail.com,086396884018
Trần Minh Khánh,0704510630,tranminhkhanh20@gmail.com,035386805091
Đặng Đức Hà,0885182722,dangducha28@gmail.com,038074417370
Hoàng Minh Hùng,0329693239,hoangminhhung10@gmail.com,084255280488
Phan Quang Chi,0333503895,phanquangchi39@gmail.com,053169485980
Phan Đức Khang,0975560929,phanduckhang17@gmail.com,083314274968
Hoàng Thu Khoa,0965110365,hoangthukhoa46@gmail.com,072044859220
Phan Thanh Hương,0701376831,phanthanhhuong70@gmail.com,028018238527
Đặng Đức Linh,0793580868,dangduclinh45@gmail.com,031279306255
Đặng Thành Khang,0791709004,dangthanhkhang38@gmail.com,066218524248
Phan Hải Hùng,0978661348,phanhaihung70@gmail.com,099170506121
Võ Thành Duy,0973956975,vothanhduy34@gmail.com,060086661876
Huỳnh Đức Mai,0707906620,huynhducmai77@gmail.com,058176767623
Hoàng Minh Lan,0885959226,hoangminhlan96@gmail.com,034365865407
Vũ Hải Hiếu,0976144457,vuhaihieu67@gmail.com,050339934307
Vũ Quang Hiếu,0794302186,vuquanghieu43@gmail.com,082258226702
Vũ Minh Nam,0983413885,vuminhnam86@gmail.com,016328758916
Nguyễn Ngọc Khoa,0324535009,nguyenngockhoa80@gmail.com,065182522566
Hoàng Hải Lâm,0884964028,hoanghailam25@gmail.com,063134885529
Phạm Ngọc Anh,0329396100,phamngocanh27@gmail.com,036134128542
Võ Quang Mai,0887744166,voquangmai52@gmail.com,021218566375
Đỗ Quang Long,0882888967,doquanglong38@gmail.com,062146264166
Huỳnh Quang Lâm,0982533341,huynhquanglam18@gmail.com,098091152035
Phan Thị Chi,0337296629,phanthichi62@gmail.com,044362482693
Đặng Quang Chi,0332110084,dangquangchi91@gmail.com,077085955527
Huỳnh Quang Hà,0914710996,huynhquangha87@gmail.com,031260886406
Trần Thành Nam,0701433892,tranthanhnam18@gmail.com,074011971367
Phạm Văn Lâm,0795615301,phamvanlam98@gmail.com,070370259635
Phan Quang Duy,0916059800,phanquangduy52@gmail.com,039284920767
Đỗ Thanh Lan,0987512640,dothanhlan44@gmail.com,072031282338
Trần Minh Bảo,0794568571,tranminhbao28@gmail.com,042081377854
Huỳnh Thanh Nam,0985861255,huynhthanhnam53@gmail.com,094284229797
Lê Minh Khang,0913249132,leminhkhang74@gmail.com,020081228396
Đặng Văn Linh,0324763857,dangvanlinh89@gmail.com,012385959130
Đặng Hải Hà,0705582677,danghaiha59@gmail.com,078176370078
Nguyễn Thị Anh,0707148140,nguyenthianh94@gmail.com,081339695714
Trần Quang Linh,0339436880,tranquanglinh51@gmail.com,038024471855
Đỗ Thanh Hương,0321171255,dothanhhuong78@gmail.com,028082150703
Vũ Ngọc Khoa,0882866842,vungockhoa13@gmail.com,072062174114
Lê Thành Khang,0706011788,lethanhkhang42@gmail.com,046192536670
Huỳnh Minh Anh,0914823672,huynhminhanh34@gmail.com,088062491956
Vũ Thị Lâm,0334422123,vuthilam38@gmail.com,035159353920
Phan Thanh Lâm,0974935105,phanthanhlam72@gmail.com,085253273623
Vũ Văn Hương,0706682336,vuvanhuong96@gmail.com,012388848049
Phan Thu Hải,0336956436,phanthuhai18@gmail.com,082127598168
Bùi Quang Lâm,0986465596,buiquanglam84@gmail.com,057070567032
```

---

## PHẦN 4: MÃ NGUỒN CLASS JUNIT TEST (TƯƠNG ĐƯƠNG FILE 04)

```java
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.repository.AccountRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

/**
 * Lớp Unit Test kiểm thử các nghiệp vụ của AccountServiceImpl.
 * Sử dụng Mockito để giả lập (Mock) tương tác với Database.
 */
@ExtendWith(MockitoExtension.class)
class AccountServiceImplTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountServiceImpl accountService;

    private AccountRegistrationRequest validRequest;

    @BeforeEach
    void setUp() {
        validRequest = new AccountRegistrationRequest();
        validRequest.setFullName("Nguyễn Văn A");
        validRequest.setPhone("0987654321");
        validRequest.setEmail("nguyenvana@gmail.com");
        validRequest.setCitizenId("001099123456");
    }

    @Test
    void testRegisterAccount_Success() {
        // Given (Thiết lập kịch bản)
        Account savedAccount = Account.builder()
                .id(1L)
                .fullName(validRequest.getFullName())
                .phone(validRequest.getPhone())
                .email(validRequest.getEmail())
                .citizenId(validRequest.getCitizenId())
                .accountNumber("8812345678")
                .status("PENDING")
                .build();

        // Giả lập (Mock) hành vi của Repository: Khi gọi hàm save() thì trả về savedAccount
        when(accountRepository.save(any(Account.class))).thenReturn(savedAccount);

        // When (Thực thi hành động)
        AccountRegistrationResponse response = accountService.registerAccount(validRequest);

        // Then (Xác thực kết quả)
        assertNotNull(response);
        assertEquals(1L, response.getAccountId());
        assertEquals("8812345678", response.getAccountNumber());
        assertEquals("PENDING", response.getStatus());
        
        // Xác minh rằng hàm save() của Repository đã được gọi chính xác 1 lần
        verify(accountRepository, times(1)).save(any(Account.class));
    }

    @Test
    void testRegisterAccount_DuplicateCitizenId_ThrowsException() {
        // Given
        // Giả sử repository ném ra RuntimeException khi cố gắng lưu một citizenId đã tồn tại (vi phạm Unique Constraint)
        when(accountRepository.save(any(Account.class))).thenThrow(new RuntimeException("Data integrity violation: Duplicate citizenId"));

        // When & Then
        RuntimeException exception = assertThrows(RuntimeException.class, () -> {
            accountService.registerAccount(validRequest);
        });

        // Kiểm tra thông điệp lỗi có chứa từ khóa mong đợi hay không
        assertTrue(exception.getMessage().contains("Duplicate citizenId"));
        verify(accountRepository, times(1)).save(any(Account.class));
    }
}
```
