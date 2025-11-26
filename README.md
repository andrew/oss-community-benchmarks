# OSS Community Benchmarks

## Problem Statement

AI coding assistants are benchmarked mostly on Python and JavaScript. If you maintain a framework outside that bubble, you've probably seen AI tools generate code that looks plausible but uses deprecated APIs, ignores idioms, or just hallucinates methods that don't exist.

Maintainers have no good way to measure this, provide feedback, or signal to their community which AI tools actually work. Framework maintainers know what good code looks like. They review PRs every day. But there's no standard mechanism for that knowledge to feed back into how AI tools are evaluated or improved.

This proposes a community-owned benchmark framework to address that gap.

## Proposal

A benchmark framework where maintainers could define what good code looks like in their ecosystem, test AI tools against those standards, and publish the results.

The format would follow existing patterns like HumanEval and SWE-bench where possible. Everything would live in a public GitHub repo where communities can submit benchmarks via PR.

**How it might work:**

1. Maintainers create benchmarks based on patterns they see in code review
2. Benchmarks get run against various AI models monthly
3. Results are published openly
4. AI providers can see where they're failing and on what
5. Communities can tell their users which AI tools actually work

The exact format, scoring, and governance would be defined by participating communities.

## Architecture

### Design Considerations

The benchmark format could be compatible with HumanEval (pass@k evaluation) and SWE-bench (repository-level testing) so AI researchers can use existing tools.

Everything would live in a GitHub repo. Communities submit benchmarks via PR. Maintainers approve what goes in. Tests run automatically against available models.

### Core Components

These are examples of what the benchmark structure might look like. The actual format would be defined collaboratively:

**1. Benchmark Definition Format**
```yaml
ecosystem: "hanami"
version: "2.2"
language: "ruby"
description: "Ruby web framework benchmark"
repository: "https://github.com/hanami/hanami"

tests:
  - id: "hanami-routing-001"
    difficulty: "medium"
    category: "routing"
    prompt: |
      Create a Hanami route that accepts a user ID parameter
      and returns JSON with user details
    expected_files:
      - path: "config/routes.rb"
        contains:
          - "get '/users/:id'"
      - path: "app/actions/users/show.rb"
        validates: "ruby_syntax"
    test_command: "bundle exec rspec spec/requests/users_spec.rb"
```

**2. Evaluation Harness**
- Containerized execution environment
- Multi-stage validation (syntax, tests, runtime behavior)
- Standardized metrics (pass rate, token efficiency, error categories)
- Support for both code completion and full file generation

**3. Community Dashboard**
- Public leaderboard per ecosystem
- Historical trends as frameworks evolve
- Detailed error analysis (hallucinations, outdated patterns, etc.)
- Filterable by model, ecosystem version, test category

### Example Ecosystems

**Initial focus:** Big frameworks that aren't Python or JavaScript. These have substantial user bases but minimal benchmark coverage:

- **Ruby**: Rails, Hanami, Sinatra
- **Elixir**: Phoenix, Phoenix LiveView
- **Go**: Major web frameworks and CLI tools
- **Rust**: Web frameworks, system tools
- **Java/Kotlin**: Spring, etc.

Pick 2-3 from this list based on which maintainers are interested in participating. Package ecosystem data can help identify which frameworks are most widely used.

**Later expansion:**

- **Hanami**: Ruby web framework (modern alternative to Rails)
- **Phoenix LiveView**: Elixir real-time web framework
- **Gleam**: Emerging functional language on BEAM
- **Zig**: Systems programming language
- **Mojo**: AI-focused systems language
- **Roc**: Functional language with unique capabilities
- **HTMX**: Hypermedia-driven web development
- **Alpine.js**: Lightweight JavaScript framework
- **Tree-sitter**: Parser framework used in editors
- **Nix**: Declarative package management and system configuration

## Why This Matters

**For Maintainers**
You already review AI-generated PRs and know where they go wrong. What if there was a way to document that systematically and actually influence which AI tools work well for your framework? What if you could warn your community about AI tools that consistently generate bad code?

**For Developers**
What if you could see test results from maintainers who actually know the framework, instead of guessing which AI tool understands your stack?

**For AI Providers**
What if you could get specific feedback from domain experts about where your model fails, and use those benchmarks to improve training?

## Governance

Some questions the community would need to answer:

**What makes a good benchmark?**
- Should it represent real patterns from code review?
- Should it test ecosystem-specific idioms?
- Should it include common mistakes to see if AI reproduces them?
- Who decides what's "good enough"?

**How do we maintain quality?**
- Maintainers have final say on their ecosystem's benchmarks?
- Core contributors can review with delegation?
- Anyone can submit, maintainers approve?
- How do we handle disputes or disagreements?

These are starting points. The actual governance model would be shaped by participating communities.

## Existing Benchmarks

- **[HumanEval](https://github.com/openai/human-eval)**: 164 Python problems
- **[MBPP](https://github.com/google-research/google-research/tree/master/mbpp)**: 1000+ Python problems
- **[SWE-bench](https://github.com/princeton-nlp/SWE-bench)**: Real GitHub issues, mostly Python repos
- **[BigCode](https://github.com/bigcode-project/bigcode-evaluation-harness)**: Multiple languages but still mainstream-heavy
- **[DS-1000](https://github.com/xlang-ai/DS-1000)**: Data science tasks, Python only

These benchmarks are useful but heavily skewed toward Python and JavaScript. Entire ecosystems (Elixir, Gleam, Zig, Nix, smaller Ruby frameworks) barely exist in evaluation.

**Differences here:**
- Community-owned, not academic or corporate
- Maintainers define quality standards
- Focused on underrepresented ecosystems
- Results feed back to AI providers
- Versioned with frameworks

## Potential Collaborators

**Infrastructure & Model Access:**
- **[models.dev](https://github.com/sst/models.dev)**: Unified interface for testing across multiple model providers
- **Cloud providers**: GPU credits for running evaluations (AWS, GCP, Azure, Cloudflare)
- **AI companies**: API access or sponsorship (Anthropic, OpenAI, Google, etc.)
- **Open source inference platforms**: Together.ai, Replicate, Hugging Face

**Data & Community:**
- **[Ecosyste.ms](https://ecosyste.ms)**: For identifying widely-used frameworks and prioritization
- **[CHAOSS](https://chaoss.community)**: Community health metrics and open source analytics
- **[Software Heritage](https://www.softwareheritage.org)**: Code archive and metadata
- **[Open Source Initiative](https://opensource.org)**: Governance and community coordination
- **Framework communities**: Maintainers and contributors from each ecosystem

**Technical & Research:**
- **[OSS-Bench](https://github.com/oss-bench/oss-bench)**: Existing automated benchmark generator for OSS projects (PHP, SQLite3) with proven tooling for function extraction, compilation testing, and test suite integration

## How This Could Help AI Improve

Here's one way the feedback loop might work:

1. Maintainers write benchmarks based on code review experience
2. Tests run against various AI models, results published
3. AI providers see where they fail
4. Providers could use benchmarks for training or fine-tuning
5. Tests run again, improvement becomes measurable
6. Developers get better tools, maintainers see fewer bad PRs

Maintainers are already reviewing AI-generated code informally. This would capture that knowledge and make it useful for improvement.

## Defining Quality

Each ecosystem would define its own quality standards based on what maintainers actually care about. Some questions to explore:

**Code correctness:** Does it compile? Do tests pass? Does it handle edge cases?

**Idiomatic usage:** Does it follow framework conventions? Use the right APIs? Match community style guides?

**Practical patterns:** Does it solve problems the way experienced developers would? Avoid known anti-patterns?

## Publishing Results

Results could be published as:
- **GitHub repo**: Raw data, benchmark definitions, test results
- **Static dashboard**: Leaderboard by ecosystem, model performance over time, error categories
- **Community reports**: What's failing, common mistake patterns, feedback for AI providers

Metrics that might matter:
- Pass rate (per ecosystem, per model)
- Error categories (syntax, wrong API, deprecated patterns, hallucinations)
- Comparison over time (is this model improving for my framework?)

## Getting Started

**Initial ideas:**

1. Start with 2-3 pilot frameworks (big, non-Python/JS, willing maintainers)
2. Work with those maintainers to figure out what benchmark format makes sense
3. Build or adapt existing evaluation tools
4. Find organizations willing to donate inference resources (GPU credits or API access)
5. Use [models.dev](https://github.com/sst/models.dev) or similar for unified model access
6. Run monthly benchmarks using CalVer (YYYY.MM format)
7. Version benchmarks alongside framework releases
8. Publish results openly

**Open questions:**
- What should benchmark format look like? Function tests? Code review scenarios? Real bugs?
- How do we score results fairly across different ecosystems?
- How do we keep benchmarks current as frameworks evolve?
- What governance model makes sense for accepting new ecosystems?
- Should we build new tools or adapt existing ones (like OSS-Bench)?

## Join the Conversation

This needs to be community-driven from the start. Here's how you could help shape it:

**Framework maintainers**: Does your ecosystem lack good AI benchmarks? Want to help define what "good code" looks like for your framework? We'd love to hear from you.

**Developers**: Where do current benchmarks fall short for your stack? What patterns does AI get wrong? Share your experiences.

**Infrastructure providers**: Interested in donating inference resources for monthly benchmark runs? Let's talk about what that might look like.

**Benchmark researchers**: Have ideas about format, scoring, or governance? Experience running similar projects? Your input would be valuable.

**Next steps:**
- Open a GitHub discussion to share your thoughts
- Nominate your ecosystem for early exploration
- Share examples of AI-generated code that's subtly wrong
- Help define what questions we should be asking

If you maintain a framework outside the Python/JS mainstream and want better AI tool support, get involved.

---

**License**: CC0 1.0 Universal. Do whatever you want with this.
