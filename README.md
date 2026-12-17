# Prototipe PT Yasa Optima Daya Ecoclean (yodeapp)

Dua prototipe statis (HTML satu file, data contoh, tanpa backend) dalam satu repo.

| Folder | Isi | Domain Vercel |
|---|---|---|
| `app/` | Prototipe aplikasi lapangan v5 (CS, SPV, PIC Waste, Security) | appptyode.vercel.app |
| `cms/` | Prototipe CMS v1 | adminptyode.vercel.app |

Tiap folder adalah satu project Vercel dengan **Root Directory** yang berbeda.
Mengubah `app/` hanya men-deploy ulang project app, dan sebaliknya untuk `cms/`.

Akun contoh aplikasi: CS001, SPV001, PIC001, SEC001, kata sandi `yode123`.
`vercel.json` memasang `noindex` agar prototipe tidak muncul di mesin pencari.
