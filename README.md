### hi, i'm phi

i'm a phd student in urban systems at nyu tandon. i work with [debra laefer](https://engineering.nyu.edu/faculty/debra-laefer) in the [urban modeling group](https://wp.nyu.edu/urbanmodeling/). i care about one thing: when a machine tells you something about the real world, how much can you trust it, and does it tell you when it's unsure.

i start from the measurements. if you scan the same street twice with lidar, the two scans don't agree, so i measure how far off they are. then i look at what a reward or a benchmark can really prove about an agent that works on data like that.

**stuff i've made**

- **[civic-honesty-benchmark](https://github.com/phbui/civic-honesty-benchmark)**. 596 questions about nyc street pavement data, with answers checked against the live api. models repeat the warning that's written in the docs every time. they point out a data problem they'd have to find themselves in a third of answers at best.
- **scoring rules certify reporting, not seeking.** a proof that paying an agent for how good its belief is gets you honest reports, but it doesn't get the agent to go look for information. poster at the iros 2026 full-shift robot co-workers workshop ([openreview](https://openreview.net/forum?id=y5JAU3DwZc)).
- **state-wise constrained policy shaping.** a supervisor you add after training that keeps driving agents inside safety rules. collisions dropped 97% on what it trained on and 99% on what it hadn't seen. oral at the [aaai-26 workshop on ai governance](https://aigovernance.github.io/), with t. howell, r. mcpherson and dr. vasanth sarathy. [code](https://github.com/thowell332/state-wise-constrained-policy-shaping).
- **[gestalt-memory](https://github.com/phbui/gestalt-memory)**. search over your own markdown notes for claude code, and the search runs on your own machine. a plain install doesn't need a model or a gpu. the search is scored on three public benchmarks, and one command reruns them if you don't believe me.
- **small tools from my own setup.** [watch-until](https://github.com/phbui/watch-until) waits for a background job and tells you how it ended, even when it hangs. [gpu-lease](https://github.com/phbui/gpu-lease) is a lock so jobs can take turns on one gpu. [fix-ledger](https://github.com/phbui/fix-ledger) saves a command with every bug you fix and reruns them all later, so you know when an old one comes back.

**before the phd**

- software engineer at [cyvl](https://www.cyvl.com/), 2025 to 2026. i built pipelines for lidar and street photos of city roads. one indexes 500k+ street images per city so you can search them in under a second. another won nyc dep's environmental technology lab challenge.
- swarm robotics intern at the air force research laboratory, summer 2025. multi-agent reinforcement learning when the robots can't talk much.
- m.s. in computer science at tufts, in human-robot interaction. i led the back end of [gailbot](https://www.gailbot.ai/) and built [sphero-swarm](https://github.com/phbui/sphero-swarm). b.s. in computer science at wpi, where my capstone was [a land-acquisition platform](https://github.com/FinTech-MQP/Worcester-PermitPro) the city of worcester still runs.

**find me**

- papers and cv: [phbui.github.io/academic](https://phbui.github.io/academic/)
- everything else: [phbui.github.io](https://phbui.github.io/)
- [linkedin](https://www.linkedin.com/in/phi-bui/) · phi.bui@nyu.edu

the pinned repos are the good ones. the rest is old coursework and hackathon stuff.
