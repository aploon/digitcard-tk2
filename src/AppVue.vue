<script setup lang="ts">
import { ref, watch, onMounted } from 'vue';
import {
  Phone,
  Mail,
  Globe,
  Download,
  UserPlus,
  Linkedin,
  Twitter,
  Github,
  ChevronRight,
  Moon,
  Sun,
  QrCode,
  Instagram,
} from 'lucide-vue-next';

const isDarkMode = ref(true);

const toggleTheme = () => {
  isDarkMode.value = !isDarkMode.value;
};

const syncDarkClass = () => {
  if (isDarkMode.value) {
    document.documentElement.classList.add('dark');
  } else {
    document.documentElement.classList.remove('dark');
  }
};

onMounted(() => {
  syncDarkClass();
});

watch(isDarkMode, () => {
  syncDarkClass();
});
</script>

<template>
  <div
    class="min-h-screen bg-slate-50 dark:bg-[#0f172a] text-slate-900 dark:text-slate-100 transition-colors duration-300 flex items-center justify-center lg:h-screen lg:overflow-hidden p-4 sm:p-6"
  >
    <!-- Theme Toggle -->
    <button
      @click="toggleTheme"
      class="fixed top-4 right-4 p-2 rounded-full bg-white dark:bg-slate-800 shadow-lg z-50 hover:scale-110 transition-transform"
      aria-label="Toggle theme"
    >
      <Sun v-if="isDarkMode" class="w-5 h-5 text-yellow-500" />
      <Moon v-else class="w-5 h-5 text-slate-700" />
    </button>

    <div class="w-full max-w-7xl mx-auto h-full lg:flex-col lg:items-center lg:gap-8">
      <div class="flex justify-center mb-6">
        <img
          src="/assets/logo1.png"
          alt="Takkatech Logo"
          class="h-20 w-auto object-contain"
        />
      </div>

      <!-- Main Card Container -->
      <div
        class="flex flex-col md:flex-row w-full bg-white dark:bg-[#1e293b] rounded-3xl shadow-2xl overflow-hidden border border-slate-200 dark:border-slate-800 lg:h-[65vh] lg:max-h-[750px]"
      >
        <!-- Left Column / Top Section -->
        <div class="w-full md:w-1/2 lg:w-2/3 flex flex-col overflow-y-auto lg:overflow-hidden">
          <!-- Header Image -->
          <div class="relative h-48 sm:h-64 lg:h-[250px] shrink-0">
            <img
              src="https://picsum.photos/seed/tech-hex/1200/600"
              alt="Header Background"
              class="w-full h-full object-cover"
              referrerpolicy="no-referrer"
            />
            <div class="absolute inset-0 bg-linear-to-t from-black/60 to-transparent" />

            <!-- Avatar -->
            <div class="absolute -bottom-12 left-6 sm:left-10">
              <div
                class="relative w-24 h-24 sm:w-32 sm:h-32 rounded-full border-4 border-white dark:border-[#1e293b] overflow-hidden shadow-xl bg-white"
              >
                <img
                  src="https://picsum.photos/seed/takkatech/400/400"
                  alt="Profile Avatar"
                  class="w-full h-full object-cover"
                  referrerpolicy="no-referrer"
                />
              </div>
            </div>
          </div>

          <!-- Profile Info -->
          <div class="pt-16 px-6 sm:px-10 md:pb-8 flex flex-col h-full overflow-y-auto">
            <div class="mb-3">
              <h1 class="text-2xl sm:text-3xl font-bold tracking-tight">Tkbj Takkatech</h1>
              <p class="text-slate-500 dark:text-slate-400 font-medium mt-1">
                Takkatech, au cœur de la révolution
              </p>

              <div
                class="mt-4 space-y-1 text-sm text-slate-600 dark:text-slate-400 border-l-2 border-blue-500 pl-4"
              >
                <p>Engineer | Takka Technologies</p>
                <p>38 rue 114, Avakpa Kpodji, Porto-N.</p>
                <p>Tech</p>
              </div>
            </div>

            <!-- Description -->
            <div class="text-slate-500 dark:text-slate-400 text-base leading-relaxed my-3">
              <p>
                Ingénieur passionné dédié à l'innovation et à la technologie. Créateur de contenu et
                influenceur dans le domaine de la tech, basé à Porto-Novo.
              </p>
            </div>

            <!-- Tags -->
            <div class="flex flex-wrap gap-2 mb-8">
              <span
                v-for="tag in ['Business', 'Writer', 'Social', 'Influencer', 'Creative']"
                :key="tag"
                class="px-3 py-1 text-xs font-semibold rounded-full bg-slate-100 dark:bg-slate-700/50 text-slate-600 dark:text-slate-300 border border-slate-200 dark:border-slate-700"
              >
                {{ tag }}
              </span>
            </div>

            <!-- Action Buttons -->
            <div class="flex gap-3">
              <button
                class="flex-1 flex items-center justify-center gap-2 py-3 px-4 bg-blue-500 hover:bg-blue-600 text-white rounded-xl font-bold transition-all shadow-lg shadow-blue-500/20"
              >
                <UserPlus class="w-5 h-5" />
                <span>Exchange Contact</span>
              </button>
              <button
                class="p-3 bg-blue-100 dark:bg-blue-900/30 text-blue-600 dark:text-blue-400 rounded-xl hover:scale-105 transition-transform"
              >
                <Download class="w-6 h-6" />
              </button>
            </div>
          </div>
        </div>

        <!-- Right Column / Bottom Section -->
        <div
          class="w-full md:w-1/2 lg:w-1/3 bg-slate-50/50 dark:bg-slate-900/20 p-6 sm:px-10 flex flex-col justify-center lg:overflow-y-auto"
        >
          <div class="space-y-4">
            <!-- Contact Links -->
            <div
              class="flex items-center gap-4 p-4 bg-white dark:bg-[#1e293b] rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm cursor-pointer group"
            >
              <div
                class="p-2 bg-slate-100 dark:bg-slate-800 rounded-xl group-hover:bg-slate-200 dark:group-hover:bg-slate-700 transition-colors"
              >
                <Phone class="w-6 h-6 text-green-500" />
              </div>
              <div class="flex-1 min-w-0">
                <p class="text-sm font-bold text-slate-900 dark:text-slate-100">Call</p>
                <p class="text-xs text-slate-500 dark:text-slate-400 truncate">
                  +229 0196786582
                </p>
              </div>
              <ChevronRight
                class="w-5 h-5 text-slate-300 dark:text-slate-600 group-hover:text-blue-500 transition-colors"
              />
            </div>

            <div
              class="flex items-center gap-4 p-4 bg-white dark:bg-[#1e293b] rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm cursor-pointer group"
            >
              <div
                class="p-2 bg-slate-100 dark:bg-slate-800 rounded-xl group-hover:bg-slate-200 dark:group-hover:bg-slate-700 transition-colors"
              >
                <Mail class="w-6 h-6 text-blue-500" />
              </div>
              <div class="flex-1 min-w-0">
                <p class="text-sm font-bold text-slate-900 dark:text-slate-100">Email</p>
                <p class="text-xs text-slate-500 dark:text-slate-400 truncate">
                  bruno.biaou@takkatech.com
                </p>
              </div>
              <ChevronRight
                class="w-5 h-5 text-slate-300 dark:text-slate-600 group-hover:text-blue-500 transition-colors"
              />
            </div>

            <div
              class="flex items-center gap-4 p-4 bg-white dark:bg-[#1e293b] rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm cursor-pointer group"
            >
              <div
                class="p-2 bg-slate-100 dark:bg-slate-800 rounded-xl group-hover:bg-slate-200 dark:group-hover:bg-slate-700 transition-colors"
              >
                <Globe class="w-6 h-6 text-sky-500" />
              </div>
              <div class="flex-1 min-w-0">
                <p class="text-sm font-bold text-slate-900 dark:text-slate-100">Website</p>
                <p class="text-xs text-slate-500 dark:text-slate-400 truncate">takkatech.com</p>
              </div>
              <ChevronRight
                class="w-5 h-5 text-slate-300 dark:text-slate-600 group-hover:text-blue-500 transition-colors"
              />
            </div>
          </div>

          <!-- Social Icons -->
          <div class="mt-8 flex items-center justify-center gap-4">
            <button
              class="p-3 rounded-full bg-slate-200 dark:bg-slate-800 text-slate-600 dark:text-slate-400 hover:bg-blue-500 hover:text-white dark:hover:bg-blue-500 dark:hover:text-white transition-all shadow-sm"
            >
              <Linkedin class="w-5 h-5" />
            </button>
            <button
              class="p-3 rounded-full bg-slate-200 dark:bg-slate-800 text-slate-600 dark:text-slate-400 hover:bg-blue-500 hover:text-white dark:hover:bg-blue-500 dark:hover:text-white transition-all shadow-sm"
            >
              <Twitter class="w-5 h-5" />
            </button>
            <button
              class="p-3 rounded-full bg-slate-200 dark:bg-slate-800 text-slate-600 dark:text-slate-400 hover:bg-blue-500 hover:text-white dark:hover:bg-blue-500 dark:hover:text-white transition-all shadow-sm"
            >
              <Github class="w-5 h-5" />
            </button>
            <button
              class="p-3 rounded-full bg-slate-200 dark:bg-slate-800 text-slate-600 dark:text-slate-400 hover:bg-blue-500 hover:text-white dark:hover:bg-blue-500 dark:hover:text-white transition-all shadow-sm"
            >
              <Instagram class="w-5 h-5" />
            </button>
          </div>

          <!-- QR Code Section -->
          <div class="mt-auto md:mt-3 pt-8 flex flex-col items-center">
            <div class="p-3 bg-white rounded-2xl shadow-md">
              <QrCode class="w-24 h-24 text-slate-900" />
            </div>
            <p class="mt-2 text-[10px] uppercase tracking-widest text-slate-400 font-bold">
              Scan to connect
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

