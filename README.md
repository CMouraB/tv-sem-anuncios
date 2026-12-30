# Ressuscitei uma TV Box genérica sem trocar o firmware

*Uma Pro Eletronic ligava com o Wi-Fi desligado, o sistema era pesado e o launcher novo que eu instalava nunca ficava. Em vez de gravar um firmware baixado da internet, diagnostiquei. As três causas eram outras, e nenhuma exigia flash.*


## O ponto de partida

A box é uma Pro Eletronic PROSB-3000, dessas vendidas em qualquer esquina. Os sintomas:

- Toda vez que ligava, o Wi-Fi vinha desligado. Tinha que entrar nas configurações e ligar na mão.
- O sistema original era pesado e cheio de aplicativo inútil.
- Eu já tinha instalado um launcher leve, mas ele não iniciava sozinho: a box sempre abria no launcher de fábrica.

O caminho óbvio que a internet sugere é gravar um firmware "limpo". Antes de qualquer coisa, fui identificar o hardware de verdade, porque aí mora o primeiro perigo: **o mesmo nome comercial PROSB-3000 saiu em lotes com chips completamente diferentes**, Rockchip RK3229 em uns, Allwinner H313 em outros. Gravar firmware pelo nome da caixa, sem abrir e sem diagnosticar, é roleta-russa com brick no final.

## Diagnóstico antes de gravar qualquer coisa

Com o modo desenvolvedor e a depuração USB ativados, conectei pelo ADB na rede e li as propriedades do sistema:

```
ro.product.model=PROSB3000/16GB
ro.product.device=eros-p1
ro.board.platform=cupid
ro.hardware=sun50iw9p1
ro.build.version.release=10
```

Ou seja: Allwinner H313, Android 10 de 32 bits, 2 GB de RAM, 16 GB de armazenamento, Wi-Fi XR819, build `userdebug` com chaves de teste e sem root. Também levantei o inventário completo de pacotes e o consumo de memória antes de desativar qualquer coisa. Diagnóstico primeiro, bisturi depois.

Com o chip identificado, o flash de um sistema limpo até era viável. Mas decidi tentar primeiro o caminho reversível: limpeza via ADB, sem gravar nada. Se não resolvesse, o flash continuava na mesa.

## Vilão nº 1: o Wi-Fi desligado era modo avião

O Wi-Fi estava configurado certo, com IP fixo e `wifi_on=1`. Mesmo assim, no boot o log dizia:

```
WifiService: WifiService starting up with Wi-Fi disabled
```

Procurando nas configurações globais, achei o culpado: `airplane_mode_on=1`. Alguém, em algum momento da vida da box, ligou o modo avião, e ele ficou gravado. O sistema respeitava o modo avião no boot e derrubava o Wi-Fi, mesmo com o Wi-Fi "ligado" nas configurações.

A correção foi uma linha:

```
adb shell settings put global airplane_mode_on 0
```

A partir daí a box passou a ligar já conectada, provado em vários reboots e até tirando da tomada. Nenhum firmware novo resolveria isso de forma mais simples, e um reset de fábrica também resolveria, ao custo de perder tudo.

## Vilão nº 2: o launcher que o sistema ressuscita

Instalei o LTvLauncher, um fork ativo e de código aberto do FLauncher, e defini como tela inicial padrão. Apertando o botão Home, ele abria. Mas no boot, quem aparecia era o launcher de fábrica.

O logcat mostrou o porquê: quem abre o launcher original no boot é o próprio `system_server`, explicitamente, ignorando a preferência de HOME:

```
ActivityTaskManager: START u0 {act=android.intent.action.MAIN
cat=[android.intent.category.HOME]
cmp=com.droidlogic.launcherhui2/.Launcher} from uid 0
```

Tentei desativar o launcher original com `pm disable-user` e até desinstalar para o usuário 0. Nos dois casos, **o sistema reativou o pacote no reboot seguinte**. Suspender o app persistia, mas aí o boot mostrava uma tela de "aplicativo suspenso" em vez da tela inicial. Pior.

A saída foi um aplicativo próprio de autostart, com 12 KB: ele escuta o `BOOT_COMPLETED`, espera alguns segundos e abre o launcher novo. Detalhe importante: tentei antes um app pronto de "abrir no boot" e ele falhou, porque desde o Android 10 um aplicativo comum não pode abrir tela a partir do segundo plano. A exceção é ter a permissão de sobreposição, `SYSTEM_ALERT_WINDOW`, declarada no manifesto. O app pronto não declarava; o meu declara, e só isso mais o `RECEIVE_BOOT_COMPLETED`. Sem internet, sem coleta, código auditável.

Resultado: a box liga, mostra o launcher original por alguns segundos e troca sozinha para o novo. Não é instantâneo como um firmware limpo seria, mas é honesto e reversível.

## A limpeza

Com a tela inicial resolvida, fiz o debloat pelo ADB:

- Desinstalei o AnyDesk e um tal de freemytv que vieram nela. Acesso remoto de fábrica numa box com build de teste e chaves públicas é um convite que ninguém deveria aceitar.
- Desativei 15 pacotes inúteis com `pm disable-user --user 0`: limpador de memória do fabricante, ferramentas de envelhecimento de fábrica, spooler de impressão, protetor de tela, busca do Google e outros. Tudo reversível com `pm enable` se algo fizer falta.
- Mantive o que tem uso: Play Store, Chrome, Netflix, YouTube TV, Pluto TV e +SBT.

## Vilão nº 3: os apps que voltavam para o launcher original

A box ficou perfeita, com um detalhe chato: ao sair de alguns aplicativos, especificamente **RecordPlus, Pluto TV e Jellyfin**, ela voltava para o launcher original, e só apertando o botão Home é que caía no launcher novo. Nos outros apps, a saída caía direto no lugar certo. O +SBT, por exemplo, sempre se comportou.


Esses apps, ao encerrar, trazem para frente a tarefa do launcher de fábrica em vez de simplesmente fechar e revelar a tela inicial padrão. Não é configuração minha: a preferência de HOME estava correta e o sistema resolvia para o launcher novo.

A correção foi acrescentar ao meu autostart um vigia, usando um serviço de acessibilidade bem enxuto: ele só observa quando a janela em primeiro plano muda. Se quem apareceu foi o launcher original, ele abre o launcher novo em 700 milissegundos. Sem ler conteúdo de tela, sem internet, uma única regra.

Testei saindo dos três aplicativos: todos passaram a cair direto no launcher certo, sem apertar Home. De quebra, o vigia também encurtou aquela aparição do launcher original durante o boot.

## E os aplicativos de TV?

A Play Store da box não abria: sem conta Google e numa versão antiga, ficava só no carregamento. Em vez de sair baixando APK de site duvidoso, instalei a Aurora Store, cliente de código aberto que baixa os aplicativos oficiais da Play sem precisar de conta. Por ela entraram Globoplay, RecordPlus e Plex, todos gratuitos nas suas versões com anúncios. O Jellyfin, para assistir ao meu servidor de mídia doméstico, veio do F-Droid e conectou direto.

Nem tudo coube: Bandplay e Cultura Play retornaram "aplicativo não suportado" nesta box, provavelmente por exigirem Android mais novo ou 64 bits. É o limite honesto de um Android 10 de 32 bits, e nenhum truque muda isso sem trocar o sistema.

## O toque final: a foto do sítio

Com tudo funcionando, faltava a box ter cara de casa. Coloquei de papel de parede a foto aérea do meu sítio, a mesma do site dele. Parece detalhe bobo, mas é o que transforma um aparelho genérico em "a TV daqui".

No caminho, testei trocar o launcher pelo Projectivy, muito elogiado por aí. Ele é bonito, mas foto própria de fundo só na versão Premium paga, e eu não vou pagar assinatura para trocar um papel de parede. Voltei para o LTvLauncher, de código aberto, que aceita a foto sem cobrar nada, e desinstalei o Projectivy. Trocar de launcher, aliás, não mexe em aplicativo nenhum: contas e configurações ficam intactas, porque só a tela inicial muda.

## O que ficou para depois

O flash de um sistema limpo continua preparado: o firmware comprovado para este chip já está baixado, com hash conferido dos dois lados. Mas eu não gravo sem antes ter backup do sistema original, e sem root esse backup exige cabo USB macho-macho ou boot por cartão microSD, além de uma foto da placa para confirmar o código impresso. Fica para outro dia, com calma.

Enquanto isso, a box liga conectada, abre na tela que eu escolhi, sai dos apps para a tela que eu escolhi e roda só o que tem uso. Sem risco de brick e com tudo reversível.

## Moral da história

O problema raramente é o que parece. O Wi-Fi desligado era modo avião esquecido. O launcher teimoso era o sistema ressuscitando o próprio aplicativo. Os apps "errados" eram só três que encerram de um jeito diferente. Diagnosticar antes de gravar firmware economizou um possível brick e resolveu em uma tarde, com um aplicativo de 12 KB como peça central.

Se a sua TV Box genérica está pesada e esquisita, antes de baixar firmware de fórum, conecte pelo ADB e pergunte a ela quem ela é. A resposta costuma ser mais interessante que o tutorial.
