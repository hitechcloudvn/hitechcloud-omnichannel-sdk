<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud Omnichannel SDK: Facebook, Instagram, Zalo, TikTok and website chat through one REST API"></p>

# HiTechCloud Omnichannel SDK

**English** · [Tiếng Việt](README.vi.md)

SDKs for the HiTechCloud Omnichannel API in Node.js, Python, PHP, Go and Java. Your team or your software reads and answers conversations, tags them, assigns agents and creates orders without a separate integration per network. You need an access token and at least one connected channel; the sandbox lets you test first.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechcloud-omnichannel-sdk-en.pptx), [PDF](docs/presentation/hitechcloud-omnichannel-sdk-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What you can work with: Channels; Conversations and messages; Customers; Orders; 11 webhook events; Statistics"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Customer writes → Webhook arrives → Your app decides → Reply is sent"></p>

## API at a glance

[![CI](https://github.com/hitechcloudvn/hitechcloud-omnichannel-sdk/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hitechcloud-omnichannel-sdk/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

| Item | Value |
|---|---|
| Production host | `https://omni.hitechcloud.vn` |
| Sandbox host | `https://omni-sandbox.hitechcloud.vn` |
| Base path | `/v1` |
| Authentication | Bearer access token |
| Identifiers | ULID (`chn_…`, `cnv_…`, `msg_…`, `cus_…`, `ord_…`) |
| Response | Envelope `{ status, data, meta }` |
| Webhook | HMAC-SHA256 via the `X-HTC-Signature` header |

## Resource groups

`channels` · `conversations` · `messages` · `media` · `customers` · `tags` · `users` · `orders` · `webhooks` · `widget` · `stats` · `sandbox` · `account`.

## Install

The packages are not on npm, PyPI, Packagist or Maven Central yet, so the short commands you may find in older pages do not work. Install from this repository:

| Language | How |
|---|---|
| Python 3.8+ | `pip install "hitechcloud-omnichannel @ git+https://github.com/hitechcloudvn/hitechcloud-omnichannel-sdk@v1.0.0#subdirectory=sdk/python"` |
| Go 1.21+ | `go get github.com/hitechcloudvn/hitechcloud-omnichannel-sdk/sdk/go@v1.0.0` |
| Node.js 18+ | clone, then `cd sdk/nodejs && npm install && npm run build`, and `npm install /path/to/sdk/nodejs` in your project (`@hitechcloudvn/omnichannel-sdk`) |
| PHP 8.0+ | `composer config repositories.hitechcloud path /path/to/sdk/php && composer require "hitechcloudvn/omnichannel-sdk:*@dev"` |
| Java 11+ | `mvn install` in `sdk/java`, then use `vn.hitechcloud:omnichannel-sdk:1.0.0` |

## Quick start

### Node.js / TypeScript
```ts
import { Omnichannel } from "@hitechcloudvn/omnichannel-sdk";

const omni = new Omnichannel({ accessToken: process.env.OMNI_ACCESS_TOKEN! });
const channels = await omni.channels.list({ platform: "facebook" });
await omni.messages.sendText("cnv_01HZABCDEF", "Hello!");
```

### Python
```python
from hitechcloud_omnichannel import Omnichannel

omni = Omnichannel(access_token="YOUR_ACCESS_TOKEN")
omni.channels.list(platform="facebook")
omni.messages.send_text("cnv_01HZABCDEF", "Hello!")
```

### PHP
```php
$omni = new HiTechCloud\Omnichannel\Client(getenv('OMNI_ACCESS_TOKEN'));
$omni->messages()->sendText('cnv_01HZABCDEF', 'Hello!');
```

### Go
```go
c := omnichannel.NewClient(omnichannel.WithAccessToken(os.Getenv("OMNI_ACCESS_TOKEN")))
c.Messages.SendText("cnv_01HZABCDEF", "Hello!", "")
```

### Java
```java
OmnichannelClient omni = new OmnichannelClient(System.getenv("OMNI_ACCESS_TOKEN"));
omni.messages().sendText("cnv_01HZABCDEF", "Hello!", null);
```

## Webhooks

Every webhook request carries an `X-HTC-Signature` header: the HMAC-SHA256 of the request body, signed with your `signing_secret`. Each SDK ships a ready-made verification helper:

```ts
import { verifySignature } from "@hitechcloudvn/omnichannel-sdk";
if (!verifySignature(rawBody, req.header("X-HTC-Signature"), SIGNING_SECRET)) { /* 400 */ }
```

```python
from hitechcloud_omnichannel import verify_signature
verify_signature(raw_body, request.headers["X-HTC-Signature"], signing_secret)
```

Events: `message.created`, `message.updated`, `conversation.created`, `conversation.updated`, `order.created`, `order.updated`, `channel.connected`, `channel.disconnected`, `post.created`, `post.updated`, `subscription.updated`.

## Documentation

- [Getting started](docs/getting-started.md)
- [Authentication](docs/authentication.md)
- [API reference](docs/api-reference.md)
- [Error handling](docs/error-handling.md)
- [Pagination and rate limits](docs/rate-limiting.md)
- [OpenAPI specification](openapi.json)

## MCP server

[`mcp/`](mcp/README.md) holds a Node.js server that gives an AI assistant a small set of tools for this API. It runs on your machine with your own credentials.

## Development

```bash
(cd sdk/python && pip install -e ".[dev]" && pytest -q)
(cd sdk/nodejs && npm install && npm run build)
(cd sdk/go && go vet ./... && go test ./...)
```

CI also validates `openapi.json` and checks the PHP and Java SDKs.

## License

MIT, see [LICENSE](LICENSE). © HiTechCloud Vietnam

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
