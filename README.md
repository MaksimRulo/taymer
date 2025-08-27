<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <title>Таймер со списком</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f5f5f5;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
    }
    .container {
      background: #fff;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      width: 400px;
    }
    h1 {
      text-align: center;
      font-size: 20px;
    }
    input, button {
      margin: 5px 0;
      padding: 8px;
      width: 100%;
      border-radius: 8px;
      border: 1px solid #ccc;
    }
    ul {
      margin-top: 15px;
      padding: 0;
      list-style: none;
      display: flex;
      flex-direction: column;
    }
    li {
      padding: 8px;
      background: #eee;
      margin: 5px 0;
      border-radius: 6px;
      display: flex;
      align-items: center;
      transition: all 0.3s;
    }
    li.finished {
      background: #ccc;
      color: #555;
      order: 999;
    }
    .nickname {
      flex: 1;
    }
    .time {
      font-weight: bold;
      margin-left: 10px;
    }
    .addTimeBtn, .confirmBtn {
      margin-left: 10px;
      cursor: pointer;
      font-weight: bold;
      user-select: none;
      padding: 2px 6px;
      border-radius: 4px;
    }
    .addTimeBtn { background: #4CAF50; color: white; }
    .confirmBtn { background: #2196F3; color: white; display: none; }
    .removeBtn {
      margin-right: 10px;
      cursor: pointer;
      color: red;
      font-weight: bold;
      user-select: none;
    }
    .tempInput {
      width: 60px;
      margin-left: 10px;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Список таймеров</h1>
    <input type="text" id="nickname" placeholder="Введите ник">
    <input type="number" id="minutesInput" placeholder="Введите минуты">
    <button onclick="addTimer()">Добавить</button>
    <ul id="list"></ul>
  </div>

  <audio id="alarmSound">
    <source src="https://www.soundjay.com/button/sounds/button-4.mp3" type="audio/mpeg">
  </audio>

  <script>
    const timers = [];

    function addTimer() {
      const nickname = document.getElementById('nickname').value.trim();
      const minutes = parseInt(document.getElementById('minutesInput').value);
      if (!nickname || isNaN(minutes) || minutes <= 0) {
        return alert('Введите ник и время!');
      }

      const endTime = Date.now() + minutes * 60000;
      const li = document.createElement('li');

      const removeBtn = document.createElement('span');
      removeBtn.textContent = '✖';
      removeBtn.className = 'removeBtn';
      removeBtn.onclick = (e) => {
        e.stopPropagation();
        const idx = timers.findIndex(t => t.li === li);
        if (idx > -1) timers.splice(idx, 1);
        li.remove();
      };

      const nameSpan = document.createElement('span');
      nameSpan.textContent = nickname;
      nameSpan.className = 'nickname';

      const timeSpan = document.createElement('span');
      timeSpan.className = 'time';

      const addTimeBtn = document.createElement('span');
      addTimeBtn.textContent = '+';
      addTimeBtn.className = 'addTimeBtn';

      const tempInput = document.createElement('input');
      tempInput.type = 'number';
      tempInput.placeholder = 'мин';
      tempInput.className = 'tempInput';
      tempInput.style.display = 'none';

      const confirmBtn = document.createElement('span');
      confirmBtn.textContent = '✔';
      confirmBtn.className = 'confirmBtn';

      addTimeBtn.onclick = () => {
        tempInput.style.display = 'inline-block';
        confirmBtn.style.display = 'inline-block';
        addTimeBtn.style.display = 'none';
      };

      confirmBtn.onclick = () => {
        const addMinutes = parseInt(tempInput.value);
        if (!isNaN(addMinutes) && addMinutes > 0) {
          const timer = timers.find(t => t.li === li);
          if (timer) {
            timer.endTime += addMinutes * 60000;
            timer.done = false;
            li.classList.remove('finished');
            li.style.color = '';
          }
        }
        tempInput.style.display = 'none';
        confirmBtn.style.display = 'none';
        addTimeBtn.style.display = 'inline-block';
        tempInput.value = '';
      };

      li.appendChild(removeBtn);
      li.appendChild(nameSpan);
      li.appendChild(timeSpan);
      li.appendChild(addTimeBtn);
      li.appendChild(tempInput);
      li.appendChild(confirmBtn);

      document.getElementById('list').appendChild(li);
      timers.push({ li, name: nickname, endTime, timeSpan, done: false });

      document.getElementById('nickname').value = '';
      document.getElementById('minutesInput').value = '';
    }

    function playAlarm() {
      const sound = document.getElementById('alarmSound');
      sound.currentTime = 0;
      sound.play();
      let count = 1;
      const interval = setInterval(() => {
        sound.currentTime = 0;
        sound.play();
        count++;
        if (count >= 5) clearInterval(interval);
      }, 2000);
    }

    setInterval(() => {
      const now = Date.now();
      timers.forEach(t => {
        const remaining = t.endTime - now;
        if (remaining <= 0) {
          if (!t.done) {
            t.timeSpan.textContent = ' КОНЧИЛОСЬ';
            t.li.classList.add('finished');
            t.li.style.color = '#555';
            t.li.parentNode.appendChild(t.li);
            playAlarm();
            t.done = true;
          }
        } else {
          const mins = Math.floor(remaining / 60000);
          const secs = Math.floor((remaining % 60000) / 1000);
          t.timeSpan.textContent = ` ${mins}м ${secs}с`;
        }
      });
    }, 1000);
  </script>
</body>
</html>
