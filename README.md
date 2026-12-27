# AutoBadge

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Voice Gateway](https://img.shields.io/badge/Discord%20Voice%20Gateway-v8%20%2F%20v9-5865F2?logo=discord&logoColor=white)](https://discord.com/developers/docs/topics/voice-connections)
[![DAVE E2EE](https://img.shields.io/badge/DAVE%20E2EE-MLS%20Enabled-22C55E)](#tính-năng)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

**Tiếng Việt** | [English](README.en.md)

Bộ công cụ Python chạy nền (headless) hỗ trợ cày huy hiệu hoạt động trên Discord — **Game Time**, **Game Variety** và **Go Live Streaming** — tích hợp đầy đủ Discord Gateway, Voice/Stream RTC (`v8`/`v9`), mã hóa đầu cuối DAVE E2EE và tự động phát media bằng FFmpeg.

---

## Tính năng

| Module | File | Huy hiệu hỗ trợ | Cơ chế hoạt động | Mức độ rủi ro |
| :--- | :--- | :--- | :--- | :---: |
| **Game Telemetry** | [`games.py`](games.py) | Game Time & Game Variety | Gửi dữ liệu hoạt động game theo lô qua `/science` của Discord, hỗ trợ lấy chữ ký file thực thi trên Windows | ![Games Risk](assets/risk_games.svg) |
| **Live Streamer** | [`stream.py`](stream.py) | Streaming Hours | Kết nối Gateway + Voice + Stream RTC riêng (`v8`/`v9`), tự dò UDP & mã hóa DAVE MLS E2EE, phát trực tiếp video H.264 + âm thanh Opus | ![Stream Risk](assets/risk_stream.svg) |

### Điểm nổi bật
- **Hỗ trợ Voice Gateway v8 & v9** — Tự động thương lượng `/?v=8` (tự fallback sang `v=9` / `v=7` nếu gặp HTTP `404`), theo dõi `seq_ack` trên cả JSON và binary frame 2-byte big-endian, gửi heartbeat chuẩn giao thức mới.
- **FFmpeg chạy ngay không cần cấu hình** — Ưu tiên `ffmpeg` có sẵn trong `PATH`, và tự động dùng binary đi kèm từ `imageio-ffmpeg` (hỗ trợ sẵn `libx264` & `libopus`) nếu máy chưa cài FFmpeg.
- **Mã hóa đầu cuối DAVE E2EE** — Tích hợp sẵn phiên MLS và mã hóa khung hình media (`dave.py` + `cryptography`).
- **Hỗ trợ Acc phụ xem stream (Alt Viewer)** — Tùy chọn thêm token acc phụ để tự động tham gia/xem stream (Opcode 20 `STREAM_WATCH`), đảm bảo luôn có người xem.

---

## Cài đặt nhanh

### Yêu cầu
- **Python 3.10+**
- **pip**

### Các bước cài đặt

```bash
git clone https://github.com/siloneedsleep/autobadge.git
cd autobadge
pip install -r requirements.txt
```

> **Lưu ý:** `imageio-ffmpeg` đã có sẵn trong `requirements.txt`, nên bạn không cần tự tải FFmpeg hay chỉnh biến môi trường `PATH`.

---

## Hướng dẫn sử dụng

### 1. Cày giờ Live Stream (`stream.py`)

```bash
python stream.py
```

Các tùy chọn trong menu:
1. **Start Live Stream** — Vào voice channel, tạo phiên Go Live (Opcode 18), kết nối `stream_rtc` và phát lặp `assets/video.mp4`.
2. **Inspect Discord Profile & Badges** — Kiểm tra thông tin tài khoản và danh sách huy hiệu hiện có.
3. **Configure Alt Viewer Token** — Cấu hình token acc phụ để tự động vào xem stream.
4. **Refresh Auth** — Làm mới token & cookie.
5. **Reset Main / Alt Token** — Xóa hoặc thay đổi token lưu cục bộ trong `session.json`.

> **Điều kiện bắt buộc để Discord tính giờ stream:**
> 1. **Phải có ít nhất 1 người xem trong voice channel** (dùng acc phụ ở mục `3` hoặc rủ bạn vào ngồi cùng). Stream một mình trong phòng trống sẽ **không** được tính giờ.
> 2. **Bật tùy chọn cá nhân hóa** trong Discord: `Cài đặt người dùng (⚙) → Dữ liệu & Quyền riêng tư → Sử dụng dữ liệu để cá nhân hóa trải nghiệm Discord của tôi` = **BẬT**.

### 2. Cày giờ & số lượng Game (`games.py`)

```bash
python games.py
```

Các tùy chọn trong menu:
1. **Claim Games** — Ghi nhận thời gian chơi trên danh mục game được Discord nhận diện.
2. **Inspect Discord Profile & Badges** — Xem huy hiệu hiện có trên hồ sơ.
3. **Refresh Credentials & Cookie** — Cập nhật lại thông tin xác thực.
4. **Configure Executable Fingerprint** — Cấu hình thông tin file thực thi Discord cục bộ (Windows).

---

## Cấu trúc thư mục

```text
autobadge/
├── stream.py            # Gateway + Voice/Stream RTC (v8/v9) + DAVE E2EE + FFmpeg pump
├── games.py             # Công cụ cày Game Time & Game Variety
├── requirements.txt     # Thư viện Python (cryptography, dave.py, imageio-ffmpeg)
├── README.md            # Tài liệu hướng dẫn (Tiếng Việt)
├── README.en.md         # Documentation (English)
├── assets/
│   ├── video.mp4        # Video mẫu phát lặp cho Go Live
│   ├── risk_games.svg   # Huy hiệu mức độ rủi ro cho games.py
│   └── risk_stream.svg  # Huy hiệu mức độ rủi ro cho stream.py
├── .github/workflows/
│   └── scorecard.yml    # Quy trình kiểm tra bảo mật OpenSSF Scorecard
├── .gitignore           # Bỏ qua session.json, __pycache__ và file nhạy cảm
└── LICENSE              # Giấy phép GNU GPL v3.0
```

> **Bảo mật:** Thông tin đăng nhập cục bộ được lưu trong `session.json` và đã được chặn bởi `.gitignore`. Tuyệt đối không chia sẻ hoặc đẩy `session.json` / token Discord lên mạng.

---

## Xử lý lỗi thường gặp

| Lỗi | Nguyên nhân & Cách khắc phục |
| :--- | :--- |
| `ws connect failed: handshake rejected: HTTP/1.1 404 Not Found` | Do server Voice/Stream RTC đã ngừng hỗ trợ `v=7`. Đã được sửa sẵn bằng cơ chế tự động thử `v=8` → `v=9` → `v=7` và parse endpoint bằng `urlsplit`. |
| `failed to start ffmpeg pump: [WinError 2]` | Máy chưa có `ffmpeg` trong `PATH`. Chạy lại `pip install -r requirements.txt` để cài `imageio-ffmpeg` (`stream.py` sẽ tự nhận diện). |
| Giờ stream không tăng | Đảm bảo có ít nhất 1 người/acc phụ trong voice channel và đã **BẬT** mục cá nhân hóa trong phần Dữ liệu & Quyền riêng tư của Discord. |

---

## Miễn trừ trách nhiệm

Dự án này chỉ phục vụ mục đích **học tập và nghiên cứu**. Việc tự động hóa tài khoản người dùng (self-bot) hoặc giả lập dữ liệu client vi phạm [Điều khoản dịch vụ của Discord](https://discord.com/terms) và có thể dẫn đến cảnh cáo, hạn chế hoặc khóa tài khoản. Bạn tự chịu trách nhiệm khi sử dụng.
