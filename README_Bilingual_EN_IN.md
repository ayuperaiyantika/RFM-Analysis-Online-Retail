# RFM-Analysis-Online-Retail

*(Bilingual Version – English & Indonesian)*

---

### **Business Understanding / Pemahaman Bisnis**

* **Problem / Masalah:**
  Only have basic customer data but want to know customer behaviour to plan marketing strategy accordingly.
  *Hanya memiliki data pelanggan dasar namun ingin memahami perilaku pelanggan untuk merencanakan strategi pemasaran yang tepat.*

* **Question / Pertanyaan:**
  How to understand customer behaviour to plan marketing strategy accordingly?
  *Bagaimana cara memahami perilaku pelanggan untuk merencanakan strategi pemasaran yang sesuai?*

* **Measure / Ukuran Keberhasilan:**
  A well-clustered customer base based on the basic data that we have.
  *Pelanggan yang dikelompokkan dengan baik berdasarkan data dasar yang dimiliki.*

---

### **Data Understanding / Pemahaman Data**

![1](https://user-images.githubusercontent.com/35904444/102911291-68e88800-44ae-11eb-8a67-3b6aab597461.PNG)

---

### **Data Cleaning and Preparation / Pembersihan dan Persiapan Data**

![2](https://user-images.githubusercontent.com/35904444/102911455-a77e4280-44ae-11eb-98bc-32cf203ae905.PNG)

---

### **Exploratory Data Analysis (EDA) / Analisis Data Eksploratif**

* 80% of total sales come from customers located in the **United Kingdom**.
  *80% hasil penjualan berasal dari pelanggan yang berasal dari negara **United Kingdom**.*

![3](https://user-images.githubusercontent.com/35904444/102911854-37bc8780-44af-11eb-93d1-77fdfc8b6aac.PNG)

* **Top 10 Customers with Highest Spending (Monetary Value)**
  *10 Pelanggan dengan Pengeluaran Tertinggi (Monetary Value)*

![4](https://user-images.githubusercontent.com/35904444/102912043-89fda880-44af-11eb-90fd-ef1bd656943f.PNG)

* **Top 10 Items Contributing to Overall Sales**
  *10 Produk dengan Kontribusi Penjualan Tertinggi*

![5](https://user-images.githubusercontent.com/35904444/102912046-8b2ed580-44af-11eb-95c3-fb6b740c147b.PNG)

* **Top 10 Items Sold**
  *10 Produk dengan Jumlah Penjualan Terbanyak*

![6](https://user-images.githubusercontent.com/35904444/102912049-8bc76c00-44af-11eb-8eb2-d8acac23ec30.PNG)

---

### **Data Modelling / Pemodelan Data**

Clustering is performed based on three main RFM metrics:
*Clustering dilakukan berdasarkan tiga metrik utama RFM:*

> **R (Recency):** Number of days since last purchase
> *Jumlah hari sejak pembelian terakhir*

![7](https://user-images.githubusercontent.com/35904444/102912808-76067680-44b0-11eb-8b1e-939c5a04b60c.PNG)

> **F (Frequency):** Number of transactions
> *Jumlah transaksi*

![8](https://user-images.githubusercontent.com/35904444/102912814-77d03a00-44b0-11eb-982f-eaf986bca622.PNG)

> **M (Monetary):** Total transaction amount
> *Total jumlah nilai transaksi*

![9](https://user-images.githubusercontent.com/35904444/102912825-7a329400-44b0-11eb-9724-88b07f094fdf.PNG)

---

### **Conclusion / Kesimpulan**

#### **1. Core – Your Best Customers / Pelanggan Terbaik Anda**

* **RFM Score:** 222
* **Who They Are / Deskripsi:** Highly engaged customers who have bought the most recent, most often, and generated the most revenue.
  *Pelanggan yang sangat aktif, sering membeli, dan memberikan pendapatan tertinggi.*

![10](https://user-images.githubusercontent.com/35904444/102914090-5f611f00-44b2-11eb-80fe-668c563fad57.PNG)

---

#### **2. Loyal – Your Most Loyal Customers / Pelanggan Paling Setia**

* **RFM Score:** X2X
* **Who They Are / Deskripsi:** Customers who buy the most often from your store.
  *Pelanggan yang paling sering berbelanja di toko Anda.*

![11](https://user-images.githubusercontent.com/35904444/102914332-b2d36d00-44b2-11eb-9911-bf6a8e1cdeab.PNG)

**Most Loyal Customer by CustomerID / Berdasarkan CustomerID**
![12](https://user-images.githubusercontent.com/35904444/102914338-b4049a00-44b2-11eb-8a49-40e63c9b5138.PNG)

**Most Loyal Customer by Membership / Berdasarkan Membership**
![13](https://user-images.githubusercontent.com/35904444/102914342-b49d3080-44b2-11eb-9482-01627c486286.PNG)

---

#### **3. Whales – Highest Paying Customers / Pelanggan dengan Pengeluaran Tertinggi**

* **RFM Score:** XX2
* **Who They Are / Deskripsi:** Customers who generate the most revenue.
  *Pelanggan yang memberikan kontribusi pendapatan terbesar.*

![14](https://user-images.githubusercontent.com/35904444/102914688-4442df00-44b3-11eb-9001-2a91a2be20fe.PNG)

**By CustomerID / Berdasarkan CustomerID**
![15](https://user-images.githubusercontent.com/35904444/102914692-460ca280-44b3-11eb-864b-fbd3894bdec6.PNG)

**By Membership / Berdasarkan Membership**
![16](https://user-images.githubusercontent.com/35904444/102914694-46a53900-44b3-11eb-85b0-9c18ae385cbb.PNG)

---

#### **4. Rookies – Newest Customers / Pelanggan Baru**

* **RFM Score:** 20X
* **Who They Are / Deskripsi:** First-time buyers on your site.
  *Pelanggan baru yang baru melakukan pembelian pertama kali.*

![17](https://user-images.githubusercontent.com/35904444/102915100-d3e88d80-44b3-11eb-8a0a-1a9a1baa41bb.PNG)

**By CustomerID / Berdasarkan CustomerID**
![18](https://user-images.githubusercontent.com/35904444/102915104-d5b25100-44b3-11eb-9e2f-046f7b8c4f08.PNG)

**By Membership / Berdasarkan Membership**
![19](https://user-images.githubusercontent.com/35904444/102915093-d21eca00-44b3-11eb-9bb2-5c7914e661a6.PNG)

---

#### **5. Slipping – Once Loyal, Now Gone / Pernah Setia, Sekarang Tidak Aktif**

* **RFM Score:** 00X
* **Who They Are / Deskripsi:** Great past customers who haven’t bought in a while.
  *Pelanggan yang dulunya aktif dan bernilai tinggi, namun sudah lama tidak bertransaksi.*

![20](https://user-images.githubusercontent.com/35904444/102915805-f9c26200-44b4-11eb-99d5-f3b33a339d47.PNG)

**By CustomerID / Berdasarkan CustomerID**
![21](https://user-images.githubusercontent.com/35904444/102915810-fb8c2580-44b4-11eb-8650-e1fb661d1c65.PNG)

**By Membership / Berdasarkan Membership**
![22](https://user-images.githubusercontent.com/35904444/102915812-fcbd5280-44b4-11eb-808c-bb970a6248ac.PNG)

---

#### **6. Regular – Common Behaviour Customers / Pelanggan dengan Perilaku Rata-Rata**

* **RFM Score:** Remaining Scores
* **Who They Are / Deskripsi:** Customers who have average metrics across RFM scores.
  *Pelanggan dengan perilaku umum dan rata-rata pada semua metrik RFM.*

![23](https://user-images.githubusercontent.com/35904444/102915816-fd55e900-44b4-11eb-85d6-502a46e3550e.PNG)

**By CustomerID / Berdasarkan CustomerID**
![24](https://user-images.githubusercontent.com/35904444/102915818-fdee7f80-44b4-11eb-9f8b-8f946ee71fab.PNG)

**By Membership / Berdasarkan Membership**
![25](https://user-images.githubusercontent.com/35904444/102915820-fe871600-44b4-11eb-8608-f6852ca7aaa4.PNG)

---

#### **7. RFM Segments / Segmentasi RFM**

![26](https://user-images.githubusercontent.com/35904444/102915825-ffb84300-44b4-11eb-9a01-97297d188666.PNG)

---

### **Tools and Libraries Used / Alat dan Pustaka yang Digunakan**

| Tool / Library             | Function / Fungsi                                                                                                                 |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Python**                 | Main programming language used for data processing and modelling. / Bahasa pemrograman utama untuk pemrosesan dan pemodelan data. |
| **Pandas**                 | Data manipulation and analysis. / Manipulasi dan analisis data.                                                                   |
| **NumPy**                  | Numerical and mathematical operations. / Operasi numerik dan matematika.                                                          |
| **Matplotlib & Seaborn**   | Data visualization. / Visualisasi data.                                                                                           |
| **Scikit-learn (sklearn)** | Clustering (K-Means) and RFM model analysis. / Clustering (K-Means) dan analisis model RFM.                                       |
| **Jupyter Notebook**       | Interactive analysis environment. / Lingkungan analisis interaktif.                                                               |

---
