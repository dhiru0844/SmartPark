# SmartPark

SmartPark is a Java web application for reserving parking by the hour. A driver can see which hours are available for a particular space, compare the price for today with the price for a future date, and review their bookings. A separate admin dashboard handles slot availability, vehicle check-in, checkout, and booking history.

![SmartPark home page](Screenshots/1.jpeg)

## Booking a parking slot

1. Register through the signup page, then sign in to the user dashboard.
2. Choose a two-wheeler or four-wheeler slot and a booking date. The hourly grid shows the availability of that specific slot on that date.
3. Select a start and end hour. The price preview includes the parking charge and any advance-booking charges.
4. Complete the simulated payment and submit the booking. The server checks whether the slot is blocked and whether the requested interval overlaps an existing reservation.
5. Open the dashboard to review the reservation. A future start time creates an **Upcoming** booking. A booking that has already started is recorded as **Active**.

The payment screen is a demonstration. The booking handler records a successful booking with payment status `Confirmed` locally. It does not contact a payment gateway or verify a bank transaction.

![SmartPark screenshot 2](Screenshots/2.jpeg)

## Slots and pricing

The setup script creates 20 parking spaces. Slots 1–10 serve two-wheelers and slots 11–20 serve four-wheelers. The first hour has a base price. Each additional hour adds a smaller fixed charge. The price preview adds a deposit and booking fee when the selected date is later than today.

| Vehicle | First hour | Each additional hour | Future-date deposit | Future-date booking fee |
| --- | ---: | ---: | ---: | ---: |
| Two-wheeler | ₹30 | ₹5 | ₹60 | ₹30 |
| Four-wheeler | ₹50 | ₹10 | ₹100 | ₹20 |

For example, three hours for a four-wheeler costs **₹70 today** (₹50 + 2 × ₹10). The same reservation for a future date totals **₹190** (₹70 parking + ₹100 deposit + ₹20 booking fee).

![SmartPark screenshot 3](Screenshots/3.jpeg)

## Admin dashboard

| Task | What the administrator can do |
| --- | --- |
| Monitor occupancy | View available, occupied, blocked, checked-in, active, and upcoming counts. |
| Manage slots | Block a space, reopen a blocked space, or release a space manually. |
| Manage arrivals and departures | Check in a vehicle and record its checkout time. |
| Review bookings | Filter records by timing or status, including today's bookings, upcoming reservations, and completed visits. |
| Review users | View registered users and their booking statistics. |

## How the application works

HTML and JSP pages provide the user and admin interfaces. JavaScript requests availability and prices from `BookSlotServlet` when the driver changes the booking details. Java servlets handle form submissions and use JDBC to read and write MySQL records. User and admin sign-ins establish separate session attributes.

| Project path | Purpose |
| --- | --- |
| `pom.xml` | Maven dependencies, Java 17 target, WAR packaging, and Jetty configuration |
| `src/main/java/com/parking/` | Servlets for signup, login, logout, booking, and admin actions, plus the JDBC connection helper |
| `src/main/resources/db_setup.sql` | Creates the database and tables, seeds parking slots, and applies the included schema updates |
| `src/main/resources/db.properties.example` | Template for local MySQL connection settings |
| `src/main/webapp/parking.jsp` | Driver dashboard, time-slot selection, booking, and history |
| `src/main/webapp/admin.jsp` | Admin dashboard, booking filters, and slot controls |
| `src/main/webapp/WEB-INF/web.xml` | Maps servlet URLs to Java classes |
| `src/main/webapp/css/` and `images/` under the webapp directory | Stylesheets and visual assets |

### Database

| Table | What it stores |
| --- | --- |
| `users` | Registered drivers, including their name, email, and password hash |
| `parking_slots` | Each space's identifier, vehicle type, operational status, and linked user when applicable |
| `booking_history` | User and slot IDs, reserved interval, charges, payment and booking status, and actual check-in and checkout times |

The reserved start and end times describe the time a driver booked. The check-in and checkout timestamps record what happened during the visit. Keeping both lets the admin distinguish an upcoming reservation from a vehicle that has arrived.

## Run locally on Windows

Install **JDK 17**, **Apache Maven** (3.9 or newer recommended), and **MySQL Server 8**. Open PowerShell in the project folder containing `pom.xml`. Run `mvn -version` and check that Maven reports Java 17.

### 1. Initialize MySQL

Start MySQL Server. In MySQL Workbench, open `src/main/resources/db_setup.sql` and execute the entire script. It creates the `parkingdb` database. To verify the initial parking inventory, run this query in Workbench.

```sql
SELECT vehicle_type, COUNT(*) AS slots
FROM parkingdb.parking_slots
GROUP BY vehicle_type;
```

On a fresh database, the query returns two rows, one for each vehicle type, with a count of 10 in each.

### 2. Configure the connection

From the project folder, create your local settings file.

```powershell
Copy-Item src/main/resources/db.properties.example src/main/resources/db.properties
```

Open the copy and set `db.user` and `db.password` to your MySQL credentials. The template points to `parkingdb` on `localhost:3306`. Edit `db.url` if your server uses another host or port. The supplied `.gitignore` excludes the local settings file. The app also accepts `DB_URL`, `DB_USER`, and `DB_PASSWORD` as overrides.

### 3. Start SmartPark

For admin access, set the following variables in PowerShell before launching Jetty. Replace both example values with your own. Driver signup and login work independently of these admin settings.

```powershell
$env:SMARTPARK_ADMIN_USERNAME = "your-admin-username"
$env:SMARTPARK_ADMIN_PASSWORD = "your-own-admin-password"
mvn jetty:run
```

Open [SmartPark on localhost](http://localhost:8080/SmartPark/). Keep the terminal open while using the application. Press **Ctrl+C** there to stop Jetty.

| Page | Local URL |
| --- | --- |
| Driver signup | http://localhost:8080/SmartPark/signup.html |
| Driver login | http://localhost:8080/SmartPark/login.html |
| Admin login | http://localhost:8080/SmartPark/admin_login.html |
| Help | http://localhost:8080/SmartPark/help.html |

**Using IntelliJ IDEA:** Open the directory containing `pom.xml`, select JDK 17, and load the Maven project. Create a Maven run configuration with the command `jetty:run`. If you want admin access, add both admin variables to that run configuration, then start it.

### 4. Try an end-to-end booking

Register a driver and reserve an available four-wheeler space for three hours on a future date. Check that the preview shows ₹190 and that the reservation appears under upcoming bookings. Reopen the same slot and date to see the reserved hours in the grid. In a separate browser profile, sign in as admin and look up that reservation in the **Upcoming** filter.

## Build a WAR

```powershell
mvn clean package
```

Maven creates `target/SmartPark.war`. For a separate servlet container, use one compatible with Jakarta Servlet 5 and JSP, such as Tomcat 10.1. Supply the database and admin settings to the server process. To keep local database credentials out of a distributable WAR, build from a clean checkout and configure the database through environment variables.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| PowerShell cannot find Maven | Add Maven's bin directory to PATH, open a new terminal, and run `mvn -version`. |
| Jetty starts but the home page returns 404 | Use the full address with the case-sensitive `/SmartPark/` context path. |
| The application cannot connect to MySQL | Check that the server is running, that `parkingdb` exists, and that the host, port, username, and password match your local settings. |
| Admin login fails | Set both admin environment variables in the terminal or IDE configuration that starts Jetty, then restart Jetty. |
| A slot is rejected during booking | Refresh availability for that date and check for a blocked slot or an overlapping reservation. |
| Port 8080 is already in use | Stop the process using that port, or change the Jetty connector port in `pom.xml` and use the new port in the local URL. |

![SmartPark screenshot 4](Screenshots/4.jpeg)
