<p align="center">
  <a href="https://www.uit.edu.vn/" title="University of Information Technology" style="border: none;">
    <img src="https://i.imgur.com/WmMnSRt.png" alt="University of Information Technology (UIT)">
  </a>
</p>

<h1 align="center"><b>Sign-Language-to-Text-Translator (SLTT)</b></h1>

# **Personal Project: Sign-Language-to-Text-Translator (SLTT)**

> **Sign-Language-to-Text-Translator** là một hệ thống hỗ trợ giao tiếp thông minh dành cho người khiếm thính. Sử dụng các mô hình thị giác máy tính và học sâu (Deep Learning), hệ thống tự động nhận diện các hành động từ video đầu vào và chuyển đổi chúng thành văn bản tiếng Việt/Anh theo thời gian thực. Dự án nhằm xóa bỏ rào cản ngôn ngữ, giúp người khiếm thính tương tác dễ dàng hơn trong đời sống hàng ngày.

<p align="center">
  <img src="thumbnail.png" width="600" alt="thumbnail">
</p>

**Technical Highlights:**

* **Feature Extraction:** Sử dụng **MediaPipe** để trích xuất tọa độ các điểm mấu chốt (landmarks) trên tay, khuôn mặt và cơ thể.
* **Deep Learning Model:** Kiến trúc **LSTM/GRU** hoặc **Transformer** để xử lý dữ liệu chuỗi thời gian (Sequential data) từ video.
* **Backend:** **FastAPI** hoặc **Flask** để xử lý các luồng dữ liệu video và trả kết quả nhận diện.
* **Frontend:** **Streamlit** hoặc **React** dashboard hiển thị khung hình camera và văn bản được dịch trực tiếp.
* **Data Processing:** Tối ưu hóa dữ liệu với **NumPy** và **OpenCV** để đảm bảo độ trễ thấp (Real-time).

---

## **Team Information**

| No. | Student ID | Full Name | Role | Github | Email |
| --- | --- | --- | --- | --- | --- |
| 1 | 23521329 | Nguyen Van Quyen | Developer | [quyen244](https://github.com/quyen244) | 23521329@gm.uit.edu.vn |

---

## **Table of Contents**

* [Overview](#overview)
* [System Architecture](#system-architecture)
* [Methodology](#methodology)
* [Tech Stack](#tech-stack)
* [Project Structure](#project-structure)
* [Features](#features)
* [Installation & Usage](#installation--usage)
* [Results](#results)

---

## **Overview**

### **Problem Statement**
Người khiếm thính thường gặp khó khăn lớn khi giao tiếp với những người không biết ngôn ngữ ký hiệu. Việc thuê thông dịch viên chuyên nghiệp tốn kém và không phải lúc nào cũng khả thi. Các ứng dụng hiện tại thường chỉ dừng lại ở mức nhận diện ảnh tĩnh, chưa xử lý tốt các hành động động (dynamic gestures) trong video.

### **Solution**
Dự án xây dựng một pipeline hoàn chỉnh: Thu thập video -> Trích xuất đặc trưng hình học -> Phân loại chuỗi hành động -> Trả về văn bản. Giải pháp này cho phép nhận diện các câu ký hiệu phức tạp dựa trên ngữ cảnh thời gian, mang lại kết quả dịch thuật tự nhiên và chính xác hơn.

---

## **System Architecture**
*(Mô tả sơ đồ luồng dữ liệu từ Video Input -> MediaPipe -> LSTM Model -> Text Output)*

---

## **Tech Stack**

* **Languages:** Python 3.9+
* **Computer Vision:** OpenCV, MediaPipe
* **Deep Learning:** TensorFlow/Keras hoặc PyTorch
* **Web Framework:** FastAPI, Streamlit
* **DevOps:** Docker (optional)

---

## **Installation & Usage**

### **1. Cài đặt môi trường**
```bash
git clone [https://github.com/quyen244/sign-language-recognition.git](https://github.com/quyen244/sign-language-recognition.git)
cd sign-language-recognition
pip install -r requirements.txt