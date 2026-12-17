# UET.AI2010 - Buổi 8: Mã nguồn, dữ liệu và báo cáo thực hành

**Họ và tên:** Vũ thị Thu Minh MSV 26022935  
**Môn học:** UET.AI2010 (Buổi 8 / Week 7)

## Cấu trúc thư mục
- `code/`: Thư mục chứa 14 file Python minh họa từ `01_linreg.py` đến `14_regularization.py`.
- `data/`: Chứa 3 file dữ liệu (`diem_thi.csv`, `khach_hang.csv`, `iris.csv`).
- `gen_data.py`: Script sinh lại 3 file dữ liệu trong `data/` với seed cố định (`seed=7`).
- `README.md`: Hướng dẫn chạy và tóm tắt kết quả thực nghiệm.

## Yêu cầu môi trường
- Python 3
- Thư viện: `numpy`, `pandas`, `scikit-learn`, `matplotlib`

## Cách chạy
Chạy từ thư mục gốc của repository:
```bash
python gen_data.py
python code/04_knn_scratch.py
```

## Kết quả nổi bật
- **k-NN (`04_knn_scratch.py`, k=5 trên Iris):** Accuracy = `0.978`
- **MLP (Slide 62 trên Iris):** Test Accuracy = `0.956`
- **Cây quyết định (`05_tree.py` trên Iris):** Accuracy = `0.933`
- **MLP (`12_digits.py` trên Digits 8×8):** Test Accuracy = `0.976`
- **Điều chuẩn (`14_regularization.py`):** Weight decay (`alpha=1`) cải thiện test accuracy từ `0.850` lên `0.858`.
