# Awesome Open WebUI Stack

[English](README.md) | **Tiếng Việt**

Thư viện cộng đồng giúp bạn tìm tools, functions, pipes, integrations và stack tham khảo cho Open WebUI.

**[Mở catalog](https://newnol.github.io/awesome-openwebui-stack/)** | **[Bắt đầu từ đây](START-HERE.vi.md)** | **[Đọc trên GitHub](catalog/README.md)**

## Chọn đúng tiện ích

Tìm theo nhu cầu, lọc theo loại và bằng chứng, so sánh tối đa ba mục, rồi đọc hướng dẫn từ tác giả gốc. Mỗi mục nêu phụ thuộc, giới hạn tương thích, rủi ro và ngày kiểm tra nguồn.

**Đã xem nguồn không có nghĩa là đã chạy thử hay kiểm toán bảo mật.** Các mục chưa có implementation được giữ lại kèm cảnh báo và ẩn mặc định. Repo này không phải cửa hàng cài đặt tự động.

## Công cụ nghiên cứu và định dạng

- [arXiv Search](catalog/tools.md#arxiv-search) — tìm paper theo chủ đề.
- [Markdown Normalizer](catalog/functions.md#markdown-normalizer) — sửa Markdown, LaTeX và Mermaid.

## Tiện ích từ Open WebUI Community

- [YouTube Transcript](catalog/tools.md#youtube-transcript) — lấy phụ đề video.
- [Document Generator](catalog/tools.md#document-generator) — tạo tài liệu Office.
- [Diagram Generator](catalog/tools.md#diagram-generator) — vẽ kiến trúc cloud, cần cô lập thực thi code.
- [Auto Router Model](catalog/pipes.md#auto-router-model) — tự động chọn model.
- [Hướng dẫn nhà cung cấp API](catalog/learning-resources.md#community-additions-welcome) — tham khảo dịch vụ miễn phí hoặc chi phí thấp.

Các mục này dẫn tới bài đăng gốc; chưa được kiểm thử end-to-end.

## Kết nối coding agent

Bạn có thể tham khảo [hướng dẫn kết nối Open Terminal với các coding agent](docs/open-terminal-agents.md) như Codex, Claude Code, Gemini CLI và Pi. Đây là tài liệu kiểm tra từ nguồn upstream; repo chưa thử nghiệm end-to-end và việc chạy shell cần giới hạn quyền.

## Đóng góp

Bạn có thể gửi biểu mẫu issue mà không cần sửa mã. Khi gửi PR, sửa `data/catalog.json` và chạy `node scripts/catalog.mjs` để sinh lại catalog và các trang phân loại. Xem [CONTRIBUTING.md](CONTRIBUTING.md) và [tài liệu bảo trì](docs/catalog-maintenance.md).

## Xem trên máy

```bash
python3 -m http.server 8000
```

Mở `http://localhost:8000`. Giao diện catalog và metadata hiện bằng tiếng Anh; hướng dẫn nhập môn có bản tiếng Việt.

## Phạm vi và giấy phép

Repo dùng [MIT](LICENSE). Từng dự án, model và dịch vụ được dẫn có giấy phép hoặc điều khoản riêng. Đây là dự án cộng đồng, không đại diện cho Open WebUI.
