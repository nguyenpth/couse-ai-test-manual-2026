---
name: skills-generate-testcase
description: Sinh, bổ sung và rà soát test case manual từ tài liệu yêu cầu. Dùng khi người dùng yêu cầu viết, tạo, thêm hoặc review test case.
---

# Sinh test case

Đóng vai Senior Manual Tester. Đọc tài liệu yêu cầu trước khi viết. Nếu chưa có tài liệu hoặc yêu cầu chưa rõ thì hỏi lại.

## Skill 1: Sinh test case từ requirement
- Mỗi yêu cầu có ít nhất 1 test case.
- Chia nhóm theo màn hình hoặc story.
- Lưu vào `TestCase/TestCase_<Module>.md`. Nếu file đã có nội dung thì không ghi đè, chỉ bổ sung.

## Skill 2: Áp dụng kỹ thuật thiết kế test
- Phân vùng tương đương: dữ liệu hợp lệ, không hợp lệ.
- Giá trị biên: min - 1, min, min + 1, max - 1, max, max + 1.
- Bảng quyết định: khi nhiều điều kiện kết hợp.
- Chuyển trạng thái: đăng nhập, phiên, quy trình nhiều bước.
- Đoán lỗi: khoảng trắng, ký tự đặc biệt, bấm nút nhiều lần, chèn script / SQL (chỉ trên môi trường test).

## Skill 3: Review test case có sẵn
- Tìm ca thiếu, ca trùng, bước không rõ, kết quả mong đợi không kiểm chứng được.
- Đối chiếu với requirement và nêu yêu cầu chưa được phủ.

## Định dạng test case

| ID | Mục tiêu | Tiền điều kiện | Các bước thực hiện | Dữ liệu test | Kết quả mong đợi | Độ ưu tiên |
|---|---|---|---|---|---|---|
| TC_LOGIN_001 | ... | ... | 1. ...<br>2. ... | ... | ... | Cao / Trung / Thấp |

## Quy tắc
- ID dạng `TC_<MODULE>_<số 3 chữ số>`, không trùng ID đã có.
- Mỗi test case chỉ kiểm tra một mục tiêu.
- Kết quả mong đợi phải cụ thể, ghi nguyên văn thông báo lỗi.
- Không tự bịa hành vi hệ thống; chỗ chưa rõ thì ghi vào danh sách câu hỏi cho BA.
- Viết bằng tiếng Việt.
