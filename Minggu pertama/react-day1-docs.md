# 📘 React Developer Journey - Hari 1

> **Tanggal:** 19 November 2025  
> **Topik:** Setup & React Fundamentals  
> **Durasi:** 3-4 jam  
> **Status:** ✅ Completed

---

## 🎯 Learning Goals

- [x] Setup development environment (Node.js, VS Code, Vite)
- [x] Memahami JSX & Component structure
- [x] Membuat 3 functional components
- [x] Menguasai conditional rendering
- [x] Memahami JSX expressions

---

## 🛠️ Setup Environment

### Tools yang Diinstall:
1. **Node.js** v18+ 
2. **VS Code** dengan extensions:
   - ES7+ React/Redux snippets
   - Prettier
   - ESLint
3. **Git** untuk version control

### Project Initialization:
```bash
# Create Vite project
npm create vite@latest todo-app -- --template react

# Install dependencies
cd todo-app
npm install

# Run development server
npm run dev
```

**Result:** Dev server running at http://localhost:5173

---

## 📁 Project Structure

```
todo-app/
├── src/
│   ├── App.jsx          # Main component
│   ├── main.jsx         # Entry point
│   └── index.css        # Global styles
├── public/
├── index.html
├── package.json
└── vite.config.js
```

---

## 💻 Code Implementation

### 1. Header Component

**Deskripsi:** Component untuk menampilkan judul aplikasi

```jsx
function Header() {
  return (
    <header style={{
      background: '#6366f1',
      color: 'white',
      padding: '20px',
      textAlign: 'center'
    }}>
      <h1>My Todo App</h1>
      <p>Hari 1 - React Fundamentals</p>
    </header>
  );
}
```

**Key Concepts:**
- Functional component
- Inline styling dengan object
- JSX return statement

---

### 2. TodoItem Component

**Deskripsi:** Component untuk menampilkan satu item todo dengan conditional rendering

```jsx
function TodoItem() {
  const taskName = "Belajar React";
  const isComplete = false;
  const priority = 'high';

  return (
    <div style={{
      border: '1px solid #e5e7eb',
      padding: '15px',
      margin: '10px 0',
      borderRadius: '8px',
      display: 'flex',
      justifyContent: 'space-between',
      alignItems: 'center',
      background: isComplete ? '#d1fae5' : 'white'
    }}>
      <div>
        <span style={{
          textDecoration: isComplete ? 'line-through' : 'none'
        }}>
          {taskName}
        </span>
        {priority === 'high' && (
          <span style={{
            marginLeft: '10px',
            background: '#fecaca',
            padding: '2px 8px',
            borderRadius: '4px',
            fontSize: '12px'
          }}>
            🔥 High Priority
          </span>
        )}
      </div>
      <button style={{
        background: '#ef4444',
        color: 'white',
        border: 'none',
        padding: '5px 15px',
        borderRadius: '5px',
        cursor: 'pointer'
      }}>
        Delete
      </button>
    </div>
  );
}
```

**Key Concepts:**
- Variables dalam component
- **Ternary operator:** `condition ? true_value : false_value`
- **Conditional rendering dengan `&&`:** hanya render jika kondisi true
- **JSX expressions:** `{variableName}`

---

### 3. Footer Component

**Deskripsi:** Component untuk menampilkan total tasks dan tanggal

```jsx
function Footer() {
  const totalTasks = 3;
  const today = new Date().toLocaleDateString('id-ID', {
    weekday: 'long',
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  });

  return (
    <footer style={{
      background: '#f3f4f6',
      textAlign: 'center',
      padding: '20px',
      marginTop: '20px'
    }}>
      <p style={{ margin: '5px 0', fontWeight: 'bold' }}>
        Total Tasks: {totalTasks}
      </p>
      <p style={{ margin: '5px 0', color: '#6b7280', fontSize: '14px' }}>
        {today}
      </p>
    </footer>
  );
}
```

**Key Concepts:**
- JavaScript Date API
- `toLocaleDateString()` untuk format tanggal Indonesia
- Multiple child elements dalam component

---

### 4. App Component (Main)

**Deskripsi:** Component utama yang merangkai semua component

```jsx
function App() {
  return (
    <div className="app" style={{ maxWidth: '600px', margin: '0 auto' }}>
      <Header />
      <TodoItem />
      <TodoItem />
      <TodoItem />
      <Footer />
    </div>
  );
}

export default App;
```

**Key Concepts:**
- Component composition
- Component reusability (TodoItem dipanggil 3x)
- Export default untuk digunakan di file lain

---

## 📚 Konsep yang Dipelajari

### 1. JSX (JavaScript XML)

JSX adalah sintaks extension untuk JavaScript yang memungkinkan kita menulis HTML-like code dalam JavaScript.

```jsx
// HTML biasa
<div>Hello World</div>

// JSX dengan expression
<div>{variableName}</div>

// JSX dengan JavaScript logic
<div>{isActive ? 'Active' : 'Inactive'}</div>
```

### 2. Functional Components

Component adalah building block utama React. Function component adalah function JavaScript yang return JSX.

```jsx
// Basic component
function MyComponent() {
  return <div>Hello</div>;
}

// Component dengan logic
function MyComponent() {
  const name = "React";
  return <div>Hello {name}</div>;
}
```

**Rules:**
- Component name harus **PascalCase** (huruf besar di awal)
- Harus **return** JSX
- Dapat menerima **props** (akan dipelajari di Hari 2)

### 3. Conditional Rendering

Ada beberapa cara melakukan conditional rendering di React:

#### a. Ternary Operator
```jsx
{isComplete ? 'Selesai' : 'Belum Selesai'}
```

#### b. Logical AND (&&)
```jsx
{priority === 'high' && <Badge text="High Priority" />}
```

#### c. If-Else (di luar JSX)
```jsx
function getStatus() {
  if (isComplete) return 'Selesai';
  return 'Belum';
}

return <div>{getStatus()}</div>;
```

### 4. Inline Styling

React menggunakan object untuk inline styling dengan camelCase property names:

```jsx
// ❌ HTML style (kebab-case)
<div style="background-color: red; text-align: center"></div>

// ✅ React style (camelCase object)
<div style={{
  backgroundColor: 'red',
  textAlign: 'center'
}}></div>
```

---

## 🐛 Common Mistakes & Solutions

### 1. Component name lowercase
```jsx
// ❌ SALAH
function header() { ... }
<header />  // Ini HTML tag, bukan component

// ✅ BENAR
function Header() { ... }
<Header />  // Ini React component
```

### 2. Missing return statement
```jsx
// ❌ SALAH
function Header() {
  <div>Hello</div>  // Tidak ada return
}

// ✅ BENAR
function Header() {
  return <div>Hello</div>;
}
```

### 3. Incorrect JSX expression syntax
```jsx
// ❌ SALAH
<div>"taskName"</div>  // String literal

// ✅ BENAR
<div>{taskName}</div>  // JavaScript expression
```

---

## 🎯 Quiz & Answers

### Q1: Apa yang terjadi kalau `isComplete` diubah jadi `true`?

**Jawaban:**
Karena ada 2 conditional rendering yang menggunakan `isComplete`:
1. **Background** berubah dari `white` → `#d1fae5` (hijau muda)
2. **Text decoration** berubah dari `none` → `line-through` (tercoret)

Ini menggunakan ternary operator: `kondisi ? nilai_true : nilai_false`

---

### Q2: Kenapa badge priority bisa hilang/muncul?

**Jawaban:**
Karena badge menggunakan **conditional rendering dengan `&&` operator**:

```jsx
{priority === 'high' && <span>🔥 High Priority</span>}
```

Cara kerjanya:
- Jika `priority === 'high'` → `true` → badge **muncul**
- Jika `priority !== 'high'` → `false` → badge **tidak render** (hilang)

Ini berbeda dengan ternary operator yang selalu render sesuatu.

---

### Q3: Apa bedanya `{taskName}` dengan `"Belajar React"`?

**Jawaban:**
- `{taskName}` adalah **JSX expression** (JavaScript variable/expression)
  - Nilainya dinamis, bisa berubah
  - Pakai curly braces `{}`
  
- `"Belajar React"` adalah **string literal** 
  - Nilainya statis, hardcoded
  - Selalu tampil text yang sama

```jsx
const taskName = "Belajar React";

<span>{taskName}</span>        // Dynamic - tampil nilai variable
<span>"Belajar React"</span>   // Static - selalu tampil text ini
```

---

## 📸 Final Result

![Todo App Screenshot]
- Header dengan background biru
- 3 Todo items dengan badge "High Priority"
- Footer dengan total tasks dan tanggal

---

## 🎓 Key Takeaways

1. ✅ React component adalah JavaScript function yang return JSX
2. ✅ Component name harus PascalCase (huruf besar)
3. ✅ JSX expression menggunakan curly braces `{}`
4. ✅ Conditional rendering: ternary `? :` dan logical `&&`
5. ✅ Inline styling menggunakan object dengan camelCase
6. ✅ Component bisa di-reuse berkali-kali

---

## 🚀 Next Steps (Hari 2)

**Topik:** Props & Component Communication

Yang akan dipelajari:
- Passing data dari parent ke child component
- Props destructuring
- Props validation
- Membuat truly reusable components
- Component composition patterns

---

## 📝 Homework

Sebelum lanjut Hari 2, coba jawab:
1. Apa itu **props**?
2. Bagaimana cara **passing data** dari App ke TodoItem?
3. Kenapa component harus **reusable**?

---

## 🔗 Resources

- [React Official Docs](https://react.dev)
- [Vite Documentation](https://vitejs.dev)
- [MDN: JavaScript Basics](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

---

**Progress:** Hari 1 ✅ | Hari 2 ⏳ | Hari 3-7 📅

**Last Updated:** 19 November 2025