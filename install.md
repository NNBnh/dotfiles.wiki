# TODO

## 1. Chuẩn bị

- Phần mềm:
  - Ventoy để tạo USB khởi động.
  - Manjaro ISO là phần mềm cái hệ điều hành.
- Phần cứng:
  - 1 USB (có dung lượng lớn hơn hoặc bằng 4GB).
  - 1 Máy tính:
    - 1GB of RAM.
    - 13GB of ổ cứng.

> LƯU Ý: hãy backup dữ liệu trong cả máy tính lẫn USB trong tường hợp cài đặt bị lỗi.

## 2. Tạo bootable USB (USB khởi động)
USB khởi động là một chiếc USB có chức năng nạp thông tin khi máy chạy khởi động máy tính. Nó thường được nạp hệ điều hành có môi trường nhỏ.

Có rất nhiều phần mềm để tạo ra một USB khởi động (vd: Rufus) nhưng ta sẽ chọn Ventoy vì nó có thể Boot được nhiều hệ điều hành trong một USB và vẫn làm USB giữ được khả năng lưu trữ files cá nhân.

### 2.1. Ventoy

Vào đường link: https://github.com/ventoy/Ventoy/releases

![1]()

Nhấn vào tải `ventoy-VER-windows.zip` trong đấy `VER` là mã phiên bản mới nhất của ventoy. vào thời điểm hiện tại nó là `1.0.50`. Sau khi tải về xong ta giải nén:

![2](https://user-images.githubusercontent.com/43980777/131068977-7b286fbe-6a15-44b7-9a51-c66137074730.PNG)

Nhấn `Extract`:

![3](https://user-images.githubusercontent.com/43980777/131068982-cb607372-631b-4bf3-96a5-81d041b93cbf.PNG)

Đi vào trong thư mục đã được giải nén rồi chạy `Ventoy2Disk.exe`:

![4](https://user-images.githubusercontent.com/43980777/131068984-1b0bb93e-32bc-4024-afd3-6632449cfd3f.PNG)

Cắm USB vào và chọn USB trong phần Device:

![5](https://user-images.githubusercontent.com/43980777/131068985-322e0ccc-7782-4df8-adfa-26ca88020fbc.PNG)

Ở đây họ hỏi 2 lần răng mình muốn format USB không vì nếu làm vậy tất cả dữ liệu trong USB sẽ bị mất, ta trả lời `Yes` cả hai:

![6](https://user-images.githubusercontent.com/43980777/131068986-6e6ed0fa-1237-4424-ae5c-3c2ff4c8d504.PNG)

![7](https://user-images.githubusercontent.com/43980777/131068987-d1f5794f-09e9-4223-8fb4-5e7773a387bf.PNG)

Giờ ta đã có một USB tên là `Ventoy`:

![8](https://user-images.githubusercontent.com/43980777/131068988-944dae39-cbea-4b66-afa8-50bd683f58ec.PNG)

![9](https://user-images.githubusercontent.com/43980777/131068990-65f6daae-b8bd-41d8-bde1-c03d0cb5426d.PNG)

Ta có thể đổi tên nó:

![10](https://user-images.githubusercontent.com/43980777/131068993-d2c1bd31-7217-498b-b615-d47a1967df55.PNG)

### 2.2. Manjaro ISO

Vào đường link: https://manjaro.org/download

Manjaro có rất nhiều DE (môi trường giao diện), ta chọn KDE vì nó rất dễ để cá nhân hóa và cũng khá là quen thuộc với Windows:

![11](https://user-images.githubusercontent.com/43980777/131068995-79d8e3c8-6939-42b2-9ae8-9cd79fff9f44.png)

Sau đó ta nhấn `Download`:

![12](https://user-images.githubusercontent.com/43980777/131068998-d63d9cbc-d850-4ba5-9889-88b16ea7cf4a.png)

rồi nhấn `Great, take me to Download`:

![13](https://user-images.githubusercontent.com/43980777/131069001-82fc94f1-99d5-4357-8991-a1748aa65cc4.png)

Cuối cùng chuyển file ISO đấy vào USB:

![14](https://user-images.githubusercontent.com/43980777/131069003-acec9b1f-169c-447f-b2c3-f394a24b4b8b.PNG)

## 3. Cài đặt hệ điều hành
### 3.1. Boot máy tính bằng USB
Cắm USB vào máy rồi bật máy tính lên.

Nhấn liên tục vào nút F12 để vào menu khởi chạy (tùy vào từng dòng máy nút này có thể là từ F7 đến F12).

Chọn USB bằng nút mũi tên trên bàn phím rồi nhấn Enter để chọn.

Khi đã khởi động vào Ventoy, chọn `manjaro.iso`.

Nhấn `Boot with open source drivers`.

Đợi một lúc để máy chạy một số thủ tục trên terminal...

Ở đây ta có thể sử dụng linux luôn rồi nhưng ta muốn cài đặt nó luôn vào máy. Để làm vậy,
kết nối Wifi rồi nhấn vào nút `Launch installer` để bắt đầu quá trình cài đặt.

### 3.2. Quá trình cài đặt:
Chọn múi giờ và loại bàn phím phù hợp với người dùng.

Cài đặt ổ cứng:
  - Ta sẽ thay thế một mảng trong ổ cứng, chọn Replace a partition.
  - Nhờ việc phân chia ổ cứng lúc trước mà giờ ta chỉ cần chọn mảng chứa 62GB.

Cài đặt người dùng:
  - Điền tên của người dùng (dạng đầy đủ và dạng đơn giản để máy tính có thể hiểu).
  - Đặt tên cho máy tính.
  - Cuối cùng là đặt mật khẩu cho người dùng (tích vào ô vuông thứ hai để sử dụng mật khẩu đấy cho quản lí cả hệ thông luôn).

Và thế là xong, hãy xem lại thông kê tổng kết xem ta có sai sót ở đâu không.

Chạy cài đặt, đợi máy cài đặt hoàn thiện rồi khởi động lại máy.

## 4. Sử dụng hệ điều hành
Đây là một số phần mềm ta có thể chạy:
- Firefox.
- GIMP.
- SuperB ST (một terminal do em thiết kế).
- Python.
- Neofetch
- Unimatrix
- Vim (Kakoune)
- Figlet + No-more-secret