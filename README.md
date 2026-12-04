# English / Português Patch: The Quintessential Quintuplets: Five Promises With Her

> **Português:** a versão em português deste README está [mais abaixo](#português-brasil).

A fan-made English translation using LLMs for the Nintendo Switch release of *The Quintessential Quintuplets: Five Promises With Her*.

The patch is a **LayeredFS mod**. It doesn't change your game files. Your custom firmware or emulator loads the translated files from the `romfs` folder in place of the originals while the game runs. To uninstall it, remove or disable the mod.

## What's included
```
phamkvEnglishPatch/
└── romfs/
    ├── config_*      # menus and settings
    ├── font_*        # fonts that support English text
    ├── motion_*      # translated UI and image text
    ├── scenario_*    # story script
    └── script_*      # game scripts
└── GameControls
```
**Why does some of the menu text look small or squished?**
Most of the menu text isn't real text. It's drawn straight into the game's images, and each one has a fixed size. Japanese packs a whole word into two or three characters, but English needs a lot more room. Wherever the English didn't fit, I had to reduce the font size. That was the trade-off for keeping the whole text inside the original box and keeping the original colours, outlines and shadows.

**Is this AI slop translation?**
No, I don't intend that. The two earlier Quintuplets games got official English releases, and I forced the LLM to use the dialogues of them as style guide references. The aim is for this game to read like a continuation of the earlier games.

## Setup

Download latest release: https://github.com/phamkv/gotokano/releases

You need your own copy of the game, either on a Switch running custom firmware or dumped for an emulator. By downloading the patch, you agree in good faith that you are using it with a legally owned copy.

How you install a LayeredFS mod depends on what you play on, so follow the mod guide for your setup:

- **Switch with custom firmware (for example, Atmosphère):** look up how your CFW loads LayeredFS mods.
- **Emulators:** follow your emulator's mod guide. For Eden, see the [Eden Mods guide](https://git.eden-emu.dev/eden-emu/eden/src/branch/master/docs/user/Mods.md).

In every case, you put the `phamkvEnglishPatch` folder into your `<Title ID>/` folder.

## Support & feedback

If you need help, find a bug, or want to send feedback, join the Discord server: **https://discord.gg/TkmvJ2jfvX**

## Copyright Notice

This is a fan translation offered free of charge and without any form of monetization. This patch only includes assets necessary to translate the base game to English, and is useless without the base game to patch over. I am in no way affiliated or related to MAGES., Spike Chunsoft, or any parties involved in the development of this game. By downloading my patch, you agree that you have obtained your copy of the game legitimately and legally. Nintendo Switch and Nintendo eShop are trademarks of Nintendo Co. ltd.

---

# Português (Brasil)

> **Aviso para quem fala português:** eu não falo português. Você pode entrar no servidor do Discord para pedir ajuda, relatar bugs ou mandar sugestões, mas toda a comunicação lá é **somente em inglês**. Se precisar, use um tradutor; não tem problema.

Uma tradução feita por fãs, em inglês e português, usando LLMs, para a versão de Nintendo Switch de *The Quintessential Quintuplets: Five Promises With Her* (*As Quíntuplas: Cinco Promessas com Ela*).

O patch é um **mod LayeredFS**. Ele não altera os arquivos do seu jogo. Enquanto o jogo roda, o seu custom firmware ou emulador carrega os arquivos traduzidos da pasta `romfs` no lugar dos originais. Para desinstalar, é só remover ou desativar o mod.

## O que está incluído
```
phamkvPortuguesePatch/
└── romfs/
    ├── config_*      # menus e configurações
    ├── font_*        # fontes com suporte a acentos
    ├── motion_*      # interface e textos em imagens traduzidos
    ├── scenario_*    # roteiro da história
    └── script_*      # scripts do jogo
└── GameControls
```
**Por que alguns textos do menu parecem pequenos ou espremidos?**
A maior parte do texto dos menus não é texto de verdade. Ele é desenhado direto nas imagens do jogo, e cada imagem tem um tamanho fixo. O japonês escreve uma palavra inteira em dois ou três caracteres, mas o português precisa de muito mais espaço. Onde a tradução não cabia, tive que diminuir o tamanho da fonte. Foi o preço para manter o texto inteiro dentro da caixa original, com as cores, contornos e sombras originais.

**Essa tradução é "lixo de IA"?**
Não, e não é essa a intenção. Os dois jogos anteriores das Quíntuplas tiveram lançamento oficial em inglês, e obriguei o LLM a usar os diálogos deles como referência de estilo. A tradução em português foi feita a partir do texto original em japonês, com a versão em inglês como apoio. O objetivo é que este jogo pareça uma continuação dos anteriores.

## Instalação

Baixe a versão mais recente: https://github.com/phamkv/gotokano/releases

Você precisa ter sua própria cópia do jogo, seja num Switch com custom firmware, seja num dump para emulador. Ao baixar o patch, você declara de boa-fé que vai usá-lo com uma cópia adquirida legalmente.

O jeito de instalar um mod LayeredFS depende de onde você joga, então siga o guia de mods da sua plataforma:

- **Switch com custom firmware (por exemplo, Atmosphère):** veja como o seu CFW carrega mods LayeredFS.
- **Emuladores:** siga o guia de mods do seu emulador. Para o Eden, veja o [guia de mods do Eden](https://git.eden-emu.dev/eden-emu/eden/src/branch/master/docs/user/Mods.md) (em inglês).

Em todos os casos, a pasta `phamkvPortuguesePatch` vai dentro da pasta `<Title ID>/`.

## Suporte e feedback

Se precisar de ajuda, encontrar um bug, ou quiser mandar sua opinião, entre no servidor do Discord: **https://discord.gg/TkmvJ2jfvX**

A comunicação no servidor é **somente em inglês**.

## Aviso de direitos autorais

Esta é uma tradução feita por fãs, distribuída de graça e sem nenhuma forma de monetização. O patch contém apenas os arquivos necessários para traduzir o jogo base para o português e não serve para nada sem o jogo base. Não tenho nenhuma ligação com a MAGES., a Spike Chunsoft ou qualquer outra parte envolvida no desenvolvimento deste jogo. Ao baixar o patch, você declara que obteve sua cópia do jogo de forma legítima e legal. Nintendo Switch e Nintendo eShop são marcas registradas da Nintendo Co., Ltd.
