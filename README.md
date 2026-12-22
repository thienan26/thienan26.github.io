# Blog của Thiên An

Blog tĩnh lặng chạy trên GitHub Pages. Không cần cài đặt gì.

## Viết bài mới (dễ nhất)
1. Mở `https://thienan26.github.io/viet-bai/` (trang này không hiện trong menu).
2. Viết tiêu đề và nội dung, bấm **Xem trước** để xem bài hiển thị ra sao.
3. Bấm **Đăng bài**. GitHub mở ra với bài đã điền sẵn, bấm **Commit changes**.
4. Khoảng 1–2 phút sau bài có trên blog.

## Sửa hoặc xoá bài
Trên trang Viết bài, mục **Bài đã đăng**: bấm **Sửa** hoặc **Xoá**.

## Viết trực tiếp trên GitHub
Mỗi bài là một file trong thư mục `_posts`, tên dạng `2026-12-22-ten-bai.md`:

```
---
title: "Tiêu đề bài"
date: 2026-12-22 21:00:00 +0700
description: "Một câu tóm tắt (không bắt buộc)"
---

Nội dung bài. Mỗi đoạn cách nhau một dòng trống.
```

Cách định dạng: `**đậm**`, `*nghiêng*`, `## Tiêu đề nhỏ`, `> trích dẫn`, `- danh sách`, `[chữ](https://link)`, `---` (ngắt đoạn).

## Đổi tên blog, câu chào, màu sắc
- Tên blog, câu chào, mô tả: sửa file `_config.yml`.
- Trang giới thiệu: sửa file `gioi-thieu.md`.
- Màu và font: sửa phần `:root` ở đầu file `assets/css/style.css`.
