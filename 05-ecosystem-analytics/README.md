# NHÓM 2 — Báo cáo dữ liệu hệ sinh thái Cozyhollys

**Kỳ báo cáo:** 01/10–22/11/2026 (53 ngày). Website: cozyhollys.store. Phạm vi: Shopify, Facebook 1, Facebook 2, Instagram, Meta Ads. Không bao gồm GA4 theo yêu cầu nhóm.

## 1. Kết quả website

| KPI | Giá trị |
|---|---:|
| Sessions | 389 |
| Orders | 5 |
| Gross sales | $119.96 |
| Discounts | -$60.00 |
| Net sales / Total sales | $59.96 |
| AOV theo dashboard | $11.99 |
| Add-to-cart sessions | 30 (7.71%) |
| Reached checkout | 22 (5.66%) |
| Completed checkout | 2 (0.51%) |

Nguồn Shopify ghi 1 đơn ngày 17/11 có gross sales $60 và discounts -$60, net sales bằng 0; 4 đơn còn lại tạo $59.96, tương ứng $14.99/đơn. Không suy diễn trạng thái hủy từ trường discounts. Số đơn và số phiên hoàn tất checkout là hai chỉ số khác nhau. 248/389 phiên (63.75%) tập trung vào 21–22/11. Mobile chiếm 270/309 lượt khách phân theo thiết bị (87.38%); đây không phải tỷ lệ sessions. Sản phẩm rèm LED tạo toàn bộ $59.96 doanh thu thuần ghi nhận.

## 2. Mạng xã hội

| Chỉ số | Facebook 1 | Facebook 2 | Instagram |
|---|---:|---:|---:|
| Lượt xem | 18,996 | 12,299 | 37,927 |
| Tương tác | 1,145 | 267 | 829 |
| Truy cập trang | 328 | 166 | 49 |
| Theo dõi | 31 | 23 | Không có dữ liệu |
| Click liên kết | 291 | Không có dữ liệu | Không có dữ liệu |

Tổng lượt xem 69,222; tổng tương tác 2,241; tổng truy cập trang 543. Instagram chiếm 54.79% lượt xem, Facebook 1 dẫn đầu tương tác và ghi nhận 291 click liên kết. Tỷ lệ tương tác/lượt xem lần lượt khoảng 6.03%, 2.17%, 2.19%; không phải engagement rate theo reach. Tổng reach/người xem theo ngày không đại diện cho số người duy nhất trong toàn kỳ. Ô trống được giữ nguyên trong CSV, không thay bằng 0. Mỗi kênh có 53 bản ghi ngày; nguồn là workbook CozyHollys_Du_lieu_so_sanh_3_kenh.xlsx do nhóm cung cấp.

## 3. Meta Ads (15–22/11/2026)

| Chiến dịch | Chi phí USD | Impressions | Reach từng chiến dịch | Kết quả theo nguồn |
|---|---:|---:|---:|---|
| Follow 31/10 | 0 | 0 | 0 | Không có |
| Tương tác đèn Jesus | 10.70 | 1,659 | 1,591 | 604 tương tác |
| Tương tác rèm LED | 7.22 | 946 | 823 | 272 tương tác |
| Sale rèm LED | 18.88 | 2,475 | 2,241 | 279 landing page views |

Tổng chi phí $36.80; tổng impressions 5,080; CPM tổng hợp $7.24. Không cộng reach từng chiến dịch thành reach duy nhất. Chiến dịch Sale ghi nhận 293 link clicks, không có số purchase được xác nhận trong bảng quảng cáo. Không quy toàn bộ doanh thu Shopify cho quảng cáo hoặc tính ROAS khi chưa có attribution mua hàng. Khoảng ngày của file quảng cáo ngắn hơn kỳ báo cáo chung.

## 4. Nhận xét và đề xuất

Instagram đóng vai trò tạo nhận biết; Facebook 1 có tín hiệu tương tác và điều hướng tốt hơn trong dữ liệu hiện có. Website ghi nhận tăng traffic cuối kỳ nhưng tỷ lệ hoàn tất checkout thấp. Nên kiểm tra trải nghiệm mobile, thông tin vận chuyển, checkout và thiết lập đo lường mua hàng trước khi mở rộng ngân sách. Các nhận xét là mô tả dữ liệu, không khẳng định quan hệ nhân quả.

## 5. Danh mục dữ liệu lưu trữ

- [Shopify](01-shopify-analytics/): 14 bảng CSV xuất từ workbook nguồn, bao gồm conversion breakdown, conversion over time, gross sales, orders, devices, referrers, products, total sales, funnel, location, sessions, social referrer sales, dashboard summary và funnel summary. Hai bảng conversion đầu có nội dung giống nhau trong bản xuất, giữ nguyên để bảo toàn nguồn.
- [Facebook 1](02-facebook-page-1/facebook-page-1-data-summary.csv), [Facebook 2](03-facebook-page-2/facebook-page-2-data-summary.csv), [Instagram](04-instagram-analytics/instagram-data-summary.csv): 53 dòng mỗi kênh.
- [Meta Ads](05-meta-ads/meta-ads-data-summary.csv): 4 dòng chiến dịch.
- [So sánh 3 kênh](06-social-comparison/three-channel-data-summary.csv): 159 dòng.
- [Looker Studio](https://datastudio.google.com/reporting/adb33c92-c034-41be-b081-d925361fd367): dashboard của nhóm. Chủ sở hữu cần kiểm tra quyền chia sẻ trước khi công khai.

Dữ liệu lưu dưới dạng CSV UTF-8 để đọc trực tiếp trên GitHub; không phải bản sao nhị phân Excel gốc. Các bảng Shopify có cột kỳ trước để đối chiếu, không tính vào KPI kỳ chính. Không bao gồm dữ liệu cá nhân khách hàng, GA4 hay dữ liệu ngoài phạm vi đã xác minh.
