<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="dom0ng — Justin Lin, Red Team | Hardware, Software &amp; Architecte Digital" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center"><a href="README.md"><b>English</b></a> · <b>Français</b></p>

<table align="center">
  <tr>
    <td width="50%" align="center" height="48"><a href="https://cypherconcept.com"><img src="assets/badges/link-cypher.svg" height="28" align="middle" alt="CypherConcept : développement logiciel & matériel et sécurité"></a></td>
    <td width="50%" align="center" height="48"><img src="assets/badges/link-devsec.svg" height="28" align="middle" alt="Focus : logiciel et matériel + cyber"></td>
  </tr>
</table>

## À propos

**Salut, moi c'est JustinY.** — aka `dom0ng`. *Just a technology enthusiast. Verilog is fun.*

- Je suis passionné de technologie et j'**explore constamment comment les choses fonctionnent vraiment sous le capot.**
- J'ai passé des années plongé dans l’analyse de jeux vidéo, le reverse engineering et l'analyse mémoire, avec pour but de **comprendre — et parfois contourner — les tactiques et mécanismes obscurs ou discutables utilisés par certaines entreprises.**
- Je suis un **développeur autodidacte**, formé par **internet et 42 School** : je crois que la **meilleure façon d'apprendre, c'est en faisant — et occasionally en cassant des choses.**
- Je me tiens volontiers **sur les épaules de géants.** Beaucoup d'outils que j'utilise sont faits par des développeurs bien plus doués que moi. Assumer l'étiquette **"skid"** n'est pas une faiblesse — c'est un **moteur pour apprendre, m'améliorer et contribuer en retour.**
- Je suis toujours ouvert à la collaboration et **je crois profondément que partager les connaissances profite à tout le monde.**
- Un **merci spécial à la communauté open-source** : votre code et votre générosité ont été inestimables. Chaque contribution que vous avez faite pourrait être la **percée et l'égaliseur pour quelqu'un comme moi.** Il y a une place spéciale dans mon cœur pour vous toutes et tous !

Je tiens à la **vérité, la transparence et le savoir ouvert.**
Je m'oppose fermement à la **propagande, la désinformation et la tromperie.**

**Tout le monde devrait avoir accès à une information juste en ligne.**
God bless the open-source community.

> *"It's never too late to learn."* (Clin d'œil à un ami sage de **Finlande**.)

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/circuit.svg">
  <img src="assets/anim/circuit.svg" width="100%" alt="">
</picture>

## Old but gold

<table>
<tr>
<td width="50%" valign="top">

### Firmware FPGA — la famille `pcileech-*`
**Des cartes qui ressemblent à du matériel banal, avec une plateforme de recherche dedans**<br/>
<sub>Verilog · basé sur <a href="https://github.com/ufrisk/pcileech-fpga">pcileech-fpga</a> (ufrisk)</sub>

L’« émulation » PCIe couvre l’acquisition multimédia HD, le Wi-Fi, l’audio, les lecteurs de cartes, les modems et les ports série. Les variantes privées incluent SATA, xHCI, NVMe et bridge.

Ces projets sont peut-être datés, mais j’ai tout fait à la main, documentation comprise, à une époque où l’IA n’était qu’un mirage. Les cartes **imitent les périphériques** sans en reproduire toutes les fonctions. Pour une implémentation complète sur silicium → www.placeholder.wwww

</td>
<td width="50%" valign="top">

### CypherConcept
**Développement logiciel & sécurité**<br/>
<sub><a href="https://cypherconcept.com">cypherconcept.com</a></sub>

On code le produit, on prouve qu'il tient.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/terminal.svg">
  <img src="assets/anim/terminal.svg" width="100%" alt="CypherConcept — logiciel, matériel et sécurité">
</picture>

</td>
</tr>
</table>

---

## Projets épinglés mais datés

<table align="center">
  <thead>
    <tr>
      <th colspan="2">Projet</th>
      <th>Ce que ça fait</th>
      <th>Stack</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="24%"><a href="https://github.com/dom0ng/pcileech-wifi-v2"><b>pcileech-wifi-v2</b></a></td>
      <td align="center" valign="middle" width="56" height="56"><img src="assets/logos/pcileech-wifi-v2.svg" width="40" height="40" align="middle" alt=""></td>
      <td>Firmware FPGA : « émulation » PCIe d’un adaptateur Wi-Fi (D-Link DWA-556 Xtreme N) avec PCILeech intégré.</td>
      <td align="center" width="14%">Verilog</td>
    </tr>
    <tr>
      <td width="24%"><a href="https://github.com/dom0ng/pcileech-multimedia-hd"><b>pcileech-multimedia-hd</b></a></td>
      <td align="center" valign="middle" width="56" height="56"><img src="assets/logos/pcileech-multimedia-hd.svg" width="40" height="40" align="middle" alt=""></td>
      <td>Firmware FPGA : « émulation » PCIe d’une carte d’acquisition multimédia HD avec PCILeech intégré.</td>
      <td align="center" width="14%">Verilog · Artix-7</td>
    </tr>
    <tr>
      <td width="24%"><a href="https://github.com/dom0ng/pcileech-audio"><b>pcileech-audio</b></a></td>
      <td align="center" valign="middle" width="56" height="56"><img src="assets/logos/pcileech-audio.svg" width="40" height="40" align="middle" alt=""></td>
      <td>Firmware FPGA : « émulation » PCIe d’un contrôleur audio (Creative SB Recon3D) avec PCILeech intégré.</td>
      <td align="center" width="14%">Verilog</td>
    </tr>
    <tr>
      <td width="24%"><a href="https://github.com/dom0ng/pcileech-cardreader"><b>pcileech-cardreader</b></a></td>
      <td align="center" valign="middle" width="56" height="56"><img src="assets/logos/pcileech-cardreader.svg" width="40" height="40" align="middle" alt=""></td>
      <td>Firmware FPGA : « émulation » PCIe d’un lecteur de cartes SD (Alcor Micro) avec PCILeech intégré.</td>
      <td align="center" width="14%">Verilog</td>
    </tr>
    <tr>
      <td width="24%"><a href="https://github.com/dom0ng/pcileech-modem"><b>pcileech-modem</b></a></td>
      <td align="center" valign="middle" width="56" height="56"><img src="assets/logos/pcileech-modem.svg" width="40" height="40" align="middle" alt=""></td>
      <td>Firmware FPGA : « émulation » PCIe d’un modem (Lucent PCI-SV92EX) avec PCILeech intégré.</td>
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

Projets non publiés : `pcileech-sata`, `pcileech-xhci`, `pcileech-nvme`, `pcileech-bridge`.

---

## 42 School

<table align="center">
  <thead>
    <tr>
      <th colspan="2">Projet</th>
      <th>Ce que ça fait</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="24%"><a href="https://github.com/dom0ng/libft"><b>libft</b></a></td>
      <td align="center" valign="middle" width="56" height="56"><img src="assets/logos/libft.svg" width="40" height="40" align="middle" alt=""></td>
      <td>Réimplémentation de fonctions de la bibliothèque C standard, et plus.<br/>Les librairies externes étaient interdites dans cette école : si tu voulais faire quelque chose, tu devais le recoder / le copier-coller.</td>
    </tr>
  </tbody>
</table>

---

## Stack

<table align="center">
  <tr>
    <td align="center" valign="middle" width="24%">
      <b>Matériel</b><br/>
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
      <b>Bas niveau</b><br/>
      <picture>
        <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/low-level.svg">
        <img src="assets/anim/low-level.svg" width="116" alt="">
      </picture>
    </td>
    <td align="center" valign="middle">
      <table>
        <tr>
          <td align="center" width="110"><img src="assets/badges/c.svg" height="24" align="middle" alt="C"></td>
          <td align="center" width="110"><img src="assets/badges/asm.svg" height="24" align="middle" alt="ASM (Assembleur)"></td>
          <td align="center" width="110"><img src="assets/badges/bios-uefi.svg" height="24" align="middle" alt="BIOS/UEFI"></td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td align="center" valign="middle" width="24%">
      <b>Logiciel</b><br/>
      <picture>
        <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/code.svg">
        <img src="assets/anim/code.svg" width="116" alt="">
      </picture>
    </td>
    <td align="center" valign="middle">
      <table>
        <tr>
          <td align="center" width="33%"><img src="assets/badges/cpp17.svg" height="24" align="middle" alt="C++17"></td>
          <td align="center" width="33%"><img src="assets/badges/cpp20.svg" height="24" align="middle" alt="C++20"></td>
          <td align="center" width="33%"><img src="assets/badges/python.svg" height="24" align="middle" alt="Python"></td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td align="center" valign="middle" width="24%">
      <b>Systèmes</b><br/>
      <picture>
        <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/systems.svg">
        <img src="assets/anim/systems.svg" width="116" alt="">
      </picture>
    </td>
    <td align="center" valign="middle">
      <table>
        <tr>
          <td align="center" width="33%"><img src="assets/badges/linux.svg" height="24" align="middle" alt="Linux"></td>
          <td align="center" width="33%"><img src="assets/badges/windows10.svg" height="24" align="middle" alt="Windows 10"></td>
          <td align="center" width="33%"><img src="assets/badges/windows11.svg" height="24" align="middle" alt="Windows 11"></td>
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
          <td align="center" colspan="4"><img src="assets/badges/mullvad.svg" height="24" align="middle" alt="Mullvad"></td>
          <td align="center" colspan="4"><img src="assets/badges/cloudflare.svg" height="24" align="middle" alt="Cloudflare"></td>
          <td align="center" colspan="4"><img src="assets/badges/aws.svg" height="24" align="middle" alt="Amazon Web Services (AWS)"></td>
        </tr>
      </table>
      <sub>Sites des deux domaines : React 19 · Vite 8 · Hono 4 · Zod 4 · YAML sans BDD</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="middle" width="24%">
      <b>Outils IA</b><br/>
      <picture>
        <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/ai.svg">
        <img src="assets/anim/ai.svg" width="116" alt="">
      </picture>
    </td>
    <td align="center" valign="middle">
      <table>
        <tr>
          <td align="center" width="25%"><img src="assets/badges/codex.svg" height="24" align="middle" alt="Codex"></td>
          <td align="center" width="25%"><img src="assets/badges/claude-code.svg" height="24" align="middle" alt="Claude Code"></td>
          <td align="center" width="25%"><img src="assets/badges/openrouter.svg" height="24" align="middle" alt="OpenRouter"></td>
          <td align="center" width="25%"><img src="assets/badges/omp.svg" height="24" align="middle" alt="OMP"></td>
        </tr>
        <tr>
          <td align="center" width="25%"><img src="assets/badges/crowbot.svg" height="24" align="middle" alt="Crowbot"></td>
          <td align="center" width="25%"><img src="assets/badges/deepseek.svg" height="24" align="middle" alt="DeepSeek"></td>
          <td align="center" width="25%"><img src="assets/badges/muse.svg" height="24" align="middle" alt="Muse"></td>
          <td align="center" width="25%"><img src="assets/badges/nvidia.svg" height="24" align="middle" alt="Nvidia"></td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td align="center" valign="middle" width="24%">
      <b>Sécurité &amp; reverse</b><br/>
      <picture>
        <source media="(prefers-reduced-motion: reduce)" srcset="assets/still/memory.svg">
        <img src="assets/anim/memory.svg" width="116" alt="">
      </picture>
    </td>
    <td align="center" valign="middle">
      <table>
        <tr>
          <td align="center" colspan="3"><img src="assets/badges/reverse.svg" height="24" align="middle" alt="Reverse engineering"></td>
          <td align="center" colspan="3"><img src="assets/badges/reversing.svg" height="24" align="middle" alt="Analyse mémoire"></td>
        </tr>
        <tr>
          <td align="center" colspan="2"><img src="assets/badges/windbg.svg" height="24" align="middle" alt="WinDbg"></td>
          <td align="center" colspan="2"><img src="assets/badges/ida.svg" height="24" align="middle" alt="IDA"></td>
          <td align="center" colspan="2"><img src="assets/badges/ila.svg" height="24" align="middle" alt="ILA"></td>
        </tr>
      </table>
      <sub>Recherche défensive/légale · comprendre les mécanismes abusifs pour les contourner en connaissance de cause</sub>
    </td>
  </tr>
</table>

<details open>
<summary><b>Principes</b></summary>
<br/>

- *I don't reinvent the wheel (yet).*
- Les maths et la logique ne sont jamais parfaites — toujours en progrès.
- Salutations de **Talented Paster**

![Steam — Vivado Design Suite: Recent Activity](assets/anim/vivado-steam.svg)

</details>

---

## Statistiques

<table align="center">
  <tr>
    <td width="56%" align="center" valign="middle">
      <img src="https://github-readme-stats.vercel.app/api?username=dom0ng&amp;show_icons=true&amp;theme=tokyonight&amp;hide_border=true&amp;locale=fr" width="100%" alt="Statistiques GitHub de dom0ng">
    </td>
    <td width="44%" align="center" valign="middle">
      <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=dom0ng&amp;layout=compact&amp;theme=tokyonight&amp;hide_border=true&amp;locale=fr" width="100%" alt="Langages les plus utilisés par dom0ng">
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="https://github-readme-streak-stats.herokuapp.com/?user=dom0ng&amp;theme=tokyonight&amp;hide_border=true&amp;locale=fr" alt="Séries de contributions GitHub de dom0ng">
    </td>
  </tr>
</table>

---

<p align="center">
  <sub>Lens, France · <a href="https://cypherconcept.com">cypherconcept.com</a></sub>
</p>
