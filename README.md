# 🚀 Automation: Sync Meta FB Leads to Google Sheets

Dự án này là một giải pháp tự động hóa giúp đồng bộ hóa dữ liệu khách hàng tiềm năng (Leads) từ Facebook (Meta Suite) thẳng vào Google Sheets. 

Đặc biệt, hệ thống này được thiết kế **100% Serverless** (Không cần máy chủ), hoạt động hoàn toàn dựa trên nền tảng **Google Apps Script**, giúp tiết kiệm tối đa chi phí và cực kỳ dễ bảo trì.

---

## ✨ Tính năng nổi bật (Key Features)

- ☁️ **100% Khong Cần Server (Serverless):** Không cần VPS, không cần cài đặt Python hay Node.js. Chạy trực tiếp trên hạ tầng của Google.
- 🧠 **Thuật toán Thông minh (Early Stopping):** 
  - **Lần chạy đầu tiên:** Tự động lật qua toàn bộ các trang dữ liệu của Facebook API để lấy toàn bộ lịch sử Leads.
  - **Lần chạy tiếp theo:** Tự động nhận diện các Lead cũ, ngắt kết nối ngay lập tức để tiết kiệm tài nguyên (Early Stopping), và chỉ kéo những khách hàng mới nhất.
- 🛡️ **Chống trùng lặp tuyệt đối (Zero Duplicates):** Tự động đối chiếu `Lead ID` với dữ liệu đã có trong bảng tính, đảm bảo dữ liệu luôn sạch.
- 🔢 **Tự động đánh số thứ tự (Auto STT):** Thông minh tự động tạo thêm cột STT và tăng dần số thứ tự cho khách hàng mới.
- ⏰ **Tự động hóa hoàn toàn (Auto-Triggers):** Dễ dàng thiết lập lịch trình tự động chạy ngầm (mỗi giờ, mỗi ngày) thông qua *Time-driven Triggers* của Google.

---

## 🛠️ Công nghệ sử dụng
- **Ngôn ngữ:** JavaScript / Google Apps Script.
- **API:** Facebook Graph API v20.0 (Endpoint: `/{form_id}/leads`).
- **Nền tảng:** Google Workspace (Google Sheets).

---

## ⚙️ Luồng hoạt động (Workflow)

1. **Trigger:** Bộ hẹn giờ của Google đánh thức Script.
2. **Fetch API:** Script sử dụng `UrlFetchApp` gửi Request chứa `ACCESS_TOKEN` đến Facebook Graph API.
3. **Parse & Compare:** Phân tích cục JSON trả về, so sánh các `Lead ID` với Cột A trong Google Sheet.
4. **Append:** Ghép nối các trường dữ liệu (field_data) cho khớp với Tiêu đề cột (Headers) và ghi đè dòng mới vào dưới cùng của Sheet.

---

## 📬 Liên hệ (Contact)
- **Email:** buiquanghuy352k5@gmail.com
- **GitHub:** [@huybuivibecode](https://github.com/huybuivibecode)

---

*📝 Note: Mã nguồn chi tiết (Source code) và Token bảo mật được lưu trữ trong một Private Repository riêng biệt nhằm bảo vệ tính nguyên vẹn của dữ liệu và quyền riêng tư theo chính sách bảo mật.*
