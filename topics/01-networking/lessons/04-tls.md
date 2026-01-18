# TLS（Transport Layer Security）

## TLSとは

通信を暗号化し、**盗聴・改ざん・なりすまし**を防ぐプロトコル。HTTPSの「S」の部分。

```
HTTP  → 平文で通信（読み放題）
HTTPS → TLSで暗号化（解読不能）
```

---

## TLSが提供する3つの保護

| 保護 | 脅威 | 実現方法 |
|------|------|----------|
| 機密性 | 盗聴 | 共通鍵暗号（AES等） |
| 完全性 | 改ざん | MAC（メッセージ認証コード） |
| 認証 | なりすまし | 証明書（公開鍵基盤） |

---

## TLSハンドシェイク（TLS 1.2）

```
クライアント                           サーバー
     |                                    |
     |------ ClientHello ---------------->|  1. 対応する暗号方式リスト
     |                                    |
     |<----- ServerHello -----------------|  2. 選んだ暗号方式
     |<----- Certificate ----------------|  3. サーバー証明書
     |<----- ServerKeyExchange ----------|  4. 鍵交換パラメータ
     |<----- ServerHelloDone ------------|  5. サーバー側完了
     |                                    |
     |------ ClientKeyExchange --------->|  6. 鍵交換パラメータ
     |------ ChangeCipherSpec ---------->|  7. 暗号化開始通知
     |------ Finished ------------------>|  8. 完了
     |                                    |
     |<----- ChangeCipherSpec -----------|  9. 暗号化開始通知
     |<----- Finished -------------------|  10. 完了
     |                                    |
     |      [暗号化通信開始]              |
```

**2 RTT**かかる。

---

## TLS 1.3での改善

```
クライアント                           サーバー
     |                                    |
     |------ ClientHello + KeyShare ---->|  1. 暗号方式 + 鍵交換を同時に
     |                                    |
     |<----- ServerHello + KeyShare -----|  2.
     |<----- EncryptedExtensions --------|     ここから暗号化
     |<----- Certificate ----------------|
     |<----- Finished -------------------|
     |                                    |
     |------ Finished ------------------>|
     |                                    |
     |      [暗号化通信開始]              |
```

**1 RTT**に短縮。さらに0-RTT再接続も可能（セキュリティトレードオフあり）。

---

## 証明書の仕組み

### 証明書チェーン

```
ルート認証局（CA）の証明書
    ↓ 署名
中間認証局の証明書
    ↓ 署名
サーバー証明書（example.com）
```

- ルートCA証明書はOSやブラウザに事前インストール
- 信頼の連鎖で検証

### 証明書に含まれる情報

- ドメイン名（Common Name / SAN）
- 公開鍵
- 有効期限
- 発行者（CA）
- デジタル署名

### 検証プロセス

1. 証明書のドメインが一致するか
2. 有効期限内か
3. 署名が正しいか（上位CAの公開鍵で検証）
4. ルートCAまで辿れるか
5. 失効していないか（CRL/OCSP）

---

## 暗号化の流れ

### 鍵交換（なぜ必要？）

- 共通鍵暗号（AES）は高速だが、鍵の共有が問題
- 公開鍵暗号（RSA）は安全に交換できるが低速
- → 公開鍵暗号で共通鍵を安全に交換し、以降は共通鍵で高速に暗号化

### 現代の鍵交換：ECDHE

```
1. クライアント：秘密鍵a生成、公開値A=g^a を送信
2. サーバー：秘密鍵b生成、公開値B=g^b を送信
3. 共通鍵：クライアントはB^a、サーバーはA^b を計算
   → 同じ値になる（数学的性質）
```

**Forward Secrecy**: 秘密鍵が漏洩しても過去の通信は解読不能（毎回異なる一時鍵を使うため）

---

## よくあるTLSエラー

| エラー | 原因 |
|--------|------|
| NET::ERR_CERT_DATE_INVALID | 証明書の有効期限切れ |
| NET::ERR_CERT_COMMON_NAME_INVALID | ドメイン名不一致 |
| NET::ERR_CERT_AUTHORITY_INVALID | 信頼できないCA（自己署名等） |
| NET::ERR_CERT_REVOKED | 証明書が失効済み |

---

## Frontend関連

### Mixed Content

HTTPSページからHTTPリソースを読み込むと：
- 画像等：警告（表示はされる）
- スクリプト等：ブロック

```html
<!-- NG: Mixed Content -->
<script src="http://example.com/script.js"></script>

<!-- OK -->
<script src="https://example.com/script.js"></script>
```

### HSTS（HTTP Strict Transport Security）

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

「このドメインは常にHTTPSで接続せよ」とブラウザに指示。HTTPへのダウングレード攻撃を防止。
