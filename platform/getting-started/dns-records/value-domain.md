---
description: バリュードメインで管理しているドメインに、OpusBooster 用のレコード（サイト用 / メール用）を追加する手順です。バリュードメインは1行ずつ文字で書く方式です。画面の写真つき。
---

# バリュードメインでレコードを追加する

## この手順を使う人

ドメインの**ネームサーバーがバリュードメインのもの**（`ns1.value-domain.com` 〜 `ns5.value-domain.com`）になっている方です。コアサーバーや XREA など別のサーバーで運用している場合は、そちらの手順になります。→ [どこで管理されているか調べる](where-is-my-domain.md)

## 追加する行を決める

バリュードメインは、他社のような入力欄ではなく、**1行に1レコードを文字で書く**方式です。やりたいことに合わせて、A・B のどちらか、または両方の行を用意します（`@` はドメイン自体を表します）。

**A. サイトを自分のドメインで表示する（2行）** — 値は OpusBooster の「**ウェブサイト/ファネルの設定 → ドメイン**」画面のもの。→ [カスタムドメインの接続](../custom-domain.md)

```
a @ ここにOpusBoosterに表示された数字（IPアドレス）
cname www ここにOpusBoosterに表示された値.
```

**B. メールを自分のドメインから送る（2行）** — 値は「**メッセージ & ワークフロー → 設定 → ドメインと送信者**」画面のもの。→ [メールドメインの接続](../../email-and-automation/email-domain-connection.md)

```
txt @ ここにOpusBoosterに表示された長い文字列
cname def._domainkey client._domainkey.app-sources.com.
```

* 各行は「種類」「名前」「値」を**半角スペース**で区切ります
* `cname` の行は、**最後の「.」（ドット）も含めて**そのまま写します（付けなくても動きますが、付けたまま写すのが確実です）
* 名前は `def._domainkey` のように短く書けば、あとの「.あなたのドメイン」は自動で補われます。`def._domainkey.あなたのドメイン` と書いても同じ意味になります

{% hint style="warning" %}
**A（サイト用）を入れると、サイトの表示先が OpusBooster に切り替わります。** 元からある `a @ …` や `cname www …` の行がある場合は、行を足すのではなく**その行の値を書き換え**ます（`a @` が2行あると繋がりません）。B（メール用）は足すだけで、今あるものは変わりません。
{% endhint %}

## 手順

1. [バリュードメインのコントロールパネル](https://www.value-domain.com/) にログインします。
2. 左のメニューの「**ドメイン**」を押し、右に出る「**ドメインの設定操作**」の「**登録済みドメイン一覧**」を押します。

<figure><img src="../../../.gitbook/assets/valuedomain-dns-menu.png" alt=""><figcaption><p>「ドメイン」→「ドメインの設定操作」→「登録済みドメイン一覧」</p></figcaption></figure>

3. 「**変更できるドメイン**」の一覧で、対象ドメインの右に並ぶボタンから「**DNS/URL**」を押します。

<figure><img src="../../../.gitbook/assets/valuedomain-dns-list.png" alt=""><figcaption><p>ドメインごとのボタン列。左から3つ目の「DNS/URL」</p></figcaption></figure>

4. 「**（ドメイン名）のDNS設定**」が開き、大きな文字の欄が出ます。**すでに書いてある行は消さず**、いちばん下の行の後ろで改行して、上で決めた行を追加します（書き換える行がある場合は、その行だけ直します）。

<figure><img src="../../../.gitbook/assets/valuedomain-dns-editor.png" alt=""><figcaption><p>1行に1レコード。この例では、サイトやメールの行に混ざって OpusBooster 用の txt と cname が入っています</p></figcaption></figure>

5. 欄の下にある「**保存**」を押します。

{% hint style="danger" %}
**元からある行を消さないでください。**
この欄には、サイトやメールを動かしている大事な行も入っています。行を消すとサイトやメールが止まります。**足すか、決めた行だけを直す**にとどめてください。
{% endhint %}

## 追加したあと

* **サイト用**: OpusBooster の「ドメイン」画面で接続の状態を確認します。バリュードメインの反映は 5〜30 分ほど、最長 48 時間。→ [カスタムドメインの接続](../custom-domain.md)
* **メール用**: 「ドメインと送信者」の一覧で、歯車 →「**ステータスの更新**」を押します。5〜30 分ほど、長くて 48 時間で「検証済み」。→ [反映を待つ・うまくいかないとき](../../email-and-automation/email-domain-connection.md#not-verified)

## バリュードメインの公式の説明

* [DNS情報・URL転送の設定](https://www.value-domain.com/userguide/manual/moddns)
* [ネームサーバーの変更](https://www.value-domain.com/userguide/manual/modns)

---

<!-- cta:opusbooster -->
{% hint style="success" %}
**自分の場合はどう使えばいいか**

[OpusBoosterの機能全体](https://opusbooster.com/features)を見る。設計から相談したい方は[15分の無料相談](https://opusbooster.com/consultation)、まず触ってみたい方は[14日間の無料トライアル](https://opusbooster.com/register)（クレジットカード不要）から。
{% endhint %}
