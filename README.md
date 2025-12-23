def count_digits(number):
    return len(str(abs(number)))

if __name__ == "__main__":
    num = 123456
    print(f"The number {num} has {count_digits(num)} digits.")

