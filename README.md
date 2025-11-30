<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


    { "en": "Apa Hubungan Tegangan, Arus, Dan Hambatan Pada Hukum Ohm?", "id": "V = I X R." },
    { "en": "Bagaimana Rumus Daya Listrik (Electric Power) Dasar?", "id": "P = V X I." },
    { "en": "Apa Efek Resistor Disusun Secara Seri Terhadap Hambatan Total?", "id": "R_total = R1 + R2." },
    { "en": "Bagaimana Nilai Hambatan Total Jika Resistor Disusun Paralel?", "id": "1/R_total = 1/R1 + 1/R2." },
    { "en": "Apa Hubungan Periode (Time Period) Dan Frekuensi?", "id": "f = 1 / T." },
    { "en": "Apa Rumus Muatan Pada Kapasitor (Capacitor)?", "id": "Q = C X V." },
    { "en": "Bagaimana Hubungan Lilitan Dan Tegangan Pada Transformator (Transformer)?", "id": "Vp / Vs = Np / Ns." },
    { "en": "Apa Yang Terjadi Pada Arus Di Rangkaian Seri?", "id": "I_total = I1 = I2." },
    { "en": "Bagaimana Tegangan Pada Komponen Dalam Rangkaian Paralel?", "id": "V_total = V1 = V2." },
    { "en": "Apa Hubungan Energi, Daya, Dan Waktu?", "id": "E = P X t." },
    { "en": "Apa Definisi Satu Ampere Dalam Hubungan Muatan?", "id": "I = Q / t." },
    { "en": "Bagaimana Hubungan Reaktansi Induktif (Inductive Reactance) Dan Frekuensi?", "id": "X_L Sebanding Dengan f." },
    { "en": "Apa Efek Kapasitor Paralel Terhadap Kapasitansi Total?", "id": "C_total = C1 + C2." },
    { "en": "Bagaimana Hubungan Reaktansi Kapasitif (Capacitive Reactance) Dan Frekuensi?", "id": "X_C Berbanding Terbalik f." },
    { "en": "Apa Hukum Kirchhoff Tentang Arus (Kirchhoff's Current Law)?", "id": "Sigma I_masuk = Sigma I_keluar." },
    { "en": "Apa Hukum Kirchhoff Tentang Tegangan (Kirchhoff's Voltage Law)?", "id": "Sigma V_loop = 0." },
    { "en": "Apa Hubungan Fluks Magnetik Dan Lilitan Pada Induktor?", "id": "L Sebanding N Kuadrat." },
    { "en": "Bagaimana Hubungan Tegangan Puncak Dan Tegangan RMS?", "id": "V_peak = V_rms X Akar(2)." },
    { "en": "Apa Fungsi Dioda (Diode) Dalam Rangkaian Arus?", "id": "Arus Satu Arah." },
    { "en": "Apa Hubungan Arus Basis Dan Kolektor Pada Transistor BJT?", "id": "Ic = Beta X Ib." },
    { "en": "Bagaimana Nilai Konduktansi (Conductance) Terhadap Hambatan?", "id": "G = 1 / R." },
    { "en": "Apa Hubungan Kecepatan Sudut Dan Frekuensi?", "id": "Omega = 2 X Pi X f." },
    { "en": "Bagaimana Tegangan Induktor Terhadap Perubahan Arus?", "id": "V = L (di/dt)." },
    { "en": "Apa Hubungan Arus Kapasitor Terhadap Perubahan Tegangan?", "id": "I = C (dv/dt)." },
    { "en": "Apa Rumus Faktor Daya (Power Factor)?", "id": "PF = P / S." },
    { "en": "Bagaimana Hubungan Panjang Kawat Dengan Hambatan?", "id": "R Sebanding L." },
    { "en": "Apa Pengaruh Luas Penampang Kawat Terhadap Hambatan?", "id": "R Berbanding Terbalik A." },
    { "en": "Apa Satuan Dari Tegangan Listrik (Electric Voltage)?", "id": "Volt." },
    { "en": "Apa Satuan Dari Hambatan Listrik (Electrical Resistance)?", "id": "Ohm." },
    { "en": "Apa Satuan Dari Daya Listrik (Electric Power)?", "id": "Watt." },
    { "en": "Apa Satuan Dari Kapasitansi (Capacitance)?", "id": "Farad." },
    { "en": "Apa Satuan Dari Induktansi (Inductance)?", "id": "Henry." },
    { "en": "Apa Hubungan Kutub Magnet Yang Sejenis?", "id": "Tolak Menolak." },
    { "en": "Apa Hubungan Kutub Magnet Yang Berlawanan?", "id": "Tarik Menarik." },
    { "en": "Bagaimana Arus Pada Rangkaian Terbuka (Open Circuit)?", "id": "Nol Ampere." },
    { "en": "Bagaimana Tegangan Pada Rangkaian Hubung Singkat (Short Circuit)?", "id": "Nol Volt." },
    { "en": "Apa Hubungan Suhu Dan Hambatan Pada Konduktor Logam?", "id": "Suhu Naik, R Naik." },
    { "en": "Apa Itu Impedansi (Impedance) Dalam Rangkaian AC?", "id": "Z = R + jX." },
    { "en": "Apa Hubungan Resistansi, Reaktansi, Dan Impedansi?", "id": "Z = Akar(R^2 + X^2)." },
    { "en": "Bagaimana Rumus Efisiensi Transformator (Transformer)?", "id": "P_out / P_in." },
    { "en": "Apa Perbedaan Arus AC Dan Arus DC?", "id": "AC Bolak-balik, DC Searah." },
    { "en": "Apa Fungsi Kapasitor (Capacitor) Dalam Rangkaian DC?", "id": "Blokir DC." },
    { "en": "Apa Fungsi Induktor (Inductor) Dalam Rangkaian AC?", "id": "Hambat Arus AC." },
    { "en": "Apa Hubungan Tegangan Jalur Dan Tegangan Fasa Bintang?", "id": "V_Line = V_Phase X Akar(3)." },
    { "en": "Bagaimana Arus Jalur Dan Arus Fasa Koneksi Bintang?", "id": "I_Line = I_Phase." },
    { "en": "Bagaimana Tegangan Jalur Dan Tegangan Fasa Koneksi Delta?", "id": "V_Line = V_Phase." },
    { "en": "Apa Hubungan Arus Jalur Dan Arus Fasa Delta?", "id": "I_Line = I_Phase X Akar(3)." },
    { "en": "Apa Definisi Frekuensi Resonansi (Resonance Frequency) RLC Seri?", "id": "X_L = X_C." },
    { "en": "Apa Yang Terjadi Pada Impedansi Saat Resonansi Seri?", "id": "Z = R (Minimum)." },
    { "en": "Apa Hubungan Jumlah Kutub Dan Kecepatan Motor AC?", "id": "N Berbanding Terbalik P." },
    { "en": "Bagaimana Hubungan Slip Dan Kecepatan Rotor Motor Induksi?", "id": "S = (Ns - Nr) / Ns." },
    { "en": "Apa Fungsi Fuse (Sekering) Dalam Rangkaian?", "id": "Putus Saat Arus Lebih." },
    { "en": "Apa Hubungan Kerapatan Fluks Dan Luas Penampang?", "id": "B = Phi / A." },
    { "en": "Apa Syarat Arus Mengalir Dalam Rangkaian?", "id": "Loop Tertutup, Beda Potensial." },
    { "en": "Bagaimana Arah Arus Elektron Dibanding Arus Konvensional?", "id": "Berlawanan Arah." },
    { "en": "Apa Hubungan Gaya Gerak Listrik (GGL) Dan Tegangan Jepit?", "id": "E Lebih Besar V_jepit." },
    { "en": "Apa Fungsi Grounding (Pentanahan) Pada Instalasi Listrik?", "id": "Buang Arus Ke Tanah." },
    { "en": "Bagaimana Sifat Hambatan LDR Saat Terkena Cahaya?", "id": "Cahaya Naik, R Turun." },
    { "en": "Bagaimana Sifat Termistor NTC Saat Suhu Naik?", "id": "Suhu Naik, R Turun." },
    { "en": "Apa Yang Dimaksud Dengan Penyearah (Rectifier)?", "id": "AC Jadi DC." },
    { "en": "Apa Output Dari Gerbang Logika AND (Logic Gate)?", "id": "1 Jika Semua 1." },
    { "en": "Apa Output Dari Gerbang Logika OR (Logic Gate)?", "id": "1 Jika Salah Satu 1." },
    { "en": "Apa Fungsi Inverter Dalam Sistem Tenaga?", "id": "DC Jadi AC." },
    { "en": "Apa Hubungan Torque Dan Arus Jangkar Motor DC?", "id": "Torsi Sebanding Ia." },
    { "en": "Apa Hubungan GGL Balik Dan Kecepatan Motor DC?", "id": "Eb Sebanding Kecepatan." },
    { "en": "Apa Satuan Dari Fluks Magnetik (Magnetic Flux)?", "id": "Weber." },
    { "en": "Apa Satuan Dari Kuat Medan Magnet?", "id": "Tesla." },
    { "en": "Bagaimana Cara Mengukur Arus Menggunakan Multimeter?", "id": "Seri." },
    { "en": "Bagaimana Cara Mengukur Tegangan Menggunakan Multimeter?", "id": "Paralel." },
    { "en": "Apa Efek Penambahan Beban Pada Tegangan Baterai?", "id": "V_terminal Turun." },
    { "en": "Apa Itu Resistivitas (Hambatan Jenis) Bahan?", "id": "Rho = R A / L." },
    { "en": "Apa Bahan Yang Memiliki Resistivitas Sangat Rendah?", "id": "Konduktor." },
    { "en": "Apa Bahan Yang Memiliki Resistivitas Sangat Tinggi?", "id": "Isolator." },
    { "en": "Apa Fungsi Relay Dalam Rangkaian Kontrol?", "id": "Saklar Elektromagnetik." },
    { "en": "Apa Hubungan Watt, Volt, Dan Ampere?", "id": "W = V X A." },
    { "en": "Apa Definisi Satu Watt Hour (Energi)?", "id": "3600 Joule." },
    { "en": "Bagaimana Kapasitor Menyimpan Energi?", "id": "Medan Listrik." },
    { "en": "Bagaimana Induktor Menyimpan Energi?", "id": "Medan Magnet." },
    { "en": "Apa Yang Dimaksud Dengan Siklus Kerja (Duty Cycle)?", "id": "Ton / T_total." },
    { "en": "Apa Hubungan Amplitudo Dan Kekuatan Sinyal?", "id": "Power Sebanding Amplitudo Kuadrat." },
    { "en": "Apa Fungsi Transistor Sebagai Saklar (Switch)?", "id": "Cut-off Dan Saturasi." },
    { "en": "Apa Itu Bias Maju (Forward Bias) Pada Dioda?", "id": "Anoda Lebih Positif Katoda." },
    { "en": "Apa Itu Bias Mundur (Reverse Bias) Pada Dioda?", "id": "Anoda Lebih Negatif Katoda." },
    { "en": "Apa Efek Dielektrik Pada Kapasitansi Kapasitor?", "id": "Kapasitansi Naik." },
    { "en": "Apa Rumus Konstanta Waktu Rangkaian RC?", "id": "Tau = R X C." },
    { "en": "Apa Rumus Konstanta Waktu Rangkaian RL?", "id": "Tau = L / R." },
    { "en": "Apa Yang Terjadi Setelah Lima Konstanta Waktu?", "id": "Steady State (Mantap)." },
    { "en": "Apa Hubungan Gain Dan Bandwidth Pada Op-Amp?", "id": "Gain X Bandwidth = Konstan." },
    { "en": "Apa Karakteristik Ideal Impedansi Input Op-Amp?", "id": "Tak Hingga." },
    { "en": "Apa Karakteristik Ideal Impedansi Output Op-Amp?", "id": "Nol." },
    { "en": "Apa Itu Ripple Factor Pada Penyearah?", "id": "V_ac / V_dc." },
    { "en": "Apa Fungsi Filter Kapasitor Pada Power Supply?", "id": "Ratakan Tegangan." },
    { "en": "Bagaimana Prinsip Kerja Generator Listrik?", "id": "Mekanik Jadi Listrik." },
    { "en": "Bagaimana Prinsip Kerja Motor Listrik?", "id": "Listrik Jadi Mekanik." },
    { "en": "Apa Hubungan Medan Listrik Dan Jarak Pelat?", "id": "E = V / d." },
    { "en": "Apa Itu Superkonduktor (Superconductor)?", "id": "Hambatan Nol." },
    { "en": "Apa Fungsi MCB (Miniature Circuit Breaker)?", "id": "Proteksi Arus Lebih." },
    { "en": "Apa Perbedaan Listrik Statis Dan Dinamis?", "id": "Diam Vs Mengalir." },
    { "en": "Apa Itu Arus Eddy (Eddy Current) Pada Inti Besi?", "id": "Arus Pusar (Panas)." },
    { "en": "Bagaimana Cara Mengurangi Rugi Arus Eddy?", "id": "Laminasi Inti." },
    { "en": "Apa Hubungan Baterai Disusun Seri Terhadap Tegangan?", "id": "V_total = V1 + V2." },
    { "en": "Apa Hubungan Baterai Disusun Paralel Terhadap Arus?", "id": "Kapasitas Arus Bertambah." },
    { "en": "Apa Hubungan Hambatan Dalam Baterai Dan Tegangan Terminal?", "id": "V_term = E - (I X r)." },
    { "en": "Apa Rumus Daya Semu (Apparent Power) Sistem AC?", "id": "S = V X I." },
    { "en": "Apa Rumus Daya Reaktif (Reactive Power) Sistem AC?", "id": "Q = V X I X Sin(Phi)." },
    { "en": "Apa Rumus Daya Nyata (Real Power) Sistem AC?", "id": "P = V X I X Cos(Phi)." },
    { "en": "Apa Hubungan Daya Nyata, Semu, Dan Reaktif?", "id": "S^2 = P^2 + Q^2." },
    { "en": "Apa Satuan Dari Daya Semu (Apparent Power)?", "id": "Volt Ampere (VA)." },
    { "en": "Apa Satuan Dari Daya Reaktif (Reactive Power)?", "id": "Volt Ampere Reactive (VAR)." },
    { "en": "Apa Efek Faktor Daya (Power Factor) Rendah?", "id": "Arus Naik, Rugi-rugi Naik." },
    { "en": "Apa Hubungan Induktansi Total Induktor Seri?", "id": "L_total = L1 + L2." },
    { "en": "Apa Hubungan Induktansi Total Induktor Paralel?", "id": "1/L_total = 1/L1 + 1/L2." },
    { "en": "Apa Rumus Energi Yang Tersimpan Dalam Kapasitor?", "id": "E = 1/2 X C X V^2." },
    { "en": "Apa Rumus Energi Yang Tersimpan Dalam Induktor?", "id": "E = 1/2 X L X I^2." },
    { "en": "Apa Output Gerbang Logika NAND (Logic Gate)?", "id": "0 Jika Semua Input 1." },
    { "en": "Apa Output Gerbang Logika NOR (Logic Gate)?", "id": "1 Jika Semua Input 0." },
    { "en": "Apa Output Gerbang Logika XOR (Exclusive OR)?", "id": "1 Jika Input Berbeda." },
    { "en": "Apa Output Gerbang Logika XNOR (Exclusive NOR)?", "id": "1 Jika Input Sama." },
    { "en": "Apa Fungsi Dioda Zener (Zener Diode)?", "id": "Stabilisasi Tegangan." },
    { "en": "Apa Fungsi Light Emitting Diode (LED)?", "id": "Listrik Jadi Cahaya." },
    { "en": "Apa Fungsi Photodiode Dalam Rangkaian?", "id": "Cahaya Jadi Arus." },
    { "en": "Apa Syarat Transistor BJT Mode Saturasi?", "id": "V_ce Mendekati 0." },
    { "en": "Apa Syarat Transistor BJT Mode Cut-off?", "id": "I_b = 0." },
    { "en": "Apa Perbedaan FET Dan BJT Dalam Kontrol?", "id": "FET Tegangan, BJT Arus." },
    { "en": "Apa Karakteristik Input Impedansi Field Effect Transistor (FET)?", "id": "Sangat Tinggi." },
    { "en": "Apa Rumus Penguatan Tegangan Op-Amp Inverting?", "id": "Av = -Rf / Rin." },
    { "en": "Apa Rumus Penguatan Tegangan Op-Amp Non-inverting?", "id": "Av = 1 + (Rf / Rin)." },
    { "en": "Apa Fungsi Rangkaian Voltage Follower Op-Amp?", "id": "Buffer Impedansi." },
    { "en": "Apa Nilai Gain Pada Voltage Follower?", "id": "Satu." },
    { "en": "Apa Hubungan Panjang Gelombang Dan Frekuensi?", "id": "Lambda = v / f." },
    { "en": "Apa Hubungan Kecepatan Cahaya, Frekuensi, Panjang Gelombang?", "id": "c = f X Lambda." },
    { "en": "Apa Definisi Satu Hertz Dalam Detik?", "id": "Satu Siklus Per Detik." },
    { "en": "Apa Hubungan Amplitudo RMS Dan Peak-to-peak?", "id": "V_pp = 2 X V_peak." },
    { "en": "Apa Efek Beban Induktif Terhadap Fasa Arus?", "id": "Arus Tertinggal (Lagging)." },
    { "en": "Apa Efek Beban Kapasitif Terhadap Fasa Arus?", "id": "Arus Mendahului (Leading)." },
    { "en": "Apa Syarat Transfer Daya Maksimum (Maximum Power Transfer)?", "id": "R_sumber = R_beban." },
    { "en": "Apa Tegangan Thevenin (Thevenin Voltage)?", "id": "Tegangan Open Circuit." },
    { "en": "Apa Arus Norton (Norton Current)?", "id": "Arus Short Circuit." },
    { "en": "Apa Hubungan Resistansi Thevenin Dan Norton?", "id": "R_th = R_n." },
    { "en": "Apa Fungsi Jembatan Wheatstone (Wheatstone Bridge)?", "id": "Ukur Hambatan Presisi." },
    { "en": "Apa Syarat Jembatan Wheatstone Seimbang?", "id": "R1 X R4 = R2 X R3." },
    { "en": "Apa Itu Semikonduktor Tipe-N (N-type)?", "id": "Elektron Mayoritas." },
    { "en": "Apa Itu Semikonduktor Tipe-P (P-type)?", "id": "Hole Mayoritas." },
    { "en": "Apa Tegangan Barrier Dioda Silikon?", "id": "0.7 Volt." },
    { "en": "Apa Tegangan Barrier Dioda Germanium?", "id": "0.3 Volt." },
    { "en": "Apa Hubungan Arus Anoda SCR Dan Gate?", "id": "Gate Memicu Konduksi." },
    { "en": "Bagaimana Cara Mematikan SCR (Silicon Controlled Rectifier)?", "id": "Putus Arus Anoda." },
    { "en": "Apa Rumus Gaya Lorentz Pada Kawat Berarus?", "id": "F = B X I X L." },
    { "en": "Apa Hubungan Gaya Coulomb Dan Jarak Muatan?", "id": "F Berbanding Terbalik r^2." },
    { "en": "Apa Aturan Tangan Kanan Fleming (Generator)?", "id": "Arah Arus Induksi." },
    { "en": "Apa Aturan Tangan Kiri Fleming (Motor)?", "id": "Arah Gaya Gerak." },
    { "en": "Apa Fungsi Komutator Pada Motor DC?", "id": "Pembalik Arah Arus." },
    { "en": "Apa Rumus Kecepatan Sinkron Motor AC?", "id": "Ns = 120 X f / P." },
    { "en": "Apa Yang Terjadi Jika Motor Induksi Tanpa Slip?", "id": "Torsi Nol." },
    { "en": "Apa Rumus Daya Tiga Fasa Seimbang?", "id": "P = Akar(3) V_L I_L Cos(Phi)." },
    { "en": "Apa Hubungan Arus Netral Pada Beban Seimbang?", "id": "Nol Ampere." },
    { "en": "Apa Fungsi Trafo Step-up (Step-up Transformer)?", "id": "Naikkan Tegangan." },
    { "en": "Apa Fungsi Trafo Step-down (Step-down Transformer)?", "id": "Turunkan Tegangan." },
    { "en": "Apa Hubungan Daya Masuk Dan Keluar Trafo Ideal?", "id": "P_in = P_out." },
    { "en": "Apa Penyebab Rugi Histeresis (Hysteresis Loss)?", "id": "Gesekan Domain Magnetik." },
    { "en": "Apa Satuan Muatan Listrik (Electric Charge)?", "id": "Coulomb." },
    { "en": "Apa Satuan Konduktansi (Conductance)?", "id": "Siemens." },
    { "en": "Apa Resistansi Ideal Amperemeter (Ammeter)?", "id": "Nol Ohm." },
    { "en": "Apa Resistansi Ideal Voltmeter?", "id": "Tak Hingga." },
    { "en": "Apa Fungsi ELCB (Earth Leakage Circuit Breaker)?", "id": "Proteksi Arus Bocor." },
    { "en": "Apa Warna Standar Kabel Netral (IEC)?", "id": "Biru." },
    { "en": "Apa Warna Standar Kabel Ground (IEC)?", "id": "Kuning Hijau." },
    { "en": "Apa Itu Efek Kulit (Skin Effect)?", "id": "Arus Mengalir Di Permukaan." },
    { "en": "Kapan Efek Kulit Terjadi Paling Besar?", "id": "Frekuensi Tinggi." },
    { "en": "Apa Hubungan Penampang Kabel Dan Arus Maksimum?", "id": "Penampang Besar, Arus Besar." },
    { "en": "Apa Fungsi Kapasitor Bank Pada Industri?", "id": "Perbaiki Faktor Daya." },
    { "en": "Apa Itu Bandwidth (Lebar Pita) Sinyal?", "id": "Selisih Frekuensi Atas Bawah." },
    { "en": "Apa Definisi Desibel (dB) Untuk Daya?", "id": "10 Log(P1 / P2)." },
    { "en": "Apa Definisi Desibel (dB) Untuk Tegangan?", "id": "20 Log(V1 / V2)." },
    { "en": "Apa Hubungan Quality Factor (Q) Dan Bandwidth?", "id": "Q = f_res / BW." },
    { "en": "Apa Sifat Rangkaian Resonansi Paralel (Tank Circuit)?", "id": "Impedansi Maksimum." },
    { "en": "Apa Fungsi Osiloskop (Oscilloscope)?", "id": "Visualisasi Sinyal Tegangan." },
    { "en": "Apa Fungsi Function Generator?", "id": "Pembangkit Gelombang." },
    { "en": "Apa Itu Sinyal Analog?", "id": "Kontinyu Terhadap Waktu." },
    { "en": "Apa Itu Sinyal Digital?", "id": "Diskrit (0 Dan 1)." },
    { "en": "Apa Resolusi ADC (Analog To Digital Converter)?", "id": "Jumlah Bit." },
    { "en": "Apa Rumus Tegangan LSB (Least Significant Bit)?", "id": "V_ref / 2^n." },
    { "en": "Apa Fungsi Relay Thermal (Overload Relay)?", "id": "Proteksi Panas Lebih." },
    { "en": "Apa Itu Soft Starter Pada Motor?", "id": "Kurangi Arus Start." },
    { "en": "Apa Fungsi VFD (Variable Frequency Drive)?", "id": "Atur Kecepatan Motor AC." },
    { "en": "Apa Hubungan Kecepatan Motor Dan Frekuensi VFD?", "id": "Frekuensi Naik, Speed Naik." },
    { "en": "Apa Itu Harmonisa (Harmonics) Pada Listrik?", "id": "Distorsi Gelombang Sinus." },
    { "en": "Apa Efek Harmonisa Pada Peralatan?", "id": "Panas Berlebih." },
    { "en": "Apa Sifat Termokopel (Thermocouple)?", "id": "Beda Suhu Hasilkan Tegangan." },
    { "en": "Apa Efek Piezoelektrik (Piezoelectric Effect)?", "id": "Tekanan Hasilkan Listrik." },
    { "en": "Apa Itu Efek Photovoltaic?", "id": "Cahaya Hasilkan Listrik." },
    { "en": "Apa Hubungan Intensitas Cahaya Dan Arus Panel Surya?", "id": "Cahaya Naik, Arus Naik." },
    { "en": "Apa Fungsi Aki (Accumulator) Pada Mobil?", "id": "Sumber Listrik DC." },
    { "en": "Apa Elektrolit Pada Aki Basah?", "id": "Asam Sulfat (H2SO4)." },
    { "en": "Apa Tegangan Nominal Satu Sel Baterai Li-ion?", "id": "3.7 Volt." },
    { "en": "Apa Itu UPS (Uninterruptible Power Supply)?", "id": "Cadangan Daya Darurat." },
    { "en": "Apa Perbedaan Kabel Solid Dan Serabut?", "id": "Solid Kaku, Serabut Fleksibel." },
    { "en": "Apa Hubungan Permeabilitas Dan Fluks Magnet?", "id": "Permeabilitas Tinggi, Fluks Mudah." },
    { "en": "Apa Bahan Inti Trafo Yang Baik?", "id": "Besi Lunak (Soft Iron)." },
    { "en": "Apa Itu Suseptibilitas Magnetik?", "id": "Mudahnya Bahan Dimagnetisasi." },
    { "en": "Apa Syarat Teorema Superposisi Berlaku?", "id": "Rangkaian Linear." },
    { "en": "Metode Tegangan Node Menggunakan Hukum Apa?", "id": "KCL (Hukum Arus Kirchhoff)." },
    { "en": "Metode Arus Mesh Menggunakan Hukum Apa?", "id": "KVL (Hukum Tegangan Kirchhoff)." },
    { "en": "Apa Itu Sumber Tegangan Ideal?", "id": "Hambatan Dalam Nol." },
    { "en": "Apa Itu Sumber Arus Ideal?", "id": "Hambatan Dalam Tak Hingga." },
    { "en": "Bagaimana Konversi Sumber Tegangan Ke Sumber Arus?", "id": "I = V / Rs." },
    { "en": "Apa Hubungan Muatan Elektron Dan Arus?", "id": "I = n X q X A X v." },
    { "en": "Apa Itu Kecepatan Hanyut (Drift Velocity)?", "id": "Kecepatan Rata-rata Elektron." },
    { "en": "Apa Rumus Energi Potensial Listrik?", "id": "Ep = q X V." },
    { "en": "Apa Hubungan Kapasitansi Dan Luas Pelat?", "id": "C Sebanding Luas A." },
    { "en": "Apa Hubungan Kapasitansi Dan Jarak Pelat?", "id": "C Berbanding Terbalik d." },
    { "en": "Apa Nilai Permittivitas Ruang Hampa?", "id": "8.854 X 10^-12 F/m." },
    { "en": "Apa Fungsi Bahan Dielektrik Dalam Kapasitor?", "id": "Naikkan Kapasitansi Dan Tegangan Tembus." },
    { "en": "Apa Rumus Tegangan Pembagi (Voltage Divider) Dua Resistor?", "id": "V1 = V_sumber X (R1 / R_total)." },
    { "en": "Apa Rumus Pembagi Arus (Current Divider) Dua Resistor?", "id": "I1 = I_sumber X (R2 / R_total)." },
    { "en": "Apa Efek Suhu Terhadap Semikonduktor Murni?", "id": "Suhu Naik, Hambatan Turun." },
    { "en": "Apa Itu Doping Pada Semikonduktor?", "id": "Penambahan Zat Pengotor." },
    { "en": "Apa Unsur Pentavalen Untuk Doping Tipe-N?", "id": "Fosfor Atau Arsenik." },
    { "en": "Apa Unsur Trivalen Untuk Doping Tipe-P?", "id": "Boron Atau Gallium." },
    { "en": "Apa Itu Depletion Region Pada Dioda?", "id": "Daerah Kosong Muatan." },
    { "en": "Bagaimana Lebar Depletion Region Saat Bias Mundur?", "id": "Melebar." },
    { "en": "Bagaimana Lebar Depletion Region Saat Bias Maju?", "id": "Menyempit." },
    { "en": "Apa Fungsi Kapasitor Kopling Pada Amplifier?", "id": "Blokir DC Antar Tingkat." },
    { "en": "Apa Fungsi Kapasitor Bypass Pada Amplifier?", "id": "Groundkan Sinyal AC." },
    { "en": "Berapa Pergeseran Fasa Amplifier Common Emitter?", "id": "180 Derajat." },
    { "en": "Berapa Gain Tegangan Amplifier Common Collector?", "id": "Kurang Dari Satu." },
    { "en": "Apa Keunggulan Amplifier Common Base?", "id": "Frekuensi Tinggi." },
    { "en": "Apa Hubungan Alpha Dan Beta Transistor?", "id": "Beta = Alpha / (1 - Alpha)." },
    { "en": "Apa Itu CMR (Common Mode Rejection) Op-Amp?", "id": "Tolak Sinyal Noise Bersama." },
    { "en": "Apa Rumus CMRR (Common Mode Rejection Ratio)?", "id": "Ad / Acm." },
    { "en": "Apa Itu Slew Rate Pada Op-Amp?", "id": "Laju Perubahan Tegangan Output." },
    { "en": "Apa Output Flip-flop SR Jika S=1 R=0?", "id": "Set (Q = 1)." },
    { "en": "Apa Output Flip-flop SR Jika S=0 R=1?", "id": "Reset (Q = 0)." },
    { "en": "Apa Kondisi Terlarang Flip-flop SR?", "id": "S=1 Dan R=1." },
    { "en": "Apa Fungsi D Flip-flop?", "id": "Data Delay." },
    { "en": "Apa Fungsi T Flip-flop?", "id": "Toggle Output." },
    { "en": "Kapan JK Flip-flop Kondisi Toggle?", "id": "J=1 Dan K=1." },
    { "en": "Apa Hukum De Morgan Untuk Gerbang NAND?", "id": "A' + B'." },
    { "en": "Apa Hukum De Morgan Untuk Gerbang NOR?", "id": "A' . B'." },
    { "en": "Apa Itu LSB Dalam Sistem Digital?", "id": "Least Significant Bit (Bit Terkecil)." },
    { "en": "Apa Itu MSB Dalam Sistem Digital?", "id": "Most Significant Bit (Bit Terbesar)." },
    { "en": "Apa Nilai Biner Dari Desimal 10?", "id": "1010." },
    { "en": "Apa Nilai Heksadesimal Dari Biner 1111?", "id": "F." },
    { "en": "Apa Fungsi Decoder Dalam Rangkaian Digital?", "id": "Biner Ke Desimal/Display." },
    { "en": "Apa Fungsi Multiplexer (MUX)?", "id": "Pilih Satu Dari Banyak Input." },
    { "en": "Apa Itu MOSFET Mode Enhancement?", "id": "Perlu Tegangan Gate Untuk On." },
    { "en": "Apa Itu MOSFET Mode Depletion?", "id": "Normal On Tanpa Gate." },
    { "en": "Berapa Arus Input Gate Pada MOSFET?", "id": "Nol (Sangat Kecil)." },
    { "en": "Apa Kelebihan MOSFET Dibanding BJT?", "id": "Switching Lebih Cepat." },
    { "en": "Apa Fungsi Triac Dalam Elektronika Daya?", "id": "Saklar AC Dua Arah." },
    { "en": "Apa Fungsi Diac Pada Rangkaian Triac?", "id": "Pemicu Gate Triac." },
    { "en": "Apa Itu IGBT (Insulated Gate Bipolar Transistor)?", "id": "Gabungan MOSFET Dan BJT." },
    { "en": "Apa Aplikasi Utama IGBT?", "id": "Inverter Tegangan Tinggi." },
    { "en": "Apa Penyebab Efek Corona Pada Transmisi?", "id": "Gradien Tegangan Tinggi Udara." },
    { "en": "Bagaimana Cara Mengurangi Rugi Corona?", "id": "Perbesar Diameter Konduktor." },
    { "en": "Apa Itu Sag (Andongan) Pada Kabel Transmisi?", "id": "Lengkungan Kabel Antar Tiang." },
    { "en": "Apa Faktor Utama Penyebab Sag?", "id": "Berat Kabel Dan Suhu." },
    { "en": "Apa Fungsi Isolator Pada Tiang Listrik?", "id": "Pisahkan Kabel Dari Tiang." },
    { "en": "Apa Bahan Isolator Tegangan Tinggi?", "id": "Keramik, Kaca, Atau Polimer." },
    { "en": "Apa Itu Tegangan Langkah (Step Voltage)?", "id": "Beda Potensial Dua Kaki." },
    { "en": "Apa Itu Tegangan Sentuh (Touch Voltage)?", "id": "Beda Potensial Tangan Kaki." },
    { "en": "Apa Fungsi Lightning Arrester?", "id": "Buang Petir Ke Tanah." },
    { "en": "Di Mana Arrester Biasanya Dipasang?", "id": "Dekat Trafo Utama." },
    { "en": "Apa Itu Ferranti Effect Pada Transmisi?", "id": "V_ujung > V_sumber (Beban Ringan)." },
    { "en": "Apa Penyebab Utama Ferranti Effect?", "id": "Kapasitansi Saluran Transmisi." },
    { "en": "Apa Rumus Impedansi Surja (Surge Impedance)?", "id": "Zc = Akar(L / C)." },
    { "en": "Apa Itu Saluran Transmisi Pendek?", "id": "Panjang < 80 Km." },
    { "en": "Apa Parameter Saluran Transmisi Pendek?", "id": "Hanya R Dan L." },
    { "en": "Apa Itu SCADA Dalam Sistem Tenaga?", "id": "Sistem Monitor Dan Kontrol Jarak Jauh." },
    { "en": "Apa Fungsi Recloser Pada Distribusi?", "id": "Tutup Balik Otomatis Setelah Trip." },
    { "en": "Apa Itu Sistem Loop Terbuka (Open Loop)?", "id": "Tanpa Umpan Balik." },
    { "en": "Apa Itu Sistem Loop Tertutup (Closed Loop)?", "id": "Ada Umpan Balik (Feedback)." },
    { "en": "Apa Efek Negatif Feedback Pada Gain?", "id": "Gain Menurun." },
    { "en": "Apa Efek Negatif Feedback Pada Stabilitas?", "id": "Stabilitas Meningkat." },
    { "en": "Apa Fungsi PID Controller?", "id": "Koreksi Error Presisi." },
    { "en": "Apa Komponen P Dalam PID?", "id": "Proportional (Sesuai Error Saat Ini)." },
    { "en": "Apa Komponen I Dalam PID?", "id": "Integral (Akumulasi Error)." },
    { "en": "Apa Komponen D Dalam PID?", "id": "Derivative (Laju Perubahan Error)." },
    { "en": "Apa Itu Overshoot Dalam Sistem Kontrol?", "id": "Lonjakan Melebihi Setpoint." },
    { "en": "Apa Rumus Laju Nyquist (Nyquist Rate)?", "id": "2 X Frekuensi Maksimum." },
    { "en": "Apa Itu Aliasing Pada Sampling Sinyal?", "id": "Tumpang Tindih Frekuensi." },
    { "en": "Bagaimana Cara Mencegah Aliasing?", "id": "Filter Low-Pass Sebelum Sampling." },
    { "en": "Apa Itu Modulasi Amplitudo (AM)?", "id": "Amplitudo Berubah Sesuai Sinyal." },
    { "en": "Apa Itu Modulasi Frekuensi (FM)?", "id": "Frekuensi Berubah Sesuai Sinyal." },
    { "en": "Mana Yang Lebih Tahan Noise, FM Atau AM?", "id": "FM Lebih Tahan Noise." },
    { "en": "Apa Rumus Kecepatan Sudut Resonansi?", "id": "Omega = 1 / Akar(L C)." },
    { "en": "Apa Definisi Koersivitas (Coercivity) Magnet?", "id": "Gaya Hilangkan Magnet." },
    { "en": "Apa Definisi Remanensi (Remanence) Magnet?", "id": "Magnetisme Sisa." },
    { "en": "Apa Itu Titik Curie Pada Magnet?", "id": "Suhu Hilang Sifat Magnet." },
    { "en": "Apa Itu Magnetostriction Pada Trafo?", "id": "Inti Bergetar (Dengung)." },
    { "en": "Apa Hubungan Gaya Gerak Magnet (GGM)?", "id": "F = N X I." },
    { "en": "Apa Satuan Reluktansi (Reluctance)?", "id": "Ampere-turns / Weber." },
    { "en": "Apa Analogi Reluktansi Dalam Rangkaian Listrik?", "id": "Hambatan (Resistansi)." },
    { "en": "Apa Rumus Hukum Ampere?", "id": "Integral B.dl = Mu0 I." },
    { "en": "Apa Fungsi Ballast Pada Lampu TL?", "id": "Batasi Arus Dan Tegangan Start." },
    { "en": "Apa Fungsi Starter Pada Lampu TL?", "id": "Saklar Pemanas Filamen." },
    { "en": "Apa Warna Kabel Fasa R (Standar Lama)?", "id": "Merah." },
    { "en": "Apa Warna Kabel Fasa S (Standar Lama)?", "id": "Kuning." },
    { "en": "Apa Warna Kabel Fasa T (Standar Lama)?", "id": "Hitam." },
    { "en": "Apa Itu MCB 1 Pole?", "id": "Pengaman Satu Fasa." },
    { "en": "Apa Itu MCCB (Molded Case Circuit Breaker)?", "id": "Breaker Arus Besar (Industri)." },
    { "en": "Apa Fungsi Jembatan Maxwell (Maxwell Bridge)?", "id": "Ukur Induktansi Kumparan." },
    { "en": "Apa Fungsi Jembatan Schering (Schering Bridge)?", "id": "Ukur Kapasitansi Dan Dielektrik." },
    { "en": "Apa Fungsi Jembatan Kelvin Double?", "id": "Ukur Hambatan Sangat Kecil." },
    { "en": "Apa Fungsi Jembatan Wien (Wien Bridge)?", "id": "Ukur Frekuensi." },
    { "en": "Apa Efisiensi Maksimum Amplifier Kelas A?", "id": "25 Persen (Seri), 50 Persen (Trafo)." },
    { "en": "Apa Efisiensi Maksimum Amplifier Kelas B?", "id": "78.5 Persen." },
    { "en": "Apa Masalah Utama Amplifier Kelas B?", "id": "Crossover Distortion." },
    { "en": "Bagaimana Cara Menghilangkan Crossover Distortion?", "id": "Gunakan Amplifier Kelas AB." },
    { "en": "Apa Ciri Utama Amplifier Kelas C?", "id": "Efisiensi Paling Tinggi, Distorsi Besar." },
    { "en": "Apa Fungsi Rangkaian Schmitt Trigger?", "id": "Ubah Gelombang Jadi Kotak." },
    { "en": "Apa Itu Histeresis Pada Schmitt Trigger?", "id": "Beda Tegangan Ambang Atas Bawah." },
    { "en": "Apa Sifat Memori RAM (Random Access Memory)?", "id": "Volatile (Data Hilang Saat Mati)." },
    { "en": "Apa Sifat Memori ROM (Read Only Memory)?", "id": "Non-volatile (Data Tetap Ada)." },
    { "en": "Apa Itu EEPROM?", "id": "ROM Bisa Dihapus Listrik." },
    { "en": "Apa Fungsi ALU (Arithmetic Logic Unit)?", "id": "Operasi Matematika Dan Logika." },
    { "en": "Apa Perbedaan Arsitektur Harvard Dan Von Neumann?", "id": "Pemisahan Memori Program Dan Data." },
    { "en": "Apa Itu Arsitektur RISC?", "id": "Instruksi Sederhana Eksekusi Cepat." },
    { "en": "Apa Itu Arsitektur CISC?", "id": "Instruksi Kompleks." },
    { "en": "Apa Fungsi Watchdog Timer Pada Mikrokontroler?", "id": "Reset Sistem Saat Hang." },
    { "en": "Apa Itu Interrupt (Interupsi) Pada Prosesor?", "id": "Hentikan Sementara Program Utama." },
    { "en": "Apa Fungsi ADC (Analog To Digital Converter)?", "id": "Ubah Analog Ke Digital." },
    { "en": "Apa Fungsi DAC (Digital To Analog Converter)?", "id": "Ubah Digital Ke Analog." },
    { "en": "Apa Rumus Resolusi Tegangan DAC?", "id": "Vref Dibagi 2 Pangkat n." },
    { "en": "Apa Itu Transformasi Laplace Dari Fungsi Impuls?", "id": "Satu." },
    { "en": "Apa Transformasi Laplace Dari Fungsi Unit Step?", "id": "1 / s." },
    { "en": "Apa Transformasi Laplace Dari Fungsi Ramp?", "id": "1 / s^2." },
    { "en": "Apa Syarat Kestabilan Sistem (Routh-Hurwitz)?", "id": "Semua Pole Di Kiri S-plane." },
    { "en": "Apa Fungsi Transformasi Z?", "id": "Analisis Sistem Diskrit." },
    { "en": "Apa Fungsi Transformasi Fourier?", "id": "Ubah Waktu Ke Frekuensi." },
    { "en": "Apa Itu Motor Stepper?", "id": "Gerak Berdasarkan Pulsa Langkah." },
    { "en": "Apa Itu Motor Universal?", "id": "Bisa Pakai AC Atau DC." },
    { "en": "Apa Itu Motor Servo?", "id": "Kendali Sudut Presisi." },
    { "en": "Apa Kelebihan Motor Brushless DC (BLDC)?", "id": "Tanpa Sikat, Awet, Efisien." },
    { "en": "Apa Fungsi Regenerative Braking?", "id": "Pengereman Hasilkan Listrik." },
    { "en": "Apa Itu Buchholz Relay Pada Trafo?", "id": "Deteksi Gas Akibat Fault Internal." },
    { "en": "Apa Fungsi Differential Relay?", "id": "Bandingkan Arus Masuk Keluar." },
    { "en": "Apa Fungsi Distance Relay (Relay Jarak)?", "id": "Proteksi Saluran Transmisi." },
    { "en": "Apa Perbedaan Isolator Dan Circuit Breaker?", "id": "Isolator Hanya Tanpa Beban." },
    { "en": "Apa Fungsi Busbar Di Gardu Induk?", "id": "Titik Pertemuan Koneksi Listrik." },
    { "en": "Apa Itu CT (Current Transformer)?", "id": "Turunkan Arus Untuk Pengukuran." },
    { "en": "Apa Itu PT (Potential Transformer)?", "id": "Turunkan Tegangan Untuk Pengukuran." },
    { "en": "Apa Bahaya Sekunder CT Terbuka Saat Operasi?", "id": "Tegangan Tinggi Meledak." },
    { "en": "Apa Fungsi Tap Changer Pada Trafo?", "id": "Ubah Rasio Tegangan Output." },
    { "en": "Apa Itu AVR (Automatic Voltage Regulator)?", "id": "Stabilkan Tegangan Generator." },
    { "en": "Apa Itu Exciter Pada Generator?", "id": "Suplai Arus DC Ke Rotor." },
    { "en": "Apa Fungsi Governor Pada Pembangkit?", "id": "Atur Kecepatan Putar Turbin." },
    { "en": "Apa Itu Load Shedding (Pelepasan Beban)?", "id": "Cegah Blackout Saat Overload." },
    { "en": "Apa Itu Blackout Dalam Sistem Tenaga?", "id": "Padam Total Sistem." },
    { "en": "Apa Hukum Lenz Tentang Arah Induksi?", "id": "Lawan Penyebab Perubahan." },
    { "en": "Apa Hukum Biot-savart?", "id": "Hitung Medan Magnet Arus." },
    { "en": "Apa Efek Hall (Hall Effect)?", "id": "Beda Potensial Akibat Medan Magnet." },
    { "en": "Apa Fungsi Sensor Hall Effect?", "id": "Deteksi Arus Atau Posisi Magnet." },
    { "en": "Apa Itu Permitivitas Relatif (Konstanta Dielektrik)?", "id": "Kemampuan Bahan Simpan Medan Listrik." },
    { "en": "Apa Itu Kekuatan Dielektrik (Dielectric Strength)?", "id": "Batas Tegangan Tembus Isolator." },
    { "en": "Apa Itu Breakdown Voltage?", "id": "Tegangan Saat Isolator Tembus." },
    { "en": "Apa Prinsip Kerja Serat Optik?", "id": "Pantulan Internal Total." },
    { "en": "Apa Bagian Inti Dari Serat Optik?", "id": "Core." },
    { "en": "Apa Lapisan Pelindung Core Serat Optik?", "id": "Cladding." },
    { "en": "Apa Hukum Snellius (Snell's Law)?", "id": "Hubungan Sudut Bias Cahaya." },
    { "en": "Apa Itu Attenuation (Redaman) Pada Kabel?", "id": "Penurunan Kekuatan Sinyal." },
    { "en": "Apa Itu Crosstalk Pada Kabel Komunikasi?", "id": "Gangguan Sinyal Kabel Sebelah." },
    { "en": "Apa Fungsi Antena?", "id": "Ubah Listrik Jadi Gelombang Radio." },
    { "en": "Apa Itu Gain Antena?", "id": "Penguatan Arah Sinyal." },
    { "en": "Apa Itu Pola Radiasi Antena?", "id": "Sebaran Arah Pancaran Sinyal." },
    { "en": "Apa Itu VSWR (Voltage Standing Wave Ratio)?", "id": "Rasio Gelombang Pantul." },
    { "en": "Apa Nilai VSWR Ideal?", "id": "Satu Banding Satu." },
    { "en": "Apa Fungsi PLL (Phase Locked Loop)?", "id": "Sinkronisasi Frekuensi Dan Fasa." },
    { "en": "Apa Itu Multivibrator Astabil?", "id": "Tidak Ada Keadaan Stabil." },
    { "en": "Apa Itu Multivibrator Monostabil?", "id": "Satu Keadaan Stabil (Timer)." },
    { "en": "Apa Itu Multivibrator Bistabil?", "id": "Dua Keadaan Stabil (Flip-flop)." },
    { "en": "Apa Fungsi IC 555?", "id": "Timer Dan Pembangkit Pulsa." },
    { "en": "Apa Itu PCB (Printed Circuit Board)?", "id": "Papan Rangkaian Cetak." },
    { "en": "Apa Fungsi Solder Mask Pada PCB?", "id": "Lindungi Jalur Tembaga." },
    { "en": "Apa Itu SMD (Surface Mount Device)?", "id": "Komponen Tempel Permukaan." },
    { "en": "Apa Itu THT (Through Hole Technology)?", "id": "Komponen Kaki Tembus Lubang." },
    { "en": "Apa Fungsi Heatsink Pada Komponen?", "id": "Buang Panas Ke Udara." },
    { "en": "Apa Fungsi Thermal Paste?", "id": "Hantar Panas Komponen Ke Heatsink." },
    { "en": "Apa Itu Cold Solder Joint?", "id": "Solderan Retak Tidak Konek." },
    { "en": "Apa Penyebab Utama Kapasitor Meledak?", "id": "Tegangan Lebih Atau Polaritas Terbalik." },
    { "en": "Apa Itu ESR (Equivalent Series Resistance)?", "id": "Hambatan Dalam Kapasitor." },
    { "en": "Apa Efek ESR Tinggi Pada Kapasitor?", "id": "Kapasitor Panas Dan Efisiensi Turun." },
    { "en": "Apa Fungsi Optocoupler?", "id": "Isolasi Sinyal Pakai Cahaya." },
    { "en": "Apa Bagian Input Optocoupler?", "id": "LED Inframerah." },
    { "en": "Apa Bagian Output Optocoupler?", "id": "Phototransistor." },
    { "en": "Apa Itu Ground Loop?", "id": "Arus Putar Di Jalur Ground." },
    { "en": "Bagaimana Cara Mencegah Ground Loop?", "id": "Satu Titik Grounding (Star Ground)." },
    { "en": "Apa Itu Parasitic Capacitance?", "id": "Kapasitansi Tidak Diinginkan Antar Jalur." },
    { "en": "Apa Itu Parasitic Inductance?", "id": "Induktansi Kabel Atau Kaki Komponen." },
    { "en": "Apa Fungsi Snubber Circuit?", "id": "Redam Lonjakan Tegangan Switching." },
    { "en": "Komponen Apa Isi Rangkaian Snubber?", "id": "Resistor Dan Kapasitor Seri." },
    { "en": "Apa Itu Floating Ground?", "id": "Ground Tidak Terhubung Bumi." },
    { "en": "Apa Fungsi Galvanometer?", "id": "Deteksi Arus Sangat Kecil." },
    { "en": "Apa Itu Shunt Resistor?", "id": "Resistor Paralel Perluas Batas Ukur." },
    { "en": "Apa Itu Multiplier Resistor Pada Voltmeter?", "id": "Resistor Seri Perluas Batas Ukur." },
    { "en": "Apa Itu Loading Effect Pada Pengukuran?", "id": "Alat Ukur Ubah Nilai Asli." },
    { "en": "Apa Syarat Alat Ukur Ideal?", "id": "Tidak Membebani Rangkaian." },
    { "en": "Apa Itu Kalibrasi Alat Ukur?", "id": "Standarisasi Akurasi Alat." },
    { "en": "Apa Itu Presisi Dalam Pengukuran?", "id": "Konsistensi Hasil Ukur." },
    { "en": "Apa Itu Akurasi Dalam Pengukuran?", "id": "Ketepatan Terhadap Nilai Sebenarnya." },
    { "en": "Apa Fungsi Buck Converter?", "id": "Turunkan Tegangan DC." },
    { "en": "Apa Fungsi Boost Converter?", "id": "Naikkan Tegangan DC." },
    { "en": "Apa Fungsi Buck-boost Converter?", "id": "Naik Atau Turunkan Tegangan DC." },
    { "en": "Apa Rumus Tegangan Output Buck Converter?", "id": "V_out = D X V_in." },
    { "en": "Apa Rumus Tegangan Output Boost Converter?", "id": "V_out = V_in / (1 - D)." },
    { "en": "Apa Itu MPPT Pada Panel Surya?", "id": "Pelacak Titik Daya Maksimum." },
    { "en": "Apa Fungsi Inverter Grid-tie?", "id": "Sinkronisasi Listrik Ke PLN." },
    { "en": "Apa Itu Sistem Off-grid?", "id": "Sistem Mandiri Tanpa PLN." },
    { "en": "Apa Satuan Kapasitas Baterai?", "id": "Ampere Hour (Ah)." },
    { "en": "Apa Itu SoC (State Of Charge) Baterai?", "id": "Persentase Sisa Energi." },
    { "en": "Apa Itu DoD (Depth Of Discharge)?", "id": "Persentase Energi Terpakai." },
    { "en": "Apa Hubungan C-rate Dan Waktu Pengisian?", "id": "C Tinggi, Waktu Cepat." },
    { "en": "Apa Kelebihan Baterai Li-ion Dibanding Lead-acid?", "id": "Densitas Energi Lebih Tinggi." },
    { "en": "Apa Fungsi BMS (Battery Management System)?", "id": "Proteksi Dan Penyeimbang Sel." },
    { "en": "Apa Itu Filter Low Pass (LPF)?", "id": "Lewatkan Frekuensi Rendah." },
    { "en": "Apa Itu Filter High Pass (HPF)?", "id": "Lewatkan Frekuensi Tinggi." },
    { "en": "Apa Itu Filter Band Pass (BPF)?", "id": "Lewatkan Rentang Frekuensi Tertentu." },
    { "en": "Apa Rumus Frekuensi Cut-off Filter RC?", "id": "fc = 1 / (2 Pi R C)." },
    { "en": "Apa Perbedaan Filter Aktif Dan Pasif?", "id": "Aktif Pakai Op-Amp/Transistor." },
    { "en": "Apa Itu Respon Transien?", "id": "Respon Sesaat Perubahan Sinyal." },
    { "en": "Apa Itu Respon Steady State?", "id": "Respon Saat Keadaan Mantap." },
    { "en": "Apa Ciri Sistem Overdamped?", "id": "Lambat Tanpa Osilasi." },
    { "en": "Apa Ciri Sistem Underdamped?", "id": "Cepat Tapi Ada Osilasi." },
    { "en": "Apa Ciri Sistem Critically Damped?", "id": "Tercepat Tanpa Osilasi." },
    { "en": "Apa Jumlah Kabel Komunikasi I2C?", "id": "Dua (SDA Dan SCL)." },
    { "en": "Apa Jumlah Kabel Dasar Komunikasi SPI?", "id": "Empat (MOSI, MISO, SCK, SS)." },
    { "en": "Apa Sifat Komunikasi UART?", "id": "Asinkron (Tanpa Clock)." },
    { "en": "Apa Itu Komunikasi Full Duplex?", "id": "Dua Arah Bersamaan." },
    { "en": "Apa Itu Komunikasi Half Duplex?", "id": "Dua Arah Bergantian." },
    { "en": "Apa Itu Baud Rate?", "id": "Kecepatan Transmisi Simbol Data." },
    { "en": "Apa Fungsi Parity Bit?", "id": "Deteksi Error Sederhana." },
    { "en": "Berapa Bit Dalam Satu Byte?", "id": "8 Bit." },
    { "en": "Berapa Bit Dalam Satu Nibble?", "id": "4 Bit." },
    { "en": "Apa Fungsi PWM (Pulse Width Modulation)?", "id": "Atur Daya Lewat Lebar Pulsa." },
    { "en": "Apa Hubungan Duty Cycle Dan Tegangan Rata-rata?", "id": "V_avg = D X V_max." },
    { "en": "Apa Fungsi Megger (Megohmmeter)?", "id": "Ukur Tahanan Isolasi." },
    { "en": "Apa Fungsi Clamp Meter (Tang Ampere)?", "id": "Ukur Arus Tanpa Putus Kabel." },
    { "en": "Apa Fungsi LCR Meter?", "id": "Ukur L, C, Dan R." },
    { "en": "Apa Fungsi Tachometer?", "id": "Ukur Kecepatan Putaran (RPM)." },
    { "en": "Apa Fungsi Lux Meter?", "id": "Ukur Intensitas Cahaya." },
    { "en": "Apa Itu IP Rating (Ingress Protection)?", "id": "Standar Ketahanan Debu Air." },
    { "en": "Apa Arti Angka Pertama IP Rating?", "id": "Proteksi Benda Padat (Debu)." },
    { "en": "Apa Arti Angka Kedua IP Rating?", "id": "Proteksi Benda Cair (Air)." },
    { "en": "Apa Itu Voltage Sag?", "id": "Tegangan Turun Sesaat." },
    { "en": "Apa Itu Voltage Swell?", "id": "Tegangan Naik Sesaat." },
    { "en": "Apa Itu Flicker Tegangan?", "id": "Kedipan Cahaya Akibat Fluktuasi." },
    { "en": "Apa Itu THD (Total Harmonic Distortion)?", "id": "Persentase Cacat Gelombang Harmonisa." },
    { "en": "Apa Batas Standar THD Tegangan (IEEE)?", "id": "Maksimal 5 Persen." },
    { "en": "Apa Fungsi UPS Online Double Conversion?", "id": "Listrik Selalu Dari Baterai/Inverter." },
    { "en": "Apa Itu Bahan Feromagnetik?", "id": "Kuat Ditarik Magnet." },
    { "en": "Apa Itu Bahan Paramagnetik?", "id": "Lemah Ditarik Magnet." },
    { "en": "Apa Itu Bahan Diamagnetik?", "id": "Ditolak Oleh Magnet." },
    { "en": "Apa Fungsi Gas SF6 Pada Switchgear?", "id": "Isolator Dan Pemadam Busur." },
    { "en": "Berapa Kekuatan Dielektrik Udara?", "id": "30 kV Per Centimeter." },
    { "en": "Apa Itu Piezoelektrik?", "id": "Tekanan Hasilkan Tegangan." },
    { "en": "Apa Itu Pyroelektrik?", "id": "Panas Hasilkan Tegangan." },
    { "en": "Apa Itu Motor Sangkar Tupai (Squirrel Cage)?", "id": "Rotor Batang Hubung Singkat." },
    { "en": "Apa Itu Motor Slip Ring (Wound Rotor)?", "id": "Rotor Belitan Dengan Cincin." },
    { "en": "Apa Keuntungan Motor Slip Ring?", "id": "Torsi Awal Tinggi." },
    { "en": "Apa Fungsi Starter Star-Delta?", "id": "Kurangi Arus Start 1/3." },
    { "en": "Bagaimana Hubungan Tegangan Start Star-Delta?", "id": "V_start = 58% V_nominal." },
    { "en": "Apa Itu DOL Starter (Direct On Line)?", "id": "Langsung Hubung Ke Jala-jala." },
    { "en": "Berapa Arus Start Motor DOL?", "id": "5 Sampai 7 Kali Nominal." },
    { "en": "Apa Fungsi Kontaktor Magnet?", "id": "Saklar Daya Elektromagnetik." },
    { "en": "Apa Itu Kontak NO (Normally Open)?", "id": "Terbuka Saat Tidak Aktif." },
    { "en": "Apa Itu Kontak NC (Normally Closed)?", "id": "Tertutup Saat Tidak Aktif." },
    { "en": "Apa Fungsi Thermal Overload Relay (TOR)?", "id": "Proteksi Beban Lebih Motor." },
    { "en": "Apa Itu PLC (Programmable Logic Controller)?", "id": "Komputer Kontrol Industri." },
    { "en": "Apa Bahasa Pemrograman PLC Paling Umum?", "id": "Ladder Diagram." },
    { "en": "Apa Fungsi HMI (Human Machine Interface)?", "id": "Layar Interaksi Operator Mesin." },
    { "en": "Apa Perbedaan Sensor Dan Transduser?", "id": "Sensor Deteksi, Transduser Ubah Energi." },
    { "en": "Apa Fungsi Limit Switch?", "id": "Deteksi Posisi Mekanik Akhir." },
    { "en": "Apa Fungsi Proximity Sensor?", "id": "Deteksi Objek Tanpa Sentuh." },
    { "en": "Jenis Proximity Untuk Deteksi Logam?", "id": "Inductive Proximity Sensor." },
    { "en": "Jenis Proximity Untuk Deteksi Non-logam?", "id": "Capacitive Proximity Sensor." },
    { "en": "Apa Itu Strain Gauge?", "id": "Ukur Regangan Benda." },
    { "en": "Apa Fungsi Load Cell?", "id": "Sensor Berat (Timbangan)." },
    { "en": "Apa Itu LVDT (Linear Variable Differential Transformer)?", "id": "Sensor Posisi Linear Presisi." },
    { "en": "Apa Itu Encoder Motor?", "id": "Sensor Posisi/Kecepatan Putar." },
    { "en": "Apa Perbedaan Incremental Dan Absolute Encoder?", "id": "Absolute Tahu Posisi Saat Mati." },
    { "en": "Apa Fungsi Solenoid Valve?", "id": "Katup Kendali Listrik." },
    { "en": "Apa Rumus Reaktansi Kapasitif Murni?", "id": "Xc = 1 / (2 Pi f C)." },
    { "en": "Apa Rumus Reaktansi Induktif Murni?", "id": "Xl = 2 Pi f L." },
    { "en": "Apa Satuan Adimitansi (Admittance)?", "id": "Siemens (Mho)." },
    { "en": "Apa Hubungan Adimitansi Dan Impedansi?", "id": "Y = 1 / Z." },
    { "en": "Apa Bagian Real Dari Impedansi?", "id": "Resistansi (R)." },
    { "en": "Apa Bagian Imajiner Dari Impedansi?", "id": "Reaktansi (X)." },
    { "en": "Apa Bagian Real Dari Adimitansi?", "id": "Konduktansi (G)." },
    { "en": "Apa Bagian Imajiner Dari Adimitansi?", "id": "Suseptansi (B)." },
    { "en": "Apa Itu Bilangan Kompleks Bentuk Rectangular?", "id": "Z = x + jy." },
    { "en": "Apa Itu Bilangan Kompleks Bentuk Polar?", "id": "Z = r Sudut Theta." },
    { "en": "Apa Konjugat Dari A + jB?", "id": "A - jB." },
    { "en": "Apa Itu Power Triangle (Segitiga Daya)?", "id": "Relasi P, Q, Dan S." },
    { "en": "Di Kuadran Mana Beban Induktif Berada?", "id": "Kuadran 1 (Lagging)." },
    { "en": "Di Kuadran Mana Beban Kapasitif Berada?", "id": "Kuadran 4 (Leading)." },
    { "en": "Apa Syarat Paralel Generator?", "id": "V, f, Fasa, Urutan Sama." },
    { "en": "Apa Akibat Salah Urutan Fasa Generator?", "id": "Korsleting Besar." },
    { "en": "Apa Itu Synchroscope?", "id": "Alat Cek Sinkronisasi Generator." },
    { "en": "Apa Fungsi Damper Winding Pada Generator?", "id": "Redam Osilasi (Hunting)." },
    { "en": "Apa Itu Armature Reaction (Reaksi Jangkar)?", "id": "Distorsi Medan Magnet Utama." },
    { "en": "Apa Gain Gabungan Pasangan Darlington?", "id": "Beta1 X Beta2." },
    { "en": "Bagaimana Impedansi Input Pasangan Darlington?", "id": "Sangat Tinggi." },
    { "en": "Apa Karakteristik Impedansi Output Common Collector?", "id": "Rendah." },
    { "en": "Apa Syarat Osilasi Barkhausen?", "id": "Loop Gain Sama Dengan 1." },
    { "en": "Apa Keunggulan Osilator Kristal?", "id": "Stabilitas Frekuensi Sangat Tinggi." },
    { "en": "Apa Fungsi Dioda Varactor?", "id": "Kapasitor Variabel Tegangan." },
    { "en": "Apa Fitur Utama Dioda Schottky?", "id": "Drop Tegangan Rendah, Switching Cepat." },
    { "en": "Berapa Drop Tegangan Dioda Schottky?", "id": "0.15 Sampai 0.45 Volt." },
    { "en": "Apa Karakteristik Dioda Tunnel?", "id": "Resistansi Negatif." },
    { "en": "Apa Efek Seebeck Pada Termokopel?", "id": "Beda Suhu Hasilkan Tegangan." },
    { "en": "Apa Efek Peltier Pada Modul Pendingin?", "id": "Arus Listrik Pindahkan Panas." },
    { "en": "Apa Fungsi DMA (Direct Memory Access)?", "id": "Akses Memori Tanpa CPU." },
    { "en": "Apa Level Tegangan Logika 1 RS-232?", "id": "-3 Sampai -25 Volt." },
    { "en": "Apa Level Tegangan Logika 0 RS-232?", "id": "+3 Sampai +25 Volt." },
    { "en": "Apa Metode Transmisi RS-485?", "id": "Sinyal Diferensial (Balanced)." },
    { "en": "Apa Fungsi Resistor Pull-up?", "id": "Jaga Logika High Saat Floating." },
    { "en": "Apa Keluaran Tipe Open Collector Butuhkan?", "id": "Resistor Pull-up Eksternal." },
    { "en": "Apa Tiga Keadaan Tri-state Buffer?", "id": "High, Low, High Impedance." },
    { "en": "Apa Definisi Fan-out Gerbang Logika?", "id": "Jumlah Beban Gerbang Maksimum." },
    { "en": "Apa Itu Propagation Delay?", "id": "Waktu Tunda Input Ke Output." },
    { "en": "Apa Itu Noise Margin Digital?", "id": "Batas Toleransi Gangguan Sinyal." },
    { "en": "Apa Keunggulan Utama Logika CMOS?", "id": "Konsumsi Daya Statis Rendah." },
    { "en": "Apa Tegangan Suplai Standar TTL?", "id": "5 Volt Stabil." },
    { "en": "Apa Sifat Unik Kode Gray?", "id": "Berubah Satu Bit Saja." },
    { "en": "Apa Fungsi Rangkaian Half Adder?", "id": "Jumlahkan Dua Bit." },
    { "en": "Apa Fungsi Rangkaian Full Adder?", "id": "Jumlahkan Tiga Bit (Carry)." },
    { "en": "Apa Fungsi T Flip-flop?", "id": "Toggle (Membalik Keadaan Output)." },
    { "en": "Apa Fungsi Shift Register?", "id": "Geser Posisi Bit Data." },
    { "en": "Apa Jenis ADC Tercepat?", "id": "Flash ADC." },
    { "en": "Apa Keunggulan ADC Dual Slope?", "id": "Akurasi Tinggi, Tahan Noise." },
    { "en": "Apa Itu Quantization Error?", "id": "Selisih Nilai Analog Digital." },
    { "en": "Apa Definisi Signal To Noise Ratio (SNR)?", "id": "Daya Sinyal Dibagi Noise." },
    { "en": "Apa Rumus Daya Noise Thermal?", "id": "P = k T B." },
    { "en": "Apa Karakteristik White Noise?", "id": "Daya Rata Semua Frekuensi." },
    { "en": "Berapa Rentang Frekuensi Audio?", "id": "20 Hz Sampai 20 kHz." },
    { "en": "Berapa Impedansi Karakteristik Kabel RG-58?", "id": "50 Ohm." },
    { "en": "Berapa Impedansi Karakteristik Kabel TV (Coax)?", "id": "75 Ohm." },
    { "en": "Apa Mode Propagasi Dalam Waveguide?", "id": "Mode TE Dan TM." },
    { "en": "Apa Faktor Penentu Impedansi Microstrip?", "id": "Lebar Jalur Dan Tebal Dielektrik." },
    { "en": "Apa Fungsi Smith Chart?", "id": "Visualisasi Matching Impedansi." },
    { "en": "Apa Arti Titik Tengah Smith Chart?", "id": "Impedansi Matched (Sempurna)." },
    { "en": "Apa Itu Parameter S11?", "id": "Koefisien Refleksi Input (Return Loss)." },
    { "en": "Apa Itu Parameter S21?", "id": "Gain Transmisi Maju." },
    { "en": "Apa Definisi Polarisasi Antena?", "id": "Arah Osilasi Medan Listrik." },
    { "en": "Berapa Panjang Dipole Setengah Gelombang?", "id": "Lambda Dibagi Dua." },
    { "en": "Apa Tipe Antena Yagi-uda?", "id": "Antena Pengarah (Directional)." },
    { "en": "Bagaimana Panjang Reflektor Yagi Dibanding Driver?", "id": "Reflektor Lebih Panjang." },
    { "en": "Bagaimana Panjang Director Yagi Dibanding Driver?", "id": "Director Lebih Pendek." },
    { "en": "Apa Kelebihan Amplifier Kelas D?", "id": "Efisiensi Sangat Tinggi." },
    { "en": "Apa Penyebab Crossover Distortion?", "id": "Bias Nol Pada Kelas B." },
    { "en": "Apa Fungsi Differential Amplifier?", "id": "Perkuat Selisih Dua Tegangan." },
    { "en": "Apa Karakteristik Utama Instrumentation Amplifier?", "id": "CMRR Sangat Tinggi." },
    { "en": "Apa Satuan Slew Rate Op-Amp?", "id": "Volt Per Microsecond." },
    { "en": "Apa Konsep Virtual Ground Op-Amp?", "id": "Tegangan Input Inverting Nol." },
    { "en": "Berapa Gain Voltage Follower?", "id": "Satu (Unity Gain)." },
    { "en": "Apa Fungsi Rangkaian Integrator?", "id": "Output Adalah Integral Input." },
    { "en": "Apa Fungsi Rangkaian Differentiator?", "id": "Output Adalah Turunan Input." },
    { "en": "Apa Respon Filter Butterworth?", "id": "Flat Di Passband." },
    { "en": "Apa Respon Filter Chebyshev?", "id": "Ripple Di Passband." },
    { "en": "Apa Fungsi Notch Filter?", "id": "Tolak Satu Frekuensi Spesifik." },
    { "en": "Apa Rumus Indeks Modulasi AM?", "id": "V_sinyal / V_carrier." },
    { "en": "Apa Efek Overmodulasi Pada AM?", "id": "Distorsi Sinyal Dan Interferensi." },
    { "en": "Apa Aturan Bandwidth Sinyal FM?", "id": "Carson's Rule." },
    { "en": "Apa Rumus Carson's Rule?", "id": "BW = 2 (Deviasi + f_mod)." },
    { "en": "Apa Fungsi Pre-emphasis Pada FM?", "id": "Naikkan Gain Frekuensi Tinggi." },
    { "en": "Apa Teknik Modulasi PCM?", "id": "Sampling, Kuantisasi, Coding." },
    { "en": "Apa Itu ASK (Amplitude Shift Keying)?", "id": "Digital Ubah Amplitudo Carrier." },
    { "en": "Apa Itu FSK (Frequency Shift Keying)?", "id": "Digital Ubah Frekuensi Carrier." },
    { "en": "Apa Itu QAM (Quadrature Amplitude Modulation)?", "id": "Ubah Amplitudo Dan Fasa." },
    { "en": "Berapa Frekuensi Kerja GSM Indonesia?", "id": "900 MHz Dan 1800 MHz." },
    { "en": "Berapa Frekuensi WiFi Standar?", "id": "2.4 GHz Dan 5 GHz." },
    { "en": "Berapa Frekuensi Bluetooth?", "id": "2.4 GHz ISM Band." },
    { "en": "Apa Keunggulan Teknologi LoRa?", "id": "Jarak Jauh Daya Rendah." },
    { "en": "Apa Syarat Pantulan Internal Total Fiber?", "id": "Sudut Datang > Sudut Kritis." },
    { "en": "Apa Sumber Cahaya Fiber Single Mode?", "id": "Laser." },
    { "en": "Apa Sumber Cahaya Fiber Multi Mode?", "id": "LED." },
    { "en": "Apa Itu Dispersi Pada Serat Optik?", "id": "Pelebaran Pulsa Cahaya." },
    { "en": "Apa Fungsi OTDR?", "id": "Deteksi Lokasi Putus Fiber." },
    { "en": "Apa Definisi Kestabilan Sistem Tenaga?", "id": "Kembali Normal Setelah Gangguan." },
    { "en": "Apa Itu Critical Clearing Time?", "id": "Waktu Maksimum Hapus Gangguan." },
    { "en": "Apa Fungsi Swing Equation?", "id": "Analisis Gerak Rotor Generator." },
    { "en": "Apa Konsep Infinite Bus?", "id": "Tegangan Dan Frekuensi Konstan." },
    { "en": "Apa Rumus Sistem Per Unit (PU)?", "id": "Nilai Asli / Nilai Dasar." },
    { "en": "Apa Rumus Impedansi Dasar (Base Z)?", "id": "kV_base^2 / MVA_base." },
    { "en": "Apa Rumus Kapasitas Short Circuit MVA?", "id": "MVA_base / Z_pu." },
    { "en": "Apa Tujuan Load Flow Analysis?", "id": "Hitung Aliran Daya Steady." },
    { "en": "Apa Karakteristik Slack Bus?", "id": "Tegangan Dan Sudut Tetap." },
    { "en": "Apa Karakteristik PV Bus (Generator)?", "id": "Daya Aktif Dan Tegangan Tetap." },
    { "en": "Apa Karakteristik PQ Bus (Load)?", "id": "Daya Aktif Dan Reaktif Tetap." },
    { "en": "Apa Itu Diversity Factor Beban?", "id": "Jumlah Beban Max / Puncak Sistem." },
    { "en": "Apa Efek Load Factor Tinggi?", "id": "Biaya Per Unit Lebih Murah." },
    { "en": "Apa Fungsi Kapasitor Shunt Di Transmisi?", "id": "Injeksi Daya Reaktif (Naikkan V)." },
    { "en": "Apa Fungsi Reaktor Shunt Di Transmisi?", "id": "Serap Daya Reaktif (Turunkan V)." },
    { "en": "Apa Komponen Utama Pembangkit Listrik Tenaga Air?", "id": "Dam, Penstock, Turbin, Generator." },
    { "en": "Apa Tipe Turbin Untuk Head Tinggi?", "id": "Turbin Pelton." },
    { "en": "Apa Tipe Turbin Untuk Head Rendah?", "id": "Turbin Kaplan." },
    { "en": "Apa Fungsi Moderator Reaktor Nuklir?", "id": "Lambatkan Neutron." },
    { "en": "Apa Bahan Bakar Utama PLTN?", "id": "Uranium-235." },
    { "en": "Apa Prinsip Kerja Pembangkit Panas Bumi?", "id": "Uap Bumi Putar Turbin." },
    { "en": "Apa Satuan Intensitas Cahaya Dari Sumber?", "id": "Candela." },
    { "en": "Apa Satuan Fluks Cahaya (Luminous Flux)?", "id": "Lumen." },
    { "en": "Apa Satuan Iluminasi Pada Bidang Kerja?", "id": "Lux." },
    { "en": "Apa Hubungan Lux Dan Lumen?", "id": "Lux = Lumen / Meter Persegi." },
    { "en": "Apa Rumus Efikasi Cahaya Lampu?", "id": "Lumen Dibagi Watt." },
    { "en": "Apa Itu CRI (Color Rendering Index)?", "id": "Akurasi Warna Objek." },
    { "en": "Apa Warna Cahaya Dengan Temperatur Kelvin Rendah?", "id": "Kuning (Warm White)." },
    { "en": "Apa Warna Cahaya Dengan Temperatur Kelvin Tinggi?", "id": "Putih Biru (Cool White)." },
    { "en": "Apa Sistem Pentanahan TN-S?", "id": "Netral Dan Ground Terpisah." },
    { "en": "Apa Sistem Pentanahan TN-C?", "id": "Netral Dan Ground Digabung." },
    { "en": "Apa Warna Kabel Fasa L1 Standar IEC?", "id": "Cokelat." },
    { "en": "Apa Warna Kabel Fasa L2 Standar IEC?", "id": "Hitam." },
    { "en": "Apa Warna Kabel Fasa L3 Standar IEC?", "id": "Abu-abu." },
    { "en": "Apa Fungsi Isolasi Kelas Y Pada Motor?", "id": "Tahan Suhu 90 Derajat." },
    { "en": "Apa Fungsi Isolasi Kelas A Pada Motor?", "id": "Tahan Suhu 105 Derajat." },
    { "en": "Apa Fungsi Isolasi Kelas B Pada Motor?", "id": "Tahan Suhu 130 Derajat." },
    { "en": "Apa Fungsi Isolasi Kelas F Pada Motor?", "id": "Tahan Suhu 155 Derajat." },
    { "en": "Apa Fungsi Isolasi Kelas H Pada Motor?", "id": "Tahan Suhu 180 Derajat." },
    { "en": "Apa Parameter Z Pada Rangkaian Dua Port?", "id": "Impedansi Open Circuit." },
    { "en": "Apa Parameter Y Pada Rangkaian Dua Port?", "id": "Admitansi Short Circuit." },
    { "en": "Apa Parameter H (Hybrid) Sering Dipakai Dimana?", "id": "Model Transistor BJT." },
    { "en": "Apa Syarat Rangkaian Resiprokal (Reciprocal)?", "id": "Z12 = Z21." },
    { "en": "Apa Syarat Rangkaian Simetris?", "id": "Z11 = Z22." },
    { "en": "Apa Itu Crosstalk Near End (NEXT)?", "id": "Gangguan Di Ujung Pengirim." },
    { "en": "Apa Itu Crosstalk Far End (FEXT)?", "id": "Gangguan Di Ujung Penerima." },
    { "en": "Apa Fungsi Surge Tank Pada PLTA?", "id": "Redam Tekanan Air (Water Hammer)." },
    { "en": "Apa Fungsi Penstock Pada PLTA?", "id": "Pipa Pesat Alirkan Air." },
    { "en": "Apa Hukum Betz Tentang Turbin Angin?", "id": "Efisiensi Maksimum 59.3 Persen." },
    { "en": "Apa Fungsi Gearbox Pada Turbin Angin?", "id": "Naikkan Putaran Generator." },
    { "en": "Apa Itu Azimuth Pada Panel Surya?", "id": "Arah Mata Angin Panel." },
    { "en": "Apa Sudut Tilt Optimal Panel Surya?", "id": "Sesuai Lintang Lokasi." },
    { "en": "Apa Fungsi Charge Controller PWM?", "id": "Saklar Cepat Atur Baterai." },
    { "en": "Apa Keunggulan MPPT Dibanding PWM?", "id": "Efisiensi Daya Lebih Tinggi." },
    { "en": "Apa Itu Current Mirror (Cermin Arus)?", "id": "Salin Arus Konstan." },
    { "en": "Apa Fungsi Schmitt Trigger Inverting?", "id": "Ubah Sinus Jadi Kotak." },
    { "en": "Apa Itu Output Totem Pole?", "id": "Dua Transistor Susun Seri." },
    { "en": "Apa Keunggulan Logika ECL (Emitter Coupled Logic)?", "id": "Kecepatan Switching Sangat Tinggi." },
    { "en": "Apa Kekurangan Logika ECL?", "id": "Konsumsi Daya Besar." },
    { "en": "Apa Itu Fan-in Gerbang Logika?", "id": "Jumlah Input Maksimum." },
    { "en": "Apa Fungsi Priority Encoder?", "id": "Input Tertinggi Jadi Output." },
    { "en": "Apa Itu Ripple Counter?", "id": "Output Memicu Clock Berikutnya." },
    { "en": "Apa Itu Synchronous Counter?", "id": "Clock Memicu Semua Flip-flop." },
    { "en": "Mana Lebih Cepat, Ripple Atau Synchronous Counter?", "id": "Synchronous Counter." },
    { "en": "Apa Fungsi Parity Generator?", "id": "Buat Bit Paritas." },
    { "en": "Apa Itu Hamming Code?", "id": "Kode Koreksi Kesalahan (ECC)." },
    { "en": "Apa Fungsi Bootloader Pada Mikrokontroler?", "id": "Program Awal Upload Kode." },
    { "en": "Apa Itu Brown-out Reset (BOR)?", "id": "Reset Saat Tegangan Turun." },
    { "en": "Apa Fungsi GPIO (General Purpose Input Output)?", "id": "Pin Digital Serbaguna." },
    { "en": "Apa Itu FPGA (Field Programmable Gate Array)?", "id": "Chip Logika Bisa Diprogram Ulang." },
    { "en": "Apa Bahasa Pemrograman Hardware FPGA?", "id": "VHDL Atau Verilog." },
    { "en": "Apa Itu ASIC (Application Specific Integrated Circuit)?", "id": "Chip Khusus Satu Fungsi." },
    { "en": "Apa Fungsi Variabel Frekuensi Drive (VFD)?", "id": "Kendali Kecepatan Motor AC." },
    { "en": "Apa Efek Harmonisa VFD Pada Motor?", "id": "Panas Dan Getaran." },
    { "en": "Apa Itu Carrier Frequency VFD?", "id": "Frekuensi Switching IGBT." },
    { "en": "Apa Efek Carrier Frequency Tinggi?", "id": "Motor Halus, Inverter Panas." },
    { "en": "Apa Itu Vector Control Pada VFD?", "id": "Kendali Torsi Presisi." },
    { "en": "Apa Fungsi Breaking Resistor Pada VFD?", "id": "Buang Energi Pengereman." },
    { "en": "Apa Itu Motor Sinkron Magnet Permanen (PMSM)?", "id": "Efisien, Torsi Tinggi." },
    { "en": "Apa Itu Motor Reluktansi (Switched Reluctance)?", "id": "Tanpa Magnet, Torsi Reluktansi." },
    { "en": "Apa Fungsi Spark Plug (Busi) Motor Bensin?", "id": "Percikkan Api Listrik." },
    { "en": "Apa Fungsi Coil Pengapian (Ignition Coil)?", "id": "Naikkan Tegangan Baterai Ke Busi." },
    { "en": "Apa Tegangan Kerja Busi Mobil?", "id": "20.000 Hingga 50.000 Volt." },
    { "en": "Apa Itu ECU (Electronic Control Unit)?", "id": "Otak Elektronik Kendaraan." },
    { "en": "Apa Fungsi CAN Bus Pada Mobil?", "id": "Komunikasi Antar Modul ECU." },
    { "en": "Apa Karakteristik Kabel Twisted Pair?", "id": "Kurangi Interferensi Elektromagnetik." },
    { "en": "Apa Kategori Kabel LAN Gigabit?", "id": "Cat5e Atau Cat6." },
    { "en": "Apa Kecepatan Maksimum Kabel Cat6?", "id": "10 Gbps (Jarak Pendek)." },
    { "en": "Apa Fungsi Konektor RJ45?", "id": "Konektor Kabel Ethernet." },
    { "en": "Apa Fungsi Protokol TCP/IP?", "id": "Standar Komunikasi Internet." },
    { "en": "Apa Itu MAC Address?", "id": "Identitas Fisik Perangkat Jaringan." },
    { "en": "Apa Itu DHCP Server?", "id": "Pemberi IP Address Otomatis." },
    { "en": "Apa Fungsi DNS Server?", "id": "Terjemahkan Nama Ke IP." },
    { "en": "Apa Topologi Jaringan Bintang (Star)?", "id": "Semua Terhubung Ke Pusat." },
    { "en": "Apa Kelemahan Topologi Bus?", "id": "Kabel Putus, Semua Mati." },
    { "en": "Apa Itu PoE (Power Over Ethernet)?", "id": "Listrik Lewat Kabel LAN." },
    { "en": "Apa Tegangan Standar PoE (802.3af)?", "id": "48 Volt DC." },
    { "en": "Apa Fungsi Diagram Nyquist?", "id": "Analisis Kestabilan Frekuensi." },
    { "en": "Apa Itu Margin Gain (Gain Margin)?", "id": "Jarak Ke Ketidakstabilan Gain." },
    { "en": "Apa Itu Margin Fasa (Phase Margin)?", "id": "Jarak Ke Ketidakstabilan Fasa." },
    { "en": "Apa Itu Titik Kritis Nyquist?", "id": "-1 + j0." },
    { "en": "Apa Fungsi Kontroler Proporsional (P)?", "id": "Respon Cepat, Ada Error." },
    { "en": "Apa Fungsi Kontroler Integral (I)?", "id": "Hilangkan Error Steady State." },
    { "en": "Apa Fungsi Kontroler Derivatif (D)?", "id": "Redam Overshoot (Antisipasi)." },
    { "en": "Apa Kelemahan Kontroler Derivatif?", "id": "Sensitif Terhadap Noise." },
    { "en": "Apa Itu Open Circuit Test Trafo?", "id": "Ukur Rugi Inti (Besi)." },
    { "en": "Apa Itu Short Circuit Test Trafo?", "id": "Ukur Rugi Tembaga." },
    { "en": "Dimana Sisi Open Circuit Test Dilakukan?", "id": "Sisi Tegangan Rendah (LV)." },
    { "en": "Dimana Sisi Short Circuit Test Dilakukan?", "id": "Sisi Tegangan Tinggi (HV)." },
    { "en": "Apa Fungsi Minyak Trafo?", "id": "Isolasi Dan Pendingin." },
    { "en": "Apa Syarat Tegangan Tembus Minyak Trafo?", "id": "Minimal 30 kV Per 2.5mm." },
    { "en": "Apa Gas Utama Terlarut Saat Overheating Trafo?", "id": "Etilena Dan Etana." },
    { "en": "Apa Gas Utama Saat Terjadi Arcing Trafo?", "id": "Asetilena." },
    { "en": "Apa Fungsi Silica Gel Pada Trafo?", "id": "Serap Kelembapan Udara." },
    { "en": "Apa Warna Silica Gel Kering (Bagus)?", "id": "Biru Atau Oranye." },
    { "en": "Apa Warna Silica Gel Jenuh (Basah)?", "id": "Merah Muda Atau Putih." },
    { "en": "Apa Itu Autotrafo (Auto-transformer)?", "id": "Satu Lilitan Primer Sekunder." },
    { "en": "Apa Kelebihan Autotrafo?", "id": "Lebih Kecil Dan Murah." },
    { "en": "Apa Kekurangan Autotrafo?", "id": "Tidak Ada Isolasi Galvanis." },
    { "en": "Apa Fungsi Cincin Korona (Corona Ring)?", "id": "Ratakan Distribusi Medan Listrik." },
    { "en": "Apa Itu Hukum Paschen?", "id": "Tegangan Tembus Gas Vs Tekanan." },
    { "en": "Apa Definisi Efisiensi String Isolator?", "id": "V_total / (n X V_max)." },
    { "en": "Apa Penyebab Crawling Motor Induksi?", "id": "Harmonisa Ganjil (Ke-7)." },
    { "en": "Apa Penyebab Cogging Motor Induksi?", "id": "Slot Rotor Stator Sama." },
    { "en": "Apa Fungsi Peterson Coil (Kumparan Petersen)?", "id": "Kompensasi Arus Kapasitif Ground." },
    { "en": "Apa Itu Efek Miller Pada Transistor?", "id": "Kapasitansi Input Meningkat." },
    { "en": "Apa Itu Thermal Runaway BJT?", "id": "Panas Naik, Arus Naik, Rusak." },
    { "en": "Apa Keunggulan FFT Dibanding DFT?", "id": "Komputasi Jauh Lebih Cepat." },
    { "en": "Apa Syarat ROC Stabil Z-transform?", "id": "Lingkaran Satuan Di Dalam ROC." },
    { "en": "Apa Satuan Gain Antena dBi?", "id": "Desibel Relatif Isotropik." },
    { "en": "Apa Satuan Gain Antena dBd?", "id": "Desibel Relatif Dipole." },
    { "en": "Apa Itu Zona Fresnel (Fresnel Zone)?", "id": "Area Ellipsoid Gelombang Radio." },
    { "en": "Apa Penyebab Fading Multipath?", "id": "Pantulan Sinyal Beda Waktu." },
    { "en": "Apa Efek Doppler Shift?", "id": "Frekuensi Berubah Karena Gerakan." },
    { "en": "Apa Itu Clock Jitter?", "id": "Variasi Waktu Sinyal Clock." },
    { "en": "Apa Itu Clock Skew?", "id": "Beda Waktu Tiba Clock." },
    { "en": "Apa Fungsi Bypass Capacitor Digital?", "id": "Suplai Arus Transien Cepat." },
    { "en": "Apa Nilai Umum Kapasitor Bypass IC?", "id": "100 Nano Farad (0.1 uF)." },
    { "en": "Apa Fungsi Ferrite Bead?", "id": "Redam Noise Frekuensi Tinggi." },
    { "en": "Apa Itu Derau Tembakan (Shot Noise)?", "id": "Fluktuasi Acak Pembawa Muatan." },
    { "en": "Apa Rumus Noise Figure (NF)?", "id": "SNR_in / SNR_out." },
    { "en": "Apa Itu Intermodulation Distortion (IMD)?", "id": "Muncul Frekuensi Baru Non-harmonik." },
    { "en": "Apa Titik Kompresi 1dB (P1dB)?", "id": "Gain Turun 1 dB." },
    { "en": "Apa Itu IIP3 (Third Order Intercept)?", "id": "Ukuran Linearitas Amplifier RF." },
    { "en": "Apa Fungsi AGC (Automatic Gain Control)?", "id": "Stabilkan Amplitudo Output." },
    { "en": "Apa Fungsi PLL Sebagai Frequency Synthesizer?", "id": "Hasilkan Frekuensi Stabil Variabel." },
    { "en": "Apa Itu Prescaler Pada PLL?", "id": "Pembagi Frekuensi Tinggi." },
    { "en": "Apa Fungsi VCO (Voltage Controlled Oscillator)?", "id": "Frekuensi Sesuai Tegangan Input." },
    { "en": "Apa Tipe Osilator Audio Frekuensi Rendah?", "id": "Wien Bridge Oscillator." },
    { "en": "Apa Tipe Osilator RF Stabil?", "id": "Colpitts Atau Hartley." },
    { "en": "Apa Ciri Osilator Colpitts?", "id": "Pembagi Tegangan Kapasitif." },
    { "en": "Apa Ciri Osilator Hartley?", "id": "Pembagi Tegangan Induktif." },
    { "en": "Apa Itu Bootstrapping Circuit?", "id": "Naikkan Impedansi Input." },
    { "en": "Apa Fungsi Resistor Seri LED?", "id": "Batasi Arus Agar Awet." },
    { "en": "Apa Rumus Nilai Resistor Seri LED?", "id": "(V_sumber - V_led) / I." },
    { "en": "Apa Warna LED Dengan Tegangan Terendah?", "id": "Merah (Sekitar 1.8V)." },
    { "en": "Apa Warna LED Dengan Tegangan Tertinggi?", "id": "Biru/Putih (Sekitar 3.3V)." },
    { "en": "Apa Itu Anoda Common 7-segment?", "id": "Semua Anoda Gabung Vcc." },
    { "en": "Apa Itu Katoda Common 7-segment?", "id": "Semua Katoda Gabung Ground." },
    { "en": "Apa Teknik Multiplexing 7-segment?", "id": "Nyalakan Bergantian Sangat Cepat." },
    { "en": "Apa Keuntungan Charlieplexing LED?", "id": "Hemat Pin Mikrokontroler." },
    { "en": "Apa Itu LCD 16x2?", "id": "Layar Karakter 16 Kolom." },
    { "en": "Apa Alamat I2C Standar LCD Backpack?", "id": "0x27 Atau 0x3F." },
    { "en": "Apa Fungsi Pin RW Pada LCD?", "id": "Read / Write Select." },
    { "en": "Apa Fungsi Pin EN Pada LCD?", "id": "Enable Signal Latch." },
    { "en": "Apa Itu Baud Rate Mismatch?", "id": "Error Komunikasi Serial Asinkron." },
    { "en": "Apa Toleransi Error Baud Rate UART?", "id": "Maksimal 2 Sampai 3 Persen." },
    { "en": "Apa Fungsi Start Bit UART?", "id": "Sinkronisasi Awal Transmisi." },
    { "en": "Apa Fungsi Stop Bit UART?", "id": "Tanda Akhir Paket Data." },
    { "en": "Apa Itu Flow Control RTS/CTS?", "id": "Hardware Handshaking Serial." },
    { "en": "Apa Perbedaan Sinyal RS232 Dan TTL?", "id": "Level Tegangan Dan Logika." },
    { "en": "Apa IC Driver RS232 Populer?", "id": "MAX232." },
    { "en": "Apa IC Driver RS485 Populer?", "id": "MAX485." },
    { "en": "Apa Topologi Jaringan RS485?", "id": "Daisy Chain (Bus)." },
    { "en": "Apa Nilai Resistor Terminasi RS485?", "id": "120 Ohm Di Ujung Bus." },
    { "en": "Apa Fungsi Resistor Terminasi?", "id": "Cegah Pantulan Sinyal." },
    { "en": "Apa Itu Token Ring Network?", "id": "Akses Data Bergiliran Token." },
    { "en": "Apa Metode Akses Ethernet?", "id": "CSMA / CD." },
    { "en": "Apa Metode Akses WiFi?", "id": "CSMA / CA." },
    { "en": "Apa Kepanjangan CSMA/CD?", "id": "Carrier Sense Multiple Access Collision Detection." },
    { "en": "Apa Frekuensi LoRa (Long Range)?", "id": "433, 868, 915 MHz." },
    { "en": "Apa Metode Modulasi LoRa?", "id": "Chirp Spread Spectrum (CSS)." },
    { "en": "Apa Keunggulan Zigbee?", "id": "Mesh Networking Hemat Daya." },
    { "en": "Apa Frekuensi Kerja NFC?", "id": "13.56 MHz." },
    { "en": "Apa Jarak Maksimum NFC?", "id": "Kurang Dari 10 cm." },
    { "en": "Apa Itu RFID Pasif?", "id": "Daya Dari Sinyal Reader." },
    { "en": "Apa Itu RFID Aktif?", "id": "Punya Baterai Sendiri." },
    { "en": "Apa Fungsi Bandgap Reference?", "id": "Referensi Tegangan Stabil Suhu." },
    { "en": "Apa Nilai Tegangan Bandgap Silicon?", "id": "Sekitar 1.25 Volt." },
    { "en": "Apa Itu Rail-to-rail Op-Amp?", "id": "Output Bisa Mencapai Vcc." },
    { "en": "Apa Kelemahan Op-Amp LM741?", "id": "Noise Tinggi, Slew Rate Rendah." },
    { "en": "Apa Fungsi Kapasitor Decoupling?", "id": "Filter Noise Power IC." },
    { "en": "Dimana Posisi Kapasitor Decoupling?", "id": "Sangat Dekat Kaki Power." },
    { "en": "Apa Efek Induktansi Kaki Komponen?", "id": "Hambat Frekuensi Tinggi." },
    { "en": "Apa Itu Via Pada PCB?", "id": "Lubang Tembus Antar Layer." },
    { "en": "Apa Itu Blind Via PCB?", "id": "Layer Luar Ke Dalam." },
    { "en": "Apa Itu Buried Via PCB?", "id": "Antar Layer Dalam Saja." },
    { "en": "Apa Bahan PCB Standar FR-4?", "id": "Fiberglass Epoxy." },
    { "en": "Apa Konstanta Dielektrik FR-4?", "id": "Sekitar 4.3 Sampai 4.8." },
    { "en": "Apa Ketebalan Tembaga Standar PCB?", "id": "1 Oz (35 Mikron)." },
    { "en": "Apa Hubungan Lebar Jalur PCB Dan Arus?", "id": "Jalur Lebar, Arus Besar." },
    { "en": "Apa Fungsi Ground Plane PCB?", "id": "Return Path Dan Shielding." },
    { "en": "Apa Itu Reflow Soldering?", "id": "Solder Pasta Dan Oven." },
    { "en": "Apa Itu Wave Soldering?", "id": "Solder Celup Gelombang Timah." },
    { "en": "Apa Fungsi Flux Solder?", "id": "Bersihkan Oksidasi Logam." },
    { "en": "Apa Bahaya Timbal (Lead) Pada Solder?", "id": "Racun Neurotoksin." },
    { "en": "Apa Standar RoHS Elektronik?", "id": "Bebas Bahan Berbahaya." },
    { "en": "Apa Suhu Leleh Timah 60/40?", "id": "Sekitar 183 Derajat Celcius." },
    { "en": "Apa Suhu Leleh Timah Lead-free?", "id": "Sekitar 217 Derajat Celcius." },
    { "en": "Apa Alat Untuk Desoldering?", "id": "Solder Sucker Atau Wick." },
    { "en": "Apa Fungsi Breadboard?", "id": "Prototyping Tanpa Solder." },
    { "en": "Apa Keterbatasan Breadboard?", "id": "Kapasitansi Parasitik Tinggi." },
    { "en": "Apa Itu Wire Wrap?", "id": "Koneksi Kabel Lilit." },
    { "en": "Apa Fungsi Test Point Pada PCB?", "id": "Titik Ukur Probe." },
    { "en": "Apa Itu ICT (In-circuit Test)?", "id": "Uji Komponen PCB Terpasang." },
    { "en": "Apa Itu FCT (Functional Circuit Test)?", "id": "Uji Fungsi Modul." },
    { "en": "Apa Itu Burn-in Test?", "id": "Uji Stress Deteksi Dini." },
    { "en": "Apa Itu State Space (Ruang Keadaan)?", "id": "Model Sistem Matrix Linear." },
    { "en": "Apa Definisi Controllability (Keterkendalian)?", "id": "Bisa Pindahkan State Ke Mana Saja." },
    { "en": "Apa Definisi Observability (Keteramatan)?", "id": "Bisa Estimasi State Dari Output." },
    { "en": "Apa Fungsi Kalman Filter?", "id": "Estimasi State Dari Data Berisik." },
    { "en": "Apa Itu Fuzzy Logic?", "id": "Logika Samar (Nilai Antara 0-1)." },
    { "en": "Apa Fungsi Membership Function Fuzzy?", "id": "Petakan Input Ke Derajat Keanggotaan." },
    { "en": "Apa Itu Neural Network (Jaringan Saraf)?", "id": "Model Komputasi Tiru Otak Manusia." },
    { "en": "Apa Komponen Dasar Neural Network?", "id": "Neuron Atau Perceptron." },
    { "en": "Apa Fungsi Backpropagation?", "id": "Algoritma Latih Error Ke Belakang." },
    { "en": "Apa Itu SCADA RTU?", "id": "Remote Terminal Unit (Pengumpul Data)." },
    { "en": "Apa Protokol Komunikasi Standar SCADA?", "id": "DNP3 Atau Modbus." },
    { "en": "Apa Itu HMI Tag?", "id": "Variabel Hubung HMI Dan PLC." },
    { "en": "Apa Perbedaan Modbus RTU Dan TCP?", "id": "Serial Vs Ethernet." },
    { "en": "Apa Sinyal Standar HART Protocol?", "id": "Digital Tumpangan Di Analog 4-20mA." },
    { "en": "Apa Itu Fieldbus Foundation?", "id": "Jaringan Komunikasi Digital Industri." },
    { "en": "Apa Itu SIS (Safety Instrumented System)?", "id": "Sistem Proteksi Keamanan Pabrik." },
    { "en": "Apa Itu SIL (Safety Integrity Level)?", "id": "Tingkat Keandalan Keamanan Sistem." },
    { "en": "Apa Itu Intrinsically Safe Barrier?", "id": "Batasi Energi Cegah Ledakan." },
    { "en": "Apa Standar Enclosure NEMA 4?", "id": "Tahan Debu Dan Semprotan Air." },
    { "en": "Apa Arti Zona Bahaya Class 1 Div 1?", "id": "Gas Mudah Meledak Selalu Ada." },
    { "en": "Apa Itu PID Tuning Metode Ziegler-Nichols?", "id": "Metode Osilasi Cari Parameter PID." },
    { "en": "Apa Itu Gain Margin Bode Plot?", "id": "Batas Gain Sebelum Tidak Stabil." },
    { "en": "Apa Kemiringan Grafik Bode Orde 1?", "id": "-20 dB Per Dekade." },
    { "en": "Apa Hubungan Bandwidth Dan Rise Time?", "id": "BW = 0.35 / tr." },
    { "en": "Apa Itu Virtual Short Op-Amp?", "id": "Beda Tegangan Input Dianggap Nol." },
    { "en": "Apa Efek Input Bias Current Op-Amp?", "id": "Muncul Tegangan Offset Output." },
    { "en": "Apa Nilai Resistansi RTD Pt100 Pada 0C?", "id": "100 Ohm." },
    { "en": "Apa Material Termokopel Tipe K?", "id": "Chromel Dan Alumel." },
    { "en": "Apa Fungsi Cold Junction Compensation?", "id": "Koreksi Suhu Sambungan Referensi." },
    { "en": "Apa Prinsip Kerja Ultrasonic Sensor?", "id": "Pantulan Gelombang Suara." },
    { "en": "Apa Itu Blind Zone Sensor Ultrasonik?", "id": "Jarak Dekat Tak Terdeteksi." },
    { "en": "Apa Prinsip Lidar (Light Detection And Ranging)?", "id": "Time Of Flight Laser." },
    { "en": "Apa Fungsi IMU (Inertial Measurement Unit)?", "id": "Ukur Percepatan Dan Rotasi." },
    { "en": "Apa Yang Diukur Gyroscope?", "id": "Kecepatan Sudut (Angular Velocity)." },
    { "en": "Apa Yang Diukur Accelerometer?", "id": "Percepatan Linear Dan Gravitasi." },
    { "en": "Apa Yang Diukur Magnetometer?", "id": "Kuat Dan Arah Medan Magnet." },
    { "en": "Apa Fungsi Sensor Fusion?", "id": "Gabung Data Sensor Tingkatkan Akurasi." },
    { "en": "Apa Itu MEMS (Micro Electro Mechanical Systems)?", "id": "Mekanik Ukuran Mikro Di Chip." },
    { "en": "Apa Itu Derajat Kebebasan (DOF) Robot?", "id": "Jumlah Sumbu Gerak Independen." },
    { "en": "Apa Itu Forward Kinematics?", "id": "Hitung Posisi Dari Sudut Sendi." },
    { "en": "Apa Itu Inverse Kinematics?", "id": "Hitung Sudut Sendi Dari Posisi." },
    { "en": "Apa Fungsi End Effector Robot?", "id": "Alat Kerja Di Ujung Lengan." },
    { "en": "Apa Itu Microstepping Motor Stepper?", "id": "Gerak Pecahan Langkah Halus." },
    { "en": "Apa Itu Holding Torque Stepper?", "id": "Torsi Tahan Saat Diam." },
    { "en": "Apa Lebar Pulsa Sinyal Servo Standar?", "id": "1 ms Hingga 2 ms." },
    { "en": "Apa Fungsi ESC (Electronic Speed Controller)?", "id": "Driver Motor Brushless Drone." },
    { "en": "Apa Tipe Konektor Charging Mobil Listrik Eropa?", "id": "Type 2 (Mennekes)." },
    { "en": "Apa Tipe Konektor Charging Cepat Jepang?", "id": "CHAdeMO." },
    { "en": "Apa Tipe Konektor Charging Cepat Gabungan?", "id": "CCS (Combined Charging System)." },
    { "en": "Apa Fungsi On-board Charger EV?", "id": "Ubah AC Grid Jadi DC Baterai." },
    { "en": "Apa Itu SOH (State Of Health) Baterai?", "id": "Kondisi Kesehatan Baterai Persen." },
    { "en": "Apa Fungsi Cell Balancing Baterai?", "id": "Samakan Tegangan Tiap Sel." },
    { "en": "Apa Perbedaan Balancing Pasif Dan Aktif?", "id": "Pasif Buang Panas, Aktif Pindah Energi." },
    { "en": "Apa Itu Thermal Runaway Baterai Li-ion?", "id": "Reaksi Rantai Panas Tak Terkendali." },
    { "en": "Apa Tegangan Nominal Sel LiFePO4?", "id": "3.2 Volt." },
    { "en": "Apa Keunggulan Baterai Solid State?", "id": "Lebih Aman Dan Padat Energi." },
    { "en": "Apa Itu Smart Grid?", "id": "Jaringan Listrik Cerdas Digital." },
    { "en": "Apa Fungsi PMU (Phasor Measurement Unit)?", "id": "Monitor Fasor Listrik Real-time." },
    { "en": "Apa Itu Islanding Pada Grid-tie Inverter?", "id": "Inverter Nyala Saat Grid Mati." },
    { "en": "Mengapa Islanding Berbahaya?", "id": "Bahayakan Teknisi Perbaikan Jaringan." },
    { "en": "Apa Fungsi Anti-islanding Protection?", "id": "Matikan Inverter Saat Grid Mati." },
    { "en": "Apa Itu DSP (Digital Signal Processing)?", "id": "Olah Sinyal Secara Matematika Digital." },
    { "en": "Apa Itu Konvolusi Sinyal?", "id": "Operasi Gabung Dua Sinyal." },
    { "en": "Apa Fungsi FFT (Fast Fourier Transform)?", "id": "Ubah Waktu Ke Frekuensi Cepat." },
    { "en": "Apa Masalah Kebocoran Spektral FFT?", "id": "Sinyal Tidak Periodik Sempurna." },
    { "en": "Bagaimana Cara Mengurangi Kebocoran Spektral?", "id": "Gunakan Fungsi Windowing." },
    { "en": "Apa Itu Filter FIR (Finite Impulse Response)?", "id": "Filter Respon Impuls Terbatas." },
    { "en": "Apa Keunggulan Filter FIR?", "id": "Fasa Linear Dan Selalu Stabil." },
    { "en": "Apa Itu Filter IIR (Infinite Impulse Response)?", "id": "Filter Respon Impuls Tak Terbatas." },
    { "en": "Apa Keunggulan Filter IIR?", "id": "Efisien Memori, Mirip Analog." },
    { "en": "Apa Itu Aliasing Pada Audio Digital?", "id": "Frekuensi Tinggi Jadi Frekuensi Rendah." },
    { "en": "Apa Frekuensi Nyquist Audio CD?", "id": "22.05 kHz." },
    { "en": "Apa Itu Impedansi Gelombang Ruang Hampa?", "id": "377 Ohm." },
    { "en": "Apa Itu Vektor Poynting?", "id": "Arah Aliran Daya Elektromagnetik." },
    { "en": "Apa Itu Skin Depth (Kedalaman Kulit)?", "id": "Kedalaman Arus Penetrasi Konduktor." },
    { "en": "Bagaimana Hubungan Skin Depth Dan Frekuensi?", "id": "Frekuensi Naik, Skin Depth Tipis." },
    { "en": "Apa Fungsi Waveguide (Pemandu Gelombang)?", "id": "Pipa Alirkan Gelombang Mikro." },
    { "en": "Apa Itu Mode Dominan Waveguide?", "id": "Mode Frekuensi Cut-off Terendah." },
    { "en": "Apa Itu Microstrip Line Pada PCB?", "id": "Jalur Transmisi Di Atas Ground." },
    { "en": "Apa Itu Stripline Pada PCB?", "id": "Jalur Diapit Dua Ground Plane." },
    { "en": "Apa Itu Differential Pair Routing?", "id": "Dua Jalur Sinyal Berlawanan Fasa." },
    { "en": "Mengapa Perlu Length Matching PCB?", "id": "Samakan Waktu Tiba Sinyal." },
    { "en": "Apa Fungsi Fiducial Mark PCB?", "id": "Referensi Kamera Mesin Pick-place." },
    { "en": "Apa Fungsi Stencil Printer?", "id": "Cetak Pasta Solder Ke PCB." },
    { "en": "Apa Itu Reflow Oven Profile?", "id": "Kurva Suhu Pemanasan Solder." },
    { "en": "Apa Itu AOI (Automated Optical Inspection)?", "id": "Inspeksi Visual PCB Otomatis." },
    { "en": "Apa Fungsi X-ray Inspection PCB?", "id": "Lihat Solderan BGA Tersembunyi." },
    { "en": "Apa Nilai Resistor Gelang ESD?", "id": "1 Mega Ohm." },
    { "en": "Apa Fungsi Resistor Pada Gelang ESD?", "id": "Batasi Arus Kejut Ke Manusia." },
    { "en": "Apa Itu Faraday Cage (Sangkar Faraday)?", "id": "Ruang Blokir Medan Elektromagnetik." },
    { "en": "Apa Itu Memristor?", "id": "Resistor Dengan Ingatan Nilai." },
    { "en": "Apa Itu Graphene?", "id": "Lapisan Karbon Setebal Satu Atom." },
    { "en": "Apa Keunggulan Graphene?", "id": "Konduktivitas Sangat Tinggi Dan Kuat." },
    { "en": "Apa Itu Superkapasitor?", "id": "Kapasitor Densitas Daya Tinggi." },
    { "en": "Apa Beda Superkapasitor Dan Baterai?", "id": "Superkapasitor Cepat, Baterai Tahan Lama." },
    { "en": "Apa Itu HVDC (High Voltage DC)?", "id": "Transmisi DC Jarak Jauh." },
    { "en": "Apa Keunggulan HVDC Dibanding HVAC?", "id": "Rugi Daya Lebih Kecil Jarak Jauh." },
    { "en": "Apa Itu Partial Discharge (PD)?", "id": "Peluahan Listrik Lokal Isolasi." },
    { "en": "Apa Tanda Terjadinya Partial Discharge?", "id": "Suara Desis Dan Ozon." },
    { "en": "Apa Fungsi Bushing Pada Trafo?", "id": "Isolator Terminal Tembus Tangki." },
    { "en": "Apa Itu ECG (Electrocardiogram)?", "id": "Rekam Aktivitas Listrik Jantung." },
    { "en": "Apa Itu EEG (Electroencephalogram)?", "id": "Rekam Aktivitas Listrik Otak." },
    { "en": "Apa Itu EMG (Electromyogram)?", "id": "Rekam Aktivitas Listrik Otot." },
    { "en": "Apa Frekuensi Jala-jala Yang Mengganggu ECG?", "id": "50 Hz Atau 60 Hz." },
    { "en": "Apa Fungsi Defibrillator?", "id": "Kejut Jantung Saat Henti Jantung." },
    { "en": "Apa Bentuk Gelombang Impuls Standar Petir?", "id": "1.2 Garis Miring 50 Mikrodetik." },
    { "en": "Apa Itu BIL (Basic Insulation Level)?", "id": "Level Ketahanan Tegangan Impuls." },
    { "en": "Apa Fungsi Sphere Gap (Sela Bola)?", "id": "Ukur Tegangan Tinggi Puncak." },
    { "en": "Apa Itu Tracking Pada Isolator?", "id": "Jalur Konduktif Akibat Kotoran." },
    { "en": "Apa Itu Treeing Pada Kabel Tegangan Tinggi?", "id": "Kerusakan Isolasi Menyerupai Akar." },
    { "en": "Apa Itu Orbit GEO (Geostationary Earth Orbit)?", "id": "Satelit Diam Terhadap Bumi." },
    { "en": "Apa Itu Orbit LEO (Low Earth Orbit)?", "id": "Orbit Rendah Latensi Kecil." },
    { "en": "Apa Itu VSAT (Very Small Aperture Terminal)?", "id": "Stasiun Bumi Antena Kecil." },
    { "en": "Apa Fungsi Transponder Satelit?", "id": "Terima, Perkuat, Pancarkan Ulang." },
    { "en": "Apa Itu Link Budget?", "id": "Hitungan Total Daya Dan Rugi." },
    { "en": "Apa Itu EIRP (Equivalent Isotropically Radiated Power)?", "id": "Daya Pancar Efektif Antena." },
    { "en": "Apa Tujuan Field Oriented Control (FOC)?", "id": "Kendali Motor Seperti Motor DC." },
    { "en": "Apa Fungsi Transformasi Clarke?", "id": "Tiga Fasa Ke Dua Fasa." },
    { "en": "Apa Fungsi Transformasi Park?", "id": "Stasioner Ke Kerangka Berputar." },
    { "en": "Apa Itu Regenerative Drive?", "id": "Kembalikan Energi Ke Jala-jala." },
    { "en": "Apa Itu Cache Memory?", "id": "Memori Cepat Antara CPU RAM." },
    { "en": "Apa Itu Pipelining Pada Prosesor?", "id": "Eksekusi Instruksi Secara Paralel." },
    { "en": "Apa Itu Race Condition?", "id": "Hasil Tergantung Urutan Eksekusi." },
    { "en": "Apa Itu Deadlock Pada Sistem Operasi?", "id": "Proses Saling Tunggu Sumber Daya." },
    { "en": "Apa Fungsi RTOS (Real Time Operating System)?", "id": "Sistem Operasi Waktu Nyata." },
    { "en": "Apa Itu Air Gap Dalam Keamanan Jaringan?", "id": "Isolasi Fisik Jaringan Total." },
    { "en": "Apa Itu Serangan DDoS?", "id": "Banjiri Jaringan Dengan Trafik." },
    { "en": "Apa Itu Malware Ransomware?", "id": "Sandera Data Minta Tebusan." },
    { "en": "Apa Standar Keamanan Cyber Industri?", "id": "IEC 62443." },
    { "en": "Apa Bahan Dasar Wafer Chip?", "id": "Silikon Murni." },
    { "en": "Apa Itu Photolithography?", "id": "Cetak Pola Sirkuit Pakai Cahaya." },
    { "en": "Apa Itu Etching Dalam Fabrikasi?", "id": "Kikis Material Yang Tidak Perlu." },
    { "en": "Apa Itu Clean Room?", "id": "Ruangan Bebas Partikel Debu." },
    { "en": "Apa Standar Tegangan Rendah Indonesia (PLN)?", "id": "230 Volt Fasa Ke Netral." },
    { "en": "Apa Standar Tegangan Menengah Indonesia?", "id": "20 kV." },
    { "en": "Apa Standar Tegangan Tinggi Indonesia?", "id": "150 kV." },
    { "en": "Apa Standar Tegangan Ekstra Tinggi Indonesia?", "id": "500 kV." },
    { "en": "Apa Itu Efek Photoconductive?", "id": "Konduktivitas Naik Saat Ada Cahaya." },
    { "en": "Apa Itu Efek Thermoelectric?", "id": "Panas Jadi Listrik Atau Sebaliknya." },
    { "en": "Apa Itu Bahan Piezoresistive?", "id": "Hambatan Berubah Saat Ditekan." },
    { "en": "Apa Sampling Rate Standar Audio CD?", "id": "44.1 kHz." },
    { "en": "Apa Bit Depth Standar Audio CD?", "id": "16 Bit." },
    { "en": "Apa Itu Pixel Dalam Citra Digital?", "id": "Elemen Terkecil Gambar." },
    { "en": "Apa Itu Codec (Compressor Decompressor)?", "id": "Algoritma Kompresi Data Media." },
    { "en": "Apa Kabel Video Digital Standar Saat Ini?", "id": "HDMI." },
    { "en": "Apa Fungsi Varistor (MOV)?", "id": "Proteksi Lonjakan Tegangan." },
    { "en": "Apa Beda Thermistor NTC Dan PTC?", "id": "NTC Turun, PTC Naik." },
    { "en": "Apa Itu Relay Latching?", "id": "Kunci Posisi Tanpa Daya." },
    { "en": "Apa Itu Reed Switch?", "id": "Saklar Magnetik Dalam Kaca." },
    { "en": "Apa Fungsi Solenoid?", "id": "Kawat Lilitan Hasilkan Gerak." },
    { "en": "Apa Bentuk Inti Toroid?", "id": "Cincin Atau Donat." },
    { "en": "Apa Fungsi Ferrite Core Pada Kabel?", "id": "Redam Frekuensi Tinggi." },
    { "en": "Apa Itu AWG (American Wire Gauge)?", "id": "Standar Ukuran Kabel Amerika." },
    { "en": "Apa Hubungan Nomor AWG Dan Diameter?", "id": "AWG Besar Diameter Kecil." },
    { "en": "Apa Fungsi Crimping Tool?", "id": "Jepit Konektor Ke Kabel." },
    { "en": "Apa Fungsi Wire Stripper?", "id": "Kupas Isolasi Kabel." },
    { "en": "Apa Fungsi Desoldering Pump?", "id": "Sedot Timah Cair." },
    { "en": "Apa Keunggulan Multimeter True RMS?", "id": "Akurat Untuk Gelombang Non-sinus." },
    { "en": "Apa Fungsi Probe 10x Osiloskop?", "id": "Redam Sinyal Sepuluh Kali." },
    { "en": "Apa Fungsi Ground Clip Probe?", "id": "Referensi Nol Volt." },
    { "en": "Apa Fungsi Logic Analyzer?", "id": "Analisis Banyak Sinyal Digital." },
    { "en": "Apa Fungsi Spectrum Analyzer?", "id": "Analisis Domain Frekuensi." },
    { "en": "Apa Fungsi Network Analyzer (VNA)?", "id": "Analisis Parameter Jaringan RF." },
    { "en": "Apa Fungsi Dummy Load?", "id": "Beban Buatan Untuk Pengujian." },
    { "en": "Apa Fungsi Isolation Transformer?", "id": "Pisahkan Ground Primer Sekunder." },
    { "en": "Apa Itu Variac (Variable AC)?", "id": "Trafo Output AC Variabel." },
    { "en": "Apa Keunggulan Power Supply SMPS?", "id": "Efisiensi Tinggi Ukuran Kecil." },
    { "en": "Apa Keunggulan Power Supply Linear?", "id": "Noise Rendah Output Bersih." },
    { "en": "Apa Output Regulator LM7805?", "id": "5 Volt Positif." },
    { "en": "Apa Output Regulator LM7905?", "id": "5 Volt Negatif." },
    { "en": "Apa Fungsi Regulator LM317?", "id": "Regulator Tegangan Positif Variabel." },
    { "en": "Apa Pinout Dasar Regulator LM317?", "id": "Adjust, Output, Input." },
    { "en": "Apa Itu Paket Transistor TO-92?", "id": "Paket Plastik Kecil." },
    { "en": "Apa Itu Paket Transistor TO-220?", "id": "Paket Daya Menengah Berpendingin." },
    { "en": "Apa Fungsi Heatsink Compound (Pasta)?", "id": "Maksimalkan Transfer Panas." },
    { "en": "Apa Fungsi Mica Insulator?", "id": "Isolasi Listrik Tahan Panas." },
    { "en": "Apa Fungsi Power Rail Breadboard?", "id": "Distribusi Tegangan Suplai." },
    { "en": "Apa Itu Header Pin Male?", "id": "Konektor Kaki Jarum." },
    { "en": "Apa Itu Header Pin Female?", "id": "Konektor Kaki Lubang." },
    { "en": "Apa Itu PCB Single Layer?", "id": "Tembaga Satu Sisi." },
    { "en": "Apa Itu PCB Double Layer?", "id": "Tembaga Dua Sisi." },
    { "en": "Apa Itu Gerber File?", "id": "File Desain Produksi PCB." },
    { "en": "Apa Itu BOM (Bill Of Materials)?", "id": "Daftar Komponen Lengkap." },
    { "en": "Apa Itu Footprint Komponen PCB?", "id": "Pola Landasan Solder." },
    { "en": "Apa Itu Schematic Symbol?", "id": "Representasi Logika Komponen." },
    { "en": "Apa Itu Netlist?", "id": "Daftar Koneksi Antar Komponen." },
    { "en": "Apa Fungsi Autorouter Pada CAD?", "id": "Buat Jalur PCB Otomatis." },
    { "en": "Apa Itu DRC (Design Rule Check)?", "id": "Cek Aturan Desain Fisik." },
    { "en": "Apa Itu ERC (Electrical Rule Check)?", "id": "Cek Aturan Logika Listrik." },
    { "en": "Apa Itu MQTT Dalam IoT?", "id": "Protokol Pesan Ringan." },
    { "en": "Apa Kepanjangan IoT?", "id": "Internet Of Things." },
    { "en": "Apa Fungsi Gateway IoT?", "id": "Penghubung Sensor Ke Cloud." },
    { "en": "Apa Itu LOTO (Lock Out Tag Out)?", "id": "Prosedur Isolasi Energi Berbahaya." },
    { "en": "Apa Itu Arc Flash Boundary?", "id": "Jarak Aman Percikan Busur." },
    { "en": "Apa Fungsi Pitch Control Turbin Angin?", "id": "Atur Sudut Bilah Baling-baling." },
    { "en": "Apa Fungsi Yaw Control Turbin Angin?", "id": "Arahkan Turbin Ke Angin." },
    { "en": "Apa Fungsi H-Bridge Pada Motor DC?", "id": "Kendali Arah Putar Motor." },
    { "en": "Apa Itu Back EMF Pada Motor?", "id": "Tegangan Lawan Arah Arus." },
    { "en": "Apa Fungsi Flyback Diode?", "id": "Buang Arus Induksi Balik." },
    { "en": "Apa Itu Dead Time Pada Inverter?", "id": "Cegah Hubung Singkat Transistor." },
    { "en": "Apa Jenis Kabel NYA?", "id": "Kabel Inti Tunggal Isolasi PVC." },
    { "en": "Apa Jenis Kabel NYM?", "id": "Kabel Tembaga Isolasi Putih." },
    { "en": "Apa Jenis Kabel NYY?", "id": "Kabel Tanah Isolasi Hitam." },
    { "en": "Apa Arti Warna Kabel Kuning Hijau?", "id": "Kabel Grounding Atau Pentanahan." },
    { "en": "Apa Standar Arus Bocor ELCB Rumah?", "id": "Maksimal 30 Miliampere." },
    { "en": "Apa Karakteristik MCB Kurva C?", "id": "Trip 5 Sampai 10 Kali Nominal." },
    { "en": "Apa Karakteristik MCB Kurva B?", "id": "Trip 3 Sampai 5 Kali Nominal." },
    { "en": "Apa Itu IP Address Statis?", "id": "Alamat IP Tetap Tidak Berubah." },
    { "en": "Apa Itu Subnet Mask?", "id": "Pemisah Network ID Dan Host." },
    { "en": "Apa Fungsi Transistor Sebagai Amplifier?", "id": "Perkuat Sinyal Lemah." },
    { "en": "Apa Itu Saturation Region Transistor?", "id": "Saklar Kondisi On Penuh." },
    { "en": "Apa Itu Cut-off Region Transistor?", "id": "Saklar Kondisi Off Penuh." },
    { "en": "Apa Fungsi Kapasitor Keramik 100nF?", "id": "Filter Frekuensi Tinggi (Decoupling)." },
    { "en": "Apa Itu Superheterodyne Receiver?", "id": "Teknik Pencampuran Frekuensi Menengah." },
    { "en": "Apa Fungsi Mixer Pada RF?", "id": "Geser Frekuensi Sinyal." },
    { "en": "Apa Itu Local Oscillator (LO)?", "id": "Pembangkit Frekuensi Referensi Mixer." },
    { "en": "Apa Fungsi IF Amplifier?", "id": "Perkuat Sinyal Frekuensi Menengah." },
    { "en": "Apa Itu Demodulator?", "id": "Ekstrak Informasi Dari Carrier." },
    { "en": "Apa Itu SSB (Single Side Band)?", "id": "Transmisi Satu Sisi Pita." },
    { "en": "Apa Keunggulan SSB Dibanding AM?", "id": "Hemat Bandwidth Dan Daya." },
    { "en": "Apa Itu CW (Continuous Wave)?", "id": "Gelombang Sinus Murni (Morse)." },
    { "en": "Apa Fungsi Balun (Balance Unbalance)?", "id": "Sesuaikan Impedansi Antena Kabel." },
    { "en": "Apa Itu Standing Wave Ratio (SWR)?", "id": "Rasio Tegangan Maju Pantul." },
    { "en": "Apa Akibat VSWR Tinggi?", "id": "Daya Balik Rusak Transmitter." },
    { "en": "Apa Itu Gain Op-Amp Open Loop?", "id": "Penguatan Tanpa Umpan Balik." },
    { "en": "Apa Itu Virtual Ground?", "id": "Titik Tegangan Nol Semu." },
    { "en": "Apa Itu Schmitt Trigger Input?", "id": "Input Dengan Histeresis Anti Noise." },
    { "en": "Apa Fungsi Pull-up Resistor Internal?", "id": "Set Input Default High." },
    { "en": "Apa Fungsi Pull-down Resistor?", "id": "Set Input Default Low." },
    { "en": "Apa Itu Open Drain Output?", "id": "Perlu Pull-up Eksternal." },
    { "en": "Apa Itu Push-pull Output?", "id": "Bisa Source Dan Sink Arus." },
    { "en": "Apa Fungsi Transistor Darlington?", "id": "Gain Arus Sangat Besar." },
    { "en": "Apa Kelemahan Pasangan Darlington?", "id": "Drop Tegangan Base-Emitter Ganda." },
    { "en": "Apa Itu Transistor Sziklai Pair?", "id": "Pasangan NPN PNP Komplementer." },
    { "en": "Apa Fungsi Heat Gun Elektronik?", "id": "Panaskan Heat Shrink Desoldering." },
    { "en": "Apa Fungsi Flux Rosin Core?", "id": "Flux Di Dalam Kawat Timah." },
    { "en": "Apa Suhu Solder Yang Baik?", "id": "Sekitar 300 Hingga 350 Celcius." },
    { "en": "Apa Itu Cold Joint Solder?", "id": "Solderan Kusam Tidak Kuat." },
    { "en": "Apa Penyebab Cold Joint?", "id": "Kurang Panas Atau Gerak." },
    { "en": "Apa Itu Pad Lift Pada PCB?", "id": "Jalur Tembaga Terkelupas." },
    { "en": "Apa Penyebab Pad Lift?", "id": "Terlalu Panas Atau Paksa." },
    { "en": "Apa Fungsi Conformal Coating?", "id": "Pelapis PCB Anti Korosi." },
    { "en": "Apa Itu Jumper Wire?", "id": "Kabel Penghubung Titik Rangkaian." },
    { "en": "Apa Fungsi Test Bench?", "id": "Meja Kerja Pengujian Alat." },
    { "en": "Apa Itu ESD Mat?", "id": "Alas Meja Anti Statis." },
    { "en": "Apa Fungsi Wrist Strap ESD?", "id": "Grounding Tubuh Teknisi." },
    { "en": "Apa Itu PID Controller Setpoint?", "id": "Target Nilai Yang Diinginkan." },
    { "en": "Apa Itu Process Variable (PV)?", "id": "Nilai Aktual Dari Sensor." },
    { "en": "Apa Itu Error Dalam Kontrol?", "id": "Selisih Setpoint Dan PV." },
    { "en": "Apa Fungsi Integral Windup?", "id": "Akumulasi Error Saat Saturasi." },
    { "en": "Apa Cara Mencegah Integral Windup?", "id": "Batasi Nilai Integral." },
    { "en": "Apa Itu Tuning PID?", "id": "Atur Nilai Kp Ki Kd." },
    { "en": "Apa Metoda Tuning Ziegler-Nichols?", "id": "Tuning Berdasarkan Respon Osilasi." },
    { "en": "Apa Itu PLC Ladder Diagram?", "id": "Bahasa Pemrograman Mirip Relay." },
    { "en": "Apa Itu Rung Dalam Ladder?", "id": "Satu Baris Logika Kontrol." },
    { "en": "Apa Fungsi Timer On Delay (TON)?", "id": "Tunda Waktu Saat On." },
    { "en": "Apa Fungsi Timer Off Delay (TOF)?", "id": "Tunda Waktu Saat Off." },
    { "en": "Apa Fungsi Counter Up (CTU)?", "id": "Hitung Pulsa Naik." },
    { "en": "Apa Fungsi Counter Down (CTD)?", "id": "Hitung Pulsa Turun." },
    { "en": "Apa Itu HMI Touchscreen?", "id": "Layar Sentuh Antarmuka Mesin." },
    { "en": "Apa Itu Sensor Termokopel Tipe J?", "id": "Besi Dan Konstantan." },
    { "en": "Apa Rentang Suhu Termokopel Tipe K?", "id": "Minus 200 Hingga 1250 Celcius." },
    { "en": "Apa Itu RTD Pt1000?", "id": "Resistansi 1000 Ohm Pada 0C." },
    { "en": "Apa Keunggulan RTD 4 Kabel?", "id": "Kompensasi Hambatan Kabel Akurat." },
    { "en": "Apa Fungsi Transmitter Suhu 4-20mA?", "id": "Kirim Data Jarak Jauh." },
    { "en": "Apa Itu Load Cell Strain Gauge?", "id": "Sensor Berat Berbasis Regangan." },
    { "en": "Apa Konfigurasi Jembatan Load Cell?", "id": "Jembatan Wheatstone Penuh." },
    { "en": "Apa Itu Encoder Optik Rotary?", "id": "Sensor Putaran Menggunakan Cahaya." },
    { "en": "Apa Itu Resolusi Encoder PPR?", "id": "Pulse Per Revolution." },
    { "en": "Apa Fungsi Index Pulse Encoder?", "id": "Referensi Posisi Satu Putaran." },
    { "en": "Apa Itu Gray Code Disk?", "id": "Piringan Encoder Posisi Absolut." },
    { "en": "Apa Fungsi Solenoid Valve NC?", "id": "Tertutup Saat Tidak Ada Listrik." },
    { "en": "Apa Fungsi Solenoid Valve NO?", "id": "Terbuka Saat Tidak Ada Listrik." },
    { "en": "Apa Itu Pneumatic Actuator?", "id": "Penggerak Tenaga Udara Tekanan." },
    { "en": "Apa Itu Hydraulic Actuator?", "id": "Penggerak Tenaga Cairan Tekanan." },
    { "en": "Apa Keunggulan Hidrolik?", "id": "Tenaga Sangat Besar." },
    { "en": "Apa Keunggulan Pneumatik?", "id": "Cepat Dan Bersih." },
    { "en": "Apa Itu Kompresor Udara?", "id": "Sumber Tenaga Pneumatik." },
    { "en": "Apa Fungsi Regulator Tekanan Udara?", "id": "Stabilkan Tekanan Output." },
    { "en": "Apa Fungsi Lubricator Pneumatik?", "id": "Beri Pelumas Ke Sistem." },
    { "en": "Apa Itu Air Dryer Kompresor?", "id": "Keringkan Kandungan Air Udara." },
    { "en": "Apa Bahaya Air Di Pneumatik?", "id": "Karat Dan Kerusakan Seal." },
    { "en": "Apa Itu Double Acting Cylinder?", "id": "Tenaga Maju Dan Mundur Udara." },
    { "en": "Apa Itu Single Acting Cylinder?", "id": "Tenaga Maju Udara Mundur Pegas." },
    { "en": "Apa Itu Reed Switch Cylinder?", "id": "Sensor Posisi Magnetik Silinder." },
    { "en": "Apa Itu Flow Control Valve?", "id": "Atur Kecepatan Gerak Silinder." },
    { "en": "Apa Itu Check Valve Pneumatik?", "id": "Aliran Udara Satu Arah." },
    { "en": "Apa Fungsi Silencer Pneumatik?", "id": "Redam Suara Buangan Udara." },
    { "en": "Apa Itu Vacuum Generator (Ejector)?", "id": "Hasilkan Vakum Dari Tekanan." },
    { "en": "Apa Prinsip Venturi?", "id": "Aliran Cepat Tekanan Turun." },
    { "en": "Apa Fungsi Suction Cup?", "id": "Angkat Benda Dengan Vakum." },
    { "en": "Apa Itu Manifold Valve?", "id": "Blok Gabungan Banyak Katup." },
    { "en": "Apa Tegangan Coil Solenoid Umum?", "id": "24 Volt DC Atau 220 AC." },
    { "en": "Apa Itu PWM Spindle Control?", "id": "Atur Kecepatan Putar Bor CNC." },
    { "en": "Apa Fungsi Emergency Stop Button?", "id": "Hentikan Mesin Seketika." },
    { "en": "Apa Warna Tombol Start Standar?", "id": "Hijau." },
    { "en": "Apa Fungsi Pin Vin Pada Arduino?", "id": "Input Tegangan Eksternal Non-USB." },
    { "en": "Berapa Tegangan Operasional Modul ESP8266?", "id": "Wajib 3.3 Volt." },
    { "en": "Apa Fungsi Bootloader Pada Arduino?", "id": "Program Awal Untuk Upload Sketch." },
    { "en": "Apa Itu Sketch Dalam Arduino IDE?", "id": "Sebutan Untuk Program Kode." },
    { "en": "Apa Fungsi Serial Monitor Arduino?", "id": "Tampilkan Data Komunikasi Serial." },
    { "en": "Apa Baud Rate Standar Serial Monitor?", "id": "9600 bps." },
    { "en": "Apa Fungsi Kristal 16 MHz Arduino?", "id": "Sumber Detak Sistem Mikrokontroler." },
    { "en": "Apa Fungsi Tombol Reset Arduino?", "id": "Mulai Ulang Program Dari Awal." },
    { "en": "Apa Kapasitas Flash Memory Arduino Uno?", "id": "32 Kilobyte." },
    { "en": "Apa Tipe Mikrokontroler Arduino Uno?", "id": "ATmega328P." },
    { "en": "Apa Fungsi Pin PWM Arduino?", "id": "Output Sinyal Analog Semu." },
    { "en": "Apa Tanda Pin PWM Di Papan?", "id": "Simbol Tilde (~)." },
    { "en": "Apa Fungsi Sensor DHT11?", "id": "Ukur Suhu Dan Kelembapan." },
    { "en": "Apa Perbedaan DHT11 Dan DHT22?", "id": "DHT22 Lebih Akurat Dan Mahal." },
    { "en": "Apa Fungsi Sensor PIR?", "id": "Deteksi Gerak Makhluk Hidup." },
    { "en": "Apa Prinsip Kerja Sensor PIR?", "id": "Deteksi Perubahan Sinar Inframerah." },
    { "en": "Apa Fungsi Sensor Ultrasonik HC-SR04?", "id": "Ukur Jarak Menggunakan Suara." },
    { "en": "Apa Pin Trigger Pada HC-SR04?", "id": "Pin Pengirim Sinyal Suara." },
    { "en": "Apa Pin Echo Pada HC-SR04?", "id": "Pin Penerima Pantulan Suara." },
    { "en": "Apa Fungsi Modul Relay 4 Channel?", "id": "Saklar 4 Beban Terpisah." },
    { "en": "Apa Itu Active Low Pada Relay?", "id": "Aktif Saat Sinyal Input 0V." },
    { "en": "Apa Itu Active High Pada Relay?", "id": "Aktif Saat Sinyal Input 5V." },
    { "en": "Apa Fungsi Optocoupler PC817?", "id": "Isolasi Sinyal Listrik Cahaya." },
    { "en": "Apa Fungsi Driver Motor L298N?", "id": "Kendali Motor DC Arus Sedang." },
    { "en": "Apa Kelemahan Driver L298N?", "id": "Panas Tinggi Efisiensi Rendah." },
    { "en": "Apa Pengganti Driver L298N Yang Efisien?", "id": "TB6612FNG Atau DRV8825." },
    { "en": "Apa Fungsi Modul RTC DS3231?", "id": "Jam Waktu Nyata Akurat." },
    { "en": "Apa Baterai Backup Untuk RTC?", "id": "Baterai Kancing CR2032." },
    { "en": "Apa Komunikasi Antara Arduino Dan RTC?", "id": "Protokol I2C." },
    { "en": "Apa Fungsi Modul SD Card?", "id": "Simpan Data (Data Logging)." },
    { "en": "Apa Protokol Komunikasi Modul SD Card?", "id": "Protokol SPI." },
    { "en": "Apa Fungsi Sensor Gas MQ-2?", "id": "Deteksi Asap Dan Gas LPG." },
    { "en": "Apa Sifat Sensor Gas MQ Series?", "id": "Perlu Pemanasan (Pre-heat)." },
    { "en": "Apa Fungsi Sensor Cahaya LDR?", "id": "Deteksi Intensitas Cahaya." },
    { "en": "Apa Fungsi Sensor Warna TCS3200?", "id": "Deteksi Warna RGB Objek." },
    { "en": "Apa Fungsi Servo Motor SG90?", "id": "Gerakan Sudut Presisi Kecil." },
    { "en": "Apa Tegangan Kerja Servo SG90?", "id": "4.8 Hingga 6 Volt." },
    { "en": "Apa Fungsi Kabel Jumper Male-Male?", "id": "Hubungkan Dua Lubang Breadboard." },
    { "en": "Apa Fungsi Kabel Jumper Male-Female?", "id": "Hubungkan Pin Header Ke Breadboard." },
    { "en": "Apa Itu Deep Sleep Mode ESP8266?", "id": "Mode Tidur Hemat Daya Ekstrem." },
    { "en": "Apa Syarat Deep Sleep ESP8266?", "id": "Pin Reset Hubung Ke GPIO16." },
    { "en": "Apa Fungsi NodeMCU?", "id": "Board Mikrokontroler Berbasis WiFi." },
    { "en": "Apa Firmware Bawaan NodeMCU?", "id": "Lua Script." },
    { "en": "Apa Fungsi OTA (Over The Air)?", "id": "Upload Program Lewat WiFi." },
    { "en": "Apa Fungsi Blynk App?", "id": "Kendali IoT Lewat Smartphone." },
    { "en": "Apa Itu Virtual Pin Blynk?", "id": "Saluran Data Antara App Hardware." },
    { "en": "Apa Resistor Pull-up Standar I2C?", "id": "4.7 Kilo Ohm." },
    { "en": "Apa Jarak Maksimal Kabel I2C?", "id": "Sangat Pendek (Beberapa Sentimeter)." },
    { "en": "Apa Fungsi Address I2C?", "id": "Alamat Unik Tiap Perangkat Slave." },
    { "en": "Apa Scanner I2C?", "id": "Program Cari Alamat Perangkat." },
    { "en": "Apa Fungsi SPI Daisy Chain?", "id": "Seri Banyak Perangkat Satu Jalur." },
    { "en": "Apa Fungsi Transistor TIP31?", "id": "Saklar Daya Menengah NPN." },
    { "en": "Apa Fungsi Transistor TIP41 dan TIP42?", "id": "Pasangan Komplementer Power Amp." },
    { "en": "Apa Fungsi MOSFET IRF540?", "id": "Saklar Daya Tinggi N-Channel." },
    { "en": "Apa Logic Level MOSFET?", "id": "Bisa Dipicu Langsung 5V." },
    { "en": "Apa Fungsi Resistor Gate MOSFET?", "id": "Cegah Osilasi Dan Batasi Arus." },
    { "en": "Apa Nilai Resistor Gate Umum?", "id": "10 Ohm Hingga 100 Ohm." },
    { "en": "Apa Fungsi Resistor Gate-Source?", "id": "Buang Muatan Gate Saat Off." },
    { "en": "Apa Nilai Resistor Gate-Source Umum?", "id": "10 Kilo Ohm." },
    { "en": "Apa Itu Breadboard Power Supply?", "id": "Modul Tegangan 3.3V/5V Breadboard." },
    { "en": "Apa Fungsi Jack DC Barrel?", "id": "Konektor Input Daya Standar." },
    { "en": "Apa Ukuran Standar Jack DC?", "id": "2.1 mm x 5.5 mm." },
    { "en": "Apa Polaritas Umum Jack DC?", "id": "Center Positive (Tengah Positif)." },
    { "en": "Apa Fungsi IC LM358?", "id": "Dual Op-Amp Low Power." },
    { "en": "Apa Fungsi IC LM324?", "id": "Quad Op-Amp (Empat Op-Amp)." },
    { "en": "Apa Fungsi IC NE555?", "id": "Timer Legendaris Serbaguna." },
    { "en": "Apa Fungsi IC 4017?", "id": "Decade Counter (Penghitung Sepuluh)." },
    { "en": "Apa Fungsi IC 74HC595?", "id": "Shift Register (Hemat Pin)." },
    { "en": "Apa Itu Common Anode RGB LED?", "id": "Kaki Positif Digabung." },
    { "en": "Apa Itu Common Cathode RGB LED?", "id": "Kaki Negatif Digabung." },
    { "en": "Apa Fungsi Potensiometer Trimpot?", "id": "Resistor Variabel Setelan Obeng." },
    { "en": "Apa Fungsi Rotary Encoder?", "id": "Input Putar Digital Tanpa Batas." },
    { "en": "Apa Fungsi Buzzer Aktif?", "id": "Bunyi Saat Diberi Tegangan." },
    { "en": "Apa Fungsi Buzzer Pasif?", "id": "Perlu Sinyal Frekuensi Untuk Bunyi." },
    { "en": "Apa Itu Piezo Element?", "id": "Plat Getar Hasilkan Suara." },
    { "en": "Apa Fungsi Laser Diode Module?", "id": "Pancar Sinar Laser Fokus." },
    { "en": "Apa Bahaya Laser Diode?", "id": "Merusak Retina Mata Permanen." },
    { "en": "Apa Fungsi Sensor Flame (Api)?", "id": "Deteksi Spektrum Cahaya Api." },
    { "en": "Apa Fungsi Sensor Rain (Hujan)?", "id": "Deteksi Air Hujan Pada Plat." },
    { "en": "Apa Fungsi Sensor Soil Moisture?", "id": "Ukur Kelembapan Tanah." },
    { "en": "Apa Masalah Utama Sensor Soil Resistif?", "id": "Korosi Pada Probe Logam." },
    { "en": "Apa Solusi Sensor Soil Anti Korosi?", "id": "Gunakan Sensor Soil Kapasitif." },
    { "en": "Apa Fungsi Modul Bluetooth HC-05?", "id": "Komunikasi Wireless Serial Master/Slave." },
    { "en": "Apa Fungsi Modul Bluetooth HC-06?", "id": "Komunikasi Wireless Serial Slave Only." },
    { "en": "Apa Password Default Bluetooth HC-05?", "id": "1234 Atau 0000." },
    { "en": "Apa Itu AT Command?", "id": "Perintah Konfigurasi Modul Komunikasi." },
    { "en": "Apa Fungsi Modul GPS NEO-6M?", "id": "Dapatkan Lokasi Koordinat Satelit." },
    { "en": "Apa Itu TTFF (Time To First Fix)?", "id": "Waktu Kunci Sinyal Satelit Awal." },
    { "en": "Apa Fungsi Antena Keramik GPS?", "id": "Tangkap Sinyal Satelit Sensitivitas Tinggi." },
    { "en": "Apa Fungsi Step-up XL6009?", "id": "Naikkan Tegangan DC Adjustable." },
    { "en": "Apa Fungsi Step-down LM2596?", "id": "Turunkan Tegangan DC Adjustable." },
    { "en": "Apa Efisiensi LM2596?", "id": "Sekitar 70 Hingga 80 Persen." },
    { "en": "Apa Pengganti LM2596 Lebih Efisien?", "id": "Modul MP1584 (Kecil)." },
    { "en": "Apa Fungsi TP4056?", "id": "Modul Charger Baterai Lithium." },
    { "en": "Apa Tegangan Cut-off Charge TP4056?", "id": "4.2 Volt." },
    { "en": "Apa Fungsi BMS 1S?", "id": "Proteksi Satu Sel Baterai." },
    { "en": "Apa Fungsi BMS 3S?", "id": "Proteksi Tiga Sel Seri (12V)." },
    { "en": "Apa Itu Kapasitor Tantalum?", "id": "Kapasitor Stabil Ukuran Kecil." },
    { "en": "Apa Kepanjangan PUIL Dalam Standar Indonesia?", "id": "Persyaratan Umum Instalasi Listrik." },
    { "en": "Apa Itu KHA Pada Kabel Listrik?", "id": "Kuat Hantar Arus." },
    { "en": "Apa Faktor Derating Kabel Dalam Pipa?", "id": "Kapasitas Arus Menurun." },
    { "en": "Apa Bahan Isolasi Kabel XLPE?", "id": "Cross Linked Polyethylene." },
    { "en": "Apa Kelebihan Kabel XLPE Dibanding PVC?", "id": "Tahan Suhu Lebih Tinggi." },
    { "en": "Apa Suhu Kerja Maksimum Kabel PVC?", "id": "70 Derajat Celcius." },
    { "en": "Apa Suhu Kerja Maksimum Kabel XLPE?", "id": "90 Derajat Celcius." },
    { "en": "Apa Itu Drop Tegangan (Voltage Drop)?", "id": "Penurunan Tegangan Akibat Hambatan Kabel." },
    { "en": "Apa Batas Drop Tegangan Instalasi Rumah?", "id": "Maksimal 4 Persen." },
    { "en": "Apa Itu Kabel Twisted Pair Shielded (STP)?", "id": "Kabel Pelintir Dengan Pelindung." },
    { "en": "Apa Itu Kabel Twisted Pair Unshielded (UTP)?", "id": "Kabel Pelintir Tanpa Pelindung." },
    { "en": "Apa Fungsi Armour Pada Kabel Tanah?", "id": "Pelindung Mekanis Dari Benturan." },
    { "en": "Apa Itu Busduct Dalam Gedung Bertingkat?", "id": "Konduktor Batang Pengganti Kabel Besar." },
    { "en": "Apa Kelebihan Busduct Dibanding Kabel?", "id": "Lebih Rapi Dan Tahan Panas." },
    { "en": "Apa Itu Kabel Coaxial RG-6?", "id": "Kabel Standar Antena TV." },
    { "en": "Apa Impedansi Kabel Coaxial CCTV RG-59?", "id": "75 Ohm." },
    { "en": "Apa Itu Konektor BNC?", "id": "Konektor Kabel Coaxial RF/Video." },
    { "en": "Apa Itu Konektor RCA?", "id": "Konektor Audio Video Analog." },
    { "en": "Apa Itu Konektor XLR?", "id": "Konektor Audio Profesional Balanced." },
    { "en": "Apa Sinyal Balanced Audio?", "id": "Tahan Noise Jarak Jauh." },
    { "en": "Apa Sinyal Unbalanced Audio?", "id": "Rawan Noise Jarak Jauh." },
    { "en": "Apa Itu Ground Rod (Elektroda Batang)?", "id": "Batang Tembaga Ditanam Ke Tanah." },
    { "en": "Apa Itu Tahanan Pentanahan Yang Baik?", "id": "Kurang Dari 5 Ohm." },
    { "en": "Apa Fungsi Bentonit Pada Grounding?", "id": "Turunkan Resistansi Tanah." },
    { "en": "Apa Itu Tegangan Sentuh Tidak Langsung?", "id": "Sentuh Body Peralatan Bocor." },
    { "en": "Apa Itu Tegangan Sentuh Langsung?", "id": "Sentuh Bagian Aktif Bertegangan." },
    { "en": "Apa Itu IP Code IP65?", "id": "Tahan Debu Dan Semprotan Air." },
    { "en": "Apa Itu IP Code IP68?", "id": "Tahan Debu Dan Rendaman Air." },
    { "en": "Apa Itu IK Rating?", "id": "Standar Ketahanan Benturan Mekanis." },
    { "en": "Apa Itu K-Factor Pada Trafo?", "id": "Kemampuan Tahan Panas Harmonisa." },
    { "en": "Apa Akibat Harmonisa Pada Netral?", "id": "Arus Netral Menjadi Sangat Besar." },
    { "en": "Apa Itu Triplen Harmonics?", "id": "Harmonisa Kelipatan Tiga (3, 9, 15)." },
    { "en": "Apa Itu Crest Factor?", "id": "Rasio Puncak Terhadap RMS." },
    { "en": "Apa Nilai Crest Factor Sinus Murni?", "id": "1.414 (Akar Dua)." },
    { "en": "Apa Itu Transient Overvoltage?", "id": "Lonjakan Tegangan Sangat Singkat." },
    { "en": "Apa Sumber Transient Internal?", "id": "Switching Beban Induktif." },
    { "en": "Apa Fungsi Surge Protection Device (SPD)?", "id": "Buang Tegangan Surya Ke Ground." },
    { "en": "Apa Itu MOV (Metal Oxide Varistor)?", "id": "Komponen Utama SPD." },
    { "en": "Apa Sifat MOV Saat Normal?", "id": "Resistansi Sangat Tinggi." },
    { "en": "Apa Sifat MOV Saat Overvoltage?", "id": "Resistansi Sangat Rendah (Short)." },
    { "en": "Apa Itu GDT (Gas Discharge Tube)?", "id": "Proteksi Petir Berbasis Gas." },
    { "en": "Apa Itu Fuse Slow Blow?", "id": "Tidak Putus Saat Arus Kejut." },
    { "en": "Apa Itu Fuse Fast Blow?", "id": "Putus Cepat Saat Overload." },
    { "en": "Apa Itu Thermal Fuse?", "id": "Putus Saat Suhu Berlebih." },
    { "en": "Apa Itu Polyfuse (Resettable Fuse)?", "id": "Sambung Kembali Setelah Dingin." },
    { "en": "Apa Itu Suhu Curie Besi?", "id": "770 Derajat Celcius." },
    { "en": "Apa Itu Domain Magnetik?", "id": "Daerah Momen Magnet Sejajar." },
    { "en": "Apa Itu Magnet Hard Ferrite?", "id": "Magnet Permanen Murah Hitam." },
    { "en": "Apa Itu Magnet Neodymium (NdFeB)?", "id": "Magnet Permanen Terkuat Saat Ini." },
    { "en": "Apa Itu Magnet Alnico?", "id": "Campuran Aluminium Nikel Cobalt." },
    { "en": "Apa Kelemahan Magnet Neodymium?", "id": "Tidak Tahan Suhu Tinggi." },
    { "en": "Apa Itu Gauss Meter?", "id": "Alat Ukur Kuat Medan Magnet." },
    { "en": "Apa Satuan Lain Dari Tesla?", "id": "10.000 Gauss." },
    { "en": "Apa Itu Elektromagnet?", "id": "Magnet Dari Arus Listrik." },
    { "en": "Apa Fungsi Solenoid Door Lock?", "id": "Kunci Pintu Elektrik." },
    { "en": "Apa Tegangan Sel Baterai NiMH?", "id": "1.2 Volt." },
    { "en": "Apa Tegangan Sel Baterai Lead Acid?", "id": "2.1 Volt." },
    { "en": "Apa Efek Memori Pada Baterai NiCd?", "id": "Kapasitas Turun Jika Charge Tak Kosong." },
    { "en": "Apa Itu Fast Charging CC-CV?", "id": "Constant Current Constant Voltage." },
    { "en": "Apa Itu Trickle Charging?", "id": "Cas Arus Kecil Jaga Penuh." },
    { "en": "Apa Itu Baterai Primer?", "id": "Sekali Pakai (Tidak Bisa Cas)." },
    { "en": "Apa Itu Baterai Sekunder?", "id": "Isi Ulang (Rechargeable)." },
    { "en": "Apa Contoh Baterai Primer?", "id": "Alkaline Dan Zinc Carbon." },
    { "en": "Apa Fungsi Driver LED Constant Current?", "id": "Jaga Arus Stabil LED Awet." },
    { "en": "Apa Itu Lumen Maintenance (L70)?", "id": "Waktu Hingga Cahaya Sisa 70%." },
    { "en": "Apa Itu UGR Dalam Pencahayaan?", "id": "Unified Glare Rating (Silau)." },
    { "en": "Apa Fungsi Ballast Elektronik?", "id": "Nyalakan Lampu Frekuensi Tinggi." },
    { "en": "Apa Itu CCT (Correlated Color Temperature)?", "id": "Warna Cahaya Dalam Kelvin." },
    { "en": "Apa Itu Efikasi Lampu?", "id": "Rasio Lumen Per Watt." },
    { "en": "Apa Fungsi Photocell Sensor?", "id": "Saklar Otomatis Berbasis Cahaya Matahari." },
    { "en": "Apa Itu Thermography Camera?", "id": "Kamera Deteksi Distribusi Panas." },
    { "en": "Apa Fungsi Thermography Di Panel?", "id": "Deteksi Koneksi Kendor (Hotspot)." },
    { "en": "Apa Emisivitas Isolasi Kabel Karet?", "id": "Sekitar 0.95 (Tinggi)." },
    { "en": "Apa Emisivitas Busbar Tembaga Mengkilap?", "id": "Sangat Rendah (Sulit Diukur)." },
    { "en": "Apa Itu Tangen Delta Test?", "id": "Uji Kualitas Isolasi Trafo." },
    { "en": "Apa Itu DGA (Dissolved Gas Analysis)?", "id": "Analisis Gas Terlarut Minyak Trafo." },
    { "en": "Apa Itu Megger Test Kabel?", "id": "Uji Tahanan Isolasi Kabel." },
    { "en": "Apa Tegangan Uji Megger 380V?", "id": "Minimal 500 Volt DC." },
    { "en": "Apa Itu Polarization Index (PI)?", "id": "Rasio Megger 10 Menit Semenit." },
    { "en": "Apa Itu TTR (Turns Ratio Test)?", "id": "Uji Rasio Lilitan Trafo." },
    { "en": "Apa Itu Contact Resistance Test?", "id": "Uji Hambatan Kontak Breaker." },
    { "en": "Apa Satuan Contact Resistance?", "id": "Mikro Ohm." },
    { "en": "Apa Itu NTC Inrush Current Limiter?", "id": "Batasi Arus Kejut Saat Start." },
    { "en": "Bagaimana Sifat NTC Limiter Saat Panas?", "id": "Hambatan Turun Arus Lancar." },
    { "en": "Apa Fungsi Kapasitor X (X-Cap)?", "id": "Filter Noise Antar Fasa (L-N)." },
    { "en": "Apa Fungsi Kapasitor Y (Y-Cap)?", "id": "Filter Noise Fasa Ke Ground." },
    { "en": "Apa Bahaya Kapasitor Y Bocor?", "id": "Body Peralatan Nyetrum." },
    { "en": "Apa Itu Class D Amplifier Filter?", "id": "Filter LC Output Audio." },
    { "en": "Apa Itu Speaker Impedance?", "id": "Hambatan AC Speaker (4/8 Ohm)." },
    { "en": "Apa Hubungan Seri Dua Speaker 8 Ohm?", "id": "Jadi 16 Ohm." },
    { "en": "Apa Hubungan Paralel Dua Speaker 8 Ohm?", "id": "Jadi 4 Ohm." },
    { "en": "Apa Itu Speaker Crossover?", "id": "Pisahkan Frekuensi Bass Treble." },
    { "en": "Apa Komponen Crossover Pasif?", "id": "Induktor Dan Kapasitor." },
    { "en": "Apa Itu Subwoofer?", "id": "Speaker Khusus Nada Rendah." },
    { "en": "Apa Itu Tweeter?", "id": "Speaker Khusus Nada Tinggi." },
    { "en": "Apa Fungsi Thermal Paste Prosesor?", "id": "Isi Celah Udara Heatsink." },
    { "en": "Apa Itu Peltier Cooling?", "id": "Pendingin Elektrik Tanpa Freon." },
    { "en": "Sisi Mana Yang Panas Pada Peltier?", "id": "Sisi Kebalikan Yang Dingin." },
    { "en": "Apa Fungsi Fan Tachometer Signal?", "id": "Monitor Kecepatan Kipas." },
    { "en": "Apa Perbedaan Panel Surya Monocrystalline Dan Polycrystalline?", "id": "Mono Hitam Efisien, Poly Biru Murah." },
    { "en": "Apa Fungsi Microinverter Pada Panel Surya?", "id": "Inverter Kecil Per Satu Panel." },
    { "en": "Apa Itu String Inverter?", "id": "Satu Inverter Banyak Panel Seri." },
    { "en": "Apa Itu Net Metering Listrik?", "id": "Ekspor Impor Listrik Ke Grid." },
    { "en": "Apa Fungsi Solar Charge Controller?", "id": "Atur Pengisian Baterai Dari Panel." },
    { "en": "Apa Itu Grid Parity?", "id": "Biaya Listrik Surya Sama Grid." },
    { "en": "Apa Fungsi Dioda Bypass Pada Panel Surya?", "id": "Alirkan Arus Saat Panel Tertutup Bayangan." },
    { "en": "Apa Fungsi Dioda Blocking Panel Surya?", "id": "Cegah Arus Balik Baterai Malam Hari." },
    { "en": "Apa Satuan Irradiance Matahari?", "id": "Watt Per Meter Persegi." },
    { "en": "Apa Itu STC (Standard Test Conditions) Panel?", "id": "Suhu 25C Dan Cahaya 1000 Watt." },
    { "en": "Apa Fungsi Anemometer?", "id": "Ukur Kecepatan Angin." },
    { "en": "Apa Fungsi Wind Vane?", "id": "Ukur Arah Mata Angin." },
    { "en": "Apa Itu Cut-in Speed Turbin Angin?", "id": "Kecepatan Angin Mulai Menghasilkan Listrik." },
    { "en": "Apa Itu Cut-out Speed Turbin Angin?", "id": "Kecepatan Angin Maksimum Pengereman." },
    { "en": "Apa Tipe Baterai Untuk PLTS Off-grid?", "id": "Deep Cycle Lead Acid Atau Lithium." },
    { "en": "Apa Itu Gel Baterai (Gel Battery)?", "id": "Elektrolit Berbentuk Gel Tahan Guncangan." },
    { "en": "Apa Itu AGM Battery?", "id": "Absorbed Glass Mat (Bebas Perawatan)." },
    { "en": "Apa Fungsi Inverter Pure Sine Wave?", "id": "Gelombang Sinus Murni Aman Peralatan." },
    { "en": "Apa Fungsi Inverter Modified Sine Wave?", "id": "Gelombang Kotak Modifikasi Murah." },
    { "en": "Apa Bahaya Inverter Modified Sine Wave?", "id": "Motor Panas Dan Audio Dengung." },
    { "en": "Apa Itu Konektor MC4?", "id": "Konektor Standar Kabel Panel Surya." },
    { "en": "Apa Rating IP Konektor MC4?", "id": "Minimal IP67 (Tahan Hujan)." },
    { "en": "Apa Itu Galvanic Isolation?", "id": "Pemisahan Listrik Antar Rangkaian." },
    { "en": "Apa Komponen Utama Isolasi Galvanis?", "id": "Trafo Atau Optocoupler." },
    { "en": "Apa Fungsi Shielding Kabel Audio?", "id": "Lindungi Dari Interferensi Sinyal Luar." },
    { "en": "Apa Itu Phantom Power 48V?", "id": "Daya Untuk Mikrofon Kondensor." },
    { "en": "Apa Konektor Standar Phantom Power?", "id": "XLR 3 Pin." },
    { "en": "Apa Perbedaan Mikrofon Dinamis Dan Kondensor?", "id": "Dinamis Kuat, Kondensor Sensitif." },
    { "en": "Apa Itu Impedansi Speaker 4 Ohm?", "id": "Beban Berat Arus Besar." },
    { "en": "Apa Itu Impedansi Speaker 8 Ohm?", "id": "Beban Ringan Arus Kecil." },
    { "en": "Apa Itu Bi-Amping Speaker?", "id": "Amplifier Terpisah Woofer Dan Tweeter." },
    { "en": "Apa Fungsi Equalizer Audio?", "id": "Atur Gain Frekuensi Tertentu." },
    { "en": "Apa Fungsi Compressor Audio?", "id": "Ratakan Dinamika Volume Suara." },
    { "en": "Apa Itu SPL (Sound Pressure Level)?", "id": "Ukuran Kekerasan Suara Desibel." },
    { "en": "Apa Fungsi DAC Audio Hi-Fi?", "id": "Ubah Digital Ke Analog Berkualitas." },
    { "en": "Apa Itu Sampling Rate 192kHz?", "id": "Resolusi Audio Sangat Tinggi." },
    { "en": "Apa Fungsi Kabel HDMI ARC?", "id": "Audio Return Channel (Balik Suara)." },
    { "en": "Apa Itu Kabel Fiber Optik Toslink?", "id": "Transmisi Audio Digital Cahaya." },
    { "en": "Apa Keunggulan Kabel Toslink?", "id": "Bebas Noise Ground Loop." },
    { "en": "Apa Itu Layar OLED?", "id": "Piksel Menyala Sendiri Tanpa Backlight." },
    { "en": "Apa Keunggulan Layar OLED?", "id": "Kontras Tak Hingga Hitam Pekat." },
    { "en": "Apa Itu Burn-in Layar OLED?", "id": "Gambar Hantu Permanen Akibat Statis." },
    { "en": "Apa Fungsi Refresh Rate 144Hz?", "id": "Gerakan Layar Sangat Halus." },
    { "en": "Apa Itu Resolusi 4K UHD?", "id": "3840 Kali 2160 Piksel." },
    { "en": "Apa Fungsi PWM Dimming LED?", "id": "Atur Kecerahan Dengan Kedipan Cepat." },
    { "en": "Apa Itu Analog Dimming?", "id": "Atur Kecerahan Dengan Turunkan Arus." },
    { "en": "Apa Masalah PWM Dimming Frekuensi Rendah?", "id": "Flicker (Kedipan) Terlihat Mata/Kamera." },
    { "en": "Apa Itu Stepper Motor Bipolar?", "id": "Empat Kabel Dua Kumparan." },
    { "en": "Apa Itu Stepper Motor Unipolar?", "id": "Lima Atau Enam Kabel Center Tap." },
    { "en": "Apa Driver Populer Stepper Bipolar?", "id": "A4988 Atau DRV8825." },
    { "en": "Apa Driver Populer Stepper Unipolar?", "id": "ULN2003." },
    { "en": "Apa Itu Microstepping 1/16?", "id": "Satu Langkah Dibagi 16 Bagian." },
    { "en": "Apa Keuntungan Microstepping?", "id": "Gerakan Halus Dan Minim Getaran." },
    { "en": "Apa Itu Stall Current Motor?", "id": "Arus Maksimal Saat Poros Ditahan." },
    { "en": "Apa Itu No-load Current?", "id": "Arus Saat Motor Berputar Bebas." },
    { "en": "Apa Fungsi Gearbox Planeter?", "id": "Torsi Besar Ukuran Kompak." },
    { "en": "Apa Fungsi Worm Gear?", "id": "Torsi Besar Dan Mengunci Sendiri." },
    { "en": "Apa Itu Backlash Pada Gear?", "id": "Celah Longgar Antar Gigi." },
    { "en": "Apa Fungsi Servo Metal Gear?", "id": "Tahan Beban Berat Dan Awet." },
    { "en": "Apa Itu Brushless DC Outrunner?", "id": "Bagian Luar Motor Yang Berputar." },
    { "en": "Apa Itu Brushless DC Inrunner?", "id": "Bagian Dalam Motor Yang Berputar." },
    { "en": "Apa Keunggulan Motor Outrunner?", "id": "Torsi Lebih Besar." },
    { "en": "Apa Keunggulan Motor Inrunner?", "id": "RPM Lebih Tinggi." },
    { "en": "Apa Konektor Baterai LiPo Drone?", "id": "XT60 Atau XT90." },
    { "en": "Apa Fungsi Balance Charger?", "id": "Cas Tiap Sel LiPo Merata." },
    { "en": "Apa Itu Mode Storage Baterai LiPo?", "id": "Tegangan Simpan 3.8 Volt Per Sel." },
    { "en": "Apa Bahaya Baterai LiPo Kembung?", "id": "Gas Hidrogen Mudah Terbakar." },
    { "en": "Apa Itu Puffy Capacitor?", "id": "Kapasitor Elektrolit Rusak Kembung." },
    { "en": "Apa Penyebab Kapasitor Kembung?", "id": "Panas Berlebih Atau Umur." },
    { "en": "Apa Fungsi Sekering Thermal (Thermal Fuse)?", "id": "Putus Saat Suhu Kritis." },
    { "en": "Dimana Letak Thermal Fuse Kipas Angin?", "id": "Menempel Pada Gulungan Dinamo." },
    { "en": "Apa Itu Kontak Cleaner?", "id": "Cairan Pembersih Oksidasi Saklar." },
    { "en": "Apa Fungsi Isopropyl Alcohol (IPA)?", "id": "Bersihkan PCB Dari Sisa Flux." },
    { "en": "Apa Kadar IPA Yang Baik Untuk PCB?", "id": "Minimal 90 Persen Atau 99 Persen." },
    { "en": "Apa Fungsi Tang Potong (Flush Cutter)?", "id": "Potong Kaki Komponen Rata PCB." },
    { "en": "Apa Fungsi Pinset (Tweezers) ESD?", "id": "Pegang Komponen SMD Anti Statis." },
    { "en": "Apa Itu Helping Hand Solder?", "id": "Alat Jepit PCB Dan Kaca Pembesar." },
    { "en": "Apa Fungsi Solder Station?", "id": "Solder Dengan Pengatur Suhu Presisi." },
    { "en": "Apa Fungsi Hot Air Rework Station?", "id": "Lepas Pasang Komponen SMD." },
    { "en": "Apa Itu Preheater PCB?", "id": "Pemanas Bawah Papan PCB." },
    { "en": "Apa Fungsi Multimeter Mode Kontinuitas?", "id": "Cek Kabel Putus (Bunyi Beep)." },
    { "en": "Apa Fungsi Multimeter Mode Diode?", "id": "Cek Kondisi LED Dan Transistor." },
    { "en": "Apa Itu hFE Pada Multimeter?", "id": "Penguatan Arus DC Transistor." },
    { "en": "Apa Itu NCV (Non Contact Voltage)?", "id": "Deteksi Kabel Bertegangan Tanpa Sentuh." },
    { "en": "Apa Fungsi Osciloscope Probe x10?", "id": "Tingkatkan Impedansi Input Jadi 10M." },
    { "en": "Apa Itu Bandwidth Osiloskop?", "id": "Batas Frekuensi Sinyal Akurat." },
    { "en": "Apa Itu Sample Rate Osiloskop?", "id": "Jumlah Sampel Data Per Detik." },
    { "en": "Apa Fungsi Trigger Osiloskop?", "id": "Stabilkan Tampilan Gelombang." },
    { "en": "Apa Mode Coupling AC Osiloskop?", "id": "Blokir Komponen DC Sinyal." },
    { "en": "Apa Mode Coupling DC Osiloskop?", "id": "Tampilkan Sinyal AC Dan DC." },
    { "en": "Apa Itu Lisajous Pattern?", "id": "Grafik X-Y Beda Fasa Frekuensi." },
    { "en": "Apa Bentuk Lisajous Fasa Sama?", "id": "Garis Lurus Miring Kanan." },
    { "en": "Apa Bentuk Lisajous Beda Fasa 90?", "id": "Lingkaran Sempurna." },
    { "en": "Apa Fungsi EMI Filter?", "id": "Saring Gangguan Elektromagnetik Jala-jala." },
    { "en": "Apa Komponen Utama EMI Filter?", "id": "Induktor Common Mode Dan Kapasitor." },
    { "en": "Apa Itu Ground Loop Isolator Audio?", "id": "Hilangkan Dengung Akibat Ground Ganda." },
    { "en": "Apa Fungsi Ferrite Bead Pada Kabel USB?", "id": "Redam Noise Frekuensi Tinggi." },
    { "en": "Apa Standar Warna Resistor 1k Ohm?", "id": "Cokelat Hitam Merah." },
    { "en": "Apa Standar Warna Resistor 10k Ohm?", "id": "Cokelat Hitam Oranye." },
    { "en": "Apa Warna Resistor 100 Ohm Toleransi 5%?", "id": "Cokelat Hitam Cokelat Emas." },
    { "en": "Apa Warna Resistor 330 Ohm Toleransi 5%?", "id": "Oranye Oranye Cokelat Emas." },
    { "en": "Apa Warna Resistor 220 Ohm Toleransi 5%?", "id": "Merah Merah Cokelat Emas." },
    { "en": "Apa Warna Resistor 1k Ohm Toleransi 5%?", "id": "Cokelat Hitam Merah Emas." },
    { "en": "Apa Warna Resistor 10k Ohm Toleransi 5%?", "id": "Cokelat Hitam Oranye Emas." },
    { "en": "Apa Warna Resistor 4k7 Ohm Toleransi 5%?", "id": "Kuning Ungu Merah Emas." },
    { "en": "Apa Nilai Resistor SMD Kode 101?", "id": "100 Ohm." },
    { "en": "Apa Nilai Resistor SMD Kode 102?", "id": "1 Kilo Ohm." },
    { "en": "Apa Nilai Resistor SMD Kode 103?", "id": "10 Kilo Ohm." },
    { "en": "Apa Nilai Resistor SMD Kode 472?", "id": "4.7 Kilo Ohm." },
    { "en": "Apa Nilai Resistor SMD Kode 220?", "id": "22 Ohm." },
    { "en": "Apa Nilai Resistor SMD Kode 0R0?", "id": "Nol Ohm (Jumper)." },
    { "en": "Apa Arti Kode Kapasitor Mylar 104?", "id": "100 Nano Farad." },
    { "en": "Apa Arti Kode Kapasitor Mylar 103?", "id": "10 Nano Farad." },
    { "en": "Apa Arti Kode Kapasitor Keramik 22?", "id": "22 Piko Farad." },
    { "en": "Apa Tanda Polaritas Negatif Elco?", "id": "Garis Strip Pada Body." },
    { "en": "Apa Kaki Panjang Pada LED Baru?", "id": "Anoda (Positif)." },
    { "en": "Apa Kaki Pendek Pada LED Baru?", "id": "Katoda (Negatif)." },
    { "en": "Apa Tegangan Kerja ESP32?", "id": "3.3 Volt." },
    { "en": "Apa Keunggulan ESP32 Dibanding ESP8266?", "id": "Dual Core Dan Bluetooth." },
    { "en": "Apa Fungsi Tombol BOOT Pada ESP32?", "id": "Masuk Mode Download Program." },
    { "en": "Apa Fungsi Pin EN Pada ESP32?", "id": "Reset Chip (Enable)." },
    { "en": "Apa Itu Kapasitif Touch GPIO ESP32?", "id": "Pin Sensor Sentuh Bawaan." },
    { "en": "Apa Fungsi Hall Effect Sensor ESP32?", "id": "Deteksi Medan Magnet Internal." },
    { "en": "Apa Tegangan Logika Input ESP32?", "id": "Maksimal 3.3 Volt." },
    { "en": "Apa Bahaya Input 5V Ke ESP32?", "id": "Merusak Pin GPIO." },
    { "en": "Apa Fungsi Logic Level Converter?", "id": "Penyesuai Tegangan Sinyal 5V-3.3V." },
    { "en": "Apa Tegangan Nominal Baterai 18650?", "id": "3.7 Volt." },
    { "en": "Apa Tegangan Penuh Baterai 18650?", "id": "4.2 Volt." },
    { "en": "Apa Tegangan Kosong Aman 18650?", "id": "Sekitar 3.0 Volt." },
    { "en": "Apa Itu Baterai 18650 Flat Top?", "id": "Kutub Positif Rata." },
    { "en": "Apa Itu Baterai 18650 Button Top?", "id": "Kutub Positif Menonjol." },
    { "en": "Apa Tegangan Baterai Kancing CR2032?", "id": "3 Volt." },
    { "en": "Apa Tegangan Baterai AA Alkaline?", "id": "1.5 Volt." },
    { "en": "Apa Tegangan Baterai AA NiMH Rechargeable?", "id": "1.2 Volt." },
    { "en": "Apa Arti Kapasitas mAh?", "id": "Milliampere Hour." },
    { "en": "Apa Itu Rangkaian Baterai 2S?", "id": "Dua Sel Seri (7.4V)." },
    { "en": "Apa Itu Rangkaian Baterai 2P?", "id": "Dua Sel Paralel (Kapasitas Double)." },
    { "en": "Apa Konektor USB Yang Bisa Dibalik?", "id": "USB Type-C." },
    { "en": "Apa Tegangan Standar USB Type-A?", "id": "5 Volt." },
    { "en": "Apa Kabel Data Pada USB 2.0?", "id": "D+ Dan D-." },
    { "en": "Apa Warna Kabel VCC USB?", "id": "Merah." },
    { "en": "Apa Warna Kabel Ground USB?", "id": "Hitam." },
    { "en": "Apa Warna Kabel Data Plus USB?", "id": "Hijau." },
    { "en": "Apa Warna Kabel Data Minus USB?", "id": "Putih." },
    { "en": "Apa Fungsi USB OTG (On The Go)?", "id": "HP Baca Flashdisk/Mouse." },
    { "en": "Apa Konektor Video Analog 15 Pin?", "id": "VGA (Video Graphics Array)." },
    { "en": "Apa Konektor Video Digital Tanpa Suara?", "id": "DVI (Digital Visual Interface)." },
    { "en": "Apa Konektor Video Digital Dengan Suara?", "id": "HDMI." },
    { "en": "Apa Konektor Audio 3.5mm TRS?", "id": "Stereo (Kiri Kanan Ground)." },
    { "en": "Apa Konektor Audio 3.5mm TRRS?", "id": "Stereo Plus Mic (Headset HP)." },
    { "en": "Apa Fungsi Router WiFi?", "id": "Hubungkan Jaringan Dan Bagikan Internet." },
    { "en": "Apa Fungsi Switch Hub?", "id": "Cabangkan Kabel LAN." },
    { "en": "Apa Beda Switch Dan Hub Jadul?", "id": "Switch Lebih Pintar Kelola Data." },
    { "en": "Apa Kabel LAN Straight?", "id": "Urutan Warna Ujung Sama." },
    { "en": "Apa Kabel LAN Cross?", "id": "Urutan Warna Ujung Ditukar." },
    { "en": "Kapan Pakai Kabel LAN Cross?", "id": "Hubungkan Komputer Ke Komputer." },
    { "en": "Apa Kecepatan WiFi 2.4GHz?", "id": "Lebih Lambat, Jangkauan Jauh." },
    { "en": "Apa Kecepatan WiFi 5GHz?", "id": "Sangat Cepat, Jangkauan Pendek." },
    { "en": "Apa Itu SSID WiFi?", "id": "Nama Jaringan WiFi." },
    { "en": "Apa Panjang Alamat IPv4?", "id": "32 Bit." },
    { "en": "Apa Panjang Alamat IPv6?", "id": "128 Bit." },
    { "en": "Apa Contoh Alamat IPv4 Loopback?", "id": "127.0.0.1." },
    { "en": "Apa Perintah Cek IP Di Windows?", "id": "ipconfig." },
    { "en": "Apa Perintah Cek Koneksi Jaringan?", "id": "ping." },
    { "en": "Apa Fungsi Sensor Suhu DS18B20?", "id": "Sensor Suhu Digital Tahan Air." },
    { "en": "Apa Protokol Komunikasi DS18B20?", "id": "One Wire." },
    { "en": "Apa Perlu Resistor Pada DS18B20?", "id": "Ya, Pull-up 4.7k Ohm." },
    { "en": "Apa Fungsi Sensor LM35?", "id": "Sensor Suhu Output Analog Linear." },
    { "en": "Apa Kenaikan Tegangan LM35 Per Derajat?", "id": "10 mV Per Celcius." },
    { "en": "Apa Fungsi Modul HX711?", "id": "Amplifier ADC Untuk Load Cell." },
    { "en": "Berapa Bit Resolusi HX711?", "id": "24 Bit." },
    { "en": "Apa Warna Kabel Eksitasi Load Cell?", "id": "Merah (+) Dan Hitam (-)." },
    { "en": "Apa Warna Kabel Sinyal Load Cell?", "id": "Hijau (+) Dan Putih (-)." },
    { "en": "Apa Fungsi Solid State Relay (SSR)?", "id": "Relay Tanpa Gerak Mekanis." },
    { "en": "Apa Kelebihan SSR Dibanding Relay Mekanik?", "id": "Switching Cepat, Awet, Hening." },
    { "en": "Apa Kekurangan SSR?", "id": "Panas Saat Arus Besar." },
    { "en": "Apa Itu Zero Cross SSR?", "id": "Nyala Saat Gelombang AC Nol." },
    { "en": "Apa Fungsi Random Cross SSR?", "id": "Nyala Seketika Sinyal Masuk." },
    { "en": "Apa Fungsi Dimmer AC PWM?", "id": "Atur Terang Lampu/Kecepatan Motor." },
    { "en": "Apa Komponen Utama Dimmer AC?", "id": "Triac Dan Diac." },
    { "en": "Apa Fungsi Snubber Pada Triac?", "id": "Lindungi Triac Dari Lonjakan Tegangan." },
    { "en": "Apa Itu Kabel Serabut NYAF?", "id": "Kabel Fleksibel Inti Tembaga Halus." },
    { "en": "Apa Kegunaan Kabel NYAF?", "id": "Wiring Panel Kontrol." },
    { "en": "Apa Itu Skun Kabel (Cable Lug)?", "id": "Terminal Ujung Kabel." },
    { "en": "Apa Fungsi Ferrule Kabel?", "id": "Rapikan Serabut Kabel Masuk Terminal." },
    { "en": "Apa Warna Ferrule Untuk 1.5mm?", "id": "Hitam (Standar DIN)." },
    { "en": "Apa Warna Ferrule Untuk 2.5mm?", "id": "Biru (Standar DIN)." },
    { "en": "Apa Itu Terminal Blok?", "id": "Penghubung Kabel Yang Rapi." },
    { "en": "Apa Itu DIN Rail?", "id": "Rel Logam Dudukan Komponen Panel." },
    { "en": "Apa Lebar Standar DIN Rail?", "id": "35 mm." },
    { "en": "Apa Fungsi Cable Gland?", "id": "Pengikat Kabel Masuk Box Panel." },
    { "en": "Apa Fungsi Spiral Wrapping Band?", "id": "Rapikan Bundel Kabel." },
    { "en": "Apa Itu Heat Shrink Tubing?", "id": "Selongsong Bakar Isolasi Sambungan." },
    { "en": "Apa Rasio Susut Heat Shrink Umum?", "id": "2 Banding 1." },
    { "en": "Apa Alat Pemanas Heat Shrink?", "id": "Heat Gun Atau Korek Api." },
    { "en": "Apa Bahaya Isolasi Kabel Terkelupas?", "id": "Sengatan Listrik Dan Korsleting." },
    { "en": "Apa Fungsi Tang Kombinasi?", "id": "Jepit, Potong, Dan Puntir." },
    { "en": "Apa Fungsi Tang Lancip (Long Nose)?", "id": "Jepit Benda Di Ruang Sempit." },
    { "en": "Apa Itu Efikasi Luminous?", "id": "Rasio Lumen Per Watt." },
    { "en": "Apa Satuan Intensitas Cahaya?", "id": "Candela." },
    { "en": "Apa Beda Lux Dan Lumen?", "id": "Lux Adalah Lumen Per Luas." },
    { "en": "Apa Itu Glare Pada Lampu?", "id": "Silau Yang Mengganggu Mata." },
    { "en": "Apa Itu Beam Angle Lampu?", "id": "Sudut Pancaran Cahaya." },
    { "en": "Apa Warna Cahaya 3000K?", "id": "Warm White (Kuning)." },
    { "en": "Apa Warna Cahaya 6500K?", "id": "Cool Day Light (Putih)." },
    { "en": "Apa Fungsi Driver Dimmable?", "id": "Bisa Diatur Terang Gelapnya." },
    { "en": "Apa Itu Lampu Halogen?", "id": "Lampu Pijar Gas Halogen." },
    { "en": "Apa Kelemahan Lampu Pijar?", "id": "Boros Energi Dan Panas." },
    { "en": "Apa Itu Holding Torque Stepper?", "id": "Torsi Saat Motor Diam." },
    { "en": "Apa Itu Detent Torque?", "id": "Torsi Putar Saat Tanpa Daya." },
    { "en": "Apa Fungsi Encoder Absolut?", "id": "Ingat Posisi Saat Mati." },
    { "en": "Apa Fungsi Encoder Inkremental?", "id": "Hitung Perubahan Posisi Saja." },
    { "en": "Apa Itu Servo Continuous Rotation?", "id": "Berputar 360 Derajat Terus Menerus." },
    { "en": "Apa Sinyal Kendali Servo RC?", "id": "PWM 50 Hertz." },
    { "en": "Apa Lebar Pulsa Posisi Tengah Servo?", "id": "1.5 Milidetik." },
    { "en": "Apa Itu Gear Ratio?", "id": "Perbandingan Gigi Input Output." },
    { "en": "Apa Efek Gear Ratio Tinggi?", "id": "Torsi Naik Kecepatan Turun." },
    { "en": "Apa Efek Gear Ratio Rendah?", "id": "Kecepatan Naik Torsi Turun." },
    { "en": "Apa Kepanjangan MQTT?", "id": "Message Queuing Telemetry Transport." },
    { "en": "Apa Itu Broker MQTT?", "id": "Server Pengatur Pesan MQTT." },
    { "en": "Apa Itu Topic MQTT?", "id": "Alamat Pengiriman Pesan." },
    { "en": "Apa Itu QoS 0 MQTT?", "id": "Kirim Sekali Tanpa Jaminan." },
    { "en": "Apa Itu QoS 1 MQTT?", "id": "Pasti Terkirim Minimal Sekali." },
    { "en": "Apa Itu QoS 2 MQTT?", "id": "Pasti Terkirim Tepat Sekali." },
    { "en": "Apa Itu Zigbee Coordinator?", "id": "Pusat Jaringan Zigbee." },
    { "en": "Apa Itu Zigbee Router?", "id": "Perluas Jangkauan Sinyal Zigbee." },
    { "en": "Apa Itu Zigbee End Device?", "id": "Perangkat Ujung Hemat Daya." },
    { "en": "Apa Topologi Jaringan Z-Wave?", "id": "Mesh Network." },
    { "en": "Apa Itu Solder Mask Dam?", "id": "Penyekat Antar Pad Solder." },
    { "en": "Apa Itu HASL Pada PCB?", "id": "Hot Air Solder Leveling." },
    { "en": "Apa Itu ENIG Pada PCB?", "id": "Lapisan Emas Tahan Oksidasi." },
    { "en": "Apa Fungsi Fiducial Mark?", "id": "Titik Referensi Mesin Pick-place." },
    { "en": "Apa Itu Mouse Bites PCB?", "id": "Lubang Kecil Pemisah Panel." },
    { "en": "Apa Itu V-Score PCB?", "id": "Garis Potong Panel PCB." },
    { "en": "Apa Itu Castellated Hole?", "id": "Lubang Solder Di Pinggir Modul." },
    { "en": "Apa Fungsi Flux No-clean?", "id": "Tidak Perlu Dicuci Setelah Solder." },
    { "en": "Apa Bahaya Solder Paste Expired?", "id": "Solder Ball Dan Cold Joint." },
    { "en": "Apa Itu Tombstoning Pada SMD?", "id": "Komponen Berdiri Saat Reflow." },
    { "en": "Apa Kategori Multimeter CAT III?", "id": "Instalasi Gedung Dan Panel." },
    { "en": "Apa Kategori Multimeter CAT IV?", "id": "Sumber Listrik Dan Outdoor." },
    { "en": "Apa Bahaya Pakai Meter CAT I?", "id": "Tidak Aman Untuk Listrik Jala-jala." },
    { "en": "Apa Fungsi Logic Probe?", "id": "Cek Status Logika High Low." },
    { "en": "Apa Fungsi Frequency Counter?", "id": "Hitung Frekuensi Sinyal Akurat." },
    { "en": "Apa Fungsi Signal Tracer?", "id": "Lacak Jalur Sinyal Audio." },
    { "en": "Apa Fungsi ESR Meter?", "id": "Cek Kesehatan Elco Tanpa Lepas." },
    { "en": "Apa Fungsi Transistor Tester?", "id": "Identifikasi Kaki Dan Jenis Transistor." },
    { "en": "Apa Itu True RMS Multimeter?", "id": "Akurat Ukur Gelombang Cacat." },
    { "en": "Apa Itu Counts Pada Multimeter?", "id": "Resolusi Tampilan Angka Digital." },
    { "en": "Apa Itu Speaker Sensitivity?", "id": "Keras Suara Per Satu Watt." },
    { "en": "Apa Satuan Speaker Sensitivity?", "id": "Desibel Pada Satu Meter." },
    { "en": "Apa Itu Total Harmonic Distortion (THD)?", "id": "Persentase Cacat Sinyal Audio." },
    { "en": "Apa Itu Signal To Noise Ratio (SNR)?", "id": "Perbandingan Suara Dan Desis." },
    { "en": "Apa Itu Audio Feedback (Looping)?", "id": "Suara Melengking Masuk Mic Lagi." },
    { "en": "Apa Fungsi Gain Staging?", "id": "Atur Level Sinyal Tiap Tahap." },
    { "en": "Apa Itu Headroom Audio?", "id": "Sisa Ruang Sebelum Distorsi." },
    { "en": "Apa Itu Clipping Audio?", "id": "Puncak Gelombang Terpotong Datar." },
    { "en": "Apa Itu White Noise Audio?", "id": "Suara Desis Semua Frekuensi." },
    { "en": "Apa Itu Pink Noise Audio?", "id": "Suara Untuk Kalibrasi Ruangan." },
    { "en": "Apa Itu Fuse HRC (High Rupturing Capacity)?", "id": "Sekering Tahan Arus Hubung Singkat." },
    { "en": "Apa Fungsi Arrester Tipe 1?", "id": "Proteksi Sambaran Petir Langsung." },
    { "en": "Apa Fungsi Arrester Tipe 2?", "id": "Proteksi Sambaran Petir Induksi." },
    { "en": "Apa Fungsi Isolator Tumpu (Pin Insulator)?", "id": "Sangga Kabel Di Tiang Lurus." },
    { "en": "Apa Fungsi Isolator Tarik (Strain Insulator)?", "id": "Tahan Tarikan Kabel Di Sudut." },
    { "en": "Apa Bahan Isolator Polimer?", "id": "Karet Silikon Ringan Dan Kuat." },
    { "en": "Apa Itu Corona Ring Isolator?", "id": "Ratakan Medan Listrik Cegah Korona." },
    { "en": "Apa Fungsi Vibration Damper Kabel?", "id": "Redam Getaran Akibat Angin." },
    { "en": "Apa Itu Spacer Kabel Transmisi?", "id": "Jaga Jarak Antar Sub-konduktor." },
    { "en": "Apa Fungsi Ground Wire Transmisi?", "id": "Lindungi Fasa Dari Sambaran Petir." },
    { "en": "Apa Itu Band Gap Energy?", "id": "Energi Loncat Ke Pita Konduksi." },
    { "en": "Apa Band Gap Silikon?", "id": "1.1 Elektron Volt." },
    { "en": "Apa Band Gap Germanium?", "id": "0.66 Elektron Volt." },
    { "en": "Apa Itu Avalanche Breakdown?", "id": "Dadal Tegangan Tinggi Arus Besar." },
    { "en": "Apa Itu Zener Breakdown?", "id": "Dadal Tegangan Rendah Terkontrol. " },
    { "en": "Apa Itu Transistor Darlington?", "id": "Dua Transistor Gain Berlipat." },
    { "en": "Apa Fungsi Transistor IGBT?", "id": "Switching Cepat Tegangan Tinggi." },
    { "en": "Apa Fungsi Thyristor (SCR)?", "id": "Saklar Terkendali Arus Searah." },
    { "en": "Apa Fungsi Diac?", "id": "Pemicu Gerbang Triac." },
    { "en": "Apa Fungsi Quadrac?", "id": "Triac Dan Diac Terintegrasi." },
    { "en": "Apa Itu Konektor DB9?", "id": "Konektor Serial RS-232 Standar." },
    { "en": "Apa Itu Konektor SATA?", "id": "Kabel Data Harddisk Komputer." },
    { "en": "Apa Itu Konektor Molex?", "id": "Konektor Daya Komputer Lama." },
    { "en": "Apa Itu Konektor PCIe 6 Pin?", "id": "Daya Tambahan Kartu Grafis." },
    { "en": "Apa Itu Slot M.2 NVMe?", "id": "Konektor SSD Kecepatan Tinggi." },
    { "en": "Apa Itu Header USB 3.0?", "id": "Konektor Biru 19 Pin Motherboard." },
    { "en": "Apa Itu Jumper Clear CMOS?", "id": "Reset Pengaturan BIOS." },
    { "en": "Apa Fungsi Konektor Fan 4 Pin?", "id": "Kontrol Kecepatan PWM Kipas." },
    { "en": "Apa Fungsi Konektor Fan 3 Pin?", "id": "Deteksi Kecepatan Tanpa PWM." },
    { "en": "Apa Itu Konektor ATX 24 Pin?", "id": "Daya Utama Motherboard Komputer." },
    { "en": "Apa Itu Kabel Ties (Zip Tie)?", "id": "Pengikat Kabel Plastik Bergerigi." },
    { "en": "Apa Itu Duct Tape?", "id": "Selotip Kain Kuat Serbaguna." },
    { "en": "Apa Itu Electrical Tape (Isolasi)?", "id": "Selotip Vinyl Tahan Listrik." },
    { "en": "Apa Warna Isolasi Listrik Standar?", "id": "Hitam." },
    { "en": "Apa Fungsi Obeng Test Pen?", "id": "Deteksi Fasa Listrik Kontak." },
    { "en": "Apa Bahaya Test Pen Rusak?", "id": "Lampu Mati Padahal Ada Listrik." },
    { "en": "Apa Itu Obeng Torsi (Torque Screwdriver)?", "id": "Kencangkan Baut Sesuai Standar." },
    { "en": "Apa Fungsi Tang Crimping RJ45?", "id": "Pasang Konektor Kabel LAN." },
    { "en": "Apa Fungsi Tang Skun Hidrolik?", "id": "Press Skun Kabel Besar." },
    { "en": "Apa Fungsi Tang Ampere DC?", "id": "Ukur Arus DC Tanpa Putus." },
    { "en": "Apa Fungsi Pin AREF Pada Arduino?", "id": "Referensi Tegangan Eksternal ADC." },
    { "en": "Apa Tegangan Referensi Default ADC Arduino?", "id": "5 Volt." },
    { "en": "Apa Fungsi Watchdog Timer (WDT)?", "id": "Reset Otomatis Jika Sistem Hang." },
    { "en": "Apa Itu Brown-out Detector (BOD)?", "id": "Reset Jika Tegangan Suplai Drop." },
    { "en": "Apa Fungsi ICSP Header?", "id": "Jalur Pemrograman Langsung Ke Chip." },
    { "en": "Apa Kepanjangan ICSP?", "id": "In Circuit Serial Programming." },
    { "en": "Apa Fungsi Library Wire.h?", "id": "Untuk Komunikasi Protokol I2C." },
    { "en": "Apa Fungsi Library SPI.h?", "id": "Untuk Komunikasi Protokol SPI." },
    { "en": "Apa Fungsi Library Servo.h?", "id": "Untuk Mengontrol Motor Servo." },
    { "en": "Apa Resolusi PWM Arduino Uno?", "id": "8 Bit (Nilai 0-255)." },
    { "en": "Apa Resolusi PWM ESP32?", "id": "Bisa Diatur Hingga 16 Bit." },
    { "en": "Apa Keunggulan ESP32 Cam?", "id": "Punya Modul Kamera Dan WiFi." },
    { "en": "Apa Fungsi Pin GPIO0 Pada ESP8266?", "id": "Mode Flash (Low) Atau Boot (High)." },
    { "en": "Apa Itu Logic Level Shifter 4 Channel?", "id": "Ubah Tegangan 4 Jalur Sinyal." },
    { "en": "Apa Fungsi Step-down Buck Converter DC-DC?", "id": "Turunkan Tegangan Efisiensi Tinggi." },
    { "en": "Apa Bedanya LDO Dan Buck Converter?", "id": "LDO Buang Panas, Buck Efisien." },
    { "en": "Apa Itu Quiescent Current?", "id": "Arus Konsumsi Saat Tanpa Beban." },
    { "en": "Apa Fungsi Sensor Gyroscope MPU6050?", "id": "Deteksi Sudut Miring Dan Rotasi." },
    { "en": "Apa Protokol Komunikasi MPU6050?", "id": "I2C." },
    { "en": "Apa Fungsi Sensor Barometer BMP280?", "id": "Ukur Tekanan Udara Dan Ketinggian." },
    { "en": "Apa Fungsi Sensor Magnetometer HMC5883L?", "id": "Kompas Digital (Arah Mata Angin)." },
    { "en": "Apa Fungsi Sensor Arus ACS712?", "id": "Ukur Arus AC Atau DC." },
    { "en": "Apa Prinsip Kerja Sensor ACS712?", "id": "Efek Hall (Medan Magnet Arus)." },
    { "en": "Apa Kelemahan Sensor ACS712?", "id": "Noise Tinggi Di Arus Kecil." },
    { "en": "Apa Pengganti ACS712 Yang Lebih Baik?", "id": "Modul INA219 (Sunt Resistor)." },
    { "en": "Apa Fungsi Sensor Tegangan DC (Voltage Sensor)?", "id": "Pembagi Tegangan Resistif Sederhana." },
    { "en": "Apa Rasio Pembagi Tegangan Modul Standar?", "id": "1 Banding 5." },
    { "en": "Apa Fungsi Sensor Aliran Air (Flow Sensor)?", "id": "Hitung Debit Air Lewat Pipa." },
    { "en": "Apa Output Dari Water Flow Sensor?", "id": "Sinyal Pulsa Gelombang Kotak." },
    { "en": "Apa Fungsi Sensor Getar (Vibration Sensor)?", "id": "Deteksi Guncangan Atau Ketukan." },
    { "en": "Apa Tipe Saklar Dalam Sensor Getar SW-420?", "id": "Pegas Logam Dan Kontak." },
    { "en": "Apa Fungsi Sensor Suhu Inframerah MLX90614?", "id": "Ukur Suhu Tanpa Sentuh (Non-contact)." },
    { "en": "Apa Fungsi Sensor Sidik Jari (Fingerprint)?", "id": "Biometrik Keamanan Akses Pintu." },
    { "en": "Apa Fungsi Sensor Detak Jantung Pulse Sensor?", "id": "Deteksi Denyut Nadi Di Jari." },
    { "en": "Apa Itu Load Cell Tipe S?", "id": "Sensor Berat Bentuk Huruf S." },
    { "en": "Apa Fungsi Kacamata Safety (Safety Glasses)?", "id": "Lindungi Mata Dari Percikan/Debu." },
    { "en": "Apa Fungsi Helm Safety (Safety Helmet)?", "id": "Lindungi Kepala Dari Benturan." },
    { "en": "Apa Arti Helm Safety Warna Kuning?", "id": "Pekerja Umum Atau Operator." },
    { "en": "Apa Arti Helm Safety Warna Putih?", "id": "Insinyur, Manajer, Atau Pengawas." },
    { "en": "Apa Arti Helm Safety Warna Merah?", "id": "Safety Officer (K3)." },
    { "en": "Apa Arti Helm Safety Warna Biru?", "id": "Teknisi Listrik Atau Kontraktor." },
    { "en": "Apa Fungsi Sepatu Safety (Safety Shoes)?", "id": "Lindungi Kaki Dan Isolasi Listrik." },
    { "en": "Apa Fungsi Sarung Tangan Isolasi 20kV?", "id": "Kerja Bertegangan Menengah (PDKB)." },
    { "en": "Apa Fungsi Full Body Harness?", "id": "Pelindung Jatuh Dari Ketinggian." },
    { "en": "Apa Itu Lanyard Pada Harness?", "id": "Tali Pengait Ke Struktur." },
    { "en": "Apa Fungsi Ear Plug/Muff?", "id": "Lindungi Telinga Dari Kebisingan." },
    { "en": "Apa Itu APAR Jenis CO2?", "id": "Pemadam Kebakaran Peralatan Listrik." },
    { "en": "Mengapa Air Dilarang Untuk Api Listrik?", "id": "Air Menghantarkan Arus Listrik." },
    { "en": "Apa Itu Kelas Kebakaran C (Eropa/Indo)?", "id": "Kebakaran Peralatan Listrik/Gas." },
    { "en": "Apa Fungsi Tespen Bunyi (Non-contact)?", "id": "Deteksi Kabel Putus/Bertegangan Aman." },
    { "en": "Apa Itu Earth Tester Digital?", "id": "Ukur Tahanan Tanah Otomatis." },
    { "en": "Apa Metode Pengukuran Tahanan Tanah?", "id": "Metode Tiga Paku (Fall Of Potential)." },
    { "en": "Apa Jarak Antar Paku Earth Tester?", "id": "Biasanya 5 Hingga 10 Meter." },
    { "en": "Apa Fungsi Phase Sequence Indicator?", "id": "Cek Urutan Fasa R-S-T." },
    { "en": "Apa Akibat Urutan Fasa Terbalik?", "id": "Motor Putar Terbalik." },
    { "en": "Apa Fungsi Tang Press Hidrolik?", "id": "Krimping Skun Kabel Besar." },
    { "en": "Apa Fungsi Tracker Kabel (Tone Generator)?", "id": "Cari Ujung Kabel Di Dinding." },
    { "en": "Apa Fungsi Bor Impact (Impact Drill)?", "id": "Lubangi Dinding Beton." },
    { "en": "Apa Fungsi Gerinda Tangan?", "id": "Potong Besi Atau Haluskan Las." },
    { "en": "Apa Piringan Potong Gerinda Standar?", "id": "Cutting Wheel 4 Inchi." },
    { "en": "Apa Fungsi Mata Bor SDS Plus?", "id": "Mata Bor Beton Pengunci Khusus." },
    { "en": "Apa Fungsi Mata Bor HSS?", "id": "High Speed Steel (Bor Besi)." },
    { "en": "Apa Fungsi Mata Bor Kayu Auger?", "id": "Bor Kayu Dalam Dan Cepat." },
    { "en": "Apa Fungsi Hole Saw?", "id": "Buat Lubang Besar Di Panel." },
    { "en": "Apa Fungsi Kunci Torsi (Torque Wrench)?", "id": "Kencangkan Baut Sesuai Newton Meter." },
    { "en": "Apa Fungsi Kunci Inggris (Adjustable Wrench)?", "id": "Kunci Pas Ukuran Variabel." },
    { "en": "Apa Fungsi Kunci L (Hex Key)?", "id": "Buka Baut Kepala Segi Enam." },
    { "en": "Apa Fungsi Obeng Ketok (Impact Driver)?", "id": "Buka Baut Keras Dengan Pukulan." },
    { "en": "Apa Fungsi Conduit Bender?", "id": "Tekuk Pipa Konduit Listrik." },
    { "en": "Apa Itu Pipa Conduit PVC?", "id": "Pelindung Kabel Instalasi Gedung." },
    { "en": "Apa Itu Pipa Conduit Galvanis?", "id": "Pelindung Kabel Tahan Benturan/Panas." },
    { "en": "Apa Fungsi T-Dus (Junction Box)?", "id": "Kotak Percabangan Kabel." },
    { "en": "Apa Fungsi Inbow Dus?", "id": "Kotak Saklar Tanam Dinding." },
    { "en": "Apa Fungsi Outbow Dus?", "id": "Kotak Saklar Tempel Dinding." },
    { "en": "Apa Fungsi Klem Kabel (Cable Clip)?", "id": "Paku Kabel Ke Dinding." },
    { "en": "Apa Fungsi Fisher (Wall Plug)?", "id": "Jangkar Sekrup Di Dinding." },
    { "en": "Apa Fungsi Dinabolt (Anchor Bolt)?", "id": "Baut Tanam Beban Berat Beton." },
    { "en": "Apa Itu Kabel Tray?", "id": "Rak Penyangga Kabel Jalur Utama." },
    { "en": "Apa Itu Kabel Ladder?", "id": "Tangga Kabel Untuk Kabel Besar." },
    { "en": "Apa Fungsi Busbar Support?", "id": "Isolator Penyangga Busbar Panel." },
    { "en": "Apa Warna Busbar Fasa R?", "id": "Merah." },
    { "en": "Apa Warna Busbar Fasa S?", "id": "Kuning." },
    { "en": "Apa Warna Busbar Fasa T?", "id": "Hitam." },
    { "en": "Apa Warna Busbar Netral?", "id": "Biru." },
    { "en": "Apa Warna Busbar Ground?", "id": "Kuning Hijau." },
    { "en": "Apa Fungsi Pilot Lamp Panel?", "id": "Indikator Fasa Ada Tegangan." },
    { "en": "Apa Fungsi Ampere Meter Analog?", "id": "Jarum Tunjuk Besar Arus." },
    { "en": "Apa Fungsi Selector Switch Voltmeter?", "id": "Pilih Fasa Yang Diukur." },
    { "en": "Apa Fungsi Push Button NO?", "id": "Tombol Start (Biasanya Hijau)." },
    { "en": "Apa Fungsi Push Button NC?", "id": "Tombol Stop (Biasanya Merah)." },
    { "en": "Apa Fungsi Emergency Stop Jamur?", "id": "Tombol Darurat Besar Mengunci." },
    { "en": "Apa Fungsi Relay Timer (TDR)?", "id": "Saklar Tunda Waktu Analog/Digital." },
    { "en": "Apa Fungsi Floatless Level Switch (WLC)?", "id": "Kontrol Pompa Air Otomatis." },
    { "en": "Apa Elektrolit Sensor WLC?", "id": "Air Itu Sendiri (Konduktif)." },
    { "en": "Apa Bahaya Elektroda WLC Kotor?", "id": "Pompa Tidak Mau Mati/Hidup." },
    { "en": "Apa Fungsi Kapasitor Starting Pompa?", "id": "Bantu Putaran Awal Motor 1 Fasa." },
    { "en": "Apa Fungsi Kapasitor Running Pompa?", "id": "Perhalus Putaran Dan Torsi." },
    { "en": "Apa Ciri Kapasitor Pompa Rusak?", "id": "Motor Mendengung Tidak Berputar." },
    { "en": "Apa Fungsi Mechanical Seal Pompa?", "id": "Cegah Air Masuk Ke Dinamo." },
    { "en": "Apa Fungsi ATS (Automatic Transfer Switch)?", "id": "Pindah Sumber Listrik PLN Genset." },
    { "en": "Apa Fungsi AMF (Automatic Main Failure)?", "id": "Start Genset Otomatis Saat PLN Mati." },
    { "en": "Apa Itu COS (Change Over Switch)?", "id": "Saklar Pindah Sumber Secara Manual." },
    { "en": "Apa Fungsi PDU (Power Distribution Unit)?", "id": "Distribusi Listrik Rak Server." },
    { "en": "Apa Itu Smart PDU?", "id": "PDU Dengan Fitur Monitoring Jarak Jauh." },
    { "en": "Apa Fungsi Raised Floor Data Center?", "id": "Ruang Kabel Dan Sirkulasi Udara Bawah." },
    { "en": "Apa Itu PAC (Precision Air Conditioning)?", "id": "AC Presisi Suhu Dan Kelembapan." },
    { "en": "Apa Perbedaan PAC Dan AC Biasa?", "id": "PAC Non-stop 24 Jam Presisi Tinggi." },
    { "en": "Apa Itu Hot Aisle Data Center?", "id": "Lorong Udara Panas Buangan Server." },
    { "en": "Apa Itu Cold Aisle Data Center?", "id": "Lorong Udara Dingin Masuk Server." },
    { "en": "Apa Itu Tier 1 Data Center?", "id": "Tanpa Redundansi (Single Path)." },
    { "en": "Apa Itu Tier 4 Data Center?", "id": "Toleransi Kesalahan Penuh (Fault Tolerant)." },
    { "en": "Apa Fungsi Thermostat Digital HVAC?", "id": "Kontrol Suhu Otomatis Presisi." },
    { "en": "Apa Itu Kompresor Inverter?", "id": "Motor Kecepatan Variabel Hemat Energi." },
    { "en": "Apa Fungsi Kapasitor Fan Outdoor?", "id": "Starting Motor Kipas Unit Luar." },
    { "en": "Apa Itu Overload Protector Kompresor?", "id": "Putus Arus Saat Panas Berlebih." },
    { "en": "Apa Fungsi Magnetic Clutch AC Mobil?", "id": "Hubungkan Putaran Mesin Ke Kompresor." },
    { "en": "Apa Itu Freon (Refrigerant)?", "id": "Fluida Pemindah Panas Sistem Pendingin." },
    { "en": "Apa Jenis Freon Ramah Lingkungan?", "id": "R32 Dan R410A." },
    { "en": "Apa Bahaya Freon R22?", "id": "Merusak Lapisan Ozon." },
    { "en": "Apa Fungsi Vacuum Pump AC?", "id": "Kuras Udara Dan Uap Air Pipa." },
    { "en": "Apa Fungsi Manifold Gauge?", "id": "Ukur Tekanan Freon High Low." },
    { "en": "Apa Itu Konektor Speakon?", "id": "Konektor Speaker Audio Profesional." },
    { "en": "Apa Itu Konektor Akai (TS/TRS)?", "id": "Jack Audio 6.5mm Instrumen." },
    { "en": "Apa Perbedaan Jack TS Dan TRS?", "id": "TS Mono, TRS Stereo/Balanced." },
    { "en": "Apa Fungsi DI Box (Direct Injection)?", "id": "Ubah Impedansi Tinggi Ke Rendah." },
    { "en": "Apa Itu Konektor BNC SDI?", "id": "Kabel Video Digital Profesional." },
    { "en": "Apa Jarak Maksimal Kabel HDMI Standar?", "id": "Sekitar 10 Hingga 15 Meter." },
    { "en": "Apa Solusi HDMI Jarak Jauh?", "id": "Gunakan HDMI Extender Over LAN." },
    { "en": "Apa Fungsi Crystal Oscillator 32.768 kHz?", "id": "Sumber Detak Jam RTC." },
    { "en": "Apa Beda Crystal Dan Resonator Keramik?", "id": "Crystal Lebih Akurat Dan Stabil." },
    { "en": "Apa Fungsi Fuse Resistor?", "id": "Resistor Berfungsi Sebagai Sekering." },
    { "en": "Apa Nilai Umum Fuse Resistor?", "id": "Di Bawah 10 Ohm." },
    { "en": "Apa Itu NTC Thermistor Power Supply?", "id": "Tahan Arus Lonjakan Awal." },
    { "en": "Apa Fungsi Opto-triac?", "id": "Isolasi Pemicu Triac Tegangan Tinggi." },
    { "en": "Apa Tipe Opto-triac Populer?", "id": "MOC3021 Atau MOC3041." },
    { "en": "Apa Bedanya MOC3021 Dan MOC3041?", "id": "MOC3041 Ada Zero Cross Detector." },
    { "en": "Apa Fungsi Transistor Darlington TIP122?", "id": "Switching Arus Besar Gain Tinggi." },
    { "en": "Apa Fungsi Transistor 2N2222?", "id": "Switching Sinyal Kecil NPN Umum." },
    { "en": "Apa Fungsi Transistor 2N3055?", "id": "Power Transistor Jadul Kaleng Jengkol." },
    { "en": "Apa Fungsi IC Regulator 78xx?", "id": "Regulator Tegangan Positif Tetap." },
    { "en": "Apa Fungsi IC Regulator 79xx?", "id": "Regulator Tegangan Negatif Tetap." },
    { "en": "Apa Itu Low Dropout Regulator (LDO)?", "id": "Regulator Bekerja Beda Tegangan Kecil." },
    { "en": "Apa Contoh IC LDO 3.3V?", "id": "AMS1117-3.3." },
    { "en": "Apa Fungsi Dioda Bridge Kipas?", "id": "Penyearah Gelombang Penuh 4 Kaki." },
    { "en": "Apa Fungsi Kapasitor Snubber Kipas?", "id": "Redam Percikan Api Saklar Kipas." },
    { "en": "Apa Itu Motor Sinkron Kipas Angin?", "id": "Motor Penggerak Geleng Kiri Kanan." },
    { "en": "Apa Kecepatan Putar Motor Sinkron Swing?", "id": "Sangat Lambat (5-6 RPM)." },
    { "en": "Apa Fungsi Thermostat Rice Cooker?", "id": "Pindah Mode Cook Ke Warm." },
    { "en": "Apa Prinsip Kerja Thermostat Rice Cooker?", "id": "Magnet Lepas Saat Suhu Curie." },
    { "en": "Apa Fungsi Thermal Fuse Rice Cooker?", "id": "Putus Total Saat Overheat." },
    { "en": "Apa Elemen Pemanas Rice Cooker?", "id": "Elemen Cast Heater Bawah." },
    { "en": "Apa Elemen Pemanas Samping Rice Cooker?", "id": "Menjaga Nasi Tetap Hangat." },
    { "en": "Apa Itu Deadband Dalam Kontrol?", "id": "Rentang Dimana Output Tidak Berubah." },
    { "en": "Apa Itu Hysteresis Loop?", "id": "Keterlambatan Respon Saat Pembalikan." },
    { "en": "Apa Fungsi Limit Switch Pintu Panel?", "id": "Nyalakan Lampu Saat Pintu Buka." },
    { "en": "Apa Itu E-Stop Reset Twist?", "id": "Putar Tombol Untuk Reset." },
    { "en": "Apa Itu Pilot Lamp LED?", "id": "Lampu Indikator Panel Hemat Daya." },
    { "en": "Apa Tegangan Pilot Lamp Umum?", "id": "220V AC." },
    { "en": "Apa Fungsi Annunciator Panel?", "id": "Papan Alarm Indikator Kesalahan." },
    { "en": "Apa Itu Horn Atau Sirine Panel?", "id": "Alarm Suara Saat Gangguan." },
    { "en": "Apa Fungsi Kabel Screened (LiYCY)?", "id": "Kabel Data Tahan Interferensi EMI." },
    { "en": "Apa Itu Konektor Fiber SC?", "id": "Subscriber Connector (Kotak Besar)." },
    { "en": "Apa Itu Konektor Fiber LC?", "id": "Lucent Connector (Kotak Kecil)." },
    { "en": "Apa Itu Konektor Fiber ST?", "id": "Straight Tip (Bulat Kunci Putar)." },
    { "en": "Apa Itu Konektor Fiber FC?", "id": "Ferrule Connector (Bulat Ulir)." },
    { "en": "Apa Warna Kabel Fiber Single Mode?", "id": "Kuning." },
    { "en": "Apa Warna Kabel Fiber Multi Mode?", "id": "Oranye Atau Aqua." },
    { "en": "Apa Alat Sambung Kabel Fiber?", "id": "Fusion Splicer." },
    { "en": "Apa Alat Potong Kabel Fiber?", "id": "Fiber Cleaver." },
    { "en": "Apa Fungsi Optical Power Meter (OPM)?", "id": "Ukur Kekuatan Cahaya Fiber." },
    { "en": "Apa Fungsi Visual Fault Locator (VFL)?", "id": "Senter Laser Merah Cek Putus." },
    { "en": "Apa Itu Media Converter (HTB)?", "id": "Ubah Sinyal LAN Ke Fiber." },
    { "en": "Apa Jarak Fiber Single Mode?", "id": "Bisa Puluhan Kilometer." },
    { "en": "Apa Jarak Fiber Multi Mode?", "id": "Biasanya Di Bawah 500 Meter." },
    { "en": "Apa Itu SFP Module?", "id": "Modul Transceiver Fiber Untuk Switch." },
    { "en": "Apa Itu Rackmount Server?", "id": "Server Tipis Masuk Rak 19 Inci." },
    { "en": "Apa Satuan Tinggi Rak Server?", "id": "Unit (U), 1U = 1.75 Inci." },
    { "en": "Apa Fungsi KVM Switch?", "id": "Satu Keyboard Monitor Banyak PC." },
    { "en": "Apa Fungsi Thin Client?", "id": "Komputer Kecil Gantung Server." },
    { "en": "Apa Itu NAS (Network Attached Storage)?", "id": "Penyimpanan Data Terhubung Jaringan." },
    { "en": "Apa Itu RAID 1 Harddisk?", "id": "Mirroring (Data Sama Dua Disk)." },
    { "en": "Apa Itu RAID 0 Harddisk?", "id": "Striping (Kecepatan Tinggi Tanpa Aman)." },
    { "en": "Apa Fungsi UPS Line Interactive?", "id": "Ada AVR Stabilkan Tegangan." },
    { "en": "Apa Fungsi Baterai CMOS PC?", "id": "Simpan Jam Dan Setting BIOS." },
    { "en": "Apa Tipe Baterai CMOS Umum?", "id": "CR2032." },
    { "en": "Apa Indikasi Baterai CMOS Habis?", "id": "Jam Komputer Selalu Reset." },
    { "en": "Apa Fungsi Thermal Pad?", "id": "Pengganti Pasta Pada Chip Memori." },
    { "en": "Apa Itu Fan Case PWM?", "id": "Kipas Casing 4 Pin Otomatis." },
    { "en": "Apa Arah Angin Kipas Komputer?", "id": "Ke Arah Rangka Palang." },
    { "en": "Apa Fungsi Dust Filter PC?", "id": "Cegah Debu Masuk Casing." },
    { "en": "Apa Itu Cable Management PC?", "id": "Rapikan Kabel Agar Aliran Udara Bagus." },
    { "en": "Apa Fungsi Motherboard Standoff?", "id": "Baut Penyangga Cegah Korsleting Casing." },
    { "en": "Apa Itu Front Panel Header?", "id": "Pin Tombol Power Reset LED." },
    { "en": "Apa Itu USB Header 2.0?", "id": "Konektor 9 Pin Di Motherboard." },
    { "en": "Apa Itu HD Audio Header?", "id": "Konektor Audio Depan Casing." },
    { "en": "Apa Fungsi TPM Module?", "id": "Chip Keamanan Kripsi Hardware." },
    { "en": "Apa Fungsi Slot RAM DIMM?", "id": "Slot Memori Untuk Desktop." },
    { "en": "Apa Fungsi Slot RAM SO-DIMM?", "id": "Slot Memori Untuk Laptop." },
    { "en": "Apa Warna Kabel UTP Pin 1 Standar T568B?", "id": "Putih Oranye." },
    { "en": "Apa Warna Kabel UTP Pin 2 Standar T568B?", "id": "Oranye." },
    { "en": "Apa Itu Konektor RJ11?", "id": "Konektor Kabel Telepon Rumah." },
    { "en": "Apa Beda RJ45 Dan RJ11?", "id": "RJ45 8 Pin, RJ11 4 Pin." },
    { "en": "Apa Fungsi Tang Crimping Ferrule?", "id": "Press Selongsong Ujung Kabel Serabut." },
    { "en": "Apa Itu Mata Solder Tipe I?", "id": "Ujung Runcing Sangat Tajam." },
    { "en": "Apa Itu Mata Solder Tipe K?", "id": "Ujung Bentuk Pisau." },
    { "en": "Apa Itu Mata Solder Tipe B?", "id": "Ujung Bentuk Kerucut Tumpul." },
    { "en": "Apa Fungsi Flux Paste?", "id": "Bantu Alirkan Timah Cair." },
    { "en": "Apa Bahaya Menghirup Asap Solder?", "id": "Gangguan Pernapasan Akibat Timbal/Rosin." },
    { "en": "Apa Itu Solder Sucker Pump?", "id": "Pompa Sedot Timah Manual." },
    { "en": "Apa Itu Solder Wick (Pita Tembaga)?", "id": "Pita Tembaga Penyerap Timah." },
    { "en": "Apa Suhu Leleh Timah 63/37?", "id": "183 Derajat Celcius (Eutectic)." },
    { "en": "Apa Itu Timah Eutectic?", "id": "Meleleh Dan Membeku Seketika." },
    { "en": "Apa Keunggulan Timah Eutectic?", "id": "Mencegah Cold Joint." },
    { "en": "Apa Itu Konektor XT60?", "id": "Konektor Baterai Arus Tinggi (60A)." },
    { "en": "Apa Itu Konektor Deans (T-Plug)?", "id": "Konektor Baterai RC Jadul." },
    { "en": "Apa Itu Konektor JST-XH?", "id": "Konektor Balance Charger LiPo." },
    { "en": "Apa Itu Konektor JST-PH?", "id": "Konektor Baterai Kecil 2.0mm." },
    { "en": "Apa Tegangan Nominal USB PD (Power Delivery)?", "id": "5, 9, 15, 20 Volt." },
    { "en": "Apa Daya Maksimum USB PD 3.1?", "id": "240 Watt." },
    { "en": "Apa Itu Protokol QC (Quick Charge)?", "id": "Standar Charging Cepat Qualcomm." },
    { "en": "Apa Itu Wireless Charging Qi?", "id": "Standar Pengisian Daya Induksi Magnetik." },
    { "en": "Apa Efisiensi Wireless Charging?", "id": "Lebih Rendah Dari Kabel." },
    { "en": "Apa Itu NFC Tag?", "id": "Chip Pasif Penyimpan Data Kecil." },
    { "en": "Apa Fungsi RFID Reader 125kHz?", "id": "Baca Kartu Akses Jarak Dekat." },
    { "en": "Apa Beda RFID 125kHz Dan 13.56MHz?", "id": "13.56MHz Bisa Baca Tulis Data." },
    { "en": "Apa Itu MIFARE Card?", "id": "Kartu Pintar Frekuensi 13.56 MHz." },
    { "en": "Apa Itu e-KTP Chip?", "id": "Menggunakan Teknologi RFID 13.56 MHz." },
    { "en": "Apa Fungsi Hall Sensor Pada Motor Listrik?", "id": "Deteksi Posisi Rotor Untuk Komutasi." },
    { "en": "Apa Itu Encoder Motor Optik?", "id": "Piringan Berlubang Dan Optocoupler." },
    { "en": "Apa Itu Encoder Motor Magnetik?", "id": "Magnet Berputar Dan Sensor Hall." },
    { "en": "Apa Keunggulan Encoder Magnetik?", "id": "Tahan Debu Dan Kotoran." },
    { "en": "Apa Itu Motor Servo Digital?", "id": "Kontrol Posisi Lebih Presisi." },
    { "en": "Apa Itu Motor Servo Analog?", "id": "Kontrol Posisi Standar PWM." },
    { "en": "Apa Itu Deadband Servo?", "id": "Toleransi Error Posisi Diam." },
    { "en": "Apa Itu Stall Torque Servo?", "id": "Kekuatan Tahan Maksimal Poros." },
    { "en": "Apa Tegangan Kerja Motor DC Mainan (Tamiya)?", "id": "3 Volt Hingga 6 Volt." },
    { "en": "Apa Itu Dinamo Tamiya (Mabuchi Motor)?", "id": "Motor DC Brushed Kecil." },
    { "en": "Apa Fungsi Kapasitor Di Dinamo Tamiya?", "id": "Redam Noise Sikat Karbon." },
    { "en": "Apa Itu Brushless Gimbal Motor?", "id": "Motor BLDC Putaran Halus Kamera." },
    { "en": "Apa Fungsi ESC BlHeli?", "id": "Firmware Populer ESC Drone Balap." },
    { "en": "Apa Itu Flight Controller (FC)?", "id": "Otak Penstabil Drone." },
    { "en": "Apa Sensor Utama Flight Controller?", "id": "Gyroscope Dan Accelerometer." },
    { "en": "Apa Fungsi Barometer Di Drone?", "id": "Tahan Ketinggian (Altitude Hold)." },
    { "en": "Apa Fungsi Compass Di Drone?", "id": "Tahan Arah Dan Fitur RTH." },
    { "en": "Apa Itu RTH (Return To Home)?", "id": "Drone Pulang Otomatis Ke Titik Awal." },
    { "en": "Apa Itu FPV (First Person View)?", "id": "Terbang Lihat Kamera Video Langsung." },
    { "en": "Apa Frekuensi Video FPV Analog?", "id": "5.8 GHz." },
    { "en": "Apa Keunggulan Video 5.8GHz?", "id": "Antena Kecil Latensi Rendah." },
    { "en": "Apa Kelemahan Video 5.8GHz?", "id": "Tidak Tembus Tembok Tebal." },
    { "en": "Apa Fungsi Antena Cloverleaf (Jamur)?", "id": "Polarisasi Melingkar (Circular Polarization)." },
    { "en": "Apa Itu Antena Patch FPV?", "id": "Antena Pengarah Jarak Jauh." },
    { "en": "Apa Itu DVR FPV?", "id": "Perekam Video Penerbangan Di Goggles." },
    { "en": "Apa Itu Li-Ion 18650 High Drain?", "id": "Baterai Arus Besar Untuk Vape/Tools." },
    { "en": "Apa Contoh Baterai 18650 High Drain?", "id": "Sony VTC4 Atau Samsung 25R." },
    { "en": "Apa Bahaya Baterai Palsu (Fake Battery)?", "id": "Kapasitas Kecil Dan Mudah Meledak." },
    { "en": "Apa Itu Internal Resistance (IR) Baterai?", "id": "Hambatan Dalam Penentu Kualitas Arus." },
    { "en": "Apa Nilai IR Baterai Bagus?", "id": "Di Bawah 20 Mili Ohm." },
    { "en": "Apa Alat Ukur IR Baterai?", "id": "Battery Internal Resistance Tester." },
    { "en": "Apa Fungsi Nickel Strip?", "id": "Plat Penghubung Las Spot Baterai." },
    { "en": "Apa Fungsi Spot Welder?", "id": "Las Titik Plat Nikel Ke Baterai." },
    { "en": "Mengapa Tidak Boleh Solder Langsung Baterai?", "id": "Panas Merusak Segel Dan Kimia." },
    { "en": "Apa Itu BMS Daly?", "id": "Merek BMS Populer Tahan Air." },
    { "en": "Apa Fungsi Active Balancer Baterai?", "id": "Transfer Energi Sel Tinggi Ke Rendah." },
    { "en": "Apa Itu Kapasitor Super (EDLC)?", "id": "Electric Double Layer Capacitor." },
    { "en": "Apa Kegunaan Superkapasitor Di Mobil?", "id": "Stabilkan Tegangan Audio Dan Starter." },
    { "en": "Apa Itu ESR Meter Analog?", "id": "Jarum Penunjuk Kondisi Elco." },
    { "en": "Apa Itu LCR Meter Digital?", "id": "Ukur L C R Dengan Frekuensi." },
    { "en": "Apa Fungsi Frekuensi 100kHz Pada LCR Meter?", "id": "Ukur ESR Elco Lebih Akurat." },
    { "en": "Apa Itu Smart Multimeter?", "id": "Otomatis Pilih Mode Ukur (Auto)." },
    { "en": "Apa Kelemahan Smart Multimeter?", "id": "Respon Lambat Untuk Pengukuran Cepat." },
    { "en": "Apa Fungsi Tombol Hold Multimeter?", "id": "Tahan Angka Di Layar." },
    { "en": "Apa Fungsi Tombol Max/Min Multimeter?", "id": "Catat Nilai Tertinggi Dan Terendah." },
    { "en": "Apa Fungsi Tombol Rel (Relative)?", "id": "Nol-kan Nilai Bacaan Awal (Zeroing)." },
    { "en": "Apa Fungsi Bar Graph Multimeter?", "id": "Visualisasi Perubahan Sinyal Cepat." },
    { "en": "Apa Itu Backlight LCD Multimeter?", "id": "Lampu Latar Untuk Gelap." },
    { "en": "Apa Fungsi Auto Power Off (APO)?", "id": "Matikan Alat Saat Tidak Dipakai." },
    { "en": "Apa Itu Ceramic Fuse Multimeter?", "id": "Sekering Keramik Pemutus Arus Tinggi." },
    { "en": "Apa Beda Glass Fuse Dan Ceramic Fuse?", "id": "Keramik Tahan Ledakan Arc (Pasir)." },
    { "en": "Apa Fungsi Input Jack mA?", "id": "Ukur Arus Kecil (Miliampere)." },
    { "en": "Apa Fungsi Input Jack 10A?", "id": "Ukur Arus Besar (Hingga 10A)." },
    { "en": "Apa Bahaya Salah Colok Jack Ampere?", "id": "Korsleting Saat Ukur Tegangan." },
    { "en": "Apa Itu Ghost Voltage?", "id": "Tegangan Induksi Kabel Lepas." },
    { "en": "Apa Mode LoZ (Low Impedance) Multimeter?", "id": "Hilangkan Ghost Voltage Saat Ukur." },
    { "en": "Apa Itu Tang Ampere AC/DC?", "id": "Bisa Ukur Arus DC (Hall Effect)." },
    { "en": "Apa Tombol Zero Pada Tang Ampere DC?", "id": "Hilangkan Magnetisasi Sisa Sebelum Ukur." },
    { "en": "Apa Fungsi Inrush Current Clamp Meter?", "id": "Tangkap Arus Lonjakan Start Motor." },
    { "en": "Apa Itu Phase Rotation Tester?", "id": "Alat Cek Urutan R-S-T 3 Fasa." },
    { "en": "Apa Fungsi Insulation Tester (Megger)?", "id": "Cek Kebocoran Isolasi Tegangan Tinggi." },
    { "en": "Apa Tegangan Uji Megger Untuk 220V?", "id": "500 Volt." },
    { "en": "Apa Tegangan Uji Megger Untuk 20kV?", "id": "5000 Volt (5kV)." },
    { "en": "Apa Itu Kabel Test Lead Silicone?", "id": "Kabel Probe Tahan Panas Fleksibel." },
    { "en": "Apa Itu Kabel Test Lead PVC?", "id": "Kabel Probe Standar Kaku Dingin." },
    { "en": "Apa Ujung Probe Gold Plated?", "id": "Kontak Lebih Baik Tahan Korosi." },
    { "en": "Apa Fungsi Alligator Clip (Jepit Buaya)?", "id": "Jepit Kabel Saat Pengukuran." },
    { "en": "Apa Fungsi IC Socket DIP?", "id": "Dudukan IC Agar Mudah Diganti." },
    { "en": "Apa Fungsi ZIF Socket (Zero Insertion Force)?", "id": "Soket Tuas Untuk Programmer IC." },
    { "en": "Apa Fungsi Breadboard Power Module?", "id": "Suplai 3.3V/5V Ke Breadboard." },
    { "en": "Apa Fungsi DC Jack Adapter Terminal?", "id": "Ubah Jack DC Ke Terminal Baut." },
    { "en": "Apa Fungsi USB Male To Dip?", "id": "Pecah Jalur USB Ke Breadboard." },
    { "en": "Apa Fungsi Micro USB To Dip?", "id": "Pecah Jalur Micro USB Ke Pin." },
    { "en": "Apa Fungsi Type-C To Dip?", "id": "Pecah Jalur Type-C Ke Pin." },



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
