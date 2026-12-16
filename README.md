FoodLink helps customers in Kigali discover meals from local restaurants, place orders, and follow their progress. Restaurant teams can publish and update a menu, remove meals, and process incoming orders. FoodLink uses React and CSS for the interface, Spring Boot for the JSON REST API, and Spring Data JPA with PostgreSQL for persistence.


 Run locally on Windows
 PostgreSQL must be running before Spring Boot starts.
 in VS Code. Open a terminal and start the backend.

   ```powershell
   cd backend
   $env:DB_URL = "jdbc:postgresql://localhost:5432/foodlink"
   $env:DB_USER = "foodlink"
   $env:DB_PASSWORD = "foodlink_dev"
   mvn spring-boot:run
   ```

   Spring Boot starts on port **8080**, creates the tables, and loads starter restaurant and meal records. Those records load once. Keep this terminal open.

3. Open a second terminal from the project root and start React.

   ```powershell
   cd frontend
   npm ci
   npm run dev
   ```

4. Open **http://localhost:5173**. Vite proxies `/api` to Spring Boot at `127.0.0.1:8080`. Open **http://127.0.0.1:8080/api/meals** to check the backend independently. If Spring Boot reports a connection error, check the PostgreSQL service, port, and credentials in the first terminal.

To verify the build, run `mvn clean package` in `backend` and `npm run build` in `frontend`. To serve the built frontend locally, run `npm run preview` and open **http://localhost:4173** while Spring Boot is running.



Open [restaurant registration](http://localhost:5173/restaurant/register) and register a restaurant. Choose **Add a meal**, then enter a meal name, category, price in RWF, description, and preparation time.
Open **Manage menu** and verify the meal is listed. Edit the price and refresh the page to show the updated value. In pgAdmin, connect the Query Tool to **foodlink** and run:

   ```sql
   SELECT name, price, preparation_time, available FROM meals ORDER BY name;
   ```

3. In a separate browser profile or private window, [register a customer](http://localhost:5173/customer/register). Find the new meal, add it to the cart, and place an order. Open **My orders**.
4. In the restaurant window, open **All customer orders** from the restaurant dashboard, then select **Accept order**. Refresh the customer's order page to see the status change.
5. Delete the meal through **Manage menu**. Show that it disappears from the catalog and the PostgreSQL query. The previous order keeps its item name and price. Try an invalid meal price to show validation. 

- React sends `fetch` requests to the Spring Boot REST controllers. The controllers validate JSON and return saved records or useful error messages.
- `Meal.java` maps meals to PostgreSQL. `MealRepository.java` extends `JpaRepository`. `MenuController.java` exposes GET, POST, PUT, and DELETE. The backend checks restaurant ownership before changing a menu.
- The backend hashes passwords with BCrypt. The browser receives a session cookie. Checkout uses the current PostgreSQL prices, groups items by restaurant, and saves the order and its line items in one transaction.
- Accounts, menus, contact messages, and orders live in PostgreSQL. The cart lives in the browser until checkout. Accounts from the earlier browser-only FoodLink demo must be registered again. Payments are outside the scope of this class project. Original FoodLink photos use external URLs. New meals can use the bundled placeholder for an offline demo.

- 
