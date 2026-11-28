---
layout: default
title: "Horizon Summary: 2026-11-28 (EN)"
date: 2026-11-28
lang: en
---

> From 67 items, 1 important content pieces were selected

---

**Technology News**
1. [Unkernel: Real Linux Kernel Compiled to WebAssembly for Browsers](#item-tech-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Unkernel: Real Linux Kernel Compiled to WebAssembly for Browsers](https://unkernel.dev/) ⭐️ 7.0/10

Unkernel is a project, presented on its homepage, that compiles a real Linux kernel to WebAssembly so it can run inside a web browser. The supplied item contains only the title, the project URL, and community comments, with no source article, architecture details, supported features, or measured benchmarks. Claims about startup speed and graphics performance therefore come from commenters rather than from documented results.

hackernews · nreece · Nov 28, 03:19 · [Discussion](https://news.ycombinator.com/item?id=50674218)

**「Background」** WebAssembly is a binary instruction format that browsers and other hosts can run in a sandbox, so compiling a kernel to it lets Linux run inside a web page instead of on a virtual machine. According to the project&\#x27;s GitHub README, unkernel is Linux 7.x built as a single wasm module with a real MMU, so syscalls, scheduling, memory management, ext4, and TCP/IP are compiled rather than emulated. Its npm package, version 0.2.0-261125-cec0a49, says it can boot Alpine, Debian, or a custom aarch64 Linux userland in Node or the browser.

**「Community discussion」** One commenter, gregbell, reported that the project starts up quickly and that Wayland compositor performance is strong, and built a related project on top of it. Other commenters suggested possible uses such as running Windows programs in the browser and giving students Linux environments, and one linked a 2014 talk that anticipated this kind of approach.

<details><summary>References</summary>
<ul>
<li><a href="https://unkernel.dev/">unkernel</a></li>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://www.npmjs.com/package/unkernel">unkernel - npm</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux kernel`, `#browser virtualization`, `#systems programming`, `#open source`

---