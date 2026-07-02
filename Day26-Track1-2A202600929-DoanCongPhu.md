# Day 26 Lab Submission - Fundraising Intelligence Brief

**Học viên:** Đoàn Công Phú
**Mã học viên:** 2A202600929

---

## 1. Đầu vào — Idea A3 Canvas

| Câu hỏi | Nội dung |
|---|---|
| **Idea AI product bạn đang build trong A3 Canvas là gì?** | **Trợ lý AI y tế (AI Medical Scribe & Clinic Assistant):** Tự động ghi âm, trích xuất thông tin bệnh án thành text chuẩn y khoa và điền vào HIS, đồng thời hỗ trợ follow-up qua Zalo. |
| **Sector / ngành nào?** | HealthTech / Vertical AI (B2B SaaS). |
| **Hiện đang ở giai đoạn nào?** | Prototype (Đang chạy thử nghiệm kín với 5 phòng khám tư). |

---

## 2. Deal Case Brief & Khung định vị

### AI Differentiation Check (Phân tích Idea Trợ lý AI y tế VN)
- **AI giải quyết vấn đề gì, khác gì không dùng AI?** Sử dụng AI (Speech-to-text y khoa + LLM) để tự động tạo clinical notes. Nếu không có AI, đây là dịch vụ BPO gõ máy thuần túy, không thể scale và gross margin cực thấp.
- **Nếu bỏ AI đi, startup còn lại lợi thế gì?** Lưu ý: Việc gọi API Deepgram hay GPT-4o KHÔNG phải là Moat (hào phòng thủ). Moat thực sự nằm ở 3 điểm: (1) Workflow tích hợp trực tiếp vào phần mềm HIS local (Song Ân, E EMR), (2) Local compliance (Cơ chế Anonymize PII on-device trước khi đẩy lên cloud để tuân thủ Nghị định 13/2023), và (3) Vòng lặp Human-in-the-loop QA (có đội ngũ y tế review chéo để đảm bảo an toàn).
- **Có rơi vào bẫy “Unclear differentiation”?** Không. AI không phải tính năng "gắn thêm", mà là động cơ lõi để tối ưu chi phí biên. Tuy nhiên, sự khác biệt hóa thực sự để chiến thắng nằm ở Workflow chuyên biệt và hàng rào bảo mật dữ liệu địa phương.

### Deal Case Brief (Heidi Health - Aspirational Comp)

*Ghi chú: Việc lấy Heidi Health làm comp set nhằm chứng minh TAM toàn cầu và sự quan tâm của quỹ ngoại đối với mô hình Scribe, không phải để so sánh quy mô 1:1 với bản pilot tại VN.*

| Field | Nội dung |
|---|---|
| Tên startup | Heidi Health |
| Sector | HealthTech / AI Medical Scribe |
| Vòng gọi vốn | Series B |
| Investor(s) tham gia | Point72 Private Investments (Lead), Blackbird, Headline, Latitude |
| Ticket size | $65 triệu USD |
| Thời điểm | Ngày 6/10/2025 |
| Deal này là gì? | Heidi Health huy động $65M Series B để mở rộng thị trường toàn cầu. Vòng này nâng định giá công ty lên $465M và tổng vốn gọi được lên $96.6M. |
| Trích nguồn ngắn | Heidi Health công bố nhận $65M đầu tư từ Point72 để scale platform Medical Scribe toàn cầu (định giá $465M). |
| Nguồn 1 | TechCrunch, 6/10/2025. |
| Nguồn 2 | Bloomberg / BusinessWire, 10/2025. |
| Ghi chú độ tin cậy | Primary và Secondary (Đã kiểm chứng độc lập). |

### Định vị framework
- **Stages Of A Startup Equity Funding:** `Series A to Series B` (Venture Capitalists).
- **Venture Capital vs Private Equity:**
  - **Stage of Investment:** Crossover (Late-stage Growth)
  - **Investment Size:** Crossover US$50M-100M
  - **Investor Type:** Series A through C
  - **Giải thích:** Với số vốn lớn $65 triệu USD, vòng này rơi vào mức Crossover thay vì Growth ($10M-50M), do sự tham gia của các quỹ quy mô lớn (Point72).

---

## 3. Investor Mapping Table

| Investor / Quỹ | Loại investor | Sector & stage họ tập trung | Ticket size điển hình | Vì sao fit với idea của bạn? | Nguồn |
|---|---|---|---|---|---|
| **(1) HealthXCapital** | Seed / Pre-Series A VC | HealthTech Nam Á & Đông Nam Á | Thường rót $2M - $4M+ | *Lưu ý rủi ro Stage-Mismatch:* Ticket size thực tế (deal Homage $4.15M, CHIL $2.3M) lớn hơn nhiều so với nhu cầu $250K. Giải pháp: Đưa vào danh sách nurture cho vòng Seed+ hoặc Series A sau này. | Tracxn, SuperScout |
| **(2) Genesia Ventures** | Pre-Seed / Seed VC | Tech / SaaS / Consumer tại VN & Nhật Bản | $500K - $1.5M | Đã rót vốn mạnh vào B2B y tế VN (BuyMed, Docosan). Đã check portfolio: chưa đầu tư đối thủ Medical Scribe trực tiếp nào tại VN (Không có conflict of interest). | Genesia Portfolio Page |
| **(3) FEBE Ventures** | Pre-Seed / Seed VC | Tech / Agnostic tại VN & SEA | $250K - $750K | Có partner tại VN, ra quyết định cực nhanh. Phù hợp cho nhu cầu Pre-Seed $250K. Đã check portfolio: không conflict of interest. | FEBE Ventures Website |

---

## 4. Market Positioning Memo

**Khả năng gọi vốn của AI Medical Scribe tại Việt Nam trong mùa đông gọi vốn**

**1. Bối cảnh thị trường thực tế**
Thống kê 9 tháng đầu năm 2025 từ Tracxn cho thấy vốn Seed tại Đông Nam Á giảm 72% YoY. Dù thị trường thắt chặt, AI Medical Scribe giải quyết bài toán cốt lõi là tăng năng suất khám chữa bệnh, ảnh hưởng trực tiếp tới top-line của phòng khám. Tuy nhiên, rào cản hành vi của bác sĩ và tuân thủ pháp lý là thách thức lớn nhất cần giải quyết chứng minh được trước khi gọi vốn thành công.

**2. Unit Economics (Tách bạch Đã biết vs. Giả định)**

*ĐÃ BIẾT (Từ 5 phòng khám pilot):*
- Số ca trung bình: 20 ca/ngày/phòng khám.
- Thời lượng: ~10 phút/ca. Tổng 4,000 phút audio/tháng.
- Feedback định tính: Bác sĩ bớt được 1 - 1.5 giờ gõ máy/ngày.

*GIẢ ĐỊNH (Cần validate trước vòng Seed):*
- **Pricing:** Dự kiến **$150/tháng** (Chưa test willingness-to-pay). Mức này tương xứng với 30-40 giờ làm việc tiết kiệm được cho bác sĩ.
- **CAC:** Ước tính **$500** (B2B healthcare sales cycle dài 2-4 tháng, cần demo trực tiếp).

*COGS THỰC TẾ (Bao gồm Human Review):*
Trong y tế, không thể loại bỏ hoàn toàn con người vì rủi ro pháp lý và an toàn.
- Chi phí STT (Deepgram/Whisper tiếng Việt y khoa): 4,000 phút × $0.006 = $24.
- Chi phí LLM (Trích xuất token GPT-4o mini): ~$5.
- Human-in-the-loop QA (Sampling 10% ca = 400 phút review × $0.1/phút): $40.
- Tổng Cost to Serve: **$69/tháng**.
- Contribution Margin: **$81/tháng** (Gross Margin: **54%**). *Lưu ý: Biên lợi nhuận này không bị thổi phồng, phản ánh đúng chi phí vận hành an toàn trong y tế.*

**3. Khả năng sinh lời & Chỉ số hiệu quả (Dự phóng)**
- **Payback Period:** $500 (CAC) / $81 (Margin) = **6.1 tháng**.
- **LTV (Giả định 36 tháng):** $81 × 36 = $2,916.
- **LTV:CAC Ratio:** **5.8** (Lý tưởng cho B2B SaaS).

**4. Rủi ro rào cản (Defensibility) & Pháp lý**
- **Cạnh tranh:** Thay vì đối đầu các HIS truyền thống (E EMR, CCDS), chiến lược là tích hợp qua API để hưởng lợi từ tập khách hàng của họ.
- **Pháp lý:** Tuân thủ **Nghị định 13/2023** về dữ liệu cá nhân nhạy cảm bằng cơ chế *Anonymize on-device* trước khi gửi lên Cloud LLM.
- **Trách nhiệm y khoa:** AI định vị là "Drafting Assistant". Bác sĩ bắt buộc phải review và ký số duyệt, chịu trách nhiệm pháp lý cuối cùng (Giống cách Suki AI / Abridge đang làm).

**5. Lộ trình GTM & KPI 9 tháng (Nhu cầu vốn $250K)**
- **Tháng 1-3:** Chuyển đổi 5 khách pilot thành trả phí. Đo lường tỷ lệ Churn thực tế. Chấp nhận chi phí Onboarding & Integration cao (ước tính $200/phòng khám) như khoản đầu tư R&D.
- **Tháng 4-6:** Scale lên 20-30 phòng khám thông qua kênh referral từ 5 KOLs đầu tiên để giảm CAC và đập tan rào cản thói quen của bác sĩ.
- **Tháng 7-9:** Đạt mốc **100 phòng khám trả phí**, chứng minh GTM Playbook đã thành công với mức LTV:CAC > 3. Cần setup **Holdco tại Singapore** để đón dòng vốn $250K thực hiện kế hoạch này.
