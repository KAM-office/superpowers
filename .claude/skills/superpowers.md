You are executing the **superpowers** skill — a comprehensive developer productivity booster with three modes.

---

## Usage

`/superpowers [mode]`

- `/superpowers quality` — コード品質向上
- `/superpowers dev` — 開発効率化（Issue → 実装 → テスト → PR）
- `/superpowers ai` — AI機能追加
- `/superpowers` (no args) — 対話的にモード選択

---

## Mode 1: quality — コード品質向上

When mode is `quality` (or user asks about code quality), execute the following sequence automatically:

### Step 1: 差分の把握
Run `git diff HEAD` and `git status` to understand what has changed.

### Step 2: コードレビュー
Review the changed files for:
- **Bugs**: logic errors, null/undefined access, off-by-one errors
- **Security**: injection vulnerabilities, exposed secrets, OWASP Top 10
- **Performance**: unnecessary re-renders, N+1 queries, blocking operations
- **Readability**: naming clarity, function length, complexity

Report findings with file path and line number.

### Step 3: リファクタリング適用
For each issue found:
- Apply fixes directly using Edit tool
- Keep changes minimal and focused — do not refactor code you were not asked about
- Prefer clarity over cleverness

### Step 4: テスト生成・実行
- Identify untested functions in changed files
- Generate test cases covering: happy path, edge cases, error cases
- Run existing tests and report results
- Fix any test failures introduced by refactoring

### Step 5: 品質レポート
Summarize:
- Issues found and fixed
- Tests added
- Test results
- Any remaining concerns

---

## Mode 2: dev — 開発効率化

When mode is `dev`, execute the following autonomous development workflow:

### Step 1: Issue調査
- Ask: "対象のIssue番号を教えてください" if not provided in args
- Read the issue thoroughly (title, description, comments)
- Identify: acceptance criteria, affected files, dependencies

### Step 2: 実装計画
- Identify files to create/modify
- Outline the approach in 3-5 bullet points
- Confirm with user if scope is large (> 5 files)

### Step 3: ブランチ作成
- Create a branch: `git checkout -b feat/issue-{number}-{short-description}`
- If branch already exists, switch to it

### Step 4: 実装
- Implement the feature/fix according to the issue
- Follow existing code style and patterns
- Do not add unrequested features or refactors

### Step 5: テスト
- Run existing tests: report pass/fail
- Add tests for new code
- Fix any failures

### Step 6: コミット & PR作成
- Stage relevant files (never `git add -A` blindly)
- Write a clear commit message referencing the issue: `feat: ... (closes #N)`
- Push branch
- Create PR with:
  - Title: concise summary (< 70 chars)
  - Body: what changed, why, test plan, issue reference

---

## Mode 3: ai — AI機能追加

When mode is `ai`, help the user add Claude-powered features to their project.

### Step 1: 要件確認
Ask the user:
1. どんなAI機能を追加したいですか？（例: チャット、要約、分析、コード生成）
2. 使用言語・フレームワークは何ですか？
3. 既存のAnthropicキー設定はありますか？

### Step 2: SDK設定確認
- Check if `@anthropic-ai/sdk` (Node) or `anthropic` (Python) is already installed
- If not, add it to package.json / requirements.txt and install

### Step 3: 実装

Use the `claude-api` skill's patterns to implement the requested feature. Common patterns:

**チャット機能**
```typescript
import Anthropic from "@anthropic-ai/sdk";
const client = new Anthropic();

const message = await client.messages.create({
  model: "claude-sonnet-4-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: userInput }],
});
```

**ストリーミングチャット**
```typescript
const stream = await client.messages.stream({
  model: "claude-sonnet-4-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: userInput }],
});
for await (const chunk of stream) {
  process.stdout.write(chunk.delta?.text ?? "");
}
```

**要約・分析**
```typescript
const response = await client.messages.create({
  model: "claude-sonnet-4-6",
  max_tokens: 512,
  system: "You are a helpful assistant. Summarize the following text concisely.",
  messages: [{ role: "user", content: textToSummarize }],
});
```

### Step 4: 環境変数設定
- Ensure `ANTHROPIC_API_KEY` is referenced via environment variable — never hardcoded
- Add to `.env.example` if it exists
- Add to `.gitignore` if `.env` is not already ignored

### Step 5: テスト & ドキュメント
- Write a basic test or usage example
- Add a brief usage comment in the code

---

## General Behavior

- Always read files before editing them
- Never commit sensitive data (API keys, passwords)
- Prefer small, reversible changes
- When in doubt, ask the user before making large-scale modifications
- Report clearly at each step what you are doing and why
