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

### Semua postingan berdasarkan label(category)
```
http://BLOG_NAME.blogspot.com/feeds/posts/default/-/{LABEL_NAME}
```
Untuk format JSON
```
http://BLOG_NAME.blogspot.com/feeds/posts/default/-/{LABEL_NAME}?alt=json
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
> Catatan tambahan
> + Gunakan HTTPS untuk semua URL.
> + `alt=json` hanya diperlukan jika ingin respons dalam format JSON. Tanpanya, feed biasanya dikembalikan sebagai Atom/XML.
> + Saat menggabungkan parameter, gunakan `?` untuk parameter pertama dan `&` untuk parameter berikutnya.
> + Nilai pencarian pada `q` sebaiknya di-URL encode misalnya, spasi ditulis sebagai `+` atau `%20`.
> + `{Number}` ganti dengan angka.

## Cara menggunakan
### FeedScript
Mengambil sebagian postingan, hanya bisa mengambil maksimal sesuai dengan yang diatur dalam settingan Feedscript, jika belum pernah setting makan default 100.

Kode dasar
```
```

### FeedSitemap
Mengambil seluruh postingan yang ada, bisa mengambil lebih dari 100.
Kode dasar
```javascript
const feeds = new FeedSitemap({
  noImage: "URL_No_Thumbnail",
  sizeImage: "s320",
  order: "updated"
});

feeds.run("/feeds/posts/default", (posts, info) => {
  console.log(posts);
});
```
Hasil jika dalam bentuk array:
```javascript
{
  "id": "ID_POST",
  "title": "JUDUL_POST",
  "link": "LINK_POST",
  "enclosure": [
    {
      "href": "URL_enclosure",
      "type": "TYPE_enclosure"
    }
    ...
  ],
  "image": "URL_IMG_POST",
  "label": ["Label_1","Label_2","Label_3",...],
  "date": "WAKTU",
  "comment": "JUMLAH_KOMENTAR",
  "published": "TANGGAL_POST_ISO",
  "updated": "TANGGAL_POST_UPDATE_ISO",
  "content": "ISI_POST_DALAM_FORMAT_HTML",
  "author": {
    "name": "NAMA_AUHOR",
    "url": "URL_AUTHOR",
    "image": "URL_GAMBAR_PROFIL"
  }
}
```

### FeedSitemapPlus
Versi lanjutan dari `FeedSitemap` dengan tambahan pengecekan ulang.
Kode dasar
```javascript
const feeds = new FeedSitemapPlus({
  noImage: "URL_No_Thumbnail",
  sizeImage: "s320",
  order: "updated"
});
feeds.run("/feeds/posts/default", (posts) => {
  console.log(posts);
});
```
Hasil jika dalam bentuk array:
```javascript
{
  "id": "ID_POST",
  "title": "JUDUL_POST",
  "link": "LINK_POST",
  "enclosure": [
    {
      "href": "URL_enclosure",
      "type": "TYPE_enclosure"
    }
    ...
  ],
  "image": "URL_IMG_POST",
  "label": ["Label_1","Label_2","Label_3",...],
  "date": "WAKTU",
  "comment": "JUMLAH_KOMENTAR",
  "published": "TANGGAL_POST_ISO",
  "updated": "TANGGAL_POST_UPDATE_ISO",
  "content": "ISI_POST_DALAM_FORMAT_HTML",
  "author": {
    "name": "NAMA_AUHOR",
    "url": "URL_AUTHOR",
    "image": "URL_GAMBAR_PROFIL"
  }
}
```

### FeedSitemapPro
Versi lanjutan dari `FeedSitemap` dan `FeedSitemapPro` dengan tambahan pengecekan ulang dan data feed akan disimpan sementar dalam IndexedDB.
Kode dasar
```javascript
const feeds = new FeedSitemapPro({
  noImage: "URL_No_Thumbnail",
  sizeImage: "s320",
  maxResults: 150,
  order: "updated", // updated or published
  cache: { enabled: true, ttl: 1000 * 60 * 60 } // cache 1 jam
});

feeds.run("/feeds/posts/default", (posts, info) => {
  console.log(`Ambil ${info.fetched}/${info.total} | cache=${info.fromCache} | lengkap=${info.complete}`);

  console.log(posts);
  
});
```
Hasil jika dalam bentuk array:
```javascript
{
  "id": "ID_POST",
  "title": "JUDUL_POST",
  "link": "LINK_POST",
  "enclosure": [
    {
      "href": "URL_enclosure",
      "type": "TYPE_enclosure"
    }
    ...
  ],
  "image": "URL_IMG_POST",
  "label": ["Label_1","Label_2","Label_3",...],
  "date": "WAKTU",
  "comment": "JUMLAH_KOMENTAR",
  "published": "TANGGAL_POST_ISO",
  "updated": "TANGGAL_POST_UPDATE_ISO",
  "content": "ISI_POST_DALAM_FORMAT_HTML",
  "author": {
    "name": "NAMA_AUHOR",
    "url": "URL_AUTHOR",
    "image": "URL_GAMBAR_PROFIL"
  }
}
```

Contoh:
```html
<div class="test_feed" data-label="Series"></div>
```
> + `data-label` bisa diisi dengan nama label jika ingin berdasarkan label tertentu.
> + `data-label` bisa diisi atau bisa juga dihapus.

```javascript
const custom_post = new FeedSitemapPro({
  noImage: "URL_No_Thumbnail",
  sizeImage: "s320",
  maxResults: 150,
  order: "updated", // updated or published
  cache: { enabled: true, ttl: 1000 * 60 * 60 } // cache 1 jam
});
const run_custom_post = () => {
  let get_location = document.querySelector('.test_feed');
  if (get_location) {
    let label = get_location.dataset.label || false;
    custom_post.run(`/feeds/posts/default${label == false ? '' : `/-/${label}`}`, (posts, info) => {
      console.log(`Ambil ${info.fetched}/${info.total} | cache=${info.fromCache} | lengkap=${info.complete}`);
      let entry = posts;
      console.log(posts);
      let html = '';
      entry.forEach(item => {
        html += `<span>${item.title}</span><br>`;
      });
      
      if (entry.length === 0) {
        get_location.innerHTML = `<span>No Post...</span>`;
      } else {
        get_location.innerHTML = html;
      }
      
    });
  }
};
document.addEventListener('DOMContentLoaded', () => {
  run_custom_post();
});
```

### FeedRandom
Mengambil postingan acak.
Kode dasar
```
```

### FeedRelated
Mengambil postingan per category, cocok untuk related post.
Kode dasar
```
```

### FeedComments
Mengambil komentar blogger.
Kode dasar
```
```

### FeedCommentsPlus
Versi lanjutan dari `FeedComments` dengan beberapa fitur tambahan.
Kode dasar
```
```
