# Conditional Rendering di React dengan Operator `===`

Dalam React, Anda dapat menggunakan operator kesetaraan ketat (`===`) di dalam kurung kurawal `{}` untuk melakukan conditional rendering pada elemen `<span>`.

## Contoh Implementasi

```jsx
function StatusUser({ level }) {
  return (
    <div>
      {/* 
        Elemen span hanya akan muncul jika 
        nilai 'level' sama dengan 1 DAN bertipe number 
      */}
      {level === 1 && <span>Level Pemula</span>}
      
      {level === 2 && <span>Level Menengah</span>}
    </div>
  );
}
```

## Penjelasan Logika

1. **Strict Equality (`===`)**: Memastikan variabel dibandingkan secara akurat. Contoh: `1 === '1'` akan menghasilkan `false`, sehingga `<span>` tidak akan dirender jika tipenya berbeda.

2. **Short-circuit Operator (`&&`)**: Dalam React, jika bagian kiri (`condition`) bernilai `true`, maka React akan merender bagian kanan (`<span>`). Jika `false`, React akan mengabaikannya sama sekali.

## Hal yang Perlu Diperhatikan

Pastikan kondisi di sebelah kiri `&&` tidak menghasilkan angka `0`. Jika `level` bernilai `0`, React akan tetap menampilkan angka `0` di layar. Untuk menghindarinya, pastikan ekspresi menghasilkan nilai boolean murni, misalnya:

```jsx
{level > 0 && <span>...</span>}
```