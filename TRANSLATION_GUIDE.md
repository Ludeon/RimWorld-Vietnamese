# QUY CHUẨN DỊCH THUẬT & BẢNG THUẬT NGỮ RIMWORLD (VIỆT HÓA)

## 1. Văn phong & Định hướng giọng điệu (Tone & Voice)

Bản dịch chia làm **2 lớp văn bản** rõ ràng tùy theo vị trí xuất hiện trong game:

- **Lớp 1 - Giao diện, Chỉ số, Nút bấm & Cơ chế (UI / Stats / Gizmos):**
  - **Yêu cầu:** Ngắn gọn, súc tích, chuẩn xác, ưu tiên danh từ và động từ trực diện để không bị tràn khung giao diện. Tuyệt đối không tự ý thêm từ thừa (ví dụ: chỉ dùng `tổ` cho *hive*, không kéo dài thành *tổ côn trùng*).
  - **Ví dụ:** `Giường y tế`, `Cấm chặt cây`, `San lấp`, `Độ lệch hồng tâm`, `Nhiệt thần kinh`, `Chọn tổ`.

- **Lớp 2 - Cảnh báo, Hội thoại, Mô tả sự kiện & Thông báo (Alerts / Dialogs / Descriptions):**
  - **Yêu cầu:** Bụi bặm, đời thường, mang chất sinh tồn khắc nghiệt pha chút hài hước đen (dark humor) đặc trưng của RimWorld. Cho phép dùng khẩu ngữ, từ lóng tự nhiên nhưng không lạm dụng gây phản cảm.
  - **Ví dụ:** _"tuôn một tràng chửi thề vào bộ đàm rồi dập máy cái rụp"_, _"đứng mọc rêu chờ bạn chỉ hướng đi"_, _"quỵt luôn tiền thưởng"_, _"Cư dân rảnh háng"_, _"Thu hoạch toang"_.

- **Quy tắc xưng hô:**
  - Gọi người chơi là **bạn**.
  - Gọi cư dân hoặc đồng minh là **họ / người này**.
  - Gọi kẻ địch hoặc phe thù địch là **chúng / bọn chúng / đám...** (áp dụng cả trong mô tả quan hệ ngoại giao của phe thù địch).
  - Gọi động vật là **nó / chúng** (không gọi là _họ_).

- **Quy tắc giữ nguyên tên riêng & vật phẩm đặc thù:**
  - Giữ nguyên tên riêng của các bệnh, thuốc lắc, thực phẩm đặc trưng, sinh vật hư cấu (`scaria`, `yayo`, `flake`, `luciferium`, `psychoid`, `thrumbo`...) và các thuật ngữ công nghệ/khoa học viễn tưởng đã Việt hóa thông dụng (`hack`, `EMP`, `laser`, `plasma`...). Không giữ hậu tố số nhiều `-s` của tiếng Anh.

## 2. Quy tắc kỹ thuật XML & Ngữ pháp tiếng Việt

1. **Bảo toàn thẻ và biến hệ thống:**
   - Tuyệt đối không dịch, không xóa hoặc đổi tên các biến trong ngoặc nhọn (`{0}`, `{PAWN_labelShort}`, `{FACTION_name}`, `{GERUND}`, `{LAYER}`...), biến ngoặc vuông (`[PAWN_pronoun]`), các thẻ định dạng (`(*SectionTitle)...(/SectionTitle)`, `(*Name)...(/Name)`) và ký tự xuống dòng (`\n`, `\n\n`). Tuyệt đối không tự ý thêm biến lạ không có trong câu gốc tiếng Anh.

2. **Xử lý biến sở hữu (`{0_possessive}`, `{PAWN_possessive}`):**
   - Đặt biến sở hữu **ngay sau danh từ**, **KHÔNG** thêm chữ _"của"_ phía trước vì bộ ngữ pháp của game sẽ tự động chèn _"của \[Tên\]"_.
   - **Đúng:** `khu định cư {0_possessive}`, `tước hiệu {TITLE} {PAWN_possessive}`
   - **Sai:** `khu định cư của {0_possessive}` (sẽ bị lặp thành _"của của..."_).

3. **Xử lý biến danh xưng & chủ ngữ sự kiện:**
   - Không thêm chữ _"một"_ trước `{PAWN_titleIndef}` vì biến này đã mang sẵn danh xưng hoàn chỉnh.
   - Trong các tiêu đề `Caravan meeting by {0}` hoặc `Caravan demand by {0}`, biến `{0}` là **tên đoàn lữ hành của người chơi** (không phải kẻ địch).

4. **Quy tắc viết hoa / viết thường:**
   - Các thẻ có hậu tố `Lower` (như `<DyingLower>`, `<AnimalsLower>`, `<StunLower>`) hoặc cụm từ nối tiếp giữa câu bắt buộc **viết thường chữ cái đầu** (trừ danh từ riêng).
   - Không để dấu cách thừa trước dấu chấm câu, dấu chấm lửng (`...`) hoặc trước thẻ đóng XML.
5. **Chính tả & Hậu tố biến tên gọi:**
   - Giữ nguyên tuyệt đối hậu tố độ dài tên biến (`{1_labelShort}`, `{0_label}`, `{0_definite}`), không tự ý đổi sang hậu tố khác.
   - Thống nhất chính tả tiếng Việt: viết **`kỹ năng`** (không dùng *kĩ năng*); phân biệt **`dành cho`** (để riêng cho ai/cái gì) với **`giành`** (tranh giành).
## 3. Bảng thuật ngữ chuẩn (Standard Glossary)

### A. Con người, Phe phái & Ngoại giao

| Tiếng Anh (EN)       | Tiếng Việt chuẩn (VI)     | Ghi chú ngữ cảnh                                |
| -------------------- | ------------------------- | ----------------------------------------------- |
| **Colonist**         | cư dân                    | Thành viên thuộc địa của người chơi (không dịch _thực dân_) |
| **Prisoner**         | tù nhân                   |                                                 |
| **Slave**            | nô lệ                     |                                                 |
| **Refugee**          | dân tị nạn                |                                                 |
| **Wanderer / Traveler** | lữ khách               | Người qua đường / người xin gia nhập            |
| **Visitor**          | khách ghé thăm            |                                                 |
| **Warden**           | quản ngục                 | Công việc cai quản / chiêu mộ tù nhân           |
| **Handler**          | dân chăn nuôi             | Công việc thuần hóa / lùa gia súc               |
| **Rescue**           | giải cứu                  | Dùng cả trong cảnh báo và tên lệnh `Giải cứu`   |
| **Banish**           | trục xuất                 | Lệnh đuổi một người khỏi thuộc địa hoặc đoàn lữ hành |
| **Trait**            | tính cách                 | Đặc tính nhân vật (không dịch _đặc điểm_)        |
| **Bio**              | tiểu sử                   | Thẻ thông tin tiểu sử nhân vật                  |
| **Opinion**          | thiện cảm                 | Điểm quan hệ giữa hai cá nhân (không dịch _ý kiến_) |
| **Resistance**       | độ phản kháng             | Chỉ số kháng cự chiêu mộ của tù nhân            |
| **Unwavering loyalty** | trung thành tuyệt đối      | Tù nhân không thể chiêu mộ                      |
| **Faction**          | phe / phe phái            | Dùng _phe_ trong hội thoại, _phe phái_ trên UI (không dịch _bè phái_) |
| **Faction leader**   | thủ lĩnh                  |                                                 |
| **Bestower**         | sứ giả ban tước           | Sứ giả Đế chế tổ chức lễ phong tước             |
| **Settlement**       | khu định cư               | Căn cứ cố định của các phe trên bản đồ thế giới |
| **Colony**           | thuộc địa / căn cứ        | _Thuộc địa_ (chính thức), _căn cứ_ (văn nói)    |
| **Outpost**          | tiền đồn                  |                                                 |
| **Site**             | địa điểm                  | Địa điểm sự kiện/nhiệm vụ trên bản đồ thế giới  |
| **Goodwill**         | thiện chí                 | Điểm quan hệ ngoại giao giữa các phe            |
| **Natural goodwill** | thiện chí tự nhiên        |                                                 |
| **Raid**             | đột kích                  |                                                 |
| **Hostile / Hostiles** | thù địch / thế lực thù địch / kẻ thù | Dùng _chúng / bọn chúng_ khi nói về phe thù địch |
| **Permanently hostile** | thù địch không đội trời chung | Phe thù địch vĩnh viễn, không thể giảng hòa  |
| **Enemy of**         | kẻ thù của                | Thống nhất cho cả `Enemy of {0}` và `Enemy of:` |
| **Trade** | giao dịch / giao thương | Dùng _Giao dịch_ cho nút bắt đầu mua bán với phe hoặc thương nhân, _giao thương_ khi nói về hoạt động buôn bán nói chung |
| **Trade offer / Trade request** | đơn giao thương | Yêu cầu giao hàng từ một khu định cư để nhận thưởng. Lệnh hoàn tất là _Trả đơn giao thương_ |
| **Faction permission (trade) / Trading permit requirement** | tước hiệu tối thiểu để giao dịch | Điều kiện giao dịch với một phe. Đoàn lữ hành cần có người mang tước hiệu được nêu hoặc cao hơn |

### B. Phương tiện, Lữ hành & Bản đồ thế giới

| Tiếng Anh (EN)               | Tiếng Việt chuẩn (VI) | Ghi chú ngữ cảnh                                            |
| ---------------------------- | --------------------- | ----------------------------------------------------------- |
| **Transport pod / Drop pod** | khoang vận chuyển     | Thống nhất dùng chung cho cả bệ phóng và rơi tự do          |
| **Cargo pod**                | khoang hàng           | Không dịch là _thùng hàng_                                  |
| **Shuttle**                  | tàu con thoi          |                                                             |
| **Cryptosleep casket**       | kén ngủ đông          | Chỉ dùng chữ _kén_ cho loại này                             |
| **Orbital trader / Trade ship** | tàu buôn vũ trụ    | Không dịch là _thương nhân quỹ đạo_                         |
| **Caravan / Trade caravan**  | đoàn lữ hành          | Dùng thống nhất cho cả đoàn của người chơi và đoàn buôn NPC |
| **Planet layer**             | lớp hành tinh         | Dùng cho bản đồ quỹ đạo / bề mặt                            |
| **World seed / Seed**        | mã kiến tạo           | Mã tạo thế giới, dùng cả khi tạo thế giới và trong thẻ Hành tinh |
| **Biome**                    | quần xã sinh vật      |                                                             |
| **Waypoint**                 | điểm dừng chân        |                                                             |
| **Pod launcher** | bệ phóng | Công trình dùng để phóng khoang vận chuyển |
| **Fueling port** | cổng tiếp nhiên liệu | Bộ phận trên bệ phóng mà khoang vận chuyển phải nối vào |
| **Launch group** | nhóm phóng | Các khoang vận chuyển được chọn để chất hàng và phóng cùng nhau |
| **Load / Unload / Autoload** | chất hàng / dỡ hàng / tự động chất hàng | Dùng cho lệnh đưa người hoặc vật phẩm lên và xuống phương tiện |
| **Mass capacity** | tải trọng | Khối lượng tối đa đoàn lữ hành hoặc phương tiện có thể chở |
| **Form caravan / Reform caravan** | tập hợp đoàn lữ hành / tập hợp lại đoàn lữ hành | Tên lệnh trên bản đồ và tiêu đề hộp thoại tương ứng |
| **Caravan packing spot** | điểm tập kết | Nơi đoàn lữ hành gom người, hàng hóa và vật nuôi trước khi khởi hành |
| **Caravan visibility** | độ gây chú ý | Tên chỉ số cho biết đoàn lữ hành dễ bị phát hiện đến mức nào |
| **Forage for food** | kiếm thức ăn | Hoạt động tìm nguồn thức ăn trên đường hoặc khi nghỉ của đoàn lữ hành |
| **Settle / Camp** | định cư / cắm trại | Lệnh lập thuộc địa mới hoặc dựng trại tạm trên bản đồ thế giới |
| **Ship / Launch ship** | phi thuyền / phóng phi thuyền | Dùng cho phi thuyền rời hành tinh của Core |

### C. Công trình, Chăn nuôi & Vật phẩm

| Tiếng Anh (EN)               | Tiếng Việt chuẩn (VI)          | Ghi chú ngữ cảnh                          |
| ---------------------------- | ------------------------------ | ----------------------------------------- |
| **Bill**                     | công việc / việc               | Danh sách lệnh làm việc trên bếp, bàn chế tạo, lò... |
| **Nutrient paste dispenser** | máy đùn cám heo                | Giữ đúng chất hài hước đặc trưng của game |
| **Hopper**                   | phễu nạp                       |                                           |
| **Battery**                  | ắc quy                         | Thiết bị trữ điện căn cứ (không dịch _pin_) |
| **Turret**                   | trụ súng / ụ súng              | Dùng _trụ súng_ trên UI                   |
| **Throneroom**               | phòng ngai vàng                |                                           |
| **Hive**                     | tổ                             | Tổ bọ (không kéo dài thành _tổ côn trùng_) |
| **Animal pen**               | chuồng / chuồng gia súc        |                                           |
| **Pen marker**               | cọc đánh dấu chuồng            |                                           |
| **Hitching spot**            | cọc buộc gia súc / cọc gia súc |                                           |
| **Zone** | vùng | Dùng cho vùng kho chứa, vùng bãi thải, vùng trồng trọt và các vùng quy hoạch trên bản đồ |
| **Area** | khu vực | Dùng cho khu vực nhà, khu vực cho phép, khu vực chọn để sao chép quy hoạch và địa điểm trên bản đồ. Dùng _diện tích_ khi nói về độ lớn bề mặt |
| **Stockpile zone**           | vùng kho chứa                  |                                           |
| **Dumping stockpile**        | vùng bãi thải                  |                                           |
| **Growing zone**             | vùng trồng trọt                |                                           |
| **Plan**                     | quy hoạch                      |                                           |
| **Extract tree**             | bứng cây                       |                                           |
| **Drug / Drugs** | chất kích thích | Tên nhóm vật phẩm trong kho, chính sách, lệnh dùng, giao dịch và chỉ số. Trong chú giải, có thể dùng _chất này_, _mỗi liều_ hoặc tên chất khi ngữ cảnh đã rõ. Giữ _thuốc_ khi nói rõ về công dụng y tế như thuốc phòng bệnh penoxycyline |
| **Medical drug** | thuốc dùng trong y tế | Nhánh _dùng trong y tế_ của nhóm chất kích thích. Dịch theo công dụng của vật phẩm, chẳng hạn _thuốc phòng bệnh_ |
| **Drug policy / Drug policies** | chính sách dùng chất kích thích | Tên chung trong thẻ Phân công, đoàn lữ hành và hộp thoại chính sách |
| **Drug tolerance**           | mức dung nạp                   | Chỉ số dung nạp hoạt chất, tăng sau mỗi liều và giảm dần theo thời gian |
| **New addiction min tolerance** | ngưỡng dung nạp gây nghiện   | Mức dung nạp tối thiểu để một liều có thể gây nghiện |
| **Safe dose interval for adults** | khoảng nghỉ an toàn giữa các liều (người lớn) | Mốc giãn cách các liều chất kích thích để tránh mắc nghiện ở người lớn trong game |
| **High (drug effect)** | độ phê / mức phê | Dùng trong chỉ số mức phê tăng mỗi liều, tốc độ giảm độ phê và thời gian phê mỗi liều |
| **Withdrawal (drug)** | triệu chứng cai / trạng thái cai nghiện | Các triệu chứng hoặc trạng thái khi người nghiện thiếu hoạt chất |
| **Tainted (apparel)**        | ô uế                           | Quần áo lột từ xác chết                   |
| **Tattered apparel**         | trang phục rách rưới           |                                           |
| **Blight**                   | bệnh cháy lá                   |                                           |
| **Wort**                     | hèm bia                        | Nguyên liệu ủ bia                         |
| **Food** | lương thực / thức ăn | Dùng _lương thực_ cho dự trữ của thuộc địa, đoàn lữ hành và thu hoạch nói chung. Dùng _thức ăn_ cho bữa ăn cá nhân, khẩu phần vật nuôi, nguyên liệu nấu nướng và lượng thức ăn đoàn lữ hành kiếm được trên đường |
| **Food restriction / policy** | chế độ ăn / chính sách ăn uống | Thiết lập khẩu phần trong tab Phân công (không dịch là _giới hạn thức ăn_) |
| **Medicine restriction** | mức thuốc cho phép / chế độ dùng thuốc | Thiết lập loại thuốc được phép dùng trong tab Sức khỏe (không dịch là _giới hạn thuốc_) |
| **Forbid / Allow** | cấm / cho phép | Lệnh điều khiển quyền tương tác với vật phẩm. Trạng thái tương ứng là _đang cấm_ hoặc _đang cho phép_ |
| **Gather spot** | điểm tụ họp | Vị trí quanh một vật thể mà cư dân có thể tụ họp, chẳng hạn bàn ăn hoặc lửa trại |
| **Medical bed** | giường y tế | Tên chế độ sử dụng giường cho bệnh nhân trên nút và trong hướng dẫn |
| **Prisoner bed / For prisoners** | giường tù nhân / dành cho tù nhân | Tên loại giường và nhãn chuyển chế độ cho tù nhân |
| **Mortar / Shell** | súng cối / đạn pháo | Thống nhất với nhóm lệnh chiến đấu và thẻ Đạn pháo |
| **Blueprint** | bản thiết kế | Dấu đặt trước để xây công trình |
| **Monument marker** | mốc đài tưởng niệm | Vật đánh dấu khu vực xây đài tưởng niệm của nhiệm vụ |
| **Install / Reinstall / Uninstall** | lắp đặt / lắp lại / tháo gỡ | Dùng cho vật phẩm hoặc công trình có thể đóng gói và di chuyển |
| **Orbital trade beacon** | đèn hiệu giao thương quỹ đạo | Công trình xác định vùng hàng hóa có thể giao dịch với tàu buôn vũ trụ |
| **Sun lamp** | đèn mặt trời | Đèn trồng cây có lệnh tạo vùng trồng trọt theo phạm vi chiếu sáng |
| **Vent** | lỗ thông gió | Công trình có thể mở hoặc đóng để điều hòa nhiệt độ giữa các phòng |
| **Storage group / Storage settings** | nhóm lưu trữ / thiết lập kho chứa | Nhóm công trình dùng chung bộ lọc và độ ưu tiên của kho |
| **Auto refuel / Target fuel level** | tự động tiếp nhiên liệu / mức nhiên liệu mục tiêu | Thiết lập việc tự nạp và lượng nhiên liệu cư dân cần nạp tới |
| **Auto rearm / Auto rebuild** | tự động đặt lại bẫy / tự động xây lại | Dùng tên riêng cho cơ chế thay bẫy sau khi sập và thay công trình dùng một lần sau khi kích hoạt |
| **Build copy** | xây bản sao | Lệnh đặt bản thiết kế để xây một công trình giống công trình đã chọn |

### D. Trạng thái, Tâm linh, Nghiên cứu & Công nghệ cao

| Tiếng Anh (EN)              | Tiếng Việt chuẩn (VI)                     | Ghi chú ngữ cảnh                              |
| --------------------------- | ----------------------------------------- | --------------------------------------------- |
| **Sharp (armor / damage)**  | xuyên cắt / chống xuyên cắt               | Đạn bắn, mũi tên, dao kiếm, móng vuốt (không dịch _nhọn_) |
| **Blunt (armor / damage)**  | va đập / chống va đập                     | Chùy, búa, nắm đấm, chấn động (không dịch _cùn_) |
| **Heat (armor / damage)**   | nhiệt / chống nhiệt                       | Lửa, laser, plasma                            |
| **Draft / Drafted** | triệu tập / được triệu tập | Trạng thái điều khiển trực tiếp để chiến đấu. Lệnh _Undraft_ là _Hủy triệu tập_ |
| **Mental break**            | suy sụp tinh thần                         |                                               |
| **Incapacitated**           | mất khả năng hành động                    |                                               |
| **Downed**                  | gục ngã                                   |                                               |
| **Pain shock**              | sốc vì đau                                |                                               |
| **Sterile / Sterilize**     | vô sinh / thiến                       | Không dịch *sterile* là *vô tính*             |
| **Psylink**                 | liên kết tâm linh                         |                                               |
| **Psycast / Psychic power** | năng lực tâm linh                         |                                               |
| **Psyfocus**                | tinh thần lực                             |                                               |
| **Neural heat**             | nhiệt thần kinh                           |                                               |
| **Psychic drone**           | âm vang tâm linh                          |                                               |
| **Persona weapon**          | vũ khí tri giác                           |                                               |
| **Bladelink (Bonded)**      | liên kết                                  |                                               |
| **Biocoded**                | khóa sinh trắc                            |                                               |
| **Skill neurotrainer**      | ống cấy kỹ năng                           |                                               |
| **Learning speed**          | tốc độ học                                | Tốc độ nhận kinh nghiệm kỹ năng, dùng cả trong thông tin sách |
| **Mechanoid**               | robot sát thủ Mechanoid / robot Mechanoid | Giữ lại tên riêng _Mechanoid_ để dễ nhận diện |
| **Techprint**               | bản thiết kế công nghệ                    |                                               |
| **Research project**        | đề tài nghiên cứu                         | Dùng _đề tài_ thay cho _dự án_               |
| **Study**                   | khảo sát                                  | Nghiên cứu thực thể/cổ vật (không dịch _học tập_) |
| **Hack / Hacking** | hack | Giữ nguyên từ mượn _hack_ trên nút và trong mô tả. Người được chỉ định thực hiện là _người hack_ |
| **Fire at will / Hold fire** | bắn tự do / ngừng bắn | Dùng đúng tên nút trong mô tả và cảnh báo súng cối |
| **Forced target** | mục tiêu chỉ định | Mục tiêu trụ súng phải bắn liên tục chừng nào còn có thể |
| **Cooldown** | thời gian hồi / thời gian chờ | Dùng _thời gian hồi_ cho chỉ số năng lực, _thời gian chờ_ cho lệnh phóng chưa thể dùng lại |
| **Meditation spot** | điểm thiền định | Tên công trình và vị trí thiền trong các lệnh chỉ định chủ |
| **Ritual** | nghi lễ | Dùng cho sự kiện và các lệnh rời hoặc hủy |

## 4. Các lỗi dịch thô cần tránh (Do's & Don'ts)

- **Sharp / Blunt -> `xuyên cắt / va đập`** (Trong chỉ số giáp dùng _chống xuyên cắt / chống va đập_, không dịch thô là _nhọn / cùn_).
- **Trait -> `tính cách`** (Không dịch là _đặc điểm_).
- **Drug policy -> `chính sách dùng chất kích thích`** (Dùng cùng tên trên các màn hình quản lý).
- **Hive -> `tổ`** (Không dịch dài dòng thành _tổ côn trùng_).
- **Bill -> `công việc / việc`** (Bao quát cả bếp nấu, bàn rèn, lò hỏa táng; không dịch là _hóa đơn_ hay _đơn chế tạo_).
- **Chance -> `tỉ lệ`** (Không dịch là _cơ hội_ hay _xác suất_ trong các thông số UI: _tỉ lệ bắn trúng_, _tỉ lệ suy sụp_).
- **Incident -> `sự kiện`** (Không dịch là _sự cố_ trong phần thiết lập kịch bản).
- **Hit points -> `độ bền`** (Không dịch là _điểm máu_ đối với vật thể/công trình).
- **Work type -> `công việc`** (Không dịch là _loại hình lao động_).
- **Colony wealth -> `tài sản thuộc địa`** (Không dịch là _độ giàu_ hay _của cải_).
- **Offer -> `lời đề nghị`** (Trong nhiệm vụ/giao thương, không dịch là _ưu đãi_).
- **Click / Jump to -> `nhấp / chuyển tới`** (Thống nhất trên mọi hướng dẫn UI, không dùng _click_ hay _nhảy tới_).
- **Recruit -> `chiêu mộ`** (Không dịch là _tuyển dụng_ hay _chiêu hàng_).
- **Capture -> `bắt giữ`** (Không dịch máy móc là _nắm bắt_ hay _bắt buộc_).
- **A child of {AGE} -> `một đứa trẻ {AGE} tuổi`** (Không dịch nhầm thành _con của {AGE}_).
- **Brawler -> `Đấu sĩ`** (Tính cách cận chiến).
- **Teetotaler -> `Bài chất kích thích`** (Tính cách).
- **Body purist -> `Tôn thờ nguyên bản`** (Tính cách).
- **Reserved / Reserved by -> `đã bị chiếm dụng` / `đã bị {1} chiếm dụng`** (Không dịch là *dự trữ* hay *dành cho* trong trạng thái tương tác vật thể).
- **No power -> `không có điện`** (Không dịch máy móc là *không có năng lượng*).
- **No path -> `không có lối đi`** (Thống nhất trên toàn bộ thông báo, không dùng *con đường*).
- **Deconstruct / Mining -> `tháo dỡ / khai khoáng`** (Không dịch là *phá hủy / đào mỏ*).
- **Incapable of violence / shooting -> `không có khả năng bạo lực / bắn súng`** (Không dịch là *sợ bạo lực* hay *chụp*).
- **Implant (install) -> `cấy ghép`** (Không dịch là *cài đặt* như phần mềm).
- **Food / Medicine restriction -> `chế độ ăn / mức thuốc cho phép`** (Không dịch thô *restriction* là *giới hạn*).
- **Pack animal -> `thú thồ`** (Không dịch là *đàn thú*).
- **Tend -> `chữa trị / điều trị / băng bó`** (Tùy độ dài nút UI và ngữ cảnh y tế, không dịch là *chăm nom*).
- **Hack -> `hack`** (Giữ nguyên từ mượn trên cả nút bấm lẫn mô tả, không dùng *xâm nhập* hay *truy cập trái phép*).
- **Designation -> `chỉ định`** (Không nhầm lẫn với *destination / đích đến*).
- **Contents -> `Bên trong` (tiêu đề UI) / `vật phẩm bên trong` (mô tả dài)** (Không dịch máy móc là *nội dung*).