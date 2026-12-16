# Cài đặt

Dự án **Adaptive Multi-Agent V3.1** là một skill OpenCode V2 điều phối nhiều AI agent. Có hai phương thức cài đặt: sử dụng trình cài đặt tự động hoặc cài thủ công.

## Cài đặt tự động

Từ gốc bản clone của repo, với Python 3.12 trở lên, chạy một lệnh:

```bash
python scripts/install_skill.py
```

Thêm `--project PATH` để cài vào dự án cụ thể (thư mục `.opencode/skills`). Trình cài đặt sẽ giữ nguyên skill nếu thư mục đích đã tồn tại.

```bash
python scripts/install_skill.py --project /đường/dẫn/dự-án
```

Sau khi cài, thử nghiệm với demo:

```bash
python examples/demo.py
```

## Cài đặt thủ công

1. **Tải ZIP**: Tải [adaptive-multi-agent-v3.1.zip](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/releases/download/v3.1/adaptive-multi-agent-v3.1.zip) hoặc lấy thư mục `adaptive-multi-agent/` từ repo.

2. **Sao chép thư mục**:

| Phạm vi | Đường dẫn sau khi chép |
|---|---|
| Riêng dự án | `<project>/.opencode/skills/adaptive-multi-agent/SKILL.md` |
| Toàn cục (config) | `~/.config/opencode/skills/adaptive-multi-agent/SKILL.md` |
| Toàn cục (XDG) | `$XDG_CONFIG_HOME/opencode/skills/adaptive-multi-agent/SKILL.md` |

Trên Windows, `~` là thư mục người dùng (`%USERPROFILE%`). Đặt skill trên máy chạy OpenCode server.

3. **Mở dự án và dùng prompt**:

```
> @adaptive-multi-agent Kiểm tra subagent và model hiện có. Hãy dùng STANDARD để khảo sát hai hướng độc lập cho tác vụ này, giữ nguyên model chính và ưu tiên worker miễn phí. Trước khi kết luận, đối chiếu từng phát hiện với mã nguồn hoặc kết quả kiểm thử.
```

Nếu OpenCode không nhận thấy skill, kiểm tra đúng đường dẫn, tránh lồng thêm thư mục cùng tên, và xem [tài liệu OpenCode về skill](https://opencode.ai/docs/skills).

## Phân phối

- **GitHub Releases v3.1**: [https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/releases/tag/v3.1](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/releases/tag/v3.1) — chứa tệp `adaptive-multi-agent-v3.1.zip` (hiện tại); gói `adaptive-multi-agent-v3.zip` cũng có trong [Release v3.0](https://github.com/Banhmimohanh/adaptive-multi-agent-v3.1/releases/tag/v3.0).

- **GHCR (OCI)**: `oras pull ghcr.io/banhmimohanh/adaptive-multi-agent-v3.1:v3.1`

- **Website tài liệu**: [Adaptive Multi-Agent V3.1](https://banhmimohanh.github.io/adaptive-multi-agent-v3.1/).

## Kiểm tra cài đặt

```bash
python scripts/validate_package.py
```

Lệnh trên xác minh nội dung nguồn và ZIP. Chạy `python -m unittest discover -s tests` để kiểm tra trình cài đặt.

[Về trang Wiki](Home) · [Hướng dẫn vận hành](Operating-Guide)
