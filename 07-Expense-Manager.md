# 📊 Expense Manager

The `ExpenseManager` class is responsible for managing the expenses in the application.

It stores expenses in a list and provides methods for working with them.

## Expense List

```dart
import 'expense.dart';

class ExpenseManager {
  final List<Expense> expenses = [];
  double budget = 0;

  void addExpense(Expense expense) {
    expenses.add(expense);
  }

  double calculateTotal() {
    double total = 0;

    for (final expense in expenses) {
      total += expense.amount;
    }
    return total;
  }

  double calculateRemainingBudget() {
    return budget - calculateTotal();
  }

  void deleteExpense(int index) {
    if (index >= 0 && index < expenses.length) {
      expenses.removeAt(index);
    }
  }

  bool hasExpenses() {
    return expenses.isNotEmpty;
  }

  List<Expense> getExpensesByCategory(String category) {
    final result = <Expense>[];

    for (final expense in expenses) {
      if (expense.category == category) {
        result.add(expense);
      }
    }

    return result;
  }

  double calculateCategoryTotal(String category) {
    double total = 0;

    for (final expense in expenses) {
      if (expense.category == category) {
        total += expense.amount;
      }
    }

    return total;
  }
}

## Methods

### addExpense()
Adds a new expense to the expense list.

### calculateTotal()
Calculates the total amount spent across all expenses.

### calculateRemainingBudget()
Calculates how much money remains from the budget.

### deleteExpense()
Removes an expense using its index.

### hasExpenses()
Checks whether the expense list contains any expenses.

### getExpensesByCategory()
Returns all expenses belonging to a specific category.

### calculateCategoryTotal()
Calculates the total amount spent within a specific category.