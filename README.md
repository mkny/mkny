# Hi, I'm mkny 👋

**Software engineer focused on applied AI**

I’m interested in how AI can help engineers make sense of messy bug reports. When does a model have enough evidence to suggest a label, and when should it ask a follow-up question?

```text
$ run experiment
  01  Define the problem
  02  Gather relevant context
  03  Generate a model response
  04  Evaluate the result
  05  Revise and repeat ↺
```

## How I think about AI

- **Context matters.** Give the model the evidence it needs and a way to cite it.
- **Tools need limits.** Validate arguments, restrict permissions and handle failed calls explicitly.
- **Failures make good tests.** Save tricky cases and measure how often the next version gets them right.

<details>
<summary><strong>How would you design an AI bug triage assistant?</strong></summary>

Imagine an issue titled “Export hangs after the latest update.” Would you label it a regression?

1. **Retrieve evidence.** Read the full issue and find similar resolved reports for the same component and version.
2. **Suggest a label.** Ask the model to cite evidence for its classification. If the previous version is unknown, ask which version last worked.
3. **Route for review.** Set a confidence threshold using labelled examples. Below it, leave the issue unclassified. Otherwise, show a maintainer the proposed label and evidence for approval.
4. **Test the trade-off.** On a separate set of labelled issues, measure both the share of suggestions that are correct and the share of issues that receive a suggestion.

</details>

**[Explore my repositories →](https://github.com/mkny?tab=repositories)**

<details>
<summary>Weekly coding activity · WakaTime</summary>

![Weekly coding time by programming language](./images/wakatime_weekly_language_stats.svg)

![Weekly coding time by project](./images/wakatime_weekly_project_stats.svg)

</details>
