# DevKit QuickUtil

Bộ công cụ lập trình viên **1 file duy nhất**, chạy **100% offline** — không thư viện, không CDN, không gọi mạng, không theo dõi.

## Tính năng
| Tab | Chức năng |
|---|---|
| Convert | Dài / Khối lượng / Nhiệt độ / Dung tích / Trọng lượng / Áp suất / Năng lượng / Tốc độ / Thời gian / Data (binary + decimal) |
| Code | JSON formatter/minifier, Base64 encode/decode, URL encode/decode, HTML escape, UUID, slug |
| Crypto | SHA-256 / SHA-1 / SHA-512 / MD5 (Web Crypto API) |
| Net | Phân tích IPv4/CIDR: network, broadcast, wildcard, số host khả dụng |
| JWT | Decode header + payload + signature, cảnh báo alg=none, hạn expired (không verify chữ ký) |
| Time | Epoch ↔ ngày giờ, ISO 8601, chênh lệch 2 mốc, timezone offset |

## Cách chạy
```bash
# Cách 1: mở trực tiếp
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows

# Cách 2: static server
python3 -m http.server 8080
# -> http://localhost:8080
```

## Demo đang sống
https://devkit-quickutil.pages.dev

## Giấy phép
MIT — dùng tự do, thương mại hóa đều được.
