# Chi tiết cách viết kịch bản từng loại phim

Tài liệu tra cứu cho người đã cài xong phần mềm. Phần giới thiệu và cài đặt nằm ở [README](../README.md).

## Vẽ tay: cách viết kịch bản

Xem `KICH_BAN_MAU.txt`. Mỗi Ô cách nhau 1 dòng trống:

```
TIÊU ĐỀ: TOPIK 4 khỏi chứng minh tài chính?
NGUỒN: Bộ Tư pháp Hàn Quốc – thông báo về visa du học sinh

TOPIK 4 | khỏi chứng minh tiền?
Có TOPIK cấp bốn, sắp không cần chứng minh tài chính khi xin visa du học Hàn?

1. Miễn chứng minh | tài chính
Một: người có TOPIK cấp bốn được miễn chứng minh tài chính khi xin visa du học.

Bạn có TOPIK cấp mấy? | Comment hoặc inbox nhé! @logo
Bạn đang có TOPIK cấp mấy? Comment nhé, hoặc inbox  để được tư vấn lộ trình.
```

- Dòng đầu của Ô: chữ viết lên bảng, `chữ to | chữ nhỏ`. Chữ to tối đa khoảng 18 ký tự.
- Các dòng sau: lời đọc.
- `1. ` `2. ` ở đầu: đánh số ý (vòng tròn cam).
- `@ten_hinh`: tự chọn hình trong kho (`engine/assets/kho`). Không ghi thì máy tự chọn theo nội dung.
- `@logo`: Ô kết (vẽ logo + lời kêu gọi). Không có thì máy tự thêm.
- Phần `KIỂM TRA` ở cuối (AI liệt kê nguồn để soát) không được đưa vào video.

**Nội dung chuẩn quyết định video đẹp.** Trên trang web có nút "Chép câu lệnh" để nhờ ChatGPT / Gemini viết kịch bản đúng định dạng, chỉ dùng thông tin chính thức và có ghi nguồn.

## Kể chuyện – phim người que (kênh Chuyện du học)

Trang riêng: `/ke-chuyen`. Dán kịch bản, xem trước ngay trên máy, bấm **Tạo video có giọng đọc**.

```
ke_chuyen/may_dien.js    máy diễn: đọc kịch bản, nhân vật, hành động, bối cảnh, máy quay (dùng chung cho xem trước và dựng phim)
ke_chuyen/dung_phim.py   giọng VieNeu từng vai (đọc vài lượt, Whisper chọn lượt rõ nhất), tiếng động, xuất video
ke_chuyen/nen/           hình bối cảnh (lấy từ kho Phim-hay)
ke_chuyen/MAU_HU_RUOC.txt         kịch bản mẫu trên trang và trong câu lệnh ChatGPT (công thức 30% hài, 30% kiến thức, 40% tình người)
ke_chuyen/MAU_CA_XOM.txt          kịch bản mẫu kiểu nét que (mặc định), có khung giải thích và mảng miếng
ke_chuyen/MAU_DONG_TIEN_ME.txt   kịch bản mẫu kiểu tranh chi tiết (dòng `KIỂU: tranh`)
.github/workflows/ke-chuyen.yml  máy dựng trên GitHub
```

Thêm bối cảnh: bỏ ảnh ngang 2420×1351 vào `ke_chuyen/nen/` rồi thêm một dòng trong bảng `NEN` ở `may_dien.js`.
Cách kể chuyện và đổi cỡ cảnh học từ dự án mở stickman-video-director (MIT); mã và hình ở đây là tự làm, không chép.

Bước 4 trên trang: ảnh bìa dọc 1080×1920 và ngang 1920×1080 (vẽ bằng chính nhân vật của phim), bài đăng Facebook / TikTok / YouTube, bình luận ghim, tải trọn bộ .zip.
Có thể viết sẵn ở cuối kịch bản các mục `CHỮ BÌA:`, `BÀI FACEBOOK:`, `BÀI TIKTOK:`, `BÀI YOUTUBE:`, `BÌNH LUẬN GHIM:`.

Hai kiểu hình: **nét que** (mặc định: người que mảnh, nền phẳng vẽ bằng mã trong `NQ`, lời kể nằm dưới khung) và **tranh** (`KIỂU: tranh`).
Khung giải thích: `BẢNG`, `SO SÁNH`, `DANH SÁCH`, `BIỂU ĐỒ`, `MỐC`. Dòng bắt đầu bằng `+` hiện ra cùng câu `KỂ` ngay sau nó, `DẤU:` đóng dấu đỏ.
Mảng miếng: `NGHĨ (Tên)`, `ĐẾM`, `SỐ`, `THẺ`, `KẾT`, chia đôi màn hình bằng `CẢNH: nơi một + nơi hai | Người một, Người hai`.
Mỗi lần dựng ra hai video chung một giọng: dọc 1080×1920 và ngang 1920×1080 (`datKhung` trong `may_dien.js` đổi bố cục). Kiểu `tranh` chỉ có bản dọc.
Đồ vật chưa có: kịch bản kèm `HÌNH tên món: <svg …>…</svg>` (AI tự viết), máy đọc một phần nhỏ của SVG (`docSvg`) rồi vẽ bằng cọ của máy, không chạy mã, không tải gì từ ngoài.
Tờ hóa đơn: `HÓA ĐƠN: Tên | ghi chú: …` rồi các dòng `+ Khoản = -số` như BẢNG. Máy in đẩy giấy lên từng dòng, khoanh đỏ khoản trừ, tự tính tiền còn trong túi, và báo nếu dòng `Còn lại` không khớp phép tính. Mẫu: `ke_chuyen/MAU_HOA_DON.txt`.

Máy quay trong khung giải thích (`mocQuay`, `camKhung`): tự phóng vào dòng đang đọc, lia sang mặt nhân vật ở khoản trừ nặng nhất, lùi ra ở dòng chốt, rung nhẹ khi đóng dấu. Kịch bản không cần viết gì thêm.

Phụ đề từng chữ (`chiaTu`, `phuDe`): từ đang đọc nằm trong ô vàng. Giờ của từng từ tính theo chỗ có tiếng trong file giọng (`nhip_cau` trong `dung_phim.py`), giọng ngừng thì chữ ngừng.

Cảnh ẩn dụ (`ADU` trong `may_dien.js`): `ĐÁ RƠI` + `HẤT ĐÁ`, `LỊCH`, `NGÃ RẼ` + `CHỌN`, `BẬC THANG`. Nhân vật tự bước vào cảnh; `đi bộ`, `chạy`, `kéo vali đi` thì máy quay chạy theo.

### Kiểu phim (`KIỂU: phim`, chế độ "Phim nền tranh" trên trang)

- Hình nền tranh tràn màn hình (`ke_chuyen/nen/<mã>.jpg`, 2420×1351), nhân vật vẽ bằng `nguoiP`, máy quay `quayP` tự đổi toàn, trung, cận. Có cả khung dọc và ngang.
- **Hợp kịch bản** (`hopCanh`): lời kể nhắc việc gì thì nhân vật làm đúng việc đó; cảnh chưa giao việc thì làm việc hợp với nơi (`VIEC`); lời kể nhắc đồ vật thì tự quay cận món đó (`vatTrong`). `KC.khop` cho bảng soát từng câu đi với hình gì.
- **Nơi chưa có hình** thì máy vẽ tạm bằng `VE_TAM`. Tải hình lên ở mục "Kho nền cho phim" là tự thay. Nơi tự thêm ghi trong `nen/_them.json`.
- Câu lệnh nhờ ChatGPT vẽ nền: `ke_chuyen/CAU_LENH_NEN.txt`. Kịch bản mẫu: `ke_chuyen/MAU_PHIM.txt`.
- Thêm động tác: một dòng trong `HANH` (từ gọi) và một dòng trong `HD` (tư thế); đồ đạc đi kèm vẽ ở `doSau` hoặc `doSan`.

## Phim Hay – phim hoạt hình 2D (trang `/phim-hay`)

Dán kịch bản kiểu `Mẹ (cười): Con ăn cơm chưa?`, chọn giọng VieNeu miền Bắc cho từng vai, bấm **Dựng phim**. Máy dựng của GitHub chạy khoảng 3–10 phút rồi trả MP4 dọc, ngang hoặc cả hai.

- Máy dựng nằm ở kho `kenhgt247/Phim-hay` (thư mục `phim3`), nhánh ghi ở `PH_REF` trong `web/wrangler.toml`.
- `.github/workflows/phim-hay.yml` tải kho Phim-hay, dựng bằng `phim3/chay_web.py`, đưa video lên Releases với nhãn `ph-<mã>`.
- Nhân vật thêm trên trang (ảnh lưới 3×3 + điểm miệng, mắt) lưu ở `phim_hay/nhan_vat/` của kho này; nền trắng được xóa lúc dựng.
- Dùng chung mật khẩu, mã GitHub và Cloudflare với trang Vẽ Tay, không cần cài thêm gì.

## Anime: đồ cầm tay, kính và bản vẽ thêm
Viết trong ngoặc sau tên nhân vật: `Nam (cười, cầm bó hoa): ...`, `(đọc sách)`, `(kéo vali)`, `(đưa tiền)`, `(giơ cao bằng khen)`, `(đeo kính)`, `(bỏ kính)`, `(cất đồ)`. Trong một cảnh, đồ ở nguyên trên tay tới khi đổi món hoặc "cất đồ"; kính đeo tới hết phim hoặc tới khi "bỏ kính".
`ĐẶT: xe đạp, máy giặt` đặt đồ xuống cảnh vừa mở. Danh sách đồ có sẵn nằm ở mục "Cảnh, nhân vật, cử chỉ đang có" trên trang Anime.

Thứ chưa có trong kho thì trang nhờ AI chọn món có sẵn rồi nối vào cuối kịch bản. AI chỉ chọn TÊN và MÀU, hình là khuôn dựng sẵn nên không bị méo. AI bận thì máy dùng mẫu chung. Có thể tự viết hoặc sửa:

```
VẼ CẢNH: tiệm trà | trong nhà | sáng | tường #f0e2c4 | sàn #a8683a gỗ
biển: "TIỆM TRÀ" #3f7a4a
sau: quầy pha chế, bàn cà phê
tường: bảng giá "TRÀ NGON"
bên: chậu cây, kệ hàng
trần: đèn lồng

VẼ CẢNH: bờ hồ | ngoài trời | chiều | sàn #7fae5a cỏ
sau: cây hoa, ghế đá, cột đèn
bên: bụi cây, hàng rào

VẼ ĐỒ: hộp sữa | khuôn: hộp | màu: #ffffff #4fa3d8 | chữ: "SỮA"
VẼ ĐỒ: củ gừng | khuôn: quả dài | màu: #d8a860 #c8904a
```

- `sau`: món sát tường sau; `tường`: món treo; `bên`: hai bên; `trần`: món treo trần; `biển`: biển hiệu. Tên món nằm ở `anime/khuon.js` (`mon(...)`).
- Khuôn đồ cầm tay nằm ở `KHUON` trong `anime/cam_tay2.js`.
- Thêm hẳn một cảnh có sẵn: chép một khối trong `CANH_KHUON` ở `anime/canh_khuon.js`, sửa vài dòng chữ là xong.

### Nhân vật ghép từ lời tả
`VAI: Bác Tư = bảo vệ già râu bạc đeo kính; Lan = cô bán hoa; Bình = bạn nam béo áo sọc đỏ đội mũ len vàng`

Máy hiểu: tóc (xù, chải, búi, dài, hói, trọc) và màu, râu, ria, kính, loại áo và màu, quần, váy, tạp dề, mũ, béo, gầy, cao, thấp, da ngăm, nam, nữ. Hơn 100 nghề có sẵn trong `NGHE` ở `anime/ghep_vai.js`, mỗi nghề là một câu tả.
Nghề chưa có thì trang nhờ AI tả hộ, thêm vào cuối kịch bản: `VẼ NGƯỜI: người nuôi ong = chú hàng xóm, áo khoác #f4f0e0, quần trắng, mũ rơm vàng, có ria`.

## Hình tự thêm ở mọi phần mềm

Bốn phần mềm dùng chung một kho hình của Anime. Sửa đồ vật hay bối cảnh trong `anime/` xong thì chạy `python anime/gop_hinh.py`, tệp `anime/hinh_chung.js` sẽ được làm lại.

- **Kể chuyện:** nơi và đồ vật lạ trong dòng `CẢNH:`, `CẬN:` được tự vẽ. Bản vẽ ghi thành dòng `VẼ CẢNH:`, `VẼ ĐỒ:` ở cuối kịch bản.
- **Vẽ tay:** ô chưa có hình hợp thì AI tìm trong kho trước. Không có thì ghép hình mới từ một đến ba đồ vật và cất vào kho với tên bắt đầu bằng `ve_`. Không ưng thì bấm Đổi hình ở ô đó.
- **Kịch tính:** ngoài nơi và đồ vật, dòng `VAI:` nhận cả tên nghề (`bác lao công`, `shipper`) hoặc lời tả ngắn (`cô gái, tóc dài nâu, váy trắng`). Phim nhiều vai cũng dùng được dòng `HÌNH: đồ vật (CHỮ)`. Mũ, áo, bảng tả người nằm ở `tong_tai/ghep.js`.

AI chỉ chọn tên và màu, còn hình do mã dựng. Khi AI hết lượt miễn phí trong ngày, máy dùng mẫu chung, bấm Vẽ lại vào hôm sau.
