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
| **Resistance (recruitment)** | độ phản kháng | Dùng tên chỉ số trong thẻ Tù nhân và thông báo quản ngục đã đưa chỉ số về 0 |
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
| **Trade offer / Trade request** | đơn giao thương | Yêu cầu giao hàng từ một khu định cư để nhận thưởng. Dùng _Đơn giao thương_ cho tiêu đề thư và _Trả đơn giao thương_ cho lệnh hoàn tất |
| **Faction permission (trade) / Trading permit requirement** | tước hiệu tối thiểu để giao dịch | Điều kiện giao dịch với một phe. Đoàn lữ hành cần có người mang tước hiệu được nêu hoặc cao hơn |
| **Relation (faction) / Relation (personal)** | quan hệ giữa các phe / quan hệ cá nhân | Dùng _thiện chí_ khi thông báo nêu điểm số cụ thể và _quan hệ_ khi nói về thái độ ngoại giao hoặc mối quan hệ giữa nhân vật |
| **Lodger / Host** | khách ở nhờ / cho ở nhờ | Dùng khi thuộc địa từng tiếp nhận nhân vật ở tạm |
| **Enslave / Release a prisoner** | bắt làm nô lệ / phóng thích | Dùng cho lệnh hoặc thông báo liên quan đến tù nhân |
| **Ideoligion / Conversion** | tín ngưỡng / cải đạo | Dùng cho tín ngưỡng của nhân vật hoặc thuộc địa và cơ chế đổi tín ngưỡng trong Ideology |
| **Bond (human and animal) / Bonded animal** | gắn bó / vật nuôi gắn bó | Quan hệ giữa người và vật nuôi, dùng trong thông báo làm thân, giết mổ, thả về tự nhiên và thư báo tử |
| **Peace talks / Negotiator** | đối thoại hòa bình / người đàm phán | Dùng tên địa điểm trên bản đồ thế giới. Có thể rút thành _đối thoại_ trong tiêu đề thư kết quả |
| **Social (skill) / Skill level** | giao tiếp / cấp độ kỹ năng | Dùng đúng tên kỹ năng khi thông báo nhận kinh nghiệm và tên chỉ số khi ghi cấp |
| **Backstory / Childhood / Adulthood** | tiểu sử / thời thơ ấu / thời trưởng thành | Hai giai đoạn tiểu sử trên thẻ nhân vật |
| **Marriage ceremony** | hôn lễ | Dùng trong thư, thông báo và trạng thái tham dự |

### B. Phương tiện, Lữ hành & Bản đồ thế giới

| Tiếng Anh (EN)               | Tiếng Việt chuẩn (VI) | Ghi chú ngữ cảnh                                            |
| ---------------------------- | --------------------- | ----------------------------------------------------------- |
| **Transport pod / Drop pod** | khoang vận chuyển     | Thống nhất dùng chung cho cả bệ phóng và rơi tự do          |
| **Cargo pod**                | khoang hàng           | Không dịch là _thùng hàng_                                  |
| **Shuttle**                  | tàu con thoi          |                                                             |
| **Cryptosleep casket**       | kén ngủ đông          | Chỉ dùng chữ _kén_ cho loại này                             |
| **Orbital trader / Trade ship** | tàu buôn vũ trụ    | Không dịch là _thương nhân quỹ đạo_                         |
| **Caravan / Trade caravan**  | đoàn lữ hành          | Dùng thống nhất cho cả đoàn của người chơi và đoàn buôn NPC |
| **Caravan rideable age** | tuổi có thể chở người trong đoàn lữ hành | Tuổi con vật bắt đầu có thể cho người cưỡi khi đi theo đoàn |
| **Planet layer / Planet layer tag** | lớp hành tinh / mã nhận diện lớp hành tinh | Dùng cho lớp quỹ đạo hoặc bề mặt. Trong trình sửa kịch bản, ô _Mã nhận diện_ phải có giá trị riêng cho từng lớp |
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
| **Forageability** | khả năng kiếm ăn | Chỉ số quần xã sinh vật trên bản đồ thế giới, dùng cùng cách gọi trong chú giải đoàn lữ hành |
| **Tile (world map)** | ô | Đơn vị trên bản đồ thế giới, dùng trong chọn địa điểm và lập lộ trình |
| **Globe coverage** | độ bao phủ hành tinh | Phần trăm bề mặt được tạo khi tạo thế giới |
| **Caravan items tab / Inventory** | Vật phẩm / Hành trang | `TabCaravanItems` là nhãn thẻ. `CaravanItems` là tiêu đề danh sách bên trong thẻ, theo `WITabs.xml` |
| **Road / River** | đường sá / sông ngòi | Tên nhãn trên bản đồ thế giới và màn hình chọn địa điểm |

### C. Công trình, Chăn nuôi & Vật phẩm

| Tiếng Anh (EN)               | Tiếng Việt chuẩn (VI)          | Ghi chú ngữ cảnh                          |
| ---------------------------- | ------------------------------ | ----------------------------------------- |
| **Bill**                     | công việc / việc               | Danh sách lệnh làm việc trên bếp, bàn chế tạo, lò... |
| **Nutrient paste dispenser** | máy đùn cám heo                | Giữ đúng chất hài hước đặc trưng của game |
| **Nutrient paste meal** | thức ăn hỗn hợp | Tên món do máy đùn cám heo tạo ra, dùng cả ở chính sách ăn uống có sẵn |
| **Hopper**                   | phễu nạp                       |                                           |
| **Battery**                  | ắc quy                         | Thiết bị trữ điện căn cứ (không dịch _pin_) |
| **Turret / Turret rearm cost** | trụ súng / chi phí bảo trì trụ súng | Dùng _trụ súng_ cho nhóm công trình. Khi nêu ví dụ cụ thể, dùng nhãn dựng công trình như _ụ súng nhỏ_, _ụ súng tự động_ và _ụ súng nhắm_. Chi phí bảo trì bao gồm tiếp đạn hoặc thay nòng |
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
| **Chemical (drug stat)** | hoạt chất | Nhãn trong bảng chỉ số và chú giải của chất kích thích |
| **Drug policy / Drug policies** | chính sách dùng chất kích thích | Tên chung trong thẻ Phân công, đoàn lữ hành và hộp thoại chính sách |
| **Drug tolerance**           | mức dung nạp                   | Chỉ số dung nạp hoạt chất, tăng sau mỗi liều và giảm dần theo thời gian |
| **New addiction min tolerance** | ngưỡng dung nạp gây nghiện   | Mức dung nạp tối thiểu để một liều có thể gây nghiện |
| **Safe dose interval for adults** | khoảng nghỉ an toàn giữa các liều (người lớn) | Mốc giãn cách các liều chất kích thích để tránh mắc nghiện ở người lớn trong game |
| **High (drug effect)** | độ phê / mức phê | Dùng trong chỉ số mức phê tăng mỗi liều, tốc độ giảm độ phê và thời gian phê mỗi liều |
| **Withdrawal (drug) / Addiction need** | triệu chứng cai hoặc trạng thái cai nghiện / mức thỏa cơn nghiện | Dùng _mức thỏa cơn nghiện_ cho phần nhu cầu hoạt chất được đáp ứng. Khi thiếu hoạt chất, nhân vật có thể xuất hiện triệu chứng cai |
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
| **Auto refuel / Target fuel level** | tự động tiếp nhiên liệu / mức nhiên liệu mục tiêu | Dùng _mức nhiên liệu mục tiêu_ trong tên lệnh, các mức có thể chọn và dòng báo mức đã đặt |
| **Auto rearm / Auto rebuild** | tự động đặt lại bẫy / tự động xây lại | Dùng tên riêng cho cơ chế thay bẫy sau khi sập và thay công trình dùng một lần sau khi kích hoạt |
| **Build copy** | xây bản sao | Lệnh đặt bản thiết kế để xây một công trình giống công trình đã chọn |
| **Claim / Adopt** | tiếp quản / thu nhận | _Tiếp quản_ công trình hoặc vật phẩm vô chủ và _thu nhận_ động vật, dùng cả khi khu vực còn mối đe dọa |
| **Slaughter / Butchering** | giết mổ / làm thịt | _Giết mổ_ là lệnh xử lý vật nuôi sống. _Làm thịt_ là công việc lấy thịt, da và vật liệu từ xác tại bàn làm thịt. Dùng _năng suất làm thịt_ trong thiết lập người kể chuyện |
| **Shred mechanoid** | tháo rời robot Mechanoid | Công việc thu hồi vật liệu từ xác robot. Dùng _tháo rời_ theo động từ trên công thức |
| **Harvest yield** | sản lượng thu hoạch | Dùng trong thông tin cây trồng và mục điều chỉnh lượng thu hoạch của người kể chuyện |
| **Haul / Strip** | vận chuyển / lột đồ | Tên lệnh trong thẻ Kiến tạo. Dùng _lột trang phục_ khi nói rõ về vật phẩm bị lấy |
| **Release (animal)** | thả về tự nhiên | Lệnh trả vật nuôi về tự nhiên |
| **Animal bed** | giường thú nuôi | Tên chung trong điều kiện chọn chỗ nằm, gồm cả đệm ngủ cho thú |
| **Thick rock roof / Foundation** | trần đá dày / nền móng | Dùng trong thông báo tháo dỡ và xây dựng |
| **IED trap** | mìn | Tên chung của nhóm bẫy có các nhãn như _mìn EMP_, _mìn cháy_ và _mìn khói_ |
| **Fertility (terrain)** | độ màu mỡ | Chỉ số đất trên bản đồ, trong thông tin cây và trên lớp phủ |
| **Plant growth rate / Plant growth (progress)** | tốc độ sinh trưởng / mức sinh trưởng | Dùng _tốc độ_ cho mức tăng theo thời gian và _mức sinh trưởng_ cho phần cây đã lớn tới thời điểm hiện tại |
| **Fine floor** | sàn cao cấp | Phân loại sàn đáp ứng yêu cầu về nền phòng của hoàng gia |
| **Material / Stuff / Ingredients** | vật liệu / vật liệu / nguyên liệu | Vật liệu là chất liệu chế tạo hoặc xây dựng có thể ảnh hưởng đến chỉ số. Nguyên liệu là các thành phần cần cho một công thức |
| **Recipe** | công thức | Bao gồm công thức sản xuất và thao tác y tế. Danh sách lệnh giao tại bàn vẫn dùng _công việc_ |
| **Market value** | giá thị trường | Dùng cho giá của vật phẩm và giá trị sản phẩm thu được từ vật nuôi |
| **Trainability / Available training** | khả năng huấn luyện / nhiệm vụ có thể huấn luyện | Chỉ số khả năng tiếp thu và danh sách các nhiệm vụ con vật có thể học. Dùng cùng nhãn ở thẻ Huấn luyện và bảng chỉ số |
| **Wildness / Tameness** | mức hoang dã / độ thuần hóa | Mức hoang dã cho biết loài khó thuần hóa đến đâu. Độ thuần hóa của từng con có thể giảm theo thời gian |
| **Roam interval / Roaming (tame animal)** | khoảng thời gian giữa các lần đi lạc / đi lạc | Dùng _đi lạc_ cho trạng thái vật nuôi lang thang về mép bản đồ. Dùng _bỏ đi_ khi con vật rời hẳn khu vực |
| **Gestation time / Litter size** | thời gian mang thai / số con mỗi lứa | Thời gian mang thai áp dụng cả cho loài mang trứng. Số con có thể là một khoảng ngẫu nhiên |
| **Milking interval / Wool shearing interval** | khoảng cách giữa các lần vắt sữa / khoảng cách giữa các lần xén lông | Khoảng thời gian phải chờ để thu sản phẩm lần tiếp theo |
| **Room impressiveness** | ấn tượng phòng | Dùng trong bảng phân tích chỉ số và mục yêu cầu phòng |
| **Chemfuel** | nhiên liệu | Tên vật phẩm dùng cho bệ phóng và máy phát điện |
| **Reinforced barrel** | nòng súng gia cố | Tên vật phẩm dùng để chế tạo và nạp lại súng cối |
| **Marriage spot** | điểm kết hôn | Tên công trình chọn nơi làm lễ cưới |
| **Comms console** | trạm liên lạc | Công trình gọi các phe và tàu buôn vũ trụ |
| **Parka** | áo ấm | Tên trang phục trong định nghĩa vật phẩm và thư nhắc chuẩn bị mùa đông |
| **Masterwork (quality)** | cực phẩm | Bậc chất lượng vật phẩm trong `Core/Keyed/Enums.xml`. Viết _Cực phẩm_ ở tiêu đề thư chế tác |
| **Legendary (quality)** | huyền thoại | Bậc chất lượng trong `Core/Keyed/Enums.xml`. Tiêu đề thư `Legendary Work` là _Tác phẩm huyền thoại_ |
| **Monument** | đài tưởng niệm | Công trình nhiệm vụ được xây theo mốc đài tưởng niệm |
| **Ground-penetrating scanner / Long-range mineral scanner** | máy quét tầng sâu / máy quét tài nguyên tầm xa | Dùng theo nhãn công trình trong thông báo và thư phát hiện mỏ |
| **Persona core** | lõi AI | Vật phẩm hiếm dùng để đóng phi thuyền, theo nhãn vật phẩm trong Core |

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
| **Biocoded / Biocoding** | khóa sinh trắc | Trạng thái và tên chỉ số của vật phẩm chỉ người khớp dấu hiệu sinh trắc mới sử dụng được |
| **Skill neurotrainer**      | ống cấy kỹ năng                           |                                               |
| **Learning speed**          | tốc độ học                                | Tốc độ nhận kinh nghiệm kỹ năng, dùng cả trong thông tin sách |
| **Mechanoid**               | robot sát thủ Mechanoid / robot Mechanoid | Giữ lại tên riêng _Mechanoid_ để dễ nhận diện |
| **Techprint**               | bản thiết kế công nghệ                    |                                               |
| **Research project**        | đề tài nghiên cứu                         | Dùng _đề tài_ thay cho _dự án_               |
| **Study**                   | khảo sát                                  | Nghiên cứu thực thể/cổ vật (không dịch _học tập_) |
| **Hack / Hacking** | hack | Giữ nguyên từ mượn _hack_ trên nút và trong mô tả. Người được chỉ định thực hiện là _người hack_ |
| **Fire at will / Hold fire** | bắn tự do / ngừng bắn | Dùng đúng tên nút trong mô tả và cảnh báo súng cối |
| **Forced target** | mục tiêu chỉ định | Mục tiêu trụ súng phải bắn liên tục chừng nào còn có thể |
| **Cooldown** | thời gian hồi / thời gian chờ | Dùng _thời gian hồi_ cho năng lực, khiên và khoảng cách giữa các lần tấn công. Dùng _thời gian chờ_ cho lệnh phóng hoặc đặc quyền chưa thể dùng lại |
| **Melee warmup / Ranged warmup** | thời gian lấy đà / thời gian ngắm bắn | Khoảng từ lúc bắt đầu ra đòn hoặc ngắm tới lúc đánh trúng hoặc khai hỏa |
| **Melee hit chance / Direct hit chance** | tỉ lệ đánh trúng cận chiến / tỉ lệ bắn trúng trực diện | Tỉ lệ cận chiến dùng trong công thức sát thương mỗi giây. Tỉ lệ bắn trúng trực diện dùng cho phát chưa bị cản hoặc né |
| **Miss radius** | độ lệch hồng tâm | Bán kính các phát bắn có thể lệch ngẫu nhiên quanh điểm ngắm |
| **Damage per second (DPS)** | sát thương mỗi giây | Chỉ số sát thương tính theo thời gian, dùng trong phân tích vũ khí |
| **Meditation spot** | điểm thiền định | Tên công trình và vị trí thiền trong các lệnh chỉ định chủ |
| **Ritual** | nghi lễ | Dùng cho sự kiện và các lệnh rời hoặc hủy |
| **Spectate / Spectator (ritual)** | dự khán / người dự khán | Dùng cùng nhãn _Người dự khán_ trong hộp thoại nghi lễ |
| **Health condition / Pain** | vấn đề sức khỏe / cơn đau | Dùng _vấn đề sức khỏe_ trên thẻ Sức khỏe và khi giải thích ảnh hưởng lên công việc hay giao dịch. _Cơn đau_ là nhãn hiển thị mức đau |
| **Hunger rate / Sleep fall rate** | tốc độ đói / tốc độ tụt thanh Nghỉ ngơi | Cùng cách gọi _tốc độ đói_ trong thẻ Sức khỏe. Khi cần, dùng _tốc độ giảm mức no_ trong chú giải |
| **Food poisoning chance factor** | hệ số tỉ lệ ngộ độc thực phẩm | Hệ số tỉ lệ người ăn bị ngộ độc. Chỉ số khả năng người nấu gây ngộ độc là một cơ chế riêng |
| **Bleeding rate / Natural healing factor** | tốc độ mất máu / hệ số tự lành vết thương | Dùng cho chú giải trên thẻ Sức khỏe và hệ số áp dụng lên tốc độ tự lành |
| **Shambler** | xác sống | Theo nhãn trạng thái và tên sự kiện của Anomaly. Core dùng ở dòng phân tích chỉ số khi xác sống đang bò |
| **Mental state** | rối loạn tinh thần | Dùng ở nhãn tâm trạng, thông tin đoàn lữ hành, điều kiện dùng năng lực và tham dự nghi lễ. Sự kiện dẫn đến trạng thái này là _suy sụp tinh thần_ |
| **Drug binge / Overdose / Addiction** | dùng vô độ / quá liều / nghiện | Dùng _cơn dùng [tên chất] vô độ_ trong tiêu đề, _dùng [tên chất] quá liều_ khi quá liều và _nghiện [tên chất]_ khi hình thành lệ thuộc |
| **Mech cluster / Mech drop beacon** | cụm robot Mechanoid / đèn hiệu thả robot Mechanoid | Nhóm robot cùng công trình hỗ trợ và thiết bị gọi quân tiếp viện bằng khoang vận chuyển |
| **Proximity activator** | bộ kích hoạt tầm gần | Thiết bị trong cụm robot Mechanoid phản ứng khi có đối tượng tới gần |
| **Neuroquake / Neuroquake echo** | chấn động thần kinh / dư chấn thần kinh | Tên năng lực của Royalty và hậu quả làm thay đổi thiện chí |
| **Berserk** | điên cuồng | Trạng thái mất kiểm soát và tấn công, dùng theo nhãn trạng thái trong Core |
| **Manhunter pack / Animal revenge / Animal revenge chance** | đàn thú săn người / nổi điên / tỉ lệ thú nổi điên | Dùng _nổi điên_ trong thư và nhãn độ khó. Chỉ số từng loài dùng _tỉ lệ cắn trả khi bị thương_ hoặc _tỉ lệ tấn công khi thuần hóa thất bại_. Thú săn mồi chủ động săn người là một cơ chế riêng |
| **Toxic fallout / Volcanic winter / Flashstorm** | bụi độc hại / mùa đông núi lửa / bão sét | Dùng tên sự kiện và thư báo trong chú giải thiết lập thời tiết |
| **Hunting stealth** | độ kín đáo khi săn bắn | Chỉ số của thợ săn dùng khi tính tỉ lệ thú quay sang tấn công |
| **Infestation / Deep drill infestation** | côn trùng trồi lên / côn trùng trồi lên khi khoan sâu | Sự kiện côn trùng đào lên tấn công và biến thể do khoan sâu gây ra |
| **Scaria / Scaria rot chance** | scaria / tỉ lệ thối rữa do scaria | Giữ tên bệnh. Dùng tên chỉ số cho xác của sinh vật nhiễm bệnh |
| **Lung rot / Rot stink gas** | thối phổi / khí thối rữa | Tên bệnh và khí phát ra từ xác đang phân hủy |
| **Scarification / Blinding (ritual)** | lễ rạch da / lễ móc mắt | Điều kiện vai trò trong các nghi lễ của Ideology. Dùng _sẹo nghi lễ_ khi nói tới số sẹo đã có |
| **Catatonic (mental break)** | ức chế vận động | Tên cơn suy sụp trong định nghĩa trạng thái tinh thần. Có thể diễn giải nhân vật bất động trong nội dung thư |
| **Farskip** | farskip / dịch chuyển | Giữ _farskip_ khi gọi tên năng lực Royalty. Dùng _dịch chuyển_ cho thao tác hoặc thông báo ngắn |
| **Friendly fire** | bắn nhầm đồng đội | Tên thiết lập và chú giải về phát bắn trúng người cùng phe |

### E. Thời gian, giao diện & thiết lập

| Tiếng Anh (EN) | Tiếng Việt chuẩn (VI) | Ghi chú ngữ cảnh |
| --- | --- | --- |
| **Quadrum** | quý | Bốn quý trong năm dùng _Quý I_ tới _Quý IV_. Dạng ngắn dùng _Q1_ tới _Q4_. Quý dùng chung toàn hành tinh |
| **Season / Permanent summer / Permanent winter** | mùa / mùa hè quanh năm / mùa đông quanh năm | Dùng _mùa xuân_, _mùa hè_, _mùa thu_, _mùa đông_ theo khí hậu từng nơi |
| **Chronological age / Biological age / Chronological birthday** | tuổi theo lịch / tuổi sinh học / sinh nhật theo lịch | Tuổi theo lịch tính cả thời gian ngủ đông. Tuổi sinh học dừng tăng trong lúc ngủ đông |
| **Day / Hour / Minute / Second / Year (abbreviations)** | ng / h / ph / s / n | Ký hiệu ngắn đi sau số ở chuỗi thời lượng |
| **Days / Hours / Seconds (unit labels)** | ngày / giờ / giây | Dạng đơn vị viết thường dùng trong chuỗi thời gian. Game tự chèn khoảng trắng trước `SecondsLower` |
| **AM / PM** | SA / CH | Hậu tố khi dùng đồng hồ 12 giờ |
| **Storyteller / Playstyle** | người kể chuyện / lối chơi | Dùng khi chọn hoặc thay đổi thiết lập điều phối sự kiện và độ khó |
| **Scenario / Scenario editor** | kịch bản / trình sửa kịch bản | Tên màn hình chọn và tùy chỉnh kịch bản trước khi chơi |
| **Permanent game condition / Disable incident** | điều kiện vĩnh viễn / tắt sự kiện | Dùng ở tóm tắt kịch bản cho hiệu ứng duy trì lâu dài và sự kiện được chặn. Nhãn trạng thái dùng _Sự kiện bị tắt_ |
| **Stat multiplier / Stat offset** | hệ số / mức cộng trừ | Hệ số dùng để nhân chỉ số. Mức cộng trừ là lượng điều chỉnh trực tiếp vào chỉ số |
| **Recreation type / Recreation tolerance** | loại hình giải trí / độ lờn | Dùng trong bảng chỉ số và cảnh báo giải trí. Độ lờn giảm khi cư dân dành thời gian thức mà không lặp lại cùng loại hình |
| **Commitment mode / Reload anytime mode** | Chế độ cam kết / Chế độ tải lại tự do | Tên hai chế độ lưu được chọn khi bắt đầu |
| **Wealth-independent progress mode / Adaptation score** | Tiến trình theo thời gian / điểm thích ứng | Hai thiết lập của người kể chuyện. Tiến trình theo thời gian dùng tuổi thuộc địa thay cho tài sản khi tính mối đe dọa. Điểm thích ứng tăng theo thời gian và giảm khi chịu tổn thất |
| **Load game / Load save** | tải bản lưu | Dùng cho lệnh mở danh sách bản lưu. Nút xác nhận trong danh sách là _Tải_ |
| **Mods / Load (mod) / Auto-sort mods / Package ID** | mod / nạp / tự sắp xếp mod / ID gói | Dùng _nạp_ cho thứ tự áp dụng mod, _tải_ cho việc lấy tệp. Giữ nguyên khóa `packageId` trong ví dụ cấu hình |
| **Translation report / Cleanup translation files** | báo cáo bản dịch / dọn dẹp tệp bản dịch | Dùng nhất quán giữa nút, tiến trình và thông báo của công cụ dịch |
| **Wiki / Official wiki** | Wiki / Wiki chính thức | Dùng _Wiki RimWorld_ khi gọi tên trang trong chú giải |
| **Web browser** | trình duyệt | Dùng _mở trình duyệt_ trong chú giải của nút mở trang web bên ngoài |
| **Menu (in-game button) / Options / Main menu** | Tùy chọn / Cài đặt / menu chính | _Tùy chọn_ mở mục lưu, tải và thoát khi đang chơi. _Cài đặt_ mở phần thiết lập trò chơi. Dùng _menu chính_ trong nút quay về, hướng dẫn đổi ngôn ngữ và mục chọn hình nền |
| **Enable / Disable (UI buttons)** | Bật / Tắt | Nút bật tắt mod hoặc tính năng. Hai bản khai báo khóa `Disable` trong Core dùng cùng nhãn |
| **Credits / UI scale** | ghi công / tỉ lệ giao diện | Tên menu ghi tên người đóng góp và thiết lập độ lớn giao diện |
| **Shared mods (mod mismatch)** | mod chung của hai danh sách | Nhóm mod xuất hiện trong cả danh sách đang dùng và danh sách của bản lưu |

### F. Tên tính cách nhân vật

Tra nhãn trong `Core/DefInjected/TraitDef/Traits_Singular.xml` và `Core/DefInjected/TraitDef/Traits_Spectrum.xml` trước khi dịch tên tính cách trong cảnh báo, kịch bản, suy nghĩ và lý do suy sụp.

| Tiếng Anh (EN) | Tiếng Việt chuẩn (VI) | Ghi chú ngữ cảnh |
| --- | --- | --- |
| **Brawler** | đấu sĩ | Tính cách thiên về cận chiến. Dùng _vũ khí tầm xa_ trong cảnh báo vì cơ chế áp dụng cho cả cung và súng |
| **Asexual** | vô tính | Tên tính cách theo `Traits_Singular.xml`. Trong câu thông báo có thể dùng _là người vô tính_ |
| **Psychopath** | thái nhân cách | Tên tính cách theo `Traits_Singular.xml`, dùng cả khi nhân vật tự xưng |
| **Teetotaler** | bài chất kích thích | Tính cách tránh rượu bia và chất kích thích dùng để giải trí |
| **Chemical interest / Chemical fascination** | mê chất kích thích / cuồng chất kích thích | Hai bậc tính cách. Phân biệt với trạng thái nghiện |
| **Body purist / Body modder** | tôn thờ nguyên bản / tín đồ độ chế | Dùng các nhãn này trong suy nghĩ về bộ phận cơ thể nhân tạo |
| **Nudist** | cuồng khỏa thân | Tên tính cách. _Trần trụi_ là tên chính sách trang phục có sẵn. _Chủ nghĩa khỏa thân_ là lý do chung khi yêu cầu trang phục bị bỏ do tính cách hoặc tín ngưỡng |
| **Pyromaniac** | cuồng phóng hỏa | Dùng trong tên tính cách và suy nghĩ về vũ khí gây cháy |
| **Tortured artist** | nghệ sĩ sầu đời | Dùng cho tên tính cách, suy nghĩ trừ tâm trạng và lý do có cảm hứng sáng tạo |
| **Depressive** | trầm cảm kinh niên | Dùng cho tên tính cách và suy nghĩ trừ tâm trạng |
| **Careful shooter / Trigger-happy** | bắn cẩn thận / bắn ẩu | Dùng nhãn của nhóm `ShootingAccuracy`. Mô tả có thể diễn đạt cách ngắm và bắn tự nhiên |
| **Psychically hypersensitive / Psychically sensitive** | cực kỳ yếu bóng vía / yếu bóng vía | Nhãn hai bậc tính cách có độ nhạy tâm linh cao |
| **Psychically dull / Psychically deaf** | nặng vía / vía nặng như chì | Theo hai nhãn độ nhạy tâm linh thấp trong `Traits_Spectrum.xml`. Dùng _vía nặng như chì_ trong thông báo cấy ghép và chọn mục tiêu. Khi bản gốc nêu giá trị chỉ số, dùng _độ nhạy tâm linh bằng 0_ |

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