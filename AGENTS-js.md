# Agent Guidelines: Human Workflow, Architecture & Code Style

Your objective is to build software that a human can understand, change, run, and
verify. Apply the workflow and architecture principles below across research,
website, and application projects. Apply JavaScript-specific syntax and tooling rules
to JavaScript code; use established project conventions for other languages.

---

## 0. Design Around the Human Workflow (CRITICAL)

Code organization must help the next person perform a real task. Formatting,
more files, fewer lines, and additional abstractions are not sufficient evidence
that a design is simpler.

### A. Start With the Next Human Change

- Before designing or refactoring, inspect how the user currently works. Identify
  where they start, what they commonly change, how they run it, and how they
  inspect the result. Infer this from the repository and conversation when possible.
- Preserve useful existing interaction patterns. Do not replace a readable notebook,
  page, or screen with a framework merely to impose architectural uniformity.
- Choose a concrete change as a design check: add a predictor, change a page section,
  or add an app action. A maintainer should be able to locate the relevant choices
  without learning unrelated parts of the system.

### B. Keep Decisions Visible and Mechanics Reusable

- Keep frequently edited choices near the workflow that owns them: experiment
  features and dates, page composition, or a screen's interaction state.
- Make the main flow readable in order: inputs → choices → action → result.
  Name meaningful operations and expose intermediate results where they help.
- Extract repetitive or independently complex operations behind clear interfaces:
  data loading, feature calculations, persistence, network access, or shared rules.
- Extract a helper when it reduces repetition, isolates an independently testable
  rule, or hides incidental complexity. A helper need not have multiple callers,
  but its purpose must be more concrete than "we may reuse this someday."
- Avoid one-line forwarding layers, generic runners, registries, or configuration
  engines unless the current task or an existing interface requires them.
- Keep authoritative validation, authorization, and shared business rules in the
  appropriate domain/server layer. Making a workflow visible does not mean
  duplicating those rules in every notebook, UI component, or screen.

### Experiment Settings

- Use the shared settings vocabulary in the project's API documentation; the same concept should
  have the same key and units across experiments. Include only applicable fields.
- Keep editable settings in the owning notebook and validate supported keys and
  options before expensive work. Keep experiment-specific fields local.
- Every editable setting must feed the operation it controls. Put fixed behavior,
  provenance, and explanations in `notes`, not unused settings.
- Derive the saved protocol from the actual execution inputs. Do not maintain a
  second editable copy of dates, feature choices, or model parameters.

### C. Organize by Responsibility and Change Location

- Follow the project's established structure. Prefer keeping code for one feature
  together when that makes common changes easier; share code where there is an
  actual cross-feature responsibility. Do not impose the same folders everywhere.
- Distinguish an executable workflow from the reusable code it calls. Reusable
  modules must not import a particular experiment, page, or screen for helpers.
- A filename should describe its job in domain terms. Avoid ambiguous catch-all
  names such as `manager`, `context`, `common`, or `utils` for new modules when a
  more specific name fits. Existing names do not require automatic renaming.
- Number folders only for a meaningful sequence. Document branches and prerequisites;
  do not suggest that every file must run in folder order.
- Keep generated artifacts separate from source. Document output defaults and
  overrides; do not rely silently on the current working directory.

### Safe Notebook Review

- Experiment notebooks default to `trainModels = false` and an explicit saved run.
- Guard preparation, calibration, selection, fitting, and artifact writes behind
  the training switch. Missing review artifacts must stop, never trigger fitting.
- Training uses a fresh destination; review displays saved-run identity and settings.
- Keep the guards visible in cells and verify Run All with fitting disabled.

### Reusable Research Data

- Keep raw inputs, reusable prepared datasets, and experiment results distinct.
- When another experiment reuses a transformation, move the reused code into the
  shared package; experiments must not import another experiment for preparation.
- Publish reused prepared tables in a versioned data directory such as `data/conditioned/<domain>/<version>/`
  with input/source hashes, parameters, audits, and limitations. Preparation must
  run independently of model fitting and must not overwrite an existing version.
- Keep hypothesis-specific choices and outputs local. A failed model comparison
  does not invalidate good preparation; bad preparation requires a corrected version.
- Preserve frozen model/comparison artifacts for reproducibility; do not use them
  as the default shared source of cleaned data for a different experiment.

### D. Apply the Principle to the Project, Not a Universal Template

| Project | Human-facing change location | Reusable implementation |
| --- | --- | --- |
| Research | Notebook settings, visible data preparation, fit and comparison cells | Loaders, repeated feature calculations, metrics, artifact storage |
| Website | Page/feature composition and interaction code | Shared components, domain rules, server operations and data access |
| App | Screen/feature flow and state transitions | Domain operations, persistence and platform integrations |

For example, a weather experiment should expose the weather source, join, selected
columns, and comparison in its notebook. A checkout change should be traceable
from the checkout feature to the shared pricing operation. An app reminder should
be traceable from the screen action to scheduling and storage. These are design
checks, not requirements to create a new layer for every step.

### E. Finish Migrations and Verify Usability

- Implement one complete representative workflow before multiplying a new pattern
  across many files. Extend an accepted pattern; do not invent a framework first.
- Moving a long script into a notebook or splitting a function across files does
  not itself simplify it. Improve the readable flow, editable choices, and feedback.
- Update imports, callers, examples, tests, documentation, and output/provenance
  references when moving code. Remove obsolete implementations after migration.
- Keep compatibility adapters only for a demonstrated external or otherwise
  unmigratable caller; document their purpose and removal condition. Do not keep
  duplicate entrypoints solely because the previous structure had them.
- Preserve behavior unless a change is intended. Check representative results and
  meaningful boundaries, not just imports and compilation. State what was not run.
- Before calling the work complete, walk through a likely human edit: Where does
  it start? Which files change? What runs? Where is the result inspected? If the
  answer requires unnecessary file hopping or hidden settings, simplify the design.
- Report remaining migration work and usability limitations explicitly. Partial
  migration is not completion of an agreed full refactor.

These principles guide architecture; they do not require extra abstractions,
approval gates, duplicate documentation, or a full redesign for a small change.

---

## 1. Code Spacing & Vertical Layout (CRITICAL)

The primary layout defect to avoid is **dense, compressed code blocks**. Code MUST have adequate vertical breathing room to allow visual scanning.

### A. Blank Lines Between Blocks
- **Top-level definitions**: MUST use exactly **1 blank line** between module-level classes and functions.
- **Class methods**: MUST use exactly **1 blank line** between method definitions inside a class.
- **Imports**: Group imports into three sections separated by 1 blank line: runtime built-ins, third-party packages, and local modules.

### B. Spacing Inside Functions
- **NEVER** group an entire function body into a single dense paragraph of code.
- **ALWAYS** insert a blank line between distinct logical phases:
  1. Argument checking / early returns / guards
  2. Variable initialization and setup
  3. Primary business logic / computation
  4. Final return or response assembly
- **Control Flow**: Insert a blank line before and after compound statements (`if`, `for`, `while`, `try/catch`), unless the block begins or ends the function body.
- **Comments**: Place a blank line before a standalone comment explaining the next block of code.

### C. Contrast Examples

#### ❌ BAD (Dense, Squished Code):
```js
function processUserRecords(rawData, threshold) {
  const users = [];
  for (const item of rawData) {
    if (!item.active) continue;
    const score = calculateScore(item.metrics);
    if (score >= threshold) users.push({ id: item.id, name: item.name, score });
  }
  users.sort((left, right) => right.score - left.score);
  return users;
}
```

#### ✅ GOOD (Readable, Logically Spaced Code):
```js
function processUserRecords(rawData, threshold) {
  const users = [];

  for (const item of rawData) {
    if (!item.active) {
      continue;
    }

    const score = calculateScore(item.metrics);

    if (score < threshold) {
      continue;
    }

    users.push({
      id: item.id,
      name: item.name,
      score,
    });
  }

  users.sort((left, right) => right.score - left.score);

  return users;
}
```

---

## 2. Line Wrapping & Multi-Line Constructs

- **Line Length**: Target a maximum line length of **88 characters** or **100 characters**.
- **Function Signatures**: If parameters exceed the line limit or exceed 3 complex parameters, format them vertically with one argument per line and a trailing comma.
- **Objects & Arrays**: Multi-item collections MUST be broken across multiple lines rather than packed onto a single line.

```js
const payload = {
  userId: user.id,
  status: user.status,
  retryCount,
  metadata: { source: "api_v2" },
};
```

---

## 3. Function Documentation & Object Requirements (CRITICAL)

Every function MUST include a comprehensive JSDoc comment specifying:
1. **Purpose**: Clear explanation of what the function does.
2. **Args / Inputs**: Parameter names, types, and descriptions using `@param`.
3. **Object Requirements**: If any input or output is an object, array of records, Map, or class instance, explicitly specify all required fields, optional fields, types, and value constraints.
4. **Concise Object & Field Notation**:
   - Strictly prohibit conversational prose, filler words (e.g., 'with the fraction of', 'which represents the', 'is a key that'), and rambling sentences in parameter descriptions.
   - Use telegraphic phrasing and mathematical notation for bounds and constraints (e.g., '≥ 0', '[0.0, 1.0]', 'length > 0').
   - Use direct-index bracket notation for specific required/optional object keys: `record["key"] (type, required/optional): Purpose; constraint.`
5. **Returns / Output**: Describe the return structure and fields using `@returns`. For a Promise, describe the resolved value.
6. **Errors**: Document thrown errors and Promise rejection conditions using `@throws`.

### A. JSDoc Example
```js
/**
 * @typedef {object} PaymentRequest
 * @property {string} accountId Customer account identifier, length > 0.
 * @property {number} amount Charge in major currency units, finite and > 0.
 * @property {string} currency Three-letter ISO currency code, e.g., USD.
 * @property {{within: {"2": number}}} metrics Fraction completed in ≤2 attempts,
 *   stored at metrics.within["2"], in [0, 1].
 * @property {Record<string, unknown>} [metadata] Additional transaction details.
 */

/**
 * @typedef {object} ProcessedTransaction
 * @property {string} transactionId Gateway confirmation identifier.
 * @property {string} status Gateway processing status.
 * @property {string} confirmedAt ISO 8601 confirmation timestamp.
 */

/**
 * Charge the customer's account and return the gateway confirmation.
 * @param {PaymentRequest} payload Payment instructions.
 * @returns {Promise<ProcessedTransaction>} Confirmed transaction details.
 * @throws {RangeError} Rejects if the charge is nonfinite or ≤ 0.
 * @throws {PaymentFailedError} Rejects if the gateway declines the charge.
 */
async function processPayment(payload) {
  if (!Number.isFinite(payload.amount) || payload.amount <= 0) {
    throw new RangeError("Charge amount must be finite and positive.");
  }

  return paymentGateway.charge(payload);
}
```

### B. Intuitive & Context-Rich Descriptions (No Tautologies)
1. **Explain Domain Meaning, Not Syntactic Trivia**: Never repeat the variable name or data type as the description (e.g., avoid `folder (string): Positional folder argument` or `userId (string): The user ID`). Instead, describe the semantic meaning and prerequisites (e.g., `folder (string): Directory containing raw benchmark JSONs (expects *.json files)`).
2. **State Required Contents & State**: For directories, file paths, or container objects, explicitly state what they must contain or their expected state. Never pass the buck (e.g., do NOT write `requirements documented in run()`).
3. **CLI Arguments Require Help**: When defining command-line interfaces (e.g., with Commander or yargs), every argument MUST include an intuitive description in the command's `--help` output explaining its purpose to terminal users.

#### Contrast Examples:
##### ❌ BAD (Tautological / Redundant Documentation):
```js
/**
 * Load configuration.
 * @param {string} configFile The config file path.
 */
function loadConfig(configFile) {
  return readSettings(configFile);
}
```

##### ✅ GOOD (Intuitive & Context-Rich Documentation):
```js
/**
 * Load and validate database and logging settings for a pipeline run.
 * @param {string} configFile Absolute path to UTF-8 YAML containing the
 *   database and logging sections.
 * @returns {PipelineSettings} Validated database and logging options.
 * @throws {Error} If the file is unreadable, malformed, or missing a required setting.
 */
function loadConfig(configFile) {
  const settings = parseYaml(readFileSync(configFile, "utf8"));

  return validatePipelineSettings(settings);
}
```

### C. Structured Types Over Repetitive JSDoc (DRY Schemas)
1. **Define Schema Objects in Code, Not Comments**: When data structures have multiple or nested fields, reuse the project's schema or class when available. For plain JavaScript objects, define a named JSDoc `@typedef` once. Reference it from `@param` and `@returns`.
2. **No Upstream Schema Duplication**: Orchestrators and entrypoints (`main()`, `run()`) MUST NOT duplicate internal schemas of lower-level helper functions. Keep `main()` focused purely on CLI arguments and top-level side effects.
3. **Eliminate Extension & Invariance Tautologies**: Never state obvious file formats from extensions (e.g., ban `report.json: JSON object`; write `report.json: Experiment metrics`). Never state negative or obvious invariances (e.g., ban `other files unchanged`, `input unmodified`, `platform default encoding`). State side effects concisely (e.g., `Overwrites SUMMARY.md in the output directory`).

### D. Descriptive Identifiers Over Cryptic Shorthand (Ban Single-Character Names)
1. **No Single-Character Identifiers**: Single-character names (e.g., `n`, `d`, `r`, `m`, `k`, `v`, `p`) are **STRICTLY PROHIBITED** for class fields, function parameters, object properties, and module variables. The only exceptions are loop indexes (`i`, `j`) and Cartesian coordinates (`x`, `y`).
   - ❌ **Cryptic**: `n`, `d`, `within`
   - ✅ **Descriptive**: `sampleSize`, `maeDelta`, `toleranceRates`
2. **Unambiguous, Unit-Aware Descriptions**: Field comments and JSDoc MUST state what is being measured or counted and include units of measurement (e.g., counts, yards, attempts, seconds, percentage `[0.0, 1.0]`). Ban vague fragments like `// Evaluated player-games`.
3. **Handling Legacy/External Single-Letter Keys**: If an external or legacy JSON payload strictly requires a single-letter key (like `"n"`), alias it when reading the payload or explicitly annotate the domain meaning in the field comment:
   ```js
   // Serialized field "n" counts evaluated player-games (integer ≥ 0).
   const { n: sampleSize } = summary;
   ```

---

## 4. Development Workflow

Follow this sequence for every code modification:

1. **Inspect**: Read the surrounding code, existing structure, and the human workflow before modifying code. Identify the smallest useful change.
2. **Draft with Spacing & JSDoc**: Keep the main flow readable and the common choices easy to edit. Apply clean vertical separation and document meaningful contracts; do not introduce helpers or schema layers merely to satisfy formatting rules.
3. **Format & Lint**:
   - Use the project's package manager and configured scripts. With Prettier, the formatter command is `prettier --write <target-file>`.
   - Run the configured linter, e.g., `eslint --fix <target-file>`.
   - Run the project's JavaScript type check when configured, e.g., `tsc --noEmit -p jsconfig.json` with `checkJs` enabled.
4. **Test**: Execute the relevant test suite using the project's test script or `node --test` for the Node.js test runner to ensure no regressions were introduced.
5. **Verify**: Inspect the diff for readability and behavior changes. Walk through the representative human task, confirm migrated callers and documentation, and distinguish completed checks from untested behavior. Cite findings and mark conjectures.

---

## 5. Communication & Chat Response Protocol

1. **Always Cite Sources**: Whenever providing facts, implementation details, file contents, API behaviors, or recommendations, explicitly cite the source (e.g., specific file path, function/class name, line numbers, external documentation link, or tool output).
2. **Explicitly Mark Conjectures**: Clearly differentiate between confirmed facts and hypotheses, inferences, or assumptions. Any unverified claim, guess, or architectural assumption MUST be explicitly flagged as a conjecture (e.g., using markers like '[Conjecture]', '[Inference]', or stating 'Hypothesis/Assumption:').
3. **No Unsubstantiated Claims**: Never present an assumption or guess as an established fact.

