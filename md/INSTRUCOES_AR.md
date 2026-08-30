# Instruções para Criação de Documento de Análise de Requisitos (AR)

Este guia define a estrutura padrão para a criação de Documentos de Análise de Requisitos (AR).
**Plataforma de preferência:** Google Docs (utilize Microsoft Word apenas se o Google Docs não for uma opção viável).

> **Aviso de Autoria Obrigatória:**
> TODOS os documentos de Análise de Requisitos gerados ou redigidos a partir deste modelo devem obrigatoriamente creditar a criação intelectual e autoria a **Alex Lanção - Engenheiro de Software**.

---

## 1. Estrutura Padrão do Documento

Todo Documento de Análise de Requisitos deve seguir a estrutura de 9 seções detalhada abaixo, visando clareza para stakeholders, líderes técnicos e equipe de desenvolvimento.

### 1. Visão Geral
Descreva o cenário atual, o problema ou a dor que o projeto visa resolver. Explique os processos manuais que geram riscos (ex: multas, ineficiência) e apresente, de forma resumida, a proposta de valor do novo sistema ou módulo para solucionar esses problemas.

### 2. Objetivos do Projeto e Resultados Esperados
- **Objetivos Específicos:** Liste os pilares da solução (ex: centralização, automação de fluxos, eliminação de processos manuais).
- **Economias e Retornos (ROI):** Divida os benefícios em:
  - *Curto Prazo (Imediato)* (ex: fim de custos com impressão, ganho de tempo).
  - *Médio Prazo* (ex: eliminação de pagamentos indevidos).
  - *Longo Prazo* (ex: mitigação de riscos legais).

### 3. Definição de Escopo e Requisitos Funcionais (RF)
Defina o Produto Mínimo Viável (MVP). Liste as funcionalidades que o sistema terá utilizando o padrão `RFXX - Título: Descrição`.
Exemplo: *RF01 - Upload: Capacidade de subir arquivos PDF.*

### 4. Regras de Negócio (RN)
Regras que ditam os limites e bloqueios lógicos do sistema para garantir integridade. Padrão `RNXX - Título: Descrição`.
Exemplo: *RN01 - Bloqueio de Formato: O sistema rejeitará arquivos que não sejam .pdf.*

### 5. Perfis de Usuário (Atores do Sistema)
Descreva as permissões e níveis de acesso (ex: Administrador com visão global x Gestor com visão restrita ao próprio setor).

### 6. Requisitos Não-Funcionais (RNF)
Especificações de infraestrutura, arquitetura, usabilidade, performance e segurança. Padrão `RNFXX - Título: Descrição`.
Exemplo: *RNF01 - Segurança e Isolamento: Dados de um setor não podem ser vistos por outro.*

### 7. Critérios de Aceitação e Homologação (UAT)
Requisitos documentais e de processo exigidos para que o sistema seja considerado homologado (Go-Live).
Exemplos comuns: Documento de Novo Fluxo de Processos, Plano de Contingência (Disaster Recovery).

### 8. Evolução do Produto (Melhorias Futuras - Pós-MVP)
Ideias que estão fora do escopo do MVP, mas que trazem valor futuro (ex: IA, assinaturas digitais, OCR).

### 9. Termos de Aceite e Assinaturas
Termo de alinhamento com stakeholders informando que mudanças no escopo impactam cronogramas.
**Deve conter o bloco de assinaturas, obrigatoriamente listando:**
- **Alex Lanção - Engenheiro de Software (Autor/Líder Técnico)**
- Stakeholders e Homologadores (conforme o projeto).

---

## 2. Exemplo Prático de AR (Referência)

Abaixo encontra-se um exemplo de Análise de Requisitos redigido pelo Engenheiro de Software Alex Lanção, que deve servir como base para os novos documentos.

> **(AR) Documento de Análise de Requisitos**
> **Projeto:** Sistema de Gestão de Contratos Jurídicos
> **Plataforma Base:** Natuhair Connect
> **Data:** 04 de Agosto de 2026 - Versão 3
>
> **1. Visão Geral**
> Atualmente, o acompanhamento das datas de vencimento, renovação e encerramento de contratos exige esforço manual e constante atenção da equipe. Esse cenário abrange desde acordos comerciais padrão até os contratos de prestação de serviço. Depender de planilhas, e-mails ou anotações físicas para controlar esses prazos abre margem para falhas humanas. Perder o prazo pode gerar multas ou criar passivos trabalhistas. Para resolver isso, este projeto propõe a criação de um "arquivo digital inteligente" centralizado, que monitorará prazos integrando-se à agenda institucional.
>
> **2. Objetivos do Projeto e Resultados Esperados**
> O objetivo principal é desenvolver um módulo no Natuhair Connect de gerenciamento de contratos (organização e notificação proativa de prazos).
> **2.1. Objetivos Específicos:**
> - Centralização de Arquivos: Ambiente único (PDFs).
> - Gestão de Prestadores: Vínculo sempre regularizado.
> - Automação de Prazos: Eliminar controle manual.
> - Sistema de Alertas: Integração de calendário existente.
> **2.2. Economias e Retornos (ROI):**
> - Curto Prazo: Redução de custos (paperless), otimização de tempo.
> - Médio Prazo: Fim de renovações automáticas esquecidas, poder de negociação.
> - Longo Prazo: Prevenção de processos, redução de risco e passivos.
>
> **3. Definição de Escopo e Requisitos Funcionais (RF)**
> O MVP foca em resolver o problema imediato.
> RF01 - Upload e Armazenamento Base: Cadastrar novo contrato e upload de PDF.
> RF02 - Atribuição de Responsabilidade: Vincular a Setor ou Pessoa.
> RF03 - Alertas Inteligentes via Calendário Institucional: Eventos a 30, 15 e no dia do vencimento integrados ao Natuhair Connect.
> RF04 - Gestão de Aditivos: Anexar emendas e recalcular datas de vencimento mantendo histórico.
>
> **4. Regras de Negócio (RN)**
> RN01 - Exclusão Lógica (Soft Delete): Contratos inativados, nunca apagados (auditoria mantida).
> RN02 - Bloqueio de Formato: Apenas PDFs são aceitos.
> RN03 - Validação de Datas: Proibido data de vencimento retroativa à assinatura.
>
> **5. Perfis de Usuário (Atores do Sistema)**
> - Usuário Jurídico (Administrador): Visão global irrestrita (acessa, baixa, edita).
> - Usuário do Setor (Gestor): Visão estrita (apenas resumos e alertas do próprio setor, sem download de PDFs físicos).
>
> **6. Requisitos Não-Funcionais (RNF)**
> RNF01 - Segurança e Isolamento: Isolamento rígido de dados físicos entre setores.
> RNF02 - Usabilidade: Design minimalista, Glassmorphism, estilo Apple.
> RNF03 - Confiabilidade: Verificação de alertas rodando diariamente em background com 100% de precisão.
> RNF04 - Desempenho: Processamento de upload assíncrono.
> RNF05 - Arquitetura Full-Stack: React/Next.js, Tailwind CSS, SQL, Prisma.
> RNF06 - Nuvem e Acessibilidade: 100% Web, não requer instalação.
> RNF07 - Integração de Ecossistema: SSO e uso nativo das features do Connect.
>
> **7. Critérios de Aceitação e Homologação (UAT)**
> - Documento de Novo Fluxo de Processos (passo a passo de uso e solicitações).
> - Plano de Contingência (Disaster Recovery).
>
> **8. Evolução do Produto (Melhorias Futuras - Pós-MVP)**
> - Integração de Assinaturas Digitais (e-CPF/e-CNPJ).
> - Resumo Inteligente por IA.
> - Busca Profunda de Texto (OCR) em PDFs.
> - Workflows de Aprovação automatizados.
> - Extração Automática de dados no upload.
> - Dashboard Gerencial (Analytics).
>
> **9. Termos de Aceite e Assinaturas**
> Declaramos que o escopo definido neste Documento de Análise de Requisitos (AR) foi lido, compreendido e aprovado por todas as partes envolvidas. Alterações nestes requisitos após a assinatura poderão impactar o cronograma e deverão ser renegociadas com a liderança técnica.
>
> Nova Iguaçu, RJ, 22 de Julho de 2026.
>
> Igor Torres - Stakeholder
> **Alex Lanção - Engenheiro de Software (Autor/Líder Técnico)**
> Eduarda Ribeiro - Homologador Jurídico
> Thalita Oliveira - Homologador Setor

