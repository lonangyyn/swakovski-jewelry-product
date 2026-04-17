# Bộ Dữ Liệu Sản Phẩm ACFC E-Commerce

## Tổng Quan

Bộ dữ liệu này chứa thông tin sản phẩm từ website thương mại điện tử **ACFC.com.vn** được thu thập bằng kỹ thuật **Web Scraping**. Dữ liệu bao gồm metadata sản phẩm, hình ảnh HD, và thông tin chi tiết về các sản phẩm thời trang.

## Thông Tin Chi Tiết Bộ Dữ Liệu

### Dữ Liệu Chính

| Trường              | Mô Tả                              |
| ------------------- | ---------------------------------- |
| **Index**           | Số thứ tự sản phẩm                 |
| **URL**             | Link sản phẩm gốc trên ACFC.com.vn |
| **SKU**             | Mã sản phẩm duy nhất               |
| **Tên sản phẩm**    | Tên đầy đủ của sản phẩm            |
| **Màu sắc**         | Các lựa chọn màu sắc có sẵn        |
| **Kích cỡ**         | Size/kích cỡ sản phẩm              |
| **Giá**             | Giá bán (VND)                      |
| **Chất liệu**       | Thành phần nguyên liệu             |
| **Mô tả chi tiết**  | Mô tả đầy đủ sản phẩm              |
| **HDSD & Bảo quản** | Hướng dẫn sử dụng và bảo quản      |
| **Thư mục ảnh**     | Đường dẫn folder ảnh sản phẩm      |
| **Số lượng ảnh**    | Tổng số ảnh tải xuống              |

## Cấu Trúc Thư Mục

```
Crawl/
├── README.md                    # Tài liệu này
├──
├── # SCRIPTS (JUPYTER NOTEBOOKS)
├── crawlurl.ipynb              # Thu thập URL sản phẩm từ ACFC
├── crawlitem.ipynb             # Scrape metadata & tải ảnh
├── cleaning.ipynb              # Làm sạch & xử lý dữ liệu
│
├── # DATA FILES
├── links.txt                    # Danh sách URL đầu vào
├── raw_data.json               # Dữ liệu thô dạng JSON
├── products.csv                # Dữ liệu sản phẩm (chưa xử lý)
├── clean_products.csv          # Dữ liệu đã làm sạch
├── category.txt                # Danh mục/phân loại sản phẩm
│
└── images/                      # Folder ảnh sản phẩm
    ├── swa-112106-white/       # [SKU-color]/
    ├── swa-1808960-white/
    ├── swa-5020921-gray/
    └── ...
```

## Quy Trình Thu Thập Dữ Liệu

### 1. **crawlurl.ipynb** - Thu thập URL

- Khám phá website ACFC.com.vn
- Trích xuất URL sản phẩm từ các danh mục
- Lưu vào file `links.txt`

### 2. **crawlitem.ipynb** - Scrape Chi Tiết & Ảnh

- Đọc URL từ `links.txt`
- Trích xuất metadata từ JSON-LD (SKU, giá, màu, size)
- Lấy thông số kỹ thuật (chất liệu, HDSD & BQ)
- **Tải ảnh HD** từ CDN vcdn.acfc.com.vn
- Lưu vào `products.csv` và folder `images/[SKU]/`

### 3. **cleaning.ipynb** - Xử Lý & Làm Sạch

- Xóa duplicates
- Chuẩn hóa format dữ liệu
- Xử lý giá trị thiếu (N/A)
- Tạo `clean_products.csv`

## Cấu Trúc Ảnh

Mỗi sản phẩm có folder riêng theo SKU:

```
images/swa-5566777-blue/
├── swa-5566777-blue_1.jpg    (Ảnh chính)
├── swa-5566777-blue_2.jpg    (Ảnh chi tiết)
├── swa-5566777-blue_3.jpg    (Ảnh khác góc độ)
└── ...
```

**Chất lượng ảnh:** HD từ CDN, các ảnh cache được loại bỏ để lấy link gốc

## Công Nghệ Sử Dụng

| Công Nghệ          | Mục Đích                                     |
| ------------------ | -------------------------------------------- |
| **curl_cffi**      | Giả lập trình duyệt Chrome (bypass anti-bot) |
| **BeautifulSoup4** | Phân tích HTML/DOM                           |
| **Pandas**         | Xử lý CSV & DataFrame                        |
| **Regex**          | Trích xuất dữ liệu từ HTML/JSON              |
| **JSON-LD**        | Trích xuất structured data                   |

## Thống Kê

- **Tổng sản phẩm:** (được cập nhật từ `products.csv`)
- **Tổng ảnh:** (tùy thuộc vào quá trình tải)
- **Phạm vi giá:** Từ ~ 50K đến 10M VND
- **Số lượng màu sắc:** Đa dạng (White, Blue, Pink, Gray, Gold, etc.)

## Cách Sử Dụng

### Chạy Thu Thập Dữ Liệu

1. **Chuẩn bị danh sách URL:**

   ```
   Chạy crawlurl.ipynb để tạo links.txt
   ```

2. **Scrape Metadata & Ảnh:**

   ```
   Chạy crawlitem.ipynb
   - Tự động phục hồi từ lần chạy trước
   - Delay 2-4s giữa các request (tránh bị block)
   - Lưu ảnh theo SKU
   ```

3. **Làm Sạch Dữ Liệu:**
   ```
   Chạy cleaning.ipynb để tạo clean_products.csv
   ```

### Phân Tích Dữ Liệu

```python
import pandas as pd

# Đọc dữ liệu
df = pd.read_csv('clean_products.csv', encoding='utf-8-sig')

# Thống kê cơ bản
print(df.info())
print(df.describe())

# Phân tích giá
print(df['Giá'].nlargest(10))

# Phân tích màu sắc
print(df['Màu sắc'].value_counts())
```

## Lưu Ý Quan Trọng

- **Rate Limiting:** Mỗi request có delay 2-4s để tránh bị chặn
- **User-Agent:** Sử dụng Chrome 120 để giả lập trình duyệt thực
- **Xử lý Lỗi:** Tự động bỏ qua sản phẩm lỗi, tiếp tục với sản phẩm tiếp theo
- **Phục Hồi:** Có thể chạy lại từ vị trí dừng (kiểm tra `products.csv`)

## File Thô vs Xử Lý

| File                   | Mục Đích                                | Dung Lượng |
| ---------------------- | --------------------------------------- | ---------- |
| **raw_data.json**      | Dữ liệu JSON thô từ scraping            | ~          |
| **products.csv**       | Dữ liệu chưa xử lý                      | ~          |
| **clean_products.csv** | Dữ liệu đã làm sạch, sẵn sàng phân tích | ~          |

## Pháp Luật & Đạo Đức

- Dữ liệu được thu thập cho mục đích **nghiên cứu/phân tích**
- Tuân thủ điều khoản dịch vụ của ACFC.com.vn
- Không sử dụng dữ liệu cho mục đích thương mại mà không có phép

## Liên Hệ

Nếu có câu hỏi về bộ dữ liệu này, vui lòng kiểm tra lại các notebook để hiểu rõ quy trình.

---

**Ngày cập nhật:** April 2026  
**Phiên bản:** 1.0
