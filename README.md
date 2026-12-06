<h1 align="center">João Henrique Meurer</h1>
<p align="center">Desenvolvedor Protheus · ADVPL/TLPP · Integrações · Full Stack</p>

<p align="center">
  <a href="https://www.linkedin.com/in/joaomeurer"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:jbameurer@gmail.com"><img src="https://img.shields.io/badge/E--mail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail"></a>
</p>

---

### Sobre

Desenvolvo para o **TOTVS Protheus** e para tudo o que precisa conversar com ele: rotinas e APIs REST em **ADVPL/TLPP**, integrações em **Node.js** com **Oracle**, front-ends em **Angular + PO UI** e apps para coletores de dados em **.NET MAUI**. Trabalho tanto em sistemas legados quanto em projetos novos, do levantamento de requisitos ao deploy.

---

### Tecnologias

![ADVPL](https://img.shields.io/badge/ADVPL-003B73?style=for-the-badge)
![TLPP](https://img.shields.io/badge/TLPP-003B73?style=for-the-badge)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![PO UI](https://img.shields.io/badge/PO_UI-0C9ABE?style=for-the-badge)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

### O que já construí profissionalmente

<sub>Projetos internos com código privado. Descrevo só o tipo de solução e a stack.</sub>

| Solução | O que faz | Stack |
|---|---|---|
| **Integração ERP ↔ plataforma de compras** | API REST que sincroniza pedidos e cotações entre o Protheus e um sistema externo, com lançamento automático no ERP | Node.js, Express, Oracle |
| **Fila assíncrona API → ERP** | API grava a solicitação numa fila e um job TLPP executa as rotinas padrão via MsExecAuto, devolvendo o status para o cliente | Node.js, TLPP, Oracle |
| **App para coletores de dados** 🚧 *em andamento* | App para coletores Android de expedição/recebimento, que vai substituir as telas Telnet do ACD | .NET MAUI, Node.js, Oracle |
| **Painéis web integrados ao ERP** | Dashboards e telas operacionais consumindo REST do Protheus, com atualização automática | Angular, PO UI, TLPP |
| **Portal web corporativo** | Manutenção e novas funcionalidades em portal de clientes e vendedores | PHP, React, Oracle |
| **Customizações Protheus** | Relatórios, validações, pontos de entrada, etiquetas e jobs agendados | ADVPL, TLPP, SQL |

---

### Projetos públicos

| Projeto | O que mostra |
|---|---|
| [**protheus-queue-bridge**](https://github.com/JHMEURER/protheus-queue-bridge) | Fila assíncrona entre APIs externas e o Protheus (MsExecAuto): idempotência, workers concorrentes com `SKIP LOCKED`, retentativa com backoff e job TLPP. Roda com Docker, sem Protheus. |
| [**protheus-queue-monitor**](https://github.com/JHMEURER/protheus-queue-monitor) · [demo](https://jhmeurer.github.io/protheus-queue-monitor/) | Painel em Angular + PO UI para operar essa fila: status em tempo real, gráfico, retentativas com contagem regressiva, reprocessamento e demonstração de idempotência. Demo online rodando no navegador. |

🚧 Mais projetos a caminho.
