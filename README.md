# CartPole Q-learning

Triển khai Q-learning dạng bảng cho môi trường `CartPole-v1`. Trạng thái liên tục
được rời rạc hóa thành các bins, sau đó ba cấu hình hyperparameter được huấn
luyện và so sánh với random agent.

## Kết quả nổi bật

- Random agent đạt reward trung bình **26.80**.
- Cấu hình tốt nhất: **C_slow_exploration**.
- Reward đánh giá trung bình: **494.45 ± 24.82** trên 20 episodes.
- Tỷ lệ đạt reward tối đa 500: **95%**.

![Đường học của các cấu hình](lab04_outputs/reward_curves.png)

![Đường học của agent tốt nhất](lab04_outputs/best_agent_curve.png)

## Nội dung repository

- `LAB04_CartPole_Qlearning.ipynb`: notebook đầy đủ gồm lý thuyết, cài đặt,
  huấn luyện, đánh giá và phân tích.
- `lab04_outputs/hyperparameter_comparison.csv`: bảng so sánh hyperparameter.
- `lab04_outputs/rewards_all_experiments.csv`: reward theo episode của các thí
  nghiệm.
- `lab04_outputs/reward_curves.png`: biểu đồ so sánh learning curve.
- `lab04_outputs/best_agent_curve.png`: learning curve của agent tốt nhất.
- `lab04_outputs/report_analysis.md`: báo cáo phân tích kết quả.

## Cài đặt

Yêu cầu Python 3 và các thư viện:

```bash
pip install "gymnasium[classic-control]" numpy pandas matplotlib
```

## Chạy notebook

```bash
jupyter notebook LAB04_CartPole_Qlearning.ipynb
```

Sau khi mở notebook, chọn **Run All** để tái tạo thí nghiệm và các file kết quả.
Notebook ưu tiên Gymnasium; nếu Gymnasium không khả dụng, một môi trường
CartPole cục bộ tương thích API sẽ được dùng để kiểm tra pipeline.

## Phương pháp

Agent sử dụng chính sách epsilon-greedy và cập nhật Q-value theo công thức:

```text
Q(s,a) ← Q(s,a) + α[r + γ max Q(s',a') - Q(s,a)]
```

Các thí nghiệm khảo sát ảnh hưởng của learning rate, discount factor, epsilon
decay và độ phân giải của không gian trạng thái. Mỗi agent được huấn luyện trong
2.000 episodes và đánh giá bằng 20 episodes với chính sách greedy.
