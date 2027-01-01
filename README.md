# Panduan BloggerScript v1.2.0 Custom
## Url Feed
### Semua Postingan
```
http://BLOG_NAME.blogspot.com/feeds/posts/default
```
### Halaman Pencarian
```
http://BLOG_NAME.blogspot.com/feeds/posts/default?q=Pencarian&alt=json
```
### Semua Komentar Blog
```
https://BLOG_NAME.blogspot.com/feeds/comments/default
```
### Komentar pada Postingan Tertentu
```
https://BLOG_NAME.blogspot.com/feeds/{POST_ID}/comments/default
```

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
