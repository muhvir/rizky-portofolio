## Deskripsi Website
Website profil pribadi mahasiswa Sistem Informasi yang menampilkan identitas diri, keahlian, dan portofolio proyek. Dirancang dengan tampilan dark mode futuristik yang profesional.

## Target Pengguna
- Dosen & civitas akademik
- Rekruter / HRD perusahaan teknologi
- Rekan mahasiswa untuk kolaborasi proyek
- Siapapun yang ingin mengenal Muhammad Rizky Iwamuhvir

## Fitur Website
- ✅ Hero section dengan animasi avatar
- ✅ Tentang saya (About)
- ✅ Daftar keahlian (Skills) dengan card hover effect
- ✅ Portofolio proyek (Projects)
- ✅ Form kontak interaktif
- ✅ Navigasi sticky + hamburger menu mobile
- ✅ Scroll reveal animations
- ✅ Fully responsive (desktop, tablet, mobile)

## Prinsip UI/UX yang Diterapkan

### 1. Konsistensi Visual
- Palet warna konsisten: `#6c63ff` (ungu/indigo) sebagai accent utama
- Tipografi: Space Grotesk (heading) + Inter (body) secara konsisten
- Border-radius dan spacing menggunakan CSS variables (`--radius-md`, `--radius-lg`)

### 2. Hierarki Visual
- Font size berjenjang: hero (3.5rem) → section title (2.5rem) → body (1rem)
- Warna text: primary → secondary → muted untuk membentuk hierarki informasi

### 3. Navigasi Jelas
- Navbar sticky dengan smooth scroll ke tiap section
- Active state pada nav link saat scroll
- Hamburger menu untuk layar mobile

### 4. Feedback Interaksi
- Hover effect pada semua card (translateY, border glow)
- Form validation dengan pesan sukses
- Animasi pulse pada status badge "Tersedia"

### 5. Responsivitas
- Layout berubah grid → single column pada mobile (768px)
- Font size menggunakan `clamp()` untuk fluid typography
- `prefers-reduced-motion` dihormati untuk aksesibilitas

## Teknologi
- HTML5 Semantik
- CSS3 (Custom Properties, Grid, Flexbox, Animations)
- Vanilla JavaScript (Intersection Observer, Event Listeners)
- Google Fonts (Space Grotesk, Inter)

## Struktur File
```
rizky-portfolio/
├── index.html     # File utama website
└── README.md      # Dokumentasi ini
```
