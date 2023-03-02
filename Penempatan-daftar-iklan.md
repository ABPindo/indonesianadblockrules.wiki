Jika tidak yakin atau bingung dalam menempatkan filter iklan pada repo.
### Gunakan tabel panduan berikut:

| Nama File | Keterangan | Contoh|
| --------- | ---------- | ----- |
| abpindo_adservers.txt | Domain penyedia layanan iklan pihak ketiga | `domainikan.id^$thirdparty` |
| abpindo_general_block.txt | Penapis umum, direktori pada situs yang biasanya diisi iklan | `.id/ikan/` |
| abpindo_general_hide.txt | Filter penyembunyi umum, element hide yang umum digunakan pada iklan| `##.ikan` |
| abpindo_specific_block.txt | Filter spesifik iklan | `domainikan.id/ikan.jpg` |
| abpindo_specific_hide.txt | Filter penyembunyi spesifik dengan domain dan class | `domainikan##.ikan` |
| ~~abpindo_specific_ublock.txt~~ | ~~Filter sintak khusus pengguna [uBlock Origin](https://github.com/https://github.com/gorhill/uBlock/wiki/Static-filter-syntax).~~ Dukungan dialihkan ke ublock langsung. | `domainikan##+js(defuser.js)` |
| abpindo_thirdparty.txt | domain yang melayani tracker dan popup | `domaingambar.id^$thirdparty` |
| abpindo_whitelist.txt | Memperbaiki kesalahan filter agar fitur situs bisa digunakan secara normal | `@@ikanlele.jpg` |
| abpindo_adult_general_block.txt | Filter blokir umum untuk situs judi | - |
| abpindo_adult_general_hide.txt | Filter penyembunyi umum untuk situs judi | - |
| abpindo_adult_thirdparty.txt | Filter domain penyedia layanan judi pihak ketiga | - |
| abpindo_adult_prank.txt |Filter khusus prank, mengagetkan, diluar nalar. Filter ini sekarang berdiri sendiri tidak include di ABPindo| `killerjo` |