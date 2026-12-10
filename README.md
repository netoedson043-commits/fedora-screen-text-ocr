# Fedora Screen Text OCR | Copie texto da tela no Linux

**Copy text from a selected area of your screen on Fedora Linux.** This GNOME Shell extension turns screenshots, scanned PDFs and other on-screen images into pasteable text. Use it to extract text you can't select from a screenshot, scanned PDF, image, or video frame. Recognition runs offline with Tesseract in English and Brazilian Portuguese.

**[Download installer / Baixar instalador para Fedora](https://github.com/netoedson043-commits/fedora-screen-text-ocr/releases/download/v1.1.0/fedora-screen-text-ocr-1.1.0.tar.gz)** · [Português](#português)

## English

**Requirements** — Fedora Linux 44 with GNOME Shell 50 on x86-64. The installer uses Fedora's package manager to install the OCR libraries and language packs if needed. That step can ask for your administrator password.

1. Download `fedora-screen-text-ocr-1.1.0.tar.gz` from [Releases](https://github.com/netoedson043-commits/fedora-screen-text-ocr/releases/latest).
2. Extract the archive. Open a terminal in the extracted folder and run `bash install.sh` as your desktop user.
3. Sign out of GNOME and sign back in. Use the same steps to upgrade an earlier installation.

Press **Super (Windows key) + Shift + T** and drag over the text. When “Texto copiado” appears, paste with **Ctrl+V**. Press **Esc** to cancel the selection. Open the panel icon **Texto da tela** (Screen Text) to turn recognition on or off with **Reconhecer texto**,. The panel menu is currently in Portuguese.

**Change the shortcut.** Click the **Texto da tela** panel icon, select **Configurar atalho** (Configure shortcut), then press your new key combination using Ctrl, Alt or Super.

The package contains a compiled OCR executable and the JavaScript required to run the GNOME Shell extension.

To uninstall, run `gnome-extensions uninstall lex-ocr@netinho.local` or remove **Lex · Texto da tela** from the GNOME Extensions app.

## Português

**Copie texto de uma área da tela no Fedora Linux.** Esta extensão do GNOME transforma capturas de tela, PDFs digitalizados e outras imagens em texto que você pode colar. Use quando o texto estiver dentro de uma imagem, captura de tela, PDF digitalizado ou quadro de vídeo. O reconhecimento de texto (OCR) funciona offline com Tesseract em português do Brasil e inglês.

**Requisitos** — Fedora Linux 44 com GNOME Shell 50 em x86-64. O instalador usa o gerenciador de pacotes do Fedora para instalar as bibliotecas e os idiomas do OCR, se necessário. Essa etapa pode solicitar a senha de administrador.

1. Baixe `fedora-screen-text-ocr-1.1.0.tar.gz` na seção [Releases](https://github.com/netoedson043-commits/fedora-screen-text-ocr/releases/latest).
2. Extraia o arquivo. Abra um terminal na pasta extraída e execute `bash install.sh` com seu usuário habitual.
3. Encerre a sessão do GNOME e entre novamente. Siga os mesmos passos para atualizar uma instalação anterior.

Pressione **Super (tecla Windows) + Shift + T** e arraste sobre o texto. Quando aparecer “Texto copiado”, cole com **Ctrl+V**. Pressione **Esc** para cancelar a seleção. No ícone **Texto da tela** do painel, use **Reconhecer texto** para ligar ou desligar o recurso.

**Como mudar o atalho.** Clique no ícone **Texto da tela**, selecione **Configurar atalho** e pressione a combinação que você quer usar com Ctrl, Alt ou Super.

O pacote contém um executável de OCR compilado e o JavaScript necessário para executar a extensão no GNOME.

Para desinstalar, execute `gnome-extensions uninstall lex-ocr@netinho.local` ou remova **Lex · Texto da tela** pelo aplicativo Extensões do GNOME.
