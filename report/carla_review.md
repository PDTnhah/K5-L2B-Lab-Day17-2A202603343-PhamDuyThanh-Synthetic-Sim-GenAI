# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Cảnh sáng đều, không có đèn xe, không thấy mưa. Có 1 xe buýt nằm ngang đường và 1 người băng qua phía trước, thấy trọn người, đường trống, không có xe con. So với S-01: đúng bố cục xe buýt và người, sai mưa, ánh sáng và mật độ    .
- Nhận xét nhãn: Box và mask của `bus` và `person` đều sát vật, giữ cả hai.
- Cần cải thiện kịch bản: Tăng mưa, thêm mặt đường ướt, đặt xe con phía trước lộ một phần sau xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đèn đường sáng, mặt đường hơi phản chiếu nhưng không thấy mưa rơi. Xe buýt nằm ngang, đuôi xe lấn lên vỉa hè và bị một cái cây đâm xuyên thân; 1 người băng qua sát đầu xe, không có xe con. So với S-01: đúng bố cục, sai mưa và mật độ, vị trí xe buýt không thật.
- Nhận xét nhãn: Box và mask `bus` sát vật, đã trừ phần lá cây che; `person` sát vật, giữ cả hai.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi đặt xe buýt để không trùng cây và vỉa hè, thêm xe con phía trước.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư có đèn đường và đèn tín hiệu, không thấy mưa. Xe buýt nằm ngang giữa giao lộ, 1 người băng qua phía trước, thấy trọn người, giao lộ trống. So với S-01: đúng bố cục, sai mưa và mật độ.
- Nhận xét nhãn: Box và mask `bus`, `person` đều sát vật, giữ cả hai.
- Cần cải thiện kịch bản: Tăng mưa, thêm xe chờ đèn ở các hướng của ngã tư.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đèn đường sáng, mặt đường hơi ướt. Xe buýt nằm ngang, đuôi xe đè lên vỉa hè, thân cây che một phần đuôi; người đứng trên mép vỉa hè chứ không băng qua đường, có 1 xe con đỏ ở xa bên phải. So với S-01: có xe con nhưng người không băng qua, chưa đúng tình huống.
- Nhận xét nhãn: Box và mask `bus` (đã trừ phần cây che), `person`, `car` đều sát vật, giữ cả ba.
- Cần cải thiện kịch bản: Đặt người xuống lòng đường đi ngang trước xe buýt, dời xe buýt khỏi vỉa hè.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Ánh sáng đều, không thấy mưa. Xe buýt đặt quá gần, bị cắt mép trái, đầu xe lấn lên vỉa hè có chậu hoa; 1 người băng qua phía trước, thấy trọn người, không có xe con. So với S-01: xe buýt gần hơn yêu cầu, sai mưa và mật độ.
- Nhận xét nhãn: `bus` và `person` sát vật, giữ. Box `car` chỉ là dải mỏng lộ dưới gầm xe buýt, nên lọc.
- Cần cải thiện kịch bản: Lùi xe buýt ra xa cho lọt khung, cho xe con phía sau ló ra ở mép xe buýt.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Trời tối hơn các ảnh khác, gần đúng chập tối, không thấy mưa. Xe buýt nằm ngang trên đường rộng, 1 người băng qua phía trước, thấy trọn người, không có xe con hay người trên vỉa hè. So với S-01: đúng bố cục và ánh sáng, sai mưa và mật độ.
- Nhận xét nhãn: Box và mask `bus`, `person` đều sát vật, giữ cả hai.
- Cần cải thiện kịch bản: Tăng mưa, thêm xe con và người trên vỉa hè.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đèn đường sáng, mặt đường phản chiếu đèn đỏ nhưng không thấy mưa rơi. Xe buýt nằm ngang, 1 người băng qua phía trước; bên trái có 1 xe con đậu ở làn khác, thấy gần trọn. So với S-01: đúng bố cục, có xe con, mưa chưa rõ.
- Nhận xét nhãn: `bus`, `person` và xe con bên trái sát vật, giữ. Box `car` dưới gầm xe buýt chỉ là dải mỏng, nên lọc.
- Cần cải thiện kịch bản: Tăng mưa, cho xe con phía trước ló ra ở mép xe buýt thay vì chỉ lộ dưới gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm xe có cột bê tông và đèn tường, sàn lại có vũng nước như ngoài trời mưa. Xe buýt nằm ngang sát cột, người đi qua cạnh cột, không có xe con. So với S-01: đúng bố cục nhưng tình huống hơi vô lý, xe buýt khó đỗ ngang trong hầm xe bé như vậy được.
- Nhận xét nhãn: `bus` và `person` sát vật, giữ. Box `car` dưới gầm xe buýt chỉ là dải mỏng, nên lọc.
- Cần cải thiện kịch bản: Loại các điểm spawn trong hầm, chỉ lấy đường ngoài trời.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Ánh sáng đều, mặt đường hơi ướt. Xe buýt nằm ngang, 1 người băng qua phía trước, thấy trọn người, không có xe con. So với S-01: đúng bố cục, sai mưa và mật độ, vị trí xe buýt không thật.
- Nhận xét nhãn: Box và mask `bus`, `person` đều sát vật, giữ cả hai.
- Cần cải thiện kịch bản: thêm xe con, người đi bộ, thời tiết mưa

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu dân cư có cỏ và nhà thấp, đường cong, mặt đường hơi ướt. Xe buýt nằm ngang chắn khúc cua, người băng qua sát bánh sau, không có xe con, không thấy mưa rơi. So với S-01: đúng bố cục, sai mưa và mật độ.
- Nhận xét nhãn: `bus` và `person` sát vật; người chồng lên bánh xe trong ảnh nhưng đứng phía trước nên không bị che, giữ cả hai.
- Cần cải thiện kịch bản: xe đang đi lên cỏ, thay đổi bố cục, thêm xe con, thời tiết mưa.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng có đèn đường và cây, không thấy mưa rơi. Xe buýt nằm ngang, 1 người băng qua phía trước, thấy trọn người, không có xe con. So với S-01: đúng bố cục, sai mưa và mật độ.
- Nhận xét nhãn: Box và mask `bus`, `person` đều sát vật, giữ cả hai.
- Cần cải thiện kịch bản: thời tiết mưa, thêm xe con.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Ánh sáng đều, không thấy mưa. Xe buýt đặt gần, chiếm gần hết bề ngang khung; người băng qua sát bánh sau, không có xe con. So với S-01: đúng bố cục, sai mưa và mật độ.
- Nhận xét nhãn: Box và mask `bus`, `person` đều sát vật, giữ cả hai.
- Cần cải thiện kịch bản: Lùi xe buýt ra xa hơn, thêm mưa và xe con.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Mặt đường ướt, có phản chiếu đèn. Xe buýt nằm ngang, đầu xe gần chạm vách đá có đốm đèn chói, người băng qua phía trước, sau đuôi xe buýt có 1 xe con ló ra một phần. So với S-01: khá sát kịch bản (mặt đường ướt, xe con bị che), vị trí xe buýt chưa thật.
- Nhận xét nhãn: `bus`, `person` và xe con ló sau đuôi sát vật, giữ xe con làm ca bị che. Box `car` dưới gầm xe buýt quá mỏng, nên lọc.
- Cần cải thiện kịch bản: thay đổi vị trí xe cho hợp lí hơn và giảm đèn chiếu vào vách.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đèn đường sáng, không thấy mưa rơi. Xe buýt nằm ngang, 1 người băng qua phía trước; bên phải có 1 xe con đỏ, bị mép ảnh cắt. So với S-01: đúng bố cục, có xe con, mưa chưa rõ.
- Nhận xét nhãn: `bus`, `person`, `car` đều sát vật; box xe con bị cắt ở mép ảnh nhưng đúng phần nhìn thấy, giữ cả ba.
- Cần cải thiện kịch bản: Tăng mưa
## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Mặt đường ướt có vũng nước, rõ hơn các ảnh khác. Xe buýt nằm ngang, đầu xe sát vách tường bên phải, người băng qua ngay trước đầu xe, không có xe con. So với S-01: bố cục, sai mật độ.
- Nhận xét nhãn: Box và mask `bus`, `person` đều sát vật, giữ cả hai.
- Cần cải thiện kịch bản: thêm xe con phía trước và người trên vỉa hè.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Xe buýt nằm ngang, đầu xe lấn lên vỉa hè; có 2 người: 1 người băng qua trước bánh trước, 1 người mặc áo ba lỗ đứng trên vỉa hè, không có xe con. So với S-01: đúng bố cục, có thêm người, thiếu xe con.
- Nhận xét nhãn: `bus` và 2 `person` đều sát vật, giữ hết.
- Cần cải thiện kịch bản: dời xe buýt khỏi vỉa hè, thêm xe con, thời tiết mưa,.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng, mặt đường ướt, không thấy mưa rơi. Xe buýt đặt gần, chiếm gần hết khung, người băng qua sát đuôi xe, không có xe con. So với S-01: đúng bố cục, sai mật độ.
- Nhận xét nhãn: Box và mask `bus`, `person` đều sát vật, giữ cả hai.
- Cần cải thiện kịch bản: Lùi xe buýt ra xa hơn, thêm xe con và người khác trong khung.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường có mũi tên rẽ, hàng rào và cây, mặt đường phản chiếu đèn. Xe buýt đặt gần, chiếm gần hết khung; người băng qua phía trước, thấy trọn người, không có xe con. So với S-01: đúng bố cục và mặt đường ướt, sai mật độ.
- Nhận xét nhãn: Box và mask `bus`, `person` đều sát vật, giữ cả hai.
- Cần cải thiện kịch bản: Thêm xe con và người trên vỉa hè, thêm hạt mưa rơi.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ và nhà gạch, mặt đường ướt có vệt phản chiếu. Xe buýt nằm ngang giữa giao lộ, người đứng trước xe, thấy trọn người; ngã tư không có xe nào khác. So với S-01: đúng bố cục và mưa, sai mật độ.
- Nhận xét nhãn: Box và mask `bus`, `person` đều sát vật, giữ cả hai.
- Cần cải thiện kịch bản: Thêm xe dừng đèn đỏ ở các hướng, đặt xe buýt trong làn đường thay vì giữa giao lộ.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới gầm cầu, có nhà hai bên, mặt đường hơi ướt dù có mái cầu che. Xe buýt nằm ngang, người băng qua trước đầu xe, không có xe con. So với S-01: đúng bố cục, sai bối cảnh và mật độ.
- Nhận xét nhãn: Box và mask `bus`, `person` đều sát vật, giữ cả hai.
- Cần cải thiện kịch bản: thêm xe con, thời tiết mưa

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Mặt đường ướt có phản chiếu, đèn đường sáng. Xe buýt nằm ngang, người băng qua phía trước; bên trái có 1 xe con bật đèn pha ló ra sau đuôi xe buýt. So với S-01: sát kịch bản nhất (xe buýt, người, xe con bị che, mặt đường ướt).
- Nhận xét nhãn: `bus`, `person` và xe con bên trái sát vật, giữ xe con làm ca bị che một nửa. Box `car` dưới gầm xe buýt gần như không thấy, nên lọc.
- Cần cải thiện kịch bản: Giữ làm ca mẫu, thêm frame người cũng bị xe buýt che một phần.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong đường hầm, vách bê tông bên trái che đuôi xe buýt, người băng qua trước đầu xe; không có mưa và không có xe con. So với S-01: đúng bố cục, sai bối cảnh, mưa và mật độ.
- Nhận xét nhãn: `bus` sát vật, mask đã trừ phần vách che; `person` sát vật, giữ cả hai.
- Cần cải thiện kịch bản: thay đổi vị trí xe cho hợp lí hơn, sai thoi tiet.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới kết cấu thép có đèn sáng, có ghế đá và bụi cây, mặt đường ướt phản chiếu. Xe buýt nằm ngang, người băng qua phía trước, thấy trọn người, không có xe con. So với S-01: đúng bố cục và mặt đường ướt, sai mật độ.
- Nhận xét nhãn: Box và mask `bus`, `person` đều sát vật, giữ cả hai.
- Cần cải thiện kịch bản: Thêm xe con và người trên vỉa hè, tránh vị trí có mái che phía trên.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Hầm xe, tối. Một cột bê tông lớn đâm xuyên giữa thân xe buýt; người mặc đồ tối đứng trước cột, gần như không nhìn thấy, không có xe con. So với S-01: sai bối cảnh, vị trí xe buýt bị lỗi.
- Nhận xét nhãn: Mask `bus` bị cột chia đôi, box vẫn bao cả xe; `person` có nhãn nhưng mắt thường khó thấy. Nên loại cả ảnh vì lỗi va chạm.
- Cần cải thiện kịch bản: thay đổi vị trí xe cho hợp lí hơn

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Tối hơn các ảnh khác, đúng chập tối, có vạch qua đường. Xe buýt nằm ngang trước vạch, người mặc đồ tối băng qua sát bánh trước, sau đầu xe buýt có xe con đỏ bật đèn ló ra một phần. So với S-01: sát kịch bản (ánh sáng, mặt đường ướt, xe con bị che).
- Nhận xét nhãn: `bus`, `person` và xe con ló sau đầu xe buýt sát vật, giữ. Box `car` dưới gầm xe buýt gần như không có pixel, nên lọc.
- Cần cải thiện kịch bản: Giữ làm ca mẫu về ánh sáng, thêm hạt mưa rơi và cho người đi trên vạch qua đường.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu cạn khung thép, mặt đường ướt phản chiếu. Xe buýt nằm ngang, đầu xe lấn lên vỉa hè sát tòa nhà; người băng qua phía trước, có 1 xe con rất nhỏ ở xa bên trái. So với S-01: đúng bố cục, sai mật độ, xe con quá xa.
- Nhận xét nhãn: `bus` và `person` sát vật, giữ. Box xe con ở xa quá nhỏ, nên lọc.
- Cần cải thiện kịch bản: Đưa xe con lại gần ngay sau xe buýt, dời xe buýt khỏi vỉa hè.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối, mặt đường ướt có phản chiếu đèn. Bức tường tối bên trái che đuôi xe buýt; người mặc đồ tối đứng giữa tường và xe buýt, gần như lẫn vào nền, không có xe con. So với S-01: đúng ánh sáng chập tối và mặt đường ướt, sai mật độ.
- Nhận xét nhãn: Mask `bus` đã trừ phần tường che; `person` sát vật nhưng khó nhìn, giữ làm ca khó về độ tương phản.
- Cần cải thiện kịch bản: thay đổi vị trí xe cho hợp lí hơn, thêm xe con, nên loại bỏ frame này do vô lí

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Khu phố có tòa nhà cao, mặt đường hơi ướt. Xe buýt nằm ngang, người đứng trước đầu xe, có thêm 1 người đứng trên vỉa hè bên phải, không có xe con. So với S-01: đúng bố cục, có thêm người, thiếu xe con.
- Nhận xét nhãn: `bus` và 2 `person` đều sát vật, giữ hết.
- Cần cải thiện kịch bản: Thêm xe con phía trước, tăng mưa cho rõ hơn.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu và cột đèn, không thấy mưa. Xe buýt nằm ngang sát cột đèn, người băng qua sát đuôi xe, không có xe con. So với S-01: đúng bố cục, sai mưa và mật độ.
- Nhận xét nhãn: Box và mask `bus`, `person` đều sát vật, giữ cả hai.
- Cần cải thiện kịch bản: Tăng mưa và độ ướt mặt đường, thêm xe chờ ở ngã tư.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đèn đường sáng, mặt đường hơi ướt. Xe buýt nằm ngang, đầu xe chạm vách đá có đốm đèn chói, nền giống ảnh 13; người băng qua trước đầu xe, không thấy rõ xe con. So với S-01: đúng bố cục, sai mật độ, cảnh lặp lại.
- Nhận xét nhãn: `bus` và `person` sát vật, giữ. Box `car` dưới gầm xe buýt chỉ là dải mỏng, nên lọc.
- Cần cải thiện kịch bản: Đổi điểm spawn để tránh lặp cảnh, cho xe con ló ra ở đuôi xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Mưa và chập tối chưa thể hiện: không ảnh nào thấy hạt mưa rơi, nhiều ảnh chỉ có mặt đường hơi ướt, ánh sáng phần lớn sáng đều. (2) Mật độ quá thấp: đa số ảnh không có xe con, rất ít người ngoài người chính. (3) Xe buýt đặt lỗi: đâm vào cây, cột, tường, lấn vỉa hè hoặc nằm trong hầm, dưới gầm cầu; lúc nào cũng vuông góc nên bố cục lặp lại.
- Tình huống còn thiếu: Người bị xe buýt che một phần hoặc vừa bước ra từ mép xe buýt (người chính luôn thấy trọn người); xe con phía trước nhìn thấy rõ ở làn xe ego; người đi bộ đa dạng (trẻ em, mặc áo mưa, cầm ô); xe buýt đặt chéo; mưa to có đèn pha và chói đèn.
- Đề xuất kịch bản cho lần chạy sau: Tăng mưa và độ ướt mặt đường, bật đèn pha xe; kiểm tra va chạm khi đặt xe buýt, loại điểm spawn trong hầm, dưới gầm cầu và trên vỉa hè; đặt xe con ở làn xe ego sau xe buýt và thêm người trên vỉa hè trong khung; thêm frame người bị che một phần, đổi góc xe buýt; khi xuất dữ liệu lọc các đối tượng không có box hoặc chỉ lộ dải mỏng dưới gầm xe buýt.
