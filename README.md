import java.util.Scanner;

class Student {
    int roll;
    String name;
    int age;

    void input(Scanner sc) {
        System.out.print("Enter Roll No: ");
        roll = sc.nextInt();
        sc.nextLine(); // consume newline
        System.out.print("Enter Name: ");
        name = sc.nextLine();
        System.out.print("Enter Age: ");
        age = sc.nextInt();
    }

    void display() {
        System.out.println("Roll: " + roll + ", Name: " + name + ", Age: " + age);
    }
}

public class StudentManagementSystem {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Student[] students = new Student[50]; // max 50 students
        int count = 0;
        int choice;

        do {
            System.out.println("\n--- Student Management System ---");
            System.out.println("1. Add Student");
            System.out.println("2. Show Students");
            System.out.println("3. Delete Student");
            System.out.println("4. Exit");
            System.out.print("Enter your choice: ");
            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    students[count] = new Student();
                    students[count].input(sc);
                    count++;
                    System.out.println("Student added successfully!");
                    break;

                case 2:
                    if (count == 0) {
                        System.out.println("No students available!");
                    } else {
                        System.out.println("\nList of Students:");
                        for (int i = 0; i < count; i++) {
                            students[i].display();
                        }
                    }
                    break;

                case 3:
                    System.out.print("Enter Roll No to delete: ");
                    int r = sc.nextInt();
                    boolean deleted = false;
                    for (int i = 0; i < count; i++) {
                        if (students[i].roll == r) {
                            for (int j = i; j < count - 1; j++) {
                                students[j] = students[j + 1]; // shift left
                            }
                            count--;
                            deleted = true;
                            System.out.println("Student deleted successfully!");
                            break;
                        }
                    }
                    if (!deleted) {
                        System.out.println("Student not found!");
                    }
                    break;

                case 4:
                    System.out.println("Exiting program...");
                    break;

                default:
                    System.out.println("Invalid choice! Try again.");
            }
        } while (choice != 4);

        sc.close();
    }
}
