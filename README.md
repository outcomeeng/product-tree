# product-tree

Product Tree methodology skills for Outcome Engineering

> This repo is auto-generated from [outcomeeng/plugins](https://github.com/outcomeeng/plugins).
> For the shared marketplace, use `claude plugin marketplace add outcomeeng/plugins` or `codex plugin marketplace add outcomeeng/plugins`.

## Install

```bash
npx skills add outcomeeng/product-tree
```

## Skills (47)

| Skill | Description |
| ----- | ----------- |
| `align` | reviewing, auditing, or checking spec file conformance |
| `apply` | ALWAYS invoke this skill before implementing any product-tree work item |
| `apply-change` | a session applies one claimed Applicable Change as its Applier |
| `audit-adr` | ADR audit methodology — judges one ADR against the ADR evidence model, covering declaration form, atemporal voice, and per-rule tag validity |
| `audit-assertions` | Audit-assertion methodology — judges each Audit Assertion of one node spec against the subject that assertion names, and records the judgment as one child scope unit per assertion under one root unit for the spec in an SPX file-scoped verification run |
| `audit-change` | Change record audit methodology — judges one stored Change Leaf, a Sliced Leaf's Declarations against the Decision Records that govern each Node at the Base, or an Applicable Leaf's record against the default branch before it closes, and records the judgment through SPX file-scoped verification |
| `audit-changeset-coherence` | Changeset-coherence audit methodology — judges whether an exact committed changeset forms one coherent review unit, covering semantic clustering, generated-source attribution, evidence completeness, and dependency-ordered review-unit sequencing |
| `audit-eval-evidence` | Eval-evidence audit methodology — judges whether a spec node's eval suite provides evidence its Evaluate Assertions are fulfilled, covering case quality, verdict schema fit, and producer coupling |
| `audit-implementation` | Implementation audit methodology — judges a changeset's implementation against its governing decisions, specs, and the standards of each concern skill the artifact registry selects for its changed paths, covering code, test, and architecture concerns, finding falsifiability, and completeness of the inspection |
| `audit-pdr` | PDR audit methodology — judges one PDR against the PDR evidence model, covering content classification, property quality, declaration form and tag validity, atemporal voice, and consistency with ancestor decisions |
| `audit-specs` | Spec-node audit methodology — judges one output or variant spec against the node-spec form, covering section structure, atemporal voice, and per-row heading fitness |
| `audit-tests` | Test-evidence audit methodology — judges whether a spec node's tests provide behavior-coupled evidence its assertions are fulfilled, covering predicate ownership, source ownership, coupling, falsifiability, and full-chain coverage |
| `author` | adding, defining, or creating specs, decisions, or nodes |
| `author-change` | recording, refining, publishing, splitting, merging, or reframing an Outcome Engineering Change record, or when turning a request into one |
| `bootstrap` | setting up a new Product Tree in an empty or absent spx/ directory |
| `change-standards` | Change record standards for metadata, body, Declarations, Maturity, Transitions, structure, the form check, and the GitHub Change Store |
| `commit-changes` | committing changes or when user says "commit" |
| `contextualize` | asking about status, progress, or what exists in the Product Tree |
| `decompose` | breaking down, splitting, scoping, composing, or structuring Product Tree nodes |
| `diagnose` | diagnosing the health of a product-tree or spx environment, when checking whether the SessionStart hook fired for the current session, or when troubleshooting a missing session identity, worktree claim, or unreachable spx CLI |
| `implement-change` | Language-implementation workflow for one product-tree node: the target language's installed architect, code, and simplify skills run in one session, invoked with a canonical node path |
| `init-worktrees` | setting up a repository's git worktree layout — classifying a checkout as a single tree, a bare-repo worktree pool, or non-compliant, and provisioning the bare-repo pool while pushing every local ref to the remote and carrying a prior checkout's gitignored state across |
| `inspect-github-actions` | the user asks about CI failures, workflow logs, GitHub Actions status, pipeline issues, or troubleshooting failed builds |
| `interview` | ALWAYS invoke before requirements interviews, draft approval, or unresolved scope/design questions while creating or modifying an artifact (spec, ADR, PDR, test, code, doc) |
| `manage-change` | claiming, releasing, submitting, advancing, lowering, closing Applied, or closing Abandoned a Change in the declared Change Store, or recording a decision to work on a Submitted Change |
| `manage-github-pr` | the user asks to open or manage a GitHub pull request |
| `manage-pr` | Composed re-entry protocol for an already open PR: foreground check and review waits, re-entry after compaction or push, the merge-readiness decision, and merge command selection |
| `merge` | the user asks to ship, integrate, or merge a changeset into the default branch on origin, or runs /merge |
| `merging-standards` | Shared merge-lifecycle invariants and routing for detailed preflight, branch, review, authority-gate, delivery, and closeout policy |
| `migrate-3-to-4` | converting the decision citations of a 3.x Product Tree product to the tree-absolute Markdown links the 4.0 methodology requires, or when `spx` rejects a decision cited as a code span, a bare path, or a node-local link |
| `open-pr` | PR opening protocol for VERIFICATION_READINESS, branch push, ready PR creation, and the first management pass |
| `product-tree-plugin` | ALWAYS invoke this skill to operate the product-tree plugin's own lifecycle — report its version and check or reconcile its agent-delivery footprint |
| `project-run-journal` | Verification run-journal protocol — streams a run through spx journal, builds events, rollups, and verdict surfaces through a bundled projection, and renders a sealed review run locally |
| `refactor` | moving nodes, re-scoping content, or extracting shared providers |
| `refocus` | running ad hoc commands or writing code without a spec inside a repository whose root contains `spx/` |
| `report-changes` | listing, reporting, or checking the open Changes in the Change store, such as which Changes are waiting, blocked, or claimed |
| `review-changes` | reviewing working changes on a branch against a base ref |
| `scope-changeset` | Committed changeset endpoint identities and changed paths, resolved through the canonical Git scope capability |
| `select-artifacts` | The registered artifacts and audit skills each changed path selects, resolved through the artifact registry the build renders beside this skill's reader |
| `slice` | selecting the next executable slice to implement or deciding which product-tree nodes to build next from an implementation plan |
| `sync-base` | ALWAYS invoke this skill to bring a branch behind its base current — before reading product truth, before verifying, and before every merge push |
| `test` | ALWAYS invoke this skill before writing or repairing deterministic tests for a spec assertion, selecting a decision Testing rule's assertion type, or when learning the testing approach |
| `test-evidence-standards` | Shared test-evidence standards — seam, case provenance, oracle independence, execution level, per-assertion-type artifact permissions, and the pre-authoring assertion-design record |
| `understand` | the live PRODUCT_TREE_FOUNDATION marker is absent before direct filesystem access under spx/ or before reading, searching, listing, or changing source or test files |
| `update-instruction-block` | manually regenerating, refreshing, or scaffolding the managed Product Tree instruction surface of a product's two root instruction files, AGENTS.md and its sibling, from the installed product-tree template, or reconciling a `shared` region that differs between the two files |
| `verify` | selecting or establishing evidence for spec assertions, decision verification rules, or a product-tree scope |
| `wait-for-load` | ALWAYS invoke this skill before starting a resource-intensive local command or when host load is high |

## License

MIT
