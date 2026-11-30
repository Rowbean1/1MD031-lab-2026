<template>


<div class="burgerclass">
                    <h3>{{ burger.name  }} </h3>
                    <img v-bind:src="burger.image" v-bind:alt="burger.name">

                    <ul>
                        <li><span class="productinfo">Vegan</span></li>
                        <li>Contains traces of<span class="productinfo"> pickles</span></li>
                        <li><span class="productinfo"> {{ burger.kCal }} kCal</span></li>
                    </ul>
                </div>



</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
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
