# Sakelar event Laguna Langit

Game Laguna Langit membaca [`events.json`](events.json) untuk tahu event mana yang dinyalakan atau dimatikan.

## Cara mengubah

1. Buka `events.json`, lalu klik ikon pensil (Edit).
2. Ganti kata di belakang nama event:
   - `"otomatis"`: ikut tanggalnya
   - `"nyala"`: aktif sekarang, sampai diganti lagi
   - `"mati"`: tidak muncul
3. Klik **Commit changes**.

HP yang online membacanya saat game dibuka, lalu paling sering tiap 30 menit. Perubahan di GitHub sendiri bisa butuh sekitar 5 menit.

Mau dengan tanggal? Hari pertama dan terakhir ikut dihitung:

```json
"halloween": {"mode": "nyala", "from": "2027-05-01", "until": "2027-05-14"}
```

Jaga tanda kutip dan komanya. Kalau filenya rusak, game memakai setelan terakhir yang terbaca.

## Nama event

| Nama | Event |
|---|---|
| `imlek` | Imlek |
| `valentine` | Hari Kasih Sayang |
| `lebaran` | Lebaran |
| `easter` | Paskah |
| `ocean` | Hari Laut Sedunia |
| `merdeka` | 17 Agustus |
| `halloween` | Halloween |
| `christmas` | Natal |
| `lanterns`, `race`, `kitchen`, `concert`, `garden`, `post`, `whale`, `detective`, `pyjama`, `pirate`, `kites`, `library` | event mingguan |

Jangan menaruh kata sandi, kunci, atau data pribadi di sini: repo ini bisa dilihat semua orang.
