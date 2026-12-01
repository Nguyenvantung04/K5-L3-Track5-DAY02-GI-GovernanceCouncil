# Ngày 2 · Lab 2 · Phiên hội đồng dữ liệu

Nhóm  · ngày 2026-12-01 · ví dụ hư cấu ở CaseCo, hồ sơ đề xuất MKT-07.

## Phân vai

| Vai | Người giữ vai |
| --- | --- |
| Chủ tịch hội đồng (trưởng văn phòng governance) | @BSFactor |
| Trưởng Marketing | @nguyenquangtiep |
| Trưởng khối Vận hành (owner dữ liệu chuyến đi) | @phamtuan2xx3-alt |
| Steward dữ liệu chuyến đi | @NguyenQuangDao |
| DPO (nhân sự bảo vệ dữ liệu cá nhân) | @thbao4545 |
| Trưởng Data Engineering (custodian) | @uscalurn |
| Quan sát viên | @Nguyenvantung04 |

## Ghi chép phiên họp

- **Chủ tịch** (mở phiên, đọc nghị trình và quy chế): - vấn đề sử dụng dữ liệu trong công ty 
- đưa dữ liệu khách hàng ra ngoài công ty 
sau phiên họp cần đạt gì :
 chốt quyết định trong phiên 1 quyết định ai ký
- **Trưởng Marketing** (trình bày hai phần của đề xuất): hai đề xuất : 
+gửi sms khuyến mãi 
+ danh sách khách đi sân bay cho đối tác , gửi bảo hiểm 
điều mong muốn :  
2 đề xuất được duyệt trong hôm nay 
- **Steward** (dữ liệu có dùng được không): phần A:
+dữ liệu có thể sử dụng , đón , trả , đi , số điện thoại,
+định nghĩa như nào là điểm đón trả 
+ lọc bỏ các số điện thoại rác , chỉ đi 1 2 lần 
Phần B :
+ dữ liệu này không phù hợp để đưa ra ngoài cho đối tác , phải chuyển phần đánh giá pháp lý cho DPO và  quyền quyết định cho hội đồng 
- **DPO** (căn cứ pháp lý cho từng phần): + đề xuất , A có thể làm điều cần làm là: thông báo cho khách hàng , xin khách hàng đồng ý 
+ khách hàng có lựa chọn từ chối quảng cáo 
+ đánh giá đữ liệu dùng trong phiên A có dính đến dữ liệu nhạy cảm cá nhân không , lập hồ sơ đánh giá tác động
B : từ chối làm , vì vi phạm quyền mua bán dữ liệu cá nhân trong luật nhà nước 
- **Data Engineering** (phương án kỹ thuật): có thể lọc khách hàng mà không cần đưa dữ liệu thô cho bên mark , và lọc khách hàng cho phép mình gửi thông tin , thời gian triển khai 3 ngày 
- **Owner (trưởng khối Vận hành)** (ý kiến của owner): + đối với phần A đồng ý mục tiêu kinh doanh ĐK ( bên DPO và Mark : phối hợp xác nhận KH đồng ý với mục đích quảng cáo , data e : đảm bảo dữ liệu cần thiết và hạn chế quyền truy cập dữ liệu khi khách hàng từ chối )
+ phần B không đồng ý : đữ liệu cá nhân không thể tự ý bán , nên được đưa lên hội đồng xem xét và đưa raquyết định phù hợp 
- **Cả hội đồng** (thảo luận; chủ tịch hỏi từng người): - trưởng Mark : khi đưa dữ liệu ra ngoài khi đưa càng nhiều thì tăng doanh thu hơn 
- DPO : khi đưa thông tin cho người khác , sẽ bị phạt gấp 10 lần so với lợi nhận thu được từ việc bán thông tin 
- owner : việc bán dữ liệu liên quan đến 3 bên : bên mua , khách hàng , cty , nếu khách hàng đồng ý thì chia lợi nhuận 3 mối quan hệ win - win 
- DPO : nếu dính đến tiền là bị vi phạm pháp luật 
- steward : về dữ liệu và kỹ thuật có thể trích xuất , nhưng cần DPO và hội đồng quyết định 
- DPO : dữ liệu khách hàng từ chuyến bay có thể liên quan đến , chỗ ở là nơi dữ liệu nhạy cảm của khách hàng nên cần tìm hiểu hơn 
- **Chủ tịch chốt:** phần A : phần A làm do owner toàn quyền , Owner ký 
Phần B : phần B không làm , steward ký 

## Hai quyết định

- Phần A: `capstone/quyet-dinh/0002-sms-khuyen-mai-theo-tuyen.md`, người ký: Trưởng khối Vận hành
- Phần B: `capstone/quyet-dinh/0003-chia-se-doi-tac-bao-hiem.md`, người ký: Chủ tịch hội đồng dữ liệu

## RACI 5 quyết định

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến |  | I | A | C | I | C |  | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh | I | C | I | A | C | C |  | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi |  | I | A |  | R | C | C | C |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | R | C | C | I |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | I | C | I | C | C | C |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Tách đúng hai tầng | 2 | Phần A do Owner (TK Vận hành) quyết; Phần B do Hội đồng dữ liệu quyết |
| Mỗi quyết định một người ký | 2 | Biên bản 0002 ghi 1 người ký (TK Vận hành); Biên bản 0003 ghi 1 người ký (Chủ tịch HĐ). |
| Căn cứ pháp lý cho Phần B | 2 | Đã nêu rõ quy định cấm mua bán dữ liệu cá nhân và vượt mục đích thu thập ban đầu. |
| Điều kiện cho Phần A | 2 | Đủ ít nhất 2 điều kiện kiểm tra được (lọc opt-out, chuẩn hóa SĐT/tuyến) và có ngày xem lại cụ thể. |
| RACI 5 quyết định | 2 | Cả 5 dòng đều có duy nhất 1 chữ A và phân đúng vai trò theo quy chế. |
| Tổng | 10/10 | |
