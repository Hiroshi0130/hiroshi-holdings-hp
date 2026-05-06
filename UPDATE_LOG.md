# HP 更新ログ — 小さな会社のAI部長

> **対象ファイル：** `小さな会社のAI部長_v2.html`（このフォルダ）
> **更新方法：** バージョン番号を上げてファイルをコピー保存 → ここにログを追記
> 例: v2 → v3 に更新したら `小さな会社のAI部長_v3.html` として保存し、古い版は残す（ロールバック用）

---

## 現在のバージョン: v2（2026-05-06）

初版。Hiroshi Holdings全体のHPとして `hiroshi-holdings/tools/hp/` に保存。

---

## 未設定のTODO（決まったら更新する）

| 項目 | HTMLの場所 | 対応タイミング |
|------|-----------|--------------|
| ドメイン確定後に canonical URL を更新 | `<link rel="canonical">` | ドメイン取得後 |
| お問い合わせフォームの送信先設定 | `<form>` タグの `action` 属性 | Formspree等の登録後 |
| X / Twitter の URL | SNS Links セクション | アカウント確定後 |
| Instagram の URL | SNS Links セクション | アカウント確定後 |
| LINE の URL | SNS Links セクション | LINE公式アカウント作成後 |

---

## 事業進捗に合わせた更新箇所ガイド

### 実績（WORKSセクション）が増えたとき
**対象事業：AI consulting / KB Admin / SNS 問わず**

HTMLの `<!-- WORKS カード ... -->` コメント直後に以下テンプレートをコピペして追加：

```html
<div class="card-hover bg-white rounded-2xl p-6 border border-slate-200" data-aos="zoom-in" data-aos-delay="0">
  <div class="text-xs font-bold text-accent tracking-widest uppercase mb-3">クライアント名 / 業種</div>
  <h4 class="font-bold text-slate-900 mb-4">何を自動化・解決したか</h4>
  <div class="flex items-center gap-2 flex-wrap mb-4">
    <span class="bg-slate-100 text-slate-500 text-xs px-2.5 py-1 rounded-md font-medium">作業前の状態</span>
    <i class="fa-solid fa-arrow-right text-slate-400 text-xs"></i>
    <span class="bg-slate-100 text-slate-500 text-xs px-2.5 py-1 rounded-md font-medium">使ったツール/方法</span>
    <i class="fa-solid fa-arrow-right text-slate-400 text-xs"></i>
    <span class="bg-slate-100 text-slate-500 text-xs px-2.5 py-1 rounded-md font-medium">自動化後の状態</span>
  </div>
  <div class="bg-primary-light rounded-xl px-4 py-3 text-sm text-primary font-semibold">
    <i class="fa-solid fa-chart-line mr-1.5"></i>
    効果（数字で書くと強い：○時間→○分、工数○%削減 など）
  </div>
</div>
```

### 料金を変更したいとき
`<!-- PRICING 行 — 料金改定時はここを編集 -->` 以下の `<tr>` を直接編集。

### KB Admin が正式リリース・導入実績が出たとき
- WORKSカードにKB Admin導入ジムの事例を追加
- サービス柱2カードに「デモを見る」ボタンとデモURLを追加

### Hero の「自動化できる業務」リストに項目追加
右カラム（floating card）内 `<div class="space-y-3">` に以下を追加：
```html
<div class="flex items-center gap-3 bg-white/5 rounded-xl px-4 py-3">
  <i class="fa-solid fa-アイコン名 text-accent"></i>
  <span class="text-white text-sm">業務名</span>
</div>
```

---

## 更新履歴

| バージョン | 日付 | 変更内容 | 担当 |
|-----------|------|---------|------|
| v2 | 2026-05-06 | 初版保存。Downloadsから `hiroshi-holdings/tools/hp/` に移管 | ひろし |
