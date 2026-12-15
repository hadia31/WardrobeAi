# 👗 WardrobeAI — Smart Digital Closet & AI Outfit Stylist

**WardrobeAI** is a modern Android application built with **Kotlin**, **XML**, and **Room Database** that helps users organize their digital wardrobe, track live weather in **Rawalpindi, Pakistan**, and receive smart daily outfit recommendations.

---

## ✨ Key Features

* **🌤️ Live Weather & Smart Style Tips:** Integrates with the **Open-Meteo Weather API** using **Retrofit** to display real-time temperatures for Rawalpindi and suggest weather-appropriate clothing (with automatic offline fallback support).
* **🧥 Digital Closet Organizer:** Capture clothing items using your device camera, categorize them by type and season, and browse them in a clean two-column visual grid powered by **Glide**.
* **📅 Daily & Time-of-Day Outfit Planner:** Interactive weekly calendar strip and time-of-day selector (**Night**, **Now**, **Day**, **Evening**) that dynamically updates styling advice.
* **✨ Saved Outfits & Lookbook:** Create, manage, and organize custom outfit combinations for the week using **RecyclerView** and local persistence.
* **🔍 Instant Wardrobe Search:** Quickly filter clothes by item name, category, or season with a built-in search dialog.
* **💾 Offline-First Storage:** Powered by **Android Room Database** and **Kotlin Coroutines** for fast, reliable local storage without needing an active internet connection.

---

## 🛠️ Tech Stack & Libraries

| Layer | Technology / Library |
| :--- | :--- |
| **Language** | Kotlin |
| **UI & Layouts** | XML, Material Design 3, Custom Vector Drawables |
| **Local Database** | Room Database (`room-runtime`, `room-ktx`, KSP) |
| **Networking & API** | Retrofit 2, Gson Converter, Open-Meteo REST API |
| **Asynchronous Tasks** | Kotlin Coroutines & Android Lifecycle (`lifecycleScope`) |
| **Image Loading** | Glide |

---

## 📂 Project Structure

```text
com.example.wardrobeai/
├── MainActivity.kt              # Home screen, live weather, calendar strip & closet grid
├── AddClothActivity.kt          # Camera capture & adding new clothing items
├── OutfitsActivity.kt           # Weekly outfit planner & reminders
├── ClosetGridAdapter.kt         # GridView adapter for displaying wardrobe items
├── OutfitRecyclerAdapter.kt     # RecyclerView adapter for saved outfit cards
├── AppDatabase.kt               # Room database singleton instance
├── ClothDao.kt                  # Data Access Object for CRUD operations
├── ClothItem.kt                 # Room entity representing a wardrobe item
└── WeatherClient.kt             # Retrofit client & Open-Meteo API service
```

---

## 🚀 How to Run the Project

1. **Clone or Download** this repository to your computer.
2. Open the project in **Android Studio** (Ladybug / Meerkat or newer with JDK 11+).
3. Allow **Gradle Sync** to download the required dependencies.
4. Connect an Android device (API 24+) via USB debugging or start an Android Emulator.
5. Click **Run (`▶`)** to build and launch **WardrobeAI**.

---

## 👩‍💻 Author

* **Hadia Javed** — [@hadia31](https://github.com)
