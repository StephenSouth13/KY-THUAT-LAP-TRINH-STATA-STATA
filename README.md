# 📊 Kỹ thuật lập trình với Stata và Python

Repository lưu trữ tài liệu học tập, dữ liệu, mã nguồn thực hành (`.do`, `.ipynb`, `.py`) và các bài tập nhóm cho môn học **Kỹ thuật lập trình với Stata và Python** [0.1.3].

## 👨‍🏫 Thông tin môn học

* **Giảng viên hướng dẫn:** TS. Đỗ Như Tài [0.1.1]
* **Website giảng viên:** [dntai.github.io](https://github.io) [0.1.1]
* **Nền tảng học tập:** [UEH LMS](https://lms.ueh.edu.vn/course/view.php?id=44788) [0.1.3]
* **Công cụ sử dụng:** Stata, Python (Anaconda, Jupyter Notebook, VS Code, GitHub Codespaces, Google Colab) [0.1.4, 0.1.5]

---

## 📚 Nội dung khóa học & Tài liệu thực hành

### 🟢 Buổi 01: Tổng quan về lập trình Stata và Python trong Khoa học dữ liệu
* Giới thiệu môi trường làm việc của Python và Stata trong phân tích dữ liệu.
* **Thực hành (`TH01`):** Làm quen với Stata (`TH01_Introduction_to_Stata.do`, `Intro_Stata.do`) và xử lý bộ dữ liệu mẫu (`hs0.dta`, `hs1.dta`).

### 🟡 Buổi 02: Kỹ thuật lập trình Stata và Python
* Cấu trúc dữ liệu và tư duy lập trình cơ bản trong Python.
* Thiết lập môi trường làm việc với GitHub, GitHub Pages và GitHub Codespaces.
* **Thực hành (`Lab01`):** Tính toán khoa học cơ bản và bài tập minh họa Python (`python101_python_programming.ipynb`).

### 🟠 Buổi 03: Quản lý dữ liệu với Stata và Python
* Thao tác dữ liệu với các thư viện cốt lõi của Python: `NumPy`, `Pandas`, `Matplotlib`.
* Kỹ thuật quản lý và làm sạch dữ liệu (Data Management) trong Stata (`stata_dm_code.do`).
* **Thực hành (`TH02`):** 
  * Bài tập quản lý dữ liệu với Stata (`TH02_STATA_Data_Management_BaiTap`).
  * Phân tích khám phá dữ liệu (EDA) với Python dựa trên tài liệu *Python for Data Analysis* [0.1.6].

### 🔵 Buổi 04: Trực quan hóa dữ liệu & Phân tích khám phá (EDA)
* Trực quan hóa dữ liệu và trình bày kết quả mô hình bằng Stata (`stata-data_visualization-exs.do`) [0.1.7].
* Phân tích thống kê và trực quan hóa dữ liệu nâng cao với Python.
* **Thực hành EDA trên các bộ dữ liệu thực tế:**
  * Pima Indians Diabetes (`pima-indians-diabetes_eda`)
  * Titanic Dataset (`titanic_eda`)
  * Iris Classification (`python_eda_iris_classification`)
  * Hotel Booking Demand (`python_eda_hotel_booking`)

---

## 📁 Cấu trúc thư mục gợi ý

```text
├── Buoi01_Intro_Stata_Python/     # Slide & bài tập TH01 (Stata)
├── Buoi02_Python_Programming/     # Lab01, GitHub Codespaces & Python cơ bản
├── Buoi03_Data_Management/        # Bài tập TH02 (Stata & Python Data Analysis)
├── Buoi04_Data_Visualization_EDA/ # Trực quan hóa Stata & các project EDA Python
├── datasets/                      # Dữ liệu thực hành (VHLSS 2020v2, .dta, .csv...)
└── README.md                      # Tài liệu tổng quan dự án
Use code with caution.

⚙️ Hướng dẫn cài đặt & Chạy mã nguồn

1. Clone repository về máy:bash
git clone https://github.com/[ten-tai-khoan]/[ten-repository].git
cd [ten-repository]
Use code with caution.
2. Chạy mã nguồn Python:
	• Cài đặt Anaconda hoặc mở trực tiếp trên GitHub Codespaces / Google Colab.
	• Mở các file .ipynb bằng Jupyter Notebook hoặc VS Code.
3. Chạy mã nguồn Stata:
	• Mở phần mềm Stata, load file dữ liệu (.dta) và chạy các file kịch bản (.do).
