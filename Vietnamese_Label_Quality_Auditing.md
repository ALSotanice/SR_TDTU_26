# VIETNAMESE LABEL-QUALITY AUDITING - TÀI LIỆU NGHIÊN CỨU TỔNG HỢP

**Nguồn chính:** https://github.com/Dragonsize/SR_TDTU_26.git - RESEARCH_TOPICS.md  
**Xếp hạng:** 🏆 **BEST OVERALL** (5/5 Feasibility, 4.5/5 Research Novelty, 4.5/5 Publication Potential)  
**Ngày cập nhật:** 12/08/2026

---

## ⭐ TẠI SAO ĐÂY LÀ ĐỀ TÀI TỐT NHẤT?

**Theo RESEARCH_TOPICS.md từ SR_TDTU_26:**

> "My strongest recommendation is **Auditing and Repairing Label Errors in Vietnamese NLP Datasets**. It has an unusually good combination for an undergraduate team: a clear scientific question, Vietnamese relevance, inexpensive experiments, measurable ground truth through manual annotation, established methods to reproduce, and many possible original extensions."

**Nền tảng lý thuyết đẳng cấp:**
- **Confident Learning** nhận **2024 IJCAI-JAIR Best Paper Prize**
- Citation chính thức highlights: theoretical treatment of label noise + practical impact

**Tại sao phù hợp với sinh viên đại học:**
- ✅ Low infrastructure risk
- ✅ Meaningful Vietnamese relevance  
- ✅ Award-winning methodological foundation
- ✅ Realistic path từ reproduction → original contribution
- ✅ Inexpensive experiments (no massive GPU needed)
- ✅ Measurable ground truth through manual annotation

---

## PHẦN 1: TỔNG QUAN VỀ ĐỀ TÀI

### 1.1. Định nghĩa và Phạm vi

**Label-Quality Auditing** là quá trình đánh giá, kiểm tra và đảm bảo chất lượng của dữ liệu được gán nhãn (labeled data) trong các bộ dữ liệu huấn luyện mô hình học máy.

**Vietnamese Label-Quality Auditing** tập trung vào:
- Kiểm tra chất lượng nhãn dữ liệu tiếng Việt
- Phát hiện lỗi gán nhãn (labeling errors)
- Đánh giá độ nhất quán (consistency) của người gán nhãn
- Phát hiện bias trong quá trình gán nhãn
- Cải thiện chất lượng dataset tiếng Việt

### 1.2. Tại sao quan trọng?

**Vấn đề:**
- Dữ liệu kém chất lượng → Mô hình học sai (garbage in, garbage out)
- Tiếng Việt có đặc thù: thanh điệu, từ ghép, sự mơ hồ ngữ nghĩa
- Thiếu dataset tiếng Việt chất lượng cao
- Labeling error phổ biến nhưng khó phát hiện

**Hậu quả của label kém chất lượng:**
- Giảm accuracy của mô hình
- Mô hình học được pattern sai
- Tốn chi phí re-labeling
- Ảnh hưởng đến downstream tasks

### 1.3. Ứng dụng thực tế

**Các lĩnh vực cần label-quality auditing:**
- NLP (Named Entity Recognition, Sentiment Analysis, Text Classification)
- Computer Vision (Object Detection, Image Segmentation)
- Speech Recognition (ASR cho tiếng Việt)
- Machine Translation (Việt-Anh, Trung-Việt)
- Healthcare (Medical record classification)
- Legal Tech (Contract analysis, Legal document classification)

---

## PHẦN 2: NGHIÊN CỨU LIÊN QUAN

### 2.1. Nghiên cứu quốc tế về Label Quality

#### 2.1.1. Confident Learning (Northcutt et al., 2021) 🏆
**Nguồn:** NeurIPS 2021 - "Confident Learning: Estimating Uncertainty in Dataset Labels"  
**Giải thưởng:** **2024 IJCAI-JAIR Best Paper Prize** ⭐

**Tại sao quan trọng:**
> "Its foundational methodology, Confident Learning, received the 2024 IJCAI-JAIR Best Paper Prize, whose official citation specifically highlights its theoretical treatment of label noise and practical impact."

**Paper link:** https://arxiv.org/abs/1911.00068

**Phương pháp:**
- Sử dụng confident joint (C) để ước lượng label noise
- Công thức: `C[i,j] = P(label=i, true_label=j)`
- Không cần mô hình phức tạp, chỉ cần predicted probabilities

**Code công cụ:** cleanlab (https://github.com/cleanlab/cleanlab)

**Ưu điểm:**
- Không cần clean validation set
- Scalable với large datasets
- Có thể áp dụng cho multi-class classification

**Áp dụng cho tiếng Việt:**
- Có thể dùng cho Vietnamese NER, text classification
- Cần train baseline model trước

#### 2.1.2. Data Maps (Swayamdipta et al., 2020)
**Nguồn:** EMNLP 2020 - "Dataset Cartography: Mapping and Diagnosing Datasets with Training Dynamics"

**Phương pháp:**
- Vẽ "bản đồ" dataset dựa trên training dynamics
- 3 metrics chính:
  - **Confidence:** Trung bình probability của true label
  - **Variability:** Độ dao động của confidence qua epochs
  - **Correctness:** Tần suất mô hình dự đoán đúng

**Phân loại examples:**
- **Easy-to-learn:** High confidence, low variability
- **Ambiguous:** Low confidence, high variability (nghi ngờ label sai)
- **Hard-to-learn:** Low confidence, low variability

**Áp dụng cho tiếng Việt:**
- Phát hiện Vietnamese examples khó học
- Tìm ambiguous labels cần re-annotation

#### 2.1.3. Active Learning for Label Correction
**Nguồn:** Multiple papers (Settles, 2009; Zhang et al., 2022)

**Phương pháp:**
- Sử dụng uncertainty sampling để chọn examples cần review
- Metrics: entropy, margin, least confidence
- Giảm chi phí re-labeling bằng cách chỉ review high-uncertainty examples

**Áp dụng cho tiếng Việt:**
- Tiết kiệm chi phí khi audit Vietnamese dataset lớn
- Tập trung vào examples mô hình "không chắc"

#### 2.1.4. Inter-Annotator Agreement (IAA)
**Nguồn:** Standard metrics in NLP

**Metrics:**
- **Cohen's Kappa:** Đo độ nhất quán giữa 2 annotators
- **Fleiss' Kappa:** Đo độ nhất quán giữa ≥3 annotators
- **Krippendorff's Alpha:** Tổng quát hơn, xử lý được missing data

**Công thức Cohen's Kappa:**
```
κ = (P_o - P_e) / (1 - P_e)
P_o: observed agreement
P_e: expected agreement by chance
```

**Áp dụng cho tiếng Việt:**
- Đánh giá chất lượng annotators trong dự án Vietnamese labeling
- Phát hiện annotators kém chất lượng

#### 2.1.5. Pervasive Label Errors in Test Sets (Northcutt et al., 2021)
**Nguồn:** NeurIPS 2021 Datasets & Benchmarks Track

**Phát hiện quan trọng:**
- Label errors substantial across widely used benchmark test sets
- Errors CAN affect model comparisons
- Benchmark auditing itself produces meaningful research

**Ý nghĩa:**
> "Demonstrating that benchmark auditing itself can produce meaningful research."

**Tầm quan trọng cho đề tài:**
- Chứng minh cleaning datasets là research hợp lệ, không chỉ là engineering
- NeurIPS Datasets & Benchmarks track explicitly recognizes data-oriented work

**Paper:** "Pervasive Label Errors in Test Sets Destabilize Machine Learning Benchmarks"

#### 2.1.6. Detecting Label Errors by Using Pre-Trained Language Models
**Nguồn:** Recent NLP research

**Đặc điểm:**
> "Directly studies label-error detection for NLP using pretrained language models, making it particularly relevant to the proposed methodology."

**Relevance:**
- Specifically for NLP tasks
- Uses pretrained models (như PhoBERT cho Vietnamese)
- Methodology directly applicable

---

### 2.2. Nghiên cứu về Vietnamese NLP Datasets

#### 2.2.1. PhoBERT (Nguyen & Nguyen, 2020) - CRITICAL RESOURCE
**Nguồn:** EMNLP 2020 - "PhoBERT: Pre-trained language models for Vietnamese"  
**Link:** https://github.com/VinAIResearch/PhoBERT

**Tại sao quan trọng:**
> "PhoBERT was released as the **first public large-scale monolingual pretrained Vietnamese language model** and reported improvements across multiple Vietnamese NLP tasks."

**Ứng dụng:**
- Baseline model cho Vietnamese label auditing
- Proven effective across Vietnamese NLP tasks
- Public + well-documented

#### 2.2.2. ViNLI - PRIMARY DATASET RECOMMENDATION
**Nguồn:** Vietnamese Natural Language Inference Dataset

**Đặc điểm:**
> "ViNLI provides more than **30,000 human-annotated Vietnamese premise-hypothesis pairs** drawn from more than **800 news articles** across **13 topics**, giving the team a substantial public classification corpus on which to investigate annotation quality."

**Tại sao chọn ViNLI:**
- Large-scale (>30,000 pairs)
- Diverse (800 articles, 13 topics)
- Public + human-annotated
- NLI task suitable cho label-error detection
- Explicitly developed as Vietnamese open-domain benchmark

**⚠️ CRITICAL NOTE:**
> "Start with one primary dataset, preferably **ViNLI**, rather than spreading effort across five corpora."

#### 2.2.3. VnCoreNLP (Nguyen et al., 2018)
**Nguồn:** NAACL 2018

**Datasets:**
- Vietnamese POS tagging: 27,870 sentences
- NER: 16,861 sentences
- Dependency parsing

**Datasets:**
- Vietnamese POS tagging: 27,870 sentences
- NER: 16,861 sentences
- Dependency parsing

**Research gap:**
- Chưa có nghiên cứu audit chất lượng nhãn
- Tiềm năng: audit lại dataset này làm extension

#### 2.2.4. UIT-ViQuAD
**Nguồn:** University of Information Technology, VNUHCM

**Đặc điểm:**
- >23,000 human-created question-answer pairs
- From Vietnamese Wikipedia
- Alternative choice for QA-based auditing

#### 2.2.5. VIMQA
**Nguồn:** Vietnamese Multi-hop QA

**Đặc điểm:**
- >10,000 human-generated multi-hop QA examples
- **QUAN TRỌNG:** Provides sentence-level supporting facts
- Supporting facts = ground truth evidence for validation

#### 2.2.6. ViSoBERT (Nguyen et al., 2022)
**Nguồn:** RIVF 2022

**Dataset:** Social media Vietnamese text

**Đặc thù:**
- Nhiều teencode, viết tắt
- Labeling khó do informal language
- **Gap nghiên cứu:** Chưa có audit system cho social media Vietnamese

#### 2.2.7. UIT-ViSFD (Vietnamese Spam Filtering Dataset)
**Nguồn:** UIT, VNUHCM

**Vấn đề label quality:**
- Spam vs non-spam đôi khi mơ hồ
- Cần inter-annotator agreement study

---

## PHẦN 3: THÁCH THỨC ĐẶC THÙ TIẾNG VIỆT

### 3.1. Đặc điểm ngôn ngữ học

**Thanh điệu:**
- 6 thanh điệu → dễ nhầm lẫn khi gõ nhãn
- VD: "mua" (buy) vs "mưa" (rain) vs "mừa" (celebrate)

**Từ ghép:**
- "Học sinh" (student) vs "Học" (study) + "Sinh" (birth)
- Khó xác định ranh giới entity trong NER

**Không có khoảng trắng giữa từ trong một số trường hợp:**
- "Đại học Tôn Đức Thắng" vs "Đại_học Tôn_Đức_Thắng"
- Segmentation khác nhau → label khác nhau

**Mơ hồ ngữ nghĩa:**
- "Ăn điểm" có thể là "eat points" (game) hoặc "cheating" (thi cử)
- Context-dependent labeling

### 3.2. Vấn đề kỹ thuật

**Encoding issues:**
- Unicode composite vs precomposed (ă vs a + combining breve)
- Label "café" vs "cà phê" không khớp

**Tokenization inconsistency:**
- Công cụ khác nhau → tokenization khác nhau
- VnCoreNLP vs PyVI vs underthesea

**Case sensitivity:**
- "Hà Nội" vs "hà nội" vs "Hà nội"
- Inconsistent capitalization trong labels

### 3.3. Vấn đề con người

**Annotator bias:**
- Miền Bắc vs Miền Nam: từ vựng khác nhau
- VD: "bố" (North) vs "ba" (South) for "father"

**Domain knowledge:**
- Medical/Legal Vietnamese cần chuyên gia
- General annotators dễ gán nhãn sai

**Fatigue:**
- Annotators mệt → label quality giảm dần
- Cần track quality theo thời gian

---

## PHẦN 4: PHƯƠNG PHÁP NGHIÊN CỨU ĐỀ XUẤT

### 4.1. Kiến trúc hệ thống Label-Quality Auditing

```
┌─────────────────────────────────────────────────────┐
│           VIETNAMESE DATASET (RAW)                  │
│   - Text samples                                    │
│   - Existing labels                                 │
│   - Metadata (annotator, timestamp, domain)         │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│         PREPROCESSING MODULE                        │
│   - Unicode normalization                           │
│   - Tokenization (VnCoreNLP/PhoBERT)               │
│   - Case normalization                              │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│         BASELINE MODEL TRAINING                     │
│   - PhoBERT fine-tuning                            │
│   - Cross-validation (5-fold)                      │
│   - Extract predicted probabilities                │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│         LABEL QUALITY ANALYSIS                      │
│   Module 1: Confident Learning                     │
│   Module 2: Data Maps                              │
│   Module 3: Inter-Annotator Agreement              │
│   Module 4: Rule-based checks                      │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│         SUSPICIOUS LABELS RANKING                   │
│   - Combine scores from all modules                │
│   - Priority ranking for re-annotation             │
│   - Export audit report                            │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│         HUMAN REVIEW & CORRECTION                   │
│   - Review top-K suspicious labels                 │
│   - Correct labels                                 │
│   - Update dataset                                 │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│         EVALUATION & ITERATION                      │
│   - Re-train model on cleaned dataset              │
│   - Measure improvement (accuracy, F1)             │
│   - Iterate if needed                              │
└─────────────────────────────────────────────────────┘
```

### 4.2. Chi tiết các Module

#### Module 1: Confident Learning
**Input:**
- Predicted probabilities từ baseline model
- Original labels

**Process:**
```python
from cleanlab.classification import CleanLearning

# Estimate label errors
cl = CleanLearning(clf=model)
label_issues = cl.find_label_issues(X_train, y_train)

# Rank by confidence score
suspicious_indices = label_issues.argsort()[:top_k]
```

**Output:**
- Danh sách indices nghi ngờ label sai
- Confidence score cho mỗi sample

#### Module 2: Data Maps
**Input:**
- Training dynamics (confidence, variability, correctness)

**Process:**
```python
# Track training dynamics
for epoch in range(num_epochs):
    for batch in dataloader:
        outputs = model(batch)
        probs = softmax(outputs)
        
        # Store confidence for true label
        confidence[batch_idx] = probs[true_label]

# Calculate variability
variability = np.std(confidence_history, axis=0)

# Classify examples
ambiguous = (confidence < 0.5) & (variability > threshold)
```

**Output:**
- Data map visualization
- Ambiguous examples list

#### Module 3: Inter-Annotator Agreement
**Input:**
- Multiple annotations per sample (nếu có)

**Process:**
```python
from sklearn.metrics import cohen_kappa_score

# Calculate IAA
for annotator_pair in combinations(annotators, 2):
    kappa = cohen_kappa_score(
        annotations[annotator_pair[0]],
        annotations[annotator_pair[1]]
    )

# Flag low-agreement samples
low_agreement = samples[kappa < threshold]
```

**Output:**
- Kappa scores
- Samples with low agreement

#### Module 4: Rule-based Checks (Vietnamese-specific)
**Rules:**

1. **Encoding check:**
```python
def check_unicode_consistency(text):
    normalized = unicodedata.normalize('NFC', text)
    return text == normalized
```

2. **Label format check:**
```python
def check_ner_format(label):
    # Check BIO tagging consistency
    # B-PER must be followed by I-PER or O, not I-LOC
    return is_valid_bio_sequence(label)
```

3. **Domain-specific check:**
```python
def check_medical_terms(text, label):
    # Medical entities should contain medical keywords
    medical_keywords = load_medical_dictionary()
    if label == "MEDICAL_ENTITY":
        return any(kw in text for kw in medical_keywords)
```

4. **Length check:**
```python
def check_label_length(text, label):
    # Too long entities might be over-labeled
    # Too short entities might be under-labeled
    return min_length <= len(text.split()) <= max_length
```

### 4.3. Evaluation Metrics

**Primary Metrics:**
- **Precision of error detection:** Bao nhiêu % labels được flag là thực sự sai?
- **Recall of error detection:** Bao nhiêu % labels sai được phát hiện?
- **Audit efficiency:** Số lượng samples cần review để tìm N errors

**Secondary Metrics:**
- **Model improvement:** Accuracy/F1 tăng bao nhiêu sau khi fix labels?
- **Cost reduction:** Giảm bao nhiêu % chi phí re-labeling so với review toàn bộ?
- **Time saved:** Thời gian audit so với manual review

**Formula:**
```
Precision = True Positives / (True Positives + False Positives)
Recall = True Positives / (True Positives + False Negatives)
Efficiency = Errors Found / Samples Reviewed
```

---

## PHẦN 5: DATASET ĐỀ XUẤT

### 5.1. Vietnamese NER Dataset
**Nguồn:** VnCoreNLP corpus hoặc tự thu thập

**Kích thước:** 5,000-10,000 câu đã được gán nhãn

**Labels:**
- PER (Person)
- LOC (Location)
- ORG (Organization)
- MISC (Miscellaneous)

**Simulation label errors:**
- Flip 10% labels ngẫu nhiên
- Flip 10% labels theo pattern (VD: PER ↔ ORG)
- Test khả năng phát hiện của hệ thống

### 5.2. Vietnamese Sentiment Analysis Dataset
**Nguồn:** UIT-VSFC (Vietnamese Students' Feedback Corpus)

**Kích thước:** 16,000 reviews

**Labels:**
- Positive
- Negative
- Neutral

**Label quality issues:**
- Neutral class mơ hồ
- Mixed sentiment (vừa positive vừa negative)

### 5.3. Vietnamese Text Classification Dataset
**Nguồn:** VNTC (Vietnamese Text Classification) hoặc tự crawl

**Domains:**
- News categories (thể thao, kinh tế, giải trí...)
- E-commerce product categories

---

## PHẦN 6: THỰC NGHIỆM ĐỀ XUẤT

### 6.1. Experiment 1: Baseline Comparison

**Mục tiêu:** So sánh các phương pháp audit

**Setup:**
- Dataset: Vietnamese NER (10,000 samples)
- Injected errors: 10% random + 10% systematic
- Train baseline PhoBERT model

**Methods to compare:**
1. **Random sampling** (baseline)
2. **Confident Learning**
3. **Data Maps**
4. **Ensemble (CL + DM)**
5. **Proposed system (CL + DM + Rule-based)**

**Metrics:**
- Precision/Recall of error detection at top-K (K=100, 200, 500, 1000)
- AUC-ROC curve
- Time complexity

**Expected result:** Proposed system > Ensemble > Individual methods > Random

### 6.2. Experiment 2: Real-world Audit

**Mục tiêu:** Đánh giá trên real dataset (chưa biết error rate)

**Setup:**
- Dataset: Vietnamese Sentiment (16,000 reviews)
- No simulated errors
- Flag top 500 suspicious labels

**Process:**
1. Run proposed system
2. Human experts review top 500 flags
3. Measure precision of flags
4. Correct labels
5. Re-train model và đo improvement

**Metrics:**
- Precision of flagged errors
- Model accuracy improvement (before vs after)
- Time saved vs full manual review

### 6.3. Experiment 3: Ablation Study

**Mục tiêu:** Đánh giá contribution của từng component

**Variants:**
1. Full system
2. Without Confident Learning
3. Without Data Maps
4. Without Rule-based checks
5. Without Vietnamese-specific preprocessing

**Metrics:**
- Error detection precision/recall
- Identify which component contributes most

### 6.4. Experiment 4: Cross-domain Generalization

**Mục tiêu:** Hệ thống có hoạt động trên nhiều domains không?

**Setup:**
- Train on NER → test on Sentiment
- Train on Sentiment → test on Text Classification

**Metrics:**
- Transfer learning effectiveness
- Domain adaptation needs

---

## PHẦN 7: DEMO APPLICATION

### 7.1. Web-based Audit Tool

**Frontend:**
- ReactJS hoặc Streamlit
- Upload dataset (CSV/JSON)
- Visualize suspicious labels
- Interactive correction interface

**Backend:**
- FastAPI
- Load pre-trained PhoBERT
- Run audit pipeline
- Export corrected dataset

**Features:**
- Batch upload datasets
- Real-time audit progress
- Data map visualization
- Export audit report (PDF/CSV)
- User management (multiple annotators)

### 7.2. Demo Workflow

1. **Upload:** User uploads Vietnamese dataset
2. **Preprocessing:** Auto normalize, tokenize
3. **Analysis:** Run all 4 modules
4. **Report:** Show statistics (estimated error rate, top suspicious)
5. **Review:** User reviews top-K samples
6. **Correction:** User corrects labels
7. **Download:** Export cleaned dataset
8. **Evaluation:** Re-train and show improvement

---

## PHẦN 8: ĐÓNG GÓP KHOA HỌC

### 8.1. Contributions

1. **Đầu tiên về Vietnamese label-quality auditing:**
   - Chưa có nghiên cứu tập trung vào audit Vietnamese labels
   - Propose Vietnamese-specific rules

2. **Benchmark dataset:**
   - Tạo Vietnamese Label Quality Benchmark
   - Publicly available cho cộng đồng

3. **Open-source tool:**
   - Công cụ audit labels miễn phí cho Vietnamese NLP
   - Tích hợp vào VnCoreNLP pipeline

4. **Empirical study:**
   - Đo lường thực tế error rate trong Vietnamese datasets
   - Identify common error patterns

### 8.2. Potential Publications

**Conference papers:**
- **EMNLP 2027:** "Vietnamese Label-Quality Auditing: A Confident Learning Approach"
- **NAACL 2027:** "Data Cartography for Vietnamese NLP Datasets"
- **RIVF 2027:** "Tự động kiểm tra chất lượng nhãn dữ liệu tiếng Việt"

**Journal papers:**
- Vietnam Journal of Computer Science
- IEEE Access (label quality + Vietnamese NLP)

**Workshop:**
- NLP for Low-Resource Languages (LREC workshop)

---

## PHẦN 9: TIMELINE ĐỀ XUẤT (8 THÁNG)

### Tháng 1-2: Preparation & Literature Review
- [ ] Thu thập và đọc papers liên quan
- [ ] Chuẩn bị datasets (Vietnamese NER, Sentiment)
- [ ] Setup môi trường (GPU, libraries)
- [ ] Implement baseline models (PhoBERT fine-tuning)

### Tháng 3-4: System Development
- [ ] Implement Confident Learning module
- [ ] Implement Data Maps module
- [ ] Implement IAA module
- [ ] Implement Rule-based checks (Vietnamese-specific)
- [ ] Integration vào pipeline

### Tháng 5-6: Experiments
- [ ] Experiment 1: Baseline comparison
- [ ] Experiment 2: Real-world audit
- [ ] Experiment 3: Ablation study
- [ ] Experiment 4: Cross-domain

### Tháng 7: Demo & Application
- [ ] Xây dựng web-based audit tool
- [ ] User testing
- [ ] Bug fixes và optimization

### Tháng 8: Writing & Presentation
- [ ] Viết báo cáo nghiên cứu
- [ ] Chuẩn bị poster/slides
- [ ] Rehearsal presentation
- [ ] Submit nghiệm thu

---

## PHẦN 10: TÀI LIỆU THAM KHẢO - CẬP NHẬT TỪ RESEARCH_TOPICS.md

### 10.1. Core Papers (FOUNDATIONAL - MUST READ)

#### 🏆 Award-Winning Foundation

1. **Northcutt, C. G., Jiang, L., & Chuang, I. L. (2021).**
   "Confident Learning: Estimating Uncertainty in Dataset Labels"
   *NeurIPS 2021*
   - **🏆 2024 IJCAI-JAIR Best Paper Prize**
   - Official citation highlights: theoretical treatment of label noise + practical impact
   - Link: https://arxiv.org/abs/1911.00068
   - Code: https://github.com/cleanlab/cleanlab
   - **STATUS:** CRITICAL FOUNDATION - Đọc đầu tiên

#### Label Quality Research

2. **Northcupt, C. G., et al. (2021).**
   "Pervasive Label Errors in Test Sets Destabilize Machine Learning Benchmarks"
   *NeurIPS 2021 Datasets & Benchmarks Track*
   - Establishes benchmark auditing as legitimate research
   - Found substantial errors across widely used benchmarks
   - Showed errors affect model comparisons
   - **QUAN TRỌNG:** Chứng minh data quality work = first-class research

3. **"Detecting Label Errors by Using Pre-Trained Language Models"**
   *Recent NLP Research*
   - Directly studies label-error detection for NLP
   - Uses pretrained language models
   - Particularly relevant for PhoBERT-based methodology

4. **Swayamdipta, S., et al. (2020).**
   "Dataset Cartography: Mapping and Diagnosing Datasets with Training Dynamics"
   *EMNLP 2020*
   - Link: https://arxiv.org/abs/2009.10795
   - Code: https://github.com/allenai/cartography

5. **Settles, B. (2009).**
   "Active Learning Literature Survey"
   *University of Wisconsin-Madison*
   - Link: http://burrsettles.com/pub/settles.activelearning.pdf

### 10.2. Vietnamese NLP Papers (CRITICAL RESOURCES)

#### Primary Model Foundation

6. **Nguyen, D. Q., & Nguyen, A. T. (2020).** 🌟 MOST IMPORTANT
   "PhoBERT: Pre-trained language models for Vietnamese"
   *EMNLP 2020*
   - **STATUS:** First public large-scale monolingual Vietnamese pretrained model
   - Reported improvements across multiple Vietnamese NLP tasks
   - Link: https://arxiv.org/abs/2003.00744
   - Code: https://github.com/VinAIResearch/PhoBERT
   - **SỬ DỤNG:** Baseline model cho toàn bộ experiments

#### Primary Dataset Recommendation

7. **ViNLI: Vietnamese Natural Language Inference Dataset**
   - **STATUS:** PRIMARY DATASET - Start here!
   - >30,000 human-annotated premise-hypothesis pairs
   - >800 news articles across 13 topics
   - Explicitly developed as Vietnamese open-domain benchmark
   - **RESEARCH_TOPICS.md khuyến nghị:**
     > "Start with one primary dataset, preferably ViNLI, rather than spreading effort across five corpora."

#### Alternative/Extension Datasets

8. **Nguyen, D. Q., et al. (2018).**
   "VnCoreNLP: A Vietnamese Natural Language Processing Toolkit"
   *NAACL 2018*
   - Vietnamese POS tagging: 27,870 sentences
   - NER: 16,861 sentences
   - Link: https://arxiv.org/abs/1801.01331
   - Code: https://github.com/vncorenlp/VnCoreNLP
   - **EXTENSION OPPORTUNITY:** Chưa có audit study

9. **UIT-ViQuAD**
   - >23,000 QA pairs from Vietnamese Wikipedia
   - Alternative choice cho QA-based auditing

10. **VIMQA: Vietnamese Multi-hop QA**
    - >10,000 multi-hop QA examples
    - **ĐẶC BIỆT:** Sentence-level supporting facts = ground truth evidence

11. **Nguyen, K. V., et al. (2022).**
    "ViSoBERT: A Pre-Trained Language Model for Vietnamese Social Media Text Processing"
    *RIVF 2022*
    - Social media Vietnamese
    - Extension cho informal language

### 10.3. Label Quality Tools

8. **cleanlab**
   - GitHub: https://github.com/cleanlab/cleanlab
   - Docs: https://docs.cleanlab.ai/

9. **doubtlab**
   - GitHub: https://github.com/koaning/doubtlab
   - For active learning & label quality

10. **Label Studio**
    - GitHub: https://github.com/heartexlabs/label-studio
    - Annotation tool with quality features

### 10.4. Vietnamese Dataset Links

**PRIMARY:**
- **ViNLI** - Vietnamese NLI (>30k pairs, 13 topics) 🌟 START HERE
- **PhoBERT** - https://github.com/VinAIResearch/PhoBERT

**ALTERNATIVES:**
- **VnCoreNLP** - POS/NER: https://github.com/vncorenlp/VnCoreNLP
- **UIT-ViQuAD** - QA from Wikipedia
- **VIMQA** - Multi-hop QA with supporting facts
- **UIT-VSFC** - Sentiment: https://github.com/sonvx/Vietnamese-Sentiment-Analysis
- **VNTC** - Text Classification: https://github.com/duyvuleo/VNTC

### 10.5. NeurIPS Datasets & Benchmarks Track - WHY THIS MATTERS

**Context từ RESEARCH_TOPICS.md:**

> "A useful lesson from the literature is that serious AI research does not require training a giant model. Data quality, benchmarking, robustness, evaluation, retrieval, and uncertainty are all legitimate research contributions."

> "NeurIPS created its Datasets & Benchmarks track specifically for data-oriented work, and its first best-paper awards included research critically examining how datasets are selected and reused in machine learning."

**Ý nghĩa cho đề tài:**
- Data-oriented work = first-class ML research
- Không cần train giant models
- Label quality auditing là legitimate research direction
- Top venues (NeurIPS) explicitly recognize this

**Publication Venue Options:**
- NeurIPS Datasets & Benchmarks Track
- EMNLP (NLP focus)
- NAACL (NLP + computational linguistics)
- ACL (computational linguistics)
- RIVF (Vietnamese context + international visibility)

### 10.6. Books & Tutorials

15. **Burkov, A. (2019).** "The Hundred-Page Machine Learning Book"

16. **Géron, A. (2019).** "Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow"

17. **Jurafsky, D., & Martin, J. H. (2021).** "Speech and Language Processing" (3rd ed.)
    - Chapter on annotation and evaluation

---

## PHẦN 11: ESTIMATED BUDGET

### 11.1. Compute Resources
| Item | Cost (VND) |
|------|------------|
| GPU server rental (4 months × 500k) | 2,000,000 |
| Cloud storage | 200,000 |
| **Subtotal** | **2,200,000** |

### 11.2. Dataset & Annotation
| Item | Cost (VND) |
|------|------------|
| Dataset collection/crawling | 0 (tự làm) |
| Expert annotation (for ground truth) | 500,000 |
| **Subtotal** | **500,000** |

### 11.3. Miscellaneous
| Item | Cost (VND) |
|------|------------|
| Conference registration (nếu submit) | 0 (chưa cần) |
| Documentation/printing | 300,000 |
| **Subtotal** | **300,000** |

### **TOTAL BUDGET: 3,000,000 VND** ✅

---

## PHẦN 12: KẾT LUẬN - CẬP NHẬT TỪ RESEARCH_TOPICS.md

### 12.1. Tại sao đề tài này phù hợp? (Từ RESEARCH_TOPICS.md)

**Xếp hạng chính thức:**
- **Best overall:** 🏆 Vietnamese NLP Dataset Label-Error Auditing
- Feasibility: **5/5** (cao nhất trong 5 đề tài)
- Research novelty: **4.5/5**
- Publication potential: **4.5/5**
- Demo value: **3.5/5**
- Compute requirement: **Low to Medium**

**Minimum Publishable Unit (MPU):**

> "One Vietnamese dataset + three error-detection approaches + blind human verification + before/after benchmark analysis."

> "Everything else is optional."

**Khuyến nghị từ RESEARCH_TOPICS.md:**

✅ **Research quality cao (4.5/5):**
- Dựa trên nghiên cứu đoạt giải (2024 IJCAI-JAIR Best Paper Prize)
- Có gap rõ ràng (chưa có cho Vietnamese)
- Có thể thực nghiệm và đo lường
- Clear scientific question

✅ **Practical (3.5/5 demo, nhưng high impact):**
- Giải quyết vấn đề thực tế (label quality trong Vietnamese NLP)
- Measurable ground truth through manual annotation
- Open-source tool cho cộng đồng

✅ **Difficulty vừa phải (Feasibility 5/5):**
- Không quá khó (không phải AI pentesting 9/10)
- Có sẵn tools và papers hướng dẫn (cleanlab, PhoBERT)
- Phù hợp sinh viên năm 2-3 đại học
- Inexpensive experiments

✅ **Phù hợp với TDTU:**
- Khác biệt với đề tài năm trước
- Có thể dùng cho nhiều bộ môn (NLP, Data Science, Software Engineering)
- Có potential publication ở top venues
- Vietnamese relevance cao

✅ **Low infrastructure risk:**
- Fine-tuning PhoBERT: 1 consumer GPU
- TF-IDF baselines: CPU-friendly
- Không cần massive compute cluster

### 12.2. Novelty Warning - CRITICAL

**⚠️ KHÔNG được claim:**
> "We used Cleanlab on Vietnamese." ← Quá yếu!

**✅ PHẢI nghiên cứu:**

Theo RESEARCH_TOPICS.md:
> "The novelty should NOT be 'we used Cleanlab on Vietnamese.' That is too weak. A serious contribution would investigate when automated label-error detectors agree, whether the detected cases are genuine errors or legitimately ambiguous examples, and whether corrections alter conclusions about models."

**Contribution phải là:**
1. **When do detectors agree?** Confident Learning vs Data Maps vs model disagreement
2. **Are they real errors or ambiguous?** Human validation với annotation guidelines
3. **Do corrections change conclusions?** Model ranking changes, performance improvements
4. **Vietnamese-specific patterns?** Linguistic phenomena (negation, slang, named entities)

### 12.3. Risks & Mitigation (Từ RESEARCH_TOPICS.md)

**Risk 1: Không tìm được label errors trong real dataset**

Mitigation:
> "Mitigate this by defining the task more broadly as **label-quality auditing**, where ambiguity and annotator disagreement are also legitimate outcomes."

**Risk 2: Circularity - model chỉ flag examples khó**

Mitigation:
> "Use multiple architectures, out-of-fold predictions, and blind human validation."

- PhoBERT (transformer)
- Multilingual model
- TF-IDF + logistic regression (simple baseline)
- **Out-of-fold predictions** (không phải predictions trên training data)
- **Blind human annotation** (không thấy original label)

**Risk 3: Subjective relabeling**

Mitigation:
> "Predefine annotation guidelines and require majority agreement before calling something an error."

- 3 teammates độc lập annotate
- Annotation guidelines rõ ràng
- Majority vote hoặc consensus

### 12.4. Publication Extensions (Từ RESEARCH_TOPICS.md)

**Extension 1: Vietnamese Label Quality Benchmark**
> "The strongest extension would be a **Vietnamese Label Quality Benchmark** across several datasets, accompanied by a manually validated error subset."

**Extension 2: Ensemble Error Score**
> "Another publishable direction is an ensemble error score combining Confident Learning, model disagreement, embedding-space anomalies, and LLM-assisted explanations, while retaining humans as the final authority."

**Extension 3: Cross-domain Robustness**
> "A third is studying whether cleaned datasets improve cross-domain robustness rather than merely in-domain accuracy."

### 12.5. Scientific Structure (Standard for All Projects)

Theo RESEARCH_TOPICS.md, mọi project nên follow structure:

```
Research gap
    ↓
Testable hypothesis
    ↓
Public dataset
    ↓
Strong baseline
    ↓
Proposed method or experimental factor
    ↓
Controlled experiments
    ↓
Ablation and robustness tests
    ↓
Statistical analysis
    ↓
Error analysis
    ↓
Reproducible paper and code
```

**Good undergraduate paper CẦN:**
> "A good undergraduate paper does NOT need to claim a new state of the art. It needs to answer a question that was genuinely uncertain before the experiments."

**Scope statement:**
> "The strongest scope for a three-person, six-month team is not 'Create a completely new AI architecture.' It is: **Take one important uncertainty in current AI/data research, design a reproducible experiment around it, establish credible baselines, identify where existing approaches fail, and explain why.**"

### 12.6. Timeline Critical Rule

**⚠️ CRITICAL từ RESEARCH_TOPICS.md:**

> "The critical rule is to freeze the main research question by approximately **week 5**. A six-month project becomes dangerous when the team spends four months experimenting with random models and only later asks what the scientific contribution is."

**24-week skeleton:**
- Weeks 1-3: Literature review + research question
- Weeks 4-5: Dataset + evaluation protocol
- **Week 5: FREEZE RESEARCH QUESTION** ⚠️
- Weeks 6-9: Baselines + reproduction
- Weeks 10-15: Main experiments
- Weeks 16-19: Ablations + robustness
- Weeks 20-22: Statistical analysis + error analysis
- Weeks 23-26: Paper + repository + demo + presentation

### 12.7. Next Steps - Action Items

**Immediate (Week 1):**
1. ✅ Đọc **Confident Learning paper** (2024 IJCAI-JAIR Best Paper)
2. ✅ Đọc **RESEARCH_TOPICS.md** đầy đủ
3. ✅ Setup PhoBERT environment
4. ✅ Download ViNLI dataset
5. ✅ Install cleanlab

**Week 2-3:**
1. Reproduce Confident Learning examples
2. Fine-tune PhoBERT trên ViNLI
3. Generate out-of-fold predictions
4. Literature review sâu hơn

**Week 4-5:**
1. Design annotation guidelines
2. Finalize research questions (5 RQs đã đề xuất)
3. **FREEZE RESEARCH QUESTION**
4. Prepare experiment protocol

**Liên hệ GVHD (tuần 1-2):**

**Option 1: TS. Trương Đình Tú** (KHUYẾN NGHỊ)
- Bộ môn Mạng máy tính
- Đã hướng dẫn đề tài "AI IoT IDS" đạt Giải Ba 2025-2026
- Email: truongdinhtu@tdtu.edu.vn
- Phòng: C117

**Option 2: TS. Nguyễn Chí Thiện**
- Bộ môn Khoa học Máy tính
- Chuyên gia NLP
- Email: nguyenchithien@tdtu.edu.vn

**Khi gặp GVHD, trình bày:**
1. Đề tài dựa trên **2024 IJCAI-JAIR Best Paper Prize**
2. Xếp hạng **Best Overall** trong RESEARCH_TOPICS.md
3. Clear scientific questions (5 RQs)
4. Feasibility 5/5, Publication potential 4.5/5
5. Vietnamese relevance cao
6. Budget 3 triệu VND (phù hợp TDTU)

**Tham gia CLB Vườn ươm:**
- Sinh hoạt 2 tuần/lần
- Học hỏi kinh nghiệm từ đề tài năm trước
- Networking

---

## PHỤ LỤC D: KEY QUOTES TỪ RESEARCH_TOPICS.md

### Why This is the Best Choice

> "My strongest recommendation is **Topic: Auditing and Repairing Label Errors in Vietnamese NLP Datasets**. It has an unusually good combination for an undergraduate team: a clear scientific question, Vietnamese relevance, inexpensive experiments, measurable ground truth through manual annotation, established methods to reproduce, and many possible original extensions."

### Award Recognition

> "Its foundational methodology, Confident Learning, received the **2024 IJCAI-JAIR Best Paper Prize**, whose official citation specifically highlights its theoretical treatment of label noise and practical impact."

### Data-Oriented Research is Legitimate

> "A useful lesson from the literature is that serious AI research does not require training a giant model. Data quality, benchmarking, robustness, evaluation, retrieval, and uncertainty are all legitimate research contributions."

> "NeurIPS created its Datasets & Benchmarks track specifically for data-oriented work, and its first best-paper awards included research critically examining how datasets are selected and reused in machine learning."

### Vietnamese Context

> "This direction is particularly suitable for Vietnamese NLP because public Vietnamese language resources now make controlled experiments possible without collecting a dataset from scratch."

> "PhoBERT was released as the first public large-scale monolingual pretrained Vietnamese language model and reported improvements across multiple Vietnamese NLP tasks."

> "ViNLI provides more than 30,000 human-annotated Vietnamese premise-hypothesis pairs drawn from more than 800 news articles across 13 topics, giving the team a substantial public classification corpus on which to investigate annotation quality."

### Research Question Clarity

> "Start with one primary dataset, preferably **ViNLI**, rather than spreading effort across five corpora."

> "The minimum publishable unit should be: **One Vietnamese dataset + three error-detection approaches + blind human verification + before/after benchmark analysis.** Everything else is optional."

### Division of Work

> "A natural division of work is one person for model training and infrastructure, one for data/auditing/statistics, and one for annotation protocol/error analysis, with all three annotating the blinded validation subset."

### Final Verdict

> "**Best choice for this team.** It has low infrastructure risk, meaningful Vietnamese relevance, an award-winning methodological foundation, and a realistic path from reproduction to an original contribution."

---

1. **Liên hệ GVHD:**
   - TS. Trương Đình Tú (Bộ môn Mạng máy tính) - có kinh nghiệm AI
   - TS. Nguyễn Chí Thiện (Bộ môn Khoa học Máy tính) - NLP expert

2. **Chuẩn bị đề cương:**
   - Sử dụng template TDTU
   - Tham khảo đề cương đạt giải năm trước

3. **Tham gia CLB Vườn ươm:**
   - Học hỏi kinh nghiệm
   - Networking với sinh viên năm trước

4. **Setup môi trường:**
   - Install PyTorch, Transformers, cleanlab
   - Download PhoBERT model
   - Prepare Vietnamese datasets

---

## PHỤ LỤC A: CODE SNIPPETS

### A.1. Load PhoBERT và Fine-tuning

```python
from transformers import AutoModel, AutoTokenizer
import torch
import torch.nn as nn

# Load PhoBERT
phobert = AutoModel.from_pretrained("vinai/phobert-base")
tokenizer = AutoTokenizer.from_pretrained("vinai/phobert-base")

# Custom classification head
class VietnameseNERModel(nn.Module):
    def __init__(self, num_labels):
        super().__init__()
        self.phobert = phobert
        self.dropout = nn.Dropout(0.1)
        self.classifier = nn.Linear(768, num_labels)
    
    def forward(self, input_ids, attention_mask):
        outputs = self.phobert(input_ids=input_ids, 
                                attention_mask=attention_mask)
        sequence_output = outputs[0]
        sequence_output = self.dropout(sequence_output)
        logits = self.classifier(sequence_output)
        return logits

# Training loop
model = VietnameseNERModel(num_labels=9)  # BIO-tagging: 4 entities × 2 + O
optimizer = torch.optim.AdamW(model.parameters(), lr=2e-5)

for epoch in range(num_epochs):
    for batch in train_dataloader:
        input_ids = batch['input_ids']
        attention_mask = batch['attention_mask']
        labels = batch['labels']
        
        logits = model(input_ids, attention_mask)
        loss = nn.CrossEntropyLoss()(logits.view(-1, num_labels), 
                                       labels.view(-1))
        
        loss.backward()
        optimizer.step()
        optimizer.zero_grad()
```

### A.2. Confident Learning Implementation

```python
from cleanlab.filter import find_label_issues

# Get predicted probabilities
model.eval()
all_probs = []
all_labels = []

with torch.no_grad():
    for batch in dataloader:
        logits = model(batch['input_ids'], batch['attention_mask'])
        probs = torch.softmax(logits, dim=-1)
        all_probs.append(probs.cpu().numpy())
        all_labels.append(batch['labels'].cpu().numpy())

# Find label issues
label_issues_mask = find_label_issues(
    labels=np.array(all_labels),
    pred_probs=np.array(all_probs),
    return_indices_ranked_by='self_confidence'
)

# Get top suspicious samples
suspicious_indices = np.where(label_issues_mask)[0]
print(f"Found {len(suspicious_indices)} suspicious labels")
```

### A.3. Data Maps Visualization

```python
import matplotlib.pyplot as plt
import numpy as np

# Calculate training dynamics
confidence_history = []  # Shape: (num_epochs, num_samples)
correctness_history = []

for epoch in range(num_epochs):
    # ... training code ...
    confidence_history.append(epoch_confidence)
    correctness_history.append(epoch_correctness)

# Calculate metrics
confidence = np.mean(confidence_history, axis=0)
variability = np.std(confidence_history, axis=0)
correctness = np.mean(correctness_history, axis=0)

# Plot data map
plt.figure(figsize=(10, 6))
plt.scatter(confidence, variability, c=correctness, 
            cmap='RdYlGn', alpha=0.6)
plt.xlabel('Confidence')
plt.ylabel('Variability')
plt.title('Vietnamese Dataset Cartography')
plt.colorbar(label='Correctness')

# Annotate regions
plt.axvline(x=0.5, color='red', linestyle='--', alpha=0.3)
plt.axhline(y=np.median(variability), color='red', 
            linestyle='--', alpha=0.3)
plt.text(0.7, np.max(variability)*0.9, 'Easy', fontsize=12)
plt.text(0.2, np.max(variability)*0.9, 'Ambiguous', fontsize=12)
plt.savefig('data_map.png')
```

### A.4. Vietnamese-specific Rule Checks

```python
import unicodedata
import re

def check_vietnamese_label_quality(text, label):
    """
    Vietnamese-specific checks for label quality
    """
    issues = []
    
    # Check 1: Unicode normalization
    normalized = unicodedata.normalize('NFC', text)
    if text != normalized:
        issues.append("Unicode not normalized")
    
    # Check 2: Vietnamese diacritics
    vietnamese_pattern = r'[àáạảãâầấậẩẫăằắặẳẵèéẹẻẽêềếệểễìíịỉĩòóọỏõôồốộổỗơờớợởỡùúụủũưừứựửữỳýỵỷỹđ]'
    if label.startswith('B-PER') or label.startswith('I-PER'):
        # Person names should have uppercase and Vietnamese diacritics
        if not any(c.isupper() for c in text):
            issues.append("Person name not capitalized")
    
    # Check 3: Entity length
    tokens = text.split()
    if label.startswith('B-'):
        if len(tokens) > 10:
            issues.append("Entity too long (>10 tokens)")
        if len(tokens) == 1 and len(text) <= 2:
            issues.append("Entity too short")
    
    # Check 4: BIO consistency
    if label.startswith('I-'):
        # I-tag should follow B-tag or I-tag of same entity type
        # This check needs context (previous label)
        pass  # Implement in full pipeline
    
    # Check 5: Domain-specific keywords
    medical_keywords = ['bệnh', 'thuốc', 'điều trị', 'triệu chứng']
    if label == 'B-MEDICAL':
        if not any(kw in text.lower() for kw in medical_keywords):
            issues.append("Medical entity without medical keywords")
    
    return issues

# Example usage
text = "bệnh viện Chợ Rẫy"
label = "B-LOC"  # Should be B-ORG
issues = check_vietnamese_label_quality(text, label)
print(f"Issues found: {issues}")
```

---

## PHỤ LỤC B: DATASET FORMAT

### B.1. Input Dataset Format (CSV)

```csv
id,text,label,annotator,timestamp,domain
1,"Tôi đang học tại Đại học Tôn Đức Thắng","B-ORG I-ORG I-ORG I-ORG",annotator1,2026-08-01,education
2,"Hà Nội là thủ đô của Việt Nam","B-LOC O O O O B-LOC I-LOC",annotator2,2026-08-01,geography
...
```

### B.2. Output Audit Report Format (JSON)

```json
{
  "summary": {
    "total_samples": 10000,
    "flagged_samples": 523,
    "estimated_error_rate": 0.052,
    "confidence": 0.87
  },
  "method_contributions": {
    "confident_learning": 312,
    "data_maps": 189,
    "rule_based": 98,
    "overlap": 76
  },
  "suspicious_labels": [
    {
      "id": 1234,
      "text": "bệnh viện Chợ Rẫy",
      "original_label": "B-LOC",
      "suggested_label": "B-ORG",
      "confidence": 0.92,
      "reasons": [
        "Low predicted probability for LOC (0.12)",
        "High predicted probability for ORG (0.85)",
        "Rule-based: 'bệnh viện' suggests organization"
      ],
      "rank": 1
    },
    ...
  ],
  "annotator_quality": {
    "annotator1": {
      "samples": 2500,
      "flagged": 45,
      "estimated_error_rate": 0.018
    },
    "annotator2": {
      "samples": 2500,
      "flagged": 123,
      "estimated_error_rate": 0.049
    }
  }
}
```

---

## PHỤ LỤC C: GIẢNG VIÊN ĐỀ XUẤT

### Option 1: TS. Trương Đình Tú (KHUYẾN NGHỊ)
**Bộ môn:** Mạng máy tính
**Ưu điểm:**
- Đã hướng dẫn đề tài "AI IoT IDS" đạt Giải Ba 2025-2026
- Kinh nghiệm về AI và security
- Phù hợp với hướng label quality (liên quan đến data security)

**Contact:**
- Email: truongdinhtu@tdtu.edu.vn
- Phòng: C117

### Option 2: TS. Nguyễn Chí Thiện
**Bộ môn:** Khoa học Máy tính
**Ưu điểm:**
- Chuyên gia NLP
- Có thể hỗ trợ Vietnamese NLP aspects

**Contact:**
- Email: nguyenchithien@tdtu.edu.vn

### Option 3: PGS.TS. Lê Anh Cường
**Bộ môn:** Khoa học Máy tính
**Ưu điểm:**
- Trưởng bộ môn, kinh nghiệm cao
- Đã hướng dẫn đề tài đạt Giải Ba về AI

**Contact:**
- Email: leanhcuong@tdtu.edu.vn

---

## KẾT THÚC TÀI LIỆU

**Ngày hoàn thành:** 12/08/2026  
**Người tổng hợp:** Kiro AI Assistant  
**Version:** 1.0  
**Status:** ĐỀ XUẤT CHO XEM XÉT

**Lưu ý:** Tài liệu này là draft đề xuất. Cần discuss với GVHD và điều chỉnh theo feedback.
