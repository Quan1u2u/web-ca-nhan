# Website cá nhân · Phạm Lê Minh Quân

Trang tĩnh (HTML/CSS/JS thuần), không cần build.

## Cấu trúc
- `index.html`: toàn bộ trang
- `img/`, `img/t/`: ảnh WebP gốc (tối đa 1400px) và ảnh thu nhỏ (600px)
- `favicon.svg`, `apple-touch-icon.png`, `og.jpg` (ảnh xem trước khi chia sẻ), `404.html`, `robots.txt`, `sitemap.xml`
- `_headers`: header bảo mật và cache (Cloudflare Pages)
- `wrangler.jsonc`, `.assetsignore`: dùng khi deploy bằng Wrangler / Workers

## Deploy lên Cloudflare Pages (kết nối GitHub)
1. Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git.
2. Chọn repo `web-ca-nhan`, nhánh `main`.
3. Framework preset: **None**. Build command: để trống. Build output directory: `/` (hoặc để trống).
4. Save and Deploy. Mỗi lần push lên `main` sẽ tự deploy lại.

## Deploy bằng dòng lệnh
```bash
npx wrangler pages deploy . --project-name web-ca-nhan
```

## Tên miền riêng
Pages project → Custom domains → Set up a custom domain.
