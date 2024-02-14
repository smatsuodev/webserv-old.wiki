[RFC 9112 - HTTP/1.1](https://datatracker.ietf.org/doc/html/rfc9112)

課題に関連するものだけ

### MUST, MUST NOT
- HTTP メッセージは, US-ASCII またはその上位集合となる文字コードのバイト列として読む
- CRを単体で使わない (クライアントも同様). 受け取った場合は不正なリクエスト (レスポンス) として解釈するか, スペースに置き換えて処理する.
- 最初のヘッダーフィールドの前にスペースを入れてはいけない. 存在する場合は拒否するか, 空白始まりのヘッダー行を無視する.
- chunked transfer coding をサポートする
- 既にチャンクになっているものを chunked transfer coding しない (??)
- `Host` ヘッダーが不正な場合は 400 Bad Request を返す
    - 存在しない, 存在するが値が不正, 複数ある場合など
- リクエストターゲットが長い場合は 414 URI Too Long を返す
    - 上限は自由に決められる
- リクエストターゲットが absolute-form (完全なURI) であるリクエストを受け入れる
    - proxy への接続で使われるらしい. 対応するべきなのかよく分からなかった.
- オリジンサーバーはリクエストターゲットが absolute-form の場合, Host ヘッダーの値は無視し, リクエストターゲットのホスト情報を使う.
    - `GET http://www.example.org/index.html` だったら `www.example.org` をホスト名として扱う.
- status-code, reason-phrase の間のスペースは必須. reason-space がない場合も, status-code の後にスペースが必要.
- ヘッダー名とコロンの間にスペースがあったら 400 Bad Request を返す.
- 1xx, 204 のレスポンスで `Transfer-Encoding` ヘッダーを付けてはいけない
- `Content-Length` があるが, 途中でコネクションが切れたり, タイムアウトになった場合, コネクションを切る.
- `Content-Length` と `Transfer-Encoding` を併用しない.
- `Content-Length`, `Transfer-Encoding` が両方されたリクエストに応答する場合, レスポンス後コネクションを閉じる.
    - 応答せず, コネクションを閉じてもいい.
- `Transfer-Encoding` を指定するときは, 最後に chunked を付けるか, 送り終わったらコネクションを切る.
    - `Transfer-Encoding: gzip, chunked` みたいな指定が適切
- `Transfer-Encoding` の最後が `chunked` でない場合, 読めなくなった時点でデータの終端とみなす. 読み込みのコネクションが切れず, タイムアウトになる場合, 400 Bad Request を返し, コネクションを切る.
- chunked transfer coding の chunk サイズは大きい数になりうるので, オーバーフローに気をつける.
- 解釈できない `chunk-extension` は無視する
- chunked transfer coding の trailer を保持する場合, ヘッダーセクションにマージするか, 別途保存する (?).
    - マージに関する情報はリクエストヘッダーで指定できる (??)
- 無効な `Content-Length` には 400 Bad Request で応答し, コネクションを切る.
    - ただし, カンマ区切りのリストで, すべて同一の有効な値の場合は, その値を `Content-Length` として処理する.
- `Connection: close` が付いたリクエストは, レスポンスを返した後にコネクションを切る.
    - クライアントがレスポンスを読み込めるように, 初めは書き込みのみ閉じる. クライアントから close されるか, レスポンスの受信を合理的に判断できたら読み込みも閉じる.
- obs-fold (ヘッダーを折り返す特殊な形式) が `message/http` 以外の MIME タイプで使われたら, 推奨されないことを示すメッセージとともに 400 Bad Request を返す. または, 1つ以上のスペースに置き換えて解釈, 処理する (?).
- `Transfer-Encoding` ヘッダーが付いた, `HTTP/1.0` のリクエストは, レスポンス後に接続を切る.
- persistent connection をサポートしない場合は, 1xx の場合を除き `Connection: close` を付ける.

### SHOULD (ほんとに一部)
- persistent connection をサポートする
- リクエスト行を読む前に, 1つ以上の空行を読み飛ばす
- HTTPの仕様に沿わないリクエストに対して, 400 Bad Request を返し, コネクションを切る.
- サポートしていない Method の場合, 501 Not Implemented を返す.
    - サポートしている Method の文字列の最大長より長かったら 501 を返していいらしい (?)
- リクエスト行が不正な場合, 400 Bad Request または 301 Moved Permanently を返す.
    - リダイレクトせずに処理を継続してはいけない.
- 解釈できない `Transfer-Encofing` を含むリクエストに対し, 501 Not Implemented を返す
- chunked coding はパラメータを取らない (?). 指定されていたら (?) エラーとして扱う.
- タイムアウトしたら graceful close する.

### MAY (ほんとに一部)
- `Content-Length`, `Transfer-Encoding` の両方が指定されている場合, リクエストを拒否してよい
- 不完全なリクエストを受け取ったら, コネクションを切る前にエラーレスポンスを返す
    - 指定された body サイズを読む前にタイムアウトになった場合など