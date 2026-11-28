# Setup da estrutura da Straut (Parte A de integracoes/trafego-setup.md)

> Status do setup das contas da própria Straut no Google e na Meta. Sem senhas, tokens ou chaves aqui.

## A1. Google

| Item | Status | Detalhe |
|---|---|---|
| Conta de administrador (MCC) | ✅ 2026-11-28 · Tráfego | "Straut Marketing", ID **188-114-9042**, Brasil, fuso São Paulo, BRL, uso "gerenciar contas de outras pessoas". Criada com o login contato@strautmarketing.com (já havia um cadastro começado nesse ID; foi concluído). |
| Guilherme como administrador | ⚠️ conferir | O login da MCC é o contato@. Conferir se o e-mail pessoal do Guilherme também deve entrar como administrador. |
| Projeto no Google Cloud | ✅ 2026-11-28 · Tráfego | "Straut Ads API", ID `straut-ads-api`, na organização strautmarketing.com. Sem faturamento e sem teste gratuito ativado. |
| Google Ads API ativada no projeto | ✅ 2026-11-28 · Tráfego | |
| Nível de acesso à API | ✅ 2026-11-28 · Exploração | Aprovado no mesmo dia. Limite: 2.880 operações/dia em contas reais (basta para relatórios). Pedir o nível Básico só se faltar, com ok do Guilherme. |
| Tela de consentimento OAuth | ✅ 2026-11-28 · Tráfego | App "Straut Tráfego (bot)", público **Interno** (só contas @strautmarketing.com, sem verificação do Google). |
| Cliente OAuth | ✅ 2026-11-28 · Tráfego | "Trafego bot - Google Ads MCP", tipo App para computador. Chave secreta no cofre do OpenBot (`GOOGLE_ADS_OAUTH_CLIENT_SECRET`). |
| Autorização (token) | ✅ 2026-11-28 · Tráfego | Autorizado pela conta contato@ (escopos Google Ads + Cloud Platform). Token guardado fora do repositório, numa pasta protegida do computador do OpenBot. |
| Controle de sessão do Google Cloud (Admin do Workspace) | ✅ 2026-11-28 · ok do Guilherme | Mudado de "Exigir a reautenticação (16 h, senha)" para **"Nunca exigir a reautenticação"**, para toda a organização Straut. Era o que derrubava o token do bot. Para desfazer: Admin › Segurança › Controle de sessão do Google Cloud. Se voltar a exigir, o bot perde o acesso. |
| Conector MCP oficial (leitura) | ✅ 2026-11-28 · testado | `google-ads-mcp` 0.0.6, cadastrado no OpenBot como **google-ads-leitura**. Só 3 ferramentas de leitura (listar contas, metadados, consulta GAQL). As de alteração (labels, assets) estão **desligadas**. Teste: leitura da MCC 188-114-9042 ok (BRL, America/Sao_Paulo). |
| Alterações pela API (fases 2 e 3) | — | Só depois da fase 1 e com ok do Guilherme. |

## A2. Meta
Não iniciado.

## A3. OpenBot
- Credencial do Google: chave secreta do cliente OAuth no cofre. Token pendente (ver acima).
- Rotinas do Tráfego: nenhuma (decisão atual: trabalhar só quando pedido).
