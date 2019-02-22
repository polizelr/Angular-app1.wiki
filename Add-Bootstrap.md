# Adicionar Bootstrap #

1. Dentro da pasta da aplicação, inserir o seguinte comando:
```
  npm install bootstrap
```

2. Atualizar o arquivo *angular.json*
```
  "styles": [
    "../node_modules/bootstrap/dist/css/bootstrap.min.css",
    "src/styles.css"
  ],
```

3. Reiniciar a aplicação
```
  ctrl + c
  
  ng serve
```
