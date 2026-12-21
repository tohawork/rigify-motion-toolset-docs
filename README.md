# Rigify & Motion Toolset（RiM）

![Rigify & Motion Toolset（RiM）](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/main.png)

[English](README_en.md) | 日本語

**Rigifyでゲームモデル用のモーションを作るときに「ちょっと役立つ」機能を6つまとめたBlenderアドオンです。**

Rigifyはアニメーション用の便利なリグですが、Unityなどのゲームエンジンで使うには回転モードやロック、ベンディボーンなど最初に整えておきたい設定がたくさんあります。
RiMを使って初期設定すればRigifyリグをかんたんにゲームモデル向けの設定にできます。その後のモーション制作にちょっと役立つ機能も入っています。

※もともと自分の作業用に作ったツールを無料で公開しています。個別のサポートやご要望への対応はお約束できません。アップデートは不定期です。



## RiMでできること

1. **Rigify Setup**：生成したRigifyリグをワンクリックでUnityなどのゲームエンジン向けの設定に整えます
2. **Rigify Picker**：体の形にボタンが並んだボーンピッカーをサイドバー（Nパネル）に表示します（人型以外のリグやカスタムボーンにもリスト形式で対応）
3. **Toolbar Transform**：アクティブなボーンのトランスフォーム情報（位置・回転・スケール）をツールバーの下に表示します
4. **Select Attributes**：グラフエディターで見たい項目のカーブだけを表示します（Maya の Select Attributes 風）
5. **Slot Cleaner**：アクションに残っている使っていないスロットを安全に削除します
6. **Unlocked Transforms**：ロックされていないトランスフォーム項目だけにキーを打てるキーイングセットです

6つの機能はプリファレンスで個別にON/OFFできます。

## 動作環境

- Blender 5.0 以降
- Rigify（Rigify Setup と Rigify Picker で使います)

## ダウンロード

- [BOOTH](https://tohawork.booth.pm/items/9421495)
- [Gumroad](https://tohawork.gumroad.com/l/rigify-motion-toolset)

## インストール

1. zipファイルを解凍せずに、Blenderの画面へドラッグ＆ドロップします
2. 表示された画面で「OK」を押すとインストールされます

アドオンを検索するときは「RiM」でも見つかります。

### 機能のON/OFF

「編集 → プリファレンス → アドオン」で Rigify & Motion Toolset の行を開くと、6つの機能をチェックで個別にON/OFFできます。再起動は不要です。

![プリファレンスの機能一覧](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/preferences.png)


## 機能の詳細

### 1. Rigify Setup（3Dビュー → サイドバー → RiM Setup）

![RiM Setup](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/setup.png)

Rigifyで生成したリグを、Unityなどのゲームエンジンで使いやすいように初期設定します。チェックを入れた項目だけが「初期設定を実行」で適用されます。

- **回転モードを変更**：Rigify初期の回転モード（主にクォータニオン）をXYZオイラー角などに変更
- **コントローラーに応じてトランスフォームをロック**：コントローラーの種類に合わせて移動・回転・スケールをロック
- **アーマチュアのベンディボーン設定を1に**：FBXにエクスポートできないベンディボーンのセグメント数を1に
- **おすすめのリグ設定**：腕はFK・ポールターゲットはON・IKストレッチはOFFなど、使いやすい設定に

各項目の右にある「？」ボタンを押すと詳しい説明が表示されます。

> **回転モードの変更は、アニメーションを付ける前に実行してください。**
> 変更前に打った回転のキーは効かなくなります。

その他の機能：

- **ロックをRigify初期の状態に戻す**：トランスフォームのロックをリグ生成時の状態に戻します
- **詳細（ボーン名パターン）**：どのボーンをどうロックするかをボーン名のパターンで調整できます
- **リグの設定**：IK/FK・IKストレッチ・ポールターゲット・FKの向きの固定などを、腕・足ごとに左右まとめて変更できます
- Rigifyでリグを生成すると RiM Setup タブ（Rigify初期設定）が自動で開きます
- 初期設定が終わったら「RiM Setup タブを閉じる」でタブを隠せます。プロパティエディターのアーマチュアタブから再表示できます。リグを再生成したときも自動でまた表示されます

### 2. Rigify Picker（3Dビュー → サイドバー → RiM Picker）

![RiM Picker](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/picker.png)
![RiM Picker GIF](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/picker.gif)

Rigifyリグ用のボーンピッカーです。セットアップ等が不要でアーマチュアを選択してポーズモードにするだけですぐに使用できます。ボーン非表示の状態でもピッカーを選択して動かせます。

- **人型**：体の形にボタンが並びます（人型のRigifyリグ）
- **リスト**：ボーンコレクションごとにボタンが並びます（4足歩行など人型以外のリグ、カスタムボーンのアーマチュア）
- ピッカーボタンをクリックでそのボーンだけ選択／Ctrl＋クリックで追加・解除／Shift＋クリックで範囲選択
- 選択中のボーンのボタンは押し込まれた表示になります
- IK/FKの切り替えスライダー付き。使っていない側のボタンは薄く表示されます
- 左右反転・このリグを全選択・ボーン表示の切り替えボタン付き

### 3. Toolbar Transform（3Dビュー → ツールバーの下）

![Toolbar Transform](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/toolbar_transform.png)

アクティブなボーン（またはオブジェクト）の位置・回転・スケールをツールバーの下に表示します。サイドバーを RiM Picker タブにしたまま、数値やロックを確認・入力できます。

### 4. Select Attributes（グラフエディター → サイドバー → RiM Tools）

![Select Attributes](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/select_attributes.png)

チェックした項目（例：回転Y）のカーブだけを表示します。Mayaの Select Attributes に近い使い方ができます。

- 移動・回転・スケールのX/Y/Zとその他（カスタムプロパティなど）をチェックで選択
- 「選択中のボーンのみ表示」で、選んでいるボーンのカーブだけに絞り込み
- チェックを切り替えると表示中のカーブ全体に自動でズーム
- 「すべて表示」で元に戻します

### 5. Slot Cleaner（ドープシート / NLA → サイドバー → RiM Tools）

![Slot Cleaner](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/slot_cleaner.png)

アクションの中に残っている、使っていない「スロット」を削除します。

- スロットごとに種類・カーブの本数・使っているデータを表示
- 使用中のスロット（NLAで使っているものを含む）は削除できません
- 削除の前に確認ダイアログが出ます。Ctrl＋Zで元に戻せます

### 6. Unlocked Transforms キーイングセット（3Dビューで Shift＋K）

![Unlocked Transforms](https://raw.githubusercontent.com/tohawork/rigify-motion-toolset-docs/master/docs/images/unlocked_transforms.png)

選択中のボーンの移動・回転・スケールのうち、ロックされていないトランスフォーム項目だけにキーを打ちます。

1. ポーズモードで Shift＋K を押して「Unlocked Transforms (Selected)」を選びます
2. あとは I キーを押すだけで、ロックされていない項目にだけキーが入ります

カスタムプロパティ・ベンディボーンの値・Rigifyの内部用ボーン（DEF・MCH・ORG）にはキーを打ちません。Rigify Setup でロックを整えておくと余計なカーブが増えずにすみます。

## サポートについて

自分の作業用に作ったツールを無料で公開しているため、個別のサポートやご要望への対応はお約束できません。アップデートは不定期です。

## ライセンス

GPL-3.0-or-later

## 作者

tohawork

Webサイト: https://tohawork.com/
