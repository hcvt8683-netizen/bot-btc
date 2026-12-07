# RSI 14 so với một ngày (giờ) bất kỳ

Đăng ký trước trong `config/candidates.yaml` mục `rsi_check`; chạy `python -m bot.cli rsi`. Phiên bản e3f0705b91.

- Số phép thử: 112 (dải × kỳ hạn, cả nến ngày và nến giờ), hiệu chỉnh Holm.
- Ô có lợi thế (p Holm < 0,05 và hơn tỷ lệ gốc ở cả hai nửa): **4**.
- Ô ít dữ liệu (dưới 30 lần độc lập): 36.
- Niềm tin 'dải càng sâu thắng càng cao': 0/56 cặp sâu hơn nông một cách chắc chắn sau Holm.

## Nến ngày Bitstamp (từ 2016)

| Dải | Kỳ hạn | Số lần | Đúng hướng | Tỷ lệ gốc | p Holm | Kết luận |
|---|---|---|---|---|---|---|
| qua_ban_sau | 1 | 27 | 56% | 52% | 1.00 | ít dữ liệu |
| qua_ban_sau | 2 | 16 | 56% | 53% | 1.00 | ít dữ liệu |
| qua_ban_sau | 3 | 14 | 50% | 54% | 1.00 | ít dữ liệu |
| qua_ban_sau | 4 | 11 | 45% | 54% | 1.00 | ít dữ liệu |
| qua_ban_sau | 5 | 10 | 60% | 54% | 1.00 | ít dữ liệu |
| qua_ban_sau | 6 | 10 | 60% | 54% | 1.00 | ít dữ liệu |
| qua_ban_sau | 7 | 8 | 38% | 54% | 1.00 | ít dữ liệu |
| qua_ban_sau | 14 | 7 | 57% | 55% | 1.00 | ít dữ liệu |
| qua_ban_sau | 21 | 7 | 43% | 55% | 1.00 | ít dữ liệu |
| qua_ban_sau | 28 | 6 | 50% | 57% | 1.00 | ít dữ liệu |
| qua_ban_sau | 30 | 6 | 67% | 57% | 1.00 | ít dữ liệu |
| qua_ban_sau | 60 | 6 | 50% | 58% | 1.00 | ít dữ liệu |
| qua_ban_sau | 90 | 6 | 67% | 60% | 1.00 | ít dữ liệu |
| qua_ban_sau | 120 | 6 | 67% | 60% | 1.00 | ít dữ liệu |
| qua_ban_sau | 150 | 5 | 80% | 61% | 1.00 | ít dữ liệu |
| qua_ban_sau | 180 | 4 | 75% | 64% | 1.00 | ít dữ liệu |
| qua_ban | 1 | 133 | 54% | 52% | 1.00 | không hơn |
| qua_ban | 2 | 80 | 57% | 53% | 1.00 | không hơn |
| qua_ban | 3 | 64 | 52% | 54% | 1.00 | không hơn |
| qua_ban | 4 | 54 | 56% | 54% | 1.00 | không hơn |
| qua_ban | 5 | 49 | 59% | 54% | 1.00 | không hơn |
| qua_ban | 6 | 44 | 61% | 54% | 1.00 | không hơn |
| qua_ban | 7 | 41 | 54% | 54% | 1.00 | không hơn |
| qua_ban | 14 | 30 | 47% | 55% | 1.00 | không hơn |
| qua_ban | 21 | 28 | 46% | 55% | 1.00 | ít dữ liệu |
| qua_ban | 28 | 26 | 50% | 57% | 1.00 | ít dữ liệu |
| qua_ban | 30 | 25 | 48% | 57% | 1.00 | ít dữ liệu |
| qua_ban | 60 | 22 | 59% | 58% | 1.00 | ít dữ liệu |
| qua_ban | 90 | 18 | 61% | 60% | 1.00 | ít dữ liệu |
| qua_ban | 120 | 18 | 67% | 60% | 1.00 | ít dữ liệu |
| qua_ban | 150 | 16 | 69% | 61% | 1.00 | ít dữ liệu |
| qua_ban | 180 | 14 | 64% | 64% | 1.00 | ít dữ liệu |
| qua_mua | 1 | 314 | 44% | 48% | 1.00 | không hơn |
| qua_mua | 2 | 197 | 37% | 47% | 1.00 | không hơn |
| qua_mua | 3 | 154 | 34% | 46% | 1.00 | không hơn |
| qua_mua | 4 | 130 | 36% | 46% | 1.00 | không hơn |
| qua_mua | 5 | 112 | 38% | 46% | 1.00 | không hơn |
| qua_mua | 6 | 101 | 43% | 46% | 1.00 | không hơn |
| qua_mua | 7 | 89 | 33% | 46% | 1.00 | không hơn |
| qua_mua | 14 | 63 | 30% | 45% | 1.00 | không hơn |
| qua_mua | 21 | 49 | 27% | 45% | 1.00 | không hơn |
| qua_mua | 28 | 43 | 28% | 43% | 1.00 | không hơn |
| qua_mua | 30 | 41 | 22% | 43% | 1.00 | không hơn |
| qua_mua | 60 | 32 | 34% | 42% | 1.00 | không hơn |
| qua_mua | 90 | 24 | 21% | 40% | 1.00 | ít dữ liệu |
| qua_mua | 120 | 20 | 30% | 40% | 1.00 | ít dữ liệu |
| qua_mua | 150 | 17 | 24% | 39% | 1.00 | ít dữ liệu |
| qua_mua | 180 | 15 | 33% | 36% | 1.00 | ít dữ liệu |
| qua_mua_sau | 1 | 165 | 45% | 48% | 1.00 | không hơn |
| qua_mua_sau | 2 | 97 | 38% | 47% | 1.00 | không hơn |
| qua_mua_sau | 3 | 70 | 41% | 46% | 1.00 | không hơn |
| qua_mua_sau | 4 | 60 | 35% | 46% | 1.00 | không hơn |
| qua_mua_sau | 5 | 54 | 46% | 46% | 1.00 | không hơn |
| qua_mua_sau | 6 | 47 | 36% | 46% | 1.00 | không hơn |
| qua_mua_sau | 7 | 46 | 35% | 46% | 1.00 | không hơn |
| qua_mua_sau | 14 | 34 | 29% | 45% | 1.00 | không hơn |
| qua_mua_sau | 21 | 27 | 30% | 45% | 1.00 | ít dữ liệu |
| qua_mua_sau | 28 | 24 | 25% | 43% | 1.00 | ít dữ liệu |
| qua_mua_sau | 30 | 24 | 25% | 43% | 1.00 | ít dữ liệu |
| qua_mua_sau | 60 | 19 | 21% | 42% | 1.00 | ít dữ liệu |
| qua_mua_sau | 90 | 14 | 14% | 40% | 1.00 | ít dữ liệu |
| qua_mua_sau | 120 | 13 | 23% | 40% | 1.00 | ít dữ liệu |
| qua_mua_sau | 150 | 10 | 10% | 39% | 1.00 | ít dữ liệu |
| qua_mua_sau | 180 | 10 | 0% | 36% | 1.00 | ít dữ liệu |

## Nến giờ vĩnh cửu (từ 07/2020)

| Dải | Kỳ hạn | Số lần | Đúng hướng | Tỷ lệ gốc | p Holm | Kết luận |
|---|---|---|---|---|---|---|
| qua_ban_sau | 1 | 317 | 59% | 51% | 0.24 | không hơn |
| qua_ban_sau | 2 | 208 | 58% | 51% | 1.00 | không hơn |
| qua_ban_sau | 3 | 177 | 58% | 51% | 1.00 | không hơn |
| qua_ban_sau | 4 | 153 | 59% | 51% | 1.00 | không hơn |
| qua_ban_sau | 6 | 134 | 57% | 51% | 1.00 | không hơn |
| qua_ban_sau | 8 | 122 | 57% | 51% | 1.00 | không hơn |
| qua_ban_sau | 12 | 113 | 54% | 51% | 1.00 | không hơn |
| qua_ban_sau | 24 | 99 | 47% | 52% | 1.00 | không hơn |
| qua_ban_sau | 48 | 94 | 49% | 52% | 1.00 | không hơn |
| qua_ban_sau | 72 | 89 | 55% | 52% | 1.00 | không hơn |
| qua_ban_sau | 120 | 81 | 51% | 52% | 1.00 | không hơn |
| qua_ban_sau | 168 | 75 | 49% | 53% | 1.00 | không hơn |
| qua_ban | 1 | 2378 | 55% | 51% | 0.00 | có lợi thế |
| qua_ban | 2 | 1500 | 55% | 51% | 0.08 | không hơn |
| qua_ban | 3 | 1184 | 55% | 51% | 0.25 | không hơn |
| qua_ban | 4 | 1014 | 57% | 51% | 0.02 | có lợi thế |
| qua_ban | 6 | 822 | 54% | 51% | 1.00 | không hơn |
| qua_ban | 8 | 714 | 54% | 51% | 1.00 | không hơn |
| qua_ban | 12 | 609 | 50% | 51% | 1.00 | không hơn |
| qua_ban | 24 | 458 | 52% | 52% | 1.00 | không hơn |
| qua_ban | 48 | 368 | 52% | 52% | 1.00 | không hơn |
| qua_ban | 72 | 320 | 53% | 52% | 1.00 | không hơn |
| qua_ban | 120 | 252 | 50% | 52% | 1.00 | không hơn |
| qua_ban | 168 | 207 | 54% | 53% | 1.00 | không hơn |
| qua_mua | 1 | 2828 | 54% | 49% | 0.00 | có lợi thế |
| qua_mua | 2 | 1723 | 54% | 49% | 0.01 | có lợi thế |
| qua_mua | 3 | 1345 | 53% | 49% | 0.30 | không hơn |
| qua_mua | 4 | 1121 | 52% | 49% | 1.00 | không hơn |
| qua_mua | 6 | 917 | 51% | 49% | 1.00 | không hơn |
| qua_mua | 8 | 787 | 53% | 49% | 1.00 | không hơn |
| qua_mua | 12 | 646 | 50% | 49% | 1.00 | không hơn |
| qua_mua | 24 | 482 | 48% | 48% | 1.00 | không hơn |
| qua_mua | 48 | 396 | 51% | 48% | 1.00 | không hơn |
| qua_mua | 72 | 350 | 52% | 48% | 1.00 | không hơn |
| qua_mua | 120 | 257 | 53% | 48% | 1.00 | không hơn |
| qua_mua | 168 | 219 | 49% | 47% | 1.00 | không hơn |
| qua_mua_sau | 1 | 543 | 54% | 49% | 1.00 | không hơn |
| qua_mua_sau | 2 | 336 | 51% | 49% | 1.00 | không hơn |
| qua_mua_sau | 3 | 267 | 52% | 49% | 1.00 | không hơn |
| qua_mua_sau | 4 | 230 | 49% | 49% | 1.00 | không hơn |
| qua_mua_sau | 6 | 190 | 44% | 49% | 1.00 | không hơn |
| qua_mua_sau | 8 | 169 | 46% | 49% | 1.00 | không hơn |
| qua_mua_sau | 12 | 147 | 44% | 49% | 1.00 | không hơn |
| qua_mua_sau | 24 | 124 | 44% | 48% | 1.00 | không hơn |
| qua_mua_sau | 48 | 111 | 46% | 48% | 1.00 | không hơn |
| qua_mua_sau | 72 | 107 | 47% | 48% | 1.00 | không hơn |
| qua_mua_sau | 120 | 97 | 45% | 48% | 1.00 | không hơn |
| qua_mua_sau | 168 | 89 | 43% | 47% | 1.00 | không hơn |

Kết quả không có lợi thế chỉ ghi ở đây; trang chỉ hiện giá trị RSI kèm ghi chú trung thực, không đổi kết luận.
