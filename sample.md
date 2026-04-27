# Medical Shop App – Implementation Plan

## 📌 Context

Build a cross-platform medical shop application using Flutter (Android + Web).

### Core Features

* Customer e-commerce app (browse & order medicines)
* Admin dashboard (inventory + order approval)
* Order workflow:

  * Customer places order → Admin approves → PDF invoice generated
* No payment gateway (Cash on Delivery / manual)

---

## 🏗️ Architecture

### Tech Stack

* **Framework:** Flutter 3.x (Dart)
* **State Management:** BLoC (flutter_bloc)
* **Backend:** Firebase (Auth, Firestore, Storage) / SQLite (offline-first)
* **PDF Generation:** pdf package
* **Architecture Pattern:** Clean Architecture

---

## 📁 Project Structure

```
lib/
├── core/
│   ├── utils/
│   │   └── prescription_validator.dart
│   ├── constants/
│   │   └── prescription_types.dart
│   ├── theme/
│   └── router/
├── features/
│   ├── auth/
│   ├── catalog/
│   ├── cart/
│   ├── orders/
│   ├── admin/
│   ├── invoice/
│   └── prescription/   # NEW
│       ├── bloc/
│       ├── models/
│       ├── repositories/
│       ├── widgets/
│       └── screens/
└── main.dart
```

---

## ⚙️ Feature Breakdown

### 1. Authentication

* Email/password login & register
* Role-based access (Customer / Admin)
* Profile management

---

### 2. Product Catalog

* Categories (tablets, syrups, injections)
* Product listing (image, price, description)
* Search & filters
* Product details page
* ✅ **Prescription Required flag (Rx drugs)**

---

### 3. Shopping Cart

* Add/remove items
* Quantity update
* Cart summary
* ✅ **Rx validation (block checkout without prescription)**

---

### 4. Order Management

* Checkout (no payment gateway)
* Order status:

  * pending → approved → ready → delivered
* Order history
* Order tracking
* ✅ **Prescription Upload (PDF/Image)**
* ✅ **Prescription verification workflow**

---

### 5. Admin Dashboard

* Inventory management
* Order approval/rejection
* User management
* Sales analytics
* ✅ **Prescription verification UI**

---

### 6. Invoice Generation

* Generate PDF after approval
* Include:

  * Shop details
  * Customer info
  * Items & totals
* ✅ **Prescription reference included**

---

## 💊 Prescription (Rx) Workflow

### Customer Flow

1. Add Rx product → Warning shown
2. Upload prescription (PDF/Image)
3. Preview files
4. Submit order

### Admin Flow

1. View prescription
2. Verify / Reject
3. Add rejection reason (if needed)

### Rules

* Allowed formats: PDF, JPG, PNG
* Max size: 10MB
* Expiry: ~1 year validation

---

## 📊 Data Models

### Product

```dart
class Product {
  String id;
  String name;
  double price;
  String category;
  bool requiresPrescription;
  String prescriptionNote;
}
```

### Order

```dart
class Order {
  String id;
  List<OrderItem> items;
  OrderStatus status;
  List<Prescription> prescriptions;
  PrescriptionVerificationStatus prescriptionVerification;
}
```

### Prescription

```dart
class Prescription {
  String id;
  String orderId;
  String userId;
  String fileUrl;
  String fileName;
  DateTime uploadedAt;
  PrescriptionStatus status;
  String rejectionReason;
}
```

---

## 🧱 Implementation Phases

### Phase 1: Setup

1. Create project
2. Setup Clean Architecture
3. Configure Firebase
4. Setup routing & theme

---

### Phase 2: Authentication

5. Login/Register UI
6. BLoC implementation
7. Role-based access

---

### Phase 3: Catalog

8. Product model & repo
9. Category UI
10. Product listing + search
11. Product details

---

### Phase 4: Cart & Orders

12. Cart BLoC
13. Cart UI
14. Prescription upload
15. Rx validation
16. Order submission

---

### Phase 5: Admin

17. Dashboard UI
18. Order approval
19. Prescription verification
20. Inventory management
21. Analytics

---

### Phase 6: Invoice

22. PDF generation
23. Add prescription reference
24. Download/share

---

### Phase 7: Web & Polish

25. Flutter Web setup
26. Responsive UI
27. Testing & bug fixes

---

## 📂 Critical Files

* lib/main.dart
* lib/core/theme/app_theme.dart
* lib/core/router/app_router.dart
* lib/features/auth/
* lib/features/catalog/
* lib/features/cart/
* lib/features/orders/
* lib/features/admin/
* lib/features/invoice/
* lib/features/prescription/

---

## 🗄️ Firestore Structure

```json
products/{id} {
  "requiresPrescription": true
}

prescriptions/{id} {
  "orderId": "...",
  "fileUrl": "...",
  "status": "pending"
}

orders/{id} {
  "prescriptionStatus": "pending_verification"
}
```

---

## ✅ Verification

* Run Android: `flutter run -d android`
* Run Web: `flutter run -d chrome`

### Test Flow

Register → Browse → Add to cart → Upload prescription → Checkout → Admin approve → Invoice

---

## 🚀 Summary

This system supports:

* Full e-commerce medical workflow
* Rx drug compliance
* Admin-controlled approvals
* Scalable Flutter architecture

---
