# aqua-fair-dsba
# AquaFair: Water Tanker Booking & Fair Dispatch System

AquaFair is a Python console prototype built in Google Colab for Data Structures & Business Applications course. It manages customer water tanker bookings, matches requests to suitable tankers by area and capacity, and balances urgent and regular orders using core data structures.

## Problem & Solution
- **Preventing Regular Starvation:** Urgent bookings get priority, but after 2 consecutive urgent dispatches, the scheduler prioritizes the regular queue first before resetting the streak.
- **Avoiding Head-of-Line Blocking:** Instead of stalling on an unserviceable front request, selective FIFO scanning dispatches the oldest eligible booking with a matching free tanker while keeping blocked orders pending in place.
- **Safe Undo Recovery:** A LIFO action stack reverses the latest pending booking or active dispatch, restoring original queue order, tanker availability, and fairness counters while skipping already completed or cancelled orders.

## Data Structures Implemented
| Data Structure | Used In | Role |
| :--- | :--- | :--- |
| **Dictionary (Hash Table)** | `self.bookings`, `self.queues`, `counts` | Maps each booking ID to its `Booking` object for direct lookup, updates, and deletion. |
| **Dual FIFO Queues** | `self.queues["urgent"]`, `self.queues["regular"]` | Stores pending booking IDs in arrival order separated by urgency. |
| **Python Lists (Arrays)** | `self.tankers`, `self.dispatch_order`, `waits` | Stores the fleet, tracks dispatch sequence for streak recounting, and collects wait durations. |
| **LIFO Stack** | `self.actions` (`Action` records) | Tracks booking and dispatch operations so `undo()` reverses the most recent eligible action. |
| **Custom Singly Linked List** | `DeliveryHistory` & `DeliveryNode` | Records completed deliveries in chronological order using `head` and `tail` pointers. |

## Sample Fleet
| Tanker ID | Area | Capacity (Litres) |
| :--- | :--- | :--- |
| T1 | Gulshan | 1000 |
| T2 | Gulshan | 3000 |
| T3 | Clifton | 2000 |
| T4 | Clifton | 4000 |
| T5 | Korangi | 2000 |
| T6 | DHA | 5000 |

## Menu Operations
1. **Book** — Create a validated `urgent` or `regular` booking with a UTC timestamp
2. **Dispatch next** — Assign a suitable available tanker using selective FIFO and the 2-urgent fairness rule
3. **Complete delivery** — Log completion to `DeliveryHistory` and free the tanker
4. **Cancel pending** — Remove a pending booking from its queue and mark it cancelled
5. **Undo** — Reverse the latest eligible pending booking or active dispatch
6. **Bookings** — View all bookings and their current statuses
7. **Fleet** — View tanker availability across all areas
8. **Delivery history** — Traverse and display completed deliveries from the linked list
9. **Report** — Show status counts and average dispatch wait time in minutes
0. **Exit** — Close the menu

