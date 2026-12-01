ShelfSense: Library Circulation Management System

**Domain:** Campus Services | **Project ID:** 05

ShelfSense is an algorithmic library circulation management system designed to streamline book issues, returns, automated fine computations, and instant shelf-availability checks at the checkout counter. By pairing real-time status verification with asymptotic complexity optimization (Big-O), ShelfSense eliminates counter queues, ensures accurate copy-level inventory tracking, and delivers a fast, reliable borrowing experience for students and staff.

---

## Team Members

| Roll Number | Student Name |
| :--- | :--- |
| `2620040117` | **N. Arjun Kireeti** |
| `2620040013` | **Sai Kaushik** |

---

## Problem Statement

Campus libraries frequently face operational bottlenecks during peak hours due to manual record-keeping, slow catalog lookups, and delayed overdue fine calculations. ShelfSense addresses real-time shelf checks, issue/return tracking, and automated fine calculation using foundational data structures and algorithms.

---

## Core Algorithmic Architecture

| System Module | Algorithm / Data Structure | Operational Role & Complexity Benefit |
| :--- | :--- | :--- |
| **Instant Shelf Check** | Hashing & Counting | $O(1)$ average-time lookups at the counter to verify shelf availability and track real-time copy counts. |
| **Catalog & Title Search** | Strings (KMP) & Binary Search | KMP matching for $O(N + M)$ substring searches on titles/authors; Binary Search for $O(\log N)$ sorted ID retrieval. |
| **Fine & Borrow Windows** | Difference Arrays | $O(1)$ range updates across borrow timelines and date intervals for fast bulk overdue fine computation. |
| **Category & Series Tree** | Recursion | Clean traversal of hierarchical subject taxonomies, prerequisite book chains, and multi-volume series. |

---

## Key Objectives & Expected Impact

* **Zero-Latency Counter Queries:** Answer *"Is this book on the shelf?"* instantaneously without manual shelf inspection.
* **Automated Penalty Computation:** Eliminate human calculation errors in overdue fines via structured date-range tracking.
* **Scalable Catalog Performance:** Maintain sub-millisecond search and circulation operations across tens of thousands of volumes.

---

## Tech Stack & Concepts

* **Core Techniques:** Hashing & Counting, Knuth-Morris-Pratt (KMP) String Matching, Binary Search, Difference Arrays, Recursion, Asymptotic Complexity Analysis (Big-O)

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/ShelfSense.git
   cd ShelfSense
