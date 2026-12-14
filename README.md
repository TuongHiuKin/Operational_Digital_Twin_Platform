# Operational Digital Twin Platform

Đề bài 2: nền tảng bản sao số vận hành (operational digital twin) cho mạng lưới đường bộ và xe buýt VTHKCC TP.HCM. Nền tảng đồng bộ dữ liệu thời gian thực với độ trễ ≤ 15 giây.

**Trang GitHub Pages:** https://tuonghiukin.github.io/Operational_Digital_Twin_Platform/

## Nội dung hiện có (đợt 1: phân tích đề bài)

| Trang | Nội dung |
|---|---|
| [Tổng quan](index.html) | Tóm tắt đề bài, phạm vi, trạng thái hiện tại |
| [Phân tích đề bài](de-bai.html) | Bối cảnh, mục tiêu, phạm vi, tiêu chí đầu ra |
| [Khái niệm](khai-niem.html) | Digital twin, GTFS, GTFS-Realtime, map matching, SUMO/MATSim, Kafka/MQTT |
| [Kiến trúc gợi ý](kien-truc.html) | Luồng dữ liệu, vai trò từng khối, ngân sách độ trễ |
| [Điểm khó](thach-thuc.html) | GPS nhiễu, dữ liệu khó xin, độ trễ; liên kết nghiên cứu Byzantine/FL |
| [Câu hỏi về dữ liệu](du-lieu.html) | Các câu hỏi gửi thầy |
| [Lộ trình đọc](lo-trinh-doc.html) | GTFS → GTFS-Realtime → digital twin → Kafka → SUMO |

Trang là HTML tĩnh, không cần build. Pages được bật ở **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
