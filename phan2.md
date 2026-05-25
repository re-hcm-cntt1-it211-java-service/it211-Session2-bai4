PHẦN 2 - BÁO CÁO ĐỀ XUẤT 
1. Kiến trúc đề xuất
   Hệ thống	Đề xuất
   Core Banking Legacy	SOAP
   Microservices mới	REST
2. Lý do chiến lược 
   Core Banking dùng SOAP vì:
   cần độ an toàn cực cao
   cần WS-Security
   cần transaction consistency
   phù hợp enterprise standards
   Microservices dùng REST vì:
   cần scale nhanh
   hiệu suất cao
   dễ tích hợp frontend/mobile
   phát triển agile nhanh hơn
3. Khuyến nghị kiến trúc
   Hybrid Architecture

Công ty nên:

SOAP cho hệ thống lõi
REST cho hệ thống mới

thay vì cố ép toàn bộ dùng một công nghệ.

4. Có thể kết nối SOAP ↔ REST không?

Có.

Thường dùng:

API Gateway
Adapter Service
Integration Layer

Ví dụ:

Mobile App
↓ REST
Microservice
↓
Adapter
↓ SOAP
Core Banking
GLOSSARY
SOAP
Khái niệm	Ý nghĩa
SOAP	Protocol web service chuẩn XML
WSDL	Contract mô tả service
WS-Security	Chuẩn bảo mật SOAP
Envelope	Cấu trúc message SOAP
XML	Format dữ liệu chính
REST
Khái niệm	Ý nghĩa
REST	Kiến trúc web service
Resource	Tài nguyên API
Stateless	Không lưu session
JSON	Format dữ liệu phổ biến
HTTP Methods	GET, POST, PUT, DELETE
KẾT LUẬN
Bài toán	Công nghệ phù hợp
Banking transaction nghiêm ngặt	SOAP
Mobile/web scalable hiện đại	REST

Lựa chọn đúng không phải là:

SOAP vs REST ai mạnh hơn

mà là:

Công nghệ nào hợp đúng chiến trường hơn.

SOAP là “xe bọc thép ngân hàng” 
REST là “xe thể thao cloud-native”