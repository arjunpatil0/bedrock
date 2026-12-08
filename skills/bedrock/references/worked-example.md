# Worked example: a real project that was scrapped

This ladder is reconstructed from a real session. A builder planned a browser extension that adds Discord-style side threads to ChatGPT. After days of work it was dropped because ChatGPT already had part of the feature. A bedrock pass up front would have shown the weak rung in minutes. (The facts below were checked by a web search after the fact: ChatGPT has "Branch in new chat", which copies the whole conversation into a new chat each time; an inline side panel exists only as forum requests; a third-party extension called ChatGPT Side Threads exists.)

```
CLAIM: I should build a ChatGPT side-thread browser extension.

LADDER
- Asking follow-ups in the main chat breaks my study flow [E, own experience]  verified (lived)
- A side panel would fix it better than what exists [I]
  - ChatGPT does not already offer a side-thread feature [E]  <-- unverified at the time; partly contradicted later
  - No extension already does it [E]                          <-- unverified at the time; contradicted later
- I can make it answer for free [I]
  - The extension may reuse my logged-in ChatGPT session [A]  <-- unofficial endpoint
    - That endpoint will keep working [P]
    - Using it is acceptable under the provider's terms [T]   <-- unverified; gray area
- A weekend is enough [P]
  - The hidden send step works without anti-bot checks [A]    <-- never tested

BEDROCK (terminals)
| Rung | Type | Stop kind | Fragility | Cheapest test |
| ChatGPT lacks the feature | E | foundation | HIGH | 10-minute search |
| No extension already does it | E | foundation | HIGH | store search, 5 minutes |
| Session reuse keeps working | P | cut | HIGH | one test call before building |
| Terms permit it | T | cut | MEDIUM | read the terms |
| Flow matters to me | V | foundation | LOW | n/a (own it) |

WEAKEST LOAD-BEARING RUNGS
1. "ChatGPT lacks the feature": one search. It would have found branching and competitors.
2. "Session reuse keeps working": a single throwaway request before writing any UI.
3. "No extension already does it": one store search.

WHAT WOULD CHANGE MY MIND: finding a shipped feature or extension that already covers the selection-to-side-thread flow.

NOT EXAMINED: whether other users want it (the builder was the only user).

VERDICT: the plan rested on two unverified claims about the market and one fragile technical bet. All three were testable in under an hour. Test them first; build only if they hold.
```

The value is not the clever tree. It is that the three highest-fragility rungs were all cheap to check and nobody checked them.
