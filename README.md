<img src="icon-192.png" width="72" alt="ply">

# ply

**A work log that records how many tasks ran at once.**

Most stopwatches tell you a task took two hours. They don't tell you whether
those were two hours of one thing, or two hours of juggling three. Averaged
together, the two are indistinguishable — and the average stops meaning
anything.

`ply` records, for every interval, how many tasks were running when it began.
Two tasks at once is **2-ply**. The number travels with the interval, not as a
daily summary, so the hours stay comparable afterwards.

![Task A logs two hours on both days — alone at 1-ply, and overlapped by two other tasks at 3-ply](docs/concept.svg)

```
Work log  Sat, 5 Dec 2026

■ Detailed design
    09:00:12 - 10:31:40   1:31:28   2-ply
    13:02:05 - 14:00:00   0:57:55   1-ply
    Subtotal  2:29:23

■ Procedure docs
    10:35:00 - 11:20:00   0:45:00   2-ply
    Subtotal  0:45:00

Total  3:14:23

ply = tasks running at the same time
```

The name is from the sense in *4-ply* — strands twisted together, where the
count is what gives the thing its strength. It is a log, not an instrument.

## A day with it

Start a task. Start another when you pick it up; stop them as you put them
down. At the end of the day press **Mail**, and the log leaves as plain text
with its plys intact. Then **Clear all**, and the surface is empty for
tomorrow.

The archive is your mailbox — dated, searchable, on no particular device, and
in no danger of being cleared along with your browser cache. The page itself
is the work surface, not the archive. That is why everything it holds stays in
this one browser, and why there is a Clear all button at all.

Keep a log running for weeks if you prefer. Nothing stops you. But a day that
ends in a sent message is a day that is actually recorded.

## What it does

- **Several timers at once.** Start as many as you are actually working on.
- **Ply recorded per interval.** Automatically, from the state at the moment
  you press Start.
- **Pause and resume.** A finished task resumes where it left off; the time
  adds up across sessions.
- **Send the day out.** Copy to the clipboard, or open a filled-in mail
  compose window — Gmail in the browser, or your default mail app. The page
  never sends anything itself; you press Send.
- **Export and import.** Plain JSON, for carrying a half-finished day between
  phone and desktop, or keeping a copy.
- **Four languages.** English, 日本語, 简体中文, 한국어 — detected from the
  browser, switchable, remembered. Only English carries the word *ply* in the
  output (`2-ply`); the others use their own plain word for it — `並行2`,
  `并行2`, `동시 2` — so a colleague can read the log without being taught
  the term first.

## Use it

Open the page. There is nothing to sign up for.

- **Hosted:** https://OWNER.github.io/ply/ *(replace with your Pages URL)*
- **Local:** download `index.html`, `manifest.json` and the two icons into one
  folder and open `index.html`. It works from the file system too, though
  installing to a home screen needs it served over https.

### Install it like an app

- **iPhone / iPad:** open in Safari → Share → *Add to Home Screen*
- **Android:** open in Chrome → menu → *Add to Home screen* / *Install app*
- **Desktop:** Chrome and Edge offer an install button in the address bar

It launches full screen with its own icon. Elapsed time is computed from
timestamps, not from a running counter, so closing the app or letting the
phone sleep costs nothing — start in the morning on your desk, stop in the
evening on your phone.

## Your data

Everything lives in `localStorage`: this browser, this device, nowhere else.
There is no account and no server, and the page makes **no network request of
any kind** — no analytics, no CDN fonts, no external scripts. The host only
ever hands you the files.

The one time anything leaves the device is when you press Mail and pick
Gmail: the report rides in the URL to Google's compose window. Choose your own
mail app instead and not even that happens.

A log survives closing the browser and restarting the machine. It does not
survive clearing site data, private browsing, or — in an iOS Safari *tab* —
seven days untouched. Since a day's log is meant to go out by mail well before
then, that is usually no loss. **Export** and **Import** cover the rest:
carrying a half-finished day from phone to desktop, or keeping a copy.
Importing merges by task and by interval start time, so moving a log back and
forth duplicates nothing.

Export format:

```json
{
  "app": "ply",
  "version": 1,
  "tasks": [
    {
      "id": "1765000000000-a1b2c",
      "name": "Detailed design",
      "sessions": [
        { "s": 1765000000000, "e": 1765005488000, "p": 2 }
      ]
    }
  ]
}
```

`s` is the start and `e` the end, both epoch milliseconds (`e` is `null` while
running). **`p` is the ply** — how many tasks were running when the interval
began.

## Optional: sync, as a Claude artifact

`index.html` carries one optional block, clearly marked near the bottom of the
script, that does nothing in an ordinary browser. Publish the same file as a
[Claude](https://claude.ai) artifact with the `db`, `user` and `desktop`
capabilities declared, and it adds three things for that one person:

- the log syncs across their own devices — start on a desktop, stop on a phone
- a button to install it as a desktop app, with its own window and icon
- a menu bar / tray item showing the running timer, with start and stop in it

Each person publishes their own artifact, so each log stays private to its
owner; nothing is shared and there is no server to run. The quickest way is to
hand the file to Claude and ask for exactly that. Delete the block if you don't
want it — the app is complete without it, and that is how it runs on GitHub
Pages.

## Hacking on it

One file, no build step, no dependencies. Open `index.html` in an editor and
reload the page. All UI strings live in the `T` object near the top of the
script, one key per language; adding another means adding one more key and one
`<option>`. If you add a language, decide what its `ply()` should read: use the
plainest word for "running at the same time" in that language, and leave
`legend` empty unless that word needs explaining.

Pull requests and forks are welcome. The one thing worth keeping, if you fork
it, is the ply: a timer that drops it becomes one of the many.

---

## 日本語

**同時に何本走っていたかまで記録する、作業時間の記録簿です。**

ふつうのストップウォッチは「この作業に2時間かかった」とだけ教えてくれます。
その2時間が1本に集中した2時間だったのか、3本を抱えた2時間だったのかは残りません。
両方を同じ2時間として平均すると、平均が意味を失います。

`ply` は、区間ごとに「開始した時点で何本走っていたか」を一緒に記録します。
日本語表示では「並行2」と出ます。名前の `ply` は 4-ply（4本撚り）の ply で、
撚り合わさった本数がその強さを決める、という意味から取りました。

### 1日の使い方

タスクを開始する。別の作業に手をつけたらそれも開始する。離れたら終了する。
1日の終わりに**メール**を押せば、並行本数ごと、ただのテキストとして出ていきます。
あとは**全消去**。翌朝には空の作業台が待っています。

記録が貯まる場所は、メールボックスです。日付で並び、検索でき、特定の端末に縛られず、
ブラウザのキャッシュと一緒に消える心配もありません。**このページは作業台であって、
保管庫ではありません。** 記録がこのブラウザの中だけに置かれているのも、
全消去ボタンがあるのも、そのためです。

何週間でも貯め続けることはできます。止めはしません。ただ、送って終わる1日のほうが、
確実に記録として残ります。

### 保存される場所

記録は `localStorage`、つまりこのブラウザの中だけに保存されます。
アカウントもサーバーもなく、ページは外部への通信を一切行いません。
ブラウザを閉じても端末を再起動しても残りますが、閲覧データの削除、
プライベートブラウズ、iOS Safariのタブで7日間開かなかった場合には消えます。
1日ぶんをその日のうちにメールで出していれば、ほぼ実害はありません。
端末をまたぐときや控えを取るときは、書き出しと読み込みを使ってください。
読み込みはタスクと区間の開始時刻で突き合わせるので、何度やり取りしても重複しません。

できることは英語版と同じです。複数同時計測、区間ごとの並行本数の記録、
中断と再開の合算、クリップボードへのコピー、Gmailまたはメールソフトの作成画面を開く、
JSONでの書き出しと読み込み。

同じ `index.html` を Claude のアーティファクトとして公開し、`db` / `user` / `desktop` を
有効にすると、端末間の同期、デスクトップアプリ化、メニューバーへの常駐が加わります。
該当のコードはスクリプト末尾にまとめてあり、通常のブラウザでは何もしません。
一人ひとりが自分のアーティファクトを持てば記録は分かれるので、共有の設定も管理も不要です。

スマホは、Safari（iPhone）またはChrome（Android）で開いて「ホーム画面に追加」すると、
アイコン付きの全画面アプリとして立ち上がります。経過時間は時刻の差分で計算しているので、
閉じてもスリープしても時間はずれません。朝デスクで開始して、夕方スマホで終了、もできます。

---

## License

MIT. See [LICENSE](LICENSE).
