/**
 * BlueWhaleAscii3D - Pure JS 3D Mathematical ASCII Ocean Renderer
 * Dựng khối 3D trực tiếp bằng phương trình tham số + Z-Buffer + Phong/Fresnel Lighting.
 */

const ASCII_RAMP = " .'`^\",:;Il!i><~+_-?][}{1)(|/tfjrxnuvczXYUJCLQ0OZmwqpdbkhao*#MW&8%B@$";

const DEFAULT_OPTIONS = {
  fontSize: 11,          // Cỡ chữ ASCII (nhỏ hơn = mịn và chi tiết hơn)
  speed: 1.0,            // Tốc độ bơi
  neonIntensity: 1.0,    // Cường độ viền sáng neon cyan
  glow: true,            // Hiệu ứng phát sáng nhẹ (bloom)
  fishCount: 28,         // Số lượng cá con trong không gian 3D
  bubbleCount: 55,       // Số lượng bọt khí & hạt phù du
  backgroundColor: '#020916',
  fontFamily: '"JetBrains Mono", "Fira Code", Consolas, "Courier New", monospace',
};

export function createBlueWhaleAscii3D(container, userOptions = {}) {
  if (!container || !(container instanceof HTMLElement)) {
    throw new Error('createBlueWhaleAscii3D: Cần truyền vào một container DOM hợp lệ.');
  }

  let opts = { ...DEFAULT_OPTIONS, ...userOptions };

  // Đảm bảo container có kích thước định vị chuẩn
  const prevPosition = getComputedStyle(container).position;
  if (prevPosition === 'static') {
    container.style.position = 'relative';
  }

  // Canvas chính và canvas phụ (tạo glow nhẹ ở 1/4 độ phân giải để giữ 60fps)
  const canvas = document.createElement('canvas');
  canvas.style.display = 'block';
  canvas.style.width = '100%';
  canvas.style.height = '100%';
  canvas.style.backgroundColor = opts.backgroundColor;
  container.appendChild(canvas);

  const ctx = canvas.getContext('2d', { alpha: false });
  const glowCanvas = document.createElement('canvas');
  const glowCtx = glowCanvas.getContext('2d');

  // Trạng thái lưới ký tự & Z-Buffer
  let width = 0, height = 0, dpr = 1;
  let cols = 0, rows = 0;
  let cellW = 6.6, cellH = 11;
  let zBuffer = new Float32Array(0);
  let charIdxBuf = new Int16Array(0);
  let rBuf = new Uint8Array(0);
  let gBuf = new Uint8Array(0);
  let bBuf = new Uint8Array(0);
  let glowBuf = new Uint8Array(0);

  // Hướng ánh sáng 3D (xuyên chéo từ mặt nước phía trên)
  const LIGHT_X = 0.28, LIGHT_Y = 0.88, LIGHT_Z = 0.38;
  const lightLen = Math.hypot(LIGHT_X, LIGHT_Y, LIGHT_Z);
  const LX = LIGHT_X / lightLen, LY = LIGHT_Y / lightLen, LZ = LIGHT_Z / lightLen;

  // Khởi tạo hệ sinh thái 3D (bọt khí & đàn cá con)
  let bubbles = [];
  let fishes = [];

  function initParticles() {
    bubbles = Array.from({ length: opts.bubbleCount }, () => ({
      x: (Math.random() - 0.5) * 18,
      y: (Math.random() - 0.5) * 10,
      z: (Math.random() - 0.5) * 6,
      vy: 0.35 + Math.random() * 0.75,
      phase: Math.random() * Math.PI * 2,
      size: Math.random() > 0.65 ? 1 : 0, // 0: hạt li ti, 1: bọt khí tròn
    }));

    // Chia cá thành 3 đàn nhỏ bơi ở các độ sâu Z khác nhau
    fishes = Array.from({ length: opts.fishCount }, (_, i) => {
      const school = i % 3;
      const baseZ = school === 0 ? 2.4 : school === 1 ? -2.2 : -3.5;
      const baseY = school === 0 ? -1.8 : school === 1 ? 1.6 : -0.6;
      const dir = school === 1 ? -1 : 1;
      return {
        x: (Math.random() - 0.5) * 18,
        y: baseY + (Math.random() - 0.5) * 1.6,
        z: baseZ + (Math.random() - 0.5) * 1.2,
        vx: dir * (0.8 + Math.random() * 0.6),
        phase: Math.random() * Math.PI * 2,
        amp: 0.15 + Math.random() * 0.25,
      };
    });
  }

  function resize() {
    const rect = container.getBoundingClientRect();
    width = Math.max(1, Math.floor(rect.width));
    height = Math.max(1, Math.floor(rect.height));
    dpr = Math.min(window.devicePixelRatio || 1, 2);

    canvas.width = Math.floor(width * dpr);
    canvas.height = Math.floor(height * dpr);
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

    glowCanvas.width = Math.max(1, Math.floor(width * 0.25));
    glowCanvas.height = Math.max(1, Math.floor(height * 0.25));

    ctx.font = `600 ${opts.fontSize}px ${opts.fontFamily}`;
    cellW = Math.max(4, ctx.measureText('M').width);
    cellH = Math.max(6, opts.fontSize * 1.05);

    cols = Math.max(10, Math.floor(width / cellW));
    rows = Math.max(10, Math.floor(height / cellH));

    const total = cols * rows;
    zBuffer = new Float32Array(total);
    charIdxBuf = new Int16Array(total);
    rBuf = new Uint8Array(total);
    gBuf = new Uint8Array(total);
    bBuf = new Uint8Array(total);
    glowBuf = new Uint8Array(total);
  }

  // Biến dùng chung (tránh tạo object mới trong vòng lặp 60fps để không bị GC lag)
  const P = [0, 0, 0], Pu = [0, 0, 0], Pv = [0, 0, 0];

  // Hàm biên dạng bán kính thân cá voi xanh theo trục dọc u ∈ [0, 1] (0: mũi, 1: cuống đuôi)
  function getBodyProfile(u) {
    // Đầu thuôn dài đặc trưng cá voi xanh, phình ở ngực/bụng (u ≈ 0.28), thon dần về đuôi
    let ry, rz;
    if (u < 0.26) {
      const k = u / 0.26;
      ry = 0.04 + 0.62 * Math.pow(Math.sin(k * Math.PI * 0.5), 0.72);
      rz = 0.06 + 0.52 * Math.pow(Math.sin(k * Math.PI * 0.5), 0.65);
    } else {
      const k = (u - 0.26) / 0.74;
      ry = 0.66 * Math.pow(1 - k, 1.15) + 0.055;
      rz = 0.58 * Math.pow(1 - k, 1.35) + 0.04;
    }
    return [ry, rz];
  }

  // Độ uốn lượn trục sống lưng theo sóng sin (đầu êm, đuôi vẫy mạnh)
  function spineWaveY(u, time) {
    const amp = 0.08 + 0.56 * u * u;
    return Math.sin(time * 2.35 - u * 4.1) * amp + Math.sin(time * 0.75) * 0.22;
  }

  // Tính tọa độ 3D của một điểm trên thân cá voi
  function evalBodyPoint(u, v, time, whaleX, out) {
    const length = 6.2;
    const [ry, rz] = getBodyProfile(u);
    const cosV = Math.cos(v);
    const sinV = Math.sin(v);

    // Tạo độ bất đối xứng tự nhiên: sống lưng phẳng nhẹ, cổ họng/bụng dưới phình hơn
    let localY = sinV * ry;
    if (sinV < 0 && u > 0.06 && u < 0.58) {
      const throatBulge = Math.sin(((u - 0.06) / 0.52) * Math.PI);
      localY *= 1.0 + 0.16 * throatBulge;
      // Gợn vân bụng (ventral pleats)
      const pleat = Math.sin(v * 26) * 0.014 * throatBulge * (-sinV);
      localY += pleat;
    }

    // Góc nghiêng nhẹ khi bơi
    const baseX = (0.5 - u) * length;
    const waveY = spineWaveY(u, time);

    // Xoay nhẹ quanh trục Y để nhìn thấy chiều sâu 3D hơi chếch góc máy
    const yaw = -0.16 + Math.sin(time * 0.6) * 0.05;
    const roll = Math.sin(time * 1.15 - u * 1.4) * 0.08;

    const ryRolled = localY * Math.cos(roll) - (cosV * rz) * Math.sin(roll);
    const rzRolled = localY * Math.sin(roll) + (cosV * rz) * Math.cos(roll);

    out[0] = whaleX + baseX * Math.cos(yaw) + rzRolled * Math.sin(yaw);
    out[1] = waveY + ryRolled;
    out[2] = -baseX * Math.sin(yaw) + rzRolled * Math.cos(yaw);
  }

  // Ghi một điểm 3D đã chiếu sáng vào Z-Buffer
  function plot3DPoint(wx, wy, wz, nx, ny, nz, time, type, u, v, camZ, focal, aspectFix) {
    const depth = camZ - wz;
    if (depth <= 0.5) return;

    const invD = focal / depth;
    const col = Math.round(cols * 0.5 + wx * invD * aspectFix);
    const row = Math.round(rows * 0.5 - wy * invD);

    if (col < 0 || col >= cols || row < 0 || row >= rows) return;
    const idx = row * cols + col;
    if (wz <= zBuffer[idx]) return;

    // Vector hướng về camera
    let vx = -wx, vy = -wy, vz = camZ - wz;
    const vLen = Math.hypot(vx, vy, vz) || 1;
    vx /= vLen; vy /= vLen; vz /= vLen;

    // Đảm bảo pháp tuyến hướng về phía camera với các vây mỏng
    let ndotv = nx * vx + ny * vy + nz * vz;
    if (type !== 0 && ndotv < 0) {
      nx = -nx; ny = -ny; nz = -nz;
      ndotv = -ndotv;
    }

    // 1. Ánh sáng khuếch tán 3D (Half-Lambert để vùng tối vẫn thấy khối cong)
    const ndotl = nx * LX + ny * LY + nz * LZ;
    const diffuse = Math.max(0, ndotl * 0.65 + 0.35);

    // 2. Điểm phản chiếu bóng ướt (Blinn-Phong Specular)
    let hx = LX + vx, hy = LY + vy, hz = LZ + vz;
    const hLen = Math.hypot(hx, hy, hz) || 1;
    const spec = Math.pow(Math.max(0, (nx * hx + ny * hy + nz * hz) / hLen), 24);

    // 3. Viền sáng Neon Fresnel dọc sống lưng, vây và đường viền khối 3D
    const fresnel = Math.pow(Math.max(0, 1.0 - Math.max(0, ndotv)), 2.4);
    const dorsalMask = Math.max(0, ny * 0.7 + 0.3);
    const neonRim = fresnel * (0.55 + 0.75 * dorsalMask) * opts.neonIntensity;

    // 4. Ánh sáng Caustics gợn sóng phản chiếu lên lưng cá voi
    let caustic = 0;
    if (ny > 0.15) {
      const cWave =
        Math.sin(wx * 2.2 + time * 1.9 + wz * 1.4) *
        Math.sin(wx * 1.3 - time * 1.4 + wy * 2.0);
      caustic = Math.max(0, cWave) * ny * 0.45;
    }

    // 5. Vân bụng và sắc tố tự nhiên (lưng xanh đậm, bụng xanh ngọc sáng hơn)
    let bellyFactor = 0;
    let pleatShade = 1.0;
    if (type === 0) {
      bellyFactor = Math.max(0, -Math.sin(v));
      if (bellyFactor > 0.25 && u > 0.06 && u < 0.56) {
        pleatShade = 0.82 + 0.18 * Math.cos(v * 26);
      }
      // Điểm mắt tinh tế
      if (Math.abs(u - 0.16) < 0.015 && Math.abs(Math.sin(v) + 0.12) < 0.12 && Math.cos(v) > 0.7) {
        pleatShade *= 0.25;
      }
    }

    // Tổng hợp độ sáng -> ánh xạ sang ký tự ASCII
    let lum = (0.14 + diffuse * 0.66 + spec * 0.45 + caustic + neonRim * 0.65) * pleatShade;
    // Giảm nhẹ cường độ theo khoảng cách Z (atmospheric underwater fog)
    const fog = Math.max(0.45, Math.min(1.0, 1.0 - (depth - 6.0) * 0.05));
    lum = Math.max(0.05, Math.min(1.0, lum * fog));

    // Phối màu đại dương: xanh dương đậm -> xanh ngọc -> viền neon cyan điện quang
    const baseR = 8 + bellyFactor * 26;
    const baseG = 58 + bellyFactor * 72;
    const baseB = 115 + bellyFactor * 65;

    const r = Math.min(255, Math.round((baseR * diffuse + spec * 150 + neonRim * 25 + caustic * 40) * fog));
    const g = Math.min(255, Math.round((baseG * diffuse + spec * 240 + neonRim * 235 + caustic * 190) * fog));
    const b = Math.min(255, Math.round((baseB * diffuse + spec * 255 + neonRim * 255 + caustic * 220) * fog));

    zBuffer[idx] = wz;
    charIdxBuf[idx] = Math.min(ASCII_RAMP.length - 1, Math.floor(lum * (ASCII_RAMP.length - 1)));
    rBuf[idx] = r;
    gBuf[idx] = g;
    bBuf[idx] = b;
    glowBuf[idx] = (neonRim > 0.42 || caustic > 0.25 || spec > 0.4) ? 1 : 0;
  }

  // Vẽ toàn bộ khối 3D của cá voi (Thân + Vây ngực + Vây lưng + Đuôi chẻ)
  function renderWhale(time, whaleX, camZ, focal, aspectFix) {
    const eps = 0.004;

    // 1. THÂN CÁ VOI 3D
    const uSteps = Math.max(115, Math.round(cols * 1.15));
    const vSteps = Math.max(58, Math.round(rows * 1.45));

    for (let i = 0; i <= uSteps; i++) {
      const u = i / uSteps;
      for (let j = 0; j < vSteps; j++) {
        const v = (j / vSteps) * Math.PI * 2;
        evalBodyPoint(u, v, time, whaleX, P);
        evalBodyPoint(Math.min(1, u + eps), v, time, whaleX, Pu);
        evalBodyPoint(u, v + eps, time, whaleX, Pv);

        const ux = Pu[0] - P[0], uy = Pu[1] - P[1], uz = Pu[2] - P[2];
        const vx = Pv[0] - P[0], vy = Pv[1] - P[1], vz = Pv[2] - P[2];

        // Pháp tuyến hướng ra ngoài: cross(Pv, Pu)
        let nx = vy * uz - vz * uy;
        let ny = vz * ux - vx * uz;
        let nz = vx * uy - vy * ux;
        const nLen = Math.hypot(nx, ny, nz) || 1;
        nx /= nLen; ny /= nLen; nz /= nLen;

        // Culling nhẹ mặt khuất phía sau để tăng tốc
        if (nz > -0.25) {
          plot3DPoint(P[0], P[1], P[2], nx, ny, nz, time, 0, u, v, camZ, focal, aspectFix);
        }
      }
    }

    // 2. ĐUÔI CHẺ 3D (Horizontal Flukes có khe chẻ giữa + độ vẫy trễ pha)
    const flukeStepsS = 34;
    const flukeStepsT = 44;
    const tailAnchorX = whaleX - 3.05;
    const tailBaseY = spineWaveY(1.0, time);
    const tailSlope = (spineWaveY(1.0, time) - spineWaveY(0.92, time)) / 0.5;
    const flukePitch = Math.atan(tailSlope) * 1.25 - Math.cos(time * 2.35 - 4.1) * 0.35;

    for (let is = 0; is <= flukeStepsS; is++) {
      const s = is / flukeStepsS; // 0: gốc đuôi -> 1: mép sau
      for (let it = -flukeStepsT; it <= flukeStepsT; it++) {
        const t = it / flukeStepsT; // -1..1 sải ngang 2 cánh đuôi
        const absT = Math.abs(t);

        // Hình dáng đuôi chẻ: mép trước cong về sau, mép sau có khe chữ V ở giữa
        const leadX = -absT * 0.55 - absT * absT * 0.22;
        const notch = 0.22 * Math.exp(-absT * 7.5); // Khe chẻ đuôi
        const trailX = -0.92 + notch + absT * absT * 0.18;
        if (leadX < trailX) continue;

        const lx = leadX + (trailX - leadX) * s;
        const lz = t * 1.48 * Math.pow(Math.sin(Math.min(1, s * 0.8 + 0.2) * Math.PI * 0.65), 0.35);
        // Độ cong khí động học khi vẫy
        const ly = Math.sin(flukePitch) * lx + Math.sin(s * Math.PI) * 0.04 * (1 - absT * 0.5);

        const wx = tailAnchorX + lx * Math.cos(flukePitch);
        const wy = tailBaseY + ly;
        const wz = lz + 0.45; // Bù góc yaw thân

        // Pháp tuyến bề mặt đuôi
        const nx = -Math.sin(flukePitch);
        const ny = Math.cos(flukePitch);
        const nz = t * 0.18;
        const nLen = Math.hypot(nx, ny, nz) || 1;

        plot3DPoint(wx, wy, wz, nx / nLen, ny / nLen, nz / nLen, time, 1, 1.0, 0, camZ, focal, aspectFix);
      }
    }

    // 3. VÂY NGỰC 3D (Trái & Phải, vẫy nhịp nhàng)
    const finU = 0.30;
    const finAnchorY = spineWaveY(finU, time) - 0.34;
    const finAnchorX = whaleX + (0.5 - finU) * 6.2;
    const flap = Math.sin(time * 2.35 - 1.1) * 0.22;

    for (const side of [1, -1]) {
      const fStepsL = 28, fStepsW = 16;
      for (let il = 0; il <= fStepsL; il++) {
        const l = il / fStepsL; // dọc theo chiều dài vây
        const chord = 0.46 * Math.sin(Math.pow(l, 0.72) * Math.PI);
        for (let iw = 0; iw <= fStepsW; iw++) {
          const w = iw / fStepsW - 0.5;
          const lx = -l * 0.95 + w * chord;
          const ly = -l * (0.42 + flap * side * 0.4) - l * l * 0.15;
          const lz = side * (0.42 + l * 1.15);

          const wx = finAnchorX + lx;
          const wy = finAnchorY + ly;
          const wz = lz;

          const nx = 0.22;
          const ny = 0.85;
          const nz = side * 0.48;
          const nLen = Math.hypot(nx, ny, nz) || 1;
          plot3DPoint(wx, wy, wz, nx / nLen, ny / nLen, nz / nLen, time, 2, finU, 0, camZ, focal, aspectFix);
        }
      }
    }

    // 4. VÂY LƯNG NHỎ ĐẶC TRƯNG CÁ VOI XANH (ở vị trí u ≈ 0.72)
    const dorsalU = 0.72;
    const [dRy] = getBodyProfile(dorsalU);
    const dorsalX = whaleX + (0.5 - dorsalU) * 6.2;
    const dorsalY = spineWaveY(dorsalU, time) + dRy * 0.85;

    for (let ih = 0; ih <= 16; ih++) {
      const h = ih / 16;
      const widthAtH = 0.42 * (1 - h * 0.85);
      for (let iw = 0; iw <= 14; iw++) {
        const w = iw / 14;
        const lx = -h * h * 0.34 - w * widthAtH;
        const ly = h * 0.36;
        const lz = 0.18 + (Math.sin(w * Math.PI) - 0.5) * 0.04;
        plot3DPoint(dorsalX + lx, dorsalY + ly, lz, 0.15, 0.45, 0.88, time, 3, dorsalU, 0, camZ, focal, aspectFix);
      }
    }
  }

  // Vẽ bối cảnh nền đại dương: sóng ánh sáng xuyên từ mặt nước, bọt khí, đàn cá nhỏ
  function renderOceanBackgroundAndParticles(time, dt, camZ, focal, aspectFix) {
    // 1. Nền đại dương + Dải sóng ánh sáng Caustics xuyên chéo từ trên xuống
    for (let r = 0; r < rows; r++) {
      const ny = r / rows; // 0: mặt nước, 1: đáy sâu
      const depthFade = Math.pow(1 - ny, 1.45);
      for (let c = 0; c < cols; c++) {
        const nx = c / cols;
        const idx = r * cols + c;

        // Sóng ánh sáng nghiêng (God rays)
        const rayCoord = nx * 9.5 - ny * 4.2;
        const ray1 = Math.sin(rayCoord + time * 0.55) * 0.5 + 0.5;
        const ray2 = Math.sin(rayCoord * 1.9 - time * 0.85 + Math.sin(ny * 5 + time)) * 0.5 + 0.5;
        const caustic = Math.pow(ray1 * ray2, 2.2) * depthFade;

        // Sóng gợn nhẹ trên mặt nước
        const shimmer = (Math.sin(nx * 24 + time * 1.6) * Math.cos(ny * 16 - time * 1.1) + 1) * 0.04 * depthFade;
        const light = caustic * 0.55 + shimmer;

        zBuffer[idx] = -999;
        glowBuf[idx] = 0;

        if (light > 0.055) {
          const cIdx = Math.min(18, Math.floor(light * 28));
          charIdxBuf[idx] = cIdx;
          rBuf[idx] = Math.min(255, Math.round(4 + light * 45));
          gBuf[idx] = Math.min(255, Math.round(28 + light * 195));
          bBuf[idx] = Math.min(255, Math.round(58 + light * 225));
          if (light > 0.28) glowBuf[idx] = 1;
        } else {
          charIdxBuf[idx] = 0;
          rBuf[idx] = 2;
          gBuf[idx] = 12;
          bBuf[idx] = 26;
        }
      }
    }

    // 2. Bọt khí & hạt nước nổi lên trong không gian 3D
    for (let i = 0; i < bubbles.length; i++) {
      const b = bubbles[i];
      b.y += b.vy * dt * opts.speed;
      if (b.y > 5.2) {
        b.y = -5.2;
        b.x = (Math.random() - 0.5) * 18;
      }
      const bx = b.x + Math.sin(time * 2.1 + b.phase) * 0.16;
      const depth = camZ - b.z;
      if (depth <= 0.5) continue;

      const invD = focal / depth;
      const col = Math.round(cols * 0.5 + bx * invD * aspectFix);
      const row = Math.round(rows * 0.5 - b.y * invD);
      if (col < 0 || col >= cols || row < 0 || row >= rows) continue;

      const idx = row * cols + col;
      if (b.z > zBuffer[idx]) {
        zBuffer[idx] = b.z;
        // Ký tự 'o' hoặc '°' / '.' tùy kích thước
        charIdxBuf[idx] = b.size === 1 ? -2 : -1;
        const alpha = Math.max(0.4, Math.min(1, 1 - (depth - 5) * 0.08));
        rBuf[idx] = Math.round(90 * alpha);
        gBuf[idx] = Math.round(235 * alpha);
        bBuf[idx] = Math.round(255 * alpha);
        glowBuf[idx] = b.size;
      }
    }

    // 3. Đàn cá nhỏ chuyển động trong không gian 3D
    for (let i = 0; i < fishes.length; i++) {
      const f = fishes[i];
      f.x += f.vx * dt * opts.speed;
      if (f.x > 10.5) f.x = -10.5;
      if (f.x < -10.5) f.x = 10.5;

      const fy = f.y + Math.sin(time * 3.0 + f.phase) * f.amp;
      const depth = camZ - f.z;
      if (depth <= 0.5) continue;

      const invD = focal / depth;
      const col = Math.round(cols * 0.5 + f.x * invD * aspectFix);
      const row = Math.round(rows * 0.5 - fy * invD);
      if (col < 1 || col >= cols - 1 || row < 0 || row >= rows) continue;

      const idx = row * cols + col;
      if (f.z > zBuffer[idx]) {
        zBuffer[idx] = f.z;
        charIdxBuf[idx] = f.vx > 0 ? -3 : -4; // '>' hoặc '<'
        const shade = Math.max(0.35, Math.min(1, 1 - (depth - 5) * 0.09));
        rBuf[idx] = Math.round(35 * shade);
        gBuf[idx] = Math.round(210 * shade);
        bBuf[idx] = Math.round(235 * shade);
        glowBuf[idx] = shade > 0.7 ? 1 : 0;
      }
    }
  }

  // Xuất bộ đệm ký tự ra Canvas
  function flushToCanvas() {
    // Nền gradient đại dương sâu thẳm
    const bgGrad = ctx.createLinearGradient(0, 0, 0, height);
    bgGrad.addColorStop(0, '#04182e');
    bgGrad.addColorStop(0.45, '#020d1d');
    bgGrad.addColorStop(1, opts.backgroundColor);
    ctx.fillStyle = bgGrad;
    ctx.fillRect(0, 0, width, height);

    ctx.font = `600 ${opts.fontSize}px ${opts.fontFamily}`;
    ctx.textBaseline = 'top';

    if (opts.glow) {
      glowCtx.clearRect(0, 0, glowCanvas.width, glowCanvas.height);
    }

    const scaleX = glowCanvas.width / width;
    const scaleY = glowCanvas.height / height;

    for (let r = 0; r < rows; r++) {
      const y = r * cellH;
      for (let c = 0; c < cols; c++) {
        const idx = r * cols + c;
        const ci = charIdxBuf[idx];
        if (ci === 0) continue;

        let ch;
        if (ci > 0) ch = ASCII_RAMP[ci];
        else if (ci === -1) ch = '·';
        else if (ci === -2) ch = 'o';
        else if (ci === -3) ch = '»';
        else ch = '«';

        const color = `rgb(${rBuf[idx]},${gBuf[idx]},${bBuf[idx]})`;
        ctx.fillStyle = color;
        ctx.fillText(ch, c * cellW, y);

        if (opts.glow && glowBuf[idx]) {
          glowCtx.fillStyle = color;
          glowCtx.fillRect(c * cellW * scaleX, y * scaleY, Math.max(1.5, cellW * scaleX), Math.max(1.5, cellH * scaleY));
        }
      }
    }

    // Lớp phát sáng Neon Cyan mượt mà bằng GPU
    if (opts.glow && opts.neonIntensity > 0.05) {
      ctx.save();
      ctx.globalCompositeOperation = 'lighter';
      ctx.globalAlpha = Math.min(0.65, 0.42 * opts.neonIntensity);
      ctx.filter = 'blur(5px)';
      ctx.drawImage(glowCanvas, 0, 0, width, height);
      ctx.restore();
    }
  }

  // Vòng lặp hoạt ảnh 60fps
  let rafId = null;
  let running = false;
  let lastTs = 0;
  let elapsed = 0;
  let whaleX = -9.5;

  function frame(ts) {
    if (!running) return;
    if (!lastTs) lastTs = ts;
    const dt = Math.min(0.05, (ts - lastTs) / 1000);
    lastTs = ts;
    elapsed += dt * opts.speed;

    // Cá voi bơi từ trái sang phải và lặp lại vô tận
    const swimSpan = 10.2;
    whaleX += dt * 1.45 * opts.speed;
    if (whaleX > swimSpan) {
      whaleX = -swimSpan;
    }

    const camZ = 9.2;
    const focal = Math.min(cols / (cellH / cellW), rows) * 0.92;
    const aspectFix = cellH / cellW;

    renderOceanBackgroundAndParticles(elapsed, dt, camZ, focal, aspectFix);
    renderWhale(elapsed, whaleX, camZ, focal, aspectFix);
    flushToCanvas();

    rafId = requestAnimationFrame(frame);
  }

  // Theo dõi tự động co giãn khung chứa
  const resizeObserver = new ResizeObserver(() => resize());
  resizeObserver.observe(container);

  initParticles();
  resize();

  function start() {
    if (running) return;
    running = true;
    lastTs = 0;
    rafId = requestAnimationFrame(frame);
  }

  function stop() {
    running = false;
    if (rafId !== null) {
      cancelAnimationFrame(rafId);
      rafId = null;
    }
  }

  function setOptions(nextOptions = {}) {
    const needResize = nextOptions.fontSize && nextOptions.fontSize !== opts.fontSize;
    const needParticles =
      (nextOptions.fishCount && nextOptions.fishCount !== opts.fishCount) ||
      (nextOptions.bubbleCount && nextOptions.bubbleCount !== opts.bubbleCount);

    opts = { ...opts, ...nextOptions };
    if (needParticles) initParticles();
    if (needResize) resize();
  }

  function destroy() {
    stop();
    resizeObserver.disconnect();
    if (canvas.parentNode === container) {
      container.removeChild(canvas);
    }
  }

  start();

  return { start, stop, setOptions, destroy };
}

export default createBlueWhaleAscii3D;
