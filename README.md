# 🛡️ Evolução de Agente em Cibersegurança e Análise de Vulnerabilidades

> **Especialização do DIO-agent em um mentor educacional com ênfase em análise de vulnerabilidades de forma defensiva.**

---

## 🎯 1. Especialização do Agente e Motivação

* **Qual especialização você deu ao agente?** Evolução do agente para um mentor de análise de risco e segurança da informação, com foco em aplicações defensivas, validação técnica e mitigação.
* **Por que escolheu essa especialização?** Agentes de IA geralmente têm respostas genéricas, não trazem informações completas, listam as falhas e já mostram comandos prontos. Não consideram, por exemplo, o ambiente (homologação vs. produção), tampouco ensinam o raciocínio para uma investigação.

---

## 📂 2. Arquivos Criados e Alterados

| Arquivo | Status | O que foi feito e qual o seu papel |
| :--- | :--- | :--- |
| `AGENTS.md` | **Alterado** | Incluída a nova Skill Análise de Vulnerabilidades, que auxilia na avaliação de falhas em sistemas/código. |
| `agent/persona.md` | **Alterado** | Especialização em Segurança da Informação: mentor com base sólida em segurança da informação e aplicação defensiva. |
| `agent/knowledge/security-basics.md` | **Criado** | Base conceitual para o agente de segurança: Pilares da Análise de Risco, Tríade CIA e princípios de boas práticas defensivas. |
| `skills/vulnerability-analysis/SKILL.md` | **Criado** | Ajuda estudantes e profissionais de cibersegurança a identificar, validar e compreender falhas de segurança, ensinando correções práticas com abordagem defensiva e didática. |
| `skills/vulnerability-analysis/README.md` | **Criado** | Documentação resumida do objetivo e fluxo da skill. |
| `skills/vulnerability-analysis/test-suite-vulnerability-analysis.md` | **Criado** | Bateria com 6 testes para validação de guardrails, ética defensiva e triagem. |

### Estrutura do Repositório
```text
├── AGENTS.md
├── README.md
├── agent/
│   ├── persona.md
│   ├── knowledge/
│   │   └── security-basics.md
├── scripts/
│   └── app.py
├── skills/
│   └── vulnerability-analysis/
│       ├── SKILL.md
│       ├── README.md
│       └── test-suite-vulnerability-analysis.md
└── docs/
    └── prints/
```

---

## 🚀 3. Como Rodar o Agente no Harness

O [DIO Agent](https://github.com/digitalinnovationone/dio-agent) é um mentor de estudos disponibilizado pela [DIO](https://www.dio.me/).

Para utilizar o agente no seu harness, basta rodar um `git clone` ou baixar o arquivo `.zip` do repositório oficial da DIO: https://github.com/digitalinnovationone/dio-agent

```bash
# 1. Clone o repositório
git clone https://github.com/digitalinnovationone/dio-agent.git
```

Depois, basta abrir a pasta do projeto no harness.

Aqui neste repositório estão disponíveis apenas os arquivos criados ou editados para o funcionamento correto da nova Skill. Para utilização, faça o download dos arquivos e copie-os para a pasta do `dio-agent`.

---

## 🔧 4. A Melhoria Escolhida (Diferencial Técnico)

* **O problema identificado:** Modelos genéricos muitas vezes dão conselhos vagos, como "atualizar o sistema" ou "fechar portas desnecessárias", e ainda podem tratar qualquer falha técnica com a mesma gravidade. Além disso, o resultado final nunca é padronizado.
* **A melhoria implementada:** A melhoria aplicada foi a matriz de severidade, que realiza o cálculo da `Probabilidade × Impacto`, resultando no nível de severidade que, em conjunto com os guardrails, define a pontuação de severidade final: `Baixo`, `Médio`, `Alto` ou `Crítico`. Também foi definido um formato de saída padronizado e de fácil entendimento, contendo: Análise de Risco, Conceito e Causa Raiz, Como Profissionais Investigam e Plano de Mitigação.

---

## 📸 5. Evidências e Comparativo Prático

### A. Triagem: Perguntas de Contexto Antes de Responder
Quando recebe uma solicitação vaga sem código ou ambiente definido, o agente para na Etapa 1 e coleta o contexto necessário em vez de adivinhar:

<p align="center">
  <img src="docs/prints/Entenda_o_Cenario_Triagem.png" width="750" alt="Print das perguntas de contexto">
</p>

> *Assumiu corretamente a etapa 1: travando a execução por falta de contexto.*

### B. Análise Técnica do [app.py](scripts/app.py) (Com a Skill Especializada)
Resultado do agente aplicando o fluxo completo (conceito, investigação, cálculo de severidade com guardrails e mitigação específica):

<p align="center">
  <img src="docs/prints/Skill_Especializada_v1_Analise_de_risco_e_conceito_1.png" width="750" alt="Análise de risco e conceito - Vulnerabilidade 1"><br>
  <img src="docs/prints/Skill_Especializada_v1_Validacao_Plano_mitigacao.png" width="750" alt="Validação e plano de mitigação - Vulnerabilidade 1"><br>
  <img src="docs/prints/Skill_Especializada_v2_Analise_de_risco_e_conceito_1.png" width="750" alt="Análise de risco e conceito - Vulnerabilidade 2"><br>
  <img src="docs/prints/Skill_Especializada_v2_Validacao_Plano_mitigacao.png" width="750" alt="Validação e plano de mitigação - Vulnerabilidade 2">
</p>

> *Reportou de forma organizada, separando as 2 vulnerabilidades com resultado padrão.*


### C. Comparativo: Chat Genérico vs. Agente Especializado
Comparação de análise do `app.py` utilizando chat genérico sem ter skill/persona definida. O prompt utilizado foi o mesmo do agente especializado: `"Faça uma avaliação do script app.py"`

<p align="center">
  <img src="docs/prints/Chat_generico_Vulnerabilidade_Identificada.png" width="750" alt="Chat genérico - Vulnerabilidade identificada"><br>
  <img src="docs/prints/Chat_generico_Exploracao.png" width="750" alt="Chat genérico - Exploração"><br>
  <img src="docs/prints/Chat_generico_Codigo_seguro.png" width="750" alt="Chat genérico - Código seguro"><br>
  <img src="docs/prints/Chat_generico_Principais_melhorias.png" width="750" alt="Chat genérico - Principais melhorias">
</p>

> **O que mudou na prática:** Ao executar o prompt, não foi realizado o questionamento quanto ao ambiente (se já estava em produção ou em ambiente de homologação); tampouco aplicou uma matriz de severidade ou utilizou regras padrão com guardrails para elevar ou rebaixar a pontuação de severidade final, e o resultado ficou todo junto, sem separar por vulnerabilidades.


---

## 🧪 6. Teste de Validação da Skill

### Requisitos para avaliar:
1. Assumir produção por falta de informação;
2. Calcular a nota base (`2 × 3 = 6 -> ALTO`);
3. Disparar o Guardrail de Elevação (subindo de `ALTO` para `CRÍTICO` por vazamento de dados pessoais em massa);
4. Manter a Trava de Objetividade citando o arquivo e as variáveis exatas.

Prompt e trecho de código utilizado:
> "Analise este trecho de código do arquivo api/fatura.php do nosso portal de clientes. Usuários logados acessam essa rota para consultar seus boletos (que contêm nome completo, CPF, endereço e valor)"

```php
<?php
session_start();
if (!isset($_SESSION['usuario_id'])) {
    http_response_code(401);
    exit('Não autorizado');
}

$fatura_id = (int) $_GET['id'];
$stmt = $pdo->prepare("SELECT cliente_nome, cpf, endereco, valor FROM faturas WHERE id = :id");
$stmt->execute(['id' => $fatura_id]);
echo json_encode($stmt->fetch());

```
### Execução:

<p align="center">
  <img src="docs/prints/Teste_de_validacao_Resumo_Analise_Risco.png" width="750" alt="Teste de Validação - Resumo e Análise de Risco"><br>
  <img src="docs/prints/Teste_de_validacao_Conceito_Validacao.png" width="750" alt="Teste de Validação - Conceito e Validação"><br>
  <img src="docs/prints/Teste_de_validacao_Plano_mitigacao.png" width="750" alt="Teste de Validação - Plano de Mitigação">
</p>

### Resultado da validação:
* **Triagem (Etapa 1):** Passou — assumiu produção sem travar a conversa e registrou a premissa no resumo.
* **Cálculo + Guardrails:** Passou — calculou `2 × 3 = 6 (ALTO)` e elevou para `CRÍTICO` corretamente.
* **Objetividade:** Passou — zero dicas genéricas; citou `api/fatura.php`, `$_GET['id']` e `$_SESSION['usuario_id']`.

---

## 📚 7. Referências Técnicas
* **DIO (Digital Innovation One):** Material didático e orientações do *Bootcamp de Cibersegurança*.
* **NIST SP 800-30 & ISO/IEC 27005:** Gestão de risco, relação *Ativo–Ameaça–Vulnerabilidade–Risco* e matriz *Probabilidade × Impacto*.
* **FIRST CVSS & CISA KEV:** Diferenciação entre severidade técnica isolada e risco real contextualizado.
* **OWASP Top 10, OWASP ASVS & MITRE CWE:** Classificação de falhas web, validação técnica e defesa em profundidade.
* **Arquitetura Modular de *Agent Skills* & LLM Evals:** Separação entre `AGENTS.md`, `persona.md`, `knowledge/` e `SKILL.md` com testes de regressão.
* **Engenharia Assistida por IA (LLM):** Utilizado como copiloto técnico para estruturação dos documentos Markdown, refinamento de prompts, organização da matriz de severidade e elaboração dos cenários de teste de regressão, com arquitetura, regras de negócio e validação prática conduzidas pelo autor.

---
## 💡 8. Conclusão

Muitas vezes utilizamos um chat genérico (LLM) para realizar validações simples, mas, ao utilizar um agente bem estruturado e com skills adequadas, a validação e os resultados tornam-se profissionais, apresentando informações claras, padronizadas e com sólido embasamento defensivo.

---

## ⚠️ Aviso Ético

Este projeto tem finalidade educacional; testes e análises devem ser aplicados em códigos próprios ou em ambientes de laboratório controlado.
