# Phân tích tình trạng tồn kho

Phát hiện hàng dưới điểm đặt lại, dữ liệu trạng thái sai lệch và đề xuất đặt hàng.

## Các file

| File | Nội dung |
|---|---|
| `Inventory Management_C25_English.xlsx` | Dữ liệu gốc: 5.000 sản phẩm, 17 cột, kèm bảng mô tả cột |
| `inventory_health_analysis.ipynb` | Notebook phân tích |
| `can_dat_hang.csv` | 263 sản phẩm cần đặt hàng |
| `can_kiem_tra.csv` | 775 sản phẩm có trạng thái không khớp với số tồn |

## Cách tính số lượng đề xuất đặt

`De_xuat_dat = max(Min_Order_Quantity, Reorder_Point - Stock_Quantity)`

## Cách chạy

```bash
pip install jupyter numpy pandas matplotlib seaborn scipy scikit-learn openpyxl
jupyter notebook inventory_health_analysis.ipynb
```
