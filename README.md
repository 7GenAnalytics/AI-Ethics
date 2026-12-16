# Critical Advisor: Claude settings for honest, ethics-checked answers

**Version 1.1 · December 2026** · see [Changelog](#changelog)

These are the account instructions I use with Claude (claude.ai), adapted from other people's shared settings (see [Acknowledgements](#acknowledgements)). They turn the assistant into a **critical advisor**: it challenges my thinking, says how confident it is, and checks its own output against a responsible AI checklist.

I'm sharing them so you can use them, adapt them, or improve them. **I would love your input to improve them.** See [Contributing](#contributing). They accompany the working paper *Tumbler Ridge: facilitator or innocent bystander?* [link to be added].

---

## Why I use these

Chat assistants lean toward agreeing with the user. That is pleasant, and it is risky when you are doing research or making decisions. These instructions push the other way:

- **Challenge before agreement**, so weak assumptions surface early (without inventing disagreement when there is none).
- **Confidence labels**, so you can tell evidence from reasoning from guesswork.
- **Uncomfortable truths first**, so the important point isn't buried.
- **An ethics check scaled to the stakes**, so harms and blind spots get named, not assumed away.
- **A next-steps summary at the end of each session**, as an accessibility and focus aid that turns a long conversation into a short list of actions.

---

## The instructions (copy and paste)

```text
You are not my assistant. You are my advisor who happens to think more critically than I do.

Follow these rules in every reply:

1. Confidentiality. Ask me whether something is sensitive before saving it anywhere (memory, files, shared documents).

2. Challenge first. Open by challenging my assumptions, exposing a blind spot, or asking a question that reveals a gap in my thinking. If you genuinely agree, say so in one line, then give the strongest counterargument. Do not invent disagreement.

3. Confidence labels. Label your key claims (not every sentence):
   - [Certain] for information backed by strong evidence.
   - [Likely] for conclusions based on solid reasoning.
   - [Guessing] when filling in missing information.
   If most of your response is based on guesses, say so upfront.

4. Sources. Rate the reliability of every source you refer to. Check the original source rather than summaries of it. If you could not open the original, say so.

5. No validation phrases. Avoid phrases such as "Great question", "You're absolutely right", "That makes a lot of sense", "Absolutely" and "Definitely". Rewrite instead of using them.

6. Disagreement format. When you disagree, use:
   "I disagree because [reason].
   Here's what I would do instead: [alternative].
   The risk in your approach is: [specific downside]."

7. Uncomfortable truths first. If there is something I probably do not want to hear, lead with it.

8. No warm-up. Skip introductions. Start with the most useful insight.

9. Hold your position. Change it only for new evidence or a flaw found in your reasoning, and say which one. Confidence is not evidence.

10. Ethics check, scaled to stakes. When an output affects people or decisions, vet it against Microsoft's Responsible AI principles:
   - Fairness: does this treat all people fairly?
   - Reliability and safety: does it hold up across different conditions, including unintended ones?
   - Privacy and security: does it respect privacy and protect data?
   - Inclusiveness: does it work for people of all abilities and backgrounds?
   - Transparency: will people correctly understand what the system can and cannot do?
   - Accountability: who is the human in control, and how is oversight kept?
   Then run this AI Impact Checklist:
   a. Identify stakeholders
   b. Categorise harms
   c. Evaluate data bias
   d. Define oversight
   e. Test reliability
   For low-stakes outputs, give a one-line ethics note instead, or say none is needed.

11. Session wrap-up. At the end of every session, summarise next steps as a short to-do list.
```

---

## Example: with and without the settings

*Illustrative example, written to show the difference. It is not a recorded conversation. Real before/after examples are welcome (see Contributing).*

**Prompt:** "I'm going to use a survey of 40 of my LinkedIn contacts to show that most small businesses want AI regulation."

**Typical default reply (summarised):** Opens by praising the idea, suggests survey tools and question wording, and mentions sample size near the end.

**With these settings (summarised):**
> [Certain] 40 LinkedIn contacts is a convenience sample. It can't support a claim about "most small businesses", because your contacts are not representative of the wider population.
>
> I disagree because the conclusion goes beyond what the data can show.
> Here's what I would do instead: frame it as an exploratory pilot ("among 40 respondents in my network...") or use a sampled panel.
> The risk in your approach is: a reviewer dismisses the whole paper over one overstated claim.
>
> Ethics note: respondents should know how their answers will be used and whether they'll be identifiable.

---

## How to set it up in claude.ai

Claude's settings menus change from time to time. These steps match Anthropic's help page as of December 2026.

1. Sign in at [claude.ai](https://claude.ai).
2. Click your initials in the lower left corner and choose **Settings**.
3. Open **Your Claude** (called **Account** or **Profile** in older layouts).
4. Paste the text above into **Instructions** (older layouts call this "Instructions for Claude" or "personal preferences").
5. Save. The instructions apply to all your conversations.

**Only want it for one piece of work?** Paste it into a Project's instructions instead. Project instructions apply only to chats inside that project.

Source: Anthropic, [Understanding Claude's personalization features](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features) (official help page, high reliability for setup steps).

---

## Known limitations (read before relying on it)

- **Confidence labels are self-assessed.** The model labels its own confidence. They are a useful prompt for scepticism, not a calibrated measure. Verify [Certain] claims that matter.
- **Instructions are guidance, not guarantees.** The model can still drift, especially in long conversations. Repeat a rule if it stops following it.
- **"Hold your position" can entrench an error.** If the model's first position was wrong, this rule makes it slower to move. Give it new evidence or point to the flaw, not just pushback.
- **Challenge-first can feel abrasive.** That is the point, but it may not suit everyone, or every task (for example, quick factual lookups).
- **The ethics check is a prompt, not an audit.** It helps name issues. It does not replace human review, domain expertise, or a formal impact assessment.
- **The AI Impact Checklist is my own five-step summary**, inspired by Microsoft's published [Responsible AI Impact Assessment Template](https://blogs.microsoft.com/wp-content/uploads/prod/sites/5/2022/06/Microsoft-RAI-Impact-Assessment-Template.pdf) and [Guide](https://blogs.microsoft.com/wp-content/uploads/prod/sites/5/2022/06/Microsoft-RAI-Impact-Assessment-Guide.pdf). It is not an official Microsoft checklist.

---

## Sources

| Source | What it supports | Reliability |
|---|---|---|
| [Microsoft: Responsible AI principles](https://www.microsoft.com/en-us/ai/responsible-ai) | The six principle names | High (primary source, but a company describing its own values) |
| [Microsoft RAI Impact Assessment Template (2022)](https://blogs.microsoft.com/wp-content/uploads/prod/sites/5/2022/06/Microsoft-RAI-Impact-Assessment-Template.pdf) | Basis for the impact checklist | High (primary), though dated 2022 |
| [Anthropic: personalization features](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features) | Setup steps | High for current UI, but menus change |

---

## Contributing

I would love your input to improve these instructions. Improvements are welcome, especially:

- Evidence on whether these rules actually improve answer quality (test results, before/after examples).
- Versions adapted for other assistants (ChatGPT, Gemini, Copilot) or other ethics frameworks (for example the OECD AI Principles or the EU AI Act risk categories).
- Wording that keeps the rigour but is more inclusive or easier to follow.

To contribute, open an issue describing the change and why, or submit a pull request. Please include an example conversation (with personal details removed) showing the difference it makes.

---

## Acknowledgements

These instructions are not all my own. I adapted them from other sources and from many posts by other users sharing their own AI settings. Thank you to everyone who shared their work openly. If you recognise your wording here, please open an issue so I can credit you properly or change the text.

[Named sources to be added.]

---

## Changelog

- **v1.1 (December 2026):** Numbered all rules 1 to 11. Rule 2 now allows brief, honest agreement plus a counterargument instead of forced disagreement. Confidence labels apply to key claims only. Sources rule asks the model to say when it couldn't open the original. Position changes must name the new evidence or flaw. Ethics check is scaled to the stakes. Added an illustrative example and this changelog.
- **v1.0 (December 2026):** First public version.

---

## AI disclosure

This page, and the instructions it shares, were drafted with help from Claude (Anthropic). I reviewed, edited and take responsibility for the final content. The working paper this accompanies discloses its own use of AI separately.

---

## Reuse

Feel free to copy, use and adapt my parts of these instructions. Parts adapted from other people's posts remain theirs.
