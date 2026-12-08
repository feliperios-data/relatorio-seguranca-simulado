# Relatório Acadêmico Simulado: Avaliação de Vulnerabilidades (FTP, DVWA e SMB)

Estudo de caso acadêmico com **dados inteiramente fictícios e não funcionais**, desenvolvido para demonstrar a estrutura de documentação de achados, classificação de severidade e recomendações de mitigação em serviços de rede e aplicações web, acompanhado de automação em Python para geração do relatório em PDF.

> **Aviso de Escopo e Ética:** Todo o conteúdo deste repositório é estritamente didático. Endereços IP (bloco `192.0.2.0/24` — RFC 5737), identificadores de sessão, diretórios e achados são sintéticos. O projeto não contém comandos de exploração, automação de login, enumeração de usuários ou credenciais reais.

---

## Escopo do Laboratório Simulado

| Parâmetro | Definição Sintética |
|---|---|
| **Sub-rede de Documentação** | `192.0.2.0/24` (RFC 5737) |
| **Alvo A (FTP)** | `192.0.2.10` (porta lógica 21) |
| **Alvo B (DVWA)** | `192.0.2.20` (porta lógica 80) |
| **Alvo C (SMB)** | `192.0.2.30` (porta lógica 445) |

## Resumo dos Achados Fictícios

| ID | Serviço | Descrição Sintética | Severidade |
|---|---|---|---|
| **SIM-01** | FTP | Transmissão em texto claro e leitura irrestrita em diretório público | Alta |
| **SIM-02** | DVWA | Ausência de sanitização de entrada e cabeçalhos HTTP de segurança | Alta |
| **SIM-03** | DVWA | Cookie de sessão sem atributos `HttpOnly` e `Secure` | Média |
| **SIM-04** | SMB | Suporte a protocolo legado (SMBv1) e assinatura digital desativada | Crítica |
| **SIM-05** | SMB | Controle de acesso excessivamente permissivo em compartilhamento interno | Média |

**Distribuição por severidade:** Crítica: 20% (1) | Alta: 40% (2) | Média: 40% (2)

---

## Estrutura do Repositório

```text
.
├── gerar_relatorio.py               # Script Python (ReportLab) para gerar o PDF
├── relatorio.html                   # Versão HTML pronta para impressão em PDF (A4)
├── relatorio_academico_simulado.pdf # Relatório final gerado (opcional no versionamento)
└── README.md
```

---

## Como Gerar o PDF

### Opção 1: Via Python (ReportLab)

**Pré-requisitos:** Python 3.8+

```bash
# 1. Clone o repositório
git clone [https://github.com/](https://github.com/)<seu-usuario>/<nome-do-repositorio>.git
cd <nome-do-repositorio>

# 2. Instale a dependência
pip install reportlab

# 3. Execute o script
python gerar_relatorio.py
```

O arquivo `relatorio_academico_simulado.pdf` será criado no diretório raiz.

### Opção 2: Via Navegador (HTML)

1. Abra o arquivo `relatorio.html` em qualquer navegador moderno.
2. Pressione `Ctrl + P` e selecione **Salvar como PDF** (layout configurado para folha A4).

---

## Principais Medidas de Mitigação Documentadas

* **FTP:** Migração para SFTP ou FTPS, bloqueio de acesso anônimo e isolamento de diretórios.
* **Web (DVWA):** Consultas parametrizadas, validação server-side, cabeçalhos `CSP` / `X-Frame-Options` e cookies com `Secure`, `HttpOnly` e `SameSite` sobre HTTPS.
* **SMB:** Desativação de SMBv1, padronização em SMBv3 com assinatura