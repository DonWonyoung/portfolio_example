<script setup>
import Header from './components/Header.vue'
import Hero from './components/Hero.vue'
import Education from './components/Education.vue'
import Certificates from './components/Certificates.vue'
import About from './components/About.vue'
import Experience from './components/Experience.vue'
import Projects from './components/Projects.vue'
import Contact from './components/Contact.vue'
import Footer from './components/Footer.vue'
import AOS from 'aos'
import 'aos/dist/aos.css'
import { onMounted } from 'vue'

onMounted(() => {
    AOS.init({
        duration: 1000,
        once: false,
        offset: 100
    })
})
</script>

<template>
    <div class="bg-[#111827] min-h-screen">
        <Header />
        <Hero />
        <Education />
        <Certificates />
        <About />
        <Experience />
        <Projects />
        <Contact />
        <Footer />
    </div>
</template>