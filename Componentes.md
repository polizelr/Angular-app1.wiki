# Componentes #

## Criar Componente Manualmente ##

1. Criar um diretório *nome* em *"./src/app/* que armazenará o componente  

2. Criar os arquivos *nome.component.ts*, *nome.component.html* e *nome.component.css* em *"./src/app/nome/"*

3. Em *nome.component.ts*: 
  * Importar o módulo *Component*
  ```
    import { Component } from '@angular/core'
  ```
  * Inserir o *decorator*
  ```
    @Component({
      selector: 'app-nome',
      templateUrl: './nome.component.html'
    })
  ```
  * Adicionar classe
   ```
    export class NomeComponent{
    
    }
  ```
  
4. Importar e declarar o componente criado dentro de um módulo

  ```
    import { NomeComponent } from './nome/nome.component'
    
    
    declarations: [
      NomeComponent
    ],
  ```

5. Instanciar o componente dentro de um *template* (*view*)
```
  <app-nome></app-nome> 
```

## Criar Componente com o Angular CLI ##

1. Dentro da pasta da aplicação, inserir um dos seguintes comandos:
```
  ng generate component nome  
  
  //ou
  ng g c nome
```


2. Instanciar o componente dentro de um *template* (*view*)
```
  <app-nome></app-nome> 
```
