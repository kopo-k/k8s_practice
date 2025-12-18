# Kubernetes 学習プラン

## フェーズ1: 基礎知識と環境構築 (1-2週間)

### 1. Kubernetesの基本概念
- [x] Kubernetesとは何か、なぜ必要なのか
- [x] コンテナオーケストレーションの理解
- [x] k8sアーキテクチャの概要（Master/Worker、Control Plane）

### 2. ローカル環境構築
- [x] Docker Desktopまたはminikubeのセットアップ
- [x] kubectlのインストールと設定
- [x] 最初のクラスタ起動と動作確認

## フェーズ2: 基本リソースの理解 (2-3週間)

### 3. Pod
- [x] Podの概念と役割
- [x] Podマニフェストの作成
- [x] kubectl基本コマンド（get, describe, logs, exec）

### 4. Deployment
- [ ] Deploymentによるアプリケーション管理
- [ ] レプリカセットの理解
- [ ] ローリングアップデートとロールバック

### 5. Service
- [ ] ClusterIP、NodePort、LoadBalancerの違い
- [ ] サービスディスカバリ
- [ ] Pod間通信

## フェーズ3: 設定と永続化 (2週間)

### 6. ConfigMapとSecret
- [ ] 設定情報の外部化
- [ ] 環境変数とボリュームマウント
- [ ] 機密情報の管理

### 7. Volume
- [ ] emptyDir、hostPathの理解
- [ ] PersistentVolume (PV)とPersistentVolumeClaim (PVC)
- [ ] StorageClassの概念

## フェーズ4: 応用リソース (2-3週間)

### 8. Namespace
- [ ] リソースの論理分離
- [ ] マルチテナント環境の構築

### 9. Ingress
- [ ] 外部アクセスの制御
- [ ] ルーティングルールの設定
- [ ] TLS/SSL設定

### 10. その他の重要リソース
- [ ] DaemonSet
- [ ] StatefulSet
- [ ] Job/CronJob

## フェーズ5: 実践プロジェクト (継続的)

### 11. アプリケーションデプロイ
- [ ] シンプルなWebアプリケーションのデプロイ
- [ ] データベースとの連携
- [ ] マイクロサービスアーキテクチャの構築

### 12. 監視とトラブルシューティング
- [ ] リソース監視
- [ ] ログ収集
- [ ] デバッグ手法

### 13. セキュリティとベストプラクティス
- [ ] RBAC（Role-Based Access Control）
- [ ] NetworkPolicy
- [ ] Security Context

## 学習方法

各トピックについて以下のステップで学習します：

1. **理論学習** - Claudeが概念を説明
2. **演習問題** - 実際に手を動かす課題を提供
3. **実践** - あなたが演習を実施
4. **解答確認** - 解答例と解説で理解を深める

### 各トピックの成果物

- `理論/XX_トピック名.md` - 概念説明
- `演習/XX_トピック名_演習.md` - 演習問題
- `解答/XX_トピック名_解答.md` - 解答例と解説
- `k8s_practice/manifests/` - 実践用マニフェスト

## 学習リソース

- 公式ドキュメント: https://kubernetes.io/docs/
- Kubernetes by Example: https://kubernetesbyexample.com/
- ハンズオン演習: Katacoda、Play with Kubernetes

## 進捗管理

各項目を完了したら `[ ]` を `[x]` に変更して進捗を記録していきます。
理論学習と演習の両方を完了したら、チェックを入れます。
