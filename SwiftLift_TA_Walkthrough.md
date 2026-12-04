# SwiftLift — how to use the prototype

CPSC 481, Tutorial 07, Group 4
Ravindith Singarachchige, Cody Casselman, Tehreem Sajid, Jaisumer Sandhu, Zehra Zaidi

Open `index.html` in a browser. The prototype runs without a server or real payment processing. Account creation and login are simulated within the application.

By default, the app opens in Guest View. You can sign in using the demo account:

- **Username:** `river_rider`
- **Password:** `demo1234`
- **Saved payment method:** Visa •••• 4242

You can also create your own account using the Sign Up option.

On a desktop, the phone frame has three available widths at the bottom left: **Compact**, **Standard**, and **Large**. On a phone-sized window, the frame fills the screen. Nothing in this demo is valid for real transit.

## What Is Implemented

- Find a route, with destination suggestions, saved Home and Work locations, sample delays, route saving, and route copying.
- Buy tickets, with a saved card selected by default for registered users, Apple Pay and Google Pay demonstrations, and the option to enter a different card (last four digits only).
- Simulated declined payments (`0000`) and payment service timeouts (`9999`), with selected tickets preserved after unsuccessful payments.
- Payment completion screen with no way to return to the Pay button and accidentally submit another payment.
- Display purchased tickets using QR codes. The codes are for demonstration purposes only.
- Ticket history shared between the Tickets and Profile sections, with refund options for eligible tickets.
- Refund tracking with Submitted, Approved, and Refunded statuses and dates.
- Help search, customer service contact number, dark mode, larger text, login/logout, saved card management, and profile editing.
- Notifications, including sample service alerts

## Walkthrough — Type and Tap Exactly This

### 1. Find a Route

1. On Home, confirm the **Home** tab is highlighted.
2. Tap **Find a route**.
3. Leave **From** empty or type `My Location`.
4. In **To**, type `Max` and tap the suggestion **Maxwell Soccer Centre**. If signed in, saved locations can also be selected below the **To** field.
5. Tap **Find routes**.
6. Review the three route options. The first is marked **Fastest**, and sample delays associated with the suggested routes are also displayed.
7. Tap option **3** (**Select**).
8. Tap **Copy route** to copy the route information.
9. Alternatively, if logged in, tap **Save route** and then **View on Home** to save the route directly in the app.
10. Home will then display **Current trip** for registered users. 

**Implemented Functionalities to Test:**

- Enter a destination the prototype does not recognize in **To**. The screen will indicate that there is no sample match and suggest other relevant routes.
- Leave **From** empty. The prototype will automatically use the current location.
- Leave **To** empty. The prototype will display an error message.
- Enter the same location in **From** and **To**. The prototype will display an error message.
- Try selecting **Save route** as a guest user. The prototype will prompt you to create an account.

### 2. Buy a Ticket, Including a Failed Payment

1. Tap **Buy Tickets**.
2. Tap **+** once on **Adult (18–64)**. The quantity should read **1**, and **Total so far** should display **$3.75**. The **Continue** button remains disabled if the total is $0.00. You can tap **-** to decrease the quantity.
3. Tap **Continue**.
4. If logged in, the saved payment method is selected by default. If using Guest View,  select a payment method (only enter last 4 digits for a card number) and enter an email address to receive the ticket. 
5. Tap **Pay $3.75**, then **Pay now**. For guest users, the prototype displays the benefits of creating an account under the **Pay $3.75** button so they can consider registering before continuing.
6. On the **Payment complete** screen, there is no back arrow to prevent accidental duplicate payments. Tap **Show ticket**, then **Done**.

**Implemented Functionalities to Test:**

- **Declined payment:** Enter `0000` in **Last 4 digits** for card payment. After the "Processing payment..." message, the prototype will display a decline message. No ticket will be added, and the selected adult ticket will remain in place.
- **Payment service timeout:** Enter `9999` in **Last 4 digits** for card payment. The prototype will display a message indicating that the payment service did not respond.
- **Empty card field:** Leave **Last 4 digits** empty for card payment. The prototype will display an error message.
- **Email validation:** Guest email address field can not be left blank and the entered address must be in a valid format. For example, `example@example.com` is accepted.
- **Email confirmation:** Guest users must enter their email address twice for confirmation because their tickets are delivered by email. If the two entries do not match, the prototype will display an error.

### 3. Displaying a Ticket as Proof of Purchase

Guest User:

1. Open the sample ticket email after purchasing a ticket to demonstrate how guests receive and display their tickets.

Registered User:

1. From **Home**, select the **Show Tickets** shortcut to display available, unused tickets in a scrollable list.
2. Alternatively, tap **Tickets** or **Profile** from the navigation bar on the bottom of the screen and select **Ticket History & Refunds**.
3. Tap **Show Ticket** on a ticket to display its QR code from ticket history,
4. Select **Scanned (demo)** to simulate scanning the ticket. The ticket will be removed from the Home screen shortcut and will no longer be eligible for a refund.

**Implemented Functionalities to Test:**

- Tap **Tickets** from the navigation bar while signed out. The prototype will ask you to log in or sign up.
- Simulate scanning a ticket using **Scanned (demo)**. The ticket will disappear from the Home screen shortcut and move from the **Unused** section to the **Used** section of Ticket History.
- After scanning a ticket, the **Request a Refund** option is no longer available.

### 4. Requesting a Refund

1. Tap **Tickets**, then **Ticket History & Refunds**. The Profile section opens the same ticket history.
2. Tap **Refunds**.
3. Read the three sample refund trackers available in the `river_rider` demo account:
   - Adult single ticket: **Submitted** Nov 24, 2026, expected completion Dec 1, 2026.
   - Youth single ticket: **Approved** Nov 22, 2026, expected refund Nov 27, 2026.
   - Senior single ticket: **Refunded** Nov 18, 2026, with the refund returned to Visa •••• 4242.
4. Tap **Unused**. 
5. Tap **Request Refund** on the **Adult single ticket** (Aug 24, 2026, $3.60).
5. Tap **Continue**, then **Submit refund request**.
6. The new refund tracker will start at **Submitted**, with an expected approval and completion date. There is no back arrow to return to the review step. Tap **Done**.

**Implemented Functionalities to Test:**

- **Guest refund restrictions:** In-app refunds are only available to registered users because ticket histories are linked to user accounts. This restriction is communicated to guest users before they purchase tickets. If a guest tries to open Ticket History, they will be asked to log in or sign up. To find out how to request a refund as a guest, go to **Help**, search for `refund`, and follow the instructions, which include contacting customer service. The customer service contact number is also available in the **Help** section.
- **Pass activation and expiry:** Refunds are only available for passes that have not been activated or expired. Activation can be simulated by clicking the **Activate** button on a pass. Once activated, the pass is removed from the **Unused** section of Ticket History, and the **Request a Refund** button is no longer available. Passes are moved to the **Used** section of Ticket History once their expiry date has passed.
- **Ticket usage:** Refunds are only available for tickets that have not been used. Ticket usage can be simulated by clicking **Scanned (demo)** when viewing a ticket through Ticket History or the Home screen shortcut. Once scanned, the ticket is removed from the Home screen shortcut, moved from **Unused** to **Used** in Ticket History, and the **Request a Refund** button is no longer available.

### 5. Viewing Notifications and Service Alerts

1. From the Home tab, select the sample service alert displayed near the top of the screen to view its details.
2. Alternatively, tap the notification bell at the top right of the screen to open the **Notifications** page.
3. Review the available service notifications and select an alert to see more information.
4. If logged in, save a route using **Save route**. A **Current Trip** notification will be added automatically. Open **Notifications** and select **Current Trip** to return to the saved route.

**Implemented Functionalities to Test:**

- The notification bell is accessible at the top right corner of every screen, allowing users to view important service updates while completing other tasks. This is important because service changes may affect users at any point during their journey, including before purchasing a ticket.
- Saving a route as a registered user generates a **Current Trip** notification that provides a shortcut back to the saved route.

### 6. User Account and Settings

1. Open the **Profile** page.
2. Log in using the demo account provided above or create a new account using **Sign Up**.
3. After logging in, tap **Settings**.
4. Turn on **Dark mode**, then **Larger text**. Turn them off again if you want to restore the original appearance.
5. In **Settings**, select **Change saved card**. The field accepts only the last four digits of a card.
6. Tap **Log out**, then confirm by tapping **Log out** again.

**Implemented Functionalities to Test:**

- **Incorrect password:** Try entering a password other than `demo1234` for username `river_rider`. The prototype will indicate that the password is incorrect and provide a password reset option.
- **Incorrect username:** Try logging in with an unrecognized username. The prototype will display an error message.
- **Empty fields:** Leave either the username or password field blank. The prototype will indicate that the required field must be completed.
- **Duplicate username:** Try creating a new account using the username `river_rider`. The prototype will indicate that the username is already taken.
- **Sign Up:** Create an account with a new username. The account will have an empty ticket history.

## Guest Mode for Occasional Riders

Buying tickets and browsing routes are tasks that occasional riders and visitors like Yuga would perform. They do not need saved destinations or payment methods since they may only use transit once or twice. For this reason, we made both tasks accessible to guest users so they do not have to go through the hassle of creating an account to complete these relatively quick tasks.

## Shortcuts for Frequent Riders

User accounts are particularly useful for frequent riders such as Liam, who regularly perform repetitive transit-related tasks. The following shortcuts are available to registered users:

- **Show Tickets** on Home opens available tickets without having to navigate through Profile or Ticket History.
- **Home** and **Work** on Home and Find a Route fill in a saved location. These can be edited under **Profile** → **Saved Places**. The default locations are Sunalta Station and University of Calgary.
- The saved Visa is selected by default at checkout, so the card information does not have to be entered each time.
