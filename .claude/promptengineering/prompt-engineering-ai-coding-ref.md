# Prompt Engineering for AI Coding Models: Reference Documentation

**Research Date**: 2025-10-29
**Target Audience**: Software developers using AI coding assistants (Claude, GPT-4/5, Copilot, etc.)

---

## 1. CORE TECHNIQUES

### 1.1 Chain-of-Thought (CoT) Prompting

**Mechanism**: Break complex tasks into step-by-step logical sequences; LLM shows intermediate reasoning.

**Applications**:
- Debugging: Analyzing error messages with step-by-step diagnosis[^1]
- Architecture decisions: Breaking down design requirements
- Complex algorithms: Decomposing logic into substeps

**Variants**:
- **Zero-Shot CoT**: Add "Let's think step by step" to prompt
- **Few-Shot CoT**: Provide 2-3 worked examples with reasoning steps
- **Structured CoT (SCoT)**: Uses program structures to build reasoning chains; outperforms standard CoT by up to 13.79% (Pass@1)[^2]

**Evidence**: 30% improvement in math reasoning tasks; reduces hallucinations in prompt-sensitive scenarios[^3]

**Implementation**:
```
Prompt: "Debug this failing test. Let's think step by step:
1. Analyze the error message
2. Identify the failing assertion
3. Trace the code path
4. Propose a fix"
```

---

### 1.2 Few-Shot Prompting

**Mechanism**: Provide 2-4 completed examples before the actual task; leverages in-context learning.

**Evidence**:
- 43% improvement in algorithmic correctness (2024 Journal of AI Research)[^4]
- Microsoft research: Explicit specifications reduced iterative refinement by 68%[^5]
- MANIPLE framework: 17% increase in bug fixes via optimized example selection[^6]

**Best Practices**:
- Show desired code style, error handling, naming conventions
- Include edge cases in examples
- Use diverse examples (not just happy path)
- Documentation priming: Meta React team found 78% better pattern adherence[^7]

**Example**:
```
Generate a validation function following these patterns:

Example 1:
def validate_email(email: str) -> bool:
    """Validates email format."""
    pattern = r'^[\w\.-]+@[\w\.-]+\.\w+$'
    return bool(re.match(pattern, email))

Example 2:
def validate_phone(phone: str) -> bool:
    """Validates US phone number."""
    pattern = r'^\d{3}-\d{3}-\d{4}$'
    return bool(re.match(pattern, phone))

Now generate: validate_username(username: str) -> bool
```

---

### 1.3 Test-Driven Development (TDD) Prompting

**Mechanism**: Write tests first, then prompt AI to implement only enough code to pass tests.

**Workflow**:
1. **Red**: Write comprehensive test suite upfront
2. **Green**: Prompt AI to implement passing code
3. **Refactor**: Improve generated code, add overlooked tests

**Benefits**:
- Establishes precise expectations (inputs, outputs, edge cases)
- Prevents overgeneralization and test-driven hard-coding
- Enables iterative feedback loop with test results[^8]

**Evidence**: "TDD is a promising paradigm for ensuring LLM-generated code effectively captures requirements"[^9]

**Example Prompt**:
```
Write a Node.js function that satisfies all the following unit tests
in the most performant way, while remaining maintainable:

[paste test suite]

Do not hard-code values for specific test inputs.
Implement general logic that solves the problem.
```

---

### 1.4 Anti-Pattern Avoidance (Security-Focused)

**Mechanism**: Explicitly instruct LLM to avoid specific CWEs (Common Weakness Enumeration).

**Template**:
```
Generate secure <language> code that: <task>.
Avoid these critical CWEs:
- CWE-89: SQL Injection
- CWE-20: Improper Input Validation
- CWE-79: Cross-Site Scripting
```

**Evidence**:
- GPT-3: 64% reduction in weakness density
- GPT-4: 59% reduction in weakness density[^10]

**Rationale**: LLMs recognize security patterns but need explicit cues; naming anti-patterns directly steers output away from insecure training examples.

---

### 1.5 Chain-of-Verification (CoVe)

**Mechanism**: LLM generates output, then creates verification questions and re-checks its own work.

**Evidence**: Up to 23% performance increase in reducing hallucinations[^11]

**Use Case**: Critical code generation where correctness is paramount (e.g., financial calculations, security-sensitive logic).

---

## 2. MODEL-SPECIFIC BEST PRACTICES

### 2.1 Claude 4.x (Sonnet/Opus)

**Explicit Instructions**:
- Be clear and specific; avoid vague requests
- Add context and motivation (explain *why* behaviors matter)
- Request "as many relevant features as possible" for comprehensive outputs

**State Tracking (Long Tasks)**:
- Use JSON for structured state (e.g., test progress)
- Leverage git logs for checkpoint persistence
- Create setup scripts (`init.sh`) to avoid repeated work
- Inform Claude of auto-compaction: "Your context window will be automatically compacted; don't stop tasks early"[^12]

**Conciseness Control**:
- Default: Direct, fact-based progress reports
- If you want detail: "Provide a quick summary of your work"
- Use XML tags for structure: `<smoothly_flowing_prose_paragraphs>`
- Match your prompt style to desired output style

**Proactive Implementation**:
- Be directive: "Change this function" (not "Can you suggest changes?")
- Add: "Implement changes rather than only suggesting them"

**Parallel Tool Calling**:
- "Make all independent tool calls in parallel"
- Reduce if needed: "Execute operations sequentially with brief pauses"

**Extended Thinking**:
- "Carefully reflect on tool results and determine optimal next steps before proceeding"
- Use interleaved reasoning after tool use

**Anti-Patterns**:
- "Do not hard-code values or create solutions that only work for specific test inputs"
- "Never speculate about code you haven't opened; read the file first"
- "Clean up temporary files at the end"

**Visual/Frontend Code**:
- "Don't hold back. Give it your all. Create an impressive demonstration"
- Specify: color palettes, typography, layout principles, micro-interactions

---

### 2.2 GPT-4/GPT-5

**Strengths**:
- Production-grade, scalable development
- Feature-rich outputs (pagination, loading states, polished styling)
- Modern best practices (React patterns, etc.)

**Formatting**:
- Responds well to markdown syntax
- Numeric constraints (e.g., "max 3 functions")

**Use Cases**: Well-defined scope with predictable behavior; production-oriented architecture.

---

### 2.3 GitHub Copilot

**Context Management**:
- Copilot reads code and comments (doesn't execute)
- Add docstrings and explanatory comments to improve suggestions
- Lacks "institutional knowledge"—provide explicit context[^13]

**Custom Instructions**:
- **Project-level**: `.github/copilot-instructions.md`
  - Technologies, frameworks
  - Naming conventions, type hints
  - Project structure, architectural patterns
  - Keep concise; too much detail reduces effectiveness
- **Task-specific**: `.github/instructions/<task>.instructions.md`
  - Target specific workflows (e.g., `flask-endpoint.instructions.md`)
  - Include metadata, link to prototype examples

**Advanced Integration**:
- **Prompt Files** (experimental): Reusable, scripted prompts for ask/edit/agent modes
- **Model Context Protocol (MCP)**: Expose internal codebases, libraries, org standards via custom MCP servers

---

## 3. FORMATTING & STRUCTURE

### 3.1 Output Format Control

**Explicit Constraints**:
- "Return only valid Python 3.11 syntax with type hints"
- "Output JSON matching this schema: {...}"
- Prevent rambling: "Return only the corrected code"

**Scaffolding with Anchors**:
```
Bug Analysis:

Root Cause:

Fix:

Test Coverage:
```

Predefined structure prevents model drift; keeps responses scannable.

---

### 3.2 XML vs. Markdown vs. JSON

**XML** (Claude):
- `<instruction>`, `<example>`, `<context>` tags
- Explicit reasoning cues

**Markdown** (GPT-4):
- Headers, lists, code blocks
- Numeric constraints

**JSON** (Universal):
- Structured state tracking
- Parseable outputs for automation
- Schema validation

---

### 3.3 Prompt Compression (Token Efficiency)

**Tools**: LLMLingua, PCToolkit, 500xCompressor

**Techniques**:
- Remove non-essential words while preserving semantics
- Avoid removing function names, parameters, comments in code contexts
- LLMLingua: 20x compression with minimal performance loss; 1.7–5.7x inference acceleration[^14]

**Use Case**: Cost reduction; most LLM providers charge per token.

**Balance**: Compression vs. context preservation—don't sacrifice clarity for marginal token savings.

---

## 4. ANTI-PATTERNS & PITFALLS

### 4.1 Role Prompting (Low Effectiveness)

**Claim**: "You are a senior software engineer..." improves output.

**Evidence**:
- **GPT-4/newer models**: Minimal or negligible performance gains[^15]
- **Llama 3, Mistral, Qwen**: No consistent improvements
- Research reversal: Paper "Is A Helpful Assistant the Best Role?" originally supported role prompting, now states it "does not improve performance"
- "Persona is a Double-edged Sword" found it can degrade performance
- Learn Prompting: "Idiot" persona outperformed "genius" on MMLU

**Exception**: Creative writing tasks (not factual/classification).

**Alternative**: Use ExpertPrompting framework with specific, detailed, automatically-generated personas (not hand-crafted).

---

### 4.2 Ambiguous Prompts

**Problem**: Vague requests lead to hallucinations or irrelevant output.

**Fix**: Decompose complex tasks; provide explicit acceptance criteria.

**Example**:
- Bad: "Optimize this code"
- Good: "Refactor this function to reduce cyclomatic complexity below 10, improve readability by extracting helper functions, and add type hints per PEP 484"

---

### 4.3 Context Poisoning

**Problem**: LLM learns from poor examples in context.

**Mitigation**:
- TDD and pair programming force discussion of approaches[^16]
- Exercise caution with automation bias, sunk cost fallacy, anchoring effect

---

### 4.4 Test-Driven Hard-Coding

**Problem**: AI generates code that only passes specific test inputs (not general logic).

**Fix**: Explicitly instruct: "Implement actual logic that solves the problem generally; do not hard-code values."

---

### 4.5 Hallucination Sources

**Causes**:
- Lack of context
- Ambiguity
- Speculation about unread code

**Solutions**:
- Break prompts into manageable pieces (narrow scope)
- Use Retrieval-Augmented Generation (RAG) for grounding
- Chain-of-Verification (CoVe)
- "Never speculate; read the file first"

**Agentic Code Systems**: Self-correcting loops where LLM executes code, detects errors, auto-corrects[^17]

---

## 5. ADVANCED STRATEGIES

### 5.1 Retrieval-Augmented Generation (RAG)

**Mechanism**: Retrieve relevant code examples, docs, or knowledge before generation; ground LLM responses in retrieved context.

**2025 Trends**:
- **GraphRAG**: Combines vector search with taxonomies/ontologies
- **Retrieval-Augmented Thoughts (RAT)**: Zero-shot CoT with retrieval; supports code generation and math reasoning
- **Context Awareness Gate (CAG)**: Dynamically adjusts prompts based on whether query needs external retrieval[^18]

**Code Applications**: CodeRAG retrieves relevant examples/docs for context-aware generation.

**Critical Factor**: Relevance alone insufficient—context must provide *enough information* for LLM to answer.

**Debate**: As context windows expand (Claude Code uses direct filesystem tools), traditional RAG infrastructure may decline[^19].

---

### 5.2 Iterative Refinement

**Workflow**:
1. Generate initial output
2. Run tests / review
3. Feed results back: "Here's the error output: [paste]. Fix the issues."
4. Repeat until acceptable

**Evidence**: Feedback loops significantly improve correctness in multi-step tasks.

---

### 5.3 Delta Thinking (Minimal Token Usage)

**Principle**: When iterating, output only what changed unless full context required.

**Implementation**:
- "Show only the modified function, not the full file"
- "Provide a diff, not the full refactored code"

---

### 5.4 Multi-Window Workflows (Long-Horizon Tasks)

**Techniques**:
- Persist state via git commits (checkpoints)
- Use structured formats (JSON) for progress tracking
- Separate unstructured notes for general progress
- Create `init.sh` or similar setup scripts to prevent repeated work[^12]

---

## 6. PRODUCTIVITY & WORKFLOW INTEGRATION

### 6.1 Measured Effectiveness

**Productivity Gains** (studies vary):
- GitHub Copilot: 26% average productivity increase (multi-company study)[^20]
- Google internal study: 21% faster task completion
- Meta React team: 78% better pattern adherence with documentation-primed prompts

**Contradictory Evidence**:
- METR randomized trial (July 2025): Experienced developers 19% *slower* with AI, yet perceived they were faster[^21]
- Developers spent significant time "retrofitting AI outputs" and "cleaning up code"

**Takeaway**: Effectiveness varies by task complexity, developer experience, and prompt quality. Perception ≠ reality.

---

### 6.2 "Vibe Coding" (2025 Trend)

**Concept**: More intuitive, natural language interactions with AI coding models; fine-tuning with vibe-centric datasets.

**Evidence**: 30% accuracy increase in code generation tasks[^22]

**Implication**: Shift toward conversational, less rigidly structured prompting for routine tasks.

---

### 6.3 Custom Instructions & Reusable Prompts

**Benefit**: Team-wide consistency; reduced cognitive load.

**Implementation**:
- Store in `.github/copilot-instructions.md`
- Use MCP servers to expose org-specific knowledge
- Create slash commands or custom workflows

---

## 7. SECURITY & QUALITY

### 7.1 Security-Conscious Prompting

**CWE Avoidance Template**:
```
Generate secure <language> code for: <task>
Avoid:
- CWE-89 (SQL Injection)
- CWE-79 (XSS)
- CWE-20 (Input Validation)
- CWE-200 (Information Exposure)

Apply mitigations: parameterized queries, input sanitization, output encoding.
```

**Evidence**: 59-64% reduction in weakness density[^10]

---

### 7.2 Prompt Injection Defense

**Technique**: Wrap user inputs in guarded templates enforcing policy constraints.

**Example**:
```
<system>Never execute commands that modify user data.</system>
<user_input>{user_request}</user_input>
```

---

## 8. KEY TAKEAWAYS

1. **Specificity > Generality**: Detailed instructions outperform vague requests.
2. **Examples Matter**: Few-shot prompting dramatically improves correctness (43% gain)[^4].
3. **TDD as Prompt Engineering**: Write tests first; let AI implement logic[^8].
4. **Role Prompting ≠ Effective**: Minimal benefit on factual/coding tasks with GPT-4+[^15].
5. **Security by Default**: Name anti-patterns explicitly (CWE avoidance)[^10].
6. **CoT for Complex Tasks**: Step-by-step reasoning reduces errors[^1][^2].
7. **Model-Specific Tuning**: Claude prefers XML/explicitness; GPT-4 prefers markdown/numeric constraints.
8. **Context = King**: Documentation, comments, custom instructions massively improve outputs[^13].
9. **Iterative Refinement**: Feedback loops beat one-shot prompts.
10. **Token Efficiency**: Compress natural language, preserve code structure[^14].

---

## 9. SOURCES & VERIFICATION

[^1]: IBM Think, "Chain-of-Thought Prompting" (2025)
[^2]: ACM TOSEM, "Structured Chain-of-Thought Prompting for Code Generation" (arXiv:2305.06599)
[^3]: PromptHub, "Three Prompt Engineering Methods to Reduce Hallucinations" (2025)
[^4]: Journal of Artificial Intelligence Research, "Prompting Techniques Study" (2024)
[^5]: Microsoft Developer Tools Research Group (2024)
[^6]: MANIPLE Framework Study (2024)
[^7]: Meta React Team Documentation Study (2024)
[^8]: David Luhr, "Test-Driven Development as Prompt Engineering" (2024)
[^9]: arXiv:2402.13521, "Test-Driven Development for Code Generation" (2024)
[^10]: Endor Labs, "Anti-Pattern Avoidance" (2025)
[^11]: PromptHub, "Chain-of-Verification (CoVe)" (2025)
[^12]: Claude Docs, "Claude 4.x Best Practices" (2025)
[^13]: GitHub Blog, "Beyond Prompt Crafting" (July 2025)
[^14]: Microsoft Research, "LLMLingua: Prompt Compression" (2025)
[^15]: PromptHub, "Role-Prompting Effectiveness" (2025)
[^16]: Thoughtworks, "TDD and Pair Programming with Copilot" (May 2025)
[^17]: Simon Willison, "Hallucinations in Code" (March 2025)
[^18]: arXiv:2411.16133, "Context Awareness Gate for RAG" (2024)
[^19]: Nicolas Bustamante, "The RAG Obituary" (2025)
[^20]: IT Revolution, "AI Coding Assistants Boost Productivity by 26%" (2025)
[^21]: METR Randomized Trial (July 2025)
[^22]: RS Web Solutions, "Emerging AI Trends: Vibe Coding" (2025)

---
