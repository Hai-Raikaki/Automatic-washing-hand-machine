# Automatic-hand-washing-machine
**Description:** Máy rửa tay tự động bao gồm mạch tự động đóng ngắt của Hshop, máy bơm và khung sản phẩm mình tự làm và mình tự kết nối. Dự án bị lãng quên từ 2020.

[> 🎥 **Video demo:** [Video Project 6 (1).mp4](https://github.com/Hai-Raikaki/Automatic-washing-hand-machine/blob/main/Video%20Project%206%20(1).mp4)](https://github.com/Hai-Raikaki/Automatic-washing-hand-machine/blob/main/Video%20Project%206%20(1).mp4)

<p align="center">
<img width="2048" height="1152" alt="image" src="https://github.com/user-attachments/assets/72941d1e-2126-4a53-951e-da16d966c477" />
</p>

Sau khi làm mình nhận ra 1 vài điểm yếu của mạch đóng ngắt ngày xưa mình đã nhận từ Hshop:

- Định thời kém ổn định: Tụ hóa 100µF có dòng rò lớn, sai số cao và biến trở vi chỉnh dễ trôi nhiệt nên thời gian trễ sai lệch theo thời gian.

- Dễ kích giả do nhiễu: Thiếu tụ gốm 104 lọc sát chân nguồn/chân 5 của NE555P và đường trigger dễ bắt nhiễu EMI khi dây dài.

- Rủi ro từ cuộn hút relay: Sụt áp cục bộ khi đóng tải và xung ngược back-EMF dễ làm treo IC hoặc đánh thủng transistor kích nếu thiếu bảo vệ tốt.

- Độ bền & cách ly hạn chế: Đế IC dễ lỏng khi rung/ẩm, PCB 1 lớp có khoảng cách cách ly 220VAC kém an toàn với tải cảm lớn.

Nếu có gì sai thì mấy bạn hãy góp ý giúp mình nhé 
