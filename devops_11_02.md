# Nginx Reverse Proxy - Frontend & Backend

## Mục tiêu

Cấu hình Nginx làm Reverse Proxy để phục vụ Frontend React và Backend API Gateway trên cùng một domain thông qua port 80.

## Kiến trúc hệ thống

- Nginx: Port 80
- Frontend React: Port 3000
- Backend API Gateway: Port 8080

## Cấu hình định tuyến

- Các request bắt đầu bằng `/api/` được chuyển tiếp đến `http://localhost:8080`.
- Các request còn lại được chuyển tiếp đến `http://localhost:3000`.

## Giải thích X-Forwarded-For

Khi sử dụng Reverse Proxy, Backend nhận kết nối trực tiếp từ Nginx thay vì client. Do đó, địa chỉ IP kết nối mà Backend nhìn thấy là địa chỉ IP của Nginx (127.0.0.1 khi sử dụng IPv4 localhost).

Header X-Forwarded-For giúp chuyển tiếp thông tin địa chỉ IP của client qua các proxy trung gian, phục vụ việc ghi log, rate limiting và giám sát bảo mật.

Backend cần cấu hình trusted proxy để sử dụng thông tin này một cách an toàn.

## Triển khai

1. Sao chép cấu hình Nginx vào `/etc/nginx/sites-available/default`.
2. Kiểm tra cấu hình bằng `sudo nginx -t`.
3. Áp dụng cấu hình bằng `sudo systemctl reload nginx`.

## Kiểm thử

- Frontend: `curl -i http://localhost/`
- Backend: `curl -i http://localhost/api/products`

## Kết luận

Nginx giúp phân luồng request giữa Frontend và Backend trên cùng một domain, đồng thời chuyển tiếp các header quan trọng để Backend có thể xác định thông tin của client.
