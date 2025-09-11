---
theme: seriph
background: https://source.unsplash.com/1920x1080/?technology,artificial-intelligence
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

- 🤖 **Models**: How they actually "think" (spoiler: they don't!)
- 🏢 **Providers**: Who's subsidizing your AI usage?
- 🛠️ **Agentic AI**: When AI uses tools
- 💡 **Best Practices**: Treating AI like a smart person with AuDHD
- 🏭 **Business Cases**: Are you ready for automation?
- 🎯 **Core Concepts**: "Finish my sentence" fundamentals

</v-clicks>

---

# What We'll Discover 🔍

<v-clicks>

- Why AI reasoning isn't human reasoning 🧠❌
- The economics of AI providers 💰
- How to communicate effectively with AI 🗣️
- When (and when NOT) to automate with AI 🤖

</v-clicks>

---
layout: section
---

# Part 1: Models 🤖
## The Foundation of Understanding

---

# Types of Models 📊

<div class="grid grid-cols-2 gap-4">

<div>

## Visual Models 👁️
- GPT-4V, Claude 3, Gemini Vision
- Can process images, charts, diagrams
- Great for document analysis

</div>

<div>

## Text-Only Models 📝
- GPT-3.5, Claude Instant
- Faster, cheaper
- Perfect for text tasks

</div>

</div>

**Image Placeholder**: Model comparison chart showing capabilities and costs

---

# 🚨 Key Insight: "Thinking" Isn't Thinking

<v-clicks>

- **Human solving $5x + 3 = 13$:**
  1. Subtract 3 from both sides: $5x = 10$
  2. Divide by 5: $x = 2$ ✅

- **DeepSeek R1 might "think":**
  - "Hmm, 4 is TOO BIG, can't be the answer"
  - "Let me try 2... yes that works!"
  - Often **KNOWS the answer magically** then creates fake reasoning

</v-clicks>

<div class="mt-8 p-4 bg-red-100 rounded-lg">
💡 <strong>The reasoning process is NOT human-like</strong>
</div>

**Image Placeholder**: Side-by-side reasoning comparison diagram

---

# 📈 BUT: More Tokens = Smarter Results

<v-clicks>

- AI gets better with more "thinking" tokens
- Even if the reasoning is fake, performance improves
- Quality scales with computational effort

</v-clicks>

<div class="mt-8">

```mermaid
graph LR
    A[Few Tokens] --> B[Basic Answer]
    C[Many Tokens] --> D[Better Answer]
    E[Lots of Tokens] --> F[Best Answer]
```

</div>

**Image Placeholder**: Token spending vs performance curve graph

---

# Context Windows 🪟

<div class="grid grid-cols-2 gap-4">

<div>

## What is Context?
- Everything the AI "remembers"
- Your conversation history
- Documents you've shared
- System instructions

</div>

<div>

## Window Sizes
- **GPT-4**: ~128K tokens
- **Claude 3**: ~200K tokens  
- **Gemini 1.5**: ~1M tokens

</div>

</div>

<v-clicks>

- **Infinite chat illusion**: Web providers summarize/truncate old messages
- **Context ↑ = Intelligence ↑**: More context = better responses
- **Context poisoning**: Bad info early affects everything

</v-clicks>

**Image Placeholder**: Context window visualization with different model capacities

---
layout: section
---

# Part 2: LLM Providers 🏢
## The Economics Behind Your AI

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

**Image Placeholder**: Provider ecosystem diagram with data flow

---

# 💰 The Economics Truth

<v-clicks>

## Source Providers are Subsidizing You! 🎁
- ChatGPT Plus: $20/month for millions of tokens
- Claude Pro: $20/month for extensive usage
- **They're losing money to gain market share**

## Middlemen Have Different Incentives ⚠️
- More usage = higher costs for them
- Hidden pre-prompts you don't see
- Unknown context management
- Less transparency

</v-clicks>

<div class="mt-4 p-4 bg-green-100 rounded">
🎯 <strong>Recommendation:</strong> Use source providers when possible
</div>

**Image Placeholder**: Cost comparison infographic showing true costs vs subscription prices

---

# 🚨 Middleman Issues

<div class="grid grid-cols-2 gap-4">

<div>

## Hidden Problems
- 🔒 **Pre-prompts** you can't see
- 📝 **Context management** mysteries
- 💸 **Cost scaling** with usage
- 🔍 **No transparency** on processing

</div>

<div>

## Questions to Ask
- When do they truncate context?
- What system prompts are added?
- How much are you really using?
- Can you export your data?

</div>

</div>

**Image Placeholder**: Hidden costs and transparency comparison chart

---
layout: section
---

# Part 3: Agentic AI 🛠️
## When AI Uses Tools

---

# What Makes a Good Agent? 🤖

<v-clicks>

- **Situational awareness**: Understanding current context
- **Smart decision making**: Choosing appropriate actions
- **Goal-oriented**: Working toward specific outcomes
- **Error recovery**: Handling failures gracefully

</v-clicks>

<div class="mt-8 p-4 bg-blue-100 rounded">
💡 <strong>Think:</strong> A very capable assistant that can use computer tools
</div>

---

# Tool Use Example 🔧

```python
def get_weather(location: str) -> str:
    """Get current weather for a location"""
    # API call to weather service
    return f"Weather in {location}: 72°F, sunny"

def send_email(to: str, subject: str, body: str):
    """Send an email"""
    # Email sending logic
    print(f"Email sent to {to}")

# AI uses tools in sequence:
weather = get_weather("San Francisco")
send_email("friend@email.com", "Weather Update", 
          f"Hey! {weather}. Perfect day for a walk!")
```

**Image Placeholder**: Tool use workflow diagram

---

# MCP: Model Context Protocol 🔌

<v-clicks>

- **Standardized way** for AI to use tools
- **Secure connections** to external services
- **Consistent interface** across different models
- **Growing ecosystem** of compatible tools

</v-clicks>

<div class="mt-8">

```mermaid
graph LR
    A[AI Model] --> B[MCP Server]
    B --> C[Tool 1]
    B --> D[Tool 2]
    B --> E[Tool 3]
```

</div>

---

# ⚠️ Tool Accuracy is CRITICAL

<div class="grid grid-cols-2 gap-4">

<div>

## The Math is Scary 📊
- **90% accuracy model**: $(0.9)^{10} = 35\%$ success rate
- **95% accuracy model**: $(0.95)^{10} = 60\%$ success rate
- **99% accuracy model**: $(0.99)^{10} = 90\%$ success rate

</div>

<div>

## Real Impact
- One workflow = multiple tool calls
- Accuracy compounds quickly
- Small improvements = huge gains
- **Reliability > Speed**

</div>

</div>

**Image Placeholder**: Accuracy cascade visualization showing compound effects

---
layout: section
---

# Part 4: Best Practices 💡
## Communicating with AI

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

**Image Placeholder**: Communication flow diagram showing good vs bad instruction patterns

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

</v-clicks>

<div class="mt-4 p-4 bg-yellow-100 rounded">
⚠️ <strong>Remember:</strong> AI might think new context is ALL the context
</div>

---

# Micro-Management is Required 👔

<v-clicks>

- **Break down complex tasks** into smaller steps
- **Check progress frequently** rather than waiting
- **Provide examples** of expected outputs
- **Be ready to course-correct** when things go wrong
- **Use structured prompts** for consistency

</v-clicks>

<div class="mt-8 p-4 bg-blue-100 rounded">
💡 <strong>Think project management, not magic wand</strong>
</div>

**Image Placeholder**: Communication meme from internet_assets showing good vs bad prompting

---
layout: section
---

# Part 5: Business Applications 🏭
## When to Automate (and When Not To)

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

**Image Placeholder**: Automation readiness matrix with traffic light system

---

# The Big Data Lesson 📊

<v-clicks>

## Remember the Big Data Era?
- Everyone wanted "insights from data"
- Many failed because data wasn't ready
- Infrastructure wasn't mature
- ROI didn't materialize

## Same Pattern with AI:
- Everyone wants to "automate with AI"
- **Question**: Is your process automation-ready?
- **Question**: Do you understand the gaps?

</v-clicks>

<div class="mt-4 p-4 bg-orange-100 rounded">
⚠️ <strong>Don't repeat Big Data mistakes with AI</strong>
</div>

---

# Cost/Reward/Risk Matrix 💰

<div class="grid grid-cols-3 gap-4">

<div class="p-4 bg-green-100 rounded">

## 💰 Costs
- Development time
- Infrastructure setup
- Maintenance overhead
- Training requirements
- Error correction

</div>

<div class="p-4 bg-blue-100 rounded">

## 🎁 Rewards  
- Time savings
- Consistency improvements
- Scale enablement
- Quality enhancement
- Cost reduction

</div>

<div class="p-4 bg-red-100 rounded">

## ⚠️ Risks
- Automation failures
- Quality degradation
- Dependency creation
- Security vulnerabilities
- Regulatory issues

</div>

</div>

**Image Placeholder**: Cost/reward/risk assessment framework diagram

---
layout: section
---

# Part 6: Core Concepts 🎯
## The Fundamentals

---

# 🎯 AI is "Finish My Sentence"

<v-clicks>

## The Fundamental Nature
- AI predicts the next word/token
- Everything builds from this simple principle
- Not reasoning, not understanding—**pattern completion**

## This Explains:
- Why AI can seem magical but make basic errors
- Why context matters so much
- Why prompting techniques work
- Why AI excels at format following

</v-clicks>

<div class="mt-8 p-4 bg-purple-100 rounded">
💡 <strong>Understanding this changes how you use AI</strong>
</div>

---

# AI-Friendly Formats 📄

<div class="grid grid-cols-2 gap-6">

<div class="p-4 bg-green-100 rounded">

## ✅ AI Loves These
- **Plain text** (.txt)
- **Markdown** (.md)  
- **PDF** (okay)
- **CSV** data
- **JSON** structures

</div>

<div class="p-4 bg-red-100 rounded">

## ❌ AI Struggles With
- **PowerPoint** (.ppt)
- **Word docs** (.docx)
- **Videos**
- **Complex images**
- **Proprietary formats**

</div>

</div>

<v-clicks>

- **Structure helps**: Headers, lists, clear formatting
- **Context helps**: Descriptive filenames and metadata
- **Text wins**: If it can be text, make it text

</v-clicks>

---

# Prompt Engineering Essentials 🛠️

<v-clicks>

## Key Techniques:
- **Role play**: "You are an expert data analyst..."
- **Examples**: Show the format you want
- **Step-by-step**: Break down complex tasks
- **Context first**: Provide background before asking
- **Output format**: Specify exactly what you want

## Advanced Concepts:
- **RAG** (Retrieval Augmented Generation)
- **Vector databases** for similarity search
- **Context rot** management
- **Chain of thought** prompting

</v-clicks>

**Image Placeholder**: Ctrl+F vs vector search comparison demonstration

---

# Learning and Usage Tips 📚

<div class="grid grid-cols-2 gap-6">

<div>

## 🎓 Learning Approach
- **Chat to learn**: Use AI as a tutor
- **Read docs**: Understand your tools
- **Experiment**: Try different approaches
- **Iterate**: Refine your prompts

</div>

<div>

## 🔧 Usage Approach  
- **Feasibility studies**: "What can be done?"
- **Prototype first**: Test before committing
- **Structure projects**: AI works better with organization
- **Manage context**: Start fresh when needed

</div>

</div>

---

# The AI Landscape Battle 🏟️

<v-clicks>

## It's Not Just About Models
- **Models** improve incrementally
- **User experience** differentiates  
- **Tool integration** creates value
- **Context management** matters most

## Success Factors:
- Quality of tools and integrations
- Ease of use and workflow fit
- Context window management
- Reliability and accuracy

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

</div>

---

# Key Takeaways 🎯

<v-clicks>

1. 🧠 **"Thinking" isn't thinking** - but more tokens = better results
2. 💰 **Use source providers** - they're subsidizing your usage  
3. 🛠️ **Tool accuracy compounds** - small improvements matter hugely
4. 🤖 **Treat AI like AuDHD** - smart but needs explicit communication
5. 📊 **Automation readiness** - don't repeat Big Data mistakes
6. 🎯 **Feasibility mindset** - ask "what can be done?"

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