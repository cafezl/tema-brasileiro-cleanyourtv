# 🇧🇷 Tema Brasileiro para CleanYourTV

<p align="center"><strong>Home em português brasileiro para CleanYourTV, feita a partir da personalização do UniTV V11 Cast do Cafezl.</strong></p>

<p align="center">
  <a href="https://github.com/cafezl/tema-brasileiro-cleanyourtv/releases/latest/download/Tema-Brasileiro-CleanYourTV-v1.1.0.zip">⬇️ BAIXAR O TEMA (.ZIP)</a> ·
  <a href="https://github.com/cafezl/tema-brasileiro-cleanyourtv/releases/latest/download/Pack-Wallpapers-Brasileiro-v1.1.0.zip">🖼️ BAIXAR O PACK DE WALLPAPERS (.ZIP)</a>
</p>

<p align="center"><strong>Pack v1.1.0: 33 imagens JPG em 16:9. As três imagens verticais escolhidas da pasta Downloads foram giradas para paisagem e adaptadas a 1920×1080.</strong></p>

<p align="center"><img src="assets/wallpaper-da-pasta-downloads.jpg" alt="Wallpaper usado como capa do tema" width="720"></p>

## ✨ O que o tema faz

- Mostra relógio grande, saudação, dia da semana e data na tela inicial.
- Usa um painel de clima com temperatura, condição, máxima e mínima, previsão por hora, sensação térmica, umidade e alertas do INMET, quando disponíveis no módulo configurado.
- Deixa atalhos rápidos para Wi-Fi e Configurações no topo.
- Usa um dock translúcido estilo vidro, para o wallpaper aparecer por trás, com atalhos para UniTV, Clima, Netflix e Aplicativos.
- Mantém atalhos de Controle Bluetooth, Arquivos, Galeria e Atualização.
- Alterna automaticamente entre wallpapers; nesta versão o intervalo está configurado para 30 minutos.
- Combina fundo escuro `#07080D`, detalhes âmbar `#FFB23C` e dock com 70% de opacidade.
- Foi pensado para a interface em português brasileiro e usa o tema Ruska do CleanYourTV como referência visual.

## 📺 Compatibilidade

Testado no UniTV V11 Cast, Android 10, produto `titan-p1`, com CleanYourTV. O pacote contém a configuração do tema e wallpapers. Ele não inclui o launcher CleanYourTV, firmware, ROM ou APKs.

## 📥 Instalação

1. Baixe **Tema Brasileiro (.zip)** e extraia a pasta `tema-brasileiro` para `themes/` no seu clone do [CleanYourTV](https://github.com/Gathin23/cleanyourtv).
2. Configure o ADB da TV conforme o guia oficial do CleanYourTV.
3. No diretório do repositório CleanYourTV, aplique o tema com:

   ```bash
   TV_HOST=<IP_DA_TV> tools/theme.sh themes/tema-brasileiro
   ```

4. Para usar outros fundos, baixe o pack separado e copie as imagens que gostar para `tema-brasileiro/wallpapers/`.

Guia oficial: [como adicionar/aplicar um tema](https://github.com/Gathin23/cleanyourtv/blob/main/docs/workflows/theme.md).

## 🗂️ Arquivos

```text
tema-brasileiro-cleanyourtv/
├── assets/                  # imagem de capa
├── tema-brasileiro/
│   ├── config.json          # aparência, módulos e rotação
│   └── wallpapers/          # fundos incluídos no tema
├── wallpaper-pack/
│   └── wallpapers/          # fundos para trocar ou adicionar
├── CREDITS.md
└── LICENSE
```

## 🙌 Créditos e licença

O visual usa o tema **Ruska** como referência e o launcher CleanYourTV. Consulte [CREDITS.md](CREDITS.md). A licença MIT cobre a configuração e a documentação deste repositório; ela não concede direitos adicionais sobre imagens de terceiros.
