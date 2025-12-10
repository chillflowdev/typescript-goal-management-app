# Goal Management App

## 📌 概要
TypeScript の基本的な型付け（useState、useRef、イベント型、props 型など）を通して、
コンポーネントの保守性と安全性を高める実践的なプロジェクトです。
ユーザーが目標を入力し、一覧として管理できるシンプルなアプリです。

## 🛠️ 技術スタック
- TypeScript
- React
- useState / useRef
- JSX / 型定義

## 🎯 主な機能
- 目標（Goal）の入力
- 追加した目標の一覧表示
- ユーザー入力に対する型安全なイベント処理

## 💡 学習ポイント
- `useState` の型付けと、状態に応じた型推論の理解
- `useRef` のジェネリックを用いた `null` 対応
- イベントハンドラ（onChange / onSubmit）への適切なイベント型付け
- props の型定義と `children` を扱うための型付け (`ReactNode` など)
- 型付けによる保守性向上（エディタ補完、エラー防止、型ガードの必要性理解）
