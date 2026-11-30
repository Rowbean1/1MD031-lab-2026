<template>
  <div>
    <header id="websiteheader">
      <img src="/img/grill.jpg" alt="grill">
      <h1>Welcome to Meme Burgers Online</h1>
    </header>

    <main>
      <section id="burgersection">

        <h2>Select Burgers</h2>

        <p>This is where you choose what burger you want to order</p>

        <div class="wrapper">
          <Burger v-for="burger in burgers" v-bind:burger="burger" v-bind:key="burger.name" />
        </div>
      </section>

      <section id="ordersection">
        <h2>Customer Information</h2>
        <p>This is where you provide all your sensitive information.</p>

        <p>
          <label for="fullname">Your name</label><br>
          <input type="text" id="fullname" name="fullname" required="required" placeholder="First and Last name">
        </p>
        <p>
          <label for="email">Email address</label><br>
          <input type="email" id="email" name="email" required="required" placeholder="Email address">
        </p>
        <p>
          <label for="street">Street</label><br>
          <input type="text" id="street" name="street" required="required" placeholder="Street">
        </p>
        <p>
          <label for="housenumber">House number</label><br>
          <input type="number" id="housenumber" name="housenumber" required="required" placeholder="House number">
        </p>
        <p>
          <label for="payment">Payment method</label><br>
          <select id="payment" name="payment">
            <option>Card</option>
            <option>Cash (via letter)</option>
            <option>Bitcoin</option>
            <option selected>Dogecoin</option>
            <option>Trumpcoin</option>
          </select>
        </p>
        <p>Gender</p>
        <div>
          <input type="radio" id="male" name="gender" value="male">
          <label for="male">Male</label>
        </div>
        <div>
          <input type="radio" id="female" name="gender" value="female">
          <label for="female">Female</label>
        </div>
        <div>
          <input type="radio" id="unspecified" name="gender" value="unspecified" checked>
          <label for="unspecified">Do not want to answer</label>
        </div>
      </section>
      <button type="button">
        <img src="/img/Orderbutton.jpg" alt="Order button">
        Confirm order
      </button>
    </main>

    <hr>
    <footer>
      footer text
    </footer>

    <div id="map" v-on:click="addOrder">
      click here
    </div>
  </div>

</template>


<script>
import Burger from '../components/OneBurger.vue'
import io from 'socket.io-client'

const socket = io("localhost:3000");

function MenuItem(name, vegan, image, gluten, lactose, kCal) {
  this.name = name;
  this.vegan = vegan;
  this.image = image;
  this.gluten = gluten;
  this.lactose = lactose;
  this.kCal = kCal;
}

const burgers = [
  new MenuItem("McPickle Pounder", true, "/img/McPicklePounder.jpg", false, false, 5800),
  new MenuItem("Saturn Burger", true, "/img/SaturnBurger.jpg", true, false, 580000),
  new MenuItem("Tomatonator", true, "/img/Tomatonator.jpg", false, false, 67)
];

console.log(burgers);


export default {
  name: 'HomeView',
  components: {
    Burger
  },
  data: function () {
    return {
      burgers: burgers
    }
  },
  methods: {
    getOrderNumber: function () {
      return Math.floor(Math.random() * 100000);
    },
    addOrder: function (event) {
      var offset = {
        x: event.currentTarget.getBoundingClientRect().left,
        y: event.currentTarget.getBoundingClientRect().top
      };
      socket.emit("addOrder", {
        orderId: this.getOrderNumber(),
        details: {
          x: event.clientX - 10 - offset.x,
          y: event.clientY - 10 - offset.y
        },
        orderItems: ["Beans", "Curry"]
      }
      );
    }
  }
}
</script>



<style>

#websiteheader {
  margin: 0 40px;
  height: 250px;
  overflow: hidden;
  position: relative;
}

#websiteheader img {
  opacity: 0.75;
  width: 100%;
  height: auto;
}

#websiteheader h1 {
  position: absolute;
  padding: 10px;
  top: 30%;
  left: 10%;
}


body {
  font-size: 20pt;
  font-family: 'Georgia', serif;
}



#burgersection {

  background-color: black;
  color: white;
  border: 4px dashed white;
}

#ordersection {
  border: 4px dashed black;
}


button:hover {
  background-color: green;
  cursor: pointer;
}

section {
  margin: 40px;
  padding: 20px;
}

button {
  margin-top: 30px;
}

button img {
  width: 60px;
}


.wrapper {
  display: grid;
  grid-template-columns: 30% 30% 30%;
  grid-gap: 10px;
}


#map {
  width: 300px;
  height: 300px;
  background-color: red;
}
</style>

