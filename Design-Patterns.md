## Singleton 

Foi o utilizado singleton para obter apenas uma única instancia do banco de dados.
``` java 
public class DatabaseConnection {

    private static Connection connection;

    private DatabaseConnection() {
    }

    public static Connection getConnection() throws SQLException {
        if (connection == null || connection.isClosed()) {
            connection = DriverManager.getConnection(URL, USERNAME, PASSWORD);
        }
        return connection;
    }

```


## Factory 
O padrão Factory foi utilizado para criação de objetos da classe Book, fornecendo métodos que criam Books com diferentes conjuntos de dados.

``` java 
public class BookFactory {
    static public Book createBook(String title, String author, String isbn, String description, int availableCopies) {
        Book book = new Book();
        book.setTitle(title);
        book.setAuthor(author);
        book.setIsbn(isbn);
        book.setDescription(description);
        book.setAvailableCopies(availableCopies);
        return book;
    }

    static public Book createBookFromData(int Id, String title, String author, String isbn, String description,
            int availableCopies) {
        Book book = new Book();
        book.setId(Id);
        book.setTitle(title);
        book.setAuthor(author);
        book.setIsbn(isbn);
        book.setDescription(description);
        book.setAvailableCopies(availableCopies);
        return book;
    }
}


```


## Observer
O padrão Observer foi utilizado para notificar os ouvintes sobre mudanças de estado no objeto observado. 
``` java 

public class ChangeNotifier {
    public boolean hasError = false;
    public String errorMessage = null;
    public boolean isLoading = false;

    private List<Observer> observers = new ArrayList<>();

    public void addObserver(Observer observer) {
        observers.add(observer);
    }

    public void removeObserver(Observer observer) {
        observers.remove(observer);
    }

    public void notifyObservers() {
        List<Observer> observersCopy = new ArrayList<Observer>(this.observers);
        for (Observer observer : observersCopy) {
            observer.update();
        }
    }

    public void dispose() {
        observers.clear();
        hasError = false;
        errorMessage = null;
        isLoading = false;
    }
}

```


``` java 

public interface Observer {
    void update();
}

```