# Bataxdev.jar
### Cara menggunakan untuk Android Studio
1. Download file .jar dari link berikut: [Bataxdev.jar](https://drive.google.com/open?id=0B0nwoK_Ux33ULVpKOU1GQXk1bXM),
2. Pindahkan Bataxdev.jar ke folder lib project anda.
3. Include Bataxdev.jar ke depedencies project.
4. Import library dengan cara `import Bataxdev.Terbilang;`.

   Berikut ini adalah cara mengunakan konversi bilangan :+1:. <br>
Pertama-tama buat sebuah control sebagai inputan nilai yang akan di konversi kedalam string.
contoh : <br>
` editTeks = (EditText) view.findViewById(R.id.inputText);` <br>
` String angka = editTeks.getText().toString().trim();`<br>
tipe data yang di izinkan untuk dikonversi adalah bertipe **long**,<br>
maka kali ini akan saya konversi nilai **angka** diatas menjadi tipe data long seperti berikut. <br>
`Long a = Long.parseLong(angka);`<br>
kemudian nilai **a** kita konversikan kedalam huruf seperti berikut : <br>
`hasil.setText(Terbilang.Konversi(a));`<br>

Jadi nilai yang kita inputkan akan diterjemahkan kedalam huruf contoh:<br>
Ketika anda mengatur nilai pada `editTeks = 1250;` maka akan memunculkan hasil menjadi `Seribu Dua Ratus Lima Puluh`.


> anda juga dapat menggunakan library ini untuk aplikasi editor java lainnya seperti Eclipse, Netbeans , dan lain-lain.

