# AI生成プロンプト集

全ラウンドで使用するAIツール別のプロンプトをまとめています。

---

## Round 1: イラスト対決

### お題: 「夕焼けの東京タワー」

#### AI側（以下のツールから選択）

**Midjourney用:**
```
Tokyo Tower at sunset, warm orange and purple sky,
watercolor painting style, soft brushstrokes,
slightly impressionistic, golden hour lighting,
birds flying in the distance, cityscape background --ar 4:3 --v 6
```

**DALL-E (ChatGPT) 用:**
```
東京タワーの夕焼け。水彩画風で、柔らかい筆のタッチ。
空はオレンジと紫のグラデーション。
遠くに鳥が飛んでいる。印象派のような雰囲気。
アスペクト比4:3。
```

**Stable Diffusion用:**
```
(watercolor painting:1.3), Tokyo Tower at sunset,
warm orange purple sky, soft brushstrokes, impressionistic style,
golden hour, birds flying, cityscape
Negative: photo, realistic, 3d render, digital art
Steps: 30, CFG: 7, Sampler: DPM++ 2M Karras
```

#### 人間側の指示:
- 画材: 水彩絵の具 or iPad（Procreateの水彩ブラシ）
- 所要時間: 2-3時間
- ポイント: わざと少し不均一な塗りを残す
- 参考: 実際の夕焼け写真を見ながら描く

#### 見分けポイント（解説用）:
- AI: グラデーションが均一すぎる、建物の窓が規則的すぎる
- 人間: 塗りムラがある、構図に個性が出る、細部に揺らぎがある

---

## Round 2: 作曲対決

### お題: 「雨の日のカフェ」（ピアノ曲 30秒）

#### AI側

**Suno用:**
```
Style: Lo-fi piano, cafe ambiance
Lyrics: [Instrumental]
Title: Rainy Cafe Afternoon
タグ: lo-fi, piano solo, ambient, cafe music, rainy day, gentle, relaxing, 80bpm
```

**Udio用:**
```
Gentle piano solo, rainy day cafe atmosphere,
lo-fi aesthetic, vinyl crackle, soft and melancholic,
80 BPM, instrumental only
```

#### 人間側の指示:
- 楽器: ピアノ（実演 or DTMでもOK）
- テンポ: 80 BPM前後
- キー: C minor（物憂い雰囲気）
- ポイント: 少しテンポを揺らす（ルバート）、強弱をつける
- 所要時間: 1-2時間

#### 見分けポイント（解説用）:
- AI: テンポが機械的に正確、コード進行が教科書的
- 人間: テンポに自然な揺れ、感情的な強弱がある

---

## Round 3: 文章対決

### お題: 「恋愛小説の冒頭 200文字」

#### AI側（ChatGPT / Claude用）:
```
以下の条件で恋愛小説の冒頭を200文字程度で書いてください。
- 舞台: 夏の海辺の町
- 主人公: 大学生の女性
- 雰囲気: ノスタルジック、切ない
- 文体: 一人称、やわらかい口語体
- 比喩を1つだけ使う
- 「完璧すぎる文章」にならないよう、少し口語的な崩しを入れる
```

#### 人間側の指示:
- 同じお題・条件で自分（または友人）が書く
- ポイント: 自分だけの経験や感覚を入れる
- 所要時間: 30分-1時間

#### 見分けポイント（解説用）:
- AI: 構成が整いすぎ、比喩が「よくある表現」になりがち
- 人間: 唐突な表現や個人的な感覚が混ざる

---

## Round 4: 写真（画像生成）対決

### お題: 「存在しないカフェの内装」

#### AI側

**Midjourney用:**
```
Interior of a cozy Japanese cafe, warm lighting,
wooden furniture, plants hanging from ceiling,
latte art on table, afternoon sunlight through window,
photorealistic, shot on Canon EOS R5, 35mm lens,
shallow depth of field --ar 16:9 --v 6
```

**DALL-E用:**
```
日本の居心地の良いカフェの内装写真。
暖かい照明、木製の家具、天井から吊るされた植物。
テーブルの上にラテアート。窓から午後の日差し。
Canon EOS R5で撮影したようなフォトリアル。
被写界深度は浅め。16:9。
```

#### 人間側の指示:
- 実在するカフェで撮影（許可を取る）
- カメラ: スマホでもOK（ポートレートモード推奨）
- ポイント: 自然光を活かす、生活感のある小物を入れる
- 編集: Lightroomで暖色寄りに軽く調整

#### 見分けポイント（解説用）:
- AI: 文字が歪む、反射が不自然、物の接地面が浮いてる
- 人間: メニュー表の文字が読める、影の方向が一貫

---

## Round 5: 最終問題（超高難度）

### お題: 「手書き風ロゴデザイン」

#### AI側

**Midjourney用:**
```
Handwritten style logo for a fictional bakery called "KOMUGIYA",
Japanese calligraphy brush style, wheat motif,
warm brown and cream colors, simple and elegant,
white background, vector style --ar 1:1 --v 6
```

#### 人間側の指示:
- iPadのProcreate or 紙+ペンで手描き
- 店名: 「KOMUGIYA」（架空のパン屋）
- スタイル: 筆文字風、麦のモチーフ入り
- 色: 茶色とクリーム色
- スキャンしてPhotoshopで背景を白に統一

#### 見分けポイント（解説用）:
- AI: 線の太さが均一、文字のバランスが整いすぎ
- 人間: 筆圧の変化がリアル、文字に個性がある
