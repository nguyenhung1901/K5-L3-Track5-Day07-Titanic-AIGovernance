# TEAM · Track 5 · Day 07

- **Tên nhóm**: Titanic
- **Lớp**: L3 - Track 5
- **Nhóm đọc chéo datasheet của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | mynameduyjob | Phạm Duy Đức | 2A202603611 | Sự cố, thuộc tính, risk register, ghi chép Lab 7 |
| 2 | | | | |

## Vai trong ba chu trình và Lab 7

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to mô tả nguồn và sự cố, giữ giờ, đối chiếu khái niệm trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-07/lab-7.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · vòng đời AI | nguyenhung1901 | mynameduyjob | ninhtrinhdev |
| Chu trình 2 · rủi ro AI | mynameduyjob | ninhtrinhdev | nguyenhung1901 |
| Chu trình 3 · yêu cầu kiểm được | ninhtrinhdev | nguyenhung1901 | mynameduyjob |
| Lab 7 | nguyenhung1901 | mynameduyjob | ninhtrinhdev |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

@mynameduyjob
Việc đã làm: Phân tích và gắn nhãn rủi ro, giai đoạn phát sinh, nhóm NIST và mức Luật 134 cho 6 sự cố AI thực tế (ngay-07/su-co.csv); kiểm tra biến đại diện và phân loại đủ 15 thuộc tính của tập hồ sơ DriverFast (ngay-07/quyet-dinh-thuoc-tinh.csv); lập sổ rủi ro 10 mục có dẫn chứng số liệu và kiểm soát định lượng (ngay-07/risk-register.csv); tổng hợp câu trả lời có bằng chứng cho 4 câu hỏi thảo luận (ngay-07/lab-7.md).
Điều học được: Chỉ xóa các cột nhạy cảm như gioi_tinh hay tuoi không giúp mô hình hết thiên lệch vì thông tin vẫn rò rỉ mạnh qua các biến đại diện (ten_dem từ ho_ten có Cramér's V = 1,00; thiet_bi có V = 0,33; tình trạng bỏ trống nam_kinh_nghiem có V = 0,30 do Nữ trống 25% so với Nam 3%) và qua chính nhãn lịch sử của con người (tỷ số duyệt theo khu vực chỉ đạt 0,66). Do đó phải giữ riêng thuộc tính được bảo vệ ở phạm vi KIEM_DINH để đo công bằng, đồng thời phân biệt rõ mức rủi ro pháp lý theo Danh mục QĐ 33/2026 (THAP) với mức tác động nội bộ lên sinh kế (CAO) và rủi ro rò rỉ dữ liệu từ các công cụ Shadow AI chưa qua phê duyệt.
