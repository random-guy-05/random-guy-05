# Arnav Mana

I work on clinical machine learning and computational biology. I’m especially interested in what happens when a model trained at one hospital sees patients at another.

In our [sleep EEG study](https://github.com/random-guy-05/sleep-eeg-interface-search), we gave a language model the names and categories of 539 features and asked it to pick four. We then tested how well those four features worked across three hospitals and whether showing the model performance scores helped it choose better.

[Code examples](#code-examples) · [OpenReview](https://openreview.net/profile?id=~Arnav_Mana1) · [Research papers](#research-papers) · [Software](#software)

## Code examples

- **Python** · In the sleep EEG study, both the participants and the feature selection runs can vary. The [bootstrap implementation](https://github.com/random-guy-05/sleep-eeg-interface-search/blob/main/agentic_search/ieee_access_revision/scripts/joint_uncertainty.py#L30) accounts for both. The [tests](https://github.com/random-guy-05/sleep-eeg-interface-search/blob/main/agentic_search/ieee_access_revision/tests/test_joint_uncertainty.py) show why paired runs need to stay together.
- **R** · Two gene panels can contain the same genes in a different order. The [H5AD inspection script](https://github.com/random-guy-05/vec-toolkit/blob/main/guides/r-data-tour/scripts/inspect_h5ad.R) checks both membership and order. The [R walkthrough](https://github.com/random-guy-05/vec-toolkit/tree/main/guides/r-data-tour) covers setup and interpretation.

## Research projects

- **[Sleep EEG](https://github.com/random-guy-05/sleep-eeg-interface-search)** — [Verify the paper downloads](https://github.com/random-guy-05/sleep-eeg-interface-search#verify-the-paper-downloads) or [check the reported results](https://github.com/random-guy-05/sleep-eeg-interface-search#check-the-released-results).
- **[Unfinished](https://github.com/random-guy-05/unfinished)** — [Browse 2,951 grant reviews](https://random-guy-05.github.io/unfinished/#grants) or see [which cells express NLRP3 in human heart tissue](https://random-guy-05.github.io/unfinished/#summary).
- **[VEC Toolkit](https://github.com/random-guy-05/vec-toolkit)** — Check predictions, compare scores and explore single-cell methods with synthetic data from the [Open Methods Kit](https://github.com/random-guy-05/vec-toolkit/tree/main/methods-kit).

## Research papers

### NeurIPS 2026 workshops

- **Ten Queries Beat Five Hundred: Closed-Loop Agentic Search for Transportable Sleep-EEG Interfaces.** First author, AgenticLS (spotlight). [Paper](https://openreview.net/forum?id=TnaOCF6hL3) · [Code](https://github.com/random-guy-05/sleep-eeg-interface-search/tree/main/agentic_search)
- **When Probe Rankings Don't Transfer: The Probe Selection Tax in Sleep-EEG Foundation Models.** First author, FMTS.
- **Tools, Not Talk: The Knowledge Ceiling of Biology Agents.** Coauthor, AgenticLS. [Paper](https://openreview.net/forum?id=OYOqHhQog0) · [Code](https://github.com/i-habib/tools-not-talk)

### Under review

- **Language-Model Feature Selection for a Sleep-EEG Foundation Model: A Multihospital Comparison.** First author, TMLR. [Paper](https://openreview.net/forum?id=fXZK2tPTNd) · [Code](https://github.com/random-guy-05/sleep-eeg-interface-search)

## Software

- [96well](https://github.com/random-guy-05/lab-inventory) manages freezer maps, lab notebooks and equipment bookings. [Try the demo](https://96well.xyz/?demo=1).
- [ImageStudio Alignment](https://github.com/random-guy-05/image-studio-alignment) matches outlines to a grid of dots and reports missed targets.
- [LocalLink](https://github.com/random-guy-05/LocalLink) streams video, audio and input between Macs over Tailscale.
- [Oh My OpenAI](https://github.com/random-guy-05/oh-my-openai) is an independent macOS launcher for running Codex alongside a separate desktop installation.
