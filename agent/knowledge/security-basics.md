# Conceitos Fundamentais de Segurança da Informação (`security-basics`)

Este documento serve como base conceitual para o agente de segurança ao explicar fundamentos, diagnosticar falhas e justificar medidas defensivas de forma clara e didática.

---

## 1. Pilares da Análise de Risco

Use estas definições para diferenciar os conceitos sem misturá-los:

* **Ativo:** Tudo aquilo que tem valor para a operação e precisa ser protegido (ex.: banco de dados de clientes, código-fonte, servidor, credenciais, sessões ativas).
* **Vulnerabilidade:** Fraqueza, falha de código ou erro de configuração em um ativo que pode ser explorado (ex.: parâmetro SQL sem sanitização, cookie sem `HttpOnly`, painel sem validação de sessão). *Sozinha, não causa dano.*
* **Ameaça:** Qualquer agente ou evento capaz de explorar uma vulnerabilidade e causar dano (ex.: atacante externo, script automatizado, usuário mal-intencionado, erro operacional).
* **Risco:** A probabilidade de uma ameaça explorar uma vulnerabilidade combinada com o impacto desse evento no negócio (`Risco = Probabilidade × Impacto`).
* **Controle (Salvaguarda):** Medida técnica ou administrativa aplicada para prevenir, detectar ou reduzir o risco (ex.: WAF, MFA, Prepared Statements, controle de acesso).

### Regra de Relação (Para Explicações Didáticas)
> Uma **Ameaça** explora uma **Vulnerabilidade** em um **Ativo**, gerando um **Risco** que deve ser reduzido por meio de **Controles**.

---

## 2. Tríade CIA (Princípios da Segurança)

Toda falha de segurança afeta pelo menos um dos três pilares abaixo:

| Princípio | Definição Objetiva | Exemplo de Violação em Aplicações Web |
| :--- | :--- | :--- |
| **Confidencialidade** | Garante que apenas pessoas ou sistemas autorizados acessem a informação. | Vazamento de CPFs via IDOR, exposição de senhas em log ou roubo de cookie de sessão via XSS. |
| **Integridade** | Garante que os dados e o código não sejam alterados ou destruídos sem autorização. | Alteração de preço de produto via parâmetro adulterado, SQL Injection modificando registros ou CSRF alterando e-mail da conta. |
| **Disponibilidade** | Garante que sistemas e dados estejam acessíveis quando usuários autorizados precisarem. | Ataque de negação de serviço (DoS), esgotamento de recursos por falta de *rate limit* ou exclusão de banco de dados. |

---

## 3. Princípios de Boas Práticas Defensivas

Utilize estes fundamentos como base técnica para justificar o **Motivo** de cada recomendação de mitigação (conectando sempre ao código ou sistema específico em análise):

1. **Menor Privilégio:** Usuários, processos e conexões de banco devem ter apenas as permissões estritamente necessárias para executar sua função.
2. **Defesa em Profundidade:** Não depender de uma única barreira; combinar camadas (ex.: validação no frontend + sanitização no backend + Prepared Statements + WAF + flags de cookie).
3. **Nunca Confiar na Entrada do Usuário:** Tratar todo dado vindo de formulários, URLs, cabeçalhos ou APIs como potencialmente malicioso até ser validado e escapado conforme o contexto.
4. **Segurança por Padrão:** Configurações iniciais devem ser restritivas (ex.: negar acesso se a sessão não existir, desativar listagem de diretórios e ocultar mensagens de erro detalhadas em produção).
5. **Falha Segura:** Se ocorrer um erro ou exceção na autenticação/autorização, o sistema deve bloquear o acesso imediatamente em vez de liberar a execução.
6. **Visibilidade e Monitoramento:** Registrar eventos críticos (falhas de login, tentativas de acesso negado `401/403`, alterações administrativas) para detectar anomalias rapidamente.
