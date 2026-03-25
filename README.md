# 💼 Portfolio Dev - Desenvolvedor Fullstack

![Portfolio Preview](./assets/images/preview.png)

Um portfólio moderno e responsivo que showcaseia projetos, serviços e oferece fácil contato. Desenvolvido com HTML, CSS e design que segue rigorosamente a proposta do Figma.

---

## ✨ Características

- ✅ **Design Responsivo:** Funciona perfeitamente em desktop, tablet e mobile
- ✅ **Animações Suaves:** Hover effects e transições elegantes nos cards
- ✅ **Seção de Projetos:** Grid de 3 colunas com thumbnails dos projetos
- ✅ **Seção de Serviços:** Apresentação clara dos serviços oferecidos
- ✅ **Seção de Contato:** Links diretos para redes sociais e email
- ✅ **Backgrounds Decorativos:** Imagens de fundo para cada seção
- ✅ **Tipografia Customizada:** Múltiplas fontes do Google Fonts
- ✅ **Paleta de Cores Harmônica:** Variáveis CSS para fácil personalização

---

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Estrutura semântica do projeto
- **CSS3** - Estilização, Flexbox, Grid e Media Queries
- **Google Fonts** - Tipografia (Asap, Inconsolata, Maven Pro, Poppins, Alice, Archivo)
- **Design System** - Variáveis CSS com paleta de cores

---

## 📁 Estrutura do Projeto

```
Portfolio Dev/
├── index.html                 # Página principal
├── README.md                  # Este arquivo
├── style/
│   ├── index.css             # Importador de estilos
│   ├── global.css            # Estilos globais e responsividade
│   ├── header.css            # Estilos do header e hero
│   └── sections.css          # Estilos das seções e responsividade
├── assets/
│   ├── Images/               # Thumbnails dos projetos
│   │   ├── Thumbnail_Project-01.png
│   │   ├── Thumbnail_Project-02.png
│   │   ├── Thumbnail_Project-03.png
│   │   ├── Thumbnail_Project-04.png
│   │   ├── Thumbnail_Project-05.png
│   │   └── Thumbnail_Project-06.png
│   ├── Icons/                # Ícones (SVG)
│   │   ├── Avatar.svg
│   │   ├── GitHub.svg
│   │   ├── HTML.svg
│   │   ├── CSS.svg
│   │   ├── JavaScript.svg
│   │   ├── React.svg
│   │   ├── Node.js.svg
│   │   ├── Devices.svg
│   │   ├── HardDrives.svg
│   │   ├── Infinity.svg
│   │   ├── LinkedinLogo.svg
│   │   ├── InstagramLogo.svg
│   │   ├── GithubLogo.svg
│   │   ├── EnvelopeSimple.svg
│   │   ├── ArrowUpRight.svg
│   │   └── CaretDoubleDown.svg
│   ├── Background_Intro.png  # Background do header
│   └── Background_Contacts.png # Background da seção de contato
```

---

## 🚀 Como Usar

### 1. Clonar o repositório
```bash
git clone https://github.com/seu-usuario/portfolio-dev.git
cd portfolio-dev
```

### 2. Abrir no navegador
Simplesmente abra o arquivo `index.html` no seu navegador preferido.

*Ou, se tiver um servidor local:*
```bash
# Com Python 3.x
python -m http.server 8000

# Com Node.js (http-server)
npx http-server
```

Então acesse `http://localhost:8000`

---

## 🎨 Paleta de Cores

O projeto utiliza um sistema de cores bem definido via CSS Variables:

```css
--red:        #E3646E  /* Vermelho principal */
--purple:     #BB72E9  /* Roxo (contato) */
--blue:       #3996DB  /* Azul (hover) */
--green:      #82BC4F  /* Verde */
--yellow:     #EABD5F  /* Amarelo */

--base-gray-100: #E2E4E9  /* Mais claro */
--base-gray-200: #C0C4CE
--base-gray-300: #878EA1
--base-gray-400: #292C34
--base-gray-500: #16181D
--base-gray-600: #0D0E11  /* Mais escuro */
```

---

## 📱 Responsividade

O projeto possui 3 breakpoints principais:

| Resolução | Comportamento |
|-----------|---------------|
| **Desktop** (1024px+) | 3 colunas, layout completo |
| **Tablet** (768px - 1024px) | 2 colunas, padding reduzido |
| **Mobile** (até 768px) | 1 coluna, fontes adaptadas |

---

## 🖼️ Seções do Portfólio

### 🎯 Header / Hero
- Apresentação pessoal com foto
- Descrição profissional
- Badges de tecnologias principais
- Botão de scroll para próxima seção

### 💼 Meu Trabalho
- Grid de 6 projetos em destaque
- Hover effects com elevação e zoom
- Descrição concisa de cada projeto

### 🛠️ Meus Serviços
- 3 cards descrevendo serviços
- Ícones representativos
- Design limpo e profissional

### 📧 Contato
- Links diretos para redes sociais (LinkedIn, Instagram, GitHub)
- Email para contato direto
- Design minimalista com hover azul

---

## ✨ Efeitos de Interação

### Hover nos Cards de Projetos
```
- Elevação (+4px para cima)
- Borda aparece com cor cinza
- Sombra sutil embaixo
- Imagem faz zoom suave (103%)
```

### Hover nos Links de Contato
```
- Fundo muda para cinza mais claro
- Borda azul aparece
- Ícones ficam maiores (108%)
- Ícones mudam para azul
- Elevação suave (+1px)
```

---

## 🔄 Componentes Reutilizáveis

O projeto utiliza bem alguns padrões de componente:

- **Badges technológicas:** `.Linguagens span` com background arredondado
- **Cards de projeto:** `#projetos` com imagem + figcaption
- **Cards de serviço:** `.service-card` com ícone + título + descrição
- **Links de contato:** `.contact-link` com ícone + texto + seta

---

## 📝 Personalização

Para personalizar o portfólio:

1. **Alterar nome e foto:**
   - Edite o `<figcaption>` no `index.html`
   - Substitua `assets/Icons/Avatar.svg` pela sua foto

2. **Adicionar/remover projetos:**
   - Copie/remova as `<figure id="projetos">` na seção `.grid`
   - Adicione novas imagens em `assets/Images/`

3. **Mudar cores:**
   - Edite as variáveis em `style/global.css` (seção `:root`)

4. **Atualizar links:**
   - Edite os `href` dos `<a>` na seção de contato

---

## 🌐 Deploy

### GitHub Pages
1. Push o código para seu repositório GitHub
2. Vá em **Settings → Pages**
3. Selecione **main branch** como source
4. Seu portfólio estará em `https://seu-usuario.github.io/portfolio-dev`

### Netlify
1. Conecte seu repositório GitHub
2. Configure build settings (deixe em branco, não precisa)
3. Deploy automático a cada push

### Vercel
1. Importe o repositório
2. Deploy com um clique

---

## 🎯 Possíveis Melhorias Futuras

- [ ] Adicionar modo escuro/claro
- [ ] Formulário de contato funcional
- [ ] Animação de scroll suave
- [ ] Seção de blog ou artigos
- [ ] Sistema de filtro para projetos (por categoria/tecnologia)
- [ ] Dark Mode Toggle
- [ ] Integração com CMS

---

## 📄 Licença

Este projeto é fornecido como está, sem licença específica. Sinta-se livre para usar como portfólio pessoal ou base para seus projetos.

---

## 👨‍💻 Autor

**Martina Santos**  
Desenvolvedora Fullstack

### Redes Sociais
- 💼 [LinkedIn](#)
- 📷 [Instagram](#)
- 🐙 [GitHub](#)
- 📧 [Email](mailto:seuemail@email.com)

---

## 🤝 Contribuições

Sugestões e melhorias são bem-vindas! Sinta-se livre para abrir uma issue ou pull request.

---

## 📞 Suporte

Tem dúvidas sobre o projeto? Entre em contato através dos links acima!

---

**Última atualização:** 25 de março de 2026  
**Versão:** 1.0.0
