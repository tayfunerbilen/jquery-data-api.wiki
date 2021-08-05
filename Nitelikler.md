## Kullanabileceğiniz Nitelikler

- [[data-state]](#data-state-niteliği)
- [[data-value]](#data-value-niteliği)
- [[data-block]](#data-block-niteliği)
- [[data-disabled]](#data-disabled-niteliği)
- [[data-class]](#data-class-niteliği)
- [[data-show]](#data-show-niteliği)
- [[data-expression]](#data-expression-niteliği)
- [[data-for]](#data-for-niteliği)
- [[data-css]](#data-css-niteliği)

### `[data-state]` niteliği

Değişebilir değerlerinizi tanımlamak için bu niteliği kullanabilirsiniz. Örneğin;

```html
<input type="text" data-state="name" value="Tayfun" />
```

Bütün stateler `$state` global değişkenin altında tutuluyor. Yani oluşturduğunuz state'e `$state.key` şeklinde ya da `getState('key')` şeklinde erişebilirsiniz.

```js
console.log($state.name); // Tayfun
console.log(getState('name')); // Tayfun
```

### `[data-value]` niteliği

`[data-state]` ile oluşturduğunuz state'e değer atamak için kullanabilirsiniz. Ancak javascript ifadesi gibi çalışacağı için eğer string bir değer atayacaksanız tırnaklar içinde kullanmanız gerekiyor. Ayrıca dizi vs.de tanımlayabilirsiniz. Örneğin;

```html
<select multiple data-state="skills" data-value="['php', 'js']">
    <option value="php">PHP</option>
    <option value="js">Javascript</option>
    <option value="python">Python</option>
    <option value="css">CSS</option>
</select>

<input type="text" data-state="name" data-value="'Tayfun'">

<!-- Alternatif olarak form elemanlarına value ile değer verebilir ya da checked, selected gibi nitelikleri ekleyerekte state'in değerini oluşturmasını sağlayabilirsiniz -->
<input type="text" data-state="name2" value="Tayfun2">
```
### `[data-block]` niteliği

Bu nitelik içinde `{$state.key}` şeklinde artık stateleriniz dinamik olarak gösterebilir ya da javascript ifadeleri yazabilirsiniz. Örneğin;

```html
<div data-block>
    <input type="text" data-state="name" value="Tayfun" /> <br>
    Değer = {$state.name}
</div>
```
ya da bir javascript ifadesine örnek vermek gerekirse

```html
<div data-block>
    <input type="checkbox" data-state="accept" value="1" /> <br>
    ${$state.accept ? 'Kuralları kabul ettin' : 'Lütfen kuralları kabul et'}
</div>
```

bir başka örnek

```html
<input type="number" data-state="num1" value="2" /> <br>
<input type="number" data-state="num2" value="3" />

<div data-block>
    {$state.num1 * $state.num2}
</div>
```

### `[data-disabled]` niteliği

Duruma göre `disabled` niteliği eklemek için kullanabilirsiniz. Örneğin;

```html
<input type="text" data-state="name" placeholder="Adınızı yazın"> <br>
<button data-disabled="!$state.name">Gönder</button>
```

### `[data-class]` niteliği

Duruma göre `class` ekletmek için kullanabilirsiniz. Örneğin;

```html
<style>
.accepted {
    background: lime;
}
</style>

<label data-block data-class="[$state.accept, 'accepted']">
    <input type="checkbox" value="1" data-state="accept" />
    {$state.accept ? 'Kabul ettiğiniz için teşekkürler' : 'Kuralları kabul et'}
</label>
```

### `[data-show]` niteliği

Duruma göre gizleyip/göstermek istediğiniz alanlar için kullanabilirsiniz. Örneğin;

```html
<label>
    <input type="checkbox" data-state="accept_rules" value="1">
    Kuralları kabul edin
</label>

<div data-show="$state.accept_rules" style="padding: 10px; background: lime">
    burayı kuralları kabul ettiğinizde göreceksiniz!
</div>
```

### `[data-expression]` niteliği

Javascript ifadeleri çalıştırmak için kullanabilirsiniz. Genellikle `[data-for]` içinde kullanırsanız işinize çok yarayacaktır. State güncellendiğinde otomatik olarak bu ifadede güncellenecektir. Örneğin;

```html
<input type="text" data-state="name" value="Tayfun">
<button onclick="updateState('name', 'Murat')">İsmi Değiştir</button>

<div data-expression="$state.name === 'Murat' ? 'Yanlış isim' : 'Doğru yoldasın!'"></div>
```

### `[data-for]` niteliği

For döngüsünden bir farkı yok. Kullanırken `[data-for]` içinde state'i belirtiyoruz ve ilgili elemanı içeride hangi isimle kullanacağımızıda `[data-as]` ile belirliyoruz. Örneğin;

```html
<style>
li.done {
    background-color: lime;
}
</style>

<ul data-for="todos" data-as="todo">
    <template>
        <li class="{todo.done ? 'done' : ''}">
            {todo.name}
        </li>
    </template>
</ul>

<script>
const todos = [
    {
        name: 'todo 1',
        done: false
    },
    {
        name: 'todo 2',
        done: true
    }
];
setState('todos', todos);
</script>
```

### `[data-css]` niteliği

Değişen değerlerinizi css olarak tanımlamak isterseniz bu niteliği kullanabilirsiniz. Daha sonra değişmesini istediğiniz değeri `data-css` ten hemen sonra belirtin. Mesela `background-color` değeri için `[data-css-background-color=""]` şeklinde tanımlama yapmalısınız. Örneğin;

```html
<style>
.box {
    width: 100px;
    height: 100px;
}
</style>

<div class="box" data-css data-css-color="$state.color === 'yellow' ? 'black' : 'white'" data-css-background-color="$state.color || 'blue'">box</div>

<select data-state="color">
    <option selected disabled>Renk seçin</option>
    <option value="yellow">Sarı</option>
    <option value="red">Kırmızı</option>
    <option value="black">Siyah</option>
</select>
```