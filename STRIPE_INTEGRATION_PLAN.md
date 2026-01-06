# Stripe決済統合プラン - タスクツリーアプリ

## 🎯 目的

タスクツリーアプリに有料プラン機能を追加し、Stripe経由で決済を実装する。

## 📋 実装する機能

### 1. プラン体系

| プラン | 料金 | 機能 |
|--------|------|------|
| **無料プラン** | ¥0/月 | - 最大10タスク<br>- 1プロジェクトのみ<br>- 基本機能 |
| **ベーシック** | ¥980/月 | - 無制限タスク<br>- 3プロジェクト<br>- チーム機能（3名まで） |
| **プロ** | ¥1,980/月 | - 無制限タスク<br>- 無制限プロジェクト<br>- チーム機能（10名まで）<br>- 優先サポート |
| **エンタープライズ** | ¥4,980/月 | - すべての機能<br>- 無制限チーム<br>- カスタムサポート |

### 2. 実装ステップ

#### Phase 1: データベース拡張
- `subscriptions` テーブルを追加
- `user_limits` テーブルを追加
- ユーザープランの管理

#### Phase 2: Stripe統合
- Stripe APIキー設定
- Checkout Session作成
- Webhook処理（支払い成功/失敗/キャンセル）
- サブスクリプション管理

#### Phase 3: フロントエンド実装
- プラン選択ページ
- 決済フロー
- プラン制限の表示
- アップグレード促進UI

#### Phase 4: 機能制限
- タスク数制限
- プロジェクト数制限
- チームメンバー数制限
- 機能へのアクセス制御

## 🔧 技術スタック

- **決済**: Stripe Checkout / Stripe Customer Portal
- **バックエンド**: Supabase Edge Functions（Webhook処理）
- **フロントエンド**: React + TailwindCSS
- **認証**: Supabase Auth（既存）

## 📦 必要なパッケージ

```json
{
  "@stripe/stripe-js": "^2.4.0",
  "stripe": "^14.10.0"
}
```

## 🗄️ データベーススキーマ

### subscriptions テーブル

```sql
CREATE TABLE subscriptions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  stripe_customer_id TEXT UNIQUE,
  stripe_subscription_id TEXT UNIQUE,
  plan_id TEXT NOT NULL, -- 'free', 'basic', 'pro', 'enterprise'
  status TEXT NOT NULL, -- 'active', 'canceled', 'past_due'
  current_period_start TIMESTAMPTZ,
  current_period_end TIMESTAMPTZ,
  cancel_at_period_end BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS
ALTER TABLE subscriptions ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own subscription"
  ON subscriptions FOR SELECT
  USING (auth.uid() = user_id);
```

### user_limits テーブル

```sql
CREATE TABLE user_limits (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE UNIQUE,
  max_tasks INTEGER DEFAULT 10,
  max_projects INTEGER DEFAULT 1,
  max_team_members INTEGER DEFAULT 1,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS
ALTER TABLE user_limits ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own limits"
  ON user_limits FOR SELECT
  USING (auth.uid() = user_id);
```

## 🌐 Stripe設定

### 商品とPrice ID

開発環境（Test Mode）:
- Free: `price_free` (¥0)
- Basic: `price_basic` (¥980/月)
- Pro: `price_pro` (¥1,980/月)
- Enterprise: `price_enterprise` (¥4,980/月)

本番環境（Live Mode）:
- 本番用のPrice IDを別途作成

## 🔐 セキュリティ

1. **Stripe Webhook Secret**: 環境変数で管理
2. **Stripe Secret Key**: サーバーサイドのみ（Edge Functions）
3. **Stripe Publishable Key**: フロントエンド用（公開可）

## 📈 実装優先順位

1. ✅ **Phase 1**: データベーススキーマ作成
2. ✅ **Phase 2**: Stripe統合（Checkout）
3. ✅ **Phase 3**: プラン選択UI
4. ✅ **Phase 4**: 機能制限実装
5. ⏳ **Phase 5**: Customer Portal統合
6. ⏳ **Phase 6**: アップグレード促進UI

## 🎨 UI/UX改善

- プラン比較テーブル
- 「無料で始める」ボタン
- 「今すぐアップグレード」バナー
- 制限到達時のモーダル
- 支払い履歴ページ

## 🚀 次のステップ

1. Stripeアカウント作成
2. APIキー取得
3. 商品とプライスを作成
4. データベーススキーマを実装
5. Edge Functionsでwebhook処理
6. フロントエンドでチェックアウト実装

---

**準備完了！実装を開始します。**
