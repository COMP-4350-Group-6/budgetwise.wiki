## The Golden Rule/TLDR

**Use the smallest model that gets the job done.** Your wallet (and API rate limits) will thank you.

Also, do **NOT** touch my system instructions/structured output parsing under ANY circumstance. It will break the entire feature.

## The Three Bears Principle

### Small Models: "Just Right" for Simple Tasks
**Use when:**
- You need to categorize things (like a very particular librarian)
- Simple yes/no decisions
- Extracting obvious patterns
- Speed > perfection
- The task could theoretically be done with regex (but please don't)

**Examples:**
- `mistralai/mistral-small` - Your reliable intern who follows instructions well
- `openai/gpt-3.5-turbo` - Fast, cheap, surprisingly competent

**Real-world:** Transaction categorization
- Input: "Starbucks coffee $5.50"
- Output: "Food & Dining"
- Why it works: This isn't rocket science, it's pattern matching with better PR

### Medium Models: The Goldilocks Zone
**Use when:**
- You need to see (vision models)
- Structured data extraction (invoices, forms)
- Moderate reasoning required
- User waits anyway (they clicked a button)

**Examples:**
- `google/gemini-2.0-flash-lite-001` - Has eyes, reads receipts, doesn't break the bank
- `mistralai/mistral-medium` - When small isn't quite cutting it

**Real-world:** Invoice parsing
- Input: Photo of crumpled receipt
- Output: Merchant, date, items, total, tax
- Why it works: OCR + understanding = worth the extra tokens

### Large Models: When You Actually Need The Big Guns
**Use when:**
- Multi-step reasoning (the kind that makes your head hurt)
- Large context windows (reading entire codebases)
- Creative tasks (writing, analysis)
- Low frequency (<100 calls/month)
- You're genuinely stuck and need the smart one
- In our case: when an invoice is REALLY bad. Like I am talking about 50 line items, various tax breaks, etc. 
- Or, when screwing up has a big price (legal, financial, HR etc.)

**Examples:**
- `anthropic/claude-sonnet-4.5` - Best balance
- `openai/gpt-5` with `reasoning_effort = high` - Expensive but knows things but slow 

**Real-world:** Budget financial advisor
- Input: 6 months of spending data + financial goals
- Output: Personalized advice, trend analysis, recommendations
- Why it works: Actual reasoning required, not just pattern matching

## Decision Tree

```
Is it a simple pattern/classification task?
├─ Yes → Small model
└─ No → Does it need vision?
    ├─ Yes → Medium model (vision)
    └─ No → Does it require deep reasoning?
        ├─ Yes → Large model
        └─ No → Try small, upgrade if accuracy <95%
```

## The Math Nobody Wants to Do

**Total Monthly Cost = (Avg. Cost per Call) × (Calls per Month)**

Small model: $0.0002 × 1000 calls = $0.20/month
Large model: $0.05 × 1000 calls = $50/month

How do you calculate average cost? Use math. We know the price per million tokens, and we can also roughly estimate how many tokens we use -- - OpenAI - tiktoken
- Anthropic - roughly pi (3.14 characters = 1 token) -- based on my industry experience

When in doubt, divide by 4 ¯\_(ツ)_/¯

## Common Mistakes

1. **Using Claude Sonnet for "Hello World"**
   - Like hiring a PhD to sort your socks
   - Small model will do fine

2. **Using Mistral Small for complex analysis**
   - Like asking your calculator to write poetry
   - Just won't work well

3. **Not testing with real data**
   - "It worked on my test case!" (famous last words)
   - Test with actual messy user data

4. **Ignoring latency**
   - User waits 5 seconds for category suggestion = sad user
   - Use async patterns or smaller models

## Token Limits: A Practical Guide

- **100-200 tokens**: Category names, short classifications
- **500-1000 tokens**: Structured extraction, moderate complexity
- **2000+ tokens**: Analysis, summaries, complex reasoning
- **10000+ tokens**: You're either processing novels or should reconsider your approach (don't do this unless you have deep pockets or really know what you're doing)

## Pro Tips

1. **Start small, scale up** - Easier to justify cost increases than explain waste
2. **Log everything** - You'll want to know what the AI actually said when debugging at 2 AM
3. **Set conservative token limits** - LLMs will happily burn tokens explaining why they can't help
4. **Async when possible** - User doesn't need to watch the AI think
5. **Cache when feasible** - Same input = same output (usually)

## Red Flags

🚩 Using large model for <100 token tasks
🚩 Synchronous large model calls in UI interactions
🚩 Not monitoring cost/usage
🚩 "Just use GPT-5/big model for everything" (no)
🚩 No fallback strategy when API fails

## BudgetWise Examples

| Feature | Model | Why Not Larger? | Why Not Smaller? |
|---------|-------|-----------------|------------------|
| Categorize | Mistral Small | Would cost 10x more for same result | Needs some reasoning capability |
| Parse Invoice | Gemini Flash Lite | 5x more expensive, overkill | Needs vision, small models can't see |
| (Future) Advisor | Sonnet 4.5 | This actually needs the reasoning | Would give bad advice |

## The Real Answer

There's no perfect choice. Test, measure, iterate. Start conservative, upgrade when justified by data, not by "what if we need more power someday."

Your users care about accuracy and speed. Your budget cares about cost. Find the model that makes both happy.

---