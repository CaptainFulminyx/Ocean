<template>
  <section class="about">
    <div class="header">
      <h1>About OCEAN</h1>
      <p>
        Discover why the OCEAN project was created — to celebrate, protect, and understand the heartbeat of our blue planet.
      </p>
    </div>
    <div class="about-body">
      <div class="section-card">
        <h2>Our Mission</h2>
        <p>
          We aim to inspire people to appreciate the ocean’s beauty and importance — from the gentle tides to the deep unknowns — while encouraging sustainable actions that protect marine life and ecosystems.
        </p>
      </div>

      <div class="section-card">
        <h2>Why OCEAN?</h2>
        <p>
          The ocean connects all life on Earth. It regulates our climate, provides oxygen, and shelters countless species. OCEAN was built to share that story and remind everyone that protecting it is protecting ourselves.
        </p>
      </div>

      <div class="section-card">
        <h2>Our Vision</h2>
        <p>
          A world where every individual understands their role in ocean conservation — where curiosity turns into care, and awareness into action.
        </p>
      </div>
    </div>

    <div class="footer-cta">
      <h3>Be part of the wave!</h3>
      <router-link to="/" custom v-slot=" { navigate }">
        <button @click="navigate">Join Us</button>
      </router-link>
    </div>

  </section>
</template><script setup>
  // Simple emits to integrate with your router system.
</script>
<style scoped>
  .about {
    width: 100vw;
    min-height: 100vh;
    background: linear-gradient(#6c76b2, #6c76b2, #aaf);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    padding: 30px 15px 60px;
    font-family: "Poppins", sans-serif;
    color: #fff;
  }

  .header {
    text-align: center;
    margin-top: 40px;
    max-width: 800px;
  }

  .header h1 {
    font-family: "Kenia", sans-serif;
    font-size: 70px;
    letter-spacing: 3px;
    color: #fff;
    margin-bottom: 10px;
  }

  .header p {
    font-size: 1.1rem;
    color: #f1f1f1;
  }

  .about-body {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 25px;
    width: 90%;
    max-width: 900px;
    margin-top: 40px;
  }

  .section-card {
    background: #fff;
    color: #444c7e;
    border-radius: 12px;
    padding: 20px;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
    transition: transform 0.3s ease, box-shadow 0.3s ease;
  }

  .section-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 12px 30px rgba(0, 0, 0, 0.25);
  }

  .section-card h2 {
    font-family: "Kenia", sans-serif;
    font-size: 2rem;
    color: #6c76b2;
    margin-bottom: 10px;
  }

  .section-card p {
    font-family: "Poppins", sans-serif;
    line-height: 1.6;
  }

  .footer-cta {
    margin-top: 50px;
    text-align: center;
  }

  .footer-cta h3 {
    font-family: "Kenia", sans-serif;
    font-size: 2rem;
    margin-bottom: 15px;
  }

  .footer-cta button {
    background: #fff;
    color: #6c76b2;
    border: none;
    padding: 10px 20px;
    font-size: 1rem;
    font-weight: bold;
    border-radius: 10px;
    cursor: pointer;
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.2);
    transition: background 0.3s, color 0.3s;
  }

  .footer-cta button:hover {
    background: #6c76b2;
    color: #fff;
  }

  @media (max-width: 768px) {
    .header h1 {
      font-size: 50px;
    }
    .section-card h2 {
      font-size: 1.6rem;
    }
    .footer-cta h3 {
      font-size: 1.6rem;
    }
  }
</style>