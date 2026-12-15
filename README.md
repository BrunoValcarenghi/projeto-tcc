# Projeto TCC

Template de repositório para projetos de TCC.

## Checklist

### Definição do tema

- [x] Escolher um tema de pesquisa

> [!IMPORTANT]
> Odores de codigo e refatoração

- [x] Qual a relevância deste tema? Ele já foi proposto na literatura? **Ele já existe?**
  - Provavelmente quase tudo já foi proposto na literatura. É importante especializar o tema de maneira a cobrir algo que ainda não foi proposto
  - Por exemplo, já existe um algortimo que faz isso. Mas nunca foi testado nos dados da UFSM.

> [!IMPORTANT]
> Sim, existem muitos estudos e artigos além de livros sobre o tema.
> É um tema relevante por ser pouco discutido comparado a sua relevância no mercado de trabalho (Bezerra, Damasceno e Teixeira, 2022).

- [x] Escrever uma breve descrição do problema de pesquisa (5–10 linhas)
  - "Pretendo neste trabalho implementar um algoritmo para fazer tal coisa com estes dados..."

> [!IMPORTANT]
>   Pretendo neste trabalho desenvolver uma extensão para o editor de código-fonte *Visual Studio Code*, voltada a linguagem JavaScript, a qual indicará em tempo real um conjunto delimitado de odores de código que o usuário vem cometendo durante o desenvolvimento. Além de indicar visualmente, a partir de uma formatação no trecho de código o qual não esteja conforme as boas práticas, a extensão utilizara de um mascote, o qual estará presente dentro de uma janela do editor, que irá apontar o porquê de não ser legal oq o usuário está fazendo além de indicar ao usuário o melhor caminho para corrigir e refatorar o código.  
>   A ideia principal do projeto é guiar o usuário pelo melhor caminho, sem fazer a autocorreção para o mesmo, incentivando o aprendizado do usuário, e aí que entra a função do mascote. Para não se tornar apenas uma extensão que aponta erros, o mascote vem como complemento no auxílio do aprendizado de forma que o usuário se sinta mais confortável para corrigir e aprender. No estudo conduzido por Lester(1997) o autor enfatiza o efeito que um agente pedagógico animado, mesmo que pouco expressivo, causa na interação com o usuário, trazendo uma abordagem mais motivadora e acolhedora.

- [x] Escolher entre 3 e 5 palavras-chave

> [!IMPORTANT]
>Code Smells, Refatoração, Aprendizado, Agentes Pedagógicos

- [x] Fazer uma busca preliminar no Google Scholar se já não existe algo muito parecido com o que está sendo proposto
  - [x] Caso já exista algo muito parecido, pensar em como propor algo um pouco diferente, mas inovador

> [!IMPORTANT]
> Encontrei muito conteudo parecido
>
> Já existem extensões que indentificam odores, porém sem o intuito educativo
> por exemplo: SonarQube for IDE, ESLint, CodeScene
>
> Também econtrei um projetos que tem a abordagem gamificada, exemplo CleanGame (BDTD/SBC), que visa a detecção e correcção de code-smells, porém não utiliza de agentes pedagógicos e nem roda em projetos reais
>
> Não encontrei nenhum que combine refatoração com agentes pedagógicos voltados ao auxílio na aprendizagem que funcionem em projetos reais

### Pergunta de pesquisa

- [ ] Formular uma pergunta de pesquisa clara. Qual o problema que o seu trabalho busca resolver?
- [ ] Identificar objetivos, geral e específicos
  - **Objetivo geral:** o que se pretende fazer com o seu trabalho
  - **Objetivos específicos:** são os passos que precisam ser atingidos antes de atingir o objetivo geral. Por exemplo, revisar a literatura,
    escolher um framework, implementar o algoritmo, fazer testes, etc
- [ ] Criar um repositório no GitHub para armazenar arquivos do projeto. Pode ser um fork desse aqui!
- [ ] Criar um projeto em LaTeX no [Overleaf](https://overleaf.com)
  - [ ] Leia [este arquivo](_prof_henry__Template_MDT_UFSM__2026_) para instruções
  - [ ] Compartilhar com o orientador
  - [ ] Nomear arquivo como `[TCC] <meu nome> (<ano>)`
    - Por exemplo, `[TCC] Henry (2026)`

### Busca na literatura

- [ ] Definir strings de busca para pesquisar **trabalhos relacionados** nos principais repositórios acadêmicos. Confira [esta página](https://github.com/CTISM-Prof-Henry/research/blob/main/capitulos/ARTIGOS/PESQUISANDO.md)
  - [ ] Scopus (o mais prestigiado - tem que buscar aqui)
  - [ ] Google Scholar (o maior - mas tem muita coisa que não interessa também)
  - [ ] IEEE (para artigos publicados em revistas e conferências da IEEE)
  - [ ] ACM (para artigos publicados em revistas e conferências da IEEE)
  - [ ] Existem outros, com Science Direct, Research Gate (que é uma rede social). Varia de caso a caso.
- [ ] Definir um intervalo de datas. Geralmente se busca nos últimos 5 anos
- [ ] Catalogar:
  - [ ] número de artigos encontrados com as strings de busca
  - [ ] número de artigos que foi possível baixar o PDF (às vezes, está bloqueado - esses a gente descarta)
  - [ ] A gente lê/baixa apenas alguns, não todos, quando tem muita coisa retornada
  - [ ] remover duplicatas - às vezes vem coisa repetida (achei no Scopus e depois listou no Google Scholar também)
- [ ] Baixar PDF dos artigos e armazenar no repositório do GitHub
- [ ] Criar uma planilha/lista com artigos encontrados

### Leitura inicial

O objetivo dessa fase é achar qualquer motivo para **não ler** os artigos pesquisados, pois geralmente são muitos.

- [ ] Ler título e resumo dos artigos encontrados
- [ ] Marcar artigos potencialmente relevantes
- [ ] Excluir artigos claramente fora do escopo

### Leitura intermediária

O objetivo ainda é **não ler** artigos. Mas agora já estamos começando a ler cada vez mais.

- [ ] Ler introdução e conclusão dos artigos selecionados
- [ ] Identificar os trabalhos mais importantes da área
- [ ] Registrar contribuições principais de cada artigo
- [ ] Atualizar a lista de referências relevantes

### Leitura avançada

Se um artigo chegou até aqui, quer dizer que ele é relevante. Aí não tem escapatória - vai ter que ler tudo!

- [ ] Ler artigos restantes detalhadamente
- [ ] Anotar métodos, resultados e limitações
- [ ] Identificar tendências e abordagens comuns
- [ ] Registrar citações importantes

>[!NOTE]
> Dica! Para não se perder nas referências na hora de escrever o documento no LaTeX, copie-e-cole trechos de cada
> artigo no texto, já colocando a referência BibTeX no arquivo de referências. Faça isso para cada artigo que você
> for lendo (ou seja, não deixe para fazer no fim!)
> Depois, quando você for reescrever o texto com suas palavras, lá no fim do semestre, você só precisa "costurar"
> o raciocínio de todos os trechos copiados.

### Estrutura do texto

Confira [esta página](https://github.com/CTISM-Prof-Henry/research/blob/main/capitulos/ARTIGOS/ESTRUTURA.md) para uma explicação da estrutura de artigos (parecida com TCC)

- [ ] Definir a estrutura do documento
- [ ] Criar seções no LaTeX:
  - [ ] Introdução
  - [ ] Trabalhos relacionados
  - [ ] Metodologia
  - [ ] Objetivos
  - [ ] Cronograma
  - [ ] Trabalhos futuros
  - [ ] Referências

### Escrita

Escreva o texto!

- [ ] Introdução
- [ ] Trabalhos relacionados
- [ ] Metodologia
- [ ] Objetivos
- [ ] Cronograma
- [ ] Trabalhos futuros
- [ ] Referências

### Revisão

- [ ] Revisar clareza e organização do texto
- [ ] Revisar ortografia e gramática
- [ ] Verificar formatação em LaTeX
  - [ ] zerar erros
  - [ ] (tentar) zerar warnings. Nem sempre é possível. Dá um Google!
- [ ] Conferir todas as referências e citações

### Banca

- [ ] Escolher professores para compor a banca
- [ ] Enviar convites por e-mail
- [ ] Encontrar uma data para a defesa

### Apresentação 

- [ ] Criar apresentação em slides
- [ ] Destacar problema, método de busca e principais resultados
- [ ] Ensaiar a apresentação. No máximo 30 minutos
- [ ] Antecipar perguntas na apresentação, deixar slides com respostas prontos no fim dos slides (oculto)
