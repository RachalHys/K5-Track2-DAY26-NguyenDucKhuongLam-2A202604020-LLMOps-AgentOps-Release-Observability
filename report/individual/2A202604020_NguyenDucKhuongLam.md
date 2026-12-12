# Báo cáo cá nhân · Day26 Release gate — NguyenDucKhuongLam-2A202604020

## 1. Thông tin

- Họ tên: Nguyễn Đức Khương Lam
- MSSV: 2A202604020
- Email: khuonglam.ai@gmail.com
- Repository: [Bài làm Day26](https://github.com/RachalHys/K5-Track2-DAY26-NguyenDucKhuongLam-2A202604020-LLMOps-AgentOps-Release-Observability)
- Dataset: `ds-5eb25afb00`, gồm 20 ticket được chọn theo MSSV.
- Môi trường: Linux WSL2, Python 3.11.15, quản lý bằng uv.

## 2. CP1 — Trace agent ADK

Bốn ví dụ chạy thành công với Gemini 3.5 Flash-Lite. Agent chào bằng tool `say_hello`. Trong pipeline, researcher tìm hai ý về Langfuse; writer đọc lại kết quả trong session state và tóm tắt thành một câu.

| Ví dụ | Trace ID | Bằng chứng |
|---|---|---|
| Tool call | `2fda6bd031c91aa8fdb30939ceb6ac65` | [Trace tool](../../submission/evidence/cp1-trace-example1.png) |
| Tên, tag và metadata | `afb4401f22c1b5e56da8d5930c2893bc` | [Ảnh trace](../../submission/evidence/cp1-trace-named.png), [metadata](../../submission/evidence/cp1-metadata.txt) |
| Researcher → writer | `684da7e551b200cef795b73c2f72ac91` | [Pipeline](../../submission/evidence/cp1-trace-pipeline.png) |
| User feedback | `3c31f8e2366bf190083a07fa67e29a95` | [Score](../../submission/evidence/cp1-trace-score.png) |

Trace thứ hai có tên `hello-agent-request`, tag `google-adk`, `cookbook` và metadata `example = named-trace`. Score `user-feedback` gắn đúng trace `adk-request`, giá trị 1, kiểu NUMERIC, comment “The answer was helpful.”

`run_async()` giữ quá trình thực thi trong cùng context với `propagate_attributes`, giúp tên, tag và metadata đi vào span. `run()` chuyển phần thực thi sang luồng nền; ví dụ dùng bản bất đồng bộ để giữ context quan sát nhất quán, thể hiện ở trace thứ hai.

## 3. CP2 — Release unit và baseline

Digest của v1 là `sha256:417e8368e80dc27a`. Digest gồm model, tham số, prompt và tool schema vì các trường này quyết định hành vi. Tên, mô tả và ghi chú thay đổi được loại khỏi digest. Các key được sắp xếp trước khi băm, kể cả key lồng nhau.

[Baseline v1](../../submission/reports/eval-v1-417e8368.json) có score 71,7%; category đạt 95%, priority và escalate cùng đạt 60%. JSON hợp lệ 100%, tool error 0%, p95 khoảng 1.071 ms và cost khoảng 0,000065 USD/ticket. Priority và escalate là hai field yếu nhất.

| Ticket | Biểu hiện ở v1 | Trace ID |
|---|---|---|
| T001 | Chuyển cấp dù đáp án là không chuyển cấp | `0e8efad0ba0ef7834f6c1228575e7009` |
| T003 | Giao trễ 5 ngày, khách VIP cần P1 nhưng trả P3 | `e1c893ea493064530054c6da80b2a024` |

[Thông tin version T001](../../submission/evidence/cp2-baseline-t001.png) và [ticket/output T003](../../submission/evidence/cp2-baseline-t003.png). Lọc version `v1-417e8368` cùng lượt baseline đối chiếu đủ 20/20 trace với report. [Kết quả lọc](../../submission/evidence/cp2-version-filter.txt).

Version đã đăng ký phải giữ nguyên để biết chính xác cấu hình từng chạy và quay lại khi cần. Thử đổi temperature của v1 trong bản sao riêng làm lệnh eval phát hiện digest khác registry và từ chối chạy. V1 trong bài nộp được giữ nguyên. Nhãn production có thể dời sang version khác mà không sửa nội dung version cũ.

## 4. CP3 — Eval gate

- Giới hạn eval v1 còn 10 mẫu rồi so với baseline đầy đủ: INCONCLUSIVE vì chưa đạt tối thiểu 15 mẫu. [Lệnh và kết quả](../../submission/evidence/cp3-gate-inconclusive.txt).
- Đổi temperature từ 0,2 lên 1,0 trong bundle thử nghiệm: score giảm từ 71,7% xuống 60%, vượt mức giảm 2 điểm phần trăm nên FAIL. Bốn check còn lại đạt. [Lệnh và kết quả](../../submission/evidence/cp3-gate-scratch.txt).

INCONCLUSIVE nghĩa là thiếu bằng chứng để quyết định; FAIL nghĩa là đã đủ bằng chứng và có check không đạt. Cả hai đều không được phát hành tự động. So với baseline giúp phát hiện chất lượng giảm dù JSON vẫn hợp lệ hoặc điểm vẫn trên một ngưỡng tuyệt đối.

## 5. CP4 — Candidate và phát hành

V2 bổ sung quy tắc P1/P2/P3 và điều kiện chuyển cấp, tập trung vào hai field yếu nhất ở baseline. Model, temperature, giới hạn output và tool schema được giữ nguyên.

| Metric | v1 | v2 |
|---|---:|---:|
| Score | 71,7% | 88,3% |
| Category | 95% | 95% |
| Priority | 60% | 80% |
| Escalate | 60% | 90% |
| P95 latency | 1.071 ms | 1.108 ms |
| Cost/ticket | 0,000065 USD | 0,000079 USD |

Prompt dài hơn làm latency tăng khoảng 3,4% và cost tăng 21,5%, vẫn dưới giới hạn tăng 30% và 100% của policy. [PR v2 có check xanh](https://github.com/RachalHys/K5-Track2-DAY26-NguyenDucKhuongLam-2A202604020-LLMOps-AgentOps-Release-Observability/pull/1/checks?check_run_id=150709012569), [ảnh check](../../submission/evidence/cp4-pr-green.png). Workflow `eval-gate` được chạy bằng `workflow_dispatch` trên đúng commit của PR và đạt; PR v2 đã merge.

- `paused`: `rel-04c73293de`, judge coverage chỉ đạt 60%, production vẫn là v1. [Gate](../../submission/reports/rel-04c73293de-gate.json).
- `promoted`: `rel-6748de0d11`, coverage 100% và cả năm check đạt, production chuyển sang v2. [Gate](../../submission/reports/rel-6748de0d11-gate.json).

Trên cùng T003, v1 trả P3 còn v2 trả đúng P1: [trace v1](../../submission/evidence/cp2-baseline-t003.png) `e1c893ea493064530054c6da80b2a024` và [trace v2](../../submission/evidence/cp4-trace-v2-t003.png) `a0157eac700a033f60b96e88c0fea731`.

## 6. CP5 — Báo cáo sự cố hotfix

Hotfix được sinh bằng `make-fault` theo MSSV và giữ nguyên. Diff với v2 cho thấy chỉ trường model đổi từ `logix-mini` sang `logix-pro`. [PR hotfix có check đỏ](https://github.com/RachalHys/K5-Track2-DAY26-NguyenDucKhuongLam-2A202604020-LLMOps-AgentOps-Release-Observability/pull/2/checks?check_run_id=150710059163), [ảnh check](../../submission/evidence/cp5-pr-red.png); PR này không merge.

| Thời điểm (GMT+7) | Sự kiện | Release ID |
|---|---|---|
| 23:39:04 | Gate chặn hotfix, production giữ v2 | `rel-bf5b70af61` |
| 23:39:12 | Override đưa v3 lên production | `rel-5bc5f66415` |
| 23:39:15 | Eval production xác nhận tăng latency/cost | — |
| 23:39:16 | Rollback production về v2 | `rel-7bc3d6f155` |

Nguyên nhân là model lớn hơn làm tăng tài nguyên. Score tăng từ 88,3% lên 95%, nhưng p95 tăng từ 1.108 lên 1.947 ms, gấp 1,76 lần, vượt mức 1,3; cost tăng từ 0,000079 lên 0,001313 USD/ticket, gấp 16,62 lần, vượt mức 2. [Gate chặn](../../submission/reports/rel-bf5b70af61-gate.json) ghi đúng hai check hỏng này.

| Ticket | Trace ID của hotfix | Bằng chứng |
|---|---|---|
| T001 | `2c5ed8a0534514efd3a41521b27eb714` | [Model, version và latency](../../submission/evidence/cp5-trace-hotfix-t001.png) |
| T003 | `d1a9e2912bf6911858316b6ffc22b5b0` | [Model, version và latency](../../submission/evidence/cp5-trace-hotfix-t003.png) |

Hai trace lọc theo version `cand-6b9e13ca` cho thấy model `logix-pro`, cost tăng và latency mô phỏng cao hơn. Latency/cost ở đây lấy từ report mock và metadata trace. Nếu chỉ giữ hai check tuyệt đối của policy, hotfix vẫn qua vì JSON hợp lệ 100% và tool error 0%; các check tỉ lệ mới bắt được lỗi tài nguyên này.

Override dùng đường `emergency-promotion-v1`, ticket `INC-2601`, với lý do ưu tiên ticket quan trọng trong tình huống khẩn cấp, chấp nhận tăng tài nguyên tạm thời và sẵn sàng rollback. [Eval production sau override](../../submission/reports/eval-v3-hotfix-6b9e13ca.json) xác nhận p95/cost vẫn vượt policy. Override cần người chịu trách nhiệm, lý do/ticket, thời hạn ngắn và theo dõi ngay sau phát hành.

Rollback dùng `python src/run.py rollback --to-version 2 --reason "Hotfix vượt giới hạn latency và cost; khôi phục v2 đã qua gate" --ticket INC-2601`, mất khoảng 1,16 giây khi đo trực tiếp. Thao tác chỉ dời nhãn về bundle cũ, không cần build/deploy lại hay chạy eval trước rollback. Production cuối cùng là v2; [audit](../../release/audit_log.jsonl) có đủ năm trạng thái yêu cầu.

Phòng ngừa: mọi thay đổi model phải qua gate so với production và được xem cả latency/cost. Không phát hành chỉ vì score cao hơn; override phải có bằng chứng và phương án quay lại bản đã đạt gate.

## 7. Bonus (bỏ trống nếu không làm)

## 8. Khó khăn và cách xử lý

Khi đối chiếu score trên Langfuse, API đọc cũ trả HTTP 410. Chuyển sang API đọc score hiện tại xác nhận đúng giá trị, comment và trace; không sửa dữ liệu kết quả. Với Gemini, các yêu cầu được giãn 25 giây và tắt retry tự động; bốn ví dụ hoàn thành mà không gặp 429.

## 9. Tự đánh giá

Tự chấm theo rubric và bằng chứng hiện có:

| Tiêu chí | Điểm |
|---|---:|
| C1 — Trace ADK | 10/10 |
| C2 — Release unit và baseline | 14/15 |
| C3 — Eval gate | 25/25 |
| C4 — Candidate và phát hành | 20/20 |
| C5 — Sự cố hotfix | 20/20 |
| C6 — Báo cáo và bài nộp | 10/10 |
| Tổng | 99/100 |

CP2 đã đối chiếu lọc version qua API và ảnh thông tin version; chưa có ảnh danh sách trace sau khi lọc trên giao diện.

Các test công khai đạt 9/9. Các report được chạy lại để đối chiếu số liệu; registry, audit và bằng chứng được kiểm tra theo từng bước. Điều học được nhiều nhất là một bản trả lời chính xác hơn vẫn có thể không phù hợp để phát hành khi vượt ngân sách tài nguyên.

## 10. Tài liệu tham khảo

- [Hướng dẫn](../../CHECKPOINTS.md), [quy định](../../RULES.md), [rubric](../../RUBRIC.md) và [cách nộp](../../SUBMISSION.md) của lab Day26.
- [ADK và Langfuse](https://adk.dev/integrations/langfuse/): context và quan sát agent.
- Sử dụng Codex (OpenAI) hỗ trợ tìm hiểu yêu cầu, hoàn thiện và rà soát code, phân tích metric/trace và biên tập báo cáo. Kết quả được đối chiếu bằng test, report do CLI sinh, audit và trace của bài làm.
