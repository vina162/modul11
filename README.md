# 🕌 Tasbih Digital GetX App

A modern Flutter application that functions as a *Digital Tasbih Counter*, built using *GetX* for efficient *state management*.  
This app provides a minimalist interface and smooth performance for counting dhikr or repetitive prayers digitally.

---

## 🌙 Overview

The *Tasbih Digital GetX* app is designed to simplify dhikr counting through an intuitive interface.  
Using *GetX*, it ensures reactive UI updates without the need for manual state management.

---

## 🧩 Features

✅ Real-time counter updates with GetX  
✅ Simple, clean, and lightweight UI  
✅ Material 3 design with green-themed color palette  
✅ Supports easy state management without `setState()`  
✅ Highly responsive for both Android and iOS  

---

## 🧱 Project Structure

```
lib/
├── main.dart        # Entry point using GetMaterialApp
└── view/
    └── home.dart    # Main screen with counter and reset buttons
```

---

## ⚙️ How It Works

### 1️⃣ Entry Point (`main.dart`)
- The app starts with `MyApp`, which wraps the app inside *GetMaterialApp* — enabling GetX routing and reactivity.  
- The theme uses *Material 3* with a green seed color for a calm Islamic aesthetic.

```dart
return GetMaterialApp(
  debugShowCheckedModeBanner: false,
  title: 'Tasbih Digital GetX',
  theme: ThemeData(
    colorScheme: ColorScheme.fromSeed(seedColor: Colors.green),
    useMaterial3: true,
  ),
  home: Home(),
);
```

---

## 💡 Code Explanation

- *GetMaterialApp* replaces the standard `MaterialApp` to enable GetX features.  
- The *Home()* widget (from `view/home.dart`) handles the main Tasbih counter logic — typically containing:
  - A counter display
  - Increment and reset buttons
  - Reactive updates managed by a *GetX Controller*

---

## 🖥️ UI Preview

```
-----------------------------------------
|           Tasbih Digital              |
|---------------------------------------|
|             🕋  Counter: 0            |
|                                       |
|       [ + ]     [ 🔄 Reset ]          |
|---------------------------------------|
```

---

## 🧰 Tech Used

- *Flutter SDK*
- *Dart*
- *GetX (State Management)*
- *Material 3 Design*
- *Stateless Widgets with Reactive Logic**\

---

## 🧠 Summary

This project demonstrates:
- The simplicity of *GetX* for reactive UI development  
- The use of *modern Flutter theming* with Material 3  
- How to build an elegant *digital Tasbih app* with minimal code  

It serves as an excellent example for students learning *state management* and *Flutter clean architecture*.

---

✨ *Built with Flutter — Fast, Reactive, and Beautiful.*
