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
| qua_ban_sau | 2 | 17 | 59% | 53% | 1.00 | ít dữ liệu |
| qua_ban_sau | 3 | 14 | 50% | 54% | 1.00 | ít dữ liệu |
| qua_ban_sau | 4 | 12 | 42% | 54% | 1.00 | ít dữ liệu |
| qua_ban_sau | 5 | 11 | 55% | 54% | 1.00 | ít dữ liệu |
| qua_ban_sau | 6 | 11 | 55% | 54% | 1.00 | ít dữ liệu |
| qua_ban_sau | 7 | 9 | 33% | 54% | 1.00 | ít dữ liệu |
| qua_ban_sau | 14 | 8 | 50% | 55% | 1.00 | ít dữ liệu |
| qua_ban_sau | 21 | 7 | 43% | 55% | 1.00 | ít dữ liệu |
| qua_ban_sau | 28 | 7 | 43% | 57% | 1.00 | ít dữ liệu |
| qua_ban_sau | 30 | 7 | 57% | 57% | 1.00 | ít dữ liệu |
| qua_ban_sau | 60 | 6 | 50% | 58% | 1.00 | ít dữ liệu |
| qua_ban_sau | 90 | 6 | 67% | 59% | 1.00 | ít dữ liệu |
| qua_ban_sau | 120 | 6 | 67% | 60% | 1.00 | ít dữ liệu |
| qua_ban_sau | 150 | 5 | 80% | 61% | 1.00 | ít dữ liệu |
| qua_ban_sau | 180 | 4 | 75% | 64% | 1.00 | ít dữ liệu |
| qua_ban | 1 | 139 | 54% | 52% | 1.00 | không hơn |
| qua_ban | 2 | 84 | 57% | 53% | 1.00 | không hơn |
| qua_ban | 3 | 66 | 52% | 54% | 1.00 | không hơn |
| qua_ban | 4 | 56 | 57% | 54% | 1.00 | không hơn |
| qua_ban | 5 | 52 | 60% | 54% | 1.00 | không hơn |
| qua_ban | 6 | 46 | 63% | 54% | 1.00 | không hơn |
| qua_ban | 7 | 43 | 53% | 54% | 1.00 | không hơn |
| qua_ban | 14 | 31 | 45% | 55% | 1.00 | không hơn |
| qua_ban | 21 | 28 | 46% | 55% | 1.00 | ít dữ liệu |
| qua_ban | 28 | 27 | 48% | 57% | 1.00 | ít dữ liệu |
| qua_ban | 30 | 26 | 46% | 57% | 1.00 | ít dữ liệu |
| qua_ban | 60 | 22 | 59% | 58% | 1.00 | ít dữ liệu |
| qua_ban | 90 | 18 | 61% | 59% | 1.00 | ít dữ liệu |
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
| qua_mua | 90 | 24 | 21% | 41% | 1.00 | ít dữ liệu |
| qua_mua | 120 | 21 | 33% | 40% | 1.00 | ít dữ liệu |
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
| qua_mua_sau | 90 | 14 | 14% | 41% | 1.00 | ít dữ liệu |
| qua_mua_sau | 120 | 14 | 29% | 40% | 1.00 | ít dữ liệu |
| qua_mua_sau | 150 | 10 | 10% | 39% | 1.00 | ít dữ liệu |
| qua_mua_sau | 180 | 10 | 0% | 36% | 1.00 | ít dữ liệu |

## Nến giờ vĩnh cửu (từ 07/2020)

| Dải | Kỳ hạn | Số lần | Đúng hướng | Tỷ lệ gốc | p Holm | Kết luận |
|---|---|---|---|---|---|---|
| qua_ban_sau | 1 | 318 | 59% | 51% | 0.20 | không hơn |
| qua_ban_sau | 2 | 209 | 58% | 51% | 1.00 | không hơn |
| qua_ban_sau | 3 | 178 | 58% | 51% | 1.00 | không hơn |
| qua_ban_sau | 4 | 154 | 60% | 51% | 1.00 | không hơn |
| qua_ban_sau | 6 | 135 | 58% | 51% | 1.00 | không hơn |
| qua_ban_sau | 8 | 123 | 58% | 51% | 1.00 | không hơn |
| qua_ban_sau | 12 | 114 | 54% | 51% | 1.00 | không hơn |
| qua_ban_sau | 24 | 100 | 48% | 52% | 1.00 | không hơn |
| qua_ban_sau | 48 | 95 | 49% | 52% | 1.00 | không hơn |
| qua_ban_sau | 72 | 90 | 56% | 52% | 1.00 | không hơn |
| qua_ban_sau | 120 | 83 | 51% | 52% | 1.00 | không hơn |
| qua_ban_sau | 168 | 76 | 49% | 52% | 1.00 | không hơn |
| qua_ban | 1 | 2387 | 55% | 51% | 0.00 | có lợi thế |
| qua_ban | 2 | 1506 | 55% | 51% | 0.09 | không hơn |
| qua_ban | 3 | 1188 | 55% | 51% | 0.21 | không hơn |
| qua_ban | 4 | 1018 | 56% | 51% | 0.02 | có lợi thế |
| qua_ban | 6 | 825 | 54% | 51% | 1.00 | không hơn |
| qua_ban | 8 | 717 | 55% | 51% | 1.00 | không hơn |
| qua_ban | 12 | 611 | 50% | 51% | 1.00 | không hơn |
| qua_ban | 24 | 460 | 52% | 52% | 1.00 | không hơn |
| qua_ban | 48 | 370 | 52% | 52% | 1.00 | không hơn |
| qua_ban | 72 | 321 | 54% | 52% | 1.00 | không hơn |
| qua_ban | 120 | 254 | 50% | 52% | 1.00 | không hơn |
| qua_ban | 168 | 208 | 54% | 52% | 1.00 | không hơn |
| qua_mua | 1 | 2837 | 54% | 49% | 0.00 | có lợi thế |
| qua_mua | 2 | 1729 | 53% | 49% | 0.01 | có lợi thế |
| qua_mua | 3 | 1350 | 53% | 49% | 0.28 | không hơn |
| qua_mua | 4 | 1125 | 52% | 49% | 1.00 | không hơn |
| qua_mua | 6 | 921 | 51% | 49% | 1.00 | không hơn |
| qua_mua | 8 | 789 | 52% | 49% | 1.00 | không hơn |
| qua_mua | 12 | 648 | 50% | 49% | 1.00 | không hơn |
| qua_mua | 24 | 484 | 48% | 48% | 1.00 | không hơn |
| qua_mua | 48 | 398 | 51% | 48% | 1.00 | không hơn |
| qua_mua | 72 | 351 | 52% | 48% | 1.00 | không hơn |
| qua_mua | 120 | 258 | 53% | 48% | 1.00 | không hơn |
| qua_mua | 168 | 221 | 49% | 48% | 1.00 | không hơn |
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
| qua_mua_sau | 168 | 89 | 43% | 48% | 1.00 | không hơn |

Kết quả không có lợi thế chỉ ghi ở đây; trang chỉ hiện giá trị RSI kèm ghi chú trung thực, không đổi kết luận.
