# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply (Ứng dụng AI ghi âm và viết biên bản họp cá nhân)
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Tỷ lệ kích hoạt tuần đầu · hiện 34,0% (4.080/12.000 ngày đầu) · VÀNG

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Tỷ lệ kích hoạt tuần đầu | 34,0% (4.080 ÷ 12.000 ngày đầu) | ≥ 35% / 25% – < 35% / < 25% | NGÀNH | L2, O1 · trễ 2–4 tuần | VÀNG |
| BÁO SỚM | L2 | Tỷ lệ giữ chân tuần kế tiếp (W1 Retention) | 16,7% Đợt 3 (34% × 49%; nhóm W0 sập còn 13% ở W6) | ≥ 30% / 20% – < 30% / < 20% | NGÀNH | O1, G1 · trễ 3–6 tuần | ĐỎ |
| BÁO SỚM | L3 | Chi phí AI nhóm 10% dùng nặng nhất (quy đổi tháng) | Chưa có log phân vị theo user ở Khối 2 | ≤ 85.000đ / > 85.000đ – 99.000đ / > 99.000đ | TỰ TÍNH | O2, G2 · trễ 2–4 tuần | XÁM |
| VẬN HÀNH | O1 | Tỷ lệ chuyển đổi Miễn phí sang Trả tiền (30 ngày) | 5,1% (610 ÷ 12.000) | ≥ 6,5% / 3,5% – < 6,5% / < 3,5% | TỰ TÍNH · NGÀNH | O2, G2 · trễ 2–4 tuần | VÀNG |
| VẬN HÀNH | O2 | Chi phí AI tổng hợp trên mỗi thuê bao trả tiền | 64.885đ/tháng ((610×28k + 9.000×2,5k) ÷ 610) | ≤ 29.000đ / > 29.000đ – 46.500đ / > 46.500đ | TỰ TÍNH | G2 · trễ 2–4 tuần | ĐỎ |
| VẬN HÀNH | O3 | Chi phí quảng cáo trên mỗi khách trả tiền mới (Paid CAC) | Chưa tách chi quảng cáo 14 ngày của Đợt 3 | ≤ 366.000đ / > 366.000đ – 426.000đ / > 426.000đ | TỰ TÍNH | G2 · trễ 2–4 tuần | XÁM |
| KẾT QUẢ | G1 | Tỷ lệ rời bỏ gói trả tiền hằng tháng (Monthly Paid Churn) | Chưa hết kỳ gia hạn tháng của 610 thuê bao mới | ≤ 5,6% / > 5,6% – 8,5% / > 8,5% | TỰ TÍNH · NGÀNH | — | XÁM |
| KẾT QUẢ | G2 | Thời gian hoàn vốn CAC thực tế (CAC Payback) | 12,3 tháng (420.000 ÷ (99.000 − 64.885)) | ≤ 6,0 tháng / > 6,0 – 9,0 tháng / > 9,0 tháng | TỰ TÍNH | — | ĐỎ |

## 5 luật (⏹ = luật ngừng)

1. ⏹ [L1] NẾU L1 < 25% TRONG 2 đợt tuần liên tiếp VÀ mỗi đợt ≥ 50 đăng ký mới THÌ đóng băng tăng ngân sách quảng cáo mở mới, đưa bước kiểm tra micro và ghi thử lên màn hình chào mừng KHÔNG THÌ tuyệt đối không đổ thêm tiền quảng cáo mua lượt cài đặt hoặc hạ chuẩn cuộc họp dưới 5 phút.
2. [L2] NẾU L2 < 20% TRONG 2 đợt tuần liên tiếp VÀ mỗi đợt ≥ 50 đăng ký mới THÌ gọi phỏng vấn 15 người bỏ dùng tuần 2, bật đồng bộ lịch Google/Outlook nhắc ghi âm 5 phút trước giờ họp KHÔNG THÌ cấm bắn push notification đại trà mỗi ngày hoặc giảm giá ép mua gói sớm.
3. [L3] NẾU L3 > 99.000đ/tháng TRONG 2 tuần đo liên tiếp VÀ có ≥ 30 thuê bao trả tiền THÌ áp trần Fair-Use 30 giờ/tháng cho gói 99.000đ, chuyển họp > 60 phút sang mô hình nhẹ và mở gói mua thêm giờ KHÔNG THÌ tuyệt đối không hạ chất lượng mô hình của 90% khách còn lại hay khoá tài khoản đột ngột.
4. ⏹ [O2] NẾU O2 > 46.500đ/tháng TRONG 2 tuần đo liên tiếp VÀ có ≥ 30 thuê bao trả tiền THÌ tạm dừng cấp mô hình LLM đầy đủ cho gói miễn phí, chuyển sang bản mini và giới hạn 30 phút/cuộc KHÔNG THÌ cấm tăng giá đột ngột lên thuê bao trả tiền hiện hữu hoặc tặng thêm lượt miễn phí.
5. ⏹ [O3] NẾU O3 > 426.000đ TRONG 14 ngày liên tiếp VÀ tổng chi quảng cáo ≥ 10.000.000đ THÌ dừng ngay mọi nhóm quảng cáo có CAC > 426.000đ vào sáng thứ Hai, chỉ giữ nhóm ≤ 366.000đ KHÔNG THÌ tuyệt đối không bơm thêm ngân sách chờ thuật toán tự tối ưu hay giảm giá gói dưới 99.000đ.

- GUARDRAIL: Khi cắt giảm chi phí AI (L3, O2) thì L2 không được dưới 25% và G1 không vượt 5,6%/tháng (vi phạm phải hoàn tác sau 24 giờ); khi siết gói miễn phí đẩy O1 thì L1 không được rơi xuống dưới 30%.
- LUẬT CHẠY ĐẦU TIÊN: Luật 4 ⏹ chạy ngay sáng thứ Hai vì O2 thực tế vọt lên 64.885đ/thuê bao/tháng (9.000 người miễn phí đốt 22,5 triệu đ vượt cả 17,08 triệu đ của 610 thuê bao trả tiền), vượt ngưỡng đỏ 46.500đ/tháng xuyên suốt các tuần cuối kỳ trên 610 ≥ 30 thuê bao (kích hoạt kế tiếp Luật 2 vì L2 Đợt 3 tụt xuống 16,7% < 20% qua hơn 2 đợt liên tiếp với ~4.000 ≥ 50 đăng ký/đợt).

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L2 · Giữ chân tuần kế tiếp (W1 Retention) | ≥ 25% trên tổng đăng ký của 2 cohort tuần gần nhất | File xuất CSV cohort event log từ analytics và biên bản 15 cuộc gọi phỏng vấn người dùng bỏ dùng tuần 2 | FIX: Chuyển sang bot tự động vào phòng họp Google Meet/Zoom từ lịch đã đồng bộ thay vì bắt mở app bấm ghi thủ công (chỉ FIX 1 lần) |
| Ngày 60 | O2 · Chi phí AI tổng hợp trên mỗi thuê bao trả tiền | ≤ 38.000đ/thuê bao/tháng | Hoá đơn chi tiết API ASR/LLM tháng 2 đối soát với bảng thuê bao trả tiền hiệu lực trên cổng thanh toán | PIVOT: Bỏ hẳn gói miễn phí 3 cuộc họp lặp lại mỗi tháng, chuyển sang dùng thử 7 ngày đầu đời tài khoản kèm paywall cứng |
| Ngày 90 | G2 · Thời gian hoàn vốn CAC thực tế | ≤ 6,0 tháng | Báo cáo đối soát thực thu cổng thanh toán, tổng hoá đơn nhà cung cấp AI và sao kê chi tiêu Ads Manager quý 1 | KILL: Dừng toàn bộ mảng B2C cá nhân để đóng sản phẩm hoặc chuyển hẳn công nghệ lõi sang bán B2B theo hợp đồng ghế |

- KILL CRITERIA: Đến ngày 14/03/2027 (Cổng Ngày 90), nếu thời gian hoàn vốn CAC thực tế (G2) vẫn vượt 9,0 tháng hoặc tỷ lệ giữ chân tuần kế tiếp (L2) vẫn dưới 20% dù đã bỏ gói miễn phí định kỳ ở Ngày 60 thì dừng hoàn toàn sản phẩm B2C Keeply.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L3 · Chi phí AI nhóm 10% dùng nặng nhất (quy đổi tháng) | Gắn `user_id` và `meeting_id` vào từng request gọi API ASR/LLM trên production rồi chạy truy vấn phân vị P90 hằng tuần. | 28/12/2026 |
| O3 · Chi phí quảng cáo trên mỗi khách trả tiền mới (Paid CAC) | Nối tham số UTM từ Ads Manager vào bảng tài khoản và sự kiện thanh toán gói 99.000đ để tách khách trả tiền từ chiến dịch Đợt 3 khỏi khách tự nhiên. | 21/12/2026 |
| G1 · Tỷ lệ rời bỏ gói trả tiền hằng tháng (Monthly Paid Churn) | Tách báo cáo trạng thái gia hạn riêng cho 610 thuê bao trả tiền trên cổng thanh toán và chờ hết chu kỳ 30 ngày đầu cộng 7 ngày ân hạn. | 21/01/2027 |
