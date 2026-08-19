# 💰 Expense Class

The `Expense` class represents an individual expense in the application.

Each expense contains three pieces of information:

- Description
- Amount
- Category

## Class Structure

```dart
class Expense {
  String description;
  double amount;
  String category;

  Expense(
    this.description,
    this.amount,
    this.category,
  );
}
