
<template>

  <div class="min-h-screen bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-slate-100 transition-colors duration-300">

    <header class="sticky top-0 z-50 bg-slate-50/80 backdrop-blur border-b border-slate-200">
      <div class="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between">
        <div class="font-bold tracking-tight text-lg">J PAULO PORTFOLIO</div>

        <nav class="hidden md:flex items-center gap-2 border border-slate-200 rounded-full px-3 py-2 bg-white">
          <a
            href="#home"
            @click="setActive('home')"
            :class="activeSection === 'home'
              ? 'bg-slate-900 text-white'
              : 'hover:bg-slate-100 text-slate-700'"
            class="px-4 py-2 rounded-full text-sm font-medium transition-all duration-200"
          >
            Home
          </a>

          <a
            href="#about"
            @click="setActive('about')"
            :class="activeSection === 'about'
              ? 'bg-slate-900 text-white'
              : 'hover:bg-slate-100 text-slate-700'"
            class="px-4 py-2 rounded-full text-sm font-medium transition-all duration-200"
          >
            About
          </a>

          <a
            href="#projects"
            @click="setActive('projects')"
            :class="activeSection === 'projects'
              ? 'bg-slate-900 text-white'
              : 'hover:bg-slate-100 text-slate-700'"
            class="px-4 py-2 rounded-full text-sm font-medium transition-all duration-200"
          >
            Projects
          </a>

          <a
            href="#contact"
            @click="setActive('contact')"
            :class="activeSection === 'contact'
              ? 'bg-slate-900 text-white'
              : 'hover:bg-slate-100 text-slate-700'"
            class="px-4 py-2 rounded-full text-sm font-medium transition-all duration-200"
          >
            Contact
          </a>
          <button
            @click="toggleTheme"
            class="w-10 h-10 rounded-full border border-slate-200 dark:border-slate-700 bg-white dark:bg-slate-800 flex items-center justify-center text-lg hover:scale-105 transition-all duration-300"
          >
            {{ isDark ? '☀️' : '🌙' }}
          </button>
        </nav>
      </div>
    </header>

    <main class="max-w-6xl mx-auto px-6 py-20 space-y-24">
      <!-- HERO -->
      <section id="home" class="text-center py-24 border-b border-slate-200">
        <img
          :src="pauloImage"
          class="w-32 h-32 rounded-full mx-auto mb-8 border-4 border-white shadow-xl object-cover"
          alt="Paulo Paz"
        />

        <p class="text-sm font-semibold tracking-[0.25em] text-blue-600 uppercase mb-4">
          Full Stack Developer
        </p>

        <h1 class="text-5xl md:text-7xl font-black tracking-tight leading-tight mb-6 text-slate-900 dark:text-white">
          Hey, I’m Paulo!
          <br />
          Welcome to my corner of the internet.
        </h1>

        <p class="text-xl text-slate-600 max-w-3xl mx-auto leading-relaxed mb-10">
          I’m a Senior Software Engineer with 7+ years of experience pioneering and scaling secure, 
          database-driven Information Systems—serving 100,000+ users nationwide across healthcare, 
          HR, logistics, and government operations using Laravel, Vue.js, React.js, Node.js, MySQL, and PostgreSQL.
        </p>

        <div class="flex flex-wrap justify-center gap-4">
          <a
            href="#projects"
            class="px-6 py-3 rounded-full bg-slate-900 text-white font-semibold hover:bg-slate-800 transition-all duration-300 shadow-lg"
          >
            View Projects
          </a>

          <a
            href="#contact"
            class="px-6 py-3 rounded-full border border-slate-300 font-semibold hover:bg-white transition-all duration-300"
          >
            Contact Me
          </a>

          <a
            href="/JanPauloPaz_SeniorSoftwareEngineer_Resume_2026.pdf"
            download
            class="px-6 py-3 rounded-full bg-slate-900 text-white font-semibold hover:bg-slate-800 transition flex items-center gap-2"
          >
            Download CV
          </a>
        </div>
      </section>

      <!-- ABOUT & TECH STACK -->
      <section id="about" class="grid lg:grid-cols-2 gap-8 scroll-mt-24">
        <div class="bg-white rounded-3xl border border-slate-200 p-8 shadow-sm space-y-5">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-2xl bg-blue-100 flex items-center justify-center text-blue-600 font-bold">
              👨‍💻
            </div>
            <h2 class="text-2xl font-bold text-slate-900">About Me</h2>
          </div>

          <p class="text-slate-600 leading-relaxed">
            
            Senior Software Engineer with <strong>7+ years of experience</strong>
            darchitecting, developing, and scaling secure, 
            high-availability web applications using <strong>PHP, Laravel Lumen, Vue.js, 
            React.js, Node.js, MySQL, and PostgreSQL.</strong>.
          </p>

          <p class="text-slate-600 leading-relaxed">
            Proven track record in <strong>pioneering 5+ mission-critical enterprise
            systems</strong> from the ground up, now actively deployed nationwide and 
            serving <strong>100,000+ users</strong>. Expert in <strong>full-stack architecture, RESTful API 
            design, database optimization, and workflow automation,</strong> consistently 
            delivering measurable performance gains and resilient software across the full SDLC.
          </p>

          <p class="text-slate-600 leading-relaxed">
            <strong>Practices:</strong> SDLC, Agile Development, CI/CD, System Architecture, 
            Database Design, Performance Optimization
          </p>
        </div>

        <div class="bg-white rounded-3xl border border-slate-200 p-8 shadow-sm space-y-5">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-2xl bg-emerald-100 dark:bg-emerald-500/20 flex items-center justify-center">
              ⚡
            </div>
            <h2 class="text-2xl font-bold text-slate-900">Tech Stack</h2>
          </div>

          <div class="space-y-5">
            <div>
              <p class="text-xs font-semibold uppercase tracking-[0.2em] text-slate-500 dark:text-slate-400 mb-2">Languages</p>
              <div class="flex flex-wrap gap-2">
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">PHP</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">JavaScript</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">SQL</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">Python (Basic)</span>
              </div>
            </div>

            <div>
              <p class="text-xs font-semibold uppercase tracking-[0.2em] text-slate-500 dark:text-slate-400 mb-2">Frameworks</p>
              <div class="flex flex-wrap gap-2">
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">Laravel</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">Vue.js</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">React.js</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">Node.js</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">TypeScript</span>
              </div>
            </div>

            <div>
              <p class="text-xs font-semibold uppercase tracking-[0.2em] text-slate-500 dark:text-slate-400 mb-2">Frontend</p>
              <div class="flex flex-wrap gap-2">
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">HTML5</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">CSS3</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">Tailwind CSS</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">Bootstrap 5</span>
              </div>
            </div>

            <div>
              <p class="text-xs font-semibold uppercase tracking-[0.2em] text-slate-500 dark:text-slate-400 mb-2">Backend & APIs</p>
              <div class="flex flex-wrap gap-2">
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">RESTful APIs</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">API Integration</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">Authentication</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">Authorization</span>
              </div>
            </div>

            <div>
              <p class="text-xs font-semibold uppercase tracking-[0.2em] text-slate-500 dark:text-slate-400 mb-2">
                Tools & Platforms
              </p>
              <div class="flex flex-wrap gap-2">
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">Git</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">GitHub</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">GitLab</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">GitHub Actions</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">Docker (Basic)</span>
                <span class="px-3 py-1 rounded-full bg-slate-100 dark:bg-slate-800 text-sm text-slate-700 dark:text-slate-200">AWS (Basic)</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- PROJECTS -->
      <section id="projects" class="py-24 border-t border-slate-200 scroll-mt-24">
        <div class="text-center mb-12 space-y-3">
          <h2 class="text-4xl md:text-5xl font-black tracking-tight text-slate-900 dark:text-white">
            Projects
          </h2>
          <h5 class="text-3xl md:text-4xl font-black tracking-tight text-slate-900 dark:text-white">
            Featured Information Systems
          </h5>
          <p class="text-slate-600 dark:text-slate-300 max-w-2xl mx-auto">
            Selected enterprise and government-focused information systems designed for healthcare,
            personnel management, logistics, and operational support.
          </p>
        </div>
        <div class="grid md:grid-cols-2 xl:grid-cols-3 gap-6">
          <button
            v-for="project in projects"
            :key="project.title"
            @click="openProject(project)"
            class="group bg-white rounded-3xl border border-slate-200 overflow-hidden hover:-translate-y-2 hover:shadow-2xl transition-all duration-300 shadow-sm text-left w-full cursor-pointer"
          >
            <div class="overflow-hidden bg-slate-100">
            <img
              :src="project.image"
              :alt="project.title"
              class="h-48 w-full object-cover transition-transform duration-500 group-hover:scale-105"
            />
          </div>

            <div class="p-6 space-y-4">
              <h3 class="text-xl font-bold text-slate-900">
                {{ project.title }}
              </h3>

              <p class="text-slate-600 text-sm leading-relaxed">
                {{ project.description }}
              </p>

              <div class="flex flex-wrap gap-2">
                <span
                  v-for="tech in project.tech"
                  :key="tech"
                  class="px-2 py-1 rounded-full bg-slate-100 text-xs font-medium text-slate-700"
                >
                  {{ tech }}
                </span>
              </div>
            </div>
          </button>
        </div>
      </section>

      <!-- CONTACT -->
      <section id="contact" class="py-24 border-t border-slate-200">
        <div class="rounded-[2rem] bg-slate-900 text-white p-12 text-center shadow-2xl">
          <p class="text-sm font-semibold uppercase tracking-[0.25em] text-blue-300 mb-4">
            Contact
          </p>

          <h2 class="text-4xl md:text-5xl font-black mb-6">
            Let’s build something together.
          </h2>

          <p class="text-slate-300 max-w-2xl mx-auto leading-relaxed mb-8">
            Open for freelance projects, Information Systems development, API integrations,
            automation solutions, and technical collaborations.
          </p>

          <div class="flex flex-wrap justify-center gap-4">
            <a
              href="mailto:jpaulopaz08@email.com"
              class="px-6 py-3 rounded-full bg-white text-slate-900 font-semibold hover:bg-slate-100 transition-all duration-300"
            >
              Email Me
            </a>

            <a
              href="https://github.com/PDeym"
              target="_blank"
              class="px-6 py-3 rounded-full border border-slate-700 hover:bg-slate-800 transition-all duration-300"
            >
              GitHub
            </a>
          </div>
        </div>
      </section>
    </main>
    
    <!-- PROJECT MODAL -->
    <div
      v-if="selectedProject"
      class="fixed inset-0 z-50 bg-black/70 backdrop-blur-sm flex items-center justify-center p-4"
      @click="closeProject"
    >
      <div
        class="bg-white rounded-3xl max-w-5xl w-full overflow-hidden shadow-2xl animate-[fadeIn_.2s_ease-out]"
        @click.stop
      >
        <div class="relative">
          <div class="overflow-auto max-h-[75vh] bg-slate-100">
            <img
              :src="selectedProject.image"
              :alt="selectedProject.title"
              @click="toggleZoom"
              :class="[
                'object-contain transition-transform duration-300 cursor-zoom-in origin-top-left',
                isZoomed ? 'scale-150 w-auto min-w-full' : 'w-full scale-100'
              ]"
            />
          </div>

          <button
            @click="closeProject"
            class="absolute top-4 right-4 w-10 h-10 rounded-full bg-black/60 text-white hover:bg-black/80 transition flex items-center justify-center text-xl font-bold"
          >
            ×
          </button>
        </div>

        <div class="p-8 space-y-4">
          <div class="flex items-start justify-between gap-4 flex-wrap">
            <h3 class="text-3xl font-black text-slate-900">
              {{ selectedProject.title }}
            </h3>

            <div class="flex flex-wrap gap-2">
              <span
                v-for="tech in selectedProject.tech"
                :key="tech"
                class="px-3 py-1 rounded-full bg-slate-100 text-sm font-medium text-slate-700"
              >
                {{ tech }}
              </span>
            </div>
          </div>

          <p class="text-slate-600 leading-relaxed text-lg">
            {{ selectedProject.description }}
          </p>
        </div>
      </div>
    </div>

  </div>

  <footer class="border-t border-slate-200 py-10 mt-20">
    <div class="max-w-6xl mx-auto px-6 flex flex-col md:flex-row items-center justify-between gap-4 text-sm text-slate-500">
      <div>
        <p class="font-semibold text-slate-900">J Paulo's Web Portfolio</p>
        <p>Building reliable systems for real-world operations.</p>
      </div>

      <div class="flex items-center gap-4">
        <a href="https://github.com/PDeym" class="hover:text-slate-900" target="_blank">GitHub</a>
        <a href="https://www.linkedin.com/in/jan-paulo-paz-539653158/" class="hover:text-slate-900" target="_blank">LinkedIn</a>
        <a href="mailto:jpaulopaz08@gmail.com" class="hover:text-slate-900" target="_blank">Email</a>
      </div>
    </div>
  </footer>

  <Transition
    enter-active-class="transition duration-300 ease-out"
    enter-from-class="opacity-0 translate-y-4 scale-90"
    enter-to-class="opacity-100 translate-y-0 scale-100"
    leave-active-class="transition duration-200 ease-in"
    leave-from-class="opacity-100 translate-y-0 scale-100"
    leave-to-class="opacity-0 translate-y-4 scale-90"
  >
    <a
      v-if="showBackToTop"
      href="#home"
      @click="setActive('home')"
      class="fixed bottom-6 right-6 w-12 h-12 rounded-full bg-slate-900 text-white shadow-xl hover:bg-slate-800 transition-all duration-300 flex items-center justify-center text-xl z-40 hover:-translate-y-1 border border-slate-700"
    >
      ↑
    </a>
  </Transition>

</template>

<script setup>
import pauloImage from './assets/images/GradPict.jpg'
import pahrmisImage from './assets/projects/pahrmis.png'
import mdpisImage  from './assets/projects/mdpis.png'
import pommisImage  from './assets/projects/pommis.jpg'
import cmisImage  from './assets/projects/cmis.png'
import caapisImage  from './assets/projects/caapis.jpg'
import sumisImage  from './assets/projects/sumis.jpg'
import { ref, onMounted, onUnmounted } from 'vue'

const isDark = ref(localStorage.getItem('theme') === 'dark')

const applyTheme = () => {
  document.documentElement.classList.toggle('dark', isDark.value)
  localStorage.setItem('theme', isDark.value ? 'dark' : 'light')
}

const toggleTheme = () => {
  isDark.value = !isDark.value
  applyTheme()
}

const projects = [
  {
    title: 'PA MDPIS',
    description: 'Philippine Army Medical Dental Profile Information System - Centralized medical and dental records, consultation tracking, and healthcare reporting system for military personnel.',
    tech: ['Laravel', 'Vue.js', 'PostgreSQL'],
    image: mdpisImage,
  },
  {
    title: 'PA POMMIS',
    description: 'Philippine Army Program Objective Memorandum Management Information System - Program planning, budgeting, and resource allocation monitoring system for strategic military operations.',
    tech: ['Laravel', 'Vue.js', 'MySQL'],
    image: pommisImage,
  },
  {
    title: 'PAHRMIS',
    description: 'Philippine Army Human Resource Managment Information System - Human resource management platform for personnel records, assignments, promotions, and workforce analytics.',
    tech: ['Laravel', 'Vue.js', 'PostgreSQL'],
    image: pahrmisImage,
  },
  {
    title: 'PA CMIS',
    description: 'Philippine Army Career Management Information System - Career development system for tracking training, eligibility, assignments, and promotion pathways.',
    tech: ['Laravel', 'Vue.js', 'MySQL'],
    image: cmisImage,
  },
  {
    title: 'CAAPIS',
    description: 'CAFGU Active Auxiliary Personnel Information System - CAFGU personnel profiling, deployment monitoring, attendance tracking, and operational coordination system.',
    tech: ['Laravel', 'Vue.js', 'MySQL'],
    image: caapisImage,
  },
  {
    title: 'PA SUMIS',
    description: 'Philippine Army Supply Management Information System - Inventory, warehouse, requisition, and logistics reporting system for supply accountability and stock management.',
    tech: ['Laravel', 'Vue.js', 'PostgreSQL'],
    image: sumisImage,
  },
]

const selectedProject = ref(null)

const openProject = (project) => {
  selectedProject.value = project
}

const isZoomed = ref(false)

const toggleZoom = () => {
  isZoomed.value = !isZoomed.value
}

const closeProject = () => {
  selectedProject.value = null
  isZoomed.value = false
}

const handleKeydown = (e) => {
  if (e.key === 'Escape') closeProject()
}

const activeSection = ref('home')

const setActive = (section) => {
  activeSection.value = section
}

const showBackToTop = ref(false)

const sections = ['home', 'about', 'projects', 'contact']

const handleScroll = () => {
  const scrollPosition = window.scrollY + window.innerHeight / 3

  // Show / hide floating button
  showBackToTop.value = window.scrollY > 300

  for (let i = sections.length - 1; i >= 0; i--) {
    const section = sections[i]
    const element = document.getElementById(section)

    if (element && scrollPosition >= element.offsetTop) {
      activeSection.value = section
      break
    }
  }
}

onMounted(() => {
  applyTheme()
  window.addEventListener('keydown', handleKeydown)
  window.addEventListener('scroll', handleScroll)
  handleScroll()
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
  window.removeEventListener('scroll', handleScroll)
})
</script>