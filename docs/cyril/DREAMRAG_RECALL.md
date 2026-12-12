# DreamRAG bounded recall

**Recall prepares the memory the assistant gets with a request.** Think of the journal as a notebook, FrameX as the system that works out which notes are current, and the recall view as the page of evidence handed to the model.

## What changed

| Original system | With bounded recall |
| --- | --- |
| FrameX evaluated the journal. The assistant received the whole projected view if it passed a shared 64 KiB check. Oversized views could block recall and writes. | FrameX still evaluates the journal. The assistant gets the whole view if it fits in **16 KiB**. Otherwise it ranks groups against the request and includes up to **64 groups** that fit within 16 KiB. |

The byte limit applies to the **memory portion** of the model input. A group holds all current values and evidence for one person and slot, such as Alice’s likes, or a whole procedure. Unresolved conflicts get priority. If their details alone exceed the budget, the assistant asks for clarification and provides an audit snapshot ID. [Design record](https://github.com/gseife/fx-agents/blob/2fbd525/docs/adrs/0001_bound_dreamrag_recall.md) · [Selection code](https://github.com/gseife/fx-agents/blob/2fbd525/src/framex_agents/dreamrag_recall.py#L77)

## Example

Suppose the journal records that Alice moved from Zurich to Bern, Bob lives in Basel, and Carol likes hiking. You ask **“Where does Alice live?”**

1. **FrameX resolves the facts.** Alice’s current residence is Bern.
2. **Recall checks the size.** A small view goes to the model whole. If the view is too large, Alice’s residence group should rank near the top and can reach the model with its supporting evidence. Other groups may be left out of this request’s memory context.
3. **The model answers from the selected evidence.** If the next question is about Bob, recall ranks the groups again for that question.

## Trade-offs

- **Smaller model input.** In the offline benchmark, the median memory payload shrank about **74%**, from **62,576 to 16,357 bytes**. The full-view baseline was measured offline, including views that would have exceeded the original application’s limit.
- **Some answers have less evidence.** Bounded recall retained complete evidence for **56 of 63** questions the full view covered. A broad question like “What does everyone like?” may need several groups. If a group drops out, the answer can miss an item. List questions accounted for six of the seven misses. The benchmark measured evidence retention. Model answer accuracy would require a separate evaluation.
- **FrameX still does the full evaluation.** The fix bounds the memory sent to the model. Journal size and rule-evaluation time can still grow. The archive is a separate capacity policy, and archived groups remain eligible for recall.

[Offline benchmark](https://github.com/gseife/fx-agents/blob/2fbd525/evaluation/dreamrag/recall_budget.py) · [Archive design record](https://github.com/gseife/fx-agents/blob/2fbd525/docs/adrs/0002_archive_dreamrag_by_usage.md)

**How to explain it aloud:** “FrameX works out what’s current from the whole journal. I cap the amount of memory we send to the model. When the view is too big, the assistant picks whole groups based on the question. That keeps model input small, but broad questions can lose evidence.”
