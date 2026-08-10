# 01 · Choosing a Strong Research Topic · Cách Chọn Đề Tài Nghiên Cứu Mạnh

> Guidance on distinguishing **informative** topics from **experiment-drivable** ones for a college research project in AI & cybersecurity.
> Hướng dẫn phân biệt đề tài **mang tính thông tin** với đề tài **có thể thực nghiệm** cho một dự án nghiên cứu cấp sinh viên về AI & an ninh mạng.

---

## English

The distinction between "informative" and "experiment-drivable" matters a lot.

A paper that says *"SMEs should adopt affordable AI cybersecurity"* is mostly informative. For a college research project, you want something where you can **build, test, measure, and demonstrate** a concrete artifact or intervention.

### What to reject

Avoid topics like these — they tend to become literature reviews or conceptual frameworks, and they are difficult to turn into a convincing experiment:

- "The future of AI in cybersecurity"
- "Cost-effective AI cybersecurity for SMEs"
- "Benefits of AI for SMEs"
- "AI adoption in cybersecurity"
- "A framework for AI-driven cybersecurity"
- "The future of cost-effective cybersecurity"

SME papers are useful mainly as **background literature**. For example, the 2022 SME study identifies AI security use cases, while the newer papers propose frameworks. That establishes the problem, but doesn't automatically give you a strong experimental research question.

### What you want instead

Use this structure:

```
Problem → intervention → experiment → measurable result
```

Example:

- **Problem:** Security teams receive too many alerts.
- **Intervention:** Use an LLM to triage IDS alerts.
- **Experiment:** Compare LLM-assisted triage against conventional rule-based prioritization.
- **Metrics:** precision, false-positive reduction, severity classification accuracy, processing time.

That is research you can actually build.

---

### Direction 1 — LLM-assisted SOC alert triage

Probably one of the strongest options.

**Research question:** Can an LLM reduce the workload of security analysts when triaging network security alerts without significantly reducing detection accuracy?

```
IDS / logs
    ↓
Alert collection
    ↓
Traditional severity/rule system          vs          LLM-assisted triage
                                                     → priority + explanation + recommended action
```

**Metrics:** precision, recall, F1, false-positive rate, severity classification accuracy, analyst workload, processing latency, token/API cost.

There is already real-world evidence that organizations use AI agents for log analysis. Meta, for example, has described an AI-driven system that analyzes logs and artifacts to validate user-data-access policy violations.

---

### Direction 2 — Prompt injection against AI-powered SOC systems

Even more interesting if you want the **security** side rather than simply applying ML.

Recent USENIX Security research directly studies this. One **2026 study** demonstrates that attackers can embed malicious instructions inside network logs that are later consumed by LLM-based SOC systems — the researchers call this **passive prompt injection**. Their benchmark contains **12,847 log entries**, including **2,569 adversarial examples**.

**Research question:** How effective are different defenses against prompt injection in LLM-based security log analysis?

Normal pipeline:

```
Security log → LLM → security analysis
```

Attack:

```
normal log + malicious injected instruction → LLM → incorrect analysis
```

Defenses to test:

- input sanitization
- prompt isolation
- delimiters
- instruction hierarchy
- output validation
- multi-stage analysis

**Metrics:** attack success rate, false positives, false negatives, information leakage, computational overhead.

That is a proper experimental cybersecurity paper.

---

### Direction 3 — AI phishing detection that survives changing phishing attacks

This is particularly good because it exposes a major flaw in many academic papers.

A **2026 USENIX Security study** examined **55 AI-based phishing detection approaches** and found that many reported high accuracy but did not adequately test things such as evolving phishing tactics, diverse legitimate websites, privacy, and false alarms.

That gives you a research gap. Instead of *"Can AI detect phishing websites?"* (done thousands of times), do:

**Research question:** How robust are AI-based phishing detectors against previously unseen phishing techniques?

```
    Training phishing data
            ↓
        ML classifier
            ↓
        Test on:
     ├── normal phishing
     ├── new phishing domains
     ├── obfuscated URLs
     ├── URL redirects
     ├── homoglyph domains
     └── benign websites
```

Measure **generalization** rather than just accuracy.

---

### Direction 4 — Lightweight intrusion detection

Very feasible for a college project. Instead of *"AI can detect network attacks"*, ask:

**Research question:** What is the best accuracy/resource trade-off for an intrusion detection model on low-resource hardware?

Compare: Random Forest, XGBoost, Logistic Regression, a small neural network, perhaps an autoencoder.

| Metric | Measurement |
|---|---|
| Detection | Precision / Recall / F1 |
| Performance | packets/sec |
| CPU | % utilization |
| RAM | MB |
| Model size | MB |
| Latency | ms |
| Training time | seconds/minutes |

Recent research continues to investigate lightweight IDS models for constrained environments. More importantly, researchers increasingly criticize papers that report impressive detection accuracy without demonstrating practical deployability. A **2025 USENIX study** implemented **eight provenance-based IDS systems** and found major deployment problems despite the high detection rates reported by prior work — exactly the mindset you want: *"Does it actually work outside the benchmark?"*

---

### Direction 5 — LLM vs traditional static analysis for vulnerability detection

The cleanest AI + software security project.

**Research question:** How effective are LLMs at detecting software vulnerabilities compared with traditional static analysis tools?

```
        Vulnerable source code
                ↓
 ┌───────────────────────────┐
 │ LLM        Semgrep (SAST) │
 └─────────────┬─────────────┘
               ↓
        Compare findings
```

**Metrics:** true positives, false positives, false negatives, vulnerability categories, explanation quality, execution time.

Make it more interesting:

**Research question (upgrade):** Does providing an LLM with static-analysis findings improve vulnerability detection?

```
LLM alone   vs   Semgrep alone   vs   Semgrep → LLM
```

That third condition is where the research becomes interesting. Recent production work from **Microsoft** also shows that LLM + retrieval approaches can materially improve detection of contextual privacy problems in code compared with a standalone LLM — their evaluation covered **more than 183,000 methods** across **nine repositories** and **four languages**.

---

### Direction 6 — AI pentesting agents

The most exciting option, but also potentially the hardest.

There is already **2026 research** (the ICLR 2026 paper on **ARTEMIS**) evaluating AI agents against human penetration testers. A more interesting college project would not simply repeat *"Are AI agents good at pentesting?"*, but instead ask:

**Research question:** Which agent architecture produces the best penetration-testing performance under a fixed compute/API budget?

```
Agent A:  LLM → tool → observation → LLM
Agent B:  LLM → planner → tool → observation → LLM
Agent C:  Planner → Recon agent → Exploit agent → Verifier
```

Test them against controlled CTF environments.

**Metrics:** vulnerabilities discovered, successful exploits, time to first vulnerability, number of tool calls, token consumption, false discoveries, coverage.

Very researchable, though significantly more engineering-heavy.

---

### Ranking (Research quality · Difficulty · Practicality)

| Topic | Research quality | Difficulty | Practicality |
|---|:-:|:-:|:-:|
| LLM SOC alert triage | 9/10 | 7/10 | 9/10 |
| Prompt injection in SOC log analysis | 10/10 | 7/10 | 9/10 |
| Robust phishing detection | 9/10 | 6/10 | 9/10 |
| Lightweight IDS | 9/10 | 6/10 | 10/10 |
| LLM vulnerability detection | 9/10 | 6/10 | 10/10 |
| AI pentesting agents | 10/10 | 9/10 | 8/10 |
| "AI cybersecurity for SMEs" | 5/10 | 5/10 | 6/10 |
| "Future of AI cybersecurity" | 2/10 | 2/10 | 2/10 |

---

### The strongest pattern

Look for papers containing words like:

> **evaluation, benchmark, empirical, detection, robustness, adversarial, deployment, automated, mitigation, comparative, real-world, operational, false positive, latency, resource-constrained**

Avoid papers whose primary contribution is:

> **framework, roadmap, future, adoption, awareness, benefits, opportunities, challenges, cost-effective strategy**

unless the framework gives you an experiment to reproduce or extend.

The recent literature is moving toward exactly this practical standard. USENIX research explicitly shows cases where impressive benchmark results fail to translate into deployable systems, and newer work focuses on actionable outputs rather than merely higher detection accuracy.

**For a college research project, *"we built X and experimentally demonstrated Y under conditions Z"* is substantially stronger than *"we propose a framework for X."***

---

## Tiếng Việt

Sự khác biệt giữa đề tài **mang tính thông tin** và đề tài **có thể thực nghiệm** rất quan trọng.

Một bài báo kiểu *"DN vừa và nhỏ nên áp dụng an ninh mạng AI giá rẻ"* chủ yếu mang tính thông tin. Với một dự án nghiên cứu cấp sinh viên, bạn cần thứ mà mình có thể **xây dựng, kiểm thử, đo lường và trình diễn** — một sản phẩm cụ thể hoặc một can thiệp cụ thể.

### Những gì nên tránh

Tránh các chủ đề sau — chúng dễ biến thành bài tổng quan tài liệu hoặc khung khái niệm, rất khó biến thành một thí nghiệm thuyết phục:

- "Tương lai của AI trong an ninh mạng"
- "An ninh mạng AI hiệu quả chi phí cho DN vừa và nhỏ (SME)"
- "Lợi ích của AI cho DN vừa và nhỏ"
- "Áp dụng AI trong an ninh mạng"
- "Một khung (framework) cho an ninh mạng điều khiển bởi AI"
- "Tương lai của an ninh mạng hiệu quả chi phí"

Các bài báo về SME chủ yếu hữu ích làm **tài liệu nền**. Ví dụ, nghiên cứu SME năm 2022 xác định các ca sử dụng bảo mật AI, còn các bài mới hơn đề xuất khung. Điều đó xác lập bài toán, nhưng không tự động cho bạn một câu hỏi nghiên cứu thực nghiệm mạnh.

### Điều bạn muốn thay vào đó

Dùng cấu trúc sau:

```
Bài toán → can thiệp → thí nghiệm → kết quả đo được
```

Ví dụ:

- **Bài toán:** Đội an ninh nhận quá nhiều cảnh báo.
- **Can thiệp:** Dùng LLM để phân loại/ưu tiên cảnh báo IDS.
- **Thí nghiệm:** So sánh phân loại hỗ trợ LLM với ưu tiên theo luật truyền thống.
- **Chỉ số:** độ chính xác (precision), giảm dương tính giả, độ chính xác phân loại mức độ nghiêm trọng, thời gian xử lý.

Đó là nghiên cứu bạn có thể thực sự xây dựng.

---

### Hướng 1 — Phân loại cảnh báo SOC hỗ trợ LLM

Có lẽ một trong những lựa chọn mạnh nhất.

**Câu hỏi nghiên cứu:** LLM có thể giảm khối lượng công việc của chuyên viên an ninh khi phân loại các cảnh báo an ninh mạng mà không làm giảm đáng kể độ chính xác phát hiện không?

```
IDS / nhật ký (logs)
    ↓
Thu thập cảnh báo
    ↓
Hệ thống truyền thống (mức độ/luật)          vs          Phân loại hỗ trợ LLM
                                                          → mức độ ưu tiên + giải thích + hành động đề xuất
```

**Chỉ số:** precision, recall, F1, tỷ lệ dương tính giả, độ chính xác phân loại mức độ nghiêm trọng, khối lượng công việc chuyên viên, độ trễ xử lý, chi phí token/API.

Đã có bằng chứng thực tế cho thấy các tổ chức dùng tác tử AI để phân tích log. Ví dụ, Meta từng mô tả một hệ thống điều khiển AI phân tích log và artifact để xác thực các vi phạm chính sách truy cập dữ liệu người dùng.

---

### Hướng 2 — Prompt Injection nhắm vào hệ thống SOC dùng AI

Thậm chí thú vị hơn nếu bạn muốn khía cạnh **an ninh** thay vì chỉ áp dụng ML.

Nghiên cứu USENIX Security gần đây nghiên cứu trực tiếp vấn đề này. Một **nghiên cứu năm 2026** chứng minh kẻ tấn công có thể nhúng chỉ thị độc hại vào trong các bản ghi mạng (log) sau đó được các hệ thống SOC dùng LLM tiêu thụ — các nhà nghiên cứu gọi đây là **prompt injection thụ động (passive prompt injection)**. Bộ dữ liệu chuẩn (benchmark) của họ chứa **12.847 bản ghi log**, trong đó có **2.569 mẫu tấn công (adversarial examples)**.

**Câu hỏi nghiên cứu:** Các biện pháp phòng thủ khác nhau chống prompt injection trong phân tích log an ninh dựa trên LLM hiệu quả đến đâu?

Quy trình bình thường:

```
Log an ninh → LLM → phân tích an ninh
```

Tấn công:

```
log bình thường + chỉ thị độc hại nhúng vào → LLM → phân tích sai
```

Các biện pháp phòng thủ cần kiểm thử:

- làm sạch dữ liệu đầu vào (input sanitization)
- cô lập prompt (prompt isolation)
- dấu phân cách (delimiters)
- phân cấp chỉ thị (instruction hierarchy)
- xác thực đầu ra (output validation)
- phân tích nhiều tầng (multi-stage analysis)

**Chỉ số:** tỷ lệ tấn công thành công, dương tính giả, âm tính giả, rò rỉ thông tin, chi phí tính toán.

Đó là một bài báo an ninh mạng thực nghiệm đúng nghĩa.

---

### Hướng 3 — Phát hiện lừa đảo (phishing) bằng AI sống sót qua các cuộc tấn công thay đổi

Hướng này đặc biệt tốt vì nó phơi bày một khiếm khuyết lớn của nhiều bài báo học thuật.

Một **nghiên cứu USENIX Security năm 2026** đã khảo sát **55 phương pháp phát hiện phishing dựa trên AI** và nhận thấy nhiều phương pháp báo cáo độ chính xác cao nhưng không kiểm thử đầy đủ những vấn đề như chiến thuật phishing tiến hóa, website hợp pháp đa dạng, quyền riêng tư và cảnh báo giả (false alarm).

Điều đó tạo ra một khoảng trống nghiên cứu. Thay vì *"AI có phát hiện được website phishing không?"* (đã làm hàng ngàn lần), hãy làm:

**Câu hỏi nghiên cứu:** Các bộ phát hiện phishing dựa trên AI bền vững (robust) đến đâu trước các kỹ thuật phishing chưa từng thấy?

```
    Dữ liệu phishing huấn luyện
            ↓
        Bộ phân loại ML
            ↓
     Kiểm thử trên:
     ├── phishing thông thường
     ├── tên miền phishing mới
     ├── URL bị che giấu (obfuscated)
     ├── URL chuyển hướng (redirect)
     ├── tên miền homoglyph
     └── website hợp pháp
```

Đo **khả năng tổng quát hóa (generalization)** chứ không chỉ độ chính xác.

---

### Hướng 4 — Phát hiện xâm nhập nhẹ (lightweight intrusion detection)

Rất khả thi cho dự án cấp sinh viên. Thay vì *"AI phát hiện được tấn công mạng"*, hãy hỏi:

**Câu hỏi nghiên cứu:** Đánh đổi chính xác/tài nguyên nào là tốt nhất cho một mô hình phát hiện xâm nhập trên phần cứng tài nguyên thấp?

So sánh: Random Forest, XGBoost, Logistic Regression, một mạng nơ-ron nhỏ, có thể thêm autoencoder.

| Chỉ số | Cách đo |
|---|---|
| Phát hiện | Precision / Recall / F1 |
| Hiệu năng | gói/giây (packets/sec) |
| CPU | % sử dụng |
| RAM | MB |
| Kích thước mô hình | MB |
| Độ trễ | ms |
| Thời gian huấn luyện | giây/phút |

Nghiên cứu gần đây tiếp tục điều tra các mô hình IDS nhẹ cho môi trường hạn chế tài nguyên. Quan trọng hơn, các nhà nghiên cứu ngày càng chỉ trích các bài báo công bố độ chính xác phát hiện ấn tượng mà không chứng minh tính khả triển khai thực tế. Một **nghiên cứu USENIX năm 2025** đã triển khai **tám hệ thống IDS dựa trên provenance** và phát hiện những vấn đề triển khai lớn bất chấp tỷ lệ phát hiện cao mà các công trình trước báo cáo — đúng tư duy bạn cần: *"Nó có thực sự chạy được ngoài benchmark không?"*

---

### Hướng 5 — LLM so với phân tích tĩnh truyền thống trong phát hiện lỗ hổng

Dự án AI + an ninh phần mềm sạch sẽ nhất.

**Câu hỏi nghiên cứu:** LLM phát hiện lỗ hổng phần mềm hiệu quả đến đâu so với các công cụ phân tích tĩnh truyền thống?

```
        Mã nguồn có lỗ hổng
                ↓
 ┌───────────────────────────┐
 │ LLM        Semgrep (SAST) │
 └─────────────┬─────────────┘
               ↓
        So sánh kết quả
```

**Chỉ số:** dương tính thật, dương tính giả, âm tính giả, nhóm lỗ hổng (CWE), chất lượng giải thích, thời gian thực thi.

Làm nó thú vị hơn:

**Câu hỏi nghiên cứu (nâng cấp):** Cung cấp kết quả phân tích tĩnh cho LLM có cải thiện phát hiện lỗ hổng không?

```
LLM đơn lẻ   vs   Semgrep đơn lẻ   vs   Semgrep → LLM
```

Điều kiện thứ ba chính là nơi nghiên cứu trở nên thú vị. Công trình sản xuất gần đây của **Microsoft** cũng cho thấy cách tiếp cận LLM + truy hồi (retrieval) có thể cải thiện đáng kể việc phát hiện các vấn đề quyền riêng tư theo ngữ cảnh trong mã so với LLM độc lập — đánh giá của họ bao phủ **hơn 183.000 phương thức** trên **chín kho mã nguồn** và **bốn ngôn ngữ**.

---

### Hướng 6 — Tác tử AI kiểm thử xâm nhập (pentesting)

Lựa chọn thú vị nhất, nhưng cũng có thể là khó nhất.

Đã có **nghiên cứu năm 2026** (bài báo ICLR 2026 về **ARTEMIS**) đánh giá các tác tử AI chống lại những chuyên gia kiểm thử xâm nhập con người trong môi trường thực tế. Một dự án cấp sinh viên thú vị hơn sẽ không lặp lại *"AI có giỏi pentest không?"*, mà hỏi:

**Câu hỏi nghiên cứu:** Kiến trúc tác tử nào tạo ra hiệu năng kiểm thử xâm nhập tốt nhất trong một ngân sách tính toán/API cố định?

```
Tác tử A:  LLM → công cụ → quan sát → LLM
Tác tử B:  LLM → lập kế hoạch → công cụ → quan sát → LLM
Tác tử C:  Lập kế hoạch → Tác tử trinh sát → Tác tử khai thác → Tác tử xác minh
```

Chạy chúng trên các môi trường CTF được kiểm soát.

**Chỉ số:** số lỗ hổng phát hiện, số khai thác thành công, thời gian đến lỗ hổng đầu tiên, số lần gọi công cụ, lượng token tiêu thụ, phát hiện giả, độ phủ (coverage).

Rất có tính nghiên cứu, dù tốn công kỹ thuật (engineering) hơn đáng kể.

---

### Xếp hạng (Chất lượng nghiên cứu · Độ khó · Tính khả thi)

| Chủ đề | Chất lượng nghiên cứu | Độ khó | Tính khả thi |
|---|:-:|:-:|:-:|
| Phân loại cảnh báo SOC bằng LLM | 9/10 | 7/10 | 9/10 |
| Prompt injection trong phân tích log SOC | 10/10 | 7/10 | 9/10 |
| Phát hiện phishing bền vững | 9/10 | 6/10 | 9/10 |
| IDS nhẹ (lightweight) | 9/10 | 6/10 | 10/10 |
| Phát hiện lỗ hổng bằng LLM | 9/10 | 6/10 | 10/10 |
| Tác tử AI kiểm thử xâm nhập | 10/10 | 9/10 | 8/10 |
| "An ninh mạng AI cho SME" | 5/10 | 5/10 | 6/10 |
| "Tương lai của AI an ninh mạng" | 2/10 | 2/10 | 2/10 |

---

### Khuôn mẫu mạnh nhất

Tìm các bài báo chứa các từ như:

> **evaluation (đánh giá), benchmark (chuẩn đối sánh), empirical (thực nghiệm), detection (phát hiện), robustness (tính bền vững), adversarial (đối nghịch), deployment (triển khai), automated (tự động hóa), mitigation (giảm thiểu), comparative (so sánh), real-world (thực tế), operational (vận hành), false positive (dương tính giả), latency (độ trễ), resource-constrained (hạn chế tài nguyên)**

Tránh các bài báo có đóng góp chính là:

> **framework (khung), roadmap (lộ trình), future (tương lai), adoption (áp dụng), awareness (nhận thức), benefits (lợi ích), opportunities (cơ hội), challenges (thách thức), cost-effective strategy (chiến lược hiệu quả chi phí)**

trừ khi khung đó cho bạn một thí nghiệm để tái hiện hoặc mở rộng.

Văn liệu gần đây đang tiến thẳng đến tiêu chuẩn thực tiễn này. Nghiên cứu USENIX thể hiện rõ ràng những trường hợp kết quả benchmark ấn tượng thất bại khi chuyển thành hệ thống khả triển khai, và các công trình mới tập trung vào đầu ra có thể hành động thay vì chỉ độ chính xác phát hiện cao hơn.

**Với một dự án nghiên cứu cấp sinh viên, *"chúng tôi đã xây X và thực nghiệm chứng minh Y trong điều kiện Z"* mạnh hơn đáng kể so với *"chúng tôi đề xuất một khung cho X."***

---

[← Back to index · Quay về mục lục](README.md)