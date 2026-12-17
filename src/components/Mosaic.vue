<template>
  <p v-if="loading">Now Loading...</p>
  <div v-else>
    <img src="/original.jpg" :class="getOriginalImageClass()" />
    <!-- vue-image-zoomer 2 はルート要素に class を引き継がないため、ラッパーで透明度を切り替える -->
    <div :class="showOriginal ? 'trans hide' : 'trans show'">
      <vue-image-zoomer
        zoom="/mosaic.png"
        regular="/thumb.jpg"
        :zoom-amount="7"
        click-zoom
        :img-class="getImageClass()"
      />
    </div>

    <div v-if="isMobile" class="buttons-mobile">
      <v-btn @click="showOriginal = !showOriginal" color="pink-lighten-1" class="mx-1" icon size="large">
        <v-icon color="white" :icon="mdiSync" />
      </v-btn>
      <v-menu location="top end" content-class="buttons-menu">
        <template v-slot:activator="{ props }">
          <v-btn v-bind="props" color="pink-lighten-1" class="mx-1" icon size="large">
            <v-icon color="white" :icon="mdiDotsVertical" />
          </v-btn>
        </template>
        <div>
          <v-btn
            @click="showMessages = true"
            color="pink-lighten-1"
            class="my-1 ml-auto text-white d-block"
            size="large"
            height="auto"
          >
            Message/arts
            <br />メッセージ/アート
          </v-btn>
          <v-btn
            @click="showCredits = true"
            color="pink-lighten-1"
            class="my-1 ml-auto text-white d-block"
            size="large"
            height="auto"
          >
            Credits
            <br />クレジット
          </v-btn>
        </div>
      </v-menu>
    </div>
    <div v-else class="buttons">
      <v-btn
        @click="showOriginal = !showOriginal"
        color="pink-lighten-1"
        class="mx-1 text-white"
        size="large"
        height="auto"
      >
        Switch
        <br />切り替え
      </v-btn>
      <v-btn @click="showMessages = true" color="pink-lighten-1" class="mx-1 text-white" size="large" height="auto">
        Message/arts
        <br />メッセージ/アート
      </v-btn>
      <v-btn @click="showCredits = true" color="pink-lighten-1" class="mx-1 text-white" size="large" height="auto">
        Credits
        <br />クレジット
      </v-btn>
    </div>

    <v-overlay v-model="showMessages" opacity=".6" theme="dark" class="align-center justify-center" content-class="text-center text-white">
      <Messages />
      <v-btn
        @click="showMessages = false"
        color="pink-lighten-1"
        class="ma-2 text-white"
        size="large"
      >Close</v-btn>
    </v-overlay>

    <v-overlay v-model="showCredits" opacity=".6" theme="dark" class="align-center justify-center" content-class="text-center text-white">
      <Credits />
      <v-btn
        @click="showCredits = false"
        color="pink-lighten-1"
        class="ma-2 text-white"
        size="large"
      >Close</v-btn>
    </v-overlay>
  </div>
</template>

<script>
import { mdiDotsVertical, mdiSync } from "@mdi/js";
import { VueImageZoomer } from "vue-image-zoomer";
import "vue-image-zoomer/dist/style.css";
import Messages from "@/components/Messages.vue";
import Credits from "@/components/Credits.vue";

export default {
  components: {
    VueImageZoomer,
    Messages,
    Credits
  },
  data() {
    return {
      loading: true,
      showOriginal: true,
      showMessages: false,
      showCredits: false,
      fillHeight: true,
      isMobile: false,
      mdiSync,
      mdiDotsVertical
    };
  },
  mounted() {
    const app = document.getElementById("app");
    window.addEventListener("resize", this.onResize);
    this.onResize();

    window.onload = () => {
      this.loading = false;
      setTimeout(() => {
        this.showOriginal = false;
      }, 2000);

      app.onwheel = this.onWheel;

      if (this.isMobile) {
        const scroll = setInterval(() => {
          app.scrollLeft += 5;
          if (app.scrollLeft >= 250) clearInterval(scroll);
        }, 20);
      }
    };
  },
  beforeUnmount() {
    window.removeEventListener("resize", this.onResize);
  },
  methods: {
    getImageClass() {
      if (this.fillHeight) return "image-h";
      return "image-w";
    },
    getOriginalImageClass() {
      if (this.fillHeight) {
        if (this.showOriginal) return "image-h trans show";
        return "image-h trans hide";
      } else {
        if (this.showOriginal) return "image-w trans show";
        return "image-w trans hide";
      }
    },
    onResize() {
      this.fillHeight = window.innerWidth / 16 < window.innerHeight / 9;
      this.isMobile = window.innerWidth < 800;
      document.documentElement.style.setProperty(
        "--vh",
        `${window.innerHeight}px`
      );
      document.documentElement.style.setProperty(
        "--vw",
        `${window.innerWidth}px`
      );
    },
    onWheel(event) {
      if (!this.showMessages && !this.showCredits)
        document.getElementById("app").scrollLeft += event.deltaY;
    }
  }
};
</script>

<style>
.v-application__wrap {
  min-height: 100vh !important;
  min-height: var(--vh, 1vh) !important;
}

.image-w {
  width: 100vw;
  width: var(--vw, 1vw);
}

.image-h {
  height: 100vh;
  height: var(--vh, 1vh);
  /* width: calc(100vh * (16 / 9)); */
}

.trans {
  display: block;
  position: absolute;
}

.show {
  opacity: 1;
  transition: opacity 2s;
}

.hide {
  opacity: 0;
  transition: opacity 2s;
}

.buttons {
  position: fixed;
  /* top: calc(100vh - 70px);
  left: max(100vw - 425px, 1px); */
  right: 20px;
  bottom: 20px;
}

.buttons-mobile {
  position: fixed;
  right: 5px;
  bottom: 5px;
}

.buttons-menu {
  box-shadow: none !important;
}
</style>