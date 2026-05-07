---
name: expert-interview-prompt-optimizer
description: Use when the user wants to turn an expert interview transcript into a structured memo, organize expert interview minutes based on a local baseline prompt, compare AI-generated minutes with a human-revised version, analyze revision differences, attribute revision causes against the transcript, or iteratively optimize the interview-minutes prompt from human edits. Trigger on requests about 专家访谈纪要, 访谈逐字稿整理, 纪要生成, 纪要修改对比, 差异分析, 归因分析, 提示词优化, or when the user provides transcript_path, draft_minutes_path, or revised_minutes_path.
---

# Expert Interview Prompt Optimizer

Always read the baseline prompt from `{baseDir}\prompt.md` first.

Use this skill in two stages.

## Stage 1: generate minutes from transcript

Use this stage when the user provides only a transcript and wants a structured memo.

Required input:

- `transcript_path=...`

Workflow:

1. Read `{baseDir}\prompt.md` as the current baseline prompt.
2. Read the transcript from `transcript_path`.
3. Detect the transcript's primary language from the source text itself.
4. If the transcript is primarily English, analyze and structure the content directly from English instead of translating first and reasoning from the Chinese translation.
5. Generate the interview memo strictly according to the baseline prompt.
6. For primarily English transcripts, produce two deliverables by default: a bilingual Chinese-English memo with sentence-level correspondence, and a full Chinese translated transcript.
7. Stop after outputting the required deliverable(s).

Default rule:

- If the user does not provide a human-revised memo, treat the current prompt as good enough for this round.
- Do not perform difference analysis, attribution analysis, or prompt optimization.

## Stage 2: optimize the prompt from human revisions

Use this stage only when the user provides a transcript, the AI-generated memo, and the human-revised memo.

Required input:

- `transcript_path=...`
- `draft_minutes_path=...`
- `revised_minutes_path=...`

Workflow:

1. Read `{baseDir}\prompt.md` as the current baseline prompt.
2. Read the transcript, the AI-generated memo, and the human-revised memo.
3. Compare the draft memo and the revised memo, and extract all meaningful edits as: added content, deleted content, rewritten content, restructured content, and reclassification.
4. Verify each edit against the transcript instead of judging only from the two memo versions.
5. Attribute each edit to one of these buckets:
   - omission fixed
   - factual correction
   - classification correction
   - uncertainty restored
   - unsupported inference removed
   - insufficient detail corrected
   - style-only adjustment
6. Convert only reusable patterns into prompt updates.
7. Do not convert one-off preferences or style-only edits into prompt rules.
8. Before overwriting `{baseDir}\prompt.md`, archive the current full prompt into `{baseDir}\history\` with a timestamped filename like `prompt_2026-04-09_01.md`.
9. Output the next full prompt version based on the baseline prompt and mention the archive filename created for this update.

## Output format

### Stage 1 output

Output only the required deliverable(s):

- For non-English-primary transcripts, output the structured interview memo.
- For English-primary transcripts, output the bilingual memo and the full Chinese translated transcript.

### Stage 2 output

Output in this order:

1. 差异总览
2. 修改归因
3. 提示词优化清单
4. 优化后完整提示词

## Working rules

- Ground every judgment in the transcript.
- Keep prompt updates focused on recurring and reusable issues.
- Treat transcript evidence as the source of truth when draft and revised versions conflict.
- When an edit only improves wording but does not fix omission, fidelity, classification, uncertainty, or detail, mark it as style-only.
- Do not optimize the prompt unless the revised memo is provided.
