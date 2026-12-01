# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ngã tư rộng, nhà gạch đỏ bên trái và nhà dân bên phải. Đèn đường sáng đều nên trông như chập tối hơn là đêm. Không thấy vệt mưa; mặt đường chỉ hơi bóng, không có vũng hay phản chiếu đèn, nên chưa đạt "mưa 42". Xe buýt nằm ngang đường khoảng 10–12 m, đúng S-01. Một người mặc đồ kaki đang bước qua trước cửa xe buýt, thấy toàn thân. Không có xe nào khác trong khung hình, khác hẳn mật độ "tối đa 40 xe".
- Nhận xét nhãn: Box bus #1 (vis 0.99) sát thân xe; mép phải kéo thêm khoảng 30 px để bao gương chiếu hậu, chấp nhận được. Box và mask person #3 (vis 1.00) sát. 13 xe và 3 người còn lại có bbox null (vis 0) nên lọc khỏi tập train. Không thấy vật nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa lên khoảng 70–80, thêm `wetness` khoảng 80 và `precipitation_deposits` khoảng 50 để có vũng nước phản chiếu đèn. Đặt thêm 2–3 xe đỗ hoặc chạy trong tầm nhìn để đúng mật độ yêu cầu.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường sát tường đá bên phải, có vỉa hè và cây bên trái. Mặt đường ướt thấy rõ (phản chiếu đèn đường giữa làn), là một trong số ít ảnh có cảm giác mưa. **Lỗi mô phỏng:** xe buýt spawn đè lên cây, thân cây xuyên qua phần đuôi xe và tán lá nằm lẫn với cửa sổ; đuôi xe còn trèo lên vỉa hè. Người đồ kaki đứng sát bánh trước, gần như chạm thân xe.
- Nhận xét nhãn: Mask bus #1 (vis 0.94) đã trừ đúng phần tán lá che, nhưng box vẫn bao cả vùng cây. Person #3 có box sát. 38 xe và người khác đều null. Ảnh hợp lệ về nhãn nhưng cảnh sai vật lý (xe đâm vào cây), nên **loại** khỏi tập train.
- Cần cải thiện kịch bản: Kiểm tra va chạm khi spawn: chỉ đặt xe buýt ở vị trí không có cây hay cột trong bán kính khoảng 2 m, hoặc dời spawn point sang làn trống. Lùi người ra cách thân xe ít nhất 1 m.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư có đèn tín hiệu, cột đèn và nhà cao tầng phía sau. Đường xám, gần như khô; không thấy mưa, chỉ có quầng sáng nhẹ quanh đèn. Xe buýt nằm ngang hoàn toàn, khoảng cách hợp lý. Người đồ kaki (cùng mẫu với ảnh 01) đang bước qua giữa thân xe. Cảnh vắng, không có xe khác.
- Nhận xét nhãn: Box bus #1 (vis 0.99) và person #3 (vis 1.00) đều sát, mask khớp. Car #2 (xe dẫn đầu theo kịch bản) và 4 xe khác bbox null vì bị xe buýt che hết. Không thiếu nhãn.
- Cần cải thiện kịch bản: Đổi mẫu người đi bộ (blueprint `walker`) để tránh lặp người kaki, thêm người cầm ô hoặc mặc áo mưa. Tăng mưa và độ ướt mặt đường. Cho xe dẫn đầu (car #2) đi lệch làn để còn thấy một phần.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đường cong cạnh tòa nhà có tường đá, cây thông lớn ở tiền cảnh bên trái che đuôi xe buýt. Mặt đường có vệt ướt và phản chiếu đèn xe. Đuôi xe buýt lấn lên vỉa hè. Người phụ nữ mặc đồ nâu **đứng yên trên vỉa hè** cạnh đuôi xe chứ không băng qua đường, nên chưa đúng hành vi của S-01. Có một xe con đỏ đang chạy ở xa bên phải.
- Nhận xét nhãn: Mask bus #1 (vis 0.93) trừ đúng phần thân cây che. Box person #3 sát nhưng chữ nhãn đè lên nhau, khó đọc trên overlay. Car #16 (đỏ, vis 1.00, 129×39 px) có box sát, nên giữ. 35 đối tượng khác null.
- Cần cải thiện kịch bản: Đặt điểm đích của người đi bộ ở bên kia đường để người thực sự băng qua phía trước xe buýt. Dời xe buýt khỏi vỉa hè. Có thể giữ ảnh này làm ca "cây che xe" nhưng nên thêm frame người đã bước xuống lòng đường.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Phố có bồn hoa và vỉa hè lát gạch bên phải, nhà cao tầng phía sau. Xe buýt rất gần (box rộng 713 px, chiếm gần hết khung), bánh trước leo lên vỉa hè. Có quầng đỏ phản chiếu đèn hậu dưới gầm xe nên mặt đường hơi ướt, nhưng không thấy hạt mưa. Người đồ kaki đứng giữa khung, trước thân xe. Sau đầu xe buýt có một vật màu đỏ (giống đuôi xe hoặc thùng thư) không có nhãn.
- Nhận xét nhãn: Bus #1 (vis 0.99) và person #3 có box sát. Car #4 chỉ còn một dải 77×5 px dưới gầm xe buýt (vis 0.012): **nên lọc** vì quá mỏng và không nhận ra được là xe. Cần kiểm tra lại vật đỏ sau đầu xe buýt; nếu là xe thì đang thiếu nhãn.
- Cần cải thiện kịch bản: Lùi xe buýt về khoảng 12 m và đặt hẳn trên lòng đường. Lọc tự động box có chiều cao dưới 20 px hoặc vis dưới 0.1.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khu dân cư, nhà trắng mái đỏ bên phải, tường bê tông bên trái. Ánh sáng tối hơn các ảnh khác, gần với đêm hơn. Mặt đường có vài mảng ướt bên trái nhưng không có mưa rơi. Người đồ kaki đang bước qua gần đầu xe. Đường vắng, không có xe khác dù kịch bản yêu cầu có xe con phía trước.
- Nhận xét nhãn: Box bus #1 (vis 0.98) gồm cả gương, sát. Person #3 sát. Car #2 và 8 xe, 2 người khác null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ mức sáng này cho các frame đêm. Thêm xe con chạy ở làn đối diện để có xe nhìn thấy được. Tăng mưa để thấy vệt nước trên kính và mặt đường.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Một trong những ảnh có nhiều đối tượng nhất: Tesla màu xanh đậm đỗ bên trái, nhà gạch đỏ bên phải, cây và đèn tín hiệu phía sau. Có phản chiếu đỏ của đèn hậu trên mặt đường nên thấy được đường ướt. Xe buýt cách khoảng 10 m, đầu xe chạm vỉa hè. Người đồ kaki bước qua trước bánh trước.
- Nhận xét nhãn: Car #12 (Tesla, vis 0.94, 207×71 px) có box và mask sát, giữ. Car #7 chỉ thấy dải 82×18 px dưới gầm xe buýt (vis 0.18): dưới ngưỡng 20 px nên lọc hoặc đánh dấu `occluded`. Bus #1 và person #3 sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Đây là mẫu tốt về mật độ, nên nhân rộng: 1–2 xe đỗ ở mép đường trong mọi frame. Thêm người đi bộ thứ hai trên vỉa hè.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh **trong hầm** có trụ bê tông và đèn hầm. Trong hầm không thể có mưa nhưng mặt đường lại có vũng nước bóng loáng, nên không thật và không khớp S-01. Xe buýt chắn gần hết bề ngang hầm, đuôi xe lẫn vào trụ bê tông bên trái. Người đi bộ là phụ nữ tóc dài, áo sáng (khác mẫu kaki), đứng sát đuôi xe.
- Nhận xét nhãn: Bus #1 (vis 0.99) và person #3 có box sát. Car #2 chỉ là dải 38×9 px (vis 0.03) cạnh trụ, có ánh đèn hậu đỏ: lọc. 16 xe và 5 người khác null.
- Cần cải thiện kịch bản: Loại các spawn point nằm trong hầm hoặc dưới mái che khỏi kịch bản mưa (hoặc tách thành kịch bản riêng "trong hầm"). Kiểm tra va chạm giữa xe buýt và trụ khi đặt xe.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Phố có chung cư trắng gắn điều hòa bên phải. Mặt đường bên trái ướt, có phản chiếu đèn, gần với mưa. Đầu xe buýt sát vỉa hè và tường nhà, bánh trước chạm mép vỉa hè. Người đồ kaki đang bước qua trước nửa đầu xe. Không có xe hoặc người khác.
- Nhận xét nhãn: Bus #1 (vis 0.99) và person #3 (vis 1.00) sát. Car #2 và 4 người khác null, có thể là người "khuất sau xe buýt" theo kịch bản nhưng che 100% nên không dùng được. Không thiếu nhãn.
- Cần cải thiện kịch bản: Cho một trong các người đi bộ phía sau xe buýt đi ra khỏi đầu xe (vis khoảng 0.3–0.6) để có ca che khuất một phần, vì hiện ca này chỉ có 0 hoặc 1.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu ngoại ô có cỏ, nhà gỗ và cây; đường cong. Xe buýt đặt chéo trên khúc cua, đầu xe lấn ra mép cỏ. Mặt đường loang lổ vệt ướt. Người mặc áo khoác nâu (mẫu khác kaki) đang bước qua trước bánh sau. Ảnh có không khí ẩm hơn các ảnh khác.
- Nhận xét nhãn: Bus #1 (vis 0.98) và person #3 sát. Mask person phủ cả phần chân trước bánh xe, đúng. 1 xe và 2 người null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Bối cảnh ngoại ô này đa dạng nền tốt, nên giữ. Đặt xe buýt nằm trên lòng đường chứ không chéo ra mép cỏ. Thêm xe con ở làn bên phải.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng, tường gạch và bãi cỏ bên phải, cây lá vàng, cột đèn. Mặt đường ướt nhẹ, nửa dưới ảnh có sương mờ. Xe buýt nằm ngang giữa đường. Người đồ kaki bước qua gần đầu xe. Chỉ có 3 đối tượng trong nhãn, cảnh rất vắng.
- Nhận xét nhãn: Bus #1 (vis 0.99) và person #3 sát. Car #2 null. Ít đối tượng nhất lô, không có vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng số người và xe trong tầm nhìn. Ảnh này phù hợp để làm nền nếu đặt thêm 1–2 xe đỗ phía phải.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt rất gần (box 680×302 px, chiếm gần hết chiều ngang); chung cư có ga-ra bên phải. Mặt đường khá khô, không thấy mưa. Người đồ kaki đứng ngay trước bánh sau, thân người chồng lên bánh xe.
- Nhận xét nhãn: Bus #1 (vis 0.98) và person #3 (vis 1.00, 52×146 px) sát. 21 xe và 13 người null; đây là frame có danh sách nhãn rất dài nhưng toàn đối tượng không thấy.
- Cần cải thiện kịch bản: Giữ khoảng cách 10–12 m đúng kịch bản (ảnh này có vẻ gần hơn khoảng 8 m). Lọc danh sách nhãn để chỉ giữ đối tượng có pixel nhìn thấy.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường cạnh tường đá (giống ảnh 02, 15, 30), nhà dân và cột đèn bên trái. Mặt đường ướt có phản chiếu. Trên tường có vệt sáng tròn của đèn pha từ xe khuất sau đầu xe buýt. Người mặc áo vàng đen (mẫu khác) bước qua gần đầu xe. Phía sau đuôi xe buýt thấy một xe nhỏ ở xa.
- Nhận xét nhãn: Car #17 (23×29 px, vis 0.27) vừa sát ngưỡng 20 px, che nhiều: nên giữ nhưng gắn `occluded`. Car #2 chỉ là dải 80×6 px dưới gầm (vis 0.03): lọc. Bus #1 và person #3 sát.
- Cần cải thiện kịch bản: Đa dạng hóa spawn point vì nền tường đá lặp lại nhiều lần trong lô. Giữ ca "đèn pha phía sau xe buýt" vì là gợi ý thực tế có xe khuất.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đường có cột đèn bên trái, tường đá và nhà phía sau. Có xe con đỏ đang ra ở bên phải, bật đèn pha. Mặt đường hơi ướt, có phản chiếu đèn pha. Người mặc đồ nâu đang bước qua trước nửa đuôi xe buýt.
- Nhận xét nhãn: Car #14 (đỏ, vis 0.97, 181×59 px) có box sát, giữ. Bus #1 (vis 0.99) và person #3 sát. 30 đối tượng khác null.
- Cần cải thiện kịch bản: Mẫu tốt có xe thứ hai. Nên cho xe đỏ đi về phía camera để tạo ca xe ngược chiều chói đèn trong mưa.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lại là nền tường đá bên phải, vỉa hè và nhà đỏ bên trái. Mặt đường có vũng nước rõ, trông giống đêm mưa. Người phụ nữ đồ kaki đứng sát bánh trước, gần như ở khe giữa đầu xe và tường.
- Nhận xét nhãn: Bus #1 (vis 0.98) gồm cả gương, sát. Person #3 (vis 1.00) sát. 31 xe và 11 người null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Mặt đường ở đây đạt yêu cầu, nên dùng cùng mức `wetness` cho cả lô. Đổi vị trí người sang giữa thân xe hoặc ló ra từ đầu xe để tránh trùng với ảnh 02.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Phố có nhà đá bên trái, công viên với ghế, thùng rác và hàng rào cây bên phải. Mặt đường có phản chiếu ướt. Có **2 người nhìn thấy**: người đồ kaki ở bánh trước và người phụ nữ áo ba lỗ xanh đứng trên vỉa hè bên phải. Người phụ nữ mặc áo hở trong đêm mưa, không ô, trông không thật.
- Nhận xét nhãn: Person #7 (vis 1.00, 53×187 px) và person #3 đều có box sát. Bus #1 (vis 0.98) sát. 4 đối tượng null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Lọc trang phục mùa hè ra khỏi danh sách walker khi kịch bản là mưa, hoặc thêm ô/áo mưa. Nên có thêm frame có hai người trở lên như ảnh này.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng có tường gạch và cây bên phải, công trình mái đỏ bên trái. Mặt đường ướt nhẹ, có sương mờ ở nửa dưới. Người đồ kaki đứng sát đuôi xe, thân người chồng lên phần đầu bánh sau. Không có xe nào khác.
- Nhận xét nhãn: Bus #1 (vis 0.98) và person #3 (vis 1.00) sát. Nhãn chữ của person đè lên chữ CARLA, khó đọc trên overlay nhưng không ảnh hưởng dữ liệu. Car #2 null.
- Cần cải thiện kịch bản: Thêm ca người ló ra từ sau đuôi xe (vis khoảng 0.5) thay vì đứng trước. Tăng mật độ xe.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Phố có hàng rào gỗ và bụi cây bên phải, mũi tên rẽ trên mặt đường. Mặt đường có phản chiếu đèn rõ. Xe buýt khá gần (box 726 px). Người đồ kaki đang bước qua giữa thân xe, dáng đi tự nhiên.
- Nhận xét nhãn: Bus #1 (vis 0.99) và person #3 (vis 1.00, 52×163 px) sát. 13 xe và 12 người null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Lùi xe buýt ra một chút cho đúng 10–12 m. Đổi mẫu người để tránh lặp người kaki.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ và nhà gạch hai bên, sương nhẹ phía xa. Mặt đường có vệt ướt. Người đồ kaki đứng nghiêng trước xe buýt, gần như đứng yên.
- Nhận xét nhãn: Box person #3 hẹp (27×126 px) vì người đứng nghiêng, vẫn sát. Bus #1 (vis 0.99) sát. 5 đối tượng null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ngã tư có đèn tín hiệu là bối cảnh hay; nên thêm xe dừng chờ đèn đỏ bên trái hoặc bên phải.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu cạn / đường trên cao, nhà đá và nhà gạch bên phải. Đầu xe buýt sát trụ đá. Ở dưới mái che không có mưa nhưng mặt đường vẫn có vệt ướt. Người đồ kaki bước qua gần bánh trước.
- Nhận xét nhãn: Bus #1 (vis 0.99) và person #3 sát. Nhãn chữ của bus và person bị chồng ở góc. 13 đối tượng null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Hạn chế các spawn point dưới cầu cạn cho kịch bản mưa. Kiểm tra khoảng cách giữa đầu xe buýt và trụ.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư rộng, cầu cạn phía sau. Tesla bật đèn pha đang ra từ sau đuôi xe buýt bên trái. Mặt đường ướt có phản chiếu đèn pha, gần với S-01. Người đồ kaki bước qua gần đuôi xe.
- Nhận xét nhãn: Car #4 (vis 0.58, 129×77 px) bị đuôi xe buýt che một phần: box bao đúng phần nhìn thấy, giữ và gắn `occluded`. Car #2 có box 6×2 px (vis 0.001): vô nghĩa, lọc. Bus #1 và person #3 sát.
- Cần cải thiện kịch bản: Mẫu tốt về xe bị che một phần. Nên sinh thêm frame xe ra từ sau xe buýt ở các mức vis khác nhau.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lại là cảnh **trong hầm** (giống ảnh 08): trụ bê tông tiền cảnh bên trái che đuôi xe buýt, đèn hầm vàng. Không thể có mưa, ánh sáng tối và vàng. Đầu xe buýt sát tường hầm. Người đồ nâu bước qua gần bánh trước.
- Nhận xét nhãn: Mask bus #1 (vis 0.86) trừ đúng phần trụ che. Person #3 sát. 19 đối tượng null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Loại hầm khỏi kịch bản mưa hoặc tách thành kịch bản riêng. Nếu giữ, có thể dùng làm ca che khuất do kết cấu.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới kết cấu khung trên cao, có ghế đá và hàng rào cây bên trái, mặt tiền cửa kính bên phải. Mặt đường bóng loáng, phản chiếu rõ. Đầu xe buýt lấn lên vỉa hè. Người đồ kaki bước qua giữa thân xe.
- Nhận xét nhãn: Bus #1 (vis 0.98, box kéo tới 842 px vì gương) sát. Person #3 sát. Car #2 null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Dời xe buýt khỏi vỉa hè. Nền đô thị này đa dạng, nên giữ nhưng thêm người đi bộ trên vỉa hè.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ ngầm hoặc dưới cầu có nhiều trụ; một trụ lớn tiền cảnh che giữa thân xe buýt. Rất tối. Người đi bộ mặc đồ tối đứng trong bóng trụ, **gần như không nhìn thấy trong ảnh RGB**. Bánh trước xe buýt trông như lơ lửng. Không có mưa vì là trong nhà.
- Nhận xét nhãn: Mask bus #1 (vis 0.66) trừ đúng phần trụ, nhưng box vẫn bao cả trụ. Person #3 có vis 1.00 vì visibility chỉ tính che khuất hình học, không tính độ tương phản; thực tế rất khó thấy. Đây là ca khó tốt, nên giữ và gắn cờ "low contrast".
- Cần cải thiện kịch bản: Bổ sung chỉ số độ sáng hoặc tương phản trong nhãn để lọc hoặc gắn cờ. Không dùng spawn point trong nhà cho kịch bản mưa.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh gần đêm mưa nhất: tối, có vạch kẻ đường cho người đi bộ, vòng xuyến cỏ bên phải, xe đỏ bật đèn pha ra từ sau đầu xe buýt. Có phản chiếu đỏ dưới gầm xe, đường ướt. Người mặc đồ tối đi gần bánh trước, tương phản thấp. Người băng qua phía sau vạch kẻ chứ không đi trên vạch.
- Nhận xét nhãn: Car #6 (vis 0.46, 57×36 px) bị đầu xe che một phần, box sát, giữ với `occluded`. Car #2 box 3×3 px (vis 0.002): lọc. Bus #1 (vis 0.99) và person #3 sát.
- Cần cải thiện kịch bản: Dùng ảnh này làm mẫu chuẩn về ánh sáng và độ ướt cho cả lô. Cho người đi trên vạch kẻ để đúng hành vi.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới kết cấu khung trên cao (giống ảnh 23), nhà đá bên phải. Mặt đường bóng ướt. Đầu xe buýt lấn lên vỉa hè. Người đồ kaki bước qua giữa thân xe. Có một xe rất nhỏ ở xa bên trái.
- Nhận xét nhãn: Car #4 (9×4 px, vis 1.00) quá nhỏ, dưới ngưỡng 20 px: lọc. Bus #1 (vis 0.99) và person #3 sát. 4 đối tượng null.
- Cần cải thiện kịch bản: Đặt xe buýt trên lòng đường. Thêm xe ở gần hơn để có xe đủ kích thước.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối; tòa nhà tối bên trái che đuôi xe buýt, tường đá bên phải. Mặt đường ướt có phản chiếu. Người đi bộ đứng ở góc tòa nhà, trong bóng tối, khó thấy. Đầu xe buýt rất sát tường bên phải.
- Nhận xét nhãn: Mask bus #1 (vis 0.80) trừ đúng phần bị tòa nhà che. Person #3 vis 1.00 nhưng tương phản rất thấp, nên giữ làm ca khó. 12 đối tượng null.
- Cần cải thiện kịch bản: Giữ ảnh làm ca thiếu sáng. Thêm đèn pha của xe camera để người được chiếu sáng một phần, giống thực tế hơn.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố có chung cư và ga-ra bên phải (giống ảnh 12). Ánh sáng khá sáng, mặt đường hơi ướt. **2 người nhìn thấy**: người đồ kaki ở góc đầu xe buýt và người đàn ông áo sơ mi kẻ ca-rô đứng trên vỉa hè xa bên phải.
- Nhận xét nhãn: Person #29 (vis 1.00, 40×92 px) có box sát. Person #3 và bus #1 (vis 0.98) sát. 34 đối tượng null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Mẫu tốt về nhiều người. Cho người trên vỉa hè cũng chuẩn bị bước xuống đường để tăng độ khó.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu và cây lớn bên trái, cột đèn trắng bên phải. Mặt đường khá khô; có phản chiếu đỏ nhẹ dưới gầm xe. Người mặc áo khoác nâu (mẫu giống ảnh 10) bước qua gần bánh sau.
- Nhận xét nhãn: Bus #1 (vis 0.98) sát; cột đèn trước đầu xe không bị tính vào mask, đúng. Person #3 sát. 11 đối tượng null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng độ ướt mặt đường để đạt mưa 42. Thêm xe chờ đèn tín hiệu.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lại là nền tường đá (lần thứ tư, sau 02, 13, 15), cột đèn bên trái, vệt sáng tròn trên tường. Mặt đường ướt nhẹ, có phản chiếu đỏ dưới gầm xe. Người đội mũ trùm đầu, mặc đồ kaki bước qua gần bánh trước.
- Nhận xét nhãn: Car #2 là dải 81×11 px dưới gầm xe buýt (vis 0.09): lọc. Bus #1 (vis 0.98) và person #3 sát. 34 đối tượng null.
- Cần cải thiện kịch bản: Đổi spawn point vì cảnh tường đá lặp quá nhiều. Lùi xe dẫn đầu sang một bên để không bị xe buýt che.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) **Mưa không thấy rõ**: không ảnh nào có hạt hay vệt mưa; độ ướt mặt đường không đồng đều (rõ ở 02, 15, 25; gần như khô ở 01, 03, 12, 29) và có 5 ảnh trong hầm, dưới cầu hoặc mái che (08, 20, 22, 24, 26) vẫn có nước. (2) **Bố cục lặp lại, ít đa dạng**: 30/30 ảnh đều có xe buýt trắng CARLA nằm ngang cùng một góc, người chính luôn thấy toàn thân (vis ≈ 1.0) trước xe; phần lớn là cùng mẫu người mặc đồ kaki; nền tường đá lặp ở 02, 13, 15, 30. Xe buýt nhiều lần spawn sai (xuyên cây ở 02, lẫn vào trụ ở 08, lên vỉa hè ở 04, 05, 07, 23, 26). (3) **Nhãn nhiễu và mật độ thấp**: 457/533 đối tượng (86%) có bbox null; 8 box nhỏ hơn 20 px (dải xe dưới gầm xe buýt ở 05, 07, 08, 13, 21, 25, 30 và xe xa ở 26). Chỉ 7/30 ảnh có xe nhìn thấy và 2/30 ảnh có hơn một người, khác xa "40 xe, 20 người".
- Tình huống còn thiếu: Người ló ra từ sau đầu hoặc đuôi xe buýt với vis 0.2–0.7 (ca chính của S-01 nhưng chưa có); trẻ em; người cầm ô hoặc mặc áo mưa; xe máy và người lái xe hai bánh; xe ngược chiều chói đèn pha trong mưa; xe buýt ở góc chéo hoặc đang chạy; các mức khoảng cách khác nhau (5 m, 15–20 m); mưa thật nặng có vệt nước trên camera; sương mù và ngược sáng.
- Đề xuất kịch bản cho lần chạy sau: Mưa 70–80, `wetness` 80, `precipitation_deposits` 50, mặt trời −15° để cảnh tối hẳn; loại spawn point trong hầm, dưới cầu và vị trí có cây/trụ trong 2 m; đặt xe buýt trên lòng đường với góc lệch ngẫu nhiên ±20° và khoảng cách 8–15 m; mỗi frame có 1–3 người trong tầm nhìn, ít nhất một người đi ra từ sau xe buýt (vis 0.2–0.7), có trẻ em và người cầm ô; 1–3 xe nhìn thấy (xe đỗ, xe ngược chiều bật đèn pha); thay đổi spawn point để không lặp nền; khi xuất nhãn, bỏ bbox null và box nhỏ hơn 20 px hoặc vis dưới 0.1, gắn cờ `occluded` cho vis dưới 0.7 và cờ tương phản thấp cho ảnh tối như 24, 25, 27.
