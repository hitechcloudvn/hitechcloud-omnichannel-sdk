<p align="center"><img src="images/banner-en.png" alt="HiTechCloud Omnichannel SDK"></p>

# HiTechCloud Omnichannel SDK: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Facebook, Instagram, Zalo, TikTok and website chat through one REST API.

Download: [PowerPoint](hitechcloud-omnichannel-sdk-en.pptx) · [PDF](hitechcloud-omnichannel-sdk-en.pdf)

## One integration instead of five

| Before | With this project |
| --- | --- |
| Each network has its own API, token and message format | One client and one message format for all channels |
| You poll every network for new messages | One webhook brings message, order and channel events |
| Webhook content is trusted without a check | verifySignature compares X-HTC-Signature |

## What you can work with

<img src="images/features-en.png" alt="Channels; Conversations and messages; Customers; Orders; 11 webhook events; Statistics">

## The way of a message

<img src="images/flow-en.png" alt="Customer writes → Webhook arrives → Your app decides → Reply is sent">

## One folder per language

| Part | What it does |
| --- | --- |
| Node.js / TypeScript | sdk/nodejs, Node.js 18 or newer |
| Python | sdk/python, Python 3.8 or newer |
| PHP | sdk/php, PHP 8.0 or newer |
| Go | sdk/go, Go 1.21 or newer |
| Java | sdk/java, Java 11 or newer |
| mcp, openapi.json | MCP server for AI assistants and the API specification |

## First message in the sandbox

1. Create an access token and connect a channel
2. Install the SDK from this repository
3. List channels, then send a text to a test conversation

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

## Good to know

- **Not on public registries yet.** Install from the git tag or build from source; the README lists the command for each language
- **Platform rules still apply.** Each network limits when and what a business may send to a user
- **Identifiers are ULIDs.** chn_, cnv_, msg_, cus_ and ord_ prefixes tell you the type

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-omnichannel-sdk-en.pdf)
