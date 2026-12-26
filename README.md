# Odoo 19 Community - bài thực hành nhóm (Docker + custom module)

## Chạy lần đầu
1. Cài Docker Desktop (Windows: dùng WSL 2), mở lên và chờ engine chạy.
2. Tạo file cấu hình từ mẫu (PowerShell; macOS/Linux dùng `cp` thay `Copy-Item`):

       Copy-Item .env.example .env
       Copy-Item config/odoo.conf.example config/odoo.conf

3. Mở `.env` và `config/odoo.conf`, thay hai mật khẩu REPLACE_... bằng hai chuỗi khác nhau (chữ và số).
   Phải làm xong bước 2, 3 rồi mới chạy bước 4.
4. Khởi động:

       docker compose config --quiet
       docker compose up -d
       docker compose ps

5. Mở http://localhost:8069, tạo database `odoo_lab` (Master Password = admin_passwd, Country = Vietnam, bỏ chọn Demo Data).

## Cài ứng dụng và module
- Trong Apps: Contacts, CRM, Sales, Purchase, Inventory, Invoicing, Project (tùy chọn Manufacturing, Employees).
- Bật developer mode, bấm Update Apps List, cài `Lab Equipment` và `Lab Sales Extension`.

## Kiểm thử tự động
Tạo database `odoo_test` (bỏ demo) rồi chạy:

    docker compose stop web
    docker compose run --rm web odoo -d odoo_test -i lab_equipment --test-enable --test-tags /lab_equipment --stop-after-init --no-http
    docker compose up -d web

## Lưu ý
- Không commit `.env`, `config/odoo.conf`, thư mục `backups/`.
- Không chạy `docker compose down -v` (xóa toàn bộ dữ liệu).

## Cấu hình (mỗi thành viên phải giải thích được)
| Thành phần | Ý nghĩa |
| --- | --- |
| service `db` | PostgreSQL 15, không mở cổng ra máy ngoài |
| service `web` | Odoo 19, chỉ mở tại 127.0.0.1:8069 |
| `db_data`, `odoo_data` | volume giữ database và file đính kèm |
| `./addons` | module tự viết, gắn vào `/mnt/extra-addons` |
| `config/odoo.conf` | master password, addons_path, workers |

## Đánh giá phần mềm (nhóm điền sau khi dùng thử)
| Tiêu chí | Nhận xét | Minh chứng (ảnh) |
| --- | --- | --- |
| Cài đặt, triển khai | | |
| Luồng mua hàng (mục 8.1) | | |
| Luồng bán hàng (mục 8.2) | | |
| Module Project | | |
| Phân quyền | | |
| Ưu điểm | | |
| Hạn chế | | |
