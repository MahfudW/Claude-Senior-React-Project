# Perbedaan String Statis dan Ekspresi Dinamis dalam React JSX

## Perbedaan Utama

Perbedaan utama antara `{taskName}` dan `"Belajar React"` dalam React (JSX) adalah sifat datanya:

## 1. `"Belajar React"` (Static String)

**Sifat:** Statis (Hardcoded)

**Cara Kerja:** Teks yang ditulis di dalam tanda kutip akan ditampilkan persis apa adanya oleh browser.

**Perubahan:** Tidak akan berubah kecuali Anda mengubah kode sumbernya secara manual.

**Analogi:** Seperti menulis nama menu menggunakan spidol permanen di papan tulis.

## 2. `{taskName}` (Dynamic Expression)

**Sifat:** Dinamis (Variable-based)

**Cara Kerja:** Kurung kurawal `{}` memberi tahu React untuk "keluar" dari HTML dan "masuk" ke JavaScript. React akan mengambil nilai yang tersimpan di dalam variabel `taskName`.

**Perubahan:** Jika nilai variabel `taskName` berubah (misalnya dari input user atau hasil API), tampilan di layar akan otomatis ikut berubah tanpa perlu refresh halaman.

**Analogi:** Seperti papan skor digital yang angkanya berubah otomatis mengikuti data yang masuk.

## Contoh Perbandingan

```javascript
const taskName = "Mengerjakan PR";

// Output: Belajar React
<span>"Belajar React"</span> 

// Output: Mengerjakan PR
<span>{taskName}</span>
```

## Kapan Menggunakan Masing-masing?

- **Gunakan String biasa** untuk label yang tidak pernah berubah (contoh: judul aplikasi "My To-Do List").
- **Gunakan Kurung kurawal `{}`** untuk data yang berasal dari variabel, props, state, atau hasil operasi matematika/logika.

## Referensi

Pelajari lebih lanjut tentang aturan penulisan ini di dokumentasi resmi [JavaScript in JSX with Curly Braces](https://react.dev/learn/javascript-in-jsx-with-curly-braces).

---

*Catatan dibuat untuk pembelajaran React JSX*