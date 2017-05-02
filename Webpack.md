## Plugins
### DefinePlugin
Create global constants which can be configured at compile time
```js
new webpack.DefinePlugin({
    'process.env': 'development'
})
```
### ProvidePlugin
Automatically loads modules
```js
new webpack.ProvidePlugin({
    $: 'jquery',
    jQuery: 'jquery'
})
```


