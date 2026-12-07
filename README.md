# ingilizce
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#121212">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <title>CS İngilizce Kelime Oyunu</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background-color: #121212;
            color: #ffffff;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .app-container {
            width: 100%;
            max-width: 420px;
            display: flex;
            flex-direction: column;
            gap: 24px;
        }

        .top-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 4px;
        }

        .counter {
            color: #bbbbbb;
            font-size: 18px;
            font-weight: 700;
        }

        .score {
            color: #4caf50;
            font-size: 20px;
            font-weight: 700;
        }

        .word-card {
            background-color: #1e1e1e;
            border-radius: 16px;
            height: 180px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 20px;
            text-align: center;
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
            border: 1px solid #2a2a2a;
        }

        .card-subtitle {
            color: #888888;
            font-size: 14px;
            margin-bottom: 12px;
        }

        .word-text {
            color: #ffffff;
            font-size: 30px;
            font-weight: 800;
            letter-spacing: 0.5px;
        }

        .options-container {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .option-btn {
            background-color: #2c2c2c;
            color: #ffffff;
            border: none;
            border-radius: 12px;
            height: 60px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.1s ease, background-color 0.2s ease;
            padding: 0 16px;
        }

        .option-btn:active {
            transform: scale(0.98);
        }

        .option-btn:disabled {
            cursor: default;
        }

        .correct {
            background-color: #2e7d32 !important;
        }

        .wrong {
            background-color: #c62828 !important;
        }

        /* Oyun Bitti Modal */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.85);
            display: none;
            justify-content: center;
            align-items: center;
            padding: 20px;
            z-index: 100;
        }

        .modal-box {
            background: #1e1e1e;
            padding: 32px 24px;
            border-radius: 16px;
            text-align: center;
            width: 100%;
            max-width: 340px;
            border: 1px solid #333;
        }

        .modal-title {
            font-size: 24px;
            font-weight: 800;
            margin-bottom: 12px;
        }

        .modal-score {
            font-size: 18px;
            color: #bbbbbb;
            margin-bottom: 24px;
        }

        .restart-btn {
            background-color: #4caf50;
            color: #ffffff;
            border: none;
            border-radius: 10px;
            padding: 14px 28px;
            font-size: 16px;
            font-weight: 700;
            width: 100%;
            cursor: pointer;
        }
    </style>
</head>
<body>

<div class="app-container">
    <div class="top-bar">
        <span class="counter" id="tvSoruSayaci">Soru: 1 / 40</span>
        <span class="score" id="tvPuan">Puan: 0</span>
    </div>

    <div class="word-card">
        <div class="card-subtitle">Bu terimin Türkçe karşılığı nedir?</div>
        <div class="word-text" id="tvKelime">ALGORITHM</div>
    </div>

    <div class="options-container" id="optionsContainer">
        <button class="option-btn" onclick="cevabiKontrolEt(this)">Seçenek 1</button>
        <button class="option-btn" onclick="cevabiKontrolEt(this)">Seçenek 2</button>
        <button class="option-btn" onclick="cevabiKontrolEt(this)">Seçenek 3</button>
        <button class="option-btn" onclick="cevabiKontrolEt(this)">Seçenek 4</button>
    </div>
</div>

<div class="modal-overlay" id="gameOverModal">
    <div class="modal-box">
        <div class="modal-title">Test Tamamlandı!</div>
        <div class="modal-score" id="finalScoreText">Toplam Puanın: 0 / 400</div>
        <button class="restart-btn" onclick="oyunuBaslat()">Tekrar Oyna</button>
    </div>
</div>

<script>
    const kelimeler = [
        { en: "Algorithm", tr: "Algoritma" },
        { en: "Compiler", tr: "Derleyici" },
        { en: "Database", tr: "Veritabanı" },
        { en: "Variable", tr: "Değişken" },
        { en: "Loop", tr: "Döngü" },
        { en: "Debugging", tr: "Hata Ayıklama" },
        { en: "Bandwidth", tr: "Bant Genişliği" },
        { en: "Firewall", tr: "Güvenlik Duvarı" },
        { en: "Encryption", tr: "Şifreleme" },
        { en: "Motherboard", tr: "Anakart" },
        { en: "Hardware", tr: "Donanım" },
        { en: "Software", tr: "Yazılım" },
        { en: "Operating System", tr: "İşletim Sistemi" },
        { en: "Network", tr: "Ağ" },
        { en: "Server", tr: "Sunucu" },
        { en: "Client", tr: "İstemci" },
        { en: "Artificial Intelligence", tr: "Yapay Zeka" },
        { en: "Cloud Computing", tr: "Bulut Bilişim" },
        { en: "Source Code", tr: "Kaynak Kod" },
        { en: "Syntax", tr: "Söz Dizimi" },
        { en: "Framework", tr: "Çatı / İskelet Yapı" },
        { en: "Interface", tr: "Arayüz" },
        { en: "Array", tr: "Dizi" },
        { en: "Function", tr: "Fonksiyon / İşlev" },
        { en: "Inheritance", tr: "Kalıtım / Miras Alma" },
        { en: "Polymorphism", tr: "Çok Biçimlilik" },
        { en: "Encapsulation", tr: "Kapsülleme" },
        { en: "Query", tr: "Sorgu" },
        { en: "Cache", tr: "Önbellek" },
        { en: "Latency", tr: "Gecikme Süresi" },
        { en: "Protocol", tr: "İletişim Kuralı" },
        { en: "Router", tr: "Yönlendirici" },
        { en: "Switch", tr: "Ağ Anahtarı" },
        { en: "Subnet", tr: "Alt Ağ" },
        { en: "Virtual Machine", tr: "Sanal Makine" },
        { en: "Open Source", tr: "Açık Kaynak" },
        { en: "Repository", tr: "Kod Deposu" },
        { en: "Deployment", tr: "Yayına Alma / Dağıtım" },
        { en: "Malware", tr: "Zararlı Yazılım" },
        { en: "Authentication", tr: "Kimlik Doğrulama" }
    ];

    let kalanSorular = [];
    let puan = 0;
    let cozulenSoru = 0;
    let suAnkiDogruCevap = "";

    const tvPuan = document.getElementById("tvPuan");
    const tvSoruSayaci = document.getElementById("tvSoruSayaci");
    const tvKelime = document.getElementById("tvKelime");
    const butonlar = document.querySelectorAll(".option-btn");
    const modal = document.getElementById("gameOverModal");
    const finalScoreText = document.getElementById("finalScoreText");

    function karistir(dizi) {
        for (let i = dizi.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [dizi[i], dizi[j]] = [dizi[j], dizi[i]];
        }
        return dizi;
    }

    function oyunuBaslat() {
        puan = 0;
        cozulenSoru = 0;
        kalanSorular = karistir([...kelimeler]);
        tvPuan.textContent = "Puan: 0";
        modal.style.display = "none";
        yeniSoruYukle();
    }

    function yeniSoruYukle() {
        if (kalanSorular.length === 0) {
            finalScoreText.textContent = `Toplam Puanın: ${puan} / ${kelimeler.length * 10}`;
            modal.style.display = "flex";
            return;
        }

        cozulenSoru++;
        tvSoruSayaci.textContent = `Soru: ${cozulenSoru} / ${kelimeler.length}`;

        const aktifSoru = kalanSorular.pop();
        tvKelime.textContent = aktifSoru.en;
        suAnkiDogruCevap = aktifSoru.tr;

        let secenekler = [suAnkiDogruCevap];
        while (secenekler.length < 4) {
            const rastgele = kelimeler[Math.floor(Math.random() * kelimeler.length)].tr;
            if (!secenekler.includes(rastgele)) {
                secenekler.push(rastgele);
            }
        }

        secenekler = karistir(secenekler);

        butonlar.forEach((btn, index) => {
            btn.textContent = secenekler[index];
            btn.classList.remove("correct", "wrong");
            btn.disabled = false;
        });
    }

    function cevabiKontrolEt(tiklananButon) {
        butonlar.forEach(btn => btn.disabled = true);

        if (tiklananButon.textContent === suAnkiDogruCevap) {
            tiklananButon.classList.add("correct");
            puan += 10;
            tvPuan.textContent = `Puan: ${puan}`;
        } else {
            tiklananButon.classList.add("wrong");
            butonlar.forEach(btn => {
                if (btn.textContent === suAnkiDogruCevap) {
                    btn.classList.add("correct");
                }
            });
        }

        setTimeout(yeniSoruYukle, 1000);
    }

    oyunuBaslat();
</script>

</body>
</html>
