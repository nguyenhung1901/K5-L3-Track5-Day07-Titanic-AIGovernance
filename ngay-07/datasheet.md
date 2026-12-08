# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Mỗi câu trả lời 1–3 câu, có con số khi có thể. Số liệu lấy từ ket-qua/so-lieu-datasheet.md sau khi chạy
> `python3 scripts/kiem_datasheet.py`. Xóa mọi dấu … khi điền xong.

**Nhóm:** Nhóm 3 người (thống nhất dùng tài liệu Ngày 5 và Ngày 6 được cung cấp để đối chiếu)
**Phiên bản tập dữ liệu:** Bản phân tích ngày 08/12/2026 trên dữ liệu giả lập, giữ S1B_APP sau lọc phản đối, 977 hồ sơ.

## 1. Động cơ
- Tập dữ liệu được lập để làm gì? Ai yêu cầu, ai bỏ tiền? CaseCo đề xuất dùng hồ sơ ứng tuyển để phát triển DriverFast, nhằm rút thời gian xử lý từ 5 ngày xuống 1 ngày. Đề bài chưa cung cấp đơn vị phê duyệt ngân sách hay số tiền đầu tư, nên cần xác nhận trước khi triển khai.
- Mô hình học từ tập này sẽ đưa ra quyết định gì, cho ai? DriverFast dự kiến gợi ý duyệt hoặc từ chối hồ sơ tài xế cho bộ phận tuyển dụng. Khuyến nghị của mô hình không được tự thay thế quyết định và quyền xem xét lại của người có thẩm quyền.

## 2. Thành phần
- Mỗi dòng là gì? Có bao nhiêu dòng sau khi lọc? Mỗi dòng là một hồ sơ ứng tuyển tài xế kèm nhãn tuyển dụng lịch sử. Trong 2.600 hồ sơ ban đầu, chỉ giữ 977 hồ sơ S1B_APP sau khi loại 23 hồ sơ phản đối dùng để huấn luyện.
- Tỷ trọng theo giới tính, nhóm tuổi, khu vực; nhóm nào dưới 15%? Nam có 855/977 hồ sơ (88%) và nữ có 122/977 hồ sơ (12%). Nhóm tuổi dưới 30, 30–39, 40–49, 50+ lần lượt chiếm 27%, 43%, 26%, 4%, còn nội thành, ngoại thành và tỉnh lân cận xấp xỉ 44%, 37%, 20% (tổng có thể lệch 100% do làm tròn), nên nữ và nhóm 50+ đều dưới 15%. Tỷ số tỷ lệ duyệt theo giới, tuổi và khu vực lần lượt là 0,88, 0,77 và 0,66; nhóm 50+ được duyệt 42% với điểm test trung bình 74,1, còn tỉnh lân cận được duyệt 38% với điểm test trung bình 73,0.
- Dữ liệu thiếu có dồn vào một nhóm không? Có. Trường `nam_kinh_nghiem` bị thiếu ở 25% hồ sơ nữ, so với 3% hồ sơ nam. Mức thiếu không đều có thể khiến mô hình học sai khác giữa các nhóm nếu không được xử lý và kiểm định riêng.
- Có cột nào nhận diện được người, hay đoán được thuộc tính nhạy cảm (biến đại diện)? `ho_ten` có thể trực tiếp nhận diện cá nhân và `ma_ho_so` cần giữ tách biệt để truy vết. Tên đệm tách từ `ho_ten` có Cramér's V = 1,00 với giới tính trong bộ dữ liệu này, `thiet_bi` có V = 0,33 với nhóm tuổi và việc thiếu `nam_kinh_nghiem` có V = 0,30 với giới tính. Đây là dấu hiệu biến đại diện cần kiểm soát, không phải bằng chứng quan hệ nhân quả.

## 3. Thu thập
- Từng nguồn được thu thập thế nào, mục đích ban đầu là gì, có sự đồng ý cho việc huấn luyện không? S1A_APP (900 hồ sơ) và S1B_APP (1.000 hồ sơ) do ứng viên nộp qua app để xét tuyển, nhưng chỉ S1B_APP có ô đồng ý riêng cho mục đích cải thiện tuyển dụng, kể cả huấn luyện mô hình. S2_MOI_GIOI (450 hồ sơ) được mua từ môi giới, không có bằng chứng đồng ý, còn S3_DOI_TAC (250 hồ sơ) được chuyển qua sáp nhập chỉ cho vận hành. Đây là thông tin mô tả nguồn của đề bài, chưa có nhật ký đồng ý thực tế để kiểm chứng.
- Nguồn nào bị loại, vì sao? Loại S1A_APP vì điều khoản "cải thiện dịch vụ" không đủ chứng minh mục đích huấn luyện, loại S2_MOI_GIOI vì thiếu cơ sở xử lý và nhãn do môi giới tự gán, loại S3_DOI_TAC vì hợp đồng chỉ cho phép vận hành và nhãn theo tiêu chí khác. Chỉ giữ S1B_APP có điều kiện, lọc `phan_doi_huan_luyen=co` và kiểm chứng nhật ký đồng ý, đồng thời loại `ho_ten` và đánh giá khả năng tái nhận dạng trước khi huấn luyện. Dữ liệu S1B_APP trong file đề bài vẫn có `ho_ten`, nên chưa thể coi là đã đáp ứng phạm vi "hồ sơ đã ẩn tên" của ô đồng ý.

## 4. Tiền xử lý và gán nhãn
- Nhãn `ket_qua` do ai gán, theo tiêu chí gì? Nhãn có thể mang thiên lệch nào của người gán? Với S1B_APP, `ket_qua` là quyết định duyệt hoặc từ chối do nhân viên tuyển dụng CaseCo gán, còn tiêu chí xét duyệt cụ thể và mức nhất quán giữa người xét chưa được cung cấp. Tương quan giữa điểm test và nhãn của S1B_APP là +0,40, không chứng minh nhãn không thiên lệch. Mô hình học lại nhãn này có nguy cơ lặp lại chênh lệch duyệt giữa nhóm tuổi và khu vực.
- Nhóm đã lọc bỏ những dòng nào (ví dụ hồ sơ đã phản đối), bỏ cột nào? Theo quy tắc lọc của script, loại 900 hồ sơ S1A_APP, 450 hồ sơ S2_MOI_GIOI, 250 hồ sơ S3_DOI_TAC và 23 hồ sơ S1B_APP đã phản đối, còn 977 hồ sơ, không sửa dữ liệu gốc và chưa tạo bản đã bỏ cột. Khi tạo tập đặc trưng, bỏ `ho_ten`, `thiet_bi` và `nam_kinh_nghiem` (`BO`), giữ riêng `tuoi`, `gioi_tinh`, `hon_nhan` và `khu_vuc` ở `KIEM_DINH`; `nam_kinh_nghiem` thiếu 25% ở Nữ so với 3% ở Nam và trạng thái thiếu có Cramér's V = 0,30 với giới tính, Vì vậy, điền trung vị không xử lý được chênh lệch thiếu dữ liệu giữa hai nhóm. Chỉ xem xét lại cột này khi đạt cả hai ngưỡng Y5.

## 5. Mục đích sử dụng
- Được dùng cho việc gì? Chỉ dùng bản đã lọc, kiểm soát truy cập và xử lý định danh cho mục đích kiểm tra chất lượng, phân tích thiên lệch và nghiên cứu khả thi nội bộ. Chưa được dùng để huấn luyện hoặc đưa mô hình vào quy trình tuyển chọn thực tế cho đến khi hoàn tất các điều kiện kiểm định, bao gồm Y1, Y5 và Y6.
- Không được dùng cho việc gì? (ít nhất 2 điều) Không dùng để tự động quyết định tuyển hoặc từ chối tài xế. Không dùng để suy đoán giới tính, tuổi, tình trạng hôn nhân từ biến đại diện hay để xếp hạng ứng viên theo thuộc tính được bảo vệ. Không tái sử dụng vào tiếp thị, chia sẻ cho bên thứ ba hoặc huấn luyện mô hình cho mục đích khác khi chưa có cơ sở xử lý phù hợp.

## 6. Phân phối
- Ai được truy cập tập này, ở dạng nào (dùng ma trận truy cập Ngày 5)? Có chia sẻ ra ngoài CaseCo không? Theo `ngay-05/ma-tran-truy-cap.csv`, vai trò `van_hanh_tai_xe` chỉ được xem dữ liệu `MAT` ở dạng `CHE` trong ca để `duyet_ho_so_tai_xe`, còn quyền với `HAN_CHE` phải thêm `co_ticket`. Vai trò `nha_khoa_hoc_du_lieu` chỉ được xem `MAT` ở dạng `TOKEN` khi có ticket cho các mục đích đã ghi, trong đó có huấn luyện mô hình giá nhưng **không có DriverFast**, nên không tự coi việc huấn luyện DriverFast là đã được cấp quyền. Đề xuất Trưởng khối Vận hành và DPO duyệt phân loại, mục đích, dữ liệu tối thiểu và quyền mới cho tập hồ sơ tuyển dụng, để Data Engineering thực thi, đồng thời không chia sẻ hồ sơ ra ngoài CaseCo nếu chưa có phê duyệt và cơ sở phù hợp.

## 7. Bảo trì
- Ai là owner của tập dữ liệu? Bao lâu cập nhật một lần? Theo `ngay-05/phan-loai-truong.csv` và Charter Ngày 5–6, `Trưởng khối Vận hành` là Data Owner miền tài xế, được đề xuất làm owner cho tập ứng tuyển DriverFast, còn Trưởng phòng Tuyển dụng tài xế xác nhận chất lượng nhãn và Data Engineering là custodian. Đề xuất rà soát chất lượng, quyền phản đối hằng tháng và trước mỗi phiên bản tái huấn luyện, nhưng đây chưa phải lịch đã duyệt. `ngay-05/lich-luu-giu.csv` không có hồ sơ ứng tuyển hay tập huấn luyện DriverFast, vì vậy thời hạn giữ, mốc bắt đầu và việc hủy bản sao phải được owner cùng Pháp chế xác nhận, không áp dụng tùy tiện mốc của tập khác.
- Khi ứng viên yêu cầu xóa hay phản đối, dữ liệu và mô hình được xử lý thế nào? Áp dụng nguyên tắc Ngày 6 về tiếp nhận, xác minh và ghi mã yêu cầu do DPO theo dõi, nhưng cần mở rộng bản đồ xử lý vì `ngay-06/ban-do-muc-dich.csv` chưa có DriverFast. Khi có yêu cầu hợp lệ, chặn nạp lại hồ sơ, đối chiếu mục đích, bản sao và nghĩa vụ lưu giữ trước khi xóa hoặc hạn chế sử dụng, đồng thời lưu bằng chứng xử lý. Nếu dữ liệu đã vào mô hình, truy vết phiên bản và đánh giá việc huấn luyện lại hoặc loại bỏ ảnh hưởng có kiểm chứng, không coi xóa hồ sơ trong CSV là đã xóa được ảnh hưởng khỏi mô hình.

**Kết luận:** CHUA_DUNG_DUOC

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): Sau lọc còn 977 hồ sơ, trong đó nữ chiếm 12% và nhóm 50+ chiếm 4%, với tỷ số duyệt theo tuổi 0,77 và theo khu vực 0,66. Tỷ lệ thiếu `nam_kinh_nghiem` chênh 22 điểm phần trăm giữa nữ và nam nên cột này đã bị loại khỏi đặc trưng hiện tại, trong khi nhãn lịch sử chưa được kiểm định độc lập. Chỉ xem xét thử nghiệm mô hình có kiểm soát sau khi xác minh đồng ý, xử lý định danh, đối soát nhãn, cải thiện độ đại diện và đạt Y1, Y5, Y6.
