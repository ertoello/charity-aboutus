<template>
  <section class="section fade-in">
    <div class="container">
      <h2>Section 2</h2>
      <p>Isi konten section 2 di sini.</p>
    </div>
  </section>
</template>

<script>
import { gsap } from "gsap";

export default {
  name: "AboutSection2",
  mounted() {
    gsap.from(".fade-in", { opacity: 0, duration: 1, y: 50 });
  }
}
</script>

<style scoped>
.section {
  padding: 100px 0;
  text-align: center;
}
</style>
