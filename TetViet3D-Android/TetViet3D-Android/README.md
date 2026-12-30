# Tết Việt 3D - Android WebView

## Cách build ra file APK tự động (không cần cài Android Studio)
1. Giải nén thư mục này.
2. Copy file `index.html` của dự án **Tết Việt 3D** đè vào `app/src/main/assets/index.html`.
3. Tạo 1 repository mới trên GitHub và push toàn bộ thư mục này lên nhánh `main` (lưu ý đẩy cả thư mục `.github/workflows/build.yml`).
4. Vào tab **Actions** trên GitHub -> đợi workflow **Build Debug APK** chạy xong (khoảng 1-2 phút).
5. Bấm vào **TetViet3D-debug** ở mục **Artifacts** để tải file `.zip` chứa `app-debug.apk` về điện thoại cài chơi!
