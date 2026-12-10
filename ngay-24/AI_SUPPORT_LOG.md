# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Phần A · Ba báo cáo tài chính (Trợ Lý Xanh) | Phân tích 11 giao dịch theo kỳ phát sinh, đối chiếu doanh thu chưa thực hiện, phải thu, phải trả, khấu hao và lập bảng cân đối/lưu chuyển tiền tệ | Xác nhận cách phân loại từng giao dịch và rà soát công thức cộng trừ trên sheet A | Kiểm tra toàn bộ 23 ô tự kiểm ở cột G (`G23:G72`, `G86:G89`), xác nhận đều báo `Đạt` và khớp số âm -174 triệu, tiền cuối kỳ 921 triệu |
| NV1–NV3 · Nhập liệu và tính toán Đề bài 1 (SổSạch) | Nhập đúng số liệu Đề bài 1 vào sheet 1–3, ghi nhãn nguồn và chạy Excel tính lại dòng tiền 24 tháng cùng bảng độ nhạy | Chọn Đề bài 1 · SổSạch và cung cấp thông tin cá nhân cho README | Chạy `scripts/tom_tat.py` đối chiếu từng chỉ số với đề bài (chi phí 704 đ, biên gộp 68,8%, LTV/CAC 10,1x và 2,6x, NPV cơ sở 935,5tr, xấu -5.001,5tr) |
| NV4–NV5 · Sheet 7 Quyết định và 3 slide trình bày | Đề xuất phương án Thử nghiệm nhỏ, tổng hợp bảng Slide 2, dự thảo 5 câu quyết định và luật NẾU–TRONG–THÌ–KHÔNG THÌ | Rà soát quyết định, giữ nguyên cảnh báo thật (văn phòng lớn 107,4% lương) không chỉnh giả định | Chạy `scripts/kiem_nop_bai.py` kiểm tra khớp số Slide 2, cấu trúc luật xử lý, độ dài văn bản và tính nhất quán toàn bài |
