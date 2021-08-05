Şu an için tek bir olayımız var, o da script hazır olduğunda fırlatılan olay.

### `jq-data-api` Olayı

Script kullanıma uygun hale geldiğinde bu olayı trigger eder. Hata almamak için state tanımlamalarınızı metodlarla yapıyorsanız ve stateEffect() metodunu kullanıyorsanız bunun içinde yazmaya özen gösterin.

```js
$(document).on('jq-data-api', function() {
    // tanımlar
    setState('name', 'Tayfun');
    
    stateEffect((name) => {
        console.log('state değişti', name);
    }, ['name'])
});
```