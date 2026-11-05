# Discord Role Bot

リアクションを付けるとロールを付与し、リアクションを外すとロールを解除する discord.py Bot です。

## 機能

- /role-panel-create：ロール選択パネルを作成
- /role-panel-add：パネルにリアクションとロールの組み合わせを登録
- /role-panel-remove：登録済みの組み合わせを削除
- Unicode絵文字・サーバー絵文字に対応
- Bot再起動後も data/reaction_roles.json から設定を復元
- リアクション追加・削除の両方を検知

## 必要環境

- Python 3.10以上
- discord.py 2.x
- python-dotenv

## セットアップ

```bash
git clone https://github.com/walnut1210/Discord-role-bot.git
cd Discord-role-bot
python -m venv .venv
```

Windows：
```powershell
.venv\Scripts\activate
```

macOS / Linux：
```bash
source .venv/bin/activate
```

依存関係をインストールします。

```bash
python -m pip install -r requirements.txt
```

.env.example を .env にコピーし、DISCORD_TOKENを設定してください。GUILD_IDはテスト用サーバーへスラッシュコマンドを即時登録したい場合のみ設定します。

Bot TokenをGitHubへアップロードしないでください。

## Discord側の設定

OAuth2 URL Generatorで bot と applications.commands を選択して招待します。

必要なBot権限：
- View Channels
- Send Messages
- Embed Links
- Add Reactions
- Read Message History
- Manage Roles

Botのロールを付与対象ロールより上位に配置してください。Privileged Gateway Intents（Server Members、Message Content、Presence）は不要です。

## 使い方

1. /role-panel-create を実行し、設置先チャンネル・タイトル・説明を指定します。
2. 作成されたパネルのメッセージIDをコピーします。
3. /role-panel-add で message_id、role、emoji を指定して対応を登録します。ロールの数だけ繰り返します。
4. 利用者がリアクションを付けるとロールが付与され、外すと解除されます。

登録解除は /role-panel-remove で message_id と emoji を指定します。

## データ保存

設定は data/reaction_roles.json に保存されます。ホスティング環境では再起動後も保持される永続ストレージを使用してください。

## 将来の統合について

ロール機能はBot本体から独立したCogとして cogs/role_reaction.py に実装しています。将来 Discord-bot へ統合するときは、このCogファイルと cogs/__init__.py をコピーし、統合先Botの setup_hook で次を呼び出します。

```python
await self.load_extension("cogs.role_reaction")
```

統合先にも guilds と guild_reactions のIntent、およびManage Roles権限が必要です。CogはBotインスタンスを自分で生成せず、既存のBotに機能を追加する設計です。

## License

MIT License（LICENSE）
