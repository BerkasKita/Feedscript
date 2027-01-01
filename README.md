# Panduan FeedScript

## Format yang disarankan
### Semua Postingan
```
http://BLOG_NAME.blogspot.com/feeds/posts/default
```
Untuk format JSON
```
http://BLOG_NAME.blogspot.com/feeds/posts/default?alt=json
```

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
