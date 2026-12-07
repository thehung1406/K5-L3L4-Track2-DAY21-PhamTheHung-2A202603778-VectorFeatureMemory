# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Phạm Thế Hùng · MSSV: `2A202603778` · Mã học viên (`--team`): `2A202603778`.

Máy đo: AMD Ryzen 5 5625U with Radeon Graphics, 12 lõi logic, RAM 15.4 GB, Microsoft Windows 11 Home Single Language; dùng `compose.yaml`.

Nguồn `tệp:dòng` tính cả dòng tiêu đề CSV; nguồn ở cuối hàng bảng áp dụng cho toàn bộ số liệu trong hàng. Các phép tính suy ra ghi công thức.

## Phần A: ngân sách SLO

**A1.** Phân bổ đề xuất cho ngân sách tổng **100 ms** của luồng phê duyệt (`docs/LAB.md`, A1):

| Bước | Ngân sách đề xuất (ms) | Lý do |
|---|---:|---|
| Mạng và API | 20 | Nhận yêu cầu và trả kết quả |
| Kiểm tra dữ liệu, rule engine | 15 | Kiểm tra điều kiện giao dịch |
| Tra vector | 25 | Phần còn lại sau các bước bắt buộc và dự phòng (`100 − 75 = 25 ms`), khớp `slo.p99_max_ms` (`results/race-2A202603778-pg-vchordrq-20261207-174423.json`) |
| Chấm điểm model | 20 | Kết hợp đặc trưng và hàng xóm |
| Ghi nhận quyết định | 10 | Lưu vết xử lý |
| Dự phòng | 10 | Biến động và chi phí điều phối |

Tổng các phần bằng **100 ms** (`20 + 15 + 25 + 20 + 10 + 10 = 100 ms`). Các bước ngoài tra vector cùng khoản dự phòng đã chiếm `75 ms`, nên tra vector nhận ngân sách **p99 ≤ 25 ms** để giữ toàn luồng trong ngưỡng 100 ms; phân bổ này cần đo lại trên toàn luồng. Trung bình có thể che các yêu cầu rất chậm, còn p99 phản ánh đuôi độ trễ tác động tới trải nghiệm phê duyệt. Không thể cộng p99 từng bước rồi coi đó là p99 toàn luồng, vì còn phụ thuộc tương quan và cách thực thi.

**A2.** Trên bộ nhớ PaySim (`~70.000 dòng × 10 chiều`), exact search (`index=none`) có p50 **11.051 ms**, p99 **26.445 ms** (`results/fraud.csv:2`). Ngay ở quy mô `1×` này, p99 đã vượt ngân sách 25 ms nên chưa có cơ sở nói exact đáp ứng SLO; dù tối ưu exact hay tăng tốc phần cứng có thể gánh ở vài chục nghìn dòng, quy mô lớn hơn bắt buộc phải dùng ANN (hoặc phân vùng kết hợp ANN). Nếu giữ quét tuyến tính và các điều kiện khác không đổi, khi nhân số dòng lên hệ số `a` thì `p99_mới ≈ a × 26.445 ms`: ở `10×` (~700.000 dòng) đạt khoảng **264 ms**, còn ở **100 triệu giao dịch** (`a = 100.000.000 / 70.000 ≈ 1.429×`) lên tới **~37,8 s** (vượt ngân sách 25 ms khoảng 1.500 lần). Đây là ngoại suy từ `results/fraud.csv:2`, không xác lập một ngưỡng cố định cho mọi hệ thống.

**A3.** Đầu gối ở khoảng `conc=8`: QPS **1974.6**, p99 **9.61 ms**; lên `conc=16`, QPS còn **1848.7**, p99 tăng **22.70 ms**; `conc=32` có p99 **47.58 ms** (`results/ramp.csv:5–7`; hình `results/ramp.png`). CPU server gần bão hoà trong vùng này; không suy số CPU container từ tổng lõi logic của máy.

Định luật Little dùng **mean**, đổi ms sang s: `1974.6 × 4.05/1000 = 7.997 ≈ 8`; `1848.7 × 8.66/1000 = 16.010 ≈ 16` (`results/ramp.csv:5–6`). Với tải mục tiêu trong A3 của đề: `replica = ceil(2000/1974.6) = 2` theo điểm trước đầu gối (`results/ramp.csv:5`). Đây là ước lượng công suất, chưa gồm dự phòng hỏng máy, ghi/xoá, lệch tải và đồng bộ dữ liệu. Ramp là closed loop: client chờ trả lời mới gửi tiếp, nên chưa chứng minh đuôi độ trễ dưới tải đến độc lập.

## Phần B: index và đánh đổi

**B1.** Các điểm dưới đây là núm tìm kiếm nhỏ nhất đã quét đạt ngưỡng recall của đề trong từng lượt build. `--opt=""` nghĩa là dùng mặc định, đúng cột `build` rỗng trong CSV. `size_mb` là index Postgres nhưng là dung lượng collection Qdrant; `mem_mb` là RAM container, không phải RAM riêng index.

| engine | `--opt` | build s | size MB | RAM MB | `--set` | recall | QPS | Nguồn |
|---|---|---:|---:|---:|---|---:|---:|---|
| pg-hnsw | `""` | 75.9 | 371.1 | 884.9 | `ef_search=20` | 0.9056 | 2225.9 | `results/sweep.csv:3` |
| pg-vchordrq | `""` | 14.5 | 394.4 | 900.7 | `probes=10` | 0.9032 | 1913.4 | `results/sweep.csv:13` |
| qd-int8 | `""` | 9.1 | 755.0 | 527.2 | `ef=32` | 0.9057 | 2658.8 | `results/sweep.csv:18` |
| pg-halfvec | `""` | 162.0 | 185.6 | 1016.0 | `ef_search=20` | 0.9044 | 1317.0 | `results/sweep.csv:22` |
| qd-turbo | `""` | 25.2 | 367.0 | 469.1 | `ef=64` | 0.9510 | 1007.0 | `results/sweep.csv:26` |

Ở lượt build đầu, VectorChord nhanh hơn HNSW `75.9/14.5 ≈ 5.23 lần`, nhưng tại các điểm chất lượng gần nhau ở bảng lại có QPS thấp hơn và index lớn hơn (`results/sweep.csv:3,13`). RaBitQ giảm chi phí biểu diễn khoảng cách, đổi lại phải chọn số cụm quét và chấm lại ứng viên; HNSW đổi dung lượng đồ thị và công build lấy khả năng tìm kiếm. Build lại VectorChord sau đó mất **27.7 s**, nên không coi tỷ số build ban đầu là hằng số (`results/sweep.csv:45–47`). Halfvec giảm size `(371.1−185.6)/371.1 ≈ 49.99%`, nhưng QPS ở cùng `ef_search=20` thấp hơn HNSW trong lần đo này (`results/sweep.csv:3,22`). Float16 có thể giảm lưu lượng bộ nhớ/cache miss, nhưng không bảo đảm tăng QPS hoặc giảm RAM toàn container.

Biểu đồ kèm theo: [đường cong recall–QPS](../results/pareto.png), nguồn `results/sweep.csv`. Các điểm VectorChord mặc định có nhiều lần build và nhiều giá trị epsilon; cần đọc dòng CSV tương ứng, không coi chúng là một lượt quét đồng nhất. Qd-turbo còn ghi **8 lỗi** ở điểm trong bảng (`results/sweep.csv:26`), nên đạt recall chưa đủ chứng minh khả năng phục vụ ổn định.

**B2.** Với `pg-hnsw, ef_search=40`, QPS lần lượt **1565.6; 1910.2; 1995.2**, recall đều **0.9542** (`results/sweep.csv:4,8,9`). Trung bình QPS **1823.67**, khoảng dao động **429.6**, bằng **23.56%** trung bình, tính từ các dòng trên. Chênh lệch nằm trong khoảng dao động này chưa đủ thuyết phục; vượt khoảng đó cũng chưa tự động có ý nghĩa thống kê, cần đo lặp xen kẽ trên cùng điều kiện. Đây là lặp truy vấn cùng index, chưa đo biến động giữa các lần build.

**B3.** Các hàng đại diện PaySim; tên `ef` trong bảng là `hnsw.ef_search`, `probes` là `ivfflat.probes`.

| index / build / search | recall | fill | catch@1% | AUC | p99 ms | Nguồn |
|---|---:|---:|---:|---:|---:|---|
| none / exact | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 26.445 | `results/fraud.csv:2` |
| hnsw / m=16,ef_construction=64 / ef=5 | 0.4855 | 0.5006 | 0.8716 | 0.9675 | 1.584 | `results/fraud.csv:3` |
| hnsw / m=16,ef_construction=64 / ef=40 | 0.9687 | 1.0000 | 0.8858 | 0.9788 | 1.917 | `results/fraud.csv:6` |
| hnsw / m=4,ef_construction=16 / ef=40 | 0.9077 | 1.0000 | 0.8785 | 0.9781 | 1.713 | `results/fraud.csv:16` |
| ivfflat / lists=265 / probes=1 | 0.8845 | 0.9992 | 0.8895 | 0.9762 | 1.197 | `results/fraud.csv:21` |
| ivfflat / lists=265 / probes=2 | 0.9774 | 1.0000 | 0.8928 | 0.9792 | 2.143 | `results/fraud.csv:22` |

**B3a.** Search budget nhỏ hoặc cụm dữ liệu nhỏ có thể làm index trả về ít hơn `k=10` dòng mà không phát sinh exception: với HNSW khi đặt `ef_search=5 < k=10` (`results/fraud.csv:3,8,13,17`, `fill=0.5003–0.5006`), hàng đợi ứng viên động bị chặn tối đa ở `ef_search` nên mỗi truy vấn chỉ thu được khoảng `5/10` dòng; còn với IVFFlat (`lists=265, probes=1`, `results/fraud.csv:21`, `fill=0.9992`), một số cụm được quét có ít hơn `k` dòng. Vì lỗi xảy ra âm thầm, cần giám sát trên production bằng `fill`, tỷ lệ truy vấn trả thiếu `< k` dòng và `catch@FPR`.

**B3b.** So exact, `m=16, ef=5` giảm recall **51.45 điểm %** nhưng catch chỉ **1.99 điểm %**; `m=4, ef=40` giảm tương ứng **9.23** và **1.30 điểm %** (`results/fraud.csv:2,3,16`, lấy hiệu tỷ lệ rồi đổi sang phần trăm). Với `ef=5`, fill **0.5006** tương ứng trung bình `10×0.5006=5.006` hàng trả về (`results/fraud.csv:3`). Đây là khoảng năm ứng viên gần nhất trong tập đã tìm thấy, **không bảo đảm đúng năm hàng xóm exact**. Hàm `knn_fraud_score` dùng trọng số nghịch khoảng cách (`vlab/bank.py:225–229`): nếu giữ được các hàng xóm rất gần, tín hiệu nhãn trọng số cao vẫn chi phối, còn bỏ các hàng xa làm recall giảm mạnh nhưng catch giảm ít. Đồ thị `m=4` thưa hơn có thể dẫn tìm kiếm lệch vùng và bỏ sót cả hàng rất gần, làm mất tín hiệu trọng số cao ngay cả khi đủ hàng. Đây là cơ chế giải thích phù hợp số đo, chưa phải kiểm chứng theo từng hàng xóm. Build lại cho catch **0.8840** và **0.8783** tương ứng (`results/fraud.csv:8,20`); cặp build còn thay `ef_construction`, nên cần xét biến động và không quy mọi khác biệt cho riêng `m`. Cần đặt SLO kiểm soát cả **recall** lẫn **catch@FPR**: `catch@FPR` phản ánh trực tiếp hiệu quả chống gian lận nhưng có độ trễ nhãn và có thể che lấp suy giảm tìm kiếm (như `ef=5` mất nửa số hàng xóm và tụt recall 51.45 điểm % nhưng catch chỉ giảm 1.99 điểm %), còn `recall` (kèm `fill`) phát hiện lỗi index tức thì nhưng không tự bảo đảm chất lượng nghiệp vụ vì tác động lên `catch` phụ thuộc việc hàng xóm rất gần có bị bỏ sót hay không.

**B3c–d.** Exact ở A2 đã vượt ngân sách ngay tại ~70.000 dòng (`p99=26.445 ms`, `results/fraud.csv:2`). Ở quy mô **100 triệu giao dịch** (hệ số `~1.429×` so với ~70.000 dòng), ngoại suy tuyến tính cho p99 ~**37,8 s**; riêng dữ liệu vector thô 10 chiều float32 (`40 B/vector`) đã chiếm **4 GB**, đòi băng thông đọc hiệu dụng `4 GB / 0,025 s = 160 GB/s` cho riêng một truy vấn để kịp 25 ms (chưa tính overhead tuple Postgres, tải đồng thời hay vector nhiều chiều như 768 chiều ~307 GB). ANN cắt lượng dữ liệu quét từ toàn bảng xuống tập ứng viên nhỏ để giữ độ trễ và băng thông RAM, đồng thời tạo biên CPU/QPS khi nhiều truy vấn chạy song song ngay cả ở quy mô nhỏ. Không ngoại suy QPS Cohere sang PaySim. Tỷ lệ gian lận theo các khóa tuần `0→4` là **0.00225; 0.00149; 0.00335; 0.01881; 0.02815** (`data/paysim/paysim-stats.json`, `fraud_rate_by_week`): có giảm ban đầu rồi tăng mạnh, không tăng đơn điệu. Bộ nhớ cũ có thể thiếu mẫu gian lận mới; độ tươi insert giúp cập nhật nhưng không tự giải quyết concept drift, nên cần đánh giá catch theo thời gian.

## Phần C: lọc theo chi nhánh và RLS

Mỗi ô dưới ghi **fill / recall / p99 ms**; nguồn nằm ngay trong ô. Tỉ lệ chi nhánh thực đo và `k,ef` lấy từ cùng các dòng `results/branch.csv`. `foreign_rows=0` ở tất cả các dòng trong bảng, không có nghĩa tất cả chế độ đều trả đủ hàng.

| Chế độ | branch=1, share=0.0978 | branch=18, share=0.0104 | branch=95, share=0.0020 |
|---|---|---|---|
| post-filter | 0.385 / 0.3607 / 1.745 (`results/branch.csv:2`) | 0.049 / 0.0483 / 3.719 (`results/branch.csv:9`) | 1 / 1 / 3.348 (`results/branch.csv:16`) |
| iterative-strict | 1 / 0.9087 / 16.964 (`results/branch.csv:3`) | 1 / 0.9077 / 33.056 (`results/branch.csv:10`) | 1 / 1 / 3.489 (`results/branch.csv:17`) |
| iterative-relaxed | 1 / 0.9163 / 5.210 (`results/branch.csv:4`) | 1 / 0.9453 / 7.415 (`results/branch.csv:11`) | 1 / 1 / 3.292 (`results/branch.csv:18`) |
| exact-btree | 1 / 1 / 15.644 (`results/branch.csv:5`) | 1 / 1 / 4.418 (`results/branch.csv:12`) | 1 / 1 / 2.606 (`results/branch.csv:19`) |
| rls | 0.385 / 0.3607 / 7.333 (`results/branch.csv:6`) | 0.049 / 0.0483 / 8.519 (`results/branch.csv:13`) | 1 / 1 / 6.892 (`results/branch.csv:20`) |
| rls-iterative | 1 / 0.9087 / 10.297 (`results/branch.csv:7`) | 1 / 0.9077 / 38.949 (`results/branch.csv:14`) | 1 / 1 / 7.518 (`results/branch.csv:21`) |
| qdrant | 1 / 1 / 9.525 (`results/branch.csv:8`) | 1 / 1 / 5.122 (`results/branch.csv:15`) | 1 / 1 / 3.970 (`results/branch.csv:22`) |

**C1.** Xấp xỉ số ứng viên qua lọc là `ef_search × share`; fill kỳ vọng bằng số đó chia `k`, chặn ở mức đầy. Với tham số trong CSV: `40×0.0978/10=0.3912`, gần fill **0.385**; `40×0.0104/10=0.0416`, gần **0.049** (`results/branch.csv:2,9`). Đây là mô hình thô giả sử phân bố đều, không phải cam kết HNSW. Với share **0.002**, phép tính cho **0.008**, nhưng đo được **1.0** vì planner chuyển sang exact-btree (`results/branch.csv:16`). Giao dịch viên ở chi nhánh nhỏ có thể thấy rất ít kết quả dù không có lỗi. Kiểm tra không có dòng lạ chỉ chứng minh một mặt của cô lập, không chứng minh đủ hàng hay recall.

**C2.** Chi nhánh nhỏ nhất dùng `btree bitmap + sort`, nên recall exact; ngay cả chế độ mang tên post-filter cũng không chạy HNSW ở trường hợp này (`results/branch.csv:16–21`, cột `plan`). Ở branch lớn, exact-btree có p99 **15.644 ms** (`results/branch.csv:5`). Đề xuất lọc bằng btree rồi exact khi số dòng khớp ít; khi tập khớp lớn thì dùng ANN với iterative scan và kiểm tra fill/recall. Chưa xác lập một ngưỡng chuyển cố định từ lần đo này.

**C3.** Ở chi nhánh 1% (`branch=18`), strict có p99 **33.056 ms**, recall **0.9077**; relaxed có p99 **7.415 ms**, recall **0.9453** (`results/branch.csv:10–11`). Relaxed cho phép thứ tự ứng viên chưa nghiêm ngặt để quét hiệu quả hơn; phải sắp xếp lại khoảng cách bên ngoài CTE `MATERIALIZED`. Nếu quên `ORDER BY` ngoài CTE, top-k trả về có thể sai thứ tự khoảng cách; trên PG 17+ dùng `ORDER BY d + 0` để buộc sort, tránh planner dùng lại thứ tự trong (`vlab/txstore.py:148–150`). Sắp lại chỉ sửa thứ tự tập ứng viên, không khôi phục hàng xóm đã bỏ sót. Lần đo này relaxed tốt hơn cả hai chỉ số, nhưng không đủ để khẳng định luôn như vậy.

**C4.** Kết quả leak dưới đây dùng nguồn chung **`results/leak-20261207-163533.json`**; cột dòng xác định chính xác object. `pass=true` nghĩa là đúng kỳ vọng phép thử, kể cả phép thử cố tình tái hiện rò rỉ.

| Phép thử (`probe`) | Thấy | Khác branch | Ý nghĩa | Dòng nguồn |
|---|---:|---:|---|---|
| analyst + SET LOCAL branch | 1864 | 0 | Đường có ngữ cảnh đúng | 3–8 |
| analyst, quên đặt branch | 0 | 0 | Fail-closed | 11–16 |
| pool: SET session rồi request sau quên | 17605 | 17605 | Ngữ cảnh session bị giữ lại | 19–24 |
| view superuser, invoker=false | 180000 | 178136 | Quyền owner vượt RLS | 27–32 |
| view security_invoker=true | 1864 | 0 | Dùng quyền người gọi | 35–40 |
| hàm SECURITY DEFINER | 10 | 8 | Hàm đặc quyền lộ top-k | 43–48 |
| hàm SECURITY INVOKER | 2 | 0 | Không lộ; vẫn thiếu hàng | 51–56 |
| role BYPASSRLS (etl_job) | 180000 | 178136 | Bỏ qua policy theo đặc quyền | 59–64 |

Các sửa đổi và CI sau đây là **đề xuất**, chưa phải kết quả kiểm thử sau sửa:

- **Pool:** đặt branch bằng `SET LOCAL`/`set_config(...,true)` trong transaction, loại bỏ session state cũ khi checkout. CI dùng lại đúng connection sau commit và rollback, đổi branch rồi bỏ ngữ cảnh; kiểm tra request thiếu branch bị từ chối hoặc không thấy hàng.
- **View:** dùng `security_invoker=true`, role ứng dụng không là superuser/owner đặc quyền. CI truy vấn view với role ứng dụng và kiểm tra từng `branch_id` thuộc ngữ cảnh; kiểm tra cả định nghĩa view.
- **Hàm:** ưu tiên `SECURITY INVOKER`, thu hồi quyền thực thi hàm definer không cần thiết. CI gọi hàm bằng role ứng dụng ở các branch, kiểm tra không có dòng lạ và kiểm tra fill riêng để tránh coi kết quả thiếu là thành công.
- **BYPASSRLS:** tách ETL khỏi tài khoản phục vụ truy vấn, giới hạn membership và audit. CI kiểm `rolsuper`, `rolbypassrls` cùng khả năng `SET ROLE` của role ứng dụng. `FORCE ROW LEVEL SECURITY` áp owner thông thường, không chặn superuser/BYPASSRLS (`docs/GUIDE.md`, mục 2.4).

**C5.** Các dòng Qdrant ghi nhãn đường tìm kiếm: branch lớn có **17605** điểm khớp, dùng filtered HNSW; hai branch còn lại có **1864** và **358** điểm, dùng payload-index scan exact; ngưỡng quy đổi khoảng **2560** vector (`results/branch.csv:8,15,22`). `vlab/txstore.py` đặt `full_scan_threshold` theo KB; hàm `_qd_plan` quy đổi theo chiều và float32. Nhãn `plan` này là suy luận của helper, không phải trace thực thi server; recall bằng exact không tự chứng minh có quét exact. Cơ chế này cùng ý tưởng chọn đường theo số điểm khớp ở C2. Với Qdrant, đề xuất chỉ cho service gateway truy cập DB, lấy branch từ danh tính đã xác thực và tự chèn filter; từ chối yêu cầu thiếu ngữ cảnh hoặc sửa branch. Đổi lại thêm thành phần, độ trễ và kiểm thử phân quyền; phải chặn đường truy cập trực tiếp để không bỏ qua gateway.

## Phần D: cuộc đua giờ cao điểm

Dùng cấu hình đã có trong `submission/race-config.json`: `pg-vchordrq`, `opt=""`, `set="probes=15,epsilon=1.2"`. Đây là lượt cuối và có QPS cao nhất trong các lượt đã ghi, **chưa đạt SLO**.

| QPS | p99 ms | recall | ghosts | write_ratio | RAM MB | size MB | slo_met | failed | score |
|---:|---:|---:|---:|---:|---:|---:|---|---|---:|
| 1845.8 | 27.17 | 0.9351 | 0 | 0.996 | 1056.8 | 394.5 | False | p99 | 0.0 |

Nguồn toàn hàng: `results/leaderboard.csv:4`, thời điểm `2026-12-07 17:44:23`. JSON tương ứng là `results/race-2A202603778-pg-vchordrq-20261207-174423.json`: `writes.insert_lag.p99_s=0.105 s`, `writes.erasure_lag.p99_s=0.104 s`, `load.errors=0`; `checks` cho thấy chỉ `p99=false`. `write_ratio=min(2995/3000,239/240)≈0.996` từ `writes` cùng tệp; chỉ số này không thay thế kiểm tra độ tươi. Kết quả dượt cùng tham số là QPS **2019.1**, p99 **23.70 ms**, recall **0.9351** (`results/churn-pg-vchordrq-20261207-173658.json`, `load`, `recall_after_churn`), nhưng không thay thế kết quả race. Các lượt trong `results/leaderboard.csv:2–4` đều có điểm không; `results/race-attempts.csv:2–4` đã ghi đủ số lượt cho phép, không chạy thêm race.

Năm câu giải thích cho cấu hình đã chọn:

1. VectorChord cho điểm gần ngưỡng chất lượng với QPS **1913.4**, recall **0.9032** ở sweep ban đầu, nên là ứng viên để thử tải ghi/xoá (`results/sweep.csv:13`).
2. Ở build sau, tăng từ `probes=10` lên `15` với `epsilon=1.2` nâng recall **0.9030→0.9354**, QPS **2718.1→2663.1**, tạo biên chất lượng lớn hơn (`results/sweep.csv:45,47`), nhưng chênh lệch tốc độ nhỏ so với dao động B2.
3. Ramp đã có đầu gối ở `conc=8` và p99 **22.70 ms** tại `conc=16` khi chưa ghi/xoá; race thêm tải nên rủi ro vượt ngân sách là có cơ sở (`results/ramp.csv:5–6`).
4. Chất lượng vector không đủ thay metric nghiệp vụ: PaySim có recall **0.4855** nhưng catch **0.8716**; chưa có phép đo catch tương ứng cho VectorChord, nên chưa thể cam kết chất lượng fraud của cấu hình race (`results/fraud.csv:3`).
5. Race không đo phân quyền chi nhánh; RLS thường vẫn chỉ có fill **0.049** ở chi nhánh 1% (`branch=18`), nên kiến trúc cần cả kiểm tra cô lập và đường tìm kiếm đủ hàng, không suy từ điểm race (`results/branch.csv:13`).

<div style="page-break-before: always;"></div>

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Đề xuất: dùng Postgres sẵn có (pgvector/VectorChord) để giữ giao dịch, lineage, backup, RLS; chưa duyệt cấu hình race cho production.**

1. **Số đo:** `pg-vchordrq` (`probes=15,epsilon=1.2`) ở sweep đạt recall **0.9354**, QPS **2663.1**, p99 **7.74 ms** (`results/sweep.csv:47`); race lên **27.17 ms**, trượt SLO (`results/leaderboard.csv:4`). Chưa đo `catch@1%` VectorChord (tham chiếu HNSW PaySim: **0.8858**, `results/fraud.csv:6`). Ở chi nhánh 1% (`branch=18`), RLS thường có fill **0.049** (`results/branch.csv:13`); `exact-btree` đạt fill **1.0**, p99 **4.418 ms** (`results/branch.csv:12`).
2. **Cô lập:** role không đặc quyền, `ENABLE/FORCE RLS`, `SET LOCAL` branch từ xác thực; exact khi tập khớp nhỏ, ANN iterative khi lớn. Đã thử 4 đường rò C4 (`results/leak-20261207-163533.json`: pool, view, definer, `BYPASSRLS`) kèm CI. Rủi ro: gán nhầm branch, cấp đặc quyền vượt policy, thiếu giám sát `fill`.
3. **Dữ liệu nhạy cảm & xoá (`docs/LEGAL_NOTES.md`):** NĐ 356/2025 (Đ4 k1 điểm k, k2) xếp lịch sử giao dịch là dữ liệu nhạy cảm; không mặc định embedding đã khử nhận dạng (Luật 91/2025 Đ2 k1, Đ12 k1). Luật 91 (Đ4 k1 điểm d; Đ14 k1–3,5) quy định quyền xoá, ngoại lệ, xoá an toàn; NĐ 356 (Đ5 k4) hạn phản hồi **02 ngày làm việc**, xoá **20 ngày** (**30 ngày** nếu có bên thứ ba, gia hạn ≤ 20 ngày). Xoá theo `customer_id` qua lineage đạt `erasure_lag_p99_s` **0.104 s** (`results/race-2A202603778-pg-vchordrq-20261207-174423.json`) → **nút thắt ở quy trình** (xác minh, ngoại lệ, đồng bộ WAL/backup — chưa đo). `VACUUM`/optimizer chưa chứng minh xoá an toàn chống khôi phục (Đ14 k3), cần huỷ khoá/dữ liệu và chặn tái xuất hiện khi restore. Hồ sơ giữ theo Đ14 k2/Đ19 (phòng chống tội phạm Đ19 k1 điểm b; thông báo Đ14 k5) phải **cách ly cả hồ sơ và vector khỏi tra cứu trực tuyến**.
4. **Vận hành TT 09/2020/TT-NHNN (cần rà sửa đổi sau 2020):** chọn **cấp độ 3** cho luồng 24/7 không ngừng ngoài kế hoạch (Đ5 k4 điểm c), xét **cấp độ 4** nếu ≥ 10 triệu khách (k5 điểm b), toàn hệ thống lấy cấp cao nhất (k7). Vector gắn khách là thông tin cá nhân (Đ4 k3) thuộc danh mục hạn chế tiếp cận tức thông tin bí mật (Đ4 k4) → **mã hoá khi lưu/truyền** (Đ8 k3) và chống thất thoát (k4). Sao lưu tự động **24 giờ**, gửi ra nơi khác **ngày làm việc kế tiếp**, thử khôi phục **hằng năm** (Đ22). Log tập trung **3 tháng trực tuyến / 1 năm sao lưu**, ghi hiệu năng, đồng bộ giờ, cấm quản trị sửa/xoá log (Đ26). Tài khoản dịch vụ gắn người phụ trách; quản trị giám sát, giới hạn giờ, qua máy trung gian (Đ28 k1 điểm c,d); quyền tối thiểu (Đ30 k3). Thêm Qdrant phải nhân đôi mọi kiểm soát và đồng bộ xoá.
5. **Rollback:** dùng cờ chuyển truy vấn, giữ bản kiểm chứng chạy song song khi `catch` giảm, giữ filter và xoá (Đ41 TT 09/2020). **Chưa đo thời gian rollback** (`build` lab ghi đè tại chỗ).
6. **Giới hạn:** PaySim mô phỏng; Cohere là proxy độ khó; closed loop đánh giá thấp đuôi trễ; 100K vector gọn RAM khác quy mô thực — chưa chứng minh mở rộng, drift thực, xoá vật lý hay tuân thủ toàn hệ thống.

## Ghi chú dùng AI

- **Gemini:** theo thông tin học viên xác nhận, hỗ trợ CP0, gỡ lỗi kết nối Postgres trên Windows với `PGHOSTADDR=127.0.0.1` và hỗ trợ chạy các lệnh đo.
- **Kiểm chứng số liệu:** Dùng Codex để đọc lại các dòng nguồn trong `results/sweep.csv`, `fraud.csv`, `ramp.csv`, `branch.csv`, `leaderboard.csv` và các JSON leak/race/churn được dẫn; đối chiếu tham số, đơn vị, kết quả kiểm tra SLO và tính lại các công thức. Đã kiểm tra thống kê tuần từ `data/paysim/paysim-stats.json`, cơ chế tính điểm và sắp xếp từ code, cùng định dạng bằng `python -m labkit`. Đây là bước đối chiếu của công cụ; người nộp chịu trách nhiệm kiểm tra và bảo vệ số liệu, lập luận trong báo cáo.
