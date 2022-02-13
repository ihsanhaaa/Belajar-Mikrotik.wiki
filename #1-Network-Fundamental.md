# 1. Pengenalan IP Address dan Subnetting

### a. Jaringan

Jaringan atau networking adalah komunikasi antara 2 komputer atau lebih yang saling terhubung, komputer jika ingin berkomunikasi dengan komputer lain menggunakan IP address.

contoh:

> PC1 --------------------- PC2

> 192.168.1.1 ------------- 192.168.1.2

### b. Subnetting 

Subnetting bertujuan untuk menentukan prefix yang paling efektif

> 192.168.1.1/24

> 192.168.1.1 -> ip address

> /24 -> prefix (menunjukkan jumlah ip yang mungkin digunakan)

jika prefix /24 maka jumlah ip yang digunakan sebanyak 256, jika prefix /26 maka jumlah ip yang dapat digunakan sebanyak 64

**Studi Kasus 1:**

Soal

> 192.168.1.10/25

Jawaban

> - **Total IP** = 32 (IP Address terdiri atas 32 bit, sudah paten) - prefix -> 32 - 25 = 7 -> 2^prefix -> 2^7 = **128**

> - **Subnetmask** = Representasi dari prefix

> Mikrotik -> prefix

> Cisco -> subnetmask

> Windows -> subnetmask

> Rumus untuk mencari subnetmask = 256 (karena angka pada ipv4 mulai dari 0-255, jadi totalnya 256) - Total IP -> 256 - 128 = 128 -> **255.255.255.128**


> - **IP Network** (IP Pertama) = **0** (ip pertama selalu 0, karena angka pada ipv4 mulai dari 0 dan diakhiri 255) **128** 256 (karena angka pada ipv4 diakhiri 255 sehingga 256 tidak masuk kategori) -> **192,168.1.0**

> - **IP Broadcast** (IP Terakhir) = **127** **255** (untuk mencari ip broadcast ip network - 1) -> **192.168.1.127**

>  IP Network dan IP Broadcast tidak akan pernah bisa digunakan, tapi yang bisa digunakan yaitu setelah ip network dan ip broadcast (ip range)

> - **IP Range** (IP yang bisa digunakan) = **192.168.1.1 - 192.168.1.126**


***


**Studi Kasus 2:**

Soal

> 172.16.10.100/26

Jawaban

> - **Total IP** = 32 - prefix -> 32 - 26 = 6 -> 2^6 = **64**

> - **Subnetmask** = 256 - Total IP -> 256 - 64 = 192 -> 255.255.255.192

> - **IP Network** (IP Pertama) = 0  _64_  128  192  256 -> **172.16.10._64_** (karena 172.16.10._100_ berada pada blok subnet kedua)

> - **IP Broadcast** (IP Terakhir) = 63  _127_  191  255 -> **172.16.10._127_** (karena 172.16.10._100_ berada pada blok subnet kedua)

> - **IP Range** (IP yang bisa digunakan) = **172.16.10.65 - 172.16.10.126**


***


**Studi Kasus 3:**

Soal

> 10.10.10.70/28

Jawaban

> - **Total IP** = 32 - prefix -> 32 - 28 = 6 -> 2^4 = **16**

> - **Subnetmask** = 256 - Total IP -> 256 - 16 = 240 -> 255.255.255.240

> - **IP Network** (IP Pertama) = 0  16  32  48  64  80 -> **10.10.10.64**

> - **IP Broadcast** (IP Terakhir) = 5  31  47  63  79  - -> **10.10.10.79**

> - **IP Range** (IP yang bisa digunakan) = **10.10.10.65 - 10.10.10.78**

# 2. IP Public vs IP Private

IP Public -> IP yang bisa diakses dari manapun, misal google, fb, ig. setiap website tersebut memiliki IP Public, karena kita bisa mengaksesnya 

darimanapun melalui hp yang terkoneksi dengan internet 

IP Private -> IP yang hanya bisa diakses dari jaringan lokal

Range IP Private:

10.0.0.0 - 10.255.255.255

172.16.0.0 - 172.31.255.255

192.168.0.0 - 192.168.255.255

note: selain dari IP diatas adalah IP Public, setup jaringan lokal -> pastikan ip yang digunakan adalah ip private


# 3. OSI Layer

![osi-layer](https://user-images.githubusercontent.com/64933556/153741139-15904230-7f32-47d1-86a5-8d09bb3d2e52.jpg)

a. pada layer pertama ada namanya **Physical**, salah satu contoh perangkat dalam layer Physical yaitu hub.

hub -> menghubungkan beberapa komputer yang dalam satu subnet

b. pada layer kedua ada namanya **Data Link**, salah satu contoh perangkat dalam layer Physical yaitu switch.

hub -> menghubungkan beberapa komputer yang dalam satu subnet

perbedaan hub dan swicth: hub -> jika komputer mengirim suatu data, data tersebut akan di kirim ke seluruh komputer yang ada, swicth -> jika komputer mengirim suatu data, data tersebut hanya akan di kirim ke tujuannya saja.


c. pada layer ketiga ada namanya **Network Layer**, salah satu contoh perangkat dalam layer Physical yaitu router

router -> menghubungkan beberapa komputer yang berada dalam blok subnet yang berbeda




