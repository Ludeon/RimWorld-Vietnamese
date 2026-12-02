# QUY CHUẨN DỊCH THUẬT & BẢNG THUẬT NGỮ RIMWORLD (VIỆT HÓA)

## 1. Văn phong & Định hướng giọng điệu (Tone & Voice)

Bản dịch chia làm **2 lớp văn bản** rõ ràng tùy theo vị trí xuất hiện trong game:

- **Lớp 1 - Giao diện, Chỉ số, Nút bấm & Cơ chế (UI / Stats / Gizmos):**
  - **Yêu cầu:** Ngắn gọn, súc tích, chuẩn xác, ưu tiên danh từ và động từ trực diện để không bị tràn khung giao diện. Tuyệt đối không tự ý thêm từ thừa (ví dụ: chỉ dùng `tổ` cho *hive*, không kéo dài thành *tổ côn trùng*).
  - **Ví dụ:** `Giường y tế`, `Cấm chặt cây`, `San lấp`, `Độ lệch hồng tâm`, `Nhiệt thần kinh`, `Chọn tổ`.

- **Lớp 2 - Cảnh báo, Hội thoại, Mô tả sự kiện & Thông báo (Alerts / Dialogs / Descriptions):**
  - **Yêu cầu:** Dùng tiếng Việt tự nhiên và sát nghĩa. Giữ mức độ trang trọng, cảm xúc và hài hước có trong câu gốc. Tránh thêm lời tục, tiếng lóng, câu đùa hoặc lời chế giễu. Với cảnh báo và thông báo, nêu rõ tình huống và việc người chơi có thể làm.
  - **Ví dụ:** _“buông lời xúc phạm qua bộ đàm rồi ngắt kết nối”_, _“đoàn lữ hành đang chờ”_, _“thu hoạch thất bại”_.
  - **Suy nghĩ:** Dùng nhãn ngắn trên thẻ Nhu cầu và Xã hội. Viết mô tả như lời nhân vật tự nhủ, thường xưng _mình_. Với các chuỗi cùng nhóm, giữ rõ lý do thay đổi tâm trạng hoặc thiện cảm và mức độ tăng dần theo nguồn. Ưu tiên câu tự nhiên và sát ý gốc. Giữ mức cảm xúc của nguồn, tránh thêm lời tục, câu đùa hoặc chi tiết ngoài bản gốc.
  - **Tiểu sử:** Kể bằng lời tự nhiên, phù hợp với hoàn cảnh của nhân vật. Có thể đổi trật tự câu để giữ rõ ý và nhịp kể của bản gốc. Giữ đủ biến và các chi tiết làm nên câu chuyện. Ưu tiên động từ cụ thể, như _đi móc túi giữa hai suất diễn_ hoặc _mặc cả sao cho có lời_. Đọc lại với tên và đại từ giả để chỉnh nhịp câu. Đoạn kể việc mưu sinh, chuyện lính tráng hay chuyện trẻ con dùng lời hợp với cảnh của nhân vật.

- **Quy tắc xưng hô:**
  - Gọi người chơi là **bạn**.
  - Gọi cư dân hoặc đồng minh là **họ** hoặc dùng tên, vai trò của nhân vật khi câu cần chỉ rõ.
  - Trong tên nghề và biệt danh, ưu tiên từ chỉ vai trò gọn như _hộ vệ_, _thợ_, _tay_, _dân_ hoặc _nhà_. Trong đoạn kể, lược chữ _người_ khi câu đã rõ ai đang làm gì. Dùng _người_ khi cần chỉ đúng đối tượng, như _người chơi_, _người tham gia_, _người thân_, _loài người_ hay một số lượng cụ thể.
  - Gọi kẻ địch hoặc phe thù địch là **chúng / bọn chúng / đám...** (áp dụng cả trong mô tả quan hệ ngoại giao của phe thù địch).
  - Gọi động vật là **nó / chúng** (không gọi là _họ_).

- **Quy tắc giữ nguyên tên riêng & vật phẩm đặc thù:**
  - Giữ nguyên tên riêng của nhân vật, địa danh và tên riêng trong tiểu sử. Có thể dịch tước hiệu đi cùng tên, như _Vua Sand_ trong `DromedaryKnight37`. Giữ _Sandy Boomrat_ và _Ceti V_ theo nguồn.
  - Giữ nguyên tên riêng của các bệnh, thuốc lắc, thực phẩm đặc trưng, sinh vật hư cấu (`scaria`, `yayo`, `flake`, `luciferium`, `psychoid`, `thrumbo`...) và các thuật ngữ công nghệ/khoa học viễn tưởng đã Việt hóa thông dụng (`hack`, `EMP`, `laser`, `plasma`...). Không giữ hậu tố số nhiều `-s` của tiếng Anh.

## 2. Quy tắc kỹ thuật XML & Ngữ pháp tiếng Việt

1. **Bảo toàn thẻ và biến hệ thống:**
   - Tuyệt đối không dịch, không xóa hoặc đổi tên các biến trong ngoặc nhọn (`{0}`, `{PAWN_labelShort}`, `{FACTION_name}`, `{GERUND}`, `{LAYER}`...), biến ngoặc vuông (`[PAWN_pronoun]`), các thẻ định dạng (`(*SectionTitle)...(/SectionTitle)`, `(*Name)...(/Name)`) và ký tự xuống dòng (`\n`, `\n\n`). Tuyệt đối không tự ý thêm biến lạ không có trong câu gốc tiếng Anh.
   - Với biểu thức chọn theo giới tính trong tiểu sử, giữ tên biến và dấu phân nhánh. Game chọn văn bản giữa hai nhánh, nên `{PAWN_gender ? Boy : Girl}` có thể viết thành `{PAWN_gender ? Cậu bé : Cô bé}`. Trong `[PAWN_objective]self`, phần `self` là chữ thường đi sau biến. Có thể diễn đạt thành _chính `[PAWN_objective]`_ hoặc _riêng `[PAWN_objective]`_ tùy câu.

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
| **Refugee / War refugee** | dân tị nạn / dân tị nạn chiến tranh | Dùng _Dân tị nạn chiến tranh_ cho nhãn dài của tiểu sử và _Dân tị nạn_ cho nhãn ngắn cũng như vai trò trong giao diện |
| **Wanderer / Traveler** | lữ khách               | Người qua đường / người xin gia nhập            |
| **Wild man / Wild woman** | dân hoang dã | Tên người sống giữa thú hoang. Dùng cùng nhãn ở bảng chỉ số và các dạng giới tính, số ít, số nhiều trong định nghĩa nhân vật |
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
| **Bond (human and animal) / Bonded animal** | gắn bó / vật nuôi gắn bó | Quan hệ giữa người và vật nuôi. Dùng trong suy nghĩ, thông báo làm thân, giết mổ, thả về tự nhiên và thư báo tử |
| **Lost / Died (thoughts)** | mất tích / qua đời hoặc mất | Dùng _mất tích_ với người thân, bạn bè hoặc vật nuôi chưa biết còn sống hay đã chết. Khi nguồn nói chung về việc thuộc địa mất một thành viên, có thể dùng _mất một cư dân_ |
| **Loved one / Lover** | người thương hoặc người thân yêu / người yêu | _Loved one_ có thể là người thân, người yêu hoặc bạn đời. _Lover_ dùng cho quan hệ yêu đương |
| **Affair / Cheated on** | ngoại tình / bị phản bội | Dùng _ngoại tình sau lưng tôi_ trong nhãn thiện cảm và _bị {0} phản bội_ trong suy nghĩ của người bị phản bội |
| **Euthanize / Execution / Organ harvesting** | trợ tử / hành quyết / lấy nội tạng | Dùng _trợ tử_ theo thông báo thay đổi thiện chí. Khi mô tả nói đến các bộ phận nói chung, có thể dùng _lấy bộ phận cơ thể_ |
| **Peace talks / Negotiator / Combat negotiator** | đối thoại hòa bình / đàm phán gia / đàm phán gia thời chiến | Dùng _Đối thoại hòa bình_ cho tên địa điểm và _Đàm phán gia_ cho vai trò trong giao dịch hoặc đối thoại. `CombatNegotiator31` dùng _Đàm phán gia_ làm nhãn ngắn |
| **Social (skill) / Skill level** | giao tiếp / cấp độ kỹ năng | Dùng đúng tên kỹ năng khi thông báo nhận kinh nghiệm và tên chỉ số khi ghi cấp |
| **Backstory / Childhood / Adulthood** | tiểu sử / thời thơ ấu / thời trưởng thành | Hai giai đoạn tiểu sử trên thẻ nhân vật |
| **Chef / Star chef (backstory)** | đầu bếp / đầu bếp có tiếng | Dùng _bếp trưởng có tiếng_ trong tiểu sử `Chef52` theo nhãn _Bếp trưởng_ của nhân vật |
| **Low-wage worker / Grunt / Farmhand** | làm thuê lương bèo / chân làm thuê / chân làm thuê ở nông trại | Dùng _Làm thuê lương bèo_ cho nhãn dài của `LowWageWorker7`. Nhãn ngắn là _Chân làm thuê_. Dùng _chân phụ hồ_ khi `grunt` chỉ người làm thuê ở công trường |
| **Manual labor / Dumb labor / Grunt work** | việc tay chân / việc tay chân / việc lặt vặt | _Việc tay chân_ theo nhãn hạn chế công việc trong `WorkTags.xml`. Có thể dùng _việc nặng_ hoặc _việc lặt vặt_ trong tiểu sử tùy nhân vật phải làm gì |
| **Tribal / Tribe member / Tribe child** | dân bộ tộc / dân bộ tộc / trẻ trong bộ tộc | Dùng _bộ tộc_ cho cộng đồng trong tiểu sử và nhãn phe. Dùng tên nghề khi nhân vật có nghề riêng |
| **Lordling / Lady (childhood) / Squire** | cậu ấm / tiểu thư / tiểu đồng hoặc hiệp sĩ tập sự | _Cậu ấm_ và _tiểu thư_ cho con nhà quý tộc. `Squire` dùng _tiểu đồng_ khi đi theo hầu hiệp sĩ và _hiệp sĩ tập sự_ khi nói tới người đang học để trở thành hiệp sĩ |
| **Cult / Cult child / Cult kid (backstory)** | giáo phái / trẻ dị giáo / trẻ dị giáo | Dùng _Trẻ dị giáo_ cho cả hai nhãn của `CultChild3`. Trong mô tả, gọi nhóm đó là _giáo phái_ |
| **Shop kid / Shopkid (backstory)** | nhóc trông tiệm / nhóc bán hàng | Nhãn dài và ngắn của `ShopKid36`, đứa trẻ đứng tiệm thay mẹ và học được cách mặc cả |
| **Frightened child / Scared (backstory)** | đứa trẻ nhát cáy / nhát cáy | Dùng cho nhãn dài và ngắn của `FrightenedChild43`. Tên tính cách _Wimp_ là _mỏng manh dễ vỡ_ |
| **Street urchin / Street kid / Scavenger (backstory)** | trẻ bụi đời / trẻ đường phố / dân nhặt đồ | Dùng _trẻ lang thang_ khi vai trò ngắn gọn hơn. Có thể gọi _tay bới phế tích_ khi mô tả người kiếm sống bằng việc lục tìm trong phế tích |
| **Space pirate / Space marine / Space navy** | hải tặc không gian / lính đổ bộ không gian / hạm đội không gian | Với `marine` chỉ quân chủng thông thường, dùng _lính thủy đánh bộ_. Nhãn ngắn của các tiểu sử Space Marine là _Lính đổ bộ_. Hải tặc hoạt động trên biển có thể gọi là _cướp biển_ |
| **Combat engineer / AWOL soldier / Defector / Prisoner of war** | công binh / lính đào ngũ / kẻ đào tẩu / tù binh chiến tranh | Dùng _đào ngũ_ khi tự ý bỏ quân ngũ và _đào tẩu_ khi bỏ trốn khỏi phe hoặc chính quyền. Nhãn ngắn của `PrisonerOfWar2` là _Tù binh_ |
| **Human trafficker / Trafficker (backstory)** | kẻ buôn người / tay buôn [mặt hàng] | Xem nhân vật buôn thứ gì trong mô tả. `SpaceTrafficker68` dùng _tay buôn vũ khí_ |
| **Drug mule / Mule (backstory)** | chân chạy hàng cấm / chân chạy hàng | Dùng cho người bị sai mang hàng cấm cho một băng nhóm. Trong mô tả, gọi đúng tên thứ họ phải mang, như _chất F_ ở `DrugMule80` |
| **Cave builder / Factory drone** | thợ khoét hang / công nhân dây chuyền | Nhãn nghề trong tiểu sử. _Thợ khoét hang_ làm cả hệ thống hang cho bộ tộc. _Công nhân dây chuyền_ làm trong xưởng ở thành phố công nghiệp |
| **Game developer / Game tester / Tinkerer** | dân làm game / kiểm thử viên game / tay mê mày mò | Dùng _Kiểm thử game_ cho nhãn ngắn của `GameTester77`. Có thể gọi theo nghề cụ thể khi nhân vật mày mò sửa máy hay chế tạo đồ |
| **Clone / Clone-farmed / Clone farmer / Cloner** | bản sao hoặc người nhân bản / nuôi ở trại nhân bản / bản sao đào thoát / bản sao | `CloneFarmer58` chính là một bản sao từng bị giao việc trong trại rồi trốn đi. Nhãn ngắn là _Bản sao_ |
| **Plague doctor** | bác sĩ chống dịch | Dùng khi tiểu sử nói tới người chữa bệnh trong một đợt dịch chưa rõ tên |
| **Xenohuman** | người biến đổi gen | Dùng khi tiểu sử nói tới một người hoặc một nhóm người mang biến đổi gen, như nhóm đột kích |
| **Castaway** | kẻ sống sót sau vụ rơi tàu / kẻ sống sót sau thảm họa phi thuyền | `Castaway57` sống sót sau vụ rơi tàu. Tàu của `Castaway81` bị phá hủy và nhân vật phải sống một mình trên hành tinh hoang. Nhãn ngắn là _Kẻ sống sót_ |
| **Deep space miner / Miner** | thợ khai khoáng không gian / thợ mỏ | Nhãn dài và ngắn cho nhân vật làm trên giàn khai khoáng tiểu hành tinh |
| **Human computer / Computer (backstory)** | bậc thầy tính nhẩm / tay tính nhẩm | Dùng hai nhãn này cho `HumanComputer83`, người tính nhẩm giỏi được giao trông sổ thu chi. `Computer80` dùng _Nhóc giỏi thuật toán_ và _Nhóc tính toán_ |
| **Space tactician / Tactician** | chiến thuật gia không gian / chiến thuật gia | Dùng cho vai trò cầm quân trong hạm đội không gian |
| **Taxonomist** | chuyên gia phân loại sinh vật | Dùng cho người nhận diện và phân loại sinh vật. Nhãn ngắn trong tiểu sử là _Nhà sinh học_ |
| **Aromatherapist / Therapist (backstory)** | thầy thuốc hương liệu / thầy thuốc | Dùng cho tiểu sử trị liệu bằng tinh chất thực vật và mùi hương |
| **Coliseum fighter / Guardian** | đấu sĩ / hộ vệ | Dùng _hộ vệ_ cho vai trò che chở, bảo vệ ai đó. _Vệ binh_ dùng khi nhân vật thuộc một đội lính bảo vệ |
| **Deep space surveyor / Surveyor** | chuyên gia khảo sát không gian / chuyên gia khảo sát | Dùng cho vai trò khảo sát hành tinh ở vùng xa ngoài không gian |
| **Discharged soldier / Orbital reservist** | lính xuất ngũ / lính dự bị quỹ đạo | Nhãn ngắn của `OrbitalReservist22` là _Lính dự bị_. Nhân vật đóng tại một căn cứ trên quỹ đạo |
| **Exotic chef / Fearful chef** | đầu bếp lập dị / đầu bếp sợ lửa | Trong `FearfulChef49`, vụ cháy khiến nhân vật thề tránh xa bếp. Cả hai dùng nhãn ngắn _Đầu bếp_ |
| **Explorer-writer / Flaneur / Lone traveler** | nhà văn kiêm nhà thám hiểm / dân rong phố / lữ khách độc hành | _Dân rong phố_ gợi kiểu đi dạo, la cà qua phố xá và quán cà phê |
| **Forest prowler / Fugitive** | tay rình rập trong rừng / kẻ bị truy lùng | Nhãn ngắn lần lượt dùng _Tay rình mồi_ và _Kẻ chạy trốn_. Dùng _bị truy nã_ khi nguồn nêu lệnh hoặc tình trạng truy nã |
| **Graphic designer / Software developer / Streamer** | dân thiết kế đồ họa / lập trình viên phần mềm / streamer | Nhãn ngắn dùng _Dân thiết kế_, _Lập trình viên_ hoặc _Streamer_ |
| **Hired assassin / Deathjack / Serial murderer** | sát thủ hợp đồng / Tử thần / sát nhân hàng loạt | _Tử thần_ là cấp bậc của hội sát thủ trên Ceti V trong `PoliticalAssassin46` |
| **Language analyst / Linguist / Planetary diplomat** | nhà ngôn ngữ học / nhà ngôn ngữ học / nhà ngoại giao liên hành tinh | `LanguageAnalyst27` giải mã liên lạc của địch. `PlanetaryDiplomat7` làm ngoại giao giữa các hành tinh |
| **Marble doctor** | bác sĩ thời loạn | Nhãn theo chuyện cứu chữa trên một hành tinh bị bom tàn phá trong `MarbleDoctor99` |
| **Mindwipe / Brainwash** | xóa ký ức / tẩy não | Dùng _xóa ký ức_ khi thao tác nhắm vào trí nhớ. _Nhồi sọ_ gợi việc ép học một hệ tư tưởng |
| **Pirate sympathizer / Raider king** | tay theo chân hải tặc / trùm ăn cướp | _Raider_ trong `RaiderKing38` chỉ đám cướp nói chung. Nhãn ngắn của tiểu sử đó là _Tay cướp_ |
| **Rimworld exile / Humanitarian** | dân lưu đày ra rimworld / nhà hảo tâm | Nhãn ngắn của `RimworldExile32` là _Dân lưu đày_ |
| **Spy / Espionage / Agent** | gián điệp / hoạt động gián điệp / đặc vụ | Dùng _gián điệp_ cho vai trà trộn, moi tin, và _đặc vụ_ cho nhân vật thi hành nhiệm vụ của tổ chức. Dùng _nội gián_ khi đã cài vào phe bên mình, như sự kiện lộ diện. `Agent` chỉ chất hay nguyên liệu dùng _chất_ hoặc _tác nhân_ theo ngữ cảnh |
| **Marriage ceremony** | hôn lễ | Dùng trong thư, thông báo và trạng thái tham dự. Trong lời tự nhủ có thể gọi buổi lễ là _đám cưới_ |
| **Gathering / Party / Concert / Speech** | buổi tụ họp / buổi tiệc / buổi hòa nhạc / bài phát biểu | Dùng theo nhãn và thông báo của sự kiện. Nhãn ký ức có thể rút _dự buổi tiệc_ thành _dự tiệc_ |
| **Breakup / Marriage proposal / Romance attempt** | chia tay / cầu hôn / thử tán tỉnh | Nhãn tương tác trong nhật ký. Thư có thể dùng _lời cầu hôn_. Lệnh trực tiếp dùng _Tán tỉnh_ |
| **Chitchat / Deep talk** | tán gẫu / tâm sự | Hai nhãn trò chuyện trong nhật ký. Có thể dùng _trò chuyện_ khi nói chung về việc nói chuyện với nhau |
| **Insult / Kind words / Slight** | xúc phạm / lời khen / nói móc | Ba nhãn tương tác trong nhật ký. Lời kể có thể dùng _chửi xéo_, _tấm tắc khen_ hoặc _khen đểu_ theo từng câu gốc |
| **Try to get to know (Build rapport) / Recruit attempt** | tìm cách làm thân / thử chiêu mộ | Nhãn tương tác với tù nhân. Dùng _giảm độ phản kháng_ khi nguồn nói đến chỉ số hoặc công việc quản ngục tương ứng |

### B. Phương tiện, Lữ hành & Bản đồ thế giới

| Tiếng Anh (EN)               | Tiếng Việt chuẩn (VI) | Ghi chú ngữ cảnh                                            |
| ---------------------------- | --------------------- | ----------------------------------------------------------- |
| **Transport pod / Drop pod** | khoang vận chuyển     | Thống nhất dùng chung cho cả bệ phóng và rơi tự do          |
| **Cargo pod**                | khoang hàng           | Không dịch là _thùng hàng_                                  |
| **Escape pod** | khoang thoát hiểm | Khoang dùng để thoát khỏi phi thuyền, theo phần mở đầu kịch bản Core |
| **Shuttle**                  | tàu con thoi          |                                                             |
| **Cryptosleep casket**       | kén ngủ đông          | Dùng _kén_ cho thiết bị này trong nhóm phương tiện và thiết bị ngủ đông                             |
| **Orbital trader / Trade ship** | tàu buôn quỹ đạo / tàu buôn | Dùng _tàu buôn quỹ đạo_ trong giao dịch qua đèn hiệu và thông báo tàu bay qua. Dùng _tàu buôn_ khi câu kể chỉ một tàu buôn nói chung |
| **Caravan / Trade caravan**  | đoàn lữ hành          | Dùng thống nhất cho cả đoàn của người chơi và đoàn buôn NPC |
| **Ambush / Manhunter ambush** | phục kích / thú săn người phục kích | Thư gọi đoàn lữ hành là bên _bị phục kích_. Dùng _Đoàn lữ hành bị thú săn người phục kích_ khi thủ phạm là thú săn người |
| **Caravan rideable age** | tuổi có thể chở người trong đoàn lữ hành | Tuổi con vật bắt đầu có thể cho người cưỡi khi đi theo đoàn |
| **Space / Deep space / Orbital** | không gian hoặc ngoài không gian / vùng xa ngoài không gian / quỹ đạo | Ưu tiên _không gian_ trong tên nghề, căn cứ, phương tiện và hoạt động ngoài khí quyển. Dùng _quỹ đạo_ khi có chuyển động quanh hành tinh. Dùng _vũ trụ_ cho `universe` hoặc `cosmos` và trong thuật ngữ _hàng không vũ trụ_ |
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
| **Ship / Spacecraft / Launch ship** | phi thuyền / phi thuyền / phóng phi thuyền | Dùng _phi thuyền_ cho tàu bay ngoài không gian. Trong đoạn kể đã rõ loại tàu, có thể rút thành _tàu_ |
| **Forageability** | khả năng kiếm ăn | Chỉ số quần xã sinh vật trên bản đồ thế giới, dùng cùng cách gọi trong chú giải đoàn lữ hành |
| **Tile (world map)** | ô | Đơn vị trên bản đồ thế giới, dùng trong chọn địa điểm và lập lộ trình |
| **Globe coverage** | độ bao phủ hành tinh | Phần trăm bề mặt được tạo khi tạo thế giới |
| **Caravan items tab / Inventory** | Vật phẩm / Hành trang | `TabCaravanItems` là nhãn thẻ. `CaravanItems` là tiêu đề danh sách bên trong thẻ, theo `WITabs.xml` |
| **Road / River** | đường sá / sông ngòi | Tên nhãn trên bản đồ thế giới và màn hình chọn địa điểm |
| **Rimworld / Coreworld** | rimworld / coreworld | Giữ nguyên tên loại hành tinh. Dùng _các rimworld_ hoặc _các coreworld_ ở số nhiều. Tên trò chơi viết _RimWorld_ |
| **Glitterworld** | glitterworld | Giữ nguyên tên loại hành tinh có nền văn minh công nghệ rất cao. Dùng _glitterworld_ ở giữa câu và _các glitterworld_ khi cần chỉ số nhiều |
| **Urbworld / Urbworlder / Urbkid** | urbworld / dân urbworld / nhóc urbworld | Giữ nguyên tên loại hành tinh có các đô thị công nghiệp dày đặc. Viết _urbworld_ thường giữa câu và dùng _các urbworld_ khi cần chỉ số nhiều |
| **Midworld / Trashworld** | midworld / hành tinh rác | Giữ _midworld_ cho nhóm có mức phát triển kỹ thuật trung bình. _Hành tinh rác_ gắn với chất thải |
| **Steamworld / Iceworld / Deadworld** | hành tinh hơi nước / hành tinh băng / hành tinh chết | Dùng khi tiểu sử nhấn vào công nghệ hơi nước, môi trường băng giá hoặc một hành tinh được gọi là đã chết |

### C. Công trình, Chăn nuôi & Vật phẩm

| Tiếng Anh (EN)               | Tiếng Việt chuẩn (VI)          | Ghi chú ngữ cảnh                          |
| ---------------------------- | ------------------------------ | ----------------------------------------- |
| **Bill**                     | công việc / việc               | Danh sách lệnh làm việc trên bếp, bàn chế tạo, lò... |
| **Shield belt** | đai khiên năng lượng | Tên trang bị và cảnh báo khi dùng cùng vũ khí tầm xa |
| **Nutrient paste dispenser** | máy chế biến thức ăn hỗn hợp | Tên công trình chế biến thực phẩm thô từ phễu nạp thành thức ăn hỗn hợp |
| **Nutrient paste meal** | thức ăn hỗn hợp | Tên món trong kho, chính sách ăn uống, nghiên cứu và suy nghĩ sau bữa ăn |
| **Simple meal / Fine meal / Lavish meal / Kibble** | suất ăn đơn giản / suất ăn ngon / suất ăn xa hoa / thức ăn gia súc | Giữ tên vật phẩm trong suy nghĩ, công thức và bộ lọc thức ăn |
| **Hay / Haygrass / Straw matting** | cỏ khô / cỏ làm thức ăn gia súc / thảm rơm | Hay là vật phẩm thu hoạch từ haygrass. Straw matting là sàn lót chuồng ít bám bẩn |
| **Cooked cannibalism / Raw cannibalism** | ăn thịt đồng loại đã nấu / ăn thịt đồng loại sống | Tên hai suy nghĩ khi ăn thịt đồng loại. Mô tả có thể gọi là _thịt người_. Tên tính cách là _sành thịt đồng loại_ |
| **Insect meat / Raw food / Rotten food** | thịt côn trùng / thức ăn sống / thức ăn ôi thiu | Nhãn ký ức phân biệt thịt côn trùng sống và đã nấu. Lời tự nhủ có thể nói _đồ sống_ hoặc _đồ ăn thối hoắc_ |
| **Ate without table** | ăn không có bàn | Nhãn suy nghĩ khi phải ăn dưới đất |
| **Hopper** | phễu nạp | Công trình chứa nguyên liệu đặt cạnh máy. Dùng _nạp thực phẩm vào phễu_ cho công việc tương ứng |
| **Battery**                  | ắc quy                         | Thiết bị trữ điện căn cứ (không dịch _pin_) |
| **Turret / Turret rearm cost** | trụ súng / chi phí bảo trì trụ súng | Dùng _trụ súng_ cho nhóm công trình. Khi nêu ví dụ cụ thể, dùng nhãn dựng công trình như _ụ súng nhỏ_, _ụ súng tự động_ và _ụ súng nhắm_. Chi phí bảo trì bao gồm tiếp đạn hoặc thay nòng |
| **Ikwa / Rapier** | lao / kiếm rapier | Dùng _lao_ theo nhãn `MeleeWeapon_Ikwa.label` ở Core. Dùng _đấu kiếm rapier_ khi tiểu sử nhắc đến môn kiếm nhân vật từng học |
| **Throneroom**               | phòng ngai vàng                |                                           |
| **Hive**                     | tổ                             | Tổ bọ (không kéo dài thành _tổ côn trùng_) |
| **Animal pen**               | chuồng / chuồng gia súc        |                                           |
| **Muffalo / Boomrat** | muffalo / thú nổ | Tên loài theo nhãn Core, dùng cả trong tiểu sử và khi nhắc tới sản phẩm từ con vật |
| **Warg** | sói ma | Theo nhãn loài trong Core. Dùng viết thường giữa câu |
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
| **High (drug effect)** | độ phê / mức phê | Dùng cho chỉ số. Các nhãn trên thẻ Sức khỏe có thể dùng _tác dụng của [tên chất]_. Lời tự nhủ có thể dùng _phê_ nếu hợp câu gốc |
| **Withdrawal (drug) / Addiction need** | triệu chứng cai hoặc trạng thái cai nghiện / mức thỏa cơn nghiện | Dùng _mức thỏa cơn nghiện_ cho phần nhu cầu hoạt chất được đáp ứng. Trong lời kể hoặc chú giải, có thể dùng _lên cơn cai_ |
| **Alcohol** | đồ uống có cồn | Nhãn nhu cầu theo tên hoạt chất trong Core. Có thể dùng _rượu bia_ trong chú giải về thói quen uống |
| **Ambrosia / Ambrosia bush / Ambrosia sprout** | ambrosia / bụi ambrosia / ambrosia nảy mầm | Giữ nguyên tên _ambrosia_ cho quả, hoạt chất và trong tên các trạng thái liên quan. Dùng _quả ambrosia_ khi cần nói rõ đang kể về quả. Viết hoa đầu câu và đầu tiêu đề thư |
| **Smokeleaf / Smokeleaf plant / Smokeleaf leaves / Smokeleaf joint** | smokeleaf / cây smokeleaf / lá smokeleaf / điếu smokeleaf | Giữ tên _smokeleaf_ cho hoạt chất, thanh Nhu cầu và các trạng thái. Dùng _thuốc lá_ khi nguồn nói đến thuốc lá thông thường, chẳng hạn _cigarettes_ trong tiểu sử |
| **Go-juice / Wake-up / Luciferium** | go-juice / wake-up / luciferium | Tên vật phẩm, hoạt chất và trạng thái. Go-juice là chất dạng tiêm. Wake-up giúp tỉnh táo. Nghiện luciferium kéo dài suốt đời |
| **Psychite / Yayo / Flake / Psychite tea** | psychite / yayo / flake / trà psychite | Psychite là hoạt chất chung của yayo, flake và trà psychite. Dùng _psychite_ cho trạng thái nghiện, cai và dung nạp. Dùng tên từng chế phẩm ở nhãn vật phẩm và tác dụng |
| **Psychoid plant / Psychoid leaves / Psychoid brewing** | cây psychoid / lá psychoid / pha trà psychite | Phân biệt cây và lá với hoạt chất psychite. Đề tài pha trà mở công thức trà psychite |
| **Hangover / Inebriation** | dư âm cơn say / say rượu | Trong suy nghĩ, _ấm người vì rượu_, _ngà ngà say_, _say_ và _say bí tỉ_ là bốn mức khi rượu còn tác dụng. Dư âm cơn say nói về cơn nhức đầu sau đó |
| **Tainted (apparel)**        | ô uế                           | Quần áo lột từ xác chết                   |
| **Tattered apparel**         | trang phục rách rưới           |                                           |
| **Apparel layer** | lớp trang phục | Tên chỉ số cho biết những món nào có thể mặc cùng nhau trên một bộ phận cơ thể |
| **Skin / Middle / Outer (apparel layers)** | lớp sát da / lớp giữa / lớp ngoài | Ba lớp mặc chồng lên nhau trên thân và các chi |
| **Utility / Eyes / Headgear (apparel layers)** | phụ kiện / che mắt / đồ đội đầu | Các lớp riêng theo định nghĩa `Belt`, `EyeCover` và `Overhead`. Phụ kiện gồm cả đai và ba lô |
| **Blight**                   | bệnh cháy lá                   |                                           |
| **Wort**                     | hèm bia                        | Nguyên liệu ủ bia                         |
| **Food** | lương thực / thức ăn | Dùng _lương thực_ cho dự trữ của thuộc địa, đoàn lữ hành và thu hoạch nói chung. Dùng _thức ăn_ cho bữa ăn cá nhân, khẩu phần vật nuôi, nguyên liệu nấu nướng và lượng thức ăn đoàn lữ hành kiếm được trên đường |
| **Nutrition / Malnutrition** | dinh dưỡng / suy dinh dưỡng | Dùng _lượng dinh dưỡng_ cho phần thức ăn cung cấp. _Suy dinh dưỡng_ là tình trạng xuất hiện khi thanh Độ no cạn |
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
| **Animal chat / Nuzzle** | trò chuyện với thú / cọ mõm | Nhãn trong nhật ký tương tác. Dùng _cọ mõm_ cùng tên chỉ số trong Dialogs_Various.xml |
| **Tame attempt / Train attempt** | thử thuần hóa / thử huấn luyện | Nhãn nhật ký phân biệt tiếp cận thú hoang để thuần hóa và dạy kỹ năng cho vật nuôi |
| **Wildness / Tameness** | mức hoang dã / độ thuần hóa | Mức hoang dã cho biết loài khó thuần hóa đến đâu. Độ thuần hóa của từng con có thể giảm theo thời gian |
| **Roam interval / Roaming (tame animal)** | khoảng thời gian giữa các lần đi lạc / đi lạc | Dùng _đi lạc_ cho trạng thái vật nuôi lang thang về mép bản đồ. Dùng _bỏ đi_ khi con vật rời hẳn khu vực |
| **Rope / Roping (animal)** | dắt / dùng dây dắt | Dùng _dùng dây dắt vật nuôi đi lạc_ cho nhãn công việc. Dòng hành động có thể rút thành _đang dắt_. Khi cố định vật nuôi ở cọc gia súc, dùng _buộc_ |
| **Gestation time / Litter size** | thời gian mang thai / số con mỗi lứa | Thời gian mang thai áp dụng cả cho loài mang trứng. Số con có thể là một khoảng ngẫu nhiên |
| **Milking interval / Wool shearing interval** | khoảng cách giữa các lần vắt sữa / khoảng cách giữa các lần xén lông | Khoảng thời gian phải chờ để thu sản phẩm lần tiếp theo |
| **Room impressiveness** | ấn tượng phòng | Dùng trong bảng phân tích chỉ số và mục yêu cầu phòng. Nhãn suy nghĩ ghép tên phòng với mức ấn tượng, từ _hơi ấn tượng_ tới _hoa lệ_ |
| **Bedroom / Barracks / Dining room / Rec room** | phòng ngủ / phòng ngủ chung / phòng ăn / phòng giải trí | Dùng theo nhãn công năng phòng trong Core |
| **Hospital / Prison cell / Prison barracks** | phòng y tế / phòng giam / phòng giam tập thể | Dùng _phòng y tế_ khi nói tới phòng bệnh ở thuộc địa. Dùng _phòng giam_ theo hướng dẫn ở thẻ Tù nhân và cảnh báo |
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
| **Mental break / Mental breakdown** | suy sụp tinh thần | Sự kiện nhân vật mất kiểm soát. Dùng _cơn suy sụp_ trong câu kể và _nguy cơ suy sụp_ trong cảnh báo ngắn |
| **Incapacitated**           | mất khả năng hành động                    |                                               |
| **Downed**                  | gục ngã                                   |                                               |
| **Pain shock**              | sốc vì đau                                |                                               |
| **Sterile / Sterilize**     | vô sinh / thiến                       | Không dịch *sterile* là *vô tính*             |
| **Psylink**                 | liên kết tâm linh                         |                                               |
| **Psycast / Psychic power** | năng lực tâm linh                         |                                               |
| **Psyfocus**                | tinh thần lực                             |                                               |
| **Neural heat**             | nhiệt thần kinh                           |                                               |
| **Psychic drone / Psychic soothe / Psychic emanator** | âm vang tâm linh / xoa dịu tâm linh / máy phát trường tâm linh | Bốn mức âm vang trong suy nghĩ khớp tên cường độ _thấp_, _trung bình_, _cao_ và _cực cao_ trong `Enums.xml`. Tên máy theo `ThingDef/Buildings_Special.xml` |
| **Persona weapon**          | vũ khí tri giác                           |                                               |
| **Bladelink (Bonded)**      | liên kết                                  |                                               |
| **Biocoded / Biocoding** | khóa sinh trắc | Trạng thái và tên chỉ số của vật phẩm chỉ người khớp dấu hiệu sinh trắc mới sử dụng được |
| **Joywire** | joywire | Giữ tên vật phẩm cấy ghép kích thích khoái cảm trong tiểu sử và suy nghĩ, theo nhãn vật phẩm Core |
| **Softscanner** | máy quét bảo toàn | Máy Biotech dùng để tạo lõi phụ tiêu chuẩn. Người được quét bị ốm tạm thời rồi hồi phục |
| **Ripscanner / Ripscanned** | máy quét ly giải / bị quét ly giải | Máy Biotech tạo lõi phụ cao cấp bằng lượt quét phá hủy não. Nhãn suy nghĩ ghi rõ nhân vật chết vì quá trình quét |
| **Head-jack / Spinal plug** | đầu nối thần kinh / đầu nối trên cột sống | Dùng khi tiểu sử nói tới nhân vật cắm trực tiếp vào máy tính hay thế giới thực tế ảo |
| **Growth vat / Vatgrown** | bồn ươm người / được nuôi trong bồn ươm | Bồn ươm có thể nuôi phôi thành em bé hoặc thúc cho trẻ lớn nhanh. Dùng _bồn ươm_ khi ngữ cảnh đã rõ. Trong nhãn tiểu sử ngắn, có thể dùng _nuôi trong bồn_ nếu nguồn nêu cách nhân vật lớn lên |
| **Archotech / Archotechnology** | archotech / công nghệ archotech | Dùng _archotech_ cho cấp công nghệ và các thực thể trí tuệ nhân tạo tạo ra công nghệ ấy |
| **Mechanite** | vi máy | Dùng cho các thiết bị siêu nhỏ, theo mô tả ống cấy kỹ năng trong Core |
| **Golden cube** | khối lập phương vàng | Theo nhãn của Anomaly. Nhật ký tương tác Core dùng cùng tên khi cư dân nhắc tới khối này |
| **Skill neurotrainer**      | ống cấy kỹ năng                           |                                               |
| **Learning speed**          | tốc độ học                                | Tốc độ nhận kinh nghiệm kỹ năng, dùng cả trong thông tin sách |
| **Mechanoid**               | robot sát thủ Mechanoid / robot Mechanoid | Giữ tên riêng _Mechanoid_. Dùng _rết máy_ cho `mechanoid centipede` theo nhãn của Core |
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
| **Morbid (meditation focus)** | cái chết | Kiểu định tâm liên quan đến cái chết, dùng khi thiền bên mộ hoặc quan tài đá |
| **Ritual** | nghi lễ | Dùng cho sự kiện và các lệnh rời hoặc hủy |
| **Participant / Participant count (ritual)** | người tham gia / số người tham gia | Dùng trong hộp thoại xếp vai, thông báo và chỉ số nghi lễ |
| **Spectate / Spectator (ritual)** | dự khán / người dự khán | Dùng cùng nhãn _Người dự khán_ trong hộp thoại nghi lễ |
| **Health condition / Pain** | vấn đề sức khỏe / cơn đau | Dùng _vấn đề sức khỏe_ trên thẻ Sức khỏe và khi giải thích ảnh hưởng lên công việc hay giao dịch. _Cơn đau_ là nhãn hiển thị mức đau. Suy nghĩ dùng bốn mức _đau nhẹ_, _đau nặng_, _đau dữ dội_ và _đau đớn tột cùng_, kể cả với tính cách khổ dâm |
| **Catharsis / Anesthetic wooziness** | nhẹ lòng sau cơn suy sụp / choáng vì thuốc mê | Hai nhãn suy nghĩ. _Catharsis_ là cảm giác nhẹ nhõm khi trút được cảm xúc dồn nén |
| **Hunger rate / Sleep fall rate** | tốc độ đói / tốc độ tụt thanh Nghỉ ngơi | Cùng cách gọi _tốc độ đói_ trong thẻ Sức khỏe. Khi cần, dùng _tốc độ giảm mức no_ trong chú giải |
| **Food poisoning chance factor** | hệ số tỉ lệ ngộ độc thực phẩm | Hệ số tỉ lệ người ăn bị ngộ độc. Chỉ số khả năng người nấu gây ngộ độc là một cơ chế riêng |
| **Bleeding rate / Natural healing factor** | tốc độ mất máu / hệ số tự lành vết thương | Dùng cho chú giải trên thẻ Sức khỏe và hệ số áp dụng lên tốc độ tự lành |
| **Shambler** | xác sống | Theo nhãn trạng thái và tên sự kiện của Anomaly. Core dùng ở dòng phân tích chỉ số khi xác sống đang bò |
| **Mental state** | rối loạn tinh thần | Dùng ở nhãn tâm trạng, dòng kiểm tra nhân vật, thông tin đoàn lữ hành và điều kiện dùng năng lực hoặc tham dự nghi lễ. _Suy sụp tinh thần_ có thể gây ra một trạng thái cụ thể như _điên cuồng_ |
| **Drug binge / Overdose / Addiction** | dùng vô độ / quá liều / nghiện | Dùng _cơn dùng [tên chất] vô độ_ trong tiêu đề, _dùng [tên chất] quá liều_ khi quá liều và _nghiện [tên chất]_ khi hình thành lệ thuộc |
| **Mech cluster / Mech drop beacon** | cụm robot Mechanoid / đèn hiệu thả robot Mechanoid | Nhóm robot cùng công trình hỗ trợ và thiết bị gọi quân tiếp viện bằng khoang vận chuyển |
| **Proximity activator** | bộ kích hoạt tầm gần | Thiết bị trong cụm robot Mechanoid phản ứng khi có đối tượng tới gần |
| **Neuroquake / Neuroquake echo** | chấn động thần kinh / dư chấn thần kinh | Tên năng lực của Royalty và hậu quả làm thay đổi thiện chí |
| **Berserk** | điên cuồng | Trạng thái mất kiểm soát và tấn công bất cứ ai nhìn thấy. Dùng _lên cơn điên cuồng_ trong thư báo |
| **Manhunter / Manhunter pack / Animal revenge / Animal revenge chance** | thú săn người / đàn thú săn người / nổi điên / tỉ lệ thú nổi điên | Dùng _nổi điên săn người_ trong thông báo vào trạng thái này. Dùng _nổi điên_ trong thư báo thú cắn trả và nhãn độ khó. Chỉ số từng loài dùng _tỉ lệ cắn trả khi bị thương_ hoặc _tỉ lệ tấn công khi thuần hóa thất bại_. Thú săn mồi chủ động săn người là một cơ chế riêng |
| **Toxic fallout / Volcanic winter / Flashstorm** | bụi độc hại / mùa đông núi lửa / bão sét | Dùng tên sự kiện và thư báo trong chú giải thiết lập thời tiết |
| **Solar flare** | bùng phát mặt trời | Đợt nhiễu điện từ làm thiết bị điện ngừng hoạt động. Dùng _đợt bùng phát mặt trời_ trong mô tả |
| **Hunting stealth** | độ kín đáo khi săn bắn | Chỉ số của thợ săn dùng khi tính tỉ lệ thú quay sang tấn công |
| **Infestation / Deep drill infestation** | côn trùng trồi lên / côn trùng trồi lên khi khoan sâu | Sự kiện côn trùng đào lên tấn công và biến thể do khoan sâu gây ra |
| **Scaria / Scaria infection / Scaria rot chance** | scaria / nhiễm scaria / tỉ lệ thối rữa do scaria | Giữ tên bệnh ở thẻ Sức khỏe, tên ca phẫu thuật và thư thú săn người. Dùng _vi khuẩn scaria_ khi mô tả tác nhân gây bệnh và _chữa scaria_ ở tên ca mổ |
| **Lung rot / Rot stink gas** | thối phổi / khí thối rữa | Tên bệnh và khí phát ra từ xác đang phân hủy |
| **Scarification / Blinding (ritual)** | lễ rạch da / lễ móc mắt | Điều kiện vai trò trong các nghi lễ của Ideology. Dùng _sẹo nghi lễ_ khi nói tới số sẹo đã có |
| **Catatonic / Catatonic breakdown** | ức chế vận động / cơn ức chế vận động | Dùng _ức chế vận động_ cho nhãn cơn suy sụp, tình trạng trên thẻ Sức khỏe và giai đoạn của loạn thần sau hồi sinh. Có thể diễn giải nhân vật bất động trong nội dung thư |
| **Run wild (mental break)** | bỏ đi sống với thú | Nhân vật rời phe để sống như dân hoang dã. Thư báo kể rằng nhân vật chọn rời phe để sống cùng muông thú |
| **Tantrum** | nổi cơn đập phá | Dùng chung cho ba biến thể đập phá đồ trong phòng, đập phá bừa bãi và phá một mục tiêu chỉ định |
| **Food binge / Pigging out** | ăn uống vô độ | Dùng thống nhất ở nhãn, thư báo và thông báo hết cơn |
| **Corpse obsession** | ám ảnh xác chết | Nhân vật đi tìm một cái xác để bày ra cho mọi người thấy |
| **Fire starting spree** | châm lửa đốt phá | Trạng thái trong đó nhân vật đi loanh quanh và châm lửa. Tên tính cách là _cuồng phóng hỏa_ |
| **Giving up and leaving / Gave up** | từ bỏ và rời đi / bỏ cuộc | Dùng dạng ngắn trong tiêu đề thư. Nhân vật rời thuộc địa để tìm cuộc sống khác |
| **Insulting spree** | chửi bới liên tục | Dùng cả khi chửi bới lung tung và khi bám theo một người để buông lời xúc phạm |
| **Jailbreaker / Spark jailbreak / Prison break** | xúi tù nhân vượt ngục / xúi tù nhân vượt ngục / vượt ngục | Dùng _xúi tù nhân vượt ngục_ cho cơn suy sụp, tiêu đề thư và nhãn tương tác. Sự kiện tù nhân tự tổ chức dùng _Tù nhân vượt ngục_ |
| **Murderous rage / Sadistic rage** | cuồng sát / cơn thịnh nộ tàn bạo | _Cuồng sát_ nhắm vào một người. _Cơn thịnh nộ tàn bạo_ nhắm vào tù nhân |
| **Slaughterer (mental state)** | cuồng giết mổ | Cơn suy sụp khiến nhân vật giết mổ vật nuôi bừa bãi |
| **Hiding in room / Sitting alone (mental state)** | trốn trong phòng | Dùng cùng nhãn cho trạng thái và tiêu đề thư |
| **Psychosis / Resurrection psychosis** | loạn thần / loạn thần sau hồi sinh | Dùng _loạn thần sau hồi sinh_ trong tên tình trạng, mô tả và thông báo phát hiện khi phẫu thuật |
| **Psychotic wandering / Daze** | lang thang trong cơn loạn thần / thẫn thờ | Dùng _thẫn thờ_ làm tiêu đề thư ở cả hai biến thể dài và ngắn |
| **Sad wandering / Confused wandering** | lang thang buồn bã / lang thang hoang mang | Cơn buồn bã và cơn hoang mang có nhãn riêng. Thư của cơn hoang mang dùng tiêu đề _Hoang mang_ |
| **Panic fleeing** | hoảng loạn bỏ chạy | Trạng thái chạy trốn vì hoảng loạn |
| **Social fight / Social fighting** | đánh nhau | Dùng ở dòng kiểm tra, tên ghi chép và thông báo hai nhân vật lao vào đánh nhau hoặc đã thôi đánh nhau |
| **Aggression judgment scrambled** | lỗi nhận diện địch ta | Dùng riêng cho trạng thái điên cuồng của robot Mechanoid |
| **Cocoon disturbed** | kén bị động tới | Kén côn trùng bị quấy nhiễu hoặc phá hủy, khiến côn trùng bên trong tỉnh dậy và tấn công |
| **Farskip** | farskip / dịch chuyển | Giữ _farskip_ khi gọi tên năng lực Royalty. Dùng _dịch chuyển_ cho thao tác hoặc thông báo ngắn |
| **Friendly fire** | bắn nhầm đồng đội | Tên thiết lập và chú giải về phát bắn trúng người cùng phe |

### E. Thời gian, giao diện & thiết lập

| Tiếng Anh (EN) | Tiếng Việt chuẩn (VI) | Ghi chú ngữ cảnh |
| --- | --- | --- |
| **Colonist idle / Caravan idle** | cư dân rảnh rỗi / đoàn lữ hành đang chờ | Dùng _đang rảnh rỗi_ ở biểu tượng hoạt động. Đoàn lữ hành đang chờ người chơi chọn điểm đến tiếp theo |
| **Botched (floating text)** | thất bại | Dùng ở thông báo ngắn phía trên việc thu hoạch, sửa chữa hoặc xây dựng |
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
| **Need / Needs tab** | nhu cầu / Nhu cầu | Dùng _thanh_ khi chỉ thanh hiển thị mức đáp ứng của một nhu cầu |
| **Thought / Memory (ThoughtDef)** | suy nghĩ / ký ức | Nhãn và mô tả tác động lên tâm trạng hoặc thiện cảm. Ký ức thường phai dần theo thời gian, còn suy nghĩ theo tình huống đổi khi điều kiện thay đổi |
| **Passion / Burning passion** | đam mê / đam mê cháy bỏng | Hai bậc đam mê kỹ năng theo `Skills.xml`. Dùng cùng thuật ngữ khi nhân vật thấy vui vì làm đúng việc mình mê |
| **Food (need) / Sleep (need)** | độ no / nghỉ ngơi | _Độ no_ là nhãn thanh. Dùng _mức no_ trong các câu nói về mức đang có hoặc tốc độ giảm. Thanh _Nghỉ ngơi_ phản ánh giấc ngủ |
| **Mood / Recreation (need)** | tâm trạng / giải trí | Tên thanh trên thẻ Nhu cầu. Tâm trạng xuống quá thấp có thể dẫn đến suy sụp tinh thần |
| **Beauty / Comfort (need)** | vẻ đẹp / thoải mái | Nhãn nhu cầu cảm nhận cảnh vật xung quanh và độ êm ái khi ngồi hoặc nằm |
| **Indoors / Outdoors / Room size (need)** | trong nhà / ngoài trời / cỡ phòng | Tên nhãn nhu cầu. Khi nói về việc đã được ra ngoài hay chưa, dùng _thời gian ngoài trời_ |
| **Chemical (need)** | thèm chất kích thích | Nhu cầu gắn với tính cách _mê chất kích thích_ hoặc _cuồng chất kích thích_. Các thanh lệ thuộc dùng tên hoạt chất tương ứng |
| **Recreation type / Recreation tolerance** | loại hình giải trí / độ lờn | Dùng trong bảng chỉ số và cảnh báo giải trí. Độ lờn giảm khi cư dân dành thời gian thức mà không lặp lại cùng loại hình |
| **Expectations / Sky-high expectations / Elite expectations / Supreme expectations** | mức kỳ vọng / kỳ vọng rất cao / kỳ vọng tinh hoa / kỳ vọng tối cao | Cảnh báo giải trí và chú giải nghi lễ dùng nhãn ngắn như _rất cao_, _quý tộc_ hoặc _hoàng gia_. Nhãn suy nghĩ thêm chữ _kỳ vọng_ trước tên bậc |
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
| **Ascetic / Greedy / Jealous** | khổ hạnh / tham lam / ghen tị | Nhãn tính cách theo `Traits_Singular.xml`, áp dụng khi nhân vật đánh giá phòng ngủ |
| **Bloodlust / Masochist** | khát máu / khổ dâm | Dùng tên tính cách trong nhãn suy nghĩ khi vui vì cảnh chết chóc hoặc vì bị đau |
| **Night owl / Undergrounder** | cú đêm / chuột chũi | Dùng theo nhãn tính cách khi nói về giờ thức hoặc cảm giác ở trong nhà, ngoài trời hay dưới lòng đất |
| **Sanguine / Optimist / Pessimist** | yêu đời / lạc quan / bi quan | Dùng theo `Traits_Spectrum.xml` cho nhãn thay đổi tâm trạng thường trực |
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
