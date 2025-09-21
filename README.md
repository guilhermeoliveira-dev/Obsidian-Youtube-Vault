# Obsidian Youtube Vault

Este projeto tem como propósito facilitar a organização e produção de vídeos do youtube, organizando a tarefa de fazer cada vídeo e fornecendo uma ferramenta para escrita dos roteiros em forma do Obsidian, bem como espaço para os mesmos e para os vídeos em si.

Este repositório também é um _vault_ para o software de edição de texto e anotações _Obsidian_, que além de ser uma ferramenta open-source de edição de texto, também possui uma vasta comunidade de usuário ativos e por consequência uma grande quantidade de plug-ins feitos pela comunidade como o _Projects_ e o _Templater_ que são utilizados aqui.

## Usabilidade

### Criando o projeto

Para criar o projeto, basta instalar o Obsidian no seu computador e clonar este repositório onde desejar que ele fique. Após isso o Obsidian deve reconhecer essa pasta como um vault já configurado e funcionar imediatamente.

### Utilizando os plugins

Para criar um projeto de vídeo, basta clicar com o botão direito em _dados_atual_ em _Projects_Dados_ e selecionar  "Criar nova nota com Templater"  ou "Create new note from Templater" caso o seu Obsidian esteja em inglês.

![Alt text](Docs/botao_templater.png)

Em seguida, será solicitado:

- O título do vídeo
- Os tipos de vídeo
	- É necessário que clique no(s) tipo(s) desejado(s), depois pressione Esc para confirmar.
- Os tópicos do vídeo
	-  É necessário que clique no(s) tipo(s) desejado(s), depois pressione Esc para confirmar.

Após isso, será criado o arquivo referente ao vídeo, bem como uma pasta com seu nome em Videos/nome-do-video, e também um arquivo referente ao roteiro dentro desta pasta. Também será autopreenchida a descrição do vídeo com o padrão e as tags, bem como outros atributos menores, como datas e status de produção.

Após isso, basta produzir o vídeo conforme a sua vontade. O campo _status_ indica o progresso de cada vídeo, então pode ser atualizado conforme o desenvolvimento entre:

- Backlog
- Roteirização
- Gravação
- Publicação

E, por fim, o checkbox _publicado_ indica que o vídeo está postado. O projeto do Projects está configurado para usar estes status, porém é simples adicionar mais status simplesmente mudando as configurações da visualização de Kanban conforme melhor se adeque ao caso de uso particular, e apenas usar estas (alterando o status de cada projeto, já que é apenas um texto).

### Personalizar tópicos e tipos de vídeo

Para personalizar os tópicos e os tipos do vídeo, basta alterar a lista referente que está no início do [Template_Video.md](Projects_dados/Templates/Template_Video.md), sendo as linhas com as variáveis:
``` javascript
const allTopics = ["Tópico 1", "Tópico 2", "..."]; 
const allVideoTypes = ["Tipo 1", "Tipo 2", "..."]; 
```

### Personalizar descrição padrão

A descrição padrão que vem automaticamente em cada vídeo pode ser encontrada no arquivo [Template_Video.md](Projects_dados/Templates/Template_Video.md). 

Lembrando que a descrição pode ser alterada posteriormente, é claro. O arquivo serve apenas como base para acelerar o processo.

### Organização do vault

Algumas pastas estão presentes no vault puramente pensando na expansão, como _Videos Antigos_ e _dados_antigo_, que servem para "aliviar o estresse" das pastas principais, pois seria impossível interpretar o quadro Kanban normalmente com o alto número de vídeos antigos já finalizados ou até abandonados. 

Para isso, basta mover os arquivos de _Projects_dados/dados_atual/video-que-quero-mover.md_ para _Projects_dados/dados_antigo/video-que-quero-mover.md_. Também deve fazer o mesmo movendo a pasta _Videos/video-que-quero-mover/_ para _Videos Antigos/video-que-quero-mover/_, garantindo a organização destas pastas.

## Sobre os Plugins

### Projects (plugin)

O Projects tem uma função simples: catalogar cada vídeo como se estivesse armazenado em um banco de dados. O plugin foi descontinuado e agora se encontra fora da aba de plugins da comunidade, mas ainda pode ser baixado pelo GitHub e está incluso nesse repositório.

O vault leva em consideração o atributo _status_ presente no [Template_Video.md](Projects_dados/Templates/Template_Video.md) para ordenar a visualização Kanban.

### Templater (plugin)

O Templater tem objetivamente o papel mais complexo nesse repositório, pois ele é quem permite a alta customização do projeto envolvendo o [Template_Video.md](Projects_dados/Templates/Template_Video.md) na hora de criar cada vídeo. 

Dentro de [Template_Video.md](Projects_dados/Templates/Template_Video.md), há um script feito em JavaScript que pode ser executado ao criar uma nota dentro do diretório _Projects_dados/dados_atual/_ e ao executar, pergunta qual o nome do vídeo, qual o(s) tipo(s) do vídeo, bem como qual o(s) tópico(s) do vídeo. 

O código em si está um tanto bagunçado, visto que é um projeto de hobby que fiz por fora em uma tarde, com a ajuda de IAs para programar (detesto JavaScript).

## Considerações

Caso tenha interesse no projeto e queira contribuir, sinta-se à vontade para abrir Issues ou até mesmo Pull Requests.
