# Assinatura Fontes Bárbaras

Página estática responsiva para apresentação e seleção de assinaturas/logotipos da **Herdade das Fontes Bárbaras**.

O projeto apresenta um cartão de contactos com um carrossel interativo que permite alternar entre 9 variações do logotipo, otimizado para navegação mobile e desktop.

---

## 🚀 Funcionalidades

- **Carrossel Interativo:** Navegação simples entre 9 opções de logotipo (`Logo 1` a `Logo 9`).
- **Pré-carregamento de Imagens:** As imagens são pré-carregadas em segundo plano para garantir transições instantâneas sem falhas visuais.
- **Tratamento de Erros:** Identificação visual automática caso alguma imagem falhe ou não seja encontrada.
- **Design Responsivo:** Layout adaptado a ecrãs de smartphones e computadores.
- **Hospedagem & HTTPS:** Alojado no **GitHub Pages** com suporte a HTTPS nativo.

---

## 📁 Estrutura do Projeto

```text
├── index.html        # Estrutura HTML, estilos CSS e lógica JS do carrossel
├── README.md         # Documentação do projeto
└── logos/            # Pasta com os 9 ficheiros de imagem (.png)
    ├── logo1.png
    ├── logo2.png
    ├── ...
    └── logo9.png
```

---

## 🌐 Domínio Personalizado

O site está configurado e publicado no subdomínio:
👉 **[https://assinaturafb.inkria.store](https://assinaturafb.inkria.store)**

### Configuração DNS (Namecheap + GitHub Pages):
- **Tipo:** `CNAME`
- **Host:** `assinaturafb`
- **Target:** `kpocketk.github.io`

---

## 🛠️ Tecnologias Utilizadas

- **HTML5** (Semântico)
- **CSS3** (Flexbox, CSS Variables, Media Queries)
- **JavaScript (ES6)** (Manipulação do DOM, Pré-carregamento de objetos `Image`)
- **Google Fonts** (Inter & Open Sans)
