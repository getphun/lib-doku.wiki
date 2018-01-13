lib-doku
========

Adalah library yang memungkinkan aplikasi menggunakan layanan doku payment gateway. Pastikan akun sudah terdaftar di doku, dan sudah di aktivasi agar bisa menggunakan library ini. Sebelum akun doku teraktivasi, semua request payment ( bahkan pada sandbox ) akan selalu mengembalikan error 5504 atau 5505 pada step notify.

Library ini meregistrasikan satu service dengan nama `doku` yang bisa diakses dari kontroler dengan perintah `$this->doku->{method}`. Silahkan mengacu [ke sini](doku-methods) untuk daftar lengkap method-method service `doku`.

## Konfigrasi

Tambahkan konfigurasi dengan nama `doku` pada konfigurasi aplikasi dengan nilai-nilai yang ada pada dashboard doku.

```php
<?php

return [
    'name' => 'Phun',
    ...,
    'doku' => [
        'mallid'        => '12121212',
        'sharedkey'     => 'j32o1i4jo3ia',
        'chainmerchant' => 'NA'
    ]
];
```