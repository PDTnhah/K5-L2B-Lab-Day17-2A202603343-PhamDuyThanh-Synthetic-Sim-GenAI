# Ảnh sinh bằng AI

- Model / công cụ: Gemini Hydrogen (ảnh 2752×1536), gán box thủ công bằng `scripts/label_ai.py`.
- Prompt (ghi các prompt đã dùng):
  - Tạo 4 ảnh dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus
  - Tạo 4 ảnh dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections
  - Tạo 4 ảnh dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime
  - Tạo 4 ảnh dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside
  - Tạo 4 ảnh dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians
- Số ảnh sinh ra: 25           Số ảnh giữ lại: 20 
- Lỗi thường gặp ở ảnh AI:
  - Ảnh cùng nhóm gần như trùng nhau: 4 ảnh G1 cùng xe buýt, cùng bé trai, cùng con phố; g4_03 và g4_04 gần như một khung hình.
  - Chưa đúng ca khó: G1 trẻ lộ trọn người, không bị xe buýt che.
  - Góc nhìn không thật: camera hành trình hiện ngay trong khung (G3, G4).
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Hơn: đúng bối cảnh Việt Nam (nhà ống, xe máy, xe buýt Hà Nội, nón lá, áo mưa); mưa và sương nhìn thật; đông vật hơn (6,6 box/ảnh, 53 box bị che); không có lỗi xe buýt đâm cây, cột như CARLA.
  - Kém: không có nhãn và mask sẵn, phải khoanh tay; không chỉnh được tham số (khoảng cách, góc mặt trời, mức mưa, seed); ảnh cùng prompt ít đa dạng; có lỗi giả (chữ bịa, watermark) cần làm sạch; camera khác với lô CARLA nên khó trộn chung.
