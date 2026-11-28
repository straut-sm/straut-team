# Setup da estrutura da Straut (Parte A de integracoes/trafego-setup.md)

> Status do setup das contas da própria Straut no Google e na Meta. Sem senhas, tokens ou chaves aqui.

## A1. Google

| Item | Status | Detalhe |
|---|---|---|
| Conta de administrador (MCC) | ✅ 2026-11-28 · Tráfego | "Straut Marketing", ID **188-114-9042**, Brasil, fuso São Paulo, BRL, uso "gerenciar contas de outras pessoas". Criada com o login contato@strautmarketing.com (já havia um cadastro começado nesse ID; foi concluído). |
| Guilherme como administrador | ⚠️ conferir | O login da MCC é o contato@. Conferir se o e-mail pessoal do Guilherme também deve entrar como administrador. |
| Projeto no Google Cloud | ✅ 2026-11-28 · Tráfego | "Straut Ads API", ID `straut-ads-api`, na organização strautmarketing.com. Sem faturamento e sem teste gratuito ativado. |
| Google Ads API ativada no projeto | ✅ 2026-11-28 · Tráfego | |
| Nível de acesso à API | ⏳ em análise | Pedido de acesso de **Exploração** enviado em 2026-11-28 (libera contas reais). Nível atual: Teste. Conferir em Cloud Console › Google Ads API › Visão geral. |
| Tela de consentimento OAuth | ✅ 2026-11-28 · Tráfego | App "Straut Tráfego (bot)", público **Interno** (só contas @strautmarketing.com, sem verificação do Google). |
| Cliente OAuth | ✅ 2026-11-28 · Tráfego | "Trafego bot - Google Ads MCP", tipo App para computador. Chave secreta no cofre do OpenBot (`GOOGLE_ADS_OAUTH_CLIENT_SECRET`). |
| Autorização (token) | ⛔ bloqueado | O Workspace exige reautenticação para tokens com escopo do Google Cloud, e o Google passou a pedir a criação de uma chave de acesso (passkey) na conta contato@. Depende do Guilherme. |
| Conector MCP oficial (leitura) | ✅ instalado · ⏳ sem teste | `google-ads-mcp` 0.0.6 instalado neste computador, com as ferramentas de alteração (labels, assets) **desligadas**. Falta o token para testar e cadastrar no OpenBot. |
| Alterações pela API (fases 2 e 3) | — | Só depois da fase 1 e com ok do Guilherme. |

## A2. Meta
Não iniciado.

## A3. OpenBot
- Credencial do Google: chave secreta do cliente OAuth no cofre. Token pendente (ver acima).
- Rotinas do Tráfego: nenhuma (decisão atual: trabalhar só quando pedido).
