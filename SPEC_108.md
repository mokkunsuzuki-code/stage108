# QSP-108 Formal Specification  
Version: QSP-108-v1  
Author: Motoohiro Suzuki  
Year: 2025  

---

# 1. Overview

QSP-108 は、量子鍵配送（QKD）で共有された鍵を入力に使い、  
**HKDF-SHA256 + AES-256-GCM** による量子安全通信を実現する  
“次世代暗号プロトコル” です。

目的：
- 量子攻撃（Harvest Now, Decrypt Later）への耐性
- 認証付き暗号 (AEAD) による改ざん検出
- プロトコル情報を AAD として保護
- 実務レベルで実装可能な軽量暗号

---

# 2. Protocol Flow

Alice Bob
|--- QKD Shared Key (pre-shared) ---|
| |
|--- Encrypt(plaintext, QKDkey) --->|
| |
|<------- Decrypt(ciphertext) ------|

yaml
コードをコピーする

---

# 3. Key Derivation

生の QKD鍵（IKM）から HKDF により AES鍵を導出する：

salt = "QSP-108-HKDF-SALT"
PRK = HMAC_SHA256(salt, IKM)

info = b"QSP-108-AES-KEY" + AAD
AES_KEY = HKDF-Expand(PRK, info, 32 bytes)

yaml
コードをコピーする

AES鍵の長さは 256bit。

---

# 4. Encryption

AES-256-GCM を使用：

ciphertext = AESGCM(AES_KEY).encrypt(
nonce,
plaintext,
aad_bytes
)

yaml
コードをコピーする

nonce: 96bit  
aad_bytes: JSON でエンコードした associated_data

---

# 5. Ciphertext Format (JSON)

{
"version": "QSP-108-v1",
"nonce": "<base64>",
"ciphertext": "<base64>",
"associated_data": {...}
}

yaml
コードをコピーする

---

# 6. Security Features

- 認証付き暗号（AES-GCM）
- AAD によるプロトコル改ざん検知
- HKDF によるプライバシー増幅
- QKD をベースにした量子耐性
- メタデータ保護（role, purpose, timestamp）

---

# 7. Future Extensions

- PQC (Kyber) のハイブリッド化  
- 長距離 QKD ネットワーク統合  
- TLS1.3 への QSP-108 プロトコル組み込み  
- server108 / client108 によるネットワーク通信（Stage109）

---

# 8. License
MIT License（README に準拠）
