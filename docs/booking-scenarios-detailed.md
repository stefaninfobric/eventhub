# Booking Management Test Scenarios - EventHub

This document outlines the test scenarios for the Booking Management module in EventHub, covering user flows, business rules, and security.

## 1. Happy Path Scenarios

### 1.1 View Bookings List
*   **Scenario:** Authenticated user views their list of bookings.
*   **Steps:**
    1.  Log in to EventHub.
    2.  Navigate to the `/bookings` page.
*   **Expected Result:**
    *   List of booking cards is displayed.
    *   Each card shows: Booking Reference, Event Title, Quantity, Total Price, Status (Confirmed), and a "View Details" link.
    *   If no bookings exist, an empty state is shown with a "Browse Events" button.

### 1.2 View Booking Details
*   **Scenario:** User views the full details of a specific booking.
*   **Steps:**
    1.  Navigate to `/bookings`.
    2.  Click "View Details" on a booking card.
*   **Expected Result:**
    *   Navigated to `/bookings/[id]`.
    *   Page displays:
        *   Breadcrumb: `My Bookings / [BookingRef]`
        *   Event Details: Title, Date, Category, Venue, City.
        *   Customer Details: Name, Email, Phone.
        *   Payment Summary: Quantity, Price per ticket, Total Paid.
        *   Booking ID and Reference.
    *   "Check eligibility for refund?" button is visible.

### 1.3 Cancel Single Booking
*   **Scenario:** User cancels an existing booking.
*   **Steps:**
    1.  Navigate to a booking detail page (`/bookings/[id]`).
    2.  Click "Cancel Booking".
    3.  Confirm in the dialog: "Yes, cancel it".
*   **Expected Result:**
    *   Redirected to `/bookings`.
    *   Success toast: "Booking cancelled successfully".
    *   Booking is removed from the list.
    *   Available seats for the event are incremented (verified via API or Event details).

### 1.4 Clear All Bookings
*   **Scenario:** User removes all bookings at once.
*   **Steps:**
    1.  Navigate to `/bookings`.
    2.  Click "Clear all bookings" link in the header.
    3.  Confirm the browser dialog.
*   **Expected Result:**
    *   All bookings are deleted.
    *   Empty state "No bookings yet" is displayed.

---

## 2. Business Rule Validation

### 2.1 Booking Reference Format (Rule 7)
*   **Scenario:** Verify booking reference prefix matches event title.
*   **Steps:**
    1.  Book an event named "Awesome Conference".
    2.  Check the generated `bookingRef`.
*   **Expected Result:** Reference starts with "A-" (e.g., `A-1B2C3D`).

### 2.2 FIFO Booking Pruning (Rule 4)
*   **Scenario:** User exceeds the limit of 9 bookings.
*   **Steps:**
    1.  Create 9 bookings for different events.
    2.  Create a 10th booking for a new event.
*   **Expected Result:**
    *   Total bookings remain 9.
    *   The oldest booking (from a different event) is automatically deleted.

### 2.3 Refund Eligibility - Single vs. Group (Rule 8)
*   **Scenario:** Verify refund eligibility logic based on quantity.
*   **Case A (Quantity = 1):**
    *   Steps: View booking with 1 ticket -> Click "Check eligibility".
    *   Expected: After 4s, shows "Eligible for refund. Single-ticket bookings qualify for a full refund."
*   **Case B (Quantity > 1):**
    *   Steps: View booking with 3 tickets -> Click "Check eligibility".
    *   Expected: After 4s, shows "Not eligible for refund. Group bookings (3 tickets) are non-refundable."

### 2.4 Seat Calculation for Dynamic Events (Rule 6)
*   **Scenario:** Verify available seats are computed correctly for user-created events.
*   **Steps:**
    1.  Create an event with 50 total seats.
    2.  User A books 5 tickets.
    3.  Check event details.
*   **Expected Result:** Available seats show 45.

### 2.5 Price Calculation (Rule 9)
*   **Scenario:** Verify total price is correctly calculated.
*   **Steps:**
    1.  Select an event with price $100.
    2.  Select quantity 3.
    3.  Complete booking.
*   **Expected Result:** Total price displayed is $300.

---

## 3. Negative & Edge Case Scenarios

### 3.1 Insufficient Seats
*   **Scenario:** Attempt to book more tickets than available.
*   **Steps:**
    1.  Select an event with 2 seats left.
    2.  Attempt to book 5 tickets.
*   **Expected Result:** Error message "Only 2 seat(s) available, but 5 requested".

### 3.2 Non-Existent Booking
*   **Scenario:** Navigate to a booking ID that doesn't exist.
*   **Steps:** Navigate to `/bookings/99999`.
*   **Expected Result:** "Booking not found" empty state is displayed.

### 3.3 Quantity Boundaries
*   **Scenario:** Verify min/max quantity limits.
*   **Expected Result:**
    *   Quantity cannot be less than 1.
    *   Quantity cannot exceed 10.
    *   UI buttons are disabled at boundaries.

---

## 4. Security Scenarios

### 4.1 Cross-User Access (Rule 2)
*   **Scenario:** User B attempts to view User A's booking.
*   **Steps:**
    1.  User A creates a booking (ID: 10).
    2.  User B logs in and navigates to `/bookings/10`.
*   **Expected Result:** "Access Denied" page is shown (HTTP 403).

### 4.2 Unauthenticated Access
*   **Scenario:** User attempts to view `/bookings` without logging in.
*   **Steps:** Open private window -> Go to `/bookings`.
*   **Expected Result:** Redirected to `/login` (or protected by AuthGuard).

---

## 5. UI & UX Scenarios

### 5.1 Loading States
*   **Scenario:** Verify skeleton screens and spinners.
*   **Expected Result:**
    *   `/bookings` shows skeleton cards while loading.
    *   `/bookings/[id]` shows a large spinner while loading.
    *   Refund check shows a specific spinner for 4 seconds.

### 5.2 Sandbox Warning Banner (Rule 5)
*   **Scenario:** Warning banner visibility.
*   **Steps:** Create 7 bookings.
*   **Expected Result:** Warning banner appears: "Your sandbox holds up to 6 events and 9 bookings...".
