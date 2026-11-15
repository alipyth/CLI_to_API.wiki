<div dir="rtl">

# راهنمای فارسی CLI → API

**cli2api** ابزارهای هوش مصنوعی خط فرمانِ روی سیستم شما (Claude Code، Codex، Gemini، Antigravity، OpenCode، Cline، Ollama و ...) را به یک **API سازگار با OpenAI** تبدیل می‌کند. یعنی هر اپلیکیشن، اسکریپت، ربات یا ابزاری که با OpenAI کار می‌کند، از این به بعد می‌تواند با CLI خودِ شما کار کند.

</div>

```text
Your app ──HTTP──▶ cli2api ──stdin──▶ claude -p / codex exec / gemini / agy / ...
         ◀─JSON/SSE─        ◀─stdout─
```

<div dir="rtl">

## فهرست

- [نصب](#نصب)
- [اولین درخواست](#اولین-درخواست)
- [نام مدل‌ها](#نام-مدلها)
- [دادن endpoint به اپ یا کاربران](#دادن-endpoint-به-اپ-یا-کاربران)
- [اضافه کردن CLI یا اسکریپت خودتان](#اضافه-کردن-cli-یا-اسکریپت-خودتان)
- [اجرای دائمی در پس‌زمینه](#اجرای-دائمی-در-پسزمینه)
- [داکر](#داکر)
- [امنیت](#امنیت)
- [رفع اشکال](#رفع-اشکال)
- [سؤالات رایج](#سؤالات-رایج)

---

## نصب

**پیش‌نیاز:** پایتون 3.10 یا بالاتر، و حداقل یک CLI که **نصب و لاگین** شده باشد.

> 💡 قبل از هر چیز، CLI را یک بار دستی در ترمینال اجرا کنید (مثلاً `claude`) و وارد حسابتان شوید. بیشتر مشکلات از همین‌جاست: CLI منتظر لاگین یا تأیید اولیه است.

### ساده‌ترین روش

</div>

```bash
git clone https://github.com/alipyth/CLI_to_API.git
cd CLI_to_API
```

<div dir="rtl">

- **ویندوز:** روی `start.bat` دابل‌کلیک کنید.
- **مک و لینوکس:** دستور `./start.sh` را اجرا کنید.

اسکریپت خودش محیط مجازی پایتون را می‌سازد، وابستگی‌ها را نصب می‌کند، CLIهای پیدا‌شده را نشان می‌دهد و سرور را روی `http://localhost:8787` اجرا می‌کند.

### با pip

</div>

```bash
pip install git+https://github.com/alipyth/CLI_to_API.git
cli2api detect     # چه CLIهایی پیدا شد؟
cli2api serve      # اجرای سرور
```

<div dir="rtl">

خروجی `detect` چیزی شبیه این است (✓ یعنی آماده استفاده):

</div>

```text
  PROVIDER     TYPE    STATUS         PATH / URL
✓ claude       cli     installed      ~/.local/bin/claude
✓ codex        cli     installed      /usr/local/bin/codex
✗ gemini       cli     not found      gemini
```

<div dir="rtl">

امتحان سریع بدون سرور:

</div>

```bash
cli2api ask -m claude "فقط بنویس: OK"
```

<div dir="rtl">

---

## اولین درخواست

بعد از `cli2api serve`:

- **Playground:** آدرس `http://localhost:8787/` را در مرورگر باز کنید، مدل را انتخاب کنید و پیام بفرستید.
- **مستندات تعاملی:** `http://localhost:8787/docs`

**با curl:**

</div>

```bash
curl http://localhost:8787/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "claude", "messages": [{"role": "user", "content": "سه سیاره نام ببر"}]}'
```

<div dir="rtl">

**با پایتون (SDK رسمی OpenAI):**

</div>

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8787/v1", api_key="کلید-شما")

r = client.chat.completions.create(
    model="claude",
    messages=[
        {"role": "system", "content": "کوتاه و فارسی جواب بده."},
        {"role": "user", "content": "پایتون چیست؟"},
    ],
)
print(r.choices[0].message.content)
```

<div dir="rtl">

**استریم (نمایش کلمه به کلمه):**

</div>

```python
for chunk in client.chat.completions.create(
    model="codex", stream=True,
    messages=[{"role": "user", "content": "یک داستان کوتاه بگو"}],
):
    print(chunk.choices[0].delta.content or "", end="", flush=True)
```

<div dir="rtl">

**خروجی JSON** (اشتباهات رایج مدل در JSON خودکار تعمیر می‌شود):

</div>

```python
import json
r = client.chat.completions.create(
    model="claude",
    response_format={"type": "json_object"},
    messages=[{"role": "user", "content": "نام و شهر را استخراج کن: «علی هستم از تبریز»"}],
)
print(json.loads(r.choices[0].message.content))
```

<div dir="rtl">

**endpoint ساده بدون فرمت OpenAI:**

</div>

```bash
curl http://localhost:8787/v1/run -H "Content-Type: application/json" \
  -d '{"model": "agy", "prompt": "خلاصه داستان رستم و سهراب در یک خط"}'
```

<div dir="rtl">

---

## نام مدل‌ها

| مقدار `model` | یعنی |
|---|---|
| `claude` | Claude Code با مدل پیش‌فرض خودش |
| `claude/haiku` ، `claude/opus` | Claude Code با مدل مشخص |
| `codex` ، `codex/gpt-5` | Codex CLI |
| `gemini` ، `gemini/gemini-2.5-flash` | Gemini CLI |
| `agy` | Antigravity CLI |
| `opencode/anthropic/claude-sonnet-4` | OpenCode (مدل به شکل provider/model) |
| `cline` ، `cursor` ، `copilot` ، `qwen` ، `kimi` | بقیه CLIها |
| `ollama/qwen2.5` | مدل محلی Ollama |
| خالی | `default_provider` یا اولین CLI نصب‌شده |

لیست کامل مدل‌های در دسترس: `GET /v1/models`

---

## دادن endpoint به اپ یا کاربران

این مهم‌ترین کاربرد پروژه است: **به اپلیکیشن خودتان، همکار یا دوستتان یک API بدهید که پشتش CLI شماست.**

> ⚠️ **قوانین سرویس‌دهنده را بخوانید.** خیلی از اشتراک‌ها (Claude، ChatGPT، Gemini و ...) فقط برای استفاده شخصی‌اند. به اشتراک گذاشتن، فروش مجدد یا ترافیک سنگین ممکن است خلاف قوانین باشد و حساب محدود شود. برای محصول واقعی با کاربران زیاد، از کلید API رسمی همان سرویس استفاده کنید.

</div>

```mermaid
flowchart TD
    S[چه کسی دسترسی می‌خواهد؟] --> A[فقط خودم روی همین سیستم]
    S --> B[دستگاه‌های شبکه خانه/شرکت]
    S --> C[افراد یا اپ‌ها در اینترنت]
    A --> A1[تنظیمات پیش‌فرض<br/>localhost:8787]
    B --> B1[host = 0.0.0.0<br/>+ کلید API]
    C --> C1[Tailscale برای گروه خصوصی<br/>cloudflared / ngrok برای سریع<br/>Caddy / nginx با دامنه]
```

<div dir="rtl">

### ۱. برای هر مصرف‌کننده یک کلید بسازید

</div>

```bash
python -c "import secrets; print('sk-' + secrets.token_urlsafe(32))"
```

```toml
# cli2api.toml
[server]
host = "0.0.0.0"
api_keys = ["sk-website-...", "sk-mobile-...", "sk-friend-..."]
max_concurrency = 3
timeout = 180
```

<div dir="rtl">

برای لغو دسترسی یک نفر، کلیدش را پاک و سرور را ری‌استارت کنید.

### ۲. نام مستعار برای اپ‌هایی که فقط مدل‌های OpenAI را می‌شناسند

</div>

```toml
[aliases]
"gpt-4o"      = "claude"
"gpt-4o-mini" = "claude/haiku"
```

<div dir="rtl">

### ۳. در دسترس قرار دادن

- **شبکه داخلی:** `cli2api serve --host 0.0.0.0` و آدرس `http://192.168.x.x:8787/v1`. در ویندوز پورت را در فایروال باز کنید.
- **اینترنت، سریع و بدون حساب:** `cloudflared tunnel --url http://localhost:8787`
- **گروه خصوصی:** با `tailscale serve --bg 8787` هیچ پورتی به اینترنت باز نمی‌شود.
- **دامنه و سرور:** پشت Caddy یا nginx (در nginx حتماً `proxy_buffering off` بگذارید تا استریم کار کند).

### ۴. اطلاعات را به کاربر بدهید

</div>

```text
Base URL : https://api.example.com/v1
API key  : sk-friend-...
Models   : claude, claude/haiku
```

<div dir="rtl">

کاربر این‌ها را در هر کلاینت سازگار با OpenAI وارد می‌کند (Open WebUI، LibreChat، n8n، LangChain، Continue و ...). جزئیات در صفحه [Integrations](Integrations) هست.

---

## اضافه کردن CLI یا اسکریپت خودتان

هر برنامه‌ای که **پرامپت را از stdin بخواند و جواب را در stdout چاپ کند** می‌تواند endpoint شود:

</div>

```python
# bots/my_bot.py
import sys
prompt = sys.stdin.read()
print("جواب ربات من به:", prompt)
```

```toml
[providers.mybot]
label = "ربات من"
command = ["python", "bots/my_bot.py"]
```

<div dir="rtl">

اگر برنامه پرامپت را به شکل آرگومان می‌خواهد:

</div>

```toml
[providers.aider]
command = ["aider", "--no-git", "--yes-always", "--message", "{prompt}"]
prompt_mode = "arg"
model_args = ["--model", "{model}"]
```

<div dir="rtl">

قوانین مهم: لاگ‌ها را در stderr بنویسید نه stdout، هرگز منتظر ورودی کیبورد نمانید، و در صورت خطا با کد غیرصفر خارج شوید. جزئیات کامل در [Adding a Custom CLI](Adding-a-Custom-CLI) هست.

---

## اجرای دائمی در پس‌زمینه

> 🔑 سرویس را با **کاربر خودتان** اجرا کنید، نه SYSTEM یا root. CLIها اطلاعات لاگین را از پوشه کاربری شما می‌خوانند.

- **ویندوز:** یک میان‌بر از `start.bat` در پوشه Startup بگذارید (`Win + R` و بعد `shell:startup`)، یا از Task Scheduler استفاده کنید.
- **لینوکس:** سرویس `systemd --user`.
- **مک:** `launchd`.

نمونه کامل هر سه در صفحه [Running as a Service](Running-as-a-Service) هست.

---

## داکر

داکر **اختیاری** است.

</div>

```bash
cp .env.example .env          # حتماً CLI2API_API_KEY را تنظیم کنید
docker compose up -d --build
```

<div dir="rtl">

CLIهای داخل کانتینر به لاگین نیاز دارند. یا پوشه‌های `~/.claude`، `~/.codex` و `~/.gemini` را مانت کنید (پیش‌فرض)، یا توکن‌ها را در `.env` بگذارید (مثلاً `CLAUDE_CODE_OAUTH_TOKEN` که با `claude setup-token` ساخته می‌شود). جزئیات در صفحه [Docker](Docker) هست.

---

## امنیت

- به‌صورت پیش‌فرض فقط روی `127.0.0.1` اجرا می‌شود.
- هر وقت از بیرون در دسترس است، **حتماً کلید API بگذارید** و از **HTTPS** استفاده کنید.
- CLIهایی مثل Claude Code، Codex و Cline «ایجنت» هستند و می‌توانند فایل بخوانند یا دستور اجرا کنند. هرگز فلگ‌هایی مثل `--yolo` یا `--dangerously-skip-permissions` را برای endpoint عمومی فعال نکنید.
- کلید را در کد فرانت‌اند نگذارید؛ از بک‌اند خودتان صدا بزنید.

صفحه کامل: [Security](Security)

---

## رفع اشکال

| خطا | علت و راه‌حل |
|---|---|
| `503 ... not installed or not on PATH` | `cli2api detect` را اجرا کنید؛ مسیر کامل برنامه را در `command` بنویسید. |
| `502 CLI exited with code 1` + کلمه login | CLI را دستی اجرا و لاگین کنید (با همان کاربری که سرور را اجرا می‌کند). |
| `model ... is not supported` (مثلاً در Codex) | مدل پیش‌فرض CLI برای اشتراک شما مجاز نیست؛ مدل دیگری بدهید، مثلاً `codex/gpt-5`، یا تنظیمات خود CLI را درست کنید. |
| `504 timed out` | CLI منتظر چیزی است (لاگین، تأیید، دانلود مدل در Ollama) یا جواب واقعاً طولانی است؛ `timeout` را بیشتر کنید. |
| `401` | هدر `Authorization: Bearer <key>` را درست بفرستید. |
| Kimi در ویندوز با خطای `termios` | این CLI روی ویندوز بومی کار نمی‌کند؛ از WSL استفاده کنید. |
| از دستگاه دیگر وصل نمی‌شود | با `--host 0.0.0.0` اجرا کنید و پورت 8787 را در فایروال باز کنید. |

صفحه کامل: [Troubleshooting](Troubleshooting)

---

## سؤالات رایج

**آیا کلید API سرویس‌ها لازم است؟**
خیر. CLIها با همان لاگین خودشان کار می‌کنند. cli2api فقط یک کلید اختیاری برای محافظت از endpoint خودش دارد.

**آیا مکالمه را به خاطر می‌سپارد؟**
مثل API اصلی OpenAI، هر درخواست مستقل است. تاریخچه را کلاینت در `messages` می‌فرستد و cli2api آن را به پرامپت تبدیل می‌کند.

**چرا اولین کلمه دیر می‌آید؟**
هر درخواست یک پروسه جدید CLI اجرا می‌کند؛ معمولاً ۲ تا ۱۰ ثانیه طول می‌کشد تا شروع شود.

**embedding، تصویر یا function calling پشتیبانی می‌شود؟**
فعلاً نه. فقط `chat/completions` (با استریم و JSON) و `models`.

**داده‌ای جمع‌آوری می‌کند؟**
خیر. هیچ تله‌متری‌ای ندارد.

صفحه کامل: [FAQ](FAQ)

</div>
