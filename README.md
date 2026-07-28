# Publisher Redirect Test

Trang tĩnh tối thiểu để deploy trên Vercel và kiểm tra rule:

> Redirect sang domain không thuộc registered site phải bị đánh dấu failed.

## Cấu trúc

- `index.html`: publisher page có nút quảng cáo trỏ tới `/ad-click`.
- `vercel.json`: trả về redirect tạm thời từ `/ad-click` sang domain ngoài.

Redirect chain sau khi deploy:

```text
https://<project-name>.vercel.app/ad-click
  -> HTTP 302/307
  -> https://example.org/offsite-test
```

## Thay URL đích

Mở `vercel.json` và thay đúng giá trị `destination`:

```json
"destination": "https://your-external-test-domain.example/landing-page"
```

Giữ URL đích được hard-code trong file. Không lấy URL từ query parameter.

Domain đích phải khác domain Vercel đã đăng ký cho publisher site. Nếu dùng
subdomain để test, subdomain đó cũng không được nằm trong danh sách domain được
phê duyệt.

## Deploy trên Vercel

1. Đưa ba file này vào root của repository.
2. Import repository vào Vercel.
3. Chọn Framework Preset là `Other`.
4. Không cần Build Command hoặc Output Directory.
5. Deploy, sau đó đăng ký URL `https://<project-name>.vercel.app` làm publisher
   site trong hệ thống cần test.
6. Mở trang và nhấn **Xem quảng cáo**.

Kết quả mong đợi: validation báo failed vì redirect chain đi từ registered
Vercel domain sang domain ngoài chưa được đăng ký.
