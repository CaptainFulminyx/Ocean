<script setup>
  import Ocean from "./Ocean.vue"
</script>

<template>
  <div class="home">
    <div class="hero">
      <!-- Top wave -->
      <svg class="wave wave-top" viewBox="0 0 1440 320" xmlns="http://www.w3.org/2000/svg">
        <path
          fill="#aaf"
          fill-opacity="0.5"
          d="M0,128L48,144C96,160,192,192,288,197.3C384,203,480,181,576,160C672,139,768,117,864,138.7C960,160,1056,224,1152,229.3C1248,235,1344,181,1392,154.7L1440,128L1440,0L1392,0C1344,0,1248,0,1152,0C1056,0,960,0,864,0C768,0,672,0,576,0C480,0,384,0,288,0C192,0,96,0,48,0L0,0Z"
          />
      </svg>
      <svg class="wave wave-top" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1440 320">
        <path
          fill="#6c76b2"
          fill-opacity="1"
          d="M0,224L30,208C60,192,120,160,180,133.3C240,107,300,85,360,101.3C420,117,480,171,540,186.7C600,203,660,181,720,154.7C780,128,840,96,900,106.7C960,117,1020,171,1080,186.7C1140,203,1200,181,1260,181.3C1320,181,1380,203,1410,213.3L1440,224L1440,0L0,0Z"
          />
      </svg>

      <div class="logo-section">
        <img src="/logo.png" alt="Logo" />
      <span>CEAN</span>
    </div>

    <div class="footer">
      <span>Explore the blues!</span>
    </div>

    <!-- Bottom wave -->
    <svg class="wave wave-bottom" viewBox="0 0 1440 320" xmlns="http://www.w3.org/2000/svg">
      <path
        fill="#aaf"
        fill-opacity="0.5"
        d="M0,128L48,144C96,160,192,192,288,197.3C384,203,480,181,576,160C672,139,768,117,864,138.7C960,160,1056,224,1152,229.3C1248,235,1344,181,1392,154.7L1440,128L1440,0L1392,0C1344,0,1248,0,1152,0C1056,0,960,0,864,0C768,0,672,0,576,0C480,0,384,0,288,0C192,0,96,0,48,0L0,0Z"
        />
    </svg>
    <svg class="wave wave-bottom" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1440 320">
      <path
        fill="#6c76b2"
        fill-opacity="1"
        d="M0,224L30,208C60,192,120,160,180,133.3C240,107,300,85,360,101.3C420,117,480,171,540,186.7C600,203,660,181,720,154.7C780,128,840,96,900,106.7C960,117,1020,171,1080,186.7C1140,203,1200,181,1260,181.3C1320,181,1380,203,1410,213.3L1440,224L1440,0L0,0Z"
        />
    </svg>
  </div>

  <div class="body">
    <h1>The OCEAN</h1>

    <p>
      Discover the wonders of the ocean, from vibrant marine life to mysterious deep-sea realms. Learn how currents, tides, and ecosystems shape this vast world, and find out ways we can protect and preserve it for generations to come.
    </p>

    <div>
      <a href="#oceanx">
        <h1>Explore </h1> <svg xmlns="http://www.w3.org/2000/svg" width="50" height="50" viewBox="0 0 24 24"><path fill="none" stroke="#fff" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14m-6 6l6-6m-6-6l6 6" /></svg>
      </a>
    </div>


    <router-link to="/about" custom v-slot=" { navigate }">
      <div @click="navigate">
        <h1>Why OCEAN </h1> <svg xmlns="http://www.w3.org/2000/svg" width="50" height="50" viewBox="0 0 24 24"><path fill="none" stroke="#6c76b2" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14m-6 6l6-6m-6-6l6 6" /></svg>
      </div>
    </router-link>

  </div>

  <Ocean />
</div>
</template>

<style scoped>
.home {
width: 100vw;
min-height: 100vh;
background: linear-gradient(#6c76b2,#6c76b2,#6c76b2, #aaf);
display: flex;
flex-direction: column;
align-items: center;
padding: 10px;
scroll-behavior: smooth;
}

.hero {
position: relative;
width: 100vw;
height: 38vh;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
overflow: hidden;
background: #fff;
}

.logo-section {
height: 50%;
width: 100%;
display: flex;
align-items: center;
justify-content: center;
}

.logo-section img {
width: 100px;
height: 100px;
border: 14px solid #6c76b2;
border-radius: 50%;
}

.logo-section span {
font-size: 95px;
font-family: "Kenia", sans-serif;
color: #6c76b2;
letter-spacing: 2px;
margin-top: 20px;
}

.footer span {
font-size: 20px;
color: #6c76b2;
font-family: "Poppins", sans-serif;

}


.wave {
position: absolute;
left: 0;
width: 100%;
height: auto;
}


.wave-top {
top: 0;
}


.wave-bottom {
bottom: 0;
transform: rotate(180deg);
}

.body {
width: 90%;
height: auto;
background: #fff;
border-radius: 10px;
padding: 10px;
position: relative;

box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
transition: transform 0.3s ease, box-shadow 0.3s ease;
h1 {
font-family: 'Kenia', sans-serif;
letter-spacing: 2px;
color: #444c7e;
}

p {
font-family: "Poppins", sans-serif;
margin-top: 10px;
line-height: 1.6;
color: #444c7e;
}

div:first-of-type {

width: 100%;
height: 70px;
display: flex;
align-items: center;
justify-content: space-evenly;
margin-top: 10px;
border-radius: 10px;
background: #6c76b2;

h1 {
color: #fff;
}
}

div:last-of-type {
background: #fff;
border: 5px solid #6c76b2;
width: 100%;
height: 70px;
display: flex;
align-items: center;
justify-content: space-evenly;
margin-top: 10px;
border-radius: 10px;

h1 {
color: #6c76b2;
}
}
}

.body:hover {
transform: translateY(-5px);
box-shadow: 0 12px 30px rgba(0, 0, 0, 0.25);
}

a[href="#oceanx"] {
text-decoration: none;
background: transparent;
position: relative;
-webkit-tap-highlight-color: transparent;

outline: none;

color: inherit;

width: 100%;
height: 100%;
display: flex;
align-items: center;
justify-content: space-evenly;
}

@media only screen and (min-width: 1200px) {}
</style>