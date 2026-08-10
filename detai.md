# DANH SÁCH ĐỀ TÀI NGHIÊN CỨU KHOA HỌC CHUẨN

## Phân loại theo tài liệu SR_TDTU_26

### A. ĐỀ TÀI ĐƯỢC ĐỀ XUẤT (6 hướng nghiên cứu mạnh)

#### 1. LLM-assisted SOC Alert Triage
**Tên đầy đủ:** Hệ thống phân loại cảnh báo SOC hỗ trợ bởi mô hình ngôn ngữ lớn

**Xếp hạng:**
- Research quality: 9/10
- Difficulty: 7/10
- Practicality: 9/10

**Mô tả:**
- Sử dụng LLM để giảm khối lượng công việc phân loại cảnh báo an ninh
- So sánh LLM-assisted triage vs rule-based prioritization

**Metrics:**
- Precision, recall, F1
- False-positive rate
- Severity classification accuracy
- Analyst workload
- Processing latency
- Token/API cost

**Ví dụ thực tế:** Meta đã triển khai AI-driven system phân tích logs

---

#### 2. Prompt Injection Against AI-Powered SOC Systems ⭐ ĐỀ XUẤT KHUYẾN NGHỊ
**Tên đầy đủ:** Nghiên cứu và xây dựng hệ thống phân tích cảnh báo an ninh mạng sử dụng LLM có khả năng chống tấn công Prompt Injection

**Xếp hạng:**
- Research quality: 10/10
- Difficulty: 7/10
- Practicality: 9/10

**Mô tả:**
- Nghiên cứu hiệu quả các biện pháp phòng thủ prompt injection
- Dựa trên nghiên cứu USENIX Security 2026 (12,847 log entries, 2,569 adversarial examples)

**Biện pháp phòng thủ cần test:**
- Input sanitization
- Prompt isolation
- Delimiters
- Instruction hierarchy
- Output validation
- Multi-stage analysis

**Metrics:**
- Attack success rate
- False positives/negatives
- Information leakage
- Computational overhead

**Ưu điểm:**
- Tính mới cao (10/10)
- Có cơ sở nghiên cứu mạnh (USENIX 2026)
- Phù hợp Bộ môn Mạng máy tính TDTU
- Khác biệt với đề tài IoT IDS năm trước

---

#### 3. AI Phishing Detection - Robustness Testing
**Tên đầy đủ:** Đánh giá tính bền vững của bộ phát hiện phishing dựa trên AI trước các kỹ thuật phishing mới

**Xếp hạng:**
- Research quality: 9/10
- Difficulty: 6/10
- Practicality: 9/10

**Mô tả:**
- Kiểm tra khả năng generalization của AI phishing detector
- Dựa trên nghiên cứu USENIX 2026 (khảo sát 55 phương pháp AI phishing detection)

**Test cases:**
- Normal phishing
- New phishing domains
- Obfuscated URLs
- URL redirects
- Homoglyph domains
- Benign websites

**Metrics:**
- Generalization capability
- Accuracy across diverse scenarios
- False alarm rate

---

#### 4. Lightweight Intrusion Detection System
**Tên đầy đủ:** Đánh giá trade-off giữa độ chính xác và tài nguyên cho IDS trên phần cứng hạn chế

**Xếp hạng:**
- Research quality: 9/10
- Difficulty: 6/10
- Practicality: 10/10

**Mô tả:**
- So sánh các mô hình ML nhẹ cho IDS
- Phù hợp cho IoT, edge devices, SMEs

**Mô hình so sánh:**
- Random Forest
- XGBoost
- Logistic Regression
- Small neural network
- Autoencoder

**Metrics:**
| Metric | Measurement |
|--------|-------------|
| Detection | Precision/Recall/F1 |
| Performance | packets/sec |
| CPU | % utilization |
| RAM | MB |
| Model size | MB |
| Latency | ms |
| Training time | seconds/minutes |

**Ghi chú:** Nghiên cứu USENIX 2025 đã chỉ ra vấn đề: nhiều IDS báo cáo accuracy cao nhưng không triển khai được thực tế

---

#### 5. LLM vs Traditional SAST for Vulnerability Detection
**Tên đầy đủ:** So sánh hiệu quả LLM và công cụ phân tích tĩnh truyền thống trong phát hiện lỗ hổng phần mềm

**Xếp hạng:**
- Research quality: 9/10
- Difficulty: 6/10
- Practicality: 10/10

**Mô tả:**
- So sánh LLM vs Semgrep (SAST)
- Nâng cấp: Test LLM + SAST kết hợp

**3 điều kiện thí nghiệm:**
1. LLM alone
2. Semgrep alone
3. Semgrep → LLM (hybrid)

**Metrics:**
- True positives/False positives/False negatives
- Vulnerability categories (CWE)
- Explanation quality
- Execution time

**Ví dụ thực tế:** Microsoft đã đánh giá LLM+retrieval trên 183,000+ methods, 9 repos, 4 languages

---

#### 6. AI Penetration Testing Agents
**Tên đầy đủ:** So sánh hiệu năng các kiến trúc agent AI trong penetration testing

**Xếp hạng:**
- Research quality: 10/10
- Difficulty: 9/10
- Practicality: 8/10

**Mô tả:**
- Đánh giá kiến trúc agent nào tốt nhất trong fixed compute budget
- Dựa trên nghiên cứu ICLR 2026 (ARTEMIS)

**Kiến trúc so sánh:**
- Agent A: LLM → tool → observation → LLM
- Agent B: LLM → planner → tool → observation → LLM
- Agent C: Planner → Recon agent → Exploit agent → Verifier

**Test environment:** Controlled CTF environments

**Metrics:**
- Vulnerabilities discovered
- Successful exploits
- Time to first vulnerability
- Number of tool calls
- Token consumption
- False discoveries
- Coverage

**Lưu ý:** Khó nhất trong 6 hướng, cần kỹ năng engineering cao

---

### B. ĐỀ TÀI NÊN TRÁNH (Thiếu tính thực nghiệm)

❌ **1. "AI Cybersecurity for SMEs"**
- Research quality: 5/10
- Quá chung chung, thiếu thực nghiệm
- Dễ biến thành literature review

❌ **2. "Future of AI Cybersecurity"**
- Research quality: 2/10
- Chỉ là conceptual framework
- Không có experiment cụ thể

❌ **3. "AI Adoption Framework"**
- Thiếu measurable results
- Không có controlled experiments

❌ **4. "Benefits of AI for SMEs"**
- Mang tính thông tin, không phải nghiên cứu

---

## C. ĐỀ TÀI ĐÃ THỰC HIỆN TẠI TDTU (2025-2026)

### C.1. Đề tài đạt giải cấp Trường (14 đề tài)

#### GIẢI NHẤT (1)
**Phát triển mô hình học sâu đa mô thức ứng dụng XAI trong hỗ trợ chẩn đoán và tiên lượng bệnh u não**
- Sinh viên: Phạm Huỳnh Quốc Đạt, Nguyễn Hải Đăng, Vương Quốc An
- GVHD: TS. Trịnh Hùng Cường
- Lĩnh vực: AI + Healthcare + XAI

#### GIẢI NHÌ (2)
1. **KneeXpert - Hệ thống trí tuệ nhân tạo trong phân tích và chẩn đoán bệnh khớp gối**
   - SV: Lý Hùng Quốc Châu, Khổng Đức Tuấn, Aung Khant Paing
   - GVHD: TS. Trịnh Hùng Cường

2. **Ứng dụng Text2Motion và Motion2Text trong huấn luyện kỹ năng vận động thể thao**
   - SV: Nguyễn Thị Tuyết Nhung, Aung Kaung Htet, Wai Yan Moe Myint
   - GVHD: TS. Lê Văn Vang

#### GIẢI BA (8)
1. **Nghiên cứu xây dựng mô hình học sâu tích hợp thông tin đa nguồn hỗ trợ quyết định đầu tư chứng khoán Việt Nam**
   - GVHD: TS. Trần Lương Quốc Đại

2. **Thiết kế và triển khai hệ thống phát hiện xâm nhập bất thường trên mạng IoT gia đình dựa trên AI** ⚠️
   - GVHD: TS. Trương Đình Tú
   - **GHI CHÚ:** Đề tài này đã làm AI + IoT IDS → NÊN TRÁNH trùng lặp

3. **Xây dựng mô hình để tối ưu hóa tuyến đường trong logistics**
   - GVHD: TS. Hồ Thị Linh

4. **Phát triển mô hình đa phương thức tích hợp đa nguồn dữ liệu cho dự báo xu hướng kinh tế-tài chính**
   - GVHD: PGS. TS. Lê Anh Cường

5. **Xây dựng hệ thống phân tích quảng cáo sai lệch dựa trên dữ liệu đa phương thức**
   - GVHD: ThS. Võ Thị Kim Anh

6. **Ứng dụng trí tuệ nhân tạo trong phát triển hệ thống học tiếng Anh cá nhân hóa**
   - GVHD: ThS. Vũ Đình Hồng

7. **PiFace - Hệ thống xác thực đa yếu tố bằng nhận dạng khuôn mặt và dữ liệu thẻ trên máy tính nhúng**
   - GVHD: TS. Trần Trung Tín

8. **Xây dựng hệ thống thử đồ ảo dùng AI**
   - GVHD: ThS. Vũ Đình Hồng

#### GIẢI KHUYẾN KHÍCH (3)
1. Dịch máy Trung-Việt với xử lý teencode và tiếng lóng
2. Phân đoạn đứt gãy trong dữ liệu địa chấn 3D
3. Xây dựng hệ thống phân loại quảng cáo đa phương thức

### C.2. Đề tài đạt nghiệm thu cấp Khoa (14 đề tài)
Bao gồm các đề tài về:
- Hồi quy mật độ giao thông
- LLM cho bài toán xếp thời khóa biểu
- AI phân loại biến thể di truyền
- Dự báo chuỗi thời gian (Transformer)
- Gom cụm chuỗi thời gian
- AI đầu tư chứng khoán
- Text-to-Motion cho game
- Robot tự hành quản lý kho
- Logistics thông minh

### C.3. Đề tài nội bộ Khoa (9 đề tài)
Bao gồm:
- Giảm thiểu Hallucination trong RAG bằng Agentic Workflow ⚠️
- Hệ thống điểm danh bằng nhận diện khuôn mặt
- Quản lý văn bản/hợp đồng tích hợp AI
- Tra cứu biến cách tiếng Phạn
- Hệ thống chẩn đoán cây cảnh AI + IoT

---

## D. TIÊU CHÍ ĐÁNH GIÁ ĐỀ TÀI CHUẨN

### D.1. Khuôn mẫu mạnh (Nên có)
Từ khóa trong paper/proposal:
- **evaluation** (đánh giá)
- **benchmark** (chuẩn đối sánh)
- **empirical** (thực nghiệm)
- **detection** (phát hiện)
- **robustness** (tính bền vững)
- **adversarial** (đối nghịch)
- **deployment** (triển khai)
- **automated** (tự động hóa)
- **mitigation** (giảm thiểu)
- **comparative** (so sánh)
- **real-world** (thực tế)
- **operational** (vận hành)
- **false positive/negative**
- **latency** (độ trễ)
- **resource-constrained** (hạn chế tài nguyên)

### D.2. Khuôn mẫu yếu (Nên tránh)
Từ khóa chỉ ra đề tài thiếu thực nghiệm:
- **framework** (khung)
- **roadmap** (lộ trình)
- **future** (tương lai)
- **adoption** (áp dụng)
- **awareness** (nhận thức)
- **benefits** (lợi ích)
- **opportunities** (cơ hội)
- **challenges** (thách thức)
- **cost-effective strategy** (chiến lược hiệu quả chi phí)

### D.3. Công thức đề tài mạnh
```
Bài toán thực tế 
    ↓
Giả thuyết nghiên cứu
    ↓
Thuật toán/Kiến trúc
    ↓
Triển khai (Implementation)
    ↓
Thí nghiệm có kiểm soát (Controlled Experiments)
    ↓
Đánh giá định lượng (Quantitative Evaluation)
    ↓
Trình diễn hoạt động (Working Demonstration)
```

### D.4. Yêu cầu của TDTU
Theo cẩm nang chính thức:
1. ✅ **Giải pháp cho vấn đề thực tế của xã hội**
2. ✅ **Dựa trên mô hình/thuật toán/lý thuyết tiên tiến**
3. ✅ **Triển khai thành ứng dụng minh họa tính thực tiễn**

---

## E. CHIẾN LƯỢC CHỌN ĐỀ TÀI

### E.1. Điều nên làm
✅ Chọn đề tài có thể **thực nghiệm được**
✅ Đề tài có **metrics đo lường rõ ràng**
✅ Có **baseline để so sánh**
✅ Dựa trên **nghiên cứu quốc tế gần đây** (2024-2026)
✅ Tránh **trùng lặp** với đề tài TDTU năm trước
✅ Chọn GVHD có **ấn phẩm gần đây** khớp với đề tài
✅ Đề tài phù hợp với **bộ môn** (Computer Networks, AI/ML, Software Engineering...)

### E.2. Điều nên tránh
❌ Đề tài chỉ là "framework" không có thực nghiệm
❌ Đề tài "tương lai của..." hoặc "lợi ích của..."
❌ Trùng lặp trực tiếp với đề tài năm trước (VD: AI IoT IDS)
❌ Đề tài quá rộng, khó đo lường
❌ Đề tài không có baseline/benchmark
❌ Chọn GVHD chỉ dựa trên danh sách mà không xem ấn phẩm

### E.3. Phù hợp với Bộ môn
**Bộ môn Mạng máy tính** (phù hợp nhất cho đề tài an ninh mạng):
- TS. Trương Đình Tú (đã hướng dẫn AI IoT IDS - Giải Ba)
- TS. Trần Thanh Nam
- TS. Bùi Quy Anh
- TS. Trần Trung Tín
- ThS. Lê Viết Thanh
- CN. Nguyễn Văn Hậu

**Bộ môn Khoa học Máy tính** (AI/ML):
- PGS. TS. Lê Anh Cường
- TS. Trịnh Hùng Cường (đã hướng dẫn 2 đề tài Giải Nhất + Giải Nhì)
- TS. Trần Lương Quốc Đại

---

## F. KẾT LUẬN VÀ KHUYẾN NGHỊ

### Đề tài được khuyến nghị nhất:
⭐ **"Nghiên cứu và xây dựng hệ thống phân tích cảnh báo an ninh mạng sử dụng LLM có khả năng chống tấn công Prompt Injection"**

**Lý do:**
1. Research quality cao (10/10)
2. Có cơ sở nghiên cứu mạnh (USENIX Security 2026)
3. Khác biệt rõ với đề tài năm trước
4. Phù hợp Bộ môn Mạng máy tính
5. Có thể thực nghiệm và đo lường rõ ràng
6. Có demo thuyết phục (với/không phòng thủ)
7. Có tiềm năng công bố khoa học

### Các đề tài thay thế tốt:
1. LLM + SAST for vulnerability detection (9/10, dễ làm hơn)
2. AI Phishing Detection robustness (9/10, rõ ràng)
3. Lightweight IDS (9/10, thực tế cao)

### Lưu ý cuối:
- Kinh phí đề xuất ≤3 triệu VND
- Chuẩn bị kỹ đề cương (deadline 15/10/2026)
- Tham gia CLB Vườn ươm để học hỏi kinh nghiệm
- Báo cáo hàng tháng từ 11/2026-05/2027
- Mục tiêu: Điểm ≥70 để lên cấp Trường
