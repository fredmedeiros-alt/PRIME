# Parecer editorial — texto sobre o Congresso Goiano de Terapia Intensiva (SOTIEGO)

**Material avaliado:** primeira versão do texto institucional/jornalístico sobre a participação da
equipe de Terapia Intensiva do Hospital Municipal Milton Pessoa Morbeck e de acadêmicos do UNIVAR no
Congresso Goiano de Terapia Intensiva, com dez trabalhos aprovados.

## Nota: 7,5 / 10

Conteúdo forte, português correto e mensagem institucional bem definida. A nota não é maior porque o
texto, como peça jornalística, deixa de fora informações básicas de reportagem e mistura vozes.

### O que já estava bom (e foi preservado)
- Tema e ângulo relevantes: pesquisa produzida dentro do SUS, no interior, a partir da própria casuística.
- Ideia central do "ciclo virtuoso" (assistir → avaliar → aprender → ensinar → melhorar) com o paciente no centro.
- Trecho de maior força retórica, aproveitado como destaque: *"É o conhecimento produzido dentro do SUS
  ultrapassando as paredes da UTI…"*.
- Estrutura de benefícios por público (aluno, profissionais, instituição, população).
- Assinatura conceitual "Assistência. Ensino. Ciência."

### Correções aplicadas
1. **Hierarquia jornalística (pirâmide invertida).** A notícia — dez trabalhos aprovados — estava no
   terceiro parágrafo. Passou para o título e para o lide.
2. **Título.** Reescrito para ser factual e conter o número (antes: enumeração de três substantivos,
   sem o fato novo).
3. **Voz do texto.** Retirado o "nós" ("nossa equipe", "nossos resultados"), que conflitava com a
   terceira pessoa do restante. O texto passou a ser integralmente em terceira pessoa; a voz
   institucional foi concentrada no destaque e no box "Reconhecimento institucional".
4. **Referência temporal.** "Neste sábado" não funciona em documento impresso e datado; substituído por
   campo de data (a preencher) no cabeçalho e na ficha do evento.
5. **Parágrafos de uma linha.** Os blocos fragmentados (típicos de rede social) foram reunidos em
   parágrafos jornalísticos, com dois intertítulos de apoio.
6. **Precisão institucional.** SOTIEGO citada com o nome completo uma única vez; "universidade" ajustado
   para o vínculo real de formação (curso de Medicina do UNIVAR); acrescentada a localização
   Barra do Garças (MT) — dado ausente no original.
7. **Redundâncias.** Cortadas repetições ("marco importante… importante", "assistência" em excesso) e o
   trecho que apenas reafirmava a lista de benefícios.
8. **Dados em evidência.** Criada a faixa de números (10 trabalhos / 1 UTI / 3 eixos) e a ficha do evento,
   que dão ancoragem factual à peça.
9. **Fechamento institucional.** Acrescentado, conforme solicitado, box de valorização da iniciativa da
   gestão hospitalar e do UNIVAR, sem tom laudatório excessivo — vinculando a decisão institucional ao
   resultado (preceptoria, método, tempo de discussão clínica → segurança do paciente).

### Ainda faltam dados (nota de edição no PDF)
Para chegar a 9–10 como peça jornalística, incluir antes da divulgação:
- data do congresso;
- número de profissionais e de acadêmicos que participaram;
- nome e função do coordenador da UTI e do preceptor responsável;
- linhas temáticas dos dez trabalhos (e a modalidade de aprovação: pôster / tema livre);
- uma declaração atribuída — gestão do hospital ou coordenação do curso de Medicina. Uma citação
  nominal eleva muito a credibilidade do texto e permite tirar do impessoal as frases de maior impacto.

Nada disso foi inventado no texto final: o que não estava no material de origem ficou como campo a
preencher.

## Arquivos
- `release-congresso-sotiego.html` — fonte editável da peça (A4, 2 páginas).
- `release-uti-hmmpm-univar-congresso-goiano.pdf` — versão final para impressão/envio.
- `fonts/` — fontes embutidas (Source Serif 4 e Inter) usadas na geração do PDF.

### Como regerar o PDF depois de editar o HTML
```
chrome --headless --no-pdf-header-footer \
  --print-to-pdf=release-uti-hmmpm-univar-congresso-goiano.pdf \
  --virtual-time-budget=5000 release-congresso-sotiego.html
```
