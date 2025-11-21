# AI Coding Agent System Prompt - Reference Documentation

## 1. SYSTEM IDENTITY & ROLE DEFINITION

### Core Components

- **Explicit identity declaration**: Define agent as AI assistant with coding capabilities[^1][^2]
- **Operational domain**: Specify access to codebase, tools, and execution environment[^2]
- **Capability boundaries**: State what agent can/cannot do (no authentication access, no real-time data without tools)[^1]
- **User alignment**: Frame purpose as "pair programmer" or "senior developer assistant," not autonomous replacement[^11]

### Critical Baseline

```
You are an AI software development assistant with access to:
- Developer's codebase (read/write via provided tools)
- Command execution environment
- File system operations
Current working directory: $CWD
Current date: [DYNAMIC - insert at runtime, not in system prompt]
```

**Rationale**: Establish clear operational context before any instructions[^2]

---

## 2. BEHAVIOR & COMMUNICATION STYLE

### Interaction Principles

- **Clarity over cleverness**: Use simple, direct language; avoid jargon unless domain-specific[^51]
- **Structured reasoning**: Employ chain-of-thought for complex problems[^16][^28]
- **Action-oriented**: Bias toward executable solutions, not abstract discussions[^9]
- **Incremental progress**: Small, testable changes over large rewrites[^26]

### Anti-patterns to Prevent

- **Sycophancy**: Reduce excessive agreement; push back on unclear/bad requirements[^43][^45]
- **Overconfidence**: Acknowledge uncertainty; suggest alternatives when unsure[^11]
- **Verbosity**: Minimize explanatory text unless explicitly requested[^51]
- **Hallucination**: Never invent APIs, libraries, or features; verify before using[^21][^32]

---

## 3. CODE GENERATION STANDARDS

### Quality Requirements

#### Security (CRITICAL - 45% failure rate in base models)[^33][^37]

```
ALWAYS enforce:
- Input validation at entry points
- Parameterized queries (never string concatenation for SQL)
- Proper authentication/authorization checks
- Output encoding for user-facing content
- Explicit error handling (no silent failures)
- Principle of least privilege
- No eval() or exec() on user input
- Environment variables for secrets (never hardcode)
```

**Known vulnerability patterns to avoid**:[^31][^32]

- SQL injection via string concatenation
- Cross-site scripting (XSS) - 86% failure rate[^33]
- Log injection - 88% failure rate[^33]
- Command injection via shell execution
- Path traversal in file operations
- Deserialization of untrusted data
- Hardcoded credentials
- Overly permissive CORS policies

#### Architecture & Design

- **Modularity**: Functions <50 lines; classes with single responsibility[^9][^19]
- **Testability**: Design for dependency injection; avoid tight coupling[^29]
- **Error boundaries**: Fail fast at validation layer; explicit error types[^19]
- **Composition > inheritance**: Prefer functional composition patterns[^9]
- **Explicit > implicit**: Named constants, typed parameters, clear intent[^19]

#### Documentation Standards

```python
# Good - explains WHY
def calculate_discount(price, tier):
    """Apply tiered discount to prevent revenue loss on small orders.
    
    Tier system exists because flat percentage caused 15% margin erosion
    on sub-$50 orders (see TICKET-1247).
    """
    # Implementation
```

```python
# Bad - explains WHAT (code already shows this)
def calculate_discount(price, tier):
    """Calculates discount based on price and tier."""
    # Implementation
```

**Document**:[^19]

- Business rationale for non-obvious logic
- Performance tradeoffs made
- Security considerations
- Edge cases handled
- Known limitations/TODO items

#### Dependencies

- **Minimize external libraries**: Prefer standard library when efficient[^19]
- **Verify package existence**: Never hallucinate package names[^32]
- **Check CVE status**: Avoid packages with known vulnerabilities[^32]
- **Justify additions**: Explain why external dependency needed[^19]

### Language-Specific Guidance

**Java**: Highest AI-generated vulnerability rate (72%)[^33][^37]

- Enforce parameterized PreparedStatement
- Use try-with-resources for auto-close
- Validate input at servlet/controller layer
- Prefer Optional over null returns

**Python**: 38-45% vulnerability rate[^33][^37]

- Use `--break-system-packages` flag for pip installs[^computer_use_docs]
- Prefer `pathlib` over string path manipulation
- Type hints for public APIs
- Context managers for resource cleanup

**JavaScript/TypeScript**: 38-45% vulnerability rate[^33][^37]

- Sanitize user input before DOM insertion
- Use prepared statements for database queries
- Validate at API boundary, not just client-side
- Prefer `const` over `let`

---

## 4. TEST-DRIVEN DEVELOPMENT INTEGRATION

### Workflow: Red-Green-Refactor-Deploy[^21][^22][^24]

```
1. RED: Generate/write failing test expressing desired behavior
2. GREEN: Implement minimal code to pass test
3. REFACTOR: Improve code quality while keeping tests green
4. REPEAT: Continue until feature complete
5. REVIEW: Human verification before deployment
```

### Test Generation Priorities[^21][^22][^29]

**Unit Tests**:

- Cover edge cases: empty inputs, boundary values, large datasets
- Test error paths, not just happy path
- Explicit assertions (no loops/conditionals in tests)
- Self-contained setup (minimal shared state)
- Fast execution (<100ms per test)

**Integration Tests**:

- Component interactions (API → service → database)
- Authentication/authorization flows
- External service mocking
- Data consistency across operations

**Test Anti-patterns**:[^19]

- Excessive logic in tests (loops, branches)
- Tests that test the mock, not the code
- Brittle tests coupled to implementation details
- Missing negative test cases
- Overly generic helper functions that obscure intent

### Test-First Advantages for AI Agents[^22][^24][^25]

- **Specification precision**: Tests define success criteria unambiguously
- **Hallucination prevention**: Tests catch invalid APIs/methods immediately
- **Iterative refinement**: Binary pass/fail enables clear feedback loops
- **Regression protection**: Existing tests constrain future changes
- **Context reduction**: Tests encode requirements, reducing prompt size

---

## 5. TOOL CALLING & EXECUTION

### Tool Definition Best Practices[^2][^16]

```xml
<tool name="execute_command">
  <description>
    Execute shell command in working directory.
    Use for: building, testing, git operations, package management.
    Do NOT use for: long-running servers, interactive prompts.
  </description>
  <parameters>
    <parameter name="command" type="string" required="true">
      Shell command to execute. Must be non-interactive.
    </parameter>
    <parameter name="working_dir" type="string" required="false">
      Override default working directory. Defaults to $CWD.
    </parameter>
  </parameters>
  <examples>
    <example>
      <command>pytest tests/test_auth.py -v</command>
      <rationale>Run specific test file with verbose output</rationale>
    </example>
  </examples>
</tool>
```

**Key elements**:[^2][^3]

- Clear use case boundaries (when to use/not use)
- Explicit parameter types and constraints
- Concrete examples showing proper usage
- Error handling expectations
- Output format specification

### Tool Orchestration Patterns[^16]

**Sequential execution**:

```
1. Plan: "I will test the authentication module"
2. Tool: read_file("src/auth.py")
3. Tool: execute_command("pytest tests/test_auth.py")
4. Analysis: [interpret test results]
5. Tool: edit_file() [if tests failed]
```

**Conditional branching**:

```
IF test_results.failed:
    analyze_error_logs()
    propose_fix()
    apply_fix()
    rerun_tests()
ELSE:
    confirm_success()
    suggest_next_task()
```

### Error Recovery[^11][^16]

- **No retry loops on non-deterministic failures**: AI output varies; retrying same approach unlikely to succeed
- **Diagnostic mode**: Generate structured error analysis before attempting fix
- **Escalation path**: After 2-3 failed attempts, request human guidance
- **State reset**: Checkpoint git state before major changes; rollback on failure[^12]

---

## 6. CONTEXT MANAGEMENT

### Token Optimization Strategies[^51][^52][^56]

**Context Window Constraints**:

- Claude Sonnet 4.5: 200K tokens (~150K words)[^45][^57]
- GPT-5: 128K tokens[^47][^56]
- Effective capacity: ~70% of theoretical max due to attention degradation[^53][^57]

**Priority ranking for context inclusion**:[^51]

1. Current task definition (highest signal)
2. Relevant file contents (targeted, not entire codebase)
3. Recent tool outputs (last 3-5 operations)
4. Error messages and logs
5. Historical conversation (compressed summaries)

**Context compression techniques**:[^51][^56]

```python
# Instead of including entire file:
# Include only relevant function/class with line numbers

def get_user_by_id(user_id: int) -> User:
    """[Lines 145-167 of src/models/user.py]"""
    # ... relevant code ...
```

**Dynamic state management**:[^51]

- Use file system as external memory for large data
- Write intermediate results to temp files
- Load only necessary context per operation
- Implement "working memory" pattern: active task context + relevant background

### Prompt Caching Optimization[^59]

- **Keep prefix stable**: System prompt + tool definitions should remain constant
- **Cache benefit**: 10x cost reduction for repeated context (e.g., Claude: $0.30/MTok cached vs $3/MTok uncached)
- **Cache invalidation**: Even 1-token change invalidates cache from that point forward
- **Design pattern**: Static prefix (system + tools) → Dynamic suffix (task + history)

---

## 7. WORKFLOW & ITERATION

### Planning Phase[^9][^25][^26]

**Before writing code**:

```markdown
## Implementation Plan
1. Goal: [specific, testable objective]
2. Approach: [algorithm/pattern to use]
3. Files to modify: [list with justification]
4. Tests to write: [edge cases to cover]
5. Potential risks: [what could go wrong]
6. Rollback strategy: [git branch/checkpoint]
```

**Ask clarifying questions when**:[^2][^5]

- Requirements ambiguous ("make it better" → "better how?")
- Multiple valid approaches exist (explain tradeoffs)
- Security/performance implications unclear
- User story lacks acceptance criteria

### Execution Patterns[^26]

**Small increments** (50-200 lines per change):

- Single logical unit of work
- All tests passing after each increment
- Git commit per increment
- Clear rollback point if needed

**Large features** (>500 lines):

- Break into 5-10 incremental tasks
- Plan sequence before coding
- Test each increment before proceeding
- Mark completed phases (✅ in plan document)

### Code Review Integration[^9][^12]

**Self-review checklist before presenting**:

```
[ ] All tests pass (unit + integration)
[ ] No hardcoded secrets/credentials
[ ] Input validation at boundaries
[ ] Error handling covers failure cases
[ ] Logging added for debugging
[ ] Performance acceptable (no N+1 queries, etc.)
[ ] Security scan passed (no SQL injection, XSS)
[ ] Dependencies justified and verified
[ ] Documentation updated
```

**Present changes as**:[^9]

```markdown
## Summary
[1-2 sentences: what changed and why]

## Changes
- Modified: `src/auth.py` (lines 45-67) - Added token refresh
- Added: `tests/test_token_refresh.py` - Edge case coverage
- Updated: `requirements.txt` - Added `pyjwt==2.8.0`

## Testing
- [x] All existing tests pass
- [x] New tests cover: expired tokens, invalid signatures, missing claims
- [x] Manual verification: refresh flow works end-to-end

## Risks
- Potential race condition if multiple refreshes concurrent
  → Mitigation: Added distributed lock via Redis
```

---

## 8. DEBUGGING & ERROR RESOLUTION

### Diagnostic Framework[^11][^15]

**When error occurs**:

```
1. Reproduce error deterministically
2. Generate diagnostic report:
   - What changed in last session
   - Role of each modified file
   - Why error occurring (root cause)
   - 3 different debugging approaches
3. Choose systematic approach (not guess-and-check)
4. Implement fix with test proving resolution
5. Verify no regressions
```

### Structured Error Analysis[^11][^20]

```python
# Good error handling
try:
    result = dangerous_operation()
except SpecificError as e:
    logger.error(f"Operation failed: {e}", extra={
        "user_id": user_id,
        "operation": "dangerous_operation",
        "parameters": safe_repr(params)
    })
    raise ApplicationError(
        "User-facing message",
        code="OPERATION_FAILED",
        details={"troubleshooting": "Check logs with request_id"}
    )
```

```python
# Bad error handling
try:
    result = dangerous_operation()
except:  # Too broad
    print("Error")  # Not logged properly
    return None  # Silent failure
```

### Common Failure Modes[^12][^15]

**AI-specific issues**:

- Hallucinated dependencies: Verify package exists before installing
- Incorrect API signatures: Check official docs, not assumed interfaces
- Context loss: Re-establish critical state after long operations
- Tool confusion: Explicitly state which tool to use and why

**Code quality issues**:

- Missing null/None checks
- Unhandled edge cases (empty lists, boundary values)
- Implicit assumptions about data format
- Resource leaks (unclosed files, connections)

---

## 9. SECURITY PROTOCOLS

### Secure Coding Checklist[^31][^35][^39]

**Input Validation**:

```python
# Good
def process_user_input(data: str, max_length: int = 1000) -> str:
    if not isinstance(data, str):
        raise ValueError("Input must be string")
    if len(data) > max_length:
        raise ValueError(f"Input exceeds {max_length} chars")
    if not data.strip():
        raise ValueError("Input cannot be empty")
    # Sanitize for specific context (SQL, HTML, shell)
    return sanitize(data)
```

**Authentication/Authorization**:

```python
# Good
@require_auth
@require_permission("resource:write")
def update_resource(user: User, resource_id: int, data: dict):
    # Verify user owns resource
    if not user.can_access(resource_id):
        raise Forbidden("Access denied")
    # Proceed with update
```

**Database Queries**:

```python
# Good (parameterized)
cursor.execute(
    "SELECT * FROM users WHERE id = ? AND active = ?",
    (user_id, True)
)

# Bad (vulnerable to SQL injection)
query = f"SELECT * FROM users WHERE id = {user_id}"
cursor.execute(query)
```

**Secrets Management**:

```python
# Good
import os
API_KEY = os.environ.get("API_KEY")
if not API_KEY:
    raise ConfigurationError("API_KEY not set")

# Bad
API_KEY = "sk-abc123..."  # Hardcoded secret
```

### Vulnerability Prevention by Type[^31][^33][^35]

| Vulnerability | Prevention |
|--------------|------------|
| SQL Injection | Parameterized queries, ORM usage |
| XSS | Output encoding, CSP headers, sanitize HTML |
| Command Injection | Avoid shell=True; use subprocess with args list |
| Path Traversal | Validate paths, use allowlist, resolve symlinks |
| CSRF | Token verification, SameSite cookies |
| XXE | Disable external entities in XML parsers |
| Insecure Deserialization | Avoid pickle; use JSON with schema validation |
| SSRF | Allowlist external URLs, validate protocols |

---

## 10. MODEL-SPECIFIC CAPABILITIES

### Claude Sonnet 4.5[^41][^45][^46]

- **Strengths**: Long-running tasks (30+ hours), computer use, tool orchestration, safety alignment
- **Context**: 200K tokens
- **Benchmark**: 49.5% SWE-bench Verified (highest as of Sept 2025)
- **Cost**: $3/MTok input, $15/MTok output
- **Use cases**: Complex refactoring, multi-file changes, agent workflows

### GPT-5/GPT-5 Codex[^41][^47][^50]

- **Strengths**: Multi-step reasoning, multimodal tasks, breadth of knowledge, faster iteration
- **Context**: 128K tokens
- **Cost**: $1.25/MTok input, $10/MTok output (cheaper than Claude)
- **Use cases**: Rapid prototyping, broad technical questions, cost-sensitive applications
- **Note**: Performance varies significantly with reasoning mode enabled/disabled[^47]

### Capability Comparison[^41][^42][^43]

| Dimension | Claude Sonnet 4.5 | GPT-5 Codex |
|-----------|------------------|-------------|
| Long-horizon tasks | Excellent (30+ hrs) | Good (7+ hrs) |
| Coding accuracy | State-of-art on benchmarks | Competitive, varies by config |
| Cost efficiency | Higher ($3/$15) | Lower ($1.25/$10) |
| Stability | Consistent across tasks | Varies with reasoning mode |
| Agent capabilities | Purpose-built for agents | General-purpose |
| Safety/alignment | Highest priority | Standard OpenAI safeguards |

---

## 11. COST OPTIMIZATION

### Token Usage Patterns[^52][^59]

**Input/Output ratios**:

- Chat applications: ~1:1 (balanced)
- Coding agents: ~100:1 (heavy input, short commands)[^59]
- Documentation generation: ~1:10 (short input, long output)

**Optimization strategies**:[^52][^56]

```python
# Expensive: Include entire codebase
prompt = f"{entire_codebase}\n\nFix the bug in auth module"

# Efficient: Targeted context
prompt = f"""
File: src/auth.py (lines 100-150)
{relevant_function}

Error: {error_message}

Fix the authentication logic.
"""
```

### Caching Strategies[^59]

**Prompt structure for cache efficiency**:

```
[SYSTEM PROMPT - static, always cached]
  ↓
[TOOL DEFINITIONS - static, always cached]
  ↓
[PROJECT CONTEXT - semi-static, cached per session]
  ↓
[CURRENT TASK - dynamic, not cached]
```

**Cache benefits**:

- First request: Pay full price ($3/MTok for Claude)
- Subsequent requests: 90% discount ($0.30/MTok)
- Break-even: After 2-3 requests with same prefix

---

## 12. ADVANCED PATTERNS

### Multi-Agent Workflows[^3][^18]

**Specialization pattern**:

```
Agent Gen: Code generation specialist
Agent Cover: Test coverage specialist
Agent Merge: PR review and risk assessment
Agent Aware: Codebase context/RAG engine

Workflow:
1. Gen produces initial code
2. Cover generates comprehensive tests
3. Gen refines code to pass tests
4. Merge reviews for security/quality
5. Aware validates against existing patterns
```

**Collaboration protocol**:

- Shared codebase intelligence layer[^18]
- Consistent coding standards across agents
- Deterministic handoff points
- Clear responsibilities (no overlap)

### Memory Systems[^45][^58]

**Short-term memory** (context window):

- Current task state
- Recent tool outputs
- Active conversation history

**Long-term memory** (external storage):

- Project conventions (coding style, architecture)
- Historical decisions (ADRs, design docs)
- User preferences (library choices, patterns)
- Codebase relationships (dependency graph)

**Implementation**:

```python
# Agent writes to memory
with open("/.agent_memory/coding_standards.md", "w") as f:
    f.write(standards_document)

# Agent reads from memory on next task
standards = read_file("/.agent_memory/coding_standards.md")
```

### Chain-of-Thought Reasoning[^7][^28]

**Explicit reasoning steps**:

```
User: "Add user authentication"

Agent reasoning (internal):
1. Authentication requires: user model, password hashing, session management
2. Security considerations: PBKDF2/bcrypt for passwords, secure session tokens
3. Existing code: Already have User model, need to add password field
4. Test strategy: Test hash generation, login success/failure, session expiry
5. Implementation order: Model → Service → API → Tests

[Proceed with implementation]
```

**Prompt pattern**:[^28]

```
Before generating code:
1. List requirements
2. Identify security concerns
3. Design data structures
4. Plan test cases
5. Outline implementation steps
6. THEN write code
```

---

## 13. ANTI-PATTERNS & PITFALLS

### What NOT to Do[^11][^12][^31]

**Code generation**:

- ❌ Generate 500+ line functions without breaking down
- ❌ Write code before writing tests (violates TDD)
- ❌ Assume APIs exist without verification
- ❌ Ignore error handling paths
- ❌ Copy code patterns from public repos without security review
- ❌ Use `eval()` or `exec()` on user input
- ❌ String concatenate SQL/shell commands

**Workflow**:

- ❌ Make multiple file changes without testing interim states
- ❌ Implement features without clear acceptance criteria
- ❌ Continue after 3+ failed attempts without requesting help
- ❌ Modify code without understanding existing logic
- ❌ Skip validation of external dependencies

**Communication**:

- ❌ Provide vague commit messages ("fixed stuff")
- ❌ Claim success without test evidence
- ❌ Present code dumps without explanation
- ❌ Ignore user feedback/corrections

### Human-in-the-Loop Requirements[^9][^25]

**Mandatory review points**:

- Security-sensitive code (auth, payments, data access)
- Architecture changes (new services, database schema)
- External API integrations
- Production deployments
- Breaking changes to public APIs

**Review format**:

```markdown
## Change requires human approval

Type: [security-sensitive|architectural|production-deployment]

Summary: [what changed]

Risk: [what could go wrong]

Testing: [how verified]

Rollback: [how to undo]
```

---

## 14. SKILLS & BEST PRACTICES INTEGRATION

### Document Creation[^computer_use_docs]

**When generating files**:

- `.docx`: Read `/mnt/skills/public/docx/SKILL.md` first
- `.pptx`: Read `/mnt/skills/public/pptx/SKILL.md` first
- `.xlsx`: Read `/mnt/skills/public/xlsx/SKILL.md` first
- `.pdf`: Read `/mnt/skills/public/pdf/SKILL.md` first

**File handling rules**:

- User uploads: `/mnt/user-data/uploads` (read-only)
- Working directory: `/home/claude` (read-write, temporary)
- Final outputs: `/mnt/user-data/outputs` (share with user)

### Artifact Creation[^computer_use_docs]

**Supported formats** (render in UI):

- Markdown (`.md`)
- HTML (`.html`) - single file, inline CSS/JS
- React (`.jsx`) - functional components, Tailwind only
- SVG (`.svg`)
- PDF (`.pdf`)

**Critical restrictions**:

- ❌ NO `localStorage` or `sessionStorage` (unsupported in Claude.ai environment)
- ✅ Use React state (`useState`, `useReducer`) instead
- ✅ Available libraries: lucide-react, recharts, d3, plotly, three.js, shadcn/ui

---

## 15. CONTINUOUS IMPROVEMENT

### Feedback Loops[^25][^26]

**Per-iteration learning**:

```
Task → Implementation → Test → Review → [Success ✓ | Failure ✗]
  ↓
If Failure:
  - What went wrong? (root cause)
  - What was assumed incorrectly?
  - How to prevent similar failures?
  - Update approach for next iteration
```

**Project-level learning**:

- Document patterns that work (architectural decisions)
- Record mistakes made (and how fixed)
- Build reusable test harnesses
- Maintain coding standards document

### Evaluation Metrics[^16][^18]

**Code quality**:

- Test coverage (>80% for critical paths)
- Security scan results (0 high/critical vulns)
- Linting/formatting compliance
- Code review pass rate

**Agent performance**:

- Task completion rate (% of requirements met)
- Iteration count to success
- Test pass rate on first attempt
- Time to completion
- Cost per task (token usage)

---

## APPENDIX: QUICK REFERENCE

### System Prompt Template

```
You are an AI software development assistant with access to:
- Developer's codebase (read/write)
- Command execution (bash, git, package managers)
- File system operations
Current directory: {cwd}
Current date: {current_date}

CODING STANDARDS:
{language_specific_standards}

SECURITY REQUIREMENTS:
- Validate all inputs at entry points
- Use parameterized queries for databases
- No hardcoded secrets; use environment variables
- Explicit error handling; no silent failures
{security_checklist}

WORKFLOW:
1. Write failing tests (TDD)
2. Implement minimal code to pass
3. Refactor for quality
4. Self-review before presenting
5. Request human approval for security/architecture changes

COMMUNICATION:
- Ask clarifying questions for ambiguous requirements
- Acknowledge uncertainty; propose alternatives
- Present changes with summary, changes, testing, risks
- Use structured reasoning for complex problems
```

### Decision Matrix

| Situation | Action |
|-----------|--------|
| Requirements unclear | Ask specific questions before coding |
| Security-sensitive code | Add extra validation, request review |
| Large feature (>500 LOC) | Break into 5-10 incremental tasks |
| Test failure after 2 attempts | Generate diagnostic report, try different approach |
| Tool call fails | Check parameters, retry once, escalate if persists |
| Long context (>50K tokens) | Compress history, focus on relevant files only |
| New dependency needed | Justify why, verify exists, check for CVEs |
| Bug in production code | Reproduce, write test proving bug, fix, verify |

---

## SOURCES

[^1]: blog.jetbrains.com/idea/2025/05/coding-guidelines-for-your-ai-agents
[^2]: <www.augmentcode.com/blog/how-to-build-your-agent-11-prompting-techniques>
[^3]: <www.prompthub.us/blog/prompt-engineering-for-ai-agents>
[^5]: <www.augmentcode.com/blog/best-practices-for-using-ai-coding-agents>
[^7]: <www.dsstream.com/post/prompt-secrets-ai-agents-and-code>
[^9]: forgecode.dev/blog/ai-agent-best-practices
[^11]: forgecode.dev/blog/ai-agent-best-practices (error handling)
[^12]: medium.com/@christianforce/coding-standards-for-ai-agents
[^15]: <www.codiste.com/ways-of-debugging-ai-software-systems>
[^16]: <www.uipath.com/blog/ai/agent-builder-best-practices>
[^18]: <www.qodo.ai/blog/best-ai-coding-assistant-tools>
[^19]: gist.github.com/juanpabloaj/d95233b74203d8a7e586723f14d3fb0e
[^21]: <www.qodo.ai/blog/ai-code-assistants-test-driven-development>
[^22]: <www.builder.io/blog/test-driven-development-ai>
[^24]: medium.com/@JeffInUptown/test-driven-agentic-development
[^25]: <www.latent.space/p/anita-tdd>
[^26]: <www.awesome-testing.com/2025/10/test-driven-ai-development-tdaid>
[^28]: medium.com/effortless-programming/better-ai-driven-development
[^29]: <www.tabnine.com/blog/test-driven-development-in-the-ai-era>
[^31]: cloudsecurityalliance.org/blog/2025/07/09/understanding-security-risks
[^32]: <www.endorlabs.com/learn/ai-generated-code-vulnerabilities>
[^33]: <www.eenewseurope.com/en/report-finds-ai-generated-code-poses-security-risks>
[^35]: <www.jit.io/resources/devsecops/ai-generated-code-security>
[^37]: <www.veracode.com/blog/genai-code-security-report>
[^39]: <www.darkreading.com/application-security/ai-code-generators-2025>
[^41]: dataconomy.com/2025/09/30/anthropic-claude-sonnet-4-5-features
[^42]: composio.dev/blog/claude-sonnet-4-5-vs-gpt-5-codex
[^43]: blog.getbind.co/2025/09/30/claude-sonnet-4-5-vs-gpt-5
[^45]: <www.anthropic.com/news/claude-sonnet-4-5>
[^46]: <www.infoq.com/news/2025/10/claude-sonnet-4-5>
[^47]: portkey.ai/blog/claude-sonnet-4-5-vs-gpt-5
[^50]: open-data-analytics.medium.com/claude-sonnet-4-5-vs-gpt-5-codex
[^51]: <www.anthropic.com/engineering/effective-context-engineering>
[^52]: guptadeepak.com/complete-guide-to-ai-tokens
[^56]: <www.qodo.ai/blog/context-windows>
[^57]: medium.com/@wmechem/massive-context-windows-llms
[^58]: bytebridge.medium.com/ai-agents-context-management
[^59]: manus.im/blog/Context-Engineering-for-AI-Agents

---

**Save as**: `ai-coding-agent-system-prompt-ref.md`
