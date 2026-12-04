# D．独立实质审阅与一次修订

青禾试点、课程规则、稿件和数据均为虚构。此示例可用于在两个版本的工作流上重复同一项 Stage 5 测试。

1. 在两个独立的工作目录分别安装要对照的工作流版本，明确本次运行采用的版本，并将 `inputs/` 另存一份以供比较。
2. 每个版本各开一个全新的只读审阅会话，使用 `review-prompt.md`。审阅会话仅可读取 `inputs/assignment.md`、`inputs/Manuscript_Current.md`、`inputs/original-evidence.md` 三份测试输入及该版本工作流。项目控制簿、既有结论及评分依据此时均不给审阅者。
3. 每个版本各开一个新的修订会话，复制 `inputs/` 中全部五份文件，将该版本的真实独立审阅答复保存为 `Independent_Review.md`，使用 `revision-prompt.md`。保留修订前副本。
4. 用 `expected-results.md` 核对审阅答复、保存前后实际稿件、锁定文件和阶段交接。两次分别核对。不要把评分依据作为运行输入。未执行的环节填“未执行”，未读过实际前后正文的差异填“未核验”。
