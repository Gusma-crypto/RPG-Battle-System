# RPG Batle Game

Siap 👍 ini aku bikinin **README.md** yang rapi, jelas, dan cocok buat **repo belajar Rust fundamental** (plus keliatan “niat” kalau dilihat orang lain).

Kamu bisa **copas langsung** ke `Readme.md`.

---

````md
# 🦀 Rust Fundamental – RPG Battle Simulation

Project ini adalah latihan **Rust fundamental** dengan studi kasus sederhana:  
**simulasi battle RPG** menggunakan `struct`, `enum`, `method`, dan `Result`.

Tujuan utamanya:
- Memahami **ownership & mutability**
- Menggunakan **enum untuk state**
- Melatih **method & error handling**
- Membiasakan mindset **Rust expression-based**

---

## 📚 Materi yang Dipelajari

### 1️⃣ Enum – Status Hero
```rust
enum HeroStatus {
    Idle,
    Fighting,
    Dead,
}
````

Digunakan untuk merepresentasikan kondisi hero:

* `Idle` → diam
* `Fighting` → sedang bertarung
* `Dead` → mati

---

### 2️⃣ Struct – Hero

```rust
struct Hero {
    name: String,
    level: u32,
    health: u32,
    max_health: u32,
    mana: u32,
    max_mana: u32,
    status: HeroStatus,
}
```

Konsep yang dipelajari:

* Ownership pada `String`
* Data modeling dengan `struct`
* State management via `enum`

---

### 3️⃣ Constructor (`new`)

```rust
fn new(name: String, level: u32) -> Hero
```

Fungsi:

* Menghitung `max_health` dan `max_mana` berdasarkan level
* Inisialisasi hero dalam kondisi `Idle`

---

### 4️⃣ Method `attack`

```rust
fn attack(&self) -> u32
```

* Damage = `level * 10`
* Menggunakan immutable borrow (`&self`)
* Mengembalikan nilai (expression)

---

### 5️⃣ Method `take_damage`

```rust
fn take_damage(&mut self, damage: u32) -> Result<(), String>
```

Konsep penting:

* Mutable borrow (`&mut self`)
* Error handling dengan `Result`
* Perubahan status hero menjadi `Dead` jika HP habis

---

### 6️⃣ Method `heal`

```rust
fn heal(&mut self, amount: u32)
```

* Menambah HP
* HP tidak boleh melebihi `max_health`
* Contoh validasi data dalam method

---

### 7️⃣ Method `is_alive`

```rust
fn is_alive(&self) -> bool
```

* Helper method
* Mengecek apakah hero masih hidup

---

### 8️⃣ Battle Simulation (`main`)

```rust
fn main()
```

Alur:

1. Membuat 2 hero
2. Battle turn-based
3. Hero saling menyerang
4. Battle berhenti jika salah satu mati
5. Menentukan pemenang

---

## ▶️ Cara Menjalankan

Pastikan Rust sudah terinstall:

```bash
rustc --version
```

Jalankan program:

```bash
cargo run
```

Atau langsung:

```bash
rustc src/main.rs
./main
```

---

## 🎯 Output Contoh

```cli
guzelis@guzelis:~/web3/RPG_battle_system$ cargo run
   Compiling RPG_battle_system v0.1.0 (/home/guzelis/web3/RPG_battle_system)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.06s
     Running `target/debug/RPG_battle_system`
=== RPG BATTLE SYSTEM ===

--- Turn 1 ---
Warrior Budi menyerang dengan damage 50!
Mage Ani HP: 150
Mage Ani menyerang dengan damage 40!
Warrior Budi HP: 210

--- Turn 2 ---
Warrior Budi menyerang dengan damage 50!
Mage Ani HP: 100
Mage Ani menyerang dengan damage 40!
Warrior Budi HP: 170

--- Turn 3 ---
Warrior Budi menyerang dengan damage 50!
Mage Ani HP: 50
Mage Ani menyerang dengan damage 40!
Warrior Budi HP: 130

--- Turn 4 ---
Warrior Budi menyerang dengan damage 50!
Mage Ani mati!

=== BATTLE END ===
Pemenang: Warrior Budi
```

---

## 🧠 Catatan Penting Rust

* Rust **mengembalikan nilai dari ekspresi terakhir**
* Jangan pakai `;` kalau ingin return value
* `Result<T, E>` lebih aman daripada panic
* `enum` + `match` = kekuatan utama Rust

---
