# Color Toggle Box
## Deskripsi Aplikasi
Aplikasi counter menggunakan Jetpack Compose dengan dua tombol: Tambah (+) dan Kurang (-)

## Penjelasan Kode

### MainActivity.kt

#### Implementasi State Management
##### **1. State Declaration**
```kotlin
var isRed by remember { mutableStateOf(true) }
```
1. mutableStateOf(0): Membuat state yang dapat berubah dengan nilai awal true
2. remember: Memastikan state bertahan saat recomposition
3. by: Memungkinkan akses langsung ke nilai tanpa .value

##### **2. Reactive UI Pattern**
```kotlin
val boxColor = if (isRed) Color.Red else Color.Green
```
UI akan mengikuti perubahan state berdasarkan perilaku user secara real-time.

#### Flow State
1. Initial State: Kotak berwarna merah (isRed = true)
3. State Update: isRed = !isRed (boolean)
4. UI Recomposition: Compose secara otomatis merender ulang UI dengan warna baru
5. Visual Feedback: Kotak berubah warna (merah > hijau dan sebaliknya)

## Mengapa Compose Lebih Sederhana daripada XML?
Jetpack compose lebih sederhana dibanding dengan XML karena .... 
1. Compose memakai paradigma deklaratif dan satu bahasa yaitu Kotlin, sedangkan XML masih bersifat imperatif dan kodenya terpisah (UI di XML, logic di Kotlin/Java).
2. UI ditulis dalam bentuk fungsi dan bisa dipecah menjadi composable kecil-kecil yang mudah dipakai ulang.
3. Tidak memerlukan nested XML panjang, sehingga tampak clean dan modular.
