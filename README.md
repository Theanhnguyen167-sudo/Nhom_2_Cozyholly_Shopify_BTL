# NHÓM 2 — COZYHOLLYS | E-Commerce Website & AI Agent Ecosystem

**Dự án xây dựng website thương mại điện tử và ứng dụng AI Prompt Engineering trong hoạt động kinh doanh, marketing và sản xuất nội dung số.**

🌐 **Website:** https://www.cozyhollys.store  
📘 **Facebook Page 1:** [Facebook Page 1](https://www.facebook.com/profile.php?id=61594238203429)  
📘 **Facebook Page 2:** [Facebook Page 2](https://www.facebook.com/profile.php?id=61594506447650)  
📷 **Instagram:** [@cozyhollys](https://www.instagram.com/cozyhollys/)  
🛒 **Nền tảng:** Shopify  
🇺🇸 **Thị trường mục tiêu:** United States  
🎄 **Ngành hàng:** Christmas Decorations & Holiday Home Decor  
🤖 **AI Ecosystem:** Shopify Sidekick · Muse AI · ChatGPT · Google Flow / Veo

---

## Danh mục sản phẩm nộp BTL

| Yêu cầu của giảng viên | Tài liệu và sản phẩm |
|---|---|
| 1. AI Prompt Engineering xây website và AI Agents | [Sidekick](01-shopify-sidekick-agent/MASTER_PROMPT.md) · [Muse AI](02-muse-ai-agent/MASTER_PROMPT.md) · [ChatGPT](03-chatgpt-cozyhollys-agent/MASTER_PROMPT.md) |
| 2. Bộ AI Skills dùng trong BTL | [Danh mục 22 AI Skills và nguồn tham khảo](AI-SKILLS-INDEX.md) |
| 3. Dữ liệu báo cáo hệ sinh thái | [19 CSV và báo cáo phân tích](05-ecosystem-analytics/README.md) · [Looker Studio](https://datastudio.google.com/reporting/adb33c92-c034-41be-b081-d925361fd367) |
| Bổ trợ: mã nguồn website | [Shopify Theme](04-shopify-website/) |
| Bổ trợ: hồ sơ minh chứng | [Đối chiếu sản phẩm và trạng thái xác minh](06-implementation-evidence/README.md) |

Kỳ báo cáo: 01/10–22/11/2026. Phạm vi: Shopify, hai Facebook Page, Instagram và Meta Ads. Hồ sơ minh chứng phân biệt tài liệu thiết kế, sản phẩm hiện có và các lần thực thi chưa được xác nhận.

---

## 1. Tổng quan dự án

**cozyhollys** là dự án thương mại điện tử kinh doanh các sản phẩm trang trí Giáng sinh hướng đến thị trường Hoa Kỳ, được xây dựng trên nền tảng Shopify.

Dự án kết hợp website thương mại điện tử với hệ sinh thái AI nhằm hỗ trợ phát triển giao diện, tối ưu nội dung sản phẩm, xây dựng chiến lược Social Media Marketing và sản xuất nội dung hình ảnh, video.

Trọng tâm của dự án là ứng dụng **AI Prompt Engineering và AI Skills** để chuẩn hóa quy trình làm việc, nâng cao tính nhất quán của thương hiệu và giảm bớt các thao tác thủ công.

## 2. Mục tiêu dự án

- Xây dựng website thương mại điện tử trên Shopify.
- Tối ưu giao diện, trải nghiệm người dùng và nội dung SEO.
- Phát triển các AI Agent phục vụ những hoạt động chuyên môn khác nhau.
- Ứng dụng Prompt Engineering trong thiết kế, marketing và sản xuất nội dung.
- Xây dựng thư viện AI Skills có thể tái sử dụng.
- Tổng hợp mã nguồn và tài liệu kỹ thuật phục vụ đánh giá, nghiên cứu và phát triển dự án.

## 3. Công nghệ sử dụng

| Nhóm | Công nghệ / công cụ | Vai trò |
|---|---|---|
| E-Commerce | Shopify | Quản lý website và sản phẩm |
| Web Development | Liquid, HTML, CSS, JavaScript | Xây dựng và tùy chỉnh giao diện |
| AI Website Assistant | Shopify Sidekick | Hỗ trợ code, SEO và nội dung sản phẩm |
| AI Social Media Agent | Muse AI | Nghiên cứu, sáng tạo và lập kế hoạch nội dung |
| AI Creative Agent | ChatGPT | Phân tích sản phẩm, video và xây dựng prompt |
| AI Media Production | Google Flow, Veo | Hỗ trợ tạo video sản phẩm |
| Version Control | GitHub | Lưu trữ mã nguồn, prompt và AI Skills |

## 4. Hệ sinh thái AI Agent

### Agent 01 — Shopify Sidekick

Hỗ trợ phát triển và tối ưu website Shopify thông qua Prompt Engineering và các AI Skills chuyên biệt.

Các lĩnh vực chính: Liquid Theme Development, UI/UX, Accessibility, SEO, Product Copywriting và Store Optimization.

**Tài liệu:** 1 Master Prompt và 10 AI Skills.

### Agent 02 — Muse AI

Hỗ trợ quy trình sáng tạo nội dung Christmas cho mạng xã hội, bao gồm nghiên cứu xu hướng, phát triển ý tưởng, thiết kế hình ảnh và viết caption bằng tiếng Anh Mỹ.

Bộ hướng dẫn có cơ chế kiểm duyệt của chủ cửa hàng trước khi đăng bài.

**Tài liệu:** Master Prompt, 8 AI Skills, thư viện 20 Content Angles và các workflow.

### Agent 03 — ChatGPT Creative Agent

Hỗ trợ quy trình sản xuất video quảng bá sản phẩm, từ phân tích link Shopify và video tham chiếu đến xây dựng Image Prompt, Video Prompt và kiểm tra chất lượng đầu ra.

Quy trình được thiết kế để phối hợp với Google Flow/Veo và Google Drive khi các công cụ tương ứng được kết nối.

**Tài liệu:** Master Prompt, 4 AI Skills tổng hợp, Workflow và Prompt Examples.

## 5. Cấu trúc repository

```text
cozyhollys-shopify-theme/
│
├── 01-shopify-sidekick-agent/
│   ├── MASTER_PROMPT.md
│   ├── skills/
│   └── README.md
│
├── 02-muse-ai-agent/
│   ├── MASTER_PROMPT.md
│   ├── skills/
│   ├── prompts/
│   └── workflows/
│
├── 03-chatgpt-cozyhollys-agent/
│   ├── MASTER_PROMPT.md
│   ├── skills/
│   ├── WORKFLOW.md
│   └── PROMPT_EXAMPLES.md
│
├── 04-shopify-website/
│   ├── theme/
│   │   ├── assets/
│   │   ├── blocks/
│   │   ├── config/
│   │   ├── layout/
│   │   ├── locales/
│   │   ├── sections/
│   │   ├── snippets/
│   │   └── templates/
│   └── README.md
│
├── 05-ecosystem-analytics/
│   ├── 01-shopify-analytics/
│   ├── 02-facebook-page-1/
│   ├── 03-facebook-page-2/
│   ├── 04-instagram-analytics/
│   ├── 05-meta-ads/
│   ├── 06-social-comparison/
│   └── README.md
│
├── 06-implementation-evidence/
│   ├── README.md
│   ├── 01-website-sidekick.md
│   ├── 02-muse-social-media.md
│   ├── 03-chatgpt-video.md
│   └── 04-performance-evidence.md
│
├── AI-SKILLS-INDEX.md
└── README.md
```

## 6. Quy trình triển khai

**Website Development → AI Skills Configuration → Content Research → Creative Production → Human Review → Publishing & Performance Evaluation**

Các Agent được phân chia theo chức năng để hỗ trợ từng giai đoạn của dự án. Quy trình được thiết kế có bước kiểm soát chất lượng và sự tham gia của người quản lý.

## 7. Tài liệu và tiến độ

| Hạng mục | Trạng thái |
|---|---|
| Shopify Theme Source Code | Đã lưu trữ |
| Shopify Sidekick Master Prompt & Skills | Đã lưu trữ |
| Muse AI Master Prompt & Skills | Đã lưu trữ |
| ChatGPT Creative Agent Prompt & Skills | Đã lưu trữ |
| AI Workflow Documentation | Đã lưu trữ |
| [Danh mục AI Skills](AI-SKILLS-INDEX.md) | Đã lưu trữ |
| [Hồ sơ minh chứng triển khai](06-implementation-evidence/README.md) | Đã lưu trữ; xem giới hạn xác minh |
| [Báo cáo và dữ liệu hệ sinh thái (01/10–22/11/2026)](05-ecosystem-analytics/README.md) | Đã lưu trữ |

**Lưu ý:** Repository lưu trữ mã nguồn theme xuất từ Shopify và tài liệu cấu hình AI. Các tài liệu này không đồng nghĩa với việc mọi Agent đã được kích hoạt, tích hợp hoặc kiểm thử thành công trong môi trường thực tế.

## 8. Thông tin dự án

**Project:** Nhóm 2 — cozyhollys  
**Website:** https://www.cozyhollys.store  
**Category:** E-Commerce · Artificial Intelligence · Prompt Engineering · Social Media Marketing

---

*Nhóm 2 — cozyhollys | E-Commerce & AI Prompt Engineering Project.*
