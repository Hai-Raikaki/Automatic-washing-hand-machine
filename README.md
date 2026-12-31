# Automatic-hand-washing-machine
**Description:** Đây là 1 dự án mình đã bỏ quên từ 2020. Máy rửa tay tự động chỉ là 1 phần nhỏ của dự án ngày xưa mình muốn làm cho trường nhưng mà không có thời gian do việc học khá nặng và mình lại thiếu khá nhiều kiến thức để tạo sản phẩm và cộng thêm việc mạch đóng ngắt tự động của Hshop lúc đó lại có nhiều vấn đề. Vả lại hồi đó mình lại còn muốn làm nhiều hơn cả trong cái repo này.

**Bảng mạch đóng ngắt tự động là của Hshop.**

**Còn lại từ kết nối mạch, nguồn, cảm biến, máy bơm, ống nước và làm khung cho sản phẩm là mình tự làm hết.**

<h2>Danh sách nhận</h2>

https://www.facebook.com/hshopvn/posts/pfbid02FgkZFQREDAC4ZTs8coX2V2fP5HTUAi8Va4YJG8YccCnUU8XftffN6mZdJVpAfMchl


<h2>Video Demo</h2> 
<p align="center">
  <video src="./Hand%20washing%20machine%20proj.mp4" width="360" height="640" controls playsinline>
    Trình duyệt của bạn không hỗ trợ phát video MP4.
  </video>
</p>

<h2>Inside the enclosure (Circuit board and the connection of components)</h2> 
<p align="center">
<img width="2048" height="1152" alt="image" src="https://github.com/user-attachments/assets/72941d1e-2126-4a53-951e-da16d966c477" />
</p>

Sau khi làm mình nhận ra 1 vài điểm yếu của mạch đóng ngắt ngày xưa mình đã nhận từ Hshop:

- Định thời kém ổn định: Tụ hóa 100µF có dòng rò lớn, sai số cao và biến trở vi chỉnh dễ trôi nhiệt nên thời gian trễ sai lệch theo thời gian.

- Dễ kích giả do nhiễu: Thiếu tụ gốm 104 lọc sát chân nguồn/chân 5 của NE555P và đường trigger dễ bắt nhiễu EMI khi dây dài.

- Rủi ro từ cuộn hút relay: Sụt áp cục bộ khi đóng tải và xung ngược back-EMF dễ làm treo IC hoặc đánh thủng transistor kích nếu thiếu bảo vệ tốt.

- Độ bền & cách ly hạn chế: Đế IC dễ lỏng khi rung/ẩm, PCB 1 lớp có khoảng cách cách ly 220VAC kém an toàn với tải cảm lớn.

Nếu có gì sai thì mấy bạn hãy góp ý giúp mình nhé 

**Nói thật lòng, hồi đó cái mình nghĩ để làm chỉ như 1 món đồ chơi nhưng mà mình chỉ muốn làm 1 cái gì đó to lớn và xịn hơn để tạo ra giá trị giúp ích cho xã hội thôi.** 

<h3>* Copilot chỉ hỗ trợ mình sửa định dạng html và css trong file README.md </h3>
