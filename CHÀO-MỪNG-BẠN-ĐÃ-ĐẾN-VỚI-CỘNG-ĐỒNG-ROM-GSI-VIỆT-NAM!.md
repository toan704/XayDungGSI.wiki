### Bài Ghim Chính Thức
### 1. Giới Thiệu
ROM GSI là loại ROM có khả năng dùng chung, thực ra là chỉ một file system duy nhất (ROM thông thường sẽ kèm theo boot, vendor...).
```
Cùng là bản ROM đó các máy để có thể flash được (Thông thường phải theo từng mã)
```
Vì đây là bản ROM quốc dân nên sẽ flash được trên máy này nhưng không được trên máy kia là chuyện bình thường, ổn định hay không còn tuỳ thuộc vào vendor trên máy của bạn vì vậy phải test mới biết được.

- Định dạng rom: <.img> (Khác với ROM bình thường <.zip> nên cách flash cũng khác)

- Nếu bạn đang bắt tay vào flash ROM thì nên chọn ROM AOSP đa phần đều tương thích tốt trên các máy

### 2.Quá trình flash được ROM GSI

-Check Treble

-UnlockBootloader

-Cách Flash ROM

-Fix lỗi ROM ( Nếu gặp )

### Check Hỗ Trợ Treble:

-Để kiểm tra để biết máy của bạn có hỗ trợ flash dòng ROM GSI hay không

-Giúp bạn lựa chọn ROM A hay AB

Cách Check:

http://gg.gg/checkgsi

### Unlockbootloader

Bước này rất quan trọng

-Khi đã unlockbootloader thì bạn có toàn quyền để vọc điện thoại

Cách Unlock:

http://gg.gg/gsiunlock

### Flash ROM tùy ý

Cách Flash ROM:

http://gg.gg/flashgsi

### Nguồn Tải ROM GSI
Nguồn được cập nhật thường xuyên:
https://docs.google.com/document/d/106UruZWw6LJd180X4qoXQ1EDsDjJBkDvdWPTsqYmA1s/edit
AOSP (Nên chọn ROM này vì tương thích khá tốt)

 http://gg.gg/aosprom

1. https://github.com/phhusson/treble_experimentations/wiki/Generic-System-Image-%28GSI%29-list

2. https://t.me/TrebleExperience

3. https://t.me/ProjectTreble_Updates

4. https://t.me/esgsi

5. https://t.me/expresslukegsi

6. https://mirrors.lolinet.com/firmware/gsi/

### Fix lỗi ROM Thủ Công

http://gg.gg/fixgsi

Fix lỗi không đăng nhập được CHplay GSI
Tải về:
https://drive.google.com/file/d/1QPNaz1412I3r6uc0AoespszWNglJzaTx/view?usp=drivesdk
B1
Vào đường dẫn:
system/product/priv-app 
B2
Tạo folder đặt tên cho nó là: GSM
B3
Coppy apk vừa tải vào
B4
Cấp quyền 644
B5
Reboot

### Fix Lỗi ROM Tự động

Flash:TWRP

1.Fix Tìm Thiết Bị MIUI GSI
https://drive.google.com/file/d/1OA4pIzFq3Ttzw6HxExcRn14MLYUqsrtw/view?usp=drivesdk

2. Fix Volte

Flash TWRP

https://drive.google.com/file/d/1CAtZBSnuy67i3d3JDZbRtmX5eoOtCnot/view?usp=drivesdk

### Tối Ưu 

- Cử chỉ vuốt mượt hơn ( flash TWRP )

https://bom.to/IQFe8O

- Hướng Dẫn Flash ROM arm64 AB cho máy arm64 Aonly :

Flash qua twrp (flash trước khi flash ROM)

https://drive.google.com/…/1EnTAQHpjHNpO0jy92n9TrBvln…/view…

### Kinh nghiệm vặt

•	Lựa chọn ROM

- Muốn dùng ổn định thì nên flash ở TWRP (qua fastboot thì vẫn được nhưng mình từng gặp phải khi lúc flash qua fastboot thì bị lỗi+Lag hơn hẳn khả năng cao ảnh hưởng từ việc Cáp+Command trên Window )

- Mẹo chọn ROM: Các bạn chú ý về các Log ROM nó sẽ hiển thị từ máy nào, bạn hãy chọn thiết bị có tỉ lệ màn hình hù hợp và không bị khuyết tật, vì nó ảnh hưởng khá nhiều đến Framework trên máy,mà Framework nó đảm nhận toàn bộ việc máy bạn có boot lên hay không.
Một vài thủ thuật chọn ROM GSI mà bạn nên biết.
- Ưu tiên ROM thuần
- Ưu tiên ROM Build thẳng ra GSI thay vì Port từ các ROM OEM hay Custom của máy khác 
Phân biệt ROM build thẳng và ROM Port 
Đơn giản ROM Port nó sẽ log cho chúng ta biết được port từ máy nào như hình ảnh
- Đa phần ROM Port đều Port cho thiết bị ARM 64, còn thiết bị khác thì KHÔNG HỖ TRỢ
- Lỗi: ROM PORT sẽ nhiều lỗi và khó lên hơn
Ví dụ: Cùng 1 bản ROM OneUI nhưng được Port từ thiết bị galaxy A50 lúc flash sẽ gặp lỗi khác với galaxy a70
Kết luận:
- ROM build sẽ ngon hơn.
- ROM Port thì đa dạng để trải nghiệm hơn nhưng gặp nhiều vấn đề phiền phức.
- Việc lựa chọn ở đây nó nhằm vào mục đích khác nhau
* ROM Port ở đây là được Port từ ROM <.zip> sang <.img> (.zip: dành cho thiết bị cụ thể, .img: nhiều thiết bị)


### CÁCH PORT ROM GSI (Video Chi Tiết)

https://youtu.be/rRSf-d-NZdU

### Tham Gia Group Tái Chế System ở Telegram để tìm hiểu sâu hơn về ROM:

https://t.me/systempublictaiche

### Kênh Youtube Hướng Dẫn Flash ROM - Fix Lỗi:

https://www.youtube.com/channel/UCp-a_8f9Zn6yqb_7W-LS-Gw
