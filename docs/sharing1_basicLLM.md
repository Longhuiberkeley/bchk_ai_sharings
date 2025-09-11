
Author: Long Hui 
longhui@berkeley.edu

The topics I want to cover: 

The POINT that I want that session HIGHLIGHT would have ** in front of it 


- Model
  - Visual or no. Brief on some common types of model people use
  - What's reasoning/ thinking
    - What's like zero-shot, one-shot, etc?
    - ** thinking isn't thinking
      - Say $5x+3 = 13$, a normal human would substract 3 then divide by 5. 
        - A DeepSeek R1 might think like "4 is TOO BIG. it can't be the answer" like the reasoning process IS NOT HUMAN like
        - Often time, it might even just KNOW the answer MAGICALLY then still use *FAKE REASONING to justify the answer
    - ** WHILE "thinking isn't thinking" The more token it spends on it, it is indeed smarter
  - Context
    - What's context window? 
    - How do most web AI provider have a infinite chating thing?
    - Relationship between context window and oerall smartness of the model
    - What's context poisoning?
  
- LLM provider
  - Brief on type of provider:
    - At the source: Gemini, OpenAI, Claude
    - The Middleman: POE, Cursor, like 
    - Others: OpenRouter
  - Rough cost on subscrption base vs API base:
    - simple brief on the million input 
    - ** the source provider is subsidying the usage. It's a very good deal
    - ** Middleman isn't that good of a deal. The more you use the more it costs them. No transparency on how they manage your context 
      - If possible, get the actual subscription over using middleman services
      - Hidden pre-prompt, unknown context management (say when do they concat your message)

- What's agentic about?
  - Characteristics about a good agent 
    - Write something along the line of base on current situation, make smart decisions
    - More?
  - tool use
    - sample code example on how AI uses tool
    - What's MCP. 
    - Importance of tool use accuracy,
      - Eg, if one prompt uses tool 10 times, for a model that has acc 0.9, the chance of it going smoothly is (0.9)^10. As compared to a 0.95 model, (0.95)^10
- Best practices and Recommendations
  - You can assume LLM is a very smart person with AuDHD (Autism + ADHD), and you will need to 
    - AuDHD: Forgetful, and need explicit communication
      - Eg, BAD. Cook the egg. GOOD. Heat up the pan to N degree. Put M mL of oil. Crack the egg. Stir til X. Finish. 
      - If you stop the program midway and provide more context, the AI might just think your new context is all there is. Not a bulletproof plan: Say "I agree with your plan. Here's some additional context that might help you"
- Use cases for Businesses?
  - Are you trying to automate something? 
    - Are your things ready for automation? Clear scope? Repetitive work? 
    - Throwback to good old Big Data error. When everyone wants to get some insight on their business (analytics), is your data/ pipeline ripe for automation/ data analysis? Can you identify the gaps?
  - Should you actually automate those work? What's your cost/ reward/ risk matrix looking? 
  - Checklist for LLM automation:
-  


Less organized thoughts:

Introduce how AI is essentially just "finish my setence" 
Introduce the idea of AI friendly format, eg, .txt, .md, no .ppt, no .docx. no video, , pdf is okay; etc
What's prompt engineering, context engineering, context rot, RAG, what's some common vector base db, 
Show example of ctrl +F vs vector approach

How we can use AI to learn anything just by chating. 

Engineer perspective: it's good to read a bit on the tool you are using. 

How there are the battle of the *model, and there's battle of user experience, and the tools for AI.

Prompt tips: think about the context windows, like start new chat here and there are recommended. By default convo don't go to another chat session. 
prompt by role play. AI good at role. 
Prompt more like feasibility for complicated project. 
Since you are micro-managing the AI, the structure is important. Eg, project (folder) structure 

AI prompt is kinda like communication issues, see the meme in internet assets

For users, are you ready to micro manage the AI for complicated things? 

Some interesting learning resources: 
https://ocw.mit.edu/courses/mas-s60-how-to-ai-almost-anything-spring-2025/
Claude YouTube channel 