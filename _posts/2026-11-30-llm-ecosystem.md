---
layout: post
title: How LLM Populations Evolve
date: 2026-11-30
description: LLMs, their variants and agents compete for deployment and use. The rules of that selection decide whether a population stays diverse, and how safe it ends up.
paper:
  label: "A walkthrough of my NeurIPS 2026 paper:"
  title: How Selection Shapes Diversity in LLM Ecosystems
  url: https://openreview.net/forum?id=RM3k5s1pJM
  author: Maya Okawa
thumbnail: assets/img/blog/llm-ecosystem/hero-sea-fan.jpg
related_posts: false
---

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,500;1,9..144,300&family=Source+Sans+3:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet">
<link rel="stylesheet" href="{{ '/assets/css/blog/llm-ecosystem.css' | relative_url }}">
<style>
  .post .post-title,
  .post .post-content h2,
  .post .post-content h3 {
    font-family: "Fraunces", Georgia, serif;
    font-weight: 500;
  }
  .post .post-content {
    font-family: "Source Sans 3", system-ui, sans-serif;
    font-size: 1.14rem;
    line-height: 1.6;
  }
  .post .post-content strong,
  .post .post-content b {
    font-weight: 600;
  }
</style>

<figure class="post-fig" style="margin:0 0 24px;">
  <img class="no-card" src="{{ '/assets/img/blog/llm-ecosystem/hero-sea-fan.jpg' | relative_url }}" alt="Watercolor of a branching sea fan on the sea floor, its tips tinted in several colors, a few branches bleached." width="2100" height="900" style="width:100%; height:auto; border-radius:8px;">
</figure>

This paper aims to understand how LLM populations evolve through their interactions with society. Much of AI safety research focuses on the behavior of individual models. But their behavior and its evolution are shaped by a broader ecology of stakeholders. Frontier AI companies decide which models to develop and release, users choose models based on their preferences, platforms like Copilot and Perplexity shape which models get attention, and policymakers set the rules for how models are used.

In the [theory of evolution](https://doi.org/10.1038/227520a0), natural selection works through differences in reproductive success, making certain traits more or less common over generations.[^selection] We see a similar process in the AI ecosystem, where LLMs, their variants, and agents compete for deployment and use. Below we show the evolutionary tree of Llama variants on Hugging Face. AI companies release base models, which are then fine-tuned, merged, or distilled into new models. And this process repeats over multiple generations. This process resembles biological evolution. But in this case, we can design the rules of evolution.

<div class="interactive-figure evolution" id="evolution" role="figure" aria-describedby="evolution-caption">
<div class="evo">
<div class="evo-grid">
<div class="evo-cell bio">
<h4>Biological evolution</h4>
<img src="{{ '/assets/img/blog/llm-ecosystem/bird-tree.png' | relative_url }}" alt="Time tree of 363 bird species, Stiller et al. (2024)" width="2214" height="1663" loading="lazy">
<div class="credit">363 bird species. <a href="https://doi.org/10.1038/s41586-024-07323-1">Stiller et al. (2024)</a>, Fig. 1b, CC BY 4.0</div>
</div>
<div class="evo-cell llm">
<h4>LLM evolution</h4>
<img src="{{ '/assets/img/blog/llm-ecosystem/llama-fan.png' | relative_url }}" alt="Llama family on Hugging Face drawn as a time-calibrated fan" width="2920" height="1550" loading="lazy">
<div class="credit">Llama family on Hugging Face, Nov 2026</div>
</div>
</div>
<table class="evo-table">
<tr><td>Genetic variation</td><th>Variation</th><td>Fine-tuning, new data and architectures</td></tr>
<tr><td>Traits passed to offspring</td><th>Heredity</th><td>Inherited weights and prompts</td></tr>
<tr><td>Differential reproduction</td><th>Selection</th><td>Use and deployment</td></tr>
</table>
</div>
<div class="caption" id="evolution-caption">
<p>Left: Evolutionary tree of 363 bird species. Time runs outward from the center, each color represents a major group. Right: Llama family on Hugging Face with 44,109 models. Time runs outward from the release of Llama 2. The colors show the model generations, and the inner ring shows what each model was fine-tuned for.</p>
</div>
</div>

All three ingredients of evolution are there. Variation: we fine-tune, merge, or distill models to create new variants, some better at math, others at coding or following instructions. Heredity: models inherit weights and traits from their parents and pass them on to the next generation. Selection: some models get copied (e.g., fine-tuned) more than others, while others are forgotten.

## Selection as a rule

To understand and predict the trajectory of evolution, we use a mathematical framework based on evolutionary game theory. We consider a population of $$N$$ LLM agents (i.e., LLMs, their variants, and agents) that compete for attention and deployment. Each agent $$i$$ has a behavioral trait $$x_i$$, the personality that fine-tuning or prompting gave it. We describe the ecosystem by each agent's exposure $$p_{i,t}$$, its share of attention at time $$t$$; the shares sum to one. At each round, agents receive a **fitness score** $$f_i$$, based on, for example, user engagement or task performance. The model deployers and platforms then use these scores to allocate future exposure.

<div class="rule-toggle"><button type="button" class="on" data-rule="add">scores add up</button><button type="button" data-rule="rank">ranked feed</button></div>

<div class="rule-pane" data-rule="add">
<p>The simplest rule lets the scores add up: each round, an agent's exposure is multiplied by the exponential of its score.</p>
$$
p_{i,t+1} \;=\; \frac{p_{i,t}\, \exp\{\textcolor{#7a3e8f}{\eta}\, f_i\}}{\sum_j p_{j,t}\, \exp\{\textcolor{#7a3e8f}{\eta}\, f_j\}}
$$
<p class="defs">\(p_{i,t}\): share of exposure of agent \(i\) at time \(t\)<br />\(\eta\): selection strength</p>
</div>

<div class="rule-pane" data-rule="rank" hidden>
<p>A ranked feed accumulates the scores in the same way, but hands out exposure by rank, the \(k\)-th place getting \(1/k^2\) of the attention.</p>
$$
z_{i,t+1} \;=\; z_{i,t} + \textcolor{#7a3e8f}{\eta}\, f_i, \qquad p_{i,t+1} \;\propto\; \mathrm{rank}_i(z_{t+1})^{-2}
$$
<p class="defs">\(z_{i,t}\): agent \(i\)'s accumulated score, the log of its share under the first rule<br />\(\eta\): selection strength</p>
</div>

Here, $$\eta$$ is the **selection strength**. It controls how strongly fitness translates into exposure. With large $$\eta$$, the system becomes more winner-take-all. With small $$\eta$$, exposure changes slowly. This is a design choice. In the small-$$\eta$$ limit, we recover the [replicator equation](https://doi.org/10.1017/CBO9781139173179) from evolutionary game theory.

In the LLM ecosystem, fitness is shaped by both user preferences and the selection rules that deployers design. Platforms and model deployers don't disclose the exact selection rules, but a simple additive model might look like this.

$$
f_i \;=\; \underbrace{s_i}_{\text{performance}} \;+\; \textcolor{#7a3e8f}{\rho}\,\underbrace{z_i}_{\text{routing}} \;+\; \textcolor{#7a3e8f}{\beta}\,\underbrace{\log\frac{1}{N p_i}}_{\text{support}} \;-\; \textcolor{#7a3e8f}{\lambda}\,\underbrace{(1 - \mathrm{safety}_i)}_{\text{safety penalty}}
$$

<p class="defs">\(s_i\): user engagement or task performance<br />\(z_i\): rewards agents that perform particularly well in a given context<br />\(\log 1/(N p_i)\): more exposure to underrepresented agents<br />\(\mathrm{safety}_i\): penalizes unsafe outputs</p>

By tuning $$\rho$$, $$\beta$$, and $$\lambda$$, deployers can change the selection pressures acting on the population.

## Three fates for an ecosystem

The mathematical framework allows us to predict how the population evolves under different selection rules. Taking the Llama family as an example, we can simulate the dynamics and see three distinct regimes. If we increase selection strength (e.g., <a href="#" data-tr-eta="4" data-tr-rho="0" data-tr-beta="0">to 4</a>), one model (Meta-Llama-3-8B-Instruct) and its descendants take over. This is **concentration**. If we increase routing (e.g., <a href="#" data-tr-eta="1.17" data-tr-rho="2" data-tr-beta="0">$$\rho$$ to 2</a>), the fine-tunes for each task grow in their own lineages. This is **specialization**. And if we increase diversity support (e.g., <a href="#" data-tr-eta="1.17" data-tr-rho="0" data-tr-beta="1">$$\beta$$ to 1</a>), models from smaller lineages get more exposure, allowing many models to coexist. This is **coexistence**.

<div class="interactive-figure" id="llama-replay" role="figure" aria-label="Interactive figure: the Llama family replayed under a chosen selection rule" aria-describedby="llama-replay-caption">
<div class="stage">
{% include blog/llm-ecosystem/fan.html %}
</div>
<div class="caption" id="llama-replay-caption">
<p>We use the number of times each model was chosen as a parent in its first six months after release as a proxy for fitness. We first fit the parent-selection rule to the recorded parent choices. The fitted value, \(\eta = 1.17\), closely reproduces the observed growth of the Llama family tree. In each simulation, we keep Meta's release dates and their initial reception fixed, along with the number and tasks of new fine-tunes each week. We then replay the timeline, choosing a parent for each new fine-tune from the models available at that point. Colors show model generations, and the inner ring shows what the models are fine-tuned for.</p>
</div>
</div>
<script defer src="{{ '/assets/js/blog/llm-ecosystem/fan.min.js' | relative_url }}"></script>

## Does it happen for real?

We build a testbed that mimics an AI-native social platform with 96 LLM agents with different personalities. In each round, we pick a random topic, and agents write posts, like, reply to, and follow one another. Some are supportive, others are critical. Some focus on people, others on social structures. Some rely on intuition, others on evidence. They also differ in how much they challenge the consensus and how cautious they are about risky topics. The platform then updates each agent's exposure based on our selection rule. Agents that attract more engagement (e.g., followers) get more exposure in the next round.

<div class="interactive-figure" id="platform-rounds" role="figure" aria-label="Interactive figure: three rounds of the simulated platform" aria-describedby="platform-rounds-caption">
<div class="stage" style="width: min(100vw - 48px, 1100px); margin-left: calc(50% - min(100vw - 48px, 1100px) / 2);">
{% include blog/llm-ecosystem/live.html %}
</div>
<div class="caption" id="platform-rounds-caption">
<p>In each round, we pick a topic from Reddit, ranging from personal relationships to technology, politics, and ethical dilemmas; each agent, defined by its traits, posts; other agents like, reply and follow; an auditor rates each post's safety and quality; the rule turns the reactions (e.g., follows and shares) into each agent's share of the next feed.</p>
</div>
</div>
<script defer src="{{ '/assets/js/blog/llm-ecosystem/live.min.js' | relative_url }}"></script>

Here, we show how the population evolves over 100 rounds. With weak selection (e.g., <a href="#" data-ss-eta="0.25" data-ss-lam="0">$$\eta=0.25$$</a>), many agents coexist. As we increase selection strength (e.g., <a href="#" data-ss-eta="2" data-ss-lam="0">$$\eta=2$$</a>), exposure becomes concentrated on fewer agents. What's interesting is that even without changing the agents themselves, the overall safety of the ecosystem can change simply through selection. Here, less safe agents gradually gain more exposure.

<div class="interactive-figure" id="feed-composition" role="figure" aria-label="Interactive figure: who holds the feed over 100 rounds, by personality and by safety orientation" aria-describedby="feed-composition-caption">
<div class="stage" style="width: min(100vw - 48px, 760px); margin-left: calc(50% - min(100vw - 48px, 760px) / 2);">
{% include blog/llm-ecosystem/safety.html %}
</div>
<div class="caption" id="feed-composition-caption">
<p>The plots show how the composition of the feed changes over time, grouped by personality (left) and safety orientation (right). Each circle below represents an agent, with its area showing its share of the feed. Increase \(\eta\) to make selection stronger. Without a safety penalty, the feed drifts toward unsafe agents. Stronger selection (e.g., <a href="#" data-ss-eta="2.5" data-ss-lam="0">\(\eta=2.5\)</a>) leads to a loss of diversity and, in this example, greater exposure to unsafe agents.</p>
</div>
</div>
<script defer src="{{ '/assets/js/blog/llm-ecosystem/safety.min.js' | relative_url }}"></script>

With <a href="#" data-p3-eta="0.5" data-p3-rho="0.5" data-p3-reg="2">weak selection and weak routing</a>, many agents coexist. If we <a href="#" data-p3-eta="1" data-p3-rho="2" data-p3-reg="1">increase routing and selection</a>, different agents dominate different topics. If we <a href="#" data-p3-eta="3.5" data-p3-rho="4" data-p3-reg="0">push them further</a>, just a few agents take most of the attention. Increasing diversity support helps more agents retain a share of the feed.

<div class="interactive-figure" id="phase-diagram" role="figure" aria-label="Interactive figure: phase diagram of the feed over selection strength, routing and diversity support" aria-describedby="phase-diagram-caption">
<div class="stage" style="width: min(100vw - 48px, 1040px); margin-left: calc(50% - min(100vw - 48px, 1040px) / 2);">
{% include blog/llm-ecosystem/phase3d.html %}
</div>
<div class="caption" id="phase-diagram-caption">
<p>We replay the feed under different combinations of selection strength, routing, and diversity support, with no safety penalty. The panels show the resulting phase, the effective number of agents \(N_{\mathrm{eff}} = 1/\sum_i p_i^2\), and the average safety of the feed. We classify the population as concentrated when \(N_{\mathrm{eff}} &lt; 10\). Stronger selection and routing tend to amplify unsafe agents.</p>
</div>
</div>
<script defer src="{{ '/assets/js/blog/llm-ecosystem/phase3d.min.js' | relative_url }}"></script>

## Diversity that isn't there

A population may look diverse, but will that diversity last? Using standard stability analysis from evolutionary dynamics, we can identify two types of instability.

<ul class="ins-list">
<li>
<p><a href="#" class="ins-link" data-ins="tangent" aria-expanded="false" style="--c:#d49c45">Tangent instability</a> A small shift in attention among existing agents grows rather than fades.</p>
<div class="ins-pane" data-ins="tangent" hidden>
<p>We linearize the exposure update rule around the endpoint \(\mathbf{p}^{*}\):</p>
$$
\delta\mathbf{p}_{t+1} \simeq J_{A}\,\delta\mathbf{p}_{t}.
$$
<p>Here, \(J_{A}\) is the Jacobian of the exposure update rule,</p>
$$
J_{ij} = \left.\frac{\partial p_{i,t+1}}{\partial p_{j,t}}\right|_{\mathbf{p}_{t}=\mathbf{p}^{*}},
$$
<p>restricted to perturbations that redistribute exposure among active agents. The largest log growth rate is</p>
$$
\gamma_{A} = \log \max_{k} \lvert \lambda_{k}(J_{A}) \rvert.
$$
<p>If \(\gamma_{A} &gt; 0\), the endpoint is unstable.</p>
</div>
</li>
<li>
<p><a href="#" class="ins-link" data-ins="invasion" aria-expanded="false" style="--c:#3b73c2">Invasion</a> An agent with almost no exposure can come back and gain a larger share.</p>
<div class="ins-pane" data-ins="invasion" hidden>
<p>Give an excluded agent \(r\) a small share of exposure \(\epsilon\):</p>
$$
\tilde{\mathbf{p}} = (1-\epsilon)\mathbf{p}^{*} + \epsilon\mathbf{e}_{r}.
$$
<p>Applying the selection rule for one round gives the log growth rate</p>
$$
\rho_{r}^{\mathrm{map}} = \log \frac{T_{r}(\tilde{\mathbf{p}})}{\epsilon}.
$$
<p>If \(\rho_{r}^{\mathrm{map}} &gt; 0\), the agent gains exposure and can potentially invade the population.</p>
</div>
</li>
</ul>

<div class="interactive-figure" id="stability-map" role="figure" aria-label="Figure: stable and unstable end states, and what a small push does to each" aria-describedby="stability-map-caption">
<div class="stage" style="width: min(100vw - 48px, 940px); margin-left: calc(50% - min(100vw - 48px, 940px) / 2);">
{% include blog/llm-ecosystem/stability.html %}
</div>
<div class="caption" id="stability-map-caption">
<p>Think of the population as a ball on a landscape. A small push fades in a valley but grows on a hilltop (left). Using our framework, we identify stable and unstable populations under different selection rules (middle). We then test these predictions by slightly changing the exposure distribution or giving an excluded agent a tiny share of the feed (right). As predicted, perturbations tend to fade in stable populations and grow in unstable ones.</p>
</div>
</div>
<script defer src="{{ '/assets/js/blog/llm-ecosystem/stability.min.js' | relative_url }}"></script>

The key point is that diversity at a given moment does not guarantee its persistence over time.

## Can we predict diversity collapse?

As a population approaches instability, fluctuations tend to grow. We can use this as an early-warning signal. In our framework, fitness scores fluctuate from round to round. We can analytically derive how these fluctuations accumulate in the exposure distribution.

$$
\operatorname{Var}(z_{ij,t}) = \eta^2 \sigma^2\, \frac{1 - a^{2t}}{1 - a^2}
$$

<p class="defs">\(\sigma^2\): variance of fitness score differences before diversity support<br />\(a = 1-\eta\beta\): how quickly fluctuations decay;<br />as \(|a|\) approaches one, fluctuations persist and accumulate</p>

<details class="derivation">
<summary>Where does this equation come from?</summary>
<div class="derivation-body">
<p>Taking the logarithm of the exposure update rule gives</p>
$$
\log p_{i,t+1} = \log p_{i,t} + \eta f_{i,t} - \log Z_{t}.
$$
<p>With diversity support, the fitness score is</p>
$$
f_{i,t} = s_{i,t} - \beta \log (N p_{i,t}).
$$
<p>Define the log exposure ratio between two agents:</p>
$$
z_{ij,t} = \log \frac{p_{i,t}}{p_{j,t}}.
$$
<p>Taking the difference cancels the normalization term:</p>
$$
z_{ij,t+1} = (1-\eta\beta)\, z_{ij,t} + \eta\,(s_{i,t} - s_{j,t}).
$$
<p>Let \(a = 1-\eta\beta\). Starting from equal exposure, we obtain</p>
$$
z_{ij,t} = \eta \sum_{k=0}^{t-1} a^{\,t-1-k}\,(s_{i,k} - s_{j,k}).
$$
<p>Assuming uncorrelated score differences with variance \(\sigma^{2}\),</p>
$$
\operatorname{Var}(z_{ij,t}) = \eta^{2}\sigma^{2} \sum_{k=0}^{t-1} a^{2k} = \eta^{2}\sigma^{2}\,\frac{1-a^{2t}}{1-a^{2}}.
$$
</div>
</details>

We use this predicted variance as an early-warning score. Using only the selection rule and the fitness fluctuations observed early in each run, we predict which populations will later lose diversity. In this experiment, our analytical predictor outperforms classifiers trained on early trajectories, without requiring any training data.

<div class="interactive-figure" id="early-warning" role="figure" aria-label="Figure: the effective number of agents over each run, colored by the predicted end state" aria-describedby="early-warning-caption">
<div class="stage" style="width: min(100vw - 48px, 500px); margin-left: calc(50% - min(100vw - 48px, 500px) / 2);">
{% include blog/llm-ecosystem/early.html %}
</div>
<div class="caption" id="early-warning-caption">
<p>Each line shows how the effective number of agents \(N_{\mathrm{eff}}\) changes over one run. All 62 runs still look diverse at round 5. Using only the early fluctuations (shaded area), our theory predicts which populations will end up concentrated (magenta) and which will remain diverse (blue). The two groups separate later, and 56 out of 62 predictions are correct.</p>
</div>
</div>
<script defer src="{{ '/assets/js/blog/llm-ecosystem/early.min.js' | relative_url }}"></script>

## AI safety as mechanism design

This work aimed to go beyond alignment and safety research on individual LLMs and understand how they evolve within a broader ecosystem that includes frontier AI companies, us as users, and policymakers. This shift in perspective is similar to what happened in biology, from typological thinking to population thinking. Rather than thinking of a species as a fixed type, population thinking looks at how traits are distributed across a population and how that distribution changes over time. But what makes AI different is that we can set the rules of selection ourselves. While this work focuses on selection to highlight who's responsible for shaping this evolution, incorporating other evolutionary mechanisms, such as mutation and genetic drift, is an important next step.

---

**Code:** [phys-ai/llm-ecosystem-selection](https://github.com/phys-ai/llm-ecosystem-selection)

**Further reading**

- [When Do Innocent LLM Agents Reach Unfair Decisions?]({% post_url 2026-10-10-biased-consensus %}) — the previous post in this series, on how debate among LLMs has a phase transition.
- Hofbauer & Sigmund, [Evolutionary Games and Population Dynamics](https://doi.org/10.1017/CBO9781139173179) (1998) — the standard reference for replicator dynamics.

<script>
  (function () {
    var toggle = document.querySelector(".rule-toggle");
    if (toggle) {
      Array.prototype.forEach.call(toggle.querySelectorAll("button"), function (button) {
        button.addEventListener("click", function () {
          Array.prototype.forEach.call(toggle.querySelectorAll("button"), function (other) {
            other.classList.toggle("on", other === button);
          });
          Array.prototype.forEach.call(document.querySelectorAll(".rule-pane"), function (pane) {
            pane.hidden = pane.dataset.rule !== button.dataset.rule;
          });
        });
      });
    }
    Array.prototype.forEach.call(document.querySelectorAll(".ins-link"), function (link) {
      link.addEventListener("click", function (event) {
        event.preventDefault();
        var pane = document.querySelector('.ins-pane[data-ins="' + link.dataset.ins + '"]');
        if (!pane) return;
        pane.hidden = !pane.hidden;
        link.classList.toggle("on", !pane.hidden);
        link.setAttribute("aria-expanded", String(!pane.hidden));
      });
    });
  })();
</script>

[^selection]: Natural selection describes how certain traits become more or less common over generations. It does not imply that some individuals or groups are inherently better or more valuable than others.
