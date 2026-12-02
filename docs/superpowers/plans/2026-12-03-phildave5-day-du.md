# Phildave 5 đầy đủ như Phildave 3–4 — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans (Native) to implement this plan task-by-task, then one fresh reviewer on the whole branch. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Viết lại 18 bài Phildave 5 trong app cho dày và rõ như Phildave 3 và 4, dựa trên toàn bộ lời thầy (bản chép tiếng Hàn) và các phím sáng trên bàn phím ảo của video.

**Architecture:** Nội dung bài nằm trong khối JSON `<script id="lessons">` của `index.html`, sinh từ `p5_lessons.py` (Python, ngoài repo, ở `/home/claude/p5/`). Mỗi task viết lại một nhóm bài trong `p5_lessons.py`, chèn lại vào `index.html`, chạy bộ test `?test`. Không đổi code app ngoài một test độ sâu mới.

**Tech Stack:** HTML/JS một file (app hiện tại), Python 3 để sinh JSON, Playwright (Chromium headless) chạy `index.html?test`.

**Spec:** Yêu cầu của Tín trong cuộc trò chuyện ngày 2026-12-03: "ghi rõ như phần 3 và 4"; đọc cả bài 6 và 18 (bản chép lời lấy lại bằng `LAY-LAI-6-18.bat`). Nguồn nội dung: `/home/claude/p5/compact/<bài>.txt` (lời thầy + nốt sáng theo mốc giờ), ảnh trang giáo trình `/home/claude/p5/analysis/<bài>/pages/`, sổ tay Phildave 5 (Claude Docs).

## Global Constraints

- Mức độ sâu so sánh: P3 trung bình 5,7 màn giảng/bài, ~1.940 ký tự/bài; P4 5,5 màn, ~1.380 ký tự/bài. Mục tiêu P5: **≥ 5 màn giảng và ≥ 1.300 ký tự mỗi bài** (bài mở đầu và bài 18 nếu lời thầy ngắn: ≥ 4 màn).
- Quy tắc sẵn có của app (bộ test đang kiểm): 2–10 màn/bài, mỗi màn 1–6 câu; tip ≤ 2 câu; tối đa 3 câu đố riêng; không viết tắt kiểu "(X trên Y)"; không dùng cụm "7 trơn"; mục bài tập phải đúng `checkLessonHarmony`; câu đố riêng không trùng ý câu tự sinh.
- Văn phong (từ hồ sơ app): giải thích như thầy dạy người mới; mỗi ý mới nói đủ "là gì, vì sao, ví dụ cụ thể"; thuật ngữ tiếng Việt khi có, giữ tiếng Anh khi không có (voicing, tension, altered, sus4, II–V); ký hiệu hợp âm ngắn (D9, Db13(#11), C7(b9)); mẹo bàn phím tính sẵn (gốc lùi một cung…) thay vì đếm nửa cung.
- Thế bấm chỉ lấy từ nốt sáng trên bàn phím ảo (`♪` trong file compact) hoặc trang giáo trình; không bịa.
- Mỗi bài có ít nhất một màn so sánh `compare` A/B khi thầy so sánh hai cách, và ví dụ bài hát thầy phân tích (tên bài tiếng Hàn + chỗ hợp âm).
- Không đẩy lên GitHub; chép `index.html` vào `D:\Phildave\App thu` khi máy kết nối.

## Review Focus

1. Thế bấm ghi trong bài khác với nốt sáng trong video (lỗi đọc phím, nhất là quãng tám thấp) → reviewer đối chiếu ngẫu nhiên 10 thế bấm với file compact.
2. Nút Nghe phát mảng nốt có ký tự lạ (ví dụ `Bb2 B2` sót) → test: mọi nốt trong `play` của P5 qua `parseNote` không null (đã có trong `loadLessons`).
3. Câu đố riêng có đáp án không nằm trong lựa chọn hoặc trùng ý câu tự sinh → test "Kho câu hỏi A3" sẵn có.
4. Bài giọng D/E/F/G ghi tên nốt theo giọng C (C# viết Db…) → reviewer đọc lại phần chữ của bài 15–34.
5. Màn giảng quá dài trên điện thoại (Y700, điện thoại Android) → giới hạn 6 câu/màn sẵn có; reviewer xem ảnh chụp một bài ở bề ngang 412 px.

---

### Task 1: Test độ sâu cho Phildave 5

**Files:**
- Modify: `index.html` (mảng `TESTS`)

**Interfaces:**
- Produces: test `P5 đầy đủ: mỗi bài ≥ 5 màn (bài mở đầu, bài 18: ≥ 4) và ≥ 1300 ký tự; ≥ 2 mục bài tập; có ít nhất 6 bài có màn so sánh`.

- [ ] **Step 1: Viết test** — đếm trên `loadLessons().lessons.filter(l => l.part === 5)`; ngoại lệ `p5-01`, `p5-09` (≥ 4 màn, ≥ 900 ký tự).
- [ ] **Step 2: Chạy `?test`** — Expected: test mới FAIL (bản hiện tại 3,4 màn/bài).

### Task 2: Viết lại bài mở đầu, 1, 7, 8 (p5-01, p5-02, p5-04, p5-05)

**Files:** Modify `/home/claude/p5/p5_lessons.py`; chèn lại vào `index.html`.

- [ ] **Step 1:** Đọc trọn `compact/chordjazzharmonyccm(36).txt`, `코배실1강.txt`, `코배실7강.txt`, `코배실8강.txt`.
- [ ] **Step 2:** Viết lại 4 bài theo Global Constraints (≥ 5 màn, so sánh A/B, ví dụ bài hát).
- [ ] **Step 3:** Chèn JSON, chạy `?test` — Expected: chỉ còn test độ sâu FAIL vì các bài chưa làm.

### Task 3: Bài 11, 12, 15, 19 (p5-06, p5-07, p5-08, p5-10)

Như Task 2 với `코배실11강`, `12강`, `15강`, `19강`.

### Task 4: Bài 20, 21, 23, 28 (p5-11, p5-12, p5-13, p5-14)

Như Task 2 với `코배실20강`, `21강`, `23강`, `28강`.

### Task 5: Bài 29, 31, 33, 34 (p5-15, p5-16, p5-17, p5-18)

Như Task 2 với `코배실29강`, `31강`, `33강`, `34강`.

### Task 6: Bài 6 và 18 (p5-03, p5-09) — cần máy của Tín

- [ ] **Step 1:** Khi máy kết nối: chạy `fetch_srt.py` (qua device_bash hoặc `LAY-LAI-6-18.bat`), chép 2 file `.ko.srt` về, chạy `merge.py` + `compact.py`.
- [ ] **Step 2:** Viết lại p5-03, p5-09 như Task 2; bổ sung phần giải thích bài 6 và 18 vào sổ tay Phildave 5.
- [ ] **Step 3:** `?test` — Expected: PASS toàn bộ, kể cả test độ sâu.

### Task 7: Review độc lập + kiểm tra cuối

- [ ] **Step 1:** Một agent review mới (không thấy quá trình viết) đọc các bài P5 trong `index.html` đối chiếu file compact theo Review Focus 1–5.
- [ ] **Step 2:** Sửa các điểm review nêu; chạy `?test` — Expected: TEST n/n.
- [ ] **Step 3:** Chép `index.html` vào `D:\Phildave\App thu`; commit cục bộ trong repo (không push).
