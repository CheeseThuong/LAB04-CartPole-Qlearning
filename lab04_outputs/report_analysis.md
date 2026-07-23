### 11.1. Mục tiêu và phương pháp

Thí nghiệm này khảo sát khả năng áp dụng Q-learning dạng bảng cho CartPole-v1. Đây là bài toán điều khiển có trạng thái liên tục nhưng số hành động rời rạc, vì vậy trở ngại chính là Q-table không thể lập chỉ mục trực tiếp bằng bốn số thực của observation. Giải pháp được sử dụng là chia từng chiều trạng thái thành các bins rồi ánh xạ observation về một bộ bốn chỉ số nguyên. Sau bước này, mỗi cặp trạng thái–hành động có một Q-value riêng và có thể được cập nhật bằng sai số temporal difference.

Random agent được chạy 20 episodes để tạo baseline. Reward trung bình của nó là **26.80**, cho thấy việc chọn trái hoặc phải ngẫu nhiên chỉ giữ được thanh trong thời gian ngắn. Ba agent Q-learning sau đó được huấn luyện độc lập, mỗi agent 2.000 episodes và tối đa 500 bước mỗi episode. Khi đánh giá, epsilon được loại bỏ để đo chính sách greedy đã học. Mỗi agent được kiểm tra trên 20 trạng thái khởi tạo có seed cố định. Cách tổ chức này làm cho so sánh có thể tái lập và tránh đánh giá chỉ dựa vào một episode may mắn.

### 11.2. Ý nghĩa của rời rạc hóa

Rời rạc hóa là bước quyết định đối với Q-learning dạng bảng. Nếu số bins quá ít, nhiều trạng thái vật lý khác nhau bị gộp chung và agent không phân biệt được các tình huống cần hành động khác nhau. Ví dụ, thanh đang nghiêng nhẹ sang phải nhưng có vận tốc góc lớn cần phản ứng khác với thanh có cùng góc nhưng gần đứng yên. Ngược lại, nếu số bins quá nhiều, Q-table trở nên thưa; agent phải thăm rất nhiều tổ hợp trước khi các Q-value đủ tin cậy.

Notebook ưu tiên nhiều bins hơn cho pole angle và pole angular velocity vì hai biến này liên quan trực tiếp đến nguy cơ thanh đổ. Các biến vận tốc vốn có biên lý thuyết vô hạn được clipping về khoảng thực dụng. Pole angle được giới hạn gần ngưỡng kết thúc ±12 độ thay vì toàn bộ biên observation ±0,418 rad. Quyết định này tránh dành nhiều ô Q-table cho các trạng thái mà episode gần như đã kết thúc. Tuy nhiên, clipping cũng tạo ra mất mát thông tin tại biên và là một nguồn sai số xấp xỉ.

### 11.3. So sánh ba cấu hình

Kết quả tốt nhất thuộc về **C_slow_exploration**, có `alpha=0.10`, `gamma=0.995`, `epsilon_decay=0.999` và lưới bins `8×10×14×16`. Agent đạt reward đánh giá trung bình **494.45 ± 24.82**, giá trị nhỏ nhất **389**, lớn nhất **500**, và tỷ lệ đạt reward 500 là **95%**. So với random agent, mức reward trung bình tăng khoảng **18.4 lần**. Điều này chứng minh Q-table đã chứa một chính sách có cấu trúc chứ không chỉ phản ánh nhiễu ngẫu nhiên.

Cấu hình đứng thứ hai là **B_balanced**, đạt mean evaluation **336.70**. Cấu hình này dùng learning rate cao hơn hoặc tốc độ giảm epsilon trung gian, vì vậy cập nhật nhanh hơn nhưng kết quả còn biến động với độ lệch chuẩn **96.44**. Cấu hình kém nhất là **A_baseline**, chỉ đạt mean evaluation **214.90**. Dù vẫn vượt xa random baseline, đường học của cấu hình này thấp hơn và chính sách chưa tận dụng được toàn bộ giới hạn 500 bước.

Khác biệt nổi bật nằm ở epsilon decay. Với decay 0,995, epsilon giảm rất nhanh và sớm chạm epsilon tối thiểu. Agent chuyển sang exploitation khi nhiều vùng Q-table vẫn chưa được thăm đủ. Cấu hình tốt nhất dùng decay 0,999, giữ exploration lâu hơn trong phần lớn quá trình huấn luyện. Điều này làm reward huấn luyện có thể chưa tăng đều ngay lập tức, vì agent vẫn cố ý chọn một số hành động ngẫu nhiên, nhưng Q-table cuối cùng bao phủ nhiều trạng thái hơn và hoạt động tốt hơn khi đánh giá greedy.

### 11.4. Ảnh hưởng của learning rate và discount factor

Learning rate điều khiển mức độ Q-value mới thay thế kiến thức cũ. Alpha quá nhỏ khiến quá trình hội tụ chậm trong giới hạn 2.000 episodes. Alpha quá lớn có thể làm Q-value dao động vì một chuyển tiếp mới tác động quá mạnh. Trong các thí nghiệm này, alpha từ 0,10 đến 0,20 đều hoạt động, nhưng hiệu quả không thể tách rời epsilon decay và kích thước bảng. Cấu hình có alpha lớn học nhanh hơn ở giai đoạn đầu, trong khi cấu hình tốt nhất cân bằng alpha vừa phải với exploration dài.

Discount factor gần 1 phù hợp với CartPole vì mục tiêu là tồn tại lâu, không chỉ nhận reward ở bước kế tiếp. Gamma 0,995 coi trọng phần thưởng xa hơn gamma 0,990. Tuy nhiên, chênh lệch giữa hai giá trị này nhỏ và không đủ để kết luận gamma là nguyên nhân duy nhất tạo ra kết quả tốt nhất. Một thí nghiệm khoa học chặt chẽ hơn cần giữ nguyên mọi tham số khác rồi chỉ thay đổi gamma, đồng thời lặp lại qua nhiều random seed.

### 11.5. Phân tích learning curve

Reward theo từng episode dao động mạnh, đặc biệt ở giai đoạn epsilon còn cao. Đây là hành vi bình thường: cùng một Q-table nhưng một hành động exploration không phù hợp có thể khiến thanh đổ sớm. Moving average 100 episodes làm lộ rõ xu hướng chung. Khi moving average tăng, agent đang duy trì thăng bằng lâu hơn trên nhiều episode liên tiếp, không chỉ có một vài lần đạt reward cao.

Cần phân biệt reward huấn luyện và reward đánh giá. Reward huấn luyện chịu ảnh hưởng trực tiếp của epsilon, nên một cấu hình duy trì exploration lâu có thể có trung bình 100 episode cuối thấp hơn hiệu suất greedy thật sự. Trong bảng kết quả, cấu hình tốt nhất có `train_last_100_mean` **226.56** nhưng `eval_mean_20` lên đến **494.45**. Khoảng cách này không nhất thiết là overfitting; nó chủ yếu phản ánh việc lúc train vẫn còn xác suất chọn hành động ngẫu nhiên, còn lúc evaluation agent luôn khai thác Q-table.

### 11.6. Hạn chế

Hạn chế lớn nhất của phương pháp là curse of dimensionality. Số trạng thái rời rạc bằng tích số bins của bốn chiều. Khi tăng độ phân giải, số ô tăng theo cấp số nhân và phần lớn trạng thái có thể không bao giờ được quan sát trong 2.000 episodes. Q-learning dạng bảng cũng không chia sẻ kiến thức giữa hai trạng thái gần nhau; hai ô bin liền kề vẫn được học độc lập.

Kết quả còn phụ thuộc seed, biên clipping và cách chia bins. Notebook chỉ chạy một seed cho mỗi cấu hình để giới hạn thời gian. Vì vậy, bảng so sánh là bằng chứng thực nghiệm cho lần chạy này, chưa phải khẳng định thống kê rằng một bộ hyperparameter luôn tốt hơn. Ngoài ra, CartPole có động lực học đơn giản và chỉ hai hành động; thành công ở đây không bảo đảm Q-table phù hợp với môi trường có observation lớn, hình ảnh hoặc hành động liên tục.

### 11.7. Kết luận

Thí nghiệm cho thấy Q-learning có thể giải quyết CartPole-v1 sau khi trạng thái liên tục được rời rạc hóa hợp lý. Agent tốt nhất vượt rõ rệt random baseline và trong nhiều episode giữ được thanh đến giới hạn 500 bước. Epsilon decay là tham số có ảnh hưởng dễ quan sát nhất: giảm quá nhanh làm agent khai thác sớm, còn giảm chậm giúp khám phá Q-table đầy đủ hơn. Learning rate, gamma và số bins phải được chọn đồng thời để cân bằng tốc độ học, độ ổn định và kích thước không gian trạng thái.

Để cải thiện độ tin cậy, bước tiếp theo nên chạy mỗi cấu hình với ít nhất 5–10 seed và báo cáo mean cùng confidence interval. Về thuật toán, tile coding có thể khái quát tốt hơn bins cứng, còn DQN dùng mạng neural để xấp xỉ Q-function trực tiếp trên trạng thái liên tục. DQN vì vậy là hướng phát triển tự nhiên khi chuyển từ bài lab cơ bản sang các bài toán Reinforcement Learning có không gian trạng thái lớn hơn.