# 使用する技術
- URLの読み込み
  - fopenで開けばよさそう
  - http://php.net/manual/ja/wrappers.http.php
- HTMLの解析
  - HTMLをXML形式にしてから、XMLとしてパース
  - https://blog.katty.in/1400

# 取得内容
今後、利用するのでPHPUnit+Seleniumで作成。

- ニュース一覧
  - http://www.tama-nt.org/htm/news/article/index.asp
  -　詳細ページのリンクをリストアップ
  - リストアップしたリンクを全てクリックしていくことで、全て処理
    - htm/news/article/comment/番号
    - タイトル(h2タグ)
　　　　　　　　- 本文
    - 日付
    - 本文
      - h5タグの日付の次の行から、h6タグの この記事のカテゴリー…『研究会』 まで
    - カテゴリ
      - h6タグの この記事のカテゴリー…『ここ』
    - 画像のリンク
      - 本文からimgタグを探してリストアップ
    - 画像
      - リンクのファイル名で、imagesフォルダー内に同じファイル名で保存
      - http://www.tama-nt.org/htm/news/article/imagesフォルダー内
    - カテゴリー1
    - カテゴリー2
    - タグ1
    - タグ2

# 活動報告
## 定期総会
- http://www.tama-nt.org/htm/generalmeeting/repo/index.asp で、一覧を取得
  - http://www.tama-nt.org/htm/generalmeeting/repo/comment.asp?n=42 などに詳細
    - タイトル
      - h2タグ
    - 日付
      - h5タグ
    - 本文
      - pタグのmodoruクラスの行まで
## 研究大会
- http://www.tama-nt.org/htm/research/repo/index.asp で一覧
  - http://www.tama-nt.org/htm/research/repo/comment.asp?n=16 に詳細ページ

## 研究会報告
- http://www.tama-nt.org/htm/study/repo/index.asp で一覧
  - http://www.tama-nt.org/htm/study/repo/comment.asp?n=14 などに記事

## 部会活動
- http://www.tama-nt.org/htm/section/article/index.asp で一覧
  - http://www.tama-nt.org/htm/section/article/comment.asp?n=11 などに記事

## 多摩NTウオッチング
- http://www.tama-nt.org/htm/watching/repo/index.asp で一覧
  - http://www.tama-nt.org/htm/watching/repo/comment.asp?n=23 などに詳細

# フォトギャラリー
- http://www.tama-nt.org/htm/photo/img/index.asp にフォトギャラリートップページ

かなり混乱している。月別のリンクを辿って、全てチェック

# 方針
- カテゴリーはかなりざっくりとさせる
- 個別の要素は、タグを作成して、それを登録
- 日付は不要

