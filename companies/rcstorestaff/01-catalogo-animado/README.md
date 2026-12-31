# Da investigação à produção: otimização de performance web no RC Store STAFF

## Resumo executivo

Investiguei deslocamentos de layout, imagens pesadas e animações lentas em um catálogo responsivo. Usei capturas Lighthouse, traces, comparação de arquivos e pilotos visuais para separar problemas de layout, pintura e temporização. Nas duas capturas de produção, a nota desktop passou de 76 para 100, o CLS de 0,799 para 0,008 e os bytes reportados de 2.467.708 para 901.910. São observações de capturas individuais, com navegadores e condições diferentes. O LCP permaneceu praticamente igual.

Na revisão humana, identifiquei um exercício cujo ciclo colorido durava 48 segundos, enquanto a referência temporal durava 3 segundos. Aprovei a correção dos intervalos após conferir as fases e a fidelidade visual. Minha participação incluiu definir critérios, executar o lote manualmente, avaliar amostras cegas e autorizar a integração e a publicação.

## Contexto e responsabilidade

Este estudo descreve um catálogo web responsivo com busca, seleção de exercícios, ficha editável e demonstrações animadas. Conduzi a investigação e as decisões de aceitação com apoio de agentes de IA para análise, automação e revisão. O RC Store STAFF é um produto próprio, disponível em [rcstorestaff.com.br](https://rcstorestaff.com.br/). Tive autorização para investigar, intervir e publicar as melhorias em produção. Essa possibilidade de experimentar e validar mudanças distingue este caso de estudos observacionais em sistemas de terceiros, nos quais a intervenção pode não estar autorizada. O trabalho concluído abrangeu estabilidade visual, imagens, renderização, ativos animados e dependências de rede.

O sintoma inicial era um deslocamento grande após a chegada dos cards. Havia também imagens pequenas servidas em resolução excessiva e animações com movimento aparentemente lento. Esses sintomas exigiram investigações distintas: layout, custo de pintura e temporização gravada nos arquivos.

## Método e ambiente

A sequência foi observar, formular hipóteses, estabelecer baselines, isolar variáveis, testar candidatos e decidir com base em evidências. Mantive fontes e alternativas reversíveis durante os pilotos. A aprovação visual e a autorização de integração foram humanas.

| Ambiente | Uso | Condições e limites |
|---|---|---|
| Produção inicial e final | Comparação global da página principal, E01 | Lighthouse 13.6.0, desktop, simulação de 40 ms de RTT, 10.240 Kbps e CPU 1×. Microsoft Edge 159 em 29/12 e Google Chrome 159 em 31/12, ambos baseados em Chromium. A identificação vem do agente do navegador no relatório. Índice de benchmark 1.052 e 997, respectivamente. |
| Laboratório P1 | Comparação da versão original com a corrigida, E02 | Edge Headless Chromium 159, Lighthouse 13.6.0, servidor local sem cache. Desktop 1350×940, DPR 1, CPU 1×. Mobile 412×823, DPR 1,75, CPU 4×, RTT 150 ms e 1.638,4 Kbps simulados. Três capturas padrão por grupo. |
| Laboratório P2–P4 | Testes de ativos, traces e regressão, E03–E08 | Navegador Chromium, perfis desktop e mobile emulado. Séries e condições variaram por experimento. Comparações válidas dentro de cada série, com as ressalvas indicadas. |

No relatório de produção, a emulação de tela estava desativada nos dois casos. Os campos de dimensões do JSON não estabelecem o viewport efetivo. Os perfis locais tinham viewports explícitos. Os números de produção são uma captura por data, com CDN, carga e cache não controlados. A seleção aleatória de imagens pode variar entre navegações; não houve medição de campo. O trabalho em laboratório não mede dados de campo.

## Diagnóstico inicial

Uma captura desktop mostrou CLS de aproximadamente 0,799. No trace, o JSON do catálogo começou a ser solicitado em cerca de 0,561 s e terminou em 0,859 s. Perto de 0,900 s, a inserção dos cards deslocou o rodapé para fora da viewport. O deslocamento desse evento foi aproximadamente 0,784. A hipótese principal foi que a grade vazia não reservava espaço. A visibilidade do acesso à ficha durante a inicialização também merecia verificação.

Em paralelo, o peso dos arquivos de imagem e a cadência de alguns GIFs sugeriam causas independentes. A investigação evitou tratar todo movimento lento como efeito da rede.

## P1 — Estabilidade visual

**Hipótese.** A grade vazia e a mudança de visibilidade de um controle deslocavam elementos já visíveis.

**Experimento.** Reservei espaço para a grade responsiva desde o primeiro render e estabilizei a área do controle da ficha. Comparei versões locais com três navegações por perfil. O atraso artificial de 400 ms no JSON foi testado separadamente dos ensaios padrão.

| Perfil local | Versão | Performance mediana | CLS mediano | LCP | FCP | TBT | Speed Index |
|---|---|---:|---:|---:|---:|---:|---:|
| Desktop | Original | 78 | 0,5902 | 271 ms | 271 ms | 0 ms | 393 ms |
| Desktop | Corrigida | 100 | 0 | 266 ms | 266 ms | 0 ms | 416 ms |
| Mobile | Original | 91 | 0,1944 | 923 ms | 923 ms | 25 ms | 1.482 ms |
| Mobile | Corrigida | 100 | 0 | 926 ms | 926 ms | 24,5 ms | 1.164 ms |

O CLS das amostras corrigidas ficou abaixo de 0,1. O Speed Index desktop piorou na mediana local. A captura mobile inicial com atraso mostrou TBT de 29 ms contra 260 ms, mas três novas capturas por versão deram medianas de 33 e 9,09 ms, respectivamente. As faixas foram 17,58–57,59 ms e 0–28 ms. A diferença inicial não persistiu. Mantive o tratamento de layout e não atribuí o TBT isolado à correção.

**Decisão.** Preservar a reserva de espaço, a responsividade e os testes de busca, seleção, ficha, estado vazio e erro de carregamento. A meta era estabilidade, sem prometer melhora em todas as métricas.

## P2 — Imagens de interface

**Hipótese.** Logos e ícones eram transferidos em dimensões muito superiores às exibidas.

**Experimento.** Gerei variantes proporcionais, verificando transparência, nitidez, perfil de cor e dimensões reservadas. O ícone de 1.310.444 bytes, exibido em 28×28, recebeu uma variante de 56×56. O logo de 1024×899, exibido perto de 57×50, recebeu variante proporcional de aproximadamente 114×100. Preservei os originais e validei os links e a acessibilidade.

A extensão reutilizou variantes adequadas em ficha, páginas institucionais e loja. A comparação visual em DPR 2 revelou diferença de cor em uma variante do logo. A incorporação do perfil de cor corrigiu a diferença observada. O ícone distinto de uma página foi tratado separadamente.

| Recursos medidos localmente | Antes | Depois |
|---|---:|---:|
| Logo e ícone na ficha | 1.393.276 B | 7.274 B |
| Logo e ícone na página administrativa | 1.601.218 B | 8.378 B |
| Imagem compartilhada na loja, desktop | 1.310.645 B | 1.217 B |
| Imagem compartilhada na loja, mobile | 1.310.645 B | 1.921 B |

São bytes HTTP dos recursos, incluindo cabeçalhos, em cache frio e duas capturas por perfil. Não representam o peso total da página. A página principal já usava as variantes e permaneceu em 6.712 B para esses recursos.

## P3.1 — Renderização e estado de loading

**Hipótese.** O atributo de lazy loading permanecia depois da carga e um seletor CSS mantinha o efeito de loading ativo. O efeito podia provocar pintura contínua sem mudar os tempos internos dos GIFs.

**Experimento.** Comparei os mesmos 12 GIFs em três pares por perfil. Os traces de desempenho foram gravados sem captura contínua de quadros. Em paralelo, testei imagens concluídas, em cache, com erro e recriadas pela busca.

| Mobile emulado, mediana | Efeito ativo | Efeito encerrado |
|---|---:|---:|
| Callbacks requestAnimationFrame em cerca de 6 s | 222 | 362 |
| Intervalo p95 de requestAnimationFrame | 33,4 ms | 16,7 ms |
| Soma de eventos Paint | 5.901 ms | 92 ms |
| Soma de eventos RasterTask | 3.832 ms | 579 ms |
| Soma de RunTask da thread principal | 6.691 ms | 2.694 ms |

No desktop os callbacks ficaram perto de 361 nas duas variantes. Os eventos podem ser aninhados e executar em paralelo. As somas não são tempos exclusivos de CPU e não devem ser somadas. Callbacks medem oportunidades de atualização da página, não FPS reais dos GIFs.

**Decisão.** Separar o estado de carregamento do atributo lazy e encerrar o efeito ao carregar ou falhar. Manter dimensões, tratamento de erro e lazy loading. Os testes observados não garantem a mesma melhora em todo dispositivo.

## P3 — Temporização e eficiência dos ativos animados

### Pilotos

O inventário de 800 miniaturas mostrou intervalos muito diferentes, incluindo 40, 240 e 440 ms. A miniatura piloto de um exercício tinha 45 quadros de 440 ms, ciclo de 19.800 ms. A referência visual colorida tinha 42 quadros de 40 ms, dois de 440 ms e um de 1.480 ms, ciclo de 4.040 ms. O original temporal tinha 101 quadros de 40 ms e o mesmo ciclo de 4.040 ms.

A hipótese de erro de temporização foi confirmada ao comparar quadros e fases. Gerei candidatos sem impor FPS global. Validei pixels compostos, ordem, intervalos, ciclo e loop; consolidação de quadros idênticos só foi aceita quando equivalente. A miniatura GIF otimizada preservou compatibilidade visual com a grade. O WebP animado sem perdas foi escolhido para detalhes de 400×400, com exceção aprovada de 500×500 para um caso. O piloto também comparou WebP para miniaturas, sem assumir que seria menor ou visualmente superior em todos os casos.

### Lote e qualidade

Preparei scripts Python com Pillow e NumPy, inventário por código, dry-run, limites de processos, manifesto por exercício, hashes, gravação atômica, bloqueio e retomada. Testes automatizados cobriram duração variável, quadros idênticos, loop, falha de gravação e retomada. Executei o lote manualmente e aprovei etapas seletivas após revisar os resultados preparados com apoio de IA.

O lote inicial produziu 784 WebPs aprovados e 132 GIFs aprovados. Fontes incompatíveis com a restrição inicial de paleta foram tratadas separadamente para recuperar os detalhes. A revisão seletiva de 665 miniaturas aprovou 334 e deixou 331 pendentes. Pilotos de paleta compararam erro de cor, peso e estabilidade temporal. Paletas locais por quadro reduziram alguns erros médios, mas introduziram risco de cintilação e tamanho maior. A seleção iterativa de paleta global foi mais útil na amostra de 24 casos, com 15 aprovações pelos limites originais contra 14 da estratégia de cores raras.

A consolidação final de 800 miniaturas reuniu 469 pelos limites originais, 30 por avaliação visual individual e 301 pelo critério revisado. As avaliações cegas abrangeram 14 e depois 16 candidatos. Os oito desvios de movimento apontados na segunda rodada estavam nas miniaturas antigas; o controle idêntico foi consistente. Três casos fora do envelope foram aceitos individualmente. O critério revisado não é um limiar perceptivo universal. A revisão regional e amostral reduz incerteza, sem equivaler à avaliação humana de cada quadro.

A tabela registra a integração anterior às correções finais de 899–901 (E05).

| Ativos em disco | Antes | Depois | Redução |
|---|---:|---:|---:|
| 800 miniaturas GIF | 66.749.243 B | 51.288.976 B | 23,16% |
| 800 detalhes GIF para WebP sem perdas | 341.613.131 B | 147.540.904 B | 56,81% |
| Total dos ativos referenciados | 408.362.374 B | 198.829.880 B | 51,31% |

No inventário posterior às seis substituições, somei os tamanhos registrados no manifesto final (E10). Os totais finais foram novamente 51.288.976 B de miniaturas e 147.540.904 B de detalhes, ou 198.829.880 B no conjunto. Os hashes dos seis ativos mudaram; os totais coincidem com os da etapa anterior. O CSV identifica as etapas separadamente.

A comparação considera ativos referenciados, não o espaço total do projeto com fontes e backups. Na grade fixa de 12 imagens, o CDP registrou 972.732 → 798.494 bytes de transferência, redução de 17,91% naquela amostra com cache desativado. Cabeçalhos HTTP estão incluídos. Uma visita real pode carregar outros recursos.

### Correções de temporização 899–901

Após a integração, o responsável identificou três demonstrações lentas. A análise revelou que a versão visual colorida já continha intervalos diferentes da referência temporal. A grade podia aumentar o custo de renderização, mas não explicava os ciclos incorretos do próprio arquivo.

| Exercício | Ciclo da referência temporal | Ciclo colorido incorreto | Ciclo corrigido |
|---|---:|---:|---:|
| 899 | 2.600 ms | 5.280 ms | 2.600 ms |
| 900 | 3.000 ms | 48.000 ms | 3.000 ms |
| 901 | 1.160 ms | 2.070 ms | 1.160 ms |

Comparei fases e ordem, transferi os intervalos da referência temporal para candidatos visuais isolados e validei os seis derivados por hash, composição, intervalos, ciclo e loop. Após aprovação humana, apenas esses ativos foram substituídos. A verificação em produção confirmou hashes e tempos. O catálogo final tinha 799 registros, com uma exclusão intencional preservada.

## P4 — Cadeia de dependências

**Hipótese.** A minificação da folha principal poderia antecipar a pintura. A inspeção mostrou folhas descobertas cedo pelo parser e bloqueio de renderização. Em outra página, uma importação adicional de tipografia formava uma cadeia própria.

| CSS | Original | Candidato |
|---|---:|---:|
| Arquivo | 13.065 B | 8.119 B |
| Gzip local | 3.631 B | 2.260 B |

A redução comprimida foi de 1.371 B, ou 37,76%. Em três pares desktop, o FCP foi aproximadamente 436 → 256, 254 → 254 e 304 → 305 ms. O Speed Index mediano desktop passou de 304 para 327 ms no candidato. Mobile e traces também variaram. Mantive o CSS original porque não houve benefício temporal consistente suficiente para justificar a mudança.

## Resultado em produção

As duas capturas individuais da página principal estão em E01. Os valores de bytes são o peso total reportado pelo Lighthouse. Não são o tamanho do pacote de publicação.

| Métrica | 29/12 | 31/12 | Variação observada |
|---|---:|---:|---:|
| Performance | 76 | 100 | +24 pontos |
| CLS | 0,799115 | 0,007588 | −99,05% |
| LCP | 530,1 ms | 532,4 ms | +2,3 ms |
| FCP | 530,1 ms | 532,4 ms | +2,3 ms |
| TBT | 0 ms | 0 ms | 0 ms |
| Speed Index | 1.093,1 ms | 575,6 ms | −47,34% |
| Peso total Lighthouse | 2.467.708 B | 901.910 B | −63,45% |
| Duração da cadeia crítica mais longa | 1.002 ms | 229 ms | −77,15% |

Reduções percentuais usam os valores originais antes do arredondamento. A duração da cadeia vem da árvore de dependências de rede do relatório. A diferença de 2,3 ms no LCP não demonstra uma alteração consistente. A nota 100 e a redução de bytes não permitem atribuir o resultado a uma única etapa.

O pacote estático de publicação foi comparado ao conjunto de arquivos versionáveis em checkout limpo. A soma passou de 842.161.144 B para 430.197.351 B, redução de 48,92%. Essa medida inclui fontes antigas no conjunto de comparação e exclui compressão HTTP e pacotes de funções. Não representa tráfego de uma sessão.

## Entrega e verificação

Organizei as mudanças em três commits convencionais para interface, ativos compartilhados e publicação. A branch de trabalho passou por revisão em pull request. O merge preservou os commits originais. O build gerou um diretório público explícito e empacotou apenas as funções autorizadas. A verificação de produção confirmou a versão esperada, busca, seleção, ficha, loja, ativos e função pública de ofertas.

Os testes locais cobriram caminhos de sucesso, erro, cache, rolagem, busca vazia e edição manual da ficha. A validação de produção usou navegação isolada e requisições de leitura. A instalação como Web App foi aprovada em iPhone pelo responsável. Não há comprovação de instalação Android ou funcionamento offline.

O manifesto PWA foi servido com tipo genérico e cinco regras de redirect foram rejeitadas pela plataforma. Uma proposta local removeu somente essas regras e preservou as 25 válidas. O ajuste de MIME e a limpeza dos redirects ficaram para manutenção futura. A publicação foi controlada e os builds foram desativados pelo responsável após a validação. A revisão do pacote público e a retirada de material legado foram tratadas sem expor detalhes de segurança.

## Colaboração, trade-offs e aprendizados

A IA apoiou a formulação de hipóteses, a leitura de traces, a criação de scripts e testes e a organização dos resultados. Revisei propostas, defini critérios, executei o lote em ambiente local, avaliei amostras visuais cegas e autorizei cada etapa de integração. Identifiquei os três exercícios lentos durante a validação visual. A aprovação final não foi delegada à ferramenta.

O caso ilustra performance engineering como ciclo de medição, hipótese e revisão. A otimização de recursos reduziu bytes de arquivos e, em uma amostra, a transferência. Isso pode favorecer eficiência de recursos, mas não medimos energia ou carbono. Uma discussão de Green Software exige dados adicionais para quantificar impacto ambiental.

A fidelidade de cor teve custo de compressão. Os critérios visuais revisados mantiveram risco residual, e algumas saídas cresceram para recuperar a cadência ou preservar detalhes. Os testes de laboratório foram limitados por amostragem, emulação e diferenças de ambiente. Leituras de trace podem incluir eventos sobrepostos. Uma aprovação visual em tela não substitui testes em todos os aparelhos.

## Referências de evidência sanitizadas

| ID | Fonte primária preservada pelo responsável | Uso neste estudo |
|---|---|---|
| E01 | Relatórios Lighthouse desktop de produção, 29/12 e 31/12 | Métricas globais e árvore de dependências |
| E02 | Relatório P1 e resumos de repetição com atraso | CLS, condições locais e dispersão de TBT |
| E03 | Relatório P2 e extensão, medições de transferência | Imagens de interface e comparação visual |
| E04 | Relatório P3.1 e resumos de traces | Loading, callbacks e eventos de pintura |
| E05 | Relatórios dos pilotos e validação do lote | Formatos, tamanho, tempos e retomada |
| E06 | Relatórios de avaliações cegas e consolidação | Critérios de quantização e decisões humanas |
| E07 | Diagnóstico e verificação dos três exercícios | Correspondência de fases e ciclos |
| E08 | Relatório P4 e medianas Lighthouse | Experimento de CSS e decisão de manter o original |
| E09 | Revisão de entrega e relatório de produção | Build, regressões e aprovação final |
| E10 | Manifesto consolidado após as correções finais | Totais finais por formato e hashes dos derivados |

## Procedimentos para reprodução

Os procedimentos abaixo descrevem como repetir os experimentos em uma implementação autorizada. As referências técnicas foram acrescentadas para reprodução e consulta. Não representam uma lista de fontes necessariamente consultadas durante o trabalho.

| Experimento | Procedimento resumido |
|---|---|
| CLS | Sirvo as duas versões localmente, fixo viewport, CPU, rede e cache e repito as navegações. Gravo o trace, localizo o deslocamento após inserir os cards e comparo a versão com espaço reservado. Testo também atraso de 400 ms no catálogo em uma série separada. |
| Renderização | Uso os mesmos 12 GIFs e os mesmos perfis em três pares de traces, sem captura contínua de quadros. Comparo callbacks requestAnimationFrame, Paint, RasterTask e RunTask. Inspeciono imagens carregadas, em cache, com erro e recriadas pela busca. |
| Imagens de interface | Comparo o tamanho exibido com as dimensões da fonte. Gero variantes proporcionais para alta densidade, preservo transparência e perfil de cor e verifico a aparência em DPR 1 e 2. Meço os bytes HTTP com cache frio. |
| Animações | Leio os quadros compostos e seus intervalos com Pillow, redimensiono apenas as miniaturas e comparo a sequência visual, os tempos acumulados e o loop. Para GIF, avalio o erro de quantização com NumPy e inspeção visual. Para WebP sem perdas, comparo os pixels compostos. Publico cada derivado atomicamente e registro a aprovação após conferir o hash no destino. |
| Dependências | Inspeciono a ordem, a prioridade e o bloqueio de renderização na aba Network e no trace. Comparo três pares de uma versão CSS candidata com o original, mantendo o perfil de medição. Examino a dispersão antes de decidir. |

Para uma captura Lighthouse em ambiente autorizado, posso usar a CLI com versão fixa e salvar o JSON. Repito a navegação com o mesmo navegador, viewport, cache e perfil de simulação, registrando as versões e a dispersão. O comando ilustrativo pressupõe um navegador Chromium disponível e uma aplicação local em execução.

```sh
npx --yes lighthouse@13.6.0 http://localhost:8080 --preset=desktop --throttling-method=simulate --output=json --output-path=./relatorio.json
```

Referências oficiais para reprodução

- [Lighthouse CLI e opções](https://github.com/GoogleChrome/lighthouse/blob/main/docs/readme.md)
- [Chrome DevTools Performance](https://developer.chrome.com/docs/devtools/performance/overview)
- [Chrome DevTools Network](https://developer.chrome.com/docs/devtools/network/reference)
- [Árvore de dependências de rede](https://developer.chrome.com/docs/performance/insights/network-dependency-tree)
- [Prevenção de mudanças de layout](https://web.dev/articles/optimize-cls)
- [Elemento img e carregamento](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img)
- [Pillow — formatos GIF e WebP](https://pillow.readthedocs.io/en/stable/handbook/image-file-formats.html)
- [NumPy — operações de média](https://numpy.org/doc/stable/reference/generated/numpy.mean.html)

Os relatórios, traces, capturas e manifestos originais permanecem no projeto de origem. A tabela de métricas deste caso contém somente dados derivados e revisados. Nenhum link privado ou dado bruto foi incluído.

## Próxima manutenção — ainda planejada

As páginas de loja e administração tiveram baselines individuais em 31/12. A loja registrou 74 pontos e LCP de 8,63 s; a página administrativa, 90 pontos e LCP de 2,01 s. Investigações futuras podem avaliar imagens grandes, descoberta do LCP, fontes e carregamento de scripts, preservando publicidade, links e proteção de formulários. Também permanecem os dois ajustes transversais de MIME do manifesto e redirects inválidos.

Essas hipóteses ainda não foram implementadas. Novas baselines repetidas em desktop e mobile, com estado de conteúdo controlado, devem anteceder qualquer piloto. As estimativas do Lighthouse não são ganhos garantidos.
