# domino-japan-map アーキテクチャ

## ディレクトリ構成

```
domino-japan-map/
├── PROMPT.md
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── doc/
│   └── architecture.md
└── src/
    ├── index.html           # メインシミュレーション
    ├── summary.html         # YouTube動画冒頭サマリー
    └── narration-script.json
```

## 使用ライブラリ

| ライブラリ | バージョン | 用途 |
|-----------|-----------|------|
| Vanilla JS | ES2020 | ドミノ物理・アニメーション |
| Canvas 2D API | ブラウザ標準 | 描画 |
| Web Audio API | ブラウザ標準 | ASMRクリック音 |
| nginx:alpine | latest | 静的ファイル配信 |

## コンテナレベルのデータフロー

```mermaid
graph LR
    Browser -->|HTTP GET :8888| Nginx
    Nginx -->|静的ファイル配信| Browser
    Browser -->|Canvas描画| Screen
    Browser -->|Web Audio| Speaker
```

## モジュールレベルのデータフロー

```mermaid
graph TD
    A[JAPAN_REGIONS定義<br/>地域・密度データ] --> B[generateDominoes<br/>ドミノ位置生成]
    B --> C[drawStatic<br/>初期描画]
    D[STARTボタン] --> E[DominoSimulation.start]
    E --> F[animate ループ]
    F --> G[getChainBatch<br/>密度→速度計算]
    G --> H[ドミノfallen=true]
    H --> I[drawScene<br/>Canvas再描画]
    H --> J[spawnSparks<br/>パーティクル生成]
    H --> K[playDominoClick<br/>Web Audio]
    I --> L[updateHUD<br/>DENSITY/SPEED更新]
    F -->|全完了| M[onComplete]
```

## 設計メモ

- 物理エンジン不使用：10,000個のドミノをリアルタイムで動かすため、Matter.js等の重量物理エンジンは採用せず、シンプルな角度補間アニメーションで代替
- 連鎖順序：`chainOrder = ry + jitter` で北→南ソートし、北海道から九州への自然な流れを実現
- 密度→速度マッピング：`人口密度 > 2000 → 40 dominoes/frame`、希薄地域は 4/frame で体感速度差を演出
