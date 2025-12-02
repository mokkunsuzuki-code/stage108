# Stage108 – QSP-108: Quantum-Safe Protocol

**QSP-108（Quantum Safe Protocol v1）** は、  
量子鍵配送（QKD）で共有された鍵をもとに、  
**HKDF + AES-256-GCM** を使って世界標準レベルの安全性を実現する  
“量子安全暗号プロトコル” です。

このステージでは、以下を実装しています。

---

## 🚀 特徴（Features）

### ✔ 量子鍵（QKDキー）から安全に鍵導出  
- HKDF-SHA256 を使用  
- salt と AAD（プロトコル情報）を組込み  
- QKD のプライバシー増幅を暗号レイヤー側で補強

### ✔ AES-256-GCM（認証付き暗号）  
- 改ざん検知  
- 軽量・高速  
- TLS1.3 と同じレベルの信頼性

### ✔ AAD（追加認証データ）でメタ情報を保護  
- プロトコルバージョン  
- ロール（Alice/Bob）  
- 用途  
- タイムスタンプ  
- 任意のメタデータ

### ✔ サーバー/クライアントは未実装（段階109で実施）  
Stage108 は **プロトコルの完成が目的**。  
通信は次の Stage109 で統合します。

---

## 📁 構成 (Folder Structure)

stage108/
├── qsp_108_protocol.py # プロトコル本体（AES-GCM + HKDF）
├── run_qsp108.py # デモ実行コード
├── SPEC_108.md # プロトコル正式仕様書
└── README.md # このファイル

yaml
コードをコピーする

---

## 🔧 実行方法（Run）

### 1. 依存ライブラリのインストール

pip install cryptography

shell
コードをコピーする

### 2. プロトコル単体のデモ

python qsp_108_protocol.py

shell
コードをコピーする

### 3. 統合デモ（推奨）

python run_qsp108.py

yaml
コードをコピーする

成功すると：

- QKD鍵を生成  
- 暗号化  
- 復号  
が正しく行われます。

---

## 🧠 目的（Purpose）

Stage108 の目標は  
**世界に通用する「自作暗号プロトコル」を作ること** です。

QSP-108 は、あなたの学習ステップの集大成として：

- QKD  
- 誤り訂正  
- プライバシー増幅  
- 量子安全暗号化  
の“まとめとなるプロトコルレイヤー”です。

---

## 📜 LICENSE（MIT）

MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

（以下略、MIT全文）

yaml
コードをコピーする
