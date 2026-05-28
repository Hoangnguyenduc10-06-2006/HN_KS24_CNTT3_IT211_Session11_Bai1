Lỗi tính phí cân nặng với số lẻ (weightFee)Quy tắc nghiệp vụ: Mỗi kg tiếp theo (hoặc phân số của kg) tính thêm 10.000 VND. 
Điều này có nghĩa là bất kỳ phần dư lẻ nào cũng phải được làm tròn lên thành 1kg đầy đủ. 
Lỗi trong code: Code đang sử dụng Math.floor(weightKg - 1). Hàm Math.floor thực hiện làm tròn xuống.Ví dụ (1.5kg): * Phần cân nặng vượt mức là $1.5 - 1 = 0.5$ kg.Math.floor(0.5) sẽ trả về 0.0.Do đó, weightFee = 50000 + 0 * 10000 = 50000 VND.
Khách hàng không bị tính tiền cho 0.5kg lẻ này $\rightarrow$ Sai nghiệp vụ (Đáng lẽ phải tính thành 2kg, phí là 60.000 VND).
Lỗi tính phí khoảng cách (distanceFee)Quy tắc nghiệp vụ: * Dưới 10km: Không tính phí.Từ 10km đến dưới 50km: Tính thêm 5.000 VND/km vượt mức hay toàn bộ? 
Thông thường theo cách diễn đạt "tính thêm Xđ/km" cho một khoảng dữ liệu biên, và đối chiếu với đoạn code hiện tại (distanceFee = distanceKm * 5000), hệ thống đang áp dụng mức giá cho toàn bộ quãng đường. 
Tuy nhiên phép tính nhân trực tiếp này đang gặp lỗi nghiêm trọng tại các điểm biên:Lỗi logic phân bậc / nhảy vọt về giá (Ngưỡng biên):Tại 49.9km (Mức giá 5.000đ): 49.9 * 5000 = 249.500 VND.Tại 50km (Mức giá 4.000đ): 50 * 4000 = 200.000 VND.
Bất thường: Đi xa hơn (50km) lại có phí khoảng cách rẻ hơn đi gần (49.9km).Lỗi so với quy tắc "Từ 10km đến dưới 50km":Nếu nghiệp vụ quy định chỉ tính tiền cho số km vượt quá ngưỡng trước đó (Lũy tiến từng phần): 
Thì đoạn code distanceKm * 5000 là sai hoàn toàn vì nó nhân full toàn bộ quãng đường.Nếu nghiệp vụ quy định tính trọn gói theo mức toàn bộ quãng đường: Thì việc phân bậc if-else hiện tại đang đúng cú pháp nhưng tạo ra lỗ hổng về giá như phân tích ở trên. 
Tuy nhiên, dựa theo đề bài phản ánh: "Ví dụ khoảng cách 49km bị tính sai" và đề bài yêu cầu xem xét cách tính phí tại các điểm biên $\rightarrow$ Phí khoảng cách cần được tính theo phương pháp lũy tiến từng phần (chỉ tính phí cho phần km nằm trong khoảng đó)



 - Công thức đúng cho khoảng cách lũy tiến:
Nếu $distanceKm \le 10$: $distanceFee = 0$Nếu $10 < distanceKm < 50$: $distanceFee = (distanceKm - 10) \times 5000$Nếu $distanceKm \ge 50$: $distanceFee = (50 - 10) \times 5000 + (distanceKm - 50) \times 4000$