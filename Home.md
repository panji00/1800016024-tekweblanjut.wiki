Welcome to the 1800016024-tekweblanjut wiki!

Kita akan membuat aplikasi pertama dengan CI 4. 
- Pertama, dibuat Controller dengan nama
Login kemudian dibuat View untuk Controller tersebut. Semua controller yang kita buat di CI
adalah turunan atau extends dari Controller.
Langkah Pertama yaitu membuat Database praktikum dan tabel user sebagai berikut;

![image](https://user-images.githubusercontent.com/62321290/87164210-b3a48800-c2f2-11ea-8968-f5cbf4323d69.png)

lalu kemudian isi database tersebut seperti berikut;

![image](https://user-images.githubusercontent.com/62321290/87164300-d3d44700-c2f2-11ea-9c08-f127c380efbf.png)

- Konfigurasi database
Cara 1. Ubah konfigurasi database di “app/Config/Database.php” sesuaikan host, nama
database, user nama, password, dst.

![image](https://user-images.githubusercontent.com/62321290/87164729-5230e900-c2f3-11ea-8f19-656a0c7d6dfb.png)

- Membuat Model
Buat file model dengan nama M_user.php di folder ‘app/Models’, kemudian masukin kodenya sebagai berikut;

![image](https://user-images.githubusercontent.com/62321290/87165358-3d088a00-c2f4-11ea-9843-9c6a65217490.png)

- Membuat Controller
Buat file controller dengan nama User.php di folder ‘app/Controllers’

![image](https://user-images.githubusercontent.com/62321290/87165742-c3bd6700-c2f4-11ea-987a-e9430cd9b75b.png)

- Membuat View
Buat file view dengan nama user_form.php di folder ‘app/Views’, untuk tampilan pada form tersebut saya menggunakkan template dari Bootstap
kemudian copy kodingan pada starter template pada user_form sebagai berikut;

![image](https://user-images.githubusercontent.com/62321290/87166302-92916680-c2f5-11ea-8e0b-1255d5986b91.png)

- lalu kita membuka projek yg sudah kita buat
pertama buka cmd lalu ketikan codenya sebagai berikut;
![image](https://user-images.githubusercontent.com/62321290/87166702-22371500-c2f6-11ea-9ebd-cb1713b92a83.png)

kemudian kita akses localhost:8080 terlebih dahulu untuk memastikan CI.4 bisa dibuka

![image](https://user-images.githubusercontent.com/62321290/87166945-78a45380-c2f6-11ea-903a-a67c903e751d.png)

lalu kita akses akses projek kita dengan membuka url localhost:8080/Login maka tampilannya akan seperti ini;

![image](https://user-images.githubusercontent.com/62321290/87167108-aab5b580-c2f6-11ea-9c94-7d11045e7f74.png)

- membuat Action Pada tampilan form 
kita membutuhkan action agar saat kita memngakses form bisa diarahkan ke login sebegai berikut;

![image](https://user-images.githubusercontent.com/62321290/87167665-860e0d80-c2f7-11ea-9fb9-b41aebafd84a.png)

- lalu kita buat function pada Login
Dengan nama login_action yang akan mengambil input yang diisi oleh user sebagai berikut;

![image](https://user-images.githubusercontent.com/62321290/87168034-1a787000-c2f8-11ea-90e8-7c979070bfea.png)

- kemudian kita membuat halaman yang bisa tampil ketika user berhasil login 
kita buat terlebih dahulu view_user disini saya menggunkan boostrap lagi dengan jumbotron sebegai berikut;

![image](https://user-images.githubusercontent.com/62321290/87168917-61b33080-c2f9-11ea-986c-b5d7ef57bec8.png)

- lalu membuat Controlernya untuk menampilkan view pada halaman view_user sebgai berikut;

![image](https://user-images.githubusercontent.com/62321290/87169393-1cdbc980-c2fa-11ea-9237-ef57485025d0.png)

- kemudian kita lihat hasilnya dengan mengakses localhost:8080/User 

![image](https://user-images.githubusercontent.com/62321290/87169623-7643f880-c2fa-11ea-86d3-665b6c164857.png)

- kemudian kita mencoba membuka projek kemudia memasukan input yg benar

![image](https://user-images.githubusercontent.com/62321290/87171642-274b9280-c2fd-11ea-9227-1ea15e5ee5f2.png)

maka hasilnya akan seperti ini 

![image](https://user-images.githubusercontent.com/62321290/87171879-86a9a280-c2fd-11ea-80bd-c96cb77ad31d.png)

- kemudian kita menampilkan halaman ketika user salah meng imputkan data 
pertama kita buka Login.php, ketika user mengimputkan data maka muncul pesan username/password salah kodenya sebagai berikut;

![image](https://user-images.githubusercontent.com/62321290/87172281-31ba5c00-c2fe-11ea-96a0-95441abe6fd0.png)

kemudian kita tampilkan pada user_form kodenya sebagai berikut;

![image](https://user-images.githubusercontent.com/62321290/87172685-ccb33600-c2fe-11ea-9d96-1ffaaf60949c.png)

lalu kita buka lagi Login pada browser kemudian inputkan data yg salah

![image](https://user-images.githubusercontent.com/62321290/87172388-5f9fa080-c2fe-11ea-83af-437866cae364.png)

maka hasilnya seperti diatas

- membuat logout 
pertama kita masuk dulu pada login kemudian masukan kodenya sebagai berikut;

![image](https://user-images.githubusercontent.com/62321290/87172906-2ca9dc80-c2ff-11ea-9404-b5d27e20138f.png)

kemudian masuk pada bagian user_view kita tambahkan kode sebagai berikut;

![image](https://user-images.githubusercontent.com/62321290/87173103-709ce180-c2ff-11ea-8fed-3648cbb28647.png)

Ketika user mengklik bagian logout maka secara automatis kembali kehalaman login

![image](https://user-images.githubusercontent.com/62321290/87173423-ee60ed00-c2ff-11ea-9729-cc26c197b90d.png)

![image](https://user-images.githubusercontent.com/62321290/87173457-fcaf0900-c2ff-11ea-9631-015c9e32fbba.png)

- kemudian bagian terakhir kita menampilkan Hello sesuai nama usernya, kemudian kita sedikit pada user_view 
kodenya sebagai berikut;

![image](https://user-images.githubusercontent.com/62321290/87173948-adb5a380-c300-11ea-91ac-edc2f6691786.png)

maka hasilnya halamanya 

![image](https://user-images.githubusercontent.com/62321290/87174157-fa997a00-c300-11ea-8031-408f1f7f9e2b.png)

selesai, kemudian hasil data-data para user

![image](https://user-images.githubusercontent.com/62321290/87174435-5b28b700-c301-11ea-84e9-a7364021c505.png)

![image](https://user-images.githubusercontent.com/62321290/87174495-6f6cb400-c301-11ea-923e-b0e01e2b0981.png)

dan ini tampilan Form Loginya

![image](https://user-images.githubusercontent.com/62321290/87174570-8f03dc80-c301-11ea-8fc2-29f06ce991e4.png)












 




