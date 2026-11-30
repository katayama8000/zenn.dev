---
title: 'Backlog Remote MCP Serverを構成する技術'
emoji: '🦍'
type: 'tech' # tech: 技術記事 / idea: アイデア
topics: ['backlog', 'Model Context Protocol', 'Claude', 'Codex']
published: false
---

## 概要
先日行われた[Backlog World 2026](https://jbuginfo.backlog.com/backlogworld2026/)において、Backlog Remote MCP Serverの開発が発表されました。GAはまだですがそれに向けて、開発を進めています。

ご存知の方もいるかもしれませんが、Backlog MCP Serverは[OSS](https://github.com/nulab/backlog-mcp-server)として公開されており、それを元にRemote MCP Serverを構築しています。なので、ローカルで使いたい方や、自分でクラウドにデプロイして利用したい方はもう使えるようになっている状態です。

この記事では、Backlog Remote MCP Serverの構成や技術的なポイントについて解説します。主に認証の部分を中心に説明していきます。

## ツールコールまでの流れ
