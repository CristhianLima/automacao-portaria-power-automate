# 📦 Sistema de Gestão de Recebimento e Retirada de Encomendas

Este projeto apresenta uma solução de automação utilizando o ecossistema **Microsoft 365** para otimizar o fluxo de logística de uma portaria. O objetivo é eliminar avisos manuais e garantir que o destinatário seja notificado instantaneamente sobre a chegada de materiais.

---

## 🛠️ Tecnologias Utilizadas
* **Power Automate:** Orquestração e lógica do fluxo de trabalho.
* **SharePoint Online:** Banco de dados para registro e controle de inventário.
* **Office 365 Outlook:** Motor de comunicação e notificações automáticas.

## ⚙️ Funcionamento da Automação
1. **Gatilho (Trigger):** O fluxo é iniciado automaticamente assim que um novo item é cadastrado na lista de "Inventário de Portaria" no SharePoint.
2. **Processamento de Dados:** O sistema coleta metadados dinâmicos como Descritivo do Item, Nome do Destinatário e E-mail.
3. **Ação de Saída:** Disparo de um e-mail estruturado para o colaborador com as instruções de retirada e prazos de conformidade (SLA).

## 📸 Evidências do Projeto

### 1. Estrutura do Banco de Dados (SharePoint)
![Lista do SharePoint](./img/sharepoint-lista.jpg)
*Legenda: Configuração das colunas para captura de dados.*

### 2. Lógica da Automação (Power Automate)
![Desenvolvimento do Fluxo](./img/fluxo-logic.jpg)
*Legenda: Construção do fluxo utilizando gatilhos automáticos e mapeamento de conteúdo dinâmico.*

### 3. Resultado Final (Notificação via Outlook)
![E-mail de Notificação](./img/resultado-email.jpg)
*Legenda: E-mail formatado e enviado automaticamente pelo sistema.*

## 🛡️ Governança e Segurança da Informação
Para garantir a integridade e a privacidade dos dados organizacionais, o projeto segue as diretrizes:
* **Prevenção de Perda de Dados (DLP):** Operação restrita ao domínio organizacional.
* **Privacidade de Ativos:** Acesso condicionado a permissões específicas de locatário.

