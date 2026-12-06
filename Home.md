# ループエンジニアリング：直近で目指す開発の流れ

**いま目指しているのは、計画が決まったIssueを1件選び、AIと開発を進め、人が確認した結果を同じIssueに戻すところまでを一巡させることです。**

<img width="1672" height="941" alt="計画・開発・改善の3つのループ" src="https://github.com/user-attachments/assets/25a1c8b6-8dda-4f15-a93d-6dedd0aa3bbb" />

*この図は、3つのループがつながったときの目標像です。すべてが実装済みという意味ではありません。*

人がWBSで計画を管理し、担当者とAIがGitHub Issueで作業内容を具体化します。担当者が着手を判断したら、AIが既存の開発ハーネスに沿って設計・実装・テストを支援します。人がレビュー・承認し、PRやテスト結果、残った課題を元のIssueに記録して、進捗管理に戻します。

| 段階 | 目指すこと | 現在地 |
| --- | --- | --- |
| 第1弾：作業調整・進捗管理 | WBSの計画をIssueに展開し、担当者と作業を具体化する | [wbs-issue-planning-setup](https://github.com/wss-m-nagata/public-skills/tree/main/skills/wbs-issue-planning-setup) を公開済み。実運用で検証中 |
| 第2弾：開発実行 | 合意済みIssueを開発ハーネスに渡し、開発・検証・レビューの結果を戻す | [既存の開発ハーネス](https://github.com/wss-m-nagata/public-skills/tree/main/skills/bootstrap-ai-harness)はあるが、この一連の連携は未実装。まず人が起動する形で1件試す |
| 第3弾：継続改善 | 複数のIssueやPRから繰り返す問題を見つけ、開発手順やハーネスを改善する | 構想段階。まずAI応答の所要時間とトークン数が取れるか検証する |

AIが無人で着手・完了することは、直近の目標に含めません。