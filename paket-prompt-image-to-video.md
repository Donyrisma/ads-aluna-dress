# Paket Prompt Image-to-Video — Aluna Dress (Versi B)

Paket prompt siap tempel untuk aplikasi AI video eksternal (Kling, Runway Gen-3/4, Veo, Hailuo/MiniMax, Pika, dll). **Semua prompt dalam Bahasa Inggris** karena model video mengikuti instruksi Inggris lebih patuh.

Foto referensi produk: **`referensi-produk.jpg`** di repo ini (foto asli dress taupe — upload foto ini sebagai *image reference / start frame* di aplikasi pilihanmu, jangan foto lain).

---

## Cara Pakai (Umum)

1. Upload `referensi-produk.jpg` sebagai gambar awal (image-to-video).
2. Tempel **Fidelity Block** (di bawah) bersama prompt scene — beberapa aplikasi punya kolom "negative prompt" atau "description"; selipkan di sana juga.
3. Generate **5–10 detik per scene**, rasio **9:16**, kualitas tertinggi yang tersedia.
4. Ambil 4 klip (scene 1–4), lalu kirim ke Tobi untuk disunting jadi iklan final (cross-dissolve, musik, VO Indonesia, end card, loudness −14 LUFS).

**Per aplikasi:**
- **Kling AI**: mode *Image to Video*, pilih "Professional", duration 5s atau 10s, prompt di kolom *Description*. Fidelity Block boleh di *Negative Prompt*-nya: "changing garment design, altering color, new buttons, different dress".
- **Runway (Gen-3/4)**: *Image as first frame*, set 9:16, 5s atau 10s, masukkan prompt + Fidelity Block di prompt yang sama.
- **Google Veo** (via Gemini/Flow): *Ingredients-to-video / Frames to video*, upload foto sebagai ingredient, 9:16.
- **Hailuo (MiniMax)**: *Image-to-Video (I2V)*, 9:16, tempel prompt; model ini sangat patuh pada subject — cocok untuk detail baju.

---

## Fidelity Block (WAJIB — tempel di setiap scene)

> The garment must remain EXACTLY as in the reference photo at all times: a taupe modest Muslim dress with a champagne-gold floral lace outer layer in a chevron/scalloped pattern, a vertical placket of small round buttons down the center chest, soft balloon long sleeves with elastic cuffs, a long asymmetric outer layer that drapes diagonally, and a matching plain taupe inner dress underneath, worn with a matching taupe hijab. Do not change the color, pattern, buttons, sleeves, silhouette, or any design detail. Do not add new features, accessories, or fabric. Preserve the exact garment from the reference photo (referensi-produk.jpg from the Donyrisma/ads-aluna-dress repository).

---

## Scene 1 (0–4 dtk) — Full-Body Studio Presentation

> Cinematic fashion commercial. The model in the exact taupe lace dress from the reference photo stands elegantly against a warm minimalist studio backdrop in cream and beige tones, soft warm key light from the left with a gentle rim light. Slow dolly-in camera movement toward the model, subtle natural body motion, the lace hem sways gently as if touched by a soft breeze. Premium modest fashion aesthetic, shallow depth of field, photorealistic.

## Scene 2 (4–9 dtk) — Close-Up Detail

> Macro fashion detail shot of the same taupe dress: slow macro pan downward from the collar past the vertical placket of small round buttons, revealing the champagne floral lace chevron pattern on the chest panel. Fabric texture is crisp and realistic, tiny dust of warm backlight makes the lace glow softly. The model stays almost still, only the fabric moves slightly. Premium modest fashion commercial, soft warm studio lighting, photorealistic, no design changes.

## Scene 3 (9–15 dtk) — Graceful Showcase

> Elegant fashion showcase of the same taupe lace dress. The model turns gracefully from front to a gentle three-quarter angle, then the camera slowly travels down to reveal the asymmetric long outer layer and the flowing taupe inner dress. Realistic fabric physics: the lace layer sways softly with her movement. Smooth cinematic camera, soft warm studio light, premium modest fashion aesthetic, photorealistic, garment identical to the reference photo.

## Scene 4 (15–20 dtk) — Final Presentation + CTA

> Final elegant full-body presentation of the same taupe modest dress. The model stands gracefully facing camera in the warm minimalist studio, slow zoom-out from a medium shot to full body, soft warm lighting with a subtle light sweep across the frame at the end. The lace hem settles gently. Leave the lower third of the frame clean and uncluttered for an end card overlay. Premium modest fashion commercial, photorealistic, garment unchanged.

---

## Catatan Penting

- **Hasil AI bisa mengubah detail baju** (warna, motif, jumlah kancing, panjang layer) meski sudah diberi Fidelity Block — **cek tiap klip sebelum dipakai**, bandingkan langsung dengan `referensi-produk.jpg`.
- Generate scene 1 dan 4 lebih dulu dengan seed/model yang sama agar konsistensi model & baju antar scene lebih terjaga; ulangi generate bila detail meleset.
- Kalau satu aplikasi gagal menjaga detail, coba aplikasi lain (Hailuo dan Kling umumnya paling patuh untuk pakaian).
- Klip yang sudah oke → kirim ke Tobi → digabung dengan musik bed orisinal, VO Gadis (id-ID), end card "Cek Keranjang Kuning", dan loudness −14 LUFS menjadi iklan final.
