# Panduan FeedScript

## Format url feed blogger yang disarankan
### Semua postingan
```
http://BLOG_NAME.blogspot.com/feeds/posts/default
```
Untuk format JSON
```
http://BLOG_NAME.blogspot.com/feeds/posts/default?alt=json
```

### Mengambil postingan tertentu
```
https://BLOG_NAME.blogspot.com/feeds/posts/default/{POST_ID}
```
Untuk format JSON
```
https://BLOG_NAME.blogspot.com/feeds/posts/default/{POST_ID}?alt=json
```
> `POST_ID` perlu diganti dengan ID postingan.

### Halaman pencarian
```
http://BLOG_NAME.blogspot.com/feeds/posts/default?q={KUNCI_PENCARIAN}&alt=json
```
Contoh:
```
http://BLOG_NAME.blogspot.com/feeds/posts/default?q=belajar+blogger&alt=json
```

### Semua komentar blog
```
https://BLOG_NAME.blogspot.com/feeds/comments/default
```
Untuk format JSON
```
https://BLOG_NAME.blogspot.com/feeds/comments/default?alt=json
```

### Komentar pada postingan tertentu
```
https://BLOG_NAME.blogspot.com/feeds/{POST_ID}/comments/default
```
Untuk format JSON
```
https://BLOG_NAME.blogspot.com/feeds/{POST_ID}/comments/default?alt=json
```

> `POST_ID` perlu diganti dengan ID postingan.

## Tambahakan url Feed
### Berdasarkan Update
```
&orderby=updated
```

### Berdasarkan Published
```
&orderby=published
```

### Memulai feeds yang ditampilkan
```
start-index={Number}
```

### Membatasi jumlah feeds yang ditampilkan
```
max-results={Number}
```
contoh:
```
```
> Catatan tambahan
> + Gunakan HTTPS untuk semua URL.
> + `alt=json` hanya diperlukan jika ingin respons dalam format JSON. Tanpanya, feed biasanya dikembalikan sebagai Atom/XML.
> + Saat menggabungkan parameter, gunakan `?` untuk parameter pertama dan `&` untuk parameter berikutnya.
> + Nilai pencarian pada `q` sebaiknya di-URL encode misalnya, spasi ditulis sebagai `+` atau `%20`.
> + `{Number}` ganti dengan angka.

## Sintaks
### FeedScript

### FeedRandom

### FeedRelated

### FeedComments

### FeedCommentsPlus

### FeedSitemap

### FeedSitemapPlus

### FeedSitemapPro
