<h1 align="center" background="https://github.com/EringiShimeji/webserv/assets/59910028/0002cece-bf3b-4e4b-bad7-5451ec5e7d2a">
  <a href="https://github.com/users/EringiShimeji/projects/4/views/23">webserv</a>
</h1>

## MTGの進行

### デイリースクラム
タイムボックス: 15分
1. 各自[このページ](https://github.com/pulls/review-requested)でレビュー依頼を確認
2. [スプリントボード](https://github.com/users/EringiShimeji/projects/4/views/23)をみて、`In progress`のアイテムを上から確認
3. [issue一覧](https://github.com/EringiShimeji/webserv/labels/Daily%20Scrum)から今スプリントのissueを開いて、共有事項を確認
4. 共有事項が共有されたらチェックマークをつける

### リファインメント
タイムボックス: 2時間
1. 今日の会議自体のタイムボックスを確認する
2. [Icebox](https://github.com/users/EringiShimeji/projects/4/views/24)から`Not started`か`Confirmed`のアイテムを上から順に選ぶ
3. 選んだアイテムが`Feature`か`Task`であれば、ストーリーポイントを[プランニングポーカー](https://www.agile-studio.jp/post/apm-planning-pocker)で見積もり、`Ready`にする
4. 選んだアイテムが`Bug`であれば、タイムボックスを設定し、`Ready`にする
5. もし、アイテムが見積もりできない場合は、調査を行うためのPBIを`Spike`として新たに積み、調査目的・方法を議論して`Ready`にする。Spike対象のPBIは`Confirmed`にする
6. 2〜5を時間いっぱい繰り返す

### セレモニー
以下のイベントを上から順に行う。
#### スプリントレビュー（WIP）
タイムボックス: 15分
1. スプリントゴールとプロダクトゴールを確認する
2. DoneになったPBIで**成果を動かして見せられるもの**があれば共有する
3. スプリントゴールが達成できたか確認する

#### レトロスペクティブ
タイムボックス: 45分
1. [miro](https://miro.com/app/board/uXjVNos6k_g=/?share_link_id=60447468043)を開き、KPTのフレームをコピペして補充する
2. 10分程度時間をとってKeepとProblemを付箋にかいて各自で埋める
3. ファシリがKeepとProblemを左上から読み上げ、書いた人が「なぜ書いたのか」を説明する
4. 全ての付箋を読み上げたら「TRYが出やすそうなもの」「重要度が高いもの」から順に議論して、TRYを埋める。この時、付箋を矢印で繋いで因果関係をわかりやすくすると良い
5. TRYからPBIに起票できそうなものはファシリが起票する

#### プランニング
タイムボックス: 1時間
1. 「スプリント」用のissueをテンプレートから作成する
2. スプリントゴールを決める
3. スプリントゴールに見合うReadyのPBIを次スプリントに入れる。この時、受け入れ条件とTODOは必ず埋める。もしPBIが足りていなかったらその場でリファインメントしても良い