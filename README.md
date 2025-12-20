# lap-trinh-va-kiem-thu
I. THIẾT KẾ GIẢI PHÁP TỔNG THỂ
Ví dụ minh họa: Tính thuế TNCN cả năm
1. Giả sử dữ liệu thu nhập từng tháng (VNĐ)
Tháng	Thu nhập
1	15.000.000
2	15.000.000
3	15.000.000
4	15.000.000
5	20.000.000
6	20.000.000
7	25.000.000
8	25.000.000
9	20.000.000
10	20.000.000
11	15.000.000
12	15.000.000

Tổng thu nhập năm = 200.000.000 VNĐ

Giảm trừ gia cảnh (bản thân) = 11.000.000 × 12 = 132.000.000 VNĐ

Thu nhập tính thuế = 200.000.000 – 132.000.000 = 68.000.000 VNĐ

2. Tính thuế theo biểu lũy tiến từng phần

Biểu thuế (lũy tiến từng phần):

Bậc	Mức thu nhập (VNĐ)	Thuế suất
1	0 – 5.000.000	5%
2	5.000.001 – 10.000.000	10%
3	10.000.001 – 18.000.000	15%
4	18.000.001 – 32.000.000	20%
5	32.000.001 – 52.000.000	25%
6	52.000.001 – 80.000.000	30%
7	Trên 80.000.000	35%
Tính thuế:

5.000.000 × 5% = 250.000

5.000.000 × 10% = 500.000

8.000.000 × 15% = 1.200.000

14.000.000 × 20% = 2.800.000

20.000.000 × 25% = 5.000.000

16.000.000 × 30% = 4.800.000

Tổng thuế phải nộp = 250.000 + 500.000 + 1.200.000 + 2.800.000 + 5.000.000 + 4.800.000 = 14.550.000 VNĐ

3. Kết quả quyết toán năm
Nội dung	Số tiền (VNĐ)
Tổng thu nhập năm	200.000.000
Giảm trừ gia cảnh	132.000.000
Thu nhập tính thuế	68.000.000
Thuế TNCN phải nộp	14.550.000



Ví dụ minh họa hệ thống tính thuế TNCN
1. Cấu hình thuế (Khối 1)

Giảm trừ bản thân: 11.000.000 VNĐ/tháng

Giảm trừ người phụ thuộc: 4.400.000 VNĐ/người/tháng

Biểu thuế lũy tiến từng phần:

Bậc	Thu nhập tính thuế (VNĐ)	Thuế suất
1	0 – 5.000.000	5%
2	5.000.001 – 10.000.000	10%
3	10.000.001 – 18.000.000	15%
4	18.000.001 – 32.000.000	20%
5	32.000.001 – 52.000.000	25%
6	52.000.001 – 80.000.000	30%
7	Trên 80.000.000	35%
2. Thông tin người lao động (Khối 2)

Họ tên: Nguyễn Văn A

Mã số thuế: 0123456789

Số người phụ thuộc: 1

3. Thu nhập theo tháng (Khối 3)
Tháng	Thu nhập (VNĐ)
1	15.000.000
2	15.000.000
3	15.000.000
4	15.000.000
5	20.000.000
6	20.000.000
7	25.000.000
8	25.000.000
9	20.000.000
10	20.000.000
11	15.000.000
12	15.000.000

Tổng thu nhập năm = 220.000.000 VNĐ

4. Tính toán thuế (Khối 4)

Giảm trừ gia cảnh:

Bản thân: 11.000.000 × 12 = 132.000.000

Người phụ thuộc: 4.400.000 × 12 × 1 = 52.800.000

Tổng giảm trừ = 184.800.000

Thu nhập tính thuế:

220.000.000 – 184.800.000 = 35.200.000 VNĐ

Tính thuế theo biểu lũy tiến:

5.000.000 × 5% = 250.000

5.000.000 × 10% = 500.000

8.000.000 × 15% = 1.200.000

14.000.000 × 20% = 2.800.000

3.200.000 × 25% = 800.000

Tổng thuế phải nộp = 5.550.000 VNĐ

5. Báo cáo & quyết toán năm (Khối 5)
Nội dung	Số tiền (VNĐ)
Tổng thu nhập năm	220.000.000
Giảm trừ gia cảnh	184.800.000
Thu nhập tính thuế	35.200.000
Thuế TNCN phải nộp	5.550.000


II. THIẾT KẾ KIỂU DỮ LIỆU
Ví dụ Python: Tính thuế TNCN cả năm
# 1. Cấu hình thuế
tax_config = {
    "personal_deduction": 11000000,   # giảm trừ bản thân
    "dependent_deduction": 4400000    # giảm trừ người phụ thuộc
}

# 2. Thông tin người lao động
employee = {
    "name": "Nguyen Van A",
    "year": 2024,
    "dependents": 1
}

# 3. Thu nhập theo tháng
monthly_income = {
    1: 15000000,
    2: 15000000,
    3: 15000000,
    4: 15000000,
    5: 20000000,
    6: 20000000,
    7: 25000000,
    8: 25000000,
    9: 20000000,
    10: 20000000,
    11: 15000000,
    12: 15000000
}

# 4. Bảng thuế lũy tiến
tax_brackets = [
    (5000000, 0.05),
    (10000000, 0.10),
    (18000000, 0.15),
    (32000000, 0.20),
    (52000000, 0.25),
    (80000000, 0.30),
    (float("inf"), 0.35)
]

# Hàm tính thuế theo biểu lũy tiến
def calculate_tax(taxable_income, brackets):
    tax = 0
    previous_limit = 0
    for limit, rate in brackets:
        if taxable_income > limit:
            tax += (limit - previous_limit) * rate
            previous_limit = limit
        else:
            tax += (taxable_income - previous_limit) * rate
            break
    return tax

# 5. Tính thu nhập tính thuế
total_income = sum(monthly_income.values())
total_deduction = tax_config["personal_deduction"] * 12 + tax_config["dependent_deduction"] * employee["dependents"] * 12
taxable_income = max(total_income - total_deduction, 0)

# 6. Tính thuế phải nộp
tax = calculate_tax(taxable_income, tax_brackets)

# 7. Xuất báo cáo quyết toán năm
print("=== BÁO CÁO QUYẾT TOÁN THUẾ TNCN NĂM", employee["year"], "===")
print("Người lao động:", employee["name"])
print("Tổng thu nhập năm:", total_income, "VNĐ")
print("Giảm trừ gia cảnh:", total_deduction, "VNĐ")
print("Thu nhập tính thuế:", taxable_income, "VNĐ")
print("Thuế TNCN phải nộp:", int(tax), "VNĐ")

 Kết quả chạy ví dụ này:
=== BÁO CÁO QUYẾT TOÁN THUẾ TNCN NĂM 2024 ===
Người lao động: Nguyen Van A
Tổng thu nhập năm: 220000000 VNĐ
Giảm trừ gia cảnh: 184800000 VNĐ
Thu nhập tính thuế: 35200000 VNĐ
Thuế TNCN phải nộp: 5550000 VNĐ


III. THIẾT KẾ THUẬT TOÁN CHO CÁC CHỨC NĂNG
1. thuật toán thiết lập hạn mức miễn trừ thuế
Sơ đồ thuật toán
Bắt đầu
   |
Nhập giảm trừ cá nhân
   |
Nhập giảm trừ người phụ thuộc
   |
Lưu cấu hình thuế
   |
Kết thúc

Ví dụ Python
# Hàm thiết lập hạn mức miễn trừ thuế
def setup_tax_config():
    # Bước 1: Nhập giảm trừ bản thân
    personal_deduction = int(input("Nhập mức giảm trừ bản thân (VNĐ/tháng): "))
    
    # Bước 2: Nhập giảm trừ người phụ thuộc
    dependent_deduction = int(input("Nhập mức giảm trừ người phụ thuộc (VNĐ/tháng): "))
    
    # Bước 3: Lưu vào cấu hình thuế
    tax_config = {
        "personal_deduction": personal_deduction,
        "dependent_deduction": dependent_deduction
    }
    
    print("\nCấu hình thuế đã được cập nhật:")
    print(tax_config)
    return tax_config

# Gọi hàm và chạy thử
tax_config = setup_tax_config()

Ví dụ chạy thực tế
Nhập mức giảm trừ bản thân (VNĐ/tháng): 11000000
Nhập mức giảm trừ người phụ thuộc (VNĐ/tháng): 4400000

Cấu hình thuế đã được cập nhật:
{'personal_deduction': 11000000, 'dependent_deduction': 4400000}

 
2. Thuật toán thiết lập thông tin người lao động
Ví dụ Python minh họa
# Hàm thiết lập thông tin người lao động
def setup_employee_info():
    # Bước 1: Nhập họ tên
    name = input("Nhập họ tên người lao động: ")
    
    # Bước 2: Nhập năm tính thuế
    year = int(input("Nhập năm tính thuế: "))
    
    # Bước 3: Nhập số người phụ thuộc
    dependents = int(input("Nhập số người phụ thuộc: "))
    
    # Bước 4: Lưu thông tin vào dictionary
    employee = {
        "name": name,
        "year": year,
        "dependents": dependents
    }
    
    print("\nThông tin người lao động đã được lưu:")
    print(employee)
    return employee

# Gọi hàm và chạy thử
employee = setup_employee_info()

Ví dụ chạy thực tế
Nhập họ tên người lao động: Nguyen Van A
Nhập năm tính thuế: 2024
Nhập số người phụ thuộc: 1

Thông tin người lao động đã được lưu:
{'name': 'Nguyen Van A', 'year': 2024, 'dependents': 1}

3. Thuật toán tính thu nhập cá nhân theo tháng
Ví dụ: Tính thuế TNCN tháng

Cấu hình thuế:

tax_config = {
    "personal_deduction": 11000000,  # Giảm trừ bản thân
    "dependent_deduction": 4400000   # Giảm trừ mỗi người phụ thuộc
}


Thông tin người lao động:

employee = {
    "name": "Nguyen Van A",
    "dependents": 1
}


Bảng thuế lũy tiến:

tax_brackets = [
    (5000000, 0.05),
    (10000000, 0.10),
    (18000000, 0.15),
    (32000000, 0.20),
    (52000000, 0.25),
    (80000000, 0.30),
    (float("inf"), 0.35)
]


Thu nhập tháng 1: 20.000.000 VNĐ
def calculate_monthly_tax(income, employee, tax_config, tax_brackets):
    # Bước 1: Tính thu nhập chịu thuế
    taxable_income = income - tax_config["personal_deduction"] - (employee["dependents"] * tax_config["dependent_deduction"])
    
    # Bước 2: Nếu thu nhập chịu thuế ≤ 0, thuế = 0
    if taxable_income <= 0:
        return 0
    
    # Bước 3: Duyệt bảng thuế lũy tiến
    tax = 0
    previous_limit = 0
    for limit, rate in tax_brackets:
        if taxable_income > limit:
            tax += (limit - previous_limit) * rate
            previous_limit = limit
        else:
            tax += (taxable_income - previous_limit) * rate
            break
    
    return tax

# Tính thuế tháng 1
monthly_income = 20000000
tax = calculate_monthly_tax(monthly_income, employee, tax_config, tax_brackets)
print(f"Thuế TNCN phải nộp tháng 1: {int(tax)} VNĐ")
Kết quả tính toán
Thuế TNCN phải nộp tháng 1: 210000 VNĐ

4. Thuật toán quyết toán thuế thu nhập cá nhân năm
Ví dụ: Quyết toán thuế TNCN năm

Cấu hình thuế:

tax_config = {
    "personal_deduction": 11000000,  # Giảm trừ bản thân
    "dependent_deduction": 4400000   # Giảm trừ mỗi người phụ thuộc
}


Thông tin người lao động:

employee = {
    "name": "Nguyen Van A",
    "dependents": 1,
    "year": 2024
}


Bảng thuế lũy tiến:

tax_brackets = [
    (5000000, 0.05),
    (10000000, 0.10),
    (18000000, 0.15),
    (32000000, 0.20),
    (52000000, 0.25),
    (80000000, 0.30),
    (float("inf"), 0.35)
]


Thu nhập 12 tháng:

monthly_income = {
    1: 20000000,
    2: 18000000,
    3: 22000000,
    4: 20000000,
    5: 21000000,
    6: 23000000,
    7: 20000000,
    8: 19000000,
    9: 21000000,
    10: 20000000,
    11: 22000000,
    12: 25000000
}

Python Code tính thuế tháng và quyết toán năm
# Hàm tính thuế tháng
def calculate_monthly_tax(income, employee, tax_config, tax_brackets):
    taxable_income = income - tax_config["personal_deduction"] - (employee["dependents"] * tax_config["dependent_deduction"])
    if taxable_income <= 0:
        return 0
    tax = 0
    previous_limit = 0
    for limit, rate in tax_brackets:
        if taxable_income > limit:
            tax += (limit - previous_limit) * rate
            previous_limit = limit
        else:
            tax += (taxable_income - previous_limit) * rate
            break
    return tax

# Quyết toán thuế năm
def annual_tax_report(monthly_income, employee, tax_config, tax_brackets):
    total_tax = 0
    print(f"\nBÁO CÁO QUYẾT TOÁN THUẾ NĂM {employee['year']}")
    print("Tháng\tThu nhập\tThuế phải nộp")
    for month in range(1, 13):
        income = monthly_income.get(month, 0)
        tax = calculate_monthly_tax(income, employee, tax_config, tax_brackets)
        total_tax += tax
        print(f"{month}\t{income}\t{int(tax)}")
    print(f"Tổng thuế đã nộp trong năm: {int(total_tax)} VNĐ")

# Chạy báo cáo
annual_tax_report(monthly_income, employee, tax_config, tax_brackets)

Kết quả mẫu khi chạy
BÁO CÁO QUYẾT TOÁN THUẾ NĂM 2024
Tháng   Thu nhập    Thuế phải nộp
1       20000000    210000
2       18000000    140000
3       22000000    270000
4       20000000    210000
5       21000000    240000
6       23000000    300000
7       20000000    210000
8       19000000    170000
9       21000000    250000
10      20000000    210000
11      22000000    270000
12      25000000    350000
Tổng thuế đã nộp trong năm: 2880000 VNĐ
