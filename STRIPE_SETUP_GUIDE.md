# Stripe決済統合 - セットアップガイド

## 🎯 概要

タスクツリーアプリにStripe決済機能を統合するための完全ガイドです。

## 📋 事前準備

### 1. Stripeアカウント作成

1. **Stripeにサインアップ**  
   https://dashboard.stripe.com/register

2. **テストモードを有効化**  
   - ダッシュボード左上のトグルで「テストモード」をON

### 2. 必要なキーを取得

#### Stripeダッシュボードで取得:

| キー | 場所 | 用途 |
|------|------|------|
| Publishable Key | API Keys | フロントエンド用 |
| Secret Key | API Keys | バックエンド用 |
| Webhook Secret | Webhooks | Webhook検証用 |

## 🚀 セットアップ手順

### Step 1: Stripeで商品とプライスを作成

1. **Stripeダッシュボード → Products**

2. **4つの商品を作成:**

#### ベーシックプラン
- Product name: `タスクツリー - ベーシック`
- Pricing: `¥980/月` (Recurring)
- Price ID: `price_basic` (メモしておく)

#### プロプラン
- Product name: `タスクツリー - プロ`
- Pricing: `¥1,980/月` (Recurring)
- Price ID: `price_pro`

#### エンタープライズプラン
- Product name: `タスクツリー - エンタープライズ`
- Pricing: `¥4,980/月` (Recurring)
- Price ID: `price_enterprise`

### Step 2: データベースセットアップ

1. **Supabaseの SQL Editorを開く**  
   https://supabase.com/dashboard/project/YOUR_PROJECT/sql/new

2. **スキーマを実行**
```bash
# sql/stripe_schema.sqlの内容を実行
```

3. **完了確認**
   - `subscriptions` テーブルが作成されている
   - `user_limits` テーブルが作成されている
   - `payment_history` テーブルが作成されている
   - RLSポリシーが有効化されている

### Step 3: Supabase Edge Functionsをデプロイ

#### 3-1. Supabase CLIをインストール

```bash
# macOS/Linux
brew install supabase/tap/supabase

# Windows (Scoop)
scoop bucket add supabase https://github.com/supabase/scoop-bucket.git
scoop install supabase
```

#### 3-2. Supabaseにログイン

```bash
supabase login
```

#### 3-3. プロジェクトをリンク

```bash
cd webapp
supabase link --project-ref YOUR_PROJECT_ID
```

#### 3-4. 環境変数を設定

```bash
# Stripe Secret Key
supabase secrets set STRIPE_SECRET_KEY=sk_test_your_secret_key

# Stripe Webhook Secret（後で設定）
supabase secrets set STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret

# Supabase設定
supabase secrets set SUPABASE_URL=https://your-project.supabase.co
supabase secrets set SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# フロントエンドURL
supabase secrets set FRONTEND_URL=https://your-app.netlify.app
```

#### 3-5. Edge Functionsをデプロイ

```bash
# Checkout Session作成関数
supabase functions deploy create-checkout-session

# Webhook処理関数
supabase functions deploy stripe-webhook
```

### Step 4: Stripe Webhookの設定

1. **Stripeダッシュボード → Developers → Webhooks**

2. **「Add endpoint」をクリック**

3. **Endpoint URLを設定**
```
https://YOUR_PROJECT_ID.supabase.co/functions/v1/stripe-webhook
```

4. **イベントを選択**
   - `checkout.session.completed`
   - `customer.subscription.created`
   - `customer.subscription.updated`
   - `customer.subscription.deleted`
   - `invoice.payment_succeeded`
   - `invoice.payment_failed`

5. **Webhook Secretをコピー**
   - `whsec_...` で始まる文字列
   - Edge Functionsの環境変数に設定:
```bash
supabase secrets set STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret
```

### Step 5: フロントエンド環境変数の設定

#### ローカル開発用（.env.local）

```bash
# .env.localファイルを作成
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_your_publishable_key
VITE_FRONTEND_URL=http://localhost:3000
```

#### Netlify本番環境

1. **Netlify Dashboard → Site settings → Environment variables**

2. **変数を追加:**
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - `VITE_STRIPE_PUBLISHABLE_KEY`
   - `VITE_FRONTEND_URL` (例: `https://your-app.netlify.app`)

### Step 6: Price IDを更新

`src/lib/stripe.js` を開き、実際のPrice IDを設定:

```javascript
export const PLANS = {
  basic: {
    priceId: 'price_1abc123...', // Stripeで作成したPrice ID
  },
  pro: {
    priceId: 'price_2def456...',
  },
  enterprise: {
    priceId: 'price_3ghi789...',
  },
};
```

## 🧪 テスト

### テスト用カード番号

| カード | 結果 |
|--------|------|
| `4242 4242 4242 4242` | 成功 |
| `4000 0000 0000 9995` | 失敗（残高不足） |

### テストフロー

1. **アプリにアクセス**
2. **新規登録/ログイン**
3. **プラン選択ボタンをクリック**
4. **プロプランを選択**
5. **Stripe Checkoutページで支払い情報を入力**
6. **支払い完了**
7. **アプリに戻る**
8. **プランが「プロ」に変更されていることを確認**

## 📊 動作確認

### Supabaseで確認

```sql
-- サブスクリプション確認
SELECT * FROM subscriptions;

-- 制限確認
SELECT * FROM user_limits;

-- 支払い履歴確認
SELECT * FROM payment_history;
```

### Stripeダッシュボードで確認

1. **Payments** → 支払いが記録されている
2. **Subscriptions** → サブスクリプションが作成されている
3. **Webhooks** → イベントが正常に処理されている

## 🔧 トラブルシューティング

### よくあるエラー

#### 1. Checkout Sessionが作成されない

**原因:**
- Price IDが間違っている
- Stripe Secret Keyが設定されていない

**解決策:**
```bash
# Price IDを確認
stripe prices list

# Secret Keyを再設定
supabase secrets set STRIPE_SECRET_KEY=sk_test_your_secret_key
```

#### 2. Webhookが動作しない

**原因:**
- Webhook Secretが間違っている
- Edge FunctionのURLが間違っている

**解決策:**
```bash
# Webhook Secretを再設定
supabase secrets set STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret

# Edge FunctionのURLを確認
supabase functions list
```

#### 3. サブスクリプションがDBに保存されない

**原因:**
- RLSポリシーが正しく設定されていない
- Service Role Keyが設定されていない

**解決策:**
```sql
-- RLSポリシーを確認
SELECT * FROM pg_policies WHERE tablename = 'subscriptions';

-- Service Role Keyを再設定
supabase secrets set SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
```

## 🚀 本番環境への移行

### 1. Stripeを本番モードに切り替え

1. Stripeダッシュボードで「本番モード」に切り替え
2. 本番用のAPIキーを取得
3. 本番用の商品とプライスを作成

### 2. 環境変数を本番用に更新

```bash
# Netlify環境変数を本番用に更新
VITE_STRIPE_PUBLISHABLE_KEY=pk_live_your_live_key

# Edge Functions環境変数を本番用に更新
supabase secrets set STRIPE_SECRET_KEY=sk_live_your_live_key
supabase secrets set STRIPE_WEBHOOK_SECRET=whsec_your_live_webhook_secret
supabase secrets set FRONTEND_URL=https://your-app.netlify.app
```

### 3. Webhookを本番用に再設定

1. Stripeダッシュボード → Webhooks（本番モード）
2. 新しいEndpointを追加
3. 新しいWebhook Secretを取得
4. Edge Functionsに設定

## 📈 次のステップ

- [ ] Customer Portal統合（サブスクリプション管理画面）
- [ ] プラン変更機能
- [ ] 支払い履歴ページ
- [ ] インボイス自動発行
- [ ] キャンセル防止施策
- [ ] アップセル/クロスセル

---

**✅ セットアップ完了！Stripe決済が有効化されました。**
