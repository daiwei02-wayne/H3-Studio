# H3 Studio

[English](./README.md) · [简体中文](./README.zh-Hans.md) · [繁體中文](./README.zh-Hant.md) · [日本語](./README.ja.md) · [Español](./README.es.md) · [Português (Brasil)](./README.pt-BR.md) · [Русский](./README.ru.md) · **Tiếng Việt**

**Tạo video ngay trên máy Mac. Nhập prompt hoặc chia kịch bản thành từng cảnh, sau đó xem trước, ghép và tải video. Sau khi cài đặt, bạn có thể tạo video ngoại tuyến mà không mất phí token.**

**[Tải cho Mac · v1.2.0](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.2.0/H3-Studio-1.2.0-macOS-arm64.dmg)** · [SHA-256](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.2.0/H3-Studio-1.2.0-macOS-arm64.dmg.sha256) · [Bản phát hành](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.2.0) · [8 video mẫu](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/demo-videos) · [Nhật ký thay đổi](./CHANGELOG.md) · [Phản hồi](https://github.com/daiwei02-wayne/H3-Studio/issues)

> **v1.2.0** · Cài từng LoRA trong 8 tùy chọn ở mục Mô hình phong cách. Tạo video từ văn bản và phân cảnh mặc định dùng kiểu Gốc. Khi chọn kiểu, ứng dụng tự thêm từ kích hoạt và đặt cường độ đề xuất. Bạn có thể điều chỉnh cường độ. Các cảnh dùng chung kiểu và giữ nguyên khi tạo lại.

> Với bản phát hành công khai v1.0.6 trở về trước, hãy đợi hàng đợi hoàn tất, thoát bằng ⌘Q rồi thay ứng dụng thủ công. Từ v1.0.7, trên Mac hãy mở Giới thiệu về H3 Studio → Kiểm tra cập nhật và chọn Cập nhật ngay khi có bản mới. Ứng dụng tải từ Gitee trước, nếu lỗi sẽ chuyển sang GitHub. Mô hình, cài đặt và video được giữ nguyên sau khi khởi động lại.

Apple Silicon · macOS 27+ · MiniMax H3 8-bit S · TaoMate

Đã thử trên M5 Max với 128 GB bộ nhớ hợp nhất. Nên dành 120 GB cho bản tiêu chuẩn hoặc 180 GB cho bản đầy đủ và thêm dung lượng cho video. Tệp DMG không bao gồm mô hình.

> Ứng dụng miễn phí và mã nguồn được giữ riêng tư. Hãy tải tệp DMG để cài đặt.

![H3 Studio · Văn bản thành video](./docs/images/generate.en.png)

**Ngôn ngữ** — Chọn ngôn ngữ khi cài đặt hoặc nhấn vào biểu tượng quả địa cầu ở góc trên bên phải không gian làm việc. Trên màn hình hẹp, chỉ biểu tượng này hiện ra. Mặc định, ứng dụng dùng ngôn ngữ của macOS. Mỗi trình duyệt trong mạng LAN ghi nhớ lựa chọn riêng. Khi đổi ngôn ngữ, lời nhắc, biệt danh và tiêu đề video vẫn được giữ nguyên.

## 8 video mẫu

| MP4 · 24 fps | MP4 · 24 fps |
|:---:|:---:|
| [![Phi thuyền](./docs/images/demos/01-starship.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/01-starship.mp4)<br>[Phi thuyền](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/01-starship.mp4) · 15.08 s · 1344 × 768 | [![Robot](./docs/images/demos/02-mecha.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/02-mecha.mp4)<br>[Robot](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/02-mecha.mp4) · 15.08 s · 1344 × 768 |
| [![Phòng tập](./docs/images/demos/03-fitness.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/03-fitness.mp4)<br>[Phòng tập](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/03-fitness.mp4) · 20.00 s · 768 × 1344 | [![Lia nhanh](./docs/images/demos/04-dance-pan.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/04-dance-pan.mp4)<br>[Lia nhanh](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/04-dance-pan.mp4) · 5.17 s · 1344 × 768 |
| [![Quay vòng](./docs/images/demos/05-dance-orbit.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/05-dance-orbit.mp4)<br>[Quay vòng](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/05-dance-orbit.mp4) · 5.17 s · 1344 × 768 | [![Cận cảnh](./docs/images/demos/06-dance-closeup.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/06-dance-closeup.mp4)<br>[Cận cảnh](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/06-dance-closeup.mp4) · 5.17 s · 1344 × 768 |
| [![Cò trắng](./docs/images/demos/07-egret.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/07-egret.mp4)<br>[Cò trắng](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/07-egret.mp4) · 5.17 s · 1344 × 768 | [![Cáo đỏ](./docs/images/demos/08-red-fox.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/08-red-fox.mp4)<br>[Cáo đỏ](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/08-red-fox.mp4) · 5.17 s · 768 × 448 |

## SHA-256

```sh
cd ~/Downloads
shasum -a 256 -c H3-Studio-1.2.0-macOS-arm64.dmg.sha256
```

## Chuẩn bị các thành phần chạy

Kéo ứng dụng vào «Ứng dụng». Lần khởi động đầu tiên chọn «Ưu tiên hình ảnh mirror trong nước» và nhấp «Tải xuống và cài đặt», khoảng 387 MB. Nếu kết nối thất bại hoặc quá chậm sẽ đổi nguồn, có thể tiếp tục sau khi tạm dừng. Cũng có thể chỉ sử dụng trang gốc GitHub.

Khi cài đặt ngoại tuyến, trên máy Mac đã cài đặt, nhấn «H3 Studio → Xuất thành phần ngoại tuyến…». Sao chép thư mục đã xuất vào máy Mac mới, trên trang khởi động đầu tiên nhấn «Cài đặt ngoại tuyến…» và chọn nó. Ứng dụng sẽ kiểm tra SHA-256 của bốn tệp. Mô hình cần chuẩn bị riêng.

## Cài đặt và nhập ngoại tuyến

Trong «Quản lý mô hình» chọn tiêu chuẩn, đầy đủ hoặc tùy chỉnh. Mô hình tiêu chuẩn khoảng 66,6 GB, khuyến nghị dành trước 120 GB. Cài đặt đầy đủ khuyến nghị dành trước 180 GB.

Mặc định sẽ xác minh tài nguyên cục bộ trước, sau đó dùng hình ảnh mirror để bổ sung. TaoMate ưu tiên tải từ Mojia. Khi ngắt mạng, chọn «Thuần ngoại tuyến · Nhập thư mục có sẵn», trỏ đến thư mục mô hình đầy đủ. Đổi khuôn mặt cũng cần giữ lại source.zip và wheels đi kèm. Vui lòng giữ nguyên các tệp gốc.

## Tạo video đầu tiên

Trong quản lý mô hình nhấn «Tạo video thử nghiệm», hoặc vào văn bản sang video, chọn ví dụ «Cáo đỏ tuyết». Khuyến nghị dùng 768 × 448, 3 giây, nhấn gửi để tạo. Xem tiến độ trong danh sách nhiệm vụ, sau khi kết thúc nhấn xem trước.

Có thể viết gợi ý theo thứ tự chủ thể, bối cảnh, hành động, cảnh quay, âm thanh. Ví dụ: mặt hồ buổi sáng, một con cò trắng bay sát mặt nước. Máy quay bám theo ổn định, xa xa có tiếng chim và nước chảy nhẹ.

Thời lượng tự động là ước tính. Thời lượng cố định được quy đổi sang số khung hình cho phép của mô hình theo 24 fps, 5 giây có thể nhận được 5,17 giây. Một đoạn dài nhất khoảng 15,08 giây. Lệnh nhập chỉ nhận biết tham số tạo, không thực thi lệnh.

## Kịch bản cảnh

Dán kịch bản vào Kịch bản cảnh, kiểm tra tiêu đề, thứ tự và thời lượng tối đa 24 cảnh. Nếu có nhiều cảnh, hệ thống tự ghép sau khi tất cả thành công và giữ bản gốc đánh số.

0–4s｜Sương sớm   Cò trắng đứng yên bên nước, sương tan.<br>4–8s｜Bay lên   Cò trắng dang rộng đôi cánh, mặt nước gợn sóng.

Chuyển giữa video đầy đủ và các cảnh trong thư viện. Tải MP4 hoặc ZIP các cảnh. Sau khi tạo lại, xem trước rồi chọn “Thay thế và ghép”. Các bản cũ vẫn còn. Có thể thử lại cảnh lỗi hoặc ghép thủ công dự án cũ.

![H3 Studio · Kịch bản cảnh](./docs/images/storyboard.en.png)

## Tham chiếu nhân vật và Face swap

Sử dụng tài liệu đã được cấp phép và tuân thủ giấy phép thành phần. Tính năng "Photo to video" có thể thêm từ 1 đến 9 ảnh rõ nét của cùng một người, nhập hành động và cảnh, chọn 20 hoặc 50 bước. Bật "Face correction" cần cài thêm thành phần Face swap, ảnh gốc trước khi sửa được giữ lại.

Face swap có thể tải lên video hoặc chọn video từ thư viện. Với cảnh nhiều người, có thể chỉ định thời gian tham chiếu và vị trí mục tiêu trước. Ảnh nên bao gồm cả mặt trước và mặt bên. Mặt nhỏ, bị che khuất hoặc quay nhanh có thể ảnh hưởng đến kết quả.

## Hàng đợi và Thư viện

Mỗi lần thực hiện trên bàn làm việc chỉ xử lý một nhiệm vụ. Có thể lọc theo trạng thái hoặc chỉ xem nhiệm vụ của riêng mình. Sau khi hủy, chờ trạng thái cập nhật rồi gửi lại. Chủ máy có thể xóa nhiệm vụ đã kết thúc, sau khi xác nhận lần hai sẽ xóa vĩnh viễn ghi chép và thư mục đầu ra liên quan.

Thư viện hỗ trợ xem trước, tải xuống, tìm kiếm, đổi tên, yêu thích, lưu trữ và khôi phục. Lưu trữ giữ nguyên file. Chủ máy có thể định vị, sao chép file video hoặc đường dẫn trong Finder, hoặc mở bảng chia sẻ hệ thống.

## Chia sẻ qua LAN

Nhấn "Chia sẻ LAN" ở góc trên bên phải của máy chủ và chọn "Bật chia sẻ". Nhấn "Sao chép địa chỉ", mở trên trình duyệt điện thoại hoặc máy tính khác trong cùng mạng LAN. Khách truy cập có thể gửi nhiệm vụ video, xem tiến độ chia sẻ và tải video đã hoàn thành. Không cần cài phần mềm.

Tất cả nhiệm vụ dùng chung một hàng đợi, thực hiện tuần tự. Tắt chia sẻ sẽ ngắt kết nối khách truy cập ngay lập tức, các nhiệm vụ đã gửi vẫn tiếp tục chạy. Chỉ chế độ máy cục bộ mới giữ prompt và video thành phẩm riêng tư. Cài đặt chia sẻ sẽ được lưu đến lần khởi động tiếp theo.

Thành viên cùng phân đoạn mạng không cần đăng nhập. Chỉ bật trên mạng đáng tin cậy, không ánh xạ ra internet công cộng. Sau khi đổi mạng, chọn "Kiểm tra lại địa chỉ". Nếu thiết bị khác không kết nối được, hãy kiểm tra quyền mạng của máy chủ, thiết bị có cùng phân đoạn mạng con không và cài đặt cách ly khách truy cập của router.

## Lỗi và Khắc phục

Nếu tải mô hình bị gián đoạn, quay lại "Quản lý mô hình" để tiếp tục, ứng dụng sẽ tự động đổi nguồn. Nếu xác minh thất bại, hãy kiểm tra dung lượng, mạng và thư mục đã chọn. Cài đặt thành phần hỗ trợ nhập ngoại tuyến từ thư mục chứa python.tar.gz, ffmpeg, ffprobe và draw-things-cli.

Khi mô hình không khả dụng, kiểm tra ổ đĩa ngoài, đường dẫn file và dung lượng lưu trữ. Nhấn "Ứng dụng và Sửa chữa" để thiết lập lại môi trường chạy. Nếu công cụ cục bộ bị hỏng, hãy thay thế bằng ứng dụng cùng phiên bản. Cài đặt hệ thống có thể xuất JSON chẩn đoán không chứa prompt, tài khoản và đường dẫn file.

## Di chuyển, nâng cấp và gỡ cài đặt

Di chuyển mô hình: sao chép toàn bộ thư mục tài nguyên, chọn lại vị trí mới, xác minh và kiểm tra thành công trước khi xử lý các tệp cũ. Chuyển đổi thư mục tác phẩm không di chuyển tác phẩm cũ, lịch sử nhiệm vụ được phân biệt theo thư mục và chế độ chia sẻ.

Khi sao lưu, hãy giữ lại tác phẩm, mô hình và thư viện tài nguyên người dùng Application Support/H3 Studio. Gỡ cài đặt ứng dụng sẽ giữ lại dữ liệu trên. "Xóa cấu hình thành phần máy" chỉ xóa các thành phần chạy và bộ nhớ đệm chuyển đổi. Trước khi dọn dẹp hoàn toàn, vui lòng xác minh nội dung thư mục trong Finder và thực hiện sao lưu.

## Giấy phép thành phần và khu vực áp dụng

Hiệp nghị cộng đồng MiniMax H3 loại trừ các khu vực như Hoa Kỳ, Liên minh Châu Âu, Vương quốc Anh và Hàn Quốc. Vui lòng đọc kỹ hiệp nghị đầy đủ và chính sách sử dụng chấp nhận được trước khi sử dụng hoặc cung cấp dịch vụ cho người khác. Hướng dẫn chuyển đổi TaoMate và NOTICE được cung cấp kèm gói.

FaceFusion và các trọng số khác nhau có giấy phép khác nhau. HyperSwap sử dụng ResearchRAIL, một số trọng số InsightFace chỉ giới hạn cho nghiên cứu phi thương mại. Sử dụng miễn phí vẫn phải tuân thủ các hạn chế về mục đích cụ thể. Bản thử nghiệm công khai sử dụng chữ ký tạm thời, chưa được Apple chứng thực.

[MiniMax H3 License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) · [Phản hồi](https://github.com/daiwei02-wayne/H3-Studio/issues)
