# Bộ công cụ học Toán – Vật lí tương tác

Ba ứng dụng web chạy thẳng trên trình duyệt, viết bằng HTML/CSS/JavaScript thuần (mỗi ứng dụng là **một file HTML**, không cần build). Dùng để vẽ đồ thị hàm số, dựng hình học không gian và học Vật lí 10–12 bằng mô phỏng, có trợ lý AI hỗ trợ vẽ và hỏi bài.

| Ứng dụng | File | Dùng để |
|---|---|---|
| **ASTRAL X** – không gian học tập | `vatlyandhome.html` | Trang chủ: hồ sơ, mục tiêu học tập, tài liệu Vật lí, phòng Lab mô phỏng, trợ lý học tập |
| **Vẽ Đồ Thị Hàm Số 2D** | `dothi2d.html` | Vẽ và khảo sát hàm số, bất phương trình, đường thẳng, đường cong hai ẩn |
| **Vẽ Hình Học 3D** | `ungdunghinhhoc3d.html` | Dựng hình không gian, cắt thiết diện, đo góc – khoảng cách, mặt phẳng theo phương trình |

Ba ứng dụng liên kết với nhau: từ trang chủ mở được đồ thị 2D và hình học 3D, và từ hai ứng dụng này có nút quay về màn hình chính.

## Mục lục

- [Tính năng](#tính-năng)
  - [ASTRAL X (trang chủ)](#astral-x-trang-chủ--vatlyandhomehtml)
  - [Đồ thị 2D](#đồ-thị-hàm-số-2d--dothi2dhtml)
  - [Hình học 3D](#hình-học-3d--ungdunghinhhoc3dhtml)
- [Cài đặt và chạy](#cài-đặt-và-chạy)
- [Cấu hình AI](#cấu-hình-ai)
- [Phím tắt](#phím-tắt)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Công nghệ](#công-nghệ)
- [Lưu ý và giới hạn](#lưu-ý-và-giới-hạn)

---

## Tính năng

### ASTRAL X (trang chủ) – `vatlyandhome.html`

Ứng dụng một trang với các mục **Home · Profile · Projects (Mục Tiêu) · Tài liệu · Lab · Contact**.

**Hồ sơ cá nhân và tạo động lực học**
- Đăng ký / đăng nhập tài khoản (lưu trên trình duyệt).
- Tùy biến hồ sơ: ảnh bìa (mẫu gradient hoặc tải ảnh lên), ảnh đại diện và khung, tên hiển thị, giới thiệu, kiểu chữ và màu chữ của tên, bảng màu, hình nền.
- Hệ thống EXP và cấp độ, thành tích (chuỗi 3 / 7 ngày, đạt Lv.5 / Lv.10, xong 10 nhiệm vụ, thắng 5 trận).

**Mục Tiêu**
- Biểu đồ thời gian học trong tuần.
- Nhiệm vụ mỗi ngày và chuỗi ngày học liên tiếp (bỏ một ngày thì về 1).
- Bảng xếp hạng bạn bè theo chuỗi ngày (chỉ hoạt động khi có dịch vụ dữ liệu dùng chung, xem [Lưu ý](#lưu-ý-và-giới-hạn)).
- Danh sách dự án có lọc theo nhóm.

**Tài liệu**
- Kiến thức cốt lõi **Vật lí 10–12 theo chương**: đo lường và động học, các định luật Newton, công – năng lượng – động lượng, chuyển động tròn và hấp dẫn, dao động điều hoà, sóng cơ và sóng âm, điện trường – tụ điện, dòng điện không đổi, vật lí nhiệt, khí lí tưởng, từ trường, vật lí hạt nhân, kèm mục "Ghi nhớ" khi ôn tập.
- Mục "Tài liệu mới" ngay trên trang chủ.

**Lab – hơn 40 mô phỏng Vật lí**
- Cơ học: chuyển động biến đổi đều, ném ngang / ném xiên, mặt phẳng nghiêng có ma sát, va chạm và bảo toàn động lượng, chuyển động tròn đều, rơi tự do, tổng hợp lực, đòn bẩy – mômen, định luật II Newton, bảo toàn cơ năng, định luật Hooke, vệ tinh và quỹ đạo.
- Dao động và sóng: con lắc lò xo, con lắc đơn, giao thoa sóng nước, sóng dừng, sóng ngang trên dây, hiệu ứng Doppler.
- Nhiệt: khí lí tưởng, và các thí nghiệm có bảng số liệu, đồ thị và phần "tính thử với số liệu của bạn" cho **nhiệt dung riêng**, **nhiệt nóng chảy riêng**, **nhiệt hoá hơi riêng**.
- Điện – từ: lực Coulomb và điện trường, mạch điện và định luật Ohm, cảm ứng điện từ, lực từ lên dây dẫn.
- Hạt nhân: phóng xạ và chu kì bán rã; mô phỏng mức khái niệm về phản ứng dây chuyền (hệ số nhân k) phục vụ bài giảng, đi kèm bộ nguyên tắc an toàn trong dạy học.
- Mỗi mô phỏng cho chỉnh thông số trực tiếp và xem số liệu thay đổi.

**Trợ lý học tập (nút nổi)**
- Hỏi đáp Toán và Vật lí 10–12: nêu công thức kèm đơn vị và ví dụ số, giải bài từng bước, hướng dẫn dùng các mục của trang.
- Khóa Groq có thể nhập ngay trong khung chat, được lưu trên máy của người dùng.

**Khác:** giao diện sáng / tối, tìm kiếm nhanh trong trang, hiệu ứng cổng chào, form liên hệ, chế độ debug cho người phát triển.

---

### Đồ thị hàm số 2D – `dothi2d.html`

**Vẽ và nhập liệu**
- Nhập hàm số `y = f(x)`, có hỗ trợ khoảng vẽ (đoạn `[a, b]`), số π, các hàm `sin cos tan sqrt abs exp ln log`.
- **Tham số `m`**: hàm số chứa `m` vẽ được theo thanh trượt, có nút chạy hoạt hình tham số và chọn điểm đầu / cuối của `m`.
- Ô lệnh thông minh: gõ hàm số, bất phương trình hoặc phương trình hai ẩn là vẽ ngay, hoặc mô tả bằng lời để AI vẽ.
- Đồ thị mẫu phổ biến (sin, cos, bậc ba, phân thức, tham số m, bất phương trình).
- Lịch sử lệnh vẽ (↑ / ↓ trong ô nhập).

**Khảo sát hàm số**
- Đạo hàm bậc 1 và bậc 2 (bật / tắt vẽ y′, y″).
- Tự động tìm **cực trị**, **điểm uốn**, **tâm đối xứng**, tiệm cận (đứng, ngang, xiên), và **GTLN – GTNN trên đoạn [a, b]**.
- **Tiếp tuyến** tại một điểm, điểm đánh dấu kéo thả được.
- **Bảng biến thiên** tự động, lưu ảnh PNG gồm đồ thị và bảng biến thiên.
- **Biện luận số nghiệm** theo đường thẳng `y = k` (tăng giảm k) và khảo sát biến thiên theo tham số `m`.
- **Giao điểm** giữa các đồ thị (phím G).

**Bất phương trình và miền nghiệm**
- Bất phương trình một ẩn và hai ẩn, hệ bất phương trình (ngăn cách bằng dấu `;`), ví dụ `y > x^2 - 1`, `x + y <= 4; x >= 0`.
- Tô miền nghiệm, nét liền hoặc nét đứt tuỳ dấu bằng, tìm đỉnh của miền nghiệm (đa giác) với hệ bậc nhất hai ẩn, rê chuột kiểm tra điểm thuộc miền nghiệm.

**Đường thẳng theo phương trình**
- Nhập dạng tổng quát (`2x - 3y + 6 = 0`), tham số (`x = 1 + 2t; y = 3 - t`) hoặc chính tắc (`(x-1)/2 = (y+3)/(-1)`).
- Tự quy đổi giữa các dạng, hiện vectơ chỉ phương **u**, vectơ pháp tuyến **n**, hệ số góc.

**Phương trình hai ẩn x, y (đường cong)**
- Đường tròn, elip, hyperbol, parabol và mọi đường cong `F(x, y) = 0`, ví dụ `(x-1)^2 + (y+2)^2 = 9`, `x^2/4 - y^2/9 = 1`, `y^2 = 4x`, `x*y = 1`, `abs(x) + abs(y) = 3`.
- Tự nhận dạng và ghi thông số (tâm, bán kính, nửa trục, đỉnh…), báo lỗi khi phương trình vô nghiệm.
- Mỗi đường có nhãn `(C1)`, `(C2)`…, đổi màu, ẩn / hiện, xóa; tối đa 8 đường cong cùng lúc.

**Trợ lý AI**
- **AI vẽ:** mô tả bằng lời ("vẽ đường tròn tâm I(1; 2) bán kính 3", "vẽ hàm sin trên [-π, π] và tiếp tuyến tại x = 1"), AI trả về hàm số, điểm, tiếp tuyến, bất phương trình, phương trình hai ẩn và đường thẳng để app vẽ ra.
- **Khảo sát & Công thức:** khung chat gia sư giải tích 12, biết đồ thị đang mở, hiển thị công thức bằng KaTeX.
- **Nhật ký AI:** báo AI vẽ sai, tải nhật ký `.txt`, xóa nhật ký; có thể tự gửi lên Google Sheet.

**Lưu trữ và xuất**
- Hoàn tác (Ctrl+Z), xóa hết, lưu / mở dự án `.json` (Ctrl+S), lưu ảnh PNG.
- Cài đặt độ phân giải và giao diện, thu gọn bảng bên phải, bảng phím tắt.

---

### Hình học 3D – `ungdunghinhhoc3d.html`

Dựng hình không gian bằng Three.js trong hệ tọa độ **Oxyz** (mặt đáy là mặt phẳng Oxy, trục z là chiều cao).

**Dựng hình**
- Mẫu có sẵn: **chóp S.ABCD, lập phương, hình trụ, hình cầu, cầu đặc, hình nón, nón cụt, chóp cụt đều**.
- Công cụ tay: xoay, phóng to / thu nhỏ, thêm **đỉnh**, nối **cạnh**, vẽ **đường tròn** (tâm và bán kính R), **vector**, tạo **mặt phẳng** từ các đỉnh, xóa.
- Đặt tên đỉnh, ký hiệu **cạnh bằng nhau**, nhãn **góc vuông**, đo và hiện **số đo góc**, ghi độ dài cạnh.
- Nét đứt cho cạnh khuất, tô màu các mặt, phóng to / thu nhỏ cả khối.
- **Khai triển hình (lưới)** của hình chóp, lăng trụ, hình nón, nón cụt và hình trụ.

**Dựng và đo**
- Trung trực của đoạn thẳng, hạ đường vuông góc từ điểm xuống đường thẳng, dựng đường thẳng song song.
- **Khoảng cách điểm – mặt phẳng**, **đoạn vuông góc chung** của hai đường chéo nhau, **góc giữa đường thẳng và mặt phẳng**, **góc nhị diện**.
- **Trọng tâm, trực tâm, tâm đường tròn nội tiếp, ngoại tiếp** tam giác (kèm các đường đặc biệt).

**Cắt thiết diện**
- Chọn 3 điểm (đỉnh, trung điểm hoặc điểm trên cạnh) để xác định mặt phẳng cắt, thiết diện tự được tô màu (chọn màu, độ đậm).

**Mặt phẳng và đường thẳng theo phương trình**
- Mặt phẳng `ax + by + cz + d = 0` (ví dụ `x + y + z - 4 = 0`, `2x - y + 3z = 6`, `z = 0`): chỉnh màu, độ đậm, cỡ, hiện vectơ pháp tuyến, vẽ nhiều mặt cùng lúc.
- Đường thẳng dạng tham số, chính tắc, hoặc tổng quát (giao của hai mặt phẳng).

**Chế độ 2D "như vẽ trên giấy"** (phím `P`)
- Chuyển hình 3D sang hình phẳng nền trắng, nét liền / nét đứt đúng quy ước để chép vào vở hoặc đề.
- Công cụ ghi chú: di chuyển, bút tự do, đường thẳng, mũi tên, hình chữ nhật, elip, chữ, tẩy, chụp vùng.
- Chụp ảnh PNG cả khung hoặc một vùng, **sao chép ảnh để dán vào Word, Zalo…**

**Trợ lý AI**
- **AI dựng hình:** mô tả đề bằng lời ("hình chóp S.ABCD có đáy là hình chữ nhật, SA vuông góc đáy…"), AI trả về toàn bộ hình gồm đỉnh, cạnh, đường tròn, vector, ký hiệu cạnh bằng nhau, góc vuông, độ dài, góc, hình cầu đặc, mặt phẳng theo phương trình và các phép dựng (khoảng cách, góc, tâm đặc biệt). Toạ độ các điểm đặc biệt do app tự tính để chính xác.
- **Hỏi công thức:** khung chat giải toán hình học không gian lớp 11–12.
- Lịch sử lệnh vẽ, hoàn tác / làm lại, lưu và mở bản vẽ `.json`, lưu ảnh PNG.
- Cài đặt độ phân giải, tỉ lệ giao diện, chất lượng xuất ảnh, camera tự do hoặc tự động căn giữa.

---

## Cài đặt và chạy

Không cần cài thư viện hay build.

1. Tải mã nguồn về:

   ```bash
   git clone https://github.com/<ten-tai-khoan>/<ten-repo>.git
   cd <ten-repo>
   ```

2. Mở bằng một web server tĩnh bất kỳ (khuyên dùng, để các liên kết giữa ba ứng dụng hoạt động ổn định):

   ```bash
   python3 -m http.server 8000
   ```

   Rồi truy cập `http://localhost:8000/vatlyandhome.html`.

3. Hoặc mở trực tiếp từng file `.html` bằng trình duyệt hiện đại (Chrome, Edge, Firefox, Safari).

Cần Internet để tải các thư viện từ CDN (Tailwind, KaTeX, Three.js, Font Awesome, Google Fonts) và để gọi AI.

Triển khai nhanh bằng **GitHub Pages**: *Settings → Pages → Deploy from a branch* và chọn nhánh chứa các file.

## Cấu hình AI

Các tính năng AI dùng API của [Groq](https://console.groq.com/keys) (model `openai/gpt-oss-120b`). Có hai cách cung cấp khóa:

**Cách 1 – file `config.js`** đặt cạnh các file HTML:

```js
// config.js
window.APP_CONFIG = {
  GROQ_API_KEY: "gsk_...",          // khóa chung, dùng khi không có khóa riêng bên dưới

  // Tùy chọn: khóa riêng cho từng ứng dụng / chức năng
  GROQ_KEY_DRAW_2D: "",             // AI vẽ ở đồ thị 2D
  GROQ_KEY_CHAT_2D: "",             // chat khảo sát ở đồ thị 2D
  GROQ_KEY_DRAW_3D: "",             // AI dựng hình 3D
  GROQ_KEY_CHAT_3D: "",             // chat công thức ở hình học 3D
  GROQ_KEY_CHAT_VATLY: "",          // trợ lý học tập ở trang chủ
  GROQ_KEY_CHAT: "",                // khóa chat chung

  // Tùy chọn: gửi nhật ký các câu AI làm chưa tốt lên Google Sheet
  AI_LOG_SHEET_URL: ""
};
```

**Cách 2 – nhập trong giao diện:** trang chủ ASTRAL X cho dán khóa Groq vào khung chat, khóa được lưu trong `localStorage` của trình duyệt.

> **Bảo mật:** vì đây là ứng dụng chạy hoàn toàn ở phía trình duyệt, khóa trong `config.js` sẽ **lộ cho bất kỳ ai mở trang**. Đừng commit khóa thật lên repo công khai: thêm `config.js` vào `.gitignore`, chỉ đưa `config.example.js` lên GitHub, dùng khóa riêng có giới hạn và thu hồi ngay khi nghi bị lộ. Nếu triển khai công khai, nên đặt một proxy phía máy chủ giữ khóa.

Không có khóa AI, các tính năng thủ công (vẽ hàm số, nhập phương trình, dựng hình bằng tay, mô phỏng, tài liệu) vẫn dùng bình thường.

## Phím tắt

Bấm `?` trong mỗi ứng dụng để xem bảng đầy đủ.

**Đồ thị 2D**

| Phím | Chức năng |
|---|---|
| `1` – `4` | Công cụ: di chuyển / chấm điểm / tiếp tuyến / xóa điểm |
| `+` `-` / `0` | Phóng to, thu nhỏ / về gốc tọa độ |
| `←` `↑` `→` `↓` | Di chuyển hệ trục (giữ `Shift` để nhanh hơn) |
| `N` / `/` | Thêm hàm số mới / nhảy tới ô nhập |
| `K` `U` `S` | Tìm cực trị / điểm uốn / tâm đối xứng |
| `B` / `G` | Bảng biến thiên / giao điểm các đồ thị |
| `Ctrl+S` / `Ctrl+Z` | Lưu dự án / hoàn tác |
| `Shift+Delete` | Xóa hết (hoàn tác được) |

**Hình học 3D**

| Phím | Chức năng |
|---|---|
| `1` – `9` | Chọn công cụ (xoay, phóng, đỉnh, cạnh, tròn, vector, mặt, xóa, cắt thiết diện) |
| `Esc` | Hủy thao tác, quay về công cụ xoay; ở chế độ 2D thì thoát 2D, về 3D |
| `Ctrl+Z` / `Ctrl+Y` | Hoàn tác / làm lại |
| `H` / `F` | Nét đứt cạnh khuất / tô mặt phẳng |
| `P` | Xem 2D như vẽ trên giấy / quay về 3D |
| `B` / `T` | Thu mở bảng bên phải / thanh công cụ phía trên |
| `0` hoặc `Home` | Đưa camera về vị trí ban đầu |
| (Chế độ 2D) `1` – `9`, `D`, `C` | Chọn công cụ vẽ, nét đứt, chụp ảnh PNG |

## Cấu trúc thư mục

```text
.
├── vatlyandhome.html        # ASTRAL X: trang chủ, hồ sơ, tài liệu, Lab
├── dothi2d.html             # Đồ thị hàm số 2D
├── ungdunghinhhoc3d.html    # Hình học không gian 3D
├── config.js                # Khóa AI (không commit, xem phần Cấu hình AI)
├── config.example.js        # Mẫu cấu hình để đưa lên GitHub
└── settings.js              # Tệp cài đặt đi kèm đồ thị 2D (nếu có)
```

Các ứng dụng liên kết với nhau bằng đúng các tên file ở trên, vì vậy hãy giữ nguyên tên khi đổi cấu trúc.

## Công nghệ

- HTML5, CSS, JavaScript thuần (không framework, không bước build), vẽ bằng **Canvas 2D**.
- [Three.js](https://threejs.org/) r128 (OrbitControls, Line2) cho hình học 3D.
- [Tailwind CSS](https://tailwindcss.com/) (CDN), [Font Awesome](https://fontawesome.com/), Google Fonts (Inter, Be Vietnam Pro).
- [KaTeX](https://katex.org/) hiển thị công thức trong khung chat.
- [Groq API](https://groq.com/) cho trợ lý AI.

## Lưu ý và giới hạn

- **Bảng xếp hạng bạn bè** và lưu hồ sơ dùng chung của ASTRAL X cần dịch vụ dữ liệu (`db`, `user`) do nền tảng cung cấp khi chạy trên claude.ai. Khi chạy độc lập (GitHub Pages, máy cá nhân), các mục này tự ẩn đi và hồ sơ được lưu trong `localStorage` của trình duyệt.
- Đăng ký / đăng nhập ở ASTRAL X chỉ lưu trên trình duyệt, mật khẩu được băm với salt phía client. Đây là cơ chế cho mục đích học tập, **không thay thế** hệ thống xác thực thật.
- Kết quả AI có thể sai. Hãy kiểm tra lại hình vẽ và số liệu, đặc biệt với đề bài phức tạp; dùng nút báo lỗi AI (ở đồ thị 2D) để ghi lại các trường hợp chưa đúng.
- Đường cong hai ẩn ở đồ thị 2D được vẽ bằng lấy mẫu lưới: đường chỉ gồm một điểm (như `x^2 + y^2 = 0`) hoặc đường tiếp xúc không đổi dấu sẽ không hiện nét vẽ.
- Mô phỏng Vật lí phục vụ minh hoạ và học tập, không thay thế thí nghiệm thật.

## Giấy phép

Chưa chọn giấy phép. Thêm file `LICENSE` (ví dụ MIT) trước khi công khai nếu bạn muốn cho phép người khác sử dụng lại.
