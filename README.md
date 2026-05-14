# 📚 BookShelf (読書ログダッシュボード)

<!-- 💡開発が進んだら、ここにアプリの画面のスクリーンショットを貼ると一気にプロっぽくなります -->
<!-- ![アプリの画面](画像のURL) -->

## 📖 概要
本アプリケーションは、読書による「インプット」を確実な「アウトプット」に繋げるための、学習者向け読書ログダッシュボードです。
従来の手書きノートでの管理で生じていた「過去の記録が検索しにくい」「積読が管理できない」という課題を解決するため、直感的なスプリットビュー（左右分割）UIを採用しました。
単なる評価だけでなく、「読む前の期待値」「読書中の思考」「読後のアクションプラン」を段階的に記録できる設計にしており、読書の質を向上させることを目的としています。

## ✨ 主な機能
- **ダッシュボード表示**: 左側に書籍リスト、右側に詳細情報を表示する「マスター・ディテールUI」。
- **読書ステータス管理**: 「積読」「読書中」「読了」の状態を管理。
- **多角的な記録**: 読む前の印象、読書中のメモ、読了後の感想、ベストフレーズの記録。
- **書籍の登録・編集・削除**: 簡単な操作でログを管理（CRUD機能）。

## 🛠 使用技術（技術スタック）
### フロントエンド (Frontend)
- React
- Vite
- (※今後Tailwind CSSなどを使ったらここに追記)

### バックエンド (Backend)
- Java 17 (※お使いのバージョンに変更してください)
- Spring Boot 3.x
- Spring Data JPA

### データベース & ツール
- MySQL
- Git / GitHub (2人でのチーム開発)

## 📐 データベース設計 (ER図)
```mermaid
erDiagram
    USERS ||--o{ READING_LOGS : "has"
    BOOKS ||--o{ READING_LOGS : "recorded in"
    READING_LOGS ||--o{ BEST_PHRASES : "contains"

    USERS {
        int id PK
        string name
        string email
        string password
    }
    BOOKS {
        int id PK
        string title
        string author
        string publisher
    }
    READING_LOGS {
        int id PK
        int user_id FK
        int book_id FK
        string status
        int rating
        string impression_pre
        string thoughts_mid
        string impression_post
    }
    BEST_PHRASES {
        int id PK
        int reading_log_id FK
        string phrase
    }