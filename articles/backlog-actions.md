---
title: 'Backlog Actions is out'
emoji: '🦍'
type: 'tech'
topics: ['Backlog','github','github-actions']
published: false
---

## はじめに
Nulab で開発者をしている [Katayama8000](https://github.com/katayama8000/) です。普段は、[Backlog]() で AI 周りの開発をしています。
現在Nulabでは、ブログリレーを開催しておりますので、他の方のブログも覗いてみてください。

https://adventar.org/calendars/12985

これは、GitHub ActionsライクなBacklog Actionsの記事ですが、公式のものではありません。Backlog の開発者が勝手に開発したものです。


## 動機
我々のプロダクトBacklogにもGit機能があります。BacklogのGitにはCI/CDの機能がサポートされていません。これが理由で、BacklogとGitHubまたはGitLabを契約している人はいるのではないでしょうか。Backlogは、ユーザーごとに課金する料金体系ではありませんが、GitHub含め、ユーザー単位の課金されるサービスが多いです。

仮に50人GitHubのシートが必要だとすると、...円になります。これが、Backlogだけで開発が完結したら、企業にとってはメリットがあることかと思いませんか。もちろんGitHubには機能がたくさんあるので、単純に金額だけで比較はできませんが、国産プロダクトだけでソースコード管理ができるようになるのはいいことだと思っています。

## Backlog Actions

ということで、[Backlog Actions](https://github.com/katayama8000/backlog-actions) を開発しました。Backlog Git の WebHook　の Push を検知して発火します。記法もGitHub Actionsと同じ要領で書くことができます。

現状使ってもらう分には、セルフホストを想定しています。私がサービスとして提供する方法もあるとは思いますが、企業の重要なデータをあづかるのは現状避けたいという思いから、提供していません。レポジトリごとAIに食わせれば問題なくデプロイしてくれることでしょう。

## 実装方法

[act](https://github.com/nektos/act)というライブラリに依存しています。これがなければ、ここまで持ってこられなかったでしょう。ありがとう作者。OSSにしてくれて。

他は気になったら、レポジトリをAIに食わせてください。

## 今後について

個人プロジェクトや、社内での利用を試みて、プロダクトの品質を高めたいと考えています。
[ロードマップ](https://github.com/katayama8000/backlog-actions/blob/main/docs/ROADMAP.md)にもまだできていないことが多いので、冬休みの楽しみとしてとっておきます。もしもBacklogが公式でサポートし出したら、[Katayama8000](https://github.com/katayama8000/) が頑張ったんだなと思ってもらえると。

## お願い

Backlog ユーザーの方でもしも使ってみたい方がいらしたら、GitHubに公開しているので、使ってもらいFBをいただけると助かります。
レポジトリへのスターや、SNS等でのつぶやきも開発の力になります。
