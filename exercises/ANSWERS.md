# Bài làm Ngày 27 · FinOps

Họ tên: Đào Nguyễn Quang Thành
Mã sinh viên: 2A202603754

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Cấu hình B (Haiku: `$0.0005/call`) rẻ hơn A (Sonnet: `$0.0100/call`) **20.0 lần** per call, nhưng lại đắt hơn **3.93 lần** per resolved ticket (`$0.6486` so với `$0.1652`). Term chiếm phần lớn cost của B là **chi phí human escalation** (`30 × $1.50 = $45.00` trên tổng `$45.40` cho 100 ticket, chiếm ~99.1%).
2. Với `human_cost_usd ≈ $0.0851/ticket`, cấu hình A và B có cost per resolved ticket bằng nhau.
3. Đo theo "requests served" hay "per token" bỏ qua số vòng lặp (`calls_per_ticket`) và tỉ lệ giải quyết thành công (`resolved_by_agent`), dễ khiến đội vận hành chọn nhầm model rẻ per call nhưng tổng chi phí escalation sang người lại tăng vọt.

## Bài 2 · Visibility & attribution

1. Tenant tốn nhất tháng này ở `prod` là **`acme`** (`$0.1320`, chiếm **40.8%** trên tổng `$0.3237`). Nhóm **`(untagged)`** chiếm `$0.0270` (**8.3%**) làm câu trả lời chưa đầy đủ, vì phần chi phí chưa gắn tag này có thể thuộc về bất kỳ tenant nào (làm sai lệch tỉ trọng và thứ hạng thực tế).
2. Luật ở gateway: bắt buộc mọi request `env:prod` phải có đủ 3 tag (`user_id`, `feature`, `model`) — từ chối (HTTP 400) hoặc tự động suy ra `tenant`/`feature` từ API key ở gateway; với `env:dev`/`staging` vẫn cho qua kèm cảnh báo để không chặn luồng phát triển.
3. Nên bắt đầu bằng **showback** để minh bạch chi phí và giúp các đội làm quen với việc gắn tag đúng trước khi trừ tiền thật. Rủi ro của showback là thiếu động lực tài chính trực tiếp nên các đội có thể chậm tối ưu hoặc chậm sửa tag thiếu (`untagged_share = 5.8%` theo tag bắt buộc).

## Bài 3 · Routing & cascade theo Pareto

1. Với eval gate 90%, ngưỡng được chọn là **`0.6`** (resolution **90.5%**, cost **`$0.00199`/resolved**). So với gọi thẳng Sonnet (`$0.00819`/resolved), ngưỡng này tiết kiệm **75.7%** cost per resolved ticket.
2. Khi chạy lại với `human_cost_usd=1.5`, ngưỡng tối ưu chuyển lên **`1.0`** (escalate 100%, resolution **98.3%**, cost **`$0.03454`/resolved**). Lý do: mỗi lần thất bại tốn tới `$1.50` escalation sang người, đắt hơn rất nhiều so với chi phí gọi Sonnet (~`$0.008`), nên hệ thống ưu tiên tối đa resolution rate.
3. Ở ngưỡng **`1.0`** (khi `human_cost_usd=0`), cascade có cost **`$0.00860`/resolved**, đắt hơn gọi thẳng Sonnet (`$0.00819`/resolved) vì mọi ticket đều phải trả **cả hai** lần call (Haiku trước rồi mới escalate lên Sonnet).
4. Trước khi đưa vào production, cần kiểm tra trên dữ liệu traffic thật: độ chính xác hiệu chuẩn (calibration) của `small_confidence`, p95 latency/TTFT khi gọi nối tiếp 2 model, và chi phí escalation thực tế.

## Bài 4 · Prompt caching

1. Hit rate hoà vốn với Sonnet 5.5: TTL 5 phút là **`20.8%`**, TTL 1 giờ là **`51.3%`**. Nên trả thêm cho TTL 1 giờ khi khoảng cách giữa các request lớn hơn 5 phút nhưng vẫn lặp lại trong vòng 1 giờ, và hit rate thực tế đạt trên 51.3%.
2. Khi đặt `order_id` lên đầu prompt, tiền tố từ đầu prompt thay đổi theo từng đơn hàng (`2 hit / 8 miss` trong 10 request mẫu), khiến cache gần như miss toàn bộ nhưng mỗi lần miss vẫn phải trả **write premium** cho cả 8,000 token ổn định đứng sau.
3. Khi cache hit 80% (`$0.01004/req`), phần output (`500 × $10 / 1M = $0.00500`) chiếm khoảng **49.8%** tổng cost. Đòn bẩy tiếp theo là **giảm output tokens** (tối ưu prompt trả lời ngắn gọn, giới hạn `max_tokens`) hoặc route các tác vụ dễ sang model nhỏ hơn.
4. (tuỳ chọn) Chưa chạy thí nghiệm trên `llama.cpp` trong bài offline này.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng `0.85`, có `8` hits với `7` false hits → **false-hit rate = `88%`**. Một false hit trả nhầm dữ liệu/trạng thái của đơn hàng, số điện thoại hoặc mã giảm giá khác cho khách hàng, gây sai thông tin nghiêm trọng và rủi ro lộ/nhầm dữ liệu.
2. Tăng ngưỡng lên `0.95` đưa false hits về `0`, nhưng tổng `hits` cũng giảm về **`0`** (loại bỏ luôn toàn bộ các câu paraphrase hợp lệ), làm semantic cache mất tác dụng.
3. `entity_guard` hiện tại chỉ bắt các từ có chứa chữ số, nên sẽ bỏ sót các khác biệt quan trọng không có số như **từ phủ định** ("có" vs "không"), **ngày/số viết bằng chữ** ("chủ nhật" vs "thứ hai"), hoặc tên riêng/địa điểm.
4. Với embedding thật, các câu paraphrase có similarity cao hơn, nhưng các cặp near-miss (giống cấu trúc, chỉ khác mã số) vẫn có similarity rất cao nên **bẫy near-miss vẫn xảy ra** nếu không kèm entity/parameter guard (chưa đo thêm với API key).

## Bài 6 · Log sampling

1. Mức giảm volume đo được là **`5.9×`** (`50,000` log → giữ `8,538` log; chi phí 1M log/ngày giảm từ `$2.10` xuống `$0.36/ngày`). Con số này thấp hơn mức "10–100×" trên slide vì tập dữ liệu giả lập có tỉ lệ trace phải giữ 100% khá cao (~10.6% số trace dính WARN/ERROR, latency > 10s, hoặc cost > $1) cộng thêm 10% INFO của các trace còn lại.
2. Dùng chung một `bucket(trace_id)` cho mọi log trong cùng trace giúp **giữ hoặc bỏ trọn cả trace** nhất quán, đảm bảo khi cần debug vẫn có đủ ngữ cảnh các bước trong vòng lặp agent thay vì log rời rạc.
3. Head sampling quyết định ngay đầu request nên không biết trước tổng thời gian chạy hay chi phí cuối cùng, do đó sẽ bỏ sót các trace **chậm hơn 10s** và **cost > $1**.
4. Có thể thêm luật giữ 100% cho một tỉ lệ nhỏ (ví dụ 0.5%–1%) các trace bình thường theo `bucket(trace_id)` để lấy mẫu baseline, hoặc chỉ bật giữ cao hơn tạm thời theo `feature`/`tenant` cụ thể khi đang điều tra.

## Bài 7 · Cut-validation gate

1. Ứng viên rẻ nhất là **`100% Haiku 5.5`** (giảm **`-94%`** cost). Nó vẫn bị loại vì không đạt chất lượng: FAIL `eval_below_min` (`0.818 < 0.90`) và `eval_regression` (giảm `0.102 > 0.02`).
2. `self-hosted, scale-to-zero ban đêm` giữ nguyên `eval_score = 0.920` nhưng FAIL `latency_p95` (`9400 ms > 4000 ms`) và `ttft_p95` (`8900 ms > 800 ms`) do cold start. Để giữ phần lớn khoản tiết kiệm mà vẫn qua SLO TTFT, có thể giữ **1 warm instance tối thiểu** hoặc **fallback sang cloud API** trong thời gian node self-hosted đang khởi động.
3. Gate phải fail khi cost không giảm (như `order ID lên đầu` làm cost tăng **`+11%`**) vì mục tiêu của cut-validation là đảm bảo thay đổi thực sự tiết kiệm chi phí mà không đánh đổi SLO/chất lượng; nếu không giảm cost thì thay đổi đó chỉ tăng rủi ro vô ích.
4. Nên gắn script này vào **CI/CD pipeline** trước bước deploy cấu hình router, prompt hoặc model mới. Quyền override chỉ nên cấp cho **Engineering Lead / FinOps & Product Owner** với yêu cầu ghi rõ lý do và thời hạn khắc phục.
