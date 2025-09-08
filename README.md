<!doctype html>

<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Quay Số Ngẫu Nhiên — Một lượt mỗi người</title>
  <style>
    :root{--size:360px}
    body{font-family:system-ui,Segoe UI,Roboto,"Helvetica Neue",Arial;display:flex;align-items:center;justify-content:center;min-height:100vh;background:#f3f6fb;margin:0;padding:24px}
    .card{background:white;border-radius:12px;box-shadow:0 8px 30px rgba(10,20,40,0.08);padding:20px;max-width:820px;width:100%;display:grid;grid-template-columns:1fr 340px;gap:20px}
    h1{font-size:18px;margin:0 0 8px}
    p.small{margin:0 0 16px;color:#556}
    .wheel-wrap{display:flex;align-items:center;justify-content:center;flex-direction:column}
    .wheel-container{width:var(--size);height:var(--size);border-radius:50%;position:relative;overflow:visible}
    canvas#wheel{width:100%;height:100%;display:block;border-radius:50%}
    .pointer{position:absolute;top:-12px;left:50%;transform:translateX(-50%);width:0;height:0;border-left:12px solid transparent;border-right:12px solid transparent;border-bottom:18px solid #e53935;filter:drop-shadow(0 2px 4px rgba(0,0,0,0.2))}
    .spin-btn{margin-top:18px;padding:12px 18px;border-radius:10px;border:0;background:#2b8aef;color:white;font-weight:600;cursor:pointer;font-size:15px}
    .spin-btn[disabled]{opacity:0.5;cursor:not-allowed}
    .info{padding:12px;border-radius:8px;background:#fbfdff;border:1px solid #eef6ff;color:#114;}
    .right{display:flex;flex-direction:column;gap:12px}
    .result{font-weight:700;font-size:20px;color:#0b2540}
    footer.note{grid-column:1 / -1;margin-top:8px;color:#445;font-size:13px}
    @media (max-width:880px){.card{grid-template-columns:1fr;}
      .wheel-wrap{margin:0 auto}}
  </style>
</head>
<body>
  <div class="card">
    <div class="wheel-wrap">
      <h1>Vòng quay công việc — mỗi người chỉ quay một lần</h1>
      <p class="small">Các ô: quét cầu thang trên, cầu thang dưới, <strong>quét lớp+hành lang</strong>, đổ rác, lau bảng. Tỉ lệ trúng đều nhau.</p><div class="wheel-container" aria-hidden="true">
    <div class="pointer" id="pointer"></div>
    <canvas id="wheel" width="720" height="720"></canvas>
  </div>

  <button id="spinBtn" class="spin-btn">Quay</button>
  <div class="info" id="info" style="margin-top:12px;display:none"></div>
</div>

<div class="right">
  <div class="info">
    <div><strong>Hướng dẫn</strong></div>
    <div style="margin-top:8px">Mỗi lượt truy cập trên trình duyệt này chỉ được quay <strong>một lần</strong>. Sau khi quay xong, kết quả sẽ được lưu vào bộ nhớ trình duyệt (localStorage). Nếu bạn muốn quay lại, hãy xóa dữ liệu trang (hoặc mở trang trong chế độ ẩn danh).</div>
  </div>

  <div class="info">
    <div><strong>Kết quả hiện tại</strong></div>
    <div style="margin-top:8px" id="currentResult">Bạn chưa quay lần nào trên trình duyệt này.</div>
  </div>

  <div class="info">
    <div><strong>Lưu ý kỹ thuật</strong></div>
    <div style="margin-top:8px">Vòng quay dùng lựa chọn ngẫu nhiên đồng đều giữa các ô (PRNG của JavaScript). Giao diện quay là animation — kết quả được quyết định bằng chọn ngẫu nhiên trước khi bắt đầu animation để đảm bảo công bằng.</div>
  </div>

</div>

<footer class="note">Lưu ý: "Bạn đã trúng sít rịt" sẽ hiển thị nếu kết quả là "quét lớp+hành lang".</footer>

  </div><script>
(function(){
  const segments = [
    'quét cầu thang trên',
    'cầu thang dưới',
    'quét lớp+hành lang',
    'đổ rác',
    'lau bảng'
  ];
  const special = 'quét lớp+hành lang';
  const canvas = document.getElementById('wheel');
  const ctx = canvas.getContext('2d');
  const size = canvas.width;
  const cx = size/2, cy = size/2, radius = size/2 - 8;
  const colors = ['#ffd54f','#4fc3f7','#a5d6a7','#ffab91','#ce93d8'];
  const sector = 360 / segments.length;

  // draw wheel
  function drawWheel(){
    ctx.clearRect(0,0,size,size);
    ctx.save();
    ctx.translate(cx,cy);
    for(let i=0;i<segments.length;i++){
      const start = (i * sector) * Math.PI/180;
      const end = ((i+1) * sector) * Math.PI/180;
      ctx.beginPath();
      ctx.moveTo(0,0);
      ctx.arc(0,0,radius,start,end);
      ctx.closePath();
      ctx.fillStyle = colors[i % colors.length];
      ctx.fill();
      ctx.strokeStyle = '#fff';
      ctx.lineWidth = 4;
      ctx.stroke();

      // text
      ctx.save();
      ctx.rotate(start + (end-start)/2);
      ctx.translate(radius*0.65,0);
      ctx.rotate(Math.PI/2);
      ctx.fillStyle = '#062';
      ctx.font = '16px system-ui, Arial';
      ctx.textAlign = 'center';
      wrapText(ctx, segments[i], 0, 0, 110, 18);
      ctx.restore();
    }
    ctx.restore();
  }

  function wrapText(ctx, text, x, y, maxWidth, lineHeight) {
    const words = text.split(' ');
    let line = '';
    let lines = [];
    for (let n = 0; n < words.length; n++) {
      const testLine = line + words[n] + ' ';
      const metrics = ctx.measureText(testLine);
      if (metrics.width > maxWidth && n > 0) {
        lines.push(line.trim());
        line = words[n] + ' ';
      } else {
        line = testLine;
      }
    }
    lines.push(line.trim());
    for (let i = 0; i < lines.length; i++) {
      ctx.fillText(lines[i], x, y - (lines.length-1)/2*lineHeight + i*lineHeight);
    }
  }

  drawWheel();

  // rotation state
  const wheelEl = canvas; // we'll rotate the canvas element via style transform
  let rotating = false;
  const spinBtn = document.getElementById('spinBtn');
  const info = document.getElementById('info');
  const currentResult = document.getElementById('currentResult');

  // check localStorage if already spun
  const storageKey = 'quayso_hasSpun_v1';
  const stored = localStorage.getItem(storageKey);
  if(stored){
    const data = JSON.parse(stored);
    showResultStored(data);
    disableSpin();
  }

  function showResultStored(data){
    currentResult.textContent = `Bạn đã quay: "${data.result}" — vào ${new Date(data.time).toLocaleString()}`;
    if(data.result === special){
      currentResult.innerHTML += `<div style='margin-top:8px;color:#b71c1c;font-weight:700'>Bạn đã trúng sít rịt</div>`;
    }
  }

  function disableSpin(){
    spinBtn.disabled = true;
    info.style.display = 'block';
  }

  function enableSpin(){
    spinBtn.disabled = false;
    info.style.display = 'none';
  }

  function spin(){
    if(rotating) return;
    // ensure one spin per visitor
    if(localStorage.getItem(storageKey)){
      disableSpin();
      return;
    }

    rotating = true;
    spinBtn.disabled = true;

    // choose index uniformly first (ensures equal probabilities)
    const chosenIndex = Math.floor(Math.random() * segments.length);
    const chosenLabel = segments[chosenIndex];

    // compute rotation: we want indicator at top (0deg). Canvas initial rotation 0 -> top points at 270deg? We'll map so that 0deg aligns with east. We will rotate so the center of chosen sector aligns with -90deg (top).
    const sectorAngle = 360 / segments.length;
    // angle of center of chosen sector measured from east (canvas default 0deg at east) is: chosenIndex*sectorAngle + sectorAngle/2
    const centerAngle = chosenIndex * sectorAngle + sectorAngle/2;
    // target rotation (degrees) so that centerAngle aligns to -90deg: rotation = 360*spins + ( -90 - centerAngle )
    const fullSpins = 8;
    const randomOffset = (Math.random()-0.5) * (sectorAngle * 0.6); // small jitter so it doesn't look too perfect
    const target = fullSpins*360 + (-90 - centerAngle) + randomOffset;

    // animate via CSS transition
    wheelEl.style.transition = 'transform 5s cubic-bezier(.08,.87,.39,.99)';
    wheelEl.style.transform = `rotate(${target}deg)`;

    // show interim info
    info.style.display = 'block';
    info.textContent = 'Đang quay... chờ chút nhé';

    // after animation ends
    setTimeout(()=>{
      rotating = false;
      // record result to localStorage
      const data = {result: chosenLabel, index: chosenIndex, time: Date.now()};
      localStorage.setItem(storageKey, JSON.stringify(data));

      // show final message
      if(chosenLabel === special){
        info.innerHTML = `Kết quả: "<strong>${chosenLabel}</strong>" — <span style="color:#b71c1c;font-weight:700">Bạn đã trúng sít rịt</span>`;
      } else {
        info.innerHTML = `Kết quả: "<strong>${chosenLabel}</strong>"`;
      }

      currentResult.textContent = `Bạn đã quay: "${chosenLabel}" — vào ${new Date(data.time).toLocaleString()}`;
      if(chosenLabel === special){
        currentResult.innerHTML += `<div style='margin-top:8px;color:#b71c1c;font-weight:700'>Bạn đã trúng sít rịt</div>`;
      }

      // leave the wheel rotated to final position but allow no more spins
      wheelEl.style.transition = 'transform 0.3s linear';
      disableSpin();

    }, 5200);
  }

  spinBtn.addEventListener('click', spin);

  // accessibility: allow space/enter to activate when focused
  spinBtn.addEventListener('keyup', (e)=>{ if(e.key === 'Enter' || e.key === ' ') spin(); });

})();
</script></body>
</html>
