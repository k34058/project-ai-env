# 要件定義書：プロジェクト単位生成AI環境構築（Claude × AWS）

## 1. 背景
当社は公的統計支援・市場調査等において、個人情報・調査回答など高度に機微なデータを扱う。  
既存の生成AI（Microsoft Enterprise Copilot、Box AI）は情報セキュリティレベル2までの対応であり、  
業務プロジェクト内で扱うレベル3〜4の情報を利用できる生成AI環境が不足している。

本要件定義は **AWS 上でプロジェクト単位の閉域 AI 環境** を構築し、  
安全かつ柔軟な業務活用を実現することを目的とする。

---

## 2. 必要要件（Must）

### 2-1. ネットワーク
- インターネット不可（完全閉域）
- 社内 LAN（執務室） → DirectConnect → AWS のみ
- VPC Endpoint（PrivateLink）経由で Amazon Bedrock を利用
- 国内リージョン（東京 / 大阪）限定利用

### 2-2. セキュリティ
- データ保持禁止（Bedrock はデータ保持ゼロ）
- アップロードしたデータはプロジェクト終了後に完全削除
- プロジェクト間データアクセス不可（VPC単位で完全分離）
- CloudTrail / CloudWatch によるアクセス・操作ログ取得必須

### 2-3. ID / 認証
- Azure AD（Microsoft Entra ID）と SSO（SAML）連携
- プロジェクト単位でアクセス権限・ロールを完全分離
- AD グループ単位でロール割当可能

### 2-4. 機能要件
- Claude Code（EC2）によるコード生成・解析
- Claude（Bedrock）への安全な閉域アクセス
- RAG（仕様書・審査基準・調査票などの参照データ検索）
- プロジェクトごとに独立したナレッジデータ保持
- 環境の Open / Close は自動化または半自動化
- 短期プロジェクトにも対応（構築時間 15 分以内）

### 2-5. データ管理
- S3（閉域・暗号化）
- ライフサイクル設定（期限付き自動削除）
- RAG ベクトルストア（OpenSearch Serverless または Knowledge Base）

---

## 3. 提案依頼（AWS に相談したいポイント）
- 最高のセキュリティで運用するための **プロジェクト単位 VPC 構成案**
- DirectConnect + VPC Endpoint + Bedrock のネットワーク設計最適化
- Azure AD 連携（IAM Identity Center）の構築ステップ
- RAG 構成（Knowledge Base / Kendra / OpenSearch）比較と推奨案
- IAM 分離とログ設計（CloudTrail・Bedrock Logging・CloudWatch）
- Terraform / CloudFormation による自動構築テンプレ
- PoC 構築および運用コストの試算
- プロジェクト終了時における安全なデータ削除フロー

---

# ④ Terraform 設計テンプレ（設計方針案）

> ※コピペでそのまま構築できるコードではなく、AWS 打ち合わせ用の“設計方針テンプレート”です。

## 1. VPC モジュール
- VPC
- Private Subnet（EC2 / S3 Endpoint / Bedrock Endpoint）
- Route Table（DirectConnect → PrivateLink のみ許可）
- NACL（必要に応じて）

## 2. ネットワーク（Terraform リソース例）
```hcl
resource "aws_vpc" "project" {
  ...
}

resource "aws_subnet" "private" {
  ...
}

resource "aws_vpc_endpoint" "bedrock" {
  service_name      = "com.amazonaws.ap-northeast-1.bedrock"
  vpc_id            = aws_vpc.project.id
  vpc_endpoint_type = "Interface"
}


resource "aws_vpc_endpoint" "s3" {
  vpc_id            = aws_vpc.project.id
  service_name      = "com.amazonaws.ap-northeast-1.s3"
  vpc_endpoint_type = "Gateway" # ★S3はGateway Endpoint
}
