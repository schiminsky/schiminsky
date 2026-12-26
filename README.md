<a href="https://github.com/schiminsky">
  <img src="./assets/banner.png" alt="Castelo medieval em pixel art no alto de um morro, com o nome Claudio Schiminsky Junior. Front-end, e-commerce, React e homebrew de Switch." width="100%">
</a>

<p>
  <a href="https://www.linkedin.com/in/schiminsky"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://x.com/schiminsky"><img src="https://img.shields.io/badge/X-000000?style=flat-square&logo=x&logoColor=white" alt="X"></a>
  <a href="mailto:schiminsky@gmail.com"><img src="https://img.shields.io/badge/E--mail-D14836?style=flat-square&logo=gmail&logoColor=white" alt="E-mail"></a>
  <a href="https://ticoverse.com"><img src="https://img.shields.io/badge/ticoverse.com-E60012?style=flat-square&logo=nintendoswitch&logoColor=white" alt="ticoverse.com"></a>
</p>

Sou o Claudio, desenvolvedor front-end de Poá (SP) com **mais de 5 anos em e-commerce**. Trabalho principalmente com **VTEX IO, FastStore, React e TypeScript**, para clientes de varejo, farmácia, alimentos, moda e clubes de benefícios, em **VTEX e Nuvemshop**. Fora do expediente, faço ferramentas para Windows em Rust e homebrew para Nintendo Switch.

## Open source

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/schiminsky/xiby-shield">🛡️ Xiby Shield</a></h3>
      Painel leve para Windows que <b>troca vários programas pesados de fabricantes por um app só</b>, gastando o mínimo de RAM.
      <ul>
        <li>Temperaturas de CPU (PawnIO / MSR) e GPU (NVML)</li>
        <li>RGB <b>direto no hardware</b> (memórias, GPU via I2C/NvAPI, teclado e mouse Razer), sem OpenRGB nem Synapse</li>
        <li>DPI, macros e modo jogo para teclado e mouse</li>
        <li>RAM por app, git dos projetos, post-its, Spotify, Steam, WSL e console via FTP</li>
      </ul>
      <sub><b>Rust</b> · Slint · Windows · MIT · <b>v0.1.0</b></sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/ticohq/tico">🎮 tico</a></h3>
      Frontend de emulação para Nintendo Switch e desktop (<a href="https://ticoverse.com">ticoverse.com</a>). Colaboro com o time e sou o <b>responsável pela plataforma Windows</b>.
      <ul>
        <li>Módulos de RPG Maker e ScummVM</li>
        <li>Builds, empacotamento e port dos cores para Windows</li>
        <li>Rede social do tico (amigos, feed, posts com prints)</li>
      </ul>
      <sub><b>C/C++</b> · libretro · Switch e desktop · colaborador</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/autorunhq/autorun">🕹️ Autorun</a></h3>
      Jogos de PC (Windows) rodando no Nintendo Switch via wine-nx. Contribuo com correções de compatibilidade de jogos e em issues do repositório oficial.
      <br><br>
      <sub><b>C</b> · Nintendo Switch · contribuidor</sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/schiminsky/metrics-dashboard">📊 Testes de front-end</a></h3>
      Desafios técnicos públicos: <a href="https://github.com/schiminsky/metrics-dashboard">metrics-dashboard</a> (Next.js), <a href="https://github.com/schiminsky/teste-wicomm">teste-wicomm</a> (VTEX IO) e <a href="https://github.com/schiminsky/teste-front-end">teste-front-end</a> (React).
      <br><br>
      <sub><b>TypeScript</b> · SCSS · Next.js · VTEX IO</sub>
    </td>
  </tr>
</table>

## No tico

| | Contribuição |
|---|---|
| **Módulo RPG Maker** | RPG Maker 2000/2003 e XP/VX/VX Ace num homebrew só (`.nro`), com EasyRPG e mkxp-z como cores libretro e o mesmo overlay e navegação dos cores oficiais. Cada jogo é um arquivo na pasta de ROMs, sem configuração manual. Suporte a MV/MZ em andamento, com foco em performance |
| **Módulo ScummVM** | Core libretro compilado para o Switch, com cursor controlado pelo analógico e pela tela de toque, testado em clássicos de point-and-click (em testes com a comunidade) |
| **Versão Windows** | Responsável pela plataforma: builds, empacotamento e port dos cores de emulação |
| **Rede social** | Lista de amigos, feed com abas de amigos e da rede inteira, posts de status com texto e prints, curtidas, comentários e API para postar direto do console |
| **Comunidade** | Builds de teste, coleta de feedback e documentação de dicas e homebrews do ecossistema |

## Engenharia reversa e outros

| | |
|---|---|
| 🐉 **Dragon Quest IX no Switch** | Estudo de descompilação (Ghidra) para levar o jogo de duas telas do DS para uma tela só |
| 🎛️ **stick-fix** | Sysmodule para Switch (libnx) que compensa falhas do analógico |
| 🧱 **Mods de Dragon Quest Builders 2** | Switch e PC: limite de moradores maior |
| ⚔️ **Dungeons of Minsky** | RPG autoral; começou em C++/SDL2 e está sendo refeito em **Godot 4** como ARPG entre Ragnarok e Diablo |

## E-commerce

| | |
|---|---|
| 🚀 **VTEX IO → FastStore (headless)** | Lojas completas em Next.js (home, PLP, PDP, busca, minicart, CMS/Discovery), com PageSpeed/Lighthouse, SEO e GTM |
| 🧩 **Template padrão FastStore** | Uma das lojas virou template reutilizável para novos clientes, com checkout, minha conta, order placed e vouchers integrados |
| 🛒 **Checkout, My Account e Order Placed** | Customizados na VTEX, alinhados ao visual FastStore |
| 📱 **App mobile (React Native + Expo)** | iOS/Android ligado à VTEX: checkout, minha conta, leitor de código, banners/stories, rede credenciada com geolocalização, EAS e Firebase |
| 🎟️ **Cupons e vouchers (Laravel + Docker)** | Webhooks de pedidos da VTEX, vouchers por perfil do carrinho, e-mails transacionais e documentação da API |
| 🎬 **Ingressos** | Fluxos de validade, resgate e aceite de termos (ex.: ingressos de cinema) |
| 🛍️ **Temas Nuvemshop** | Guia de medidas editável pelo admin, cupom em popup promocional, ajustes de PDP e checkout |
| 🌐 **Institucionais e campanhas** | Sites em Next.js + Tailwind e campanhas sazonais (Black Friday, datas comemorativas) em várias lojas VTEX |
| 🔧 **Dia a dia** | Templates de e-mail VTEX, tags de produto, ícones SVG, novos layouts e manutenção de lojas em produção |

## Stack

Front-end primeiro, mas uso a ferramenta que resolve o problema.

| | |
|---|---|
| **Front-end** | <img src="https://skillicons.dev/icons?i=html,css,sass,tailwind,js,ts,react,nextjs,jquery" height="40"> |
| **E-commerce** | ![VTEX IO](https://img.shields.io/badge/VTEX_IO-F71963?style=flat-square&logo=vtex&logoColor=white) ![FastStore](https://img.shields.io/badge/FastStore-F71963?style=flat-square&logo=vtex&logoColor=white) ![Nuvemshop](https://img.shields.io/badge/Nuvemshop-2C3357?style=flat-square) |
| **Mobile e back-end** | <img src="https://skillicons.dev/icons?i=react,androidstudio,firebase,php,laravel,docker" height="40"> ![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white) |
| **Sistemas, jogos e homebrew** | <img src="https://skillicons.dev/icons?i=rust,c,cpp,godot,py,windows,linux" height="40"> ![libnx](https://img.shields.io/badge/Switch_homebrew_(libnx)-E60012?style=flat-square&logo=nintendoswitch&logoColor=white) ![libretro](https://img.shields.io/badge/libretro-000000?style=flat-square&logo=retroarch&logoColor=white) ![Ghidra](https://img.shields.io/badge/Ghidra-CC0000?style=flat-square) |
| **Ferramentas e qualidade** | <img src="https://skillicons.dev/icons?i=git,github,gitlab,bitbucket,vercel,cypress,ubuntu,vscode" height="40"> ![Lighthouse](https://img.shields.io/badge/Lighthouse-F44B21?style=flat-square&logo=lighthouse&logoColor=white) ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white) |
| **Estudando agora** | <img src="https://skillicons.dev/icons?i=nodejs,nestjs,prisma,postgres" height="40"> |

## Vamos conversar

Aberto a projetos de e-commerce e front-end, e sempre a fim de trocar ideia sobre homebrew. Me chama no [LinkedIn](https://www.linkedin.com/in/schiminsky) ou por [e-mail](mailto:schiminsky@gmail.com).
