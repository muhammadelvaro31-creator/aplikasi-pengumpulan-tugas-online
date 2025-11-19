<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Pengumpulan Tugas (Online - Supabase)</title>
    <!-- Memuat Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Memuat Supabase Client -->
    <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
    <style>
        /* Menggunakan font Inter */
        body {
            font-family: 'Inter', sans-serif;
        }
        
        /* CSS untuk loader */
        .loader {
            border: 5px solid #f3f3f3;
            border-top: 5px solid #3498db;
            border-radius: 50%;
            width: 50px;
            height: 50px;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        .hidden {
            display: none;
        }
    </style>
</head>
<body class="bg-gray-100 text-gray-800">

    <!-- Kontainer Loader Awal (Sekarang terlihat) -->
    <div id="loaderContainer" class="fixed inset-0 z-50 flex items-center justify-center bg-white">
        <div class="loader"></div>
        <p class="ml-4 text-lg font-medium">Menghubungkan ke database...</p>
    </div>

    <!-- Notifikasi Pesan -->
    <div id="messageBox" class="hidden fixed top-5 right-5 z-50 bg-green-500 text-white px-6 py-3 rounded-lg shadow-lg transition-opacity duration-300">
        <span id="messageText"></span>
    </div>

    <!-- Konten Utama Aplikasi (Sekarang tersembunyi) -->
    <div id="mainContent" class="hidden container mx-auto max-w-7xl p-4 md:p-8">

        <!-- Header -->
        <header class="mb-8 p-6 bg-white rounded-lg shadow-md">
            <h1 class="text-3xl font-bold text-blue-700">Sistem Pengumpulan Tugas (Online)</h1>
            <p class="mt-2 text-gray-600">Buat tugas baru atau kumpulkan tugas yang sudah ada.</p>
            <div class="mt-4 p-3 bg-blue-50 border border-blue-200 rounded-md">
                 <label for="userName" class="block text-sm font-medium text-gray-700">Nama Anda:</label>
                 <input type="text" id="userName" name="userName"
                           class="mt-1 block w-full md:w-1/2 px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500"
                           placeholder="Masukkan nama Anda...">
                <p class="text-xs text-gray-500 mt-1">Nama ini akan digunakan saat Anda membuat atau mengumpulkan tugas.</p>
            </div>
        </header>

        <!-- Layout Grid Utama -->
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">

            <!-- Kolom 1: Buat Tugas Baru -->
            <aside class="lg:col-span-1">
                <div class="sticky top-8 bg-white p-6 rounded-lg shadow-md">
                    <h2 class="text-2xl font-semibold mb-4 border-b pb-2">Buat Tugas Baru</h2>
                    <form id="createAssignmentForm" class="space-y-4">
                        <div>
                            <label for="title" class="block text-sm font-medium text-gray-700">Judul Tugas</label>
                            <input type="text" id="title" name="title" required
                                   class="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500">
                        </div>
                        <div>
                            <label for="description" class="block text-sm font-medium text-gray-700">Deskripsi</label>
                            <textarea id="description" name="description" rows="4" required
                                      class="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500"></textarea>
                        </div>
                        <div>
                            <label for="dueDate" class="block text-sm font-medium text-gray-700">Tenggat Waktu</label>
                            <input type="datetime-local" id="dueDate" name="dueDate" required
                                   class="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500">
                        </div>
                        <button type="submit"
                                class="w-full flex justify-center py-3 px-4 border border-transparent rounded-lg shadow-sm text-sm font-medium text-white bg-blue-600 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 transition-colors">
                            Buat Tugas
                        </button>
                    </form>
                </div>
            </aside>

            <!-- Kolom 2: Daftar Tugas -->
            <main class="lg:col-span-2">
                <h2 class="text-2xl font-semibold mb-4">Daftar Tugas Aktif</h2>
                <div id="assignmentList" class="space-y-4">
                    <!-- Kartu Tugas akan dimuat di sini oleh JavaScript -->
                    <p class="text-gray-500">Memuat tugas...</p>
                </div>
            </main>

        </div>
    </div>

    <!-- Modal: Kumpulkan Tugas -->
    <div id="submitModal" class="hidden fixed inset-0 z-40 bg-black bg-opacity-60 flex items-center justify-center p-4">
        <div class="bg-white rounded-lg shadow-2xl p-6 w-full max-w-lg">
            <div class="flex justify-between items-center mb-4">
                <h3 class="text-xl font-semibold">Kumpulkan Tugas</h3>
                <button id="closeSubmitModal" class="text-gray-500 hover:text-gray-800">&times;</button>
            </div>
            <h4 id="submitModalTitle" class="text-lg font-medium text-blue-700 mb-4">Judul Tugas</h4>
            <form id="submitAssignmentForm" class="space-y-4">
                <!-- ID tugas akan disimpan di sini -->
                <input type="hidden" id="submitAssignmentId">
                
                <div>
                    <label for="submissionLink" class="block text-sm font-medium text-gray-700">Link Tugas (Google Drive, GitHub, dll.)</label>
                    <input type="url" id="submissionLink" placeholder="https://..." required
                           class="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500">
                </div>
                <div>
                    <label for="submissionComment" class="block text-sm font-medium text-gray-700">Komentar (Opsional)</label>
                    <textarea id="submissionComment" rows="3"
                              class="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500"></textarea>
                </div>
                <button type="submit"
                        class="w-full flex justify-center py-3 px-4 border border-transparent rounded-lg shadow-sm text-sm font-medium text-white bg-green-600 hover:bg-green-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-green-500 transition-colors">
                    Kirim Tugas
                </button>
            </form>
        </div>
    </div>

    <!-- Modal: Lihat Pengumpulan -->
    <div id="viewModal" class="hidden fixed inset-0 z-40 bg-black bg-opacity-60 flex items-center justify-center p-4">
        <div class="bg-white rounded-lg shadow-2xl p-6 w-full max-w-2xl max-h-[80vh] flex flex-col">
            <div class="flex justify-between items-center mb-4 border-b pb-2">
                <h3 class="text-xl font-semibold">Daftar Pengumpulan</h3>
                <button id="closeViewModal" class="text-gray-500 hover:text-gray-800">&times;</button>
            </div>
            <h4 id="viewModalTitle" class="text-lg font-medium text-blue-700 mb-4">Judul Tugas</h4>
            <div id="submissionList" class="overflow-y-auto space-y-3 pr-2">
                <!-- Daftar pengumpulan akan dimuat di sini -->
                <p class="text-gray-500">Memuat data pengumpulan...</p>
            </div>
        </div>
    </div>

    <!-- Script Utama Aplikasi -->
    <script>
        // --- Inisialisasi Supabase ---
        // URL DAN KUNCI ANDA SUDAH DIMASUKKAN
        const SUPABASE_URL = 'https://kcampheqpwmuaakkuddk.supabase.co';
        const SUPABASE_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImtjYW1waGVxcHdtdWFha2t1ZGRrIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NjM1NDQxNzgsImV4cCI6MjA3OTEyMDE3OH0.d6fQo_EN6sbOI_MiVEkYJXY2JzP4_QFFJNL1HhGxwZU';
        
        let supabase;
        try {
             // FIX: Panggil createClient dari objek global 'window.supabase'
             supabase = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);
        } catch (error) {
            console.error("Kesalahan inisialisasi Supabase:", error);
            document.getElementById('loaderContainer').innerHTML = '<p class="text-red-500">Gagal menginisialisasi Supabase. Periksa URL dan Kunci.</p>';
        }

        // --- Kunci LocalStorage untuk Nama Pengguna ---
        const USER_NAME_KEY = 'tugasOnline_userName';
        
        // --- Elemen DOM ---
        const loaderContainer = document.getElementById('loaderContainer');
        const mainContent = document.getElementById('mainContent');
        const assignmentList = document.getElementById('assignmentList');
        const createAssignmentForm = document.getElementById('createAssignmentForm');
        const userNameInput = document.getElementById('userName');
        
        // Elemen Modal Submit
        const submitModal = document.getElementById('submitModal');
        const closeSubmitModal = document.getElementById('closeSubmitModal');
        const submitModalTitle = document.getElementById('submitModalTitle');
        const submitAssignmentForm = document.getElementById('submitAssignmentForm');
        const submitAssignmentId = document.getElementById('submitAssignmentId');
        
        // Elemen Modal View
        const viewModal = document.getElementById('viewModal');
        const closeViewModal = document.getElementById('closeViewModal');
        const viewModalTitle = document.getElementById('viewModalTitle');
        const submissionList = document.getElementById('submissionList');

        // Elemen Notifikasi
        const messageBox = document.getElementById('messageBox');
        const messageText = document.getElementById('messageText');

        // --- Fungsi Bantuan ---

        /**
         * Menampilkan pesan notifikasi kustom.
         * @param {string} message - Teks pesan.
         * @param {boolean} [isError=false] - Apakah pesan error.
         */
        function showMessage(message, isError = false) {
            messageText.textContent = message;
            messageBox.classList.remove('hidden', 'bg-green-500', 'bg-red-500');
            messageBox.classList.add(isError ? 'bg-red-500' : 'bg-green-500');
            
            setTimeout(() => {
                messageBox.classList.add('hidden');
            }, 3000);
        }

        /**
         * Memformat string ISO Date ke string yang mudah dibaca.
         * @param {string} isoString - String ISO date.
         * @returns {string} String tanggal dan waktu.
         */
        function formatISODateString(isoString) {
            if (!isoString) return 'N/A';
            return new Date(isoString).toLocaleString('id-ID', {
                dateStyle: 'medium',
                timeStyle: 'short'
            });
        }
        
        /**
         * Mendapatkan nama pengguna dari input atau localStorage
         * @returns {string} Nama pengguna.
         */
        function getUserName() {
            const name = userNameInput.value.trim();
            if (name) {
                localStorage.setItem(USER_NAME_KEY, name);
                return name;
            }
            return "Pengguna Anonim";
        }

        // --- Fungsi Modal ---

        function openSubmitModal(id, title) {
            submitAssignmentId.value = id;
            submitModalTitle.textContent = title;
            submitModal.classList.remove('hidden');
        }

        function closeSubmitModalHandler() {
            submitModal.classList.add('hidden');
            submitAssignmentForm.reset();
        }

        async function openViewModal(id, title) {
            viewModalTitle.textContent = title;
            viewModal.classList.remove('hidden');
            await loadSubmissions(id); // Memuat data spesifik untuk modal ini
        }

        function closeViewModalHandler() {
            viewModal.classList.add('hidden');
            submissionList.innerHTML = '<p class="text-gray-500">Memuat...</p>';
        }

        // --- Fungsi Inti Aplikasi ---

        /**
         * Inisialisasi Aplikasi (dengan Supabase).
         */
        async function initApp() {
            if (!supabase || SUPABASE_URL.includes('URL_PROYEK')) {
                 loaderContainer.innerHTML = '<p class="text-red-500 p-4 text-center"><b>Kesalahan Konfigurasi:</b><br>Harap masukkan Supabase URL dan Key Anda di dalam file HTML (baris 210-211) sesuai panduan.</p>';
                 return;
            }
            
            // Muat nama pengguna dari localStorage
            userNameInput.value = localStorage.getItem(USER_NAME_KEY) || '';
            
            // Simpan nama pengguna saat input kehilangan fokus
            userNameInput.addEventListener('blur', () => {
                localStorage.setItem(USER_NAME_KEY, userNameInput.value.trim());
            });

            // Tampilkan konten utama dan muat tugas
            mainContent.classList.remove('hidden');
            loaderContainer.classList.add('hidden');
            await loadAssignments();
        }


        /**
         * Memuat dan me-render daftar tugas dari Supabase.
         */
        async function loadAssignments() {
            assignmentList.innerHTML = '<p class="text-gray-500">Memuat tugas...</p>';
            
            const { data, error } = await supabase
                .from('assignments') // Nama tabel
                .select('*')
                .order('created_at', { ascending: false });

            if (error) {
                console.error("Error loading assignments:", error.message);
                showMessage("Gagal memuat tugas: " + error.message, true);
                assignmentList.innerHTML = '<p class="text-red-500">Gagal memuat tugas.</p>';
                return;
            }
            
            if (data.length === 0) {
                assignmentList.innerHTML = '<p class="text-gray-500">Belum ada tugas yang dibuat. Jadilah yang pertama!</p>';
                return;
            }

            renderAssignments(data);
        }

        /**
         * Me-render daftar tugas ke DOM.
         * @param {Array} assignments - Array objek tugas dari Supabase.
         */
        function renderAssignments(assignments) {
            assignmentList.innerHTML = ''; // Kosongkan daftar
            assignments.forEach(task => {
                // 'due_date' dari Supabase adalah string timestamp
                const isOverdue = new Date(task.due_date) < new Date();
                const card = document.createElement('div');
                card.className = 'bg-white p-5 rounded-lg shadow-md transition hover:shadow-lg';
                card.innerHTML = `
                    <div class="flex justify-between items-start">
                        <h3 class="text-xl font-semibold text-blue-800">${task.title}</h3>
                        <span class="text-xs font-medium px-2 py-1 rounded-full ${isOverdue ? 'bg-red-100 text-red-800' : 'bg-green-100 text-green-800'}">
                            ${isOverdue ? 'Terlambat' : 'Aktif'}
                        </span>
                    </div>
                    <p class="text-sm text-gray-600 mt-2">${task.description}</p>
                    <div class="mt-4 text-sm text-gray-500">
                        <p><strong>Dibuat oleh:</strong> <span class="font-medium text-gray-700">${task.created_by}</span></p>
                        <p><strong>Tenggat:</strong> ${formatISODateString(task.due_date)}</p>
                    </div>
                    <div class="mt-4 pt-4 border-t flex flex-wrap gap-2">
                        <button data-id="${task.id}" data-title="${task.title}"
                                class="btn-submit flex-1 min-w-[120px] bg-green-600 text-white px-4 py-2 rounded-md text-sm font-medium hover:bg-green-700 transition">
                            Kumpulkan Tugas
                        </button>
                        <button data-id="${task.id}" data-title="${task.title}"
                                class="btn-view flex-1 min-w-[120px] bg-gray-200 text-gray-800 px-4 py-2 rounded-md text-sm font-medium hover:bg-gray-300 transition">
                            Lihat Pengumpulan
                        </button>
                    </div>
                `;
                assignmentList.appendChild(card);
            });

            // Tambahkan event listener ke tombol yang baru dibuat
            document.querySelectorAll('.btn-submit').forEach(btn => {
                btn.addEventListener('click', () => {
                    openSubmitModal(btn.dataset.id, btn.dataset.title);
                });
            });

            document.querySelectorAll('.btn-view').forEach(btn => {
                btn.addEventListener('click', () => {
                    openViewModal(btn.dataset.id, btn.dataset.title);
                });
            });
        }

        /**
         * Memuat daftar pengumpulan untuk tugas tertentu.
         * @param {string} assignmentId - ID tugas (dari Supabase, biasanya UUID atau angka).
         */
        async function loadSubmissions(assignmentId) {
            submissionList.innerHTML = '<p class="text-gray-500">Memuat...</p>';

            const { data, error } = await supabase
                .from('submissions') // Nama tabel
                .select('*')
                .eq('assignment_id', assignmentId) // Filter berdasarkan ID tugas
                .order('created_at', { ascending: false });

            if (error) {
                console.error("Error loading submissions:", error.message);
                submissionList.innerHTML = '<p class="text-red-500">Gagal memuat data pengumpulan.</p>';
                return;
            }

            if (data.length === 0) {
                submissionList.innerHTML = '<p class="text-gray-500">Belum ada yang mengumpulkan tugas ini.</p>';
                return;
            }
            
            submissionList.innerHTML = ''; // Kosongkan
            data.forEach(sub => {
                const item = document.createElement('div');
                item.className = 'border rounded-md p-4 bg-gray-50';
                item.innerHTML = `
                    <div class="flex justify-between items-center">
                        <span class="font-medium text-blue-700">${sub.student_id}</span>
                        <span class="text-xs text-gray-500">${formatISODateString(sub.created_at)}</span>
                    </div>
                    <p class="text-sm text-gray-700 my-2">${sub.comment || '<i>Tidak ada komentar.</i>'}</p>
                        <a href="${sub.link}" target="_blank" rel="noopener noreferrer"
                           class="text-sm text-blue-600 hover:underline break-all">
                           Lihat Link Tugas
                        </a>
                    `;
                submissionList.appendChild(item);
            });
        }

        // --- Event Handlers ---

        /**
         * Handler untuk membuat tugas baru.
         */
        async function handleCreateAssignment(e) {
            e.preventDefault();
            const form = e.target;
            const title = form.title.value;
            const description = form.description.value;
            const dueDate = form.dueDate.value;
            const userName = getUserName();

            if (!title || !description || !dueDate) {
                showMessage("Harap isi semua bidang.", true);
                return;
            }
             if (userName === "Pengguna Anonim" || !userName) {
                showMessage("Harap isi 'Nama Anda' terlebih dahulu.", true);
                userNameInput.focus();
                return;
            }

            try {
                const newAssignment = {
                    // 'id' dan 'created_at' akan dibuat otomatis oleh Supabase
                    title: title,
                    description: description,
                    due_date: new Date(dueDate).toISOString(), // Nama kolom di Supabase
                    created_by: userName // Nama kolom di Supabase
                };
                
                const { error } = await supabase.from('assignments').insert([newAssignment]);

                if (error) {
                    throw error;
                }
                
                showMessage("Tugas baru berhasil dibuat!");
                form.reset();
                await loadAssignments(); // Muat ulang daftar

            } catch (error) {
                console.error("Error creating assignment:", error);
                showMessage(`Gagal membuat tugas: ${error.message}`, true);
            }
        }

        /**
         * Handler untuk mengirimkan tugas.
         */
        async function handleSubmitSubmission(e) {
            e.preventDefault();
            const form = e.target;
            const assignmentId = submitAssignmentId.value;
            const link = form.submissionLink.value;
            const comment = form.submissionComment.value;
            const userName = getUserName();

            if (!link) {
                showMessage("Link tugas tidak boleh kosong.", true);
                return;
            }
            if (userName === "Pengguna Anonim" || !userName) {
                showMessage("Harap isi 'Nama Anda' terlebih dahulu di halaman utama.", true);
                closeSubmitModalHandler();
                userNameInput.focus();
                return;
            }

            try {
                const newSubmission = {
                    // 'id' dan 'created_at' otomatis
                    assignment_id: assignmentId, // Nama kolom di Supabase
                    student_id: userName, // Nama kolom di Supabase
                    link: link,
                    comment: comment
                };

                const { error } = await supabase.from('submissions').insert([newSubmission]);

                if (error) {
                    throw error;
                }

                showMessage("Tugas berhasil dikumpulkan!");
                closeSubmitModalHandler();

            } catch (error) {
                console.error("Error submitting assignment:", error);
                showMessage(`Gagal mengumpulkan tugas: ${error.message}`, true);
            }
        }

        // --- Inisialisasi Event Listeners ---
        
        // Panggil inisialisasi saat DOM siap
        document.addEventListener('DOMContentLoaded', initApp);

        // Listener form
        createAssignmentForm.addEventListener('submit', handleCreateAssignment);
        submitAssignmentForm.addEventListener('submit', handleSubmitSubmission);

        // Listener tombol tutup modal
        closeSubmitModal.addEventListener('click', closeSubmitModalHandler);
        closeViewModal.addEventListener('click', closeViewModalHandler);

        // Tutup modal jika klik di luar area konten
        submitModal.addEventListener('click', (e) => {
            if (e.target === submitModal) closeSubmitModalHandler();
        });
        viewModal.addEventListener('click', (e) => {
            if (e.target === submitModal) closeViewModalHandler();
        });

    </script>
</body>
</html>
