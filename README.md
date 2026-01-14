## Tổng quan Learning Path: Generative AI and LLM Training (NVIDIA)

---

## 1. Phạm vi chủ đề & Hình minh họa

- **Chủ đề chính**: **Generative AI and LLM Training – For Developers**
- **Các cụm nội dung**:
  - **Foundational**
  - **Build Applications with LLMs**
  - **Retrieval Augmented Generation (RAG)**
  - **Data Generation**
  - **Data Curation, Model Customization and Large-Scale Training**
  - **Inference and Deployment**
  - **Agentic AI (liên quan trực tiếp tới LLM ứng dụng)**

Tổng quan của NVIDIA:

![Generative AI and LLM Training Overview](LLM_topic.png)


> **Chú thích màu** (theo legend của NVIDIA):
> - **Thanh xanh lá**: NVIDIA Self-paced Course  
> - **Thanh tím**: NVIDIA Instructor-Led Workshop (ILW)  
> - Dấu `*`: có **Certificate of Competency / Digital Badge**.

---

## 2. Roadmap tổng thể (high-level)

Roadmap khuyến nghị cho developer (từ nền tảng → build ứng dụng → RAG → data → fine-tuning → deployment → chứng chỉ):

```mermaid
flowchart LR
    A[Foundational<br/>Generative AI Explained<br/>Fundamentals of Deep Learning*] --> B[Build Applications with LLMs*]
    B --> C[RAG<br/>Augment LLM with RAG<br/>Building RAG Agents*]
    C --> D[Data Generation<br/>Diffusion Models*<br/>Synthetic Tabular Data]
    D --> E[Data Curation & LLM Customization*<br/>Domain-Adaptive Pre-Training<br/>Adding New Knowledge to LLMs*]
    E --> F[Inference & Deployment<br/>NVIDIA NIM Microservices<br/>Deploying RAG Pipelines at Scale*]
    F --> G[Agentic AI*<br/>Building Agentic AI Apps with LLMs]
    G --> H[[Certifications<br/>Associate / Professional Gen AI LLMs<br/>Gen AI Multimodal<br/>Professional Agentic AI]]
```

> **Ý nghĩa**:  
> - Đi **từ trái sang phải**: kiến thức nền → xây dựng ứng dụng LLM → tối ưu RAG → tạo/gia công dữ liệu → tinh chỉnh & mở rộng LLM → triển khai production → agentic AI → certification.

---

## 3. Danh sách khóa học theo nhóm chủ đề

### 3.1 Foundational

| Nhóm | Khóa học | Hình thức | Thời lượng | Giá | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| Foundational | Generative AI Explained | Self-paced | 2 giờ | Miễn phí | Giới thiệu tổng quan GenAI & LLM |
| Foundational | Building a Brain in 10 Minutes | Self-paced | ~10 phút | Miễn phí | Intro nhanh về mô hình neural |
| Foundational | Fundamentals of Deep Learning* | Self-paced / ILW | 8 giờ | **$90 (SP) / $500 (ILW)** | Cơ bản DL, prerequisite cho nhiều khóa nâng cao [[nguồn]](https://www.nvidia.com/en-us/learn/learning-path/generative-ai-llm/) |
| Foundational | Introduction to Transformer-Based NLP* | Self-paced / ILW | 8 giờ | **$90 (SP) / $500 (ILW)** | Kiến trúc transformer & NLP hiện đại |

### 3.2 Build Applications with LLMs

| Nhóm | Khóa học | Hình thức | Thời lượng | Giá | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| Build Apps | Building Transformer-Based Natural Language Processing Applications* | Self-paced / ILW | 8 giờ | **$90 (SP) / $500 (ILW)** | Xây dựng pipeline NLP hoàn chỉnh trên GPU |
| Build Apps | Building Conversational AI Applications* | ILW | 8 giờ | **$500 (ILW)** | Thiết kế, huấn luyện & triển khai chatbot thoại/văn bản [[nguồn]](https://www.nvidia.com/en-us/learn/learning-path/generative-ai-llm/) |
| Build Apps | Building LLM Applications With Prompt Engineering* | Self-paced / ILW | 8 giờ | **$90 (SP) / $500 (ILW)** | Kỹ thuật prompt, few-shot, tool-use, eval [[nguồn]](https://www.nvidia.com/en-us/learn/learning-path/generative-ai-llm/) |
| Build Apps | Rapid Application Development with Large Language Models* | Self-paced / ILW | 8 giờ | **$90 (SP) / $500 (ILW)** | Dev nhanh ứng dụng LLM end‑to‑end |
| Build Apps | Building AI Agents with Multimodal Models* | ILW | 8 giờ | **$500 (ILW)** | Agentic AI kết hợp text, vision, multimodal [[nguồn]](https://www.nvidia.com/en-us/learn/learning-path/generative-ai-llm/) |

### 3.3 Retrieval Augmented Generation (RAG)

| Nhóm | Khóa học | Hình thức | Thời lượng | Giá | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| RAG | Augment Your LLM Using Retrieval Augmented Generation | Self-paced | 1 giờ | Miễn phí | Concept RAG, kiến trúc cơ bản |
| RAG | Building RAG Agents with LLMs* | Self-paced / ILW | 8 giờ | **Miễn phí (SP) / $500 (ILW)** | Xây dựng RAG agent hoàn chỉnh [[nguồn]](https://www.nvidia.com/en-us/learn/learning-path/generative-ai-llm/) |
| RAG | Evaluating RAG and Semantic Search Systems | Self-paced | 3 giờ | **$30 (SP)** | Metric, benchmark & quan sát hệ thống |
| RAG | Techniques for Improving the Effectiveness of RAG Systems | Self-paced | 4 giờ | **$30 (SP)** | Kỹ thuật tối ưu retrieval, chunking, rerank |

### 3.4 Data Generation

| Nhóm | Khóa học | Hình thức | Thời lượng | Giá | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| Data Generation | Generative AI with Diffusion Models* | Self-paced / ILW | 8 giờ | **$90 (SP) / $500 (ILW)** | Diffusion models cho hình ảnh & nội dung tổng hợp |
| Data Generation | Getting Started with NVIDIA Tools for Generative AI in Digital Health | Self-paced | 2–8 giờ | Miễn phí / ~$90 (tùy phiên bản) | Dùng BioNeMo & tool NVIDIA trong healthcare [[nguồn]](https://www.nvidia.com/en-us/learn/learning-path/generative-ai-llm/) |
| Data Generation | Streamlining Drug Discovery with NVIDIA BioNeMo NIM Microservices and Blueprints | Self-paced | 2 giờ | Miễn phí | Ứng dụng GenAI cho drug discovery |
| Data Generation | Synthetic Tabular Data Generation Using Transformers | Self-paced | 4 giờ | **$30 (SP)** | Tạo synthetic tabular data dùng transformers [[nguồn]](https://www.nvidia.com/en-us/learn/learning-path/generative-ai-llm/) |

### 3.5 Data Curation, Model Customization and Large-Scale Training

| Nhóm | Khóa học | Hình thức | Thời lượng | Giá | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| Data Curation & LLM | Introduction to Multi‑Modal Data Curation | Self-paced | 1 giờ | Miễn phí | Thu thập & gắn nhãn dữ liệu đa modal |
| Data Curation & LLM | Domain-Adaptive Pre-Training: Tailoring LLMs for Specialized Applications | Self-paced | 4 giờ | **$30 (SP)** | Pre-train LLM theo domain cụ thể |
| Data Curation & LLM | Evaluation and Light Customization of Large Language Models | Self-paced | 2 giờ | **$30 (SP)** | Đánh giá & tinh chỉnh nhẹ (LoRA, PEFT) |
| Data Curation & LLM | Adding New Knowledge to LLMs* | ILW | 8 giờ | **$500 (ILW)** | Kỹ thuật fine-tuning, RAG‑fusion, adapters [[nguồn]](https://www.nvidia.com/en-us/learn/learning-path/generative-ai-llm/) |
| Data Curation & LLM | Model Parallelism: Building and Deploying Large Neural Networks | ILW | 8 giờ | **$500 (ILW)** | Data/model parallelism, multi‑GPU, multi‑node |

### 3.6 Inference and Deployment

| Nhóm | Khóa học | Hình thức | Thời lượng | Giá | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| Inference & Deployment | Introduction to NVIDIA NIM Microservices | Self-paced | 2 giờ | Miễn phí | Overview kiến trúc NIM, microservices inference |
| Inference & Deployment | Sizing LLM Inference Systems | Self-paced | 3 giờ | **$30 (SP)** | Estimate tài nguyên, throughput, latency |
| Inference & Deployment | Introduction to Deploying RAG Pipelines for Production at Scale | Self-paced | 4 giờ | **$90 (SP)** | Thiết kế pipeline RAG production-ready [[nguồn]](https://www.nvidia.com/en-us/learn/learning-path/generative-ai-llm/) |
| Inference & Deployment | Deploying RAG Pipelines for Production at Scale* | ILW | 8 giờ | **$500 (ILW)** | Workshop triển khai RAG end‑to‑end trên hạ tầng NVIDIA |

### 3.7 Agentic AI (liên quan tới LLM topic)

| Nhóm | Khóa học | Hình thức | Thời lượng | Giá | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| Agentic AI | Building Agentic AI Applications with LLMs* | ILW | 8 giờ | **$500 (ILW)** | Thiết kế agent AI đa bước, công cụ, workflow [[nguồn]](https://www.nvidia.com/en-us/learn/learning-path/generative-ai-llm/) |

### 3.8 Tổng hợp chi phí cho toàn bộ Learning Path LLM Topic

> **Lưu ý**: Chỉ tính các khóa học **có phí**, không tính các khóa miễn phí, article/blog.

| Hình thức học | Tổng chi phí (ước tính) | Số lượng khóa học có phí |
| --- | --- | --- |
| **Self-paced (SP)** | **≈ $720** | 13 khóa |
| **Instructor-Led Workshop (ILW)** | **≈ $6,500** | 13 workshop |

**Chi tiết các khóa học Self-paced (SP) có phí:**
- Fundamentals of Deep Learning* - $90
- Introduction to Transformer-Based NLP* - $90
- Building Transformer-Based NLP Applications* - $90
- Building LLM Applications With Prompt Engineering* - $90
- Rapid Application Development with Large Language Models* - $90
- Evaluating RAG and Semantic Search Systems - $30
- Techniques for Improving the Effectiveness of RAG Systems - $30
- Generative AI with Diffusion Models* - $90
- Synthetic Tabular Data Generation Using Transformers - $30
- Domain-Adaptive Pre-Training: Tailoring LLMs for Specialized Applications - $30
- Evaluation and Light Customization of Large Language Models - $30
- Sizing LLM Inference Systems - $30
- Introduction to Deploying RAG Pipelines for Production at Scale - $90

**Chi tiết các workshop Instructor-Led (ILW) có phí:**
- Fundamentals of Deep Learning* - $500
- Introduction to Transformer-Based NLP* - $500
- Building Transformer-Based Natural Language Processing Applications* - $500
- Building Conversational AI Applications* - $500
- Building LLM Applications With Prompt Engineering* - $500
- Rapid Application Development with Large Language Models* - $500
- Building AI Agents with Multimodal Models* - $500
- Building RAG Agents with LLMs* - $500
- Generative AI with Diffusion Models* - $500
- Adding New Knowledge to LLMs* - $500
- Model Parallelism: Building and Deploying Large Neural Networks - $500
- Deploying RAG Pipelines for Production at Scale* - $500
- Building Agentic AI Applications with LLMs* - $500

---

## 4. Chứng chỉ liên quan tới chủ đề Generative AI & LLM

Dựa trên phần **Learning Paths to Certification** trong PDF và các trang certification của NVIDIA:

- **Associate – Gen AI LLMs**
  - Định hướng: nền tảng về mô hình ngôn ngữ lớn, transformer, sử dụng LLM trong ứng dụng.
  - Mapping khuyến nghị: **Foundational** + một số khóa **Build Applications with LLMs** và **RAG**.

![Gen AI LLM Certifications Learning Path](gen_ai_llm_cert.png)

- **Associate – Gen AI Multimodal**
  - Tập trung sử dụng mô hình multimodal (text + image + audio).  
  - Mapping: **Generative AI with Diffusion Models**, **Building AI Agents with Multimodal Models**, các khóa Data Generation liên quan.

- **Professional – Generative AI LLMs** [[nguồn]](https://www.nvidia.com/en-us/learn/certification/generative-ai-llm-professional/)
  - Thi chứng chỉ **NVIDIA Certified Professional: Generative AI LLMs** (~120 phút, 60–70 câu hỏi, **$200**).  
  - Yêu cầu: kinh nghiệm 2–3 năm với AI/ML và LLM, nắm vững: transformer, prompt engineering, fine‑tuning, RAG, parallel training.
  - Mapping: hầu hết các nhóm trong topic (Build Apps, RAG, Data Curation & Customization, Inference & Deployment).
  
![Gen AI Multimodal Certification Learning Path](gen_ai_multimodal_cert.png)


- **Professional – Agentic AI**
  - Tập trung kiến trúc agent, tool‑use, planning, orchestration.  
  - Mapping: **Building Agentic AI Applications with LLMs**, **Building LLM Applications With Prompt Engineering**, **Deploying RAG Pipelines at Scale**.

![Agentic AI Certification Learning Path](agentic_ai_cert.png)

- **Gen AI Multimodal – Associate Certification**
  - Dựa trên track **Generative AI and Multimodal** (liên quan tới diffusion, multimodal, BioNeMo).
  - Mapping: các khóa **Data Generation** và **AI Agents với Multimodal Models**.

---

## 4.1 So sánh khóa học: LLM Topic vs. Các Chứng chỉ

Dưới đây là phân tích chi tiết các khóa học trong từng chứng chỉ, so sánh với LLM Topic để xác định:
- 🟢 **Màu xanh lá**: Khóa học **đã có** trong LLM Topic
- 🟡 **Màu vàng**: Khóa học **chưa có** trong LLM Topic (cần bổ sung từ các learning path khác)

### 4.1.1 Associate – Gen AI LLMs

```mermaid
flowchart TD
    subgraph Foundational["🔵 Fundamentals"]
        F1["🟢 Fundamentals of Deep Learning*<br/>8h | $90 SP / $500 ILW"]
        F2["🟡 Fundamentals of Accelerated Data Science*<br/>6h | $90 SP / 8h | $500 ILW"]
        F3["🟡 What is Trustworthy AI?<br/>Article/Blog"]
    end
    
    subgraph GenAI_LLM["🔵 Generative AI and LLMs"]
        G1["🟢 Building Transformer-Based NLP Applications*<br/>6h | $30 SP / 8h | $500 ILW"]
        G2["🟢 Building LLM Applications With Prompt Engineering*<br/>8h | $90 SP / $500 ILW"]
        G3["🟢 Rapid Application Development with Large Language Models*<br/>8h | $90 SP / $500 ILW"]
    end
    
    subgraph Cert["🔵 Certification"]
        C1["NVIDIA Certified Associate<br/>Generative AI Large Language Models**<br/>1h | $125"]
    end
    
    Foundational --> GenAI_LLM
    GenAI_LLM --> Cert
    
    style F1 fill:#90EE90
    style F2 fill:#FFD700
    style F3 fill:#FFD700
    style G1 fill:#90EE90
    style G2 fill:#90EE90
    style G3 fill:#90EE90
    style C1 fill:#87CEEB
```

**Tóm tắt Associate Gen AI LLMs:**
- ✅ **Có trong LLM Topic** (3 khóa): Fundamentals of Deep Learning*, Building Transformer-Based NLP Apps*, Building LLM Apps with Prompt Engineering*, Rapid Application Development with LLMs*
- ⚠️ **Chưa có trong LLM Topic** (2 khóa): Fundamentals of Accelerated Data Science*, What is Trustworthy AI? (Article/Blog)

---

### 4.1.2 Professional – Gen AI LLMs

```mermaid
flowchart TD
    subgraph Professional["🔵 Professional Courses"]
        P1["🟢 Building RAG Agents with LLMs*<br/>8h | $90 SP / $500 ILW"]
        P2["🟢 Adding New Knowledge to LLMs<br/>8h | $500 ILW"]
        P3["🟢 Model Parallelism: Building and Deploying Large Neural Networks*<br/>8h | $500 ILW"]
        P4["🟢 Deploying RAG Pipelines for Production at Scale*<br/>4h | $90 SP / 8h | $500 ILW"]
        P5["🟡 Optimizing CUDA ML Codes With NVIDIA Nsight's Profiling Tools<br/>4h | $30 SP"]
    end
    
    subgraph Cert["🔵 Certification"]
        C1["NVIDIA Certified Professional<br/>Generative AI Large Language Models**<br/>2h | $200"]
    end
    
    Professional --> Cert
    
    style P1 fill:#90EE90
    style P2 fill:#90EE90
    style P3 fill:#90EE90
    style P4 fill:#90EE90
    style P5 fill:#FFD700
    style C1 fill:#87CEEB
```

**Tóm tắt Professional Gen AI LLMs:**
- ✅ **Có trong LLM Topic** (4 khóa): Building RAG Agents with LLMs*, Adding New Knowledge to LLMs*, Model Parallelism*, Deploying RAG Pipelines for Production at Scale*
- ⚠️ **Chưa có trong LLM Topic** (1 khóa): Optimizing CUDA ML Codes With NVIDIA Nsight's Profiling Tools

---

### 4.1.3 Associate – Gen AI Multimodal

```mermaid
flowchart TD
    subgraph Foundational["🔵 Fundamentals"]
        F1["🟢 Fundamentals of Deep Learning*<br/>6h | $90 SP / 8h | $500 ILW"]
    end
    
    subgraph GenAI_Multi["🔵 Generative AI and Multimodal"]
        G1["🟢 Building Transformer-Based NLP Applications*<br/>8h | $30 SP / 8h | $500 ILW"]
        G2["🟢 Building Conversational AI Applications*<br/>8h | $500 ILW"]
        G3["🟢 Generative AI With Diffusion Models*<br/>8h | $90 SP / $500 ILW"]
        G4["🟢 Building AI Agents with Multimodal Models*<br/>8h | $90 SP / $500 ILW"]
    end
    
    subgraph Cert["🔵 Certification"]
        C1["NVIDIA Certified Associate<br/>Generative AI Multimodal**<br/>1h | $125"]
    end
    
    Foundational --> GenAI_Multi
    GenAI_Multi --> Cert
    
    style F1 fill:#90EE90
    style G1 fill:#90EE90
    style G2 fill:#90EE90
    style G3 fill:#90EE90
    style G4 fill:#90EE90
    style C1 fill:#87CEEB
```

**Tóm tắt Associate Gen AI Multimodal:**
- ✅ **Có trong LLM Topic** (5 khóa): Fundamentals of Deep Learning*, Building Transformer-Based NLP Apps*, Building Conversational AI Apps*, Generative AI With Diffusion Models*, Building AI Agents with Multimodal Models*
- ⚠️ **Chưa có trong LLM Topic**: Không có (tất cả khóa học đều nằm trong LLM Topic)

---

### 4.1.4 Professional – Agentic AI

```mermaid
flowchart TD
    subgraph Fundamentals["🔵 Fundamentals"]
        F1["🟢 Building RAG Agents with LLMs*<br/>8h | $90 SP / $500 ILW"]
    end
    
    subgraph GenAI_Multi["🔵 Generative AI and Multimodal"]
        G1["🟢 Evaluating RAG and Semantic Search Systems<br/>3h | $30 SP"]
        G2["🟢 Building Agentic AI Applications with LLMs*<br/>8h | $90 SP / $500 ILW"]
        G3["🟢 Adding New Knowledge to LLMs<br/>8h | $500 ILW"]
        G4["🟢 Introduction to Deploying RAG Pipelines for Production at Scale*<br/>4h | $90 SP / 8h | $500 ILW"]
    end
    
    subgraph Cert["🔵 Certification"]
        C1["NVIDIA Certified Professional<br/>Agentic AI**<br/>2h | $200"]
    end
    
    Fundamentals --> GenAI_Multi
    GenAI_Multi --> Cert
    
    style F1 fill:#90EE90
    style G1 fill:#90EE90
    style G2 fill:#90EE90
    style G3 fill:#90EE90
    style G4 fill:#90EE90
    style C1 fill:#87CEEB
```

**Tóm tắt Professional Agentic AI:**
- ✅ **Có trong LLM Topic** (5 khóa): Building RAG Agents with LLMs*, Evaluating RAG and Semantic Search Systems, Building Agentic AI Applications with LLMs*, Adding New Knowledge to LLMs*, Introduction to Deploying RAG Pipelines for Production at Scale*
- ⚠️ **Chưa có trong LLM Topic**: Không có (tất cả khóa học đều nằm trong LLM Topic)

---

## 5. Tổng hợp chi phí theo phương pháp học

> **Lưu ý**: Các con số dưới đây ước tính dựa trên learning path NVIDIA tại thời điểm 2026‑01, chỉ tính **khóa học có phí**, không tính các khóa miễn phí / article / blog.  
> Các tổ chức có thể chọn học **chỉ Self-paced**, **chỉ Instructor-Led Workshop (ILW)** hoặc **kết hợp**, tùy ngân sách.

### 5.1 Tổng chi phí theo từng chứng chỉ (Self-paced vs Instructor-Led)

| Chứng chỉ | Tổng chi phí Self-paced (các khóa có phí) | Tổng chi phí Instructor-Led (các workshop có phí) | Chi phí bổ sung (không có trong LLM Topic) | Lệ phí kỳ thi (Exam) | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| **Associate Gen AI LLMs** | **≈ $390** | **≈ $2,500** | +$90 (SP) hoặc +$500 (ILW)<br/>Fundamentals of Accelerated Data Science<br/>(từ Data Science Learning Path) | **$125** | Fundamentals of Deep Learning*, Fundamentals of Accelerated Data Science*, Building Transformer-Based NLP Apps*, Building LLM Apps with Prompt Engineering*, Rapid Application Development with LLMs* |
| **Professional Gen AI LLMs** | **≈ $210** | **≈ $2,000** | +$30 (SP)<br/>Optimizing CUDA ML Codes With NVIDIA Nsight's Profiling Tools<br/>(từ Accelerated Computing Learning Path) | **$200** | Building RAG Agents with LLMs*, Deploying RAG Pipelines at Scale*, Optimizing CUDA ML Codes with NVIDIA Nsight, Adding New Knowledge to LLMs*, Model Parallelism* |
| **Associate Gen AI Multimodal** | **≈ $300** | **≈ $2,500** | $0<br/>(Tất cả khóa học đều có trong LLM Topic) | **$125** | Fundamentals of Deep Learning*, Building Transformer-Based NLP Apps*, Generative AI With Diffusion Models*, Building AI Agents with Multimodal Models*, (Conversational AI Apps chỉ ILW) |
| **Professional Agentic AI** | **≈ $300** | **≈ $2,000** | $0<br/>(Tất cả khóa học đều có trong LLM Topic) | **$200** | Building RAG Agents with LLMs*, Evaluating RAG & Semantic Search, Building Agentic AI Apps with LLMs*, Adding New Knowledge to LLMs*, Introduction to Deploying RAG Pipelines at Scale* |

---

## 6. Gợi ý lộ trình cho báo cáo / đề xuất đào tạo nội bộ

- **Giai đoạn 1 – Nền tảng (0–2 tuần)**  
  - Hoàn thành các khóa **Foundational** (miễn phí + self-paced có phí).  
  - Mục tiêu: đội ngũ nắm chắc transformer, LLM cơ bản.

- **Giai đoạn 2 – Ứng dụng LLM & RAG (2–6 tuần)**  
  - Tập trung **Building LLM Applications with Prompt Engineering**, **Rapid Application Development with LLMs**, **RAG series**.  
  - Khuyến nghị: 1–2 workshop ILW trọng điểm (vd: **Building RAG Agents with LLMs**, **Deploying RAG Pipelines at Scale**).

- **Giai đoạn 3 – Data, Fine‑tuning & Multimodal (6–10 tuần)**  
  - Các khóa **Data Generation**, **Domain-Adaptive Pre‑Training**, **Evaluation and Light Customization of LLMs**, **Adding New Knowledge to LLMs (ILW)**.  
  - Tùy use case, chọn thêm **Diffusion Models** hoặc **Multimodal / BioNeMo**.

- **Giai đoạn 4 – Inference, Deployment & Agentic AI (10–14 tuần)**  
  - Hoàn thành **NIM**, **Sizing LLM Inference Systems**, **Deploying RAG Pipelines**, **Building Agentic AI Applications with LLMs**.  
  - Chuẩn hóa practice theo tiêu chí production (observability, SLO, security).

- **Giai đoạn 5 – Chuẩn bị Certification (14+ tuần)**  
  - Ôn tập lại các khóa trọng tâm, làm lab/POC thực tế.  
  - Đăng ký thi **Professional Generative AI LLMs** (và/hoặc Agentic AI / Multimodal) tùy mục tiêu đội ngũ.


