# Calculadora sJADAS à beira do leito

Calculadora em português do systemic Juvenile Arthritis Disease Activity Score (AIJ sistêmica) para residentes de reumatologia pediátrica. O residente marca as articulações ativas num boneco (71 articulações) e as manifestações sistêmicas (mSMS), e a página mostra o sJADAS10 (em destaque, com classificação), o sJADAS10 sem VHS/PCR, o sJADAS27 e o sJADAS71. O dono do projeto é médico reumatologista pediátrico, não programador: explique em português, de forma simples, o que cada comando faz antes de rodá-lo, e confirme antes de publicar (`git push`), porque o site é público.

## Estrutura
- `index.html`: página única (HTML + CSS + JS, sem dependências nem build, só a fonte do Google Fonts). Mesmo visual, boneco e estrutura do JADAS (`../jadas`), que é o modelo.
- Layout: tela ≥ 1000 px = duas colunas (boneco à esquerda; pais, manifestações sistêmicas, VHS/PCR, médico, resultado e Wallace à direita). Tela menor = uma coluna na ordem do atendimento: pais → articulações → manifestações sistêmicas → VHS/PCR → médico → resultado. Faixa fixa no topo com sJADAS10, versão sem VHS/PCR e mSMS.
- Será publicada em `reumatopedhias/sjadas` → https://reumatopedhias.github.io/sjadas/ e ligada à página inicial (`../reumatopedhias-inicio`, id `sjadas` na AIJ; ver o CLAUDE.md de lá).

## Lógica do cálculo (não alterar sem avisar e justificar)
- sJADAS10 = médico (0–10) + pais/paciente (0–10) + articulações ativas limitadas a 10 + VHS/PCR normalizado (0–10) + mSMS (0–10) → 0–50.
- sJADAS10 sem VHS/PCR → 0–40. sJADAS27 (só as 27 do JADAS-27) → 0–67. sJADAS71 (todas) → 0–111.
- Réguas de 0 a 10 em passos de 0,5. VHS normalizado = (VHS − 20) ÷ 10; PCR = (PCR em mg/L − 10) ÷ 10; ambos limitados a 0–10; PCR aceita mg/dL (× 10).
- Contagem de 71 articulações e marcação das 27: idênticas ao JADAS (o script confere 71/27 ao abrir).
- mSMS (tabela 2 da revisão Consolaro 2026, adaptada de Saccomanno 2019):
  - Febre = temperatura máxima nas últimas 24 h, em botões: sem febre (< 37,5 °C) 0; 37,5–38 °C 1; > 38–39 °C 2; > 39–40 °C 3; > 40 °C 4. Aviso para considerar antitérmico, AINE ou corticoide.
  - Sim/Não, 1 ponto cada: exantema evanescente; linfadenopatia generalizada (> 3 cadeias); hepatomegalia e/ou esplenomegalia; serosite; anemia (Hb < 9 g/dL); plaquetas > 600.000/mm³ ou ferritina > 500 ng/mL.
  - Só conta com todos os 7 itens respondidos (botão "Nenhuma manifestação sistêmica" preenche tudo com 0/Não), para não confundir "não avaliado" com zero. O mesmo vale para a contagem articular (precisa de articulação marcada ou "Nenhuma articulação ativa").
- Os escores só aparecem com médico, pais, articulações e mSMS completos; os que usam VHS/PCR precisam também do reagente. Valores arredondados para 2 casas antes de comparar com os cortes.

## Pontos de corte do sJADAS10 (Rosina 2024; só para o sJADAS10)
| Estado | sJADAS10 |
|---|---|
| Doença inativa | ≤ 2,9 |
| Atividade mínima | > 2,9 a 10 |
| Atividade moderada | > 10 a 20,6 |
| Alta atividade | > 20,6 |
- Corte único, sem subtipo. Versão sem VHS/PCR, sJADAS27 e sJADAS71: só o número.

## Doença clinicamente inativa (Wallace 2011)
Seis critérios, todos obrigatórios. Automáticos: (1) nenhuma articulação ativa; (5) médico = 0; (2) vem do mSMS: febre > 0 ou exantema, linfadenopatia, hepato/esplenomegalia ou serosite = Sim → não atende; tudo 0/Não → atende (decisão do dono; hepatomegalia isolada também conta como "não atende", porque o item do mSMS junta as duas). Sim/Não: (3) uveíte, (4) VHS/PCR, (6) rigidez ≤ 15 min.

## Lembrete de síndrome de ativação macrofágica (ensino; decisão do dono)
Caixa curta na seção sistêmica, sem cálculo: ferritina muito alta + queda de plaquetas → pensar em SAM. Em "Critérios de classificação 2016" (Ravelli 2016): paciente febril com AIJ sistêmica e ferritina > 684 ng/mL + 2 de: plaquetas ≤ 181.000/mm³, AST > 48 U/L, triglicerídeos > 156 mg/dL, fibrinogênio ≤ 360 mg/dL.

## Caso de teste (botão "Exemplo")
Médico 6; pais 5; VHS 60 (→ 4); 6 articulações ativas: joelho D, joelho E, punho D, tornozelo E (4 das 27) + MTF1 D, ATM D; febre > 39–40 °C (3), exantema Sim, linfadenopatia Não, hepato/esplenomegalia Sim, serosite Não, anemia Sim, plaquetas/ferritina Sim → mSMS 7.
→ sJADAS10 = 28 (alta atividade); sem VHS/PCR = 24; sJADAS27 = 26; sJADAS71 = 28; Wallace "não".
Limite: médico 0,5, pais 0,5, nenhuma articulação, febre 37,5–38 (mSMS 1), resto Não, VHS 29 (→ 0,9) → sJADAS10 = 2,9 "doença inativa"; VHS 30 → 3 "atividade mínima".
Wallace: médico 0, sem febre e todos os itens sistêmicos Não, nenhuma articulação, itens 3/4/6 = Sim → "Doença clinicamente inativa".

## Decisões de conteúdo
- Tradução livre, sem validação transcultural. Manter esse aviso na página.
- Não guardar dados de pacientes (sem localStorage nem envio para servidor).
- Pergunta aos pais: a mesma do JADAS (a do artigo original do sJADAS não pôde ser conferida).

## O que não foi conferido na fonte original
Tibaldi 2020, Rosina 2024 e Saccomanno 2019 não têm texto completo aberto; só os resumos foram lidos. A tabela do mSMS e as faixas vêm da revisão Consolaro 2026 (mesmo grupo). Pendências: limite de Hb (a tabela da revisão está com o número faltando; "< 9 g/dL" vem do texto); bordas exatas das faixas de febre e local de aferição; se os cortes de Rosina foram definidos com VHS ou PCR; os valores dos critérios de SAM 2016 (o resumo não traz os números; vieram do conhecimento do critério publicado).

## Referências
- Tibaldi J et al. Rheumatology (Oxford) 2020;59:3505–14. doi:10.1093/rheumatology/keaa240
- Rosina S et al. Arthritis Rheumatol 2024;76:1446–54. doi:10.1002/art.42865
- Saccomanno B et al. J Rheumatol 2019;46:416–21. doi:10.3899/jrheum.180331
- Consolaro A et al. Pediatr Rheumatol Online J 2026;24. doi:10.1186/s12969-026-01226-3
- Consolaro A et al. Arthritis Rheum 2009;61:658–66. doi:10.1002/art.24516
- Nordal EB et al. Ann Rheum Dis 2012;71:1122–7. doi:10.1136/annrheumdis-2011-200237
- Filocamo G et al. J Rheumatol 2010;37:1534–41. doi:10.3899/jrheum.091474
- Wallace CA et al. Arthritis Care Res 2011;63:929–36. doi:10.1002/acr.20497
- Ravelli A et al. Arthritis Rheumatol 2016;68:566–76. doi:10.1002/art.39332
