<p align="center"><img src="images/banner-vi.png" alt="SDK HiTechCloud Omnichannel"></p>

# Showcase: SDK HiTechCloud Omnichannel

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Facebook, Instagram, Zalo, TikTok và chat website qua một REST API.

Tải về: [PowerPoint](hitechcloud-omnichannel-sdk-vi.pptx) · [PDF](hitechcloud-omnichannel-sdk-vi.pdf)

## Một lần tích hợp thay cho năm

| Trước đây | Với dự án này |
| --- | --- |
| Mỗi mạng một API, token và định dạng tin riêng | Một client, một định dạng tin cho mọi kênh |
| Phải hỏi liên tục từng mạng xem có tin mới | Một webhook báo sự kiện tin nhắn, đơn hàng và kênh |
| Tin nội dung webhook mà không kiểm | verifySignature đối chiếu X-HTC-Signature |

## Bạn thao tác được với

<img src="images/features-vi.png" alt="Kênh; Hội thoại và tin nhắn; Khách hàng; Đơn hàng; 11 sự kiện webhook; Thống kê">

## Đường đi của một tin nhắn

<img src="images/flow-vi.png" alt="Khách nhắn tin → Webhook tới → Ứng dụng quyết định → Gửi trả lời">

## Mỗi ngôn ngữ một thư mục

| Thành phần | Nhiệm vụ |
| --- | --- |
| Node.js / TypeScript | sdk/nodejs, Node.js 18 trở lên |
| Python | sdk/python, Python 3.8 trở lên |
| PHP | sdk/php, PHP 8.0 trở lên |
| Go | sdk/go, Go 1.21 trở lên |
| Java | sdk/java, Java 11 trở lên |
| mcp, openapi.json | Máy chủ MCP cho trợ lý AI và đặc tả API |

## Tin nhắn đầu tiên trên sandbox

1. Tạo access token và kết nối một kênh
2. Cài SDK từ kho mã này
3. Lấy danh sách kênh rồi gửi tin vào hội thoại thử

```bash
R=https://github.com/hitechcloudvn/hitechcloud-omnichannel-sdk
git clone $R omni && pip install ./omni/sdk/python
export OMNI_ACCESS_TOKEN=...
python3 - <<'PY'
import os
from hitechcloud_omnichannel import Omnichannel
omni = Omnichannel(access_token=os.environ["OMNI_ACCESS_TOKEN"])
print(omni.channels.list(platform="facebook"))
omni.messages.send_text("cnv_01HZABCDEF", "Hello!")
PY
```

## Điều cần biết

- **Chưa có trên registry công khai.** Cài từ git tag hoặc build từ mã nguồn; README ghi lệnh cho từng ngôn ngữ
- **Vẫn theo luật của từng mạng.** Mỗi nền tảng có quy định riêng về thời điểm và nội dung được gửi cho người dùng
- **Mã định danh là ULID.** Tiền tố chn_, cnv_, msg_, cus_, ord_ cho biết loại dữ liệu

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-omnichannel-sdk-vi.pdf)
