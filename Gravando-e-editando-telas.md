Ilustrações e animações são fundamentais para um bom guia. O usuário "bate o olho e entende".  Esse é um dos diferenciais que distinguem os materiais deste projeto, de um Guia comum. O ideal é que seja sempre um tutorial ilustrado. As diretivas da [WikiHow](http://www.wikihow.com) até certo ponto servem de modelo (ver por exemplo [Write-a-How-To-Article](http://www.wikihow.com/Write-a-How-To-Article) e [Adapt-Your-Style-of-Writing](http://www.wikihow.com/Adapt-Your-Style-of-Writing)).

## Ilustrações baseadas em print-screen

Quando não for possível uma animação, destaque com clareza o que é instrução do que é comentário do guia. [Exemplo de destaque da sua seta](http://www.wikihow.com/Format-a-wikiHow-Article#/Image:Create-a-Heading-in-wikiHow-Step-4.jpg).

Usando [GIMP](https://www.gimp.org/) ou Photoshop, algumas poucas operações são necessárias:
* *cut*: recortar região de foco.

* *resize*: reduzir a região de foco para não ocupar espaço demais no texto, ou dar ideia de "mancha de texto" mais do que o texto que aparece na imagem (neste caso blur gaussian pode também ajudar).

* *select and blur* ou *select and brightness*: é possível destacar objetos da imagem dando ao restante (fundo) menos brilho ou menos contraste. 

* *export as* PNG ou JPG: em geral o PNG é melhor para imagens pequenas e/ou uniformes (ex. tela de texto). Na dúvida usar JPG com baixa ou nenhuma compressão. Se deu trabalho ou tem dúvida de ter alcançado a qualidade ideal no tratamento, gravar na pasta `original-assets` a cópia da versão sem compactação e sem tratamento, para que no futuro você ou outros colaboradores possam refazer uma versão de melhor qualidade.

Usando linhas de comando ([Imagemagick command-line tools](https://www.imagemagick.org/script/command-line-tools.php)): para operações em lote. Em alguns casos o GIMP também pode ser usado.

## Animações baseadas em print-screen

Quando usar gif-animada, MP4 ou Youtube?  A recomendação neste guia é priorizar a [gif-animada](https://pt.wikipedia.org/wiki/Graphics_Interchange_Format) sempre que forem trechos curtos (não mais que 30 segundos) e for possível a edição (recortes e adequação do tempo).

A ferramenta recomendada atualmente pela equipe do projeto Miniguias é a Avidemux:

* [instalação do Avidemux v2.6+ no UBUNTU 16LTS](https://askubuntu.com/questions/865440/how-do-i-install-avidemux-on-ubuntu-16-04-1
) ([detalhes](http://tipsonubuntu.com/2016/09/18/avidemux-2-6-14-released-install-ubuntu-16-04/))

* [ABC do Avidemux](http://www.wikihow.com/Edit-Video-With-Avidemux)

.. UM LIXO NO LINUX, não instala.

### Rápidas
Fazer uso de regiões menores da tela (botão, box, etc.) e 

### Longas
Tutoriais mais longos permitem visualização em tela cheia. A escolha de streamming depende da duração e eventualmente do peso do filme. Mais pesados e longos devem ser distribuidos via Youtube e similares. Distribuição de arquivo MP4 é recomendado até 1Mb (??) ...
 
## Solução real e que funciona no UBUNTU

1. crop direto do MP4: `ffmpeg -i tela1-entrandoViaOKBR.mp4 -filter:v "crop=640:480:0:0" out.mp4`

2. converte para montar no GIMP (por vezes melhor gerar primeiro a *gif* animada) com [dicas aqui](https://askubuntu.com/a/837574/439867) ou direto `convert input.mp4 out.gif`. 

![](https://raw.githubusercontent.com/wiki/pixelmatix/AnimatedGIFs/ResizeAndCrop15.png)

para ver o resultado via terminal `animate out.gif`

No [GIMP, tutorial](https://www.gimp.org/tutorials/Simple_Animations/). [2](https://www.maketecheasier.com/create-gifs-command-tool-ubuntu/)

----

Lembrete


 
* Split: `ffmpeg -i fromOKBR.mp4 -f image2 fromOK-%07d.png` (or jpg)

* join: `ffmpeg -framerate 9 -i fromOK-%07d.png lixx2.mp4`  or best quality gif

* `convert lixx2.mp4 lixx2b.gif`

* ... GIMP edit .. save-as gif and checkbox of animation


