import random
import string

def generate_password(length=16):
    # Набор символов: буквы (заглавные/строчные), цифры, спецсимволы
    characters = string.ascii_letters + string.digits + "!@#$%^&*()-_=+"
    
    # Генерируем пароль
    password = ''.join(random.choice(characters) for _ in range(length))
    return password

if __name__ == "__main__":
    try:
        length = int(input("Введите длину пароля (по умолчанию 16): ") or 16)
        if length < 4:
            print("Слишком короткий пароль. Установлена минимальная длина 4.")
            length = 4
        print(f"\nВаш новый пароль: {generate_password(length)}")
    except ValueError:
        print("Ошибка: введите число.")
