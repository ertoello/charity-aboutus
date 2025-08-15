<template>
  <section class="hero">
    <div class="content">
      <div class="hero-inner">
        <img
          :src="currentImage"
          alt="Animal Logo"
          class="animal-logo"
          :class="{ fade: fading }"
        />
        <div class="text-right">
          <h1>Innovative Solutions for Animals</h1>
        </div>
      </div>

      <!-- Charity text & social icons di bawah hero-inner -->
      <div class="hero-bottom">
        <p class="subtitle">charity organization</p>
        <div class="social-icons">
          <i class="fab fa-youtube"></i>
          <i class="fab fa-instagram"></i>
          <i class="fab fa-facebook"></i>
          <i class="fab fa-patreon"></i>
          <i class="fas fa-paper-plane"></i>
        </div>
      </div>

      <!-- Ganti div scroll-arrow -->
  <div class="scroll-arrow">
    <i class="fas fa-chevron-down"></i>
  </div>

    </div>
  </section>
</template>

<script>
import catLogo from "@/assets/images/627fc81139e6f5dca2d02054_isa-logo-cat-clean.svg";
import dogLogo from "@/assets/images/627fc7fcdc0f8e9cbcc8ffed_isa-logo-dog-clean.svg";

export default {
  name: "HeroSection",
  data() {
    return {
      images: [catLogo, dogLogo],
      currentIndex: 0,
      fading: false
    };
  },
  computed: {
    currentImage() {
      return this.images[this.currentIndex];
    }
  },
  mounted() {
    setInterval(() => {
      this.fadeImage();
    }, 3000);
  },
  methods: {
    fadeImage() {
      this.fading = true;
      setTimeout(() => {
        this.currentIndex = (this.currentIndex + 1) % this.images.length;
        this.fading = false;
      }, 800);
    }
  }
};
</script>

<style scoped>
.hero {
  background-color: #fcf944;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
}

.content {
  text-align: center;
}

.hero-inner {
  display: flex;
  align-items: center;
  gap: 50px; /* jarak gambar & teks */
}

.animal-logo {
  width: 25vw;   /* gambar lebih proporsional */
  max-width: 220px; /* tidak terlalu besar */
  transition: transform 0.8s ease, opacity 0.8s ease;
  opacity: 1;
}

.animal-logo.fade {
  transform: translateY(50px);
  opacity: 0;
}

.text-right {
  max-width: 400px; /* batasi panjang teks */
  text-align: left;
}

.text-right h1 {
  font-size: 3rem; /* huruf besar */
  font-weight: bold;
  line-height: 1.2;
}

/* Hero bottom: charity text & social icons */
.hero-bottom {
  margin-top: 30px;
  text-align: center;
}

.hero-bottom .subtitle {
  font-size: 1.5rem;
  margin-bottom: 20px;
}

.hero-bottom .social-icons i {
  font-size: 3rem; /* extra large */
  margin: 0 15px;
  cursor: pointer;
}

/* animasi panah bawah lebih besar */
.scroll-arrow {
  font-size: 3rem; /* ukuran besar */
  margin-top: 40px;
  animation: bounce 1.5s infinite;
  opacity: 0.8;
  text-align: center;
}

/* animasi bounce */
@keyframes bounce {
  0%, 100% { transform: translateY(0); opacity: 0.8; }
  50% { transform: translateY(20px); opacity: 1; }
}
</style>
