# Báo cáo nhóm · Mổ xẻ một sự cố

Với mỗi kết luận, ghi chi tiết làm căn cứ và số trang trên báo cáo NASA Phase I. TV2 đối chiếu từng kết luận với nguồn, mỗi bằng chứng chỉ tính điểm một lần theo [Rubric](../../Rubric.md).

- **Nhóm:** MoiNgay1Ten
- **Thành viên:** TV1, TV2, TV3 (xem [phân công](../../TEAM.md))
- **Ca được giao:** [Mars Climate Orbiter (NASA, 1999)](../../docs/ho-so-ca/mars-climate-orbiter.md)

> [!TIP]
> Viết theo lối không đổ lỗi (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo

- **Kết luận:** Nhóm xác định quyết định còn thiếu là yêu cầu mở hồ sơ ISA, xác minh và xử lý bất thường trước khi tiếp tục dùng dữ liệu.
- **Con số đáng chú ý nhất:** Trong vòng một tuần kể từ khi đội vận hành bắt đầu dùng tệp AMD đúng định dạng, dấu hiệu sai lệch đã xuất hiện. [NASA, tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18)
- **Đề nghị:** Navigation Team Lead phê duyệt và triển khai kiểm soát đơn vị dữ liệu theo đặc tả SIS trước ngày 01/04/1999 (thời hạn đề xuất hồi cứu của nhóm).

## Dòng thời gian

Báo cáo cho phép ước lượng thời gian từ khi dùng tệp đến khi thấy dấu hiệu sai lệch. Ngày lỗi xuất hiện lần đầu và ngày đóng hồ sơ ISA chưa xác định được từ các nguồn dưới đây.

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn |
|---|---|---|---|
| Bốn tháng đầu hành trình | Đội dẫn đường chưa sử dụng tệp AMD mặt đất để xác định quỹ đạo. | Đội vận hành dẫn đường | [NASA, tr. 17–18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18) |
| Trong vòng một tuần sau khi bắt đầu dùng tệp đúng định dạng vào tháng 4/1999 | Đội vận hành nhận thấy dữ liệu trong tệp có dấu hiệu bất thường. | Đội vận hành dẫn đường | [NASA, tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18) |
| Nguồn không ghi ngày | Đội trao đổi về dữ liệu mâu thuẫn qua email. | Đội vận hành dẫn đường | [NASA, tr. 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22) |
| 23/9/1999 | Tín hiệu sóng mang cuối cùng từ tàu được ghi nhận khoảng 09:04:52 UTC. | Trạm thu mặt đất | [NASA, tr. 6](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=6) |
| 10/11/1999 | Công bố báo cáo điều tra giai đoạn I. | Ban điều tra sự cố | [NASA, trang bìa](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=1) |

**Độ trễ phát hiện:** Trong vòng một tuần kể từ khi bắt đầu sử dụng tệp AMD đúng định dạng. Chưa đủ dữ kiện xác định độ trễ tính từ thời điểm lỗi xuất hiện lần đầu.

## Phần A · Phiếu mổ xẻ

- **A1 · Sự cố.** Trong một câu, nêu hoạt động đang diễn ra, điều đã xảy ra và kết quả quan sát được.
- **A2 · Lỗi kỹ thuật.** Ghi tệp hoặc bước xử lý liên quan, yêu cầu trong đặc tả và điểm khác biệt quan sát được. Kèm số trang làm căn cứ.
- **A3 · Người thấy dấu hiệu và thời điểm.** Ghi chức danh hoặc nhóm, dấu hiệu họ thấy và mốc thời gian nguồn xác nhận. Nếu nguồn chỉ nêu khoảng thời gian, giữ nguyên mức độ chính xác đó.

| # | Câu hỏi | Trả lời | Bằng chứng |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Trong quá trình dẫn đường và đưa tàu Mars Climate Orbiter vào quỹ đạo sao Hỏa, dữ liệu xung lực từ hệ thống mặt đất sử dụng sai đơn vị đo so với đặc tả giao tiếp, dẫn đến sai lệch ước lượng quỹ đạo và khiến tàu đi vào khí quyển sao Hỏa ở độ cao quá thấp rồi mất tín hiệu vào ngày 23/9/1999. | Dữ liệu xung lực mặt đất không khớp đơn vị quy định gây sai lệch quỹ đạo và mất liên lạc cuối cùng lúc 09:04:52 UTC ngày 23/9/1999 khi tàu tiếp cận sao Hỏa. [NASA, tr. 6](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=6) · [tr. 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13) |
| 2 | Lỗi gì tồn tại? | **Tệp/bước xử lý:** Tệp dữ liệu xung lực mặt đất (AMD) và bước chuyển đổi/tiếp nhận dữ liệu phục vụ xác định quỹ đạo.<br><br>**Yêu cầu đặc tả:** Đặc tả giao tiếp (SIS) quy định giá trị xung lực trao đổi giữa hệ thống mặt đất và phần mềm dẫn đường phải dùng đơn vị hệ mét (`N·s`).<br><br>**Điểm khác biệt quan sát được:** Giá trị xung lực được xuất ra theo đơn vị hệ Anh (`lbf·s`) nhưng được sử dụng như giá trị `N·s` (lệch hệ số quy đổi khoảng `4,45` lần), làm sai lệch kết quả tính toán quỹ đạo. | Tệp dữ liệu xung lực mặt đất xuất giá trị theo đơn vị `lbf·s` thay vì `N·s` theo đặc tả giao tiếp, tạo độ lệch lớn trong quá trình xác định quỹ đạo. [NASA, tr. 16](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=16) |
| 3 | Ai đã thấy, khi nào? | **Đội vận hành dẫn đường** thấy dấu hiệu bất thường trong tệp dữ liệu trong vòng một tuần sau khi bắt đầu sử dụng tệp đúng định dạng vào tháng 4/1999, và sau đó trao đổi qua email về dữ liệu mâu thuẫn (thời điểm trao đổi email không ghi ngày cụ thể trong nguồn). | Đội vận hành dẫn đường ghi nhận dấu hiệu bất thường trong vòng một tuần kể từ khi dùng tệp đúng định dạng vào tháng 4/1999 và trao đổi qua email khi thấy dữ liệu mâu thuẫn. [NASA, tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18) · [tr. 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22) |
| 4 | Quyết định nào đã không được ra? | Quyết định bắt buộc mở hồ sơ ISA, xác minh và xử lý bất thường trước khi tiếp tục sử dụng dữ liệu. | Khi phát hiện dữ liệu mâu thuẫn, nhóm vận hành trao đổi qua email. Báo cáo nêu quy trình ISA chính thức tại đoạn mô tả sự việc này. [NASA, tr. 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22) |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó? Ghi một chức danh và lý do. | Project Manager (Giám đốc dự án) – Owner, vì chịu trách nhiệm quản lý rủi ro, điều phối các bộ phận và thực thi quy trình ISA. | Chức danh và vai trò do nhóm đề xuất dựa trên mô tả về phối hợp giữa các bộ phận và theo dõi bất thường. [NASA, tr. 21–22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=21) |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | Kiểu gần nhất theo suy luận của nhóm: Mua công cụ trước khi có vai trò<br>Dấu hiệu có thể đo trước: So sánh dữ liệu do tàu tạo ra với dữ liệu tracking có thể đã phát hiện vấn đề đơn vị sớm. Các nghiệm quỹ đạo không thống nhất; nghiệm chỉ dùng Doppler cho thấy đường bay gần Sao Hỏa hơn. Trong vòng khoảng một tuần sau khi dùng tệp AMD đúng định dạng, dữ liệu bất thường đã xuất hiện. Có thể đặt ngưỡng kiểm tra: nếu các nghiệm quỹ đạo lệch nhau vượt ngưỡng hoặc đơn vị khác đặc tả SIS thì phải dừng và rà soát.<br>Vì sao dấu hiệu này phù hợp: Các công cụ/quy trình đã tồn tại: đặc tả SIS, hệ thống ISA, dữ liệu tracking và các phương pháp xác định quỹ đạo. Nhưng việc vận hành các công cụ đó chưa gắn chặt với một vai trò có quyền theo dõi, kiểm tra và buộc xử lý. Theo suy luận của nhóm, dấu hiệu là có dữ liệu mâu thuẫn nhưng không có bản ghi ISA hoặc người chịu trách nhiệm đẩy vấn đề đến khi đóng. | NASA ghi rằng khi phát hiện dữ liệu mâu thuẫn, nhóm dùng email để xử lý thay vì quy trình ISA chính thức — tr. 22. NASA ghi rằng việc không sử dụng đầy đủ hệ thống theo dõi vấn đề khiến sự cố “lọt qua các khe” — tr. 22. NASA quan sát thấy thiếu Mission Assurance Manager; vai trò này lẽ ra có thể kiểm tra tệp AMD theo SIS và theo dõi việc giải quyết ISA — tr. 28. NASA cũng khuyến nghị xác định rõ vai trò và trách nhiệm của tổ chức systems engineering — tr. 21. [tr. 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13) · [tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18) · [tr. 21](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=21) · [tr. 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22) · [tr. 28](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=28) |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ. Ước đoán ghi khoảng và giả định. | Thiệt hại trực tiếp: Mất tàu.<br>Chi phí làm lại: Công sức điều tra sự cố, rà soát phần mềm/dữ liệu, kiểm tra đặc tả đơn vị và xây dựng khuyến nghị cho nhiệm vụ sau.<br>Cơ hội bị lỡ: Không thực hiện được mục tiêu quan sát thời tiết Sao Hỏa và vai trò chuyển tiếp liên lạc cho Mars Polar Lander.<br>Khoảng ước tính: Chưa đủ dữ kiện để quy đổi thành giá trị tiền.<br>Giả định: Không tự thêm giá tàu, chi phí phóng, tiền nhân sự hoặc giá trị khoa học nếu NASA không cung cấp trong hồ sơ. | Thiệt hại và mục tiêu nhiệm vụ: NASA, tr. 6 và 13.<br>Công việc điều tra và khuyến nghị: NASA, tr. 15–18.<br>Không đủ dữ kiện để tính tiền: các trang đã dẫn chưa đủ dữ kiện về đơn giá và khối lượng. [NASA, tr. 6 và 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=6) |

## Phần B · Thẻ kiểm soát

Mỗi thẻ phải có ngưỡng kiểm tra được, một chức danh ký, cách tự động hóa và bằng chứng lưu lại. Chi phí và rủi ro được so sánh trên cùng kỳ và đơn vị tiền tệ.

### Thẻ 1 – TV1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Kiểm soát và xử lý bất thường theo quy trình ISA. |
| Đặt ở đâu | Bước kiểm tra dữ liệu trước khi sử dụng để xác định quỹ đạo. |
| Ngưỡng hoặc điều kiện | Khi có ít nhất một kết quả kiểm thử không đạt đặc tả SIS hoặc một bất thường đã được xác nhận nhưng chưa có hồ sơ ISA, bắt buộc mở hồ sơ ISA và tạm dừng sử dụng dữ liệu liên quan. |
| Người ký (một chức danh) | Project Manager (Giám đốc dự án). |
| Tự động thế nào | Hệ thống tự động phát hiện sai lệch, tạo hồ sơ ISA, gửi cảnh báo và chặn dữ liệu liên quan cho đến khi được phê duyệt. |
| Bằng chứng để lại | Nhật ký sai lệch, mã hồ sơ ISA, thời điểm phát hiện, kết quả xử lý và bản ghi phê duyệt. |
| Đáng làm không | Giả định trong một nhiệm vụ có 100 lần kiểm tra, chi phí 50 USD/lần: 50 × 100 = 5.000 USD. Rủi ro kỳ vọng: 1% × 1.000.000 = 10.000 USD. Kiểm soát đáng xem xét nếu ngăn được phần lớn thiệt hại kỳ vọng. |

### Thẻ 2 – TV2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Kiểm tra đơn vị dữ liệu theo đặc tả giao tiếp SIS. |
| Đặt ở đâu | Bước tiếp nhận dữ liệu AMD trước khi đưa vào hệ thống tính toán quỹ đạo. |
| Ngưỡng hoặc điều kiện | 100% dữ liệu xung lực phải đúng đơn vị N·s; phát hiện một trường sai đơn vị hoặc không xác định được đơn vị thì từ chối tiếp nhận. |
| Người ký (một chức danh) | Navigation Team Lead (Trưởng nhóm dẫn đường). |
| Tự động thế nào | Kiểm tra đơn vị từng tệp. Trước khi nhận lô, chạy mẫu chuẩn qua cùng bước chuyển đổi. Ví dụ đề xuất dùng đầu vào 1 lbf·s, kỳ vọng 4,45 N·s khi làm tròn hai chữ số. Nếu hệ thống trả về 1,00 N·s dù nhãn đúng, tự động chặn lô và cảnh báo. |
| Bằng chứng để lại | Lưu mã tệp, mã mẫu thử, phiên bản bộ kiểm, giá trị kỳ vọng và thực tế, quyết định nhận hoặc chặn, thời điểm và bản ghi phê duyệt. |
| Đáng làm không | Giả định 100 lần kiểm tra/nhiệm vụ, chi phí 20 USD/lần: 20 × 100 = 2.000 USD. Rủi ro kỳ vọng: 1% × 1.000.000 = 10.000 USD. Đáng xem xét nếu kiểm soát ngăn được lỗi sai đơn vị. |

### Thẻ 3 – TV3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Đối chiếu độc lập kết quả xác định quỹ đạo. |
| Đặt ở đâu | Bước xác minh kết quả tính toán trước khi phê duyệt điều chỉnh quỹ đạo. |
| Ngưỡng hoặc điều kiện | Giả định cho bài tập. So sánh độ cao cận điểm dự báo cho cùng lần tiếp cận, cùng mốc tham chiếu và đơn vị km. A là nghiệm chính, B là nghiệm đối chiếu độc lập. Với B dương, tính 100 × abs(A − B) / B. Chặn phê duyệt và mở hồ sơ nếu vượt 1%, thiếu nghiệm hoặc B ≤ 0. Với B = 200 km, A = 202 km vừa bằng ngưỡng, A = 203 km cho 1,5% và phải chặn. |
| Người ký (một chức danh) | Chief Engineer (Kỹ sư trưởng). |
| Tự động thế nào | Hệ thống chạy hai phép tính độc lập, so sánh kết quả, cảnh báo và chặn phê duyệt khi vượt ngưỡng. |
| Bằng chứng để lại | Lưu mã lần tiếp cận, thời điểm, hai giá trị A và B theo km, phương pháp tính, tỷ lệ sai lệch hoặc lý do không tính được, cảnh báo và bản ghi phê duyệt xử lý. |
| Đáng làm không | Giả định 100 lần kiểm tra/nhiệm vụ, chi phí 80 USD/lần: 80 × 100 = 8.000 USD. Rủi ro kỳ vọng: 1% × 1.000.000 = 10.000 USD. Đáng xem xét nếu mức giảm rủi ro đủ bù chi phí. |

## Đề xuất của nhóm

**Kiểm soát được đề cử và lý do:** Thẻ 2 – Kiểm tra đơn vị dữ liệu theo đặc tả giao tiếp SIS. Chi phí giả định là 2.000 USD/nhiệm vụ, thấp hơn thẻ 1 (5.000 USD) và thẻ 3 (8.000 USD). Kiểm soát có khả năng ngăn lỗi sai đơn vị ngay tại đầu vào và có lợi về kinh tế nếu giảm trên 20% thiệt hại kỳ vọng. Cần kiểm thử cả trường hợp nhãn đơn vị đúng nhưng giá trị sai.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Triển khai và kiểm thử cơ chế kiểm tra đơn vị dữ liệu tự động theo đặc tả SIS. | Navigation Team Lead (Trưởng nhóm dẫn đường) | Trước 01/04/1999 (mốc đề xuất hồi cứu) | Cao |
