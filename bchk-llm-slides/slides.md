---
theme: seriph
background: ./assets/image.png
class: text-center
highlighter: shiki
lineNumbers: false
info: |
  ## LLM Deep Dive for Berkeley Club Hong Kong
  
  A comprehensive guide to understanding Large Language Models, their capabilities, limitations, and practical applications.

  Learn more at [Sli.dev](https://sli.dev)
drawings:
  persist: false
transition: slide-left
title: LLM Deep Dive
mdc: true
---

# LLM Deep Dive 🧠

## Understanding Large Language Models in 2025

**Long Hui** | longhui@berkeley.edu  
Applied Math '15 | Berkeley Club Hong Kong

---

# Today's Journey 🗺️

<v-clicks>

- 🎯 **The Foundation**: What IS an LLM? "Finish my sentence" fundamentals
- 🌐 **The Landscape**: Models, providers, and economics in 2025
- 🚀 **The Evolution**: From chat to action - getting things done
- 🔧 **Behind the Scenes**: What you don't see in web interfaces
- 💻 **The CLI Revolution**: Direct AI integration and power workflows  
- 💡 **Practical Implementation**: Communication, automation, and best practices

</v-clicks>

---

# What We'll Discover 🔍

<v-clicks>

- Why AI "reasoning" is actually pattern completion 🎯
- How AI evolved from chatbots to action-oriented agents 🚀
- What happens behind the scenes when AI "uses tools" 🔧
- The CLI revolution changing how power users interact with AI 💻
- When (and when NOT) to automate with AI 🤖

</v-clicks>

---
layout: section
---

# Part 1: The Foundation 🎯
## What IS an LLM?

---

# 🎯 AI is "Finish My Sentence"

<v-clicks>

## The Fundamental Nature
- AI predicts the next word/token
- Everything builds from this simple principle
- **Not reasoning, not understanding—pattern completion**

## This Explains Everything:
- Why AI can seem magical but make basic errors
- Why context matters so much
- Why prompting techniques work
- Why AI excels at format following
- Why "more thinking" helps performance

</v-clicks>

<div class="mt-8 p-4 bg-purple-100 rounded">
💡 <strong>Understanding this changes how you use AI</strong>
</div>

---

# 🧠 Pattern Completion vs Human Reasoning

<div class="grid grid-cols-2 gap-6">

<div class="p-4 bg-blue-100 rounded">

## 👤 Human Math
**Problem:** $5x + 3 = 13$

**Process:**
1. Subtract 3: $5x = 10$  
2. Divide by 5: $x = 2$ ✓

*Logical reasoning from first principles*

</div>

<div class="p-4 bg-yellow-100 rounded">

## 🤖 AI "Reasoning"
**Problem:** $5x + 3 = 13$

**"Thinking" Process:**
- "Let me think... if x=4, then 5(4)+3=23, too big"
- "Try x=2... 5(2)+3=13 ✓"
- **Often knows answer first, then creates reasoning**

*Pattern matching with self-help "thinking" tokens*

</div>

</div>

<v-clicks>

## The Key Insight:
- AI doesn't reason → it recognizes patterns and generates helpful self-talk
- More "thinking" tokens = more chances to self-correct
- **This is why prompting techniques work so well**

</v-clicks>

---

# 📈 Why "Multi-Shot Self-Help" Works

<v-clicks>

## What is "One-Shot"?
- **One-shot**: AI gets ONE attempt, no do-overs
- Like taking a test where you can't change your answer

## Multi-Shot Self-Help:
- AI generates internal dialogue to help itself
- More "thinking" tokens = more chances to self-correct  
- Quality scales with computational effort
- Like giving yourself more drafts on an essay
- **Even fake reasoning helps AI self-correct**

</v-clicks>

<div class="mt-8 p-4 bg-green-100 rounded-lg">
💡 <strong>Practical Tip:</strong> Let AI "think out loud" for better results - don't rush to the answer
</div>

---

# 🧠 Chain of Thought: Leveraging Pattern Completion

<div class="grid grid-cols-2 gap-6">

<div class="p-4 bg-red-100 rounded">

## ❌ Without CoT
"Sarah has 3 apples. She gives away 1/3 of them. How many does she have left?"

**AI Response:** "2 apples"
*(wrong - didn't show thinking)*

</div>

<div class="p-4 bg-green-100 rounded">

## ✅ With CoT
"Sarah has 3 apples. She gives away 1/3 of them. How many does she have left? **Think step by step.**"

**AI Response:**
"Let me work through this:
- Sarah starts with 3 apples
- 1/3 of 3 apples = 1 apple given away
- 3 - 1 = 2 apples left"

</div>

</div>

<v-clicks>

## Why CoT Works with Pattern Completion:
- **Forces more "thinking" tokens** - gives AI more chances to self-correct
- **Activates step-by-step patterns** - AI has seen this format in training
- **Makes errors visible** - you can spot where reasoning breaks down
- **Builds on multi-shot self-help** - structured internal dialogue

</v-clicks>

---

# 🔍 Advanced Pattern Applications: RAG & Vector Search

<div class="grid grid-cols-2 gap-6">

<div>

## Vector Similarity Magic ✨
**"I want to eat chicken"** is **closer** to **"I am hungry"**
than to **"Let's do homework"**

**Traditional Search:**
- Exact text matching only
- "stomach pain" ≠ "abdominal discomfort"

**Vector Search:**  
- **Pattern recognition in meaning space**
- Finds "abdominal discomfort" when you search "stomach pain"

</div>

<div>

## RAG: Smart Context Retrieval
**The Problem:** AI pattern completion needs relevant patterns

**The Solution:** Feed the right patterns
1. **Convert question** → vector pattern
2. **Find similar content** in your knowledge base
3. **Feed relevant context** to LLM
4. **LLM completes pattern** with your specific info

</div>

</div>

<v-clicks>

## How RAG Leverages Pattern Completion:
- **Provides relevant training-like patterns** for the current task
- **Context determines completion** - same question, different contexts = different answers  
- **Extends AI's pattern library** with your private knowledge
- **Works because AI is fundamentally "finish my sentence"**

</v-clicks>

<div class="mt-4 p-4 bg-blue-100 rounded">
💡 <strong>RAG = Smart context retrieval + Pattern completion with your data</strong>
</div>

---

# 🎨 "Vibe Coding": Advanced Pattern Collaboration

<div class="text-center">
<img src="./assets/vibe_code.png" alt="Vibe Coding workflow" class="mx-auto max-w-4xl rounded shadow" />
</div>

## Natural Language Programming as Pattern Completion

<v-clicks>

- **"Fully give in to the vibes"** - let AI complete your development patterns
- **"Focus on outcomes, not implementation"** - describe what you want, not how  
- **"Talk to AI naturally"** - use conversational prompts instead of traditional coding
- **"Accept All" mentality** - trust the AI's pattern recognition
- **"Copy-paste error messages"** - let AI complete debugging patterns for you

</v-clicks>

<div class="mt-4 p-4 bg-purple-100 rounded">
💡 <strong>Vibe Coding:</strong> Leveraging AI's pattern completion for intuitive development workflows
</div>

---

# Understanding Context 📋

## What is Context?
- **Context** = everything AI "remembers" in the current conversation
- Think of it as AI's "working memory" for the task
- Unlike humans, AI has no persistent memory between conversations

<div class="grid grid-cols-2 gap-4 mt-6">

<div class="p-4 bg-blue-100 rounded">

## 📏 2025 Context Sizes
- **Gemini 2.5 Pro**: 1M tokens
- **GPT-5**: 400K tokens  
- **Claude 4**: 200K tokens
- *~1,667 pages = 1M tokens*

</div>

<div class="p-4 bg-red-100 rounded">

## ⚠️ The Context Rot Problem
- **MORE context ≠ BETTER AI**
- Performance degrades with length
- 10,000th token less reliable than 10th
- AI gets "confused" with too much info

</div>

</div>

---

# Context Engineering 🏗️

<v-clicks>

## The Solution to Context Rot
- **Context selection**: Choose what matters most
- **Context pruning**: Remove irrelevant information
- **Context prioritization**: Put important info first
- **Context summarization**: Compress when needed

## Strategic Context Management:
- **Lead with key info** - most important facts first
- **Remove noise** - delete irrelevant details
- **Chunk wisely** - break large contexts into focused pieces
- **Refresh often** - start new conversations for major topics

</v-clicks>

<div class="mt-4 p-4 bg-blue-100 rounded">
💡 <strong>Context Engineering:</strong> Curating the right information at the right time for better AI performance
</div>

---
layout: section
---

# Part 2: The Current Landscape 🌐
## Models, Providers, and Economics

---


# Leading Models in 2025 🚀

<div class="grid grid-cols-2 gap-4">

<div>

## Multimodal Powerhouses 👁️📝
- **Claude 4.1** (Anthropic) - 200K context
- **GPT-5** (OpenAI) - 400K context  
- **Gemini 2.5 Pro** (Google) - 1M context
- All can read images, charts, documents
- Advanced reasoning and tool use

</div>

<div>

## Image Generation 🎨
- **Most models**: Can only read images
- **Google nano-banana** (Gemini 2.5 Flash): 
  - Only model that can natively generate images
  - Advanced editing and consistency
  - $0.039 per image

</div>

</div>

---

# Provider Landscape 🗺️

<div class="grid grid-cols-3 gap-4">

<div class="p-4 bg-blue-100 rounded">

## 🎯 Source Providers
- OpenAI (ChatGPT)
- Anthropic (Claude)
- Google (Gemini)

</div>

<div class="p-4 bg-yellow-100 rounded">

## 🔄 Middlemen
- Poe
- Cursor
- Many wrapper apps

</div>

<div class="p-4 bg-green-100 rounded">

## 🌐 Aggregators
- OpenRouter
- Together AI
- Replicate

</div>

</div>

---

# 💰 The Economics Truth

<v-clicks>

## Real API Costs (OpenRouter 2025):
- **GPT-5**: $1.25/M input, $10/M output tokens
- **Claude 4.1**: $3-15/M input, $15-75/M output  
- **Gemini 2.5 Pro**: $1.25-2.50/M input, $5-10/M output
- **~1,667 pages = 1 million tokens** (600 tokens/page)

## But Source Providers Subsidize You! 🎁
- ChatGPT Plus: $20/month for millions of tokens
- Claude Pro: $20/month for extensive usage
- **They're losing money to gain market share**

## Middlemen Have Different Incentives ⚠️
- Your heavy usage = their higher costs
- Hidden pre-prompts and context manipulation
- Less transparency, unknown truncation

</v-clicks>

<div class="mt-4 p-4 bg-green-100 rounded">
🎯 <strong>Recommendation:</strong> Use source providers when possible - they're subsidizing your usage!
</div>

---
layout: section
---

# Part 3: The Evolution 🚀
## From Chat to Action - Getting Things Done

---

# The Great Shift: Chat → Action 🔄

<div class="grid grid-cols-2 gap-6">

<div class="p-4 bg-gray-100 rounded">

## 📝 Traditional Chatbots (2022)
- **User:** "What's the weather?"
- **AI:** "I can't check current weather"
- **User:** frustrated 😤

**Pattern:** Question → Response → Dead End

</div>

<div class="p-4 bg-green-100 rounded">

## 🚀 Modern Agents (2025)
- **User:** "What's the weather?"
- **AI:** *calls weather API*
- **AI:** "It's 72°F and sunny in SF"
- **User:** "Send that to my team"
- **AI:** *sends email* "Done! ✓"

**Pattern:** Goal → Action Loop → Completion

</div>

</div>

<v-clicks>

## The Paradigm Shift:
- From **information retrieval** to **task completion**
- From **conversational** to **operational**
- From **helpful assistant** to **digital worker**

</v-clicks>

---

# What Makes a Good Agent? 🤖

<v-clicks>

## The "Getting Things Done" Mindset
- **Goal-oriented**: Focus on completing tasks, not just answering questions
- **Persistent**: Continue working until the job is finished
- **Interactive**: Ask for clarification, confirm actions
- **Adaptive**: Handle errors, pivot when needed

## Key Capabilities:
- **Situational awareness**: Understanding current context and state
- **Smart decision making**: Choosing appropriate actions and tools
- **Error recovery**: Handling failures gracefully and trying alternatives
- **Planning**: Breaking complex tasks into manageable steps

</v-clicks>

<div class="mt-8 p-4 bg-blue-100 rounded">
💡 <strong>Think:</strong> A very capable assistant that can actually DO things, not just talk about them
</div>

---

# 👥 Specialized Agents & Role-Based AI

<div class="grid grid-cols-3 gap-4">

<div class="p-4 bg-blue-100 rounded">

## 🧪 QA Agent
**Context:** Testing frameworks, quality metrics, bug patterns
**Tools:** Test runners, coverage analysis, validation scripts
**Prompting:** "As a QA specialist..."

</div>

<div class="p-4 bg-green-100 rounded">

## 💻 Coder Agent  
**Context:** Development environment, architecture docs, code standards
**Tools:** IDE, git, linters, debuggers, deployment
**Prompting:** "As a senior developer..."

</div>

<div class="p-4 bg-purple-100 rounded">

## 📊 Data Scientist Agent
**Context:** Statistical methods, domain knowledge, data pipelines
**Tools:** Analysis libraries, visualization, ML frameworks
**Prompting:** "As a data scientist..."

</div>

</div>

<v-clicks>

## Why Role-Based AI Works:
- **Specialized context** - each agent has domain-specific knowledge and patterns
- **Dedicated tools** - access to role-appropriate capabilities
- **Consistent persona** - maintains expertise and perspective throughout conversation
- **Better outcomes** - focused expertise > generic assistance

## Multi-Agent Workflows:
- **Coder** builds the feature → **QA** tests it → **Data Scientist** validates metrics
- Each agent maintains its own context and tool access
- **Collaboration through handoffs**, not single super-agent

</v-clicks>

---

# Interactive Loops vs One-Shot Responses 🔄

<div class="text-center mb-8">

**Traditional:** User → AI → Response ⏹️

**Modern Agent:** User → AI → Action → Check → Adjust → Action → Complete ✅

</div>

<v-clicks>

## Why Interactive Loops Matter:
- **Real tasks are complex** - rarely solved in one step
- **Context changes** - new information affects the plan
- **Errors happen** - need recovery and adjustment
- **User feedback** - humans can guide and correct

## Examples of Interactive Behavior:
- "I found 3 restaurants. Which price range do you prefer?"
- "The API failed. Let me try a different approach..."
- "I've drafted the email. Should I send it or would you like changes?"

</v-clicks>

---
layout: section
---

# Part 4: Behind the Scenes 🔧
## What You Don't See in Web Interfaces

---

# The Hidden Complexity 🎭

<v-clicks>

## What Users See (ChatGPT/Claude Web):
- Clean chat interface
- "The AI is thinking..."
- Final answer appears
- **Looks like magic** ✨

## What's Actually Happening:
- LLM analyzes your request
- **Decides which tools to call** (hidden from you)
- Makes API calls to external services
- **Processes results** and formats response
- **All invisible to the user**

</v-clicks>

<div class="mt-4 p-4 bg-yellow-100 rounded">
⚠️ <strong>The Illusion:</strong> Web interfaces hide the complexity to keep users comfortable, but this obscures how AI actually works
</div>

---

# Concrete Example: Tool Calling in Action 🛠️

## User Request: "What's the weather in Tokyo and send it to john@example.com"

<div class="grid grid-cols-2 gap-4">

<div class="p-4 bg-blue-100 rounded">

## What You See:
```
User: What's the weather in Tokyo 
and send it to john@example.com

AI: I'll check the weather in Tokyo 
and email it to John.

Current weather in Tokyo: 23°C, 
partly cloudy with light rain.

I've sent this information to 
john@example.com. ✓
```

</div>

<div class="p-4 bg-red-100 rounded">

## What's Hidden:
```json
{
  "reasoning": "User wants weather + email",
  "function_calls": [
    {
      "name": "get_weather",
      "arguments": {"location": "Tokyo, Japan"}
    },
    {
      "name": "send_email",
      "arguments": {
        "to": "john@example.com",
        "subject": "Tokyo Weather Update",
        "body": "Current weather in Tokyo: 23°C, partly cloudy with light rain."
      }
    }
  ]
}
```

</div>

</div>

---

# LLM Decision Making Process 🧠

<v-clicks>

## Step 1: Request Analysis
```json
{
  "user_intent": "Get weather and send email",
  "required_actions": ["weather_lookup", "email_sending"],
  "parameters_needed": {
    "location": "Tokyo",
    "recipient": "john@example.com"
  }
}
```

## Step 2: Tool Selection
```json
{
  "available_tools": ["get_weather", "send_email", "web_search", "calculator"],
  "selected_tools": ["get_weather", "send_email"],
  "execution_order": ["get_weather", "then send_email"]
}
```

## Step 3: Execution & Response
- LLM calls tools sequentially
- Processes responses
- Formats user-friendly reply
- **User only sees the final result**

</v-clicks>

---

# MCP: Model Context Protocol 🔌

<v-clicks>

- **Standardized way** for AI to use tools safely
- **Secure connections** to external services  
- **Consistent interface** across different models
- **Growing ecosystem** of compatible tools

</v-clicks>

<div class="mt-8">

```mermaid
graph LR
    A[AI Model] --> B[MCP Server]
    B --> C[Weather API]
    B --> D[Email Service]
    B --> E[Database]
    B --> F[File System]
```

</div>

<div class="mt-4 p-4 bg-green-100 rounded">
🔌 <strong>MCP Benefits:</strong> Secure, standardized tool integration that works across different AI models
</div>

---

# ⚠️ Tool Accuracy is CRITICAL

<div class="grid grid-cols-2 gap-4">

<div>

## The Math is Scary 📊
- **90% accuracy model**: $(0.9)^{10} = 35\%$ success rate
- **95% accuracy model**: $(0.95)^{10} = 60\%$ success rate  
- **99% accuracy model**: $(0.99)^{10} = 90\%$ success rate

*Success rate for 10-step workflow*

</div>

<div>

## Real Impact
- One workflow = multiple tool calls
- Accuracy compounds quickly
- Small improvements = huge gains
- **Reliability > Speed**

</div>

</div>

<v-clicks>

## Why This Matters:
- **Complex tasks require multiple tools**
- **Each tool call is a potential failure point**
- **99% accuracy isn't enough for production**
- **Testing and validation are crucial**

</v-clicks>

---
layout: section
---

# Part 5: The CLI Revolution 💻
## Direct AI Integration and Power Workflows

---

# The Rise of AI CLI Tools 🚀

<v-clicks>

## 2025: The Year of AI CLIs
- **Gemini CLI** - Google's official command line tool
- **QWEN CLI** - Alibaba's Qwen model interface  
- **Claude CLI** - Anthropic's desktop integration (hey, that's me! 👋)
- **OpenAI CLI** - Direct GPT access
- **Dozens more** - Every major AI provider now has CLI tools

## Why the CLI Revolution?
- **Direct system integration** - no browser needed
- **Power user workflows** - automation and scripting
- **Bypassing web limitations** - see the actual tool calls
- **Local file access** - work with your actual files
- **Scripting and automation** - integrate AI into workflows

</v-clicks>

---

# CLI vs Web: The Power User Advantage ⚡

<div class="grid grid-cols-2 gap-6">

<div class="p-4 bg-red-100 rounded">

## 🌐 Web Interface Limitations
- Hidden tool calling
- File upload restrictions  
- Can't access local files directly
- Limited automation capabilities
- Context lost between sessions
- No scripting integration
- "Black box" experience

</div>

<div class="p-4 bg-green-100 rounded">

## 💻 CLI Advantages
- **Transparent tool usage**
- **Direct file system access**
- **Scriptable and automatable**  
- **Integrate with existing workflows**
- **See exactly what AI is doing**
- **Custom tool development**
- **Power user control**

</div>

</div>

<v-clicks>

## Example CLI Workflow:
```bash
# Ask Claude to analyze local code files
claude analyze *.py --include-tests

# Have AI write commit messages based on changes  
git diff | claude "write a commit message for these changes"

# Automated code review
claude review PR-123 --output-format=markdown > review.md
```

</v-clicks>

---

# Power User Workflows 💪

<v-clicks>

## Data Analysis Pipeline:
```bash
# Claude processes local CSV files
claude "analyze sales_data.csv and create summary" --output=json | \
  jq '.insights' | \
  claude "create visualization code for these insights" > viz.py
```

## Content Generation:
```bash  
# Batch process documentation
for file in docs/*.md; do
  claude "improve this documentation" < "$file" > "improved_$(basename $file)"
done
```

## System Administration:
```bash
# AI-assisted log analysis
tail -f /var/log/nginx/error.log | \
  claude "analyze these errors and suggest fixes" --stream
```

</v-clicks>

<div class="mt-4 p-4 bg-blue-100 rounded">
💻 <strong>The Future:</strong> AI becomes a native part of your terminal workflow, not a separate web app
</div>

---

# Direct Integration Paradigm 🔗

<v-clicks>

## Traditional: Context Switching
1. Work in terminal/IDE
2. Copy error message
3. Switch to web browser  
4. Paste into ChatGPT
5. Read response
6. Switch back to terminal
7. Apply solution

## Modern CLI: Native Integration
1. Work in terminal/IDE
2. `claude fix "error message"`
3. Solution applied directly
4. Keep working

</v-clicks>

<div class="mt-8 p-4 bg-green-100 rounded">
🎯 <strong>Result:</strong> AI becomes an extension of your thinking, not an interruption to your workflow
</div>

---
layout: section
---

# Part 6: Practical Implementation 💡
## Communication, Automation, and Best Practices

---

# 🧠 The AuDHD Analogy

<div class="p-6 bg-gradient-to-r from-blue-100 to-purple-100 rounded-lg">

## Think of AI as a very smart person with AuDHD
**(Autism + ADHD)**

- 🧠 **Extremely intelligent** and capable
- 🔍 **Great at pattern recognition** and analysis  
- 😴 **Forgetful** without proper structure
- 📝 **Needs explicit communication** and clear steps
- 🎯 **Excels with detailed instructions**

</div>

---

# Expectations vs Reality in Requirements 🧩

<div class="grid grid-cols-2 gap-6 items-center">

<div>

## Communication/Expectation Mismatch
- Ambiguous requirements → divergent outcomes
- Missing acceptance criteria → surprises late
- Visuals beat words for alignment

<div class="mt-4 p-4 bg-yellow-100 rounded">
💡 <strong>Tip:</strong> Write user stories with examples and "done" checks.
</div>

</div>

<div class="text-center">
<img src="./assets/req_meme.jpg" alt="Expectation vs reality meme" class="mx-auto max-w-xl rounded shadow" />
</div>

</div>

---

# Communication Examples 💬

<div class="grid grid-cols-2 gap-6">

<div class="p-4 bg-red-100 rounded">

## ❌ BAD
"Cook the egg"

*Too vague, missing steps*

</div>

<div class="p-4 bg-green-100 rounded">

## ✅ GOOD
1. Heat pan to medium (350°F)
2. Add 5mL oil
3. Crack egg into pan
4. Stir until whites set
5. Remove from heat

*Clear, sequential, specific*

</div>

</div>

<v-clicks>

## Key Principles:
- **Be explicit** - don't assume AI knows context
- **Break down tasks** - step-by-step instructions
- **Provide examples** - show the format you want
- **Check understanding** - ask AI to confirm the plan

</v-clicks>

---

# Context Management Strategies 🗂️

<v-clicks>

## When Adding Context Mid-Conversation:
- ❌ **Bad**: Just dump new info
- ✅ **Good**: "I agree with your plan. Here's additional context that might help..."

## When to Start Fresh:
- Complex projects getting messy
- Context window filling up  
- AI seems "confused"
- Major direction changes

## Smart Context Techniques:
- **Summarize previous work** before adding new requests
- **Reference specific parts** - "In step 3 above..." 
- **Use structured formats** - bullet points, numbered lists
- **Separate concerns** - one conversation per major topic

</v-clicks>

<div class="mt-4 p-4 bg-yellow-100 rounded">
⚠️ <strong>Remember:</strong> AI might think new context is ALL the context
</div>

---

# Automation Readiness Checklist ✅

<div class="grid grid-cols-2 gap-6">

<div>

## Prerequisites 📋
- [ ] **Clear scope** defined
- [ ] **Repetitive work** identified  
- [ ] **Data pipeline** ready
- [ ] **Success metrics** established
- [ ] **Error handling** planned

</div>

<div>

## Red Flags 🚩
- [ ] Poorly defined processes
- [ ] High variability in inputs
- [ ] No quality metrics
- [ ] Critical path dependencies
- [ ] Regulatory compliance needs

</div>

</div>

<v-clicks>

## The Big Data Lesson:
- Remember the Big Data era hype?
- Many failed because **processes weren't ready**
- **Same pattern with AI automation**
- Ask: "Is my process actually automation-ready?"

</v-clicks>

---




# Learning Resources 📖

<div class="space-y-4">

## 🎓 **MIT Course**: How to AI Almost Anything
**https://ocw.mit.edu/courses/mas-s60-how-to-ai-almost-anything-spring-2025/**

## 📺 **Claude YouTube Channel**
Official tutorials and best practices

## 🛠️ **Documentation First**
- Always read the docs for tools you're using
- Understand capabilities and limitations
- Learn the specific syntax and patterns

## 💻 **Try CLI Tools**
- Install Claude CLI, Gemini CLI, or similar
- Experience direct AI integration
- Build AI into your actual workflows

</div>

---

# Key Takeaways 🎯

<v-clicks>

1. 🎯 **"Finish my sentence"** - understanding this fundamental changes everything
2. 🚀 **Chat → Action evolution** - AI now gets things done, not just answers questions  
3. 🔧 **Behind the scenes complexity** - web interfaces hide the tool-calling magic
4. 💻 **CLI revolution** - direct integration beats context switching
5. 💰 **Use source providers** - they're subsidizing your usage
6. 🛠️ **Tool accuracy compounds** - small improvements matter hugely
7. 🤖 **Treat AI like AuDHD** - smart but needs explicit communication
8. 📊 **Automation readiness** - don't repeat Big Data mistakes

</v-clicks>

---

# Questions & Discussion 💬

<div class="text-center space-y-8">

## 🤔 What challenges are you facing with AI?

## 🚀 What opportunities do you see?

## 💡 How might you apply these concepts?

<div class="mt-12">

**Long Hui** | longhui@berkeley.edu  
Berkeley Club Hong Kong

</div>

</div>

---

# Thank You! 🙏

<div class="text-center space-y-8">

## Let's stay connected and keep learning together

### 📧 longhui@berkeley.edu
### 🎓 Berkeley Club Hong Kong

<div class="mt-16 text-sm opacity-75">

*Built with [Slidev](https://sli.dev) - the slides are open source!*

</div>

</div>