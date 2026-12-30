# TesselTown — Kho tài liệu nghiên cứu

Ngày lập: 30/12/2026. Mục tiêu: demo 28 ngày = một năm trong game. Mô phỏng rộng, thao tác đơn giản, NPC tự chủ; giữ lõi C# hiện tại và bổ sung những phần còn thiếu. Đây là kế hoạch nghiên cứu, chưa phải kết quả benchmark.

## 1. Repository ưu tiên

| Dự án | Nguồn | Nghiên cứu | Ưu tiên |
|---|---|---|---|
| FreeSO | https://github.com/riperiperi/FreeSO | Kiến trúc tương tác đồ vật, hành vi, hàng đợi, nhu cầu, VM; C# | P0 |
| Talk of the Town | https://github.com/james-owen-ryan/talktown | Quan hệ, lịch sử thị trấn, đời người, nghề nghiệp | P0 |
| Talk of the Town Testbed | https://github.com/james-owen-ryan/talktown-testbed | Tri thức cá nhân, ký ức, hiểu lầm, truyền tin | P0 |
| Neighborly | https://github.com/ShiJbey/neighborly | ECS mô phỏng xã hội, nghề nghiệp, quan hệ, sự kiện đời người | P1 |
| Cataclysm: DDA | https://github.com/CleverRaven/Cataclysm-DDA | Định nghĩa hành động bằng dữ liệu, trạng thái cơ thể, vật phẩm, mô phỏng theo phạm vi | P1 |

Tài liệu Neighborly: https://neighborly.readthedocs.io/en/stable/index.html

Trước khi đọc hoặc sử dụng, agent phải ghi lại URL, commit SHA, LICENSE, phạm vi quyền và các điều kiện của từng repo. Không mặc định rằng mã nguồn công khai cho phép mọi cách tái sử dụng. Không đưa code bên ngoài vào TesselTown; đặc biệt không gửi đóng góp có AI hỗ trợ vào FreeSO nếu quy định dự án không cho phép.

## 2. Game thương mại — nghiên cứu qua gameplay và benchmark được phép

| Game | Nội dung cần học |
|---|---|
| MiSide | Tương tác 3D, camera, animation, biểu cảm, minigame |
| WorldNeverland: Elnea Kingdom | Dân số, tuổi tác, gia đình, nghề nghiệp, kinh tế |
| Persona 5 Royal / Persona 4 Golden | Nhịp ngày, đời sống trường học, mong chờ ngày mai, cá tính |
| The Sims 4 | Tủ đồ, vệ sinh, tắm, ăn, ngủ, hành động và nội thất |
| Stardew Valley | Vòng lặp ngày, mùa, lễ hội, mật độ nội dung |
| inZOI | Sinh hoạt 3D, nhân vật, trang phục |
| Shadows of Doubt | Lịch trình, thông tin trong môi trường, đời tư NPC |
| RimWorld | Tính cách, ký ức, tâm trạng, drama tự phát |
| Prom Week | Hành vi xã hội và lịch sử quan hệ |
| Dwarf Fortress / Crusader Kings III | Lịch sử, gia tộc, tham vọng, nhiều thế hệ |
| Tomodachi Life / Animal Crossing: New Horizons | Giải trí đời thường, tình huống hài hước |
| Shenmue / Red Dead Redemption 2 / GTA V | Tương tác, lịch trình, tự do và phản ứng môi trường |
| My Time at Sandrock | Công việc và cộng đồng |
| Boku no Natsuyasumi / Shin chan: Me and the Professor on Summer Vacation | Tuổi thơ và sinh hoạt bình dị |
| Artificial Academy 2 (game người lớn) | Chỉ nghiên cứu cơ chế quan hệ xã hội của NPC, không nghiên cứu nội dung người lớn |
| EmemeTown | Theo dõi cơ chế NPC; xác minh tình trạng phát hành |

Không dịch ngược game thương mại nếu không có quyền phù hợp; không vượt DRM, trích xuất hoặc tái sử dụng mã, asset, animation hoặc dữ liệu độc quyền. Đo bằng gameplay, tài liệu công khai và công cụ được phép. Điều khoản Steam: https://store.steampowered.com/subscriber_agreement/

## 3. Yêu cầu nghiên cứu cho agent

- Đọc từng repo trong thư mục nghiên cứu riêng, không sửa lõi TesselTown. Kiểm tra license trước, ghi nguồn và phiên bản.
- Mô tả nguyên lý, cấu trúc dữ liệu, ràng buộc, chi phí, điểm mạnh/yếu và điều kiện áp dụng; phân biệt quan sát, suy luận, giả thuyết và kết quả đo.
- Đối chiếu với World, Mind, Aims, Life, Scenes, Days, Phone và các module hiện hữu. Xác định phần đã có, thiếu, trùng lặp hoặc xung đột; không mặc định phải thay lõi.
- Đề xuất đặc tả độc lập: đầu vào, đầu ra, trạng thái, điều kiện, hậu quả, tính xác định, save/load, test. Không sao chép code hoặc thông số độc quyền.
- Tách agent nghiên cứu và agent triển khai: agent triển khai nhận đặc tả độc lập và test, không nhận mã độc quyền. Không coi phương pháp này là bảo đảm pháp lý.

## 4. Kiến trúc cần ưu tiên

1. Một hành động dùng chung cho NPC và người chơi. Cùng điều kiện, thời gian, tài nguyên và hậu quả; NPC ngoài tầm nhìn không cần animation.
2. Ba kiểu tương tác: mở UI (tủ đồ, tủ lạnh, điện thoại); animation đơn giản (tắm, vệ sinh, ăn, ngủ); minigame tự chọn (chơi bài, console, câu cá).
3. Tách simulation khỏi presentation. Không tạo cơ chế vật lý riêng cho từng vật thể; không ép tình tiết tự phát chạy theo lịch kịch bản.
4. Nhân vật có tính cách viết tay, số phận tự mô phỏng. Điện thoại giữ ký ức, không tự biến thành bảng nhiệm vụ.
5. Mọi hoạt động giải trí không nhất thiết có phần thưởng hoặc chỉ số bắt buộc. Hướng đến đời sống thú vị cả khi không theo đuổi cốt truyện.

## 5. Benchmark đề xuất (không phải kết quả đã đo)

| Hạng mục | Kịch bản |
|---|---|
| Dân số | 20/50/100/200/500 NPC |
| Tick | 1/5/10/30 Hz ở từng lớp nếu phù hợp; đo chi phí và độ chính xác |
| Mô phỏng nhanh | 1/10/80 năm; 1 năm = 28 ngày |
| RAM và save | RAM mỗi NPC, dung lượng save, tốc độ tăng ký ức |
| CPU | Thời gian tick p50/p95/p99, pathfinding, phân bổ hành động |
| Rendering | FPS, frame time, draw call, VRAM với 1/5/10/20 nhân vật hiện diện |
| Tính đúng | Save/load, cùng seed, không mất tài nguyên, không tự tạo tiền, lịch hẹn và hành động hợp lệ |
| Xã hội | Dân số ổn định, hành động chủ động, quan hệ và tin đồn có nguyên nhân, không có người chơi vẫn vận hành |
| Chơi thử | 28 ngày không nhiệm vụ bắt buộc, không staged save; ghi thời điểm chán, lặp, lựa chọn có ý nghĩa, người muốn gặp ngày mai |

Mỗi benchmark ghi cấu hình máy, build, seed, workload, phương pháp đo và kết quả. Không sao chép tần suất cập nhật hoặc giá trị cân bằng game khác; hiệu chỉnh với lịch 28 ngày của TesselTown.

## 6. Mẫu báo cáo cho từng repo/game

- Nguồn, phiên bản/commit, ngày kiểm tra, giấy phép.
- Câu hỏi nghiên cứu và phương pháp.
- Kết quả có bằng chứng, thông số và giới hạn.
- So sánh với lõi TesselTown hiện tại.
- Đặc tả đề xuất, rủi ro, chi phí, test chấp nhận.
- Quyết định: áp dụng / thử nghiệm / chưa áp dụng và lý do.

Không thay đổi lõi trước khi duyệt đặc tả. Tài liệu này là danh mục nghiên cứu ban đầu, chưa xác minh lại license và tình trạng phát hành của từng dự án trong lần lập file này.
