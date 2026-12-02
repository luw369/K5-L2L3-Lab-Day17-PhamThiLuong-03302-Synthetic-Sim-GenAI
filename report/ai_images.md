# Ảnh sinh bằng AI

- Model / công cụ:
  - Đợt 1 (toàn bộ 5 nhóm): `stable-diffusion-v1-5/stable-diffusion-v1-5` trên Google Colab (T4 GPU, `torch.float16`, kích thước `768×432`).
  - Đợt 2 (bù các ảnh lỗi/thiếu ở cả 5 nhóm): `ChatGPT` (tạo ảnh khung 16:9).

- Prompt (ghi các prompt đã dùng):
  - **Đợt 1 (Stable Diffusion v1.5 — Colab):**
    - G1: `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
    - G2: `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
    - G3: `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
    - G4: `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
    - G5: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
  - **Đợt 2 (ChatGPT — 8 ảnh bổ sung):**
    - G1 (1 ảnh): `Generate a single realistic 16:9 dashcam photo from inside a parked car windshield on a quiet, peaceful Vietnamese neighborhood street during daytime. On the left curb, a city bus is parked stationary, and a small school student wearing a backpack is calmly walking past the rear corner of the parked bus onto the calm street. A parked car and motorbikes are visible further ahead. Eye-level perspective, bright daylight, no collage, no text overlay.`
    - G2 (3 ảnh):
      1. `Generate a single realistic 16:9 dashcam photo from inside a car windshield on a Hanoi street at night in heavy rain. Wet asphalt reflecting headlights and streetlights. An adult pedestrian holding an umbrella is walking across a zebra crosswalk from left to right in front of the car, with 2 cars ahead showing red taillights. Eye-level perspective, sharp silhouettes, no collage, no text overlay.`
      2. `Generate a single realistic 16:9 dashcam photo from inside a car windshield on a rainy Hanoi city street at night. Two adult pedestrians wearing raincoats are crossing the wet street ahead, with a city bus and a sedan stopped in the distance with glowing headlights and taillights. Eye-level perspective, realistic rain streaks and road reflections, no collage, no text overlay.`
      3. `Generate a single realistic 16:9 dashcam photo from inside a car windshield approaching a rainy intersection in Hanoi at night. One adult pedestrian is crossing the road near the center, while a car and an adult riding a motorbike are visible ahead on the wet reflective street. Eye-level perspective, clear object shapes, realistic photo, no collage, no text overlay.`
    - G3 (1 ảnh): `Generate a single realistic 16:9 dashcam photo from inside a car driving slowly down a narrow Vietnamese residential alley during daytime. Parked sedans and motorbikes line both sides of the narrow lane, and 3 adult pedestrians are walking along the alley ahead. Typical Vietnamese narrow houses and overhead electric cables, clear eye-level perspective, sharp details, no collage, no text overlay.`
    - G4 (1 ảnh ngược sáng): `Generate a single realistic 16:9 dashcam photo from inside a car windshield on a Vietnamese road facing strong low afternoon sun glare (harsh backlighting). Lens flare and bright sunlit haze ahead, showing clear dark silhouettes of a city bus, 2 cars driving in front, and 1 pedestrian walking along the roadside. Eye-level perspective, realistic photo, no collage, no text overlay.`
    - G5 (2 ảnh):
      1. `Generate a single realistic 16:9 dashcam photo from inside a car driver seat on a crowded Vietnamese city street at late afternoon rush hour. Ahead on the road are one city bus on the right lane, 3–4 clearly separated cars, and several motorbike riders and roadside pedestrians. Eye-level perspective, realistic golden-hour lighting, no collage, no text overlay.`
      2. `Generate a single realistic 16:9 dashcam photo from inside a car windshield at a busy Vietnamese city intersection during evening rush hour. A city bus and several cars are queued ahead, alongside a few motorbike riders and pedestrians near the curb, each clearly distinguishable. Eye-level perspective, realistic street photo, no collage, no text overlay.`

- Số ảnh sinh ra: 28 (20 ảnh Stable Diffusion v1.5 đợt 1 + 8 ảnh ChatGPT đợt 2)            Số ảnh giữ lại: 20 (12 ảnh Stable Diffusion v1.5 + 8 ảnh ChatGPT; đảm bảo đủ 5 nhóm, mỗi nhóm ít nhất 4 ảnh)

- Lỗi thường gặp ở ảnh AI:
  - **Biến dạng hình học và giải phẫu (nhiều ở SD 1.5):** người bị méo mặt, thừa hoặc dính tay chân; ô tô và xe buýt bị gộp thành một khối dị dạng (đầu–đuôi xe dính liền, xe lai ba gác/tuk-tuk), hoặc ranh giới lớp mập mờ (xe buýt nhỏ bị lai dáng xe van).
  - **Sai góc nhìn dashcam:** ở cảnh đêm mưa (`G2`), model cũ dễ tạo góc dí sát mặt đường/vũng nước bokeh không thấy rõ người và xe; ở cảnh giờ tan tầm (`G5`), dễ trượt thành góc chụp từ trên cao/cầu vượt thay vì góc ngang tầm mắt từ kính lái.
  - **Chi tiết ảo và nhòe nền:** biển số xe, bảng hiệu tiếng Việt biến thành ký tự vô nghĩa; xuất hiện vật thể lạ lơ lửng trên dây điện; người và xe ở xa dễ bị hòa lẫn vào nền.
  - **Nhạy cảm với từ khóa an toàn:** ở công cụ mới như ChatGPT, prompt có từ khóa trẻ em (`child`) kết hợp bối cảnh giao thông/xe buýt dễ bị bộ lọc an toàn chặn nhầm, phải diễn đạt lại bằng ngữ cảnh học sinh đi bộ bình thường bên xe buýt đang đỗ.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Ảnh AI hơn CARLA:**
    - **Tính chân thực bối cảnh Việt Nam:** tái hiện được ngõ hẹp, nhà ống, dây điện chằng chịt, xe máy dày đặc, người mặc áo mưa và chất liệu đường phố thực tế — những yếu tố mà bản đồ Town03 của CARLA chưa mô phỏng được.
    - **Ánh sáng & thời tiết tự nhiên:** hiệu ứng lóa đèn ban đêm, phản chiếu mặt đường ướt, sương mù và ngược sáng trông tự nhiên hơn đồ họa game của CARLA, giúp tăng độ đa dạng miền dữ liệu (domain diversity) khi huấn luyện.
    - **Tốc độ dựng tình huống nhanh:** chỉ cần mô tả văn bản là tạo được ngay các ca hiếm/nguy hiểm (trẻ em sau xe buýt đỗ, ngõ hẹp, giờ tan tầm, ngược sáng) mà không cần lập trình kịch bản hay dựng asset 3D mới.
  - **Ảnh AI kém CARLA:**
    - **Không có nhãn tự động:** CARLA xuất sẵn bounding box và segmentation mask chính xác từng pixel, còn ảnh AI phải lọc tay toàn bộ ảnh lỗi rồi gán nhãn thủ công (`boxes.xml`), tốn công và dễ phát sinh sai sót ở các ca giao thoa giữa `car`/`bus` hay vật nhỏ bị che khuất.
    - **Không kiểm soát được chính xác tham số vật lý và chuỗi frame:** không thể đặt chuẩn góc mặt trời (`-8°`), độ cao/pitch camera, khoảng cách xe buýt (`10–12 m`) hay sinh chuỗi chuyển động liên tiếp (temporal consistency) của cùng một người đi bộ như CARLA.
    - **Chất lượng hình học thiếu ổn định:** ảnh AI có thể sinh ra phương tiện hoặc cơ thể người phi thực tế, gây nhiễu cho mô hình nhận diện nếu không sàng lọc kỹ.