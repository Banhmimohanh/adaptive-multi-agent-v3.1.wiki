# Kiểm chứng và Phát hành

Bài viết này mô tả quy trình kiểm chứng, thông tin bản phát hành và số liệu benchmark cho Adaptive Multi-Agent V3.1.

## Thông tin bản phát hành v3.1

- **Tên gói**: `adaptive-multi-agent-v3.1.zip` (hiện tại, ~22,987 bytes, 19 file)
- **Gói phiên bản trước**: `adaptive-multi-agent-v3.zip`, đính kèm để tham khảo ([Release v3.0](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/releases/tag/v3.0)).
- **GitHub Releases v3.1**: [https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/releases/tag/v3.1](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/releases/tag/v3.1)
- **GHCR (OCI)**: `oras pull ghcr.io/banhmimohanh/adaptive-multi-agent-v3.1:v3.1`
- **Website tài liệu**: [Adaptive Multi-Agent V3.1](https://banhmimohanh.github.io/adaptive-multi-agent-v3.1/).

V3.1 mở rộng module 15 với cách đề xuất mức suy luận trên thang 0–100, giữ nguyên tổng số 35 module.

## Kiểm chứng (Verification)

### Kiểm tra gói

Chạy từ gốc repo với Python 3.12+:

```bash
python scripts/validate_package.py
```

Kết quả kỳ vọng: xác minh cấu trúc, frontmatter, JSON và sự đồng nhất nội dung giữa nguồn skill và ZIP.

### Testsuite

```bash
python -m unittest discover -s tests
node --test plugin/score.test.mjs
```

Kết quả: CI đã thành công tại commit `7f41022` (chứa Node scorer). Test scorer V2/plugin đã vượt qua.

### 8 kiểm tra installer

Tám bài kiểm tra trình cài đặt đã chạy thành công trên Windows với Python 3.12.16. Chúng kiểm tra đường dẫn toàn cục và dự án, giữ nguyên thư mục đã có, từ chối ZIP hoặc đường dẫn không hợp lệ và dọn thư mục tạm khi lỗi.

## Số liệu benchmark (Benchmark)

Được đo từ máy Windows AMD64, Python 3.12.16, sử dụng ZIP V3.1 gốc (22,987 bytes, 19 file):

| Procedure | Median | P95 |
|---|---:|---:|
| Validate source and ZIP | 172.9 ms | 216.9 ms |
| Install vào dự án tạm | 633.7 ms | 798.3 ms |

*Lưu ý*: Các số liệu này đo thời gian CLI wall time (không bao gồm thời gọi model, lượng chi phí hoặc chất lượng phản hồi agent).

## Quy trình CI

Workflow [Validate package](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/actions/workflows/validate.yml) chạy khi có pull request hoặc cập nhật nhánh `main`. Nó:
- Kiểm tra cấu trúc gói và file SKILL.md
- Thử cài gói vào dự án tạm
- Test scorer adaptive reasoning effort
- Đảm bảo nội dung source khớp với ZIP phân phối

CI đã thành công tại [commit `7f41022`](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/commit/7f41022) (bao gồm [kiểm chứng bộ tính điểm Node](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/actions/runs/49767738024)) và tại [commit `3c8e609`](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/actions/runs/49770278348) sau khi hợp nhất runtime preview (PR #2). Bộ kiểm thử cục bộ gồm 8 bài kiểm tra trình cài đặt và 6 bài kiểm tra runtime; lần chạy xác minh cho kết quả 14/14 bài đạt.

## Bản đồ cập nhật

| Thành phần | Mô tả |
|---|---|
| `adaptive-multi-agent-v3.1.zip` | Gói cài đặt chính cho V3.1 (chứa 35 module + adaptive_reasoning) |
| `adaptive-multi-agent-v3.zip` | Gói V3.0, xem [Release v3.0](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/releases/tag/v3.0) |
| GHCR `v3.1` | Phân phối OCI versioned cho `oras pull` |
| GitHub Wiki | [Trang chính](Home) |
| Docs site | [https://banhmimohanh.github.io/adaptive-multi-agent-v3.1/](https://banhmimohanh.github.io/adaptive-multi-agent-v3.1/) |

## Kế hoạch phát hành

- **Phiên bản chính**: v3.1 (đang sử dụng, đã kiểm chứng 8 test installer, CI green); bản V3.0 được giữ tại [release v3.0](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/releases/tag/v3.0).
- **Hướng tiếp theo**: Xem [roadmap](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/blob/main/ROADMAP.md) để biết kế hoạch mở rộng ví dụ và kiểm thử.
- **Plugin V2**: Tùy chọn, thêm công cụ `adaptive_reasoning_effort`, test scorer vượt qua.
