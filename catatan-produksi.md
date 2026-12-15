# Catatan Produksi — Aluna Dress Ads (Versi A)

Video iklan produk fashion premium 9:16, dibangun 100% dari **foto produk asli** (`referensi-produk.jpg`) dengan gerak kamera sinematik. Tidak ada gambar AI — desain baju, warna taupe, motif lace, placket kancing bulat, lengan balon, layer luar asimetris, inner dress, dan hijab **tidak diubah sama sekali**.

## Spesifikasi Final

| Item | Nilai |
|---|---|
| File | `aluna-dress-ads.mp4` |
| Durasi | 22,03 detik |
| Resolusi | 1080×1920 (9:16) |
| Frame rate | 30 fps |
| Codec | H.264 (High), AAC 160 kbps |
| Ukuran | 6,99 MB (< 10 MB) |
| Loudness terukur | **−13,9 LUFS** integrated (target −14 ±0,5) |
| True peak | **−1,2 dBTP** (target ≤ −1,0) |
| LRA | 1,5 LU |

## Jalur Render

1. **Sumber**: foto produk 712×713 px (konten 9:16 di x154–558). Dibersihkan dari margin putih.
2. **Super-resolution**: FSRCNN ×2 dua tahap (OpenCV `dnn_superres`) → master 2848×2852, diikuti unsharp ringan + kontras + grade warm agar close-up tetap bergaya film.
3. **Depth-of-field digital**: latar kafe diblur lembut dengan mask elips di area produk (produk tetap 100% tajam) — memberi kesan studio premium tanpa menyentuh baju.
4. **Kamera**: `ffmpeg zoompan` dari master 4x dengan anti-jitter upscale, per scene:
   - S1 dolly-in halus · S2 pan turun detail · S3a sway medium · S3b pan naik (reframe bawah) · S4 zoom-out.
5. **Transisi**: cross-dissolve 0,5 dtk antar semua scene (`xfade`), tanpa hard cut.
6. **Tipografi**: overlay PNG (Marcellus + Montserrat): wordmark scene 1, end card + chip CTA.
7. **Audio**: VO edge-tts + musik bed orisinal (piano + pad, Am–F–C–G, dibuat dengan numpy) → ducking sidechain di bawah VO → `loudnorm` −14 LUFS.
8. **Poster**: frame t=1,5 dtk.

## Timing Scene vs VO

Voice: `id-ID-GadisNeural` (edge-tts, perempuan Indonesia), rate +15% agar naskah utuh muat.

| Scene | Waktu | Isi Visual | VO |
|---|---|---|---|
| S1 | 0,00–3,50 | Full-body, dolly-in, wordmark "Aluna Dress" | VO1 0,35–3,08: "Cari dress yang simpel tapi tetap terlihat elegan?" |
| S2 | 3,50–9,00 | Close-up kerah → kancing bulat → motif lace (pan turun) | VO2 3,60–5,49: "Coba lihat Aluna Dress ini!" |
| S3a | 9,00–12,15 | Medium shot, sway anggun | VO3 5,85–14,97: "Modelnya anggun, dengan detail motif yang cantik. Cocok untuk inspirasi outfit saat kumpul keluarga, atau menghadiri acara spesial." |
| S3b | 12,15–15,30 | Reframe bawah: hem asimetris, inner dress, tas (pan naik) | (lanjutan VO3) |
| S4 | 15,30–22,03 | Full-body final, zoom-out + end card | VO4 15,45–21,44: "Kalau kamu suka model dress seperti ini, langsung cek pilihan warna dan ukurannya, di keranjang kuning!" |
| End card | fade-in 17,8–19,0 | "ALUNA DRESS" + CTA chip "CEK KERANJANG KUNING" | (keranjang kuning disebut di VO4 ~20,3) |

## Catatan Jujur (Batasan)

- **Satu foto saja.** Kita tidak punya generator AI fotorealistik, jadi semua gerakan berasal dari kamera di atas foto asli; model tidak berjalan/berpose baru. Untuk gerakan model sungguhan, lihat `paket-prompt-image-to-video.md` (versi B).
- **Resolusi sumber 712 px.** Close-up (S2) dan pan bawah (S3b) memakai super-resolution FSRCNN 4x; hasilnya *soft-but-smooth*, tidak sebiner foto studio resolusi tinggi.
- **Latar tetap kafe asli** (diblur DOF), bukan latar studio digital: potong produk dari foto secara rapi tidak layak pada resolusi ini — sesuai fallback brief "pakai seluruh foto dengan zoom/crop artistik". Warna/komposisi latar dijaga warm minimalis lewat grade.
- **Durasi 22,03 dtk** (brief ±20 dtk): naskah VO wajib utuh tanpa potong kata; ritme VO sudah dipercepat +15% dari normal.
- **Tanpa emoji** di CTA (renderer tidak punya font emoji) — chip CTA teks saja.
- Tanpa subtitle/karaoke dan tanpa watermark, sesuai brief.
- Loudness diukur via `loudnorm` measure mode (filter `ebur128` di build ffmpeg sandbox ini bermasalah, jadi verifikasi memakai jalur loudnorm; `volumedetect` mengonfirmasi max −1,2 dB).

## File di Repo

- `aluna-dress-ads.mp4` — video final
- `poster.jpg` — poster 1080×1920
- `referensi-produk.jpg` — foto produk asli (referensi untuk versi B / image-to-video)
- `paket-prompt-image-to-video.md` — paket prompt versi B (opsi AI video eksternal)
- `catatan-produksi.md` — dokumen ini
