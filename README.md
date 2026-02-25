# python-code-for-learning-in-ITStep-academy-Liviv-
# --- Декоратор ---
def logger(func):
    def wrapper(*args, **kwargs):
        print(f"Function {func.__name__} started")
        result = func(*args, **kwargs)
        print(f"Function {func.__name__} finished")
        return result
    return wrapper


# --- Базовий клас ---
class Account:
    def __init__(self, owner, balance):
        self.owner = owner
        self.balance = balance

    def show_balance(self):
        print(f"{self.owner} balance: {self.balance} грн")


# --- Клас-нащадок ---
class SavingsAccount(Account):
    def __init__(self, owner, balance):
        super().__init__(owner, balance)

    @logger
    def deposit(self, amount):
        self.balance += amount
        print(f"Deposited {amount} грн")

    @logger
    def withdraw(self, amount):
        if amount > self.balance:
            raise ValueError("Недостатньо коштів!")
        self.balance -= amount
        print(f"Withdrawn {amount} грн")


# --- Демонстрація роботи ---
acc = SavingsAccount("Іван", 1000)

acc.show_balance()

try:
    acc.deposit(500)
    acc.withdraw(2000)   # тут виникне виняток
exept ValueError as e:
print("Помилка", e)

acc.show_balance()
