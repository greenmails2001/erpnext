# T-209 · Golden expected, SOP và UAT v0.1

29/11/2026 · Bộ dữ liệu tổng hợp để Finance/EVM tái tính và QA đối chứng implementation trên lab. Các phép tính dưới đây dựa trên F01–08/10–11/15–17 của T-186 v0.1 và các giả định ghi theo ca. Finance/EVM review độc lập trước khi QA dùng làm expected nghiệm thu. Mỗi ca có namespace riêng, trừ K07 tổng hợp các amount mẫu vào một WP mới. Điều kiện chạy gồm Company/Project thực nghiệm, quyền theo vai trò, app build và policy version được bàn giao, fixtures nguồn đã được QA xác nhận. [Ma trận](../02-fit-gap/t-209-cost-source-matrix-v0.1.md) · [Bằng chứng, C1–C5 và quyết định](../02-fit-gap/t-209-cost-source-evidence-v0.1.md) · [T-186](mention://comment/01a21c38-0ce4-7480-9987-7ea9a9e71297)

## Hệ quy chiếu

Company A dùng USD, Project A1 và A2, mỗi Project có CA/CBS đã duyệt và WP riêng. Company B dùng EUR, Project B1. Mặc định W1 thuộc A1. Mỗi source row hoặc event có mã ca cộng hậu tố A, B, C tăng theo trình tự. Kỳ P1 có status date 31/01/2026, cutoff 01/02/2026 00:00 UTC+07. P2 status date 28/02/2026, cutoff 01/03/2026 00:00 UTC+07. Nghiệp vụ P1 xảy ra trước 31/01, trừ khi ca đặt ngày cụ thể. Số tiền là net eligible theo base, chưa thuế thu hồi, trừ khi ca ghi khác. Ratio và tiền theo precision G3, không làm tròn khoản trung gian. Commit giá hợp đồng, AC giá ledger hoặc estimated actual hợp lệ, EV giá baseline. Khi không khai PMB/measurement/ETC, ô đó ngoài assertion của ca; sự kiện mua/ledger riêng có EV increment bằng 0.

## K01–K11 · Đầu vào và expected độc lập

### K01 · Nhận, trả và đóng PO vật tư

AT-11, AT-12 · T209-SOP-01 · CM-01/02/03/04. Ở P1, PO W1 10 × 10 = 100; nhận nhập kho 4, trả lại supplier 1, invoice linked phần 3, còn 3 trong kho trước khi điều chuyển 2 trong Company A rồi xuất dùng 2 giá 10. Hoàn kho một đơn vị đã xuất theo cùng nguồn/giá. Một PI dùng ngay riêng cho non-stock W1 bằng 18, đủ Project, expense account và thời điểm.

- C qua từng bước là 100 → 60 → 70 → 70 khi invoice phần đã nhận. Nếu đóng đúng 7 đơn vị còn lại, released 70 và C = 100 − 30 − 70 = 0. Yêu cầu native close không làm mất lịch sử nhận/trả.
- A của PO là 0 đến trước issue. Issue làm A +20. Return use làm A −10. Sau PI direct riêng, tổng A = 20 − 10 + 18 = 28. Cuối ca còn tồn 2 đơn vị từ phần nhận ròng. SLE, PI liên kết stock và GL của cùng voucher chỉ giải thích lineage, đủ một lần cho mỗi cost event.
- Đối chứng negative: đưa chi phí PR tồn kho 30, PI linked 30 hoặc Material Transfer vào AC làm số khác 28. EV do các chứng từ trên tăng 0. Chạy biến thể PI có Update Stock cho đường nhận trực tiếp, kết quả riêng cho tồn trước tiêu hao là A = 0.

### K02 · Landed cost, repost và trả/hủy

AT-11, AT-12, AT-15 · T209-SOP-01/05 · CM-01/04/19. Nhận 10 đơn vị giá 10. P1 xuất 4, AC 40 và đã publish S1. P2 kế toán duyệt LCV freight 20 phân đều theo lượng, source repost mang valuation 12. Fixture chọn treatment prospective của chênh lệch known P2 theo approval. Invoice freight ghi chi phí qua pathway vốn hóa của fixture.

- Delta tiêu hao 4 × (12 − 10) = 8. P2 lũy kế AC 48, phần freight vốn hóa còn trong tồn = 6 × 2 = 12. Tổng freight bridge 20 = 8 + 12. Cộng nguyên PI freight 20 vào AC đã điều chỉnh 48 sẽ sai.
- Nếu trả kho một đơn vị đã tiêu hao giá điều chỉnh 12 trong P2, A = 48 − 12 = 36, stock qty 7. Nếu đảo đúng lần issue 4 thay cho trả một, A = 48 − 48 = 0; hai biến thể độc lập. Kiểm cách native thể hiện cancel, return và repost bằng GL/SLE thực, QA giữ signed history hoặc net view nhất quán.
- Replay S1 vẫn A = 40. Nếu Finance chọn restatement do posting backdate, tạo snapshot riêng và giá trị cộng dồn trên basis restated là 48 trước trả, lineage giữ S1.

### K03 · Dịch vụ thuê ngoài theo giờ hoặc khối lượng

AT-05, AT-11, AT-12 · T209-SOP-03 · CM-02/04/06/09/10. PO 100 giờ × 8 = 800. P1 QS nghiệm thu 50 giờ, estimated actual ngoài sổ 400. Có Timesheet Detail costing 375 cho đúng 50 giờ, dùng làm evidence. P2 PI linked trùm 30 giờ, GL actual 270; cùng lúc chưa thực hiện thêm giờ. Lặp ca với 100 đơn vị công việc và UOM tương thích cho cùng phép tính.

- P1 C = 800 − 50 × 8 = 400 và A = 400. P2 giải trừ proxy 30 × 8 = 240, theo dõi chênh giá actual 270 − 240 = 30. Residual accrual = 160 và A = 270 + 160 = 430. C vẫn 400. Timesheet không cộng thêm 375.
- Biến thể provisional on-book: GL P1 +400; P2 GL giải trừ −240 và actual +270. Net GL 430, off-ledger bằng 0. Thiếu GL giải trừ trong biến thể này hoặc map PO/PR/PI mơ hồ thì giữ exception theo C3.
- Biến thể hủy PI ngoài sổ và chỉ evidence 50 giờ còn hiệu lực: actual ròng 0, accrual khôi phục về 400 tại cutoff sau, C vẫn 400. Xóa evidence/lát dịch vụ phải qua xử lý theo disposition, không tự khôi phục proxy. ID sự kiện lặp không tăng amount.

### K04 · Máy sở hữu dùng chung

AT-12 · T209-SOP-02/05 · CM-05/07/08/20. Asset capitalized 1.200. Tháng một có JE depreciation 120 trong book được chọn và 150 ở book khác. Driver ký đồng nhất UOM, 60 giờ W1/A1, 30 giờ W2/A2, 10 giờ idle ngoài Project. Finance giả định overhead idle loại khỏi AC hai Project, giữ bridge.

- Mẫu số 100 giờ. A1 = 72, A2 = 36, idle = 12, conservation 72 + 36 + 12 = 120. Khoản vốn hóa 1.200, book khác 150 và credit counterpart accumulated depreciation tách khỏi AC.
- Đối chứng denominator role sau lọc. A1 vẫn thấy amount hợp lệ 72 nếu có COST_VIEW, không tính lại thành 120 khi A2 bị lọc. Thiếu hoặc sai đơn vị driver phải có exception. Reversal đủ −120 trên đúng basis làm net sau đảo cho A1/A2/idle bằng 0, replay kỳ trước vẫn 72/36/12.

### K05 · Máy thuê theo ca

AT-11, AT-12, AT-14 · T209-SOP-02/05 · CM-06/08/10. PO 10 ca × 20 = 200. Năm ca được xác nhận, PI linked 3 ca giá 22, GL actual 66. Hai ca được nghiệm thu thiếu invoice, accrual ngoài sổ theo 20/ca. Forecast nháp đã dành 100 cho năm ca tương lai, còn hạng mục độc lập 10.

- A = 3 × 22 + 2 × 20 = 106. C = 200 − 5 × 20 = 100. E = 100 + 10 = 110, EAC = 216. Đối chiếu C 100 nằm trong 100 của forecast, review giữ một lần. Receipt qty dev test xác nhận cùng phần đã thực hiện qua PI chỉ giảm C một lần.

### K06 · Gói trọn gói, milestone, phát sinh và thanh toán

AT-05, AT-09, AT-10, AT-11, AT-12, AT-14 · T209-SOP-04 · CM-11/12/13/14. PO giá gói 300 theo ba dòng/đợt đã thỏa thuận, hoặc 1 job quy đổi fractional khi lab xác minh hỗ trợ. P1 chấp nhận tranche tương ứng 40% giá hợp đồng. Scope WP baseline 250, P1 phasing 100, mốc đã qua có trọng số 30%. PI/eligible GL 125 có ứng trước 30 đã cấn và retainage 15 theo giả định AP, không thay đổi chi phí được ghi nhận. P2 duyệt phát sinh phần tương lai +20 PO và +25 PMB, phasing thêm 25 ở P2. Không có tranche/mốc mới đến cutoff P2. P2 forecast dự trù 200 cho hai phần gốc và phát sinh còn lại theo giá mua, và 10 dự tính thực hiện độc lập.

- P1 BAC 250, PV 100, EV 250 × 0,30 = 75, A 125. Giá được thực hiện theo PO = 300 × 0,40 = 120, C = 180. Trường hợp payment balance của fixture: 125 − 30 − 15 = 80 có thể trả ngay, retainage 15 chờ. AC vẫn 125.
- P2 BAC = 275, EV carry = 75, C = 320 − 120 = 200, A = 125. Phasing của base được đặt 100 ở P1, 100 ở P2, 50 ở P3; add 25 vào P2 nên PV(P2) = 225. E = 200 + 10 = 210, EAC = 335. P1 replay 250/100/75/125/180. Không ép milestone weight bằng tỷ lệ nhận/thanh toán.
- Unit-price đối chứng trong namespace khác: PO 10 đơn vị × 30, nhận/QS duyệt 4, giá hợp đồng thực hiện 120, C = 180. Nếu PMB physical quantity budget 250 cho 10 đơn vị đủ điều kiện thì EV = 100; giữ khác basis của fixture trọn gói.

### K07 · Nhiều nguồn trên một WP và gói trùng thành phần

AT-10, AT-12, AT-16 · T209-SOP-04/05 · CM-12/13/14. W1 có GL package 125, breakdown supplier 25 vật tư và 30 máy trong 125. Owner có vật tư dùng riêng hợp lệ ở GL 28, depreciation allocate 72 và thuê ngoài riêng 106, cam kết tương lai 180 chỉ từ PO gói. PMB 400, PV 160. Scope A budget 250 × weight mốc 0,30; scope B budget 150 × lượng đủ 5/10.

- Breakdown cùng economic event chỉ hỗ trợ Inspector. A = 125 + 28 + 72 + 106 = 331. C = 180. EV = 75 + 75 = 150. CV = −181, SV = −10. Ledger duplicate thật phát sinh thêm +25 phải có exception/disposition do Finance; nếu ghi reversal −25 hợp lệ, sau đối soát net A trở lại 331. Kiểm thành phần owner-supplied có source order/event độc lập, không loại chỉ vì Item Group trùng.
- Policy/WP ghi rõ grain trước khi tính tổng. Nếu còn thiếu coverage mapping, báo phần chưa đối soát và giữ trạng thái chưa đủ điều kiện publish.

### K08 · Một nguồn chia nhiều WP, kiểm conservation

AT-04 phần contract, AT-12/16 · T209-SOP-05 · CM-03/07/08/20/21/22/23. Pool JE overhead eligible USD 100, cùng Company với WP-A1/WA và WP-A1/WB, weights 4.000 bps, 3.500 bps và WP-A2/WC 2.500 bps. Dùng cùng kỳ và version. ID nguồn và amount chỉ nhập một lần.

- Allocation 40 / 35 / 25, tổng 100. Project A1 75, Project A2 25. Tiền lệch dưới chính sách rounding phải đối soát trên parent trước khi xuất số hiển thị. Biến thể 0,05 với 33,33%/33,33%/33,34% cho tổng exact 0,05; nếu xuất 2 lẻ theo từng dòng thì xử lý residual theo Finance trước khi dùng làm số trình bày có tính cộng.
- Thiếu 2.500 bps: resolved = 75, unallocated = 25, chưa publish. Chuyển WC sang Company B bị từ chối, không dùng same Project name để match. Cùng key/hash trả về cùng allocation; khác payload cùng key mở ngoại lệ. T04 chỉ kiểm hiệu lực/100% và khóa mapping, AC thuộc T12.

### K09 · Kỳ khóa, late posting và đảo nghiệm thu

AT-10, AT-12, AT-15 · T209-SOP-04/05 · CM-04/10/13/17/22. P1 S1 đã publish, BAC 100, PV 50, approved physical EV 30, A = 20. Late GL +15 có posting 31/01 và known_at đúng cutoff 01/02 00:00 UTC+07; xác nhận trong P2. P2 phasing lũy kế 100, QS duyệt đảo 10 EV trên định giá gốc, GL reversal −5 được phép. Các số theo basis prospective cho publication P2 và fixture riêng cho restatement.

- P1 S1 giữ exact inputs, hash và kết quả 100/50/30/20. GL ở đúng cutoff bị loại khỏi S1. P2 S2 có BAC 100, PV 100, EV = 30 − 10 = 20, A = 20 + 15 − 5 = 30. Mở S1 khi có S2 giữ hash và kết quả cũ.
- Nhánh restatement P1 được duyệt giữ A = 35 và EV = 30, ID khác với supersedes S1, dùng cutoff được ghi mới; đảo nghiệp vụ hiệu lực P2 vẫn thuộc P2. Chặn ghi đè bản đã phát hành. Kiểm cùng request idempotent và người lập không tự duyệt.

### K10 · Hai Company, nhiều dự án và quyền nguồn

AT-02/03/12/16, NR-01 · T209-SOP-05 · CM-03/07/08/21/22/23. B1 có chứng từ mã hiển thị tương tự A1 fixture, cost 100 EUR, FX khóa EUR→USD 1,20. Company A fixture K08 có A1 75 + A2 25 USD. Finance cross-company có cả quyền công ty và source, người xem bị giới hạn A1, người chỉ có KPI_VIEW, người có app COST_VIEW và SOURCE_VIEW nhưng thiếu Frappe read/field permission của một source.

- A1 = 75 USD, A2 = 25 USD, B1 = 100 EUR. Portfolio khi được cấp quyền và cùng basis snapshot = 75 + 25 + (100 × 1,20) = 220 USD. Thiếu FX khi yêu cầu tổng danh mục phải trả trạng thái ngoại lệ theo G3; valid local base vẫn hiển thị theo quyền.
- User A1 thấy phần được cấp 75, không lộ nguồn/chi tiết A2/B1. KPI-only thấy value được cấp, no source IDs, signed URL, source rows hay source counts qua list/detail/Inspector/export/job. Có app source action nhưng thiếu read/permlevel native thì cũng không được lấy chứng từ hay field. Sửa scope/request, truy trực tiếp, private File và quyền vừa bị thu hồi phải cho kết quả đúng policy. Finance authorized đối soát parent 100; quyền native khi mở Desk được QA đối chiếu riêng bằng NR-01/03 của backlog. Audit dùng correlation ID và kết quả, giữ nội dung nhạy cảm theo G4.

### K11 · Dự phòng và replay qua revision

AT-08, AT-09, AT-14, AT-15 · T209-SOP-06 · CM-15/16/17/18/21/22. Dự án có B1 BAC 1.000 với 40 contingency đã phân bổ trong scope/phasing, MR 100, UB 50, contingency giữ ngoài BAC 30 theo policy minh họa. Tổng ủy quyền quản trị 1.180. P1 S1 PV 400, EV 350, A 360, C 120 đã nằm trong ETC và thuộc phần công việc tương lai. ETC base trước risk 600 gồm C đó, ETC base có Risk R1 10 được duyệt nên ETC công bố 610. R1 p=0,25 × impact 40 = 10; R2 p=0,50 × impact 8 = 4 với cùng basis, chưa có trong ETC. Expected F15 exposure 14, đã vào ETC 10, residual 4. Scenario riêng phê duyệt cộng residual cho E 614, EAC = 974. Scenario gốc EAC = 970. Không cộng thêm 120 C hoặc 180 reserve/UB/contingency do đã nằm trong basis khác.

- B2 đầu P2 khi change có quyền thông qua. Chuyển MR 20, UB 15 và contingency ngoài BAC 10 vào WP/PP đủ scope và thêm phasing 45 ở P2. Đồng thời chuyển contingency 5 đã nằm trong BAC từ WP-X sang WP-Y trên phần chưa earned, phasing cùng ngày. BAC mới 1.045, MR 80, UB 35, contingency ngoài BAC 20. Contingency trong BAC sau giải phóng vẫn truy được 40 cũ và 10 mới đã phân bổ theo nhãn nguồn. Tổng 1.045 + 80 + 35 + 20 = 1.180.
- Lát B1 cũ qua hết P2 có PV 650 (400 P1 + 250 P2). B2 PV 695, EV giữ 350 trong fixture chưa có accepted scope mới; A giữ 360 và C 120 khi không thêm nguồn actual/PO. Forecast kỳ 2 giữ 610 nếu Finance duyệt cùng giả định; chuyển reserve tự thân không đổi ETC. Nếu tiếp theo có eligible GL 12, A thành 372 sau cutoff đủ điều kiện; reserve balance chỉ đổi qua movement có duyệt, risk inclusion rà lại để tránh phản ánh 12 hai lần. Nếu tranche là PP, EV vẫn bằng 0 ở PP.
- Replay P1 ra BAC/PV/EV/A = 1.000/400/350/360, MR 100, UB 50, contingency ngoài BAC 30, ETC 610 đúng hash. Kiểm đổi Budget native sau đó giữ hash P1; negative về vượt số dư, tự duyệt, sai Company/WP, hiệu lực chồng, backdate trái policy và cùng movement retry. Mỗi request sai phải giữ nguyên balances và revision.

## SOP/UAT · Chuỗi tác nghiệp và bằng chứng

| ID · Actor | Thao tác UAT sau khi lập fixture và cấp quyền | Bằng chứng bàn giao / hoàn tác |
| --- | --- | --- |
| T209-SOP-01 · Buying, Warehouse, Accounts | Tạo Item native đúng loại, tạo PO; nhận từng phần, trả supplier, chuyển kho, issue, return hoặc cancel theo chuỗi cho phép. Lập PI dịch vụ trực tiếp hoặc PI linked. Chạy nhánh freight/repost trên fixture riêng. | K01/02, ledger, PO Analysis, SLE, source cutoff, native NR-02, số lượng và số tiền bridge. Đảo/cancel theo quan hệ native, giữ vòng đời. |
| T209-SOP-02 · Asset Accountant, owner máy | Duyệt lịch khấu hao/book, đối chiếu JE GL và nhật ký. Với thuê, lập PO theo ca và nhận bằng chứng từng phần. Controller duyệt denominator và vị trí idle. | K04/05, chứng từ Asset/book/máy, log driver version, split totals. Sửa journal theo quyền; thay driver bằng revision hoặc correction có audit. |
| T209-SOP-03 · QS, Buying, Finance | Chốt UOM, nghiệm thu phần, tạo PR/PI theo đường phép; đối chiếu service date, GL posting, accrual đến/đi. Kiểm hủy PI và expiry evidence. | K03/K05, proxy gốc, release, chênh lệch, log proof quyền. Sửa sai qua reversal có link. |
| T209-SOP-04 · Contract Manager/QS | Ghi rõ contract basis, bao gồm và loại trừ từng thành phần. Duyệt measurement độc lập, tạo phát sinh có quyền, đối chiếu invoice và giữ lại/ứng trước. | K06/07/09, mốc trọng số, scope/PO line, đơn giá, payment bridge, exception duplicate. Reversal measurement hoặc change prospective. |
| T209-SOP-05 · Cost Controller, QA/Security | Khóa mapping và policy, đối soát nguồn, kiểm denomination, missing allocation, quyền source và publish/replay theo Company/Project. Truy Inspector bằng user hạn quyền. | K01–05/07–10, count/tổng signed, exception và cutoff UTC, role/action outcomes, hash snapshot và audit. Mở lại draft hoặc dùng restatement cho bản đã chốt. |
| T209-SOP-06 · Finance/EVM, Planner, Approver | Pin scope/PMB/forecast, phân lớp số dư, xin duyệt release và revision từ đầu kỳ. Rà risk amounts, đã có hoặc chưa có trong ETC, publish kỳ sau rồi replay kỳ cũ. | K11, bridge từng lớp, risk ID, quyền duyệt, effective date, hash và expected của chuyên gia. Đảo prospective hoặc restatement được duyệt, giữ record nguồn. |

Khi chạy, QA lưu fixture ID, version build/ERPNext/Frappe, Company/book, user actions, posting/service/known timestamps, doc/line IDs trong evidence theo quyền, expected/actual và diff. Finance/EVM tái tính bằng sổ hoặc spreadsheet độc lập và ký disposition trước dùng kết quả cho G5. Kỳ phát hành thử có mục tiêu G6 được nghiệm thu theo quy trình dự án. Ca native test trong repo upstream là source tham chiếu, UAT theo kỳ và role cần chạy trên lab.

Các mã T209-SOP-01–06 là ca bổ sung của T-209. Hồ sơ T-188 giữ SOP của dự án theo các mapping sau.

| SOP T-209 | SOP hoặc training tại T-188 v0.3 |
| --- | --- |
| T209-SOP-01/02 | SOP-04 và TRAIN-01, nguồn chi phí Buying/Stock/Asset |
| T209-SOP-03 | SOP-03 và SOP-04, nghiệm thu dịch vụ và accrual |
| T209-SOP-04 | SOP-02/03/04, chỉnh scope, nghiệm thu và đối soát gói |
| T209-SOP-05 | SOP-04/05/06, chi phí, cutoff, quyền và xuất dữ liệu |
| T209-SOP-06 | SOP-02/05 và TRAIN-01, change và replay |

[Roadmap SOP T-188 v0.3](/api/attachments/01a21dfa-6b4e-79b6-97b9-b25317081d43/download)

## Kết quả rà soát của T-209

Chạy Python 3 với phép toán số nguyên và Decimal trên dữ liệu synthetic, 63 phép đối chiếu số học qua K01–K11 đạt. Kiểm bảng đủ 23 ID CM, 11 K, 6 T209-SOP, 7 Q và 30 đường dẫn/anchor source pin. Đây là kiểm nội bộ của Functional/EVM. Finance/EVM còn cần tính lại và xác nhận expected. QA còn cần chạy ca native/app và quyền trên lab trước khi báo đạt AT/NR/UAT.
