# Chạy local server trước
python -m http.server 5500

# Sau đó chạy ngrok
ngrok http 5500

# Nếu dùng VS Code Live Server thì mở bằng port 5500 và chạy:
# ngrok http 5500