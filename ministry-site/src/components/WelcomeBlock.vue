<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const props = defineProps({
  gallery: {
    type: Array,
    required: true,
  },
});

const currentSlide = ref(0);
const isActivityOpen = ref(false);
const isDocumentsOpen = ref(false);
const navMenu = ref(null);

function handleOutsideClick(event) {
  if (navMenu.value && !navMenu.value.contains(event.target)) {
    isActivityOpen.value = false;
    isDocumentsOpen.value = false;
  }
}

function nextSlide() {
  if (props.gallery.length < 2) return;

  currentSlide.value = (currentSlide.value + 1) % props.gallery.length;
}

let slideInterval = null;

onMounted(() => {
  if (props.gallery.length > 1) {
    slideInterval = setInterval(nextSlide, 5000);
  }

  document.addEventListener("click", handleOutsideClick);
});

onUnmounted(() => {
  clearInterval(slideInterval);

  document.removeEventListener("click", handleOutsideClick);
});

function selectSlide(index) {
  currentSlide.value = index;

  clearInterval(slideInterval);

  if (props.gallery.length > 1) {
    slideInterval = setInterval(nextSlide, 5000);
  }
}
</script>

<template>
  <body>
    <section class="welcome">
      <div class="menu">
        <div class="menu-logo">
          <img src="/images/logos/Gerb.png" alt="" />

          <p>Министерство информационной политики Липецкой области</p>
        </div>

        <div class="icon-buttons">
          <button class="buttonPrimary">
            <img src="/images/icons/Vector.png" alt="/\" />
          </button>
          <button class="buttonPrimary">
            <img src="/images/icons/Vector.png" alt="/\" />
          </button>
          <button class="internet-pr">Интернет приемная</button>
        </div>
      </div>

      <div class="nav-menu" ref="navMenu">
        <div class="open-item">
          <button
            class="nav-menu-item"
            :class="{ 'is-open': isActivityOpen }"
            @click="
              isActivityOpen = !isActivityOpen;
              isDocumentsOpen = false;
            "
          >
            Деятельность
            <span class="chevron">
              <img src="/images/icons/Vector-2.png" alt="V" />
            </span>
          </button>

          <div v-if="isActivityOpen" class="dropdown">
            <div class="dropdown-elements">
              <a href="#">О министерстве</a>
              <a href="#">Функции министерства</a>
              <a href="#">Обратная связь для сообщений о фактах коррупции</a>
            </div>
          </div>
        </div>
        <button class="nav-menu-item">Руководство</button>
        <div class="open-item">
          <button
            class="nav-menu-item"
            :class="{ 'is-open': isDocumentsOpen }"
            @click="
              isDocumentsOpen = !isDocumentsOpen;
              isActivityOpen = false;
            "
          >
            Документы
            <span class="chevron">
              <img src="/images/icons/Vector-2.png" alt="V" />
            </span>
          </button>
          <div v-if="isDocumentsOpen" class="dropdown">
            <div class="dropdown-elements">
              <a href="#">Документ</a>
              <a href="#">Документ</a>
              <a href="#">Документ</a>
            </div>
          </div>
        </div>
        <button class="nav-menu-item">Новости</button>
        <button class="nav-menu-item">Конкурсы</button>
        <button class="nav-menu-item">Учреждения</button>
        <button class="nav-menu-item">Контакты</button>
      </div>

      <section class="hero">
        <div class="slider">
          <Transition name="slide" mode="out-in">
            <img
              v-if="gallery.length"
              :key="currentSlide"
              class="slider-image"
              :src="gallery[currentSlide]"
              alt="Фотография министерства"
            />
          </Transition>

          <div class="ministry-card">
            <div class="ministry-logo">
              <img src="/images/logos/Gerb-color.png" alt="" />
            </div>

            <p>Министерство информационной политики Липецкой области</p>
          </div>

          <div class="contacts-card">
            <div class="contact-address">
              <span>Адрес:</span>
              <p>398000, г. Липецк, пл. Ленина-Соборная, 1</p>
            </div>

            <div class="contacts-details">
              <div>
                <span>Телефон:</span>
                <p>+7 (4742) 22-85-07</p>
              </div>

              <div>
                <span>Почта:</span>
                <p>pld@admlr.lipetsk.ru</p>
              </div>
            </div>
          </div>

          <div class="slider-pagination">
            <button
              v-for="(photo, index) in gallery"
              :key="index"
              type="button"
              :class="{ active: index === currentSlide }"
              @click="selectSlide(index)"
            ></button>
          </div>
        </div>
      </section>
    </section>
  </body>
</template>

<style scoped>
.welcome {
  width: 100%;
  padding-right: 80px;
  padding-left: 80px;
  padding-bottom: 80px;
}

.hero {
  padding: 80px 0px;
}

.menu {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.menu-logo {
  max-width: 317px;
  display: flex;
  flex-direction: row;
  gap: 12px;
  align-items: center;
}

.menu-logo img {
  width: 40px;
  height: 50px;
}

.buttonPrimary {
  width: 38px;
  height: 38px;
  border-radius: 9999px;
  padding: 8px;
  gap: 8px;
  border: none;
}

.internet-pr {
  width: 182px;
  height: 40px;
  gap: 8px;
  opacity: 1;
  padding: 8px 16px;
  border-radius: 9999px;
  background-color: #155dfc;
  border: none;
  color: white;
  font-size: 16px;
}

.icon-buttons {
  display: flex;
  align-items: center;
  padding-bottom: 16px;
  padding-top: 16px;
  gap: 8px;
}

.nav-menu {
  display: flex;
  width: 100%;
  height: 40px;
  justify-content: space-between;
}

.open-item {
  position: relative;
}

.nav-menu-item {
  display: flex;
  align-items: center;
  gap: 8px;
  background: transparent;
  border: none;
  padding: 8px 0;
  font-weight: 400;
  font-size: 16px;
  line-height: 24px;
  cursor: pointer;
}

.nav-menu-item:hover {
  color: #155dfc;
}

.chevron {
  display: flex;
  align-items: center;
}

.chevron img {
  transition:
    transform 0.2s ease,
    filter 0.2s ease;
}

.nav-menu-item.is-open .chevron img {
  transform: rotate(180deg);
  filter: brightness(0) saturate(100%) invert(27%) sepia(96%) saturate(3000%)
    hue-rotate(210deg);
}

.dropdown {
  position: absolute;
  top: 100%;
  left: 0;
  z-index: 10;

  display: flex;
  flex-direction: column;
  gap: 16px;

  padding: 16px;

  background-color: white;
  border-radius: 8px;
}

.dropdown-elements {
  width: 300px;
  display: flex;
  flex-direction: column;
}

.dropdown a {
  color: #172b3a;
  text-decoration: none;
  font-size: 14px;
  font-weight: 400;
  line-height: 20px;
  padding: 8px 12px;
  gap: 8px;
}

.dropdown a:hover {
  color: #155dfc;
}

.slider {
  position: relative;
  width: 100%;
  height: 650px;
  overflow: hidden;
  border-radius: 12px;
  background-color: #dce3e7;
}

.slider-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.ministry-card,
.contacts-card {
  position: absolute;
  bottom: 18px;
  background-color: white;
  border-radius: 8px;
  padding: 16px;
}

.ministry-card {
  left: 18px;
  display: flex;
  align-items: center;
  gap: 16px;
  max-width: 300px;
}

.ministry-logo {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 64px;
  height: 64px;
  flex-shrink: 0;
  background-color: #f0f2f4;
  border-radius: 6px;
  font-size: 12px;
}

.ministry-logo img {
  width: 54.053043365478516;
  height: 66.94694519042969;
  opacity: 1;
}

.ministry-card p {
  font-size: 16px;
  line-height: 1.3;
}

.contacts-card {
  right: 18px;
  width: 300px;
}

.contacts-card span {
  display: block;
  margin-bottom: 5px;
  color: #92999e;
  font-size: 12px;
}

.contacts-card p {
  font-size: 12px;
}

.contacts-details {
  display: flex;
  justify-content: space-between;
  gap: 12px;
  margin-top: 12px;
}

.slider-pagination {
  position: absolute;
  bottom: 18px;
  left: 50%;
  display: flex;
  gap: 6px;
  transform: translateX(-50%);
}

.slider-pagination button {
  width: 12px;
  height: 4px;
  padding: 0;
  border: none;
  border-radius: 4px;
  background-color: rgba(255, 255, 255, 0.6);
  cursor: pointer;
}

.slide-enter-active,
.slide-leave-active {
  transition: opacity 0.5s ease;
}

.slide-enter-from,
.slide-leave-to {
  opacity: 0;
}

.slider-pagination button.active {
  width: 26px;
  background-color: white;
}
</style>
