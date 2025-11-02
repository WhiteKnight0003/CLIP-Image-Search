# Hệ thống Truy vấn Ảnh Ngữ nghĩa (Semantic Image Search)

Đây là dự án xây dựng một hệ thống tìm kiếm ảnh sử dụng mô hình **CLIP** của OpenAI và thư viện **FAISS** của Facebook. Hệ thống cho phép người dùng tìm kiếm hình ảnh trong bộ dữ liệu Flickr30k bằng cách sử dụng:

  * Một câu mô tả văn bản (ví dụ: "một người đàn ông đi xe đạp").
  * Một hình ảnh khác làm truy vấn.

Toàn bộ quá trình xử lý, huấn luyện và demo được thực hiện trong file `code.ipynb`.

## 🌟 Tính năng chính

  * **Tìm kiếm Text-to-Image:** Nhập một câu văn bản và nhận về các hình ảnh phù hợp nhất về mặt ngữ nghĩa.
  * **Tìm kiếm Image-to-Image:** Nhập một hình ảnh và nhận về các hình ảnh tương tự nhất.
  * **Hiệu suất cao:** Sử dụng FAISS để xây dựng chỉ mục (index) vector, cho phép tìm kiếm cực nhanh trên hàng chục nghìn hình ảnh.
  * **Đa phương thức (Multimodal):** Mô hình CLIP hiểu cả văn bản và hình ảnh trong cùng một không gian vector.

## 🛠️ Công nghệ sử dụng
  * **Python 3** (trong môi trường Jupyter Notebook)
  * **SentenceTransformers (CLIP):** Để tạo vector embedding (`clip-ViT-B-32`).
  * **FAISS (Facebook AI Similarity Search):** Để lập chỉ mục và tìm kiếm vector hiệu suất cao.
  * **Pillow (PIL):** Để xử lý và tải hình ảnh.
  * **NumPy:** Để thao tác với các vector.
  * **Matplotlib:** Để trực quan hóa kết quả tìm kiếm.

## 📦 Cài đặt

1.  **Clone repository**
2.  **Tải bộ dữ liệu:**
      * Dự án này sử dụng bộ dữ liệu **Flickr30k**. Bạn cần tải nó về.

3.  **Cài đặt các thư viện Python:**
    pip install -r requirements.txt
