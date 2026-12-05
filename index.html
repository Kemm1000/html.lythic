<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Chữ chạy</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html, body { height: 100%; overflow: hidden; background: #000; font-family: sans-serif; }
  #bg { position: fixed; inset: 0; width: 100%; height: 100%; object-fit: cover; filter: brightness(0.45); }
  #text { position: fixed; inset: 0; display: flex; flex-wrap: wrap; align-content: center; justify-content: center; gap: 0 0.3em; padding: 20px; text-align: center; color: #fff; font-size: 22px; text-shadow: 0 2px 8px #000; }
  span { opacity: 0; transition: opacity 0.2s; }
  span.on { opacity: 1; }
  span.nhan { color: #e8232a; }
  #text.xanhto { font: italic 56px serif; color: #a8d4ee; }
  #text.doto { font-size: 52px; font-weight: bold; color: #e8232a; }
  #text.hongto { font-size: 48px; font-weight: bold; color: #ff4fa8; }
  #text.xanh { font-family: serif; font-size: 28px; color: #dfe6ff; text-shadow: 0 0 10px #4a6bff; }
  #btn { position: fixed; left: 50%; top: 50%; transform: translate(-50%, -50%); z-index: 2; padding: 15px 40px; font-size: 20px; color: #fff; background: rgba(0,0,0,0.6); border: 1px solid #fff; border-radius: 30px; }
</style>
</head>
<body>
<img id="bg" src="e280393eeee128d9bf8916bac75866f4.jpg" alt="">
<div id="text"></div>
<button id="btn">▶ Bấm để phát</button>

<script>
// [giây bắt đầu, "chữ", "kiểu"]
// Chữ nằm giữa 2 dấu * sẽ màu đỏ
// Kiểu: "" trắng, "xanh", "xanhto", "doto", "hongto"
const DATA = [
  [0.5,  "ngày mai", ""],
  [2.0,  "Vài", "doto"],
  [2.5,  "vài câu nói đưa em qua làn mây mờ", ""],
  [4.0,  "Mây Mờ", "xanhto"],
  [4.8,  "yêu em bao lâu anh có *đâu* ngờ", ""],
  [7.0,  "phút chốc tan vỡ chuyện tình ta mơ", ""],
  [9.5,  "chén rượu tình say anh luôn tôn thờ", ""],
  [12.0, "một giây bên em mà anh cứ ngỡ", ""],
  [14.2, "đang lạc vào chốn thần tiên", "xanh"],
  [16.8, "em có là *chất kích thích* không", ""],
  [19.0, "sao làm anh", ""],
  [19.8, "Dần Điên", "doto"]
];
const HET = 21.0; // giây kết thúc rồi lặp lại

const box = document.getElementById('text');

function play(i) {
  const [start, text, style] = DATA[i];
  const end = i + 1 < DATA.length ? DATA[i + 1][0] : HET;
  box.className = style;
  box.innerHTML = '';
  let red = false;
  const words = text.split(' ').map(w => {
    if (w.startsWith('*')) red = true;
    const s = document.createElement('span');
    s.textContent = w.replaceAll('*', '');
    if (red) s.className = 'nhan';
    if (w.endsWith('*')) red = false;
    box.appendChild(s);
    return s;
  });
  const step = (end - start) * 700 / words.length;
  const timers = words.map((s, k) => setTimeout(() => s.classList.add('on'), k * step));
  setTimeout(() => {
    timers.forEach(clearTimeout);
    if (i + 1 < DATA.length) play(i + 1);
    else { box.innerHTML = ''; setTimeout(() => play(0), DATA[0][0] * 1000); }
  }, (end - start) * 1000);
}

document.getElementById('btn').onclick = e => {
  e.target.remove();
  setTimeout(() => play(0), DATA[0][0] * 1000);
};
</script>
</body>
</html>
