<template>


  <div class="burgerclass">
    <h3>{{ burger.name }} </h3>
    <img v-bind:src="burger.image" v-bind:alt="burger.name">

    <ul>
      <li><span class="productinfo">Vegan</span></li>
      <li>Contains traces of<span class="productinfo"> pickles</span></li>
      <li><span class="productinfo"> {{ burger.kCal }} kCal</span></li>
    </ul>
    <button v-on:click="addBurger">add burger</button>
    <p> {{ amountOrdered }}</p>
    <button v-on:click="removeBurger">remove burger</button>
  </div>
</template>

<script>

export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },

  data: function () {
    return {
      amountOrdered: 0,
    }
  },

  methods: {

    addBurger: function () {
      this.amountOrdered = this.amountOrdered + 1;
      this.$emit("orderedBurger", { name: this.burger.name, amount: this.amountOrdered });
    },

    removeBurger: function () {
      if (this.amountOrdered > 0) {
        this.amountOrdered = this.amountOrdered - 1;
        this.$emit("orderedBurger", { name: this.burger.name, amount: this.amountOrdered }); 
      }
    }
  }
}
</script>


<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
.burgerclass {
  margin: 15px;
  padding: 10px;
}

.burgerclass img {
  width: 300px;
}

.productinfo {
  font-weight: bold;
}
</style>
