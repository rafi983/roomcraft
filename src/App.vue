<template>
  <div id="app">
    <main class="layout">
      <section class="hero" @keydown.left.prevent="previousSlide" @keydown.right.prevent="nextSlide" tabindex="0">
        <div class="hero-image">
          <picture>
            <source :srcset="currentSlide.desktopImage" media="(min-width: 900px)">
            <img :src="currentSlide.mobileImage" :alt="currentSlide.imageAlt">
          </picture>
        </div>

        <div class="hero-content">
          <header class="main-header" :class="{ open: isMobileMenuOpen }">
            <button
              class="menu-toggle"
              type="button"
              @click="toggleMobileMenu"
              :aria-expanded="String(isMobileMenuOpen)"
              aria-controls="primary-navigation"
              :aria-label="isMobileMenuOpen ? 'Close menu' : 'Open menu'"
            >
              <img :src="isMobileMenuOpen ? icons.close : icons.hamburger" alt="">
            </button>

            <img class="brand-logo" :src="assets.logo" alt="Room">

            <nav id="primary-navigation" class="main-nav" :class="{ open: isMobileMenuOpen }">
              <a href="#">home</a>
              <a href="#">shop</a>
              <a href="#">about</a>
              <a href="#">contact</a>
            </nav>
          </header>

          <div class="copy-block">
            <h1>{{ currentSlide.title }}</h1>
            <p>{{ currentSlide.description }}</p>
            <a class="shop-link" href="#">
              shop now
              <img :src="icons.arrow" alt="">
            </a>
          </div>

          <div class="slider-controls" aria-label="Hero slider controls">
            <button type="button" @click="previousSlide" aria-label="Show previous slide">
              <img :src="icons.left" alt="">
            </button>
            <button type="button" @click="nextSlide" aria-label="Show next slide">
              <img :src="icons.right" alt="">
            </button>
          </div>
        </div>
      </section>

      <section class="about">
        <img :src="assets.aboutDark" alt="Dark furniture arrangement">
        <div class="about-content">
          <h2>about our furniture</h2>
          <p>
            Our multifunctional collection blends design and function to suit your individual taste.
            Make each room unique, or pick a cohesive theme that best express your interests and what
            inspires you. Find the furniture pieces you need, from traditional to contemporary styles
            or anything in between. Product specialists are available to help you create your dream space.
          </p>
        </div>
        <img :src="assets.aboutLight" alt="Minimal chair near white wall">
      </section>
    </main>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      activeSlideIndex: 0,
      isMobileMenuOpen: false,
      slides: [
        {
          title: 'Discover innovative ways to decorate',
          description:
            'We provide unmatched quality, comfort, and style for property owners across the country. Our experts combine form and function in bringing your vision to life. Create a room in your own style with our collection and make your property a reflection of you and what you love.',
          mobileImage: require('../images/mobile-image-hero-1.jpg'),
          desktopImage: require('../images/desktop-image-hero-1.jpg'),
          imageAlt: 'Bright living room with modern furniture'
        },
        {
          title: 'We are available all across the globe',
          description:
            'With stores all over the world, it\'s easy for you to find furniture for your home or place of business. Locally, we\'re in most major cities throughout the country. Find the branch nearest you using our store locator. Any questions? Don\'t hesitate to contact us today.',
          mobileImage: require('../images/mobile-image-hero-2.jpg'),
          desktopImage: require('../images/desktop-image-hero-2.jpg'),
          imageAlt: 'Three modern chairs aligned in a stylish room'
        },
        {
          title: 'Manufactured with the best materials',
          description:
            'Our modern furniture store provide a high level of quality. Our company has invested in advanced technology to ensure that every product is made as perfect and as consistent as possible. With three decades of experience in this industry, we understand what customers want for their home and office.',
          mobileImage: require('../images/mobile-image-hero-3.jpg'),
          desktopImage: require('../images/desktop-image-hero-3.jpg'),
          imageAlt: 'Dark minimalist chair in an industrial interior'
        }
      ],
      icons: {
        left: require('../images/icon-angle-left.svg'),
        right: require('../images/icon-angle-right.svg'),
        arrow: require('../images/icon-arrow.svg'),
        hamburger: require('../images/icon-hamburger.svg'),
        close: require('../images/icon-close.svg')
      },
      assets: {
        logo: require('../images/logo.svg'),
        aboutDark: require('../images/image-about-dark.jpg'),
        aboutLight: require('../images/image-about-light.jpg')
      }
    }
  },
  computed: {
    currentSlide() {
      return this.slides[this.activeSlideIndex]
    }
  },
  methods: {
    nextSlide() {
      this.activeSlideIndex = (this.activeSlideIndex + 1) % this.slides.length
    },
    previousSlide() {
      this.activeSlideIndex = (this.activeSlideIndex - 1 + this.slides.length) % this.slides.length
    },
    toggleMobileMenu() {
      this.isMobileMenuOpen = !this.isMobileMenuOpen
    }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=League+Spartan:wght@500;600;700&display=swap');

:root {
  --white: hsl(0, 100%, 100%);
  --grey-500: hsl(0, 0%, 63%);
  --grey-800: hsl(0, 0%, 27%);
  --black: hsl(0, 0%, 0%);
}

* {
  box-sizing: border-box;
}

html,
body {
  margin: 0;
  font-family: 'League Spartan', sans-serif;
  background: var(--white);
  overflow-x: hidden;
}

#app {
  min-height: 100vh;
}

a {
  text-decoration: none;
}

.layout {
  width: 100%;
}

.hero {
  position: relative;
  display: grid;
  grid-template-columns: minmax(0, 58%) minmax(0, 42%);
  outline: none;
}

.hero-image picture,
.hero-image img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.hero-content {
  position: relative;
  padding: 4rem 5.5rem 5rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.main-header {
  position: absolute;
  top: 0;
  left: -138%;
  width: calc(100% + 138%);
  z-index: 10;
  display: flex;
  align-items: center;
  gap: 3.6rem;
  padding: 4rem 3rem;
}

.menu-toggle {
  display: none;
  border: 0;
  background: transparent;
  padding: 0;
  cursor: pointer;
}

.brand-logo {
  width: 62px;
  height: 14px;
}

.main-nav {
  display: flex;
  align-items: center;
  gap: 2rem;
}

.main-nav a {
  color: var(--white);
  font-weight: 600;
  font-size: 0.92rem;
  position: relative;
}

.main-nav a::after {
  content: '';
  position: absolute;
  left: 50%;
  bottom: -0.65rem;
  width: 0;
  height: 2px;
  transform: translateX(-50%);
  background: var(--white);
  transition: width 0.25s ease;
}

.main-nav a:hover::after {
  width: 50%;
}

.copy-block {
  margin-top: 7.5rem;
  max-width: 430px;
}

.copy-block h1 {
  margin: 0;
  color: var(--black);
  font-size: clamp(2rem, 3vw, 2.9rem);
  line-height: 1.02;
  letter-spacing: -0.04rem;
}

.copy-block p {
  margin: 1.6rem 0 1.8rem;
  color: var(--grey-500);
  font-size: 1rem;
  line-height: 1.48;
}

.shop-link {
  display: inline-flex;
  align-items: center;
  gap: 1.8rem;
  color: var(--black);
  font-size: 0.92rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.75rem;
  transition: opacity 0.2s ease;
}

.shop-link:hover {
  opacity: 0.55;
}

.slider-controls {
  position: absolute;
  left: 0;
  bottom: 0;
  display: flex;
  transform: none;
}

.slider-controls button {
  width: 80px;
  height: 80px;
  border: 0;
  background: var(--black);
  cursor: pointer;
  transition: background-color 0.25s ease;
}

.slider-controls button:hover {
  background: var(--grey-800);
}

.about {
  display: grid;
  grid-template-columns: minmax(0, 30%) minmax(0, 40%) minmax(0, 30%);
}

.about > img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.about-content {
  padding: 4.3rem 3rem;
}

.about-content h2 {
  margin: 0;
  color: var(--black);
  font-size: 0.95rem;
  letter-spacing: 0.34rem;
  text-transform: uppercase;
}

.about-content p {
  margin: 1rem 0 0;
  color: var(--grey-500);
  font-size: 1rem;
  line-height: 1.48;
}

@media (min-width: 901px) and (max-height: 680px) {
  .hero-content {
    padding: 2.5rem 3.25rem 6.5rem;
  }

  .main-header {
    padding: 2.2rem 2rem;
  }

  .copy-block {
    margin-top: 4rem;
    max-width: 440px;
  }

  .copy-block p {
    margin: 1.1rem 0 1.3rem;
  }
}

@media (max-width: 1100px) {
  .hero-content {
    padding: 4rem 3rem;
  }

  .main-header {
    left: -133%;
    width: calc(100% + 133%);
    padding: 2.6rem 2rem;
    gap: 2.2rem;
  }

  .copy-block {
    margin-top: 6rem;
  }

  .about-content {
    padding: 2.8rem 2.2rem;
  }
}

@media (min-width: 901px) and (max-width: 1100px) and (max-height: 680px) {
  .hero-content {
    padding: 1.8rem 2.1rem 6rem;
  }

  .main-header {
    padding: 1.8rem 1.5rem;
    gap: 1.8rem;
  }

  .copy-block {
    margin-top: 3rem;
    max-width: 350px;
  }

  .copy-block h1 {
    font-size: clamp(1.75rem, 2.3vw, 2.25rem);
  }

  .copy-block p {
    margin: 0.95rem 0 1rem;
    font-size: 0.92rem;
    line-height: 1.34;
  }

  .shop-link {
    letter-spacing: 0.5rem;
  }

  .slider-controls button {
    width: 64px;
    height: 64px;
  }
}

@media (max-width: 900px), (min-width: 901px) and (max-width: 1100px) and (orientation: portrait) {
  .hero {
    grid-template-columns: 1fr;
  }

  .hero-content {
    position: relative;
    padding: 1rem 2rem 4rem;
  }

  .main-header {
    position: fixed;
    top: 0;
    width: 100%;
    left: 0;
    justify-content: center;
    gap: 0;
    padding: 3rem 1.5rem;
  }

  .main-header::before {
    content: '';
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.45);
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.2s ease;
    z-index: -1;
  }

  .main-header.open::before {
    opacity: 1;
    pointer-events: auto;
  }

  .menu-toggle {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    position: absolute;
    left: 1.5rem;
    top: 3rem;
    z-index: 20;
  }

  .menu-toggle img {
    display: block;
  }

  .main-nav {
    display: none;
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    padding: 5.5rem 1.5rem 2rem;
    flex-direction: column;
    align-items: flex-start;
    justify-content: flex-start;
    gap: 1rem;
    background: var(--white);
    transform: translateY(-100%);
    opacity: 0;
    pointer-events: none;
    transition: transform 0.25s ease, opacity 0.25s ease;
  }

  .main-nav.open {
    display: flex;
    transform: translateY(0);
    opacity: 1;
    pointer-events: auto;
  }

  .main-nav a {
    color: var(--black);
    font-size: 1rem;
  }

  .main-nav a::after {
    background: var(--black);
    bottom: -0.45rem;
  }

  .copy-block {
    margin-top: 1.5rem;
    max-width: 100%;
  }

  .slider-controls {
    top: 0;
    bottom: auto;
    right: 0;
    left: auto;
    transform: translateY(-100%);
  }

  .slider-controls button {
    width: 56px;
    height: 56px;
  }

  .about {
    grid-template-columns: 1fr;
  }

  .about-content {
    padding: 3rem 2rem;
  }
}
</style>
