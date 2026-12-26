# H3 Studio

[English](./README.md) · [简体中文](./README.zh-Hans.md) · [繁體中文](./README.zh-Hant.md) · [日本語](./README.ja.md) · [Español](./README.es.md) · [Português (Brasil)](./README.pt-BR.md) · [Русский](./README.ru.md) · **Tiếng Việt**

**Tạo video ngay trên máy Mac. Nhập prompt hoặc chia kịch bản thành từng cảnh, sau đó xem trước, ghép và tải video. Sau khi cài đặt, bạn có thể tạo video ngoại tuyến mà không mất phí token.**

**[Tải cho Mac · v2.0.0](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v2.0.0/H3-Studio-2.0.0-macOS-arm64.dmg)** · [SHA-256](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v2.0.0/H3-Studio-2.0.0-macOS-arm64.dmg.sha256) · [Bản phát hành](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v2.0.0) · [8 video mẫu](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/demo-videos) · [Nhật ký thay đổi](./CHANGELOG.md) · [Phản hồi](https://github.com/daiwei02-wayne/H3-Studio/issues)

> **v2.0.0** · Chọn kịch bản, liên kết nhân vật và bối cảnh rồi thử một cảnh trước khi tạo cả tập. Trên máy Mac, bạn có thể thiết lập riêng tính năng cho khách và cách ly người dùng.

> Nếu phiên bản cũ chặn cập nhật vì tác vụ tạm dừng, hãy chờ các thao tác đang chạy kết thúc, thoát bằng ⌘Q và thay ứng dụng bằng bản trong DMG mới. Không cần hủy tác vụ hay xóa dữ liệu.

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
shasum -a 256 -c H3-Studio-2.0.0-macOS-arm64.dmg.sha256
```

## Chuẩn bị các thành phần chạy

Kéo ứng dụng vào «Ứng dụng». Lần khởi động đầu tiên chọn «Ưu tiên hình ảnh mirror trong nước» và nhấp «Tải xuống và cài đặt», khoảng 387 MB. Nếu kết nối thất bại hoặc quá chậm sẽ đổi nguồn, có thể tiếp tục sau khi tạm dừng. Cũng có thể chỉ sử dụng trang gốc GitHub.

Khi cài đặt ngoại tuyến, trên máy Mac đã cài đặt, nhấn «H3 Studio → Xuất thành phần ngoại tuyến…». Sao chép thư mục đã xuất vào máy Mac mới, trên trang khởi động đầu tiên nhấn «Cài đặt ngoại tuyến…» và chọn nó. Ứng dụng sẽ kiểm tra SHA-256 của bốn tệp. Mô hình cần chuẩn bị riêng.

## Cài đặt và nhập ngoại tuyến

Trong «Quản lý mô hình» chọn tiêu chuẩn, đầy đủ hoặc tùy chỉnh. Mô hình tiêu chuẩn khoảng 66,6 GB, khuyến nghị dành trước 120 GB. Cài đặt đầy đủ khuyến nghị dành trước 180 GB.

Mặc định sẽ xác minh tài nguyên cục bộ trước, sau đó dùng hình ảnh mirror để bổ sung. TaoMate ưu tiên tải từ Mojia. Khi ngắt mạng, chọn «Thuần ngoại tuyến · Nhập thư mục có sẵn», trỏ đến thư mục mô hình đầy đủ. Đổi khuôn mặt cũng cần giữ lại source.zip và wheels đi kèm. Vui lòng giữ nguyên các tệp gốc.

## Phong cách và phòng thử nghiệm mô hình

Cài từng LoRA trong 8 tùy chọn ở mục Mô hình phong cách. Tạo video từ văn bản và phân cảnh mặc định dùng kiểu Gốc. Khi chọn kiểu, ứng dụng tự thêm từ kích hoạt và đặt cường độ đề xuất. Bạn có thể điều chỉnh cường độ. Các cảnh dùng chung kiểu và giữ nguyên khi tạo lại.

Phòng thử nghiệm mặc định tắt. Chỉ ứng dụng máy tính mới có thể bật trong Cài đặt và cài tùy chọn 11 mô hình thử nghiệm trong mục phong cách. Khi bật, khách mạng LAN cũng có thể chọn các mô hình đã cài. Khi tắt, không thể chọn cho tác vụ mới nhưng tệp, tác vụ và video vẫn được giữ lại.

Trong phần Mô hình, mở Nguồn và thư mục để đổi nơi cài đặt. Mô hình phong cách có nguồn tải riêng. Khi nhập ngoại tuyến, đặt trọng số gốc trong thư mục mô hình, dùng loras/batch-01/ cho phong cách thường hoặc loras/lab/ cho phong cách thử nghiệm.

## Tạo video đầu tiên

Trong phần tạo video từ văn bản, chọn “Cáo đỏ trên tuyết” rồi gửi tác vụ. Mặc định là 1344 × 768, hoặc 768 × 1344 nếu ghi 9:16. Ưu tiên kích thước bạn tự chọn. Để kiểm tra cài đặt, hãy tạo video thử trong phần quản lý mô hình.

Có thể viết gợi ý theo thứ tự chủ thể, bối cảnh, hành động, cảnh quay, âm thanh. Ví dụ: mặt hồ buổi sáng, một con cò trắng bay sát mặt nước. Máy quay bám theo ổn định, xa xa có tiếng chim và nước chảy nhẹ.

Thời lượng tự động là ước tính. Thời lượng cố định được quy đổi sang số khung hình cho phép của mô hình theo 24 fps, 5 giây có thể nhận được 5,17 giây. Một đoạn dài nhất khoảng 15,08 giây.

Xóa sạch chỉ xóa mô tả. Đặt lại giữ nguyên mô tả, khôi phục chế độ Chi tiết 50 bước, phong cách gốc và các giá trị mặc định khác, rồi ước tính thời lượng và chọn tỷ lệ khung hình theo mô tả.

## Kho kịch bản

Mở Kho kịch bản để tạo kịch bản hoặc nhập tệp TXT, Markdown mã hóa UTF-8. Lọc theo loại, tìm trong tên hoặc nội dung. Giới hạn 100.000 ký tự. Nhấn Lưu kịch bản khi hoàn tất.

Video từ văn bản và chân dung nhận tối đa 6.000 ký tự. Phân cảnh và phim bộ hỗ trợ văn bản dài. Phim bộ tạo dự án mới. Chỉ Kho kịch bản có thể sửa hoặc xóa bản gốc. Bản sao đã nhập được giữ riêng. Hàng ví dụ đầu tiên của video từ văn bản cũng điền độ phân giải, thời lượng và số bước.

## Làm phim bộ và liên kết tư liệu

Trong thư viện, tạo nhân vật An và thêm ảnh chân dung rõ nét chỉ có An. Tạo dự án phim bộ và nhập ba dòng sau.

```text
【镜头1】3秒
人物 = @An
An quay lại bên cửa sổ.
```

Phân tích kịch bản, kiểm tra liên kết và thử một cảnh trước khi gửi cả nhóm. Xuất dự án để chuyển kịch bản, tư liệu đã liên kết và video hiện có sang máy Mac khác.

## Kịch bản cảnh

Kịch bản hỗ trợ tối đa 100.000 ký tự. Mỗi chương có thể bắt đầu từ giây 0. Cảnh dài hơn 15,08 giây sẽ được tách tự động. Bạn có thể thêm, đổi tên, sắp xếp, tách hoặc gộp chương. Khi mọi cảnh hoàn tất, phần mềm tự ghép phim và giữ các bản gốc đánh số. Có thể chuyển đến hoặc tải từng chương trong thư viện.

0–4s｜Sương sớm   Cò trắng đứng yên bên nước, sương tan.<br>4–8s｜Bay lên   Cò trắng dang rộng đôi cánh, mặt nước gợn sóng.

Chuyển giữa video đầy đủ và các cảnh trong thư viện. Tải MP4 hoặc ZIP các cảnh. Sau khi tạo lại, xem trước rồi chọn “Thay thế và ghép”. Các bản cũ vẫn còn. Có thể thử lại cảnh lỗi hoặc ghép thủ công dự án cũ.

![H3 Studio · Kịch bản cảnh](./docs/images/storyboard.en.png)

## Chia chương cho kịch bản dài

Viết tiêu đề chương trên một dòng riêng, tiếp theo là thời gian và hành động. Có thể chỉnh ranh giới chương sau khi tách. Cảnh 40 giây được tách thành ba đoạn. Hãy chỉnh động tác từng đoạn vì điểm cắt có thể nhìn thấy.

```text
Chapter 1 – Khởi hành
0–40s | Tàu men theo con sông vào thung lũng.
Chapter 2 – Đến nơi
0–5s | Một hành khách vẫy tay trên sân ga.
```

Không còn giới hạn 24 cảnh hay tổng thời lượng cố định. Mỗi lần gửi tối đa 32 MiB, lời nhắc chung được tính cho từng cảnh. Nếu vượt mức, hãy gửi riêng từng chương. Mỗi đợt tạo một video riêng.

## Tham chiếu nhân vật và Face swap

Dùng tư liệu được phép theo giấy phép thành phần. Thêm 1–9 ảnh của cùng một người. Mặc định là 50 bước để giữ chi tiết. Chọn 20 bước để xem thử. Hiệu chỉnh khuôn mặt cần thành phần thay mặt và lưu bản sao riêng.

Tải video lên hoặc chọn từ thư viện. Vùng xử lý khuôn mặt mặc định là 512 × 512 và tính năng phục hồi mặc định tắt. Nếu có nhiều người, chọn khung hình tham chiếu và vị trí khuôn mặt. Khuôn mặt nhỏ, bị che hoặc quay nhanh có thể ảnh hưởng đến kết quả.

## Hàng đợi và Thư viện

Mỗi lần chỉ chạy một tác vụ. Trong ứng dụng, kéo để sắp xếp hoặc dùng ⋯ để đổi mức ưu tiên hay hủy. Có thể tạm dừng một tác vụ, cả nhóm hoặc hàng đợi. Nếu dừng ngay, đoạn hiện tại sẽ được tạo lại khi tiếp tục. Trạng thái tạm dừng được giữ sau khi khởi động lại. Tiếp tục tất cả vẫn giữ các mục đã tạm dừng riêng.

Thư viện hỗ trợ xem trước, tải xuống, tìm kiếm, đổi tên, yêu thích, lưu trữ và khôi phục. Lưu trữ giữ nguyên file. Chủ máy có thể định vị, sao chép file video hoặc đường dẫn trong Finder, hoặc mở bảng chia sẻ hệ thống.

## Chia sẻ qua LAN

Trong ứng dụng, mở Cài đặt → Chia sẻ. Đặt Cách ly người dùng trước khi bật Chia sẻ qua LAN rồi nhấn Sao chép địa chỉ. Trình duyệt trong cùng mạng con có thể gửi tác vụ, xem và tải video được phép. Chỉ ứng dụng trên Mac có quyền quản lý.

Chọn trang và quyền gửi trong Tính năng cho khách. Các trang thông thường mới được bật mặc định. Chỉ máy chủ quản trị hệ thống.

> **Cách ly người dùng** · Khi bật, máy chủ và từng khách chỉ thấy tác vụ, video, phim bộ, tư liệu và kịch bản của mình. Khi tắt, mọi người có thể xem của nhau. Chia sẻ và cách ly mặc định tắt. Xóa cookie hoặc đổi trình duyệt sẽ tạo danh tính mới.

Thành viên cùng phân đoạn mạng không cần đăng nhập. Chỉ bật trên mạng đáng tin cậy, không ánh xạ ra internet công cộng. Sau khi đổi mạng, chọn "Kiểm tra lại địa chỉ". Nếu thiết bị khác không kết nối được, hãy kiểm tra quyền mạng của máy chủ, thiết bị có cùng phân đoạn mạng con không và cài đặt cách ly khách truy cập của router.

## Lỗi và Khắc phục

Nếu tải mô hình bị gián đoạn, quay lại "Quản lý mô hình" để tiếp tục, ứng dụng sẽ tự động đổi nguồn. Nếu xác minh thất bại, hãy kiểm tra dung lượng, mạng và thư mục đã chọn. Cài đặt thành phần hỗ trợ nhập ngoại tuyến từ thư mục chứa python.tar.gz, ffmpeg, ffprobe và draw-things-cli.

Khi mô hình không khả dụng, kiểm tra ổ đĩa ngoài, đường dẫn file và dung lượng lưu trữ. Nhấn "Ứng dụng và Sửa chữa" để thiết lập lại môi trường chạy. Nếu công cụ cục bộ bị hỏng, hãy thay thế bằng ứng dụng cùng phiên bản. Cài đặt hệ thống có thể xuất JSON chẩn đoán không chứa prompt, tài khoản và đường dẫn file.

## Di chuyển, nâng cấp và gỡ cài đặt

Trong Cài đặt, nhấn Thay đổi cạnh Thư mục tác phẩm, lưu và khởi động lại. Lịch sử gắn với từng thư mục và giữ nguyên khi bật tắt chia sẻ. Tệp cũ vẫn ở vị trí ban đầu. Để chuyển mô hình, sao chép toàn bộ thư mục, chọn vị trí mới và xác minh.

Khi sao lưu, hãy giữ lại tác phẩm, mô hình và thư viện tài nguyên người dùng Application Support/H3 Studio. Gỡ cài đặt ứng dụng sẽ giữ lại dữ liệu trên. "Xóa cấu hình thành phần máy" chỉ xóa các thành phần chạy và bộ nhớ đệm chuyển đổi. Trước khi dọn dẹp hoàn toàn, vui lòng xác minh nội dung thư mục trong Finder và thực hiện sao lưu.

## Giấy phép thành phần và khu vực áp dụng

Hiệp nghị cộng đồng MiniMax H3 loại trừ các khu vực như Hoa Kỳ, Liên minh Châu Âu, Vương quốc Anh và Hàn Quốc. Vui lòng đọc kỹ hiệp nghị đầy đủ và chính sách sử dụng chấp nhận được trước khi sử dụng hoặc cung cấp dịch vụ cho người khác. Hướng dẫn chuyển đổi TaoMate và NOTICE được cung cấp kèm gói.

FaceFusion và các trọng số khác nhau có giấy phép khác nhau. HyperSwap sử dụng ResearchRAIL, một số trọng số InsightFace chỉ giới hạn cho nghiên cứu phi thương mại. Sử dụng miễn phí vẫn phải tuân thủ các hạn chế về mục đích cụ thể. Bản này sử dụng chữ ký tạm thời, chưa được Apple chứng thực.

[MiniMax H3 License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) · [Phản hồi](https://github.com/daiwei02-wayne/H3-Studio/issues)
