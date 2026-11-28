---
layout: default
title: "Horizon Summary: 2026-11-28 (EN)"
date: 2026-11-28
lang: en
---

> From 67 items, 2 important content pieces were selected

---

**Technology News**
1. [Unkernel: A Real Linux Kernel Compiled to WebAssembly](#item-tech-news-1) ⭐️ 7.0/10
2. [Malicious GGUF Models on Hugging Face Reportedly Reached 2,400 Victims](#item-tech-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Unkernel: A Real Linux Kernel Compiled to WebAssembly](https://unkernel.dev/) ⭐️ 7.0/10

Unkernel is a project that compiles a real Linux kernel to WebAssembly so it can run in a web browser. The supplied material is only the project page link and community comments, with no technical documentation, so its architecture, limitations, and performance are not verified here. Commenters describe fast startup and Wayland compositor performance, but these are informal reports rather than measured results.

hackernews · nreece · Nov 28, 03:19 · [Discussion](https://news.ycombinator.com/item?id=50674218)

**「Background」** WebAssembly is a binary format that browsers can execute, and unkernel uses it to run the Linux kernel itself rather than a separate emulator. According to the project&\#x27;s GitHub README, unkernel is Linux 7.x built as a single Wasm module with a real MMU, so syscalls, the scheduler, memory management, ext4, and TCP/IP are compiled kernel code. A third-party directory listing describes the build as Linux 7.3 running unmodified arm64 Debian and Alpine programs in the browser, a Node CLI, or a TypeScript SDK.

**「Practical implication」** Developers can potentially build browser-hosted Linux environments on top of it, as one commenter did with a derivative project at unlab.run. Whether it suits a given use depends on details, such as supported hardware and licensing, that the supplied material does not cover.

**「Community discussion」** Commenters praised the startup speed and Wayland compositor performance from their own experience, and one suggested browser-based Windows programs with WebUSB access as a use case, which remains speculative. Another commenter noted that Gary Bernhardt&\#x27;s 2014 PyCon talk, &quot;The Birth and Death of JavaScript,&quot; anticipated this kind of development.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://www.ithub.directory/virtualization-vdi/unkernel">unkernel: Linux kernel compiled to WebAssembly | iThub</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux kernel`, `#browser virtualization`, `#systems programming`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Malicious GGUF Models on Hugging Face Reportedly Reached 2,400 Victims](https://malspark.com/blog/malicious-gguf-models-hugging-face/) ⭐️ 7.0/10

Security vendor Malspark reports that malicious GGUF model files on Hugging Face affected about 2,400 users. The source article was not available for this analysis, so the victim count and the exact mechanism are unverified and rest on the headline and reader comments. Commenters describe the payload as hidden prompt-injection content in a chat template metadata file rather than poisoned model weights.

hackernews · homarp · Nov 28, 11:57 · [Discussion](https://news.ycombinator.com/item?id=50676752)

**「GGUF 聊天模板的已知攻击面」** A GGUF file packages model weights together with metadata, and its \`tokenizer.chat\_template\` field holds a Jinja2 template that formats prompts before inference, so text in that field is not inert data. Malspark&\#x27;s analysis says data can be hidden in GGUF files in more than one place, and real malware has used at least two of them. The same chat-template route was already shown to be dangerous: a public Hugging Face proof-of-concept placed a malicious Jinja2 payload in a GGUF&\#x27;s chat template and a custom metadata key, and SGLang&\#x27;s CVE-2026-5760 \(CVSS 9.8\) allowed remote code execution through a malicious GGUF chat template.

**「Practical Risk」** If the commenters&\#x27; description holds, people who download GGUF models and load their chat templates without inspection could have hidden instructions passed to any agent or tool that uses the model. Inspecting template and metadata files before use and running models in an isolated environment with limited permissions would reduce that exposure.

**「Community Discussion」** Commenters disagree on the scope of the threat: one argues that a system exploited this way was already insecure and that sandboxing is the only reliable defense, while another notes that the same technique could be encoded directly in weights, which are hard to audit. A third commenter asks whether metadata-based payloads are cheaper to deploy and easier to detect than weight poisoning, but no one in the thread offers verified detection data.

<details><summary>References</summary>
<ul>
<li><a href="https://malspark.com/blog/malicious-gguf-models-hugging-face/">GGUF LLM Models with Hidden Malware on Hugging ... | Malspark</a></li>
<li><a href="https://huggingface.co/Damir2024/Malicious-gguf-poc">Damir2024/ Malicious - gguf -poc · Hugging Face</a></li>
<li><a href="https://thehackernews.com/2026/04/sglang-cve-2026-5760-cvss-98-enables.html">SGLang CVE-2026-5760 (CVSS 9.8) Enables RCE via Malicious ...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#supply chain security`, `#Hugging Face`, `#GGUF models`, `#prompt injection`

---