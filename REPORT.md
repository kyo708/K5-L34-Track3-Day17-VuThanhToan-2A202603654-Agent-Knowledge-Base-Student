# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Vũ Thành Toàn · **MSSV:** 2A202603654 · **Provider / model:** `LLM_PROVIDER=claude-cli`, `MODEL_STRONG=claude-sonnet-5-5`, `MODEL_FAST=claude-haiku-5-5`

> Windows: `kb/crawl.py` tính slug bằng `split("/")` nên làm hỏng slug, đã sửa thành `Path(path).stem`; `kb/llm.py` gọi `claude.exe` thay cho wrapper `claude.cmd`. Chạy với `PYTHONUTF8=1`.

## 0. Đọc repo

1. **Công bằng:** mọi hệ thống gọi cùng `llm.chat()` (cùng model, `max_tokens`), chỉ khác ngữ cảnh. Cache hit vẫn cộng latency gốc, nên chạy lại không làm hệ thống nào nhanh giả. `run_one` chốt usage trước khi gọi judge, nên chi phí chấm không tính vào hệ thống. **Token song song:** mỗi thread có `Usage` riêng (`threading.local`); worker của `llm.imap` chạy xong thì `_merge` (có lock) cộng vào `Usage` của thread gọi.
2. **Metadata:** `url, title, section, prev, next, links, symbols`. `prev/next` → cạnh `NEXT` (Part 5); `links` → tool `follow_links` (Part 3) và cạnh `LINKS_TO`; `symbols` → node symbol, cạnh `MENTIONS`/`MEMBER_OF` và seed (Part 5–6); `section` → near-duplicate (Part 4), cạnh `IN_SECTION`.
3. **Loại câu:** `single_hop` 13, `multi_hop` 4, `cross_component` 3, `aggregation` 2, `unanswerable` 2, `conflict` 1. Dự đoán flat thua ở **`multi_hop`, `cross_component`, `conflict`** vì cần nhiều trang (9/25 câu có ≥ 2 gold page), còn flat chỉ lấy top-6 chunk một lần.

## 1. Khám phá corpus

| Section | timeline-js | timeline-react | examples | features | installing | basics | best-practices | integrations | about | khác | **Tổng** |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Số trang | 24 | 21 | 13 | 12 | 10 | 8 | 7 | 6 | 5 | 4 | **110** |

Dài nhất `timeline-js-api` (~6 357 từ), ngắn nhất `examples-teammessages` (19 từ) · 17 cặp gần trùng (Jaccard ≥ 0.5), 16 cặp là timeline-js ↔ timeline-react (tới 0.98) · Top symbol: `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8).

Nhận xét: khó nhất là **thông tin rải nhiều trang** ("map mode" có ở 16 trang; q11, q23 cần 3 trang), rồi đến **mâu thuẫn** (q11: mỗi chunk chỉ thấy một phía), và **trùng lặp** timeline-js/react chiếm chỗ trong top-6.

## 2. Chunking, BM25, flat RAG

Retrieval BM25 top-6 (`fixed` 499 chunk, `heading` 808 chunk); ô = số gold page trong top-6.

| Câu | Loại | `fixed` | `heading` |
|---|---|---|---|
| q01 | single_hop | 1/1 | 1/1 |
| q09 | cross_component | 1/2 (thiếu combos) | 1/2 (thiếu combos) |
| q10 | cross_component | 1/2 | 1/2 |
| q11 | conflict | **2/3** (thiếu pdf-export) | **3/3** |
| q18 | multi_hop | 1/2 | 1/2 |
| q23 | multi_hop | 3/3 | 3/3 |
| **23 câu có gold** | | đủ gold 19/23 · recall 30/34 · MRR 0.86 | đủ gold 20/23 · recall 31/34 · MRR 0.95 |

`heading` nhỉnh hơn về recall và rõ hơn về thứ hạng (MRR 0.86 → 0.95), vì mỗi chunk giữ đúng một chủ đề nên từ khoá tập trung. **Breadcrumb** ghép tên trang và heading vào nội dung chunk, nên câu hỏi khớp được dù thân section không nhắc lại chủ đề: q11 lấy được chunk `PDF Export > Introduction` (3/3 so với 2/3). **Tách `camelCase`**: `setMapMode` thành `set map mode setmapmode`, nên khớp cả câu hỏi thường ("set map mode") lẫn tên hàm (q01, `webGLSupport`). Cả hai cách cùng thiếu trang ở q09, q18, nên chunking không giải quyết được thông tin rải nhiều trang.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q01 | 1 | answer | đủ ngay sau search ban đầu |
| "What should I read after the Map Mode page…" (tự đặt) | 3 | follow_links(basics-map-mode) → open_page(basics-time-bar) → answer | đủ sau khi mở trang kế |
| q24 | 4 | search ×4 | hết `max_steps` → "The documentation does not cover this." |

21/25 câu dừng ở bước 1; không câu nào trong bộ đề dùng `follow_links`. Agentic tốn **2,2×** lời gọi LLM (54 so với 25) và **~2×** token vào (2 227 so với 1 126/câu); q24 tốn 8,6× token.

## 4. Compiled wiki

- 36 dòng `CONFLICT:`, ví dụ: *"PDF export needs no dependency, because the PDF writer is built into Nexus… [features-pdf-export] vs PDF export uses PDFKit… [integrations-third-party-libraries]…[about-security]"*. Đã kiểm tra trang gốc: đúng (`features-pdf-export` dòng 20 "None. The PDF writer is built into Nexus…", `about-security` dòng 27 "requires importing PDFKit", `integrations-third-party-libraries` dòng 25 "PDF export uses PDFKit").
- Lọc topic còn 22 bài; phát hiện 16 trang gần trùng (timeline-react → timeline-js) và bỏ khỏi bước compile.
- Chi phí index: **132 lời gọi, 234 899 token vào / 83 368 token ra**, ≈ 0,67 USD.

## 5. Knowledge graph

1 138 node / 4 209 cạnh (deterministic 1 242, llm 957, derived 2 010).

| Loại node | Số lượng | Quan hệ | Số cạnh | Lớp |
|---|---|---|---|---|
| Symbol / Feature / Option | 266 / 233 / 144 | MENTIONED_IN / RELATED | 1 300 / 710 | derived |
| Page / Value / Method | 110 / 104 / 73 | MENTIONS / LINKS_TO / MEMBER_OF | 434 / 347 / 256 | deterministic |
| Component / Library / Mode | 61 / 55 / 41 | CONFIGURED_BY / REQUIRES / PART_OF | 257 / 247 / 169 | llm |
| Event / Section / Object | 29 / 11 / 11 | DEFAULT_IS / ALTERNATIVE_TO / IGNORES / INCOMPATIBLE_WITH / REPLACED_BY | 94 / 62 / 49 / 46 / 33 | llm |

- Triple bị loại: sai ontology **0%**, sai evidence **0%** (957/957 giữ lại).
- 3 triple hữu ích: `view3d -[INCOMPATIBLE_WITH]-> map mode` (q10), `centrality metrics -[IGNORES]-> self links` (q06), `map mode -[REQUIRES]-> Leaflet.js` (q08).
- Stretch `SIMILAR_TO` (`--similar`, Jaccard ≥ 0.5): 139 cặp, ví dụ `Chart.ping ~ Chart.serialize` (0.6); không bật trong graph dùng cho benchmark.
- Triple sai lọt qua: `PDF export -[REQUIRES]-> extra libraries`, evidence "None. The PDF writer is built into Nexus…". Câu trích có thật nên `evidence_ok` cho qua, nhưng model làm mất phủ định; bộ lọc chỉ kiểm tra câu trích tồn tại, không kiểm tra nghĩa.

## 6. GraphRAG

- q11: subgraph 2 hop gồm 190 node / 390 cạnh, chạm 45 trang, có đủ 3 gold. Nhưng ngữ cảnh cuối chỉ giữ 6 trang, còn 2/3 gold (mất `integrations-third-party-libraries`), trong khi flat top-6 có 3/3. Bù lại, phần facts đặt cạnh nhau cả hai phía của mâu thuẫn.
- Bỏ hub cut-off: subgraph tăng lên 377 node / 1 010 cạnh, chạm 89/110 trang (`api-signatures` bậc 203), nhưng ngữ cảnh q11 vẫn giống hệt vì `_edge_score` chọn ra cùng các fact. Cut-off chủ yếu giảm 2,6× số cạnh phải duyệt.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 14% | 0% | 7.82 | 1.0 | 47 / 192 | 0.0020 | 0 |
| flat | 92% | 93% | 6.36 | 1.0 | 1126 / 122 | 0.0035 | 0 |
| agentic | 94% | 92% | 11.14 | 2.2 | 2227 / 177 | 0.0032 | 0 |
| wiki | 76% | 74% | 5.74 | 1.0 | 3218 / 117 | 0.0076 | 0 |
| graph | **96%** | 86% | 6.60 | 1.0 | 2783 / 127 | 0.0068 | 0 |
| hybrid | 94% | **98%** | 12.11 | 1.0 | 2910 / 141 | 0.0072 | 0 |

| type (n) | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| single_hop (13) | 12% | 96% | 96% | 77% | **100%** | **100%** |
| multi_hop (4) | 0% | **100%** | **100%** | 75% | 88% | 75% |
| cross_component (3) | 0% | **100%** | 83% | 33% | **100%** | **100%** |
| aggregation (2) | 0% | 75% | **100%** | **100%** | 75% | 75% |
| conflict (1) | 0% | 0% | 50% | **100%** | **100%** | **100%** |
| unanswerable (2) | 100% | 100% | 100% | 100% | 100% | 100% |

1. **Thắng theo loại.** Dự đoán ở mục 0 sai phần lớn: flat đạt 100% ở `multi_hop` và `cross_component`, chỉ thua ở **`conflict`**. Với q11, flat có đủ 3/3 gold nhưng được 0 vì kết luận *"This doesn't conflict…"*; wiki, graph và hybrid được 1 nhờ dòng `CONFLICT:` hoặc hai fact ngược nhau nằm cạnh nhau. `aggregation` (q07): agentic và wiki đúng; flat, graph và hybrid bỏ sót betweenness (`directed:true`). Wiki thua ở q09, q10, q15, q16, q22 (đều trả lời "không có trong tài liệu") vì bản tóm tắt làm rơi chi tiết. Trên nhóm `multi_hop + cross_component + conflict` (8 câu): graph 94%, flat/agentic/hybrid 88%, wiki 63%; graph chỉ hơn flat 6 điểm (< 15), nên không đủ điều kiện bonus.
2. **Recall và accuracy** đi cùng nhau ở mức thô (wiki thấp nhất ở cả hai), nhưng có ngoại lệ. *Recall cao mà sai*: flat q11 (recall 1, score 0), wiki q09 (recall 1, score 0, bài wiki mất câu về combo). *Recall thấp mà đúng*: graph có recall 86% nhưng accuracy 96%, vì fact từ triple bù cho trang thiếu (q04, q11, q14, q23).
3. **Hoà vốn:** N = chi phí index / (cost_flat − cost_hệ_thống). Wiki (0,0076 USD/câu) và graph (0,0068 USD/câu) đắt hơn flat (0,0035 USD/câu) ở **mỗi câu** vì ngữ cảnh dài 2,5–3×, nên mẫu số âm và **không có điểm hoà vốn về chi phí**. Tính theo chất lượng: graph thêm +0,04 câu đúng/câu hỏi, nên cần khoảng 0,75 / 0,04 ≈ 19 câu đúng thêm (≈ 470 câu hỏi) để bù chi phí index.
4. **Kiểm tra tay 5 câu: đồng ý 2/5.** Đồng ý với flat q07 và graph q18 (0,5: thiếu betweenness, thiếu "six months notice"). Không đồng ý với agentic q19, wiki q23, agentic q14 (0,5, đáng ra là 1): cả ba nêu thêm chi tiết **đúng** theo trang gốc nhưng judge coi là sai. Judge chỉ thấy đáp án mẫu, không thấy trang gốc, và cùng model với generator nên có thể chung điểm mù và ưu ái văn phong của chính nó.

**Giới hạn:** 25 câu, chạy 1 lần, nên 1 câu = 4 điểm %; chênh 92/94/96% chỉ là 1 câu, nằm trong sai số của judge. Token là **ước lượng** (claude-cli), giá là **placeholder** (2/10 và 0,10/0,50 USD mỗi 1M token), nên chỉ so tỉ lệ giữa các hệ thống. Ngoài ra, hybrid q11 lặp lại đúng lỗi mất phủ định của triple sai ở mục 5.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **flat RAG với chunking theo heading** làm mặc định, **thêm lớp graph** cho câu hỏi về quan hệ và mâu thuẫn, vì flat đạt 92% với chi phí và latency thấp nhất (0,0035 USD/câu, 6,4 s, không tốn index), còn graph chỉ hơn 1 câu nhưng đắt gấp đôi mỗi câu."*

Chỗ flat thua hẳn là `conflict` (q11), nên bước phát hiện mâu thuẫn của graph/wiki đáng chạy định kỳ như công cụ kiểm tra tài liệu. Không dùng wiki làm retriever (76%). Cần chạy lại với API thật, nhiều lần và bộ câu hỏi lớn hơn trước khi quyết định.
