# 🌴 POUSADA SECRETA - ANGRA DOS REIS

> [!NOTE]
> **Projeto de Portfólio:** Este repositório foi desenvolvido a partir de um desafio prático de desenvolvimento web e submetido a um rigoroso processo de **refatoração arquitetural**. O código foi reestruturado para implementar semântica HTML5 estrita, modularização CSS com tokens de design (`:root`) e padrões modernos de acessibilidade e performance.

Landing page institucional de alto padrão e catálogo de acomodações desenvolvidos para a **Pousada Secreta**, localizada em Angra dos Reis. O projeto entrega uma experiência de navegação fluida, visual sofisticado com micro-interações refinadas e total fidelidade responsiva em dispositivos móveis e desktops.

---

## 📱 Demonstração do Projeto

<div align="center">
  <table>
    <tr>
      <td align="center" width="60%">
        <b>💻 Versão Desktop</b><br><br>
        <img src="./assets/images/preview-desktop.png" alt="Demonstração da versão Desktop" width="100%">
      </td>
      <td align="center" width="40%">
        <b>📱 Versão Mobile</b><br><br>
        <img src="./assets/images/preview-mobile.png" alt="Demonstração da versão Mobile" width="100%">
      </td>
    </tr>
  </table>
</div>

---

## 🚀 Stack Tecnológica e Conceitos Aplicados

O projeto foi construído utilizando tecnologias fundamentais da web, focando em arquitetura limpa, manutenibilidade e performance:

- **HTML5 Semântico:** Substituição de contêineres genéricos por tags com valor semântico (`header`, `main`, `section`, `article`, `nav`, `footer`) otimizando acessibilidade (A11y) e SEO.
- **CSS Modular Nativo:** Divisão estrita de responsabilidades em arquivos isolados (`variables.css`, `reset.css`, `base.css`, `header.css`, `hero.css`, `rooms.css`, `about.css`, `contact.css`, `rooms-page.css`, `footer.css`) unificados no `style.css` via `@import`.
- **Design Tokens Globais:** Centralização da paleta costeira institucional, tipografia e espaçamentos via variáveis CSS `:root`.
- **CSS Grid & Flexbox Modernos:** Construção de grids responsivos auto-ajustáveis com `repeat(auto-fit, minmax(...))` sem sobrecarga de media queries.
- **Micro-interações e Glassmorphism:** Efeito de desfoque translúcido no menu fixo (`backdrop-filter: blur`), transições suaves de foco/hover e animações de entrada com `@keyframes`.
- **Core Web Vitals:** Carregamento sob demanda de mídias e mapa interativo através do atributo nativo `loading="lazy"`.

---

## 📝 Funcionalidades em Destaque

- **Header Flutuante com Glassmorphism:** Acompanha a rolagem com efeito de vidro fosco garantindo contraste e legibilidade sobre qualquer elemento visual.
- **Catálogo Detalhado de Acomodações:** Página secundária (`quartos.html`) com galeria de fotos e grade de comodidades e serviços inclusos.
- **Navegação Âncora Suave:** Links internos integrados com `scroll-behavior: smooth` conectando seções de sobre, rotas e quartos.
- **Integração de Geolocalização:** Mapa interativo embutido com tratamento responsivo e proteção contra bloqueio da thread principal.

---

## 👨‍💻 Autor

Desenvolvido por **Lincoln Berto**.

- **LinkedIn:** [https://www.linkedin.com/in/lincoln-berto/](https://www.linkedin.com/in/lincoln-berto/)
- **GitHub:** [https://github.com/eilincoln](https://github.com/eilincoln)
- **Portfólio:** [https://lincolnberto.com](https://lincolnberto.com)
