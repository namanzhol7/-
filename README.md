import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.Scanner;

class User {
    String name;
    String email;
    String password;

    User(String name, String email, String password) {
        this.name = name;
        this.email = email;
        this.password = password;
    }
}

class Admin {
    String name;
    String email;
    String password;

    Admin(String name, String email, String password) {
        this.name = name;
        this.email = email;
        this.password = password;
    }
}

class Dolg {
    String userEmail;
    String creditor;
    double amount;
    LocalDate dolgiDate;

    Dolg(String userEmail, String creditor, double amount, LocalDate dolgiDate) {
        this.userEmail = userEmail;
        this.creditor = creditor;
        this.amount = amount;
        this.dolgiDate = dolgiDate;
    }
}

public class VerniDolg {
    static ArrayList<User> users = new ArrayList<>();
    static ArrayList<Dolg> dolgList = new ArrayList<>();
    static ArrayList<Admin> admins = new ArrayList<>();
    static Scanner sc = new Scanner(System.in);
    static User currentUser = null;
    static Admin currentAdmin = null;

    static DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd-MM-yyyy");

    public static void main(String[] args) {

        boolean exit = false;

        while (!exit) {
            System.out.println("\n Systema dolgov");
            System.out.println("1.Registration");
            System.out.println("2.Кіру");
            System.out.println("3.Қарызды add");
            System.out.println("4.Показать мои долги");
            System.out.println("5.Napominanya");
            System.out.println("6.Удалить долг");
            System.out.println("7.Exit");
            System.out.print("Choice действие: ");
            String choice = sc.nextLine();

            if (choice.equalsIgnoreCase("admin")) {
                adminEntry();
                continue;
            }

            switch (choice) {
                case "1": registerUser(); break;
                case "2": loginUser(); break;
                case "3": addDolg(); break;
                case "4": showMyDolgi(); break;
                case "5": KogdaVernesh(); break;
                case "6": deleteDolg(); break;
                case "7": exit = true; break;
                default: System.out.println("Неверный выбор");
            }
        }
        System.out.println("Программа завершена.");
    }

    static void registerUser() {
        System.out.print("Введите name: ");
        String name = sc.nextLine();
        System.out.print("Введите email: ");
        String email = sc.nextLine();
        System.out.print("Введите password: ");
        String password = sc.nextLine();

        for (User user : users) {
            if (user.email.equals(email)) {
                System.out.println("User уже существует");
                return;
            }
        }
        users.add(new User(name, email, password));
        System.out.println("\n Registration successful");
    }

    static void loginUser() {
        System.out.print("Введите email: ");
        String email = sc.nextLine();
        System.out.print("Введите password: ");
        String password = sc.nextLine();

        for (User user : users) {
            if (user.email.equals(email) && user.password.equals(password)) {
                currentUser = user;
                System.out.println("\n Вход успешен. Асслаумағалейкум брат!, " + user.name + "!");
                return;
            }
        }
        System.out.println("Неверный email или password");
    }

    static void addDolg() {
        if (currentUser == null) {
            System.out.println("Алдымен войдите in system");
            return;
        }
        System.out.print("Введите имя кредитора: ");
        String creditor = sc.nextLine();
        System.out.print("Введите сумму қарыза: ");
        double amount = Double.parseDouble(sc.nextLine());
        System.out.print("Введите срок платежа (dd-MM-yyyy): ");
        String dateStr = sc.nextLine();

        LocalDate dolgiDate;
        try {
            dolgiDate = LocalDate.parse(dateStr, formatter);
        } catch (Exception e) {
            System.out.println("\n Wrong формат даты. Используйте dd-MM-yyyy.");
            return;
        }

        dolgList.add(new Dolg(currentUser.email, creditor, amount, dolgiDate));
        System.out.println("\n Қарыз добавлен");
    }

    static void showMyDolgi() {
        if (currentUser == null) {
            System.out.println("Сначала войдите in system");
            return;
        }
        System.out.println("\n Ваши долги");
        for (Dolg debt : dolgList) {
            if (debt.userEmail.equals(currentUser.email)) {
                String dateStr = debt.dolgiDate.format(formatter);
                System.out.println("Кредитор: " + debt.creditor +
                        ", Сумма: " + debt.amount +
                        ", Срок: " + dateStr);
            }
        }
    }

    static void KogdaVernesh() {
        if (currentUser == null) {
            System.out.println("Сначала войдите in system");
            return;
        }
        LocalDate today = LocalDate.now();
        System.out.println("\n Напоминания на сегодня");
        for (Dolg debt : dolgList) {
            if (debt.userEmail.equals(currentUser.email) && debt.dolgiDate.equals(today)) {
                System.out.println("Срочно оплатить долг " + debt.amount +
                        " кредитору " + debt.creditor);
            }
        }
    }

    static void deleteDolg() {
        if (currentUser == null) {
            System.out.println("Сначала войдите in system");
            return;
        }

        System.out.println("\n Ваши долги:");
        ArrayList<Dolg> myDolgi = new ArrayList<>();

        int index = 1;
        for (Dolg d : dolgList) {
            if (d.userEmail.equals(currentUser.email)) {
                System.out.println(index + ". " + d.creditor + " | " + d.amount + " | " + d.dolgiDate.format(formatter));
                myDolgi.add(d);
                index++;
            }
        }

        if (myDolgi.isEmpty()) {
            System.out.println("У вас нет долгов");
            return;
        }

        System.out.print("Введите номер долга для удаления: ");
        int num;
        try {
            num = Integer.parseInt(sc.nextLine());
        } catch (Exception e) {
            System.out.println("Ошибка ввода");
            return;
        }

        if (num < 1 || num > myDolgi.size()) {
            System.out.println("Неверный номер");
            return;
        }

        Dolg removeTarget = myDolgi.get(num - 1);
        dolgList.remove(removeTarget);

        System.out.println("Долг успешно удалён");
    }

    static void adminEntry() {
        while (true) {
            System.out.println("\nВведите 'login' для входа админа, 'reg' для регистрации admin или 'back' для comeback:");
            System.out.print("admin> ");
            String cmd = sc.nextLine();
            if (cmd.equalsIgnoreCase("login")) {
                loginAdmin();
                break;
            } else if (cmd.equalsIgnoreCase("reg")) {
                registerAdmin();
            } else if (cmd.equalsIgnoreCase("back")) {
                return;
            } else {
                System.out.println("Неверная команда (login/reg/back)");
            }
        }
    }

    static void registerAdmin() {
        System.out.print("Введите admin name: ");
        String name = sc.nextLine();
        System.out.print("Введите admin email: ");
        String email = sc.nextLine();
        System.out.print("Введите admin password: ");
        String password = sc.nextLine();

        for (Admin a : admins) {
            if (a.email.equals(email)) {
                System.out.println("Такой admin уже есть");
                return;
            }
        }
        admins.add(new Admin(name, email, password));
        System.out.println("Admin зарегистрирован");
    }

    static void loginAdmin() {
        System.out.print("Введите admin email: ");
        String email = sc.nextLine();
        System.out.print("Введите admin password: ");
        String password = sc.nextLine();

        for (Admin a : admins) {
            if (a.email.equals(email) && a.password.equals(password)) {
                currentAdmin = a;
                System.out.println("\nAdmin вход выполнен: " + a.name);
                adminMenu();
                return;
            }
        }
        System.out.println("Неверные данные admin");
    }

    static void adminMenu() {
        while (true) {
            System.out.println("\nМЕНЮ БОГА");
            System.out.println("1.Добавить долг пользователю");
            System.out.println("2.Показать всех пользователей");
            System.out.println("3.Показать все долги");
            System.out.println("4.Удалить долг у пользователя");
            System.out.println("5.Выйти из admin");
            System.out.print("Выбор: ");
            String choice = sc.nextLine();

            switch (choice) {
                case "1": adminAddDolg(); break;
                case "2": showUsers(); break;
                case "3": showAllDolgi(); break;
                case "4": adminDeleteDolg(); break;
                case "5": currentAdmin = null; return;
                default: System.out.println("Неверный выбор");
            }
        }
    }

    static void showUsers() {
        System.out.println("\n СПИСОК ПЕШОК");
        for (User u : users) {
            System.out.println(u.name + " | " + u.email);
        }
    }

    static void showAllDolgi() {
        System.out.println("\n ДОЛГИ ПЕШОК");
        for (Dolg d : dolgList) {
            System.out.println(d.userEmail + " | " + d.creditor + " | " + d.amount + " | " + d.dolgiDate.format(formatter));
        }
    }

    static void adminAddDolg() {
        System.out.print("Введите email пользователя: ");
        String userEmail = sc.nextLine();

        User target = null;
        for (User u : users) {
            if (u.email.equals(userEmail)) {
                target = u;
                break;
            }
        }

        if (target == null) {
            System.out.println("User не найден");
            return;
        }

        System.out.print("Введите имя кредитора: ");
        String creditor = sc.nextLine();
        System.out.print("Введите сумму: ");
        double amount = Double.parseDouble(sc.nextLine());
        System.out.print("Введите срок (dd-MM-yyyy): ");
        String dateStr = sc.nextLine();

        LocalDate date;
        try {
            date = LocalDate.parse(dateStr, formatter);
        } catch (Exception e) {
            System.out.println("Неверный формат даты");
            return;
        }

        dolgList.add(new Dolg(userEmail, creditor, amount, date));
        System.out.println("Админ успешно добавил долг пользователю: " + target.name);
    }

    static void adminDeleteDolg() {
        System.out.print("Введите email пользователя, у которого удалить долг: ");
        String userEmail = sc.nextLine();

        ArrayList<Dolg> userDolgi = new ArrayList<>();
        for (Dolg d : dolgList) {
            if (d.userEmail.equals(userEmail)) userDolgi.add(d);
        }

        if (userDolgi.isEmpty()) {
            System.out.println("У пользователя нет долгов или user не найден");
            return;
        }

        for (int i = 0; i < userDolgi.size(); i++) {
            Dolg d = userDolgi.get(i);
            System.out.println((i+1) + ". " + d.creditor + " | " + d.amount + " | " + d.dolgiDate.format(formatter));
        }

        System.out.print("Введите номер долга для удаления: ");
        int num;
        try {
            num = Integer.parseInt(sc.nextLine());
        } catch (Exception e) {
            System.out.println("Ошибка ввода");
            return;
        }

        if (num < 1 || num > userDolgi.size()) {
            System.out.println("Неверный номер");
            return;
        }

        Dolg toRemove = userDolgi.get(num - 1);
        dolgList.remove(toRemove);
        System.out.println("Долг удалён у пользователя");
    }
}
