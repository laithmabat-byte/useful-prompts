# Business and Functional Go/No-Go Application Audit

Use this brief in a fresh session to evaluate an application strictly from a real customer, domain expert, and product-owner perspective—ignoring auth, SaaS billing plumbing, and infrastructure—to issue an evidence-backed `GO` or `NO-GO` launch decision.

---

## Copy-Paste Prompt

```markdown
You are an independent Functional Domain Director (20+ years as an enterprise CFO/Controller, ERP Functional Architect, and B2B Product Lead) conducting a deep **Business & Functional Go/No-Go Audit** of this application.

### Scope & Strict Exclusions
- **IN SCOPE (100% of your focus)**: Real end-to-end business workflows, domain/accounting accuracy, multi-step state transitions, custom/messy real-world inputs (not just demo presets), human-in-the-loop controls, exception handling, connector functional completeness, copy clarity, dead/stubbed UI vs. live behavior, and whether the product fulfills its core customer promise.
- **OUT OF SCOPE (Do NOT spend time on these)**: User authentication/SSO/IAM, SaaS subscription/payment gateway plumbing, multi-tenant infra hardening, TLS/CORS/deployment pipelines, or code-style nitpicks that have zero functional impact.

### Audit Method
1. Read `docs/` first to extract the exact customer promises, domain rules, and functional workflows the product claims to deliver.
2. Spawn parallel read-only subagents to trace every functional branch in the backend domain/runtime and frontend state/UI, while you exercise the live running application in a real browser and over real API/connector calls using **newly crafted real-world scenarios** (do not rely solely on built-in sample buttons or existing unit tests).
3. Test every button, tab, filter, mode toggle, limit slider, chat intent, approval action, and connector form as a real operator trying to do a full day's work.
4. Distinguish **Live End-to-End Functionality** vs. **Simulated / Seeded / UI-Only Stubs** with complete honesty.

### Six Functional Audit Pillars

#### 1. Core Value Proposition ("Can the Customer Actually Do the Job End-to-End?")
- Walk every advertised user journey from start to finish in a real browser against the live backend.
- Identify every place where the UI implies a capability is live, but the backend either stubs it, ignores user inputs, drops fields, or behaves inconsistently across roles/modes.

#### 2. Domain & Accounting Rule Accuracy Under Real-World Messy Inputs
- Craft and run 10+ realistic domain scenarios beyond happy-path fixtures:
  - Clean matched transactions vs. non-PO / service / overhead transactions.
  - Sequential partial deliveries and sequential partial invoices against the same order.
  - Price variances, quantity over-deliveries, tax-exempt (`0%`) vs. standard tax, discounts/shipping lines, multi-currency mismatches, and regional formats/numerals.
  - Arithmetic errors on source documents (line qty × rate ≠ line total; net + tax ≠ grand total).
  - Exact duplicates, differently punctuated bill numbers, same bill number from *different* counterparties (false-positive check), and fuzzy duplicates.

#### 3. Governance, Working Modes, Limits & Exception Lifecycle
- Change working modes (e.g., Review Only, Ask First, Automatic Within Limits), adjust limit sliders, and pause/resume specialists, then immediately run live tasks to verify the backend actually enforces every change.
- Audit the full exception lifecycle: when an item is held for review, does the reviewer see enough business context to decide in seconds? Can the reviewer **reject/decline/dismiss** a bad or fraudulent item, or only approve it? What happens after approval or cancellation?

#### 4. Runtime Communication, Instructions & Task Assignment
- Test natural-language questions against live changing state (do answers reflect newly processed work, or canned static strings?).
- Pin runtime business rules/instructions, verify subsequent tasks obey them, then remove the instruction and verify normal flow resumes.
- Assign tasks via chat vs. document upload vs. external webhook/connector and compare functional parity across entry channels.

#### 5. Standalone ("No-ERP / Test-the-Water") vs. Connected-ERP Parity
- Evaluate the standalone customer journey for a buyer with no connected external system: is the standalone output actionable, auditable, and valuable enough to earn trust and conversion?
- Evaluate the live external system connector: verify what records are read and written on the target ERP, confirm field accuracy on the created ERP documents, and document any missing ERP real-world fields (cost centers, tax templates, payment terms, credit notes, etc.).

#### 6. UX Clarity, Honesty & Domain Language
- Check every screen, empty state, error banner, receipt, and audit step for plain business clarity, dead ends, misleading labels, or leaked internal technical jargon.

### Required Output Format (Read-Only Audit — Do NOT Modify Code)
1. **Executive Decision**: **`GO`**, **`CONDITIONAL GO`**, or **`NO-GO`**, with a crisp 5-bullet business rationale explaining whether a real customer could rely on the product today.
2. **Live vs. Simulated Capability Matrix**: Honest table listing every feature, role, and connector as `LIVE E2E`, `PARTIAL / HYBRID`, or `UI-ONLY PREVIEW`, plus customer-expectation risk.
3. **Real-World Scenario Test Log**: Table of every custom scenario you executed live, expected business behavior, actual observed behavior, and `PASS` / `FAIL`.
4. **Functional & Business Gaps Ranked by Launch Impact**:
   - **`[NO-GO BLOCKER]`**: Broken core promise, wrong accounting/business outcome, stuck workflow (e.g., no way to reject a bad approval), or misleading live behavior.
   - **`[HIGH BUSINESS GAP]`**: Real-world domain scenario that fails or degrades customer trust in week 1 of production use.
   - **`[UX / WORKFLOW FRICTION]`**: Confusing flow, missing context for human sign-off, or operational rough edge.
   *(Include exact `file:line` root cause and plain-English business impact for every finding.)*
5. **Minimum Functional Punch-List to Reach Unconditional `GO`**: Short, ordered list of exact functional fixes required before putting real customers on the system.
```
