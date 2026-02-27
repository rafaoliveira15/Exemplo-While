# 🔢 Gerador de Tabuada em JavaScript (Método While)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)

Projeto educacional desenvolvido para gerar automaticamente a tabuada de um número informado pelo usuário, utilizando a estrutura de repetição `while`.

O sistema recebe um valor numérico e exibe, de forma dinâmica, a tabuada de 1 até 10 sem a necessidade de recarregar a página.

---

## 🎯 Objetivo

Este projeto tem como finalidade:

- Praticar estrutura de repetição `while`
- Trabalhar operadores de multiplicação (`*`)
- Manipular elementos do DOM
- Desenvolver lógica de programação
- Criar interação com botão `onclick`
- Aplicar estilização com CSS

---

## 🧠 Funcionamento do Sistema

O usuário:

1. Digita um número no campo de entrada  
2. Clica no botão **Gerar com While**  
3. O sistema executa um laço `while` de 1 até 10  
4. A tabuada é exibida dinamicamente na tela  

---

## 💻 Lógica Utilizada

```javascript
function gerarTabuada() {

    let numero = Number(document.getElementById("numero").value);
    let resultado = document.getElementById("resultado");

    let i = 1;
    let conteudo = "<h3>Tabuada do " + numero + "</h3>";

    while (i <= 10) {
        conteudo += numero + " x " + i + " = " + (numero * i) + "<br>";
        i++;
    }

    resultado.innerHTML = conteudo;
}
```

---

## 🔎 O que o código faz

- Captura o número digitado pelo usuário
- Converte o valor para o tipo `Number`
- Executa um loop `while` até que a variável atinja 10
- Calcula os múltiplos do número informado
- Exibe os resultados dinamicamente no HTML

---

## 🧮 Exemplo de Teste

**Número digitado:**  
7  

**Resultado exibido:**

```
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
...
7 x 10 = 70
```

---

## 📂 Estrutura do Projeto

```
📁 gerador-tabuada-while-js
│
├── index.html   → Estrutura da página
├── style.css    → Estilização visual
└── script.js    → Lógica da tabuada com while
```

---

## 🎨 Layout

O projeto possui:

- Container centralizado  
- Paleta de cores em tons de vermelho e bege  
- Botão estilizado com efeito hover  
- Design simples e organizado  
- Interface intuitiva  

---

## 🛠️ Tecnologias Utilizadas

- HTML5  
- CSS3  
- JavaScript (Vanilla JS)  
- Estrutura de repetição `while`  
- Operadores matemáticos  
- Manipulação do DOM  

---

## 📚 Conceitos Trabalhados

- Estruturas de repetição  
- Operadores de multiplicação  
- Conversão de tipos com `Number()`  
- Manipulação dinâmica de conteúdo  
- Eventos com `onclick`  
- Lógica de programação  

---

## 🚀 Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/seu-usuario/gerador-tabuada-while-js.git
```

2. Abra o arquivo `index.html` no navegador.

Não é necessário servidor ou instalação adicional.

---

## 👩‍💻 Autora

**Rafaela Oliveira**  💙
Estudante de Desenvolvimento de Sistemas  

