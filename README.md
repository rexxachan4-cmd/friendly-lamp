# friendly-lamp
Dibuat untuk mendaftarkan orang yang mau di roblox
```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pendaftaran Keluarga Asteria</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@700&family=Quicksand:wght@500;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --forest-dark: #0a1a14;
            --forest-mid: #143326;
            --gold: #d4af37;
            --sky-blue: #3b82f6;
        }

        body {
            background-color: var(--forest-dark);
            background-image: linear-gradient(rgba(10, 26, 20, 0.85), rgba(10, 26, 20, 0.85)), 
                              url('https://images.unsplash.com/photo-1511497584788-876760111969?auto=format&fit=crop&q=80&w=2000');
            background-size: cover;
            background-attachment: fixed;
            font-family: 'Quicksand', sans-serif;
            color: #f8fafc;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .forest-card {
            background: rgba(20, 51, 38, 0.3);
            backdrop-filter: blur(20px);
            border: 1px solid rgba(212, 175, 55, 0.2);
            border-radius: 40px;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
            width: 100%;
            max-width: 480px;
            padding: 50px 40px;
            position: relative;
        }

        h1 {
            font-family: 'Cinzel', serif;
            color: var(--gold);
            text-shadow: 0 0 15px rgba(212, 175, 55, 0.3);
        }

        .input-bar {
            width: 100%;
            background: rgba(0, 0, 0, 0.4);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 16px;
            padding: 14px 20px;
            color: white;
            outline: none;
            transition: all 0.3s ease;
        }

        .input-bar:focus {
            border-color: var(--gold);
            background: rgba(0, 0, 0, 0.6);
        }

        label {
            display: block;
            font-size: 0.75rem;
            font-weight: 700;
            color: var(--gold);
            margin-bottom: 6px;
            margin-left: 4px;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .btn-submit {
            background: var(--gold);
            color: var(--forest-dark);
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 2px;
            padding: 18px;
            width: 100%;
            border-radius: 16px;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            margin-top: 20px;
        }

        .btn-submit:hover {
            transform: scale(1.02);
            background: #f1c40f;
            box-shadow: 0 0 30px rgba(212, 175, 55, 0.4);
        }

        .result-container {
            display: none;
            animation: fadeIn 0.8s ease-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .status-icon {
            font-size: 100px;
            line-height: 1;
            margin-bottom: 20px;
            display: inline-block;
        }

        #timer-display {
            font-family: 'Cinzel', serif;
            font-size: 4rem;
            color: var(--gold);
            margin: 20px 0;
        }

        .loader {
            width: 48px;
            height: 48px;
            border: 3px solid var(--gold);
            border-bottom-color: transparent;
            border-radius: 50%;
            display: inline-block;
            box-sizing: border-box;
            animation: rotation 1s linear infinite;
        }

        @keyframes rotation {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body>

    <div class="forest-card text-center">
        <!-- Bagian Form -->
        <div id="form-box">
            <h1 class="text-3xl mb-1 uppercase tracking-tighter">Asteria</h1>
            <p class="text-xs text-slate-400 mb-8 font-bold tracking-widest uppercase">Selamat datang di pendaftaran Keluarga Asteria!</p>
            
            <form id="pendaftaranForm" class="space-y-5 text-left">
                <div>
                    <label>Nama Lengkap</label>
                    <input type="text" required class="input-bar" placeholder="Nama jiwamu...">
                </div>
                <div>
                    <label>Umur</label>
                    <input type="number" required class="input-bar" placeholder="Jumlah musim yang terlewati...">
                </div>
                <div>
                    <label>Hobi</label>
                    <input type="text" required class="input-bar" placeholder="Apa yang kamu cintai?">
                </div>
                <div>
                    <label>Sifat</label>
                    <input type="text" required class="input-bar" placeholder="Deskripsikan dirimu...">
                </div>
                
                <button type="submit" class="btn-submit">Kirim Sekarang</button>
            </form>
        </div>

        <!-- Bagian Tunggu -->
        <div id="waiting-box" class="hidden py-10">
            <span class="loader mb-6"></span>
            <h2 class="text-xl font-bold text-white mb-2 uppercase tracking-wide">Meninjau Kelayakan...</h2>
            <p class="text-sm text-slate-400">Roh hutan sedang berbisik untukmu.</p>
            <div id="timer-display">5</div>
        </div>

        <!-- Bagian Hasil -->
        <div id="result-box" class="result-container py-6">
            <div id="result-content"></div>
            <button onclick="location.reload()" class="mt-10 text-xs font-bold text-slate-400 hover:text-white uppercase tracking-widest border-b border-slate-600 transition-all">
                Coba lagi nanti
            </button>
        </div>
    </div>

    <script>
        const formBox = document.getElementById('form-box');
        const waitingBox = document.getElementById('waiting-box');
        const resultBox = document.getElementById('result-box');
        const resultContent = document.getElementById('result-content');
        const timerDisplay = document.getElementById('timer-display');
        const form = document.getElementById('pendaftaranForm');

        form.addEventListener('submit', function(e) {
            e.preventDefault();

            // Sembunyikan form, tampilkan loading
            formBox.classList.add('hidden');
            waitingBox.classList.remove('hidden');

            // Countdown 5 detik
            let seconds = 5;
            const countdown = setInterval(() => {
                seconds--;
                timerDisplay.innerText = seconds;
                if (seconds <= 0) {
                    clearInterval(countdown);
                    generateResult();
                }
            }, 1000);
        });

        function generateResult() {
            waitingBox.classList.add('hidden');
            resultBox.style.display = 'block';

            // Probabilitas: 10% Diterima (0.1)
            const randomChance = Math.random();
            const isAccepted = randomChance <= 0.1;

            if (isAccepted) {
                resultContent.innerHTML = `
                    <div class="status-icon" style="color: var(--gold)">🏆</div>
                    <h2 class="text-2xl font-black text-white mb-2 uppercase tracking-tight">Selamat Anda Diterima!</h2>
                    <p class="text-sm text-yellow-200/70">Cahaya emas hutan menyambut kehadiranmu di Keluarga Asteria.</p>
                `;
            } else {
                resultContent.innerHTML = `
                    <div class="status-icon" style="color: var(--sky-blue)">✖</div>
                    <h2 class="text-2xl font-black text-white mb-2 uppercase tracking-tight">Maaf kamu tidak diterima :(</h2>
                    <p class="text-sm text-blue-300/60">Elemen jiwamu belum selaras dengan akar Keluarga Asteria saat ini.</p>
                `;
            }
        }
    </script>
</body>
</html>

```
