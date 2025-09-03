// ExpenseTracker.java
import java.util.*;

class User {
    String username;
    String password;
    List<Expense> expenses = new ArrayList<>();

    User(String username, String password) {
        this.username = username;
        this.password = password;
    }
}

class Expense {
    String name;
    double amount;

    Expense(String name, double amount) {
        this.name = name;
        this.amount = amount;
    }
}

public class ExpenseTracker {
    static Scanner sc = new Scanner(System.in);
    static Map<String, User> users = new HashMap<>();
    static User currentUser = null;

    public static void main(String[] args) {
        while (true) {
            if (currentUser == null) {
                System.out.println("\n1. Sign Up\n2. Login\n3. Exit");
                int choice = sc.nextInt();
                sc.nextLine();

                switch(choice) {
                    case 1: signUp(); break;
                    case 2: login(); break;
                    case 3: System.exit(0);
                    default: System.out.println("Invalid choice!");
                }
            } else {
                System.out.println("\n1. Add Expense\n2. View Expenses\n3. Delete Expense\n4. Logout");
                int choice = sc.nextInt();
                sc.nextLine();

                switch(choice) {
                    case 1: addExpense(); break;
                    case 2: viewExpenses(); break;
                    case 3: deleteExpense(); break;
                    case 4: logout(); break;
                    default: System.out.println("Invalid choice!");
                }
            }
        }
    }

    static void signUp() {
        System.out.print("Enter username: ");
        String username = sc.nextLine();
        if(users.containsKey(username)) {
            System.out.println("Username already exists!");
            return;
        }
        System.out.print("Enter password: ");
        String password = sc.nextLine();
        users.put(username, new User(username, password));
        System.out.println("Sign Up successful!");
    }

    static void login() {
        System.out.print("Enter username: ");
        String username = sc.nextLine();
        System.out.print("Enter password: ");
        String password = sc.nextLine();

        User user = users.get(username);
        if(user != null && user.password.equals(password)) {
            currentUser = user;
            System.out.println("Login successful!");
        } else {
            System.out.println("Invalid credentials!");
        }
    }

    static void logout() {
        currentUser = null;
        System.out.println("Logged out.");
    }

    static void addExpense() {
        System.out.print("Enter expense name: ");
        String name = sc.nextLine();
        System.out.print("Enter amount: ");
        double amount = sc.nextDouble();
        sc.nextLine();
        currentUser.expenses.add(new Expense(name, amount));
        System.out.println("Expense added.");
    }

    static void viewExpenses() {
        if(currentUser.expenses.isEmpty()) {
            System.out.println("No expenses.");
            return;
        }
        for(int i=0; i<currentUser.expenses.size(); i++) {
            Expense e = currentUser.expenses.get(i);
            System.out.println((i+1) + ". " + e.name + " - " + e.amount);
        }
    }

    static void deleteExpense() {
        viewExpenses();
        if(currentUser.expenses.isEmpty()) return;
        System.out.print("Enter expense number to delete: ");
        int index = sc.nextInt() - 1;
        sc.nextLine();
        if(index >= 0 && index < currentUser.expenses.size()) {
            currentUser.expenses.remove(index);
            System.out.println("Expense deleted.");
        } else {
            System.out.println("Invalid number.");
        }
    }
}