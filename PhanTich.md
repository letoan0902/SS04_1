# Phân Tích Lỗi - Bộ Sưu Tập Phim Của Tôi Ở Đâu?

## Nguyên nhân lỗi

Client nhận về `[Movie@3a1b2c3d, ...]` thay vì JSON vì **2 lý do**:

1. **`return movies.toString()`** — Gọi `toString()` mặc định của Object, trả về `ClassName@hashCode` thay vì nội dung field.
2. **Return type là `String`** — Spring bỏ qua Jackson serializer, trả thẳng chuỗi text cho client mà không chuyển đổi sang JSON.

## Cách sửa

| Lỗi                        | Sửa                               |
| -------------------------- | --------------------------------- |
| Return type `String`       | Đổi thành `List<Movie>`           |
| `return movies.toString()` | `return movies`                   |
| Thiếu getter               | Thêm getter cho tất cả field      |
| Thiếu `@RequestMapping`    | Thêm `@RequestMapping("/api/v1")` |

## Kết quả sau khi sửa

Gọi `GET /api/v1/movies` trả về JSON hợp lệ:

```json
[
  { "movieId": "M001", "title": "Inception", "genre": "Sci-Fi", "rating": 8.8 },
  { "movieId": "M002", "title": "Parasite", "genre": "Drama", "rating": 8.6 }
]
```
