# assignment-4
import java.io.*;
import java.util.Scanner;

public class Persistent {

    static final int MAX = 100;
    static String[] records = new String[MAX];
    static int count = 0;
    static final String FILE_NAME = "records.txt";

    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args) {
        loadFromFile();

        int choice;
        do {
            System.out.println("\n===== MENU =====");
            System.out.println("1. Add Record");
            System.out.println("2. View Records");
            System.out.println("3. Update Record");
            System.out.println("4. Delete Record");
            System.out.println("5. Exit");
            System.out.print("Choose: ");

            choice = sc.nextInt();
            sc.nextLine();

            switch (choice) {
                case 1:
                    addRecord();
                    break;
                case 2:
                    viewRecords();
                    break;
                case 3:
                    updateRecord();
                    break;
                case 4:
                    deleteRecord();
                    break;
                case 5:
                    System.out.println("Exiting...");
                    break;
                default:
                    System.out.println("Invalid choice.");
            }

        } while (choice != 5);
    }

    static void loadFromFile() {
        File file = new File(FILE_NAME);

        try {
            if (!file.exists()) {
                file.createNewFile();
                System.out.println("File created.");
            }

            BufferedReader br = new BufferedReader(new FileReader(file));
            String line;

            while ((line = br.readLine()) != null) {
                records[count] = line;
                count++;
            }

            br.close();

            System.out.println("Loaded records successfully.");

        } catch (IOException e) {
            System.out.println("Error loading file: " + e.getMessage());
        }
    }

    static void saveToFile() {
        try {
            BufferedWriter bw = new BufferedWriter(new FileWriter(FILE_NAME));

            for (int i = 0; i < count; i++) {
                bw.write(records[i]);
                bw.newLine();
            }

            bw.close();

        } catch (IOException e) {
            System.out.println("Error saving file: " + e.getMessage());
        }
    }

    static void addRecord() {
        if (count >= MAX) {
            System.out.println("Array full.");
            return;
        }

        System.out.print("Enter record: ");
        String record = sc.nextLine();

        records[count] = record;
        count++;

        saveToFile();

        System.out.println("Record added.");
    }

    static void viewRecords() {
        if (count == 0) {
            System.out.println("No records found.");
            return;
        }

        System.out.println("\nRecords:");
        for (int i = 0; i < count; i++) {
            System.out.println(i + ": " + records[i]);
        }
    }


    static void updateRecord() {
        viewRecords();

        if (count == 0) return;

        System.out.print("Enter index to update: ");
        int index = sc.nextInt();
        sc.nextLine();

        if (index < 0 || index >= count) {
            System.out.println("Invalid index.");
            return;
        }

        System.out.print("Enter new value: ");
        records[index] = sc.nextLine();

        saveToFile();

        System.out.println("Record updated.");
    }
 
    static void deleteRecord() {
        viewRecords();

        if (count == 0) return;

        System.out.print("Enter index to delete: ");
        int index = sc.nextInt();

        if (index < 0 || index >= count) {
            System.out.println("Invalid index.");
            return;
        }

        for (int i = index; i < count - 1; i++) {
            records[i] = records[i + 1];
        }

        count--;

        saveToFile();

        System.out.println("Record deleted.");
    }
}
