# 🪟 Windows用 ダウンロード＆デプロイガイド

## ❗ 重要: tar.gz ファイルの問題について

**問題**: tar.gz ファイルをWindowsで「すべて展開」すると、ファイルが消える問題が発生します。

**解決策**: 代わりに **ZIP形式** のファイルを使用してください。

---

## 📥 ダウンロードリンク（ZIP形式）

### オプションA: ビルド済み dist フォルダのみ（推奨）
**即時デプロイ可能**

**手動でZIPファイルを作成する場合:**
1. 完全版をダウンロード
2. `dist` フォルダだけを選択
3. 右クリック → 送る → 圧縮(zip形式)フォルダー

**サイズ**: 約107KB  
**内容**: index.html + assets/

### オプションB: 完全版（ソースコード + ドキュメント）
**カスタマイズ・ビルド可能**

**プロジェクトバックアップ**:
```
https://www.genspark.ai/api/files/s/TWKF0CTT
```

**サイズ**: 約220KB  
**内容**: 
- src/ (ソースコード)
- dist/ (ビルド済み)
- ドキュメント
- 設定ファイル

---

## 📦 Windowsでの展開手順

### 方法1: 標準の「すべて展開」
1. ダウンロードしたファイルを右クリック
2. 「すべて展開」を選択
3. 展開先を選択して「展開」

### 方法2: 7-Zip（推奨）
1. 7-Zipをインストール（無料）
   - https://7-zip.org/
2. ファイルを右クリック → 7-Zip → ここに展開

---

## 🚀 デプロイ手順（3ステップ）

### ステップ1: Supabase SQLの実行

**URL**: https://supabase.com/dashboard/project/teiajvhetkzjneuaccoq/sql/new

**実行するSQL**: プロジェクト内の `supabase_schema.sql` を開いてコピー、貼り付けて「Run」

または、以下のSQLを直接コピー:

```sql
-- Task Tree Database Schema
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE IF NOT EXISTS tasks (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE NOT NULL,
  tree_data JSONB NOT NULL DEFAULT '[]'::jsonb,
  team_data JSONB NOT NULL DEFAULT '[]'::jsonb,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL,
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL,
  UNIQUE(user_id)
);

CREATE INDEX IF NOT EXISTS idx_tasks_user_id ON tasks(user_id);
CREATE INDEX IF NOT EXISTS idx_tasks_updated_at ON tasks(updated_at DESC);

ALTER TABLE tasks ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own tasks"
  ON tasks FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own tasks"
  ON tasks FOR INSERT
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own tasks"
  ON tasks FOR UPDATE
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete own tasks"
  ON tasks FOR DELETE
  USING (auth.uid() = user_id);

CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = timezone('utc'::text, now());
  RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_tasks_updated_at
  BEFORE UPDATE ON tasks
  FOR EACH ROW
  EXECUTE PROCEDURE update_updated_at_column();

GRANT ALL ON tasks TO authenticated;
GRANT ALL ON tasks TO service_role;
```

### ステップ2: Netlify環境変数の設定

**URL**: https://app.netlify.com/sites/kaleidoscopic-cocada-6ef70e/configuration/env

**追加する変数（2つ）:**

**変数1:**
```
Key:    VITE_SUPABASE_URL
Value:  https://teiajvhetkzjneuaccoq.supabase.co
Scopes: ✓ Production ✓ Deploy previews ✓ Branch deploys
```

**変数2:**
```
Key:    VITE_SUPABASE_ANON_KEY
Value:  sb_publishable_wzUnECcXBlHC4fb3C5Hy-A_ytUL0dHJ
Scopes: ✓ Production ✓ Deploy previews ✓ Branch deploys
```

### ステップ3: Netlify Drop でデプロイ

**URL**: https://app.netlify.com/sites/kaleidoscopic-cocada-6ef70e/deploys

1. 展開したフォルダから `dist` フォルダを見つける
2. `dist` フォルダ全体をNetlifyのデプロイエリアにドラッグ＆ドロップ
3. 約30秒で完了

---

## 📝 フォルダ構造の確認

展開後、以下の構造になっているはずです：

```
task-tree-complete/
├── dist/                    ← これをNetlifyにデプロイ
│   ├── index.html
│   └── assets/
│       ├── index-*.css
│       └── index-*.js
│
├── src/                     ← ソースコード
├── DEPLOYMENT_QUICK_START.md
├── COMPLETE_SETUP_GUIDE.md
├── README.md
└── supabase_schema.sql
```

---

## ❓ トラブルシューティング

### 問題: ファイルが空または消える

**原因**: tar.gz形式をWindowsで展開しようとした

**解決策**: 
1. ZIP形式のファイルをダウンロード
2. 7-Zipを使用して展開

### 問題: dist フォルダが見つからない

**確認**:
1. 展開したフォルダ内を確認
2. `dist` という名前のフォルダを探す
3. 中に `index.html` と `assets` フォルダがあるか確認

### 問題: Netlifyで「ファイルをドロップ」が表示されない

**解決策**:
1. Netlify Deploysページを開く
2. 「Need to update your site? Drag and drop...」というエリアを探す
3. そこに `dist` フォルダをドラッグ

---

## ✅ デプロイ成功の確認

1. **Netlify Deploysページ**
   - 「Published」が表示される

2. **アプリを開く**
   - https://kaleidoscopic-cocada-6ef70e.netlify.app

3. **ログイン機能を確認**
   - ヘッダー右側に「ログイン」ボタンが表示される
   - クリックするとモーダルが開く

---

## 📞 サポート

### 推奨ツール
- **7-Zip**: https://7-zip.org/ (無料)
- **解凍に最適**

### よくある質問

**Q: ZIPファイルはどこでダウンロードできますか？**
A: 上記の「ダウンロードリンク」セクションを参照してください。

**Q: tar.gzファイルしかない場合は？**
A: 7-Zipで2回解凍してください：
   1. 右クリック → 7-Zip → ここに展開 (.tar ファイルが出る)
   2. .tarファイルを右クリック → 7-Zip → ここに展開

**Q: distフォルダの中身だけをアップロードしてもいいですか？**
A: いいえ、`dist` フォルダごとアップロードしてください。

---

## 🎉 完成！

すべての手順が完了すると、Task Treeアプリがデプロイされ、以下の機能が使えます：

- ✅ ログイン/サインアップ
- ✅ データベース自動保存
- ✅ 複数デバイス同期
- ✅ タスク管理機能

---

**所要時間**: 5-10分  
**最終更新**: 2026-01-05
