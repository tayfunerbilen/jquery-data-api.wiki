Aşağıda kullanabileceğiniz metodlar gösterilmiştir. State oluşturmak, güncellemek, değerini almak ve state değiştiğinde yakalamak için metodları inceleyip kendinize göre kullanmaya başlayabilirsiniz.

## Kullanabileceğiniz Metodlar

- [setState()](#setstate-metodu)
- [getState()](#getstate-metodu)
- [updateState()](#updatestate-metodu)
- [stateEffect()](#stateeffect-metodu)

### `setState()` metodu

State tanımlamak için bu metodu ya da [[data-state]](#data-state-niteliği) niteliğini kullanabilirsiniz.

```js
setState('name', 'Tayfun');
setState('todos', [
    {
        text: 'todo 1',
        done: false
    },
    {
        text: 'todo 2',
        done: true
    }
])
```

### `getState()` metodu

State değerini almak için bu metodu kullanabilirsiniz. Örneğin;

```html
<input type="text" data-state="name" placeholder="Bir şeyler yazın..">
<button onclick="getName()">Adı getir</button>

<script>
function getName() {
    alert(getState('name')); // inputa girilen değer
    // ya da $state değişkenini kullanabilirsiniz
    alert($state.name); // inputa girilen değer
}
</script>
```

### `updateState()` metodu

Mevcut state'i güncellemek için kullanabilirsiniz. Örneğin;

```html
<input type="text" data-state="name" />
<button onclick="updateState('name', 'Tayfun')">Güncelle</button>
```

### `stateEffect()` metodu

Tanımladığınız statelerde bir değişiklik olduğunda yakalamak için kullanabilirsiniz. Örneğin;

```html
<input type="text" data-state="name" placeholdre="Konsolda görmek için yazmaya başlayın" /> <br>
<input type="text" data-state="surname" placeholdre="Erbilen" />

<script>
    stateEffect((newValue, oldValue, state) => {
        // newValue = yeni değer
        // oldValue = eski değer
        // state    = hangi state olduğu
        console.log('State değişti', newValue, state);
    }, ['name', 'surname'])
</script>
```