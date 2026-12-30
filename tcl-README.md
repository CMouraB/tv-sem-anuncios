# Limpei uma TV TCL sem root, sem flash e sem perder o controle remoto

*Minha TCL Android TV vivia cheia de anúncio, recomendação e aplicativo que eu nunca pedi. Em vez de seguir a receita genérica de "desative tudo que parece inútil", identifiquei o firmware exato, achei uma lista testada na mesma plataforma e desativei 48 pacotes de forma reversível. O detalhe que quase ninguém conta: tem um vigia que ressuscita parte do lixo a cada reinício.*


## O ponto de partida

A TV é uma TCL com Android TV 9. Como toda TV esperta moderna, ela tratava a tela inicial como outdoor: fileira de recomendação, canal da fabricante, Alexa, lembretes, loja de aplicativos própria e um monte de serviço rodando em segundo plano numa TV com só 2 GB de RAM.

Eu já tinha feito esse trabalho numa TV Box genérica dias antes, então o método estava pronto: identificar antes de mexer, inventário pacote a pacote, backup do estado original, desativar de forma reversível com `pm disable-user`, em lotes pequenos, testando entre eles. Nada de root, nada de bootloader, nada de apagar pacote de sistema.

Antes de começar, fui procurar o que já existia sobre esse modelo específico. No X não achei artigo nenhum sobre debloat em TCL, só relatos soltos de gente desativando 25, 38, 42 aplicativos "e ficou ótimo". Relato sem lista e sem dizer o que quebrou não serve de receita. O que serviu foi o projeto CleanYourTV, que guarda listas de debloat por aparelho, com registro de quem testou, em qual firmware e o que foi verificado depois.

## Diagnóstico: qual TCL é essa, afinal?

"TCL Android TV" não é um aparelho, é uma família inteira com chips e firmwares diferentes. Com a depuração de rede ativada, conectei pelo ADB e li a identidade real da unidade:

```
ro.product.model=BeyondTV
ro.build.version.release=9
ro.build.fingerprint=TCL/BeyondTV/BeyondTV:9/PPR1.180610.011/AP08:user/release-keys
ro.hardware=rtd285o
```

Realtek RTD2851, Android TV 9 de 32 bits, 2 GB de RAM, 10 GB de armazenamento com 6,4 GB livres, firmware latino-americano AP08, patch de segurança de janeiro de 2021. Inventário completo: 143 pacotes, 124 ativados, 19 já desativados de fábrica. Memória livre de verdade, medida no `/proc/meminfo`: uns 505 MB.

Aí veio a sorte grande: a lista latino-americana do CleanYourTV era exatamente dessa plataforma, mesmo fingerprint, mesmo firmware, testada em duas unidades reais com teste de fumaça depois de cada mudança. Os 27 pacotes da lista estavam todos presentes e ativados na minha TV. Lista genérica de internet eu não uso; lista da minha plataforma, com nome e data de quem testou, eu uso.

## A ordem importa: launcher primeiro

Um detalhe que a lista revelava e que receita genérica nenhuma conta: nesse firmware, dois dos pacotes a desativar, `com.tcl.tvweishi` e `com.tcl.appmarket2`, carregam o serviço de instalação de aplicativos. Se eu desativasse eles antes de instalar o launcher novo, ficaria sem conseguir instalar nada depois.

Então a ordem foi: primeiro instalei o LTvLauncher, um fork leve e de código aberto do FLauncher, o mesmo que uso na TV Box. Confirmei que ele abria e renderizava a grade. Só depois vieram os lotes de desativação.

Lote um, 17 pacotes conservadores: telemetria, lembretes, centro de usuário, acordo de usuário, recomendações do Google, vídeos, jogos, impressão, Samba e os dois da loja TCL por último. Lote dois, 10 de escolha minha: assistente de voz, Alexa, Chromecast, música do YouTube, protetor de tela, sintetizador de voz, TalkBack e afins. Por fim, desativei a tela inicial original do Google, e o botão Home passou a cair no LTvLauncher.

Tudo com `pm disable-user --user 0`, que não apaga nada: qualquer pacote volta com um `pm enable`. A lista completa de reversão ficou salva em arquivo antes de eu encostar no primeiro pacote.

Resultado imediato: memória livre de 505 MB para quase 700 MB, grade limpa, e Netflix, YouTube, Jellyfin e TV aberta abrindo normalmente no teste.

## O vigia: quatro pacotes que voltam sozinhos

Aqui está a parte que eu não tinha visto em artigo nenhum. Reiniciei a TV para provar que o boot caía direto no launcher novo, com Wi-Fi de pé. Caiu. Mas quatro pacotes desativados tinham voltado sozinhos: o de lembretes, a Alexa, a tela inicial da TCL e o centro de usuário. Os blocos deles reapareceram na grade.

A lista latino-americana já avisava que isso podia acontecer, mas não dizia quem fazia. O suspeito era um pacote de nome inocente: `com.tcl.appstatecontroller`, o controlador de estado de aplicativos. Na lista ele tinha ficado intocado por papel incerto; numa unidade europeia da mesma plataforma, o dono tinha desativado por escolha e nada quebrou.

Desativei o vigia e os quatro de novo, e reiniciei outra vez. Dessa vez os 48 pacotes desativados seguraram, boot direto no LTvLauncher, Wi-Fi conectado, TV aberta e Netflix abrindo. Era ele.

Moral: debloat que não sobrevive a um reinício não é debloat, é maquiagem. Se você desativou e não reiniciou para conferir, não sabe se funcionou.

## O que eu não desativei, e por quê

A lista de intocáveis desse firmware é tão importante quanto a de removidos. Ficaram, de propósito: o aplicativo de TV e o de entradas, que são a TV aberta e o HDMI; o serviço de teclas do controle, que cuida de pareamento Bluetooth; o teclado; as configurações da TCL; a atualização de firmware; e um pacote chamado `com.tcl.partnercustomizer`, que em outras TCL é lixo de parceiro, mas nesse firmware trata tecla do controle. Nome de pacote não diz função; firmware muda tudo.

Também ficaram Play Store e Play Services. TV sem loja oficial vira refém de APK solto para tudo, e não era esse o objetivo. O objetivo era tirar anúncio e peso, não amputar a TV.

## Depois da limpeza, a parte boa

Com a casa limpa, montei a grade do meu jeito, igual à TV Box: tirei Prime Video e MagiConnect, apaguei o navegador de fábrica e instalei o Brave, na versão 1.80.126, porque a atual já exige Android 10 e a TV é Android 9. Instalei +SBT e RecordPlus de TV aberta por APK direto, somando com Globoplay e Pluto que já estavam. Ocultei o ícone do próprio launcher e todos os ícones de sistema, deixando só o que se usa.

Duas coisas pessoais fecharam o trabalho: a foto aérea do meu sítio como fundo da tela inicial, igual à TV Box, e um atalho próprio chamado "Câmeras do Sítio", um aplicativo de 17 KB que eu mesmo compilei e que abre a página das minhas câmeras em tela cheia, com o login salvo.

Até o relógio entrou na faxina: ele vivia uma hora adiantado porque a base de fusos da TV é de 2018 e ainda aplica horário de verão em São Paulo, que o Brasil aboliu em 2019. Fixei o fuso em Fortaleza, mesmo -03 e sem horário de verão, e o relógio acertou.

## O que ficou de lição

Três coisas que eu repetiria em qualquer TV:

Primeiro, identifique a plataforma antes de desativar qualquer coisa. Modelo comercial não basta; fingerprint e firmware mandam.

Segundo, desative de forma reversível, em lotes, com a lista de reversão salva antes. Se algo quebrar, volta em um comando.

Terceiro, reinicie e confira. Se parte do lixo voltar, existe um vigia, e ele também tem nome e pacote.

A TV continua sendo a mesma TCL de 2 GB. Só que agora ela liga na minha tela, com a minha foto, os meus aplicativos e 200 MB a mais de memória livre. Sem root, sem flash e sem perder o controle remoto.
