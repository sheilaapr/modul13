# 📘 Modul XIII — CRUD di Flutter dengan REST API (JSONPlaceholder)

Demo lengkap **Create, Read, Update, Delete (CRUD)** di Flutter menggunakan package **`http`**, arsitektur **REST API**, parsing **JSON → Model Dart**, serta **UI interaktif** (Card, AlertDialog, TextField, SnackBar).

---

## 🔎 Ringkasan

- **Tech stack:** Flutter, `http`, `intl`, `google_fonts`, JSONPlaceholder  
- **Fitur:**  
  - Permintaan HTTP: **POST / PUT / DELETE / (GET opsional)**  
  - Asynchrony dengan **`Future`, `async`, `await`**  
  - **Model Class (`Post`)** untuk parsing JSON  
  - **Stateful UI** dengan variabel state `createdPost`  
  - UI: **Card**, **AlertDialog**, **PopupMenuButton**, **SnackBar**

---

## 🎯 Tujuan Praktikum

1. Memahami dasar operasi CRUD pada aplikasi client–server.  
2. Memahami REST API & HTTP verbs (**GET/POST/PUT/DELETE**).  
3. Menggunakan **`http`** untuk mengirim request.  
4. Menangani proses asinkron (`async/await`).  
5. Parsing **JSON → objek Dart**.  
6. Mengelola **state** pada `StatefulWidget` untuk UI dinamis.  
7. Membangun **UI interaktif**: Card, Dialog, TextField, SnackBar.

---

## 🧠 Dasar Teori (Singkat)

- **CRUD**: siklus inti aplikasi dinamis (Create, Read, Update, Delete).  
- **REST API**: komunikasi client–server via HTTP (payload **JSON**).  
- **HTTP Verbs ↔ Operasi**:  
  - `POST` → Create  
  - `GET` → Read  
  - `PUT` → Update  
  - `DELETE` → Delete  
- **Asinkron di Dart**: `Future`, `async`, `await` mencegah UI freeze.

---

## 🧰 Prasyarat

- **Software:** Flutter SDK (stable), Android Studio / VS Code (Flutter ext), internet.  
- **Dependencies (pubspec.yaml):**
```yaml
dependencies:
  flutter:
    sdk: flutter
  http: ^1.1.0
  intl: ^0.18.1
  google_fonts: ^6.1.0
