# ゲームUI部品スキル

## ビットマップフォント
Canvas fillRectで1文字ずつ描画。5×7ピクセルフォント:
```javascript
function drawText(ctx, text, x, y, color, scale) {
  // FONT_DATA[char] = 5×7の0/1配列
  for (let i = 0; i < text.length; i++) {
    const charData = FONT_DATA[text[i]];
    if (!charData) continue;
    for (let row = 0; row < 7; row++) {
      for (let col = 0; col < 5; col++) {
        if (charData[row * 5 + col]) {
          ctx.fillStyle = color;
          ctx.fillRect(x + (i * 6 + col) * scale, y + row * scale, scale, scale);
        }
      }
    }
  }
}
```

## HPバー / ステータス表示
- 1pxボーダー + 内部塗り
- 背景: PAL.BG_DARK, ボーダー: PAL.GRAY_MID, 中身: PAL.GREEN_MID
- 8pxグリッドに整列

## メッセージウィンドウ
- 1pxボーダー矩形（角丸なし）
- 背景: PAL.BG_DARK（opacity不使用、べた塗り）
- テキスト: ビットマップフォント

## タイトル画面
- ロゴ: 大きめスケールのビットマップフォント
- "PRESS START" テキスト: 40フレーム周期で表示/非表示切り替え
- 背景: ドットパターン（市松模様など）

## コイン表示
- 左上にコインアイコン + 数値
- コインアイコン: 8×8スプライト（ゴールド色）
