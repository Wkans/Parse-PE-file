# Parse-PE-file
# 🧩 PE Analyzer – Windows Portable Executable Header Parser

## 📘 Giới thiệu
**PE Analyzer** là một công cụ dòng lệnh (console tool) viết bằng **C++/WinAPI**, cho phép người dùng phân tích cấu trúc của tệp thực thi **Portable Executable (.exe, .dll)** trên Windows.  
Ứng dụng đọc và hiển thị các thông tin chi tiết trong file PE như:
- **DOS Header**
- **NT Headers**
- **Section Headers**
- **Import Table**

Công cụ giúp lập trình viên, sinh viên và nhà nghiên cứu bảo mật hiểu sâu hơn về **cấu trúc PE file** trong hệ điều hành Windows.

---

## ⚙️ Chức năng chính

| Thành phần | Mô tả |
|-------------|--------|
| `PrintDOSHeader()` | Hiển thị thông tin cơ bản của DOS header (`e_magic`, `e_lfanew`). |
| `PrintNTHeaders()` | In ra các thông tin trong NT Header, gồm Signature, Machine, EntryPoint, ImageBase... |
| `PrintSectionHeaders()` | Liệt kê chi tiết các Section: tên, địa chỉ ảo, kích thước, offset trong file. |
| `PrintImportTable()` | Phân tích bảng Import, hiển thị danh sách DLL và các hàm được import. |
| `RVAtoOffset()` | Hàm tiện ích chuyển đổi địa chỉ RVA sang offset thực trong file. |

---

## 🧠 Cách hoạt động
Chương trình:
1. Mở tệp PE bằng `CreateFileA` và ánh xạ vào bộ nhớ qua `MapViewOfFile`.  
2. Đọc và phân tích các header theo định dạng chuẩn PE.  
3. Hiển thị thông tin.  

---


