# Ternary Operator dalam React

## Struktur Dasar

Struktur dasar ternary operator dalam React (JavaScript) adalah:

```javascript
kondisi ? nilai_jika_benar : nilai_jika_salah
```

## Contoh Penggunaan dalam React

### 1. Menampilkan Teks Berdasarkan Status

```jsx
<p>{isCompleted ? "Tugas Selesai" : "Belum Selesai"}</p>
```

### 2. Menentukan Class CSS Secara Dinamis

```jsx
<div className={isCompleted ? "text-success" : "text-danger"}>
  Status Proyek
</div>
```

### 3. Render Komponen Berbeda

```jsx
<div>
  {isLoggedIn ? <LogoutButton /> : <LoginButton />}
</div>
```

## Tips Tambahan

### Gunakan Logical &&

Jika Anda hanya ingin menampilkan sesuatu saat kondisi `true` tanpa ada nilai balik saat `false`, gunakan operator `&&`.

**Contoh:**
```jsx
{isCompleted && <span>✅</span>}
```

### Hindari Terlalu Banyak Penumpukan (Nesting)

Jika kondisinya terlalu kompleks (banyak `?` di dalam `?`), disarankan menggunakan pernyataan `if-else` biasa atau fungsi terpisah agar kode tetap mudah dibaca.