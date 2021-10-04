# **Technical Design Document**

Incremental Game Firebase

![](RackMultipart20211004-4-oohwc4_html_bf71cd7331c6ff80.gif)

## **Content version history**

| **Time** | **Ver** | **Author** | **Changes** |
| --- | --- | --- | --- |
| 26-09-2021 | 0.0 | faiznailun | Initial document |
| 27-09-2021 | 0.1 | faiznailun | Add class diagram and activity diagram. |
| 30-09-2021 | 0.1.1 | faiznailun | Fix some formats |
| 03-09-2021 | 0.1.2 | faiznailun | Change activity diagram |

## **Table of Content**
[Template Version history](https://github.com/faiznailun/DILo-Incremental-Game-Implementasi-Firebase/wiki/TDD-(Technical-Design-Document)#template)
[Content version history](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#contentVersionHistory)
[Table of Content](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#toc)

1. [Introduction](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#introduction)
2. [Technical Overview](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#technicalOverview)
 2.1. [Target System Requirements](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#targetSystem)
 2.2. [Tools Used](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#toolsUsed)
 2.3. [Engines &amp; Middleware](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#enginesAndMiddleware)
 2.4. [File Format](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#fileFormat)
 2.5. [Technical Code](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#technicalCode)
3. [Technical Feature](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#technicalFeature)
 3.1. [Unlock Resource](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#unlockResource)
 3.2. [Upgrade Level Resource](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#upgradeResource)
 3.3. [Auto-Collect Gold](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#autoCollect)
 3.4. [Tap to Collect Gold](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#tapGold)
 3.5. [Achievement](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#achievement)
 3.6. [Local Save Game](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#localSaveGame)
 3.7. [Cloud Save Game](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#cloudSaveGame)
4. [Technical Design](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#technicalDesign)
 4.1. [Class Diagram](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#classDiagram)
 4.2. [Activity Diagram](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#activityDiagram)
5. [Administrative Data](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#administrativeData)
 5.1. [Firebase](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#firebase)
6. [Other Notes](https://github.com/cloudenum/Incremental-Game-Firebase/wiki/TDD#notes)

![](RackMultipart20211004-4-ej7m7c_html_bf71cd7331c6ff80.gif)

## **1. Introduction**

Incremental Game adalah sebuah game dimana _player_ mendapatkan _Gold_ secara otomatis atau melakukan _tap-tap_ pada koin. Game ini akan mengimplementasikan konsep Singleton dalam Object Oriented Programming (OOP).

### **1.1. Purpose &amp; Objective**

Incremental Game ditargetkan untuk pemain _casual_ yang tidak ingin bermain terlalu sering melainkan hanya untuk menghabiskan waktu. Kategori permainan ini adalah _Game Idle_ dimana pemain tidak perlu melakukan apapun untuk bermain. Permainan ini bertujuan untuk meng-_upgrade_ setiap _resource_ yang ada untuk meningkatkan _level_-nya dan mendapatkan _gold_ lebih banyak dari _resource_ tersebut dengan jumlah yang sesuai _level_ dari _resource_-nya.

### **1.2. Project Scope**

Pada permainan ini akan diimplementasikan fitur-fitur berikut:

- _Unlock resource_
- _Upgrade level resource_
- _Auto-collect gold_
- _Tap to collect gold_
- _Achievement_
- _Local save game_
- _Cloud save game_

![](RackMultipart20211004-4-oohwc4_html_bf71cd7331c6ff80.gif)

## **2. Technical Overview**

### **2.1. Target System Requirements**

**Platform/OS: ** Android 4.1 API Level 16
**RAM: ** 512MB

### **2.2. Tools Used**

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Prog** | Java SDK | jdk\_v1.8.0\_291 and jre\_v1.8.0\_291-b10 |
| --- | --- | --- |
| **Prog** | Android SDK | Android API Level 30 |
| **Prog** | Unity | 2018.3.6f1 |
| **Prog** | Firebase SDK | Firebase Unity SDK |

### **2.3. Engines &amp; Middleware**

Game ini akan dibuat dengan menggunakan Unity2D game engine. UI dalam game pun akan menggunakan fitur Canvas UI dari Unity untuk mempermudah pengerjaan. Untuk fitur _save cloud_ akan menggunakan Firebase yang diakses dengan library dari Firebase Unity SDK.

### **2.4. File Format**

| **Assets** | .png | Images used in game |
| --- | --- | --- |
| **Code script** | .cs | Game script |

### **2.5. Technical Code**

**2.5.1. Technical Specification**

| **Platform:** | Android Mobile |
| --- | --- |
| **Programming language:** | C# |

## **3. Technical Feature**

### **3.1. Unlock Resource**

_Resource_ dalam game ini ada 4 macam yaitu:

- Click
- Pegawai Magang
- Pegawai Tetap
- Manager

Semua _resource_ dapat di-_unlock_ kecuali _resource_ pertama, yaitu &quot;Click&quot;. _Resource_ dapat di-_unlock_ sesuai dengan harga _unlock_-nya.

**3.1.1. Implementation 1 - Active/Deactive Game Object**

Setiap _ **resource unlock cost** _ merupakan _game object_ sehingga ketika _game object_ tersebut _active_ maka _resource_ yang mewakili _game object_ _ **resource unlock cost** _ tersebut akan ter-_unlock_.

**3.1.2 Selected Implementation**

Fitur _unlock resource_ akan menggunakan implementasi 1 karena lebih mudah dalam pengerjaannya.

### **3.2. Upgrade Level Resource**

Setiap _resource_ dapat diupgrade _level_-nya sehingga _gold_ yang didapatkan dari _resource_ itu lebih banyak

**3.2.1. Implementation 1 - Private Property**

Tingkat _level_ disimpan di dalam _property_ pada kelas masing-masing _resource_ dengan _access private_. Setiap _button_ &quot;Upgrade&quot; diklik maka _level_ dinaikkan satu.

**3.2.2. Selected Implementation**

Menggunakan _private property_ sehingga _level_ tidak dapat diubah oleh kelas lain.

### **3.3. Auto-Collect Gold**

_Player_ akan mendapatkan _gold_ secara otomatis tanpa perlu _tap_ koin setiap detik. Jumlah _gold_ yang didapatkan per detik adalah 10% dari _output gold_ normal (dengan _tap_ koin)

**3.3.1. Implementation 1 - Game Manager**

_Game manager_ akan mengeksekusi fungsi _auto-collect_ setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah _gold_ yang didapat lalu tambahkan ke _property_ total _gold_ pada _game manager_.

**3.3.2. Selected Implementation**

Karena _property_ total _gold_ memiliki _access private_ maka eksekusi _auto-collect_ harus dilakukan di dalam Game Manager.

### **3.4. Tap to Collect Gold**

_Player_ dapat men-_tap_ ikon koin pada layar untuk mendapatkan _gold_ lebih banyak. Banyaknya _gold_ yang didapat setiap _tap_ adalah total _output gold_ setiap _resource_ yang sudah ter-_unlock_. _Output_ setiap _resource_ dihitung dengan rumus
BaseOutput \* level.

**3.4.1 Implementation 1 - Tap Area**

Membuat _game object_ Tap Area yang mencakup semua area yang dapat di _tap_ oleh _player_ untuk mendapatkan _gold_. Kemudian tambahkan _event listener_ OnPointerDown

**3.4.2. Selected Implementation**

Dengan menggunakan Tap Area maka _player_ tidak harus _tap_ koin dengan sangat akurat, dengan begitu player dapat _tap_ dimana saja asal didalam Tap Area tersebut.

### **3.5. Achievement**

_Player_ akan mendapatkan _achievement_ setiap kali _unlock resource_ baru.

**3.5.1. Implementation 1 - Achievement Singleton Class**

Buat singleton untuk meng-_handle_ ketika _player unlock resource_ baru.

**3.5.2. Selected Implementation**

Untuk meng-_handle_ _achievement_ hanya diperlukan satu _instance_ saja, oleh karena itu gunakan singleton.

### **3.6. Local Save Game**

Semua _progress player_ akan disimpan di sebuah _file save game_, sehingga ketika _game_ keluar _progress_ tidak di-_reset_.

**3.6.1. Implementation 1 - PlayerPrefs**

PlayerPrefs dapat digunakan untuk menyimpan _save game_.

**3.6.2. Implementation 2 - File**

Buat _file save game_ secara manual sehingga dapat dienkripsi dengan metode apapun.

**3.6.3. Selected Implementation**

_Save game_ akan menggunakan PlayerPrefs, karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.

### **3.7. Cloud Save Game**

_Save game_ lokal akan dikirim ke _server cloud_.

**3.7.1. Implementation 1 - Firebase**

_File save game_ akan dikirim ke Storage Firebase. Implementasi ini memerlukan Firebase Unity SDK.

**3.7.2. Implementation 2 - Amazon S3 Bucket**

_File save game_ akan disimpan di cloud storage Amazon S3 Bucket

**3.7.3. Selected Implementation**

_File save game_ akan disimpan di Storage Firebase, karena lebih mudah implementasinya serta Firebase sudah didesain untuk digunakan oleh aplikasi _mobile_.

![](RackMultipart20211004-4-oohwc4_html_bf71cd7331c6ff80.gif)

## **4. Technical Design**

### **4.1. Class Diagram**

![](RackMultipart20211004-4-oohwc4_html_85f52edde2e07bb6.jpg)

### **4.2. Activity Diagram**

![](RackMultipart20211004-4-oohwc4_html_1bf69eb467cf4949.jpg)

![](RackMultipart20211004-4-oohwc4_html_bf71cd7331c6ff80.gif)

## **5. Administrative Data**

### **5.1. Firebase**

| **Email** | Send message to [faiznailun](https://github.com/faiznailun) for information. |
| --- | --- |

## **6. Other Notes**

Dokumen TDD ini digunakan untuk menyelesaikan tugas DiLo Game Academy.