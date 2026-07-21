---
title: 富士登山PJ 案内サイト 画像アセット
created: 2026-07-21
---

# 案内サイトの画像アセット

`site/artifact.html` に **WebPのdata URIとして埋め込み済み**（外部参照ゼロ、ArtifactのCSP対応のため）。
ここにあるPNGは再編集用の原本。

| ファイル | 用途 | 生成 |
|---|---|---|
| `2026-08-16_富士山頂ご来光.png` | ヒーロー背景 | OpenAI Images API `gpt-image-2` / quality=high / 3840x2160 |
| `2026-08-17_富士山を望む露天風呂.png` | 温泉セクション | 同上 |

**埋め込み時の変換:** ヒーロー→幅1500px WebP q74（66KB）／温泉→幅1200px WebP q72（123KB）

**注意:** これらは**AI生成の描写であり、実際の撮影写真ではない**。
特定の施設・特定の日の記録として使わないこと。イメージとしての使用に留める。

## 再検証の手順

```bash
cd site
python3 -c "
s=open('artifact.html',encoding='utf-8').read()
open('_preview.html','w',encoding='utf-8').write(
 '<!doctype html><html lang=\"ja\"><head><meta charset=\"utf-8\">'
 '<meta name=\"viewport\" content=\"width=device-width,initial-scale=1\">'
 '</head><body>'+s+'</body></html>')"
```
→ launch.json の「富士登山2026 案内サイト (検証用)」(port 8140) を起動し `/_preview.html` を開く。
`artifact.html` を直接開くとcharset指定がなく文字化けする（Artifact配信時は`<head>`が付与されるため実害なし）。
検証後 `_preview.html` は削除する。
