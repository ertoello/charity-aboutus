<template>
  <AppHeader />
  <AboutUs />
  <AppFooter />
</template>

<script>
import AppHeader from './components/AppHeader.vue'
import AppFooter from './components/AppFooter.vue'
import AboutUs from './pages/AboutUs.vue'

export default {
  components: { AppHeader, AppFooter, AboutUs }
}
</script>
