## 1. kéo đám code mới về:
```
git pull 
```

## 2. biên dịch ra file exe và đóng gói:
```
dotnet publish
```

ứng dụng sẽ được publier ra `bin/Debug/netcoreapp3.0/publish`

nếu muốn em có thể copy thư mục `publish` ra bất cứ đâu trên máy và đổi tên nó đi.

## 3. chỉnh sửa config 

a) sửa file `nghe.dll.config`, đổi giá trị của `ViberAuthToken` thành giá trị anh gửi em trong facebook chat
(đừng đưa cho ai cái key này và đừng push nó lên github)

b) em có thể sửa `SCREENSHOT_FOLDER` (chỗ để chụp ảnh màn hình, mặc định là thư mục ứng dụng)

c) hay `RollingFile.pathFormat` (chỗ để file log, mặc định là thư mục `./logs` trong ứng dụng)

## 4. Config "Windows Task Scheduler"

Tạo task để nó chạy "nghe.exe" mỗi 5 phút như anh hướng dẫn