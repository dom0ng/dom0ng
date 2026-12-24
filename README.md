<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark-en.svg">
  <img alt="dom0ng — Justin Lin, Red Team | Hardware &amp; Software &amp; Digital Architect" src="assets/banner-light-en.svg" width="100%">
</picture>

<p align="center"><b>English</b> · <a href="README.fr.md"><b>Français</b></a></p>

<table align="center">
  <tr>
    <td width="50%" align="center" height="48"><a href="https://cypherconcept.com"><img src="assets/badges/link-cypher.svg" height="28" align="middle" alt="CypherConcept: software and hardware development & security"></a></td>
    <td width="50%" align="center" height="48"><img src="assets/badges/link-devsec-en.svg" height="28" align="middle" alt="Focus: software and hardware + cyber"></td>
  </tr>
</table>

## About

**Hey i'm JustinY.** — aka `dom0ng`. *Just a technology enthusiast. Verilog is fun.*

- I'm passionate about technology and **constantly exploring how things truly work under the hood.**
- I’ve spent years delving into game analysis, reverse engineering, and memory analysis, **aiming to understand—and sometimes circumvent—obscure or questionable tactics and mechanisms used by certain companies.**
- I'm a **self-taught developer**, drawing knowledge from both the **internet and 42 School** : I believe the **best way to learn is by doing—and occasionally breaking things.**
- I happily **stand on the shoulders of giants.** Many tools I use are crafted by developers far more skilled than me. : Embracing the **"skid"** label isn’t a weakness—it's a **drive to learn, improve, and contribute back.**
- I’m always open to collaboration and **believe deeply that sharing knowledge benefits everyone.**
- Special **thanks to the open-source community**, your code and generosity have been invaluable. Every contribution you’ve made might be the **breakthrough and equalizer for someone like me.** There’s a **special place in my heart for all of you!**

I value **truth, transparency, and open knowledge.**
I stand firmly against **propaganda, misinformation, and deceit.**

**Everyone should have access to accurate information online.**
God bless the open-source community.

> *"It's never too late to learn."* (Shout-out to a wise friend from **Finland**.)

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/circuit.svg">
  <img src="assets/anim/circuit.svg" width="100%" alt="">
</picture>

## Old but gold

<table>
<tr>
<td width="50%" valign="top">

### FPGA firmware — the `pcileech-*` family
**Cards that look like ordinary hardware, with a research platform inside**<br/>
<sub>Verilog · based on <a href="https://github.com/ufrisk/pcileech-fpga">pcileech-fpga</a> (ufrisk)</sub>

PCIe "emulation" covers HD multimedia capture, Wi-Fi, audio, card readers, modems and serial ports. Private variants include SATA, xHCI, NVMe and bridge.

These projects may be dated, but I wrote the firmware and documentation by hand, back when AI was still a mirage. The cards **mimic the devices** rather than reproduce all their functions. For a full implementation in silicon → www.placeholder.wwww

</td>
<td width="50%" valign="top">

### CypherConcept
**Software development & security**<br/>
<sub><a href="https://cypherconcept.com">cypherconcept.com</a></sub>

We build the product, we prove it holds.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/terminal-en.svg">
  <img src="assets/anim/terminal-en.svg" width="100%" alt="CypherConcept — software, hardware and security">
</picture>

</td>
</tr>
</table>

---

## Pinned but outdated project

<table align="center">
  <thead>
    <tr>
      <th colspan="2">Project</th>
      <th>What it does</th>
      <th>Stack</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="24%"><a href="https://github.com/dom0ng/pcileech-wifi-v2"><b>pcileech-wifi-v2</b></a></td>
      <td align="center" valign="middle" width="56" height="56"><img src="assets/logos/pcileech-wifi-v2.svg" width="40" height="40" align="middle" alt=""></td>
      <td>FPGA firmware: PCIe "emulation" of a Wi-Fi adapter (D-Link DWA-556 Xtreme N) with PCILeech built in.</td>
      <td align="center" width="14%">Verilog</td>
    </tr>
    <tr>
      <td width="24%"><a href="https://github.com/dom0ng/pcileech-multimedia-hd"><b>pcileech-multimedia-hd</b></a></td>
      <td align="center" valign="middle" width="56" height="56"><img src="assets/logos/pcileech-multimedia-hd.svg" width="40" height="40" align="middle" alt=""></td>
      <td>FPGA firmware: PCIe "emulation" of an HD multimedia capture card with PCILeech built in.</td>
      <td align="center" width="14%">Verilog · Artix-7</td>
    </tr>
    <tr>
      <td width="24%"><a href="https://github.com/dom0ng/pcileech-audio"><b>pcileech-audio</b></a></td>
      <td align="center" valign="middle" width="56" height="56"><img src="assets/logos/pcileech-audio.svg" width="40" height="40" align="middle" alt=""></td>
      <td>FPGA firmware: PCIe "emulation" of an audio controller (Creative SB Recon3D) with PCILeech built in.</td>
      <td align="center" width="14%">Verilog</td>
    </tr>
    <tr>
      <td width="24%"><a href="https://github.com/dom0ng/pcileech-cardreader"><b>pcileech-cardreader</b></a></td>
      <td align="center" valign="middle" width="56" height="56"><img src="assets/logos/pcileech-cardreader.svg" width="40" height="40" align="middle" alt=""></td>
      <td>FPGA firmware: PCIe "emulation" of an SD card reader (Alcor Micro) with PCILeech built in.</td>
      <td align="center" width="14%">Verilog</td>
    </tr>
    <tr>
      <td width="24%"><a href="https://github.com/dom0ng/pcileech-modem"><b>pcileech-modem</b></a></td>
      <td align="center" valign="middle" width="56" height="56"><img src="assets/logos/pcileech-modem.svg" width="40" height="40" align="middle" alt=""></td>
      <td>FPGA firmware: PCIe "emulation" of a modem (Lucent PCI-SV92EX) with PCILeech built in.</td>
      <td align="center" width="14%">Verilog</td>
    </tr>
    <tr>
      <td width="24%"><a href="https://github.com/dom0ng/map1202"><b>map1202</b></a></td>
      <td align="center" valign="middle" width="56" height="56"><img src="assets/logos/map1202.svg" width="40" height="40" align="middle" alt=""></td>
      <td><em>Never buy an overpriced, spoofable SSD from competitors again or mess with RAID0</em></td>
      <td align="center" width="14%"></td>
    </tr>
  </tbody>
</table>

Unreleased project : `pcileech-sata`, `pcileech-xhci`, `pcileech-nvme`, `pcileech-bridge`.

---

## 42 School

<table align="center">
  <thead>
    <tr>
      <th colspan="2">Project</th>
      <th>What it does</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="24%"><a href="https://github.com/dom0ng/libft"><b>libft</b></a></td>
      <td align="center" valign="middle" width="56" height="56"><img src="assets/logos/libft.svg" width="40" height="40" align="middle" alt=""></td>
      <td>Reimplementation of Standard C Library functions, and more.<br/>Using external lib was forbidden at this school, if you wanted to do something, you must recode it/paste it.</td>
    </tr>
  </tbody>
</table>

---

## Stack

<table align="center">
  <tr>
    <td align="center" valign="middle" width="24%">
      <b>Hardware</b><br/>
      <picture>
        <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/logic.svg">
        <img src="assets/anim/logic.svg" width="116" alt="">
      </picture>
    </td>
    <td align="center" valign="middle">
      <table>
        <tr>
          <td align="center" width="33%"><img src="assets/badges/verilog.svg" height="24" align="middle" alt="Verilog"></td>
          <td align="center" width="33%"><img src="assets/badges/fpga.svg" height="24" align="middle" alt="FPGA"></td>
          <td align="center" width="33%"><img src="assets/badges/pcie.svg" height="24" align="middle" alt="PCIe / DMA"></td>
        </tr>
      </table>
      <sub>RTL/Verilog · DMA · PCIe</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="middle" width="24%">
      <b>Low-level</b><br/>
      <picture>
        <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/low-level.svg">
        <img src="assets/anim/low-level.svg" width="116" alt="">
      </picture>
    </td>
    <td align="center" valign="middle">
      <table>
        <tr>
          <td align="center" width="110"><img src="assets/badges/c.svg" height="24" align="middle" alt="C"></td>
          <td align="center" width="110"><img src="assets/badges/asm-en.svg" height="24" align="middle" alt="ASM (Assembly language)"></td>
          <td align="center" width="110"><img src="assets/badges/bios-uefi-en.svg" height="24" align="middle" alt="BIOS/UEFI"></td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td align="center" valign="middle" width="24%">
      <b>Software</b><br/>
      <picture>
        <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/code.svg">
        <img src="assets/anim/code.svg" width="116" alt="">
      </picture>
    </td>
    <td align="center" valign="middle">
      <table>
        <tr>
          <td align="center" width="33%"><img src="assets/badges/cpp17-en.svg" height="24" align="middle" alt="C++17"></td>
          <td align="center" width="33%"><img src="assets/badges/cpp20-en.svg" height="24" align="middle" alt="C++20"></td>
          <td align="center" width="33%"><img src="assets/badges/python.svg" height="24" align="middle" alt="Python"></td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td align="center" valign="middle" width="24%">
      <b>Systems</b><br/>
      <picture>
        <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/systems.svg">
        <img src="assets/anim/systems.svg" width="116" alt="">
      </picture>
    </td>
    <td align="center" valign="middle">
      <table>
        <tr>
          <td align="center" width="33%"><img src="assets/badges/linux.svg" height="24" align="middle" alt="Linux"></td>
          <td align="center" width="33%"><img src="assets/badges/windows10-en.svg" height="24" align="middle" alt="Windows 10"></td>
          <td align="center" width="33%"><img src="assets/badges/windows11-en.svg" height="24" align="middle" alt="Windows 11"></td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td align="center" valign="middle" width="24%">
      <b>Web</b><br/>
      <picture>
        <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/web.svg">
        <img src="assets/anim/web.svg" width="116" alt="">
      </picture>
    </td>
    <td align="center" valign="middle">
      <table>
        <tr>
          <td align="center" colspan="3"><img src="assets/badges/typescript.svg" height="24" align="middle" alt="TypeScript"></td>
          <td align="center" colspan="3"><img src="assets/badges/react.svg" height="24" align="middle" alt="React"></td>
          <td align="center" colspan="3"><img src="assets/badges/node.svg" height="24" align="middle" alt="Node.js"></td>
          <td align="center" colspan="3"><img src="assets/badges/git.svg" height="24" align="middle" alt="Git"></td>
        </tr>
        <tr>
          <td align="center" colspan="4"><img src="assets/badges/mullvad-en.svg" height="24" align="middle" alt="Mullvad"></td>
          <td align="center" colspan="4"><img src="assets/badges/cloudflare-en.svg" height="24" align="middle" alt="Cloudflare"></td>
          <td align="center" colspan="4"><img src="assets/badges/aws-en.svg" height="24" align="middle" alt="Amazon Web Services (AWS)"></td>
        </tr>
      </table>
      <sub>Both domain sites: React 19 · Vite 8 · Hono 4 · Zod 4 · YAML, no database</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="middle" width="24%">
      <b>AI tooling</b><br/>
      <picture>
        <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/ai.svg">
        <img src="assets/anim/ai.svg" width="116" alt="">
      </picture>
    </td>
    <td align="center" valign="middle">
      <table>
        <tr>
          <td align="center" width="25%"><img src="assets/badges/codex-en.svg" height="24" align="middle" alt="Codex"></td>
          <td align="center" width="25%"><img src="assets/badges/claude-code-en.svg" height="24" align="middle" alt="Claude Code"></td>
          <td align="center" width="25%"><img src="assets/badges/openrouter-en.svg" height="24" align="middle" alt="OpenRouter"></td>
          <td align="center" width="25%"><img src="assets/badges/omp-en.svg" height="24" align="middle" alt="OMP"></td>
        </tr>
        <tr>
          <td align="center" width="25%"><img src="assets/badges/crowbot-en.svg" height="24" align="middle" alt="Crowbot"></td>
          <td align="center" width="25%"><img src="assets/badges/deepseek-en.svg" height="24" align="middle" alt="DeepSeek"></td>
          <td align="center" width="25%"><img src="assets/badges/muse-en.svg" height="24" align="middle" alt="Muse"></td>
          <td align="center" width="25%"><img src="assets/badges/nvidia-en.svg" height="24" align="middle" alt="Nvidia"></td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td align="center" valign="middle" width="24%">
      <b>Security &amp; reversing</b><br/>
      <picture>
        <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/memory.svg">
        <img src="assets/anim/memory.svg" width="116" alt="">
      </picture>
    </td>
    <td align="center" valign="middle">
      <table>
        <tr>
          <td align="center" colspan="3"><img src="assets/badges/reverse.svg" height="24" align="middle" alt="Reverse engineering"></td>
          <td align="center" colspan="3"><img src="assets/badges/reversing-en.svg" height="24" align="middle" alt="Memory analysis"></td>
        </tr>
        <tr>
          <td align="center" colspan="2"><img src="assets/badges/windbg-en.svg" height="24" align="middle" alt="WinDbg"></td>
          <td align="center" colspan="2"><img src="assets/badges/ida-en.svg" height="24" align="middle" alt="IDA"></td>
          <td align="center" colspan="2"><img src="assets/badges/ila-en.svg" height="24" align="middle" alt="ILA"></td>
        </tr>
      </table>
      <sub>Defensive/legal research · understanding abusive mechanisms in order to work around them knowingly</sub>
    </td>
  </tr>
</table>

<details open>
<summary><b>Principles</b></summary>
<br/>

- *I don't reinvent the wheel (yet).*
- Math and logic are never perfect — always improving.
- Greetings from **Talented Paster**

![Steam — Vivado Design Suite: Recent Activity](assets/anim/vivado-steam.svg)

</details>

---

## Stats

<table align="center">
  <tr>
    <td width="56%" align="center" valign="middle">
      <img src="https://github-readme-stats.vercel.app/api?username=dom0ng&amp;show_icons=true&amp;theme=tokyonight&amp;hide_border=true" width="100%" alt="GitHub stats for dom0ng">
    </td>
    <td width="44%" align="center" valign="middle">
      <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=dom0ng&amp;layout=compact&amp;theme=tokyonight&amp;hide_border=true" width="100%" alt="Most used languages by dom0ng">
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="https://github-readme-streak-stats.herokuapp.com/?user=dom0ng&amp;theme=tokyonight&amp;hide_border=true" alt="GitHub contribution streak for dom0ng">
    </td>
  </tr>
</table>

---

<p align="center">
  <sub>Lens, France · <a href="https://cypherconcept.com">cypherconcept.com</a></sub>
</p>
