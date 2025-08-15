<template>
  <main>
    <AboutSection1 />
    <AboutSection2 />
    <!-- Tambahkan Section lain sesuai kebutuhan -->
  </main>
</template>

<script>
import AboutSection1 from '../components/AboutSection1.vue'
import AboutSection2 from '../components/AboutSection2.vue'

export default {
  components: { AboutSection1, AboutSection2 }
}
</script>

<style scoped>
main {
  background: #f0f0f0;
}
</style>
