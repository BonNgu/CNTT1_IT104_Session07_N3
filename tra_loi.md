# Trả lời bài N3

- Phần đầu trang: `position: sticky`, điểm tựa là mép trên khung nhìn (`top: 0`), `z-index: 10`.
- Thẻ món: `position: relative`; đây là điểm tựa cho nhãn `Món mới`.
- Nhãn: `position: absolute`, với `top: 0.75rem` và `right: 0.75rem`, `margin: 0`.
- Nút: `position: fixed`, điểm tựa là khung nhìn, với `right: 1rem`, `bottom: 1rem` và `z-index: 20`.
- Chân trang: `padding-bottom: 5rem`.

Nếu bỏ `z-index` của nút `fixed`, nút vẫn được định vị theo khung nhìn nhưng thứ tự lớp mặc định có thể khiến thẻ món đứng sau/lớp trước nó trong thứ tự sắp xếp theo DOM. Việc đặt `z-index` nhỏ cho nút giúp nó luôn hiện trên thẻ món mà vẫn tuân thủ giới hạn thứ tự lớp.
