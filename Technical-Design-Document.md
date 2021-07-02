# Content version history
| Time | Ver | Author | Changes |
|------|-----|--------|---------|
|02-06-2021|1.0|Syahrul|Initial wiki|

***

## Introduction
Game incremental, juga dikenal sebagai game _clicker_ adalah game video yang gameplaynya sederhana, yaitu cukup dengan click layar gadget berulang kali. Bahkan tanpa input dari pemain pun game ini dapat berjalan secara otomatis, sehingga juga disebut game _idle_

### Purpose & Objective
Tujuan dibuatnya game ini adalah fleksibilitasnya, dimana pemain dapat memainkan game ini bahkan tanpa menyentuh layar. Objectivenya adalah memanajemen resource dimana resource dapat diperoleh sebanyak mungkin, kemudian perolehan resource dapat ditingkatkan menjadi lebih efektif & efisien dengan menukar resource yang dimilki dalam jumlah tertentu. 

### Project Scope
Pada permainan ini akan diimplementasikan fitur-fitur berikut:
* Auto Gold Collect
* Tap Gold Collect
* Resource Unlock
* Resource Level Upgrade
* Achievement
* Progress Local Save-Load
* Progress Cloud Save-Load

***

## Technical Overview
### Target System Requirements
**Platform/OS :** Android 4.2 (API Level 17)

**RAM** : 512MB

### Tools Used
| Users | Tool | Use |
|------|-----|--------|
|Prog|Unity3D|2018.3.3f1|
|prog|Java sdk|jdk_v1.8.0_152 and jre_v1.8.0|
|Prog|Visual Studio Community|2017|

### Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity3D game engine. Template project yang digunakan adalah 2D, sehingga physics dalam game juga
menggunakan fitur Physics2D dari Unity.

### File Format
| Type | Format | Explanation |
|------|-----|--------|
|Image Asset|.png|Image (sprite, texture, etc) used in game |
|Code Script|.cs|C# Game script | 
|Data|.JSON|Save data|

### Technical Code
|  |  |
|------|-----|
|**Platform**|Android Mobile|
|**Programming Language**|C#|

***

## Technical Feature
### Auto Gold Collect
Resource berupa gold secara otomatis didapatkan seiring waktu, namun jumlahnya lebih sedikit daripada mendapatkannya secara manual (tap layar).
#### Implementation 1 - GameManager
Ditambahkan didalam fungsi update pada game manager.
#### Selected Implementation
Karena tidak ada currency lain selain gold, misalnya silver atau copper, serta gold perlu diakses secara mudah karena merupakan elemen utama.

### Tap Gold Collect
Resource berupa gold didapatkan dengan tap layar.
#### Implementation 1 - GameManager
Ditambahkan kedalam fungsi pada game manager dengan me-reference input dari UI button.
#### Implementation 2 - Tap area
Tambahkan script pada UI area tap, kemudian akses fungsi GameManager untuk merubah value.
#### Selected Implementation
Tap area, karena akses ke game manager lebih mudah karena access modifier script manager tersebut static.

### Resource Unlock
Membuka resource, perolehan dari setiap gold collect meningkat drastis.
#### Implementation - Resource
Jenis resource diatur melalui gamemanager
#### Selected Implementation
Menggunakan class resource, karena perbedaan resource satu dengan lainnya tidak signifikan.

### Resource Level Upgrade
Meningkatkan resource tertentu, perolehan dari gold collect meningkat.
#### Implementation - Resource
Jenis resource diatur melalui gamemanager
#### Selected Implementation
Menggunakan resource, karena perbedaan resource satu dengan lainnya tidak signifikan

### Achievement
Penghargaan yang diberikan ketika pemain berhasil mencapai kondisi tertentu, yang akan diimplementasikan disini adalah jumlah gold dan status dari resource.
#### Selected Implementation
Melalui gameManager, instansiasi controller untuk resource class didalamnya 

### Progress Local Save-Load
Menyimpan progress permainan secara internal sehingga tidak diperlukan pemakaian data internet. Namun ketika data aplikasi pada perangkat dihapus, maka progress akan hilang.
#### Implementation 1 - PlayerPrefs
Menyimpan data kedalam cache
#### Implementation 2 - JSON
Menyimpan data kedalam JSON
#### Selected Implementation
Menggunakan JSON, sehingga dapat sekaligus digunakan untuk cloud save. Selain itu, playerPrefs tidak cocok digunakan untuk menyimpan progress.

### Progress Cloud Save-Load
Menyimpan progress permainan secara eksternal sehingga diperlukan pemakaian data internet. Ketika data aplikasi pada perangkat dihapus, maka progress tetap dapat dilanjutkan apabila tersedia koneksi.
#### Selected Implementation
Menggunakan Firebase sdk, karena mudah diimplementasikan, terdapat sdk jenis lainnya, serta tersedia gratis

***
