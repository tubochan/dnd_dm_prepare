# Session Handoff

## 完了した作業
- [index.html](file:///e:/dev/dnd_dm_prepare/index.html) にコマ画像の縦位置オプション（`imageAlign`: `下揃え（土台側）` / `中央揃え`）を追加し、`object-position` と拡大基準 (`transform-origin`) の両方を切り替えて JSON プリセット保存/読込へも対応
- [index.html](file:///e:/dev/dnd_dm_prepare/index.html) にコマ画像拡大オプション（余白自動カット・`contain/cover`・倍率 `100〜200%`）とフラップ最大幅のコマ片面高さ連動（中型/大型 `5.08cm`、超大型 `7.62cm`、`コマ同寸` ボタン）を実装
- [magic-items.html](file:///e:/dev/dnd_dm_prepare/magic-items.html) を新規作成し、`0mm（密着・一発カット）`＋外周トンボをデフォルト化

## 技術的な決定事項・ハマりどころ
- **縦位置の表裏統一**: `.face-back .face-inner` が180度回転しているため、`.face-art.is-align-center` に `object-position: center center; transform-origin: center center;` を設定すれば表裏とも同じ中央基準で配置・拡大される。
- **サイズ混在時のフラップ上限**: `getMaxFlapCm()` でスライダー上限を最大コマに合わせつつ、`getItemDimensionsMm()` 内で `Math.min(rawFlapMm, baseFaceHeightMm)` を適用。

## 次のタスク（残課題）
- 実機ブラウザの「PDFに保存」またはプリンタで、ペーパーミニ（中央揃え・5.08cmフラップ等）および魔法アイテムカード（0mm密着）の実寸出力を確認する。
