# TV sem anúncios

Limpeza de TVs e TV Boxes Android sem root e sem trocar o firmware: identificar a plataforma exata, desativar pacotes de forma reversível via ADB em lotes pequenos, testar entre eles e reiniciar para conferir se algo volta sozinho.

## Aparelhos

- [TCL BeyondTV (Android TV 9, Realtek RTD2851)](tcl-beyondtv/README.md): 48 pacotes desativados, launcher leve, e o vigia `com.tcl.appstatecontroller` que ressuscitava parte do lixo a cada reinício. Lista de reversão em [tcl-beyondtv/reversao.txt](tcl-beyondtv/reversao.txt).
- [TV Box Pro Eletronic PROSB-3000 (Android 10, Allwinner H313)](tvbox-prosb3000/README.md): o Wi-Fi desligado era modo avião, o launcher de fábrica era ressuscitado pelo sistema e um aplicativo mínimo próprio resolveu a inicialização.

## Método

1. Identifique a plataforma pelo fingerprint e pelo firmware, não pelo nome comercial. O mesmo nome sai em lotes com chips diferentes.
2. Faça o inventário completo de pacotes e salve a lista de reversão antes de desativar qualquer coisa.
3. Instale o launcher novo antes de desativar pacotes da fabricante: em alguns firmwares eles carregam o serviço de instalação de aplicativos.
4. Desative com `pm disable-user --user 0`, nunca apagando pacote de sistema. Tudo volta com `pm enable`.
5. Reinicie e confira. Se parte do lixo voltar, existe um vigia, e ele também tem nome e pacote.

## Aviso

Listas valem para o firmware exato de cada pasta. Nome de pacote não diz função: o mesmo pacote pode ser lixo numa TV e tratar tecla do controle em outra. Confira o seu fingerprint antes de aplicar qualquer coisa.
