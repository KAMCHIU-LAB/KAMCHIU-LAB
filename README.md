# KAMCHIU

**English** · [简体中文](README.zh-CN.md)

**Machine Learning Engineer, Ads Bidding** · 3 years of experience

Conversion response modeling and bid optimization under budget and cost-per-acquisition (CPA) constraints. Work spans auction replay, online experiments, and model deployment.

Master’s in Electronic Engineering, Hong Kong University of Science and Technology · Bachelor’s in Electronic Information Science and Technology, Sun Yat-sen University

**Projects**　[TrajectoryLab](https://github.com/KAMCHIU-LAB/trajectory-lab) · [Obsidian AI Workflow](https://github.com/KAMCHIU-LAB/obsidian-ai-workflow/blob/main/README.en.md) · [Equity Index Research](https://github.com/KAMCHIU-LAB/equity-index-research/blob/main/README.en.md) · [Equity Market Monitor](https://github.com/KAMCHIU-LAB/equity-market-monitor)

## Featured research

**[TrajectoryLab](https://github.com/KAMCHIU-LAB/trajectory-lab)** studies what happens to bidding decisions when conversion estimates drift or feedback arrives late. In a fixed-opponent simulation with conversion probabilities overestimated by 50%, three frozen response models were evaluated across 24 new markets against a frozen feedback baseline. Conversions rose 8.4% and the frequency of CPA violations fell 24.8 percentage points. [Results and limitations](https://github.com/KAMCHIU-LAB/trajectory-lab#evidence-so-far) · [CPU replay guide](https://github.com/KAMCHIU-LAB/trajectory-lab/blob/main/docs/reproduce.md)

<a id="按主题浏览"></a>

## Explore by topic

| Area | Work | Start here |
| --- | --- | --- |
| [Ads bidding](topics/ad-bidding/README.en.md) | Response estimation, delayed feedback and budget or CPA control in reproducible auction simulations. | [TrajectoryLab](https://github.com/KAMCHIU-LAB/trajectory-lab) · [Research notes](topics/industry-insights/README.en.md#ads-technology-and-research) |
| [AI workflows and delivery](topics/solo-business/README.en.md) | Turn source material into reviewable deliverables. Inspect a published case study or run the note-review workflow on a sample vault. | [Editorial case study](topics/solo-business/README.en.md#research-and-editorial-workspace) · [Obsidian review demo](https://github.com/KAMCHIU-LAB/obsidian-ai-workflow/blob/main/README.en.md) |
| [Investment research and market monitoring](topics/investment/README.en.md) | Compare equity indexes, examine S&P 500 risk signals, and check individual securities across three markets. | [Equity index research](https://github.com/KAMCHIU-LAB/equity-index-research/blob/main/README.en.md) · [Equity Market Monitor](https://github.com/KAMCHIU-LAB/equity-market-monitor) |

### Tools and reading

[Developer tools](topics/tools/README.en.md) · [Local model router](https://github.com/KAMCHIU-LAB/omx-claude-router/blob/main/README.en.md) · [Industry reading notes](topics/industry-insights/README.en.md)

## Profile architecture

```mermaid
flowchart LR
    Visitor["GitHub visitor"] --> Profile["English or Chinese profile"]
    Profile --> Topics["Topic guides and public case studies"]
    Profile --> Repos["Featured public repositories"]
    Topics --> Repos
    Topics --> Toolkit["Workflow toolkit"]
    Repos --> Evidence["Project methods, reproduction steps and results"]
    Toolkit --> Example["Filled example and reusable template"]
```

GitHub renders the two Markdown profile pages. Their relative links lead to the bilingual topic guides and toolkit. Each linked public repository owns its dependencies, run commands, and artifacts. The profile only needs GitHub Markdown to render, and the toolkit uses public sources and fictional examples. [Topic guide](topics/tools/README.en.md) · [Workflow toolkit](toolkit/README.en.md)

<a id="技术与交流"></a>

## Technical background and contact

Python · PyTorch · SQL · RTB / oCPX · constrained optimization · simulation and experimental design

The public research uses public sources and independent implementations. Each project documents its methods and evaluation scope. Questions about bidding models, evaluation, or reproduction are welcome in [TrajectoryLab Issues](https://github.com/KAMCHIU-LAB/trajectory-lab/issues).
