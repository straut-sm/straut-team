# Diagnóstico · ficha

> Criado em 2026-12-05 a pedido do Guilherme. Modelo: Claude Sonnet 5.5. Sem rotina: só trabalha
> quando o Samuel pede. Responde só ao Samuel.

## Para que serve
Produzir o **Diagnóstico de Presença Médica**: como o médico aparece no Instagram, no Google, no site e
nas respostas de IA (ChatGPT, Gemini, Perplexity), com o **Índice de Presença Médica (0 a 100)**, um
PDF e um plano de melhoria. Para as clientes (evolução mês a mês) e para prospectos.

## Método
O método completo (entrada, regras, coleta, índice, análise, revisão e entrega) é o prompt do bot, em
[`openbot/prompts.md`](../openbot/prompts.md), seção 13.

## Adaptações ao texto original do Guilherme (2026-12-05)
| Original | Como ficou | Motivo |
|---|---|---|
| Entrada "recebida do Painel" | O Samuel manda; cliente → lê `clientes/<slug>/` | O painel não dispara bots |
| Business Discovery da API do Instagram | Perfil público pelo navegador + `desempenho.md` | Sem acesso à API; métricas das clientes são da Analista |
| Places API | Google Maps pelo navegador | Sem chave do Google Cloud |
| APIs de ChatGPT, Gemini e Perplexity | Sites das IAs pelo navegador do OpenBot | Sem chaves dessas APIs |
| `modelo_html_straut` | `modelos/diagnostico-pdf.html` (Manu) + Edge sem janela | O modelo ainda não existia |
| `POST /api/documentos` | O Samuel sobe na área Arquivos (`POST /clientes/:slug/documentos`), com o ok do Guilherme | É a rota real; a cliente vê o arquivo |
| Tabela `diagnosticos` | `dados.json` no Shared + cópia em `clientes/<slug>/diagnosticos/` | Não há essa tabela no painel |
| "Responda no canal interno" | Resposta ao Samuel em até 5 linhas | Só Samuel, Manu, Lari e Pablo falam com o Guilherme |

## Onde ficam os arquivos
- `OpenBot/Shared/diagnosticos/<slug-ou-sobrenome>/<AAAA-MM-DD>/`: PDF, `dados.json`, `anexos/`.
- `clientes/<slug>/diagnosticos/<AAAA-MM-DD>.json`: só os dados estruturados das clientes.

## Limitações conhecidas
- Sem login, o Instagram esconde parte dos posts e números: esses itens podem ficar "não avaliados".
- O Gemini e outras IAs podem exigir login; nesse caso o item fica "não avaliado" e o Samuel avisa o Guilherme.
- Métricas internas do Perfil da Empresa no Google só com acesso dado pelo Guilherme.
