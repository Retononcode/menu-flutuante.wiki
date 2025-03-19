# Wiki - Menu Flutuante

## Introdução
O **Menu Flutuante** é um componente interativo que exibe ícones de redes sociais e permite o envio de mensagens via WhatsApp através de um modal. Ele foi desenvolvido utilizando **HTML, CSS e JavaScript**, proporcionando uma experiência dinâmica e moderna para os usuários.

---

## Estrutura do Projeto
O projeto está dividido nos seguintes arquivos:

- **index.html** → Contém a estrutura do menu e do modal.
- **style.css** → Responsável pela estilização do menu, botões e modal.
- **script.js** → Gerencia as interações, como abertura do menu e envio de mensagens.

### Tecnologias Utilizadas
- **HTML5** → Estrutura da página.
- **CSS3** → Estilização e efeitos visuais.
- **JavaScript** → Manipulação do DOM e interações dinâmicas.

---

## Funcionalidades

### 1. Menu Flutuante
- Ícone flutuante localizado no canto inferior direito.
- Exibe uma lista de ícones de redes sociais ao ser clicado.

### 2. Ícones de Redes Sociais
- Links diretos para Facebook, Instagram, Twitter, GitHub e LinkedIn.
- Ícone do WhatsApp que abre um modal para envio de mensagens.

### 3. Modal de WhatsApp
- Exibe um formulário com campos para nome, telefone e mensagem.
- Botão de envio que redireciona para a API do WhatsApp com os dados preenchidos.

---

## Como Usar

### Passo 1: Abrindo o Menu
1. Clique no **botão flutuante** no canto inferior direito.
2. O menu exibirá os ícones de redes sociais.

### Passo 2: Enviando uma Mensagem no WhatsApp
1. Clique no **ícone do WhatsApp**.
2. Preencha os campos no modal com nome, telefone e mensagem.
3. Clique no botão **Enviar** para abrir uma conversa no WhatsApp.

---

## Personalização

### Alterando as Redes Sociais
Para modificar os links das redes sociais, edite os atributos `href` dentro do **index.html**.

### Mudando a Aparência
Os estilos do menu podem ser alterados no **style.css**, como:
- Cores do botão flutuante
- Tamanhos e espaçamentos
- Efeitos de hover e transições

### Personalizando o Modal
As funcionalidades do modal podem ser ajustadas no **script.js**. É possível:
- Adicionar novos campos ao formulário
- Alterar o comportamento do botão de envio
- Modificar a lógica de exibição do modal

---

## Estrutura do Código

### index.html
```html
<div class="floating-menu">
    <div class="menu-button" onclick="toggleMenu()">
        <i class="fas fa-bars"></i>
    </div>
    <div class="social-icons" id="socialIcons">
        <a href="#" onclick="openModal()"><i class="fab fa-whatsapp"></i></a>
        <a href="https://www.facebook.com" target="_blank"><i class="fab fa-facebook"></i></a>
        <a href="https://www.instagram.com" target="_blank"><i class="fab fa-instagram"></i></a>
    </div>
</div>
```

### style.css
```css
.floating-menu {
    position: fixed;
    right: 20px;
    bottom: 20px;
}
.social-icons a:hover {
    background: #25D366;
}
```

### script.js
```js
function toggleMenu() {
    var icons = document.getElementById('socialIcons');
    icons.style.display = icons.style.display === 'flex' ? 'none' : 'flex';
}
```

---

## Contribuição
Se quiser contribuir para melhorias no projeto, sinta-se à vontade para sugerir alterações ou criar um fork no **GitHub**.

Para dúvidas ou sugestões, entre em contato com **[[@retononcode](https://github.com/retononcode)](https://github.com/retononcode)**.

---

## Licença
Este projeto está disponível sob a licença **MIT**, permitindo sua utilização e modificação livremente.

---

## Contato
- **GitHub**: [[@retononcode](https://github.com/retononcode)](https://github.com/retononcode)
- **LinkedIn**: [[@retononcode](https://www.linkedin.com/in/retononcode)](https://www.linkedin.com/in/retononcode)
- **Instagram**: [[@retononcode](https://www.instagram.com/retononcode)](https://www.instagram.com/retononcode)