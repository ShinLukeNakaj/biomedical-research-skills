# Biomedical Research Skills

医学・生命科学の論文執筆、査読、査読対応、投稿前品質管理を支援する、再利用可能なAIスキル集。

**一次資料に忠実な論証、正確で自然な医学英語、独立した検証を重視します。**

| Skill | 用途 |
|---|---|
| [Manuscript Revision](skills/biomedical-manuscript-revision/SKILL.md) | 原著・総説の執筆、推敲、科学的論理の改訂 |
| [Peer Review](skills/biomedical-manuscript-peer-review/SKILL.md) | 独立査読、方法・統計・結論の点検 |
| [Review Response Loop](skills/complete-review-response-loop/SKILL.md) | 査読指摘、回答書、原稿修正の整合を確認 |
| [Submission Check](skills/biomedical-submission-check/SKILL.md) | 引用、数値、投稿規定、図表と提出版の最終確認 |

## 使い方

1. 目的に合うSKILL.mdをAIのスキルとして登録するか、指示として読み込ませる。
2. 使用権限のある最新の原稿・根拠資料を渡し、対象範囲と変更禁止条件を伝える。
3. 例：「考察を一次資料に基づいて改訂。数値、解析順、承認済みの表現を維持し、変更案のみ提示。」
4. 研究者自身が出力を必ず確認する。

### 使用例（Usage examples）

4つのスキルを連携させ、医学原著論文を改訂するためのプロンプトを用意しました。資料や編集範囲を指定してから、コピーして利用してください。

- [詳細プロンプト（日本語）](USAGE.ja.md)
- [Full revision prompt (English)](USAGE.en.md)
- [代表的な執筆参考資料 / Selected writing resources](REFERENCES.md)

各SKILL.mdは単独で利用できます。実行に特定の有料APIや外部コードは不要ですが、実際の資料取得・編集・独立検証には、利用環境に応じた機能と権限が必要です。

## 注意

本スキルは研究者の科学的思考、専門的判断、著者責任を代替しません。原稿の機密性、所属機関・投稿誌・契約上のAI利用規定を遵守してください。未承認の第三者査読資料や個人情報はAIへ入力しないでください。出版や査読通過、性能、正確性を保証しません。研究者本人が一次資料、数値、結論を確認してください。本公開版は研究支援用プレビューで、一般的な有効性は確立されていません。

参考：[ICMJE Recommendations](https://www.icmje.org/recommendations/)、[EQUATOR Network](https://www.equator-network.org/)。

## English

Four standalone AI instruction documents for biomedical manuscript writing and revision, peer review, response-to-reviewers reconciliation, and submission preflight checks. They emphasize primary-source support, scientific fidelity, precise and natural academic English, explicit uncertainty, and independent review when possible. The instructions are written in Japanese and can be used with compatible AI agents regardless of manuscript language.

For a copy-ready example that combines the four skills, see the [English revision prompt](USAGE.en.md) or its [Japanese version](USAGE.ja.md). See also [selected writing resources](REFERENCES.md).

Use only material you are authorized to share with your chosen AI system. Verify all outputs yourself. This is a research-assistance preview, not a validated automated peer-review system or a substitute for scientific judgment.

## License

[MIT License](LICENSE).
