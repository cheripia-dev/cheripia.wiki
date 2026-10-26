CherryPick 4.17.0 から Cheripia 1.13.0 へ移行する手順です。Docker Compose 構成での移行を前提とします。

**事前にバックアップを作成し、実際に作業を行う前に別環境での動作試験を行うことを強く推奨します。**

## 前提

- 移行元: `noridev/cherrypick:4.17.0`
- 移行先: `ghcr.io/cheripia-dev/cheripia:1.13.0`
- DB: `postgres:18-alpine`(ボリューム `./db:/var/lib/postgresql`)※**そのまま維持**
- Redis: `redis:7-alpine`
- Cheripia 1.13.0 は CherryPick 4.17.0 / Misskey 2026.10.1 ベース

> 4.17.0 の公式 `compose_example.yml` は `postgres:18-alpine` + `./db:/var/lib/postgresql` です。Cheripia の `compose_example.yml` と同じ配置なので、このバージョンからの移行は DB 構成もそのまま流用できます。

## 1. バックアップ

```bash
# DB をダンプ
docker compose exec db pg_dump -U <POSTGRES_USER> -d <POSTGRES_DB> -Fc > backup_4.17.0.dump

# files / config をコピー
cp -a files files.bak
cp -a .config .config.bak
```

**DBディレクトリをアーカイブファイルなどでバックアップを作成しておくことも推奨します**

## 2. Cheripia 1.13.0 への差し替えと起動

`compose.yml` の web サービスの `image:` を差し替えます。

```yaml
services:
  web:
    image: ghcr.io/cheripia-dev/cheripia:1.13.0   # ← ここを差し替え
```

起動します。

```bash
docker compose up -d web
docker compose logs -f web
```

起動時に自動で DB マイグレーションが実行されます。

```
384 migrations are already loaded in the database.
425 migrations were found in the source code.
41 migrations are new migrations must be executed.
```

## 3. マイグレーションエラーの修正

以下の 5 件が失敗します(フォーク間のマイグレーション名・タイムスタンプの相違が原因)。

```
error: error: relation "note_schedule" already exists
Migration "Schedulenote1699437894737" failed, error: relation "note_schedule" already exists
```

```
error: error: column "expiresAt" of relation "note_schedule" does not exist
Migration "NotescheduledAt1731120026282" failed, ...
```

```
error: error: column "noteEditHistory" of relation "note" does not exist
Migration "noteEditHistoryLength1729171469427" failed, ...
```

```
error: error: column "quarantineLimited" of relation "instance" already exists
Migration "AddQuarantineLimited1734500881453" failed, ...
```

```
error: error: column "dnsNames" of relation "user_ip" already exists
Migration "UserIpsAdddnsNames1746361416550" failed, ...
```

### 原因と対応

| 失敗するマイグレーション | 内容 | 対応 |
|---|---|---|
| `Schedulenote1699437894737` | `note_schedule` テーブルを作成 | 4.17.0 側の `ScheduleNote`(大文字 S、タイムスタンプ同じ)で作成済みのため適用済み登録 |
| `NotescheduledAt1731120026282` | `note_schedule.expiresAt` を `scheduledAt` にリネーム | 4.17.0 側では `scheduleNote.js` の時点で `scheduledAt` で作成済みのため `expiresAt` が存在せず失敗。適用済み登録 |
| `noteEditHistoryLength1729171469427` | `note.noteEditHistory` 列を varchar(8192)\[\] に ALTER | 4.17.0 では既に `RemoveNoteEditHistory` で列が削除済み。適用しても無意味のため適用済み登録 |
| `AddQuarantineLimited1734500881453` | `instance.quarantineLimited` 列を追加 | 4.17.0 側の `AddInstanceQuarantineLimited`(同 SQL、タイムスタンプ違い)で追加済みのため適用済み登録 |
| `UserIpsAdddnsNames1746361416550` | `user_ip.dnsNames` 列を追加 | 4.17.0 側の `UserIpsAddDnsNames`(同タイムスタンプ・同 SQL、名前の大文字小文字違い)で追加済みのため適用済み登録 |

「カラムが既に存在する」2 件は、追加しようとしているカラムが実在することを確認してから登録してください。

```bash
docker compose exec db psql -U <POSTGRES_USER> -d <POSTGRES_DB> \
  -c "SELECT column_name FROM information_schema.columns WHERE table_name='instance' AND column_name='quarantineLimited';" \
  -c "SELECT column_name FROM information_schema.columns WHERE table_name='user_ip' AND column_name='dnsNames';"
```

### 修正手順

`migrations` テーブルに 5 件を登録します。

```bash
docker compose exec db psql -U <POSTGRES_USER> -d <POSTGRES_DB> \
  -c "INSERT INTO migrations (timestamp, name) VALUES \
      (1699437894737, 'Schedulenote1699437894737'), \
      (1731120026282, 'NotescheduledAt1731120026282'), \
      (1729171469427, 'noteEditHistoryLength1729171469427'), \
      (1734500881453, 'AddQuarantineLimited1734500881453'), \
      (1746361416550, 'UserIpsAdddnsNames1746361416550');"
```

### 再起動

```bash
docker compose restart web
docker compose logs -f web
```

残りのマイグレーション(36 件)が実行され、起動します。完了時は `425` マイグレーションになります。

```
DONE *	[core boot]	Now listening on port 3000 on http://localhost:3000
```

## 注意点

- PostgreSQL 18 のまま維持してください(ここからの移行は DB 構成をそのまま流用できます)。
- チャンネルのフォロー管理が変更されるため既存のチャンネルフォローはすべて削除されます

---

## 付記: 経路の途中に Misskey 本家が含まれる場合

上記の手順は、**移行元がはじめから CherryPick であること**を前提としています。もし実際の移行経路が

```
Misskey 本家 → CherryPick 4.17.0 → Cheripia 1.13.0
```

のように、途中に **Misskey 本家のバージョンを経由している**場合は、上記の 5 件の修正だけでは不足し、**追加でもう 1 件の手動修正が必要**になります。

### なぜ追加修正が必要か

**同じマイグレーション名でありながら中身が異なる**ケースが存在します。具体的には `Fix1690417561187` というマイグレーションで、

- **Misskey 版**: `renote_muting` と `instance` の index 名を旧名から新名へ変更する
- **CherryPick 版**: `preservedUsernames` の default 値変更のみ(index には触れない)

という別内容になっています。マイグレーション名(タイムスタンプ)が同じであるため、Misskey の段階で一度実行済みとして記録されると、その後 CherryPick を経由しても同名マイグレーションはスキップされ、**index は Misskey 版のまま**残ります。

この状態で Cheripia 1.13.0 側の `Fix1767787474213` が実行されると、旧名 index の DROP を試みて以下のように失敗します。

```
error: error: index "IDX_2cd3b2a6b4cf0b910b260afe08" does not exist
Migration "Fix1767787474213" failed, ...
```

`Fix1767787474213` が作成しようとしている新しい index(`ad` テーブルの `IDX_3fcc2c589eaefc205e0714b99c`、`channel_favorite` テーブルの `IDX_c71faf11f0a28a5c0bb506203c`)は、Misskey 側の `Fix1690417561187` によってすでに作成済みのため、実質的には適用済みとして登録すれば問題ありません。

### 対応(6件目の登録)

事前に対象 index の実在を確認してください。

```bash
docker compose exec db psql -U <POSTGRES_USER> -d <POSTGRES_DB> \
  -c "SELECT indexname FROM pg_indexes WHERE tablename IN ('ad','channel_favorite','instance','renote_muting') ORDER BY tablename;"
```

確認できたら、`migrations` テーブルへの登録 SQL に 6 件目として追加します。

```bash
docker compose exec db psql -U <POSTGRES_USER> -d <POSTGRES_DB> \
  -c "INSERT INTO migrations (timestamp, name) VALUES \
      (1699437894737, 'Schedulenote1699437894737'), \
      (1731120026282, 'NotescheduledAt1731120026282'), \
      (1729171469427, 'noteEditHistoryLength1729171469427'), \
      (1734500881453, 'AddQuarantineLimited1734500881453'), \
      (1746361416550, 'UserIpsAdddnsNames1746361416550'), \
      (1767787474213, 'Fix1767787474213');"
```

再起動すれば残りのマイグレーションが実行されます。この経路でも最終的に **425 マイグレーション**で起動します。

### 判断の目安

- 移行元が **CherryPick(4.17.0 など)そのもの** → 上記「3. マイグレーションエラーの修正」の 5 件のみで OK。
- 移行元が **Misskey 本家を経由している**(DB の生い立ちに Misskey が含まれる)→ `Fix1767787474213` を含めた **6 件**の登録が必要。

見分け方としては、`pg_indexes` で `renote_muting` / `instance` テーブルの index 名を確認し、新名(`IDX_f7b9d338207e40e768e4a5265a` 系)になっていれば Misskey 経由の可能性が高いです。判断に迷う場合は、`migrations` テーブルに `Fix1690417561187` が記録されているかどうかや、DB のこれまでの移行履歴を確認してください。
