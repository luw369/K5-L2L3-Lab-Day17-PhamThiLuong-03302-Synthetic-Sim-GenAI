# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời chập tối đúng mức −8°, mặt đường ẩm có vệt phản chiếu đèn nhưng hầu như không thấy hạt mưa và sương mù rất nhẹ (tòa nhà cam phía xa vẫn rõ). Khung hình chỉ có 1 xe buýt (`bus #1`) nằm chắn ngang vạch vàng đôi giữa đường thẳng và 1 người đi bộ mặc đồ kaki (`person #3`) băng qua phía trước, hoàn toàn vắng xe con phía trước và các xe/người tự do khác; ánh hắt dưới gầm xe buýt hơi sáng đều thiếu tự nhiên.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát đường viền (kể cả gương chiếu hậu phải của xe buýt), không có vật thể nào bị sót nhãn hay che khuất nặng. Tuy nhiên người đi bộ lộ 100% ở chính giữa thân xe nên chưa tạo được ca khó bị che khuất.
- Cần cải thiện kịch bản: Bật/tăng hiệu ứng hạt mưa rơi rõ trong không khí, đặt xe buýt tại ngã tư hoặc làn rẽ thay vì chắn ngang vạch vàng đôi giữa đường thẳng, tăng spawn xe tự do gần camera để có đủ xe con phía trước và thêm người ló ra từ sau đầu/đuôi xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Chập tối có đèn đường phía trên hắt xuống làm mặt đường ướt bóng phản chiếu khá rõ, nhưng vẫn không thấy hạt mưa rơi và sương mù yếu. Chỉ có 1 xe buýt (`bus #1`) chắn hết bề ngang lòng đường (đầu xe sát tường bê tông bên phải) và 1 người đi bộ (`person #3`) trước đầu xe, thiếu xe con và người thứ hai; lỗi nặng là thân sau xe buýt đâm xuyên qua thân cây trên vỉa hè trái và bánh sau leo mép bó vỉa.
- Nhận xét nhãn: Mask `bus #1` (`vis=0.94`) tách chuẩn phần thân cây và tán lá che phía trước, box ôm sát toàn xe; `person #3` (`vis=1.00`) sát hoàn toàn và không sót nhãn. Dù mask đúng nhưng bối cảnh xe xuyên qua cây quá giả, dễ làm nhiễu dữ liệu huấn luyện nếu giữ nguyên.
- Cần cải thiện kịch bản: Bổ sung kiểm tra va chạm (collision check) khi đặt xe buýt để không đè vỉa hè hay xuyên cây/tường, đổi vị trí sang đoạn đường hoặc ngã tư rộng hơn, đa dạng hóa nhân vật người đi bộ (đang lặp lại đúng 1 mẫu áo quần kaki) và tăng mật độ xe/người tự do gần ego.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Bối cảnh ngã tư chập tối có đèn đường hai bên và cột đèn tín hiệu phía xa, mặt đường bóng ẩm phản chiếu nhẹ, sương mờ nhẹ ở dãy nhà bên phải nhưng vẫn thiếu hạt mưa rơi. Xe buýt (`bus #1`) nằm ngang giữa giao lộ hợp lý hơn hai ảnh trước và có 1 người đi bộ (`person #3`) băng qua giữa thân xe; tuy nhiên cả ngã tư vẫn trống trơn, thiếu hẳn xe con phía trước và người khuất sau xe buýt theo kịch bản S-01.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) rất sát biên, phần gương chiếu hậu phải của xe buýt được gom đúng vào `bus #1`. Không có vật nào thiếu nhãn hoặc có visibility thấp.
- Cần cải thiện kịch bản: Giữ cấu trúc giao lộ nhưng bổ sung xe con đang dừng/chạy phía trước, thêm ít nhất 1 người đi bộ lấp ló phía sau xe buýt (visibility khoảng 0.3–0.6), bật đèn pha/đèn phanh xe buýt rõ hơn và tăng cường độ mưa (rain 60–70) để thấy rõ vệt mưa.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Chập tối có ánh đèn hắt lên tường chắn bê tông bên phải và mặt đường ẩm sáng, không thấy hạt mưa rõ rệt. Khung hình đạt hơn nhờ có thêm 1 xe con màu đỏ sẫm chạy ở nhánh đường bên phải phía xa bên cạnh `bus #1` và `person #3` (vẫn là mẫu nhân vật kaki lặp lại), nhưng thiếu người khuất sau xe buýt; ngoài ra xe buýt lại bị đặt đè bánh sau lên vỉa hè trái ngay sau gốc cây.
- Nhận xét nhãn: `bus #1` (`vis=0.93`) bị thân cây và tán lá bên trái che một phần nhưng mask trừ chính xác vùng cây; `person #3` (`vis=1.00`) và `car #16` (`vis=1.00`, ở xa bên phải) đều được gán box và mask vừa khít, không bỏ sót vật thể nào.
- Cần cải thiện kịch bản: Ràng buộc vị trí spawn xe buýt nằm hoàn toàn trong lòng đường (cách mép vỉa hè tối thiểu 0,5 m), đặt xe con ở làn phía trước gần camera hơn để tăng tương tác, đồng thời cho người đi bộ thứ hai xuất hiện sau thân xe buýt.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Chập tối tại đoạn đường sát vỉa hè lát gạch bên phải có các chậu hoa, mặt đường có phản chiếu mờ nhưng gần như không thấy mưa rơi hay sương mù. Xe buýt (`bus #1`) nằm quá gần camera (gần hơn mốc 10–12 m) và đầu xe đâm sát mép vỉa hè/chậu hoa phải một cách vô lý; người đi bộ (`person #3`) vẫn lặp lại cùng trang phục và tư thế như các ảnh trước, còn xe con (`car #1`) bị che gần như hoàn toàn sau gầm xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát chính xác. Tuy nhiên nhãn `car #1` (`vis=0.01`) chỉ là một dải pixel cực mảnh (<5 px chiều cao) lấp ló dưới gầm xe buýt ngay trước chân người đi bộ — mắt thường trên ảnh RGB không thể nhận diện được nên **cần lọc bỏ** nhãn này khỏi tập huấn luyện để tránh gây nhiễu.
- Cần cải thiện kịch bản: Áp dụng bộ lọc hậu xử lý loại bỏ nhãn có `visibility < 0.15` hoặc chiều cao box dưới 15 px; đẩy khoảng cách xe buýt về đúng 10–12 m và không quay đầu xe đâm vào vỉa hè; thêm variation về trang phục/giới tính người đi bộ và tăng mật độ xe tự do.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Chập tối có đèn đường chiếu sáng góc trái, mặt đường chỉ ẩm nhẹ ở bên trái còn phần đường trước camera khá khô, không thấy hạt mưa rơi và sương mù rất nhẹ. Khung cảnh chỉ gồm `bus #1` chắn ngang lối đường cong và `person #3` (cùng mẫu đồ kaki) băng qua gần cửa trước xe buýt, thiếu xe con phía trước, xe tự do và người khuất sau xe buýt; đầu xe buýt chiếu đèn thẳng vào hàng rào sát lề phải khá gượng ép.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) bám rất sát đường viền (bao gồm gương chiếu hậu phải), không có đối tượng nào bị bỏ sót hoặc che khuất nặng.
- Cần cải thiện kịch bản: Chỉ đặt xe buýt ở ngã ba/ngã tư có hướng lưu thông hợp lý thay vì chắn ngang trước hàng rào, bổ sung xe con phía trước và người thứ hai bước ra sau đuôi xe buýt, đồng thời tăng hiệu ứng mưa rơi và độ ướt mặt đường đồng đều hơn.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Chập tối trước tòa nhà gạch đỏ bên phải, mặt đường ẩm có vệt ánh đỏ phản chiếu dưới gầm xe buýt (nhìn hơi gắt so với bối cảnh), không thấy hạt mưa rơi. Ảnh có đủ 3 lớp gồm `bus #1`, `person #3` ở trước thân xe, `car #12` màu xanh đen chạy ở làn trái và `car #7` ẩn dưới gầm xe buýt; tuy nhiên đuôi và đầu xe buýt lại chắn kín giữa hai vỉa hè và vẫn thiếu người khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #12` (`vis=0.94`, bị cắt mép trái ảnh) đều có box và mask chuẩn xác. Riêng `car #7` (`vis=0.18`) chỉ lộ phần gầm thấp dưới bụng xe buýt nên nhận diện hình dáng xe rất khó — cân nhắc giữ làm ca che khuất cực nặng cho bài toán nâng cao hoặc lọc bỏ nếu ngưỡng visibility đặt ở 0.25.
- Cần cải thiện kịch bản: Dịch chuyển `car #7` lệch về phía đầu hoặc đuôi xe buýt để lộ rõ một phần thân xe (vis ~0.4–0.6), thêm người đi bộ thứ hai khuất sau xe buýt, sửa vị trí xe buýt không chắn khít hai bên bó vỉa và bật hạt mưa rõ hơn.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh bị lệch hoàn toàn sang trong hầm đường bộ sáng đèn trần, mặt đường trong hầm bóng ướt phản chiếu rõ nhưng không có mưa, sương hay ánh sáng chập tối −8° như S-01. `bus #1` nằm chắn ngang gần khít giữa trụ bê tông trái và tường gạch trắng phải trong hầm rất phi thực tế, phía trước có `person #3` và lấp ló một phần cực nhỏ của `car #2` dưới gầm đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có mask và box ôm sát. Ngược lại, `car #2` (`vis=0.03`) chỉ lộ một vệt gầm xe cực nhỏ ngay sau chân người đi bộ, mắt thường trên ảnh gốc hầu như không nhận ra là ô tô nên **cần lọc bỏ** nhãn này.
- Cần cải thiện kịch bản: Loại bỏ các điểm spawn trong hầm chui khỏi kịch bản S-01 để đảm bảo đúng điều kiện chập tối ngoài trời và mưa 42; bổ sung quy tắc lọc bỏ nhãn `visibility < 0.15` và tránh đặt xe buýt chắn ngang lòng đường hẹp có tường chắn hai bên.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Chập tối trên đường phố trước tòa nhà trắng có nhiều cục nóng điều hòa bên phải, mặt đường ướt phản chiếu ánh đèn đường bên trái nhưng thiếu hạt mưa rơi và sương mù rất nhẹ. Chỉ có `bus #1` chắn ngang đường (bánh trước chạm sát mép vỉa hè phải) và `person #3` đi ngang trước đầu xe, thiếu hoàn toàn xe con phía trước, xe tự do và người khuất sau xe buýt.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) sát viền, chính xác, không bỏ sót vật thể nào và không có ca che khuất nặng.
- Cần cải thiện kịch bản: Đặt xe buýt tại giao lộ đủ rộng để bánh trước không chạm mép bó vỉa phải, tăng mật độ xe tự do và thêm xe con phía trước cùng người thứ hai ló ra sau xe buýt; thay đổi trang phục/giới tính người đi bộ để tránh lặp lại cùng 1 nhân vật.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Chập tối ở đoạn đường cong khu dân cư ít đèn, mặt đường hơi khô và lộ rõ đường chia bóng/vân ghép thô ở góc dưới trái, gần như không thấy mưa rơi hay vũng nước phản chiếu. `bus #1` quay ngang giữa đoạn cua với bánh trước leo hẳn lên thảm cỏ lề phải hướng vào nhà dân (rất giả), phía trước có `person #3` nhưng thiếu xe con và người khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) đều có box và mask ôm sát chuẩn xác, không bị sót nhãn hay dư nền.
- Cần cải thiện kịch bản: Chặn spawn xe buýt tại đoạn đường cong không có ngã rẽ và kiểm tra không cho bánh xe leo lên vùng cỏ/lề đường; tăng độ ẩm vũng nước mặt đường (road wetness) và cường độ mưa rơi, đồng thời bổ sung xe con và người thứ hai khuất sau xe buýt.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Chập tối có hai cột đèn đường sáng, mặt đường bên dưới lộ các ô vuông phản chiếu khá giả (dạng texture lưới thô) và hầu như không thấy hạt mưa rơi hay sương mù. Khung hình chỉ có `bus #1` quay ngang hướng đầu vào bãi cỏ và tường gạch bên phải (bánh trước chạm mép lề) cùng `person #3` đi ngược sang trái, thiếu xe con phía trước, xe tự do và người khuất sau xe buýt.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát biên đối tượng (gồm cả gương chiếu hậu phải), không sót nhãn hay có vật thể che khuất nặng.
- Cần cải thiện kịch bản: Tăng độ nhiễu bề mặt đường và vũng nước ngẫu nhiên để mất vết ô vuông giả, bật hiệu ứng mưa rơi rõ hơn, đặt xe buýt vào ngã tư có đường thoát và thêm xe con + người đi bộ khuất một phần sau xe buýt.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Chập tối trên đường phố trước tòa nhà chung cư có cửa cuốn bên phải, mặt đường ẩm mờ phản chiếu nhẹ nhưng thiếu hạt mưa rơi và sương mù. `bus #1` nằm chắn ngang vạch vàng đôi giữa đường thẳng và chĩa đầu vào vỉa hè bên phải, phía trước có `person #3` (vẫn là mẫu nhân vật kaki quen thuộc) đi gần bánh sau; vắng hoàn toàn xe con và người thứ hai.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) bám sát đường viền, chính xác, không có đối tượng bị bỏ sót.
- Cần cải thiện kịch bản: Tránh spawn xe buýt chắn ngang giữa đoạn đường thẳng trước vỉa hè; tăng số lượng/phạm vi spawn xe tự do gần ego (40 xe trên toàn Town03 đang quá thưa), đổi trang phục người đi bộ sang màu tối dễ lẫn nền đêm và thêm ca che khuất sau xe buýt.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Chập tối có đèn đường trái và lớp sương nhẹ ở khu nhà xa bên trái, mặt đường ẩm nhưng vẫn thiếu hạt mưa rơi. Ảnh có `bus #1`, `person #3` ở trước thân xe, `car #17` ló đầu ở phía sau đuôi xe buýt và `car #7` dưới gầm đuôi xe; tuy nhiên đầu xe buýt sát tường bê tông bên phải tạo quầng sáng đèn pha tròn rất gắt và vô lý trên tường, vẫn thiếu người thứ hai sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) chuẩn xác. `car #17` (`vis=0.27`) lộ phần đầu xe có đèn sáng ở rìa trái xe buýt nên đáng giữ làm ca che khuất khó; ngược lại `car #7` (`vis=0.02`) chỉ thấy vệt gầm mỏng dưới đuôi xe buýt, gần như không thể nhận diện bằng mắt thường nên **cần lọc bỏ**.
- Cần cải thiện kịch bản: Ngăn spawn xe buýt sát tường chắn để tránh vệt đèn pha tròn giả; lọc bỏ nhãn `visibility < 0.15` (`car #7`); chỉnh `car #17` lùi nhẹ ra ngoài cho lộ rõ hơn (~0.4) và thêm người bước ra cùng phía sau xe buýt.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh chập tối gần tường bê tông bên phải và nhánh đường cắt ngang, lặp lại rất gần với ảnh 04 (`1ec8b76a.png`), mặt đường ướt nhẹ phản chiếu ánh đèn nhưng thiếu hạt mưa. Khung hình có `bus #1` chắn ngang đường, `person #3` đi ngang (chân hơi thiếu bóng tiếp đất nên cảm giác hơi lơ lửng) và 1 xe con thể thao màu đỏ sẫm chạy ở nhánh đường bên phải; không có người khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #14` (`vis=0.97`, sát mép phải khung hình) đều có mask và box ôm sát, không sót vật thể nào.
- Cần cải thiện kịch bản: Giảm trùng lặp vị trí/góc chụp giữa các frame trên cùng ngã rẽ Town03, thêm người đi bộ thứ hai lấp ló ở đầu hoặc đuôi xe buýt, bổ sung bóng tiếp xúc mềm cho người đi bộ và tăng hiệu ứng mưa rơi.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Chập tối tại đoạn đường sát tường bê tông cao bên phải (tương tự bối cảnh ảnh 02 `097fbf54.png`), mặt đường ẩm phản chiếu nhẹ, không thấy hạt mưa rơi và sương mù yếu. `bus #1` chắn hết lòng đường với bánh sau bên trái lún nhẹ vào mép vỉa hè và đầu xe sát tường phải; `person #3` đứng gần đầu xe buýt nhưng vẫn dùng đúng model kaki lặp lại và thiếu hẳn xe con lẫn người khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.98`, trừ phần chân cột đèn nhỏ phía sau đuôi xe ở góc trái) và `person #3` (`vis=1.00`) có mask và box sát khít đường viền, không bỏ sót nhãn nào.
- Cần cải thiện kịch bản: Kiểm tra ranh giới lòng đường để bánh xe buýt không đè lún vào vỉa hè trái, đa dạng hóa vị trí tránh lặp đoạn tường bê tông cụt, thêm xe con phía trước và người đi bộ thứ hai khuất nửa thân sau xe buýt.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Chập tối trên đường 2 làn cạnh công viên nhỏ bên phải, mặt đường ẩm phẳng với ánh sáng gầm xe loang nhẹ, gần như không thấy hạt mưa rơi hay sương mù. Ảnh có `bus #1` chắn ngang trọn mặt đường, `person #3` băng ngang gần bánh trước và thêm `person #7` (nữ áo xanh lá, quần tối) đứng trên vỉa hè bên phải; tuy nhiên người thứ hai không bị xe buýt che khuất, thùng rác trên vỉa hè phải bị nghiêng lệch trông hơi giả và thiếu hẳn xe con.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #7` (`vis=1.00`) đều ôm sát viền (kể cả gương chiếu hậu phải sát vai `person #7`), không sót nhãn nào.
- Cần cải thiện kịch bản: Cho `person #7` bước xuống lòng đường hoặc đứng khuất nửa người sau đuôi/đầu xe buýt để tạo ca che khuất thật sự, thêm xe con phía trước và tăng hiệu ứng mưa rơi trên khung hình.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Chập tối gần khu vực cầu vượt sắt xa bên trái và tường gạch bên phải (khá giống ảnh 11 `5b7d2bfe.png`), mặt đường phía gần lộ rõ các ô vuông texture phản chiếu bóng thô và vẫn thiếu hạt mưa rơi. `bus #1` chắn ngang đường thẳng với đầu xe sát dải cỏ và tường gạch phải, phía trước có `person #3` đi ngang chỗ chữ CARLA; vắng hoàn toàn xe con và người khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) có mask và box bám rất sát và chính xác, không sót vật thể nào.
- Cần cải thiện kịch bản: Khắc phục bề mặt đường lộ ô vuông bằng vũng nước tự nhiên và độ nhám ngẫu nhiên, tăng cường độ mưa (`rain` 60–75), chuyển xe buýt ra ngã tư thay vì chắn ngang đường thẳng sát tường gạch, và bổ sung xe con cùng người thứ hai.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Chập tối có đèn đường phía trên, mặt đường ẩm có độ bóng phản chiếu nhẹ ở làn giữa nhưng không thấy hạt mưa rơi hay sương mù rõ. `bus #1` nằm vuông góc chắn ngang toàn bộ mặt đường (bánh sau sát bó vỉa trái, đầu xe hướng thẳng vào hàng rào gỗ trắng bên phải) và có `person #3` đi ngang trước cửa trước; thiếu xe con phía trước và người khuất sau xe buýt.
- Nhận xét nhãn: Mask và box của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) khớp rất sát viền (gồm cả gương chiếu hậu phải), không có đối tượng bị bỏ sót hoặc che khuất nặng.
- Cần cải thiện kịch bản: Đặt xe buýt theo góc rẽ tự nhiên (lệch 30–60° theo làn có mũi tên rẽ) thay vì chắn vuông góc đâm vào hàng rào trắng, bổ sung xe con ở làn bên cạnh và thêm người thứ hai ló ra sau xe buýt.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Bối cảnh ngã tư lớn chập tối có đèn tín hiệu giao thông bật đỏ và ánh đèn ấm từ các tòa nhà hai bên, mặt đường có vũng nước phản chiếu nhẹ ở góc phải nhưng vẫn chưa thấy hạt mưa rơi. `bus #1` nằm ngang giữa giao lộ đúng chiều lưu thông (hợp lý hơn hẳn các ảnh đường thẳng) cùng `person #3` đi ngang trước thân xe; tuy nhiên cả ngã tư vẫn trống vắng xe con và thiếu người đi bộ khuất sau xe buýt.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) ôm sát hoàn hảo, không sót nhãn nào.
- Cần cải thiện kịch bản: Giữ bối cảnh ngã tư đèn đỏ này nhưng bổ sung 2–3 xe con dừng chờ hoặc cắt ngang, đặt người đi bộ băng qua đúng vạch kẻ đường hoặc ló ra sau xe buýt, và tăng hiệu ứng mưa rơi để phản chiếu ánh đèn giao thông rõ hơn.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bối cảnh dưới gầm cầu vượt thép có trụ bê tông lớn bên phải vào lúc chập tối, mặt đường ẩm phản chiếu nhẹ ánh đèn nhưng do cầu vượt che phía trên nên không thấy mưa rơi hay sương mù. `bus #1` chắn ngang lòng đường với đầu xe và gương phải sát ngay trụ cầu bê tông bên phải (trông như sắp đâm vào trụ), phía trước có `person #3` đi ngang, thiếu xe con và người khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask sát chuẩn (phần gương phải trước nền trụ cầu vẫn gom đúng vào `bus #1`), không bỏ sót đối tượng nào.
- Cần cải thiện kịch bản: Tránh spawn xe buýt đâm trực diện vào trụ cầu bê tông (chỉ dùng trụ cầu để tạo tình huống che khuất người đi bộ ló ra một nửa nếu cần), bổ sung xe con cùng chiều/ngược chiều và ưu tiên không gian mở để thể hiện rõ mưa đêm theo kịch bản S-01.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Chập tối tại ngã tư rộng gần cầu vượt dầm vàng phía sau, mặt đường ẩm có phản chiếu ánh đèn xe buýt và đèn pha xe con bên trái nhưng vẫn thiếu hạt mưa rơi rõ và sương mù yếu. Tình huống khá sát S-01 với `bus #1` cắt ngang giao lộ hợp lý, `person #3` băng qua trước đuôi xe buýt và `car #4` màu xanh đen ló đầu từ phía sau đuôi xe bên trái; tuy nhiên vẫn thiếu người đi bộ khuất sau xe buýt và góc dưới phải hơi loang bóng phẳng.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `car #4` (`vis=0.58`, bị che nửa sau) đều có box và mask ôm sát chuẩn xác. Tuy nhiên xuất hiện nhãn lỗi **`car #2` (`vis=0.00`)** chỉ vài pixel ngay cạnh bánh sau xe buýt, hoàn toàn không thấy trên RGB nên **cần lọc bỏ**.
- Cần cải thiện kịch bản: Lọc bỏ mọi đối tượng có `visibility < 0.15` để loại `car #2`; bổ sung thêm người đi bộ thứ hai ló ra sau xe buýt cạnh `car #4`, thay đổi trang phục người đi bộ chính và tăng hạt mưa rơi rõ hơn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Bối cảnh lại rơi vào trong hầm đường bộ sáng đèn trần (tương tự ảnh 08 `40394169.png`), hoàn toàn mất điều kiện chập tối −8°, mưa và sương ngoài trời của S-01. `bus #1` chắn ngang vạch vàng đôi trong hầm và phần đuôi khuất sau trụ bê tông lớn bên trái rất vô lý, phía trước chỉ có `person #3`, thiếu hẳn xe con và người khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.86`) được mask tách chuẩn dọc theo cạnh nghiêng của trụ bê tông che chắn; `person #3` (`vis=1.00`) ôm sát viền, không bỏ sót đối tượng nào.
- Cần cải thiện kịch bản: Loại bỏ khu vực hầm chui khỏi danh sách vị trí spawn của S-01 để giữ đúng ánh sáng chập tối và thời tiết mưa; thêm xe con phía trước và người đi bộ thứ hai ở không gian giao lộ ngoài trời.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Chập tối cạnh cầu vượt thép phía trên (gần khu vực ảnh 20), mặt đường ẩm phản chiếu nhẹ dãy cây bên trái nhưng không thấy hạt mưa rơi hay sương mù. `bus #1` chắn ngang đoạn đường thẳng không có giao lộ với bánh trước leo hẳn lên vỉa hè lát gạch bên phải trước cửa kính tòa nhà, phía trước có `person #3` đi ngang và thiếu hoàn toàn xe con lẫn người thứ hai.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) ôm sát chính xác, không bị sót nhãn hay dư nền.
- Cần cải thiện kịch bản: Cấm spawn xe buýt leo vỉa hè và chắn ngang đường thẳng; đưa xe ra ngã tư hợp lệ, tăng mật độ xe tự do quanh camera để có xe con phía trước, thêm người khuất sau xe buýt và bật hạt mưa rõ hơn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm đường bộ tối có đoạn cua nhiều trụ cột bên phải, không có mưa/sương hay ánh sáng chập tối ngoài trời. Ảnh mắc **lỗi va chạm vật lý nghiêm trọng**: `bus #1` đâm xuyên cắt ngang qua chính giữa một trụ bê tông khổng lồ khiến xe buýt bị tách làm hai đoạn trước-sau trụ; `person #3` đứng sát mép trụ trong vùng bóng tối rất khó nhận diện, đồng thời thiếu xe con.
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.66`) tách đúng hai mảnh bị trụ bê tông cắt ngang và `person #3` (`vis=1.00`) bám sát dù rất tối; tuy nhiên vì **lỗi xe buýt xuyên trụ cột quá phi lý**, khung hình này **nên loại bỏ** khỏi tập dữ liệu huấn luyện.
- Cần cải thiện kịch bản: Loại bỏ hầm đường bộ khỏi kịch bản và bắt buộc kiểm tra va chạm 3D (bounding box collision check với cột, tường, cây) khi spawn xe buýt để không sinh ra ảnh xuyên vật thể.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Chập tối sẫm đúng chất đêm mưa hơn hẳn các ảnh khác, tại ngã tư khu dân cư có vạch kẻ qua đường rõ nét và mặt đường ẩm tối phản chiếu đèn pha xe con; tuy nhiên vẫn hầu như chưa thấy hạt mưa rơi trong không khí. `bus #1` chạy ngang ngã tư hợp lý, phía trước có `person #3` (cùng mẫu kaki) và bên phải đầu xe buýt có `car #6` màu đỏ bật đèn pha ló mũi xe; thiếu người khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`), `person #3` (`vis=1.00`) và `car #6` (`vis=0.46`, lộ nửa đầu xe bên phải) đều có box và mask sát đẹp, đáng giữ. Tuy nhiên có nhãn lỗi **`car #2` (`vis=0.00`)** chỉ 1–2 pixel sát bên trái bánh sau xe buýt -> **cần lọc bỏ**.
- Cần cải thiện kịch bản: Lọc bỏ nhãn có `visibility < 0.15` (`car #2`); giữ bối cảnh ngã tư tối có vạch qua đường này nhưng cho người đi bộ bước trên vạch kẻ trắng hoặc ló ra sau xe buýt, đồng thời tăng cường độ mưa (rain 65–75) để thấy rõ vệt mưa trước ánh đèn pha.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Chập tối cạnh cầu vượt sắt dầm vàng bên trái (lặp gần với cảnh 23 `b5167bd2.png`), mặt đường phía gần lộ rõ các ô vuông phản chiếu thô và thiếu hạt mưa rơi. `bus #1` chắn ngang đường thẳng với bánh trước leo lên vỉa hè phải, phía trước có `person #3` đi ngang và ở tít cuối đường dưới gầm cầu vượt bên trái có một xe con rất nhỏ (`car #4`), vẫn thiếu người khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.99`) và `person #3` (`vis=1.00`) có box và mask sát chuẩn. Riêng `car #4` (`vis=1.00`) tuy không bị che khuất nhưng ở quá xa nên kích thước chỉ khoảng ~10×6 px, mắt thường rất khó phân biệt trên ảnh gốc -> **nên lọc bỏ theo ngưỡng kích thước tối thiểu** (hoặc kéo lại gần hơn).
- Cần cải thiện kịch bản: Bổ sung quy tắc lọc nhãn quá nhỏ (dưới ~15–20 px), cấm spawn xe buýt leo vỉa hè trên đường thẳng, khử vân ô vuông mặt đường và đặt xe con vào vùng tương tác gần camera (15–30 m).

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Chập tối tại đoạn đường tối sẫm kẹp giữa khối tường chắn lớn bên trái (che kín 1/3 trái khung hình) và tường bê tông phải, mặt đường ẩm có phản chiếu ánh đèn dưới chân người nhưng không thấy mưa rơi rõ. Ảnh mắc lỗi bố cục nặng: `bus #1` bị vách tường bên trái cắt/xuyên mất phần đuôi xe còn đầu xe sát tường phải; `person #3` đứng sát mép tường trong vùng bóng tối gần như chìm vào nền, thiếu hoàn toàn xe con.
- Nhận xét nhãn: `bus #1` (`vis=0.80`) được mask bám sát theo đường cắt của bức tường bên trái; `person #3` (`vis=1.00`) khớp viền dù ảnh RGB rất tối. Tuy nhiên do lỗi đuôi xe buýt đâm vào tường bên trái và góc khuất quá nặng, khung hình này kém thực tế để đưa vào tập huấn luyện.
- Cần cải thiện kịch bản: Kiểm tra khoảng trống hai bên camera để không đặt xe buýt đâm vào hoặc bị tường che ngang gần camera, tăng ánh sáng môi trường/đèn đường ở vùng tối để còn phân biệt được người đi bộ và bổ sung xe con.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Chập tối trên đường phố trước tòa nhà ban công có cửa cuốn bên phải (tương tự cảnh 12 `6274601d.png`), mặt đường ẩm phẳng, không thấy hạt mưa rơi hay sương mù rõ. Ảnh có `bus #1` chắn ngang vạch vàng đôi, `person #3` đi ngang gần đầu xe và thêm `person #29` (nam áo sơ mi caro, quần jean) đứng trên vỉa hè xa bên phải; tuy nhiên `person #29` không bị che khuất và khung hình vẫn vắng xe con.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`), `person #3` (`vis=1.00`) và `person #29` (`vis=1.00`) ôm sát chính xác, không bỏ sót đối tượng nào.
- Cần cải thiện kịch bản: Đưa `person #29` sang vị trí ló nửa thân sau đuôi hoặc đầu xe buýt để tạo ca che khuất đúng kịch bản S-01, dời xe buýt vào ngã tư hợp lý, bổ sung xe con phía trước và tăng hiệu ứng mưa rơi.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Chập tối tại ngã tư có đèn giao thông (bên trái đèn xanh, phía trên xe buýt đèn đỏ), mặt đường ẩm phản chiếu khá phẳng, thiếu hạt mưa rơi và sương mù nhẹ. `bus #1` nằm ngang giao lộ nhưng bánh trước chạm mép vỉa hè phải ngay sát cột đèn tín hiệu trắng, phía trước có `person #3` đi ngang giữa thân xe; cả ngã tư vẫn vắng hoàn toàn xe con và thiếu người thứ hai khuất sau xe buýt.
- Nhận xét nhãn: Box và mask của `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) ôm sát viền, chuẩn xác, không có đối tượng bị sót nhãn hay che khuất nặng.
- Cần cải thiện kịch bản: Lùi vị trí xe buýt vào giữa lòng giao lộ để bánh trước không chạm vỉa hè sát cột đèn, thêm 1–2 xe con dừng chờ hoặc chạy cắt ngang cùng người đi bộ thứ hai sau xe buýt, và tăng cường độ mưa rơi rõ rệt.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Chập tối sát bức tường bê tông cao bên phải (lặp lại rất gần với cảnh 13 `659549ba.png` và 15 `72f550e0.png`), mặt đường ẩm hơi lộ ô vuông mờ, đèn pha xe buýt chiếu tạo quầng sáng trắng gắt lên tường bên phải và không thấy hạt mưa rơi. Ảnh có `bus #1`, `person #3` ở trước đầu xe và `car #2` ẩn gần hết dưới gầm đuôi xe buýt, thiếu người khuất sau xe buýt.
- Nhận xét nhãn: `bus #1` (`vis=0.98`) và `person #3` (`vis=1.00`) bám sát chính xác. Ngược lại, `car #2` (`vis=0.09`) bị thân xe buýt che tới 91%, chỉ lộ khe gầm và mép bánh dưới đuôi xe nên gần như không nhận diện được xe hơi trên ảnh RGB -> **cần lọc bỏ**.
- Cần cải thiện kịch bản: Áp dụng bộ lọc loại bỏ nhãn có `visibility < 0.15` (`car #2`); tránh đặt xe buýt chắn ngang rọi đèn sát tường bê tông; bổ sung xe con lộ diện rõ hơn cùng người đi bộ ló ra sau xe buýt, và tăng mật độ mưa.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Thời tiết và bối cảnh chưa đạt chuẩn S-01:** Dù đặt `mưa 42, sương 12, mặt trời −8°`, hầu hết cả 30 ảnh đều **không thấy hạt mưa rơi** và sương mù rất mờ nhạt; một số ảnh lộ texture ô vuông phản chiếu giả trên mặt đường (`5b7d2bfe.png`, `8ebd5b5d.png`, `d5f2d73a.png`). Đặc biệt có 3 ảnh lọt vào trong hầm đường bộ sáng đèn trần mất hoàn toàn mưa/trời tối (`40394169.png`, `aa16401a.png`, `ba18d40f.png`).
  2. **Vị trí xe buýt phi thực tế và lỗi va chạm hình học:** Xe buýt thường xuyên bị đặt vuông góc chắn ngang giữa đường thẳng hoặc chĩa đầu sát tường bê tông/hàng rào (`0043cbf5.png`, `4cdef839.png`, `6274601d.png`, `659549ba.png`, `96ed17c4.png`, `f49a4e3a.png`), nhiều ảnh leo bánh lên vỉa hè/bãi cỏ (`097fbf54.png`, `1ec8b76a.png`, `506e3c94.png`, `72f550e0.png`, `b5167bd2.png`, `d5f2d73a.png`), thậm chí đâm xuyên thân cây (`097fbf54.png`), xuyên trụ bê tông chia đôi xe (`ba18d40f.png`), hoặc bị tường cắt đuôi (`dc597ecd.png`).
  3. **Thiếu đa dạng nhân vật, mật độ thưa và sót nhãn nhiễu visibility quá thấp:** Toàn bộ 30 ảnh lặp lại đúng 1 mẫu người đi bộ chính mặc đồ kaki (`person #3`) luôn lộ 100% trước thân xe buýt; rất ít xe tự do xung quanh (đa số không có xe con phía trước dù tối đa 40 xe) và hầu như không có người đi bộ khuất sau xe buýt. Đồng thời bộ nhãn sinh tự động còn giữ các box cực nhỏ hoặc bị che gần hết dưới gầm xe buýt như `car #1` `vis=0.01` (`2b359456.png`), `car #2` `vis=0.03` (`40394169.png`), `car #7` `vis=0.02` (`659549ba.png`), `car #2` `vis=0.00` (`a3cc7d29.png`, `cac46a37.png`), `car #2` `vis=0.09` (`f49a4e3a.png`) và `car #4` quá xa (`d5f2d73a.png`).
- Tình huống còn thiếu:
  - Ca biên người đi bộ (đặc biệt là **trẻ em** có vóc dáng thấp) mới bước ló ra một nửa thân từ sau xe buýt đang đỗ hoặc đang rẽ (`visibility` 0.2–0.6).
  - Bối cảnh đường phố đặc trưng Việt Nam: ngõ hẹp nhiều xe đỗ hai bên lề che tầm nhìn, giờ tan tầm mật độ dày đặc, và **xe máy / xe đạp** (cùng người điều khiển) chạy xen kẽ giữa ô tô và xe buýt.
  - Điều kiện thời tiết khắc nghiệt thực tế: mưa lớn thấy rõ vệt mưa và giọt nước trên kính lái, đường ngập loang ánh đèn pha xe ngược chiều gây chói lóa (glare), sương mù dày hạn chế tầm nhìn, người mặc áo mưa hoặc đồ tối màu ban đêm.
- Đề xuất kịch bản cho lần chạy sau:
  - **Bản đồ & vị trí đặt xe:** Mở rộng sang nhiều bản đồ (Town01, Town02, Town05, Town10HD) để giảm lặp góc cảnh; **loại bỏ waypoint trong hầm đường bộ**, chỉ spawn xe buýt cắt ngang tại **ngã ba/ngã tư hoặc bến dừng hợp lệ**, kèm kiểm tra va chạm 3D (bounding box collision check với cây, cột, tường, bó vỉa) để loại triệt để lỗi xuyên vật thể và leo vỉa hè.
  - **Thời tiết & ánh sáng:** Tăng cường độ mưa lên `65–80` (kèm post-process/hạt mưa rõ trên khung hình), nâng sương mù lên `25–40` ở một phần dữ liệu, giữ mặt trời `−5°` đến `−10°` kết hợp đèn pha xe ngược chiều và cải thiện độ nhám/vũng nước mặt đường để bỏ lỗi ô vuông phản chiếu.
  - **Mật độ & hành vi actor:** Tập trung spawn xe tự do trong bán kính 30–60 m quanh ego để luôn có xe con phía trước; sinh chuỗi frame liên tiếp khi người thứ hai/trẻ em ló dần từ sau xe buýt; đa dạng hóa trang phục/giới tính/độ tuổi người đi bộ (bao gồm đồ tối màu ban đêm).
  - **Quy tắc lọc nhãn:** Giữ lại các ca che khuất vừa có giá trị huấn luyện (`visibility >= 0.15` như `car #17` `vis=0.27`, `car #4` `vis=0.58`, `car #6` `vis=0.46`); **lọc bỏ** mọi nhãn có `visibility < 0.15` hoặc kích thước box nhỏ hơn ~15–20 px, đồng thời loại các frame lỗi va chạm vật lý nặng (`097fbf54.png`, `ba18d40f.png`, `dc597ecd.png`).
