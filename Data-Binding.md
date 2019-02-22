# Data Binding #

## 1. Comunicação da classe com o template ##

  ## String Interpolation ##

  Utilizado para exibir uma propriedade do componente

  ```
  //template
  {{ nomePropriedade }}
  ```

  ## Property Bind ##

  Utilizado para atribuir uma propriedade do componente como valor para uma propriedade de um elemento no template

  ```
  //template
  <img [src]="wallpaper">

  //.ts
  wallpaper: string = "/assets/wallpaper.png"
  ```


## 2. Comunicação do template com a classe ##

  ## Event Bind ##

  Utilizado para atribuir uma função a um evento de um elemento do template  
  
  ```
  //template
  <textarea class="form-control" rows="3" (input)="atualizaResposta($event)"></textarea>
  
  //.ts
  public atualizaResposta(resposta: Event): void{
    this.resposta = (<HTMLInputElement>resposta.target).value    
  }
  ```
  Obs: *$event* captura o estado do elemento html no DOM no momento que o evento é disparado
    
  ## Comunicação entre componentes ##
  
  ```
  //componente filho (.ts)
  import { Input } from '@angular/core';  
    
  @Input() public propFilho: number = 0
  
  
  //componente pai (.ts)
  public propPai: number = 0
  
  //template componente pai
  <app-nomecomp [propPai]="propFilho"></app-nomecomp>
  ```
  
  Obs: *@Input()* indica que o componente (filho) possui uma propriedade *'propFilho'* que aceita parâmetros externos que devem ser definidos no momento de sua instanciação
  