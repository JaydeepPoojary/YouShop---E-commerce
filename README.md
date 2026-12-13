<div align="center">

# 🛍️ YouShop

### A full-stack e-commerce platform: Flutter customer app + responsive admin dashboard

Built on **Firebase** and **Cloudinary** free tiers, with **no custom server**.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black)
![Cloud Firestore](https://img.shields.io/badge/Cloud%20Firestore-FF6F00?style=flat&logo=firebase&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat&logo=cloudinary&logoColor=white)
![GetX](https://img.shields.io/badge/State-GetX-8A2BE2?style=flat)
![Platforms](https://img.shields.io/badge/Platforms-Android%20%7C%20Web-brightgreen?style=flat)
![Plan](https://img.shields.io/badge/Cost-%240%20(free%20tiers)-success?style=flat)

[Demo video](#-demo) · [Screenshots](#-screenshots) · [Architecture](#-architecture) · [Engineering highlights](#-engineering-highlights) · [Contact](#-about-the-author)

</div>

---

> **📌 About this repository**
> The source code lives in a **private repository**. This public repo is a **complete written walkthrough**
> of the project: what it does, how it is built, and the engineering decisions behind it.
> I am happy to **walk through the code live** or share read access during an interview.

---

## 📑 Table of contents

1. [Overview](#-overview)
2. [Demo](#-demo)
3. [Screenshots](#-screenshots)
4. [Features](#-features)
5. [Architecture](#-architecture)
6. [How an order works](#-how-an-order-works)
7. [Tech stack](#-tech-stack)
8. [Data model](#-data-model)
9. [Security model](#-security-model)
10. [Engineering highlights](#-engineering-highlights)
11. [Code organisation](#-code-organisation)
12. [Testing](#-testing)
13. [Known limitations and roadmap](#-known-limitations-and-roadmap)
14. [What I learned](#-what-i-learned)
15. [About the author](#-about-the-author)

---

## 🔎 Overview

**YouShop** is a complete shopping system made of **two apps that share one backend**:

| App | Users | Platforms | Purpose |
|---|---|---|---|
| **Customer app** | Shoppers | Android (Flutter, mobile) | Browse, search, filter, order, track and review products |
| **Admin dashboard** | Store owners | Web, Android, iOS (responsive) | Manage the catalogue, orders, coupons, customers and reviews |

### The constraint that shaped the design

I set myself two rules: **no paid plan** and **no server code** (no Node, no Cloud Functions).
Normally a back end is trusted to price orders, reserve stock and validate promo codes. Here, that job is done by the
**admin app**, protected by carefully written **Firestore security rules**, to validate customer-submitted requests. Because the client is not a trusted server, the current design has security limitations described below; it should not be treated as production-grade price or stock enforcement.

---

## 🎬 Demo

| | |
|---|---|
| 📹 **Demo video** | Not currently published |
| 🌐 **Admin dashboard (live)** | Not publicly linked |
| 📱 **Customer app (APK)** | Not publicly distributed |

> Test accounts are available on request. Please do not publish real credentials in this README.

---

## 📸 Screenshots

### Customer app

| Home | Search and filters | Product and reviews |
|:---:|:---:|:---:|
| ![Home](screenshots/customer-home.jpg) | ![Search](screenshots/customer-search.jpg) | ![Product](screenshots/customer-product.jpg) |

| Checkout and promo code | Live order tracking | Address with location |
|:---:|:---:|:---:|
| ![Checkout](screenshots/customer-checkout.jpg) | ![Orders](screenshots/customer-orders.jpg) | ![Address](screenshots/customer-address.jpg) |

### Admin dashboard

| Dashboard | Products and variations | Orders |
|:---:|:---:|:---:|
| ![Dashboard](screenshots/admin-dashboard.jpg) | ![Products](screenshots/admin-products.jpg) | ![Orders](screenshots/admin-orders.jpg) |

| Coupons | Reviews moderation | Responsive (mobile view) |
|:---:|:---:|:---:|
| ![Coupons](screenshots/admin-coupons.jpg) | ![Reviews](screenshots/admin-reviews.jpg) | ![Mobile](screenshots/admin-mobile.jpg) |

---

## ✨ Features

### 🧑‍🛒 Customer app

| Area | What it does |
|---|---|
| **Account** | Email and password sign-up and login, password reset, profile editing, profile photo upload |
| **Browsing** | Home with promo banners, featured categories, brands and popular products. Wishlist and cart |
| **Products** | Attributes and variations (size, colour), each with its own price, sale price, stock and image |
| **Search** | Live results, ranked by relevance (a title match beats a brand or description match), recent searches, popular-brand chips |
| **Filters and sorting** | Price range, brand, in stock, on sale. Sort by newest, price or biggest discount |
| **Addresses** | Add, edit, delete and set a default. **"Use my current location"** button fills street, city, state, postal code and country. **Suggestions appear while typing** |
| **Checkout** | Cart review, address, payment method, **promo codes** with a live discount preview |
| **Order tracking** | A live timeline (placed → confirmed → shipped → delivered). Status changes appear without refreshing. Customers can **request cancellation** |
| **Reviews and ratings** | Star rating, written review, **verified-purchase** badge, and the store's replies. Only customers with a delivered order can review a product |

### 🛠️ Admin dashboard

| Area | What it does |
|---|---|
| **Dashboard** | Revenue, order counts, orders awaiting verification, low-stock alerts, recent orders |
| **Products** | Create, edit, delete. Thumbnail and gallery upload to Cloudinary. **Auto-generated variations** from attributes. Featured flag |
| **Catalogue** | Categories with sub-categories, brands and home-screen banners |
| **Coupons** | Percent or fixed discounts, minimum order, maximum discount, usage limit, one use per customer. **Duration of 12 hours, 24 hours or custom hours** with a live countdown |
| **Orders** | **Automatic verification**, manual verify or reject, status updates, approve or decline cancellations (stock returned), safe delete rules |
| **Reviews** | Reply as the store, hide or delete reviews. **Product ratings are recalculated automatically** |
| **Customers and roles** | Customer list and search. Promote or demote admins from inside the app |
| **Responsive layout** | Side navigation on desktop, icon rail on tablets, drawer on phones. One codebase |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Clients
        C["Customer app<br/>Flutter · GetX"]
        A["Admin dashboard<br/>Flutter · Web + Mobile"]
    end

    subgraph FB["Firebase (Spark / free plan)"]
        AU["Authentication"]
        R{{"Security rules"}}
        FS[("Cloud Firestore")]
    end

    CL["Cloudinary<br/>image CDN"]
    OSM["OpenStreetMap services<br/>Nominatim · Photon"]

    C --> AU
    A --> AU
    C <--> R
    A <--> R
    R <--> FS
    C -- "unsigned upload" --> CL
    A -- "upload + signed delete" --> CL
    C -- "address lookup" --> OSM
```

**Key ideas**

- **One backend, two clients.** Both apps use the same Firebase project and the same data model.
- **Security rules are the server.** Every read and write is checked against role-based rules.
- **The admin app is the trusted verifier.** It processes orders, ratings and coupon usage.
- **Business logic is pure Dart.** Pricing, stock, coupons, filters, search ranking and parsing are separated from the UI.

---

## 🔄 How an order works

This is the core of the design. Customers **never** decide prices or stock. They only send a **request**.

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer app
    participant F as Firestore
    participant A as Admin app

    C->>F: Create order request (pending) with promo code + server timestamp
    F-->>C: Live update: "Awaiting confirmation"
    A->>F: Listens to every new order
    A->>F: Start transaction: read order, live products, coupon
    Note over A,F: Re-price from the catalogue, check stock,<br/>validate the coupon, reserve stock
    A->>F: Commit: confirmed order with real total (or rejection with a reason)
    F-->>C: Live update: "Processing" (or "Cancelled: reason")
```

### Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> AwaitingConfirmation: Customer places order
    AwaitingConfirmation --> Processing: Admin verifies
    AwaitingConfirmation --> Cancelled: Rejected or cancelled
    Processing --> Shipped
    Shipped --> Delivered
    Processing --> Cancelled: Cancellation approved, stock returned
    Delivered --> [*]
```

### What the verification step guarantees

- ✅ Prices come from the **live product documents**, never from the customer's request.
- ✅ Stock is checked and reduced **inside one transaction**, so two buyers cannot take the last item.
- ✅ The order is saved with a **request id as its document id**, so a retry cannot create a duplicate.
- ✅ A promo code is validated against the **server timestamp** of the order, its usage limit, the "one use per customer" rule and the minimum order. If it is invalid, the order is still confirmed **without** the discount and the customer is told why.
- ✅ Cancelling a confirmed order **returns the stock** and the coupon use, exactly once.

---

## 🧰 Tech stack

| Area | Technology |
|---|---|
| **Framework** | Flutter, Dart, Material 3 |
| **State management and DI** | GetX, GetStorage |
| **Authentication** | Firebase Authentication (email and password) |
| **Database** | Cloud Firestore: transactions, batched writes, real-time listeners, collection-group queries |
| **Authorisation** | Firestore Security Rules (role checks, field validation, server timestamps, cross-document lookups) |
| **Images** | Cloudinary: unsigned uploads, signed deletes, automatic format and quality (`f_auto,q_auto`) |
| **Location** | `geolocator` (GPS), OpenStreetMap: Nominatim (reverse geocoding) and Photon (suggestions) |
| **UI packages** | iconsax, lottie, shimmer, carousel_slider, flutter_rating_bar, readmore, cached_network_image |
| **Networking and security** | `http`, `crypto` (request signing) |
| **Testing** | `flutter_test` (pure Dart unit tests) |
| **Hosting (optional)** | Flutter web build on any free static host |
| **Cost** | Designed to operate within Firebase Spark and Cloudinary free-tier quotas; actual availability and cost depend on usage and provider limits |

---

## 🗄️ Data model

```
Users/{uid}                         profile
 ├─ Addresses/{id}                  saved delivery addresses
 └─ Orders/{requestId}              orders (the request id is the document id)

Products/{id}                       catalogue item, brand embedded, rating average + count
 └─ Reviews/{uid}                   one review per customer per product

Categories/{id}                     with parent id for sub-categories
Brands/{id}
Banners/{id}
BrandCategory/{brandId_categoryId}  link collections for cheap category filtering
ProductCategory/{productId_categoryId}

Coupons/{CODE}                      the code is the document id
 └─ Redemptions/{uid}               who already used it

Admins/{uid}                        presence of this document = admin
Settings/cloudinary                 admin-only (key used for signed image deletes)
```

**Modelling decisions**

- The **brand is embedded** in each product for fast reads. Renaming a brand updates the copies.
- **Link collections** let category and brand filters run as simple indexed queries.
- An **order keeps a snapshot** of its address and items, so history stays correct when products or addresses change later.
- A coupon's **code is its document id**, so two coupons can never share a code.

---

## 🔐 Security model

The rules are the only server-side protection, so they were written deliberately.

| Resource | Customer | Admin |
|---|---|---|
| Catalogue (products, categories, brands, banners) | Read | Read and write |
| Own profile and addresses | Read and write | Read |
| Orders | Read own. **Create** a pending request in a strict shape (no pre-filled "verified"). Request cancellation once, before shipping | Read all, update, delete |
| Coupons | Fetch **one code by exact name**. Cannot list all codes | Full access |
| Reviews | Write **one review per product**, only if a **delivered order contains it**. Edit only stars and text | Reply, hide, delete |
| Admin settings | No access | Read and write |

**Highlights**

- Order creation requires `createdAt == request.time` (a **server timestamp**), so promo-code expiry cannot be beaten by changing the phone clock.
- Reviews use a **cross-document check**: the rules read the referenced order and confirm it is the customer's, delivered, and contains the product.
- Roles are a **document in `Admins/{uid}`** that the rules look up, so permissions are enforced on the server, not just hidden in the UI.

---

## 💡 Engineering highlights

<details>
<summary><b>1. Trustworthy orders with no server</b></summary>

The customer app only submits an order request. The admin app re-prices it from the live catalogue inside a Firestore
transaction, reserves stock and applies the coupon. A modified client that sends a fake price or total is simply
corrected, and the order shows a "Total corrected" note.
</details>

<details>
<summary><b>2. Concurrency and idempotency</b></summary>

Transactions retry automatically when two operations touch the same product, so the last item can only be sold once.
Using a client-generated request id as the order's document id makes every retry safe: a double tap or a flaky network
cannot create two orders or take stock twice. Verifying an already-verified order is a no-op, so several admin
windows can be open at once.
</details>

<details>
<summary><b>3. Coupons that are hard to cheat</b></summary>

Validity is checked against a **server timestamp** enforced by the security rules, not the device clock. Usage counts and
per-customer redemptions are written by the verifier in the same transaction as the order. Cancelling an order gives the
coupon use back, once.
</details>

<details>
<summary><b>4. Verified-purchase reviews without a back end</b></summary>

When the admin app confirms an order it stores the ordered product ids on the order. The review rules then check that the
referenced order belongs to the customer, is delivered and contains the product. The admin app keeps each product's
average rating up to date from the visible reviews.
</details>

<details>
<summary><b>5. Safe image deletion from a client</b></summary>

Cloudinary uploads work without a secret, but deleting needs a signed request. The API secret must never be delivered to a Flutter client. The current approach described in this project stores the secret in an admin-only Firestore document and makes it available to the admin app for request signing; this is a security limitation, not a recommended production pattern. Move signed deletion to a trusted server-side function and keep the secret in server-side environment configuration. The deletion workflow should also verify that no other product, category, brand or banner still uses the image URL.
</details>

<details>
<summary><b>6. Address entry that feels like a delivery app</b></summary>

A "use my current location" button reads the GPS and reverse-geocodes it into the form fields. While typing, suggestions
appear after a short debounce. Out-of-date responses are ignored, and a slow or offline service simply shows no
suggestions instead of blocking the form.
</details>

<details>
<summary><b>7. Real-time without extra plumbing</b></summary>

The order list, order details and the reviews screen use Firestore listeners, so status changes made in the admin app
show up on the customer's phone within seconds, with no manual refresh.
</details>

<details>
<summary><b>8. A subtle GetX bug, found and fixed</b></summary>

`Get.back()` closes an open snackbar **before** a dialog, so dialogs that showed a confirmation message stayed open. I
moved messages to a `ScaffoldMessenger` so the navigation stack is no longer affected.
</details>

<details>
<summary><b>9. One codebase, phone to desktop</b></summary>

The admin dashboard switches between a side navigation, a compact rail and a drawer depending on the screen width, and
runs on web, Android and iOS from the same code.
</details>

---

## 🗂️ Code organisation

The code is private. This is the structure, so you know what to expect in a walkthrough.

```
lib/
 ├─ data/
 │   ├─ repositories/   the ONLY place that talks to Firebase
 │   └─ services/       pure logic: order pricing, places parsing, Cloudinary, location
 ├─ features/
 │   └─ <feature>/
 │       ├─ controllers/  GetX controllers (state)
 │       ├─ models/       data classes, shared by both apps
 │       └─ screens/      UI
 ├─ common/               reusable widgets
 └─ utils/                constants, validators, helpers
```

**Principles**

- Screens and controllers **never call Firebase directly**. Repositories do.
- Business rules (pricing, stock, coupons, filters, ranking) are **pure Dart classes** with no Flutter or Firebase imports.
- Both apps share the same model classes, so field names cannot drift apart.

---

## 🧪 Testing

Unit tests cover the logic that has to be right:

- Order pricing, tax after discount, stock reservation, and returning stock on cancellation
- Coupon validation and discount maths, including caps and expiry boundaries
- Product filtering and sorting
- Search ranking
- Address parsing from the geocoding services
- Cloudinary URL parsing and request signing (checked against the signing example in Cloudinary's documentation)
- Rating averages from reviews

```bash
flutter test
```

---

## 🚧 Known limitations and roadmap

> **Security note:** The current client-side signing design exposes the Cloudinary API secret to the admin client. Do not use this pattern in a production deployment. Move signed operations to a trusted backend before handling real customer data.

I chose these trade-offs on purpose to stay free, and I can explain each one.

| Limitation | Why | What I would do next |
|---|---|---|
| Orders are confirmed **while an admin app is open** | No server, so the admin app is the verifier | Move verification to **Cloud Functions** (needs a paid plan) so it runs around the clock |
| **Payments are not real**: orders are created as pending | Real payments need server-side confirmation | Integrate a payment gateway with webhook confirmation |
| Product ratings update **while an admin app is open** | Same reason as above | Compute them in a Cloud Function |
| The Cloudinary secret is readable by any admin | Needed to sign deletes without a server | Hold it in a server-side function |
| No push notifications | Sending them needs a server | Firebase Cloud Messaging triggered by order status |

**Roadmap ideas:** cart and wishlist sync across devices, Google sign-in, sales analytics charts, Firebase App Check, multi-language and currency support.

---

## 📚 What I learned

- Modelling data for a **document database** and reasoning about reads, writes and denormalisation
- Writing and reasoning about **Firestore security rules**, including cross-document checks and server timestamps
- Designing for **concurrency and trust** without owning a server
- Keeping business logic **testable** by separating it from the UI
- Building **one responsive codebase** that adapts from a phone to a desktop browser
- Making deliberate **trade-offs under a hard constraint** and documenting them honestly

---

## About the developer

**Jaydeep Poojary** · Flutter Developer · Navi Mumbai, India

- Portfolio: https://jaydeep-portfolio-5yb.pages.dev/
- LinkedIn: https://www.linkedin.com/in/jaydeep-poojary-218186279
- GitHub: https://github.com/JaydeepPoojary
- Email: www.jaydeeppoojary2001@gmail.com

The source code for this project is maintained in a private repository. For a walkthrough or code discussion, please reach out through LinkedIn or email.

---

<div align="center">

**Credits:** demo product images from [DummyJSON](https://dummyjson.com) · address data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors


</div>

---

## License

All Rights Reserved.

See [LICENSE](LICENSE) for details.
