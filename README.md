# Relatório de Avaliação Simulada de Vulnerabilidades e Ataques de Autenticação (FTP, DVWA e SMB)

Projeto prático desenvolvido para o desafio da **DIO (Digital Innovation One)**. Seguindo a diretriz de flexibilidade da atividade, este repositório adota uma abordagem **teórica e documental** com **dados inteiramente fictícios e não funcionais**, integrando a análise conceitual de ataques de autenticação (força bruta e *password spraying*) à estruturação técnica de relatórios de segurança e recomendações defensivas.

**[Acessar o Relatório Completo (PDF)](docs/Relat%C3%B3rio%20de%20Simula%C3%A7%C3%A3o.pdf)**

> **Aviso de Ética e Escopo:** Todo o material deste repositório tem finalidade estritamente educacional. Os endereços IP pertencem ao bloco `192.0.2.0/24` (RFC 5737 — reservado para documentação). Não são incluídos comandos executáveis, automação de login, enumeração de usuários, *wordlists* ou credenciais reais.

---

## Escopo Conceitual do Laboratório

O estudo modela uma topologia fechada em rede isolada (*host-only*), sem acesso à internet e sem contato com ambientes produtivos, representando três superfícies clássicas de exposição:

| Parâmetro | Definição Sintética |
|---|---|
| **Sub-rede de Documentação** | `192.0.2.0/24` (RFC 5737 — rede isolada conceitual) |
| **Alvo A (FTP)** | `192.0.2.10` — Transferência de arquivos (porta lógica 21) |
| **Alvo B (DVWA)** | `192.0.2.20` — Aplicação web didática (porta lógica 80) |
| **Alvo C (SMB)** | `192.0.2.30` — Compartilhamento em rede local (porta lógica 445) |

---

## Fundamentação Conceitual: Força Bruta e *Password Spraying*

Além das falhas de configuração e transporte documentadas no relatório em PDF, o estudo aborda os vetores baseados em credenciais que exploram serviços mal protegidos:

| Vetor Conceitual | Serviço Associado | Mecanismo de Risco | Principal Fator Facilitador |
|---|---|---|---|
| **Força Bruta (*Brute Force*)** | FTP e Formulários Web (DVWA) | Tentativas sucessivas de combinação de credenciais contra uma mesma conta | Ausência de limite de requisições (*rate limiting*), bloqueio temporário ou MFA |
| ***Password Spraying*** | SMB (Autenticação em Rede) | Teste de poucas senhas comuns distribuídas entre múltiplas contas para evitar políticas rígidas de bloqueio individual | Uso de senhas previsíveis/padrão e ausência de correlação de falhas em logs |

---

## Resumo dos Achados Fictícios (Relatório PDF)

| ID | Serviço | Descrição Sintética | Severidade |
|---|---|---|---|
| **SIM-01** | FTP | Transmissão em texto claro e leitura irrestrita em diretório público | Alta |
| **SIM-02** | DVWA | Ausência de sanitização de entrada e cabeçalhos HTTP de segurança | Alta |
| **SIM-03** | DVWA | Cookie de sessão sem atributos `HttpOnly` e `Secure` | Média |
| **SIM-04** | SMB | Suporte a versão legada (SMBv1) e assinatura digital desativada | Crítica |
| **SIM-05** | SMB | Controle de acesso excessivamente permissivo em compartilhamento interno | Média |

**Distribuição por severidade:** Crítica: **20%** (1) · Alta: **40%** (2) · Média: **40%** (2)

---

## Medidas de Mitigação

### Controles contra Força Bruta e *Password Spraying*
* **Autenticação Multifator (MFA):** Exigir segundo fator de verificação para neutralizar o impacto de credenciais comprometidas ou fracas.
* **Limitação de Taxa (*Rate Limiting*) e Bloqueio Temporário (*Account Lockout*):** Restringir tentativas consecutivas por conta e por origem, com atraso progressivo (*backoff*) e alertas para falhas distribuídas.
* **Políticas de Senhas Robustas:** Proibir senhas padrão, exigir comprimento mínimo adequado e bloquear combinações conhecidamente vazadas.
* **Monitoramento e Bloqueio Automatizado:** Centralizar logs de autenticação (SIEM) e aplicar bloqueio dinâmico de IPs após múltiplas falhas (ex.: Fail2ban ou regras de firewall).

### *Hardening* por Serviço
* **FTP (`SIM-01`):** Substituir por **SFTP** ou **FTPS**, desativar acesso anônimo e isolar diretórios por conta.
* **Aplicação Web / DVWA (`SIM-02`, `SIM-03`):** Aplicar consultas parametrizadas, validação *server-side*, cabeçalhos `Content-Security-Policy`, `X-Content-Type-Options` e `X-Frame-Options`, além de HTTPS obrigatório com cookies `Secure`, `HttpOnly` e `SameSite`.
* **SMB (`SIM-04`, `SIM-05`):** Desativar SMBv1, padronizar em **SMBv3** com criptografia e *SMB Signing*, restringir ACLs pelo princípio do menor privilégio e segmentar a porta 445 via firewall interno.

---

## Limitações da Simulação

* **Ambiente simplificado:** Não contempla controles compensatórios corporativos (WAF, IDS/IPS, SIEM ou EDR).
* **Dados sintéticos e estáticos:** Registros, identificadores e evidências foram construídos apenas para ilustrar a padronização de um relatório técnico de segurança.

## Reflexões e Aprendizados

* **Isolamento como premissa ética:** Estudos de segurança exigem ambientes rigorosamente segregados (como redes *host-only* ou modelos sintéticos) para evitar qualquer impacto fora de escopo.
* **Defesa em profundidade:** Proteger serviços de rede e aplicações web depende da combinação entre protocolos criptografados, controle de privilégios e mecanismos ativos contra abuso de autenticação.
* **Comunicação técnica orientada a dados:** Classificar achados por severidade e vincular cada risco a uma mitigação objetiva torna o relatório acionável para equipes de infraestrutura e desenvolvimento.

---

## Estrutura do Repositório

```text
relatorio-seguranca-simulado/
├── docs/
│   └── Relatório de Simulação.pdf   # Relatório acadêmico completo
└── README.md
```

---

## Licença

Distribuído sob a licença MIT. Uso livre para fins acadêmicos e educacionais.
