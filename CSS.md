#  Introdução ao CSS: Estilos em Cascata

##  O que é CSS?

**CSS** (sigla para *Cascading Style Sheets*, ou *Folhas de Estilo em Cascata*) é uma linguagem usada para **descrever a aparência visual** dos elementos HTML em uma página web.

Enquanto o **HTML** lida com a **estrutura e conteúdo** (o *"o que é"*), o **CSS** define o *"como parece"* — ou seja, o **design**, **layout**, **cores**, **espaçamento**, **tipografia**, **animações** e muito mais.

---

##  Por que usar CSS?

Antes do CSS, era comum usar atributos de formatação direto nas tags HTML (como `bgcolor`, `font`, `align` etc.). Isso gerava códigos longos, difíceis de manter e reaproveitar.

Com o CSS, a ideia é **separar a estrutura (HTML) da apresentação (CSS)**. Isso facilita:

* Manutenção
* Reutilização de estilos
* Melhora na performance
* Adaptação a diferentes dispositivos

---

##  O que são “estilos”?

Um **estilo** é um conjunto de regras que diz como determinado(s) elemento(s) HTML devem ser exibidos.

###  Por exemplo:

```css
h1 {
  color: blue;
  font-size: 24px;
}
```

Isso significa: **todo título `<h1>` deve ser azul e ter tamanho de fonte 24px**.

---

##  Como o HTML interpreta o CSS?

O HTML **não aplica estilos por si só**. Ele depende de:

1. **Onde os estilos foram definidos**
2. **Como os estilos foram escritos**
3. **Como os seletores CSS identificam os elementos HTML**

O navegador, ao processar a página:

1. Lê o HTML e monta a estrutura da página (DOM).
2. Depois, aplica os estilos CSS sobre os elementos, com base em **seletores** e **prioridades**.
3. Por fim, renderiza a página no visual final que o usuário vê.

---

#  Formas de utilizar CSS

Existem **3 formas principais** de aplicar CSS a um documento HTML:

---

## 1.  CSS In-line (dentro da própria tag)

Você aplica o estilo diretamente no elemento HTML, usando o atributo `style`.

###  Exemplo:

```html
<p style="color: red; font-size: 20px;">Texto em vermelho</p>
```

###  Vantagens:

* Rápido e direto
* Útil para testes ou estilos únicos

###  Desvantagens:

* Difícil de manter
* Não reaproveitável
* Mistura estrutura com apresentação (violando boas práticas)

---

## 2.  CSS Interno (dentro da tag `<style>` no HTML)

Você define os estilos dentro do próprio documento HTML, mas separadamente, dentro da tag `<style>` (geralmente dentro do `<head>`).

###  Exemplo:

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    p {
      color: green;
      font-family: Arial;
    }
  </style>
</head>
<body>
  <p>Texto com CSS interno</p>
</body>
</html>
```

###  Vantagens:

* Mantém os estilos centralizados no documento
* Evita repetição de in-line
* Útil para pequenos projetos ou testes

###  Desvantagens:

* Mistura HTML com CSS (menos reutilizável)
* Cresce rapidamente em tamanho e complexidade
* Dificulta manutenção em projetos maiores

---

## 3.  CSS Externo (arquivo separado .css)

Você cria um **arquivo separado** com extensão `.css` e o vincula ao HTML por meio da tag `<link>`.

###  Estrutura:

**HTML:**

```html
<head>
  <link rel="stylesheet" href="estilos.css">
</head>
```

**estilos.css:**

```css
body {
  background-color: #f5f5f5;
}

h1 {
  color: navy;
}
```

###  Vantagens:

* Organização limpa e separada
* Reutilizável em várias páginas
* Facilita a manutenção e o trabalho em equipe
* Boa performance (o arquivo pode ser cacheado pelo navegador)

###  Desvantagens:

* Requer mais arquivos
* Depende de conexão entre HTML e CSS

---

#  Como o HTML sabe onde encontrar os estilos?

###  Depende da forma utilizada:

* **In-line**: Está dentro do próprio elemento.
* **Interno**: O navegador lê a tag `<style>` no `<head>` do HTML.
* **Externo**: A tag `<link rel="stylesheet" href="arquivo.css">` indica o **caminho do arquivo CSS**.

O navegador, ao carregar o HTML, **verifica se há alguma referência a estilos** (internos ou externos). Ele então carrega esses estilos e os aplica ao DOM conforme os seletores definidos.

---

#  Estrutura de uma regra CSS

Uma regra CSS segue esta estrutura:

```css
seletor {
  propriedade: valor;
}
```

###  Exemplo:

```css
p {
  color: black;
  font-size: 16px;
  line-height: 1.5;
}
```

###  Componentes:

* **Seletor:** Indica qual elemento HTML será afetado (`p`)
* **Propriedades:** Características que você quer estilizar (`color`, `font-size`)
* **Valores:** O valor atribuído à propriedade (`black`, `16px`)

> Você pode ter **várias propriedades** dentro de uma mesma regra.

---

#  Tipos de seletores CSS (nomenclaturas)

###  Seletor de tag (elemento)

```css
p { color: blue; }
```

###  Seletor de classe (`.`)

```css
.menu { background-color: #eee; }
```

HTML:

```html
<div class="menu"></div>
```

###  Seletor de ID (`#`)

```css
#cabecalho { height: 100px; }
```

HTML:

```html
<div id="cabecalho"></div>
```

###  Seletor combinado

```css
div.menu { padding: 10px; }
```

###  Seletor descendente

```css
nav ul li a { text-decoration: none; }
```

---

#  Regras adicionais de CSS

### Herança:

Algumas propriedades (como `color`, `font`) são **herdadas** dos elementos-pai.

```html
<div style="color: red;">
  <p>Esse parágrafo também será vermelho</p>
</div>
```

### Cascata:

Se dois estilos diferentes forem aplicados ao mesmo elemento, o navegador seguirá uma ordem de prioridade para decidir qual aplicar. Essa ordem depende de:

1. **Especificidade do seletor** (ID > classe > elemento)
2. **Ordem em que os estilos foram aplicados**
3. **Uso de `!important` (sobrescreve quase tudo)**

---

# Boas práticas ao usar CSS

* Use arquivos externos sempre que possível
* Prefira classes ao invés de IDs para estilização
* Evite estilos in-line
* Nomeie classes de forma semântica e clara (`.botao-enviar`, `.menu-lateral`)
* Organize seu CSS com comentários e separações lógicas
* Use ferramentas como o DevTools do navegador para testar e depurar estilos

---

# Conclusão: o papel do CSS no desenvolvimento web

O CSS é a **camada de apresentação** da web moderna. Ele dá vida ao conteúdo estruturado em HTML, permitindo transformar um simples texto sem formatação em páginas visualmente atraentes, acessíveis e responsivas.

Com o tempo, o CSS evoluiu bastante e hoje é capaz de muito mais:

* Layouts avançados com Flexbox e Grid
* Animações e transições
* Responsividade com media queries
* Temas dinâmicos com variáveis CSS
* Integração com JavaScript para estilos dinâmicos

> **Dominar o CSS é essencial** para qualquer desenvolvedor web, seja front-end ou full stack.


