<template>
  <div>
    <!-- Binary rain background -->
    <canvas id="binaryCanvas"></canvas>

    <div class="site-content">
      <!-- Navigation -->
      <UHeader
        v-model:open="menuOpen"
        :ui="{
          root: 'bg-black/80 backdrop-blur-md border-b border-slate-800/60 fixed top-0 left-0 right-0 z-50',
          toggle: 'text-slate-300 hover:text-blue-400 hover:bg-blue-500/10 active:bg-blue-500/10',
          content: 'bg-[#0a0a0f] text-slate-300',
          header: 'bg-black border-b border-slate-800/60',
          body: 'bg-[#0a0a0f]'
        }"
      >
        <template #left>
          <a href="/" class="flex items-center gap-2">
            <img src="/images/icon-64.png" srcset="/images/icon-64.png 2x, /images/icon-96.png 3x" width="32" height="32" alt="Lucky Developments" class="w-8 h-8 object-contain" />
            <span class="font-mono text-sm font-semibold text-blue-400 tracking-widest uppercase hidden sm:block">Lucky Developments</span>
          </a>
        </template>
        <template #right>
          <nav class="hidden lg:flex items-center gap-1">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" class="nav-link-custom">{{ link.label }}</a>
          </nav>
        </template>
        <template #body>
          <nav class="flex flex-col gap-1">
            <a
              v-for="link in navLinks"
              :key="link.href"
              :href="link.href"
              class="nav-link-custom nav-link-mobile"
              @click="menuOpen = false"
            >{{ link.label }}</a>
          </nav>
        </template>
      </UHeader>

      <!-- Hero -->
      <section class="hero-section pt-20">
        <div class="container mx-auto px-4 flex flex-col items-center text-center gap-6">
          <img src="/images/logo.png" srcset="/images/logo.png 800w, /images/logo@2x.png 1600w" sizes="(max-width: 800px) 100vw, 800px" width="800" height="280" alt="Lucky Developments Logo" class="hero-logo" />
          <div>
            <p class="hero-subtitle mb-3">Solo Developer · Australia</p>
            <h1 class="hero-title mb-4">Lucky Developments</h1>
            <p class="hero-desc mx-auto">
              Full-stack developer specialising in Lua/GLua, Discord bots, and web development.
              Building affordable code solutions and connecting the dev community.
            </p>
          </div>
          <div class="flex flex-wrap justify-center gap-3 mt-2">
            <UButton href="#projects" size="lg" color="primary" variant="solid" class="font-mono text-xs tracking-widest uppercase">
              View Projects
            </UButton>
            <UButton href="#contact" size="lg" color="neutral" variant="outline" class="font-mono text-xs tracking-widest uppercase">
              Get In Touch
            </UButton>
          </div>
          <!-- Scroll indicator -->
          <div class="mt-12 flex flex-col items-center gap-2 text-slate-600 animate-bounce">
            <UIcon name="i-heroicons-chevron-double-down" class="w-5 h-5" />
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="section">
        <div class="container mx-auto px-4 max-w-5xl">
          <div class="flex flex-col md:flex-row items-center gap-12">
            <div class="flex-shrink-0">
              <div class="relative">
                <img src="/images/avatar.png" alt="Lucky" class="w-44 h-44 rounded-2xl object-cover border-2 border-blue-500/30 shadow-2xl" />
                  <div class="absolute -bottom-3 -right-3 bg-blue-600 rounded-lg px-3 py-1.5 z-10 flex items-center gap-1.5">
                    <img 
                      src="https://flagcdn.com/w20/au.png" 
                      alt="Australia" 
                      class="w-5 h-auto rounded-sm"
                    />
                    <span class="font-mono text-xs font-bold text-white">AUS</span>
                  </div>
              </div>
            </div>
            <div class="flex-1">
              <p class="section-label">// about.me</p>
              <h2 class="section-title mb-3">Who Am I</h2>
              <div class="section-divider"></div>
              <p class="text-slate-400 leading-relaxed text-lg">
                Hi, I'm <span class="text-blue-400 font-semibold">Connor</span> (Lucky), a 24-year-old developer from Australia.
                Welcome to my solo development site, where I showcase my work in various coding languages, including
                Lua/GLua, HTML, CSS, PHP, Python, and JavaScript.
              </p>
              <p class="text-slate-400 leading-relaxed mt-4">
                This platform serves as both a portfolio of my projects and a community space for IT professionals and enthusiasts.
                My goal is to help others strengthen their development skills, connect with like-minded individuals who share a passion
                for coding, and provide affordable code solutions for your projects and needs.
              </p>
              <div class="flex flex-wrap gap-2 mt-6">
                <UBadge color="primary" variant="subtle" class="font-mono text-xs">Lua / GLua</UBadge>
                <UBadge color="primary" variant="subtle" class="font-mono text-xs">JavaScript</UBadge>
                <UBadge color="primary" variant="subtle" class="font-mono text-xs">TypeScript</UBadge>
                <UBadge color="primary" variant="subtle" class="font-mono text-xs">PHP</UBadge>
                <UBadge color="primary" variant="subtle" class="font-mono text-xs">Python</UBadge>
                <UBadge color="primary" variant="subtle" class="font-mono text-xs">C# / C++</UBadge>
                <UBadge color="primary" variant="subtle" class="font-mono text-xs">MySQL</UBadge>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Tech Section -->
      <section id="tools" class="section bg-section-alt">
        <div class="container mx-auto px-4 max-w-5xl">
          <div class="text-center mb-10">
            <p class="section-label">// stack.config</p>
            <h2 class="section-title">Languages, Tools & Technologies</h2>
            <div class="section-divider mx-auto"></div>
            <p class="text-slate-400 mb-6">Languages, frameworks, and tools I use across web, scripting, and game development.</p>
            <img
              src="https://github-stats-extended.vercel.app/api/top-langs/?username=MrLuckyGamer&layout=compact&langs_count=10&theme=dark&text_color=ffffff&title_color=ffffff&hide_border=true"
              alt="Most Used Languages"
              class="stats-img mx-auto"
            />
          </div>

          <!-- Languages -->
          <h3 class="font-mono text-xs uppercase tracking-widest text-slate-500 mb-4 mt-8">Languages</h3>
          <div class="grid grid-cols-4 sm:grid-cols-6 md:grid-cols-8 lg:grid-cols-12 gap-3">
            <div v-for="lang in languages" :key="lang.name" class="tech-item">
              <img :src="lang.icon" :alt="lang.name" />
              <span>{{ lang.name }}</span>
            </div>
          </div>

          <!-- Databases -->
          <h3 class="font-mono text-xs uppercase tracking-widest text-slate-500 mb-4 mt-10">Databases</h3>
          <div class="grid grid-cols-4 sm:grid-cols-6 md:grid-cols-8 lg:grid-cols-12 gap-3">
            <div v-for="db in databases" :key="db.name" class="tech-item">
              <img :src="db.icon" :alt="db.name" />
              <span>{{ db.name }}</span>
            </div>
          </div>

          <!-- Frameworks -->
          <h3 class="font-mono text-xs uppercase tracking-widest text-slate-500 mb-4 mt-10">Frameworks & Libraries</h3>
          <div class="grid grid-cols-4 sm:grid-cols-6 md:grid-cols-8 lg:grid-cols-12 gap-3">
            <div v-for="fw in frameworks" :key="fw.name" class="tech-item">
              <img :src="fw.icon" :alt="fw.name" />
              <span>{{ fw.name }}</span>
            </div>
          </div>

          <!-- Tools -->
          <h3 class="font-mono text-xs uppercase tracking-widest text-slate-500 mb-4 mt-10">Tools & Technologies</h3>
          <div class="grid grid-cols-4 sm:grid-cols-6 md:grid-cols-8 lg:grid-cols-12 gap-3">
            <div v-for="tool in tools" :key="tool.name" class="tech-item">
              <img :src="tool.icon" :alt="tool.name" />
              <span>{{ tool.name }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="section">
        <div class="container mx-auto px-4 max-w-5xl">
          <div class="text-center mb-10">
            <p class="section-label">// services.list</p>
            <h2 class="section-title">What I Do</h2>
            <div class="section-divider mx-auto"></div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
            <div v-for="service in services" :key="service.title" class="service-card">
              <div class="service-icon">{{ service.icon }}</div>
              <h3 class="font-display font-semibold text-slate-100 text-base mb-2">{{ service.title }}</h3>
              <p class="text-slate-400 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Projects Section -->
      <section id="projects" class="section bg-section-alt">
        <div class="container mx-auto px-4 max-w-6xl">
          <div class="text-center mb-10">
            <p class="section-label">// projects.showcase</p>
            <h2 class="section-title">My Projects</h2>
            <div class="section-divider mx-auto"></div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
            <a
              v-for="project in projects"
              :key="project.name"
              :href="project.href"
              target="_blank"
              class="project-card block"
            >
              <img :src="project.img" :alt="project.name" />
              <div class="project-overlay">
                <div class="project-category">{{ project.category }}</div>
                <div class="project-name">{{ project.name }}</div>
              </div>
            </a>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="section">
        <div class="container mx-auto px-4 max-w-2xl">
          <div class="text-center mb-10">
            <p class="section-label">// contact.init()</p>
            <h2 class="section-title">Get In Contact</h2>
            <div class="section-divider mx-auto"></div>
            <p class="text-slate-400">Fill out the form below to get in touch with me.</p>
          </div>

          <div class="contact-card">
            <form @submit.prevent="submitContact">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-4">
                <UFormField label="Your Name">
                  <UInput v-model="form.name" placeholder="John Doe" required size="lg" class="w-full" />
                </UFormField>
                <UFormField label="Your Email">
                  <UInput v-model="form.email" type="email" placeholder="john@example.com" required size="lg" class="w-full" />
                </UFormField>
              </div>
              <UFormField label="Your Message" class="mb-5">
                <UTextarea v-model="form.message" placeholder="Tell me about your project..." rows="5" required size="lg" class="w-full" />
              </UFormField>
              <UButton type="submit" size="lg" color="primary" block class="font-mono text-xs tracking-widest uppercase">
                Send Message
              </UButton>
            </form>

            <UAlert
              v-if="submitted"
              color="success"
              variant="subtle"
              icon="i-heroicons-check-circle"
              title="Message sent!"
              description="Your email window has opened. Please send your message from there."
              class="mt-5"
            />
          </div>

          <div class="text-center mt-8">
            <p class="text-slate-400 mb-4">
              You can also reach me on Discord: <span class="discord-tag">luckyyyyyyyy</span>
            </p>
            <p class="text-slate-600 text-xs font-mono mb-4">LuckyDev · ABN: 24 842 046 929</p>
            <div class="flex justify-center gap-3">
              <UButton
                href="https://github.com/MrLuckyGamer"
                target="_blank"
                color="neutral"
                variant="outline"
                size="lg"
                icon="i-simple-icons-github"
                class="font-mono text-xs tracking-wider uppercase"
              >
                GitHub
              </UButton>
              <UButton
                href="https://steamcommunity.com/id/luckywolfire/"
                target="_blank"
                color="neutral"
                variant="outline"
                size="lg"
                icon="i-simple-icons-steam"
                class="font-mono text-xs tracking-wider uppercase"
              >
                Steam
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Footer -->
      <footer class="site-footer">
        <div class="container mx-auto px-4">
          <p>© 2026 LuckyDev (Lucky Developments). All rights reserved.</p>
          <p class="mt-1 text-slate-500 text-sm font-mono">ABN: 24 842 046 929</p>
          <p class="mt-1">For all questions and inquiries, please visit the contact section above.</p>
        </div>
      </footer>
    </div>
  </div>
</template>

<script setup lang="ts">
const menuOpen = ref(false)
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Skills', href: '#tools' },
  { label: 'Services', href: '#services' },
  { label: 'Projects', href: '#projects' },
  { label: 'Contact', href: '#contact' },
]

const form = ref({ name: '', email: '', message: '' })
const submitted = ref(false)

function submitContact() {
  const { name, email, message } = form.value
  const subject = encodeURIComponent(`New message from ${name}`)
  const body = encodeURIComponent(`From: ${name} (${email})\n\n${message}`)
  window.location.href = `mailto:contactluckydevelopment@gmail.com?subject=${subject}&body=${body}`
  setTimeout(() => { submitted.value = true }, 800)
  form.value = { name: '', email: '', message: '' }
}

const languages = [
  { name: 'HTML', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg' },
  { name: 'CSS', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg' },
  { name: 'JavaScript', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg' },
  { name: 'TypeScript', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg' },
  { name: 'PHP', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/php/php-original.svg' },
  { name: 'C++', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg' },
  { name: 'C#', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg' },
  { name: 'Python', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg' },
  { name: 'Ruby', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/ruby/ruby-original.svg' },
  { name: 'Lua/GLua', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/lua/lua-original.svg' },
]

const databases = [
  { name: 'MySQL', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg' },
  { name: 'SQLite', icon: 'https://upload.wikimedia.org/wikipedia/commons/3/38/SQLite370.svg' },
  { name: 'PostgreSQL', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg' },
]

const frameworks = [
  { name: 'Vue.js (Vue)', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vuejs/vuejs-original.svg' },
  { name: 'Nuxt.js (NuxtUI)', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nuxt/nuxt-original.svg' },
  { name: 'React', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg' },
  { name: 'Node.js', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg' },
  { name: 'Bootstrap', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bootstrap/bootstrap-original.svg' },
  { name: 'Discord.js', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/discordjs/discordjs-original.svg' },
  { name: 'Fluxer.js', icon: 'https://fluxer.js.org/logo.svg' },
]

const tools = [
  { name: 'VS Code', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vscode/vscode-original.svg' },
  { name: 'Git', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg' },
  { name: 'Docker', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg' },
  { name: 'GitHub Actions', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/githubactions/githubactions-original.svg' },
  { name: 'HeidiSQL', icon: 'https://upload.wikimedia.org/wikipedia/commons/3/32/HeidiSQL_logo_image.png' },
  { name: 'Source Engine', icon: 'https://developer.valvesoftware.com/w/images/thumb/1/10/Icon-Source.png/128px-Icon-Source.png' },
  { name: 'Blender', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/blender/blender-original.svg' },
  { name: 'Substance Painter', icon: 'https://helpx.adobe.com/content/dam/substance-3d/general-knowledge/ecosystem/substance-3d-icons-svg/Adobe_Substance_3D_Painter_icon.svg' },
  { name: 'Hammer', icon: 'https://developer.valvesoftware.com/w/images/thumb/4/4f/Icon-Hammer_4.x.png/64px-Icon-Hammer_4.x.png' },
]

const services = [
  { icon: '🌐', title: 'Website Development', desc: '9 years of experience in full-stack web development.' },
  { icon: '🎮', title: 'Lua/GLua Development', desc: '7 years coding Lua and GLua for Garry\'s Mod and FiveM.' },
  { icon: '🤖', title: 'Discord Bots', desc: 'Custom Discord bots built with a range of languages and frameworks.' },
  { icon: '🗺️', title: 'Source Mapping', desc: 'Garry\'s Mod and Source Engine mapping with Hammer.' },
]

const projects = [
  { name: 'PropHunt: Enhanced Website', category: 'HTML · PHP · CSS · JavaScript', href: 'https://prophuntenhanced.xyz/', img: '/images/pheweb.jpg' },
  { name: 'PropHunt: Enhanced Gamemode', category: "Garry's Mod · LUA/GLUA", href: 'https://steamcommunity.com/sharedfiles/filedetails/?id=1758906555', img: '/images/ph.jpg' },
  { name: 'PropHunt: Enhanced for s&box', category: 's&box · C# · Razor', href: 'https://sbox.game/luckydev/prophunt_enhanced', img: '/images/phsbox.jpg' },
  { name: 'RanchRP Forums Modifications', category: 'MyBB · HTML · PHP · CSS', href: 'https://web.archive.org/web/20201001121119/https://www.ranchrp.net/', img: '/images/ranch.jpg' },
  { name: 'Old MINT Auto Styling Website', category: 'HTML · PHP · CSS', href: 'https://web.archive.org/web/20260331044004/https://mint-as.com.au/', img: '/images/mint.jpg' },
  { name: 'MINT Auto Styling Website', category: 'HTML · PHP · CSS · JavaScript', href: 'https://mint-as.com.au/', img: '/images/mint-new.jpg' },
  { name: 'rp_anaxes_gg', category: 'Hammer · Source Map · Garry\'s Mod', href: 'https://steamcommunity.com/sharedfiles/filedetails/?id=3222030009', img: '/images/anaxes.jpg' },
  { name: 'rp_titan_rishi_alin_gg', category: 'Hammer · Source Map · Garry\'s Mod', href: 'https://steamcommunity.com/sharedfiles/filedetails/?id=3037513684', img: '/images/alin.jpg' },
  { name: 'Inasha Discord & Fluxer Bot', category: 'Node.js · Discord.js · Fluxer.js · TypeScript', href: 'https://inasha.luckydev.xyz', img: '/images/inasha.jpg' },
  { name: 'Star Wars Inquisitorius', category: 'HTML · CSS · JavaScript', href: 'https://inq.luckydev.xyz', img: '/images/inq.jpg' },
  { name: 'QR Code Generator', category: 'HTML · CSS · JavaScript', href: 'https://qrgen.luckydev.xyz', img: '/images/qrcode.jpg' },
  { name: 'Sovereign Roleplay', category: 'HTML · CSS', href: 'https://svn.gg', img: '/images/svn.jpg' },
  { name: 'Sovereign Roleplay Stats', category: 'HTML · CSS · PHP · Docker · JavaScript · MySQL', href: 'https://stats.svn.gg', img: '/images/svnstats.jpg' },
  { name: 'Sovereign Roleplay Forums', category: 'XenForo · PHP · LESS/CSS · JavaScript', href: 'https://forums.svn.gg', img: '/images/svnforums.jpg' },
  { name: 'Lucky Developments Old Site', category: 'HTML · CSS · PHP · JavaScript', href: 'https://old.luckydev.xyz', img: '/images/luckydevold.jpg' },
  { name: 'rp_anaxes_svn', category: 'Hammer · Source Map · Garry\'s Mod', href: 'https://steamcommunity.com/sharedfiles/filedetails/?id=3707166437', img: '/images/svn_anaxes.jpg' },
  { name: 'rp_batuu_svn', category: 'Hammer · Source Map · Garry\'s Mod', href: 'https://steamcommunity.com/sharedfiles/filedetails/?id=3707137640', img: '/images/svn_batuu.jpg' },
]

// Binary rain
onMounted(() => {
  const canvas = document.getElementById('binaryCanvas') as HTMLCanvasElement
  const ctx = canvas.getContext('2d')!
  const binary = '01'
  const fontSize = 18
  const frameInterval = 55
  let lastTime = 0
  let drops: number[] = []

  function init() {
    canvas.width = window.innerWidth
    canvas.height = window.innerHeight
    const cols = Math.floor(canvas.width / fontSize)
    drops = Array.from({ length: cols }, () => Math.random() * canvas.height / fontSize)
  }

  function draw(timestamp: number) {
    if (timestamp - lastTime < frameInterval) {
      requestAnimationFrame(draw)
      return
    }
    lastTime = timestamp
    ctx.fillStyle = 'rgba(10, 10, 15, 0.06)'
    ctx.fillRect(0, 0, canvas.width, canvas.height)
    ctx.font = `${fontSize}px JetBrains Mono, monospace`
    for (let i = 0; i < drops.length; i++) {
      ctx.fillStyle = Math.random() > 0.92 ? '#ffffff' : '#1d4ed8'
      ctx.fillText(binary[Math.floor(Math.random() * binary.length)], i * fontSize, drops[i] * fontSize)
      if (drops[i] * fontSize > canvas.height && Math.random() > 0.975) drops[i] = 0
      drops[i]++
    }
    requestAnimationFrame(draw)
  }

  window.addEventListener('resize', init)
  init()
  requestAnimationFrame(draw)
})
</script>