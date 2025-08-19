#  Gemini Chatbox (Flask + HTML + Google Gemini API)

##  Giới thiệu
Đây là một ứng dụng web nhỏ mô phỏng **chatbox AI** sử dụng **Google Gemini API**.  
Dự án được xây dựng với:

- **Frontend**: HTML + ReactJS (viết trong file `chat.html`, sử dụng TailwindCSS để tạo UI).  
- **Backend**: Flask (Python) làm API trung gian để kết nối với Gemini.  

Ứng dụng cho phép người dùng nhập tin nhắn, gửi đến server, server sẽ gọi **Gemini API** và trả về phản hồi thông minh.

---

## ⚙️ Công nghệ sử dụng
-  **Flask + Flask-CORS**: Xây dựng REST API.  
-  **Requests**: Gửi dữ liệu đến Gemini API.  
-  **dotenv**: Quản lý API Key thông qua file `.env`.  
-  **HTML + React + TailwindCSS**: Xây dựng giao diện trực quan, thân thiện.  

---

##  Tính năng chính
 Giao diện chat đơn giản, đẹp mắt.  
 Kết nối trực tiếp đến **Gemini API**.  
 Phản hồi tin nhắn người dùng theo thời gian thực.  
 Tách biệt rõ **Frontend** (`chat.html`) và **Backend** (`app.py`).  

---

## 🖼️ Demo giao diện
- **Giao diện chat ban đầu:**  
<img width="1154" height="829" alt="image" src="https://github.com/user-attachments/assets/b3e98ebc-bd91-4a40-95cc-f88de379ca9e" />


- **Khi chat với bot:**  
<img width="1137" height="865" alt="image" src="https://github.com/user-attachments/assets/80c60128-006f-4878-b078-3f7a67cf2713" />

