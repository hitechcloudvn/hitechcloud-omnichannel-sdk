<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="SDK HiTechCloud Omnichannel: Facebook, Instagram, Zalo, TikTok và chat website qua một REST API"></p>

# SDK HiTechCloud Omnichannel

[English](README.md) · **Tiếng Việt**

Bộ SDK cho HiTechCloud Omnichannel API bằng Node.js, Python, PHP, Go và Java. Nhân viên hoặc phần mềm của bạn đọc và trả lời hội thoại, gắn nhãn, phân công và tạo đơn mà không phải tích hợp riêng từng mạng xã hội. Bạn cần access token và ít nhất một kênh đã kết nối; có sandbox để thử trước.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hitechcloud-omnichannel-sdk-vi.pptx), [PDF](docs/presentation/hitechcloud-omnichannel-sdk-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Bạn thao tác được với: Kênh; Hội thoại và tin nhắn; Khách hàng; Đơn hàng; 11 sự kiện webhook; Thống kê"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Khách nhắn tin → Webhook tới → Ứng dụng quyết định → Gửi trả lời"></p>

## Tổng quan API

[![CI](https://github.com/hitechcloudvn/hitechcloud-omnichannel-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hitechcloud-omnichannel-sdk/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

| Hạng mục | Giá trị |
|---|---|
| Host Production | `https://omni.hitechcloud.vn` |
| Host Sandbox | `https://omni-sandbox.hitechcloud.vn` |
| Base path | `/v1` |
| Xác thực | Bearer access token |
| Định danh | ULID (`chn_…`, `cnv_…`, `msg_…`, `cus_…`, `ord_…`) |
| Phản hồi | Envelope `{ status, data, meta }` |
| Webhook | HMAC-SHA256 qua header `X-HTC-Signature` |

## Nhóm tài nguyên

`channels` · `conversations` · `messages` · `media` · `customers` · `tags` · `users` · `orders` · `webhooks` · `widget` · `stats` · `sandbox` · `account`.

## Cài đặt

Các gói chưa có trên npm, PyPI, Packagist hay Maven Central nên các lệnh cài ngắn trong tài liệu cũ chưa chạy được. Hãy cài từ kho mã này:

| Ngôn ngữ | Cách cài |
|---|---|
| Python 3.8+ | `pip install "hitechcloud-omnichannel @ git+https://github.com/hitechcloudvn/hitechcloud-omnichannel-sdk@v1.0.0#subdirectory=sdk/python"` |
| Go 1.21+ | `go get github.com/hitechcloudvn/hitechcloud-omnichannel-sdk/sdk/go@v1.0.0` |
| Node.js 18+ | clone kho mã, chạy `cd sdk/nodejs && npm install && npm run build`, rồi `npm install /đường/dẫn/sdk/nodejs` trong dự án của bạn (`@hitechcloudvn/omnichannel-sdk`) |
| PHP 8.0+ | `composer config repositories.hitechcloud path /path/to/sdk/php && composer require "hitechcloudvn/omnichannel-sdk:*@dev"` |
| Java 11+ | `mvn install` trong `sdk/java`, rồi dùng `vn.hitechcloud:omnichannel-sdk:1.0.0` |

## Bắt đầu nhanh

### Node.js / TypeScript
```ts
import { Omnichannel } from "@hitechcloudvn/omnichannel-sdk";

const omni = new Omnichannel({ accessToken: process.env.OMNI_ACCESS_TOKEN! });
const channels = await omni.channels.list({ platform: "facebook" });
await omni.messages.sendText("cnv_01HZABCDEF", "Chào anh/chị!");
```

### Python
```python
from hitechcloud_omnichannel import Omnichannel

omni = Omnichannel(access_token="YOUR_ACCESS_TOKEN")
omni.channels.list(platform="facebook")
omni.messages.send_text("cnv_01HZABCDEF", "Chào anh/chị!")
```

### PHP
```php
$omni = new HiTechCloud\Omnichannel\Client(getenv('OMNI_ACCESS_TOKEN'));
$omni->messages()->sendText('cnv_01HZABCDEF', 'Chào anh/chị!');
```

### Go
```go
c := omnichannel.NewClient(omnichannel.WithAccessToken(os.Getenv("OMNI_ACCESS_TOKEN")))
c.Messages.SendText("cnv_01HZABCDEF", "Chào anh/chị!", "")
```

### Java
```java
OmnichannelClient omni = new OmnichannelClient(System.getenv("OMNI_ACCESS_TOKEN"));
omni.messages().sendText("cnv_01HZABCDEF", "Chào anh/chị!", null);
```

## Webhook

Mọi request webhook mang header `X-HTC-Signature` là HMAC-SHA256 của thân request, ký bằng `signing_secret`. Mỗi SDK có hàm xác minh sẵn:

```ts
import { verifySignature } from "@hitechcloudvn/omnichannel-sdk";
if (!verifySignature(rawBody, req.header("X-HTC-Signature"), SIGNING_SECRET)) { /* 400 */ }
```

```python
from hitechcloud_omnichannel import verify_signature
verify_signature(raw_body, request.headers["X-HTC-Signature"], signing_secret)
```

Sự kiện: `message.created`, `message.updated`, `conversation.created`, `conversation.updated`, `order.created`, `order.updated`, `channel.connected`, `channel.disconnected`, `post.created`, `post.updated`, `subscription.updated`.

## Tài liệu

- [Bắt đầu nhanh](docs/getting-started.vi.md)
- [Xác thực](docs/authentication.vi.md)
- [Tham chiếu API](docs/api-reference.vi.md)
- [Xử lý lỗi](docs/error-handling.vi.md)
- [Phân trang và giới hạn tần suất](docs/rate-limiting.vi.md)
- [Đặc tả OpenAPI](openapi.json)

## Máy chủ MCP

[`mcp/`](mcp/README.vi.md) là máy chủ Node.js cung cấp cho trợ lý AI một số công cụ gọi API này. Máy chủ chạy trên máy bạn, bằng thông tin xác thực của bạn.

## Phát triển

```bash
(cd sdk/python && pip install -e ".[dev]" && pytest -q)
(cd sdk/nodejs && npm install && npm run build)
(cd sdk/go && go vet ./... && go test ./...)
```

CI còn kiểm tra `openapi.json` và các SDK PHP, Java.

## Giấy phép

MIT, xem [LICENSE](LICENSE). © HiTechCloud Vietnam

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.vi.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.vi.md)
