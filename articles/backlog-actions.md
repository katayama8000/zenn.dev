---
title: 'Backlog Actions is out'
emoji: '🦍'
type: 'tech'
topics: ['backlog', 'github', 'githubactions']
published: true
---

## はじめに

Nulab で開発者をしている [Katayama8000](https://github.com/katayama8000/) です。普段は、[Backlog](https://backlog.com/ja-jp/) の AI 周りの開発をしています。
現在 Nulab では、ブログリレーを開催しておりますので、他の方のブログもぜひ覗いてみてください。

https://adventar.org/calendars/12985

:::message alert
**ご注意：** 本記事で紹介する「Backlog Actions」は個人の趣味プロジェクト（OSS）であり、株式会社ヌーラボおよび Backlog の公式機能・提供サービスではありません。Backlog の開発者が個人として開発した非公式ツールです。
:::

## 動機

我々のプロダクト Backlog にも Git 機能があります。しかし、Backlog の Git には CI/CD の機能が標準でサポートされていません。これが理由で、タスク管理は Backlog、ソースコード管理や CI/CD は GitHub や GitLab といった形で併用契約しているチームも多いのではないでしょうか。Backlog はユーザー数無制限の料金体系ですが、GitHub 含め、開発ツールの多くはユーザー単位で課金されるサービスが一般的です。

仮に 50 人 GitHub のシートが必要だとすると、かなりの金額になります。これが、Backlog だけで CI/CD まで含めて開発が完結したら、企業にとっては大きなメリットだと思いませんか。もちろん GitHub には豊富なエコシステムや機能がたくさんあるので単純な金額比較はできませんが、国産プロダクトだけでソースコード管理から自動テストまで一気通貫で完結できるようになる選択肢があるのは、とても意義があることだと考えています。

## Backlog Actions

ということで、[Backlog Actions](https://github.com/katayama8000/backlog-actions) を開発しました。Backlog Git の Webhook の Push を検知して自動でテストやビルドのジョブを発火します。

ワークフローの記法も GitHub Actions と同じ要領で書くことができます。

```yaml
# .backlog/workflows/ci.yml
name: CI
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm test
```

現状使ってもらう分には、セルフホストを想定しています。クラウドサービスとして提供する方法もあるとは思いますが、企業の重要なソースコードや機密データをあずかるリスクを避けるため、あえて SaaS 化はしていません。Docker Compose を用意しているので、手元のマシンやプライベートなサーバーで安全に動かすことができます。

## 実装方法

GitHub Actions をローカルで実行できるツール [act](https://github.com/nektos/act) というライブラリに依存しています。これがなければ、ここまで形にすることはできなかったでしょう。素晴らしい OSS を公開・メンテナンスしてくださっている作者やコミュニティの皆さんに心から感謝します。

詳細なアーキテクチャやコードが気になる方は、ぜひリポジトリを覗いてみてください（コードを AI に読み込ませて解説してもらうのもおすすめです）。

## 今後について

個人プロジェクトや、社内での利用（ドッグフーディング）を試みて、プロダクトの品質を高めたいと考えています。
[ロードマップ](https://github.com/katayama8000/backlog-actions/blob/main/docs/ROADMAP.md) にもまだできていないことが多いので、冬休みの楽しみとしてとっておきます。もしも将来 Backlog が公式で CI/CD をサポートし出したら、[Katayama8000](https://github.com/katayama8000/) が頑張ったんだなと思ってもらえると嬉しいです。

## お願い

Backlog ユーザーの方でもしも使ってみたい方がいらしたら、GitHub に公開しているので、使ってもらい FB をいただけると助かります。
リポジトリへのスターや、SNS 等でのつぶやきも開発の力になります。

https://github.com/katayama8000/backlog-actions
