# Web Performance Case Studies

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Chrome DevTools](https://img.shields.io/badge/Chrome_DevTools-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![IA assistiva](https://img.shields.io/badge/IA-Apoio_ao_aprendizado-6D28D9?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

## Sobre o projeto

Como estudante de Engenharia de Software pela UNINTER, utilizo este repositório para transformar situações reais de navegação em oportunidades de estudo e prática. A proposta é identificar problemas de desempenho na web, investigar suas possíveis causas, testar hipóteses e documentar os resultados com evidências.

O objetivo não é apontar falhas de empresas ou julgar a qualidade de um produto. É compreender o comportamento dos sistemas, relacionar o conhecimento teórico à prática e propor melhorias que façam sentido para a experiência do usuário.

## Do estudo à prática

A investigação parte de uma observação concreta. Consulto livros, documentação técnica e referências, utilizo ferramentas de desenvolvimento para medir o comportamento da aplicação e confronto as hipóteses com os dados coletados.

A inteligência artificial é parte desse processo: ajuda a explorar conceitos, interpretar evidências, formular novos testes e aprofundar conhecimentos. A ferramenta não substitui a compreensão dos fundamentos, a verificação dos resultados nem a responsabilidade sobre as conclusões. O aprendizado está também em saber perguntar, testar, discordar e reconhecer os limites das evidências.

## Metodologia

1. **Observação:** identificar um sintoma de desempenho durante a navegação.
2. **Hipótese:** formular possíveis explicações e consultar referências técnicas.
3. **Baseline:** registrar a condição inicial com métricas e contexto da medição.
4. **Isolamento:** alterar uma variável por vez, de forma reversível e no ambiente local.
5. **Comparação:** analisar os dados antes e depois, considerando os trade-offs e fatores de confusão.
6. **Documentação:** consolidar evidências, limitações e recomendações reproduzíveis.
7. **Validação:** propor novas medições ou testes controlados para confirmar os resultados.

## Ferramentas e conhecimentos

| Ferramenta ou área | Aplicação |
|---|---|
| Chrome DevTools | Performance, traces, inspeção do DOM e renderização |
| JavaScript, HTML, CSS e SVG | Compreensão do front-end, animações, layout e pintura |
| Python | Processamento e análise de dados de desempenho |
| Git e GitHub | Versionamento e rastreabilidade dos estudos |
| Inteligência artificial | Aprendizado assistido, formulação de hipóteses e apoio à análise |

## Organização dos estudos

A estrutura prevista permite reunir diferentes casos de uma mesma empresa, sem misturar evidências ou autorizações.

```text
web-performance-case-studies/
├── README.md
├── .gitignore
├── scripts/                      # Ferramentas reutilizáveis, quando publicadas
└── companies/                    # Diretórios controlados por autorização
    └── <empresa>/
        ├── <caso-01>/
        │   ├── README.md          # Contexto, método e resultados
        │   ├── metricas.csv       # Dados revisados e derivados
        │   ├── relatorio.pdf      # Relatório técnico
        │   └── raw-traces/        # Evidências brutas: fora do Git
        └── <caso-02>/
```

A estrutura acima é ilustrativa. O repositório público inicialmente contém apenas a proposta e as regras de organização. Casos individuais serão adicionados após a autorização correspondente.

## Ética, privacidade e limites

- As análises são independentes, não invasivas e realizadas sobre a experiência de navegação e recursos disponíveis no navegador.
- Nenhuma alteração é implantada em sistemas de terceiros; experimentos locais são temporários e reversíveis.
- Empresas e casos não autorizados permanecem fora do histórico do Git. O `.gitignore` exclui os diretórios de empresas por padrão.
- A liberação de um caso exige autorização e revisão do conteúdo antes do commit. Os traces originais não são publicados automaticamente, pois podem conter informações sensíveis.
- Resultados exploratórios não equivalem a auditorias completas nem permitem presumir a intenção, a autoria ou a qualidade global do código.
- Sempre que possível, as conclusões são acompanhadas de métricas, procedimentos de reprodução e limitações.

> Aprender engenharia de software é também desenvolver a capacidade de observar, investigar e explicar por que um sistema se comporta de determinada maneira.

---

**Rodrigo Chaves** · Estudante de Engenharia de Software — UNINTER  
[Colab Developer](https://github.com/rodrigochavesoa)
