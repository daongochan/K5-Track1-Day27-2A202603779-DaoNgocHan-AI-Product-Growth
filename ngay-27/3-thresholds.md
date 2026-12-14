# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Tỷ lệ kích hoạt tuần đầu | ≥ 35% | 25% – < 35% | < 25% | NGÀNH: Lenny Rachitsky SaaS Activation Survey (trung vị 30%, dải B2C Freemium 25%–40%) & Mixpanel Product Benchmarks (trung vị tác vụ sâu 17%) · kiểm tra 14/12/2026 | Người dùng mới cần vượt trung vị ngành (≥ 35%) ngay trong 7 ngày đầu mới đủ phễu chạm trần 3 cuộc họp miễn phí, còn rơi xuống dưới đáy B2C Freemium (< 25%) tức là hơn 3/4 lượt đăng ký gãy ngay ở bước ghi âm đầu tiên. |
| L2 | Tỷ lệ giữ chân tuần kế tiếp (W1 Retention) | ≥ 30% | 20% – < 30% | < 20% | NGÀNH: Mixpanel Product Benchmarks (trung vị giữ chân tuần đầu 28%) · kiểm tra 14/12/2026 | Nhịp họp tự nhiên là hằng tuần nên giữ chân tuần kế tiếp phải vượt trung vị 28% của Mixpanel (≥ 30%) mới hình thành thói quen dùng hết 3 cuộc họp miễn phí, còn dưới 20% cho thấy người dùng chỉ thử vì tò mò một lần rồi bỏ. |
| L3 | Chi phí AI nhóm 10% dùng nặng nhất (quy đổi tháng) | ≤ 85.000đ/tháng | > 85.000đ – 99.000đ/tháng | > 99.000đ/tháng | TỰ TÍNH: xem phép tính L3 | Với gói đồng giá 99.000đ/tháng ở Khối 1, nhóm 10% dùng nặng ở mức cơ sở 85.000đ đã sát trần doanh thu nên vượt 85.000đ là cảnh báo ăn mòn biên gộp, và vượt 99.000đ nghĩa là mỗi thuê bao dùng nặng đang gây lỗ gộp trực tiếp hằng tháng. |
| O1 | Tỷ lệ chuyển đổi Miễn phí sang Trả tiền (30 ngày) | ≥ 6,5% | 3,5% – < 6,5% | < 3,5% | TỰ TÍNH: xem phép tính O1 · NGÀNH: RevenueCat State of Subscription Apps 2025 (trung vị Freemium D35 2,1%) · kiểm tra 14/12/2026 | Vì mỗi người dùng miễn phí đốt 2.500đ/tháng chi phí AI (Khối 1), tỷ lệ chuyển đổi dưới 3,5% (kể cả đạt trung vị 2,1% của RevenueCat) sẽ để hơn 28,4 người miễn phí ăn sạch 71.000đ lãi gộp của 1 thuê bao trả tiền, và cần ≥ 6,5% để ghìm phần gánh miễn phí dưới 36.000đ/thuê bao. |
| O2 | Chi phí AI tổng hợp trên mỗi thuê bao trả tiền (quy đổi tháng) | ≤ 29.000đ/tháng | > 29.000đ – 46.500đ/tháng | > 46.500đ/tháng | TỰ TÍNH: xem phép tính O2 | Muốn hoàn vốn CAC 420.000đ trong ≤ 6 tháng trên giá gói 99.000đ thì tổng chi phí AI gánh trên mỗi thuê bao trả tiền không được vượt 29.000đ/tháng, và nếu vượt 46.500đ/tháng thì lãi gộp ròng tụt dưới 52.500đ làm thời gian hoàn vốn kéo dài quá 8 tháng. |
| O3 | Chi phí quảng cáo trên mỗi khách trả tiền mới (Paid CAC) | ≤ 366.000đ | > 366.000đ – 426.000đ | > 426.000đ | TỰ TÍNH: xem phép tính O3 | Khi tính thực tế mỗi thuê bao trả tiền gánh tối thiểu 4 người miễn phí hoạt động (lãi gộp ròng 61.000đ/tháng) thì CAC phải ≤ 366.000đ mới hoàn vốn trong 6 tháng, còn vượt 426.000đ thì chắc chắn vỡ mốc hoàn vốn 6 tháng ngay cả khi chi phí AI miễn phí bằng 0. |
| G1 | Tỷ lệ rời bỏ gói trả tiền hằng tháng (Monthly Paid Churn) | ≤ 5,6%/tháng | > 5,6% – 8,5%/tháng | > 8,5%/tháng | TỰ TÍNH: xem phép tính G1 · NGÀNH: RevenueCat State of Subscription Apps 2025 (giữ chân 12 tháng app AI 21,1%) · kiểm tra 14/12/2026 | Với lãi gộp tối đa 71.000đ/tháng và CAC 420.000đ (Khối 1), khách trả tiền phải ở lại ≥ 17,75 tháng (churn ≤ 5,6%/tháng) mới đạt LTV/CAC ≥ 3, còn vượt 8,5%/tháng sẽ đẩy LTV/CAC xuống dưới 2 và trượt về vùng trung vị ngành AI chật vật của RevenueCat (12,2%/tháng). |
| G2 | Thời gian hoàn vốn CAC thực tế (CAC Payback) | ≤ 6,0 tháng | > 6,0 – 9,0 tháng | > 9,0 tháng | TỰ TÍNH: xem phép tính G2 | Mục tiêu Khối 1 yêu cầu hoàn vốn CAC ≤ 6,0 tháng (mức cơ sở chưa gánh miễn phí đã là 5,92 tháng), còn vượt 9,0 tháng sẽ ăn gần hết tuổi thọ trung bình của thuê bao B2C (11,8 tháng ở ngưỡng churn 8,5%) trước khi kịp sinh lời. |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### L3

- Dữ liệu Khối 1: Giá gói tháng = 99.000đ; chi phí AI bình quân người trả tiền = 28.000đ/tháng; chi phí AI của 10% người trả tiền dùng nặng nhất = 85.000đ/tháng.
- Chi phí AI bình quân của 90% người trả tiền còn lại = (28.000 − 0,10 × 85.000) ÷ 0,90 = 19.500 ÷ 0,90 ≈ 21.667đ/tháng.
- Mốc Xanh lấy theo mức cơ sở đang kiểm soát được ở Khối 1: L3 ≤ 85.000đ/tháng (biên đóng góp riêng trên người dùng nặng = 99.000 − 85.000 = 14.000đ/tháng > 0).
- Điểm gãy lỗ gộp trực tiếp (ngưỡng Đỏ): Khi chi phí AI của người dùng nặng vượt giá gói = 99.000đ/tháng (99.000 − 99.000 = 0đ, từ đồng 99.001 trở đi mỗi khách dùng nặng gây lỗ gộp trực tiếp và kéo trung bình nhóm trả tiền lên ≥ 0,90 × 21.667 + 0,10 × 99.000 = 29.400đ/tháng, vượt trần 29.000đ của mục tiêu hoàn vốn 6 tháng).

### O1

- Dữ liệu Khối 1: Lãi gộp riêng mỗi thuê bao trả tiền (trước khi gánh miễn phí) = 99.000 − 28.000 = 71.000đ/tháng; chi phí AI mỗi người dùng miễn phí = 2.500đ/tháng; CAC = 420.000đ.
- Điểm gãy âm lãi gộp (ngưỡng Đỏ): Số người miễn phí tối đa mà 1 thuê bao trả tiền gánh được trước khi lãi gộp về 0 = 71.000 ÷ 2.500 = 28,4 người → Tỷ lệ chuyển đổi hoà vốn lãi gộp = 1 ÷ (1 + 28,4) ≈ 3,40% (làm tròn ngưỡng Đỏ < 3,5%; cho thấy mức trung vị Freemium 2,1% của RevenueCat sẽ gây lỗ gộp âm).
- Mốc Xanh (giữ thời gian hoàn vốn CAC không vượt 12 tháng khi gánh gói miễn phí): Lãi gộp ròng cần giữ ≥ 420.000 ÷ 12 = 35.000đ/tháng → Phần chi phí AI miễn phí tối đa mỗi thuê bao trả tiền gánh = 71.000 − 35.000 = 36.000đ/tháng → Tối đa 36.000 ÷ 2.500 = 14,4 người miễn phí trên 1 thuê bao trả tiền → Tỷ lệ chuyển đổi cần đạt ≥ 1 ÷ (1 + 14,4) ≈ 6,49% ≈ 6,5%.

### O2

- Dữ liệu Khối 1: Giá gói = 99.000đ/tháng; CAC = 420.000đ; mục tiêu công ty hoàn vốn CAC ≤ 6 tháng.
- Lãi gộp ròng tối thiểu trên mỗi thuê bao trả tiền để hoàn vốn CAC 420.000đ trong 6 tháng = 420.000 ÷ 6 = 70.000đ/tháng.
- Mốc Xanh của chi phí AI tổng hợp trên mỗi thuê bao trả tiền: O2 ≤ 99.000 − 70.000 = 29.000đ/tháng.
- Ngưỡng Đỏ (khi thời gian hoàn vốn ở mức CAC 420.000đ bị kéo vượt 8 tháng): Lãi gộp ròng tụt xuống dưới 420.000 ÷ 8 = 52.500đ/tháng → O2 > 99.000 − 52.500 = 46.500đ/tháng.

### O3

- Dữ liệu Khối 1: Lãi gộp riêng người trả tiền = 99.000 − 28.000 = 71.000đ/tháng; chi phí AI mỗi người miễn phí = 2.500đ/tháng; mục tiêu hoàn vốn CAC ≤ 6 tháng.
- Ngưỡng Đỏ tuyệt đối (ngay cả khi phần gánh miễn phí bằng 0): CAC tối đa để còn có thể hoàn vốn trong 6 tháng = 71.000 × 6 = 426.000đ (vượt 426.000đ là chắc chắn vỡ mục tiêu 6 tháng; mức hiện tại của Khối 1 là 420.000đ đã sát trần này).
- Mốc Xanh thực tế (khi 1 thuê bao trả tiền gánh mức lành mạnh 4 người dùng miễn phí hoạt động, tốn 4 × 2.500 = 10.000đ/tháng): Lãi gộp ròng còn 71.000 − 10.000 = 61.000đ/tháng → CAC an toàn để hoàn vốn trong ≤ 6 tháng = 61.000 × 6 = 366.000đ.

### G1

- Dữ liệu Khối 1: Lãi gộp cơ sở mỗi thuê bao trả tiền = 99.000 − 28.000 = 71.000đ/tháng (tính LTV theo lãi gộp, không tính trên doanh thu 99.000đ); CAC = 420.000đ; mục tiêu công ty LTV/CAC ≥ 3.
- LTV lãi gộp tối thiểu cần đạt = 3 × 420.000 = 1.260.000đ → Số tháng duy trì gói trả tiền trung bình cần đạt = 1.260.000 ÷ 71.000 ≈ 17,75 tháng.
- Mốc Xanh của tỷ lệ rời bỏ hằng tháng: Churn ≤ 1 ÷ 17,75 ≈ 5,63% ≈ 5,6%/tháng.
- Ngưỡng Đỏ (khi LTV/CAC tụt xuống dưới 2, không đủ bù chi phí vận hành): LTV = 2 × 420.000 = 840.000đ → Số tháng ở lại = 840.000 ÷ 71.000 ≈ 11,83 tháng → Churn > 1 ÷ 11,83 ≈ 8,45% ≈ 8,5%/tháng (so với trung vị giữ chân năm 21,1% của app AI trên RevenueCat tương ứng churn kép 1 − 0,211^(1/12) ≈ 12,2%/tháng).

### G2

- Dữ liệu Khối 1: Giá gói = 99.000đ/tháng; chi phí AI người trả tiền = 28.000đ/tháng; CAC = 420.000đ; mục tiêu công ty hoàn vốn CAC ≤ 6,0 tháng.
- Thời gian hoàn vốn cơ sở tại Khối 1 (chưa tính phần gánh người miễn phí) = 420.000 ÷ (99.000 − 28.000) = 420.000 ÷ 71.000 ≈ 5,92 tháng → Đặt mốc Xanh ≤ 6,0 tháng khớp mục tiêu công ty.
- Ngưỡng Đỏ: Ở ranh giới churn 8,5%/tháng, tuổi thọ trung bình của thuê bao chỉ đạt 1 ÷ 0,085 ≈ 11,8 tháng; nếu thời gian hoàn vốn G2 > 9,0 tháng thì riêng việc thu hồi CAC đã ngốn > 9,0 ÷ 11,8 ≈ 76% vòng đời khách hàng (LTV/CAC < 11,8 ÷ 9,0 ≈ 1,31), nên đặt Vàng > 6,0 – 9,0 tháng và Đỏ > 9,0 tháng.
