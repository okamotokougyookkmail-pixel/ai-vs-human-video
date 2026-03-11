# 実在しない「普通の人間」生成プロンプト集

## 目的
「どこにでもいそうな普通の人」のAI生成画像を作る。

---

## パターン1: 20代男性（カフェにいそうな大学生）

### Midjourney
```
candid photo of an ordinary Japanese male university student,
age 22, casual outfit, plain t-shirt and jeans,
sitting at a cafe table, natural expression, slightly smiling,
natural indoor lighting, shot on iPhone,
no makeup, average build, messy hair,
photorealistic, editorial photography --ar 4:5 --v 6 --style raw
```

### DALL-E
```
カフェに座っている普通の日本人大学生の男性（22歳）。
無地のTシャツにジーンズ。自然な表情で少し微笑んでいる。
iPhoneで撮ったようなカジュアルな写真。
室内の自然光。特徴的すぎない平均的な見た目。
フォトリアルで自然な雰囲気。縦型4:5。
```

### Stable Diffusion
```
Prompt: (candid photo:1.2), Japanese male, 22 years old,
plain t-shirt, jeans, sitting cafe, natural smile,
indoor natural lighting, iPhone photo style,
average build, messy black hair, photorealistic
Negative: model, handsome, muscular, makeup, studio lighting,
perfect skin, celebrity, idol, filtered
Steps: 30, CFG: 7, Size: 768x960
```

---

## パターン2: 30代女性（通勤中の会社員）

### Midjourney
```
candid street photo of an ordinary Japanese woman,
age 32, office worker, simple blouse and skirt,
walking on a Tokyo sidewalk, natural expression,
morning sunlight, shot on smartphone,
no heavy makeup, average appearance, realistic skin texture,
photorealistic, street photography --ar 4:5 --v 6 --style raw
```

### DALL-E
```
東京の歩道を歩いている普通の日本人女性会社員（32歳）。
シンプルなブラウスとスカート。朝の通勤中。
スマホで撮ったような自然な街角写真。
厚化粧ではなく自然なメイク。平均的な見た目。
フォトリアル。縦型4:5。
```

### Stable Diffusion
```
Prompt: (street photography:1.2), Japanese woman, 32 years old,
office worker, simple blouse, walking Tokyo sidewalk,
morning sunlight, natural expression, smartphone photo,
light makeup, average looking, realistic skin
Negative: model, beautiful, perfect, studio, filtered,
heavy makeup, idol, celebrity, glamorous
Steps: 30, CFG: 7, Size: 768x960
```

---

## パターン3: 40代男性（近所のお父さん風）

### Midjourney
```
casual photo of an ordinary Japanese middle-aged man,
age 43, dad look, polo shirt, slightly tired expression,
standing in a suburban neighborhood, weekend morning,
natural daylight, taken by family member with smartphone,
average build, slight wrinkles, natural aging,
photorealistic --ar 4:5 --v 6 --style raw
```

### DALL-E
```
郊外の住宅街に立っている普通の日本人男性（43歳）。
ポロシャツ姿。休日の朝、少し疲れた自然な表情。
家族がスマホで撮ったような写真。
平均的な体型、少しシワがある自然な加齢。
フォトリアル。縦型4:5。
```

---

## パターン4: 10代女性（高校生）

### Midjourney
```
natural photo of an ordinary Japanese high school girl,
age 17, school uniform, standing at a train station,
after school, natural daylight, casual pose,
no special features, average student look,
smartphone snapshot quality, candid,
photorealistic --ar 4:5 --v 6 --style raw
```

### DALL-E
```
駅のホームに立っている普通の日本人女子高校生（17歳）。
制服姿。放課後の自然光。カジュアルなポーズ。
特別な特徴がない平均的な見た目。
スマホのスナップ写真のような自然な画質。
フォトリアル。縦型4:5。
```

---

## パターン5: 50代女性（スーパーで会いそうなお母さん）

### Midjourney
```
casual photo of an ordinary Japanese woman,
age 52, casual knitwear, shopping bag in hand,
standing outside a supermarket, friendly expression,
afternoon natural light, smartphone photo quality,
natural aging, no filter, average appearance,
photorealistic --ar 4:5 --v 6 --style raw
```

### DALL-E
```
スーパーの前に立っている普通の日本人女性（52歳）。
カジュアルなニット。買い物袋を手に持っている。
午後の自然光。親しみやすい表情。
スマホで撮った写真のような画質。自然な加齢。
フォトリアル。縦型4:5。
```

---

## 「普通に見せる」ためのコツ

### やるべきこと
- `--style raw` を使う（Midjourney: 美化を抑える）
- Negativeに「model, beautiful, perfect」を入れる
- 「smartphone photo」「candid」を指定する
- 「average」「ordinary」「plain」をキーワードに含める

### やってはいけないこと
- スタジオ照明を指定する（プロっぽくなりすぎる）
- 「beautiful」「attractive」「handsome」を入れる
- 完璧な肌を指定する
- ファッションモデル風のポーズを指定する

---

## 生成後の加工（より自然にするために）

1. **軽くノイズを加える** → Photoshop: フィルタ→ノイズ→2-3%
2. **シャープネスを少し下げる** → スマホ写真っぽくなる
3. **彩度を少し下げる** → 暖色寄りに調整
4. **JPEG圧縮で保存** → 画質85-90%（圧縮ノイズが自然さを出す）
5. **EXIF情報を削除** → AI生成のメタデータを消す

---

## 動画での使い方

### 「5人の中にAIが1人」チャレンジ
- 実在の友人4人の写真 + AI生成1人を混ぜる
- 「この中にAIが生成した人が1人います。誰でしょう？」
- 視聴者にコメントで当ててもらう

### 注意事項
- 「この画像はAIで生成されたものです」のテロップを必ず入れる
- 実在の人物と混同されないよう動画内で明示する
