<template>
  <div @touchmove.prevent id="login" :class="{ recaptcha: recaptcha }">
    <form>
      <img :src="logoURL" alt="File Browser" />
      <h1>
        {{ $t("repeater.dayDayUp") }}
      </h1>
      <div v-if="error !== ''" class="wrong">{{ error }}</div>
      <div
        style="
          display: flex;
          justify-content: space-between;
          margin: 0 0 8px 0;
          gap: 5px;
        "
      >
        <span
          style="
            padding: 10px 20px;
            background-color: white;
            cursor: pointer;
            width: 50%;
            text-align: center;
          "
          :style="{
            border:
              isReminder ||
              isMistakeBook ||
              isWordReciter ||
              isReading ||
              isMindmap
                ? '1px solid #efefef'
                : '1px solid #2196f3',
          }"
          @click="clickRepeater"
        >
          {{ $t("repeater.nameRepeater") }}
        </span>
        <span
          style="
            padding: 10px 20px;
            background-color: white;
            cursor: pointer;
            width: 50%;
            text-align: center;
          "
          :style="{
            border: !isMistakeBook ? '1px solid #efefef' : '1px solid #2196f3',
          }"
          @click="clickMistakeBook"
        >
          {{ $t("reminder.nameMistakeBook") }}
        </span>
      </div>
      <div
        style="
          display: flex;
          justify-content: space-between;
          margin: 0 0 8px 0;
          gap: 5px;
        "
      >
        <span
          style="
            padding: 10px 20px;
            background-color: white;
            cursor: pointer;
            width: 50%;
            text-align: center;
          "
          :style="{
            border: !isWordReciter ? '1px solid #efefef' : '1px solid #2196f3',
          }"
          @click="clickWordReciter"
        >
          {{ $t("reminder.nameWordReciter") }}
        </span>
        <span
          style="
            padding: 10px 20px;
            background-color: white;
            cursor: pointer;
            width: 50%;
            text-align: center;
          "
          :style="{
            border: !isReminder ? '1px solid #efefef' : '1px solid #2196f3',
          }"
          @click="clickReminder"
        >
          {{ $t("reminder.nameReminder") }}
        </span>
      </div>
      <div
        style="
          display: flex;
          justify-content: space-between;
          margin: 0 0 8px 0;
          gap: 5px;
        "
      >
        <span
          style="
            padding: 10px 20px;
            background-color: white;
            cursor: pointer;
            width: 50%;
            text-align: center;
          "
          :style="{
            border: isReading ? '1px solid #2196f3' : '1px solid #efefef',
          }"
          @click="clickReading"
        >
          {{ $t("login.readingDayDayUp") }}
        </span>
        <span
          style="
            padding: 10px 20px;
            background-color: white;
            cursor: pointer;
            width: 50%;
            text-align: center;
          "
          :style="{
            border: isMindmap ? '1px solid #2196f3' : '1px solid #efefef',
          }"
          @click="clickMindmap"
        >
          {{ $t("login.mindmap") }}
        </span>
      </div>
      <input
        :disabled="allowOffline && !firstLogin"
        class="input input--block"
        type="text"
        autocapitalize="off"
        v-model="username"
        :placeholder="$t('login.username')"
      />
      <input
        :disabled="allowOffline && !firstLogin"
        class="input input--block"
        type="password"
        v-model="password"
        :placeholder="$t('login.password')"
      />
      <input
        class="input input--block"
        v-if="createMode"
        type="password"
        v-model="passwordConfirm"
        :placeholder="$t('login.passwordConfirm')"
      />

      <div
        v-if="!createMode"
        style="
          text-align: justify;
          text-align-last: left;
          padding: 1em 0;
          cursor: default;
        "
        :style="{
          color: firstLogin ? 'lightblue' : 'black',
        }"
      >
        <input :disabled="firstLogin" type="checkbox" v-model="allowOffline" />
        {{ $t("repeater.allowOfflineL") }}
      </div>

      <div v-if="recaptcha" id="recaptcha"></div>
      <button class="button button--block" @click="submit">
        {{ createMode ? $t("login.signup") : $t("login.submit") }}
      </button>

      <select
        v-model="selectedApp"
        @change="onAppChange"
        class="input input--block"
        style="margin-top: 8px"
      >
        <option value="">{{ $t("login.singleLineVersion") }}</option>
        <option :value="`${staticURL}/f.html`">
          {{ $t("login.pdjIpaPhonics") }}
        </option>
        <option :value="`${staticURL}/a.html`">
          {{ $t("login.pdjCalcDayDayUp") }}
        </option>
        <option :value="`${staticURL}/b.html`">
          {{ $t("login.pdjReadingDayDayUp") }}
        </option>
        <option :value="`${staticURL}/c.html`">
          {{ $t("login.pdjMindmap") }}
        </option>
      </select>

      <p @click="toggleMode" v-if="signup">
        {{
          createMode ? $t("login.loginInstead") : $t("login.createAnAccount")
        }}
      </p>
    </form>
    <div style="position: fixed; bottom: 1em; right: 1em">
      <button
        v-if="!firstLogin || !noCachedMedia || !noCachedOther"
        class="action"
        @click="cleanUp"
        :title="$t('repeater.cleanCache')"
      >
        <i style="color: red; font-size: 1.5em" class="material-icons"
          >delete</i
        >
      </button>
      <button class="action" @click="openHelp">
        <i style="color: red; font-size: 1.5em" class="material-icons">help</i>
      </button>
    </div>
    <p
      v-if="isCleanedUp"
      style="
        color: red;
        position: fixed;
        text-align: center;
        z-index: 1011;
        left: 50%;
        transform: translate(-50%, 0);
        bottom: 1.5em;
      "
    >
      {{ $t("repeater.cleanCacheDone") }}
    </p>
    <div
      v-if="showCleanUp"
      style="
        background-color: gray;
        overflow-y: auto;
        color: white;
        z-index: 1010;
        display: flex;
        flex-direction: column;
        position: fixed;
        padding: 0 1em;
        max-width: 25em;
        width: 90%;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        border-radius: 10px;
      "
      :style="{
        height: isMobile ? '80%' : '65%',
      }"
    >
      <div style="color: white; padding: 1em 0">
        <input :disabled="firstLogin" type="checkbox" v-model="cleanAccount" />
        {{ $t("repeater.cleanAccount") }}
      </div>
      <div style="color: white; padding: 1em 0">
        <input :disabled="noCachedMedia" type="checkbox" v-model="cleanMedia" />
        {{ $t("repeater.cleanMedia") }}
      </div>
      <div style="color: white; padding: 1em 0">
        <input
          :disabled="noCachedOther"
          type="checkbox"
          v-model="cleanSrtandSettings"
        />
        {{ $t("repeater.cleanSrtandSettings") }}
      </div>
      <div style="color: white; padding: 1em 0">
        {{ $t("repeater.cleanAlert") }}
      </div>
      <div style="flex-grow: 1"></div>
      <div
        style="
          display: flex;
          justify-content: space-around;
          padding-bottom: 2em;
        "
      >
        <button @click="cleanUpNow">
          {{ $t("buttons.ok") }}
        </button>
        <button @click="cleanUpClose">
          {{ $t("buttons.cancel") }}
        </button>
      </div>
    </div>
    <div
      v-if="showHelp"
      @click.self="showHelp = false"
      @touchmove.stop
      style="
        position: fixed;
        inset: 0;
        background-color: rgba(0, 0, 0, 0.45);
        z-index: 1012;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 1em;
      "
    >
      <div
        style="
          background-color: white;
          color: #333;
          border-radius: 10px;
          max-width: 34em;
          width: 100%;
          max-height: 82%;
          display: flex;
          flex-direction: column;
          overflow: hidden;
        "
      >
        <div
          style="
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0.8em 1em;
            border-bottom: 1px solid #eee;
          "
        >
          <strong>{{ $t("login.instructions") }}</strong>
          <span
            style="cursor: pointer; font-size: 1.4em; line-height: 1"
            @click="showHelp = false"
            >×</span
          >
        </div>
        <div
          style="
            padding: 1em;
            overflow-y: auto;
            white-space: pre-wrap;
            word-break: break-word;
            line-height: 1.7;
            font-size: 14px;
            user-select: text;
            -webkit-user-select: text;
          "
          v-text="helpText"
        ></div>
        <div
          style="
            padding: 0.8em 1em;
            border-top: 1px solid #eee;
            text-align: right;
          "
        >
          <button @click="showHelp = false">{{ $t("buttons.ok") }}</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import * as auth from "@/utils/auth";
import localforage from "localforage";
import {
  logoURL,
  recaptcha,
  recaptchaKey,
  signup,
  staticURL,
} from "@/utils/constants";

export default {
  name: "login",
  computed: {
    signup: () => signup,
    logoURL: () => logoURL,
    staticURL: () => staticURL,
    helpText: function () {
      return this.$t("login.helpText");
    },
  },
  data: function () {
    return {
      createMode: false,
      error: "",
      username: window.localStorage.getItem("line1") || "demo",
      password: window.localStorage.getItem("line2") || "repeater",
      recaptcha: recaptcha,
      passwordConfirm: "",
      allowOffline: Number(window.localStorage.getItem("isOffline")) == 1,
      isReminder: Number(window.localStorage.getItem("isReminder")) == 1,
      isWordReciter: Number(window.localStorage.getItem("isWordReciter")) == 1,
      isMistakeBook: Number(window.localStorage.getItem("isMistakeBook")) == 1,
      isReading: Number(window.localStorage.getItem("isReading")) == 1,
      isMindmap: Number(window.localStorage.getItem("isMindmap")) == 1,
      firstLogin: window.localStorage.getItem("lastRawToken") == null,
      noCachedMedia: false,
      noCachedOther: false,
      isCleanedUp: false,
      cleanAccount: false,
      cleanMedia: false,
      cleanSrtandSettings: false,
      showCleanUp: false,
      showHelp: false,
      selectedApp: "",
    };
  },

  watch: {
    allowOffline: function () {
      if (this.allowOffline) window.localStorage.setItem("isOffline", 1);
      else window.localStorage.setItem("isOffline", 0);
    },
    username() {
      window.localStorage.setItem("line1", this.username);
    },
    password() {
      window.localStorage.setItem("line2", this.password);
    },
    isReminder() {
      if (this.isReminder) window.localStorage.setItem("isReminder", 1);
      else window.localStorage.setItem("isReminder", 0);
    },
    isMistakeBook() {
      if (this.isMistakeBook) window.localStorage.setItem("isMistakeBook", 1);
      else window.localStorage.setItem("isMistakeBook", 0);
    },
    isWordReciter() {
      if (this.isWordReciter) window.localStorage.setItem("isWordReciter", 1);
      else window.localStorage.setItem("isWordReciter", 0);
    },
    isReading() {
      if (this.isReading) window.localStorage.setItem("isReading", 1);
      else window.localStorage.setItem("isReading", 0);
    },
    isMindmap() {
      if (this.isMindmap) window.localStorage.setItem("isMindmap", 1);
      else window.localStorage.setItem("isMindmap", 0);
    },
  },

  mounted() {
    // 移动端加载/刷新后，浏览器可能自动聚焦到第一个输入框（用户名）并弹出软键盘，
    // 这里在渲染完成后主动失焦，避免一进登录页就弹键盘。
    this.$nextTick(() => {
      const active = document.activeElement;
      if (active && active.tagName === "INPUT" && this.$el.contains(active)) {
        active.blur();
      }
    });

    this.loadBaiDuTJScript();
    setTimeout(() => {
      this.pageView();
    }, 500);

    if (!window.localStorage.getItem("isOffline"))
      window.localStorage.setItem("isOffline", 0);
    if (!window.localStorage.getItem("lastRawToken")) this.allowOffline = false;
    if (!recaptcha) return;

    window.grecaptcha.ready(function () {
      window.grecaptcha.render("recaptcha", {
        sitekey: recaptchaKey,
      });
    });
  },
  methods: {
    onAppChange() {
      if (this.selectedApp) {
        const url = this.selectedApp;
        window.localStorage.setItem("selectedApp", url);
        // 手机浏览器会拦截 change 事件里的 window.open，改为同标签页跳转
        window.location.href = url;
        this.selectedApp = "";
      }
    },
    cleanUp() {
      this.showCleanUp = true;
    },
    openHelp() {
      this.showHelp = true;
    },
    cleanUpNow() {
      if (this.cleanSrtandSettings) {
        var temp01 = window.localStorage.getItem("isOffline");
        var temp02 = window.localStorage.getItem("lastRawToken");
        var temp05 = window.localStorage.getItem("line1");
        var temp06 = window.localStorage.getItem("line2");
        var temp03 = window.localStorage.getItem("cKeys");
        var temp04 = window.localStorage.getItem("hasCachedAttach");
        window.localStorage.clear();
        if (!this.firstLogin) {
          window.localStorage.setItem("isOffline", temp01);
          window.localStorage.setItem("lastRawToken", temp02);
          window.localStorage.setItem("line1", temp05);
          window.localStorage.setItem("line2", temp06);
        }
        if (!this.cleanMedia) {
          window.localStorage.setItem("cKeys", temp03);
          window.localStorage.setItem("hasCachedAttach", temp04);
        }
        this.noCachedOther = true;
        this.cleanSrtandSettings = false;
      }
      if (this.cleanMedia) {
        this.cacheCleanUp();
        this.cleanMedia = false;
      }
      if (this.cleanAccount) {
        window.localStorage.removeItem("isOffline");
        this.allowOffline = false;
        window.localStorage.removeItem("lastRawToken");
        this.username = "";
        this.password = "";
        this.firstLogin = true;
        this.cleanAccount = false;
      }
      if (this.isReminder) this.clickReminder();
      else if (this.isMistakeBook) this.clickMistakeBook();
      else if (this.isWordReciter) this.clickWordReciter();
      else if (this.isReading) this.clickReading();
      else if (this.isMindmap) this.clickMindmap();
      else this.clickRepeater();
      this.showResult();
      this.showCleanUp = false;
    },

    loadBaiDuTJScript() {
      if (document.getElementById("baidu-tongji-script")) return;
      window._hmt = window._hmt || [];
      const hm = document.createElement("script");
      hm.id = "baidu-tongji-script";
      hm.src = "https://hm.baidu.com/hm.js?8cd25f4a6ff603e61707fa049681a149";
      const s = document.getElementsByTagName("script")[0];
      s.parentNode.insertBefore(hm, s);
    },

    pageView() {
      if (window._hmt) {
        window._hmt.push(["_trackPageview", "/login"]);
      }
    },

    cacheCleanUp() {
      var vm = this;
      localforage
        .clear()
        .then(function () {
          window.localStorage.removeItem("cKeys");
          window.localStorage.removeItem("hasCachedAttach");
          vm.noCachedMedia = true;
        })
        .catch(function (err) {
          console.log(err);
        });
    },
    cleanUpClose() {
      this.cleanAccount = false;
      this.cleanMedia = false;
      this.cleanSrtandSettings = false;
      this.showCleanUp = false;
    },

    clickRepeater() {
      this.isReminder = false;
      this.isMistakeBook = false;
      this.isWordReciter = false;
      this.isReading = false;
      this.isMindmap = false;
    },

    clickReminder() {
      this.isReminder = true;
      this.isMistakeBook = false;
      this.isWordReciter = false;
      this.isReading = false;
      this.isMindmap = false;
    },

    clickMistakeBook() {
      this.isReminder = false;
      this.isMistakeBook = true;
      this.isWordReciter = false;
      this.isReading = false;
      this.isMindmap = false;
    },
    clickWordReciter() {
      this.isReminder = false;
      this.isMistakeBook = false;
      this.isWordReciter = true;
      this.isReading = false;
      this.isMindmap = false;
    },
    clickReading() {
      this.isReminder = false;
      this.isMistakeBook = false;
      this.isWordReciter = false;
      this.isReading = true;
      this.isMindmap = false;
    },
    clickMindmap() {
      this.isReminder = false;
      this.isMistakeBook = false;
      this.isWordReciter = false;
      this.isReading = false;
      this.isMindmap = true;
    },

    showResult() {
      this.isCleanedUp = true;
      setTimeout(() => {
        this.isCleanedUp = false;
      }, 2000);
    },
    toggleMode() {
      this.createMode = !this.createMode;
      if (this.createMode) this.allowOffline = false;
    },
    async submit(event) {
      event.preventDefault();
      event.stopPropagation();

      let redirect = this.$route.query.redirect;
      if (redirect === "" || redirect === undefined || redirect === null) {
        redirect = "/files/";
      }

      let captcha = "";
      if (recaptcha) {
        captcha = window.grecaptcha.getResponse();

        if (captcha === "") {
          this.error = this.$t("login.wrongCredentials");
          return;
        }
      }

      if (this.createMode) {
        if (this.password !== this.passwordConfirm) {
          this.error = this.$t("login.passwordsDontMatch");
          return;
        }
      }

      try {
        if (this.createMode) {
          await auth.signup(this.username, this.password);
        }

        await auth.login(this.username, this.password, captcha);
        if (this.isWordReciter) this.$router.push("/files-WordReciter");
        else if (this.isReminder) this.$router.push("/files-Reminder");
        else if (this.isMistakeBook) this.$router.push("/files-MistakeBook");
        else if (this.isReading) this.$router.push("/files-Reading");
        else if (this.isMindmap) this.$router.push("/files-Mindmap");
        else this.$router.push({ path: redirect });
      } catch (e) {
        if (e.message == 409) {
          this.error = this.$t("login.usernameTaken");
        } else {
          this.error = this.$t("login.wrongCredentials");
        }
      }
    },
  },
};
</script>
