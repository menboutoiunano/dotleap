# 画面演出エフェクトスキル

## パレットフェード（opacity禁止）
画面全体を段階的にパレットの暗い色→黒で塗りつぶし:
```javascript
function fadeOut(ctx, progress, W, H) {
  // progress: 0〜1
  // 段階的にタイル単位で黒く塗る（ランダムまたはパターン）
  const tileSize = 8;
  const threshold = progress;
  for (let y = 0; y < H; y += tileSize) {
    for (let x = 0; x < W; x += tileSize) {
      const hash = ((x * 7 + y * 13) % 100) / 100;
      if (hash < threshold) {
        ctx.fillStyle = '#0f0f23';
        ctx.fillRect(x, y, tileSize, tileSize);
      }
    }
  }
}
```

## ダメージフラッシュ
- 全画面を PAL.RED で1フレーム塗り → 次フレームで元に戻す
- opacity不使用

## 画面シェイク
- カメラオフセットに乱数を加算（整数値のみ）
- 持続: 6〜10フレーム、振幅: 2〜4px
```javascript
let shakeFrames = 0, shakeIntensity = 0;
function startShake(frames, intensity) {
  shakeFrames = frames;
  shakeIntensity = intensity;
}
function getShakeOffset() {
  if (shakeFrames <= 0) return { x: 0, y: 0 };
  shakeFrames--;
  return {
    x: (Math.random() > 0.5 ? 1 : -1) * Math.floor(Math.random() * shakeIntensity),
    y: (Math.random() > 0.5 ? 1 : -1) * Math.floor(Math.random() * shakeIntensity)
  };
}
```

## パーティクル
- 1×1 〜 2×2 の fillRect
- 位置・速度は整数演算（小数を使う場合は描画時にMath.floorで切り捨て）
- パレット色のみ使用
- ライフタイム: フレーム数で管理
```javascript
const particles = [];
function spawnParticles(x, y, color, count) {
  for (let i = 0; i < count; i++) {
    particles.push({
      x, y,
      vx: Math.floor(Math.random() * 5) - 2,
      vy: -Math.floor(Math.random() * 4) - 1,
      life: 15 + Math.floor(Math.random() * 10),
      color
    });
  }
}
```

## タイプライターテキスト
- 3フレームに1文字ずつ表示
- カーソル: 1×7pxの点滅矩形
