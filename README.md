# Matugen Zen Template

**(English translation below)**

## O que é isso?

Este é um template para o [matugen](https://github.com/InioX/matugen), uma ferramenta que gera uma paleta de cores no estilo Material You a partir do seu papel de parede.

Este template aplica especificamente as cores geradas ao tema [Zen para Zen](https://github.com/IAmJafeth/zen-browser), permitindo que a interface do seu navegador combine com o seu desktop.

## O que ele faz?

O template consiste em dois arquivos:
*   `userChrome.css.tpl`: Aplica o tema à interface principal do Zen (barras de ferramentas, abas, menus, etc.).
*   `userContent.css.tpl`: Aplica o tema às páginas internas do Zen (`about:newtab`, `about:preferences`, etc.).

Quando o `matugen` é executado com este template, ele substitui as variáveis de cor (ex: `{{colors.primary.default.hex}}`) nos arquivos `.tpl` pelas cores extraídas do seu papel de parede e salva o resultado como `userChrome.css` and `userContent.css` no diretório do seu perfil do Zen.

## Como configurar

### Pré-requisitos

1.  **Instale o `matugen`**: Siga as [instruções de instalação](https://github.com/InioX/matugen#installation) do repositório oficial.
2.  **Instale o tema Zen**: Siga as [instruções de instalação](https://github.com/IAmJafeth/zen-browser?tab=readme-ov-file#installation) do repositório do Zen. A parte mais importante é garantir que o Zen esteja configurado para carregar os arquivos `userChrome.css` e `userContent.css`. Para isso:
    *   Abra o Zen e digite `about:config` na barra de endereços.
    *   Procure por `toolkit.legacyUserProfileCustomizations.stylesheets`.
    *   Defina o valor como `true`.

### Instalação do Template

1.  **Clone este repositório:**
    ```bash
    git clone https://github.com/jiboli/matugen-zen-template/matugen-zen-template.git
    ```

2.  **Copie o template para o diretório do matugen:**
    Crie o diretório de templates do `matugen` se ele não existir e copie a pasta `zen` para dentro dele.
    ```bash
    mkdir -p ~/.config/matugen/templates
    cp -r matugen-zen-template/zen ~/.config/matugen/templates/
    ```

### Gerando o Tema

1.  **Execute o `matugen`:**
    Use o `matugen` para definir seu papel de parede e aplicar o template `zen`. O `matugen` irá gerar os arquivos e (se configurado corretamente) os copiará automaticamente para o diretório `chrome` do seu perfil do Zen.

    ```bash
    matugen -t zen set "/caminho/para/seu/papeldeparede.jpg"
    ```
    Você precisa configurar o `matugen` para copiar os arquivos para o diretório `chrome` do seu perfil do Zen. Como o nome do diretório do perfil do Zen pode variar, você pode usar o seguinte comando para encontrar o diretório correto:

    ```bash
    echo $HOME/.mozilla/Zen/*.default-release/chrome
    ```

2.  **Reinicie o Zen:**
    Feche e abra o Zen para ver o novo tema em ação.

E pronto! A interface do seu Zen agora deve estar com as cores do seu papel de parede.

---

# Matugen Zen Template (English)

## What is this?

This is a template for [matugen](https://github.com/InioX/matugen), a tool that generates a Material You-style color palette from your wallpaper.

This template specifically applies the generated colors to the [Zen for Zen](https://github.com/IAmJafeth/zen-browser) theme, allowing your browser's interface to match your desktop.

## What does it do?

The template consists of two files:
*   `userChrome.css.tpl`: Applies the theme to the main Zen interface (toolbars, tabs, menus, etc.).
*   `userContent.css.tpl`: Applies the theme to Zen's internal pages (`about:newtab`, `about:preferences`, etc.).

When `matugen` is run with this template, it replaces the color variables (e.g., `{{colors.primary.default.hex}}`) in the `.tpl` files with the colors extracted from your wallpaper and saves the result as `userChrome.css` and `userContent.css` in your Zen profile directory.

## How to set up

### Prerequisites

1.  **Install `matugen`**: Follow the [installation instructions](https://github.com/InioX/matugen#installation) from the official repository.
2.  **Install the Zen theme**: Follow the [installation instructions](https://github.com/IAmJafeth/zen-browser?tab=readme-ov-file#installation) from the Zen repository. The most important part is to ensure that Zen is configured to load `userChrome.css` and `userContent.css` files. To do this:
    *   Open Zen and type `about:config` in the address bar.
    *   Search for `toolkit.legacyUserProfileCustomizations.stylesheets`.
    *   Set the value to `true`.

### Template Installation

1.  **Clone this repository:**
    ```bash
    git clone https://github.com/jiboli/matugen-zen-template/matugen-zen-template.git
    ```

2.  **Copy the template to the matugen directory:**
    Create the `matugen` templates directory if it doesn't exist and copy the `zen` folder into it.
    ```bash
    mkdir -p ~/.config/matugen/templates
    cp -r matugen-zen-template/zen ~/.config/matugen/templates/
    ```

### Generating the Theme

1.  **Run `matugen`:**
    Use `matugen` to set your wallpaper and apply the `zen` template. `matugen` will generate the files and (if configured correctly) automatically copy them to the `chrome` directory of your Zen profile.

    ```bash
    matugen -t zen set "/path/to/your/wallpaper.jpg"
    ```
    You need to configure `matugen` to copy the files to the `chrome` directory of your Zen profile. As the name of the profile directory can vary, you can use the following command to find the correct directory:

    ```bash
    echo $HOME/.mozilla/Zen/*.default-release/chrome
    ```
    Copy the generated files to the directory shown by the command above.

2.  **Restart Zen:**
    Close and reopen Zen to see the new theme in action.

And that's it! Your Zen interface should now be colored according to your wallpaper.
