## What is Funda?
Funda is a Dutch organization based in Amsterdam which presents Dutch real estate on the Internet. The official funda platform is funda.nl. At about 43 million visits per month, funda.nl is, in itself, the most visited house website in the Netherlands. You can find the full Dutch housing offer provided by brokers on the website. Funda exhibits commercial real estate at fundainbusiness.nl. Originally, the site showed only offers from members of the Nederlandse Vereniging van Makelaars (NVM) trade association, but since September 2007 the offer of other brokers has also been shown on the site.

## Repo
The repo that we got from Funda is `https://github.com/larsdouweschuitema/workshop-frontend-minor`

### Installation
Clone the repository and change the directory

```$ git clone https://github.com/larsdouweschuitema/workshop-frontend-minor.git && cd workshop-frontend-minor```

#### Install dependencies using yarn

```$ yarn install```

#### Run client and server concurrent in development mode

```$ yarn run dev```

#### Run client in development mode

```$ yarn run client```

#### Run server in development mode

```$ yarn run server```

#### Create production build

```$ yarn build```

## Workshop
### Problems
When we first started the workshop, each team were assigned a task. Mine was making the filter functions work. Problem was, that no one in my team had ever worked with the tech stack of Funda. Besides that, they also used Vue, which we neither knew aswell. But eventually we assigned certain task to team members to figure things out. 4 people were assigned to research Vue, and how the logic works. Well that went terrible and we had to ask a few other classmates to explain it to us.

### Vue
The code we started with was pretty blank, and we didn't know how to figure things out. We eventually figured the lifecycle of Vue and things started to work.
```vue
<template>
  <form class="house-value-form">
    <p>
      <label for="zip-code">Zip code</label>
      <input id="zip-code" v-model="formData.zipCode" placeholder="1234 AB" />
    </p>

    <p>
      <label for="house-no">House no.</label>
      <input id="house-no" v-model="formData.houseNo" placeholder="99" />
    </p>
    

    <button @click.prevent="onSubmit">Continue</button> 
  </form>
</template>

<script>
export default {
  data() {
    return {
      formData: {
        zipCode: '',
        houseNo: ''
      }
    }
  },
  methods: {
    onSubmit() {
      alert(this.formData.zipCode)
    }
  }
}
</script>

<style lang="scss" scoped>
  .house-value-form {
    display: flex;
    flex-direction: column;
    width: 100%;
  }
  input {
    margin-bottom: 1rem;
    width: 100%;
  }
</style>
```