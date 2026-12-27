---
title: "Rethinking Simulation in the Age of AI Agents"
date: 2026-12-27 18:17:05 +0800
categories: [Robotics, Simulation]
tags: [robotics, simulation, robot-learning, embodied-ai, ai-agents, sim-to-real]
math: false
toc: true
description: "We set out to see whether an AI agent could operate a robot. We learned more by watching one use simulation to build a controller."
---

I have long believed that simulation will become core infrastructure for embodied AI. What has changed for me recently is not that conviction, but my sense of *who* will use simulation—and what they will use it for.

The recent surge of interest in Robot-Use Agents (RUAs) is easy to understand. Frontier models are getting steadily better at visual reasoning, tool use, and low-latency interaction, making it natural to ask how soon a general model can directly operate a robot.

When we recently built our own RUA loop in simulation, though, something unexpected happened. We started out testing how well a frontier model could operate a robot on a multi-object manipulation task. Within days, most of the real progress was coming from a coding agent inspecting failed rollouts, refining perception and recovery logic, and validating its changes on fresh layouts. By the time the system began passing reliably, the online model barely needed to intervene.

At first, that felt like losing the thread. We had set out to study general-purpose robot control and ended up building a specialized controller. On closer look, that drift raised a more interesting question.

<style>
  .agent-sim-figure { margin: 1.75rem 0; }
  .agent-sim-figure object { display: block; width: 100%; border: 0; }
  .agent-sim-figure object.narrow { display: none; }
  .agent-sim-figure figcaption {
    margin-top: .75rem;
    font-size: .93em;
    font-style: italic;
    color: var(--text-muted-color);
    line-height: 1.5;
  }
  .table-wrapper > table.agent-sim-table {
    width: 100%;
    table-layout: fixed;
  }
  .table-wrapper > table.agent-sim-table :is(th, td) {
    white-space: normal;
    vertical-align: top;
    overflow-wrap: anywhere;
  }
  .agent-sim-table th:first-child { width: 26%; }
  @media screen and (max-width: 640px) {
    .agent-sim-figure object.wide { display: none; }
    .agent-sim-figure object.narrow { display: block; max-width: 430px; margin: auto; }
  }
  @media screen and (max-width: 575px) {
    .agent-sim-table, .agent-sim-table :is(thead, tbody) { display: block; }
    .agent-sim-table tr { display: grid; grid-template-columns: 1fr 1fr; }
    .agent-sim-table th:first-child { display: none; }
    .table-wrapper > table.agent-sim-table :is(th, td) {
      padding: .5rem .45rem;
      font-size: .94rem;
      line-height: 1.4;
    }
    .agent-sim-table td:first-child { grid-column: 1 / -1; color: var(--heading-color); }
    .agent-sim-table td:last-child { border-left: 1px solid var(--tb-border-color); }
  }
</style>

## 1. Two forms of generality

Strictly as a control architecture, the RUA wave is less radical than it looks. Hierarchical stacks separating high-level reasoning, callable skills, and low-level control have been around for years, as have language-guided skill selection and code-as-policies. What is genuinely shifting is where robotic capability comes from, and when it is formed.

**Watching our coding agent iterate, I kept thinking about Claude Code. Coding agents did not reshape software engineering by replacing compilers, libraries, or tests; they gave frontier models the ability to call existing tools, inspect failures, write specialized code, and iterate in a closed loop until something works. Nobody thinks a coding agent loses generality because it writes a task-specific script instead of solving every problem purely inside its weights.**

Most discussions of embodied AI focus on building a *generalist robot*: a single model or policy that enters an unfamiliar environment and solves a new task out of the box.

Frontier reasoning and coding models open up a second path: a *generalist robot developer*. Instead of asking one deployed policy to handle every edge case zero-shot, an agent takes a new task, experiments in simulation, and rapidly engineers a specialized system for it.

| Dimension | Generalist Robot | Generalist Robot Developer |
|---|---|---|
| **Where generality lives** | Deployed policy or runtime agent | Agentic development process |
| **Output for a new task** | Actions at execution time | A specialized, deployable system |
| **Deployed form** | General policy or frontier RUA | Policy, skill library, hybrid, or code |
| **Primary metric** | Zero-shot task reliability | Time and cost to reliable deployment |
{: .agent-sim-table }

These two paths reinforce each other: stronger runtime models reduce how much task-specific engineering is needed, while automated development makes it practical to ship robots into narrow, messy jobs long before zero-shot policies can carry them alone.

## 2. Breaking the cold-start loop

Where robotics diverges from software is the cost of running that loop. A coding agent gets a shell, a compiler, and a test suite almost for free. In robotics, testing an idea means touching physical hardware, which runs straight into a stubborn cold-start problem: building a dependable system takes [real-world deployment data](/posts/from-demonstrations-to-rollouts/), yet collecting meaningful deployment data requires a system capable enough to deploy in the first place.

Pairing development agents with simulation offers a faster way in. Given a robot model, a rough reconstruction of the workspace, and room to iterate, an agent can probe failure modes and converge on a *first working system*: not a finished product, just something reliable enough for controlled hardware trials.

Once deployment begins, real-world data drives two coupled loops: one improves the robot (policies, skills, perception, and recovery), while the other calibrates the simulation.

Guiding a complete robotic system means calibrating the full execution stack—not only geometry and contact dynamics, but sensor noise, controller tracking, latency, agent failure modes, and evaluation criteria. Better simulation sharpens the next software iteration; a more capable robot generates richer physical interactions that further constrain the simulator.

<figure class="agent-sim-figure">
  <object class="wide" data="/assets/img/rethinking-simulation-in-the-age-of-ai-agents/coupled-loops.svg"
          type="image/svg+xml" role="img" style="aspect-ratio: 820 / 528"
          aria-label="Cold-start entry through a simulation sandbox leads to real-world deployment, where hardware trials drive two coupled feedback loops: one improving the robot system and one calibrating the full simulation stack.">
    How real trials improve the robot and calibrate simulation.
  </object>
  <object class="narrow" data="/assets/img/rethinking-simulation-in-the-age-of-ai-agents/coupled-loops-mobile.svg"
          type="image/svg+xml" role="img" style="aspect-ratio: 380 / 608"
          aria-label="Cold-start entry through a simulation sandbox leads to real-world deployment, where hardware trials drive two coupled feedback loops: one improving the robot system and one calibrating the full simulation stack.">
    How real trials improve the robot and calibrate simulation.
  </object>
  <figcaption>Figure 1. Simulation breaks the cold start to reach a first working system; real-world deployment then feeds two coupled loops that jointly improve the robot and calibrate the full execution stack.</figcaption>
</figure>

## 3. The experimentation bottleneck

A fair pushback is that stronger AI helps the physical side too. Better foundation models adapt faster from fewer real trials, and automated robot labs, with automated resets and scoring, are steadily cutting the cost of iterating directly on hardware. On a fixed workstation with cheap resets, or with soft, contact-heavy materials that are painful to model, direct physical iteration can easily win.

Where simulation holds a structural advantage is in three degrees of freedom that hardware cannot easily scale:

- **Parallelism and time control.** Compute scales differently from floor space and robot fleets. In simulation, an agent can test hundreds of hypotheses at once, rewind to the exact state before a failure, and branch from there.
- **Environmental diversity.** Once environments can be assembled and varied in software, recombining rooms, objects, layouts, lighting, and embodiments avoids the physical logistics of procuring, staging, and resetting every setup.
- **Counterfactuals and co-design.** Simulation can test configurations that do not exist yet: new gripper geometries, sensor placements, fixtures, or workcell layouts alongside the control stack. Often, a small physical redesign removes an entire class of failures that software alone would spend months fighting.

As general intelligence becomes abundant, generating plausible solutions stops being the scarce resource. The bottleneck shifts to physical experimentation: how fast, how broadly, and how cheaply we can test whether an idea actually works.

## 4. Beyond the perfect twin

Putting fast-iterating agents inside a simulator also exposes a real hazard. Optimize hard enough against [any imperfect evaluator](/posts/beyond-sim-real-correlation/#9-when-the-measurement-instrument-becomes-an-optimization-target), whether a physics engine or a learned world model, and a capable agent will find and exploit its blind spots. The stronger the optimizer, the easier it is to raise simulator scores without improving reality.

That makes chasing a single, perfectly faithful digital twin the wrong goal. A simulator does not need to be an infallible judge to earn its keep. Even an imperfect model can tell us *which real-world experiment is worth running next*: surfacing high-uncertainty regimes, isolating where competing physical hypotheses disagree, and turning scarce hardware trials into targeted, high-information probes instead of passive data collection.

This also clarifies what actually compounds over time. Individual 3D scenes and task-specific heuristics age quickly as objects, layouts, and models move on. What carries forward is verified physical knowledge: calibrated robot and controller models, executable regression tests distilled from real failures, and validated invariants that stay useful even as foundation models and policy architectures turn over.

## 5. Two kinds of simulation

As frontier models improve, the demand for simulation is also likely to split rather than shrink uniformly. Much of the heavy lifting will concentrate **upstream**, where foundation model builders can amortize vast, randomized environments across thousands of downstream deployments by compressing general physical skill into base weights. Individual application teams should not have to rebuild generic training worlds from scratch.

Yet the more general a base model becomes, the more **site-specific reality** decides whether a deployment actually works. Exact camera mounts, mechanical wear, workspace geometry, workflow quirks, and local acceptance criteria cannot all be pre-baked into a general checkpoint.

| Dimension | Upstream Simulation | Downstream Simulation |
|---|---|---|
| **Primary goal** | General physical capability | Site-specific deployment reliability |
| **Core strength** | Scale and diversity | Accuracy and adaptability |
| **Typical worlds** | Large-scale procedural & randomized scenes | Reconstructed, calibrated real sites |
| **Primary leverage** | Amortized across deployments via base weights | Faster commissioning, verification & regression |
{: .agent-sim-table }

Both regimes rest on shared foundations, yet optimize for different objectives. The industry's overall investment in simulation can grow even as any single deployment team needs less custom training infrastructure of its own.

## 6. When agents become the users

There is another dynamic that per-task comparisons tend to miss. Stronger models may cut how much simulation any *familiar* task requires, but agentic development also changes the economics of the long tail. Tasks that never justified weeks of dedicated robotics engineering—short runs, one-off layouts, no existing real data, no specialized team on site—suddenly become viable to automate. When the cost of solving a task collapses, the number of tasks worth automating can expand far faster than the simulation needed per task drops.

At the same time, simulation is moving across the full lifecycle of a robot, and its primary user is changing. Historically, robotics engineers used simulation at **training time** to [generate data and train policies](/posts/robot-data-generation-simulation-stack/). Development agents pull it into **development time**, turning it into a sandbox for autonomous exploration, debugging, and verification.

As models and simulators get faster, simulation begins to reach **inference time**: an on-demand tool a runtime agent can invoke alongside direct control, skills, or code generation to spin up a local scene, rehearse an unfamiliar maneuver, or check a risky contact before touching hardware. Once agents themselves become the callers, simulation demand scales with the number of new tasks, hard decisions, and changing environments robots encounter.

<figure class="agent-sim-figure">
  <object class="wide" data="/assets/img/rethinking-simulation-in-the-age-of-ai-agents/simulation-lifecycle.svg"
          type="image/svg+xml" role="img" style="aspect-ratio: 820 / 500"
          aria-label="Simulation spans training time for model trainers, development time for development agents, and inference time for runtime agents, all drawing on shared physical experimentation infrastructure grounded by real-world hardware.">
    How model trainers, development agents, and runtime agents use simulation.
  </object>
  <object class="narrow" data="/assets/img/rethinking-simulation-in-the-age-of-ai-agents/simulation-lifecycle-mobile.svg"
          type="image/svg+xml" role="img" style="aspect-ratio: 380 / 882"
          aria-label="Simulation spans training time for model trainers, development time for development agents, and inference time for runtime agents, all drawing on shared physical experimentation infrastructure grounded by real-world hardware.">
    How model trainers, development agents, and runtime agents use simulation.
  </object>
  <figcaption>Figure 2. As simulation expands from training time into development and inference time, its primary users shift from human engineers to agents calling shared physical experimentation infrastructure on demand.</figcaption>
</figure>

## 7. Simulation as infrastructure

Looking back at our early RUA experiments, that initial moment of doubt makes more sense now. Watching a coding agent engineer a specialized controller did not mean we had missed the point of general intelligence in robotics; it was a glimpse of how general intelligence meets the physical world across the entire loop of building, testing, and refining robotic systems.

Runtime paradigms will keep shifting between end-to-end VLAs, world models, direct agent control, and hybrids we have not named yet. What feels far more durable is the layer underneath them: simulation as on-demand infrastructure for physical experimentation, connecting general intelligence to real hardware.

Much of this remains a bet rather than a settled fact. Today, we have far stronger evidence that agents and simulation can accelerate a single task than proof that calibrated models and failure suites reliably compound across unfamiliar tasks, sites, and robots. The decisive test is straightforward: as foundation models, simulation, and real-world experience accumulate, does the next unfamiliar task become meaningfully faster, cheaper, and safer to solve on real hardware?
