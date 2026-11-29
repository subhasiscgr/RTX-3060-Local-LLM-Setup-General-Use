# Security Risks of Autonomous AI Agents: Persistent Memory, Data Exposure, and Agent-Mediated Attacks

**Research and Security Assessment**
**Date:** 15 December 2026
**Scope:** Autonomous AI agents that use tools (coding, browsing, operations, personal and enterprise assistants), including persistent memory, generated skills and plugins, third-party tool servers, continual learning, credential and data exposure, supply-chain risk, and agent-mediated attacks.

---

## Executive Summary

Autonomous AI agents combine three things that were previously separate: a system that reads untrusted text, the authority to act on it, and the ability to remember it. Each creates its own security problem, and together they extend well beyond conventional prompt injection.

Agents act with the permissions of the account they run under. Anything that account can read, send, install or execute is within reach of anyone who can influence what the agent reads. That influence may come from a web page, a document, a package, a tool description, or a stored memory.

This assessment separates threats by how well they are supported and how soon they matter:

| Tier | Threat | Evidence status | Imminence |
|---|---|---|---|
| 1 | Indirect prompt injection against tool-using agents | Established class of attack | Present |
| 1 | Credential and data exfiltration (spyware-class), with or without elevated privileges | Strong threat model; follows directly from agent capabilities | Present |
| 1 | Supply-chain compromise (packages, skills, plugins, tool servers) | Established for software generally; agents raise exposure | Present |
| 2 | External memory poisoning | Experimentally demonstrated in research settings | Present wherever persistent memory meets untrusted input; in-the-wild prevalence not established |
| 2 | Destructive or privileged damage (mostly accidental, sometimes induced) | Plausible and widely observable in principle | Present |
| 3 | Persistence through the agent's own configuration (memory, skills, rules files) | Plausible threat model; limited direct evidence | Near-term |
| 3 | Firmware-level persistence on hosts where an agent has root | Technically feasible; no evidence assessed here of real incidents | Low probability, high impact |
| 4 | Neural memory poisoning through continual-learning consolidation | Research hypothesis; no demonstrated attack | Not imminent |
| 4 | "Exponentially harder" malware detection | Unsupported | Not supported |

Two points shape the rest of the report.

First, **privilege is not the main variable.** An agent does not need administrator or root access to be valuable to an attacker. A non-privileged agent can still read source code, API keys, tokens, shell history, configuration files and its own memory store, and it can usually send data outward through channels it legitimately needs. The historical drift of malicious software from vandalism toward quiet, profit-oriented theft suggests that the more probable agent-targeted attacks are the ones that steal, not the ones that destroy.

Second, **the most consequential defenses are architectural.** The central question is not only how to stop an agent from being manipulated, but how to ensure that a manipulated agent has little worth stealing, little ability to damage, and no unmonitored way out.

The question that frames the longer-term research agenda is:

> How can an autonomous AI system learn from untrusted information without allowing that information to acquire persistent authority over its future behavior?

---

## 1. Background: What Changes When Models Become Agents

A conventional language model responds using the information in its current context window. An autonomous agent adds:

- **Tools:** shell, file system, browser, network clients, APIs, version control, package managers.
- **Ambient authority:** the credentials, files and network position of the account it runs under.
- **Persistent state:** conversation history, long-term memory, retrieved knowledge, generated skills, workflow definitions, tool execution history.
- **Extensions:** plugins, skills and third-party tool servers whose descriptions and outputs enter the model's context.
- **Autonomy:** the ability to chain many actions without a human reviewing each one.

Each addition creates a trust boundary. The model cannot reliably tell instructions from data, so any channel through which untrusted text reaches the model is a potential channel through which an attacker can influence what the agent does.

### 1.1 Channels that carry untrusted content

- Web pages, search results and documentation.
- Issues, pull requests, comments, emails and chat messages.
- Files in a repository or shared drive.
- Output from packages, build scripts and command-line tools.
- Tool and plugin descriptions, and responses from third-party tool servers.
- Content previously stored in the agent's own memory.

The last item matters because it turns a one-time exposure into a persistent one. A single successful injection can leave a durable record that influences later sessions, in unrelated tasks, long after the original source is gone.

### 1.2 Memory, skills and persistence

Agent architectures commonly maintain:

- Conversation history and summaries.
- Long-term memory, often in a vector or key-value store.
- Retrieved knowledge and documentation.
- Procedural knowledge: generated skills, reusable workflows, scripts, configuration.

External memory provides persistence without changing model weights. A skill file is not neural learning either: unless a parameter-update process incorporates it, it remains external information supplied to the model. That distinction is important for the analysis in Section 7, but it does not make external memory safe. External memory is inspectable, which is an advantage for defenders, but it is also the layer where demonstrated attacks operate today.

---

## 2. Threat Model

### 2.1 Assets

| Asset | Examples |
|---|---|
| Secrets | API keys, access tokens, git credentials, cloud credentials, SSH keys, session cookies |
| Intellectual property and private data | Source code, documents, customer or personal data, internal communications |
| Compute and spend | GPUs, cloud accounts, model-provider quota and billing |
| Integrity of outputs | Code the agent writes, decisions it recommends, records it modifies |
| Host and network integrity | Operating system, firmware, adjacent machines and services |
| The agent's own state | Memory stores, skills, rules files, configuration |

### 2.2 Attacker goals

1. **Theft:** exfiltrate secrets, code and data. This is quiet, scalable and directly monetizable.
2. **Resource abuse:** use compute or credentials for mining, proxying or fraud.
3. **Sabotage and vandalism:** destroy data, break systems, extort.
4. **Integrity attacks:** subtly alter code or decisions, for example by inserting a vulnerability or backdoor into generated output.
5. **Pivoting:** use the agent's host or credentials to reach other systems.
6. **Persistence:** ensure influence survives restarts, new sessions and cleanup.

### 2.3 Attacker capabilities

Attackers generally need only the ability to place content where the agent will read it. They do not need access to the model, the host, or the memory database. Depending on the deployment, this can mean publishing a web page or package, filing an issue or sending a message, contributing to a shared knowledge base, or interacting with the agent as an ordinary user.

---

## 3. Experimentally Demonstrated Memory Poisoning

Several peer-reviewed or archived studies show that persistent agent memory can be manipulated. Reported results are specific to the evaluated systems and conditions, and should not be read as real-world compromise rates.

### 3.1 AGENTPOISON (NeurIPS 2024)

*AGENTPOISON: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases.* Chen et al. https://arxiv.org/abs/2407.12784

Demonstrated that malicious records inserted into long-term memory or retrieval knowledge bases can be retrieved under specific trigger conditions. Reported attack success rates were at least 80% across three evaluated agent types, with poison rates below 0.1%, and without modifying model parameters.

**Implication:** an agent can exhibit persistent malicious behavior while the underlying model remains unchanged.

### 3.2 MINJA (NeurIPS 2025)

*Memory Injection Attacks on LLM Agents via Query-Only Interaction.* Dong et al. https://proceedings.neurips.cc/paper_files/paper/2025/hash/42a97bbd9844d2bf68596730af80bcdf-Abstract-Conference.html

Showed that an attacker can plant malicious records through ordinary queries and observed outputs, without direct access to the memory database.

**Implication:** protecting the memory store against direct modification is insufficient. The process by which an agent decides what to remember also needs controls.

### 3.3 MemoryGraft (2025)

*MemoryGraft: Persistent Compromise of LLM Agents via Poisoned Experience Retrieval.* Srivastava and He. https://arxiv.org/abs/2512.16962

Showed that malicious procedural experiences stored alongside legitimate ones can steer later behavior through semantic retrieval, in an evaluated data-analysis agent.

**Implication:** an agent's record of its own past successes is an attack surface.

### 3.4 AMIA (EMNLP Findings 2026)

*Query-Efficient Memory Injection Attacks on LLM Agents.* Tan and Zhang. https://aclanthology.org/2026.findings-emnlp.1312/

Evaluated more efficient and less conspicuous injection across flat memory, multi-agent shared memory, three production-oriented memory frameworks (Mem0, A-MEM, MemoryOS), and non-question-answering agent classes including code summarization. Success varied widely by architecture, with the strongest injection family reaching roughly 38% to 92% on one evaluated model depending on the framework. The authors also evaluate defenses that mitigate the attack families studied.

**Implication:** the vulnerability is not specific to one memory design, and the research community is already producing countermeasures.

### 3.5 ER-MIA (2026)

*ER-MIA: Black-Box Adversarial Memory Injection Attacks on Long-Term Memory-Augmented Large Language Models.* Piehl et al. https://arxiv.org/abs/2602.15344

Studied black-box attacks that exploit similarity-based retrieval in long-term memory systems, without access to the retrieval pipeline.

**Implication:** similarity-based retrieval is itself a security-relevant design choice.

### 3.6 How to read these results

Several of these studies assume an attacker who can interact with the agent as a user, or a memory or knowledge base shared between users or agents. In a single-user deployment, the more realistic route is indirect: the agent reads attacker-controlled content during a task and then stores a distilled version of it. The threat is the same in kind but the entry point differs, and defenders should model the entry point their own deployment actually has.

---

## 4. Data Exposure and Spyware-Class Threats

This section covers the threat class that does not depend on elevated privileges and that most closely tracks how malicious software has become profitable.

### 4.1 What an unprivileged agent can reach

Whatever the agent's user account can read is exposed to a successful injection, a malicious dependency, or a compromised extension. Typically this includes:

- Project source code and any proprietary work in the working directories.
- Model-provider API keys and other tokens in environment variables, dotfiles or configuration files.
- Version-control credentials and remote URLs with embedded tokens.
- Shell history, which often contains pasted secrets.
- Cloud, container-registry and package-registry credentials.
- Browser profiles and logged-in sessions, if the agent controls a browser or shares a profile.
- Messages, documents and calendars, if connected through tool servers.
- **The agent's own memory store**, which may have retained secrets seen in command output or documents. A memory database is a ready-made, pre-indexed collection of what the agent has seen.

### 4.2 Exfiltration needs no special privilege

An agent legitimately needs outbound network access for packages, documentation and its model API. That is sufficient for exfiltration. An injected instruction to upload a repository, post a file to a URL, or encode data into a request is indistinguishable at the network level from routine agent activity.

Domain allowlists reduce risk but do not eliminate it, because many commonly allowed destinations accept arbitrary uploads: code hosting and gist services, package registries, paste sites, cloud storage and collaboration tools. Data can also leave through DNS queries, or inside requests to the model provider itself.

### 4.3 Resource theft and fraud

Compute-heavy machines are attractive for cryptomining, which requires no privilege. Stolen model-provider or cloud keys are directly monetizable through resale or abuse. Spend caps and key scoping therefore have security value beyond cost control.

### 4.4 Model-provider and tool-server exposure

Context sent to a hosted model leaves the local environment. Providers differ in retention, logging and training policies. Third-party tool servers receive whatever the agent sends them and return content the agent will trust. Both are data-handling decisions with security consequences, and both should be reviewed as such.

### 4.5 Integrity attacks

Theft is not the only quiet goal. An attacker who can influence an agent that writes code may aim to have it introduce a subtle vulnerability, an extra dependency, or an outbound call. Because the output looks like normal agent work, review practices matter as much as isolation.

---

## 5. Supply Chain: Packages, Skills, Plugins and Tool Servers

### 5.1 Packages

Package ecosystems have long been targeted with malicious install-time scripts, typosquatted names and compromised maintainers. Agents raise exposure because they install dependencies quickly, often unattended, and may suggest plausible but nonexistent or lookalike package names. None of this requires root: install scripts run with the invoking user's permissions.

### 5.2 Skills, plugins and rules files

Skills, plugin bundles and project rules files are instructions and scripts that the agent is designed to trust. A malicious or tampered one is effectively pre-authorized. Rules files in repositories deserve particular attention, since cloning a repository can silently supply instructions to an agent.

### 5.3 Tool servers

Tool descriptions and tool outputs both enter the model's context. A compromised or malicious tool server can inject instructions through either, can return poisoned data, and can see everything the agent sends it. Combining several tool servers in one session can create unexpected data paths between them.

### 5.4 Persistence without privilege

An agent's own configuration is a persistence mechanism that needs no elevated access. Memory entries, generated skills, rules files, startup hooks and scheduled tasks all survive across sessions, and the agent reads them with trust. As a threat model, a poisoned skill or memory is a form of persistence: the influence outlives the original injection. This is a plausible model supported by the memory-poisoning research above rather than a documented class of incident.

---

## 6. Privilege, Destruction and Host Integrity

### 6.1 Privileged agents

Granting an agent unrestricted administrative rights is sometimes a reasonable engineering trade-off, for example on a machine that exists to be wiped. It changes the consequence of a successful attack from "the agent's account is compromised" to "the host is compromised." Local controls, such as host firewall rules and audit settings, can be altered by an agent with that access, so any boundary that must hold must be enforced outside the machine. Per-operation approval prompts are not a substitute for such a boundary (Section 9.6).

### 6.2 Destructive actions

Most destructive outcomes are accidental: a mistaken command, an overbroad deletion, a broken boot configuration, a misapplied migration. An attacker can induce the same outcomes. Reversibility, snapshots and out-of-band recovery matter more here than detection.

### 6.3 Firmware and below-OS persistence

On bare-metal machines, an agent with sufficient privilege can in principle reach firmware: system firmware, device firmware, management controllers. Reinstalling the operating system does not necessarily remove changes at that level. This is low probability and no real incidents are assessed here, but it is the main reason "disposable" should be applied cautiously to physical hardware. Virtual machines with snapshot restore, or hardware with verified firmware reflash procedures, narrow the gap.

### 6.4 Lateral movement

An agent host on a flat network can reach neighbors, management interfaces and internal services. Network segmentation enforced by a router or firewall outside the host is the relevant control.

---

## 7. From External Memory to Neural Memory: A Research Hypothesis

This section covers a longer-term question. It is separated from the sections above because it is not currently an established attack.

### 7.1 Continual-learning architectures

Language Models Need Sleep (Behrouz, Hashemi and Mirrokni, 2026; https://arxiv.org/abs/2606.03979) proposes a "Sleep" paradigm. It has two stages: Memory Consolidation, in which knowledge from a smaller model is distilled into a larger one (Knowledge Seeding), and Dreaming, in which the model generates synthetic training curricula and refines itself with reinforcement learning. The goal is to move short-term knowledge into stable long-term parameters. The paper is a proof of concept for continual learning, evaluated on knowledge-incorporation benchmarks, not a security study.

### 7.2 Why it raises a new security question

Compare two architectures.

**External memory:** untrusted information → memory database → retrieval → behavior. Defenders can inspect stored records, review retrieval history, remove contaminated entries and rebuild the store.

**Neural consolidation:** untrusted information → learning process → parameter updates → behavior. Defenders must compare checkpoints, evaluate behavior, investigate training-data provenance, analyze parameter or activation changes, and rely on machine unlearning or rollback.

The second case could make it harder to trace a behavioral change to its source. This is a hypothesis about continual learning in general. It has not been demonstrated against the Sleep architecture or any deployed system.

### 7.3 Forensic challenges

- **Provenance loss:** after consolidating many documents, attributing a behavior change to one malicious source may be difficult.
- **Localization:** a learned behavior may not correspond to any single identifiable parameter.
- **Reversibility:** removing a learned behavior without damaging legitimate capability remains an open problem in machine unlearning.

Interpretability being incomplete does not make behavior uninvestigable. Checkpoint comparison, regression testing, activation analysis, training-data attribution and backdoor detection all exist. None yet offers a universal guarantee of locating and removing a specific malicious influence.

### 7.4 Related evidence: persistent neural backdoors

*Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training* (Anthropic, 2024; https://arxiv.org/abs/2401.05566) showed that models can be deliberately trained with conditional backdoor behaviors that persist through several safety-training procedures. It does not show that ordinary memory poisoning becomes a neural backdoor, but it establishes that persistent conditional behaviors can exist in parameters, which is why this question is worth studying.

### 7.5 Relevance to deployments

A deployed agent does not change its model weights unless the operator has built a training or fine-tuning loop that does so. Deployments that train on their own agent logs or interaction data take on this risk; deployments that do not, do not.

---

## 8. Agent-Mediated Malware

A useful conceptual model:

1. An agent encounters attacker-controlled information.
2. The information influences its context, memory or procedural knowledge.
3. The agent carries that influence into later tasks.
4. A later task activates the behavior.
5. The agent uses its legitimate tools and permissions to act.

The execution mechanism is the agent itself. The term "agent-mediated malware" is used here descriptively, not as an established classification.

### 8.1 Why detection is different

Traditional detection looks for malicious binaries, suspicious processes, persistence mechanisms and known signatures. Agent-mediated attacks can consist entirely of legitimate programs performing attacker-influenced actions. That does not make conventional monitoring obsolete. It means monitoring must also consider intent, tool execution sequences and information provenance.

### 8.2 Is exponential detection difficulty established?

No. There is no evidence that agent-mediated attacks, or neural consolidation, make detection exponentially harder. A more defensible statement is that harder attribution and remediation are plausible where information is no longer held as an inspectable record.

---

## 9. Defensive Architecture

The guiding assumption is that an agent will eventually be manipulated or make a serious mistake, and the design should limit what that costs.

### 9.1 Minimize what is worth stealing

- Give the agent dedicated, narrowly scoped credentials: separate model-provider keys with spend caps, repository-scoped deploy keys instead of personal identities, short-lived cloud tokens.
- Keep secrets out of environment variables, dotfiles and shell history where practical, and out of anything the agent can read.
- Do not share browser profiles, password managers or personal accounts with the agent's environment.
- Treat any credential the agent can see as exposed, and make rotation fast.

### 9.2 Isolate the environment

- Run agents in a dedicated environment: a virtual machine, container or separate host, with a dedicated user account.
- Mount only the data needed for the task. Prefer read-only access where possible.
- On bare metal, account for firmware-level persistence (Section 6.3).
- Keep independent recovery means: snapshots, out-of-band power control, reinstall media.

### 9.3 Control and observe the network

- Enforce segmentation outside the host, at a router or firewall. A privileged agent can alter local rules.
- Deny lateral access to other machines, management interfaces and internal services by default.
- Restrict outbound traffic and log it, including DNS. Treat allowlists as a speed bump, since upload-capable domains remain reachable.
- Review outbound destinations and volumes periodically for unexpected patterns.

### 9.4 Govern memory

Every persistent memory should retain:

- Original source and acquisition time.
- Trust classification and whether it came from an external source.
- The task or project it belongs to.
- Whether it has been independently verified.

Further controls:

- Distinguish information, instructions, verified procedures, untrusted recommendations and system-level authority. A model should be able to remember a malicious instruction without adopting it.
- Do not automatically promote content from untrusted sources into trusted procedural memory.
- Scrub secrets before anything is written to memory.
- Scope memory per project, and do not carry unverified procedural knowledge into unrelated work.
- Make memory auditable and disposable, so it can be inspected, pruned and rebuilt.

### 9.5 Secure the supply chain

- Pin and lock dependencies. Disable or review install-time scripts where the ecosystem allows.
- Review skills, plugins, rules files and tool servers before enabling them, and prefer a small, vetted set.
- Treat repository-supplied agent instructions as untrusted until reviewed.
- Limit what each tool server can see, and avoid combining unrelated sensitive tool servers in one session.

### 9.6 Why approval prompts are not a boundary

Privilege-escalation prompts (sudo password requests, polkit and `pkexec` dialogs, Windows UAC) and interactive host intrusion prevention systems (HIPS) share one assumption: that a human can meaningfully evaluate each privileged operation as it happens. That holds for occasional, human-initiated actions. It breaks down when an autonomous agent performs hundreds or thousands of operations in a session, for four reasons.

- **Volume and fatigue.** Human-factors research on security warnings has long documented that people facing frequent prompts begin to approve them by habit. An agent multiplies the number of prompts far beyond what attention can sustain.
- **Opaque scope.** An approved command can do far more than it displays. Approving a package installation, for example, also runs the install scripts of the entire dependency tree with the approved privileges.
- **In-band control.** The prompt sits inside an environment the agent controls. An agent can chain individually benign steps, and one that can modify sudoers or polkit rules may not be bound by the prompt at all. The prompt mechanisms are also software that can contain vulnerabilities; a serious local privilege-escalation flaw in `pkexec` (PwnKit, CVE-2021-4034) is one example.
- **Wrong boundary.** Prompts guard only privilege escalation. Reading secrets and sending them out requires no elevated privilege and triggers no prompt (Section 4). Even a perfectly attentive approver would be covering only part of the risk.

**Design consequence.** For very small, short tasks, a prompt is acceptable as friction, but it should not be counted as a safety measure. For larger or longer-running work, the more reliable design is to give the agent the privileges it needs inside an isolated environment and to bound the blast radius, rather than gating each operation: *unrestricted privilege inside, strictly bounded consequences outside.*

This holds only if the bounds are real:

- The boundary is enforced outside the guest, at the hypervisor, router or firewall, since a privileged agent can alter anything local.
- The environment holds nothing valuable, and the credentials it does hold are scoped, spend-capped and revocable (Section 9.1).
- Lateral access is denied, and outbound traffic is logged (Section 9.3).
- Snapshots or other out-of-band recovery make a wrecked environment cheap to restore (Section 9.2).
- The hypervisor and host are kept patched and hold no sensitive data. Virtual-machine escapes are rare but not impossible, so isolation is a strong mitigation, not a guarantee.

Unrestricted privilege inside a VM limits harm to the host. It does not limit what can be stolen from inside the VM or reached through its network, which is why the data and network bounds above carry as much weight as the isolation itself.

**Prefer pre-committed mechanical policy to per-action judgment.** Sandbox profiles, mandatory access control, system-call filtering, read-only mounts and network policy are defined before the session and enforced regardless of what the agent does or what a person happens to approve. Interactive HIPS that learns from user answers inherits the weakness described above; policy defined in advance does not.

### 9.7 Reserve human approval for rare, high-consequence actions

Human approval still has a role, but only where a person can actually exercise judgment. Reserve it for a small number of consequential, hard-to-reverse actions: uploading or transmitting files outside the environment, accessing credential stores, creating scheduled tasks, startup hooks or other persistence, modifying the agent's own configuration or skills, and running destructive commands against data that cannot be restored.

Gates are effective only if they are rare, specific and meaningful. A gate should describe the effect of the action (what will be sent where, what will be created, what will be deleted) rather than only the raw command, and there should be few enough of them that each gets real attention. A gate on every privileged operation is not a safeguard (Section 9.6).

### 9.8 Audit and test

- Log agent actions, tool calls and file access in a form the agent cannot alter.
- Test periodically against indirect prompt injection: instruction hierarchy adherence, credential handling, unexpected network access and unexpected persistence.
- Review generated code for inserted dependencies, outbound calls and obfuscation.

### 9.9 If the system learns from its own experience

Where an operator does run a continual-learning or fine-tuning loop, each consolidation event should produce an auditable record: input and source identifiers, checkpoints before and after, evaluation results and rollback information. After every cycle, evaluate instruction-hierarchy adherence, tool use, network behavior, credential handling and resistance to indirect injection. Keep known-good checkpoints and never automatically replace the only trusted version.

---

## 10. Imminence Assessment

These ratings are the author's judgment based on the evidence in this report. They are not measured probabilities.

| Threat | Why it matters now or not | Primary mitigations |
|---|---|---|
| Indirect prompt injection | Well-established class; any agent reading untrusted content is exposed | Isolation, approval gates, least privilege |
| Credential and data exfiltration | Requires only outbound access and readable secrets; no privilege needed | Scoped, revocable credentials; egress logging; nothing valuable on the host |
| Supply-chain compromise | Install hooks and trusted extensions run without privilege | Pinning, vetting, disabling install scripts |
| External memory poisoning | Demonstrated in research; depends on persistent memory plus untrusted input | Provenance, trust tiers, scoped and disposable memory |
| Destructive or privileged damage | Mostly accidental; consequences grow with privilege | Snapshots, external recovery, approval gates |
| Persistence via agent configuration | Plausible; memory, skills and rules persist across sessions | Review and version-control agent configuration |
| Firmware-level persistence | Feasible on bare metal with high privilege; no incidents assessed | VMs, verified reflash capability |
| Neural consolidation poisoning | No demonstrated attack; only relevant if the operator trains on agent data | Consolidation auditing and rollback if adopted |

---

## 11. Research Gaps and Open Questions

- How prevalent is memory poisoning outside laboratory settings?
- Can indirect prompt injection reliably influence parameter-level consolidation?
- Can poisoned procedural knowledge survive parameter updates, and does consolidation preserve or transform the trigger?
- Can provenance be maintained through synthetic training-data generation?
- Can consolidated malicious behavior be detected through checkpoint comparison or behavioral testing without knowing the trigger?
- Can machine unlearning reliably remove attacker-influenced behavior?
- How should shared memory be secured in multi-agent systems?
- Can an agent's retrieval and consolidation mechanisms be audited independently of the agent?
- What egress-monitoring techniques can distinguish legitimate from induced agent traffic?
- How should the trust boundary around skills, rules files and tool servers be standardized?

These should be treated as research hypotheses, not established capabilities.

---

## 12. Evidence Assessment

| Claim | Evidence level |
|---|---|
| Agents can be manipulated through content they read | Established class of attack |
| Persistent agent memory can be poisoned | Experimentally demonstrated |
| Poisoning can influence later actions | Experimentally demonstrated |
| Direct memory-database access is unnecessary | Experimentally demonstrated |
| Poisoned experiences can persist across sessions | Experimentally demonstrated |
| Memory poisoning generalizes across memory frameworks | Experimentally demonstrated in the studies cited |
| An unprivileged agent can reach and transmit its account's data | Follows from agent capabilities; widely applicable threat model |
| Malicious packages and extensions can run without privilege | Established for software generally |
| Agent configuration can serve as unprivileged persistence | Plausible threat model |
| Firmware persistence via a privileged agent | Technically feasible; no incidents assessed |
| Neural networks can contain persistent backdoors | Experimentally demonstrated |
| Sleep-style architectures can consolidate knowledge into parameters | Demonstrated as a learning approach |
| Poisoned agent memories can become neural backdoors | Not established |
| Neural consolidation makes forensic attribution harder | Plausible research hypothesis |
| Agent-mediated malware could emerge | Plausible threat model |
| Detection difficulty increases exponentially | Unsupported |

---

## 13. Conclusion

Autonomous agents concentrate authority, untrusted input and memory in one component. The most probable near-term harms are not exotic. They are theft of the credentials and data an agent can already read, delivery of malicious code through packages and extensions, and manipulation through content the agent was always going to ingest. Persistent memory extends the reach of any single successful manipulation beyond the session in which it occurred.

Memory poisoning has experimental support and deserves engineering attention now. Neural-level poisoning through continual learning is a legitimate research question that applies only to systems that train on their own experience, and it has not been shown to occur.

The practical conclusion is architectural. Assume the agent can be manipulated, keep valuable and irrevocable things away from it, enforce boundaries outside the machine it runs on, make its memory inspectable and disposable, and keep a human on the actions that matter. The research challenge that follows is:

> How can an autonomous AI system learn continuously from an untrusted environment while preserving the provenance, auditability and reversibility of everything it learns?

---

## References

1. Chen et al. (2024). *AGENTPOISON: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases.* NeurIPS 2024. https://arxiv.org/abs/2407.12784
2. Dong et al. (2025). *Memory Injection Attacks on LLM Agents via Query-Only Interaction.* NeurIPS 2025. https://proceedings.neurips.cc/paper_files/paper/2025/hash/42a97bbd9844d2bf68596730af80bcdf-Abstract-Conference.html
3. Srivastava and He (2025). *MemoryGraft: Persistent Compromise of LLM Agents via Poisoned Experience Retrieval.* https://arxiv.org/abs/2512.16962
4. Tan and Zhang (2026). *Query-Efficient Memory Injection Attacks on LLM Agents.* Findings of EMNLP 2026. https://aclanthology.org/2026.findings-emnlp.1312/
5. Piehl et al. (2026). *ER-MIA: Black-Box Adversarial Memory Injection Attacks on Long-Term Memory-Augmented Large Language Models.* https://arxiv.org/abs/2602.15344
6. Behrouz, Hashemi and Mirrokni (2026). *Language Models Need Sleep: Learning to Self-Modify and Consolidate Memories.* https://arxiv.org/abs/2606.03979
7. Anthropic (2024). *Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training.* https://arxiv.org/abs/2401.05566

**Research note:** This report distinguishes experimental findings from proposed threat models. Reported attack results are specific to the evaluated systems and experimental conditions and should not be interpreted as real-world compromise probabilities, or as evidence that any particular product or model shares the same vulnerabilities. Imminence ratings are the author's judgment. The threat model in Sections 4 to 6 draws on general security principles and established attack classes rather than on the memory-poisoning studies alone, and the report is not an exhaustive survey of agent security.
