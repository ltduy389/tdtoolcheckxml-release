# Lịch sử phiên bản

Mỗi mục là một bộ cài trong publish\installer. Dùng build.ps1 -Bump để thêm mục mới.

## 1.11.0 – 2026-12-16

- Tra cứu: tìm nhiều mã hồ sơ một lần bằng cách dán danh sách (copy cột Excel) vào ô Mã hồ sơ hoặc gõ các mã cách nhau bằng dấu phẩy
- Tra cứu: nút Nạp file để nạp danh sách mã hồ sơ từ cột A của file Excel
- Mã không tìm thấy trong khoảng ngày được liệt kê ở dòng trạng thái

## 1.10.0 – 2026-12-16

- Quản lý Danh mục máy CLS HIS: thêm bộ lọc Có trong DM 06/TT12, chưa có trên HIS
- Xuất Excel danh sách mã máy chưa có trên HIS, đủ 18 cột của DM 06/TT12

## 1.9.0 – 2026-12-15

- Kiểm tra lỗi XML: chỉ lỗi Mã máy không tồn tại trong danh mục thiết bị 06/TT12 mới bấm đúp ô Giá trị hiện tại để sang Sửa hàng loạt
- Sửa hàng loạt: trường thay thế mặc định bằng trường tìm kiếm, chọn sẵn ngay khi mở và đi theo khi đổi trường tìm kiếm

## 1.8.0 – 2026-12-15

- Xuất Excel XML3 và XML4 thêm cột MA_BN (lấy từ XML1) ngay sau MA_LK
- Xuất Excel XML3 và XML4 chỉ gồm các dòng bị lỗi theo ô Lỗi cần xuất, không còn xuất toàn bộ dòng của hồ sơ

## 1.7.0 – 2026-12-14

- Thêm Xuất excel và đồng bộ danh mục nhân viên y tế từ cổng giám định (dùng chung mã cơ sở, kiểm tra file trước khi thay)
- Thêm quy tắc nằm ghép giường chưa khai tỷ lệ thanh toán (XML3 MA_NHOM 15, toán tử bedShareInRun)

## 1.6.0 – 2026-12-12

- Thêm quy tắc người chỉ định/kê y lệnh không phải bác sĩ (XML2, XML3)
- Thêm quy tắc tổng số lượng giường nội trú lớn hơn số ngày điều trị (chỉ MA_LOAI_KCB 3)
- Thêm quy tắc sai mã loại KCB nội trú dưới 4 tiếng
- Thêm quy tắc kê giường vào loại KCB nội trú dưới 4 tiếng (MA_LOAI_KCB 9)
- Thêm quy tắc thời gian sử dụng giường dưới 4 tiếng
- Thêm quy tắc sai số ngày điều trị nội trú XML1
- Thêm quy tắc trùng thời gian sử dụng máy CLS giữa các hồ sơ (bỏ nhóm 1)
- Thêm quy tắc một nhân viên thực hiện nhiều y lệnh trùng thời gian trên nhiều bệnh nhân (bỏ nhóm 1, VTYT, giường)
- Danh sách lỗi thêm cột TEN_DICH_VU, TEN_THUOC, XML1.NGAY_VAO, XML1.NGAY_RA, NGAY_TH_YL

## 1.5.0 – 2026-12-11

- Thêm Quản lý Danh mục máy CLS HIS: lấy danh mục máy từ HIS, khóa/mở từng máy hoặc chọn tất cả (đọc lại để xác minh), đối chiếu danh mục 06/TT12 với bộ lọc Tồn tại/Không tồn tại, sao chép ô
- Khóa/mở được máy có MAMAY3176 rỗng và máy đang gán một mã khoa
- Thêm nút Tài khoản…: lưu USER/PASS theo cơ sở (mã hóa DPAPI) và tự điền vào trang đăng nhập, tự tải lại trang đăng nhập khi thiếu cookie SESSIONID
- Màn hình Kiểm tra lỗi XML: lưu Bật/tắt từng quy tắc, thêm ô tìm quy tắc và tìm trong kết quả
- Nhật ký gỡ duyệt, sửa quy tắc thực hiện y lệnh thuốc trước ngày ra y lệnh, thêm cột NGAY_YL

## 1.4.0 – 2026-12-10

- Thêm quy tắc logic thời gian XML1–XML4: thứ tự vào/vào nội trú/ra viện, NGAY_YL/NGAY_TH_YL/NGAY_KQ, kết quả CLS trước giờ ra viện, công khám dưới 5 phút
- Kiểm tra định dạng NGAY_SINH, hạn thẻ, NGAY_TTOAN, NAM_NAM_LIEN_TUC, NGAY_TAI_KHAM, XML4.NGAY_KQ
- Thêm nút Xuất Excel quy tắc trên màn hình Kiểm tra lỗi XML

## 1.3.4 – 2026-12-10

- Thêm Xuất Excel XML3 và XML4 trên màn hình Kiểm tra lỗi XML: mỗi dòng ghi lỗi của chính dòng (LOI_PHAT_HIEN) và lỗi của hồ sơ (LOI_HO_SO)

## 1.3.3 – 2026-12-10

- Danh sách tìm được tự sắp xếp theo NGAY_GUI, mới nhất lên đầu

## 1.3.2 – 2026-12-10

- Tự kiểm tra cập nhật lại mỗi 30 phút khi đang mở ứng dụng (Update.CheckIntervalMinutes)
- Bản đã chọn Để sau không hỏi lại khi kiểm tra định kỳ, chỉ hiện nút Có bản mới

## 1.3.1 – 2026-12-10

- Bản thử nghiệm kiểm tra chức năng tự cập nhật

## 1.3.0 – 2026-12-10

- Thêm tự cập nhật: tự kiểm tra bản mới khi mở ứng dụng, nút Cập nhật, tải và cài rồi tự mở lại
- Thêm quy tắc kiểm tra XML1, XML3 theo chuẩn dữ liệu đầu ra (mã DVKT không có trong danh mục, tên DVKT sai so với cổng giám định, đơn giá BH lớn hơn danh mục, sai định dạng ngày)
- Kiểm tra lỗi XML: ẩn quy tắc không có lỗi, thu gọn mục Quy tắc, cửa sổ rộng hơn, sao chép được dòng thông báo
- Xuất Excel XML1 các hồ sơ lỗi: chọn hồ sơ, lọc theo lỗi, cột T_BHTT và tổng tiền
- Nạp đủ 15 bảng XML, lọc theo cột trên XML4 và XML5
- Sao chép ô trong danh sách tra cứu

## 1.2.0 – 2026-12-09

- Thêm Kiểm tra lỗi XML theo file quy tắc (thiếu mã máy, mã máy không tồn tại trong danh mục thiết bị bảng 06/TT12), sửa mã máy từ dòng lỗi
- Kiểm tra lỗi XML và Sửa hàng loạt bắt buộc Tìm kiếm trước, phạm vi cố định theo lần tìm, dùng lại chuỗi MA_LK không gọi lại danh sách
- Cửa sổ kiểm tra không chặn màn hình chính: bấm đúp dòng lỗi để lọc Mã LK, bấm đúp ô Giá trị hiện tại để mở Sửa hàng loạt điền sẵn bảng, trường, giá trị
- Thêm cơ sở Cổng giám định BHYT (đăng nhập, học thao tác)
- Thêm Xuất excel và đồng bộ danh mục thiết bị bảng 06/TT12 từ cổng giám định (kiểm tra file và mã cơ sở trước khi thay, thay an toàn)
- Thêm ô lọc theo cột trên thẻ XML2 và XML3, giữ điều kiện lọc khi chuyển hồ sơ
- Sao chép ô, dòng, Mã LK trong bảng kết quả kiểm tra
- Đổi tên nút Trang HIS thành Trình duyệt web

## 1.1.1 – 2026-12-09

- Bộ cài tự gỡ bản cũ rồi cài bản mới (sao lưu appsettings.json và danh mục vào %LOCALAPPDATA%\VnptHisXml130\backup, giữ lại danh mục đã nạp)
- cấu hình mới thay cấu hình cũ

## 1.1.0 – 2026-12-09

- Thêm Học thao tác (ghi request, payload và phản hồi, có chế độ ghi đầy đủ dữ liệu)
- Thêm Gỡ duyệt BHYT và kế toán (đọc dữ liệu, kiểm tra điều kiện, đọc lại xác nhận, không tự gửi lại lệnh ghi)
- Thêm trang Cài đặt: bật/tắt lệnh ghi và chọn nguồn KHOAID/PHONGID

## 1.0.0 – 2026-12-09

- (chưa ghi chú)

