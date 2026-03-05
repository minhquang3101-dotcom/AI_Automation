# Hệ Thống Gợi Ý Tài Liệu Học Thông Minh - WeupBook

## Tổng Quan

Hệ thống sử dụng RAG (Retrieval-Augmented Generation) kết hợp AI Agent để tự động index tài liệu từ S3, tìm kiếm theo ngữ cảnh và trả lời người dùng kèm gợi ý tài liệu phù hợp theo level.

---

## A. Thiết Kế RAG + Hệ Thống Gợi Ý Học

### A.1. Kiến Trúc Tổng Quan

Hệ thống gồm 3 lớp chính:

```
+------------------+     +-----------------+     +------------------+
|   Data Layer     |     |  Processing     |     |  Serving Layer   |
|                  |     |  Layer          |     |                  |
|  - S3 (PDF,      | --> |  - Text Extract | --> |  - Vector DB     |
|    transcript,   |     |  - Chunking     |     |    (Pinecone /   |
|    text)         |     |  - Embedding    |     |    Weaviate /    |
|  - PostgreSQL /  |     |  - Metadata     |     |    Qdrant)       |
|    MongoDB       |     |    Tagging      |     |  - LLM API       |
|  (user profile)  |     |                 |     |  - Response API  |
+------------------+     +-----------------+     +------------------+
```

---

### A.2. Indexing Pipeline: Từ S3 Đến Vector DB

**Bước 1 - Phát hiện file mới trên S3:**
- S3 Event Notification kích hoạt khi có file mới upload (`s3:ObjectCreated`).
- Event được gửi đến SQS Queue hoặc Lambda / webhook handler.
- Dự phòng: cron job mỗi 5 phút poll S3 bucket cho các file có `LastModified` > checkpoint cuối.

**Bước 2 - Lấy file và trích xuất text:**

| Loại file | Cách xử lý |
|-----------|------------|
| PDF | PDFMiner / PyMuPDF → extract text theo từng trang |
| Video transcript | Parse `.srt` / `.vtt` / `.txt` → loại bỏ timestamp |
| Text thuần | Đọc trực tiếp, loại bỏ ký tự đặc biệt |

**Bước 3 - Chuẩn hóa (Normalization):**
- Loại bỏ HTML tags, ký tự unicode lạ, dấu xuống dòng dư.
- Chuẩn hóa khoảng trắng, lowercase khi cần.
- Loại bỏ đoạn quá ngắn (< 50 ký tự) hoặc đoạn chỉ là header.

**Bước 4 - Chunking:**

```
Chunk size khuyến nghị:
- PDF / text dài:     512 tokens, overlap 64 tokens
- Video transcript:   256 tokens, overlap 32 tokens
  (câu ngắn hơn, nên chunk nhỏ để giữ ngữ cảnh)

Lý do:
- 512 tokens: đủ lớn để giữ ngữ cảnh, đủ nhỏ để embedding chính xác
- Overlap 64 tokens: tránh mất thông tin tại biên chunk
- Transcript dùng 256 vì mỗi câu độc lập, overlap ít hơn cũng đủ
```

**Bước 5 - Tạo Metadata cho mỗi chunk:**

```json
{
  "doc_id": "uuid-của-tài-liệu",
  "chunk_index": 3,
  "source": "s3://weupbook-docs/course_01/lesson_02.pdf",
  "file_type": "pdf",
  "course_id": "course_01",
  "topic": "machine_learning_basics",
  "level": "beginner",
  "upload_date": "2026-03-05",
  "title": "Lesson 02 - Linear Regression",
  "language": "vi",
  "page_number": 4
}
```

**Cách xác định `level` và `topic`:**
- Lấy từ DB (table `documents` có cột `level`, `topic`, `course_id`).
- Hoặc dùng LLM classifier nhẹ (prompt ngắn) để tự động gán nhãn nếu thiếu.

**Bước 6 - Tạo Embedding và lưu vào Vector DB:**
- Dùng model: `text-embedding-3-small` (OpenAI) hoặc `bge-m3` (open-source).
- Upsert vector kèm metadata vào Pinecone / Qdrant / Weaviate.
- Lưu trạng thái index vào DB (`indexed_at`, `chunk_count`).

---

### A.3. Query Pipeline: Từ User Hỏi Đến Trả Lời + Gợi Ý

**Bước 1 - Nhận câu hỏi từ user:**
- API nhận: `{ user_id, question, session_id }`.
- Lấy user profile từ DB: `{ level, topics_of_interest, completed_docs[], learning_history }`.

**Bước 2 - Query Rewriting (tùy chọn):**
- Nếu câu hỏi quá ngắn hoặc mơ hồ, dùng LLM viết lại thành câu query rõ ràng hơn.
- Ví dụ: "bài này là gì?" → "Giải thích khái niệm linear regression trong machine learning".

**Bước 3 - Hybrid Search trong Vector DB:**

```
Vector Search (semantic):
  - Embed câu hỏi → search top-K chunks tương tự về nội dung

Metadata Filter (tự động áp dụng):
  - level = user.level  (chỉ tìm tài liệu phù hợp trình độ)
  - topic IN user.topics_of_interest  (ưu tiên chủ đề quan tâm)
  - doc_id NOT IN user.completed_docs  (tránh gợi ý đã học)

Kết quả: top 5–8 chunks phù hợp nhất
```

**Bước 4 - Reranking (tùy chọn nhưng khuyến nghị):**
- Dùng Cohere Rerank hoặc cross-encoder để sắp xếp lại top-K chunks.
- Loại bỏ chunks có score < ngưỡng (e.g., < 0.65).

**Bước 5 - Tạo Prompt và Gọi LLM:**

**Template prompt theo level:**

```
[System Prompt - Beginner]
Bạn là giáo viên dạy online chuyên giải thích đơn giản.
Người dùng ở trình độ BEGINNER. Hãy:
- Dùng ngôn ngữ đơn giản, tránh thuật ngữ kỹ thuật phức tạp.
- Giải thích bằng ví dụ cụ thể, quen thuộc trong cuộc sống.
- Chia bước rõ ràng nếu hướng dẫn làm gì đó.
- Không nói nhiều hơn 3 ý chính trong một câu trả lời.
- Nếu có thuật ngữ kỹ thuật, phải giải thích ngay ở đó.

[System Prompt - Intermediate]
Bạn là giáo viên dạy online cho người đã có nền tảng.
Người dùng ở trình độ INTERMEDIATE. Hãy:
- Có thể dùng thuật ngữ kỹ thuật nhưng giải thích ngắn khi cần.
- Đi sâu vào cơ chế, lý thuyết, so sánh các phương pháp.
- Gợi ý cách áp dụng vào dự án thực tế.
- Khuyến khích tư duy phản biện và đặt câu hỏi tiếp theo.

[Context]
Tài liệu tham khảo:
{retrieved_chunks}

[User Question]
{question}

[Instructions]
- Trả lời dựa trên tài liệu trên.
- Cuối câu trả lời, thêm phần "Tài liệu gợi ý" kèm doc_id và title.
- Nếu không đủ thông tin trong tài liệu, nói rõ là không có đủ thông tin.
- Không lặp lại nguyên văn đoạn trong tài liệu.
- Mỗi câu trả lời chỉ gợi ý tối đa 3 tài liệu.
```

**Bước 6 - Parse Response và Tạo Gợi Ý:**
- Parse câu trả lời để lấy danh sách `doc_id` gợi ý.
- Trả về API response:

```json
{
  "answer": "Linear regression là...",
  "recommendations": [
    {
      "doc_id": "uuid-001",
      "title": "Lesson 02 - Linear Regression",
      "topic": "machine_learning_basics",
      "level": "beginner",
      "link": "https://weupbook.com/course/01/lesson/02",
      "reason": "Tài liệu chính giải thích khái niệm này"
    }
  ],
  "session_id": "sess-xyz"
}
```

---

## B. Workflow Tự Động Hóa

### B.1. Trigger

Hệ thống được kích hoạt khi:
1. **S3 Event**: File mới được upload → S3 fires `s3:ObjectCreated` → SQS / Lambda nhận event.
2. **DB Flag**: Bảng `documents` có record mới với `status = 'pending_index'`.
3. **Webhook**: Hệ thống học tập (LMS) gọi webhook `POST /api/documents/new` sau khi instructor upload xong.
4. **Cron (dự phòng)**: Mỗi 10 phút, quét DB tìm records có `indexed_at IS NULL`.

**Ưu tiên**: S3 Event → Webhook → DB Flag → Cron (dự phòng).

---

### B.2. Các Bước Workflow Chính

```
[Trigger]
    |
    v
[1. Lấy thông tin file từ S3 + DB]
    - S3: download file (hoặc lấy presigned URL)
    - DB: lấy metadata (course_id, level, topic, instructor_id)
    |
    v
[2. Trích xuất và chuẩn hóa text]
    - PDF: PyMuPDF
    - Transcript: parse srt/vtt
    - Text: đọc trực tiếp
    - Loại bỏ nhiễu, chuẩn hóa encoding
    |
    v
[3. Kiểm tra chất lượng nội dung]
    - Nếu text < 100 ký tự: đánh dấu lỗi, notify admin
    - Nếu encoding sai: thử fix, nếu vẫn lỗi → skip + log
    |
    v
[4. Chunking + Embedding + Index vào Vector DB]
    - Chia chunks theo chiến lược đã mô tả
    - Tạo embedding cho từng chunk
    - Upsert vào Vector DB với đầy đủ metadata
    - Update DB: status = 'indexed', indexed_at = now()
    |
    v
[5. Lấy danh sách user phù hợp]
    - Query DB: tìm users có level match với tài liệu mới
    - Filter: user.topics_of_interest INTERSECT document.topics
    - Filter: doc chưa nằm trong user.completed_docs
    - Filter: user chưa nhận thông báo về tài liệu này
    - Kết quả: danh sách {user_id, email, zalo_id, ...}
    |
    v
[6. Gọi LLM tạo tóm tắt và gợi ý cá nhân hóa]
    - Dùng LLM tạo: chủ đề chính, mô tả ngắn (2–3 câu), gợi ý học
    - Personalize theo level của từng user
    |
    v
[7. Gửi thông báo]
    - Email (SendGrid / SES): kèm link tài liệu
    - Zalo OA / Slack: push notification ngắn gọn
    - In-app notification: qua WebSocket hoặc polling
    - Log trạng thái gửi vào DB
    |
    v
[8. Kết thúc - Cập nhật trạng thái]
    - Đánh dấu tài liệu đã gửi thông báo
    - Log metrics (số user nhận, tỷ lệ mở, ...)
```

---

### B.3. Xử Lý Lỗi

| Tình huống | Xử lý |
|------------|-------|
| File hỏng (corrupt PDF, encoding sai) | Log lỗi, update DB `status = 'error'`, gửi alert đến admin. Không retry tự động. |
| S3 không trả kết quả (timeout) | Retry 3 lần với exponential backoff (5s, 15s, 45s). Nếu vẫn lỗi, đẩy vào DLQ (Dead Letter Queue). |
| LLM API timeout / rate limit | Retry với backoff. Nếu vượt 3 lần, dùng fallback: gợi ý bằng keyword matching đơn giản thay vì LLM. |
| Vector DB upsert lỗi | Retry chunk lỗi. Nếu persist, log và alert. Các chunk khác vẫn tiếp tục. |
| Gửi thông báo thất bại (email bounce, Zalo fail) | Retry 2 lần. Log failure. Đánh dấu user là `notification_failed` để retry sau. |
| Không có user phù hợp | Log warning, không gửi gì, kết thúc workflow bình thường. |

---

### B.4. Mô Tả Tool / Công Nghệ Sử Dụng

**Option 1 - Dùng n8n / Make:**
```
S3 Event → n8n Webhook Trigger
  → Node: Download S3 file
  → Node: HTTP Request (Python microservice: extract + chunk + embed)
  → Node: Upsert Pinecone
  → Node: Query PostgreSQL (lấy users phù hợp)
  → Node: HTTP Request (LLM API - tạo tóm tắt)
  → Node: SendGrid / Zalo API (gửi thông báo)
  → Node: Update PostgreSQL (cập nhật trạng thái)
```

**Option 2 - Python Pipeline:**
```
cron (APScheduler) / SQS consumer
  → boto3: download file từ S3
  → PyMuPDF / srt parser: extract text
  → langchain / custom: chunk + embed
  → Pinecone / Qdrant client: upsert
  → psycopg2 / motor: query user profiles
  → anthropic / openai SDK: tạo tóm tắt
  → sendgrid / zalo SDK: gửi notification
  → DB update: mark done
```

---

## C. Tối Ưu Hóa (Không Bắt Buộc)

### C.1. Giảm Chi Phí Token và Tăng Tốc Độ

**Cache Embedding:**
- Nếu cùng một câu hỏi được hỏi nhiều lần, cache kết quả embedding + retrieved chunks vào Redis (TTL 1h).
- Tiết kiệm: không phải gọi embedding API mỗi lần.

**Cache LLM Response:**
- Nếu câu hỏi giống nhau (hash match), trả response đã cache thay vì gọi LLM lại.
- Áp dụng với các câu hỏi phổ biến có answer giống nhau cho mỗi level.

**Giảm Số Chunk Gửi Vào LLM:**
- Chỉ gửi top-3 chunks thay vì top-8.
- Dùng reranker để đảm bảo 3 chunks đó là tốt nhất.
- Giảm context window → giảm chi phí và tăng tốc độ.

**Batch Embedding:**
- Khi index tài liệu mới, embed nhiều chunks cùng lúc (batch API) thay vì từng cái.
- OpenAI cho phép batch 2048 inputs một lần.

**Mô Hình Nhẹ Hơn Cho Các Tác Vụ Phụ:**
- Rewriting câu hỏi / tạo tóm tắt ngắn: dùng `claude-haiku-4-5` hoặc `gpt-4o-mini`.
- Trả lời chính: dùng `claude-sonnet-4-6` cho người dùng intermediate, `haiku` cho beginner (câu trả lời đơn giản hơn).

---

### C.2. Tránh Gợi Ý Trùng Lặp và Cá Nhân Hóa

**Lưu lịch sử gợi ý:**
- Lưu `(user_id, doc_id, recommended_at)` vào DB.
- Khi search, filter out các `doc_id` đã gợi ý trong 30 ngày gần nhất.

**Diversification trong kết quả:**
- Sau khi lấy top-10 chunks, đảm bảo chúng đến từ ít nhất 3 tài liệu khác nhau.
- Tránh trường hợp 5/5 gợi ý đều là cùng một tài liệu.

**Cá Nhân Hóa Theo Profile:**
- Scoring function: `score = semantic_similarity * 0.6 + topic_match * 0.3 + recency * 0.1`.
- Topic match: số lần giao điểm giữa `user.topics` và `doc.topics`.
- Recency: ưu tiên tài liệu mới upload (trong 7 ngày).

**Phân Biệt Gợi Ý "Tiếp Theo" vs "Liên Quan":**
- "Tiếp theo": tài liệu trong cùng course, chapter tiếp theo.
- "Liên quan": tài liệu khác course nhưng cùng topic.
- Luôn hiển thị cả hai loại để tăng khả năng khám phá.

**A/B Testing gợi ý:**
- Theo dõi click-through rate (CTR) của từng kiểu gợi ý.
- Điều chỉnh trọng số scoring function theo thời gian dựa trên data thực tế.
