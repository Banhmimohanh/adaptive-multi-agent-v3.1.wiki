# Hướng dẫn vận hành

Bài hướng dẫn này mô tả cách sử dụng skill Adaptive Multi-Agent V3.1, bao gồm các chế độ hoạt động, mẫu prompt, giới hạn và khắc phục sự cố.

## Chế độ hoạt động

Skill hỗ trợ 5 chế độ, bạn chọn chế độ phù hợp khi gọi agent:

| Chế độ | Mô tả | Khi sử dụng |
|---|---|---|
| `QUICK` | Một việc nhỏ, rõ ràng, agent chính xử lý trực tiếp. | Nhiệm vụ đơn giản, không cần kiểm chứng phức tạp. |
| `STANDARD` | Nhóm nhỏ với phần việc và tiêu chí nghiệm thu rõ ràng. | Công việc hàng ngày, cần chia nhỏ và kiểm tra. |
| `DEEP` | Điều tra khó, độ rủi ro cao hoặc cần phản biện độc lập. | Phân tích sâu, cần kiểm chứng đa bước. |
| `SWARM` | Nhiều việc độc lập và OpenCode có thể chạy worker đồng thời. | Khi các phần việc có thể thực hiện song song. |
| `RECOVERY` | Tiếp tục từ mốc đã xác minh sau lỗi hoặc gián đoạn. | Khôi phục sau lỗi, giữ tiến độ đã làm. |

## Mẫu prompt (@adaptive-multi-agent)

```
> @adaptive-multi-agent Kiểm tra subagent và model hiện có. Hãy dùng STANDARD để khảo sát hai hướng độc lập cho tác vụ này, giữ nguyên model chính và ưu tiên worker miễn phí. Trước khi kết luận, đối chiếu từng phát hiện với mã nguồn hoặc kết quả kiểm thử.
```

Bạn có thể thay đổi chế độ và ưu tiên:

- **STANDARD**: chia việc và đặt tiêu chí kiểm chứng rõ ràng.
- **QUICK**: xử lý trực tiếp nếu việc rất nhỏ.
- **DEEP**: yêu cầu kiểm chứng độc lập cho nhiệm vụ rủi ro cao.
- **SWARM**: chạy song song nhiều agent nếu OpenCode hỗ trợ.

## Chọn mức suy luận (Adaptive Reasoning Effort - V3.1)

Mỗi yếu tố được chấm từ 0 đến 4. Skill tính điểm trên 100 theo công thức:

```
điểm = làm tròn(tổng(trọng số × mức đánh giá) / 4)
```

| Yếu tố | Trọng số |
|---|---:|
| Độ phức tạp | 30 |
| Độ bất định | 25 |
| Mức phụ thuộc | 15 |
| Hậu quả nếu sai | 20 |
| Độ khó kiểm chứng | 10 |

**Ví dụ**: Mức `3/2/1/2/2` cho năm yếu tố tương ứng khoảng **54 điểm**, đề xuất `medium`.

Chỉ áp dụng nếu host và model có tham số tương ứng; nếu thiếu hỗ trợ, giữ mức đang có.

## Giới hạn và khắc phục sự cố

- **Skill không được tìm thấy**: Kiểm tra đường dẫn, tránh lồng thư mục cùng tên, xem [tài liệu OpenCode skill](https://opencode.ai/docs/skills).
- **Python 3.12+**: Cần cho các công cụ cài đặt và kiểm tra của repo.
- **Plugin tùy chọn**: [Công cụ đề xuất mức suy luận](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/tree/main/plugin) có kiểm thử bộ tính điểm. Khả năng nạp plugin phụ thuộc bản OpenCode đang chạy.
- **Cài riêng dự án**: Dùng `--project PATH` với trình cài đặt, hoặc chép thư mục vào `.opencode/skills/` của dự án.
- **Troubleshooting**:
  - Nếu installer báo lỗi đường dẫn, dùng absolute path trên Windows.
  - Nếu CI thất bại, chạy `python scripts/validate_package.py` để kiểm tra gói.
  - Nếu scorer plugin báo kết quả lạ, đảm bảo ratings là số nguyên 0-4.

## Tham khảo nhanh

- Repo: [https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1)
- Release v3.1: [https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/releases/tag/v3.1](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/releases/tag/v3.1)
- Website tài liệu: [Adaptive Multi-Agent V3.1](https://banhmimohanh.github.io/adaptive-multi-agent-v3.1/)
- Demo: `python examples/demo.py`
- Benchmark: `python scripts/benchmark_package.py --runs 15`

[Về trang Wiki](Home) · [Kiểm chứng và phát hành](Verification-and-Releases)
