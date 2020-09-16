CHÀO MỪNG BẠN ĐÃ ĐẾN VỚI CỘNG ĐỒNG ROM GSI VIỆT NAM!

BÀI GHIM

TÌM HIỂU MỌI THỨ VỀ ROM

Bài Ghim Chính Thức Cộng Đồng ROM GSI Việt Nam

ROM GSI là gì ?

-ROM GSI là loại ROM có khả năng dùng chung

Ví dụ: cùng 1 bản ROM nhưng có rất nhiều thiết bị dùng được.

Vì đây là bản ROM quốc dân nên sẽ flash được trên máy này nhưng không được trên máy kia là chuyện bình thường, ổn định hay không còn tuỳ thuộc vào vendor trên máy của bạn vì vậy phải test mới biết được!

•	Nếu bạn đang bắt tay vào flash ROM thì nên chọn ROM AOSP đa phần đều tương thích tốt trên các máy

Sơ lược ngắn gọn quá trình flash được ROM GSI

-Check Treble

-UnlockBootloader

-Cách Flash ROM

-Fix lỗi ROM ( Nếu gặp )

•	Lựa chọn ROM

- Muốn dùng ổn định thì nên flash ở TWRP (qua fastboot thì vẫn được nhưng mình từng gặp phải khi lúc flash qua fastboot thì bị lỗi+Lag hơn hẳn khả năng cao ảnh hưởng từ việc Cáp+Command trên Window )

- Mẹo chọn ROM: Các bạn chú ý về các Log ROM nó sẽ hiển thị từ máy nào, bạn hãy chọn thiết bị có tỉ lệ màn hình hù hợp và không bị khuyết tật, vì nó ảnh hưởng khá nhiều đến Framework trên máy,mà Framework nó đảm nhận toàn bộ việc máy bạn có boot lên hay không.

•	Check Hỗ Trợ Treble:

-Để kiểm tra để biết máy của bạn có hỗ trợ flash dòng ROM GSI hay không

-Giúp bạn lựa chọn ROM A hay AB

Cách Check:

https://docs.google.com/document/d/17jiqu9hRzKAtcPRxDvJtWT3ulEaoUEnEgfPUKtZftFQ/edit?usp=sharing

•	Unlockbootloader

Bước này rất quan trọng

-Khi đã unlockbootloader thì bạn có toàn quyền để vọc điện thoại

Cách Unlock:

https://docs.google.com/document/d/15DjLb2yfquS_BuQsGKT9ARcrDPnOalsiahYpoXOo30g/edit?usp=drivesdk

•	Flash ROM tùy ý

Cách Flash ROM:

https://docs.google.com/document/d/1iqV3IfBS0rCsK1rQCYPE2YWElzf4_sPXVfDN5efIvzM/edit?usp=drivesdk

•	Nguồn Tải ROM GSI

Tổng Hợp Các Nguồn Tải ROM GSI

ROM AOSP: Nên chọn ROM này vì tương thích khá tốt

Link: https://github.com/phhusson/treble_experimentations/releases

1. https://github.com/phhusson/treble_experimentations/wiki/Generic-System-Image-%28GSI%29-list

2. https://t.me/TrebleExperience

3. https://t.me/ProjectTreble_Updates

4. https://t.me/esgsi

5. https://t.me/expresslukegsi

6. https://mirrors.lolinet.com/firmware/gsi/

•	Fix lỗi ROM

Lỗi gặp phải:

- Camera

- Vân tay

- Độ sáng yếu

- Nháy màn hình khi bật tự động

- Icon pin lẹm ra ngoài

- Mi cloud

- Đèn flash

-  m thanh méo...

- Không setup được

Cách Fix:

1. Camera: các bạn có thể dùng Camera này, cách tốt nhất bạn nên dùng camera ngoài

2. Vân tay chủ yếu bị trên Live, còn máy khác thì không, vẫn tay trong màn rất khó fix vì: ROM được Port vị trí sau hoặc ở trước bị lệch.

###Tải terminal trên Chplay > cấp quyền root

3. Độ sáng yếu:

setprop persist.sys.qcom-brightness 4095

4.Nháy màn hình:

Sử dụng mt manager 2 để sửa đổi /system/framework/framework-res.apk, chỉnh sửa resource.arsc

config_screenBrightnessSettingDefault:100

config_screenBrightnessSettingMaximum:255

config_screenBrightnessSettingMinimum:10

5.Icon bị lẹm:

- su

- settings put secure sysui_rounded_content_padding 10

6.Fix đòi Mi account

system / build.prop

ro.product.model = xxx

ro.product.brand = xxx

ro.product.device = xxx

ro.product.manufacturer = xxx

XXX: bạn lấy từ buld.prop của máy bạn ra đối chiếu.

- system / priv-app / FindDevice > Xóa FindDevice.apk + đường dẫn OAT nếu có

7. m thanh méo:

vendor/lib/soundfx/libvolumelistener.so

Xóa libvolumelistener.so

8. Giảm delay+Tối ưu

-System/Build.prop

persist.sys.NV_FPSLIMIT=60

windowsmgr.max_events_per_sec=150

ro.min_pointer_dur=8

ro.max.fling_velocity=12000

ro.min.fling_velocity=8000

persist.sys.scrollingcache=3

debug.sf.hw=1

logcat.live=disable

wifi.supplicant_scan_interval=600

settingsave_battery=50%

ram_free=50%

boost_system_ram=50%

boost_internet_system=10x

faster_internet_system=10x

faster_battery_charger=2x

faster_internet_system_3G=2x

system_smooth_lcd =100%

faster_system_multitasking=2x

power_saving_battery_system=50%

kill_app_system=70%

enable_kill_ads_system=100%

auto_released_memory_ram=200

mbpowerfull_boost_system=80%

powerfull_boos_internet=80%

powerfull_boost_memory_ram_free=80%

powerfull_boost_gpu_system=80%

powerful_faster_charger=80%

ro.FOREGROUND_APP_ADJ=0

ro.VISIBLE_APP_ADJ=1

ro.SECONDARY_SERVER_ADJ=2

ro.BACKUP_APP_ADJ=2

ro.HOME_APP_ADJ=-17

ro.HIDDEN_APP_MIN_ADJ=7

ro.CONTENT_PROVIDER_ADJ=14

ro.EMPTY_APP_ADJ=15

[HASHTAG] #‎persist[/HASHTAG].sys.purgeable_assets=1

persist.service.pcsync.enable=0

persist.service.lgospd.enable=0

ro.config.low_ram.mod=true

persist.sys.purgeable_assets=1

com.qc.hardware=true

debug.composition.type=gpu

debug.egl.hw=1

debug.egl.profiler=1

debug.enabletr=true

debug.gralloc.enable_fb_ubwc=1

debug.overlayui.enable=1

debug.performance.tuning=1

debug.qc.hardware=true

debug.qctwa.preservebuf=1

debug.qctwa.statusbar=1

debug.sf.hw=1

debug.sf.latch_unsignaled=1

dev.pm.dyn_samplingrate=1

hw3d.force=1

hwui.disable_vsync=true

hwui.render_dirty_regions=false

ro.config.enable.hw_accel=true

ro.fb.mode=1

ro.product.gpu.driver=1

ro.sf.compbypass.enable=0

9.Đèn flash

-system/etc/ device_features > thêm vào code

<!-- Support Android Flashlight Controller -->

<bool name="support_android_flashlight">true</bool>

10.Không setup được

Vào đường dẫn system/priv-app hoặc system/product/priv-app

Thay Folder SetupWizard của ROM đó thành SetupWizard của google ( bạn có thể lấy trong file Gapps )

Ngoài ra, cần vào đường dẫn system/app hoặc system priv - appp > xóa

Trên đây là cách fix 10 lỗi cơ bản ROM GSI MIUI nói riêng và toàn bộ ROM GSI nói chung

•	Tối ưu ROM

Cử chỉ vuốt mượt hơn ( flash TWRP )

https://bom.to/IQFe8O

Hướng Dẫn Flash ROM arm64 AB cho máy arm64 Aonly :

Tải về

https://drive.google.com/…/1EnTAQHpjHNpO0jy92n9TrBvln…/view…

Flash qua twrp

Rồi tiếp đến flash rom như bình thường

CÁCH PORT ROM GSI ÁCH PORT ROM GSI

Link: https://github.com/toan704/PortGSI

Tham Gia Group Tái Chế System ở Telegram để tìm hiểu sâu hơn về ROM:

https://t.me/systempublictaiche

Link Bài Ghim Google Driver:

https://docs.google.com/document/d/1A5qcfC8wgd97_RLbd0W8k08NnD7foGzvi6hAt4sUdLo/edit?usp=drivesdk

Kênh Youtube Hướng Dẫn Flash ROM - Fix Lỗi:

https://www.youtube.com/channel/UCp-a_8f9Zn6yqb_7W-LS-Gw

CHÚC CÁC BẠN THÀNH CÔNG!

Cập nhật ngày: 19/8/2020