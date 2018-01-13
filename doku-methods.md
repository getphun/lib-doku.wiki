Service Doku Methods
====================

1. [getPaymentStatus](#getpaymentstatusopts)
1. [getRPForm](#getrpformopts)
1. [getTransId](#gettransid)
1. [isPaymentSuccess](#ispaymentsuccess)
1. [verifyNotif](#verifynotifopts)

## getPaymentStatus($opts)

Bisa digunakan di: check status

Mengecek status pembayaran doku.

```php
/**
 * Get payment status
 * @param array opts
 *  @param integer amount Total payment total.
 *  @param mixed transid Transaction ID.
 *  @param string currency Payment currency. Default IDR.
 *  @param string session Self unique id?
 * @return array payment status.
 */
```

## getRPForm($opts)

Bisa digunakan di: request payment

Mengambil target form, dan daftar fields yang akan dikirimkan untuk melakukan proses request payment.

```php
/**
 * Get form action and list of form field to do payment request
 * @param array opts
 *  @param integer amount Total payment total.
 *  @param mixed transid Transaction ID.
 *  @param string payment.type Payment type. Default SALE.
 *  @param string currency Payment currency. Default IDR.
 *  @param string session Self unique id?
 *  @param string user.name The name of requester user.
 *  @param string user.email The email of requester user.
 *  @param string basket The basket info.
 *      [LABEL0],[PRICE0],[QTY0],[TOTAL0];[LABEL1],[PRICE1],[QTY1],[TOTAL1]
 * @return array form for payment request
 */
```

## getTransId()

Bisa digunakan di: identify, notify, redirect

Mengambil transaction id yang dikirimkan oleh doku melalui post request.

## isPaymentSuccess()

Bisa digunakan di: notify

Mengecek jika payment berhasil. Sebaiknya panggil fungsi ini setelah memanggil fungsi `verifyNotif` di bawah. Fungsi ini akan mengembalikan nilai true jika pembayaran berhasil, dan false jika tidak.

```php
/**
 * Check if payment success
 * @return boolean true on success false otherwise.
 */
```

## verifyNotif($opts)

Bisa digunakan di: notify

Proses memverifikasi request notif. Bisa digunakan pada callback notify doku. Fungsi ini tidak menentukan payment sukses atau tidak, fungsi ini hanya menentukan kalau request yang terjadi adalah benar dari doku.

```php
/**
 * @param array opts List of options
 *  @param integer amount Payment request amount
 *  @param int|str transid Transaction id.
 * @return boolean true on verified false otherwise.
 */
```