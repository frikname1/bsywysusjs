app = Flask(name)

def init_db():
    conn = sqlite3.connect('game.db')
    cursor = conn.cursor()
    cursor.execute('''CREATE TABLE IF NOT EXISTS users
                  (user_id INTEGER PRIMARY KEY, username TEXT, balance REAL, mining_power REAL)''')
    cursor.execute('''CREATE TABLE IF NOT EXISTS lottery
                  (id INTEGER PRIMARY KEY, participants TEXT, winner_id INTEGER, amount REAL)''')
    conn.commit()
    conn.close()

init_db()

@app.route('/')
def index():
    user_id = request.args.get('user_id')
    username = request.args.get('username')
    
    # Регистрируем пользователя, если его нет
    conn = sqlite3.connect('game.db')
    cursor = conn.cursor()
    cursor.execute("INSERT OR IGNORE INTO users (user_id, username, balance, mining_power) VALUES (?, ?, 0, 1)",
                   (user_id, username))
    conn.commit()
    conn.close()
    
    return render_template('index.html', user_id=user_id, username=username)

@app.route('/api/mine', methods=['POST'])
def mine():
    data = request.json
    user_id = data['user_id']
    
    conn = sqlite3.connect('game.db')
    cursor = conn.cursor()
    cursor.execute("SELECT mining_power FROM users WHERE user_id=?", (user_id,))
    mining_power = cursor.fetchone()[0]
    
    earned = mining_power
    cursor.execute("UPDATE users SET balance = balance + ? WHERE user_id = ?", (earned, user_id))
    conn.commit()
    conn.close()
    
    return jsonify({'success': True, 'earned': earned})

@app.route('/api/top')
def top():
    conn = sqlite3.connect('game.db')
    cursor = conn.cursor()
    cursor.execute("SELECT username, balance FROM users ORDER BY balance DESC LIMIT 30")
    top_players = cursor.fetchall()
    conn.close()
    
    return jsonify(top_players)

if name == 'main':
    app.run(debug=True)
    <!DOCTYPE html>
<html>
<head>
    <title>Bytecoin Miner</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        body { font-family: Arial, sans-serif; background: #1a1a1a; color: white; }
        .container { max-width: 600px; margin: 0 auto; padding: 20px; }
        .coin { font-size: 48px; text-align: center; margin: 20px 0; cursor: pointer; }
        .stats { display: flex; justify-content: space-around; margin: 20px 0; }
        .btn { background: #4CAF50; color: white; border: none; padding: 10px 20px; margin: 5px; border-radius: 5px; cursor: pointer; }
    </style>
</head>
<body>
    <div class="container">
        <h1>🚀 Салам, майнер!</h1>
        <p>Bytecoin ждёт: кликай, собирай, топай в рейтинге.</p>
        
        <div class="coin" id="coin">🪙</div>
        
        <div class="stats">
            <div>Баланс: <span id="balance">0</span> Bytecoin</div>
            <div>Мощность: <span id="power">1</span></div>
        </div>
        
        <button class="btn" onclick="showTop()">🏆 Топ игроков</button>
        <button class="btn" onclick="showShop()">🛍 Магазин</button>
        <button class="btn" onclick="showTransfer()">💸 Перевести</button>
        
        <div id="topList" style="display:none;"></div>
        <div id="shop" style="display:none;"></div>
        <div id="transfer" style="display:none;"></div>
    </div>

    <script>
        const user_id = new URLSearchParams(window.location.search).get('user_id');
        
        // Обновляем баланс
        function updateBalance() {
            fetch(/api/balance?user_id=${user_id})
                .then(r => r.json())
                .then(data => {
                    document.getElementById('balance').textContent = data.balance;
                    document.getElementById('power').textContent = data.power;
                });
        }
        
        // Майнинг
        document.getElementById('coin').addEventListener('click', () => {
            fetch('/api/mine', {
                method: 'POST',
                headers: {'Content-Type': 'application/json'},
                body: JSON.stringify({user_id: user_id})
            })
            .then(r => r.json())
            .then(data => {
                alert(Вы заработали ${data.earned} Bytecoin!);
                updateBalance();
            });
        });
        
        // Топ игроков
        function showTop() {
            fetch('/api/top')
                .then(r => r.json())
                .then(players => {
                    let html = '<h3>🏆 Топ 30 игроков:</h3><ol>';
                    players.forEach(p => html += <li>${p[0]}: ${p[1]} Bytecoin</li>);
                    html += '</ol>';
                    document.getElementById('topList').innerHTML = html;
                    document.getElementById('topList').style.display = 'block';
                });
        }
        
        updateBalance();
    </script>
</body>
</html>
