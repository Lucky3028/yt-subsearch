# 登録チャンネル内検索 Chrome 拡張 詳細設計

- ステータス: レビュー用ドラフト（Personal モード作成者アカウント内でのYouTubeチャンネル自動追従の技術検証待ち）
- 対象仕様: [01-spec.md](./01-spec.md)
- 対象基本設計: [02-basic-design.md](./02-basic-design.md)

## 1. 設計の前提

### 1.1 確定している方針

- Manifest V3 で実装し、サービスワーカーを API 通信と認可処理の唯一の窓口にする。
- コンテンツスクリプトは検索結果の DOM と画面内コントロールを扱う。OAuth トークンを受け取らない。
- フィルターが有効な間は、登録一覧とカード判定がそろうまで対象カードを表示しない。
- OAuth主体がAPI上で参照するチャンネルを特定できないときに、前回のチャンネルの登録一覧を使わない。
- 失敗したページング結果を成功キャッシュとして保存しない。
- 利用者データと検索語を拡張機能の外へ送信しない。

### 1.2 詳細設計を止めている技術ゲート

選択中YouTubeチャンネルへの自動追従は仕様要件として維持する。実装方式は次の2つの値を安全に対応付けられるまで確定しない。

1. YouTube ページで現在選択されているチャンネル。
2. YouTube Data API を呼ぶ OAuth 認可主体がAPI上で参照するチャンネル。

現行 Chrome Identity API の `account` 指定と `getAccounts()` が扱うのはGoogleアカウントであり、YouTubeチャンネルの選択を指定する項目ではない。`getAccounts()` は Dev チャネル限定で、アカウント指定を省くと Chrome プロフィールの Sync アカウント、または最初の Google ウェブアカウントが使われる。`getProfileUserInfo()` もプロフィールの主アカウントだけを返す。さらに Personal モードのOAuthアプリを認可できるのはアプリ作成者のGoogleアカウントだけである。別のGoogleアカウントがYouTube上で選択された場合はフィルターを利用不可にし、以前の一覧を使わない。同じGoogleアカウント内で選択中チャンネルとOAuth主体がAPI上で参照するチャンネルを照合する方法は、引き続き技術検証が必要となる。

検証候補は以下とする。

- `chrome.identity.getAuthToken()` の認可結果と YouTube ページ側の選択チャンネルを照合する方式。同じGoogleアカウント内の複数チャンネルを個別に認可・検証できるか確認する。
- `chrome.identity.launchWebAuthFlow()` を使う場合のOAuthクライアント、PKCE、トークン再取得方式。現行MVPはPersonal モードのため、別のGoogleアカウントを認可する用途には使わない。
- YouTube のアカウント／チャンネル切り替えを検出するページ側アダプター。公開された安定 API がない場合は、DOM 変更を許容する保守境界とする。

いずれもページ上の選択チャンネルとOAuth主体のAPI上のチャンネルが一意に一致した証拠を得られない場合は `CHANNEL_CONTEXT_UNRESOLVED` とし、検索結果を絞り込まない。単に同じGoogleアカウントが所有・管理するチャンネルの一覧に含まれるだけでは一致とみなさない。Cookie、OAuth トークン、非公開セッション値をページから読み取ってチャンネルを推定しない。検証で同一Googleアカウント内のチャンネル自動追従が成立しない場合は、MVP の受け入れ条件と対象範囲を改訂してから実装へ進む。

### 1.3 API 制約

- `subscriptions.list` は1ページあたり最大50件。
- 現行リファレンスでは `pageToken` で到達可能な結果は最大1,000件。各ページの `pageInfo.totalResults` が1,000件を超える場合、一覧取得を失敗扱いにする。
- 各ページで `pageInfo.totalResults` が一致することを確認し、最終ページまで取得したAPI項目数と総件数が一致した場合だけ完全一覧とする。総件数不一致や1,000件上限ではキャッシュを置き換えない。
- 既存の実測459件は10ページで取得できる件数である。

## 2. コンポーネント設計

| コンポーネント | 入力 | 出力・責務 |
| --- | --- | --- |
| Popup UI | 利用者の認可・更新操作 | 認可開始、更新要求、現在状態の表示。検索カードには触れない。 |
| Service Worker | Popup と Content Controller からのメッセージ | 認可、選択チャンネル照合、APIページング、保存、状態応答。 |
| Auth Provider | 対話認可または非対話トークン要求 | 一時的なアクセストークンと、検証可能な認可主体の識別情報。方式は技術ゲートで確定する。 |
| Channel Context Adapter | YouTube ページの表示状態 | 現在の選択チャンネルの証拠と、変化通知。DOM の依存をここに閉じ込める。 |
| Subscription API Client | アクセストークン、ページトークン | `subscriptions.list` のページングとレスポンス検証。 |
| Subscription Repository | OAuth主体とのチャンネル一致を確認済みのYouTube channel ID、完全な一覧 | YouTubeチャンネル単位のスナップショット保存と鮮度判定。 |
| Content Controller | URL、設定、アカウント状態、カード変更 | 初期化、SPA 遷移、カード再判定、UI 更新。 |
| Search Results Adapter | YouTube の検索結果 DOM | カード境界、動画ID、チャンネルID、動画種別、解析失敗理由を返す。 |
| Filter Bar | 設定と処理状態 | トグル、状態説明、更新操作、種類選択案内を Shadow DOM 内に描画する。 |

### 2.1 サービスワーカーの内部境界

```text
Message Router
  ├─ Auth Provider
  ├─ Channel Context Resolver
  ├─ Subscription API Client
  ├─ Subscription Repository
  └─ Settings Repository
```

API クライアントは YouTube Data API の JSON と HTTP エラーを扱う。認可方式やページ DOM の詳細を持たせない。Repository は `chrome.storage.local` への読み書きだけを担当し、API通信を行わない。

## 3. データモデル

### 3.1 検索結果カード

```ts
type VideoKind = "video" | "short" | "live";
type ParseFailure = "channel_id_missing" | "kind_unknown" | "card_structure_unknown";

interface SearchCard {
  key: string;                 // 動画ID。なければ現在のDOMノードに対する一時キー
  element: HTMLElement;       // 非表示対象となる最小の安全なカード要素
  channelId: string | null;
  kind: VideoKind | null;
  nonVideo: boolean;
  failures: ParseFailure[];
}
```

- 動画IDは重複処理抑制に使う。DOMノードの一時キーはページ内だけで有効とする。
- ハンドルや表示名からチャンネルIDを推測しない。
- チャンネル、再生リストなど動画以外と確定できた項目は `nonVideo=true` とする。
- `channelId` または `kind` が不明な動画は該当する解析失敗を `failures` に加え、登録動画として表示しない。
- 終了済みライブは `video`、配信中と配信予定は `live` に正規化する。

### 3.2 設定

```ts
interface FilterSettings {
  enabled: boolean;
  types: {
    video: boolean;
    short: boolean;
    live: boolean;
  };
  updatedAt: number;
}
```

既定値は `enabled=true`、全種類 `true`。設定はアカウント間で共有する。種類別設定は全体フィルターをOFFにしても保持する。

### 3.3 チャンネル照合結果と登録一覧

```ts
interface ChannelContext {
  youtubeChannelId: string;    // ページ上の選択チャンネルとOAuth主体のAPI上のチャンネルが一致したID
  evidence: string;            // adapter/provider の方式識別子。秘密値は含めない
  verifiedAt: number;
}

interface SubscriptionSnapshot {
  youtubeChannelId: string;
  channelIds: string[];
  fetchedAt: number;
  itemCount: number;
  complete: true;
}
```

- `youtubeChannelId` はページ上の選択チャンネルとOAuth主体のAPI上のチャンネルの一致を確認した後にのみ登録一覧のキーとして使う。GoogleアカウントID、メールアドレス、アクセストークンを代用キーにしない。
- データベース内にOAuthアクセストークンを保存しない。必要な場合もプロバイダーから取得し、サービスワーカー内だけで短時間利用する。
- スナップショットは `complete=true` のものだけ保存する。登録先チャンネルID以外のAPIフィールドは保存しない。

### 3.4 `chrome.storage.local` の構成

```json
{
  "schemaVersion": 3,
  "settings": {
    "enabled": true,
    "types": { "video": true, "short": true, "live": true },
    "updatedAt": 0
  },
  "channelBinding:<youtube-channel-id>": {
    "evidence": "<verified-provider-and-page-adapter>",
    "verifiedAt": 0
  },
  "subscriptions:<youtube-channel-id>": {
    "youtubeChannelId": "UC...",
    "channelIds": ["UC..."],
    "fetchedAt": 0,
    "itemCount": 459,
    "complete": true
  }
}
```

実際の保存キーは `schemaVersion`、`settings`、`channelBinding:<youtube-channel-id>`、`subscriptions:<youtube-channel-id>` に分ける。同じGoogleアカウント内でもYouTubeチャンネルIDが異なれば別の登録一覧として保存する。ページ取得完了後にチャンネル単位の一つの値を `storage.local.set()` で置き換え、設定更新と一覧更新が互いの値を上書きしないようにする。

`schemaVersion` が未知、または構造検証に失敗した場合、設定は既定値へ戻す。壊れた登録一覧とチャンネル紐付けは有効扱いせず、認可または再取得を案内する。拡張機能のデータ以外を `storage.local` に置かない。

## 4. メッセージ契約

すべての要求に `requestId` を付ける。サービスワーカーは `sender.id` が自身の拡張機能IDと一致することを確認する。`sender.url` はURLとして解析し、拡張機能ページなら `chrome-extension:` のhostが自身の拡張機能IDと一致すること、コンテンツスクリプトなら `https:`、hostが `www.youtube.com`、pathnameが `/results` であることを確認する。検索クエリやhashは許可し、完全URL文字列の一致判定には使わない。それ以外の送信元は拒否する。PopupとContent Controllerからの要求にアクセストークンを含めない。OAuthトークンはサービスワーカーがIdentity APIから取得し、サービスワーカー内でYouTube Data APIへ使う。

| 要求 | 送信元 | 内容 | 応答 |
| --- | --- | --- | --- |
| `GET_PAGE_STATE` | Content Controller | 選択中YouTubeチャンネルのページ証拠、設定要求 | 設定、チャンネル照合状態、照合成功時のみ適用可能な登録先チャンネルID集合、鮮度 |
| `SAVE_SETTINGS` | Content Controller / Popup | 全体・種類別トグル値 | 保存済み設定とrevision |
| `REFRESH_SUBSCRIPTIONS` | Content Controller / Popup | Content Controllerは選択中チャンネルの証拠と対話認可を許すかを送る。Popupは利用者の更新操作だけを送る | 更新状態、件数、取得日時 |
| `AUTHORIZE_CHANNEL` | Popup | 利用者が押した認可操作 | 認可とチャンネル照合結果。曖昧なら `CHANNEL_CONTEXT_UNRESOLVED` |
| `GET_CHANNEL_CONTEXT` | Service Worker → アクティブタブのContent Controller | `requestId` と現在のチャンネル証拠の要求 | チャンネル証拠または `CHANNEL_CONTEXT_UNRESOLVED` |
| `CHANNEL_CONTEXT_CHANGED` | Content Controller | 新しい選択チャンネルのページ証拠 | 新しい判定状態。旧チャンネルの一覧は返さない |
| `STATE_CHANGED` | Service Worker | 設定revisionのみ | 全Content Controllerが自分のページ証拠で `GET_PAGE_STATE` を再取得 |

Popup から `AUTHORIZE_CHANNEL` を呼ぶときだけ対話認可を許可する。Popup 由来の認可・更新要求では、Service Worker が `chrome.tabs.query({active: true, lastFocusedWindow: true})` でアクティブタブIDを取得し、`chrome.tabs.sendMessage()` で Content Controller に `GET_CHANNEL_CONTEXT` を要求する。Content Controller はService Workerからの要求だけを受け、現在のチャンネル証拠または `CHANNEL_CONTEXT_UNRESOLVED` を返す。対象Content Controllerがない、または証拠を解決できない場合、認可・更新を開始しない。検索ページの読み込みやバックグラウンド更新は対話UIを起動しない。

## 5. 起動・ページ遷移フロー

### 5.1 検索結果ページの初期化

1. コンテンツスクリプトが対象URLで起動し、Shadow DOM のフィルターバーを挿入する。
2. `Channel Context Adapter` が現在選択中チャンネルの証拠を収集する。
3. 検索結果領域を特定できたら、最初の走査が完了するまで領域に一時クラスを付けて描画を抑える。走査後はカード単位に切り替える。
4. `GET_PAGE_STATE` で設定とチャンネル照合状態を問い合わせる。
5. チャンネル一致、登録一覧、キャッシュ鮮度を確定した後、現在のカードを判定する。
6. 新規カードは MutationObserver から同じ判定器へ渡す。

初期化中や選択チャンネルの照合中に、前回の一覧で判定してはならない。チャンネル変更を検知したら表示中カードをいったん隠し、照合完了まで対象を切り替えない。

### 5.2 SPA 検索遷移

1. URL と YouTube のページ更新を監視する。
2. 検索語または結果コンテナが変わったら、旧カードのDOM状態と空結果表示を破棄する。
3. 現在のチャンネル証拠を再取得する。検索語だけが変わり、チャンネル証拠が同じと確認できた場合は同じスナップショットを使える。
4. 新規カードを先頭から走査する。

### 5.3 YouTubeチャンネル切り替え

- Top bar／チャンネル選択の変更を adapter が検出したら、旧チャンネルIDでの判定を即時停止する。
- 新しい証拠をService Workerへ送り、OAuth主体がAPI上で参照するチャンネルとの一致を検証する。
- 一致確認後だけ、そのYouTubeチャンネルIDで保存したスナップショットを適用する。
- チャンネル照合前に必要な認可がない、複数候補、識別不能、または照合エラーは `CHANNEL_CONTEXT_UNRESOLVED` とする。照合後のAPI認証エラーで再認可が必要になった場合は `DATA_UNAVAILABLE` とし、キャッシュを使わない。
- 切り替え前の一覧を使わない。選択中チャンネルの照合に失敗した場合はその旨を、照合後のAPI認証エラーの場合は再認可が必要な旨を状態欄に表示する。

## 6. 登録一覧の更新

### 6.1 取得アルゴリズム

1. ページ上の選択中YouTubeチャンネルとOAuth主体がAPI上で参照するチャンネルの一致を確認し、`youtubeChannelId` を確定する。
2. 対象チャンネルIDの既存スナップショットを読む。同じGoogleアカウントでも別チャンネルIDのスナップショットは参照しない。
3. 認可主体が選択中チャンネルに対応すると確認できた後、`subscriptions.list?part=snippet&mine=true&maxResults=50` を呼ぶ。
4. 最初の応答から `pageInfo.totalResults` を取得する。値が欠落、不正、または1,000件超なら更新を失敗扱いにする。
5. 各ページで `pageInfo.totalResults` が最初の応答と一致することを確認し、API項目数を数えながら `items[].snippet.resourceId.channelId` を検証して一時集合に追加する。すでに含まれる登録先チャンネルIDが再度現れた場合は更新を失敗扱いにする。
6. `nextPageToken` があれば同じ認可主体で次ページを取得する。
7. `nextPageToken` がなく、取得したAPI項目数と重複を除いた登録先チャンネルID数の両方が `pageInfo.totalResults` と一致した場合だけ、新しい `SubscriptionSnapshot` をYouTubeチャンネル別の保存キーへ一度の `storage.local.set()` で置き換える。
8. 途中失敗、総件数のページ間不一致、取得項目数または重複除去後のID数の不一致、登録先チャンネルIDの重複、または1,000件上限では一時集合を破棄し、既存スナップショットを変更しない。

### 6.2 更新タイミング

- `fetchedAt` から7日未満: 取得済み一覧を利用し、更新しない。
- 7日以上30日以内: 既存一覧で判定を開始し、サービスワーカーでバックグラウンド更新する。
- 初回取得前または30日超: 完全な一覧を取得するまで、全体フィルターON時は動画カードを表示しない。
- 利用者の手動更新: 取得中の重複要求を同じ処理に合流させる。
- 取得成功: 取得日時を更新し、開いているページへ状態変更を通知する。各ページは自身の選択チャンネル証拠で状態を再取得する。
- 取得失敗（認証無効を除く）: OAuth認可とチャンネル照合が有効で、30日以内の既存一覧があれば「古い一覧を利用中」として判定を続ける。なければ利用不可状態とする。再認可が必要な認証エラーではキャッシュを使わない。

### 6.3 同時更新とサービスワーカー停止

- 実行中Promiseは `youtubeChannelId` ごとの single-flight Map で共有する。
- サービスワーカー停止時に処理途中データは保存しない。次回要求で先頭から再取得する。
- ページ取得の途中経過を永続化しない。ページトークンや部分一覧を次回セッションで再利用しない。
- 更新結果通知には登録一覧やチャンネルIDを含めない。開いている各Content Controllerは自身のページ証拠で状態を再取得する。

### 6.4 API エラー処理

| エラー | 処理 |
| --- | --- |
| 401 | 該当トークンをIdentity APIのキャッシュから削除し、1回だけ非対話で再取得して再試行。再取得できない、または再試行後も401の場合は再認可を案内し、キャッシュを使わず `DATA_UNAVAILABLE` とする。 |
| 403 | スコープ・認可・チャンネル権限不足は再認可または設定確認を案内し、キャッシュを使わない。割当上限など認可以外の一時エラーは既存キャッシュの鮮度規則へ進む。自動で連続再試行しない。 |
| 429 / 5xx / 通信失敗 | 1回だけ待機後に再試行。失敗時はOAuth認可とチャンネル照合を維持していることを確認し、既存キャッシュの鮮度規則へ進む。 |
| 不正レスポンス、チャンネルID欠落 | 更新を失敗扱いにし、部分データを保存しない。 |
| `pageInfo.totalResults` が1,000件を超える | `SUBSCRIPTION_LIMIT_REACHED`。部分一覧は使わず、既存キャッシュの鮮度規則へ進む。 |
| ページ間で `pageInfo.totalResults` が変わる、または最終取得項目数・重複除去後のID数のいずれかが総件数と一致しない | 不完全一覧として更新失敗扱いにし、既存キャッシュの鮮度規則へ進む。 |
| 取得ページ間で登録先チャンネルIDが重複する | 不完全一覧として更新失敗扱いにし、既存キャッシュの鮮度規則へ進む。 |

## 7. 検索カードの解析と判定

### 7.1 解析順序

Search Results Adapter は検索結果の要素ごとに次の順で解析する。

1. 既知の動画rendererまたはShorts rendererかを特定する。
2. 最小の安全なカード境界を特定する。ページ全体や複数カードをまとめて隠さない。
3. 動画IDを取得し、重複判定用 `key` を決める。
4. 構造化されたrenderer内のチャンネルIDを取得する。必要なら `/channel/UC...` 形式のリンクも確認する。
5. Shorts情報、配信中／配信予定バッジ、通常動画rendererを使って `kind` を決める。
6. 必須値が欠けた場合、失敗理由を返す。タイトルや表示名による推測はしない。

YouTube 内部renderer名、JSON配置、DOM selector は変更される前提でAdapter内に閉じ込める。初回対応するrenderer種別はDOM調査結果をもとに別途固定し、未知のrendererを通常動画とみなさない。

### 7.2 判定規則

```text
if settings.enabled == false:
    拡張機能が付けた非表示クラスを外して表示
else if channel context が unresolved:
    全カードを非表示
else if 有効な登録スナップショットがない:
    全動画カードを非表示
else if card.nonVideo:
    非表示
else if card.failures.length > 0:
    非表示にし、failure別件数を加算
else if settings.types[card.kind] == false:
    非表示
else:
    channelId が snapshot.channelIds に含まれる場合だけ表示
```

全体フィルターOFFの間は、拡張機能が付けたクラスだけを除去する。YouTubeが付けた `hidden` 属性や `style` を変更・復元しない。

### 7.3 0件表示と判定不能件数

- 0件表示は、初回走査完了後、読み込み済みカードのうち表示対象が0件で、判定不能カードがない場合に出す。
- YouTubeの追加読み込みでカードが増えたら0件表示を再計算する。
- YouTubeの全検索結果を取得しきったことを拡張機能は判定できないため、文言は「読み込み済みの検索結果に登録チャンネルの動画はありません」とする。
- チャンネルID不明と種類不明を個別に集計し、対象0件と混同しない。
- 件数は画面上で一意なカードキーが得られた項目のみ数える。

## 8. 動的DOMの監視と表示制御

- YouTube検索結果コンテナの追加・差し替えと、カード子要素の更新を MutationObserver で監視する。
- 同じ動画IDのカードが再利用された場合は解析結果を更新し、非表示クラスを現在の判定結果に合わせる。
- 1回のMutationObserver通知に大量の変更があっても、カード単位に重複処理をまとめる。
- 拡張機能のCSSクラスは名前空間を付け、Shadow DOM内のフィルターバー用クラスとカード用クラスを分ける。
- Observer自身が行うクラス変更で無限ループしないよう、拡張機能クラスだけの変更は解析対象外にする。
- 結果コンテナが見つからない、カード境界がすべて不明などの場合は `PAGE_STRUCTURE_UNSUPPORTED` にする。フィルター有効時は特定できた結果コンテナ全体を拡張機能用クラスで隠す。安全に隠せるコンテナも特定できない場合は、YouTubeのDOMを変更せず、ヘッダーと検索欄を覆わない不透明な遮蔽UIを検索結果側に表示する。遮蔽UIにはフィルターを無効にする操作を含める。フィルターを無効にしたら遮蔽UIと拡張機能用クラスを除去する。
- ページ遷移時にobserver、カードMap、旧empty stateを破棄する。

## 9. 画面状態と遷移

```mermaid
stateDiagram-v2
  [*] --> Initializing
  Initializing --> ResolvingChannel
  ResolvingChannel --> ChannelContextUnresolved: 不明・未認可・候補複数
  ResolvingChannel --> LoadingSubscriptions: チャンネル一致を確認
  LoadingSubscriptions --> Ready: 新規取得成功
  LoadingSubscriptions --> ReadyStale: 一時障害・30日以内のキャッシュあり
  LoadingSubscriptions --> DataUnavailable: 再認可が必要
  LoadingSubscriptions --> DataUnavailable: 有効な一覧なし
  Ready --> ResolvingChannel: チャンネル変更
  ReadyStale --> ResolvingChannel: チャンネル変更
  Ready --> LoadingSubscriptions: 手動更新 / 7日経過
  ReadyStale --> LoadingSubscriptions: 手動更新 / 7日経過
  DataUnavailable --> LoadingSubscriptions: 再認可・再取得
  ChannelContextUnresolved --> ResolvingChannel: 選択状態更新・認可
```

| 状態 | カード表示 | 状態欄 |
| --- | --- | --- |
| `INITIALIZING` | 全体ONなら判定まで隠す | 登録一覧を確認中 |
| `CHANNEL_CONTEXT_UNRESOLVED` | 隠す | 選択中YouTubeチャンネルとOAuth主体の対応を確認できない。前の一覧は使わない |
| `LOADING_SUBSCRIPTIONS` | 有効キャッシュがあればそれで判定。なければ隠す | 登録一覧を取得中 |
| `READY` | 設定に従い表示 | 最終取得日時・件数 |
| `READY_STALE` | キャッシュで判定 | OAuth認可とチャンネル照合が有効なまま一時障害が起きたこと、古い一覧であること |
| `DATA_UNAVAILABLE` | 隠す | 登録一覧を利用できない理由と再試行・再認可操作 |
| `PAGE_STRUCTURE_UNSUPPORTED` | フィルターON時は結果コンテナを隠す。安全なコンテナを特定できなければ、ヘッダーと検索欄を覆わない不透明な遮蔽UIで検索結果側を覆う。OFF時は通常表示へ戻す | YouTubeの検索結果構造を解析できない。検索欄は操作可能で、遮蔽UIからフィルターを無効にできる |
| 判定不能カードあり | 判定可能な登録動画のみ表示 | 不明理由と件数 |
| 初回走査完了、読み込み済み結果が0件 | 対象カードなし | 読み込み済みの検索結果に登録チャンネルの動画はありません |
| 全体フィルターON、全種類OFF | 動画カードなし | 表示する種類を選択 |

全体フィルターをOFFにすると、チャンネル未解決や一覧取得失敗の状態でも全検索カードを戻す。状態欄には拡張機能が絞り込みを適用していないことを示す。

## 10. 拡張機能UI

### 10.1 検索ページのフィルターバー

- 検索結果コンテナより前に一つだけ挿入する。
- Shadow DOM 内に全体トグル、3種類のトグル、状態欄、更新操作を描画する。
- Shadow host は検索欄やYouTubeの主要操作と重ならない位置に置く。
- `aria-pressed` とラベルでトグル状態を読み上げ可能にする。
- 更新操作は非対話更新のみを要求する。対話認可が必要ならPopupを開くよう案内する。
- `PAGE_STRUCTURE_UNSUPPORTED` 時の遮蔽UIには理由と、フィルターを無効にして通常表示へ戻す操作を含める。遮蔽UIはYouTubeのヘッダーと検索欄を覆わない。

### 10.2 Popup

- 現在の認可先、YouTube選択状態との照合結果、取得日時、登録件数を表示する。手動更新はアクティブな検索結果ページから選択チャンネル証拠を取得できる場合に限り、対象ページがない場合はページを開くよう案内する。
- 対話認可ボタンは要求スコープと利用目的を同じ画面で説明する。
- 認可時に選択中チャンネルとOAuth主体の対応を確認できない場合、保存一覧を作らず未解決理由を表示する。
- Popupを開いたときだけ対話認可を開始する。

## 11. Manifest と権限

| 設定 | 用途 |
| --- | --- |
| `identity` | OAuth トークン取得 |
| `storage` | 設定、照合情報、登録IDのローカル保存 |
| `host_permissions: https://youtube.googleapis.com/*` | Service Worker からData APIへ通信 |
| `content_scripts.matches: https://www.youtube.com/results*` | 検索結果ページだけでDOM処理 |
| `oauth2.scopes` | `https://www.googleapis.com/auth/youtube.readonly` |

`tabs`、`activeTab`、全YouTubeサイトへのhost permissionは追加しない。Service WorkerはアクティブタブIDの取得と、そのタブ上で動作中のContent Controllerへのメッセージ送信だけにTabs APIを使い、URL・タイトルを読み取らない。ChromeのTabs APIではURLなどの機密プロパティを読む場合に `tabs` または該当host permissionが必要だが、この設計ではそれらを要求しない。認可方式の技術検証で追加のManifest項目が必要と判明したら、その理由と権限範囲をレビューして反映する。

## 12. ログとプライバシー

- 検索語、動画ID、チャンネルID一覧、アクセストークンをログ出力しない。
- エラー表示にOAuthレスポンス全文やトークンを含めない。
- APIリクエストに検索語を含めず、`subscriptions.list` とアカウント確認に必要な要求だけを送る。
- チャンネル切り替え検知にCookieや認証ヘッダーを読み取らない。
- Extension contextだけがチャンネル照合情報と登録一覧を読む。Content Scriptへ渡す場合もカード照合に必要なchannel ID setと設定に限る。
- 設定と登録一覧をChrome Syncや独自サーバーへ送らない。

## 13. 技術検証計画と着手条件

以下のすべてをChrome安定版で確認してからアカウント連動とカード判定を実装する。

### 13.1 チャンネル認可

1. Chrome Identity API標準フローで得た認可主体がAPI上で参照するYouTubeチャンネルを安定して確認できるか。
2. YouTube上で別のGoogleアカウントへ切り替えたとき、Personal モードの制約を表示し、前のアカウントの一覧を使わずに利用不可状態へ移るか。
3. `launchWebAuthFlow` のGoogle OAuth利用がChrome拡張の公開・個人利用条件、PKCE、redirect URI、トークン保管方針を満たすか。
4. OAuth主体が選択中チャンネルに対応していると確認した場合、`subscriptions.list(mine=true)` がそのチャンネルの期待する登録一覧を返すか。
5. 同一Googleアカウント内の複数YouTubeチャンネル／Brand Accountを個別に認可した場合、チャンネルごとの主体照合と登録一覧を分離できるか。
6. Googleアカウントやチャンネルが一致しない、認可を取り消した、Chromeプロフィールが変更された場合に古い一覧を適用しないか。

### 13.2 YouTube DOM

1. 通常動画、Shorts、ライブ中、配信予定、終了済みライブのrendererとカード境界。
2. channel IDが埋め込まれる箇所と、IDを取得できないケース。
3. YouTube SPA遷移、スクロール追加読み込み、要素再利用、結果コンテナ差し替え。
4. カード単位の非表示が隣接カードや操作UIを巻き込まないか。
5. チャンネル切り替え時にページ内で変わる表示と検出可能な信号。

### 13.3 APIと保存

1. `youtube.readonly` でsubscriptions全件取得できること。
2. 1,000件境界、途中ページエラー、ページ間の登録先チャンネルID重複で部分スナップショットを有効化しないこと。
3. 401、403、429、通信切断時に古いキャッシュ規則どおり動作すること。
4. Chrome Service Workerが処理中に停止しても、次の要求が完全取得から再開すること。

着手判定は、YouTube選択中チャンネルとOAuth主体の自動照合、対象カードの安定解析、失敗時の閉じた動作をすべて実証できた場合に行う。条件を満たさない場合は、仕様変更案と影響する受け入れ条件を先に提示する。

## 14. 参照資料

- [Chrome Identity API](https://developer.chrome.com/docs/extensions/reference/api/identity) — `getAuthToken`、`getAccounts`、`getProfileUserInfo`、`launchWebAuthFlow`。
- [Chrome Tabs API](https://developer.chrome.com/docs/extensions/reference/api/tabs) — アクティブタブID取得と `tabs.sendMessage()`。URLなどの機密プロパティは読み取らない。
- [YouTube Data API: subscriptions.list](https://developers.google.com/youtube/data/reference/rest/v3/subscriptions/list) — `mine`、最大50件、ページング、`pageInfo.totalResults`、到達可能件数。
- [YouTube Data API: channels.list](https://developers.google.com/youtube/data/reference/rest/v3/channels/list) — OAuth主体に対応するチャンネル情報の確認候補。選択中チャンネルとの一致を証明できるかは技術検証で判断する。
- [YouTube Data API quota costs](https://developers.google.com/youtube/data/determine_quota_cost) — `subscriptions.list` の割当コスト。
- [Google OAuth 2.0 for Web Server Applications](https://developers.google.com/identity/protocols/oauth2/web-server) — `prompt=select_account`、`login_hint` 等。拡張機能での利用可否を示す資料ではなく、候補フローのパラメーター確認用。
- [Manage App Audience: Personal mode](https://support.google.com/cloud/answer/15549945?hl=en) — Personal モードではOAuthアプリ作成者のGoogleアカウントだけが認可できる。

## 15. 仕様との整合が必要な項目

1. YouTube選択チャンネルへの自動追従は、Chrome安定版上のOAuth主体とページ側チャンネル証拠の照合を技術検証してから実装方式を確定する。
