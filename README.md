# On-Call Defender 3D

15秒間のインシデント対応シミュレーション（ブラウザ完結の3Dシューティング）。

奥から迫る **インシデント**（5xx / OOM / DDoS など）を、復旧オペ機の対応パッチで撃ち落として **復旧** せよ。すり抜けると **障害化＝エラーバジェット消費**。15秒後に MTTR・SLO達成率・ランクを集計します。

## 遊び方

- 操作: `← →` / `A・D` キー / 画面タップ＆ドラッグ
- 弾は自動連射
- 制限時間: 15秒

## 技術

- HTML / CSS / JavaScript（クライアント完結）
- 3D描画: [Three.js](https://threejs.org/)（CDN読み込み）
- ホスティング: GitHub Pages

## ローカル実行

```bash
python3 -m http.server 8765
# http://localhost:8765/ を開く
```
