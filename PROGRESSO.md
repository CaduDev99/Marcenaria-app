# Progresso — App de Cálculos para Marcenaria

## Arquivo atual
- Protótipo em arquivo único: `calculadora-gaveta.html` (HTML, CSS e JavaScript puros).
- Não migrar para React + TypeScript até aprovação após validar funções e regras.

## Divisão de trabalho
- **Lógica, cálculos e novas funções:** Claude.
- **Visual, CSS, organização de tela e usabilidade:** Antigravity.
- **Regra:** manter todos os IDs, nomes de campos e chaves do `localStorage` compatíveis ao aplicar melhorias visuais.

## Já feito
- Tela inicial: data/hora, nome da marcenaria no topo, cartões por situação (*Em andamento*, *Concluídos*, *Cancelados*), filtro de prioridade por prazo (vermelho ≤ 7 dias/atrasado, amarelo 8–60, verde > 60, cinza sem data).
- Configurações: tema automático, claro ou escuro, e nome no topo.
- Fluxo em 4 etapas: **Medidas**, **Montar**, **Peças**, **Orçamento** (unidade `mm` ou `cm`, aceita vírgula ou ponto).
- Calculadoras de **gaveta** (telescópica), **caixa** (divisórias e prateleiras, montagem laterais ou base/topo por fora, fundo parafusado ou em rasgo) e **portas** (abrir, correr, basculante), com desenhos SVG, frestas de regulagem e animação 3D.
- Lista de peças por projeto, peças próprias e catálogo pessoal.
- Plano de corte guilhotinado (disco, refilo e veio) + algoritmo validado em 2.000 listas aleatórias sem sobreposição.
- Orçamento com materiais, lojas, mão de obra, logo, PDF do cliente e PDF interno (`jsPDF`).
- Trava *"Conferi as medidas no local"* antes dos cálculos e do plano de corte.

### Etapa 1 — Teste em navegador real (390×844) e correções ✅
- Corrigido estouro horizontal nas 4 abas (`1. Medidas` a `4. Orçamento`) em telas de 390px.
- Contidas as animações 3D das portas dentro de cada cartão (sem sobrepor o cartão vizinho).
- Ajustado alinhamento e área de toque (`≥ 42px`) nos botões do catálogo (`Usar`/`Apagar`) e da tela inicial (`Abrir`/`Excluir`).
- Corrigido contraste da legenda `C` no desenho SVG da caixa em tema escuro.
- Validado fluxo completo sem erros de console: tema, unidade `mm` ↔ `cm`, cálculos (gaveta 500/15/13 → 474 e 444), plano de corte, orçamento (`R$ 2.120,00`), download de PDF e persistência no `localStorage`.

### Etapa visual — Plano de corte colorido + CSS profissional e seções recolhíveis ✅
- Plano de corte inspirado no modelo de oficina: cor pastel distinta por tipo de peça (peças iguais têm a mesma cor), medida horizontal em azul no topo, medida vertical em roxo girada na esquerda, identificador (`N 1`, `N 2`…) no canto inferior direito, legenda colorida agrupada por peça e áreas de sobra com hachura diagonal.
- CSS profissional com tema claro e escuro, tipografia limpa, cartões bem espaçados, botões grandes (≥ 44px), barra inferior fixa para as 4 etapas e redução de poluição visual usando blocos recolhíveis (`<details>`) para campos secundários.
- Revalidado em navegador real (390×844, temas claro e escuro) sem erros de console e sem estouro horizontal.

### Ajustes de usabilidade e pagamento nos concluídos ✅
- Botão de Configurações virou um ícone redondo de engrenagem (SVG, `42×42`, sem texto) alinhado à direita na mesma linha da data/hora.
- Painel de Configurações abre/fecha com animação suave e tem botão **Salvar**, que aplica tema e nome no topo e fecha o painel automaticamente.
- Transições suaves de deslize lateral entre filtros da tela inicial (`Em andamento`/`Concluídos`/`Cancelados`), abas de montagem (`Gaveta`/`Caixa`/`Portas`) e as 4 etapas, além de suporte a gesto de swipe horizontal no celular.
- Controle de pagamento (`p.pago`) para projetos **Concluídos**: selo vermelho **`⚠ Não pago`**, aviso `X p/ pagar` no cartão *Concluídos*, banner de alerta no topo da aba, ordenação dos não pagos primeiro e botão rápido **`Marcar pago`** / **`Marcar não pago`** (pago vira selo verde **`✓ Pago`**).

### Maquete 2D interativa + prévia CSS 3D giratória (Opção A) ✅
- Nova sub-aba **`Maquete`** dentro de `2. Montar` (`Maquete` | `Gaveta` | `Caixa` | `Portas`), usando automaticamente `L`, `A`, `P` e `E` do projeto (em `mm` ou `cm`).
- **Editor 2D frontal proporcional:** colunas configuráveis (`1` a `6`, largura `Auto` proporcional `1×` / `1,5×` / `2×` ou medida fixa em `mm`/`cm`) e blocos de `Cabideiro`, `Gavetas` (com quantidade), `Prateleiras` (com quantidade), `Maleiro`, `Espelho` e `Vão livre` (altura `Auto` ou fixa). Rótulos das colunas em 2 linhas (`C2 (2×)` / `450`) para não cortar em móveis com 4+ colunas.
- **Maleiros adaptáveis:** opção de **maleiro inteiro no topo** (faixa de fora a fora com altura e divisões editáveis) e/ou tipo **Maleiro** dentro de uma coluna específica.
- **Reorganização:** tocar para editar, mover com setas (`← ↑ ↓ →`), **`⇄ Trocar`** (2 toques, ideal para celular) e arrastar/soltar no desktop; ao trocar um bloco de altura fixa para uma coluna que ficaria vazia acima, completa automaticamente com `Vão livre`.
- **Prévia “3D Girar” (CSS 3D leve, 100% offline):** giro **360° livre** na horizontal (±75° na vertical) com traseira fechada (`Fundo`), `backface-visibility: hidden` nas etiquetas frontais, **zoom** de `60%` a `240%` (botões `−` / `100%` / `+`, roda do mouse e pinça com 2 dedos no celular) e botões rápidos `Frente`, `Ângulo` e `Costas`.
- **Persistência:** estrutura salva em `p.d.maquete` dentro de cada projeto no `localStorage`, pronta para futura geração automática de peças e plano de corte.
- Testado em navegador real (390×844, tema escuro): 0 erros de console, 0 estouro horizontal, reorganização, maleiros adaptáveis, giro 3D e persistência após recarregar validados.

## Decisões de marcenaria e produto confirmadas
- **Direção do veio:** o marceneiro escolhe a direção do veio **por peça** (vertical, horizontal ou sem veio), em vez de o app fixar sozinho. *(Pendente na lógica: hoje `Portas` e `Fundo` salvam `largura × altura`, fazendo peças altas parecerem não caber em chapas `2750 × 1850` com veio marcado.)*
- **Maquete (Opção A aprovada):** editor **2D frontal interativo** para montar colunas/compartimentos (`Cabideiro`, `Gavetas`, `Prateleiras`, `Maleiro`, `Espelho`, `Vão livre`) e **reorganizar** trocando blocos de lugar (arrastar e/ou tocar + setas `← → ↑ ↓`, pensado para celular), mais botão **“Ver em 3D”** em CSS 3D leve e giratório com o dedo/mouse (100% offline, sem Three.js por enquanto). Os dados ficam salvos em cada projeto (`p.maquete`) para depois gerar automaticamente lista de peças e plano de corte.
- **Maleiros adaptáveis:** o marceneiro pode configurar maleiro tanto como **faixa inteira de fora a fora** (acima das colunas) quanto **em apenas uma coluna específica**.
- **Cálculos internos:** sempre em milímetros (`mm`).
- **Regra de segurança:** se faltar alguma regra de marcenaria, perguntar antes de implementar.

## Pendências e próximos passos
1. **Exportar e importar cópia dos projetos** (backup em arquivo JSON).
2. **Direção do veio por peça** (horizontal / vertical / sem veio) + separar plano de corte por **material/cor** e mostrar **ordem dos cortes**.
3. **Gerar peças automaticamente a partir de `p.d.maquete`** (integrar a maquete às calculadoras e ao plano de corte).
4. **Testar no celular físico** (teclado numérico, seletor de data, swipe lateral, giro 3D, download/compartilhamento de PDF).
5. **Validar regras com o marceneiro** usando um móvel real (incluindo escolha de cobertura da dobradiça: total, metade ou embutida).
6. **Catálogo pronto** de peças, módulos e ferragens.
7. **Organizar dados da marcenaria e ajustes padrão** numa tela separada de Configurações + prévia visual da logo salva.
8. **Futuro (não fazer agora):** 3D avançado (Three.js), PWA sem internet, React + TypeScript + Vite, IndexedDB (Dexie), Vitest, login e backup pago na nuvem (Supabase).
