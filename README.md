# excalidraw-skill

<div align="center">
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT">
  <img src="https://img.shields.io/badge/Universal_AI_Agent_Skill-orange?style=for-the-badge" alt="Universal AI Agent Skill">
  <img src="https://img.shields.io/badge/Category-design-purple?style=for-the-badge" alt="Category: design">
</div>

## English

### Overview
The `excalidraw` skill allows an AI agent to create hand-drawn style diagrams by generating standard Excalidraw element JSON. These diagrams are saved as `.excalidraw` files, which can be directly opened and edited on [excalidraw.com](https://excalidraw.com). This skill is perfect for generating architecture diagrams, flowcharts, sequence diagrams, and concept maps without needing any rendering libraries, accounts, or API keys—just pure JSON.

### When to Use
Use this skill to generate `.excalidraw` files for:
*   Architecture diagrams
*   Flowcharts
*   Sequence diagrams
*   Concept maps
*   Any visual representation that benefits from a hand-drawn, informal aesthetic.

The generated files can be easily shared or collaboratively edited by uploading them to excalidraw.com.

### Quick Start

1.  **Load the Skill**: (Already done if you're reading this).
2.  **Write the Elements JSON**: Create a JSON array of Excalidraw element objects that define your diagram.
3.  **Save the File**: Use the `write_file` tool to save the JSON content into a `.excalidraw` file, wrapped in the standard Excalidraw envelope.
4.  **Upload for Sharing (Optional)**: Use the `scripts/upload.py` script via the terminal to upload the file and get a shareable link.

**Example: Saving a Diagram**
Wrap your elements array in the standard `.excalidraw` envelope and save it:
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "hermes-agent",
  "elements": [
    { "type": "rectangle", "id": "r1", "x": 100, "y": 100, "width": 200, "height": 100 },
    { "type": "text", "id": "t1", "x": 150, "y": 138, "text": "Hello", "fontSize": 20, "fontFamily": 1 }
  ],
  "appState": {
    "viewBackgroundColor": "#ffffff"
  }
}
```
Save this content to a file like `my_diagram.excalidraw`.

**Example: Uploading for a Shareable Link**
```bash
python skills/diagramming/excalidraw/scripts/upload.py ~/diagrams/my_diagram.excalidraw
```
This requires the `cryptography` pip package.

### Key Features

#### Element Format
*   **Required Fields**: All elements must have `type`, `id` (unique string), `x`, `y`, `width`, and `height`.
*   **Defaults**: The skill uses sensible defaults for a hand-drawn look (`roughness: 1`, `strokeWidth: 2`, `strokeColor: "#1e1e1e"`).
*   **Element Types**: Supports `rectangle`, `ellipse`, `diamond`, `text`, and `arrow`.

#### Labeled Shapes (Container Binding)
**Crucial Point**: Do NOT use a `"label"` property on shapes. It will be ignored. You **must** create a separate `text` element and bind it to the shape using `containerId` and `boundElements`.

```json
[
  { "type": "rectangle", "id": "r1", "x": 100, "y": 100, "width": 200, "height": 80,
    "boundElements": [{ "id": "t_r1", "type": "text" }] },
  { "type": "text", "id": "t_r1", "containerId": "r1", "text": "Hello", "fontSize": 20, "fontFamily": 1 }
]
```
The text element will be automatically centered inside its container.

#### Arrows and Bindings
*   Arrows are defined by a series of `[dx, dy]` points relative to their `x, y` position.
*   Connect arrows to shapes using `startBinding` and `endBinding` properties, which reference the `elementId` of the target shape. This ensures arrows stay connected when shapes are moved.

#### Drawing Order (Z-order)
The order of elements in the JSON array determines their stacking order (first = back, last = front). A good practice is to emit elements progressively: background -> shape -> its bound text -> its connecting arrows -> the next shape.

#### Sizing and Color
*   **Font Sizes**: Use a minimum of `16px` for body text/labels and `20px` for titles. Never go below `14px`.
*   **Element Sizes**: Ensure shapes are large enough to contain their labels (e.g., min 120x60 for a labeled rectangle).
*   **Color Palette**: The skill provides a standard color palette for consistency (e.g., Light Blue `#a5d8ff` for Primary/Input, Light Green `#b2f2bb` for Success/Output).

### Pitfalls
*   **Incorrect Labeling**: Remember to use container binding for labels, not a non-existent `"label"` property.
*   **Text Contrast**: Ensure text is readable. Never use light gray on a white background. The minimum recommended color is `#757575`.
*   **Emoji**: Avoid using emoji in text, as they do not render correctly in Excalidraw's default hand-drawn font.
*   **Drawing Order**: A logical drawing order is crucial for correct element stacking.

## Bahasa Indonesia

### Gambaran Umum
Skill `excalidraw` memungkinkan agen AI untuk membuat diagram bergaya gambar tangan dengan menghasilkan JSON elemen Excalidraw standar. Diagram-diagram ini disimpan sebagai file `.excalidraw`, yang dapat langsung dibuka dan diedit di [excalidraw.com](https://excalidraw.com). Skill ini sangat cocok untuk membuat diagram arsitektur, diagram alir, diagram urutan, dan peta konsep tanpa memerlukan pustaka rendering, akun, atau kunci API—hanya JSON murni.

### Kapan Menggunakan
Gunakan skill ini untuk menghasilkan file `.excalidraw` untuk:
*   Diagram arsitektur
*   Diagram alir (Flowchart)
*   Diagram urutan (Sequence diagram)
*   Peta konsep
*   Representasi visual apa pun yang mendapat manfaat dari estetika gambar tangan yang informal.

File yang dihasilkan dapat dengan mudah dibagikan atau diedit secara kolaboratif dengan mengunggahnya ke excalidraw.com.

### Mulai Cepat

1.  **Muat Skill**: (Sudah selesai jika Anda membaca ini).
2.  **Tulis JSON Elemen**: Buat array JSON dari objek elemen Excalidraw yang mendefinisikan diagram Anda.
3.  **Simpan File**: Gunakan alat `write_file` untuk menyimpan konten JSON ke dalam file `.excalidraw`, yang dibungkus dalam amplop standar Excalidraw.
4.  **Unggah untuk Berbagi (Opsional)**: Gunakan skrip `scripts/upload.py` melalui terminal untuk mengunggah file dan mendapatkan tautan yang dapat dibagikan.

**Contoh: Menyimpan Diagram**
Bungkus array elemen Anda dalam amplop standar `.excalidraw` dan simpan:
```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "hermes-agent",
  "elements": [
    { "type": "rectangle", "id": "r1", "x": 100, "y": 100, "width": 200, "height": 100 },
    { "type": "text", "id": "t1", "x": 150, "y": 138, "text": "Halo", "fontSize": 20, "fontFamily": 1 }
  ],
  "appState": {
    "viewBackgroundColor": "#ffffff"
  }
}
```
Simpan konten ini ke file seperti `diagram_saya.excalidraw`.

**Contoh: Mengunggah untuk Tautan yang Dapat Dibagikan**
```bash
python skills/diagramming/excalidraw/scripts/upload.py ~/diagrams/diagram_saya.excalidraw
```
Ini memerlukan paket pip `cryptography`.

### Fitur Utama

#### Format Elemen
*   **Bidang yang Diperlukan**: Semua elemen harus memiliki `type`, `id` (string unik), `x`, `y`, `width`, dan `height`.
*   **Default**: Skill ini menggunakan default yang masuk akal untuk tampilan gambar tangan (`roughness: 1`, `strokeWidth: 2`, `strokeColor: "#1e1e1e"`).
*   **Jenis Elemen**: Mendukung `rectangle`, `ellipse`, `diamond`, `text`, dan `arrow`.

#### Bentuk Berlabel (Pengikatan Kontainer)
**Poin Krusial**: Jangan gunakan properti `"label"` pada bentuk. Itu akan diabaikan. Anda **harus** membuat elemen `text` terpisah dan mengikatnya ke bentuk menggunakan `containerId` dan `boundElements`.

```json
[
  { "type": "rectangle", "id": "r1", "x": 100, "y": 100, "width": 200, "height": 80,
    "boundElements": [{ "id": "t_r1", "type": "text" }] },
  { "type": "text", "id": "t_r1", "containerId": "r1", "text": "Halo", "fontSize": 20, "fontFamily": 1 }
]
```
Elemen teks akan secara otomatis terpusat di dalam wadahnya.

#### Panah dan Pengikatan
*   Panah ditentukan oleh serangkaian titik `[dx, dy]` relatif terhadap posisi `x, y` mereka.
*   Hubungkan panah ke bentuk menggunakan properti `startBinding` dan `endBinding`, yang mereferensikan `elementId` dari bentuk target. Ini memastikan panah tetap terhubung saat bentuk dipindahkan.

#### Urutan Gambar (Z-order)
Urutan elemen dalam array JSON menentukan urutan tumpukan mereka (pertama = belakang, terakhir = depan). Praktik yang baik adalah mengeluarkan elemen secara progresif: latar belakang -> bentuk -> teks terikatnya -> panah penghubungnya -> bentuk berikutnya.

#### Ukuran dan Warna
*   **Ukuran Font**: Gunakan minimal `16px` untuk teks isi/label dan `20px` untuk judul. Jangan pernah di bawah `14px`.
*   **Ukuran Elemen**: Pastikan bentuk cukup besar untuk menampung labelnya (misalnya, minimal 120x60 untuk persegi panjang berlabel).
*   **Palet Warna**: Skill ini menyediakan palet warna standar untuk konsistensi (mis., Biru Muda `#a5d8ff` untuk Primer/Input, Hijau Muda `#b2f2bb` untuk Sukses/Output).

### Jebakan
*   **Pelabelan yang Salah**: Ingatlah untuk menggunakan pengikatan kontainer untuk label, bukan properti `"label"` yang tidak ada.
*   **Kontras Teks**: Pastikan teks dapat dibaca. Jangan pernah menggunakan abu-abu muda di latar belakang putih. Warna minimum yang disarankan adalah `#757575`.
*   **Emoji**: Hindari menggunakan emoji dalam teks, karena tidak dirender dengan benar dalam font gambar tangan default Excalidraw.
*   **Urutan Gambar**: Urutan gambar yang logis sangat penting untuk penumpukan elemen yang benar.
