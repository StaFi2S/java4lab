# Исходный код ЛР 4

## `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>org.boat</groupId><artifactId>boat-rental-lab4</artifactId><version>1.0</version>
  <properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <lombok.version>1.18.48</lombok.version>
    <h2.version>2.3.232</h2.version>
    <javafx.version>21.0.2</javafx.version>
    <junit.version>5.13.4</junit.version>
  </properties>
  <dependencies>
    <dependency><groupId>org.projectlombok</groupId><artifactId>lombok</artifactId><version>${lombok.version}</version><scope>provided</scope></dependency>
    <dependency><groupId>com.h2database</groupId><artifactId>h2</artifactId><version>${h2.version}</version></dependency>
    <dependency><groupId>org.openjfx</groupId><artifactId>javafx-controls</artifactId><version>${javafx.version}</version></dependency>
    <dependency><groupId>org.openjfx</groupId><artifactId>javafx-fxml</artifactId><version>${javafx.version}</version></dependency>
    <dependency><groupId>org.junit.jupiter</groupId><artifactId>junit-jupiter</artifactId><version>${junit.version}</version><scope>test</scope></dependency>
  </dependencies>
  <build><plugins>
    <plugin><groupId>org.apache.maven.plugins</groupId><artifactId>maven-compiler-plugin</artifactId><version>3.13.0</version>
      <configuration><annotationProcessorPaths><path><groupId>org.projectlombok</groupId><artifactId>lombok</artifactId><version>${lombok.version}</version></path></annotationProcessorPaths></configuration>
    </plugin>
    <plugin><groupId>org.apache.maven.plugins</groupId><artifactId>maven-surefire-plugin</artifactId><version>3.5.3</version></plugin>
    <plugin><groupId>org.openjfx</groupId><artifactId>javafx-maven-plugin</artifactId><version>0.0.8</version>
      <configuration><mainClass>org.boat.rental.ui.BoatRentalApp</mainClass></configuration>
    </plugin>
    <plugin><groupId>org.codehaus.mojo</groupId><artifactId>exec-maven-plugin</artifactId><version>3.5.0</version>
      <configuration><mainClass>org.boat.rental.Main</mainClass></configuration>
    </plugin>
  </plugins></build>
</project>

```

## `src/main/java/org/boat/rental/Main.java`

```java
package org.boat.rental;

import org.boat.rental.billing.PierControl;
import org.boat.rental.model.*;
import org.boat.rental.repository.BoatRepository;
import org.boat.rental.service.EmailNotification;
import java.nio.file.Files;
import java.nio.file.Path;
import java.time.LocalDate;
import java.util.Locale;

public class Main {
    public static void main(String[] args) throws Exception {
        Path dir = Files.createTempDirectory("boat-rental-demo");
        String url = "jdbc:h2:" + dir.resolve("rental").toAbsolutePath();
        BoatRepository repository = new BoatRepository(url);
        repository.initDatabase();
        PierControl pier = new PierControl(new EmailNotification(), repository);
        Boat first = new IndividualBoat("Иван Петров",1000,"Single",10000);
        first.addVest(new LifeVest("Жилет",200,"XL"));
        first.addPromo(new PromoCode("RENT10",10,LocalDate.now().plusDays(30)));
        pier.registerBoat("ivan@example.com","+79990000001",first);
        Boat second = new CorporateBoat("Клуб Волна",1200,"Double",20000,2);
        second.addVest(new LifeVest("Жилет",200,"M"));
        pier.registerBoat("club@example.com","+79990000002",second);
        System.out.println("H2: сохранено заказов: " + pier.getRegisteredCount());
        System.out.printf(Locale.US,"Прогноз выручки: %.2f руб.%n",pier.calculateTotalRevenue());
        System.out.printf(Locale.US,"Оплата: %.2f руб.%n",pier.processPaymentByEmail("ivan@example.com"));
        PierControl reopened = new PierControl(new EmailNotification(),new BoatRepository(url));
        System.out.println("После повторного подключения: " + reopened.getRegisteredCount());
        System.out.println("Статус Ивана: " + (reopened.findBoatByEmail("ivan@example.com").paid() ? "Оплачено" : "Не оплачено"));
        System.out.printf(Locale.US,"Фактическая выручка: %.2f руб.%n",reopened.getPaidRevenue());
        try { reopened.processPaymentByEmail("missing@example.com"); }
        catch (Exception e) { System.out.println("Обработана ошибка: " + e.getMessage()); }
        System.out.println("Демонстрация завершена.");
        Files.deleteIfExists(dir.resolve("rental.mv.db")); Files.deleteIfExists(dir.resolve("rental.trace.db")); Files.deleteIfExists(dir);
    }
}

```

## `src/main/java/org/boat/rental/billing/PierControl.java`

```java
package org.boat.rental.billing;

import org.boat.rental.exception.*;
import org.boat.rental.model.*;
import org.boat.rental.repository.BoatRepository;
import org.boat.rental.service.NotificationService;
import java.util.List;
import java.util.Locale;

public class PierControl {
    private final BoatRepository repository;
    private final NotificationService notificationService;
    public PierControl(NotificationService notificationService, BoatRepository repository) {
        this.notificationService = java.util.Objects.requireNonNull(notificationService);
        this.repository = java.util.Objects.requireNonNull(repository);
    }
    private String normalize(String email) { return email == null ? "" : email.trim().toLowerCase(Locale.ROOT); }

    public void registerBoat(String email, String phone, Boat boat) throws DuplicateBoatException {
        email = normalize(email);
        if (!email.matches("[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}") || email.length() > 254)
            throw new InvalidEmailException("Некорректный Email: " + email);
        if (phone == null || !phone.trim().matches("\\+?[0-9 ()-]{7,25}") || phone.replaceAll("\\D","").length() < 7)
            throw new IllegalArgumentException("Введите корректный телефон.");
        if (boat == null) throw new InvalidBoatException("Не задан заказ.");
        repository.insert(new RentalOrder(email,phone.trim(),boat,false,0));
    }
    public RentalOrder findBoatByEmail(String email) throws BoatNotFoundException {
        RentalOrder order = repository.findByEmail(normalize(email));
        if (order == null) throw new BoatNotFoundException("Заказ для " + email + " не найден.");
        return order;
    }
    public double processPaymentByEmail(String email) throws BoatNotFoundException, PromoCodeExpiredException, InsufficientFundsException {
        RentalOrder order = findBoatByEmail(email);
        if (order.paid()) throw new AlreadyPaidException("Заказ уже оплачен.");
        Boat boat = order.boat();
        boat.validatePromos();
        double amount = boat.calculateFinalPrice();
        boat.debit(amount);
        repository.markPaid(order.email(),boat.getBalance(),amount);
        notificationService.sendNotification(String.format(Locale.US,"Чек: %.2f руб.",amount),order.email());
        return amount;
    }
    public List<RentalOrder> getAllOrders() { return repository.findAll(); }
    public int getRegisteredCount() { return getAllOrders().size(); }
    public double calculateTotalRevenue() { return getAllOrders().stream().mapToDouble(RentalOrder::finalPrice).sum(); }
    public double getPaidRevenue() { return getAllOrders().stream().mapToDouble(RentalOrder::paidAmount).sum(); }
    public List<RentalOrder> findVipClients(double minimum) { return getAllOrders().stream().filter(r -> r.finalPrice() > minimum).toList(); }
    public long countByTariff(String tariff) { return getAllOrders().stream().filter(r -> r.boat().getTariff().equals(tariff)).count(); }
}

```

## `src/main/java/org/boat/rental/exception/AlreadyPaidException.java`

```java
package org.boat.rental.exception;
public class AlreadyPaidException extends RuntimeException {
    public AlreadyPaidException(String message) { super(message); }
}

```

## `src/main/java/org/boat/rental/exception/BoatNotFoundException.java`

```java
package org.boat.rental.exception;

import lombok.experimental.StandardException;

@StandardException
public class BoatNotFoundException extends Exception {
}

```

## `src/main/java/org/boat/rental/exception/DataAccessException.java`

```java
package org.boat.rental.exception;
public class DataAccessException extends RuntimeException {
    public DataAccessException(String message, Throwable cause) { super(message, cause); }
}

```

## `src/main/java/org/boat/rental/exception/DuplicateBoatException.java`

```java
package org.boat.rental.exception;

import lombok.experimental.StandardException;

@StandardException
public class DuplicateBoatException extends Exception {
}

```

## `src/main/java/org/boat/rental/exception/InsufficientFundsException.java`

```java
package org.boat.rental.exception;

import lombok.experimental.StandardException;

@StandardException
public class InsufficientFundsException extends Exception {
}

```

## `src/main/java/org/boat/rental/exception/InvalidBoatException.java`

```java
package org.boat.rental.exception;

import lombok.experimental.StandardException;

@StandardException
public class InvalidBoatException extends RuntimeException {
}

```

## `src/main/java/org/boat/rental/exception/InvalidEmailException.java`

```java
package org.boat.rental.exception;

import lombok.experimental.StandardException;

@StandardException
public class InvalidEmailException extends RuntimeException {
}

```

## `src/main/java/org/boat/rental/exception/InvalidPromoCodeException.java`

```java
package org.boat.rental.exception;

import lombok.experimental.StandardException;

@StandardException
public class InvalidPromoCodeException extends RuntimeException {
}

```

## `src/main/java/org/boat/rental/exception/PromoCodeExpiredException.java`

```java
package org.boat.rental.exception;

import lombok.experimental.StandardException;

@StandardException
public class PromoCodeExpiredException extends Exception {
}

```

## `src/main/java/org/boat/rental/model/Boat.java`

```java
package org.boat.rental.model;

import org.boat.rental.exception.InvalidBoatException;
import org.boat.rental.exception.PromoCodeExpiredException;
import org.boat.rental.exception.InsufficientFundsException;
import java.util.ArrayList;
import java.util.List;
import lombok.Getter;
import lombok.AccessLevel;
import lombok.ToString;

@Getter
@ToString
public abstract class Boat {
    private final String ownerName;
    private final double basePrice;
    private final String tariff;
    private double balance;
    @Getter(AccessLevel.NONE)
    private final List<LifeVest> appliedVests = new ArrayList<>();
    @Getter(AccessLevel.NONE)
    private final List<PromoCode> appliedPromos = new ArrayList<>();

    protected Boat(String ownerName, double basePrice, String tariff, double balance) {
        if (ownerName == null || ownerName.isBlank() || !Double.isFinite(basePrice)
                || basePrice <= 0 || !Double.isFinite(balance) || balance < 0
                || tariff == null || !tariff.matches("Single|Double|Family")) {
            throw new InvalidBoatException("Некорректные данные заказа.");
        }
        this.ownerName = ownerName;
        this.basePrice = basePrice;
        this.tariff = tariff;
        this.balance = balance;
    }

    public List<LifeVest> getAppliedVests() { return List.copyOf(appliedVests); }
    public List<PromoCode> getAppliedPromos() { return List.copyOf(appliedPromos); }

    protected double getTariffFactor() {
        return switch (tariff) {
            case "Single" -> 1.0;
            case "Double" -> 1.5;
            case "Family" -> 2.0;
            default -> throw new InvalidBoatException("Неизвестный тариф.");
        };
    }

    public void addVest(LifeVest vest) {
        if (vest == null) {
            throw new IllegalArgumentException("Жилет не может быть null.");
        }
        appliedVests.add(vest);
    }

    public void addPromo(PromoCode promo) throws PromoCodeExpiredException {
        if (promo == null) {
            throw new IllegalArgumentException("Промокод не может быть null.");
        }
        promo.validate();
        appliedPromos.add(promo);
    }

    /** Восстановление ранее сохранённой скидки, в том числе истёкшей. */
    public void restorePromo(PromoCode promo) {
        if (promo == null) throw new IllegalArgumentException("Промокод не может быть null.");
        if (this instanceof CorporateBoat) throw new IllegalArgumentException("Промокоды для компании не применяются.");
        appliedPromos.add(promo);
    }

    public void validatePromos() throws PromoCodeExpiredException {
        for (PromoCode promo : appliedPromos) {
            promo.validate();
        }
    }

    public void debit(double amount) throws InsufficientFundsException {
        if (!Double.isFinite(amount) || amount < 0) {
            throw new IllegalArgumentException("Некорректная сумма.");
        }
        if (amount > balance) {
            throw new InsufficientFundsException("Недостаточно средств.");
        }
        balance -= amount;
    }

    public abstract double calculateFinalPrice();
}

```

## `src/main/java/org/boat/rental/model/CorporateBoat.java`

```java
package org.boat.rental.model;

import org.boat.rental.exception.InvalidBoatException;
import org.boat.rental.exception.InvalidPromoCodeException;
import org.boat.rental.exception.PromoCodeExpiredException;
import lombok.Getter;
import lombok.ToString;

@Getter
@ToString
public class CorporateBoat extends Boat {
    private final int activeBoatsCount;

    public CorporateBoat(String ownerName, double basePrice, String tariff,
                         double balance, int activeBoatsCount) {
        super(ownerName, basePrice, tariff, balance);
        if (activeBoatsCount < 1) {
            throw new InvalidBoatException("Количество лодок должно быть положительным.");
        }
        this.activeBoatsCount = activeBoatsCount;
    }

    @Override
    public void addPromo(PromoCode promo) throws PromoCodeExpiredException {
        if (promo == null) {
            throw new IllegalArgumentException("Промокод не может быть null.");
        }
        throw new InvalidPromoCodeException("Промокоды для компании не применяются.");
    }

    @Override
    public double calculateFinalPrice() {
        double price = getBasePrice() * getTariffFactor() * activeBoatsCount;
        for (LifeVest vest : getAppliedVests()) {
            price += vest.calculatePrice();
        }
        return price;
    }
}

```

## `src/main/java/org/boat/rental/model/IndividualBoat.java`

```java
package org.boat.rental.model;

import lombok.Builder;

public class IndividualBoat extends Boat {
    @Builder
    public IndividualBoat(String ownerName, double basePrice, String tariff, double balance) {
        super(ownerName, basePrice, tariff, balance);
    }

    @Override
    public double calculateFinalPrice() {
        double price = getBasePrice() * getTariffFactor();
        for (LifeVest vest : getAppliedVests()) {
            price += vest.calculatePrice();
        }
        for (PromoCode promo : getAppliedPromos()) {
            price = promo.apply(price);
        }
        return price;
    }
}

```

## `src/main/java/org/boat/rental/model/LifeVest.java`

```java
package org.boat.rental.model;

import lombok.Getter;
import lombok.ToString;

@Getter
@ToString
public class LifeVest {
    private final String name;
    private double price;
    private final String size;

    public LifeVest(String name, double price, String size) {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Название жилета пустое.");
        }
        if (size == null || !size.matches("S|M|L|XL")) {
            throw new IllegalArgumentException("Недопустимый размер жилета.");
        }
        this.name = name;
        this.size = size;
        setPrice(price);
    }

    public void setPrice(double price) {
        if (!Double.isFinite(price) || price < 0) {
            throw new IllegalArgumentException("Некорректная цена жилета.");
        }
        this.price = price;
    }

    public double calculatePrice() {
        return "XL".equals(size) ? price * 1.2 : price;
    }
}

```

## `src/main/java/org/boat/rental/model/PromoCode.java`

```java
package org.boat.rental.model;

import org.boat.rental.exception.InvalidPromoCodeException;
import org.boat.rental.exception.PromoCodeExpiredException;
import java.time.LocalDate;
import lombok.Getter;
import lombok.ToString;

@Getter
@ToString
public class PromoCode {
    private final String code;
    private final double discount;
    private final LocalDate expirationDate;

    public PromoCode(String code, double discount, LocalDate expirationDate) {
        if (code == null || !code.matches("[A-Za-z0-9_-]+")
                || !Double.isFinite(discount) || discount < 0 || discount > 100
                || expirationDate == null) {
            throw new InvalidPromoCodeException("Некорректный промокод.");
        }
        this.code = code;
        this.discount = discount;
        this.expirationDate = expirationDate;
    }

    public boolean isExpired() {
        return expirationDate.isBefore(LocalDate.now());
    }

    public void validate() throws PromoCodeExpiredException {
        if (isExpired()) {
            throw new PromoCodeExpiredException("Промокод " + code + " просрочен.");
        }
    }

    public double apply(double price) {
        return isExpired() ? price : price * (1 - discount / 100);
    }
}

```

## `src/main/java/org/boat/rental/model/RentalOrder.java`

```java
package org.boat.rental.model;

/** Сохранённая заявка: контакты, предметная модель и состояние оплаты. */
public record RentalOrder(String email, String phone, Boat boat,
                          boolean paid, double paidAmount) {
    public double finalPrice() { return boat.calculateFinalPrice(); }
    public String type() { return boat instanceof CorporateBoat ? "Корпоративный" : "Личный"; }
    public String options() {
        return boat.getAppliedVests().isEmpty() ? "—" :
                String.join(", ", boat.getAppliedVests().stream()
                        .map(v -> v.getName() + " " + v.getSize()).toList());
    }
}

```

## `src/main/java/org/boat/rental/repository/BoatRepository.java`

```java
package org.boat.rental.repository;

import org.boat.rental.exception.*;
import org.boat.rental.model.*;
import java.sql.*;
import java.util.ArrayList;
import java.util.List;

/** Только доступ к данным; формулы расчёта находятся в модели. */
public class BoatRepository {
    private final String url;
    public BoatRepository(String url) { this.url = url; }
    private Connection connect() throws SQLException { return DriverManager.getConnection(url, "sa", ""); }

    public void initDatabase() {
        try (Connection c = connect(); Statement s = c.createStatement()) {
            s.execute("""
                CREATE TABLE IF NOT EXISTS rental_orders (
                    email VARCHAR(254) PRIMARY KEY, phone VARCHAR(30) NOT NULL,
                    owner_name VARCHAR(200) NOT NULL, base_price DOUBLE PRECISION NOT NULL,
                    tariff VARCHAR(16) NOT NULL, balance DOUBLE PRECISION NOT NULL,
                    order_type VARCHAR(16) NOT NULL, boats_count INT NOT NULL,
                    paid BOOLEAN DEFAULT FALSE NOT NULL, paid_amount DOUBLE PRECISION DEFAULT 0 NOT NULL
                )""");
            s.execute("""
                CREATE TABLE IF NOT EXISTS vests (
                    email VARCHAR(254) NOT NULL REFERENCES rental_orders(email) ON DELETE CASCADE,
                    position INT NOT NULL, vest_name VARCHAR(100) NOT NULL,
                    price DOUBLE PRECISION NOT NULL, vest_size VARCHAR(4) NOT NULL,
                    PRIMARY KEY(email, position)
                )""");
            s.execute("""
                CREATE TABLE IF NOT EXISTS promos (
                    email VARCHAR(254) NOT NULL REFERENCES rental_orders(email) ON DELETE CASCADE,
                    position INT NOT NULL, promo_code VARCHAR(100) NOT NULL,
                    discount DOUBLE PRECISION NOT NULL, expires DATE NOT NULL,
                    PRIMARY KEY(email, position)
                )""");
        } catch (SQLException e) { throw failure("Не удалось создать таблицы H2.", e); }
    }

    public void insert(RentalOrder order) throws DuplicateBoatException {
        Boat b = order.boat();
        try (Connection c = connect()) {
            c.setAutoCommit(false);
            try (PreparedStatement p = c.prepareStatement("""
                INSERT INTO rental_orders(email,phone,owner_name,base_price,tariff,balance,order_type,boats_count)
                VALUES (?,?,?,?,?,?,?,?)""")) {
                p.setString(1, order.email()); p.setString(2, order.phone()); p.setString(3, b.getOwnerName());
                p.setDouble(4, b.getBasePrice()); p.setString(5, b.getTariff()); p.setDouble(6, b.getBalance());
                p.setString(7, b instanceof CorporateBoat ? "CORPORATE" : "USER");
                p.setInt(8, b instanceof CorporateBoat corp ? corp.getActiveBoatsCount() : 1);
                p.executeUpdate();
                try (PreparedStatement v = c.prepareStatement("INSERT INTO vests VALUES (?,?,?,?,?)");
                     PreparedStatement promo = c.prepareStatement("INSERT INTO promos VALUES (?,?,?,?,?)")) {
                    int i = 0;
                    for (LifeVest vest : b.getAppliedVests()) {
                        v.setString(1, order.email()); v.setInt(2, i++); v.setString(3, vest.getName());
                        v.setDouble(4, vest.getPrice()); v.setString(5, vest.getSize()); v.executeUpdate();
                    }
                    i = 0;
                    for (PromoCode code : b.getAppliedPromos()) {
                        promo.setString(1, order.email()); promo.setInt(2, i++); promo.setString(3, code.getCode());
                        promo.setDouble(4, code.getDiscount()); promo.setDate(5, Date.valueOf(code.getExpirationDate()));
                        promo.executeUpdate();
                    }
                }
                c.commit();
            } catch (SQLException e) {
                c.rollback();
                if ("23505".equals(e.getSQLState())) throw new DuplicateBoatException("Email уже зарегистрирован: " + order.email());
                throw e;
            }
        } catch (SQLException e) { throw failure("Не удалось зарегистрировать заказ.", e); }
    }

    public RentalOrder findByEmail(String email) {
        try (Connection c = connect(); PreparedStatement p = c.prepareStatement("SELECT * FROM rental_orders WHERE email=?")) {
            p.setString(1, email);
            try (ResultSet rs = p.executeQuery()) { return rs.next() ? map(c, rs) : null; }
        } catch (SQLException e) { throw failure("Не удалось найти заказ.", e); }
    }

    public List<RentalOrder> findAll() {
        try (Connection c = connect(); PreparedStatement p = c.prepareStatement("SELECT * FROM rental_orders ORDER BY email");
             ResultSet rs = p.executeQuery()) {
            List<RentalOrder> list = new ArrayList<>();
            while (rs.next()) list.add(map(c, rs));
            return list;
        } catch (SQLException e) { throw failure("Не удалось получить список заказов.", e); }
    }

    private RentalOrder map(Connection c, ResultSet rs) throws SQLException {
        String email = rs.getString("email"), name = rs.getString("owner_name"), tariff = rs.getString("tariff");
        double price = rs.getDouble("base_price"), balance = rs.getDouble("balance");
        Boat b = "CORPORATE".equals(rs.getString("order_type"))
                ? new CorporateBoat(name, price, tariff, balance, rs.getInt("boats_count"))
                : new IndividualBoat(name, price, tariff, balance);
        try (PreparedStatement p = c.prepareStatement("SELECT * FROM vests WHERE email=? ORDER BY position")) {
            p.setString(1,email);
            try (ResultSet rows = p.executeQuery()) {
                while (rows.next()) b.addVest(new LifeVest(rows.getString("vest_name"),rows.getDouble("price"),rows.getString("vest_size")));
            }
        }
        try (PreparedStatement p = c.prepareStatement("SELECT * FROM promos WHERE email=? ORDER BY position")) {
            p.setString(1,email);
            try (ResultSet rows = p.executeQuery()) {
                while (rows.next()) b.restorePromo(new PromoCode(rows.getString("promo_code"),rows.getDouble("discount"),rows.getDate("expires").toLocalDate()));
            }
        }
        return new RentalOrder(email, rs.getString("phone"), b, rs.getBoolean("paid"), rs.getDouble("paid_amount"));
    }

    public void markPaid(String email, double newBalance, double amount) {
        try (Connection c = connect(); PreparedStatement p = c.prepareStatement(
                "UPDATE rental_orders SET balance=?, paid=TRUE, paid_amount=? WHERE email=? AND paid=FALSE")) {
            p.setDouble(1,newBalance); p.setDouble(2,amount); p.setString(3,email);
            if (p.executeUpdate() != 1) throw new AlreadyPaidException("Заказ уже оплачен или отсутствует.");
        } catch (SQLException e) { throw failure("Не удалось сохранить оплату.", e); }
    }
    private DataAccessException failure(String message, SQLException e) { return new DataAccessException(message,e); }
}

```

## `src/main/java/org/boat/rental/service/EmailNotification.java`

```java
package org.boat.rental.service;

public class EmailNotification implements NotificationService {
    @Override
    public void sendNotification(String message, String recipient) {
        System.out.println("[EMAIL] " + recipient + ": " + message);
    }
}

```

## `src/main/java/org/boat/rental/service/NotificationService.java`

```java
package org.boat.rental.service;

public interface NotificationService {
    void sendNotification(String message, String recipient);
}

```

## `src/main/java/org/boat/rental/service/SmsNotification.java`

```java
package org.boat.rental.service;

public class SmsNotification implements NotificationService {
    @Override
    public void sendNotification(String message, String recipient) {
        System.out.println("[SMS] " + recipient + ": " + message);
    }
}

```

## `src/main/java/org/boat/rental/ui/BoatRentalApp.java`

```java
package org.boat.rental.ui;
import javafx.application.Application;
import javafx.fxml.FXMLLoader;
import javafx.scene.Scene;
import javafx.scene.control.Alert;
import javafx.stage.Stage;
import org.boat.rental.billing.PierControl;
import org.boat.rental.repository.BoatRepository;
import org.boat.rental.service.EmailNotification;
import java.nio.file.Files;
import java.nio.file.Path;

public class BoatRentalApp extends Application {
    private PierControl billing;
    private Exception initializationError;
    @Override public void init() {
        try {
            Files.createDirectories(Path.of("data"));
            BoatRepository repository = new BoatRepository("jdbc:h2:./data/boat_rental");
            repository.initDatabase();
            billing = new PierControl(new EmailNotification(), repository);
        } catch (Exception e) { initializationError = e; }
    }
    @Override public void start(Stage stage) throws Exception {
        if (initializationError != null) {
            Alert a = new Alert(Alert.AlertType.ERROR, "Ошибка открытия базы: " + initializationError.getMessage());
            a.showAndWait(); return;
        }
        FXMLLoader loader = new FXMLLoader(getClass().getResource("/view/main_view.fxml"));
        Scene scene = new Scene(loader.load(), 1150, 710);
        MainController controller = loader.getController(); controller.setBilling(billing);
        stage.setTitle("Прокат лодок и каяков — администратор");
        stage.setMinWidth(950); stage.setMinHeight(620);
        stage.setScene(scene); stage.show();
    }
    public static void main(String[] args) { launch(args); }
}

```

## `src/main/java/org/boat/rental/ui/MainController.java`

```java
package org.boat.rental.ui;

import javafx.beans.property.SimpleStringProperty;
import javafx.collections.FXCollections;
import javafx.collections.ObservableList;
import javafx.fxml.FXML;
import javafx.scene.control.*;
import org.boat.rental.billing.PierControl;
import org.boat.rental.exception.*;
import org.boat.rental.model.*;
import java.util.Locale;
import java.util.function.Function;

public class MainController {
    @FXML private TextField emailField, phoneField, ownerField, priceField, balanceField, countField;
    @FXML private ComboBox<String> typeBox, tariffBox;
    @FXML private CheckBox vestS, vestM, vestXL;
    @FXML private TableView<RentalOrder> orders;
    @FXML private TableColumn<RentalOrder,String> indexCol,emailCol,phoneCol,ownerCol,typeCol,tariffCol,priceCol,optionsCol,statusCol;
    @FXML private Label clientsLabel, revenueLabel, paidLabel;
    private final ObservableList<RentalOrder> data = FXCollections.observableArrayList();
    private PierControl billing;

    @FXML public void initialize() {
        typeBox.getItems().setAll("Личный","Корпоративный"); typeBox.setValue("Личный");
        tariffBox.getItems().setAll("Single","Double","Family"); tariffBox.setValue("Single");
        countField.disableProperty().bind(typeBox.valueProperty().isNotEqualTo("Корпоративный"));
        countField.setText("1"); balanceField.setText("10000");
        orders.setItems(data);
        indexCol.setCellFactory(col -> new TableCell<>() {
            @Override protected void updateItem(String item, boolean empty) {
                super.updateItem(item,empty); setText(empty ? null : String.valueOf(getIndex()+1));
            }
        });
        bind(emailCol,RentalOrder::email); bind(phoneCol,RentalOrder::phone);
        bind(ownerCol,r -> r.boat().getOwnerName()); bind(typeCol,RentalOrder::type);
        bind(tariffCol,r -> r.boat().getTariff()); bind(priceCol,r -> money(r.paid() ? r.paidAmount() : r.finalPrice()));
        bind(optionsCol,RentalOrder::options); bind(statusCol,r -> r.paid() ? "Оплачено" : "Не оплачено");
        statusCol.setCellFactory(col -> new TableCell<>() {
            @Override protected void updateItem(String item, boolean empty) {
                super.updateItem(item,empty); setText(empty ? null : item);
                setStyle(empty || item == null ? "" : ("Оплачено".equals(item)
                        ? "-fx-text-fill: #16704a; -fx-font-weight: bold;" : "-fx-text-fill: #a45b18;"));
            }
        });
    }
    private void bind(TableColumn<RentalOrder,String> column, Function<RentalOrder,String> value) {
        column.setCellValueFactory(c -> new SimpleStringProperty(value.apply(c.getValue())));
    }
    public void setBilling(PierControl billing) {
        this.billing=billing;
        try { refreshData(); } catch (DataAccessException e) { alert(Alert.AlertType.ERROR,"Ошибка базы",e.getMessage()); }
    }
    @FXML private void handleRegister() {
        try {
            double price = Double.parseDouble(priceField.getText().trim().replace(',','.'));
            double balance = Double.parseDouble(balanceField.getText().trim().replace(',','.'));
            String tariff=tariffBox.getValue(), name=ownerField.getText().trim();
            Boat boat = "Корпоративный".equals(typeBox.getValue())
                    ? new CorporateBoat(name,price,tariff,balance,Integer.parseInt(countField.getText().trim()))
                    : IndividualBoat.builder().ownerName(name).basePrice(price).tariff(tariff).balance(balance).build();
            if (vestS.isSelected()) boat.addVest(new LifeVest("Жилет",200,"S"));
            if (vestM.isSelected()) boat.addVest(new LifeVest("Жилет",200,"M"));
            if (vestXL.isSelected()) boat.addVest(new LifeVest("Жилет",200,"XL"));
            billing.registerBoat(emailField.getText(),phoneField.getText(),boat);
            clearForm(); refreshData();
        } catch (NumberFormatException e) { alert(Alert.AlertType.ERROR,"Ошибка ввода","Введите числа в поля цены, баланса и количества."); }
        catch (DuplicateBoatException | InvalidBoatException | InvalidEmailException | DataAccessException | IllegalArgumentException e) {
            alert(Alert.AlertType.ERROR,"Ошибка регистрации",e.getMessage());
        }
    }
    @FXML private void handlePay() {
        try {
            RentalOrder selected=orders.getSelectionModel().getSelectedItem();
            String email=selected == null ? emailField.getText() : selected.email();
            if (email == null || email.isBlank()) { alert(Alert.AlertType.WARNING,"Оплата","Выберите заказ или введите Email."); return; }
            double amount=billing.processPaymentByEmail(email);
            refreshData();
            alert(Alert.AlertType.INFORMATION,"Оплата проведена","Списано: "+money(amount)+" руб.\nУведомление сымитировано в консоли.");
        } catch (BoatNotFoundException | PromoCodeExpiredException | InsufficientFundsException |
                 AlreadyPaidException | DataAccessException | InvalidBoatException e) { alert(Alert.AlertType.ERROR,"Ошибка оплаты",e.getMessage()); }
    }
    @FXML private void handleRefresh() {
        try { refreshData(); } catch (DataAccessException e) { alert(Alert.AlertType.ERROR,"Ошибка базы",e.getMessage()); }
    }
    private void refreshData() {
        data.setAll(billing.getAllOrders());
        clientsLabel.setText("Клиентов: "+billing.getRegisteredCount());
        revenueLabel.setText("Прогноз: "+money(billing.calculateTotalRevenue())+" руб.");
        paidLabel.setText("Оплачено: "+money(billing.getPaidRevenue())+" руб.");
    }
    private void clearForm() {
        emailField.clear(); phoneField.clear(); ownerField.clear(); priceField.clear();
        balanceField.setText("10000"); countField.setText("1");
        vestS.setSelected(false); vestM.setSelected(false); vestXL.setSelected(false);
    }
    private static String money(double value) { return String.format(Locale.US,"%.2f",value); }
    private void alert(Alert.AlertType type,String title,String message) {
        Alert dialog=new Alert(type); dialog.setTitle(title); dialog.setHeaderText(null); dialog.setContentText(message);
        if (orders.getScene()!=null) dialog.initOwner(orders.getScene().getWindow());
        dialog.showAndWait();
    }
}

```

## `src/main/resources/view/main_view.fxml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?import javafx.geometry.Insets?>
<?import javafx.scene.control.*?>
<?import javafx.scene.layout.*?>
<VBox xmlns="http://javafx.com/javafx/21" xmlns:fx="http://javafx.com/fxml/1"
      fx:controller="org.boat.rental.ui.MainController" spacing="14" stylesheets="@style.css">
  <padding><Insets top="22" right="24" bottom="20" left="24"/></padding>
  <HBox alignment="CENTER_LEFT" spacing="20">
    <VBox spacing="4">
      <Label text="Прокат лодок и каяков" styleClass="heading"/>
      <Label text="Управление заказами" styleClass="muted"/>
    </VBox>
    <Region HBox.hgrow="ALWAYS"/>
    <Button text="Обновить" onAction="#handleRefresh"/>
    <Button text="Провести оплату" onAction="#handlePay" styleClass="primary"/>
  </HBox>
  <HBox spacing="12">
    <VBox styleClass="metric" HBox.hgrow="ALWAYS"><Label text="Активные заказы" styleClass="muted"/><Label fx:id="clientsLabel" text="Клиентов: 0" styleClass="value"/></VBox>
    <VBox styleClass="metric" HBox.hgrow="ALWAYS"><Label text="Стоимость всех заказов" styleClass="muted"/><Label fx:id="revenueLabel" text="Прогноз: 0.00 руб." styleClass="value"/></VBox>
    <VBox styleClass="metric" HBox.hgrow="ALWAYS"><Label text="Фактические поступления" styleClass="muted"/><Label fx:id="paidLabel" text="Оплачено: 0.00 руб." styleClass="value"/></VBox>
  </HBox>
  <TableView fx:id="orders" VBox.vgrow="ALWAYS">
    <columns>
      <TableColumn fx:id="indexCol" text="№" prefWidth="35"/>
      <TableColumn fx:id="emailCol" text="Email" prefWidth="178"/>
      <TableColumn fx:id="phoneCol" text="Телефон" prefWidth="125"/>
      <TableColumn fx:id="ownerCol" text="Владелец" prefWidth="145"/>
      <TableColumn fx:id="typeCol" text="Тип" prefWidth="125"/>
      <TableColumn fx:id="tariffCol" text="Тариф" prefWidth="75"/>
      <TableColumn fx:id="priceCol" text="Итого, руб." prefWidth="95"/>
      <TableColumn fx:id="optionsCol" text="Опции" prefWidth="165"/>
      <TableColumn fx:id="statusCol" text="Статус" prefWidth="110"/>
    </columns>
    <placeholder><Label text="Пока нет заказов. Зарегистрируйте первого клиента."/></placeholder>
  </TableView>
  <VBox spacing="10" styleClass="form">
    <Label text="Новый заказ" styleClass="section-title"/>
    <GridPane hgap="12" vgap="8">
      <columnConstraints>
        <ColumnConstraints percentWidth="25"/><ColumnConstraints percentWidth="25"/><ColumnConstraints percentWidth="25"/><ColumnConstraints percentWidth="25"/>
      </columnConstraints>
      <VBox spacing="4" GridPane.columnIndex="0"><Label text="Email"/><TextField fx:id="emailField" promptText="client@example.com"/></VBox>
      <VBox spacing="4" GridPane.columnIndex="1"><Label text="Телефон"/><TextField fx:id="phoneField" promptText="+7 999 000 00 00"/></VBox>
      <VBox spacing="4" GridPane.columnIndex="2"><Label text="Имя / организация"/><TextField fx:id="ownerField" promptText="Имя владельца"/></VBox>
      <VBox spacing="4" GridPane.columnIndex="3"><Label text="Базовая цена, руб."/><TextField fx:id="priceField" promptText="1000"/></VBox>
      <VBox spacing="4" GridPane.rowIndex="1" GridPane.columnIndex="0"><Label text="Тип заказа"/><ComboBox fx:id="typeBox" maxWidth="Infinity"/></VBox>
      <VBox spacing="4" GridPane.rowIndex="1" GridPane.columnIndex="1"><Label text="Тариф"/><ComboBox fx:id="tariffBox" maxWidth="Infinity"/></VBox>
      <VBox spacing="4" GridPane.rowIndex="1" GridPane.columnIndex="2"><Label text="Количество лодок"/><TextField fx:id="countField"/></VBox>
      <VBox spacing="4" GridPane.rowIndex="1" GridPane.columnIndex="3"><Label text="Баланс, руб."/><TextField fx:id="balanceField"/></VBox>
    </GridPane>
    <HBox spacing="16" alignment="CENTER_LEFT">
      <Label text="Жилеты:"/>
      <CheckBox fx:id="vestS" text="S (+200 руб.)"/>
      <CheckBox fx:id="vestM" text="M (+200 руб.)"/>
      <CheckBox fx:id="vestXL" text="XL (+240 руб.)"/>
      <Region HBox.hgrow="ALWAYS"/>
      <Button text="Зарегистрировать" onAction="#handleRegister" styleClass="primary"/>
    </HBox>
  </VBox>
</VBox>

```

## `src/main/resources/view/style.css`

```css
.root { -fx-font-family: "DejaVu Sans"; -fx-font-size: 13px; -fx-background-color: #f1f5f8; -fx-text-fill: #21323c; }
.label { -fx-text-fill: #21323c; }
.heading { -fx-font-size: 25px; -fx-font-weight: bold; }
.section-title { -fx-font-size: 17px; -fx-font-weight: bold; }
.muted { -fx-text-fill: #586d78; -fx-font-size: 12px; }
.metric { -fx-padding: 12 16; -fx-background-color: white; -fx-background-radius: 8; -fx-border-color: #dce5ec; -fx-border-radius: 8; -fx-spacing: 6; }
.value { -fx-font-size: 18px; -fx-font-weight: bold; }
.form { -fx-padding: 15; -fx-background-color: white; -fx-background-radius: 8; -fx-border-color: #dce5ec; -fx-border-radius: 8; }
.button { -fx-background-color: #e1e9ee; -fx-background-radius: 5; -fx-padding: 9 15; -fx-cursor: hand; -fx-text-fill: #21323c; }
.button.primary { -fx-background-color: #12726e; -fx-text-fill: white; -fx-font-weight: bold; }
.table-view { -fx-background-color: white; -fx-border-color: #dce5ec; -fx-border-radius: 6; }
.table-view .column-header { -fx-background-color: #e6edf2; -fx-pref-height: 36; }
.table-row-cell { -fx-cell-size: 33; }
.text-field, .combo-box { -fx-pref-height: 32; }

```

## `src/test/java/org/boat/rental/RepositoryTest.java`

```java
package org.boat.rental;
import org.boat.rental.billing.PierControl;
import org.boat.rental.exception.*;
import org.boat.rental.model.*;
import org.boat.rental.repository.BoatRepository;
import org.junit.jupiter.api.*;
import org.junit.jupiter.api.io.TempDir;
import java.nio.file.Path;
import java.time.LocalDate;
import static org.junit.jupiter.api.Assertions.*;

class RepositoryTest {
    @TempDir Path temp;
    private PierControl pier;
    private String url;
    @BeforeEach void setup() {
        url="jdbc:h2:"+temp.resolve("test").toAbsolutePath();
        BoatRepository r=new BoatRepository(url); r.initDatabase();
        pier=new PierControl((message,recipient)->{},r);
    }
    private Boat boat(double balance) { return new IndividualBoat("Иван",1000,"Double",balance); }
    private void register(String email, Boat boat) throws Exception { pier.registerBoat(email,"+79990000001",boat); }
    @Test void persistsOrderAndOptions() throws Exception {
        Boat b=boat(10000); b.addVest(new LifeVest("Жилет",200,"XL")); b.addPromo(new PromoCode("SAVE10",10,LocalDate.now().plusDays(1)));
        register("IVAN@example.com",b);
        PierControl next=new PierControl((m,r)->{},new BoatRepository(url));
        RentalOrder order=next.findBoatByEmail("ivan@example.com");
        assertEquals(1566,order.finalPrice(),0.001); assertEquals(1,order.boat().getAppliedVests().size());
        assertEquals(1,order.boat().getAppliedPromos().size()); assertEquals("+79990000001",order.phone());
    }
    @Test void corporateCalculation() throws Exception {
        Boat b=new CorporateBoat("Клуб",1200,"Double",10000,2); b.addVest(new LifeVest("Жилет",200,"M"));
        register("club@example.com",b); assertEquals(3800,pier.calculateTotalRevenue(),0.001);
    }
    @Test void rejectsDuplicate() throws Exception {
        register("a@example.com",boat(10000)); assertThrows(DuplicateBoatException.class,()->register("A@example.com",boat(10000)));
        assertEquals(1,pier.getRegisteredCount());
    }
    @Test void rejectsBadEmail() { assertThrows(InvalidEmailException.class,()->register("bad",boat(10000))); }
    @Test void rejectsBadPhone() { assertThrows(IllegalArgumentException.class,()->pier.registerBoat("a@example.com","123",boat(10000))); }
    @Test void rejectsBadPrice() { assertThrows(InvalidBoatException.class,()->new IndividualBoat("Иван",-100,"Single",10000)); }
    @Test void paymentPersistsAndCannotRepeat() throws Exception {
        register("a@example.com",boat(10000)); assertEquals(1500,pier.processPaymentByEmail("a@example.com"),0.001);
        PierControl next=new PierControl((m,r)->{},new BoatRepository(url));
        RentalOrder r=next.findBoatByEmail("a@example.com");
        assertTrue(r.paid()); assertEquals(8500,r.boat().getBalance(),0.001); assertEquals(1500,next.getPaidRevenue(),0.001);
        assertThrows(AlreadyPaidException.class,()->next.processPaymentByEmail("a@example.com"));
    }
    @Test void insufficientBalanceUnchanged() throws Exception {
        register("a@example.com",boat(100)); assertThrows(InsufficientFundsException.class,()->pier.processPaymentByEmail("a@example.com"));
        assertFalse(pier.findBoatByEmail("a@example.com").paid()); assertEquals(100,pier.findBoatByEmail("a@example.com").boat().getBalance());
    }
    @Test void missingOrder() { assertThrows(BoatNotFoundException.class,()->pier.findBoatByEmail("none@example.com")); }
    @Test void expiredPromoSurvivesLoadAndRefusesPayment() throws Exception {
        Boat b=boat(10000); b.restorePromo(new PromoCode("OLD",10,LocalDate.now().minusDays(1)));
        register("a@example.com",b); assertEquals(1500,pier.calculateTotalRevenue(),0.001);
        assertThrows(PromoCodeExpiredException.class,()->pier.processPaymentByEmail("a@example.com"));
    }
    @Test void streamAnalytics() throws Exception {
        register("a@example.com",boat(10000)); register("b@example.com",new CorporateBoat("Клуб",1600,"Family",10000,2));
        assertEquals(7900,pier.calculateTotalRevenue(),0.001); assertEquals(1,pier.findVipClients(3000).size()); assertEquals(1,pier.countByTariff("Family"));
    }
}

```

