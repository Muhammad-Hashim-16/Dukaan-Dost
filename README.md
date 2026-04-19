# Dukaan Dost (دکان دوست)

Dukaan Dost is a mobile-first, offline web application designed to empower small shop owners (Kiryana stores) in Pakistan. Built for the **Micathon'26: Money Moves** hackathon, it aims to digitize and simplify financial tracking, inventory management, and credit (Udhaar) logging for small businesses.

---

## 💡 Idea & Concept

This section details the core product philosophy, aligning with the "Money Moves" theme to help real people build trust, make better financial decisions, and manage money effectively.

### 👤 The User & Target Audience
**Who is this for?**
Local shop owners, small retail businesses, and "Kiryana" store runners in Pakistan. 

**How do we know they need it?**
The vast majority of these micro-businesses operate entirely offline and rely on physical paper notebooks (*Khata*) to manage inventory, track daily expenses, and record customer credit (*Udhaar*). Paper records are easily lost, hard to aggregate for insights, and prone to human error, leaving the shopkeeper unaware of their true profit margins and outstanding receivables.

### ⚠️ The Problem
In the specific moment a shopkeeper makes a sale, pays a supplier, or gives items on credit, they need a fast, reliable way to record the transaction. Currently, manual tracking makes it extremely difficult to:
- Know exactly how much money is tied up in *Udhaar* (unpaid customer credit).
- Track daily, weekly, and monthly net profit against expenses (wages, rent, bills).
- Keep real-time track of inventory to avoid running out of stock.

### 🛠️ The Solution
**Dukaan Dost** replaces the paper notebook with a fast, secure, and intuitive digital ledger. It provides:
1. **Inventory Management:** Track items, cost prices, selling prices, and remaining stock.
2. **Expense Tracking:** Log operational costs like rent, wages, and bills to calculate actual profit.
3. **Udhaar (Credit) Log:** Digitally record money owed by customers, track highest debts, and manage paid histories to build trust and recover funds faster.
4. **Automated Statistics:** Automatically calculate sales, profits, and expenses over daily, weekly, and monthly periods.

By digitizing these processes, Dukaan Dost helps shopkeepers make data-driven financial decisions and maintain a healthy cash flow.

### 📐 Key Design Decisions

At every decision point, we asked: *"Would a real shop owner actually trust this with their money and data?"*

1. **Offline-First & Local Storage:**
   - *Decision:* All data is stored locally on the device using browser Local Storage. No cloud database.
   - *Why:* Shopkeepers often face spotty internet access and are highly protective of their business data. Keeping data locally guarantees privacy, zero latency, and 100% uptime.
2. **Bilingual UI (English + Urdu):**
   - *Decision:* Every label and core action includes Urdu translations alongside simple English.
   - *Why:* To ensure the app is accessible, usable without instructions, and empathetic to the local demographic.
3. **PIN-Based Security (DJB2 Hashing):**
   - *Decision:* Uses a simple 4-digit PIN for authentication, securely hashed using the DJB2 algorithm.
   - *Why:* Provides just enough security to keep employees or family members from viewing sensitive financial data, without the friction of complex passwords or email verification.
4. **No-Hardware, Pure Software Approach:**
   - *Decision:* A responsive, mobile-optimized web interface that feels like a native app.
   - *Why:* Shopkeepers already own smartphones. Removing the need for custom hardware ensures immediate accessibility and zero adoption cost.

---

## 💻 Tech Stack
- **Frontend:** HTML5, Vanilla JavaScript, and pure CSS.
- **Styling:** Custom CSS with modern variables, dynamic micro-animations, and Feather Icons for a premium, clean aesthetic.
- **Data Persistence:** Web Storage API (Local Storage).
- **Why this stack?** We prioritized speed, reliability, and simplicity. By avoiding heavy frameworks or external APIs, the application loads instantly, works perfectly offline, and avoids unnecessary complexity (adhering strictly to Micathon's emphasis on execution and usability over tech complexity).

---

## 🚀 How to Run (MVP)
Since the application is purely frontend and uses local storage, you can run it immediately without any build steps or backend configuration.

1. Clone or download the repository.
2. Open `index.htm` directly in any modern web browser.
3. For the best experience, view it in a mobile viewport or use the built-in simulated phone frame.
4. Create an account by entering a Store Name, an 11-digit Phone Number, and a 4-digit PIN. (Your data stays locally on your device).
