# Fedora Screen Text OCR

**Copy text from a selected area of your screen on Fedora Linux.** This GNOME Shell extension turns screenshots, scanned PDFs and other on-screen images into pasteable text. Recognition runs locally with Tesseract in English and Brazilian Portuguese.

[Download the latest release / Baixe a versão mais recente](https://github.com/netoedson043-commits/fedora-screen-text-ocr/releases/latest) · [Português](#português)

## English

**Requirements** — Fedora Linux 44 with GNOME Shell 50. The installer uses Fedora's package manager to install the OCR libraries and language packs if needed. That step can ask for your administrator password.

1. Download `fedora-screen-text-ocr-1.0.0.tar.gz` from [Releases](https://github.com/netoedson043-commits/fedora-screen-text-ocr/releases/latest).
2. Extract the archive. Open a terminal in the extracted folder and run `bash install.sh` as your desktop user.
3. Sign out of GNOME and sign back in.

Press **Super (Windows key) + Shift + T** and drag over the text. When “Texto copiado” appears, paste with **Ctrl+V**. Press **Esc** to cancel the selection. Open the panel icon **Texto da tela** (Screen Text) to turn recognition on or off with **Reconhecer texto**, or change the shortcut with **Configurar atalho**. The panel menu is currently in Portuguese.

To uninstall, run `gnome-extensions uninstall lex-ocr@netinho.local` or remove **Lex · Texto da tela** from the GNOME Extensions app.

## Português

**Copie texto de uma área da tela no Fedora Linux.** Esta extensão do GNOME transforma capturas de tela, PDFs digitalizados e outras imagens em texto que você pode colar. O reconhecimento de texto (OCR) é feito no computador com Tesseract em português do Brasil e inglês.

**Requisitos** — Fedora Linux 44 com GNOME Shell 50. O instalador usa o gerenciador de pacotes do Fedora para instalar as bibliotecas e os idiomas do OCR, se necessário. Essa etapa pode solicitar a senha de administrador.

1. Baixe `fedora-screen-text-ocr-1.0.0.tar.gz` na seção [Releases](https://github.com/netoedson043-commits/fedora-screen-text-ocr/releases/latest).
2. Extraia o arquivo. Abra um terminal na pasta extraída e execute `bash install.sh` com seu usuário habitual.
3. Encerre a sessão do GNOME e entre novamente.

Pressione **Super (tecla Windows) + Shift + T** e arraste sobre o texto. Quando aparecer “Texto copiado”, cole com **Ctrl+V**. Pressione **Esc** para cancelar a seleção. No ícone **Texto da tela** do painel, use **Reconhecer texto** para ligar ou desligar o recurso e **Configurar atalho** para mudar a combinação de teclas.

Para desinstalar, execute `gnome-extensions uninstall lex-ocr@netinho.local` ou remova **Lex · Texto da tela** pelo aplicativo Extensões do GNOME.
