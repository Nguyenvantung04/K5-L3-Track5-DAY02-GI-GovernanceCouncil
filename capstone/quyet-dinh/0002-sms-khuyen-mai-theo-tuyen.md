# 0002 · Dùng dữ liệu chuyến đi cho SMS khuyến mãi

**Quyết định:** Chấp thuận có điều kiện. Chấp thuận có điều kiện việc sử dụng dữ liệu chuyến đi để gửi SMS khuyến mãi cho hành khách đi tuyến lặp lại; chỉ được triển khai sau khi xác nhận căn cứ pháp lý, ghi nhận sự đồng ý hợp lệ (opt-in/opt-out) của khách hàng và hoàn tất các biện pháp kiểm soát dữ liệu, từ chối nhận SMS.

**Tầng quyết định:** Owner

**Người quyết (A):** Trưởng khối Vận hành

**Hỏi ý kiến trước (C):** Trưởng Marketing; Steward dữ liệu chuyến đi; DPO (nhân sự bảo vệ dữ liệu cá nhân); Trưởng Data Engineering; Trưởng Pháp chế

**Báo sau (I):** Chủ tịch hội đồng dữ liệu

**Ngày:** 2026-12-01

**Bối cảnh:** Theo hồ sơ MKT-07 (Phần A), Marketing muốn dùng điểm đón, điểm trả, giờ đi và số điện thoại để nhận diện hành khách thường đi cùng tuyến và gửi SMS khuyến mãi, nhằm tăng 10% chuyến lặp lại trong quý I/2027. Đã cân nhắc lợi ích kinh doanh với nguy cơ dùng dữ liệu chuyến đi sai mục đích, vi phạm quyền riêng tư và gửi quảng cáo khi khách chưa đồng ý. Không có tín hiệu leo thang lên Hội đồng vì dữ liệu không rời khỏi CaseCo, không chia sẻ cho bên thứ ba và nằm trong phạm vi quản lý của Trưởng khối Vận hành; vì vậy giữ ở tầng Owner và chỉ chấp thuận có điều kiện, không cho phép gửi SMS ngay. (Hồ sơ MKT-07, Phần A.)

**Điều kiện:**
- DPO và Trưởng Pháp chế — trước 12/12/2026: Xác nhận bằng văn bản căn cứ pháp lý và phạm vi đồng ý của khách hàng cho việc phân tích tuyến đi để gửi SMS quảng cáo. Bằng chứng: Phiếu rà soát pháp lý, bản ghi đồng ý có thể đối soát với danh sách gửi.
- Steward dữ liệu chuyến đi — trước 13/12/2026: Kiểm tra danh sách khách đi tuyến lặp lại, loại số trùng, dữ liệu sai và khách không đủ điều kiện nhận quảng cáo. Bằng chứng: Báo cáo đối soát và thống kê số bản ghi trước/sau lọc, không công khai dữ liệu cá nhân không cần thiết.
- Trưởng Data Engineering — trước 14/12/2026: Hoàn thành phân quyền truy cập tối thiểu, ghi log và kiểm thử cơ chế từ chối nhận SMS; tất cả trường hợp kiểm thử bắt buộc phải đạt. Bằng chứng: Biên bản kiểm thử quyền truy cập, log gửi thử và kết quả thử nghiệm từ chối nhận.
- Trưởng Marketing và DPO — trước lần gửi đầu tiên dự kiến 15/12/2026: Duyệt nội dung, tần suất và đối tượng nhận SMS; không gửi khi thiếu bằng chứng đồng ý hoặc còn điều kiện chưa đạt. Bằng chứng: Checklist duyệt chiến dịch có xác nhận của owner.

**Căn cứ pháp lý:** Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15: Các yêu cầu về sự đồng ý khi xử lý dữ liệu cá nhân và bảo vệ dữ liệu cá nhân trong hoạt động quảng cáo (đặc biệt Điều 9 và Điều 28).
Nghị định 91/2020/NĐ-CP về chống tin nhắn rác: Quy định đối với SMS quảng cáo, bao gồm yêu cầu về đồng ý và cơ chế từ chối nhận.
Việc áp dụng cụ thể phải được DPO và Trưởng Pháp chế xác nhận trước khi triển khai; quyết định nội bộ không thay thế đánh giá pháp lý.


**Bằng chứng:** Hồ sơ MKT-07; ghi chép phiên họp trong ngay-02/lab-hoi-dong.md

**Xem lại khi nào:** 2027-01-15

**Thay thế quyết định:** không
