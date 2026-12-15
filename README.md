# João Conrado — Portfólio Interativo

Portfólio web interativo de **João Conrado** (Designer Estratégico, UX Researcher, Product Designer e Fabricante Digital). Desenvolvido em **HTML5, CSS3 e JavaScript puro** com animações **GSAP**, visualização espacial 3D em órbita, globo terrestre interativo em Canvas, sistema de filtros por categoria e painel administrativo embutido.

---

## ✨ Funcionalidades (Features)

### 🌐 Modos de Visualização e Navegação
- **Modo Órbita (`Planetas`)**: Os 36 projetos orbitam em perspectiva 3D no espaço com física de arraste, inércia suave, ampliação dinâmica no hover e opção para exibir ou ocultar os anéis orbitais (`◎ Círculos`).
- **Modo Cascata (`Arquivo`)**: Transição *morphing* fluida via GSAP que reorganiza os cards em uma galeria navegável por scroll/arraste com foco individual de projeto.
- **Galeria Detalhada (`Psicromia`)**: Visualização imersiva de cada projeto com cabeçalho descritivo, banner e mosaico de imagens em alta resolução.
- **Navegação Unificada**: Botão `Voltar` (🌐 / 📁) integrado diretamente na barra superior de navegação ao lado de `Sobre` e `Contato`, mantendo o layout limpo e sem sobreposições.

### 🌍 Globo Terrestre 3D Interativo
- Renderizado nativamente em **HTML5 Canvas** (sem bibliotecas WebGL externas), utilizando texturas de satélite de dia e noite com projeção esférica ortográfica em tempo real.
- Interação direta por arraste para rotacionar o globo, localização geográfica do visitante com pin pulsante e acesso rápido a partir do widget de status/bússola.

### 🏷️ Sistema de Filtros por Categoria
- Botão minimalista **Filtrar** com ícone vetorial centralizado abaixo da marca **Conrado**, abrindo uma lista limpa diretamente sobre o fundo.
- Filtragem em tempo real na Órbita e na Cascata, recalculando automaticamente a geometria orbital apenas para os projetos selecionados.
- **36 projetos categorizados em 8 disciplinas**:
  - `Design Gráfico` (29)
  - `Design Estratégico` (12)
  - `Design de Produto` (11)
  - `Design Editorial` (6)
  - `Audiovisual` (5)
  - `Web` (3)
  - `Fotografia` (2)
  - `UI/UX` (2)

### 🔷 Intro Loader Geométrico
- Animação de abertura em Canvas 2D com os **5 Sólidos Platônicos** ordenados pelo número de faces (Tetraedro, Cubo, Octaedro, Dodecaedro e Icosaedro) com vértices de tamanho fixo e barra de progresso sincronizada.

### 📱 Experiência Mobile Dedicada
- Detecção automática de dispositivos móveis (`IS_MOBILE`), preservando o loader geométrico e direcionando diretamente para a experiência de cascata e galeria vertical otimizada para gestos de toque.

### 🌍 Internacionalização & Estética
- **4 Idiomas**: Suporte completo em Português (`PT`), Inglês (`EN`), Espanhol (`ES`) e Francês (`FR`) via `translations.js`.
- **Design System Apple HIG**: Interface com *glassmorphism*, partículas espaciais em canvas de fundo, cursor customizado reativo e suporte a alternância de tema.

### 🛠️ Painel Administrativo Embutido (Modo Admin)
- Interface integrada para gerenciar os projetos do portfólio diretamente no navegador:
  - Criar, editar, remover e reordenar projetos.
  - Seletor visual de categorias por tags interativas no formulário de projeto.
  - Persistência local com versionamento automático (`DATA_VERSION`) e exportação do arquivo `data/portfolio.js`.

### 📄 Páginas Complementares
- `/sobre` (`pages/sobre.html`): Trajetória profissional, formação e experiência.
- `/fotografia` (`pages/fotografia.html`): Galeria fotográfica documental.

---

## 🧱 Stack Tecnológica

- **Frontend**: HTML5, CSS3 (Custom Properties, Glassmorphism, Grid/Flexbox), Vanilla JavaScript (ES6+)
- **Animações**: [GSAP 3.12](https://greensock.com/gsap/) (com fallback local em `js/gsap.min.js`)
- **Gráficos & Física**: HTML5 Canvas 2D (Partículas Espaciais, Loader de Sólidos Platônicos, Globo Terrestre 3D)
- **Deploy & Roteamento**: [Vercel](https://vercel.com/) (`vercel.json`)

---

## 📁 Estrutura do Projeto

```text
├── index.html          # Página principal (Loader, Órbita, Cascata, Psicromia e Admin)
├── style.css           # Design system, responsividade mobile e estilos dos componentes
├── main.js             # Motor 3D orbital, globo terrestre, filtros, morphing e modo admin
├── translations.js     # Dicionário multilíngue (PT, EN, ES, FR)
├── vercel.json         # Configuração de rewrites e deploy estático na Vercel
├── data/
│   └── portfolio.js    # Base de dados dos 36 projetos (títulos, descrições, tags e mídia)
├── js/
│   ├── gsap.min.js     # Fallback local do GSAP
│   └── shared.js       # Utilitários compartilhados entre páginas
├── pages/
│   ├── sobre.html      # Página Sobre / Currículo
│   └── fotografia.html # Página de Fotografia
└── assets/             # Recursos estáticos (imagens, ícones e texturas)
```

---

## 🚀 Como Rodar Localmente

Como o projeto é 100% estático, basta iniciar um servidor HTTP local na raiz do repositório:

```bash
python -m http.server 8080
```

Depois acesse `http://localhost:8080` no navegador.

---

## 📦 Deploy

O deploy é feito automaticamente pela **Vercel** a partir da branch `master` (e também pode ser disparado manualmente via CLI com `vercel --prod`).
