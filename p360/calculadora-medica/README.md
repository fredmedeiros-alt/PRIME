# Calculadora Clínica P360

Página única, sem dependências, com 25 calculadoras de apoio ao cálculo à beira do
leito. Abra `index.html` no navegador — não há build, servidor nem rede envolvidos.

## O que está implementado

| Domínio | Calculadoras |
|---|---|
| Antropometria e função renal | IMC · superfície corporal (Mosteller e DuBois) · peso ideal e ajustado (Devine) · Cockcroft-Gault · CKD-EPI 2021 |
| Hidroeletrolítico e ácido-base | sódio corrigido (Katz e Hillier) · ânion gap com correção pela albumina e delta-delta · osmolaridade e gap osmolar · cálcio corrigido · déficit de água livre · Adrogué-Madias · déficit de sódio · FENa e FEUreia |
| Respiratório | gradiente alvéolo-arterial · PaO₂/FiO₂ com critério de Berlim |
| Escores clínicos | qSOFA · SOFA · CURB-65 · CHA₂DS₂-VASc · HAS-BLED · Wells para embolia pulmonar · Wells para trombose venosa · Child-Pugh · MELD-Na · Glasgow |
| Doses e infusões | infusão para dose · dose para infusão · déficit de ferro (Ganzoni) |

Cada folha declara a fórmula usada e a referência de origem no pé da página.

## Decisões de projeto

- **Nada é estimado por conta própria.** Faltando um campo obrigatório, a faixa de
  resultado nomeia o que falta em vez de calcular — o mesmo princípio da guarda G7
  do JARVIS PRIME: declarar ausência é resposta de primeira classe.
- **Versão explícita onde ela muda o número.** MELD-Na segue a política UNOS 2016 e
  aponta a existência do MELD 3.0; SOFA é a versão original de 1996.
- **Limites de segurança junto ao resultado**, não em nota de rodapé: ritmo máximo de
  correção de sódio, PEEP mínima do critério de Berlim, peso predito para volume
  corrente, faixas de recorte do MELD.
- **Resumo em texto** por calculadora, com dados de entrada, resultado, fórmula e
  fonte, para colar em evolução.

Estado: **apoio ao cálculo, não validado para uso clínico.** Confira unidades e
valores antes de usar; nenhuma saída substitui julgamento clínico.

## Verificação

As 25 fórmulas foram conferidas por cálculo independente (incluindo ida e volta entre
"infusão para dose" e "dose para infusão"), e a página foi verificada nos quatro
estados de tema (sistema claro, sistema escuro e as duas escolhas explícitas), em
1240 px e em 390 px, sem erro de console e sem rolagem horizontal.
