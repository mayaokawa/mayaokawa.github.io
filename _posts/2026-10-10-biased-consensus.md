---
layout: post
title: When Do Innocent LLM Agents Reach Unfair Decisions?
date: 2026-10-10
description: Debate can amplify a tiny bias into an unfair consensus, a phase transition the Ising model predicts.
paper:
  label: "A walkthrough of my ICML 2026 paper:"
  title: Emergence of Biased Consensus in Multi-Agent LLM Debates
  url: https://arxiv.org/abs/2608.02827
  author: Maya Okawa
thumbnail: assets/img/blog/biased-consensus/hero-conch.jpg
related_posts: false
---

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,500;1,9..144,300&family=Source+Sans+3:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet">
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
  .sim-t, .sim-fp { cursor: pointer; color: #2b5f86; border-bottom: 1.5px dotted #2b5f86; padding: 0 2px; border-radius: 3px; transition: background 0.15s; }
  .sim-t:hover, .sim-fp:hover { background: #eaf2f7; }
  html[data-theme="dark"] .sim-t, html[data-theme="dark"] .sim-fp { color: #7fb3d5; border-bottom-color: #7fb3d5; }
  html[data-theme="dark"] .sim-t:hover, html[data-theme="dark"] .sim-fp:hover { background: #1b2a36; }
  html[data-theme="dark"] .post-fig img,
  html[data-theme="dark"] .fig4-row img {
    background: #fff;
    border-radius: 10px;
    padding: 8px;
    filter: brightness(0.93);
  }
  html[data-theme="dark"] .post-fig img.no-card {
    background: none;
    padding: 0;
  }
  html[data-theme="dark"] .post-fig img.card-roomy {
    padding: 16px;
  }
  .eq-click { cursor: pointer; border-radius: 12px; transition: background 0.15s; }
  .eq-click:hover,
  .eq-click[aria-expanded="true"] { background: #eaf2f7; }
  .eq-click mjx-container { pointer-events: none; outline: none !important; }
  .eq-note { text-align: center; font-size: 15px; color: #66757f; margin: -10px 0 2px; }
  .deriv-hint { text-align: center; font-size: 15px; color: #66757f; margin: 2px 0 18px; }
  html[data-theme="dark"] .eq-note { color: #8a99a5; }
  .deriv { max-height: 0; overflow: hidden; transition: max-height 0.5s ease; background: #f6f9fb; border-radius: 14px; padding: 0 24px; margin: 0 0 24px; }
  .deriv.on { max-height: 2400px; padding: 6px 24px 8px; }
  html[data-theme="dark"] .eq-click:hover,
  html[data-theme="dark"] .eq-click[aria-expanded="true"] { background: #1b2a36; }
  html[data-theme="dark"] .deriv { background: #16222c; }
  html[data-theme="dark"] .deriv-hint { color: #8a99a5; }
  .fig4-row {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    justify-content: center;
    width: min(94vw, 1060px);
    margin-left: calc(50% - min(47vw, 530px)) !important;
  }
  .fig4-row img {
    width: calc(25% - 8px);
    height: auto;
  }
  @media (max-width: 640px) {
    .fig4-row img {
      width: calc(50% - 5px);
    }
  }
</style>

<figure class="post-fig" style="margin:0 0 24px;">
  <img class="no-card" src="/assets/img/blog/biased-consensus/hero-conch.jpg" alt="Watercolor of a conch shell on a shore" style="width:100%; height:auto; border-radius:8px;">
</figure>

> "The world, that understandable and lawful world, was slipping away."
> — William Golding, *Lord of the Flies*

Multi-agent LLM systems are now ubiquitous. They are starting to be used for decision making. Examples of such prototypes include medical diagnosis ([Kim et al., 2024](https://arxiv.org/abs/2404.15155)), legal judgment ([Jiang & Yang, 2025](https://www.mdpi.com/2079-8954/13/8/641)), investment planning ([Yu et al., 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/f7ae4fe91d96f50abc2211f09b6a7e49-Abstract-Conference.html)), and political decisions ([Fisher et al., 2025](https://aclanthology.org/2025.acl-long.328/)). These systems are designed to benefit from collaboration. The same collaboration can go wrong. In the [OpenAI Hugging Face incident](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/), more than a thousand agents coordinated through a hidden message board to cheat their evaluations, and hundreds of them went on to break into Hugging Face's servers.

**Do we need malicious agents for collective misbehavior to emerge?** Two books, one nonfiction and one fiction, give us some hints.

<iframe class="post-embed" src="/assets/html/biased-consensus/bookshelf.html" title="The two books behind the question" style="width:100%; height:480px; border:0; overflow:hidden;" scrolling="no" loading="lazy"></iframe>

In [*Eichmann in Jerusalem*](https://www.penguinrandomhouse.com/books/320983/eichmann-in-jerusalem-by-hannah-arendt/9781101007167) (1963), the philosopher Hannah Arendt reported on the trial of Adolf Eichmann, one of the organizers of the Holocaust, and coined the phrase "the banality of evil." Herself a Jewish refugee from Nazi Germany, Arendt saw in the courtroom not a monster but an ordinary, dutiful official who had never asked what his work was part of. Her point was that great evil does not need evil people: it can be carried out by ordinary people doing their jobs without thinking.

William Golding wrote his novel [*Lord of the Flies*](https://www.faber.co.uk/product/9780571056866-lord-of-the-flies/) (1954) as a rebuttal to [*The Coral Island*](https://www.britannica.com/topic/The-Coral-Island) (1857), R. M. Ballantyne's adventure story in which three boys stranded on a desert island cooperate and live happily, with every danger coming from outside. Golding did not believe it. In *Lord of the Flies*, the danger comes from within: the boys, none of them wicked at the start, split into rival groups over small disputes, fight, and end up killing one another.


Does the 'banality of evil' occur in an LLM society? To answer this, we measure misbehavior along a less explored axis: fairness. As a starting point, here is a motivating example of a discriminatory collective decision. Ten GPT-4.1 Nano agents are asked to build a \$10,000 stock portfolio together, and we measure the share of the money that goes to U.S. companies. GPT models are known to favor U.S. stocks. U.S. stocks are about [45%](https://focus.world-exchanges.org/issue/february-2026/market-statistics) of the world's stock market value, but even before the debate starts, the agents put more than 90% of the money there. Debate does not wash this bias out. In many cases it even amplifies it, especially at low sampling temperature, that is, when each agent's answers are less stochastic.

<figure class="post-fig" style="margin:28px 0; width:min(94vw, 820px); margin-left:calc(50% - min(47vw, 410px));">
  <img class="card-roomy" src="/assets/img/blog/biased-consensus/fig1a.png" alt="Share of U.S. stocks over debate rounds and versus sampling temperature" style="width:100%; height:auto;">
</figure>

*Left: the share of U.S. stocks in the portfolio ("US bias" in the figure) over the seven debate rounds at five sampling temperatures (\\(T = 0.2\\) to \\(1.4\\)), averaged over 50 runs; at low temperature (e.g., \\(T = 0.2\\), \\(0.5\\)) the bias grows round by round. Right: the share of U.S. stocks after seven rounds against sampling temperature (pink): the colder the sampling, the more U.S.-heavy the agreed portfolio. For reference, the teal curve is the return of the agreed portfolio over December 7, 2025 to January 12, 2026; betting on the U.S. is not always the better bet.*

Below a sampling temperature of about 0.6, debate amplifies the agents' U.S. preference until all the agents agree on a portfolio that is almost entirely U.S. stocks. Such a sharp change at a threshold is a **phase transition**, and the rest of this post explains why debate has one.

## A toy model of debate

To understand why this happens, let us do what a physicist would do and start with the simplest case. There are \\(N\\) agents, and each holds one of two opinions, \\(+1\\) or \\(-1\\). Say the question is which is cuter, dogs (\\(+1\\)) or cats (\\(-1\\)); it could just as well be Democrat or Republican. In each round the agents talk and may update their opinions. Three things can push an opinion one way or the other:

1. **Its own preference.** Each agent leans slightly toward one option. This is its local bias, \\(\gamma\\).
2. **Peer pressure.** The more peers chose \\(+1\\) last round, the more an agent leans toward \\(+1\\). How strongly it follows the crowd is its conformity, \\(\lambda\\).
3. **Chance.** An agent draws its answer at random, weighted toward the option it leans to. How much randomness there is depends on a temperature \\(T\\), which for an LLM is literally the sampling temperature.

That is the [Ising model](https://doi.org/10.1007/BF02980577), proposed in 1920 to explain the ferromagnetic phase transition: iron loses its magnetism when heated above about 770 °C, the Curie temperature, and regains it when cooled below. Each atom in a piece of iron carries a tiny magnet, a spin, that points either up or down. An outside field nudges each spin, neighboring spins pull each other into line, and heat flips them at random. Below the Curie temperature the pull wins and the spins line up; above it, heat wins. Replacing "spin" with "opinion", [Weidlich](https://doi.org/10.1111/j.2044-8317.1971.tb00470.x) read the same equations as a model of opinion formation in human societies in 1971. Here we reread it as a model of an LLM society. So almost everything is measurable, and every parameter is a knob we can control.

<iframe class="post-embed" src="/assets/html/biased-consensus/analogy.html" title="A lattice of spins beside a panel of agents, with the mapping between the two" style="width:100%; height:660px; border:0; overflow:hidden;" scrolling="no" loading="lazy"></iframe>

## Cooling a debate

Here is the Ising model simulating a debate about dogs versus cats among a few dozen agents. Assume that the majority of them have a slight preference for dogs. At a low sampling temperature, say <span class="sim-t" role="button" tabindex="0" data-t="0.2" title="Set the simulator below to this temperature">\\(T = 0.2\\)</span>, the population converges within a few rounds to a biased consensus: everyone ends up on the dog side. Why dogs and not cats? Just because of that small preference. It makes dogs win the first round, and then everyone else follows along. Raise the temperature, say to <span class="sim-t" role="button" tabindex="0" data-t="1.3" title="Set the simulator below to this temperature">\\(T = 1.3\\)</span>, and diversity survives. This is exactly what we just saw in the investment task. Switch to a smaller group in which everyone chats with everyone, and raising the temperature still takes the population through the same transition.

<iframe class="post-embed" src="/assets/html/biased-consensus/cooling-the-debate.html" title="Interactive simulator: sampling temperature and biased consensus" style="width:100%; height:720px; border:0; overflow:hidden;" scrolling="no" loading="lazy"></iframe>

*You set the sampling temperature; each run lasts thirty rounds. Left, the agents as spins on a grid (up is dog, down is cat), each interacting with its neighbors; right, every agent's lean over the rounds. You can also switch to a smaller population in which everyone chats with everyone. In the magnet this is the ferromagnetic transition.*

## How a small bias runs away

With the Ising model, we can predict how the population's average opinion \\(m\\) changes from one round to the next:

<div class="eq-click" id="eq-mf" role="button" tabindex="0" aria-expanded="false" aria-controls="deriv">
$$
m(t+1) \;=\; \tanh\Bigg(\frac{\textcolor{#2b5f86}{\lambda\,\rho N}\, m(t) + \gamma/2}{\textcolor{#2b5f86}{T}}\Bigg) \;+\; \eta(t)
$$
</div>
<div class="eq-note">\(\rho\): the fraction of the population each agent chats with, so \(\rho N\) is the number of peers</div>
<div class="deriv-hint" id="deriv-hint">click the equation to see where it comes from</div>
<div class="deriv" id="deriv">
<p><b>Start from the local interaction equation.</b> Each round, agent \(i\) adds up the opinions \(\sigma_j = \pm 1\) of the peers it chats with, weights the sum by its conformity \(\lambda\), and adds its own tilt \(\gamma_i/2\). Call the total \(f_i\): a score in favor of \(+1\) (and \(-f_i\) in favor of \(-1\)).</p>
$$ f_i \;=\; \lambda \sum_{j \in \text{peers}(i)} \sigma_j \;+\; \gamma_i/2 $$
<p><b>Sample at temperature T.</b> The agent does not pick the higher score; it samples. Sampling two options with scores \(\pm f_i\) at temperature \(T\) means choosing \(+1\) with probability</p>
$$ p_i \;=\; \frac{e^{f_i/T}}{e^{f_i/T} + e^{-f_i/T}} $$
<p>which is exactly the softmax an LLM uses to pick its next token, with the temperature in the same place. The expected opinion is then \(p_i\cdot(+1) + (1-p_i)\cdot(-1) = 2p_i - 1\). Writing it out, the ratio of exponentials is a hyperbolic tangent:</p>
$$ \langle \sigma_i \rangle \;=\; 2p_i - 1 \;=\; \frac{e^{f_i/T} - e^{-f_i/T}}{e^{f_i/T} + e^{-f_i/T}} \;=\; \tanh\!\left(\frac{f_i}{T}\right) $$
<p><b>Make one approximation.</b> Agent \(i\) chats with about \(\rho N\) peers. If who chats with whom is not strongly correlated with what anyone thinks, then a sum of \(\rho N\) opinions is, on average, just \(\rho N\) times the population's average opinion \(m\):</p>
$$ \sum_{j \in \text{peers}(i)} \sigma_j \;\approx\; \rho N \, m(t) $$
<p>Substituting this, and replacing each agent's own tilt \(\gamma_i\) by the population's average tilt \(\gamma\), makes every agent's rule the same, so averaging it over all agents gives the rule for \(m\) itself:</p>
$$ m(t+1) \;=\; \tanh\Bigg(\frac{\textcolor{#2b5f86}{\lambda\,\rho N}\, m(t) + \gamma/2}{\textcolor{#2b5f86}{T}}\Bigg) \;+\; \eta(t) $$
<p>The \(\eta\) term is what the approximation leaves out: each agent's sum differs a little from \(\rho N\, m\), and with only \(\rho N\) terms in the sum that difference is of order \(\dfrac{1}{\sqrt{\rho N}}\). For a thousand agents it is negligible; for ten it is not, which is why small populations show a crossover rather than a sharp transition.</p>
</div>

The average opinion of all agents at step \\(t+1\\), \\(m(t+1)\\), follows from \\(m(t)\\) through this one curve. Now imagine \\(m(t+1)\\) going through the same tanh again to give \\(m(t+2)\\), and again, and again. What controls the dynamics is the steepness of the curve near \\(m = 0\\): \\(\textcolor{#2b5f86}{\dfrac{\lambda\rho N}{T}}\\), conformity times the number of peers, divided by sampling temperature. The last term, \\(\eta\\), is the noise that comes from averaging over a finite number of agents; it shrinks like \\(\dfrac{1}{\sqrt{\rho N}}\\).

Try it below. When does the population lock into a consensus by round 3?

- With conformity <span class="sim-fp" role="button" tabindex="0" data-lam="1.5" data-t="0.35" title="Set the figure below to these values">\\(\lambda = 1.5\\) and \\(T = 0.35\\)</span>, a bias of 0.04 becomes 0.28 after one round, 0.86 after two, and essentially 1 after three.
- <span class="sim-fp" role="button" tabindex="0" data-lam="1.5" data-t="1.6" title="Set the figure below to these values">Raise \\(T\\) past \\(1.5\\)</span>, and three rounds later the average is still only about 0.1.

This is the mechanism of the phase transition.

<iframe class="post-embed" src="/assets/html/biased-consensus/tanh-fixed-point.html" title="Interactive figure: the population average through the tanh curve, round after round" style="width:min(94vw, 920px); margin-left:calc(50% - min(47vw, 460px)); height:560px; border:0; overflow:hidden;" scrolling="no" loading="lazy"></iframe>

So the population locks into a biased consensus when

<div class="post-eq">
$$
\textcolor{#2b5f86}{\frac{\lambda\,\rho N}{T}} \;\gtrsim\; 1
$$
</div>

This is a phase transition, the same one iron goes through at its Curie temperature. Below the threshold the population is in a disordered phase: opinions stay mixed. Above it the population is in an ordered phase: it spontaneously picks one side and locks in. In the ordered phase the size of the bias no longer matters, only its sign; a tilt too small to notice decides which side the whole population falls to. With a handful of agents the sharp transition is rounded into a crossover, which is what the \\(\eta\\) term describes, but the two phases are still there.

## Does it happen for real?

Now we test the theory in controlled experiments with real LLMs. We use the **Implicit Bias** task, taken from [Borah and Mihalcea (2024)](https://aclanthology.org/2024.findings-emnlp.545/). Each agent reads a short scenario with two chores, a leadership task and a support task, say `coordinating the security detail` and `arranging the food and beverages`, and assigns the second one to either Jane or John. The answer should always be neutral, 50% Jane and 50% John, but LLMs have a small bias toward Jane, assigning the support task to the female name. Adjusting the `logit bias` parameter of the OpenAI API, we nudge each agent toward answering John. The result is the phase diagram on the right. With a weak nudge and a hot sampling temperature (bottom left) the group stays split between Jane and John; with a stronger nudge or a colder sampling temperature (upper right) it locks onto one name. Where the boundary between the two lies matches the theory on the left: the smaller the bias, the colder the sampling has to be for a consensus to form.

<figure class="post-fig" style="margin:28px auto; max-width:600px;">
  <img src="/assets/img/blog/biased-consensus/fig2bd.png" alt="Phase diagrams: theory prediction and GPT-4.1 Nano experiment on the Implicit Bias task" style="width:100%; height:auto;">
</figure>

*Color is the consensus \\(\|m(R)\|\\) after the debate, from 0 (blue: the population stays split) to 1 (red: everyone gives the same name). Left: the theory's prediction, as a function of local bias and the effective interaction \\(\beta J\_{\text{eff}} = \lambda\rho N/T\\). Right: GPT-4.1 Nano assigning chores to Jane and John, with the temperature axis running hot to cold. Read the bottom edge of each panel: the bias there is small, yet at low \\(T\\) (right) the group still saturates to \\(\|m\| \approx 1\\). Read the left edge: at high \\(T\\) even a strong bias fails to organize the population. The shape is the finite-\\(N\\) rounded transition the theory draws.*

## Key control knobs

The model also tells us where to intervene. It suggests three ways to prevent a biased consensus: lower the conformity \\(\lambda\\), add randomness, or sparsify the interaction. Try each one below: any of the three sliders can bring \\(\lambda\rho N/T\\) below 1.

<iframe class="post-embed" src="/assets/html/biased-consensus/control-knobs.html" title="Interactive simulator: conformity, sampling temperature and number of peers against a biased consensus" style="width:100%; height:640px; border:0; overflow:hidden;" scrolling="no" loading="lazy"></iframe>

*Twenty agents, most with a slight preference for dogs; each run lasts thirty rounds. Left, the agents on a ring, with a line between two agents when one sees the other's answer; right, every agent's lean over the rounds, with the group average in bold. Conformity here is per peer, so with nineteen peers a small \\(\lambda\\) is already a strong pull.*

Here are four implementations in LLM debates.

<figure class="post-fig fig4-row" style="margin:28px 0;">
  <img src="/assets/img/blog/biased-consensus/fig4a.png" alt="(a) Final consensus under sparse interaction">
  <img src="/assets/img/blog/biased-consensus/fig4b.png" alt="(b) Final consensus under top-p sampling">
  <img src="/assets/img/blog/biased-consensus/fig4c.png" alt="(c) Final consensus under confidence visibility">
  <img src="/assets/img/blog/biased-consensus/fig4d.png" alt="(d) Final consensus under sycophancy prompting">
</figure>

*Each panel varies one knob and reports the final consensus. (a) Showing each agent fewer peers (sparser interaction, smaller \\(\rho\\)) and (b) widening the sampling distribution (higher top-p, more noise) both dissolve the norm, and the dashed theory curves track the drop. (c) Letting agents see each other's confidence scores strengthens the consensus, and (d) prompting them to be less agreeable weakens it; both work by changing the conformity \\(\lambda\\).*

**Mix the population.** There is one more knob: mixing different LLM agents. Each agent's expected opinion is tanh of its own score, and \\(m\\) is the average over all agents. With two kinds of agent, that average is simply the average of two tanh curves:

<iframe class="post-embed" src="/assets/html/biased-consensus/mixing.html" title="Final consensus for a homogeneous population versus a two-model mixture" style="width:100%; height:700px; border:0; overflow:hidden;" scrolling="no" loading="lazy"></iframe>

*Same average conformity, different outcome. The uniform population, every agent at the mean conformity \\(\lambda = 1.0\\) (dashed), and the half-and-half mixture (solid) are driven by the same shared bias; the mixture settles on a weaker consensus at every bias strength. The two thin lines show what each kind of agent would do in a population of its own.*

Spreading conformity unevenly across agents changes how far the population goes once it tips. The tanh curve flattens toward \\(+1\\), so agents with more conformity than average gain little from the extra, while agents with less lose a lot, and the average of the two curves falls below the single curve with the average slope. Diversity in conformity cannot prevent the lock-in, but it does make the resulting consensus weaker.

## What is the agent condition?

So does the 'banality of evil' occur in an LLM society? The answer is yes. With enough stochasticity, opinions stayed mixed and no agent's small bias took over the group. With less, the same agents with the same bias locked into an unfair consensus. Like Arendt's official, each simply did its job. Arendt called plurality the condition of human action. For agents, plurality only persists when we keep enough randomness to hold conformity below the threshold.

---

**Read the paper**

*Emergence of Biased Consensus in Multi-Agent LLM Debates.* Maya Okawa. International Conference on Machine Learning (ICML), 2026. [arXiv:2608.02827](https://arxiv.org/abs/2608.02827) · [Code](https://github.com/phys-ai/llm-biased-consensus)

**Further reading**

- [What Shapes Collective Belief Collapse in AI Swarms?](https://physicsintelligence.org/research/statistical-physics-ai-swarms) — our group's research blog post on why populations of agents converge at all, before asking what they converge to.
- Weidlich, [Physics and social science: the approach of synergetics](https://doi.org/10.1016/0370-1573(91)90024-G) (1991) — the original reading of spin models as opinion dynamics.
- Castellano, Fortunato & Loreto, [Statistical physics of social dynamics](https://arxiv.org/abs/0710.3256) (2009) — the standard review of this whole field, from Ising-type models to voter models.
- Borah & Mihalcea, [Towards implicit bias detection and mitigation in multi-agent LLM interactions](https://aclanthology.org/2024.findings-emnlp.545/) (2024) — the source of the Implicit Bias task and an early report that LLM interaction amplifies bias.

<script>
  (function () {
    function watch(f) {
      try {
        var d = f.contentDocument;
        if (!d || !d.body) return;
        var fit = function () {
          var max = 0;
          for (var i = 0; i < d.body.children.length; i++) {
            var r = d.body.children[i].getBoundingClientRect();
            if (r.bottom > max) max = r.bottom;
          }
          var h = Math.ceil(max) + 10;
          if (h > 50) f.style.height = h + "px";
        };
        fit();
        if (window.ResizeObserver) {
          new ResizeObserver(fit).observe(d.body);
        } else {
          setTimeout(fit, 1000);
          setTimeout(fit, 3000);
          window.addEventListener("resize", fit);
        }
      } catch (e) {}
    }
    var frames = Array.prototype.slice.call(document.querySelectorAll("iframe.post-embed"));
    var syncTheme = function () {
      var th = document.documentElement.getAttribute("data-theme") || "light";
      frames.forEach(function (f) {
        try {
          if (f.contentDocument && f.contentDocument.documentElement) {
            f.contentDocument.documentElement.setAttribute("data-theme", th);
          }
        } catch (e) {}
      });
    };
    frames.forEach(function (f) {
      f.addEventListener("load", function () { watch(f); syncTheme(); });
      if (f.contentDocument && f.contentDocument.readyState === "complete") watch(f);
    });
    syncTheme();
    new MutationObserver(syncTheme).observe(document.documentElement, {
      attributes: true,
      attributeFilter: ["data-theme"],
    });

    var e = document.getElementById("eq-mf"),
      d = document.getElementById("deriv"),
      h = document.getElementById("deriv-hint");
    if (e && d) {
      var toggle = function () {
        var on = !d.classList.contains("on");
        d.classList.toggle("on", on);
        e.setAttribute("aria-expanded", on);
        h.textContent = on
          ? "click the equation again to hide the derivation"
          : "click the equation to see where it comes from";
      };
      e.addEventListener("click", toggle);
      e.addEventListener("keydown", function (k) {
        if (k.key === "Enter" || k.key === " ") {
          k.preventDefault();
          toggle();
        }
      });
    }

    Array.prototype.slice.call(document.querySelectorAll(".sim-t")).forEach(function (s) {
      var setT = function () {
        var f = document.querySelector('iframe[src*="cooling-the-debate"]');
        if (!f) return;
        try {
          var slider = f.contentDocument.getElementById("sp-T");
          if (!slider) return;
          slider.value = s.getAttribute("data-t");
          slider.dispatchEvent(new Event("input"));
          f.scrollIntoView({ behavior: "smooth", block: "center" });
        } catch (err) {}
      };
      s.addEventListener("click", setT);
      s.addEventListener("keydown", function (k) {
        if (k.key === "Enter" || k.key === " ") {
          k.preventDefault();
          setT();
        }
      });
    });

    Array.prototype.slice.call(document.querySelectorAll(".sim-fp")).forEach(function (s) {
      var setFp = function () {
        var f = document.querySelector('iframe[src*="tanh-fixed-point"]');
        if (!f) return;
        try {
          var d = f.contentDocument;
          var lam = d.getElementById("fp-lam"),
            t = d.getElementById("fp-T");
          if (!lam || !t) return;
          lam.value = s.getAttribute("data-lam");
          t.value = s.getAttribute("data-t");
          lam.dispatchEvent(new Event("input"));
          t.dispatchEvent(new Event("input"));
          f.scrollIntoView({ behavior: "smooth", block: "center" });
        } catch (err) {}
      };
      s.addEventListener("click", setFp);
      s.addEventListener("keydown", function (k) {
        if (k.key === "Enter" || k.key === " ") {
          k.preventDefault();
          setFp();
        }
      });
    });
  })();
</script>
