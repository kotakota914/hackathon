# fitt0 画面一覧（ギャラリー）

実際に動いているアプリ（ https://fitt0-app.vercel.app ）の画面を、使う順番に並べています。
スマートフォンの画面サイズ（幅 390）で撮影しました。出てくる名前はすべて架空のサンプルです。

- [1. はじめの画面](#1-はじめの画面)
- [2. 初回の案内と登録](#2-初回の案内と登録)
- [3. 依頼する側（高齢者）の画面](#3-依頼する側高齢者の画面)
- [4. 練習モード：依頼する側の流れ](#4-練習モード依頼する側の流れ)
- [5. 練習モード：手伝う側の流れ](#5-練習モード手伝う側の流れ)
- [ここに載せていない画面](#ここに載せていない画面)

[← README に戻る](../README.md)

## 1. はじめの画面

| はじめの画面 | 練習モードの入口 |
|:---:|:---:|
| <img src="images/screens/welcome.png" width="240" alt="はじめの画面。新規登録・ログイン・登録前に使い方を体験する"> | <img src="images/screens/practice-menu.png" width="240" alt="練習モードの入口"> |
| 新規登録・ログインのほかに、登録前の体験を用意 | 依頼する側・手伝う側のどちらも、約 2 分で試せる |

## 2. 初回の案内と登録

はじめてログインすると、3 枚の案内のあとに、役割・アプリ設定・キャラクターを順に決めます。

| 案内 1 | 案内 2 | 案内 3 |
|:---:|:---:|:---:|
| <img src="images/screens/onboarding-1.png" width="240" alt="案内1。手伝ってほしいけど頼める人がいない"> | <img src="images/screens/onboarding-2.png" width="240" alt="案内2。ボランティア活動したいけど行動に移せない"> | <img src="images/screens/onboarding-3.png" width="240" alt="案内3。ほんのちょっとだけ助け合いしてみませんか"> |
| 高齢者の悩み | 学生の悩み | 2 つをつなぐ提案 |

| 役割を選ぶ | アプリ設定 | キャラクターを選ぶ |
|:---:|:---:|:---:|
| <img src="images/screens/onboarding-role.png" width="240" alt="手伝ってほしいか、手伝いたいかを選ぶ画面"> | <img src="images/screens/onboarding-preferences.png" width="240" alt="文字の大きさと音声入力を設定する画面"> | <img src="images/screens/onboarding-character.png" width="240" alt="育成するキャラクターを選ぶ画面。犬・ウサギ・ウマ"> |
| 役割はあとから変更できる | 文字の大きさと、音声入力を使うかを決める | 犬・ウサギ・ウマから、育てるキャラクターを選ぶ |

## 3. 依頼する側（高齢者）の画面

| ホーム | 依頼の入口 | 音声で依頼 |
|:---:|:---:|:---:|
| <img src="images/screens/app-home.png" width="240" alt="依頼する側のホーム画面"> | <img src="images/screens/app-request-entry.png" width="240" alt="音声で入力か手で入力かを選ぶ画面"> | <img src="images/screens/app-voice.png" width="240" alt="音声で依頼する画面"> |
| やることは 3 つのボタンだけ。下のバーはホームとトークの 2 つ | 大きな 2 つのボタンから選ぶ | 録音の前に、マイクの使い方と個人情報の扱いを説明する |

| 手で入力 | 自分の依頼 | キャラクター |
|:---:|:---:|:---:|
| <img src="images/screens/app-manual.png" width="240" alt="手で入力する依頼フォーム"> | <img src="images/screens/app-requests-empty.png" width="240" alt="自分の依頼の一覧。まだ依頼がない状態"> | <img src="images/screens/app-character.png" width="240" alt="キャラクターと貢献度メーターの画面"> |
| 「何を・どこで・どれくらい・いつまで」を順に答える | 依頼と応募者をここで確認する（画像は依頼がまだない状態） | 進化までのポイント、お手伝い回数、獲得ポイントを表示 |

| トーク |
|:---:|
| <img src="images/screens/app-chats-empty.png" width="240" alt="トークの一覧。まだやり取りがない状態"> |
| マッチした相手とのやり取りが並ぶ（画像はまだやり取りがない状態） |

## 4. 練習モード：依頼する側の流れ

「依頼を書く → 応募が届く → 相手を選ぶ → やり取り → 完了」の 6 ステップです。練習では本当の依頼は作られません。

| 1. 困りごとを書く | 2. 応募が届く | 3. 応募者を選ぶ |
|:---:|:---:|:---:|
| <img src="images/screens/requester-1-write.png" width="240" alt="依頼を書く画面"> | <img src="images/screens/requester-2-applied.png" width="240" alt="応募が1件届いたことを知らせる画面"> | <img src="images/screens/requester-3-choose.png" width="240" alt="応募者のプロフィールを見て選ぶ画面"> |
| 文字を打たなくても、例を押すだけで依頼できる | 手伝いたい人が現れると、お知らせが出る | 本人確認済みのマークと、お手伝い回数を見て選べる |

| 4. トークでやり取り | 5. 完了を伝える | 6. キャラクターが育つ |
|:---:|:---:|:---:|
| <img src="images/screens/requester-4-chat.png" width="240" alt="応募者とのトーク画面"> | <img src="images/screens/requester-5-complete.png" width="240" alt="完了と評価を伝える画面"> | <img src="images/screens/requester-6-character.png" width="240" alt="ありがとうポイントがたまり、キャラクターが育つ画面"> |
| 都合のよい時間を、アプリの中で伝える | 「完了にする」で相手にありがとうが届く。星の評価は任意 | 助け合うほどポイントがたまり、キャラクターが育つ |

## 5. 練習モード：手伝う側の流れ

「近くの依頼を見る → 応募する → 選ばれる → やり取り → 完了報告」の 6 ステップです。

| 1. 近くの依頼を見る | 2. 応募する | 3. 選ばれる |
|:---:|:---:|:---:|
| <img src="images/screens/helper-1-nearby.png" width="240" alt="近くの依頼の一覧"> | <img src="images/screens/helper-2-apply.png" width="240" alt="ひとことを添えて応募する画面"> | <img src="images/screens/helper-3-chosen.png" width="240" alt="依頼者に選ばれたことを知らせる画面"> |
| 歩いて行ける範囲の困りごとが、徒歩の分数つきで並ぶ | ひとことを添えると選ばれやすくなる | 依頼した人に選ばれると、トークが開く |

| 4. トークでやり取り | 5. 完了を報告する | 6. 実績になる |
|:---:|:---:|:---:|
| <img src="images/screens/helper-4-chat.png" width="240" alt="依頼者とのトーク画面"> | <img src="images/screens/helper-5-report.png" width="240" alt="手伝いの完了を報告する画面"> | <img src="images/screens/helper-6-achievement.png" width="240" alt="お手伝い回数とポイントが記録される画面"> |
| 伺う時間を、アプリの中で決める | 相手が確認すると完了になり、ポイントが入る | 手伝った回数とポイントが記録され、キャラクターも育つ |

## ここに載せていない画面

- **手伝う側（学生）の本番の画面**：近所の依頼の一覧には実際の利用者の依頼が表示されるため、載せていません。流れは練習モードの画面と同じです。
- **音声の録音中と、AI の聞き返し**：マイクでの録音が必要なため、撮影していません。
- **自治体ダッシュボード・通報の確認**：管理者のアカウントでだけ開ける画面です。
- **プロフィールの編集**：アカウントの情報が表示されるため、載せていません。
