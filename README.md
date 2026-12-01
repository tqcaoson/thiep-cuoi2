# Thiệp cưới Cao Sơn & Phương Thảo — bản mở file là lên

File gốc: trang đã lưu bằng Chrome từ https://chungdoi.com/i/caoson-phuongthao
(`Cao Sơn & Phương Thảo _ Chung Đôi.htm` + thư mục `_files`).

## Cách mở

Giải nén zip, rồi **nhấn đúp vào `index.html`** là lên. Không cần chạy server,
không cần cài gì thêm.

## Vì sao bản gốc mở không lên

Mở file gốc thì chỉ hiện màn hình lỗi `Oops! Something went wrong`.
Nguyên nhân: đây là trang Next.js. Chrome lưu trang không lưu đủ các file JS
tải động (chunk). Lúc mở bằng `file://`, trình duyệt tìm chunk ở đường dẫn
tuyệt đối `/_next/static/chunks/...` thành `file:///_next/...` nên 404,
Next.js báo `ChunkLoadError` rồi hiện màn hình lỗi.

## Đã sửa gì (chỉ sửa cái chặn chạy, không đổi nội dung thiệp)

1. Tải đủ 51 chunk JS của đúng bản build đang live
   (`data-build-id fbb54802882040141a74b37cb3e834fcee426798`) từ chungdoi.com
   về thư mục `_next/static/chunks/` (kể cả chunk trang, layout, VietQR, Faro…).
2. Đổi tên file thành `index.html` + `index_files/` (tên ASCII — tên gốc có dấu
   tiếng Việt dạng NFD + dấu `&` + khoảng trắng, dễ lỗi trên máy khác).
3. Sửa webpack runtime: đường dẫn chunk `/_next/` → `./_next/` để chạy được bằng `file://`.
4. Ảnh cưới (11 ảnh + ảnh hero + ảnh og) và nhạc nền (`beautiful-in-white.mp3`)
   đưa về file local trong `index_files/` nên xem ảnh/nghe nhạc không cần mạng.
5. Font chữ, ảnh trang trí, icon, favicon đều đã đưa về file local trong
   `index_files/` (xem mục "Local hoá toàn bộ" bên dưới) nên mở offline
   vẫn hiện đủ chữ và ảnh. Chỉ còn bản đồ (tải từ OpenStreetMap), nút
   "Lưu QR" (gọi API của ChungDoi) và các script đo lường (Google/Facebook)
   là cần mạng hoặc tự lỗi lặng lẽ khi offline.
6. Gỡ 5 script của extension Chrome bị lưu kèm theo file gốc; sửa 1 script
   bị chặn CORS trên `file://`; sửa các đường dẫn tuyệt đối `/fonts/`,
   `/images/`, `/manifest.json`… thành đường dẫn tương đối hoặc link live.

## Local hoá toàn bộ file tĩnh (29/11, theo yêu cầu)

Vì các lệnh gọi tới chungdoi.com hay bị chặn CORS nên toàn bộ file tĩnh
mà trang thật sự dùng đã được tải về source:

- **12 font** mà trang thật sự tải (`index_files/fonts/`, kể cả bản
  Google Fonts montserrat/playfair-display đủ 3 subset latin/latin-ext/
  vietnamese): Cormorant Garamond, EB Garamond, Lora, Pattaya, Playfair
  Display, Roboto (latin + vietnamese). Các font khác trong CSS không
  bao giờ được trang này tải nên vẫn để link remote (không ảnh hưởng).
- **6 icon** (`index_files/`): favicon.ico, icon-v2/48/180/512,
  apple-touch-icon-v2.
- Ảnh trang trí `chinese_happiness.webp`, `star.webp`; ảnh phong bì
  tải sớm (`loading="eager"`) thay vì lazy.
- Đã kiểm chứng bằng Chromium thật: khi mở thiệp, **0 request** tới
  `chungdoi.com` cho file tĩnh (chỉ còn các lệnh gọi API đo lường và
  gửi lời chúc, tự lỗi lặng lẽ khi offline; lời chúc rơi về lưu local).

**Lưu ý kỹ thuật (fix9/fix10):** đừng sửa link icon `chungdoi.com/icon...`
bên trong các script `self.__next_f.push(...)` (flight data của React) —
sửa cả loạt ở đó làm React đọc stream lỗi `Connection closed.` rồi hiện
lại màn hình `Oops!`. Chỉ sửa được link icon trong metadata
(`\"href\":\"https://chungdoi.com/icon...`) và ngoài flight data
(thẻ `<link>`, JSON-LD); link icon trong JSON-LD lồng nhau cứ để remote
vì trình duyệt không bao giờ tải chúng.

## Bản sửa 29/11 (v2) — 7 điểm theo yêu cầu

1. **Bỏ header đăng nhập:** ẩn thanh navbar của app ChungDoi (logo + Đăng Nhập).
2. **Ảnh nền trang đầu:** ảnh trang trí (chữ Hỷ, sunburst, sao) trước đây tải từ
   chungdoi.com, nay tải về file local trong `index_files/`.
3. **Xóa icon nhắn tin:** ẩn bong bóng chat hồng góc phải dưới.
4. **Bỏ nút Xác nhận tham dự:** tắt `showRsvp` trong dữ liệu thiệp.
5. **Bản đồ tiệc cưới:** iframe Google Maps cũ dùng API key chỉ cho phép
   referer chungdoi.com nên mở bằng `file://` không hiện. Đổi sang bản đồ
   OpenStreetMap nhúng, ghim đúng tọa độ nhà trai 21.048456,106.026275
   (cần mạng mới tải được bản đồ; nút Chỉ đường vẫn mở Google Maps).
6. **Lời chúc:** form gửi về `api.chungdoi.com` nhưng API chỉ cho phép
   Origin `https://chungdoi.com` nên mở bằng `file://` gửi toàn lỗi
   "Ôi, lời chúc chưa gửi được". Nay gửi lỗi thì tự lưu vào máy người gửi
   (localStorage) và hiện ngay trong danh sách lời chúc — giống chế độ
   demo của chính ChungDoi. Lời chúc chỉ lưu trên máy người gửi, không
   gửi lên tài khoản ChungDoi.
7. **Ảnh phong bì:** sau khi trang tải xong, React đổi ảnh phong bì sang
   link `chungdoi.com/images/envelope/...` (máy chủ chặn khi không có
   Referer) nên ảnh vỡ dù file có sẵn trong source. Nay trỏ thẳng về
   file local `index_files/song_hy_green.webp`.


- Bấm `Mở thiệp` → thiệp mở đầy đủ: hero, thông tin lễ cưới, album,
  tiệc cưới 11:00 Thứ Hai 28/12/2026, đếm ngược chạy thật theo từng giây,
  lịch tháng 12, bản đồ OpenStreetMap, hộp quà mừng (QR VietQR TPBank
  09912031999 / VietinBank 101868921399), sổ lưu bút.
- 17/17 ảnh local hiện đủ; 0 lỗi `ChunkLoadError`; không còn màn hình lỗi.
- Gửi lời chúc chạy thật: bấm `GỬI LỜI CHÚC` → hiện "Cảm ơn bạn!",
  lời chúc lưu vào máy người gửi và hiện ngay trong danh sách.
- 0 request file tĩnh tới chungdoi.com khi mở thiệp (đã đo bằng Chromium thật).
- Còn lại trên console chỉ là nhiễu có sẵn của trang gốc: script quảng cáo
  Facebook (`fbq`), script bản đồ Google lưu kèm, và lỗi hydration React #418
  (đồng hồ đếm ngược trong file đã lưu bị đông cứng ở giờ lưu, khác với giờ
  thật lúc mở — React tự render lại phía client nên thiệp vẫn chạy đúng).
- `build.py` + `fixup.py`: script chạy lại được toàn bộ quá trình sửa
  (cần file gốc đã giải nén ở `../thiep-cuoi-new-goc/`).

## Đợt sửa 01/12/2026 — đám cưới 2 ngày (fix11.py)

1. **Nút bật/tắt nhạc bị ẩn:** nút nhạc của ChungDoi chỉ hiện khi tra được
   bài hát từ API `api.chungdoi.com` — mở bằng `file://` thì API bị chặn
   nên nút không hiện, nhạc không phát được. Đã thử sửa thẳng hàm tra cứu
   trong code React thì nút hiện nhưng trang crash về màn hình "Oops!"
   (lỗi hydration React #418 — nội dung phía client khác file đã lưu).
   Cách làm cuối: để nguyên code React, thêm nút nhạc riêng (góc phải dưới,
   giống nút gốc) bằng script chạy sau khi trang tải xong — bấm để phát/dừng
   file nhạc local `index_files/beautiful-in-white.mp3`.
2. **Thêm ngày 27/12/2026 lúc 15:30 (Chủ nhật):** khối Tiệc cưới giờ hiện
   cả 2 ngày theo thứ tự thời gian — 15:30 Chủ nhật 27/12/2026 rồi mới
   11:00 Thứ hai 28/12/2026. Đếm ngược vẫn đếm tới ngày chính 28/12 11:00.
3. **Lịch tháng 12:** đánh dấu tim xanh cả ngày 27 lẫn ngày 28.

Bài học kỹ thuật: đừng sửa code React kiểu `return{...}return` — thiếu dấu
`;` giữa `}` và `return` là lỗi cú pháp (trình duyệt không tự thêm `;` ở đó).
Và đừng ép component React render khác file đã lưu — React sẽ báo #418 và
có thể crash cả trang; muốn thêm nút riêng thì chèn bằng script sau khi
trang đã tải xong.

## Đợt sửa 01/12/2026 — 6 điểm theo yêu cầu (fix12.py)

1. **Nhạc tự phát:** trình duyệt chặn tự phát nhạc có tiếng khi chưa có thao
   tác nào, nên không ép phát trước khi chạm được. Cách làm: script nhạc
   thử phát ngay khi mở trang, nếu bị chặn thì phát ở lần chạm/động đầu tiên
   (thường là nút "Mở thiệp") — với người xem thì như vừa mở thiệp là nhạc
   lên. Nút nhạc vẫn bật/tắt bình thường; bấm để dừng thì không tự phát lại.
2. **Xóa header:** ẩn toàn bộ khối hero trên cùng (`WELCOME TO OUR WEDDING`
   + tên cô dâu chú rể + `LOVE NEVER FAILS`) bằng CSS. Thiệp mở ra bắt đầu
   thẳng từ thanh `THÔNG TIN LỄ CƯỚI`. (Lưu ý: đây là cách hiểu "xóa
   header" = ẩn cả khối hero; nếu chỉ muốn bỏ dòng tiếng Anh thì báo lại.)
3. **Xóa footer mẫu thiệp khi xem điện thoại:** ẩn chân trang (dấu ♡) trên
   màn hình nhỏ (≤768px) bằng media query; trên máy tính footer vẫn hiện.
4. **Album xuống dưới THÔNG TIN TIỆC CƯỚI:** dùng CSS `order` trên
   container flex của template — khối Tiệc cưới (6,7) giữ order 0 nên lên
   trước, Album (4,5) order 1, các khối sau (8–12) order 2.
5. **Nút xóa lưu bút:** mỗi lời chúc có thêm nút "Xóa" (chữ đỏ, góc dưới
   phải của thẻ lời chúc). Bấm thì xóa lời chúc khỏi localStorage và khỏi
   danh sách ngay, tải lại trang vẫn mất. Chỉ xóa được lời chúc lưu local
   (trên bản file:// toàn bộ lời chúc đều local). Gửi lời chúc mới vẫn chạy
   như cũ.
6. **Thông tin ngày 28 lên block THÔNG TIN LỄ CƯỚI:** khối ngày 28 (11:00,
   Thứ Hai 28 Tháng 12, 2026, dòng âm lịch) được chuyển khỏi khối Tiệc cưới
   và đặt ngay dưới tên cô dâu chú rể ("Cao Sơn & Phương Thảo") trong khối
   Lễ cưới. Khối Tiệc cưới chỉ còn ngày 27 (15:30 Chủ nhật 27/12); đếm
   ngược và lịch tháng 12 (tim cả 27 & 28) vẫn ở khối Tiệc cưới.

Bài học kỹ thuật: đừng chèn/xóa node trong cây React rồi hy vọng nó ở yên —
React vẽ lại là nó xóa node lạ (kể cả node clone). Muốn thêm nội dung vào
một khối React thì chèn bằng script sau khi trang tải xong kèm kiểm tra
định kỳ để chèn lại khi bị vẽ lại xóa mất; muốn ẩn một khối React thì dùng
CSS `display:none` (DOM vẫn khớp file đã lưu nên không lỗi hydration).
Nút xóa lưu bút phải đi qua đúng luồng cập nhật của React (gọi
`onCommentsUpdate` kèm marker để hàm xử lý ở renderer xóa khỏi
localStorage + state), chứ không chỉ xóa node DOM — xóa DOM thì React vẽ
lại là lời chúc hiện lại.

## Đợt sửa 01/12/2026 — 3 điểm theo phản hồi (fix13.py)

1. **Khôi phục trang bìa:** fix12 hiểu sai "xóa header" nên đã ẩn cả khối
   hero (WELCOME TO OUR WEDDING + tên cô dâu chú rể + ảnh cưới) — đó chính
   là trang bìa. Đã bỏ luật ẩn header, trang bìa hiện lại như cũ.
2. **Xóa thanh "Mẫu Thiệp" đen dưới cùng:** đó là thanh điều hướng dưới của
   app ChungDoi (`<nav class="fixed bottom-0 ...">`, 3 mục Mẫu Thiệp /
   Thiệp của tôi / Khách mời), không phải `<footer>` (dấu ♡) đã ẩn ở fix12.
   Nay ẩn luôn thanh này bằng CSS trên mọi màn hình.
3. **Thêm chữ "Lễ Thành Hôn" trước 11:00:** trong khối Lễ cưới, ngay dưới
   tên "Cao Sơn & Phương Thảo" và ngay trước giờ 11:00, thêm dòng chữ
   "LỄ THÀNH HÔN" (chữ hoa, căn giữa, cùng kiểu chữ với khối Lễ cưới).

## Đợt sửa 01/12/2026 — nhạc phát duplicate 2 lần (fix14.py)

Nguyên nhân: `ensureAudio()` chỉ tìm audio trong DOM (`getElementById`).
Khi React (hydration/re-render) gỡ audio khỏi DOM, hàm này tạo mới một
audio khác trong khi audio cũ (biến `audio` vẫn giữ) có thể vẫn đang phát
→ hai audio cùng phát một bài → nghe chồng nhau. Trên máy user (điện
thoại thật) thời điểm hydration khác sandbox nên lỗi này mới lộ ra.

Sửa: chỉ dùng duy nhất một audio — nếu audio cũ bị gỡ khỏi DOM thì gắn
lại chính audio đó (không tạo mới); trước khi phát, dừng mọi audio khác
đang phát (kể cả audio gốc của ChungDoi nếu nó bắt đầu chạy). Nút bấm
cũng dùng lại nút cũ nếu bị gỡ khỏi DOM. Đã kiểm chứng bằng cách gỡ audio
đang phát khỏi DOM rồi đợi interval chạy lại: audio gắn lại đúng là cùng
một element, phát tiếp liền mạch (không tạo mới, không phát chồng).
