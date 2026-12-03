# Local lab workflow

- Work from this repository root on Linux/WSL. Use uv and the existing Python
  3.12 environment; preserve the supplied dependency versions.

  ```bash
  uv venv --python /usr/bin/python3 .venv
  uv pip install --python .venv/bin/python -r lab/config/requirements.txt
  uv run --no-project python lab/tools/check_frozen.py
  uv run --no-project python lab/tools/test_lab.py lab/tests/autograder -k m1 -v
  ```

- Implement only the requested milestones in `lab/src/template.py`. Preserve
  function signatures and return contracts. Keep the supplied engine, raw data,
  tests, configuration, FROZEN manifest and original assignment docs intact.
- The user authorizes AI assistance for code, report drafting and documentation
  under the coach's permission. Include an accurate, specific disclosure of the
  tool, support topics and verification method in the report; do not shorten it
  to a vague acknowledgment. Never invent results, personal actions or measurements.
  Keep this disclosure proportionate: describe support concretely without splitting
  authorship by task, implying sole AI authorship, or claiming unperformed work.
- Keep the seven-section Day19 report format and its M1–M5/S1 subsections.
  Use the earlier report only as a writing-style reference: natural, professional,
  concise Vietnamese, with implementation, observations and their meaning.
  Avoid conversational history and per-task authorship attribution. Put commands,
  raw hashes and file/commit details in the evidence index, linking from the report.
  Keep the narrative readable as a student's individual lab: explain actions and
  observations naturally; avoid excessive API names, code listings and jargon.
- Student: Nguyễn Đức Khương Lam, MSSV 2A202604020. Use
  `report/individual/2A202604020_NguyenDucKhuongLam.md`. Mark unfinished milestones
  accurately; passing tests do not establish official rubric points.
- Keep original logs and JSON unchanged. Save review runs under new names.
  Preserve pipeline exit codes when using tee. Run the supplied test wrapper.
- Before an authorized commit/push, inspect the diff, check relevant tests and
  FROZEN, and verify evidence links. Keep work checkpoints outside deliverables
  under `~/.local/share/codex-work/`. Major commits must be at least five real
  minutes apart; never backdate timestamps. Audit from the TA's rubric perspective.
  Do not advance to another milestone implicitly; explicit authorization to finish
  the entire lab covers remaining core milestones and the optional stretch.
