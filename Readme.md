# IRCTC Train Booking System (Java CLI)

A console-based railway ticket booking application built in Java and Gradle. It simulates core IRCTC features including user authentication with BCrypt password hashing, train route searching, seat matrix visualization, and ticket management backed by local JSON storage.

---

## Features

* **User Authentication:** Sign up and log in with secure password hashing via `jBCrypt`.
* **Train Search:** Search available trains between source and destination stations along with station arrival/departure times.
* **Interactive Seat Booking:** View real-time 2D seat availability (`0` for available, `1` for booked) and reserve seats by row and column.
* **Booking Management:** View booked tickets and cancel existing reservations.
* **Local JSON Persistence:** Reads and writes user and train records directly to local JSON files using Jackson `ObjectMapper`.

---

## Tech Stack

* **Language:** Java (JDK 17+)
* **Build Tool:** Gradle
* **Libraries & Dependencies:**
  * `com.fasterxml.jackson.core:jackson-databind` — JSON serialization and deserialization
  * `org.mindrot:jbcrypt` (`0.4`) — Password hashing and verification

---

## Project Structure

```text
IRCTC/
├── build.gradle
├── settings.gradle
└── src/
    └── main/
        └── java/
            └── ticket/
                └── booking/
                    ├── App.java                     # Main CLI menu and application entry point
                    ├── entities/
                    │   ├── User.java                # User model (credentials & booked tickets)
                    │   ├── Train.java               # Train model (stations, schedule & seat matrix)
                    │   └── Ticket.java              # Ticket model (booking metadata)
                    ├── services/
                    │   ├── UserBookingService.java  # User auth, booking & cancellation logic
                    │   └── TrainService.java        # Train search & seat update logic
                    ├── util/
                    │   └── UserServiceUtil.java     # BCrypt password hashing utilities
                    └── localdb/
                        ├── users.json               # Persistent user database
                        └── trains.json              # Persistent train & seat database
```

---

## Prerequisites

* **Java Development Kit (JDK):** Version 17 or higher
* **Gradle:** Installed locally or via the included Gradle Wrapper (`./gradlew`)

---

## Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd IRCTC
   ```

2. **Verify local JSON database files:**
   Ensure `users.json` and `trains.json` exist in `src/main/java/ticket/booking/localdb/`.
   * If starting fresh, initialize `users.json` with an empty array (`[]`).
   * Ensure the file paths in `UserBookingService.java` and `TrainService.java` match your local project path (e.g., `src/main/java/ticket/booking/localdb/users.json`).

3. **Build the project:**
   ```bash
   ./gradlew build
   ```

4. **Run the application:**
   ```bash
   ./gradlew run
   ```
   *(Or run `App.main()` directly from IntelliJ IDEA / Eclipse.)*

---

## Usage

Once the application starts, follow the interactive terminal prompts:

```text
Running Train Booking System
Choose option
1. Sign up
2. Login
3. Fetch Bookings
4. Search Trains
5. Book a Seat
6. Cancel my Booking
7. Exit the App
```

### Typical Workflow

1. Choose **Option 1** to create a new account.
2. Choose **Option 2** to log in with your username and password.
3. Choose **Option 4**, enter your source and destination stations, and select a train number from the list.
4. Choose **Option 5**, inspect the seat grid, and enter the desired row and column index to book your seat.
5. Choose **Option 3** to view your confirmed tickets or **Option 6** to cancel a booking.

---

## Troubleshooting

* **`UnrecognizedPropertyException` on startup:** Ensure `User.java`, `Train.java`, and `Ticket.java` include `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)` and `@JsonIgnoreProperties(ignoreUnknown = true)` so Jackson maps snake_case JSON keys (`hashed_password`, `user_id`, etc.) properly.
* **`FileNotFoundException`:** Update `USER_FILE_PATH` in `UserBookingService.java` and `TRAIN_FILE_PATH` in `TrainService.java` to relative paths (`src/main/java/ticket/booking/localdb/...`) if moving the project across machines.
