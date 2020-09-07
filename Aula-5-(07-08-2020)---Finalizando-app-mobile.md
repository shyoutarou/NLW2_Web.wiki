<details>
 <summary>Videos Youtube</summary>

Trilha OmniStack
- [Trilha OmniStack Aula 1](https://www.youtube.com/watch?v=AC7fGkJRYNw)
- [Trilha OmniStack Aula 2](https://www.youtube.com/watch?v=TjUO72eAtog)
- [Trilha OmniStack Aula 3](https://www.youtube.com/watch?v=ytVJxv0OPEA)

</details>

<details>
 <summary>Wikis</summary>

- [Aula 1](https://github.com/shyoutarou/NLW2_Web/wiki/Aula-1-(03-08-2020):-Proffy-Web)
- [Aula 2](https://github.com/shyoutarou/NLW2_Web/wiki/Aula-2-(04-08-2020):-Proffy-Server)
- [Aula 3](https://github.com/shyoutarou/NLW2_Web/wiki/Aula-3-(05-08-2020):-Front-e-Back-End-Web)

</details>

<details>
 <summary>GitHub Pages</summary>

- [Web](https://shyoutarou.github.io/NLW2_Web/)
- [Mobile](https://shyoutarou.github.io/NLW2_Mobile/)

</details>

## CONECTANDO MOBILE

### Conectando com a API

Precisamos instalar novamente a biblioteca que facilita o consumo de API externas pela aplicação:
yarn add axios

<h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/addaxios.png" />
    
</h1>

Como no projeto Web, crie uma pasta services e dentro dela o arquivo api.ts.

<h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/apits.png" />
    
</h1>


O IP que utilizamos é o disponibilizado pelo Metro Bundler abaixo que permite testarmos a aplicação. Lembre-se que sempre que trocar de máquina, deve-se atualizar este número para testar na máquina atual.
```bash
192.168.0.101:3333
```
<h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/lanmaq.png" />
    
</h1>

### Total de conexões

Isso é necessário pois o localhost pode não ser acessível na rede, então é necessário utilizar o IP. Em um terminal paralelo, navegue até a pasta do servidor e inicie-o com o comando yarn start. Depois teste com o Insomnia a conexão:
 <h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/Insomnia.png" />
    
</h1>

A chamada da API na aplicação mobile é idêntica a da web.
 <h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/chamadaAPI.png" />
    
</h1>
 <h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/conexoes.png" />
    
</h1>

### Lista de professores

Já nos componentes de filtro da página TeacherList, uma diferença é que invés de Onchange está se usando OnchangeText, mas isso porque, por razões de tempo, não foi implementado a caixa de seleção (ficando como um dos Desafios mais adiante).
 <h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/setsuject.png" />
    
</h1>


Para testar o botão de filtro é possível fazer a mesma estratégia de emitir um console.log no método relacionado:
 <h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/handlefilter.png" />
    
</h1>
 <h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/filersubmit.png" />
    
</h1>


Única coisa a se lembrar é de trocar o aparelho que estiver se testando, se for emulador ou aparelho físico.
 <h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/aparelho.png" />
    
</h1>
 

Feito isso o método é idêntico ao do projeto web:
 <h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/projetoweb.png" />
    
</h1> 

 <h1 align="center">
    <img alt="Image" width="300" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/proffyaba.png" />
    
</h1> 

## Contato via Whatsapp

No botão do WhatsApp vamos aplicar uma técnica conhecida como “Deep Linking” onde uma aplicação abre outra aplicação. Grande parte de aplicação mobile tem um endereço URL em que é possível acessar pelo módulo do React Native Linking:

```bash
import { View, Image, Text, Linking, AsyncStorage } from 'react-native'; 
```
 <h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/imports.png" />
    
</h1> 

## Adicionando e removendo favoritos

Para armazenamento interno no mobile precisamos instalar um DB pelo:
```bash
expo install @react-native-community/async-storage
```
 <h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/async-storage.png" />
    
</h1> 

Temos que criar a propriedade no componente TeacherItem para sabermos quando foi favoritado e fazer as mudanças necessárias no Layout.

 <h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/TeacherItem.png" />
    
</h1> 

 <h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/TeacherItem2.png" />
    
</h1> 


O favoriteArray.push adiciona o item no Array de favorito, o splice remove o conteúdo da lista. No botão dos favoritos há apenas um condicional trocando a imagem do botão favorito:

 <h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/favoriteArray.png" />
    
</h1> 

### Listando favoritos

Na página TeacherList precisamos de uma variável constante de estado, para acompanhar as mudança no controle salvando a id do professor.

```bash
const [favorites, setFavorites] = useState<number[]>([]);
```
 <h1 align="center">
    <img alt="Image" src="https://raw.githubusercontent.com/shyoutarou/NLW2_Mobile/master/.github/TeacherList.png" />
    
</h1> 

- [Voltar a Aula 4](https://github.com/shyoutarou/NLW2_Web/wiki/Aula-4-(06-08-2020)---Estruturando-app-mobile)
- [Voltar a Wiki Home](https://github.com/shyoutarou/NLW2_Web/wiki)
    
 



    
