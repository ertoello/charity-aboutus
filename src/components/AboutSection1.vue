<template>
  <section class="section fade-in">
    <div class="container">
      <h2>About ISA Charity</h2>
      <p>
        This is a placeholder text for the About Us section. Replace it with content from the original website.
      </p>
    </div>
  </section>
</template>

<script>
import { gsap } from "gsap";

export default {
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
