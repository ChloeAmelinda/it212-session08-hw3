## **1\. Phân tích các vi phạm Clean Code của đoạn mã ban đầu**

### **A. Deep Nested If (If lồng nhau quá sâu)**

Đoạn code có tới 6 tầng if:

* if (list \!= null) {  
*     for (...) {  
*         if (a \!= null) {  
*             if (a.getBranch().equals(branch)) {  
*                 if (activeOnly) {  
*                     if (a.getStatus().equals("ACTIVE")) {  
*                         if (a.getBalance() \> 0\) {


Vấn đề:

* Khó đọc.  
* Khó debug.  
* Tăng Cyclomatic Complexity.  
* Vi phạm nguyên tắc Clean Code của Robert C. Martin.  
  ---

  ### **B. Tên biến không có ngữ nghĩa**

* double total  
* Account a  
* List\<Account\> list  
* String branch  
* boolean activeOnly


Đặc biệt:

* a  
* list  
* calc


không mô tả rõ mục đích.

Nên đổi thành:

* account  
* accounts  
* calculateBranchBalance  
* totalBalance  
    
  ---

  ### **C. Magic String**

* "ACTIVE"


Hard-code trực tiếp.

Nên dùng:

* private static final String ACTIVE\_STATUS \= "ACTIVE";


hoặc Enum.

---

### **D. Thiếu Logging**

Không có:

* log.info(...)  
* log.warn(...)  
* log.error(...)


Khi tính sai số dư sẽ rất khó truy vết.

---

### **E. Không tận dụng Java 17**

Đang dùng:

* for(...)


Trong khi Java 17 hỗ trợ:

* Stream API  
* filter()  
* mapToDouble()  
* sum()


dễ đọc hơn nhiều.

---

### **F. Thiếu Annotation cho môi trường Spring**

Nếu đây là Service đọc dữ liệu:

* @Transactional(readOnly \= true)


sẽ tối ưu transaction.

---

# **2\. Chuỗi Prompt Refinement Chain gồm 3 vòng**

## **Vòng 1 — Robustness & Clean Code**

Bạn là Senior Java Developer và Clean Code Reviewer.

Hãy refactor đoạn code Java bên dưới theo các nguyên tắc Clean Code.

Yêu cầu:

1. Loại bỏ hoàn toàn các if-else lồng nhau sâu.  
2. Áp dụng Guard Clauses hoặc Return Early.  
3. Đổi tên:  
   * calc → calculateBranchBalance  
   * list → accounts  
   * a → account  
   * total → totalBalance  
4. Không thay đổi business logic.  
5. Giữ tương thích Java 17\.  
6. Giải thích các thay đổi trước khi sinh code.

Sau đó xuất toàn bộ mã nguồn đã refactor.

---

## **Vòng 2 — Maintainability & OOP**

Tiếp tục cải tiến phiên bản code đã refactor ở vòng trước.

Yêu cầu:

1. Chuyển toàn bộ vòng lặp sang Java 17 Stream API.  
2. Tối ưu khả năng đọc và bảo trì.  
3. Nếu class hoạt động trong Spring Boot:  
   * thêm @Service  
   * thêm @Transactional(readOnly \= true)  
4. Loại bỏ code trùng lặp.  
5. Giữ nguyên business logic.  
6. Giải thích lợi ích của từng thay đổi trước khi sinh code.

Xuất lại phiên bản đầy đủ sau khi tối ưu.

---

## **Vòng 3 — Logging & Context Tuning**

Tiếp tục cải tiến phiên bản ở vòng 2\.

Yêu cầu:

1. Tích hợp Lombok @Slf4j.  
2. Ghi log.info:  
   * branch được tính  
   * activeOnly  
   * số lượng account được duyệt  
   * tổng số dư tính được  
3. Logging phải theo chuẩn Production.  
4. Giữ nguyên business logic.  
5. Không được làm giảm hiệu năng.  
6. Sinh ra phiên bản cuối cùng đạt chuẩn Enterprise Production Ready.

Trước khi xuất code:

* Tóm tắt các cải tiến của cả 3 vòng.  
* Sau đó xuất toàn bộ class hoàn chỉnh.  
  ---

  # **3\. Minh chứng chạy thực tế (Kết quả AI ở vòng cuối)**

  ### **Tóm tắt cải tiến**

* ✓ Loại bỏ Deep Nested If bằng Guard Clauses  
* ✓ Đổi tên biến rõ nghĩa  
* ✓ Áp dụng Java 17 Stream API  
* ✓ Tích hợp Spring Boot Annotation  
* ✓ Thêm Lombok @Slf4j  
* ✓ Logging theo chuẩn Production  
* ✓ Dễ đọc, dễ test, dễ mở rộng


  ### **LedgerBalanceCalculator.java (Final Version)**

* package com.securebank.service;  
*   
* import lombok.extern.slf4j.Slf4j;  
* import org.springframework.stereotype.Service;  
* import org.springframework.transaction.annotation.Transactional;  
*   
* import java.util.List;  
* import java.util.Objects;  
*   
* @Slf4j  
* @Service  
* @Transactional(readOnly \= true)  
* public class LedgerBalanceCalculator {  
*   
*     private static final String ACTIVE\_STATUS \= "ACTIVE";  
*   
*     public double calculateBranchBalance(  
*             List\<Account\> accounts,  
*             String branch,  
*             boolean activeOnly  
*     ) {  
*   
*         if (accounts \== null || accounts.isEmpty()) {  
*   
*             log.info(  
*                     "No accounts found. branch={}, activeOnly={}",  
*                     branch,  
*                     activeOnly  
*             );  
*   
*             return 0;  
*         }  
*   
*         long totalAccounts \= accounts.size();  
*   
*         double totalBalance \=  
*                 accounts.stream()  
*   
*                         .filter(Objects::nonNull)  
*   
*                         .filter(account \-\>  
*                                 branch.equals(account.getBranch()))  
*   
*                         .filter(account \-\>  
*                                 account.getBalance() \> 0\)  
*   
*                         .filter(account \-\>  
*                                 \!activeOnly ||  
*                                 ACTIVE\_STATUS.equals(  
*                                         account.getStatus()))  
*   
*                         .mapToDouble(Account::getBalance)  
*   
*                         .sum();  
*   
*         log.info(  
*                 "Balance calculation completed. " \+  
*                 "branch={}, activeOnly={}, accountsScanned={}, totalBalance={}",  
*                 branch,  
*                 activeOnly,  
*                 totalAccounts,  
*                 totalBalance  
*         );  
*   
*         return totalBalance;  
*     }  
* }


  ### **Ví dụ log runtime**

* INFO  Balance calculation completed.  
* branch=HANOI  
* activeOnly=true  
* accountsScanned=1250  
* totalBalance=78500000.0


  ### **Vì sao phiên bản cuối đạt chuẩn Production**

* Cyclomatic Complexity giảm mạnh.  
* Không còn Nested If.  
* Stream Pipeline dễ đọc hơn vòng lặp thủ công.  
* Có logging phục vụ audit và monitoring.  
* Tương thích Java 17 \+ Spring Boot.  
* Dễ unit test.  
* Dễ mở rộng nếu sau này thêm điều kiện lọc như:  
  * Account Type  
  * Currency  
  * Risk Level  
  * Region  
    mà không cần sửa cấu trúc thuật toán chính.  
* 

