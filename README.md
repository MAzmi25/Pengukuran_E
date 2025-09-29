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


    { "en": "Alat Untuk Mengukur Ketinggian Suatu Titik Dari Laut?", "id": "Altimeter." },
    { "en": "Alat Untuk Mengukur Kuat Arus Listrik Dalam Rangkaian?", "id": "Amperemeter." },
    { "en": "Alat Untuk Mengukur Kecepatan Angin Dan Cuaca?", "id": "Anemometer." },
    { "en": "Alat Untuk Mengukur Tekanan Udara Atau Atmosfer?", "id": "Barometer." },
    { "en": "Alat Untuk Mengukur Diameter Dalam Dan Luar Benda?", "id": "Caliper." },
    { "en": "Alat Untuk Mengukur Waktu Dengan Tingkat Akurasi Tinggi?", "id": "Chronometer." },
    { "en": "Alat Untuk Mengukur Kepadatan Optik Bahan Cetak?", "id": "Densitometer." },
    { "en": "Alat Untuk Mengukur Dosis Radiasi Pengion Yang Diterima?", "id": "Dosimeter." },
    { "en": "Alat Untuk Mengukur Torsi Dan Tenaga Putaran Mesin?", "id": "Dynamometer." },
    { "en": "Alat Untuk Mengukur Muatan Listrik Atau Beda Potensial?", "id": "Electrometer." },
    { "en": "Alat Untuk Mengukur Kehadiran Arus Listrik Sangat Kecil?", "id": "Galvanometer." },
    { "en": "Alat Untuk Mengukur Posisi Geografis Di Muka Bumi?", "id": "GPS." },
    { "en": "Alat Untuk Mengukur Berat Jenis Atau Kepadatan Cairan?", "id": "Hydrometer." },
    { "en": "Alat Untuk Mengukur Tingkat Kelembaban Udara Relatif?", "id": "Hygrometer." },
    { "en": "Alat Untuk Mengukur Sudut Kemiringan Terhadap Gravitasi?", "id": "Inclinometer." },
    { "en": "Alat Untuk Mengukur Pergeseran Kecil Menggunakan Interferensi Cahaya?", "id": "Interferometer." },
    { "en": "Alat Untuk Mengukur Kemurnian Atau Kepadatan Susu?", "id": "Lactometer." },
    { "en": "Alat Untuk Mengukur Intensitas Cahaya Dalam Fotografi?", "id": "Light Meter." },
    { "en": "Alat Untuk Mengukur Tingkat Pencahayaan Atau Iluminasi?", "id": "Lux Meter." },
    { "en": "Alat Untuk Mengukur Kekuatan Dan Arah Medan Magnet?", "id": "Magnetometer." },
    { "en": "Alat Untuk Mengukur Tekanan Fluida Dalam Ruang Tertutup?", "id": "Manometer." },
    { "en": "Alat Untuk Mengukur Arus Tegangan Dan Hambatan Listrik?", "id": "Multimeter." },
    { "en": "Alat Untuk Mengukur Konsentrasi Partikel Tersuspensi Di Udara?", "id": "Nephelometer." },
    { "en": "Alat Untuk Mengukur Hambatan Atau Resistansi Listrik?", "id": "Ohmmeter." },
    { "en": "Alat Untuk Menampilkan Bentuk Gelombang Sinyal Listrik?", "id": "Oscilloscope." },
    { "en": "Alat Untuk Mengukur Jumlah Langkah Kaki Yang Diambil?", "id": "Pedometer." },
    { "en": "Alat Untuk Mengukur Tingkat Keasaman Atau Kebasaan Larutan?", "id": "PH Meter." },
    { "en": "Alat Untuk Mengukur Intensitas Cahaya Yang Dirasakan Mata?", "id": "Photometer." },
    { "en": "Alat Untuk Mengukur Radiasi Matahari Pada Permukaan Datar?", "id": "Pyranometer." },
    { "en": "Alat Untuk Mengukur Luas Area Bidang Datar Tidak Beraturan?", "id": "Planimeter." },
    { "en": "Alat Untuk Mengukur Gaya Gerak Listrik Atau Potensial?", "id": "Potentiometer." },
    { "en": "Alat Untuk Mengukur Kelembaban Udara Dengan Dua Termometer?", "id": "Psychrometer." },
    { "en": "Alat Untuk Mengukur Suhu Tinggi Tanpa Kontak Langsung?", "id": "Pyrometer." },
    { "en": "Alat Untuk Mengukur Jarak Dan Kecepatan Objek Jauh?", "id": "Radar." },
    { "en": "Alat Untuk Mengukur Intensitas Radiasi Elektromagnetik Termal?", "id": "Radiometer." },
    { "en": "Alat Untuk Mengukur Indeks Bias Suatu Zat Cair?", "id": "Refractometer." },
    { "en": "Alat Untuk Mengukur Laju Aliran Fluida Dalam Tabung?", "id": "Rotameter." },
    { "en": "Alat Untuk Mengukur Konsentrasi Gula Dalam Suatu Larutan?", "id": "Saccharimeter." },
    { "en": "Alat Untuk Mengukur Dan Merekam Getaran Gempa Bumi?", "id": "Seismometer." },
    { "en": "Alat Untuk Mengukur Tingkat Kebisingan Atau Tekanan Suara?", "id": "Sound Level Meter." },
    { "en": "Alat Untuk Mengukur Absorbansi Cahaya Oleh Suatu Larutan?", "id": "Spectrophotometer." },
    { "en": "Alat Untuk Mengukur Properti Cahaya Dalam Spektrum Tertentu?", "id": "Spectrometer." },
    { "en": "Alat Untuk Mengukur Kecepatan Gerak Kendaraan Darat?", "id": "Speedometer." },
    { "en": "Alat Untuk Mengukur Kelengkungan Permukaan Seperti Lensa?", "id": "Spherometer." },
    { "en": "Alat Untuk Mengukur Tekanan Darah Arteri Seseorang?", "id": "Sphygmomanometer." },
    { "en": "Alat Untuk Mengukur Kecepatan Putaran Poros Atau Disk?", "id": "Tachometer." },
    { "en": "Alat Untuk Mengukur Tegangan Permukaan Suatu Cairan?", "id": "Tensiometer." },
    { "en": "Alat Untuk Mengukur Suhu Atau Gradien Suhu Benda?", "id": "Thermometer." },
    { "en": "Alat Untuk Mengukur Perubahan Ketinggian Permukaan Air Laut?", "id": "Tide Gauge." },
    { "en": "Alat Untuk Mengukur Tingkat Kekeruhan Suatu Cairan?", "id": "Turbidimeter." },
    { "en": "Alat Untuk Mengukur Intensitas Radiasi Sinar Ultraviolet?", "id": "UV Power Meter." },
    { "en": "Alat Untuk Mengukur Tekanan Vakum Atau Tekanan Rendah?", "id": "Vacuum Gauge." },
    { "en": "Alat Untuk Mengukur Laju Aliran Fluida Dalam Pipa?", "id": "Venturi Meter." },
    { "en": "Alat Untuk Mengukur Getaran Atau Vibrasi Suatu Objek?", "id": "Vibrometer." },
    { "en": "Alat Untuk Mengukur Viskositas Atau Kekentalan Suatu Fluida?", "id": "Viscometer." },
    { "en": "Alat Untuk Mengukur Beda Potensial Atau Tegangan Listrik?", "id": "Voltmeter." },
    { "en": "Alat Untuk Mengukur Daya Listrik Dalam Satuan Watt?", "id": "Wattmeter." },
    { "en": "Alat Untuk Mengukur Tingkat Fermentasi Dalam Cairan?", "id": "Zymometer." },
    { "en": "Alat Untuk Mengukur Akselerasi Atau Percepatan Suatu Objek?", "id": "Accelerometer." },
    { "en": "Alat Untuk Mengukur Kekuatan Pemanasan Radiasi Matahari?", "id": "Actinometer." },
    { "en": "Alat Untuk Mengukur Energi Radiasi Elektromagnetik Insiden?", "id": "Bolometer." },
    { "en": "Alat Untuk Mengukur Kadar Alkohol Dalam Darah Seseorang?", "id": "Breathalyzer." },
    { "en": "Alat Untuk Mengukur Ketinggian Dasar Awan Di Atmosfer?", "id": "Ceilometer." },
    { "en": "Alat Untuk Mengukur Absorbansi Panjang Gelombang Cahaya Tertentu?", "id": "Colorimeter." },
    { "en": "Alat Untuk Mengukur Konduktivitas Listrik Dalam Suatu Larutan?", "id": "Conductivity Meter." },
    { "en": "Alat Untuk Mengukur Pergerakan Sesar Tektonik Yang Lambat?", "id": "Creepmeter." },
    { "en": "Alat Untuk Mengukur Deklinasi Magnetik Antara Utara Sejati?", "id": "Declinometer." },
    { "en": "Alat Untuk Mengukur Distribusi Ukuran Tetesan Hujan?", "id": "Disdrometer." },
    { "en": "Alat Untuk Mengukur Kekerasan Bahan Seperti Polimer Karet?", "id": "Durometer." },
    { "en": "Alat Untuk Mendeteksi Keberadaan Muatan Listrik Statis?", "id": "Electroscope." },
    { "en": "Alat Untuk Mengukur Laju Evaporasi Air Ke Atmosfer?", "id": "Evaporimeter." },
    { "en": "Alat Untuk Mengukur Kedalaman Air Menggunakan Gelombang Suara?", "id": "Fathometer." },
    { "en": "Alat Untuk Mengukur Laju Aliran Massa Atau Volume Fluida?", "id": "Flowmeter." },
    { "en": "Alat Untuk Mengukur Fluks Magnetik Dalam Suatu Rangkaian?", "id": "Fluxmeter." },
    { "en": "Alat Untuk Mengukur Frekuensi Sinyal Elektronik Periodik?", "id": "Frequency Meter." },
    { "en": "Alat Untuk Mengukur Volume Bahan Bakar Dalam Tangki?", "id": "Fuel Gauge." },
    { "en": "Alat Untuk Mengukur Radiasi Partikel Pengion Secara Realtime?", "id": "Geiger Counter." },
    { "en": "Alat Untuk Mengukur Konsentrasi Glukosa Dalam Darah?", "id": "Glucometer." },
    { "en": "Alat Untuk Mengukur Gradien Medan Gravitasi Atau Magnet?", "id": "Gradiometer." },
    { "en": "Alat Untuk Mengukur Medan Gravitasi Lokal Suatu Tempat?", "id": "Gravimeter." },
    { "en": "Alat Untuk Mempertahankan Orientasi Dan Kecepatan Sudut?", "id": "Gyroscope." },
    { "en": "Alat Untuk Melacak Lintasan Partikel Bermuatan Dalam Eksperimen?", "id": "Hodoscope." },
    { "en": "Alat Untuk Merekam Atau Mendengarkan Suara Di Bawah Air?", "id": "Hydrophone." },
    { "en": "Alat Untuk Mengukur Kapasitansi Komponen Elektronik?", "id": "Capacitance Meter." },
    { "en": "Alat Untuk Mengukur Induktansi Komponen Elektronik?", "id": "Inductance Meter." },
    { "en": "Alat Untuk Mengukur Radiasi Inframerah Yang Dipancarkan Objek?", "id": "Infrared Thermometer." },
    { "en": "Alat Untuk Mengukur Tingkat Getaran Mekanis Mesin?", "id": "Vibration Meter." },
    { "en": "Alat Untuk Mengukur Kandungan Oksigen Terlarut Dalam Cairan?", "id": "Dissolved Oxygen Meter." },
    { "en": "Alat Untuk Mengukur Ketahanan Isolasi Listrik Tegangan Tinggi?", "id": "Insulation Resistance Meter." },
    { "en": "Alat Untuk Mengukur Kekuatan Medan Elektromagnetik Frekuensi Radio?", "id": "RF Field Strength Meter." },
    { "en": "Alat Untuk Mengukur Tingkat Distorsi Harmonik Total (THD)?", "id": "Distortion Meter." },
    { "en": "Alat Untuk Mengukur Faktor Daya Dalam Rangkaian AC?", "id": "Power Factor Meter." },
    { "en": "Alat Untuk Mengukur Sudut Fasa Antara Dua Sinyal?", "id": "Phase Meter." },
    { "en": "Alat Untuk Mengukur Kandungan Garam Atau Salinitas Larutan?", "id": "Salinity Meter." },
    { "en": "Alat Untuk Mengukur Jumlah Partikel Di Udara?", "id": "Particle Counter." },
    { "en": "Alat Untuk Mengukur Radiasi Nuklir Dalam Suatu Area?", "id": "Survey Meter." },
    { "en": "Alat Untuk Mengukur Kelembaban Tanah Untuk Pertanian?", "id": "Soil Moisture Meter." },
    { "en": "Alat Untuk Mengukur Regangan Atau Deformasi Suatu Objek?", "id": "Strain Gauge." },
    { "en": "Alat Untuk Mengukur Profil Permukaan Tiga Dimensi?", "id": "Profilometer." },
    { "en": "Alat Untuk Mengukur Jarak Yang Ditempuh Oleh Kendaraan?", "id": "Odometer." },
    { "en": "Alat Untuk Mengukur Kekerasan Suatu Material?", "id": "Hardness Tester." },
    { "en": "Alat Untuk Mengukur Jumlah Curah Hujan Di Suatu Area?", "id": "Rain Gauge." },
    { "en": "Alat Untuk Mendengarkan Suara Internal Tubuh Manusia?", "id": "Stethoscope." },
    { "en": "Alat Untuk Mengukur Induktansi Kapasitansi Dan Resistansi?", "id": "LCR Meter." },
    { "en": "Alat Untuk Menganalisis Spektrum Sinyal Frekuensi Radio?", "id": "Spectrum Analyzer." },
    { "en": "Alat Untuk Mengukur Aktivitas Listrik Otak Manusia?", "id": "Electroencephalograph." },
    { "en": "Alat Untuk Mengukur Kadar Oksigen Dalam Darah?", "id": "Pulse Oximeter." },
    { "en": "Alat Untuk Mengukur Perubahan Panas Reaksi Kimia?", "id": "Calorimeter." },
    { "en": "Alat Untuk Mengukur Sudut Dengan Sangat Tepat?", "id": "Goniometer." },
    { "en": "Alat Untuk Mengukur Kekasaran Permukaan Suatu Benda?", "id": "Roughness Tester." },
    { "en": "Alat Untuk Mengukur Volume Udara Yang Dihirup Dan Dihembuskan?", "id": "Spirometer." },
    { "en": "Alat Untuk Mengukur Tekanan Intraokular Di Dalam Mata?", "id": "Tonometer." },
    { "en": "Alat Untuk Mengukur Arus Listrik Tanpa Memutus Sirkuit?", "id": "Clamp Meter." },
    { "en": "Alat Untuk Mengukur Rotasi Optik Zat Kiral?", "id": "Polarimeter." },
    { "en": "Alat Untuk Menganalisis Sinyal Digital Dalam Sirkuit Elektronik?", "id": "Logic Analyzer." },
    { "en": "Alat Untuk Mengukur Aktivitas Listrik Jantung?", "id": "Electrocardiograph." },
    { "en": "Alat Untuk Mengukur Argon Atau Tarif Transportasi?", "id": "Taximeter." },
    { "en": "Alat Untuk Mengukur Perubahan Dimensi Material Terhadap Suhu?", "id": "Dilatometer." },
    { "en": "Alat Untuk Mengukur Rasio Gelombang Berdiri (SWR) Antena?", "id": "SWR Meter." },
    { "en": "Alat Untuk Memeriksa Bagian Dalam Telinga?", "id": "Otoscope." },
    { "en": "Alat Untuk Memeriksa Bagian Dalam Mata Termasuk Retina?", "id": "Ophthalmoscope." },
    { "en": "Alat Untuk Mengukur Kedalaman Salju Yang Terakumulasi?", "id": "Snow Gauge." },
    { "en": "Alat Untuk Mengukur Resistansi Seri Ekuivalen (ESR) Kapasitor?", "id": "ESR Meter." },
    { "en": "Alat Untuk Mengukur Tingkat Volume Unit Dalam Sinyal Audio?", "id": "VU Meter." },
    { "en": "Alat Untuk Mengukur Kedalaman Lubang Atau Celah?", "id": "Depth Gauge." },
    { "en": "Alat Untuk Mengukur Celah Yang Sangat Kecil?", "id": "Feeler Gauge." },
    { "en": "Alat Untuk Verifikasi Dimensi Komponen Sesuai Toleransi?", "id": "Go No Go Gauge." },
    { "en": "Alat Untuk Mengukur Diameter Kawat Atau Lembaran Logam?", "id": "Wire Gauge." },
    { "en": "Alat Untuk Mengukur Jarak Antar Ulir Pada Baut?", "id": "Thread Pitch Gauge." },
    { "en": "Alat Untuk Mengukur Sudut Kemiringan Permukaan?", "id": "Angle Finder." },
    { "en": "Alat Untuk Mengukur Kecepatan Aliran Air Di Sungai?", "id": "Current Meter." },
    { "en": "Alat Untuk Mengukur Dan Menetapkan Torsi Pada Pengencang?", "id": "Torque Wrench." },
    { "en": "Alat Untuk Mengukur Viskositas Fluida Newton?", "id": "Capillary Viscometer." },
    { "en": "Alat Untuk Mengukur Perubahan Sifat Optik Permukaan Tipis?", "id": "Ellipsometer." },
    { "en": "Alat Untuk Mengukur Rasio Massa Terhadap Muatan Ion?", "id": "Mass Spectrometer." },
    { "en": "Alat Untuk Memisahkan Campuran Kimia Menjadi Komponennya?", "id": "Chromatograph." },
    { "en": "Alat Untuk Mengukur Kekuatan Diopter Lensa Kacamata?", "id": "Focimeter." },
    { "en": "Alat Untuk Mengukur Kekeruhan Akibat Partikel Dalam Gas?", "id": "Transmissometer." },
    { "en": "Alat Untuk Mengukur Waktu Parkir Kendaraan?", "id": "Parking Meter." },
    { "en": "Alat Untuk Mengukur Ketebalan Lapisan Cat Atau Pelapis?", "id": "Coating Thickness Gauge." },
    { "en": "Alat Untuk Mengukur Gravitasi Spesifik Urine?", "id": "Urinometer." },
    { "en": "Alat Untuk Mengukur Tingkat Keasaman Dalam Susu?", "id": "Acidimeter." },
    { "en": "Alat Untuk Mengukur Kandungan Albumin Dalam Larutan?", "id": "Albuminometer." },
    { "en": "Alat Untuk Mengukur Kadar Alkohol Dalam Cairan?", "id": "Alcoholometer." },
    { "en": "Alat Untuk Mengukur Sudut Kristal Dan Mineral?", "id": "Contact Goniometer." },
    { "en": "Alat Untuk Mengukur Kandungan Karbon Dioksida?", "id": "Carbon Dioxide Meter." },
    { "en": "Alat Untuk Mengukur Kekuatan Medan Listrik?", "id": "Field Mill." },
    { "en": "Alat Untuk Mengukur Efek Kerr Elektro-Optik?", "id": "Kerr Meter." },
    { "en": "Alat Untuk Mengukur Deformasi Batuan Di Bawah Tekanan?", "id": "Strainmeter." },
    { "en": "Alat Untuk Mengukur Diameter Pohon Secara Cepat?", "id": "Diameter Tape." },
    { "en": "Alat Untuk Mengukur Tekanan Gas Yang Sangat Rendah?", "id": "McLeod Gauge." },
    { "en": "Alat Untuk Mengukur Tingkat Kebulatan Suatu Objek?", "id": "Roundness Tester." },
    { "en": "Alat Untuk Mengukur Kandungan Hemoglobin Dalam Darah?", "id": "Hemoglobinometer." },
    { "en": "Alat Untuk Mengukur Kecepatan Dan Arah Angin Vertikal?", "id": "Wind Profiler." },
    { "en": "Alat Untuk Menganalisis Sifat Jaringan Listrik?", "id": "Network Analyzer." },
    { "en": "Alat Untuk Mengukur Pemuaian Termal Zat Padat?", "id": "Push Rod Dilatometer." },
    { "en": "Alat Untuk Mengukur Ketegangan Sabuk (Belt)?", "id": "Belt Tension Gauge." },
    { "en": "Alat Untuk Mengukur Tingkat Radiasi Suara Bawah Air?", "id": "Acoustic Doppler Current Profiler." },
    { "en": "Alat Untuk Mengukur Volume Benda Tidak Beraturan?", "id": "Volumenometer." },
    { "en": "Alat Untuk Mengukur Kandungan Gula Dalam Darah Anggur?", "id": "Refractometer." },
    { "en": "Alat Untuk Mengukur Intensitas Bau Suatu Zat?", "id": "Olfactometer." },
    { "en": "Alat Untuk Mengukur Tingkat Oksidasi Dalam Minyak?", "id": "Oxidative Stability Meter." },
    { "en": "Alat Untuk Mengukur Tingkat Glare Atau Silau?", "id": "Gloss Meter." },
    { "en": "Alat Untuk Mengukur Kekuatan Tarik Suatu Material?", "id": "Tensile Tester." },
    { "en": "Alat Untuk Mengukur Respon Frekuensi Sistem Audio?", "id": "Audio Frequency Analyzer." },
    { "en": "Alat Untuk Mengukur Tekanan Uap Suatu Cairan?", "id": "Vapor Pressure Analyzer." },
    { "en": "Alat Untuk Mengukur Titik Embun Dalam Gas?", "id": "Dew Point Meter." },
    { "en": "Alat Untuk Mengukur Konsentrasi Ozon Di Atmosfer?", "id": "Ozone Monitor." },
    { "en": "Alat Untuk Mengukur Kecepatan Aliran Darah?", "id": "Doppler Flow Meter." },
    { "en": "Alat Untuk Mengukur Kualitas Daya Listrik?", "id": "Power Quality Analyzer." },
    { "en": "Alat Untuk Mengukur Tingkat Getaran Pada Tangan Dan Lengan?", "id": "Hand-Arm Vibration Meter." },
    { "en": "Alat Untuk Mengukur Diameter Internal Silinder Mesin?", "id": "Bore Gauge." },
    { "en": "Alat Untuk Mengukur Ketinggian Dengan Presisi Tinggi?", "id": "Height Gauge." },
    { "en": "Alat Untuk Membandingkan Dimensi Komponen Dengan Master?", "id": "Comparator Gauge." },
    { "en": "Alat Untuk Mengukur Kandungan Air Dalam Material?", "id": "Moisture Analyzer." },
    { "en": "Alat Untuk Mengukur Titik Nyala Produk Minyak Bumi?", "id": "Flash Point Tester." },
    { "en": "Alat Untuk Mengukur Permeabilitas Gas Suatu Bahan?", "id": "Gas Permeability Tester." },
    { "en": "Alat Untuk Mengukur Jumlah Debu Di Udara?", "id": "Dust Monitor." },
    { "en": "Alat Untuk Mengukur Tegangan Antarmuka Cairan?", "id": "Interfacial Tensiometer." },
    { "en": "Alat Untuk Mengukur Sudut Kontak Tetesan Cairan?", "id": "Contact Angle Meter." },
    { "en": "Alat Untuk Mengukur Konduktivitas Termal Suatu Bahan?", "id": "Thermal Conductivity Analyzer." },
    { "en": "Alat Untuk Mengukur Efisiensi Pembakaran Dalam Boiler?", "id": "Combustion Analyzer." },
    { "en": "Alat Untuk Mengukur Tingkat Karbon Monoksida Di Udara?", "id": "CO Meter." },
    { "en": "Alat Untuk Mengukur Ukuran Partikel Dalam Suspensi?", "id": "Particle Size Analyzer." },
    { "en": "Alat Untuk Mengukur Potensial Zeta Partikel Koloid?", "id": "Zeta Potential Analyzer." },
    { "en": "Alat Untuk Mengukur Ketebalan Dengan Gelombang Ultrasonik?", "id": "Ultrasonic Thickness Gauge." },
    { "en": "Alat Untuk Mengukur Tingkat Radiasi Matahari Langsung?", "id": "Pyrheliometer." },
    { "en": "Alat Untuk Mengukur Radiasi Gelombang Panjang Terestrial?", "id": "Pyrgeometer." },
    { "en": "Alat Untuk Mengukur Suhu Titik Beku Larutan?", "id": "Cryoscope." },
    { "en": "Alat Untuk Mengukur Kehalusan Semen Atau Bubuk?", "id": "Blaine Air Permeability Apparatus." },
    { "en": "Alat Untuk Mengukur Konsistensi Beton Segar?", "id": "Slump Cone." },
    { "en": "Alat Untuk Mengukur Ketahanan Abrasi Permukaan?", "id": "Abrasion Tester." },
    { "en": "Alat Untuk Mengukur Kadar Air Dalam Biji-Bijian?", "id": "Grain Moisture Meter." },
    { "en": "Alat Untuk Mengukur Warna Objek Secara Kuantitatif?", "id": "Chromameter." },
    { "en": "Alat Untuk Mengukur Kemiringan Lereng Atau Struktur Geologi?", "id": "Tiltmeter." },
    { "en": "Alat Untuk Mengukur Tekstur Fisik Produk Makanan?", "id": "Texture Analyzer." },
    { "en": "Alat Untuk Mengukur Sifat Aliran Dan Deformasi Material?", "id": "Rheometer." },
    { "en": "Alat Untuk Mengukur Ambang Dengar Seseorang?", "id": "Audiometer." },
    { "en": "Alat Untuk Mengukur Waktu Pengapian Mesin Bensin?", "id": "Timing Light." },
    { "en": "Alat Untuk Mengukur Jarak Menggunakan Gelombang Mikro?", "id": "Tellurometer." },
    { "en": "Alat Untuk Menganalisis Spektrum Akustik Secara Real-Time?", "id": "Real-Time Analyzer." },
    { "en": "Alat Untuk Mengukur Aktivitas Air Dalam Suatu Bahan?", "id": "Water Activity Meter." },
    { "en": "Alat Untuk Mengukur Tekanan Kompresi Dalam Silinder Mesin?", "id": "Compression Tester." },
    { "en": "Alat Untuk Mengukur Gesekan Dan Keausan Antar Permukaan?", "id": "Tribometer." },
    { "en": "Alat Untuk Mengukur Jumlah Sel Darah?", "id": "Hemocytometer." },
    { "en": "Alat Untuk Mengukur Porositas Suatu Material?", "id": "Porosimeter." },
    { "en": "Alat Untuk Mengukur Konsistensi Cairan Kental Seperti Saus?", "id": "Bostwick Consistometer." },
    { "en": "Alat Untuk Mendiagnosis Masalah Pada Sistem Elektronik Kendaraan?", "id": "OBD Scan Tool." },
    { "en": "Alat Untuk Mengukur Gerakan Fisiologis Seperti Kontraksi Otot?", "id": "Kymograph." },
    { "en": "Alat Untuk Mengukur Energi Yang Diserap Material Saat Patah?", "id": "Charpy Impact Tester." },
    { "en": "Alat Untuk Mengukur Sudut Kecil Dengan Refleksi Cahaya?", "id": "Autocollimator." },
    { "en": "Alat Untuk Mengukur Ketidaksempurnaan Optik Pada Sistem Lensa?", "id": "Wavefront Sensor." },
    { "en": "Alat Untuk Merekam Kekuatan Kontraksi Otot?", "id": "Myograph." },
    { "en": "Alat Untuk Mengukur Laju Konsumsi Oksigen Oleh Organisme?", "id": "Respirometer." },
    { "en": "Alat Untuk Mengukur Titik Didih Suatu Cairan?", "id": "Ebulliometer." },
    { "en": "Alat Untuk Mengukur Kadar Garam Dalam Larutan?", "id": "Salinometer." },
    { "en": "Alat Untuk Mendeteksi Gangguan Pada Kabel Tembaga?", "id": "Time-Domain Reflectometer." },
    { "en": "Alat Untuk Mengukur Faktor Kualitas (Q Factor) Rangkaian Resonansi?", "id": "Q Meter." },
    { "en": "Alat Untuk Mengukur Variasi Kecepatan Putar Media Rekaman?", "id": "Wow And Flutter Meter." },
    { "en": "Alat Untuk Menampilkan Informasi Sinyal Video Berwarna?", "id": "Vectorscope." },
    { "en": "Alat Untuk Menguji Kebocoran Sistem Pendingin Radiator?", "id": "Radiator Pressure Tester." },
    { "en": "Alat Untuk Mengukur Kekuatan Magnet Permanen?", "id": "Gaussmeter." },
    { "en": "Alat Untuk Mengukur Kekuatan Dielektrik Bahan Isolator?", "id": "Dielectric Strength Tester." },
    { "en": "Alat Untuk Mengukur Jumlah Benang Per Inci Pada Kain?", "id": "Thread Counter." },
    { "en": "Alat Untuk Mengukur Elastisitas Suatu Bahan?", "id": "Elastometer." },
    { "en": "Alat Untuk Mengukur Ketebalan Lapisan Tipis Film?", "id": "Film Thickness Gauge." },
    { "en": "Alat Untuk Mengukur Ekspansi Atau Kontraksi Material?", "id": "Extensometer." },
    { "en": "Alat Untuk Mengukur Kelembaban Relatif Dalam Ruang Tertutup?", "id": "Hygrostat." },
    { "en": "Alat Untuk Mengukur Intensitas Getaran Tanah Akibat Ledakan?", "id": "Blast Vibration Monitor." },
    { "en": "Alat Untuk Mengukur Volume Pernapasan Selama Periode Tertentu?", "id": "Pneumotachometer." },
    { "en": "Alat Untuk Mengukur Tingkat Nitrogen Dalam Sampel Organik?", "id": "Kjeldahl Apparatus." },
    { "en": "Alat Untuk Mengukur Transparansi Atau Kejernihan Air?", "id": "Secchi Disk." },
    { "en": "Alat Untuk Mengukur Durasi Sinar Matahari Langsung?", "id": "Sunshine Recorder." },
    { "en": "Alat Untuk Mengukur Kesejajaran (Alignment) Poros Mesin?", "id": "Shaft Alignment Tool." },
    { "en": "Alat Untuk Mengukur Kandungan Lemak Dalam Sampel Makanan?", "id": "Soxhlet Extractor." },
    { "en": "Alat Untuk Mengukur Kecepatan Detonasi Bahan Peledak?", "id": "Detonation Velocity Meter." },
    { "en": "Alat Untuk Mengukur Indeks Lelehan Polimer Termoplastik?", "id": "Melt Flow Indexer." },
    { "en": "Alat Untuk Mengukur Kekuatan Ikat Antar Lapisan Material?", "id": "Peel Tester." },
    { "en": "Alat Untuk Mengukur Titik Lebur Suatu Zat Padat?", "id": "Melting Point Apparatus." },
    { "en": "Alat Untuk Mengukur Suhu Transisi Gelas Polimer?", "id": "Differential Scanning Calorimeter." },
    { "en": "Alat Untuk Mengukur Perubahan Massa Material Terhadap Suhu?", "id": "Thermogravimetric Analyzer." },
    { "en": "Alat Untuk Mengukur Konduktivitas Ionik Dalam Elektrolit?", "id": "Ion-Selective Electrode." },
    { "en": "Alat Untuk Mengukur Potensial Oksidasi-Reduksi (ORP)?", "id": "ORP Meter." },
    { "en": "Alat Untuk Mengukur Ukuran Partikel Aerosol?", "id": "Aerosol Spectrometer." },
    { "en": "Alat Untuk Mengukur Muatan Listrik Statis Pada Permukaan?", "id": "Static Meter." },
    { "en": "Alat Untuk Mengukur Sudut Istirahat (Angle Of Repose) Bubuk?", "id": "Powder Flow Tester." },
    { "en": "Alat Untuk Mengukur Kepadatan Curah Serbuk?", "id": "Bulk Density Tester." },
    { "en": "Alat Untuk Mengukur Ketahanan Retak Material Akibat Tekanan?", "id": "Burst Strength Tester." },
    { "en": "Alat Untuk Mengukur Ketahanan Sobek Kertas Atau Kain?", "id": "Tear Tester." },
    { "en": "Alat Untuk Mengukur Resistivitas Permukaan Suatu Material?", "id": "Surface Resistivity Meter." },
    { "en": "Alat Untuk Mengukur Kandungan Padatan Terlarut Total (TDS)?", "id": "TDS Meter." },
    { "en": "Alat Untuk Mengukur Arah Mata Angin Utara Magnetis?", "id": "Compass." },
    { "en": "Alat Untuk Mengukur Tingkat Keausan Ban Kendaraan?", "id": "Tire Tread Depth Gauge." },
    { "en": "Alat Untuk Mengukur Suhu Udara Dan Kelembaban Secara Bersamaan?", "id": "Thermo-Hygrometer." },
    { "en": "Alat Untuk Mengukur Paparan Kebisingan Personal Selama Kerja?", "id": "Noise Dosimeter." },
    { "en": "Alat Untuk Mengukur Ketegangan Rantai Sepeda Motor Atau Industri?", "id": "Chain Tensioner Gauge." },
    { "en": "Alat Untuk Mengukur Kecepatan Sudut Obyek Yang Berputar?", "id": "Stroboscope." },
    { "en": "Alat Untuk Mengukur Ketebalan Lapisan Es Di Jalan?", "id": "Ice Detection Sensor." },
    { "en": "Alat Untuk Mengukur Tekanan Dan Temperatur Gas Secara Simultan?", "id": "Thermanometer." },
    { "en": "Alat Untuk Mengukur Kandungan Uap Air Dalam Gas Alam?", "id": "Gas Hydrometer." },
    { "en": "Alat Untuk Mengukur Tingkat Radiasi Non-Pengion?", "id": "Non-Ionizing Radiation Meter." },
    { "en": "Alat Untuk Mengukur Tingkat Medan Listrik Dan Magnet?", "id": "EMF Meter." },
    { "en": "Alat Untuk Mengukur Konsentrasi Partikel PM2.5 Di Udara?", "id": "PM2.5 Monitor." },
    { "en": "Alat Untuk Mengukur Kandungan Gas Radon Dalam Ruangan?", "id": "Radon Detector." },
    { "en": "Alat Untuk Mengukur Perbedaan Warna Antara Dua Sampel?", "id": "Color Difference Meter." },
    { "en": "Alat Untuk Mengukur Tekanan Darah Selama 24 Jam?", "id": "Ambulatory Blood Pressure Monitor." },
    { "en": "Alat Untuk Mengukur Laju Sedimen Dalam Cairan?", "id": "Sedimentation Balance." },
    { "en": "Alat Untuk Mengukur Distribusi Ukuran Pori Material?", "id": "Mercury Porosimeter." },
    { "en": "Alat Untuk Mengukur Luas Permukaan Spesifik Serbuk?", "id": "BET Surface Area Analyzer." },
    { "en": "Alat Untuk Mengukur Perubahan Viskositas Dengan Laju Geser?", "id": "Rotational Rheometer." },
    { "en": "Alat Untuk Mengukur Sifat Mekanik Dinamis Material?", "id": "Dynamic Mechanical Analyzer." },
    { "en": "Alat Untuk Mengukur Ketegangan Pada Kabel Atau Tali?", "id": "Cable Tensiometer." },
    { "en": "Alat Untuk Mengukur Kualitas Udara Dalam Ruangan (IAQ)?", "id": "IAQ Monitor." },
    { "en": "Alat Untuk Mengukur Densitas Asap Dari Kabel Yang Terbakar?", "id": "Smoke Density Chamber." },
    { "en": "Alat Untuk Mengukur Indeks Oksigen Yang Diperlukan Untuk Pembakaran?", "id": "Limiting Oxygen Index Chamber." },
    { "en": "Alat Untuk Mengukur Keseimbangan Roda Kendaraan?", "id": "Wheel Balancer." },
    { "en": "Alat Untuk Mengukur Sudut Roda Kendaraan (Camber, Caster, Toe)?", "id": "Wheel Alignment Machine." },
    { "en": "Alat Untuk Mengukur Ketebalan Cakram Rem?", "id": "Brake Rotor Caliper." },
    { "en": "Alat Untuk Mengukur Titik Beku Cairan Pendingin Mesin?", "id": "Antifreeze Tester." },
    { "en": "Alat Untuk Mengukur Berat Jenis Baterai Asam Timbal?", "id": "Battery Hydrometer." },
    { "en": "Alat Untuk Menganalisis Gas Buang Kendaraan?", "id": "Exhaust Gas Analyzer." },
    { "en": "Alat Untuk Mengukur Tingkat Opasitas Asap Mesin Diesel?", "id": "Opacity Meter." },
    { "en": "Alat Untuk Mengukur Kadar Gula Dalam Buah Atau Minuman?", "id": "Brix Refractometer." },
    { "en": "Alat Untuk Mengukur Kekuatan Gelatin?", "id": "Gel Strength Tester." },
    { "en": "Alat Untuk Mengukur Tingkat Pematangan Buah?", "id": "Fruit Firmness Tester." },
    { "en": "Alat Untuk Mengukur Kandungan Air Dalam Madu?", "id": "Honey Refractometer." },
    { "en": "Alat Untuk Mengukur Aliran Udara Dalam Sistem HVAC?", "id": "Airflow Meter." },
    { "en": "Alat Untuk Mengukur Kandungan Kelembaban Dalam Kayu?", "id": "Wood Moisture Meter." },
    { "en": "Alat Untuk Mendeteksi Kebocoran Gas Yang Mudah Terbakar?", "id": "Combustible Gas Detector." },
    { "en": "Alat Untuk Mengukur Kedalaman Tapak Ban?", "id": "Tread Depth Gauge." },
    { "en": "Alat Untuk Mengukur Sudut Kemiringan Horizontal Dan Vertikal?", "id": "Digital Level." },
    { "en": "Alat Untuk Mengukur Konduktivitas Suhu Dan Kedalaman Air?", "id": "CTD Sensor." },
    { "en": "Alat Untuk Mengukur Kekuatan Semburan Kertas Karton?", "id": "Mullen Tester." },
    { "en": "Alat Untuk Mengukur Kandungan Klorofil Pada Daun Tanaman?", "id": "Chlorophyll Meter." },
    { "en": "Alat Untuk Menggambarkan Topografi Permukaan Skala Nano?", "id": "Atomic Force Microscope." },
    { "en": "Alat Untuk Mengukur Karbon Dioksida Pada Akhir Ekspirasi?", "id": "Capnometer." },
    { "en": "Alat Untuk Mengukur Tingkat Penyerapan Air Oleh Kertas?", "id": "Cobb Sizing Tester." },
    { "en": "Alat Untuk Mengukur Gerakan Mata Manusia?", "id": "Eye Tracker." },
    { "en": "Alat Untuk Merekam Suhu Air Laut Berdasarkan Kedalaman?", "id": "Bathythermograph." },
    { "en": "Alat Untuk Mengukur Tingkat Opasitas Atau Tembus Cahaya Kertas?", "id": "Opacimeter." },
    { "en": "Alat Untuk Mengukur Pertumbuhan Diameter Batang Pohon?", "id": "Dendrometer." },
    { "en": "Alat Untuk Mengukur Resistivitas Listrik Bahan Semikonduktor?", "id": "Four-Point Probe." },
    { "en": "Alat Untuk Memvisualisasikan Bagian Dalam Tubuh Manusia?", "id": "Endoscope." },
    { "en": "Alat Untuk Mengidentifikasi Campuran Bau Secara Elektronik?", "id": "Electronic Nose." },
    { "en": "Alat Untuk Mengukur Kerapuhan Tablet Farmasi?", "id": "Friability Tester." },
    { "en": "Alat Untuk Mengukur Waktu Hancur Tablet Atau Kapsul?", "id": "Disintegration Tester." },
    { "en": "Alat Untuk Mengukur Respon Kulit Galvanik (GSR)?", "id": "GSR Sensor." },
    { "en": "Alat Untuk Mengukur Jumlah Putaran Pada Benang Tekstil?", "id": "Yarn Twist Tester." },
    { "en": "Alat Untuk Mengukur Kepadatan Pemadatan Tanah?", "id": "Soil Penetrometer." },
    { "en": "Alat Untuk Menganalisis Komposisi Cahaya Dari Bintang?", "id": "Spectrograph." },
    { "en": "Alat Untuk Mengamati Korona Matahari Yang Redup?", "id": "Coronagraph." },
    { "en": "Alat Untuk Mengukur Posisi Benda Langit Di Atas Cakrawala?", "id": "Astrolabe." },
    { "en": "Alat Untuk Memeriksa Lesi Kulit Secara Mendetail?", "id": "Dermatoscope." },
    { "en": "Alat Untuk Mengidentifikasi Rasa Secara Elektronik?", "id": "Electronic Tongue." },
    { "en": "Alat Untuk Mengukur Muatan Listrik Yang Sangat Kecil?", "id": "Quadrant Electrometer." },
    { "en": "Alat Untuk Mengukur Laju Aliran Panas?", "id": "Heat Flux Sensor." },
    { "en": "Alat Untuk Mengukur Kadar Oksigen Di Udara Atau Gas?", "id": "Oxygen Analyzer." },
    { "en": "Alat Untuk Mengukur Variasi Gravitasi Bumi Sangat Kecil?", "id": "Superconducting Gravimeter." },
    { "en": "Alat Untuk Mengukur Perubahan Sudut Polarisasi Cahaya?", "id": "Polariscope." },
    { "en": "Alat Untuk Mengukur Sudut Kontak Dinamis?", "id": "Dynamic Contact Angle Tensiometer." },
    { "en": "Alat Untuk Mengukur Distribusi Massa Molekul Polimer?", "id": "Gel Permeation Chromatography." },
    { "en": "Alat Untuk Mengukur Ketahanan Suatu Material Terhadap Goresan?", "id": "Scratch Tester." },
    { "en": "Alat Untuk Mengukur Kekuatan Rekat Pita Perekat?", "id": "Adhesion Tester." },
    { "en": "Alat Untuk Mengukur Ketebalan Rambut Manusia?", "id": "Trichometer." },
    { "en": "Alat Untuk Mengukur Kalori Dalam Makanan Dengan Pembakaran?", "id": "Bomb Calorimeter." },
    { "en": "Alat Untuk Mengukur Kecepatan Suara Dalam Suatu Medium?", "id": "Velocimeter." },
    { "en": "Alat Untuk Mengukur Tingkat Keausan Akibat Kavitasi?", "id": "Cavitation Erosion Tester." },
    { "en": "Alat Untuk Mengukur Frekuensi Resonansi Mekanis?", "id": "Resonance Frequency Analyzer." },
    { "en": "Alat Untuk Mengukur Kandungan Udara Dalam Beton Segar?", "id": "Air Content Meter." },
    { "en": "Alat Untuk Mengukur Konduktivitas Panas Batu Atau Tanah?", "id": "Geothermal Heat Flow Probe." },
    { "en": "Alat Untuk Mengukur Tingkat Difusi Gas Melalui Membran?", "id": "Gas Diffusion Cell." },
    { "en": "Alat Untuk Mengukur Efek Fotolistrik Suatu Material?", "id": "Photoemission Spectrometer." },
    { "en": "Alat Untuk Mengukur Aliran Keringat Dari Kulit?", "id": "Evaporimeter." },
    { "en": "Alat Untuk Mengukur Panjang Gelombang Sinar-X?", "id": "X-Ray Spectrometer." },
    { "en": "Alat Untuk Menganalisis Struktur Kristal Material?", "id": "X-Ray Diffractometer." },
    { "en": "Alat Untuk Mengukur Tingkat Kelembaban Pada Titik Tertentu?", "id": "Hygroprobe." },
    { "en": "Alat Untuk Mengukur Suhu Di Bawah Permukaan Tanah?", "id": "Geothermometer." },
    { "en": "Alat Untuk Mengukur Perubahan Level Air Tanah?", "id": "Piezometer." },
    { "en": "Alat Untuk Mengukur Kecepatan Angin Dengan Gelombang Suara?", "id": "Sonic Anemometer." },
    { "en": "Alat Untuk Mengukur Deformasi Lereng Secara Kontinu?", "id": "In-Place Inclinometer." },
    { "en": "Alat Untuk Mengukur Tingkat Karat Pada Baja Tulangan?", "id": "Corrosion Meter." },
    { "en": "Alat Untuk Mengukur Tekanan Di Dalam Massa Tanah?", "id": "Earth Pressure Cell." },
    { "en": "Alat Untuk Mengukur Penurunan Permukaan Tanah?", "id": "Settlement Plate." },
    { "en": "Alat Untuk Mengukur Sudut Putar Sumbu Kendaraan?", "id": "Axle Angle Meter." },
    { "en": "Alat Untuk Mengukur Ketidakrataan Permukaan Jalan?", "id": "Profilograph." },
    { "en": "Alat Untuk Mengukur Koefisien Gesekan Permukaan Jalan?", "id": "Skid Resistance Tester." },
    { "en": "Alat Untuk Mengukur Beban Pada Gandar Kendaraan?", "id": "Weigh-In-Motion Sensor." },
    { "en": "Alat Untuk Mengukur Volume Lalu Lintas Kendaraan?", "id": "Traffic Counter." },
    { "en": "Alat Untuk Mengukur Tingkat Defleksi Perkerasan Jalan?", "id": "Falling Weight Deflectometer." },
    { "en": "Alat Untuk Mengukur Tingkat Kebisingan Lalu Lintas?", "id": "Traffic Noise Meter." },
    { "en": "Alat Untuk Mengukur Kualitas Udara Ambien Di Jalan?", "id": "Roadside Air Quality Monitor." },
    { "en": "Alat Untuk Mengukur Kecerahan Marka Jalan?", "id": "Retroflectometer." },
    { "en": "Alat Untuk Mengukur Kandungan Aspal Dalam Campuran?", "id": "Asphalt Content Furnace." },
    { "en": "Alat Untuk Mengukur Penetrasi Aspal Keras?", "id": "Penetrometer." },
    { "en": "Alat Untuk Mengukur Titik Lembek Aspal?", "id": "Ring and Ball Apparatus." },
    { "en": "Alat Untuk Mengukur Viskositas Dinamis Aspal?", "id": "Dynamic Shear Rheometer." },
    { "en": "Alat Untuk Mengukur Kepadatan Campuran Aspal Panas?", "id": "Gyratory Compactor." },
    { "en": "Alat Untuk Mengukur Rongga Udara Dalam Aspal Padat?", "id": "CoreLok." },
    { "en": "Alat Untuk Mengukur Sudut Internal Bebatuan?", "id": "Rock Goniometer." },
    { "en": "Alat Untuk Mengukur Permeabilitas Formasi Batuan?", "id": "Permeameter." },
    { "en": "Alat Untuk Mengukur Kadar Air Dalam Batuan?", "id": "Rock Moisture Meter." },
    { "en": "Alat Untuk Mengukur Kekuatan Tekan Uniaksial Batuan?", "id": "Uniaxial Compressive Strength Tester." },
    { "en": "Alat Untuk Mengukur Tegangan In-Situ Batuan?", "id": "Overcoring Strain Cell." },
    { "en": "Alat Untuk Mengukur Kecepatan Gelombang Seismik Dalam Batuan?", "id": "Sonic Viewer." },
    { "en": "Alat Untuk Mengukur Konduktivitas Termal Batuan?", "id": "Thermal Needle Probe." },
    { "en": "Alat Untuk Mengukur Sudut Kontak Antara Cairan Dan Batuan?", "id": "Sessile Drop Tensiometer." },
    { "en": "Alat Untuk Mengukur Tingkat Gas Metana Di Tambang?", "id": "Methanometer." },
    { "en": "Alat Untuk Mengukur Volume Gas Yang Dilepaskan Batubara?", "id": "Desorbometer." },
    { "en": "Alat Untuk Mengukur Paparan Debu Yang Dapat Dihirup Pekerja?", "id": "Personal Dust Sampler." },
    { "en": "Alat Untuk Mengukur Aliran Udara Dalam Ventilasi Tambang?", "id": "Vane Anemometer." },
    { "en": "Alat Untuk Mengukur Tingkat Radiasi Gamma Di Bawah Tanah?", "id": "Scintillometer." },
    { "en": "Alat Untuk Mengukur Suseptibilitas Magnetik Batuan?", "id": "Magnetic Susceptibility Meter." },
    { "en": "Alat Untuk Mengukur Resistivitas Listrik Formasi Geologi?", "id": "Resistivity Meter." },
    { "en": "Alat Untuk Mengukur Potensial Diri Dalam Eksplorasi Geofisika?", "id": "Self-Potential Meter." },
    { "en": "Alat Untuk Mengukur Polarisasi Terinduksi Batuan?", "id": "Induced Polarization Meter." },
    { "en": "Alat Untuk Mengukur Medan Elektromagnetik Dalam Survei Geofisika?", "id": "Electromagnetic Profiler." },
    { "en": "Alat Untuk Mengukur Ketebalan Gletser Menggunakan Radar?", "id": "Ice-Penetrating Radar." },
    { "en": "Alat Untuk Mengukur Akumulasi Salju Dengan Sensor Akustik?", "id": "Snow Pillow." },
    { "en": "Alat Untuk Mengukur Kepadatan Salju?", "id": "Snow Density Gauge." },
    { "en": "Alat Untuk Mengukur Suhu Lapisan Salju?", "id": "Snow Thermometer." },
    { "en": "Alat Untuk Mengukur Kandungan Air Cair Dalam Salju?", "id": "Snow Fork." },
    { "en": "Alat Untuk Mengukur Albedo Atau Reflektivitas Salju?", "id": "Albedometer." },
    { "en": "Alat Untuk Mengukur Ukuran Dan Bentuk Kristal Salju?", "id": "Snow Crystal Analyzer." },
    { "en": "Alat Untuk Mengukur Kekuatan Lapisan Salju?", "id": "Shear Frame." },
    { "en": "Alat Untuk Mengukur Tekanan Angin Pada Struktur Salju?", "id": "Snowdrift Sensor." },
    { "en": "Alat Untuk Mengukur Suhu Permukaan Laut Dari Satelit?", "id": "Microwave Radiometer." },
    { "en": "Alat Untuk Mengukur Warna Lautan Untuk Klorofil?", "id": "Ocean Color Sensor." },
    { "en": "Alat Untuk Mengukur Kecepatan Pesawat Relatif Terhadap Udara?", "id": "Airspeed Indicator." },
    { "en": "Alat Untuk Mengukur Pleokroisme Pada Batu Permata?", "id": "Dichroscope." },
    { "en": "Alat Untuk Mengukur Fluoresensi Sampel Cairan?", "id": "Fluorometer." },
    { "en": "Alat Untuk Menganalisis Dua Sampel Berdampingan Secara Mikroskopis?", "id": "Comparison Microscope." },
    { "en": "Alat Untuk Mengukur Kadar Alkohol Dalam Anggur Kering?", "id": "Vinometer." },
    { "en": "Alat Untuk Menunjukkan Orientasi Pesawat Terhadap Cakrawala?", "id": "Attitude Indicator." },
    { "en": "Alat Untuk Menguji Kelayakan Sel Ragi Untuk Fermentasi?", "id": "Yeast Viability Tester." },
    { "en": "Alat Untuk Membedakan Batu Permata Isotropik Dan Anisotropik?", "id": "Polariscope." },
    { "en": "Alat Untuk Mengukur Kecepatan Vertikal Pesawat Terbang?", "id": "Vertical Speed Indicator." },
    { "en": "Alat Untuk Mengukur Rasio Kecepatan Pesawat Terhadap Kecepatan Suara?", "id": "Machmeter." },
    { "en": "Alat Untuk Mengambil Jejak Debu Menggunakan Listrik Statis?", "id": "Electrostatic Dust Lifter." },
    { "en": "Alat Untuk Mengukur Tingkat Karbon Organik Total Dalam Air?", "id": "TOC Analyzer." },
    { "en": "Alat Untuk Mengukur Denyut Nadi Dan Ritme Jantung?", "id": "Cardiotachometer." },
    { "en": "Alat Untuk Mengukur Jumlah Koloni Bakteri Pada Cawan?", "id": "Colony Counter." },
    { "en": "Alat Untuk Mengukur Sudut Kemiringan Dan Laju Belok Pesawat?", "id": "Turn Coordinator." },
    { "en": "Alat Untuk Mengukur Parameter Penerbangan Dan Merekamnya?", "id": "Flight Data Recorder." },
    { "en": "Alat Untuk Menguji Konektivitas Kabel Jaringan Komputer?", "id": "Cable Tester." },
    { "en": "Alat Untuk Menguji Voltase Output Dari Power Supply Komputer?", "id": "Power Supply Tester." },
    { "en": "Alat Untuk Mengukur Keseimbangan Warna Dalam Fotografi?", "id": "Color Temperature Meter." },
    { "en": "Alat Untuk Mengukur Kepekatan Asap Yang Dihasilkan Material?", "id": "Nephelometer." },
    { "en": "Alat Untuk Mengukur Tingkat Kilap Cat Atau Pelapis?", "id": "Glossmeter." },
    { "en": "Alat Untuk Mengukur Ketinggian Pesawat Di Atas Permukaan Tanah?", "id": "Radar Altimeter." },
    { "en": "Alat Untuk Menunjukkan Arah Relatif Terhadap Utara Magnetik?", "id": "Magnetic Compass." },
    { "en": "Alat Untuk Mengukur Suhu Udara Di Luar Pesawat?", "id": "Outside Air Temperature Gauge." },
    { "en": "Alat Untuk Mengukur Tekanan Dalam Manifold Mesin Piston?", "id": "Manifold Pressure Gauge." },
    { "en": "Alat Untuk Mengukur Suhu Gas Buang Mesin Jet?", "id": "Exhaust Gas Temperature Gauge." },
    { "en": "Alat Untuk Mengukur Aliran Bahan Bakar Ke Mesin?", "id": "Fuel Flow Indicator." },
    { "en": "Alat Untuk Mengukur Tekanan Oli Dalam Sistem Pelumasan Mesin?", "id": "Oil Pressure Gauge." },
    { "en": "Alat Untuk Mengukur Suhu Oli Dalam Sistem Pelumasan Mesin?", "id": "Oil Temperature Gauge." },
    { "en": "Alat Untuk Mengukur Tekanan Hidrolik Dalam Sistem Pesawat?", "id": "Hydraulic Pressure Gauge." },
    { "en": "Alat Untuk Menentukan Kekuatan Dielektrik Minyak Trafo?", "id": "Oil Dielectric Strength Tester." },
    { "en": "Alat Untuk Menganalisis Gas Terlarut Dalam Minyak Trafo?", "id": "Dissolved Gas Analyzer." },
    { "en": "Alat Untuk Mengukur Rasio Lilitan Pada Transformator?", "id": "Turns Ratio Meter." },
    { "en": "Alat Untuk Mengukur Resistansi Lilitan Transformator?", "id": "Winding Resistance Meter." },
    { "en": "Alat Untuk Mengukur Respon Frekuensi Dari Sebuah Transformator?", "id": "Sweep Frequency Response Analyzer." },
    { "en": "Alat Untuk Mengukur Kandungan Partikulat Dalam Minyak Pelumas?", "id": "Particle Counter." },
    { "en": "Alat Untuk Mengukur Kandungan Air Dalam Bahan Bakar Jet?", "id": "Water In Fuel Detector." },
    { "en": "Alat Untuk Mengukur Kekentalan Semen Tulang?", "id": "Bone Cement Viscometer." },
    { "en": "Alat Untuk Mengukur Kekuatan Mekanik Implan Ortopedi?", "id": "Orthopedic Implant Tester." },
    { "en": "Alat Untuk Mengukur Laju Aliran Cairan Intravena?", "id": "Infusion Pump Analyzer." },
    { "en": "Alat Untuk Menguji Kinerja Mesin Defibrilator?", "id": "Defibrillator Analyzer." },
    { "en": "Alat Untuk Mengkalibrasi Dan Menguji Mesin Anestesi?", "id": "Anesthesia Machine Tester." },
    { "en": "Alat Untuk Mengukur Output Energi Dari Alat Bedah Listrik?", "id": "Electrosurgical Unit Analyzer." },
    { "en": "Alat Untuk Mengukur Tingkat Bilirubin Pada Bayi Baru Lahir?", "id": "Bilirubinometer." },
    { "en": "Alat Untuk Mengukur Kecepatan Aliran Udara Dengan Presisi Tinggi?", "id": "Hot-Wire Anemometer." },
    { "en": "Alat Untuk Mengukur Kecepatan Aliran Fluida Menggunakan Laser?", "id": "Laser Doppler Velocimeter." },
    { "en": "Alat Untuk Mengukur Distribusi Ukuran Dan Kecepatan Partikel?", "id": "Phase Doppler Particle Analyzer." },
    { "en": "Alat Untuk Mengukur Sifat Reologi Aspal Pada Suhu Rendah?", "id": "Bending Beam Rheometer." },
    { "en": "Alat Untuk Mengukur Efek Penuaan Tekanan Pada Aspal?", "id": "Pressure Aging Vessel." },
    { "en": "Alat Untuk Mengukur Viskositas Rotasi Aspal Cair?", "id": "Rotational Viscometer." },
    { "en": "Alat Untuk Mengukur Kekuatan Tarik Tidak Langsung Beton?", "id": "Splitting Tensile Strength Tester." },
    { "en": "Alat Untuk Mengukur Kekuatan Lentur Balok Beton?", "id": "Flexural Strength Tester." },
    { "en": "Alat Untuk Mengukur Kecepatan Pulsa Ultrasonik Dalam Beton?", "id": "Ultrasonic Pulse Velocity Tester." },
    { "en": "Alat Untuk Mengukur Potensial Korosi Setengah Sel Baja?", "id": "Half-Cell Potential Meter." },
    { "en": "Alat Untuk Mengukur Kedalaman Retak Pada Permukaan Beton?", "id": "Crack Depth Gauge." },
    { "en": "Alat Untuk Mengukur Permeabilitas Udara Beton?", "id": "Air Permeability Tester." },
    { "en": "Alat Untuk Mengukur Tahanan Listrik Beton?", "id": "Concrete Resistivity Meter." },
    { "en": "Alat Untuk Mengukur Tingkat Klorida Dalam Beton?", "id": "Chloride Ion Penetration Tester." },
    { "en": "Alat Untuk Mengukur Kekerasan Pantul Beton?", "id": "Rebound Hammer." },
    { "en": "Alat Untuk Mengukur Ketebalan Pelat Beton?", "id": "Slab Thickness Gauge." },
    { "en": "Alat Untuk Mengukur Kadar Semen Dalam Beton Segar?", "id": "Cement Content Meter." },
    { "en": "Alat Untuk Mengukur Suhu Pematangan Beton?", "id": "Concrete Maturity Meter." },
    { "en": "Alat Untuk Mengukur Waktu Pengikatan Semen?", "id": "Vicat Apparatus." },
    { "en": "Alat Untuk Mengukur Kehalusan Serbuk Kopi?", "id": "Coffee Grind Analyzer." },
    { "en": "Alat Untuk Mengukur Warna Biji Kopi Sangrai?", "id": "Coffee Roast Colorimeter." },
    { "en": "Alat Untuk Mengukur Gas Yang Dilepaskan Dari Kopi Segar?", "id": "Degassing Analyzer." },
    { "en": "Alat Untuk Mengukur Kekuatan Crema Pada Espresso?", "id": "Crema Meter." },
    { "en": "Alat Untuk Mengukur Distribusi Ukuran Partikel Cokelat?", "id": "Chocolate Particle Size Analyzer." },
    { "en": "Alat Untuk Mengukur Sifat Aliran Cokelat Leleh?", "id": "Chocolate Rheometer." },
    { "en": "Alat Untuk Mengukur Viskositas Adonan Kue?", "id": "Dough Viscometer." },
    { "en": "Alat Untuk Menganalisis Sifat Adonan Selama Fermentasi?", "id": "Rheofermentometer." },
    { "en": "Alat Untuk Mengukur Ekstensibilitas Dan Elastisitas Adonan?", "id": "Extensograph." },
    { "en": "Alat Untuk Menganalisis Sifat Fisik Tepung?", "id": "Farinograph." },
    { "en": "Alat Untuk Mengukur Kualitas Pati Dalam Tepung?", "id": "Amylograph." },
    { "en": "Alat Untuk Mengukur Tingkat Kerusakan Pati?", "id": "Starch Damage Analyzer." },
    { "en": "Alat Untuk Mengukur Kualitas Gluten Dalam Tepung?", "id": "Glutomatic System." },
    { "en": "Alat Angka Jatuh Untuk Mengukur Aktivitas Enzim Tepung?", "id": "Falling Number Apparatus." },
    { "en": "Alat Untuk Mengukur Kualitas Udara Pernapasan Penyelam?", "id": "Breathing Air Quality Analyzer." },
    { "en": "Alat Untuk Mengukur Tekanan Dalam Tangki Scuba?", "id": "Submersible Pressure Gauge." },
    { "en": "Alat Untuk Mengukur Kedalaman Saat Menyelam?", "id": "Depth Gauge." },
    { "en": "Alat Untuk Menampilkan Semua Data Penyelaman Secara Digital?", "id": "Dive Computer." },
    { "en": "Alat Untuk Menganalisis Campuran Gas Pernapasan (Nitrox)?", "id": "Oxygen Analyzer." },
    { "en": "Alat Untuk Mengukur Getaran Seluruh Tubuh (WBV)?", "id": "Whole Body Vibration Meter." },
    { "en": "Alat Untuk Mengukur Medan Magnet Statis?", "id": "DC Magnetometer." },
    { "en": "Alat Untuk Mengukur Medan Magnet Frekuensi Sangat Rendah?", "id": "ELF Magnetometer." },
    { "en": "Alat Untuk Mengukur Kebocoran Arus Listrik?", "id": "Leakage Current Tester." },
    { "en": "Alat Untuk Mengukur Impedansi Loop Tanah?", "id": "Earth Loop Impedance Tester." },
    { "en": "Alat Untuk Menguji Perangkat Arus Sisa (RCD)?", "id": "RCD Tester." },
    { "en": "Alat Untuk Melacak Kabel Di Dinding Atau Bawah Tanah?", "id": "Cable Locator." },
    { "en": "Alat Untuk Mengukur Urutan Fasa Dalam Sistem Tiga Fasa?", "id": "Phase Sequence Meter." },
    { "en": "Alat Untuk Mengukur Rotasi Motor Dan Mesin?", "id": "Rotation Tester." },
    { "en": "Alat Untuk Menguji Dioda Zener?", "id": "Zener Diode Tester." },
    { "en": "Alat Untuk Menguji Transistor Dan Komponen Semikonduktor?", "id": "Semiconductor Analyzer." },
    { "en": "Alat Untuk Mengukur Gain Dan Beta (HFE) Transistor?", "id": "Transistor Tester." },
    { "en": "Alat Untuk Mengukur Kebocoran Microwave Dari Oven?", "id": "Microwave Leakage Detector." },
    { "en": "Alat Untuk Mengukur Efisiensi Filter Udara?", "id": "Filter Efficiency Tester." },
    { "en": "Alat Untuk Mengukur Tekanan Diferensial Pada Filter?", "id": "Differential Pressure Gauge." },
    { "en": "Alat Untuk Mengukur Suhu Dan Kecepatan Udara Secara Bersamaan?", "id": "Anemometer Thermometer." },
    { "en": "Alat Untuk Mengukur Titik Beku Dan Titik Didih Larutan?", "id": "Osmometer." },
    { "en": "Alat Untuk Mengukur Kadar Air Atau Hidrasi Kulit?", "id": "Skin Hydration Meter." },
    { "en": "Alat Untuk Mengukur Laju Pelepasan Obat Dari Tablet?", "id": "Dissolution Tester." },
    { "en": "Alat Untuk Mengukur Daya Dukung Tanah Di Lapangan?", "id": "Plate Bearing Test Apparatus." },
    { "en": "Alat Untuk Mengukur Aktivitas Listrik Otot?", "id": "Electromyograph." },
    { "en": "Alat Untuk Mengukur Jarak Menggunakan Pulsa Cahaya Laser?", "id": "Lidar." },
    { "en": "Alat Untuk Mengukur Kandungan Minyak Atau Sebum Pada Kulit?", "id": "Sebumeter." },
    { "en": "Alat Untuk Mengukur Kandungan Air Dalam Sampel Secara Titrasi?", "id": "Karl Fischer Titrator." },
    { "en": "Alat Untuk Mengukur Gerakan Mata Saat Istirahat?", "id": "Electrooculograph." },
    { "en": "Alat Untuk Menganalisis Profil Angin Menggunakan Gelombang Suara?", "id": "Sodar." },
    { "en": "Alat Untuk Mengukur Kekuatan Geser Tanah Lempung Lunak?", "id": "Vane Shear Test Device." },
    { "en": "Alat Untuk Mengukur Kehilangan Warna Trans-Epidermal Kulit?", "id": "Tewameter." },
    { "en": "Alat Untuk Mengukur Keseimbangan Dan Kontrol Postur Tubuh?", "id": "Posturography System." },
    { "en": "Alat Untuk Mengukur Konsolidasi Satu Dimensi Sampel Tanah?", "id": "Oedometer." },
    { "en": "Alat Untuk Menentukan Dosis Koagulan Optimal Dalam Air?", "id": "Jar Test Apparatus." },
    { "en": "Alat Untuk Mengukur Jumlah Inti Kondensasi Awan?", "id": "Cloud Condensation Nuclei Counter." },
    { "en": "Alat Untuk Mengukur Elastisitas Dan Kekencangan Kulit?", "id": "Cutometer." },
    { "en": "Alat Untuk Melakukan Titrasi Secara Otomatis?", "id": "Autotitrator." },
    { "en": "Alat Untuk Mengukur Kekuatan Geser Triaksial Sampel Tanah?", "id": "Triaxial Shear Test Machine." },
    { "en": "Alat Untuk Mengukur Respon Mekanis Jaringan Biologis?", "id": "Myograph." },
    { "en": "Alat Untuk Mengukur Distribusi Ukuran Tetesan Dalam Semprotan?", "id": "Spray Droplet Size Analyzer." },
    { "en": "Alat Untuk Mengukur Tingkat Eritema Atau Kemerahan Kulit?", "id": "Mexameter." },
    { "en": "Alat Untuk Mengukur Warna Rambut Secara Obyektif?", "id": "Hair Colorimeter." },
    { "en": "Alat Untuk Mengukur Kekuatan Dan Kondisi Rambut?", "id": "Hair Combing Force Tester." },
    { "en": "Alat Untuk Mengukur Tingkat Kilau Rambut?", "id": "Hair Glossmeter." },
    { "en": "Alat Untuk Menganalisis Topografi Permukaan Kulit?", "id": "Skin Visioscanner." },
    { "en": "Alat Untuk Mengukur Muatan Partikel Dalam Proses Koagulasi?", "id": "Streaming Current Detector." },
    { "en": "Alat Untuk Mengukur Denyut Jantung Janin?", "id": "Fetal Doppler." },
    { "en": "Alat Untuk Mengukur Tekanan Di Dalam Kompartemen Otot?", "id": "Compartment Pressure Monitor." },
    { "en": "Alat Untuk Mengukur Laju Aliran Puncak Ekspirasi?", "id": "Peak Flow Meter." },
    { "en": "Alat Untuk Mengukur Kepadatan Mineral Tulang?", "id": "Bone Densitometer." },
    { "en": "Alat Untuk Mengukur Tingkat Sedasi Pasien?", "id": "Bispectral Index Monitor." },
    { "en": "Alat Untuk Mengukur Tekanan Vena Sentral?", "id": "Central Venous Pressure Monitor." },
    { "en": "Alat Untuk Mengukur Output Jantung Secara Non-Invasif?", "id": "Cardiac Output Monitor." },
    { "en": "Alat Untuk Mengukur Suhu Tubuh Inti?", "id": "Core Body Temperature Sensor." },
    { "en": "Alat Untuk Menganalisis Komposisi Tubuh (Lemak, Otot, Air)?", "id": "Body Composition Analyzer." },
    { "en": "Alat Untuk Mengukur Konsentrasi Uap Alkohol Dalam Napas?", "id": "Ethanol Breathalyzer." },
    { "en": "Alat Untuk Menganalisis Cara Berjalan Seseorang?", "id": "Gait Analysis System." },
    { "en": "Alat Untuk Mengukur Kekuatan Genggaman Tangan?", "id": "Hand Dynamometer." },
    { "en": "Alat Untuk Mengukur Rentang Gerak Sendi?", "id": "Goniometer." },
    { "en": "Alat Untuk Mengukur Tekanan Di Dalam Tengkorak?", "id": "Intracranial Pressure Monitor." },
    { "en": "Alat Untuk Mengukur Gerakan Dada Selama Pernapasan?", "id": "Respiratory Plethysmograph." },
    { "en": "Alat Untuk Mengukur Tingkat Relaksasi Otot Selama Anestesi?", "id": "Neuromuscular Transmission Monitor." },
    { "en": "Alat Untuk Mengukur Aliran Darah Regional Di Otak?", "id": "Cerebral Blood Flow Monitor." },
    { "en": "Alat Untuk Mengukur Volume Kandung Kemih Menggunakan Ultrasonik?", "id": "Bladder Scanner." },
    { "en": "Alat Untuk Merekam Suara Jantung Dan Murmur?", "id": "Phonocardiograph." },
    { "en": "Alat Untuk Mengukur Kekuatan Otot Pernapasan?", "id": "Respiratory Muscle Strength Tester." },
    { "en": "Alat Untuk Mengukur Tekanan Di Dalam Perut?", "id": "Intra-Abdominal Pressure Monitor." },
    { "en": "Alat Untuk Mengukur Kekentalan Darah?", "id": "Blood Viscometer." },
    { "en": "Alat Untuk Mengukur Agregasi Trombosit Dalam Darah?", "id": "Platelet Aggregometer." },
    { "en": "Alat Untuk Mengukur Laju Endap Darah (ESR)?", "id": "ESR Analyzer." },
    { "en": "Alat Untuk Menganalisis Gas Darah Arteri?", "id": "Blood Gas Analyzer." },
    { "en": "Alat Untuk Mengukur Tingkat Elektrolit Dalam Darah?", "id": "Electrolyte Analyzer." },
    { "en": "Alat Untuk Mengukur Tingkat Laktat Dalam Darah?", "id": "Lactate Meter." },
    { "en": "Alat Untuk Mengukur Waktu Pembekuan Darah (Coagulation)?", "id": "Coagulometer." },
    { "en": "Alat Untuk Mengukur Osmolalitas Cairan Tubuh?", "id": "Osmometer." },
    { "en": "Alat Untuk Mengukur Tingkat Amonia Dalam Darah?", "id": "Ammonia Meter." },
    { "en": "Alat Untuk Mengukur Suhu Selama Reaksi PCR?", "id": "Real-Time PCR Thermocycler." },
    { "en": "Alat Untuk Mengukur Konsentrasi Asam Nukleat?", "id": "NanoDrop Spectrophotometer." },
    { "en": "Alat Untuk Memvisualisasikan Dan Menghitung Sel Dalam Suspensi?", "id": "Flow Cytometer." },
    { "en": "Alat Untuk Mengukur Interaksi Biomolekuler Secara Real-Time?", "id": "Surface Plasmon Resonance Sensor." },
    { "en": "Alat Untuk Mensekuensing Urutan DNA?", "id": "DNA Sequencer." },
    { "en": "Alat Untuk Mengukur Cahaya Yang Dihasilkan Reaksi Kimia?", "id": "Luminometer." },
    { "en": "Alat Untuk Mengukur Kepadatan Sel Dalam Kultur Cair?", "id": "Cell Density Meter." },
    { "en": "Alat Untuk Mentransfer Cairan Dalam Volume Sangat Kecil?", "id": "Micropipette." },
    { "en": "Alat Untuk Memisahkan Partikel Berdasarkan Massa Jenis?", "id": "Centrifuge." },
    { "en": "Alat Untuk Mengukur Suhu Permukaan Dari Jarak Jauh?", "id": "Infrared Pyrometer." },
    { "en": "Alat Untuk Mengukur Suhu Dengan Akurasi Sangat Tinggi?", "id": "Platinum Resistance Thermometer." },
    { "en": "Alat Untuk Mengukur Perubahan Suhu Yang Sangat Kecil?", "id": "Thermopile." },
    { "en": "Alat Untuk Mengukur Suhu Maksimum Yang Dicapai?", "id": "Maximum Thermometer." },
    { "en": "Alat Untuk Mengukur Suhu Minimum Yang Dicapai?", "id": "Minimum Thermometer." },
    { "en": "Alat Untuk Mengukur Suhu Rata-Rata Selama Periode Tertentu?", "id": "Integrating Thermometer." },
    { "en": "Alat Untuk Mengukur Profil Suhu Vertikal Atmosfer?", "id": "Radiosonde." },
    { "en": "Alat Untuk Mengukur Kandungan Karbon Hitam Di Atmosfer?", "id": "Aethalometer." },
    { "en": "Alat Untuk Mengukur Jumlah Partikel Es Di Awan?", "id": "Cloud Particle Imager." },
    { "en": "Alat Untuk Mengukur Keseimbangan Radiasi Bersih Bumi?", "id": "Net Radiometer." },
    { "en": "Alat Untuk Mengukur Kecepatan Aliran Massa Udara?", "id": "Mass Flow Meter." },
    { "en": "Alat Untuk Mengukur Tingkat Kebocoran Udara Dari Bangunan?", "id": "Blower Door." },
    { "en": "Alat Untuk Mengukur Tekanan Angin Pada Bangunan?", "id": "Wind Pressure Sensor." },
    { "en": "Alat Untuk Mendeteksi Gerakan Tanah Atau Tanah Longsor?", "id": "Extensometer." },
    { "en": "Alat Untuk Mengukur Tegangan Pada Baut Struktural?", "id": "Bolt Tension Calibrator." },
    { "en": "Alat Untuk Mengukur Getaran Struktural Akibat Lalu Lintas?", "id": "Structural Vibration Monitor." },
    { "en": "Alat Untuk Mengukur Tingkat Kelembaban Pada Bahan Bangunan?", "id": "Building Material Moisture Meter." },
    { "en": "Alat Untuk Mendeteksi Tulangan Baja Di Dalam Beton?", "id": "Rebar Locator." },
    { "en": "Alat Untuk Mengukur Kekuatan Lekat Plester Atau Cat?", "id": "Pull-Off Adhesion Tester." },
    { "en": "Alat Untuk Mengukur Perbedaan Tekanan Udara Antar Ruangan?", "id": "Micromanometer." },
    { "en": "Alat Untuk Mengukur Aliran Udara Dari Diffuser HVAC?", "id": "Air Capture Hood." },
    { "en": "Alat Untuk Mengukur Kebisingan Frekuensi Rendah?", "id": "Low-Frequency Noise Meter." },
    { "en": "Alat Untuk Menganalisis Pola Suara Dalam Sepertiga Oktaf?", "id": "Octave Band Analyzer." },
    { "en": "Alat Untuk Mengukur Waktu Gema Di Dalam Ruangan?", "id": "Reverberation Time Meter." },
    { "en": "Alat Untuk Mengukur Kejelasan Ucapan Dalam Akustik Ruang?", "id": "Speech Transmission Index Meter." },
    { "en": "Alat Untuk Mengkalibrasi Mikrofon Dan Pengukur Suara?", "id": "Acoustic Calibrator." },
    { "en": "Alat Untuk Mengukur Intensitas Suara Dan Arahnya?", "id": "Sound Intensity Probe." },
    { "en": "Alat Untuk Mengukur Kekuatan Struktural Kemasan?", "id": "Package Compression Tester." },
    { "en": "Alat Untuk Mengukur Ketahanan Kemasan Terhadap Getaran?", "id": "Vibration Table." },
    { "en": "Alat Untuk Menguji Ketahanan Jatuh Suatu Produk Kemasan?", "id": "Drop Tester." },
    { "en": "Alat Untuk Mengukur Koefisien Gesek Film Plastik?", "id": "Coefficient of Friction Tester." },
    { "en": "Alat Untuk Mengukur Laju Transmisi Uap Air Material?", "id": "Water Vapor Transmission Rate Tester." },
    { "en": "Alat Untuk Mengukur Laju Transmisi Oksigen Melalui Film?", "id": "Oxygen Transmission Rate Tester." },
    { "en": "Alat Untuk Mengukur Posisi Dan Kecepatan Sudut Poros?", "id": "Rotary Encoder." },
    { "en": "Alat Untuk Mengukur Energi Partikel Subatomik?", "id": "Electromagnetic Calorimeter." },
    { "en": "Alat Untuk Mengukur Kepadatan Warna Dan Spektral Tinta Cetak?", "id": "Spectrodensitometer." },
    { "en": "Alat Untuk Mengukur Tingkat Kesegaran Atau Juicy Daging?", "id": "Succulometer." },
    { "en": "Alat Untuk Memvisualisasikan Lintasan Radiasi Pengion?", "id": "Cloud Chamber." },
    { "en": "Alat Untuk Mengukur Gaya Dan Torsi Secara Bersamaan?", "id": "Force-Torque Sensor." },
    { "en": "Alat Untuk Mengukur Ketahanan Gosok Tinta Pada Kertas?", "id": "Ink Rub Tester." },
    { "en": "Alat Untuk Mendeteksi Partikel Muon Kosmik?", "id": "Muon Detector." },
    { "en": "Alat Untuk Mengukur Tingkat Kelembutan Daging Atau Sayuran?", "id": "Tenderometer." },
    { "en": "Alat Untuk Mengukur Orientasi Dan Laju Sudut Objek?", "id": "Inertial Measurement Unit (IMU)." },
    { "en": "Alat Untuk Melacak Lintasan Partikel Bermuatan Dalam Cairan Superpanas?", "id": "Bubble Chamber." },
    { "en": "Alat Untuk Mengukur Radiasi Matahari Untuk Sistem Tenaga Surya?", "id": "Solar Power Meter." },
    { "en": "Alat Untuk Menganalisis Kurva I-V Panel Fotovoltaik?", "id": "PV Analyzer." },
    { "en": "Alat Untuk Mendeteksi Interaksi Partikel Neutrino?", "id": "Neutrino Detector." },
    { "en": "Alat Untuk Mengukur Kekuatan Batuan Terhadap Beban Titik?", "id": "Point Load Tester." },
    { "en": "Alat Untuk Mengukur Ketahanan Batuan Terhadap Pelapukan?", "id": "Slake Durability Apparatus." },
    { "en": "Alat Untuk Mengukur Karbondioksida Yang Merembes Melalui Kulit?", "id": "Transcutaneous CO2 Monitor." },
    { "en": "Alat Untuk Mengukur Kecepatan Konduksi Sinyal Saraf?", "id": "Nerve Conduction Velocity Tester." },
    { "en": "Alat Untuk Menghitung Kilatan Cahaya Dari Radiasi?", "id": "Scintillation Counter." },
    { "en": "Alat Untuk Mengukur Energi Radiasi Pengion Berintensitas Rendah?", "id": "Proportional Counter." },
    { "en": "Alat Untuk Mendeteksi Partikel Berkecepatan Tinggi Melalui Radiasi Cahaya?", "id": "Cherenkov Detector." },
    { "en": "Alat Untuk Mengukur Posisi Linear Atau Perpindahan?", "id": "Linear Encoder." },
    { "en": "Alat Untuk Mengukur Kualitas Cetak Seperti Goresan Dan Noda?", "id": "Print Quality Analyzer." },
    { "en": "Alat Untuk Mengukur Tekanan Dan Laju Aliran Dalam Sistem Pernapasan?", "id": "Pneumotachograph." },
    { "en": "Alat Untuk Mengukur Suhu Kritis Superkonduktor?", "id": "Cryostat." },
    { "en": "Alat Untuk Mengukur Gerakan Tiga Dimensi Segmen Tubuh?", "id": "Motion Capture System." },
    { "en": "Alat Untuk Mengukur Distribusi Tekanan Di Telapak Kaki?", "id": "Plantar Pressure Measurement System." },
    { "en": "Alat Untuk Mengukur Tingkat Kebisingan Latar Belakang Laut?", "id": "Acoustic Noise Logger." },
    { "en": "Alat Untuk Mengukur Ketebalan Sedimen Di Dasar Laut?", "id": "Sub-Bottom Profiler." },
    { "en": "Alat Untuk Mengukur Salinitas Air Laut Secara In-Situ?", "id": "Salinometer." },
    { "en": "Alat Untuk Mengukur Arus Laut Di Seluruh Kolom Air?", "id": "Acoustic Doppler Current Profiler (ADCP)." },
    { "en": "Alat Untuk Mengambil Sampel Air Dari Kedalaman Tertentu?", "id": "Niskin Bottle." },
    { "en": "Alat Untuk Mengukur Cahaya Yang Tersedia Untuk Fotosintesis?", "id": "PAR Sensor (Photosynthetically Active Radiation)." },
    { "en": "Alat Untuk Mengukur Tingkat Kekeruhan Air Dengan Sangat Akurat?", "id": "Integrating Nephelometer." },
    { "en": "Alat Untuk Mengukur Laju Aliran Karbon Dioksida Dari Tanah?", "id": "Soil CO2 Flux System." },
    { "en": "Alat Untuk Mengukur Potensial Air Dalam Jaringan Tanaman?", "id": "Pressure Bomb." },
    { "en": "Alat Untuk Mengukur Luas Permukaan Daun?", "id": "Leaf Area Meter." },
    { "en": "Alat Untuk Mengukur Laju Transpirasi Dari Daun?", "id": "Porometer." },
    { "en": "Alat Untuk Mengukur Laju Fotosintesis Gas?", "id": "Infrared Gas Analyzer (IRGA)." },
    { "en": "Alat Untuk Mengukur Kekuatan Tarik Serat Tunggal?", "id": "Single Fiber Tensile Tester." },
    { "en": "Alat Untuk Mengukur Kerataan Permukaan Benang?", "id": "Yarn Evenness Tester." },
    { "en": "Alat Untuk Mengukur Tingkat Kekusutan Kain?", "id": "Wrinkle Recovery Tester." },
    { "en": "Alat Untuk Mengukur Permeabilitas Udara Kain Tekstil?", "id": "Air Permeability Tester." },
    { "en": "Alat Untuk Mengukur Ketahanan Kain Terhadap Rembesan Air?", "id": "Hydrostatic Head Tester." },
    { "en": "Alat Untuk Mengukur Ketahanan Warna Kain Terhadap Gesekan?", "id": "Crockmeter." },
    { "en": "Alat Untuk Menguji Ketahanan Luntur Warna Terhadap Cahaya?", "id": "Light Fastness Tester." },
    { "en": "Alat Untuk Mengukur Tingkat Pilling Pada Kain?", "id": "Pilling Tester." },
    { "en": "Alat Untuk Mengukur Ketebalan Karpet?", "id": "Carpet Thickness Gauge." },
    { "en": "Alat Untuk Mengukur Daya Serap Popok Atau Pembalut?", "id": "Absorbency Tester." },
    { "en": "Alat Untuk Menguji Ketahanan Api Tekstil Vertikal?", "id": "Vertical Flammability Chamber." },
    { "en": "Alat Untuk Mengukur Kandungan Formaldehida Dalam Tekstil?", "id": "Formaldehyde Content Analyzer." },
    { "en": "Alat Untuk Mengukur Nilai pH Pada Permukaan Kain?", "id": "Surface pH Meter." },
    { "en": "Alat Untuk Mengukur Muatan Elektrostatik Pada Kain?", "id": "Electrostatic Voltmeter." },
    { "en": "Alat Untuk Menganalisis Perilaku Termal Serat?", "id": "Differential Thermal Analyzer." },
    { "en": "Alat Untuk Mengukur Kekakuan Kain?", "id": "Stiffness Tester." },
    { "en": "Alat Untuk Mengukur Drapabilitas Atau Tirai Kain?", "id": "Drape Meter." },
    { "en": "Alat Untuk Mengukur Insulasi Termal Pakaian?", "id": "Thermal Manikin." },
    { "en": "Alat Untuk Mengukur Resistansi Uap Air Pakaian?", "id": "Sweating Guarded Hotplate." },
    { "en": "Alat Untuk Mengukur Indeks Perlindungan Ultraviolet (UPF) Kain?", "id": "UPF Analyzer." },
    { "en": "Alat Untuk Mengukur Reflektansi Surya Bahan Atap?", "id": "Solar Reflectometer." },
    { "en": "Alat Untuk Mengukur Emisivitas Termal Suatu Permukaan?", "id": "Emissometer." },
    { "en": "Alat Untuk Mengukur Nilai U (U-Value) Jendela?", "id": "U-Value Measurement System." },
    { "en": "Alat Untuk Mengukur Transmisi Cahaya Tampak Kaca?", "id": "Visible Light Transmittance Meter." },
    { "en": "Alat Untuk Mengukur Koefisien Perolehan Panas Surya (SHGC)?", "id": "Solar Heat Gain Coefficient Meter." },
    { "en": "Alat Untuk Menguji Ketahanan Kaca Terhadap Benturan?", "id": "Pendulum Impact Tester." },
    { "en": "Alat Untuk Mengukur Distorsi Optik Pada Kaca Otomotif?", "id": "Optical Distortion Analyzer." },
    { "en": "Alat Untuk Mengukur Ketebalan Lapisan Antar Kaca Laminasi?", "id": "Laminated Glass Thickness Gauge." },
    { "en": "Alat Untuk Mengukur Tingkat Fragmentasi Kaca Tempered?", "id": "Fragmentation Test System." },
    { "en": "Alat Untuk Mengukur Tegangan Permukaan Pada Kaca?", "id": "Surface Stress Meter." },
    { "en": "Alat Untuk Menguji Adhesi Lapisan Pada Kaca?", "id": "Cross-Cut Adhesion Tester." },
    { "en": "Alat Untuk Mengukur Konduktivitas Termal Bahan Isolasi?", "id": "Heat Flow Meter Apparatus." },
    { "en": "Alat Untuk Mengukur Perilaku Api Bahan Bangunan?", "id": "Cone Calorimeter." },
    { "en": "Alat Untuk Menguji Penyebaran Api Permukaan Material?", "id": "Surface Spread of Flame Apparatus." },
    { "en": "Alat Untuk Mengukur Pelepasan Panas Dari Material?", "id": "Heat Release Rate Apparatus." },
    { "en": "Alat Untuk Menguji Ketahanan Api Dinding Atau Pintu?", "id": "Fire Resistance Furnace." },
    { "en": "Alat Untuk Mengukur Toksisitas Asap Dari Material Terbakar?", "id": "Smoke Toxicity Test Apparatus." },
    { "en": "Alat Untuk Mengukur Potensial Pemanasan Global (GWP) Gas?", "id": "GWP Analyzer." },
    { "en": "Alat Untuk Mengukur Konsentrasi Senyawa Organik Volatil (VOC)?", "id": "VOC Monitor." },
    { "en": "Alat Untuk Mengukur Tingkat Formaldehida Di Udara Dalam Ruangan?", "id": "Formaldehyde Meter." },
    { "en": "Alat Untuk Mengukur Laju Pertukaran Udara Suatu Bangunan?", "id": "Tracer Gas Analyzer." },
    { "en": "Alat Untuk Menguji Kinerja Ventilator Medis?", "id": "Ventilator Tester." },
    { "en": "Alat Untuk Mengukur Aliran Dan Tekanan Gas Medis?", "id": "Medical Gas Flowmeter." },
    { "en": "Alat Untuk Menguji Alarm Pada Peralatan Medis?", "id": "Medical Alarm Tester." },
    { "en": "Alat Untuk Mensimulasikan Sinyal Fisiologis (ECG, SpO2)?", "id": "Patient Simulator." },
    { "en": "Alat Untuk Mengukur Keamanan Listrik Peralatan Medis?", "id": "Electrical Safety Analyzer." },
    { "en": "Alat Untuk Menguji Kinerja Pompa Dialisis?", "id": "Dialysis Machine Analyzer." },
    { "en": "Alat Untuk Mengukur Output Mesin Terapi Ultrasonik?", "id": "Ultrasound Power Meter." },
    { "en": "Alat Untuk Mengukur Tingkat Radiasi Dari Mesin Sinar-X?", "id": "X-Ray Dosimeter." },
    { "en": "Alat Untuk Menguji Kualitas Gambar Radiografi?", "id": "Radiographic Phantom." },
    { "en": "Alat Untuk Mengukur Luminans Tampilan Medis?", "id": "Medical Display Luminance Meter." },
    { "en": "Alat Untuk Mengkalibrasi Pipet Laboratorium?", "id": "Pipette Calibrator." },
    { "en": "Alat Untuk Mengukur Keseimbangan Rotor Centrifuge?", "id": "Centrifuge Rotor Balance." },
    { "en": "Alat Untuk Menguji Suhu Dan Keseragaman Inkubator?", "id": "Incubator Temperature Mapper." },
    { "en": "Alat Untuk Memverifikasi Kinerja Autoklaf?", "id": "Autoclave Validation System." },
    { "en": "Alat Untuk Mengukur Tingkat Kebersihan Permukaan?", "id": "ATP Luminometer." },
    { "en": "Alat Untuk Menguji Integritas Filter HEPA?", "id": "Aerosol Photometer." },
    { "en": "Alat Untuk Mengukur Kelengkungan Kornea Mata?", "id": "Keratometer." },
    { "en": "Alat Untuk Mengukur Aliran Udara Dengan Memvisualisasikan Perbedaan Kepadatan?", "id": "Schlieren Imaging System." },
    { "en": "Alat Untuk Mengukur Impedansi Akustik Dan Penyerapan Suara Material?", "id": "Impedance Tube." },
    { "en": "Alat Untuk Menentukan Resep Lensa Kacamata Yang Tepat?", "id": "Phoropter." },
    { "en": "Alat Untuk Mengukur Titik Pelunakan Material Termoplastik?", "id": "Vicat Softening Point Apparatus." },
    { "en": "Alat Untuk Mengukur Mobilitas Membran Timpani Telinga?", "id": "Tympanometer." },
    { "en": "Alat Untuk Mengukur Panjang Saluran Akar Gigi?", "id": "Apex Locator." },
    { "en": "Alat Untuk Memvisualisasikan Sumber Suara?", "id": "Acoustic Camera." },
    { "en": "Alat Untuk Mengukur Kecepatan Medan Aliran Fluida Secara Instan?", "id": "Particle Image Velocimetry System." },
    { "en": "Alat Untuk Memeriksa Retina Dan Fundus Mata?", "id": "Fundus Camera." },
    { "en": "Alat Untuk Mengukur Torsi Yang Dibutuhkan Untuk Mencampur Polimer?", "id": "Torque Rheometer." },
    { "en": "Alat Untuk Mengukur Emisi Otoacoustic Dari Telinga Dalam?", "id": "OAE Analyzer." },
    { "en": "Alat Untuk Menguji Vitalitas Pulpa Gigi?", "id": "Pulp Tester." },
    { "en": "Alat Untuk Mengukur Intensitas Cahaya Dari Lampu Polimerisasi Gigi?", "id": "Curing Light Meter." },
    { "en": "Alat Untuk Mengukur Kesalahan Refraksi Mata Secara Objektif?", "id": "Retinoscope." },
    { "en": "Alat Untuk Mengukur Karakteristik Penyerapan Air Tanah?", "id": "Pressure Plate Extractor." },
    { "en": "Alat Untuk Mengukur Parameter Bio-Reaktor (pH, O2, Suhu)?", "id": "Bioreactor Sensor Suite." },
    { "en": "Alat Untuk Menstimulasi Struktur Resonansi Mekanis?", "id": "Modal Analysis Hammer." },
    { "en": "Alat Untuk Mengukur Sudut Pandang Periferal Seseorang?", "id": "Perimeter." },
    { "en": "Alat Untuk Mengukur Tekanan Di Dalam Mata (Glaukoma)?", "id": "Applanation Tonometer." },
    { "en": "Alat Untuk Menganalisis Dan Mengukur Bentuk Gigi?", "id": "Dental Surveyor." },
    { "en": "Alat Untuk Mengukur Kekuatan Gigitan Pasien?", "id": "Gnathodynamometer." },
    { "en": "Alat Untuk Mengukur Warna Gigi Secara Digital?", "id": "Dental Spectrophotometer." },
    { "en": "Alat Untuk Mengukur Tingkat Abrasi Enamel Gigi?", "id": "Profilometer." },
    { "en": "Alat Untuk Mengukur Ketebalan Kornea?", "id": "Pachymeter." },
    { "en": "Alat Untuk Menganalisis Topografi Kornea?", "id": "Corneal Topographer." },
    { "en": "Alat Untuk Mengukur Panjang Aksial Bola Mata?", "id": "A-Scan Biometer." },
    { "en": "Alat Untuk Mengukur Jumlah Sel Endotel Kornea?", "id": "Specular Microscope." },
    { "en": "Alat Untuk Mengukur Gerakan Dan Penjajaran Mata?", "id": "Synoptophore." },
    { "en": "Alat Untuk Mendeteksi Buta Warna?", "id": "Anomaloscope." },
    { "en": "Alat Untuk Mengukur Respons Retina Terhadap Stimulus Cahaya?", "id": "Electroretinograph." },
    { "en": "Alat Untuk Mengukur Ambang Batas Sensitivitas Kontras Visual?", "id": "Contrast Sensitivity Tester." },
    { "en": "Alat Untuk Mengukur Tingkat Air Mata Di Permukaan Mata?", "id": "Tear Film Osmometer." },
    { "en": "Alat Untuk Menganalisis Kelenjar Meibom?", "id": "Meibographer." },
    { "en": "Alat Untuk Menghitung Jumlah Sel Secara Otomatis?", "id": "Automated Cell Counter." },
    { "en": "Alat Untuk Mengukur Efisiensi Transfer Gen?", "id": "Electroporator." },
    { "en": "Alat Untuk Mengukur Laju Metabolisme Seluler?", "id": "Seahorse XF Analyzer." },
    { "en": "Alat Untuk Memisahkan Molekul Berdasarkan Ukuran Dan Muatan?", "id": "Gel Electrophoresis System." },
    { "en": "Alat Untuk Mendeteksi Dan Mengukur Protein Spesifik?", "id": "Western Blot Imager." },
    { "en": "Alat Untuk Mengamplikasi Segmen DNA?", "id": "Thermal Cycler." },
    { "en": "Alat Untuk Mengukur Interaksi Antar Protein?", "id": "Yeast Two-Hybrid System." },
    { "en": "Alat Untuk Mengukur Kekuatan Ikatan Sel Tunggal?", "id": "Biomembrane Force Probe." },
    { "en": "Alat Untuk Mengukur Suhu Transisi Fase Lipid?", "id": "Differential Scanning Microcalorimeter." },
    { "en": "Alat Untuk Mengukur Aktivitas Enzim Secara Kinetik?", "id": "Enzyme Kinetics Analyzer." },
    { "en": "Alat Untuk Mengukur Potensial Membran Sel?", "id": "Patch Clamp Amplifier." },
    { "en": "Alat Untuk Mengurutkan Sel Berdasarkan Karakteristiknya?", "id": "Fluorescence-Activated Cell Sorter (FACS)." },
    { "en": "Alat Untuk Menciptakan Dan Menganalisis Mikrolingkungan Sel?", "id": "Microfluidic Device." },
    { "en": "Alat Untuk Mengukur Tingkat Kematian Sel (Apoptosis)?", "id": "Annexin V Assay." },
    { "en": "Alat Untuk Menganalisis Kromosom?", "id": "Karyotyping System." },
    { "en": "Alat Untuk Mengukur Laju Sintesis Protein?", "id": "Ribosome Profiling System." },
    { "en": "Alat Untuk Menganalisis Komposisi Mineralogi Batuan?", "id": "Petrographic Microscope." },
    { "en": "Alat Untuk Mengukur Suhu Inklusi Fluida Dalam Mineral?", "id": "Fluid Inclusion Microthermometry Stage." },
    { "en": "Alat Untuk Menganalisis Komposisi Kimia Mineral Skala Mikro?", "id": "Electron Microprobe." },
    { "en": "Alat Untuk Mengukur Orientasi Kristal Dalam Batuan?", "id": "Electron Backscatter Diffraction (EBSD) System." },
    { "en": "Alat Untuk Mengukur Usia Batuan Menggunakan Peluruhan Radioaktif?", "id": "Mass Spectrometer." },
    { "en": "Alat Untuk Mengukur Sifat Magnetik Purba Batuan?", "id": "Paleomagnetic Magnetometer." },
    { "en": "Alat Untuk Menganalisis Struktur Internal Fosil?", "id": "Micro-CT Scanner." },
    { "en": "Alat Untuk Mengukur Kepadatan Sejati Butiran Tanah?", "id": "Pycnometer." },
    { "en": "Alat Untuk Menentukan Batas Plastis Dan Batas Cair Tanah?", "id": "Atterberg Limits Test Set." },
    { "en": "Alat Untuk Mengukur Kepadatan Relatif Tanah Berbutir?", "id": "Vibrating Table." },
    { "en": "Alat Untuk Mengukur Rasio Daya Dukung Tanah (CBR)?", "id": "CBR Test Machine." },
    { "en": "Alat Untuk Mengukur Pemuaian Tanah Akibat Air?", "id": "Swell Test Apparatus." },
    { "en": "Alat Untuk Mengukur Permeabilitas Tanah Di Lapangan?", "id": "Infiltrometer." },
    { "en": "Alat Untuk Mengukur Tegangan Efektif Dalam Tanah?", "id": "Tensiometer." },
    { "en": "Alat Untuk Menganalisis Ukuran Butiran Tanah?", "id": "Hydrometer." },
    { "en": "Alat Untuk Mengukur Kandungan Organik Tanah?", "id": "Loss on Ignition Furnace." },
    { "en": "Alat Untuk Mengukur pH Dan Salinitas Tanah?", "id": "Soil pH/EC Meter." },
    { "en": "Alat Untuk Memisahkan Partikel Tanah Berdasarkan Ukuran?", "id": "Sieve Shaker." },
    { "en": "Alat Untuk Memadatkan Sampel Tanah Di Laboratorium?", "id": "Proctor Compaction Mold." },
    { "en": "Alat Untuk Mengukur Ketahanan Geser Langsung Tanah?", "id": "Direct Shear Box." },
    { "en": "Alat Untuk Mengukur Viskositas Suspensi Pengeboran?", "id": "Marsh Funnel Viscometer." },
    { "en": "Alat Untuk Mengukur Kepadatan Lumpur Pengeboran?", "id": "Mud Balance." },
    { "en": "Alat Untuk Mengukur Kandungan Pasir Dalam Lumpur Pengeboran?", "id": "Sand Content Kit." },
    { "en": "Alat Untuk Mengukur Sifat Filtrasi Lumpur Pengeboran?", "id": "Filter Press." },
    { "en": "Alat Untuk Mengukur Sifat Reologi Fluida Pengeboran?", "id": "Rotational Viscometer." },
    { "en": "Alat Untuk Mengukur Pelumasan Fluida Pengeboran?", "id": "Lubricity Tester." },
    { "en": "Alat Untuk Mengukur Tegangan Permukaan Cairan?", "id": "Du Noüy Ring Tensiometer." },
    { "en": "Alat Untuk Mengukur Tekanan Kapiler Batuan Reservoir?", "id": "Porous Plate Apparatus." },
    { "en": "Alat Untuk Menganalisis Ukuran Pori Batuan Inti?", "id": "Core Plug Porosimeter." },
    { "en": "Alat Untuk Mengukur Permeabilitas Batuan Inti?", "id": "Core Plug Permeameter." },
    { "en": "Alat Untuk Mengukur Saturasi Fluida Dalam Sampel Batuan?", "id": "Retort Kit." },
    { "en": "Alat Untuk Mengukur Wettabilitas Batuan Reservoir?", "id": "Contact Angle Goniometer." },
    { "en": "Alat Untuk Mensimulasikan Kondisi Aliran Reservoir?", "id": "Core Flooding System." },
    { "en": "Alat Untuk Mengukur Titik Tuang Minyak Mentah?", "id": "Pour Point Tester." },
    { "en": "Alat Untuk Mengukur Kandungan Sedimen Dan Air Minyak Mentah?", "id": "Centrifuge Tube." },
    { "en": "Alat Untuk Mengukur Titik Asap Bahan Bakar Kerosin?", "id": "Smoke Point Lamp." },
    { "en": "Alat Untuk Mengukur Angka Setana Bahan Bakar Diesel?", "id": "Cetane Number Engine." },
    { "en": "Alat Untuk Mengukur Angka Oktana Bensin?", "id": "Octane Rating Engine." },
    { "en": "Alat Untuk Mengukur Korosi Strip Tembaga Oleh Produk Minyak?", "id": "Copper Strip Corrosion Test Bomb." },
    { "en": "Alat Untuk Mengukur Stabilitas Oksidasi Bensin?", "id": "Oxidation Stability Apparatus." },
    { "en": "Alat Untuk Mengukur Tekanan Uap Reid (RVP) Bensin?", "id": "RVP Test Cylinder." },
    { "en": "Alat Untuk Melakukan Distilasi Produk Minyak Bumi?", "id": "Atmospheric Distillation Apparatus." },
    { "en": "Alat Untuk Mengukur Viskositas Kinematik Cairan Transparan?", "id": "Capillary Tube Viscometer." },
    { "en": "Alat Untuk Mengukur Kepadatan Cairan Menggunakan Tabung-U?", "id": "Digital Density Meter." },
    { "en": "Alat Untuk Mengukur Kandungan Sulfur Dalam Bahan Bakar?", "id": "X-Ray Fluorescence (XRF) Sulfur Analyzer." },
    { "en": "Alat Untuk Menganalisis Komposisi Rinci Hidrokarbon?", "id": "Detailed Hydrocarbon Analyzer (DHA)." }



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
