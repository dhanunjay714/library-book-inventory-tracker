import java.sql.*;
import java.time.LocalDate;
import java.util.Scanner;

// Encapsulated Book Model
class Book {
    private int id;
    private String title;
    private String author;
    private int availableCopies;

    public Book(int id, String title, String author, int availableCopies) {
        this.id = id;
        this.title = title;
        this.author = author;
        this.availableCopies = availableCopies;
    }

    public int getId() { return id; }
    public String getTitle() { return title; }
    public String getAuthor() { return author; }
    public int getAvailableCopies() { return availableCopies; }
}

public class LibraryApp {
    private static final String URL = "jdbc:mysql://localhost:3306/library_db";
    private static final String USER = "root";
    private static final String PASS = "your_password";

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        while (true) {
            System.out.println("\n=== Library Book Inventory & Issue Tracker ===");
            System.out.println("1. Add New Book");
            System.out.println("2. View All Books");
            System.out.println("3. Issue a Book");
            System.out.println("4. View Overdue Books");
            System.out.println("5. Exit");
            System.out.print("Choose an option: ");

            int choice = scanner.nextInt();
            scanner.nextLine(); // consume newline

            switch (choice) {
                case 1 -> addBook(scanner);
                case 2 -> viewBooks();
                case 3 -> issueBook(scanner);
                case 4 -> viewOverdueBooks();
                case 5 -> {
                    System.out.println("Exiting...");
                    return;
                }
                default -> System.out.println("Invalid choice. Try again.");
            }
        }
    }

    private static void addBook(Scanner scanner) {
        System.out.print("Enter book title: ");
        String title = scanner.nextLine();
        System.out.print("Enter author name: ");
        String author = scanner.nextLine();
        System.out.print("Enter number of copies: ");
        int copies = scanner.nextInt();

        String sql = "INSERT INTO books (title, author, available_copies) VALUES (?, ?, ?)";
        try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
             PreparedStatement stmt = conn.prepareStatement(sql)) {
            stmt.setString(1, title);
            stmt.setString(2, author);
            stmt.setInt(3, copies);
            stmt.executeUpdate();
            System.out.println("Book added successfully!");
        } catch (SQLException e) {
            System.out.println("Database error: " + e.getMessage());
        }
    }

    private static void viewBooks() {
        String sql = "SELECT * FROM books";
        try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {
            System.out.println("\nID | Title | Author | Available Copies");
            while (rs.next()) {
                Book b = new Book(
                    rs.getInt("book_id"),
                    rs.getString("title"),
                    rs.getString("author"),
                    rs.getInt("available_copies")
                );
                System.out.printf("%d | %s | %s | %d%n",
                    b.getId(), b.getTitle(), b.getAuthor(), b.getAvailableCopies());
            }
        } catch (SQLException e) {
            System.out.println("Database error: " + e.getMessage());
        }
    }

    private static void issueBook(Scanner scanner) {
        System.out.print("Enter Book ID: ");
        int bookId = scanner.nextInt();
        System.out.print("Enter Member ID: ");
        int memberId = scanner.nextInt();

        String checkSql = "SELECT available_copies FROM books WHERE book_id = ?";
        String insertIssue = "INSERT INTO issue_records (book_id, member_id, issue_date, due_date) VALUES (?, ?, ?, ?)";
        String updateCopies = "UPDATE books SET available_copies = available_copies - 1 WHERE book_id = ?";

        try (Connection conn = DriverManager.getConnection(URL, USER, PASS)) {
            conn.setAutoCommit(false);
            try (PreparedStatement checkStmt = conn.prepareStatement(checkSql)) {
                checkStmt.setInt(1, bookId);
                ResultSet rs = checkStmt.executeQuery();
                if (rs.next() && rs.getInt("available_copies") > 0) {
                    try (PreparedStatement issueStmt = conn.prepareStatement(insertIssue);
                         PreparedStatement updateStmt = conn.prepareStatement(updateCopies)) {
                        LocalDate today = LocalDate.now();
                        issueStmt.setInt(1, bookId);
                        issueStmt.setInt(2, memberId);
                        issueStmt.setDate(3, Date.valueOf(today));
                        issueStmt.setDate(4, Date.valueOf(today.plusDays(14)));
                        issueStmt.executeUpdate();

                        updateStmt.setInt(1, bookId);
                        updateStmt.executeUpdate();
                        conn.commit();
                        System.out.println("Book issued! Due date: " + today.plusDays(14));
                    }
                } else {
                    System.out.println("Book unavailable or invalid ID.");
                }
            }
        } catch (SQLException e) {
            System.out.println("Transaction failed: " + e.getMessage());
        }
    }

    private static void viewOverdueBooks() {
        String sql = """
            SELECT i.issue_id, b.title, m.full_name, i.due_date
            FROM issue_records i
            JOIN books b ON i.book_id = b.book_id
            JOIN members m ON i.member_id = m.member_id
            WHERE i.return_date IS NULL AND i.due_date < CURDATE()
        """;
        try (Connection conn = DriverManager.getConnection(URL, USER, PASS);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {
            System.out.println("\n--- Overdue Entries ---");
            while (rs.next()) {
                System.out.printf("Issue #%d | %s | Borrower: %s | Due: %s%n",
                    rs.getInt("issue_id"), rs.getString("title"),
                    rs.getString("full_name"), rs.getDate("due_date"));
            }
        } catch (SQLException e) {
            System.out.println("Database error: " + e.getMessage());
        }
    }
}
