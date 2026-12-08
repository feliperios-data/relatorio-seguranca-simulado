# Relatório de Avaliação Simulada de Vulnerabilidades (FTP, DVWA e SMB)

Projeto prático desenvolvido para curso da **DIO (Digital Innovation One)**. Consiste em um estudo de caso acadêmico com **dados inteiramente fictícios e não funcionais**, focado na estruturação técnica de relatórios de segurança, classificação de severidade e recomendações defensivas, aliado à automação em Python para geração do documento em PDF.

> **Aviso de Ética e Escopo:** Todo o conteúdo deste repositório é estritamente educacional. Os endereços IP pertencem ao bloco `192.0.2.0/24` (RFC 5737 — reservado para documentação). Não há comandos de exploração, automação de login, enumeração de usuários ou credenciais reais.

---

## Escopo do Laboratório Simulado

| Parâmetro | Definição Sintética |
|---|---|
| **Sub-rede de Documentação** | `192.0.2.0/24` (RFC 5737) |
| **Alvo A (FTP)** | `192.0.2.10` — Transferência de arquivos (porta lógica 21) |
| **Alvo B (DVWA)** | `192.0.2.20` — Aplicação web didática (porta lógica 80) |
| **Alvo C (SMB)** | `192.0.2.30` — Compartilhamento em rede local (porta lógica 445) |

---

## Resumo dos Achados Fictícios

| ID | Serviço | Descrição Sintética | Severidade |
|---|---|---|---|
| **SIM-01** | FTP | Transmissão em texto claro e leitura irrestrita em diretório público | Alta |
| **SIM-02** | DVWA | Ausência de sanitização de entrada e cabeçalhos HTTP de segurança | Alta |
| **SIM-03** | DVWA | Cookie de sessão sem atributos `HttpOnly` e `Secure` | Média |
| **SIM-04** | SMB | Suporte a versão legada (SMBv1) e assinatura digital desativada | Crítica |
| **SIM-05** | SMB | Controle de acesso excessivamente permissivo em compartilhamento interno | Média |

**Distribuição por severidade:** Crítica: **20%** (1) · Alta: **40%** (2) · Média: **40%** (2)

---

## Medidas de Mitigação Documentadas

* **FTP (`SIM-01`):** Substituição por SFTP ou FTPS, bloqueio de acesso anônimo e isolamento de diretórios por conta.
* **Aplicação Web / DVWA (`SIM-02`, `SIM-03`):** Consultas parametrizadas, validação server-side, cabeçalhos `Content-Security-Policy`, `X-Content-Type-Options` e `X-Frame-Options`, além de HTTPS obrigatório com cookies `Secure`, `HttpOnly` e `SameSite`.
* **SMB (`SIM-04`, `SIM-05`):** Desativação de SMBv1, padronização em SMBv3 com criptografia e *SMB Signing*, revisão de ACLs sob o princípio do menor privilégio e segmentação da porta 445 via firewall interno.

## Limitações da Simulação

* **Ambiente simplificado:** Não contempla controles compensatórios corporativos (WAF, IDS/IPS, SIEM ou EDR).
* **Dados não empíricos:** Registros, identificadores e evidências são sintéticos e estáticos, servindo apenas como modelo de documentação técnica.

---

## Estrutura do Repositório

```text
relatorio-seguranca-simulado/
├── gerar_relatorio.py               # Script Python (ReportLab) para gerar o PDF
├── relatorio.html                   # Versão HTML estilizada para exportação em A4
├── relatorio_academico_simulado.pdf # PDF final gerado
└── README.md
```

---

## Como Gerar o PDF

### Opção 1: Python (ReportLab)

**Pré-requisito:** Python 3.8 ou superior.

```bash
# Clone o repositório
git clone [https://github.com/](https://github.com/)<seu-usuario>/relatorio-seguranca-simulado.git
cd relatorio-seguranca-simulado

# Instale a dependência
pip install reportlab

# Execute o gerador
python gerar_relatorio.py
```

O arquivo `relatorio_academico_simulado.pdf` será gerado na raiz do projeto.

### Opção 2: Navegador (HTML)

1. Abra `relatorio.html` no navegador.
2. Pressione `Ctrl + P` e selecione **Salvar como PDF** (layout configurado para folha A4).

---

## Tecnologias Utilizadas

* **Python 3** e **ReportLab** — Geração programática do relatório em PDF
* **HTML5 / CSS3** — Alternativa pronta para impressão em A4
* **Markdown** — Documentação do projeto

---

## Licença

Distribuído sob a licença MIT. Uso livre para fins acadêmicos e educacionais.
