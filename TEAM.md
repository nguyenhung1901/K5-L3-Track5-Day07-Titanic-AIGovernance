# TEAM · Track 5 · Day 07

- **Tên nhóm:** Titanic
- **Lớp** L3 - Track 5
- **Nhóm đọc chéo datasheet của chúng tôi**: VNairline

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | nguyenhung1901 | Nguyễn Văn Hùng | 2A202603816 | Vòng đời AI, nguồn dữ liệu, datasheet, số liệu |
| 2 | mynameduyjob | Phạm Duy Đức | 2A202603611 | Sự cố, thuộc tính, risk register, ghi chép Lab 7 |
| 3 | ninhtrinhdev | Trịnh Ngọc Ninh | 2A202603996 | Yêu cầu kiểm được, khảo sát AI, danh mục AI, Charter |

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

### @nguyenhung1901

- **Việc đã làm:** Phụ trách Chu trình 1 và phần nguồn dữ liệu, datasheet của Lab A. Hoàn thiện bảng vòng đời AI K1–K8 và M1–M2, quyết định sử dụng bốn nguồn dữ liệu, lọc 23 hồ sơ phản đối khỏi S1B_APP, đối chiếu số liệu trên 977 hồ sơ và viết đủ 7 mục datasheet. Đối chiếu thêm ma trận truy cập, lịch lưu giữ Ngày 5 và DPIA, quy trình quyền chủ thể Ngày 6 để ghi rõ các quyền và điều kiện còn phải được phê duyệt cho DriverFast.
- **Điều học được:** Một nguồn dữ liệu được thu thập hợp lệ cho mục đích tuyển dụng không tự động được dùng để huấn luyện AI. Cần kiểm tra riêng mục đích, bằng chứng đồng ý, quyền phản đối và quyền truy cập. Bỏ thuộc tính nhạy cảm khỏi mô hình cũng chưa đủ để bảo đảm công bằng vì nhãn lịch sử, biến đại diện và dữ liệu thiếu không đồng đều vẫn có thể truyền thông tin về nhóm được bảo vệ.

### @ninhtrinhdev

- Việc đã làm: Hoàn thiện Y1–Y6, phân loại 14 phản hồi khảo sát AI, lập danh mục 15 hệ thống (11 hệ thống AI, trong đó 4 shadow) và mục Quản trị AI của Charter.
- Điều học được: Mức rủi ro theo luật và tác động nội bộ là hai việc khác nhau: DriverFast chỉ ở mức THAP theo luật vì không thuộc Danh mục QĐ 33/2026, nhưng tác động lên ứng viên vẫn CAO nên vẫn phải kiểm soát chặt.

### @mynameduyjob

- Việc đã làm: Phân tích và gắn nhãn rủi ro, giai đoạn phát sinh, nhóm NIST và mức Luật 134 cho 6 sự cố AI thực tế (`ngay-07/su-co.csv`); kiểm tra biến đại diện và phân loại đủ 15 thuộc tính của tập hồ sơ DriverFast (`ngay-07/quyet-dinh-thuoc-tinh.csv`); lập sổ rủi ro 10 mục có dẫn chứng số liệu và kiểm soát định lượng (`ngay-07/risk-register.csv`); tổng hợp câu trả lời có bằng chứng cho 4 câu hỏi thảo luận (`ngay-07/lab-7.md`).
- Điều học được: Chỉ xóa các cột nhạy cảm như `gioi_tinh` hay `tuoi` không giúp mô hình hết thiên lệch vì thông tin vẫn rò rỉ mạnh qua các biến đại diện (`ten_dem` từ `ho_ten` có Cramér's V = 1,00; `thiet_bi` có V = 0,33; tình trạng bỏ trống `nam_kinh_nghiem` có V = 0,30 do Nữ trống 25% so với Nam 3%) và qua chính nhãn lịch sử của con người (tỷ số duyệt theo khu vực chỉ đạt 0,66). Do đó phải giữ riêng thuộc tính được bảo vệ ở phạm vi `KIEM_DINH` để đo công bằng, đồng thời phân biệt rõ mức rủi ro pháp lý theo Danh mục QĐ 33/2026 (`THAP`) với mức tác động nội bộ lên sinh kế (`CAO`) và rủi ro rò rỉ dữ liệu từ các công cụ Shadow AI chưa qua phê duyệt.
