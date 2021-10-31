# **Technical Design Document**

### **[Incremental Game Firebase sederhana]**

<a name="version"><a>
# **Content version history**

| **Time** | **Ver** | **Author** | **Changes** |
| --- | --- | --- | --- |
| **05-10-2021** | 1.0 | Ilham | Initial Document |
| **26-10-2021** | 1.1 | Cahya | Penambahan fitur: local save dan cloud save untuk user progress dan google analytics. |

<a name="toc"><a>
# Table of Contents
- [Template Version history1](#version)
- [Content version history2](#version)
- [Table of Content](#toc)
- [1. Introduction](#intro)
- [2. Technical Overview](#to)
  + [2.1 Target System Requirements](#tsr)
  + [2.2Tools Used](#tu)
  + [2.3Engines &amp; Middleware](#em)
  + [2.4File Format](#fm)
  + [2.5Technical Code](#tc)
- [3. Technical Feature](#tf)
  + [3.1 Fitur Save/Load User Progress (Local) ](#sl)
  + [3.1 Fitur Save/Load User Progress (Cloud) ](#sc)
- [4. Technical Design](#td)
  + [4.1 Class Diagram](#cd)
  + [4.2 Activity Diagram](#acd)
- [5. Administrative Data](#ad)
  + [5.1 Other](#ot)
- [6. Reusable Codes](#rc)
  + [6.1 Game Manager Module](#gmm)
- [7. Other Notes](#on)

<a name="intro"><a>
# 1. **Introduction**

Incremental Game, adalah sebuah game dikenal sebagai game klik, game klik (di PC), atau game klik (pada game seluler), yang di mana pemain melakukan tindakan sederhana, seperti mengetuk layar berulang kali. Dan menggunakan Firebase pada game incremental untuk menerapkan implementasi dan juga analisis cloud di Unity. Cloud Save adalah fungsi yang mirip dengan Local Save,akan tetapi menggunakan server untuk menyimpannya, sedangkan Analytics adalah fungsi untuk merekam data apa pun tentang perilaku pemain dan dapat digunakan sebagai alat yang disediakan oleh Firebase untuk menganalisis konten terkait game .

## 1.1 **Purpose &amp; Objective**

Incremental Game ini ditujukan untuk pemain kasual, terutama pemain game point-and-click, yang dapat memainkan game ini di waktu luang atau waktu luang mereka. Dan dapatkan koin emas. Selain membuka prestasi. Meskipun penyimpanan cloud adalah fungsi yang mirip dengan penyimpanan lokal, penyimpanan kemajuan pengguna menggunakan server sebagai lokasi penyimpanan. Dan analisis adalah fungsi yang digunakan untuk merekam data apa pun tentang perilaku pemain.

## 1.2 **Project Scope**

_Pada Game ini akan di implementasikan fitur-fitur berikut:_

- _Setiap klik dapatkan koin untuk meningkatkan level Anda, dan Anda juga dapat membuka kunci pencapaian_ 
- _Mengimplementasikan data analytics dari Firebase menggunakan menu cloud dan juga menu local._
- _Menambahkan tambahan koin ketika kita mengupgrade di setiap achievement yang berbeda._

<a name="to"><a>
# 2. **Technical Overview**
 <a name="tsr"><a>
  ##  2.1  **Target System Requirements** 

**Platform/OS** : Android

**RAM** : 512MB
<a name="tu"><a>
##  2.2 **Tools Used**

| **Users** | **Tool** | **Use** |
| --- | --- | --- |
| **Prog** | Java SDK | **jdk\_v1.8.0 and jre\_v1.8.0** |
| **Prog** | Unity | **Ver 2018.3.3f1** |
| **Service** | Firebase SDK | **Sdk\_8.3.0** |
<a name="em"><a>
##  2.3 **Engines &amp; Middleware**

<a name="fm"><a>
###  2.4 **File Format**

| **File type** | **Extension** | **Description** |
| --- | --- | --- |
| **Assets** | .png | Gambar yang di gunakan untuk game |
| **Code Scrip** | .cs | Game Script |
| **Sound** | .mp3/wav | Backsound in game |

<a name="tc"><a>
##   2.5 **Technical Code**
###     2.5.1 **Technical specification**

| **Type** | **Description** |
| --- | --- |
| **Platform:** | Android Mobile |
| **Programming language:** | C# |

<a name="tf"><a>
# 3. **Technical Feature**
<a name="sl"><a>
###  3.1 **Fitur Save/Load User Progress (Local)**
Simpan kemajuan pengguna selama permainan dan letakkan di penyimpanan lokal
#### 3.1.1 **Implementation 1 – Setup User Progress Data dan User Data Manager**
Membuat script UserProgressData untuk membuat object yang berguna untuk menyimpan progress user, UserDataManager untuk mengatur script UserProgressData agar bisa disimpan ke local player dan dapat di-load.
#### 3.1.2 **Implementation 2 – Membuat Scene Loading dan Melakukan Save/Load Gold dan Resources Data Elemen ke Game**
membuat script LoadingController yang berfungsi untuk memanggil fungsi load pada UserDataManager dan memasukkan ke button untuk membuka scane Gameplay, mengubah fungsi total gold, menambahkan index dan mengubah variable level pada ResourceController.
#### 3.1.3 **Selected Implementation**
Membuat dua area yaitu area tap dan area resource sehingga player dapat melakukan tap di luar gambar coin sehingga menambah keleluasaan dalam bermain

<a name="sc"><a>
###  3.2 **Fitur Save/Load User Progress (Cloud)**
Fitur Cloud Save sama seperti Local Save, namun yang berbeda Cloud save untuk menyimpan progress user menggunakan server sebagai tempat penyimpanannya,tidak disimpan pada penyimpanan local, dan perlu sambungan internet.

#### 3.2.1 **Implementation 1 – Setup Firebase SDK dan SDK Analytics**
mengubah target build menjadi Android Membuat Firebase Account dan membuat project di Firebase, lalu mengimport Firebase SDK dan SDK Analytics ke Project Unity.

#### 3.2.2 **Implementation 2 – Setup Storage Dashboard dan Download Progress dari Cloud**
Melakukan persiapan setup storage pada firebase lalu menambahkan script UserDataManager uang berfungsi untuk load data dari cloud. selanjutnya menambahkan sebuah parameter true yang berguna untuk pemanggilan setiap save yang bersifat penting. dan Jika diplay dan sudah terkoneksi ke internet, maka sudah bisa untuk menyimpan dan me-load data dari cloud. jika sudah berhasil cloud di-upload, maka akan muncul pada Storage Firebase.

#### 3.2.3 **Selected Implementation**

pembuatan fitur save/load user progress pada cloud bertujuan agar player bisa menyimpan pada penyimpanan cloud yang menggunkan server Firebase untuk tempat penyimpanannya, sehingga player dibutuhkan koneksi internet untuk melakukan save/load dengan cloud. dan dapat melihat data player di analytics.
<a name="td"><a>
# 4. **Technical Design**
<a name="cd"><a>
## 4.1 **Class Diagram**
![Class Diagram](https://i.ibb.co/JHStzgV/Class-Diagram.png)
<a name="acd"><a>
## 4.2 **Activity Diagram**
![Activity Diagram](https://i.ibb.co/5Bzp85B/Untitled-Diagram-drawio.png)

<a name="ad"><a>
# 5. **Administrative Data**
<a name="sr"><a>
##  5.1 **Server**

<a name="ot"><a>
##  5.3 **Other**

| Item | Value | Note |
| --- | --- | --- |
|Firebase Account | ilhamcahyaaldaffa@gmail.com | Akun gmail firebase |
| Username | Ayesir19 | Username Firebase |
| Password | Gilabgt1234 | Password Firebase |

<a name="rc"><a>
# 6. **Reusable Codes**
<a name="gmm"><a>
###  6.1 **Game Manager Module**
###    6.1.1 **Description**
Modul ini AchivmentController digunakan untuk mnambahkan hadiah setlah membuka level selanjutnya edangkan ResourcController di gunakan untuk membuka level-level yang ada di dalam game terebut AchivementController.cs ResourceController.cs
Script GameManager.cs
###    6.1.2 **How to Use**
jika terdapat dimana kondisi membuka level selanjutnya maka kita akan mendapatkan bonus coin dari stelah membuka level selanjutnya.

<a name="on"><a>
# 7. **Other Notes**
Modul ini digunakan untuk panduan pada game Incremental

***
