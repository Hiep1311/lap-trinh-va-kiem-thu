# lap-trinh-va-kiem-thu

tax_config = {
    "personal_deduction": 11000000,   # Giảm trừ bản thân
    "dependent_deduction": 4400000    # Giảm trừ mỗi người phụ thuộc
}


tax_brackets = [
    (5000000, 0.05),
    (10000000, 0.10),
    (18000000, 0.15),
    (32000000, 0.20),
    (52000000, 0.25),
    (80000000, 0.30),
    (float("inf"), 0.35)
]


def setup_employee_info():
    name = input("Nhập họ tên người lao động: ")
    year = int(input("Nhập năm tính thuế: "))
    dependents = int(input("Nhập số người phụ thuộc: "))
    employee = {
        "name": name,
        "year": year,
        "dependents": dependents
    }
    print("\nThông tin người lao động đã lưu:")
    print(employee)
    return employee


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


def input_monthly_income():
    monthly_income = {}
    for month in range(1, 13):
        income = int(input(f"Nhập thu nhập tháng {month}: "))
        monthly_income[month] = income
    return monthly_income

def main():
    print("=== HỆ THỐNG TÍNH THUẾ TNCN ===")
    employee = setup_employee_info()
    monthly_income = input_monthly_income()
    annual_tax_report(monthly_income, employee, tax_config, tax_brackets)

main()
