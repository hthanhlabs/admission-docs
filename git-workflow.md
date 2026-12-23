# Git workflow

## Branch

- `main`: luôn deploy được, được bảo vệ.
- `feature/<mô-tả>`, `fix/<mô-tả>`: nhánh ngắn hạn.

## Commit (Conventional Commits)

`feat: add program quota API`, `fix: ...`, `test: ...`, `docs: ...`, `ci: ...`, `chore: ...`

## Pull Request

Bảo vệ `main`: bắt buộc PR và CI pass, số approve là 0 (dự án một người).

Checklist tự review:

- [ ] Có test cho logic mới
- [ ] Input được validate, lỗi được xử lý
- [ ] Log không chứa secret hoặc dữ liệu nhạy cảm
- [ ] Migration tương thích ngược
- [ ] Tài liệu được cập nhật
