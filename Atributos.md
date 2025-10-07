## O que são atributos em HTML?

Em HTML, **atributos** são usados para fornecer informações adicionais sobre um elemento. Eles permitem configurar o **comportamento**, **aparência** ou **conteúdo** de uma tag HTML.

Quando você escreve uma tag como `<img>`, por exemplo, sozinha ela não tem informações suficientes para exibir uma imagem. Para isso, você precisa passar informações como a fonte da imagem (`src`) e o texto alternativo (`alt`). Esses dados são fornecidos por meio dos **atributos**.

### Exemplo:

```html
<img src="foto.jpg" alt="Imagem de perfil" width="200">
```

Nesse exemplo:

* `src="foto.jpg"` diz **de onde a imagem será carregada**.
* `alt="Imagem de perfil"` fornece um **texto alternativo** (essencial para acessibilidade e SEO).
* `width="200"` define a **largura da imagem**.

>Os atributos **modificam ou definem o comportamento de uma tag HTML**. Eles são parte essencial da marcação.

---

## Como é composta a estrutura de um atributo?

Um atributo é formado por:

```
nome_do_atributo="valor"
```

Ou, no caso de atributos booleanos, pode ser apenas:

```
nome_do_atributo
```

### Exemplo com valor:

```html
<input type="text" value="João">
```

* Aqui temos dois atributos: `type` com o valor `"text"` e `value` com o valor `"João"`.

### Exemplo de atributo booleano:

```html
<input type="checkbox" checked>
```

* O atributo `checked` é booleano: sua simples presença já indica que o checkbox estará marcado por padrão.

---

##  Regras de uso de atributos em HTML

1. **Os atributos devem ser declarados dentro da tag de abertura.**

   ```html
   <a href="https://site.com">Link</a>
   ```

2. **Devem ter nomes válidos**, sem espaços, acentos ou caracteres especiais.

   * Exemplo válido: `data-user-id`
   * Inválido: `data user id`

3. **Os valores dos atributos geralmente devem estar entre aspas** (duplas preferencialmente).

   ```html
   <input type="text" placeholder="Digite aqui">
   ```

4. **HTML é tolerante, mas não permissivo.** Se você usar um atributo não reconhecido por aquela tag, o navegador pode ignorar ou não aplicar o comportamento esperado.

---

##  Nem todo atributo pode ser usado em qualquer tag

Essa é uma dúvida comum, e a resposta é: **não, nem todo atributo pode ser usado em qualquer tag**.

Existem dois grupos de atributos:

###Atributos **globais**:

São válidos em **qualquer elemento HTML**.

* Exemplos:

  * `id`
  * `class`
  * `style`
  * `title`
  * `data-*` (atributos personalizados)

Você pode usar esses atributos em praticamente qualquer tag HTML.

```html
<div id="menu" class="ativo" data-role="navegacao"></div>
```

### Atributos **específicos**:

São válidos **apenas em certos tipos de elementos**. Usá-los em tags que não os reconhecem não terá efeito.

#### Exemplo:

```html
<input type="email">
```

* O atributo `type` faz sentido em uma tag `<input>`, mas **não faz sentido em uma `<div>`**:

  ```html
  <div type="email"></div> <!-- Não tem efeito -->
  ```

---

## Atributos com valores predefinidos (restritos)

Essa é uma parte muito importante:

> **Alguns atributos só aceitam valores previamente definidos pelas especificações do HTML.**

Ou seja, **você não pode passar qualquer coisa como valor**, pois o navegador espera que você use **palavras-chave específicas** para que ele entenda e aplique corretamente o comportamento desejado.

###Exemplo: atributo `type` da tag `<input>`

```html
<input type="text">
<input type="password">
<input type="email">
<input type="number">
```

Todos esses são valores válidos e suportados para o atributo `type`.

Se você fizer:

```html
<input type="banana">
```

Esse valor **não é reconhecido**, e o navegador simplesmente **ignora** e trata como `type="text"` (o padrão).

---

###Exemplo: atributo `target` da tag `<a>`

```html
<a href="https://exemplo.com" target="_blank">Abrir em nova aba</a>
```

O atributo `target` aceita apenas alguns **valores predefinidos**:

| Valor           | Comportamento                                          |
| --------------- | ------------------------------------------------------ |
| `_self`         | Abre no mesmo frame (padrão)                           |
| `_blank`        | Abre em uma nova aba ou janela                         |
| `_parent`       | Abre no frame pai                                      |
| `_top`          | Abre no topo da hierarquia de frames                   |
| `nome_de_frame` | Abre em um frame específico (quando se usa `<iframe>`) |

Se você fizer:

```html
<a href="https://exemplo.com" target="invalido">Link</a>
```

Esse `invalido` só funcionará se existir um frame com esse nome. Caso contrário, o comportamento será imprevisível ou ineficaz.

---

###Exemplo: atributo `method` da tag `<form>`

```html
<form method="get">...</form>
<form method="post">...</form>
```

Os únicos valores **válidos e reconhecidos** para o atributo `method` são:

* `get`
* `post`

Qualquer outro valor:

```html
<form method="upload">...</form> <!-- Inválido -->
```

...é ignorado, e o navegador usará o comportamento padrão (`get`).

---

##  O que define quais atributos e valores são permitidos?

Tudo isso é definido pelas:

### **Especificações do HTML**

Mantidas por:

* **W3C (World Wide Web Consortium)** – histórico, mas hoje menos utilizado.
* **WHATWG (Web Hypertext Application Technology Working Group)** – responsável pelo padrão **HTML Living Standard**, o mais atualizado e usado atualmente.

Esses órgãos definem:

* Quais atributos cada elemento pode ter.
* Quais valores são aceitos para cada atributo.
* O que acontece quando um valor inválido é usado.

---

## E se eu usar um atributo ou valor inválido?

###O HTML é tolerante por design.

Se você usar um atributo inválido ou um valor incorreto, o navegador pode:

* **Ignorar o atributo**
* **Usar um valor padrão**
* **Renderizar parcialmente ou de forma inesperada**

### Exemplo:

```html
<input type="fruta">
```

* Resultado: o navegador ignora `type="fruta"` e trata como `type="text"`.

---

##Conclusão geral

| Aspecto                                         | Detalhes                                                           |
| ----------------------------------------------- | ------------------------------------------------------------------ |
| O que são atributos?                            | Informações adicionais em uma tag HTML.                            |
| Como são compostos?                             | Nome + sinal de igual + valor entre aspas. Ex: `src="imagem.jpg"`. |
| Onde são usados?                                | Apenas na **tag de abertura** dos elementos.                       |
| Todos os atributos funcionam em qualquer tag?   | Não. Há atributos específicos e globais.                           |
| Qualquer valor pode ser usado?                  | Não. Muitos atributos só aceitam **valores predefinidos**.         |
| Quem define isso?                               | As especificações HTML (WHATWG, W3C).                              |
| O que acontece se for usado de forma incorreta? | O navegador pode ignorar ou aplicar comportamentos padrão.         |
