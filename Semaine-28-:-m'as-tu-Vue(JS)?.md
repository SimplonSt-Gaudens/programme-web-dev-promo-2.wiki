# Semaine 27

## Objectifs
* Découvrir Vuejs (et quelque librairie)
* Utiliser vuejs pour créer un interface front à partire d'une api


## Lundi
### Exercice
[- Liens du brief sur simplonline](https://simplonline.co/explore/briefs/hMCBtyQWSbupwt6uZ)

[- Liens du repo github](https://github.com/SimplonSt-Gaudens/papaly-never-die)

![My Glasses! I can't see without my glasses](https://media.giphy.com/media/qymIjJYQn2EJq/giphy.gif)

#### Bonus
* Réalisez une extension firefox pour ajouter certaines pages visitées à la liste en un clic. #mdnestvotreami
* Mettez en place une API pour pouvoir ajouter des liens ou en récupérer, en spécifiant éventuellement une date ou une catégorie (regardez l'API Pocket pour info).

### VueJS
____
Piqûre de rappel : [Framework](https://fr.wikipedia.org/wiki/Framework), [Framework Front JS](https://en.wikipedia.org/wiki/JavaScript_framework)

#### Vuejs Kezaco ?
___
> Vue (prononcé */vjuː/*, comme le terme anglais view) est un framework évolutif pour construire des interfaces utilisateur. À la différence des autres frameworks monolithiques, Vue a été conçu et pensé pour pouvoir être adopté de manière incrémentale. Le cœur de la bibliothèque est concentré uniquement sur la partie vue, et il est vraiment simple de l’intégrer avec d’autres bibliothèques ou projets existants. D’un autre côté, Vue est tout à fait capable de faire tourner des applications web monopages quand il est couplé avec [**des outils modernes**](https://fr.vuejs.org/v2/guide/single-file-components.html) et [**des bibliothèques complémentaires**](https://github.com/vuejs/awesome-vue#components--libraries).
> Si vous souhaitez en savoir plus à propos de Vue avant d’entrer dans le détail, nous avons crée une vidéo pour présenter ses principes fondamentaux avec un projet exemple.
> Si vous êtes un développeur frontend confirmé et que vous souhaitez comparer Vue avec les autres bibliothèques / frameworks, jetez un œil à la [**Comparaison avec les autres frameworks**](https://fr.vuejs.org/v2/guide/comparison.html).
(*source: [vuejs.org](fr.vuejs.org)*)

#### Pour commencer

**L'installation de Vue-CLI**
Un peu comme `create-react-app`, vuejs possède aussi sont cli.
```bash
  sudo npm install -g @vue/cli
```
où
```bash 
  sudo yarn global add @vue/cli
```

**Créer sont premier projet**

```bash
vue create [project-name]
```
![vue-cli](https://cli.vuejs.org/cli-select-features.png)

#### ou 

```bash
vue ui
```
![vue-cli ui](https://cli.vuejs.org/ui-new-project.png)

Et pour lancer le serveur de Dev
```bash
npm run serve
```
ou depuis `ui` de vue.

**Structure de dossier**
```
Project/
  ├── public/
  │    ├──index.html
  │    └──favicon.ico
  ├── src/
  │    ├── App.vue
  │    ├── assets/
  │    │   └── logo.png
  │    ├── components/
  │    │   └──HelloWorld.vue
  │    ├── views/
  │    │    ├── Home.vue
  │    │    └── About.vue
  |    ├── router.js
  │    └── main.js
  ├── package.json
  ├── babel.config.js
  ├── postcss.config.js
  └── README.MD
```

#### Components vs Views
> note : Cela s'applique seulement si vous avez vue-routeur est installé.

**Les `views`** :

Elles vont servir la plupart du temps pour le routing, elle va aussi rendre les composant qu'on a besoin dans cette `view`.

**Les `components`** :
Ce sont des bouts de notre application qui pourra être appelé dans n'importe quelle `view`. Elles sont très peu, voir pas du tout utilisée pour le routing.

#### Les différents type de rendue :

**Le rendu déclaratif**:
Le rendu déclaratif permet de rendre directement une donnée.

**exemple**:
```html
<template>
  {{ message }}
</template>

<script>
  export default {
    data(){
      return {
        message: 'Bonjour Monde !'
      }
    }
  }
</script>
```

**le rendu conditionel**
Il y a deux types de rendu conditionnel :
- le `v-if` qui va rendre le composant si la condition est vraie
- et le `v-show` qui lui va rendre le composant mais ne l'affichera que si la condition est vraie

**exemple**:
```html
<template>
  <p v-if="seen">Maintenant vous me voyez</p>
</template>

<script>
  export default{
    data(){
      return{
        seen: true
      }
    }
  }  
</script>
```

**Le rendu Itératif**
Le rendu itératif `v-for` est va rendre autant de fois l'élément qu'il y a de valeurs dans un tableau.

**exemple**:
```html
<template>
  <ul>
    <li v-for="item in items">{{ item.text }}</li>
  </ul>
</template>

<script>
  export default {
    data(){
      return{
        items: [
          {
            text: "lorem  ipsum."
          },
          {
            text: "lorem  ipsum."
          }
        ]
      }
    }
  }
</script>
```
#### Events, Methods, Computed, Model
**Les Methods**
Les methods sont des functions qui vont vous permettre de créer des actions que l'application pourra effectuer pour modifier (mutation), ajouter (setters), récupérer (getters) etc... la donnée.

**Les Events**
Les events sont les actions que va effectuer votre utilisateur sur votre application web. Vous pouvez déclarer votre event grâce à `v-on` sur votre l'élément.

**exemple**
```html
<template>
  <button v-on:click="sayHello"></button>
</template>

<script>
  export default{
    methods: {
      sayHello: function(){
        alert('Bonjour Monde !')
      }
    }
  }
</script>
```
> Ils existent des raccourcis pour certain de ces events.

**Les propriétées Computed**
Les propriétés computed (calculées), vont servir à effectuer des opérations complexe ou simple afin d'éviter de les faire dans le template pour ne pas impacter sur les performances de votre application.

**exemple**
```html
<!-- Ce qui ne faut pas faire -->
<template>
  {{ firstName + " " + lastName }}
  {{ message.split('').reverse().join('') }}
</template>

<script>
  export default {
    data(){
      return {
        firtsName: "Michel",
        lastName: "Druckèr",
        message: "Bonjour Monde !"
      }
    }
  }
</script>
```

```html
<!-- Ce qu'il faut faire -->
<template>
  <section>
    {{ fullName }}
    {{ reversedMessage }}
  </section>
</template>

<script>
  export default {
    data(){
      return {
        firtsName: "Michel",
        lastName: "Druckèr",
        message: "Bonjour Monde !"
      }
    },
    computed: {
      fullName: function(){
        return this.firtsName + " " + this.lastName
      },
      reversedMessage(){
        return this.message.split('').reverse().join('')
      }
    }
  }
</script>
```
**Model**
Les models se déclare avec `v-model`, ce qui va permettre de lier un élément à une donnée. Si la donnée elle change l'élément avec qui elle est lié changera aussi.

```html
<template>
  <section>
    <p>{{ message }}<p>
    <input type="text" v-model="message"/>
  </section>  
</template>

<script>
  export default{
    data(){
      return{
        message: "Je suis un message"
      }
    }
  }
</script>
```

> Vous pouvez retrouvez une version [Live](http://simplon-vue-tuto.surge.sh/) de tout les exemples. 


## Mardi
### Kata 
Hello world
## Mercredi
### Révisions

## Jeudi 
### Randori

## Vendredi

## Liens Utiles

[**Le recueil de tout bon utilisateur de vuejs**](https://github.com/vuejs/awesome-vue)

Tools:
- [vue-devtools](https://github.com/vuejs/vue-devtools)
- [vue-cli](https://github.com/vuejs/vue-cli)
- [vetur](https://github.com/vuejs/vetur)
- [Eslint vue](https://github.com/vuejs/eslint-plugin-vue)
- [Les Logo & emojie](https://github.com/vuejs/art)
- [vuetoolbox](http://www.vuetoolbox.com/)

Les documentations :
- [vuejs](https://vuejs.org/v2/guide/index.html)
- [vue-router](https://router.vuejs.org/)

Design :
- [vuetifyjs](https://vuetifyjs.com/en/)
- [Quasar Framework](https://quasar-framework.org/)
- [Element.io](https://element.eleme.io/)
- [Bootstrap Vue](https://bootstrap-vue.js.org/)
- [semantic-ui-vue](https://semantic-ui-vue.github.io/#/)

Quelque liens pour des cours/articles :
- [Conf Evan You](https://www.youtube.com/watch?v=TRJMT9yjONQ)
- [Vue.js fundamentals (free)](https://vueschool.io/courses/vuejs-fundamentals)
- [Vuex for everyone (free)](https://vueschool.io/courses/vuex-for-everyone)
- [5 tools for faster vue](https://blog.bitsrc.io/5-tools-for-faster-vue-js-app-development-ad7eda1ee6a8)
- [PWA Vuejs](https://medium.com/@alekseyazarov/from-a-simple-spa-to-a-multi-functional-pwa-939c29f24235)
- [Build VueJs SPA with laravel part 1](https://laravel-news.com/using-vue-router-laravel)
- [Learn Vue 2: Step by Step (34 lessons free)](https://laracasts.com/series/learn-vue-2-step-by-step)
- [Deploy Subfolder to Github Page](https://gist.github.com/cobyism/4730490)

Pour aller plus loin :
- [vuex](https://vuex.vuejs.org/)
- [nuxt pour le Server Side Rendering](https://nuxtjs.org/)
- [Vue Native](https://vue-native.io/)
- [Weex Hackernoon (article)](https://hackernoon.com/how-to-create-a-weex-vue2-project-6b94981bee4e)
- [vuefire](https://github.com/vuejs/vuefire)
- [vue-touch](https://github.com/vuejs/vue-touch)
- [vuepress](https://github.com/vuejs/vuepress)
- [vueUI](https://github.com/vuejs/ui)

Quelques projets made with Vuejs:
- [Laravel Nova](https://nova.laravel.com/?ref=madewithvuejs.com)
- [Hackernews](https://github.com/vuejs/vue-hackernews-2.0) - [Live Demo](https://vue-hn.now.sh/top)
- [VueP5 - Exemple](https://kinrany.github.io/vue-p5-example/) - [vueP5](https://github.com/Kinrany/vue-p5)
- [Made With Vue](https://madewithvuejs.com/)
- [CodePilots](https://get.codepilot.ai/?ref=madewithvuejs.com)
- [Kalendar](http://kalendar.altinselimi.com/?ref=madewithvuejs.com)
- [MDB](https://mdbootstrap.com/vue/?utm_ref_id=39872&ref=madewithvuejs.com)