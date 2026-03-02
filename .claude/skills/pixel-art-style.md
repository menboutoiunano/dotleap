# ピクセルアートスプライト描画スキル

## パレット定数
```javascript
const PAL = {
  BG_DARK: '#0f0f23', BG_MID: '#1a1a2e', BG_LIGHT: '#2d2d44',
  GRAY_DARK: '#4a4a6a', GRAY_MID: '#7c7c9e', GRAY_LIGHT: '#b8b8d0',
  BROWN_DARK: '#5c3a1e', BROWN_MID: '#8b5e3c', BROWN_LIGHT: '#c49a6c',
  GREEN_DARK: '#2d5a1e', GREEN_MID: '#4a8c3c', GREEN_LIGHT: '#7cbe5c',
  GOLD: '#e8c840', RED: '#e85050', BLUE: '#50a0e8', WHITE: '#f0f0e8'
};
```

## スプライト定義テンプレート
16×16ドット配列。0=透明、1〜16=パレットインデックス:
```javascript
// 例: プレイヤー待機フレーム
const SPRITE_PLAYER_IDLE = [
  [0,0,0,0,0,1,1,1,1,1,1,0,0,0,0,0],
  // ... 16行
];
```

## 描画関数
```javascript
function drawSprite(ctx, sprite, x, y, palette) {
  for (let row = 0; row < sprite.length; row++) {
    for (let col = 0; col < sprite[row].length; col++) {
      const colorIdx = sprite[row][col];
      if (colorIdx === 0) continue; // 透明
      ctx.fillStyle = palette[colorIdx];
      ctx.fillRect(x + col, y + row, 1, 1);
    }
  }
}
```

## ルール
- 1ピクセル = 1 fillRect呼び出し
- アンチエイリアスなし（Canvas imageSmoothingEnabled = false）
- スプライト反転は ctx.scale(-1,1) + translate で実現
- アニメーションはフレーム配列の切り替え（トゥイーン禁止）
