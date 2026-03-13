# Hướng Dẫn Cấu Hình Môi Trường Python

## Yêu Cầu Trước Khi Bắt Đầu

- Hệ điều hành: **Linux / macOS**
- Có quyền **sudo**

---

## Phần 1: Cài Đặt pyenv (Nếu Chưa Có)

> Bỏ qua phần này nếu bạn đã cài pyenv. Kiểm tra bằng lệnh: `pyenv --version`

### Bước 1.1: Cài đặt các thư viện phụ thuộc

```bash
sudo apt update
sudo apt install -y make build-essential libssl-dev zlib1g-dev \
  libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
  libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev \
  libffi-dev liblzma-dev
```

---

### Bước 1.2: Cài đặt pyenv

```bash
curl https://pyenv.run | bash
```

---

### Bước 1.3: Cấu hình biến môi trường

```bash
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(pyenv init -)"' >> ~/.bashrc
source ~/.bashrc
```

> Nếu bạn dùng **zsh**, thay `~/.bashrc` thành `~/.zshrc`.

---

### Bước 1.4: Cài đặt Python 3.9.7 qua pyenv

```bash
pyenv install 3.9.7
```

> Quá trình này có thể mất vài phút tùy tốc độ mạng và máy.

---

## Phần 2: Cấu Hình Môi Trường Dự Án

## Các Bước Thực Hiện

### Bước 1: Thiết lập phiên bản Python local

```bash
pyenv local 3.9.7
```

> Lệnh này tạo file `.python-version` trong thư mục hiện tại, chỉ định dự án sử dụng Python **3.9.7**.

---

### Bước 2: Tạo môi trường ảo (Virtual Environment)

```bash
python -m venv <tên_môi_trường>
```

> Thay `<tên_môi_trường>` bằng tên bạn muốn đặt, ví dụ: `venv`, `.venv`, `env`.

**Ví dụ:**
```bash
python -m venv venv
```

---

### Bước 3: Kích hoạt môi trường ảo

```bash
source <tên_môi_trường>/bin/activate
```

**Ví dụ:**
```bash
source venv/bin/activate
```

> Sau khi kích hoạt thành công, terminal sẽ hiển thị tên môi trường ở đầu dòng lệnh, ví dụ: `(venv) user@machine:~$`

---

### Bước 4: Nâng cấp pip

```bash
python -m pip install --upgrade pip
```

> Đảm bảo bạn đang dùng phiên bản **pip** mới nhất trước khi cài các thư viện.

---

### Bước 5: Cài đặt các thư viện từ requirements.txt

```bash
pip install -r requirements.txt
```

> Lệnh này cài đặt toàn bộ các thư viện được liệt kê trong file `requirements.txt`.

---

## Tổng Hợp Lệnh (Chạy Tuần Tự)

**Cài pyenv (chỉ chạy lần đầu):**
```bash
sudo apt update
sudo apt install -y make build-essential libssl-dev zlib1g-dev \
  libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
  libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev \
  libffi-dev liblzma-dev

curl https://pyenv.run | bash

echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(pyenv init -)"' >> ~/.bashrc
source ~/.bashrc

pyenv install 3.9.7
```

**Cấu hình dự án:**
```bash
pyenv local 3.9.7
python -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

---

## Tắt Môi Trường Ảo

Khi làm việc xong, tắt môi trường ảo bằng lệnh:

```bash
deactivate
```

---

## Lưu Ý

| Vấn đề | Giải pháp |
|--------|-----------|
| `pyenv: command not found` | Thực hiện lại Phần 1 để cài pyenv |
| `pyenv install` bị lỗi thiếu thư viện | Chạy lại Bước 1.1 để cài đủ dependencies |
| `python 3.9.7 not installed` | Chạy `pyenv install 3.9.7` trước |
| `requirements.txt not found` | Kiểm tra lại đường dẫn file hoặc tạo file mới |
| Lỗi quyền khi activate | Chạy `chmod +x venv/bin/activate` rồi thử lại |
