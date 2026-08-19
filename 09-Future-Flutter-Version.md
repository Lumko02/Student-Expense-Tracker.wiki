# 📱 Future Flutter Version

The long-term goal of Student Expense Tracker is to convert the command-line Dart application into a mobile application using Flutter.

The Dart version is being developed first so that the core programming and business logic can be understood before building the user interface.

---

## Planned Screens

### 🏠 Dashboard

The dashboard will show:

- Monthly budget
- Total spending
- Remaining budget
- Spending categories

---

### ➕ Add Expense

Users will be able to enter:

- Description
- Amount
- Category

---

### 🧾 Expense History

Users will be able to view all recorded expenses.

---

### 🏷️ Categories

Users will be able to filter expenses by category.

Possible categories:

- Food
- Transport
- Internet
- Entertainment
- Education
- Other

---

### 📊 Spending Statistics

The Flutter application could display charts showing how money is being spent.

---

### 💾 Persistent Storage

The application will eventually store expenses so that they remain available after closing the application.

---

## Development Approach

The Flutter version will reuse the core concepts developed in the Dart version.

```text
Dart CLI Application
        ↓
Core Classes
        ↓
ExpenseManager
        ↓
Testing
        ↓
Flutter UI
        ↓
Persistent Storage
        ↓
Complete Mobile Application