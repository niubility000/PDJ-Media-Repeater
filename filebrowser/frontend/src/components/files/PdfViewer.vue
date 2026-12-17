<template>
  <div
    class="pdf-viewer"
    :data-tool="tool"
    @mousedown.stop
    @mouseup.stop
    @touchstart.stop
    @touchend.stop
  >
    <div v-if="status === 'loading'" class="pdf-status">
      <div class="pdf-spinner">
        <div class="bounce1"></div>
        <div class="bounce2"></div>
        <div class="bounce3"></div>
      </div>
      <p>{{ $t("pdfToolbar.loading") }}</p>
    </div>

    <div v-else-if="status === 'error'" class="pdf-status">
      <i class="material-icons">report_problem</i>
      <p>{{ $t("pdfToolbar.loadError") }}</p>
      <p class="pdf-status-hint">{{ errorMessage }}</p>
      <div class="pdf-status-actions">
        <a
          class="pdf-status-button"
          :href="fileUrl"
          target="_blank"
          rel="noopener"
        >
          <i class="material-icons">open_in_new</i>
          <span>{{ $t("buttons.openFile") }}</span>
        </a>
        <a class="pdf-status-button" :href="downloadUrl">
          <i class="material-icons">file_download</i>
          <span>{{ $t("buttons.download") }}</span>
        </a>
      </div>
    </div>

    <template v-else>
      <div class="pdf-scroll" ref="scroll" @scroll="handleScroll">
        <div
          v-for="p in pages"
          :key="p.num"
          class="pdf-page"
          :data-num="p.num"
          :style="{
            width: p.w * curScale + 'px',
            height: p.h * curScale + 'px',
          }"
        >
          <canvas class="pdf-canvas"></canvas>
          <svg
            class="pdf-layer"
            :viewBox="'0 0 ' + p.w + ' ' + p.h"
            preserveAspectRatio="none"
            :style="{
              pointerEvents: tool === 'none' ? 'none' : 'auto',
              touchAction: tool === 'none' ? 'auto' : 'none',
            }"
            @pointerdown="onPointerDown($event, p)"
            @pointermove="onPointerMove"
            @pointerup="onPointerUp"
            @pointercancel="onPointerUp"
            @click="onLayerClick($event, p)"
          >
            <g
              v-for="ann in pageAnnotations(p.num)"
              :key="ann.id"
              :data-id="ann.id"
              :data-num="p.num"
              :data-type="ann.type"
              class="pdf-ann"
              :style="
                ann.type === 'text' || ann.type === 'note'
                  ? 'pointer-events: auto'
                  : ''
              "
            >
              <rect
                v-if="ann.type === 'text'"
                v-bind="textHitBox(ann)"
                class="pdf-ann-hit"
                fill="transparent"
                :stroke="
                  textEdit && textEdit.editId === ann.id ? ann.color : 'none'
                "
                :stroke-width="textEdit && textEdit.editId === ann.id ? 0.8 : 0"
                stroke-dasharray="3 2"
              />
              <polyline
                v-if="ann.type === 'pen'"
                :points="penPoints(ann.points)"
                fill="none"
                :stroke="ann.color"
                :stroke-width="ann.width"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
              <circle
                v-else-if="ann.type === 'penDot'"
                :cx="ann.x"
                :cy="ann.y"
                :r="ann.width / 2"
                :fill="ann.color"
              />
              <rect
                v-else-if="ann.type === 'rect'"
                :x="ann.x"
                :y="ann.y"
                :width="ann.w"
                :height="ann.h"
                fill="none"
                :stroke="ann.color"
                :stroke-width="ann.width"
              />
              <rect
                v-else-if="ann.type === 'highlight'"
                :x="ann.x"
                :y="ann.y"
                :width="ann.w"
                :height="ann.h"
                :fill="ann.color"
                fill-opacity="0.35"
                stroke="none"
              />
              <text
                v-else-if="ann.type === 'text'"
                :x="ann.x"
                :y="ann.y"
                :fill="ann.color"
                :font-size="ann.size"
                dominant-baseline="hanging"
              >
                <tspan
                  v-for="(line, i) in textLines(ann)"
                  :key="i"
                  :x="ann.x"
                  :dy="i === 0 ? 0 : ann.size * 1.25"
                >
                  {{ line }}
                </tspan>
              </text>
              <g
                v-else-if="ann.type === 'note'"
                class="pdf-note"
                style="pointer-events: auto"
              >
                <rect
                  :x="ann.x"
                  :y="ann.y"
                  :width="ann.size"
                  :height="ann.size"
                  rx="2"
                  :fill="ann.color"
                  :stroke="openNoteId === ann.id ? '#ffffff' : 'none'"
                  :stroke-width="openNoteId === ann.id ? 1.5 : 0"
                />
                <path :d="noteFoldPath(ann)" fill="rgba(0, 0, 0, 0.3)" />
                <line
                  v-for="(n, i) in 3"
                  :key="'l' + i"
                  :x1="ann.x + ann.size * 0.22"
                  :y1="ann.y + ann.size * (0.32 + i * 0.18)"
                  :x2="ann.x + ann.size * (i === 2 ? 0.6 : 0.78)"
                  :y2="ann.y + ann.size * (0.32 + i * 0.18)"
                  stroke="#ffffff"
                  :stroke-width="ann.size * 0.07"
                  stroke-linecap="round"
                />
              </g>
            </g>
            <path
              v-if="noteDraft && noteDraft.num === p.num"
              class="pdf-note"
              :d="noteDraftPath(noteDraft)"
              :fill="noteDraft.color"
              style="pointer-events: none"
            />
          </svg>
          <input
            v-if="textEdit && textEdit.num === p.num"
            class="pdf-text-input"
            :style="textInputStyle"
            :placeholder="$t('pdfToolbar.textPlaceholder')"
            v-model="textEdit.value"
            @keydown.enter.prevent="commitText"
            @keydown.esc.prevent="cancelText"
            @blur="commitText"
          />
          <div
            v-if="noteDraft && noteDraft.num === p.num"
            class="pdf-note-bubble pdf-note-bubble--edit"
            :style="noteBubbleStyle(noteDraft, p)"
          >
            <textarea
              class="pdf-note-input"
              rows="3"
              :placeholder="$t('pdfToolbar.notePlaceholder')"
              v-model="noteDraft.text"
              @keydown.esc.prevent="cancelNote"
              @keydown.enter.ctrl.prevent="commitNote"
              @keydown.enter.meta.prevent="commitNote"
            ></textarea>
            <div class="pdf-note-actions">
              <button
                class="pdf-note-btn"
                @mousedown.prevent
                @click="cancelNote"
              >
                {{ $t("buttons.cancel") }}
              </button>
              <button
                class="pdf-note-btn primary"
                @mousedown.prevent
                @click="commitNote"
              >
                {{ $t("pdfToolbar.noteDone") }}
              </button>
            </div>
          </div>
          <div
            v-else-if="openNote && openNote.num === p.num"
            class="pdf-note-bubble"
            :style="noteBubbleStyle(openNote, p)"
          >
            <div class="pdf-note-text">{{ openNote.text }}</div>
            <button
              class="pdf-note-close"
              :title="$t('buttons.close')"
              :aria-label="$t('buttons.close')"
              @click="openNoteId = null"
            >
              <i class="material-icons">close</i>
            </button>
          </div>
        </div>
      </div>

      <div class="pdf-toolbar">
        <div class="pdf-group">
          <button
            v-for="t in tools"
            :key="t.name"
            class="pdf-tool"
            :class="{ active: tool === t.name }"
            :title="$t(t.title)"
            :aria-label="$t(t.title)"
            @click="setTool(t.name)"
          >
            <i class="material-icons">{{ t.icon }}</i>
          </button>
        </div>

        <template v-if="tool !== 'none' && tool !== 'eraser'">
          <span class="pdf-sep"></span>
          <div class="pdf-group">
            <button
              v-for="c in colors"
              :key="c"
              class="pdf-color"
              :class="{ active: color === c }"
              :style="{ background: c }"
              :title="c"
              :aria-label="c"
              @click="color = c"
            ></button>
          </div>
          <span class="pdf-sep"></span>
          <div class="pdf-group">
            <button
              v-for="w in strokeWidths"
              :key="w"
              class="pdf-width"
              :class="{ active: strokeWidth === w }"
              :title="$t('pdfToolbar.width')"
              :aria-label="$t('pdfToolbar.width')"
              @click="strokeWidth = w"
            >
              <span
                :style="{ width: w * 2 + 'px', height: w * 2 + 'px' }"
              ></span>
            </button>
          </div>
        </template>

        <span class="pdf-sep"></span>
        <div class="pdf-group">
          <button
            class="pdf-tool"
            :disabled="history.length === 0"
            :title="$t('pdfToolbar.undo')"
            :aria-label="$t('pdfToolbar.undo')"
            @click="undo"
          >
            <i class="material-icons">undo</i>
          </button>
          <button
            class="pdf-tool"
            :disabled="pageAnnotationCount(curPage) === 0"
            :title="$t('pdfToolbar.clearPage')"
            :aria-label="$t('pdfToolbar.clearPage')"
            @click="clearPage"
          >
            <i class="material-icons">delete_sweep</i>
          </button>
        </div>

        <span class="pdf-sep"></span>
        <div class="pdf-group">
          <button
            class="pdf-tool"
            :title="$t('pdfToolbar.zoomOut')"
            :aria-label="$t('pdfToolbar.zoomOut')"
            @click="changeZoom(-1)"
          >
            <i class="material-icons">zoom_out</i>
          </button>
          <button
            class="pdf-zoom"
            :title="$t('pdfToolbar.fitWidth')"
            @click="resetZoom"
          >
            {{ Math.round(zoom * 100) }}%
          </button>
          <button
            class="pdf-tool"
            :title="$t('pdfToolbar.zoomIn')"
            :aria-label="$t('pdfToolbar.zoomIn')"
            @click="changeZoom(1)"
          >
            <i class="material-icons">zoom_in</i>
          </button>
        </div>

        <span class="pdf-sep"></span>
        <div class="pdf-group">
          <button
            class="pdf-tool"
            :disabled="curPage <= 1"
            :title="$t('buttons.previous')"
            :aria-label="$t('buttons.previous')"
            @click="goToPage(curPage - 1)"
          >
            <i class="material-icons">keyboard_arrow_left</i>
          </button>
          <span class="pdf-pageinfo">{{ curPage }} / {{ pages.length }}</span>
          <button
            class="pdf-tool"
            :disabled="curPage >= pages.length"
            :title="$t('buttons.next')"
            :aria-label="$t('buttons.next')"
            @click="goToPage(curPage + 1)"
          >
            <i class="material-icons">keyboard_arrow_right</i>
          </button>
        </div>

        <span class="pdf-sep"></span>
        <div class="pdf-group">
          <button
            class="pdf-tool"
            :title="$t('buttons.download')"
            :aria-label="$t('buttons.download')"
            @click="download"
          >
            <i class="material-icons">file_download</i>
          </button>
          <button
            v-if="canSave"
            class="pdf-tool pdf-save"
            :class="{ dirty: dirty }"
            :disabled="!dirty || saving"
            :title="$t('pdfToolbar.save')"
            :aria-label="$t('pdfToolbar.save')"
            @click="requestSave"
          >
            <i class="material-icons">{{ saving ? "autorenew" : "save" }}</i>
          </button>
        </div>
      </div>

      <div v-if="confirming" class="pdf-mask">
        <div class="pdf-dialog">
          <h3>{{ $t("pdfToolbar.confirmTitle") }}</h3>
          <p>{{ $t("pdfToolbar.confirmText", { name: fileName }) }}</p>
          <div class="pdf-dialog-actions">
            <button class="pdf-dialog-btn grey" @click="confirming = false">
              {{ $t("buttons.cancel") }}
            </button>
            <button class="pdf-dialog-btn red" @click="doSave">
              {{ $t("pdfToolbar.confirmOk") }}
            </button>
          </div>
        </div>
      </div>
    </template>
  </div>
</template>

<script>
import { mapState } from "vuex";
import { files as api } from "@/api";
import throttle from "lodash.throttle";
import * as pdfjsModule from "pdfjs-dist/legacy/build/pdf.js";
import pdfWorkerUrl from "pdfjs-dist/legacy/build/pdf.worker.min.js?url";

const pdfjsLib =
  pdfjsModule && pdfjsModule.getDocument ? pdfjsModule : pdfjsModule.default;

pdfjsLib.GlobalWorkerOptions.workerSrc = pdfWorkerUrl;

const ZOOM_MIN = 0.5;
const ZOOM_MAX = 4;
const ZOOM_STEP = 1.25;

function hexToRgb(hex) {
  const value = String(hex || "#000000").replace("#", "");
  const full =
    value.length === 3
      ? value
          .split("")
          .map((c) => c + c)
          .join("")
      : value;
  const int = parseInt(full, 16) || 0;
  return {
    r: ((int >> 16) & 255) / 255,
    g: ((int >> 8) & 255) / 255,
    b: (int & 255) / 255,
  };
}

let annotationSeed = 0;
function nextId() {
  annotationSeed += 1;
  return `a${Date.now().toString(36)}${annotationSeed}`;
}

function rgbToHex(r, g, b) {
  const to = (v) =>
    Math.max(0, Math.min(255, Math.round(v * 255)))
      .toString(16)
      .padStart(2, "0");
  return `#${to(r)}${to(g)}${to(b)}`;
}

export default {
  name: "pdf-viewer",
  props: {
    file: {
      type: Object,
      required: true,
    },
  },
  data() {
    return {
      status: "loading",
      errorMessage: "",
      pdfDoc: null,
      pdfBytes: null,
      pages: [],
      curScale: 1,
      zoom: 1,
      fitScale: 1,
      curPage: 1,
      tool: "none",
      color: "#e53935",
      strokeWidth: 3,
      fontSize: 15,
      colors: [
        "#e53935",
        "#fb8c00",
        "#fdd835",
        "#43a047",
        "#1e88e5",
        "#000000",
      ],
      strokeWidths: [1.5, 3, 6],
      tools: [
        { name: "none", icon: "pan_tool", title: "pdfToolbar.browse" },
        { name: "pen", icon: "edit", title: "pdfToolbar.pen" },
        { name: "rect", icon: "crop_square", title: "pdfToolbar.rect" },
        { name: "highlight", icon: "highlight", title: "pdfToolbar.highlight" },
        { name: "text", icon: "text_fields", title: "pdfToolbar.text" },
        { name: "note", icon: "sticky_note_2", title: "pdfToolbar.note" },
        { name: "eraser", icon: "delete", title: "pdfToolbar.eraser" },
      ],
      anns: {},
      history: [],
      draft: null,
      textEdit: null,
      noteDraft: null,
      openNoteId: null,
      noteSize: 20,
      noteAuthor: "PDJ 天天向上",
      dirty: false,
      saving: false,
      confirming: false,
      renderedScale: {},
      pendingRenders: {},
      renderTasks: {},
      observer: null,
    };
  },
  computed: {
    ...mapState(["user"]),
    fileName() {
      return this.file.name || "";
    },
    fileUrl() {
      return api.getDownloadURL(this.file, true);
    },
    downloadUrl() {
      return api.getDownloadURL(this.file);
    },
    canSave() {
      return !!(this.user && this.user.perm && this.user.perm.modify);
    },
    textInputStyle() {
      if (!this.textEdit) return {};
      const size = this.textEdit.size || this.fontSize;
      return {
        left: this.textEdit.x * this.curScale + "px",
        top: this.textEdit.y * this.curScale + "px",
        color: this.textEdit.color || this.color,
        fontSize: size * this.curScale + "px",
      };
    },
    openNote() {
      if (!this.openNoteId) return null;
      for (const key of Object.keys(this.anns)) {
        const found = (this.anns[key] || []).find(
          (ann) => ann.id === this.openNoteId && ann.type === "note"
        );
        if (found) return found;
      }
      return null;
    },
  },
  watch: {
    file() {
      this.load();
    },
  },
  created() {
    this.handleScroll = throttle(this.onScroll, 100);
    this.handleResize = throttle(this.updateLayout, 200);
    this.load();
  },
  mounted() {
    window.addEventListener("resize", this.handleResize);
    if (this.status === "ready") {
      this.refreshView();
    }
  },
  beforeDestroy() {
    window.removeEventListener("resize", this.handleResize);
    // 退出编辑器时让文件列表重新拉取，避免列表里还是保存前的信息
    this.$store.commit("setReload", true);
    this.disconnectObserver();
    Object.keys(this.renderTasks).forEach((num) => {
      try {
        this.renderTasks[num].cancel();
      } catch (e) {
        /* ignore */
      }
    });
    if (this.pdfDoc) {
      try {
        this.pdfDoc.destroy();
      } catch (e) {
        /* ignore */
      }
      this.pdfDoc = null;
    }
  },
  methods: {
    async load() {
      this.status = "loading";
      this.errorMessage = "";
      this.anns = {};
      this.history = [];
      this.dirty = false;
      this.pages = [];
      this.curPage = 1;
      this.zoom = 1;
      this.openNoteId = null;
      this.noteDraft = null;

      try {
        // 加时间戳并禁用缓存，避免保存后重新打开仍读到浏览器缓存的旧文件
        const url =
          this.fileUrl +
          (this.fileUrl.includes("?") ? "&" : "?") +
          "_t=" +
          Date.now();
        const res = await fetch(url, { cache: "no-store" });
        if (!res.ok) {
          throw new Error("HTTP " + res.status);
        }
        const buffer = await res.arrayBuffer();
        this.pdfBytes = new Uint8Array(buffer);
        await this.openDocument(this.pdfBytes);
        await this.loadAnnotations();
        this.status = "ready";
        this.refreshView();
      } catch (e) {
        this.status = "error";
        this.errorMessage = (e && (e.message || e.name)) || "unknown error";
      }
    },

    refreshView() {
      this.$nextTick(() => {
        this.updateLayout();
        this.initObserver();
        this.goToPage(1, false);
      });
    },

    async openDocument(bytes) {
      if (this.pdfDoc) {
        try {
          await this.pdfDoc.destroy();
        } catch (e) {
          /* ignore */
        }
        this.pdfDoc = null;
      }

      const doc = await pdfjsLib.getDocument({
        data: bytes.slice(0),
        isEvalSupported: false,
      }).promise;

      this.pdfDoc = doc;
      const pages = [];
      for (let i = 1; i <= doc.numPages; i++) {
        const page = await doc.getPage(i);
        const viewport = page.getViewport({ scale: 1 });
        pages.push({ num: i, w: viewport.width, h: viewport.height });
        page.cleanup();
      }

      this.pages = pages;
      this.curPage = 1;
      this.renderedScale = {};
      this.pendingRenders = {};
    },

    pageEl(num) {
      return this.$el.querySelector('.pdf-page[data-num="' + num + '"]');
    },

    pageInfo(num) {
      return this.pages[num - 1] || this.pages[0];
    },

    updateLayout() {
      if (!this.pages.length || !this.$refs.scroll) return;
      const available = this.$refs.scroll.clientWidth || window.innerWidth;
      const width = Math.max(200, available - 24);
      this.fitScale = Math.max(0.1, width / this.pages[0].w);
      this.curScale = this.fitScale * this.zoom;

      Object.keys(this.renderTasks).forEach((num) => {
        try {
          this.renderTasks[num].cancel();
        } catch (e) {
          /* ignore */
        }
      });
      this.renderedScale = {};
      this.pendingRenders = {};

      this.$nextTick(() => {
        this.renderVisible();
        this.onScroll();
      });
    },

    initObserver() {
      this.disconnectObserver();
      if (typeof IntersectionObserver === "undefined") {
        this.renderVisible();
        return;
      }
      const root = this.$refs.scroll;
      this.observer = new IntersectionObserver(
        (entries) => {
          entries.forEach((entry) => {
            if (entry.isIntersecting) {
              this.renderPage(Number(entry.target.dataset.num));
            }
          });
        },
        { root, rootMargin: "800px 0px" }
      );
      this.$nextTick(() => {
        const nodes = this.$el.querySelectorAll(".pdf-page");
        for (let i = 0; i < nodes.length; i++) {
          this.observer.observe(nodes[i]);
        }
      });
    },

    disconnectObserver() {
      if (this.observer) {
        this.observer.disconnect();
        this.observer = null;
      }
    },

    renderVisible() {
      const scroll = this.$refs.scroll;
      if (!scroll) return;
      const top = scroll.scrollTop;
      const bottom = top + scroll.clientHeight;
      this.pages.forEach((p) => {
        const el = this.pageEl(p.num);
        if (!el) return;
        if (
          el.offsetTop < bottom + 800 &&
          el.offsetTop + el.offsetHeight > top - 800
        ) {
          this.renderPage(p.num);
        }
      });
    },

    async renderPage(num) {
      const scale = this.curScale;
      if (!this.pdfDoc || !this.pages.length) return;
      if (this.renderedScale[num] === scale) return;
      if (this.pendingRenders[num] === scale) return;

      const el = this.pageEl(num);
      if (!el) return;

      this.pendingRenders[num] = scale;

      try {
        const page = await this.pdfDoc.getPage(num);
        if (this.pendingRenders[num] !== scale || !this.pdfDoc) return;

        const ratio = Math.min(window.devicePixelRatio || 1, 2);
        const viewport = page.getViewport({ scale: scale * ratio });
        const canvas = el.querySelector("canvas");
        canvas.width = Math.floor(viewport.width);
        canvas.height = Math.floor(viewport.height);

        const task = page.render({
          canvasContext: canvas.getContext("2d"),
          viewport,
          // 注释统一由本组件 SVG 层绘制，禁止 pdf.js 把带 /AP 的注释再画进画布
          annotationMode: 0,
        });
        this.renderTasks[num] = task;
        await task.promise;
        this.renderedScale[num] = scale;
      } catch (e) {
        if (!e || e.name !== "RenderingCancelledException") {
          console.log(e);
        }
      } finally {
        if (this.pendingRenders[num] === scale) {
          delete this.pendingRenders[num];
        }
        delete this.renderTasks[num];
      }
    },

    changeZoom(direction) {
      const next =
        direction > 0 ? this.zoom * ZOOM_STEP : this.zoom / ZOOM_STEP;
      this.zoom = Math.min(ZOOM_MAX, Math.max(ZOOM_MIN, next));
      this.updateLayout();
    },

    resetZoom() {
      this.zoom = 1;
      this.updateLayout();
    },

    goToPage(num, smooth = true) {
      if (!this.pages.length) return;
      const target = Math.min(this.pages.length, Math.max(1, num));
      const el = this.pageEl(target);
      if (!el) return;
      this.$refs.scroll.scrollTo({
        top: Math.max(0, el.offsetTop - 8),
        behavior: smooth ? "smooth" : "auto",
      });
      this.curPage = target;
      this.renderPage(target);
    },

    onScroll() {
      const scroll = this.$refs.scroll;
      if (!scroll || !this.pages.length) return;
      const top = scroll.scrollTop + scroll.clientHeight * 0.3;
      let cur = 1;
      for (let i = 0; i < this.pages.length; i++) {
        const el = this.pageEl(this.pages[i].num);
        if (!el) break;
        if (el.offsetTop <= top) cur = this.pages[i].num;
        else break;
      }
      this.curPage = cur;
    },

    setTool(name) {
      this.tool = name;
      if (name !== "text") this.cancelText();
    },

    toPagePoint(event, page) {
      const rect = event.currentTarget.getBoundingClientRect();
      return {
        x: ((event.clientX - rect.left) / rect.width) * page.w,
        y: ((event.clientY - rect.top) / rect.height) * page.h,
      };
    },

    onPointerDown(event, page) {
      if (this.tool === "none" || this.status !== "ready") return;
      if (event.pointerType === "mouse" && event.button !== 0) return;

      const point = this.toPagePoint(event, page);

      if (this.tool === "eraser") {
        this.eraseAt(event);
        return;
      }

      if (this.tool === "text" || this.tool === "note") {
        return;
      }

      event.preventDefault();
      try {
        event.currentTarget.setPointerCapture(event.pointerId);
      } catch (e) {
        /* ignore */
      }

      if (this.tool === "pen") {
        this.draft = {
          id: "draft",
          type: "pen",
          num: page.num,
          color: this.color,
          width: this.strokeWidth,
          points: [point],
          draft: true,
        };
      } else {
        this.draft = {
          id: "draft",
          type: this.tool,
          num: page.num,
          color: this.color,
          width: this.strokeWidth,
          x: point.x,
          y: point.y,
          w: 0,
          h: 0,
          originX: point.x,
          originY: point.y,
          draft: true,
        };
      }
    },

    onPointerMove(event) {
      if (!this.draft) return;
      const page = this.pageInfo(this.draft.num);
      const point = this.toPagePoint(event, page);

      if (this.draft.type === "pen") {
        const points = this.draft.points;
        const last = points[points.length - 1];
        if (Math.abs(point.x - last.x) + Math.abs(point.y - last.y) < 0.8) {
          return;
        }
        points.push(point);
        return;
      }

      this.draft.x = Math.min(this.draft.originX, point.x);
      this.draft.y = Math.min(this.draft.originY, point.y);
      this.draft.w = Math.abs(point.x - this.draft.originX);
      this.draft.h = Math.abs(point.y - this.draft.originY);
    },

    onPointerUp(event) {
      if (!this.draft) return;

      const draft = this.draft;
      this.draft = null;
      try {
        event.currentTarget.releasePointerCapture(event.pointerId);
      } catch (e) {
        /* ignore */
      }

      if (draft.type === "pen") {
        if (draft.points.length === 1) {
          const dot = draft.points[0];
          this.addAnnotation({
            id: nextId(),
            type: "penDot",
            num: draft.num,
            color: draft.color,
            width: draft.width,
            x: dot.x,
            y: dot.y,
          });
          return;
        }
        this.addAnnotation({
          id: nextId(),
          type: "pen",
          num: draft.num,
          color: draft.color,
          width: draft.width,
          points: draft.points,
        });
        return;
      }

      if (draft.w < 2 && draft.h < 2) return;

      this.addAnnotation({
        id: nextId(),
        type: draft.type,
        num: draft.num,
        color: draft.color,
        width: draft.width,
        x: draft.x,
        y: draft.y,
        w: draft.w,
        h: draft.h,
      });
    },

    onLayerClick(event, page) {
      if (this.tool === "eraser" || this.status !== "ready") return;

      const hit = this.hitAnnotation(event.target, event.currentTarget);

      if (hit && (this.tool === "none" || this.tool === "note")) {
        if (hit.ann.type === "note") {
          this.toggleNote(hit.ann.id);
          return;
        }
        if (hit.ann.type === "text") {
          this.startText(this.pageInfo(hit.num), null, hit.ann);
          return;
        }
      }

      if (this.tool === "text") {
        const point = this.toPagePoint(event, page);
        if (hit && hit.ann.type === "text") {
          this.startText(page, null, hit.ann);
        } else {
          this.startText(page, point, null);
        }
        return;
      }

      if (this.tool === "note") {
        this.startNote(page, this.toPagePoint(event, page));
      }
    },

    hitAnnotation(target, boundary) {
      let node = target;
      while (node && node !== boundary) {
        const id = node.getAttribute && node.getAttribute("data-id");
        if (id) {
          const num = Number(node.getAttribute("data-num"));
          const ann = (this.anns[num] || []).find((item) => item.id === id);
          return ann ? { ann, num } : null;
        }
        node = node.parentNode;
      }
      return null;
    },

    toggleNote(id) {
      this.openNoteId = this.openNoteId === id ? null : id;
    },

    startNote(page, point) {
      if (this.noteDraft) this.commitNote();
      this.openNoteId = null;
      this.noteDraft = {
        num: page.num,
        x: point.x - this.noteSize / 2,
        y: point.y - this.noteSize / 2,
        size: this.noteSize,
        color: this.color,
        text: "",
      };
      this.$nextTick(() => {
        const input = this.$el.querySelector(".pdf-note-input");
        if (input) input.focus();
      });
    },

    commitNote() {
      const draft = this.noteDraft;
      this.noteDraft = null;
      if (!draft) return;
      const text = (draft.text || "").replace(/\s+$/, "");
      if (!text) return;
      this.addAnnotation({
        id: nextId(),
        type: "note",
        num: draft.num,
        x: draft.x,
        y: draft.y,
        size: draft.size,
        color: draft.color,
        text,
      });
    },

    cancelNote() {
      this.noteDraft = null;
    },

    noteFoldPath(ann) {
      const s = ann.size;
      return (
        "M" +
        (ann.x + s * 0.7) +
        " " +
        ann.y +
        " L" +
        (ann.x + s) +
        " " +
        (ann.y + s * 0.3) +
        " L" +
        (ann.x + s) +
        " " +
        ann.y +
        " Z"
      );
    },

    noteDraftPath(note) {
      const s = note.size;
      return (
        "M" + note.x + " " + note.y + " h" + s + " v" + s + " h-" + s + " Z"
      );
    },

    noteBubbleStyle(note, page) {
      const flip = note.x > page.w * 0.55;
      const left = flip
        ? (note.x - 4) * this.curScale - 250
        : (note.x + note.size + 6) * this.curScale;
      return {
        left: Math.max(0, left) + "px",
        top: Math.max(0, note.y * this.curScale - 4) + "px",
        borderColor: note.color,
      };
    },

    textHitBox(ann) {
      const size = ann.size || this.fontSize;
      const lines = this.textLines(ann);
      let longest = 1;
      for (let i = 0; i < lines.length; i++) {
        longest = Math.max(longest, lines[i].length);
      }
      return {
        x: ann.x - 4,
        y: ann.y - 4,
        width: size * 0.62 * longest + 8,
        height: size * 1.35 * lines.length + 8,
      };
    },

    startText(page, point, existing) {
      if (existing) {
        this.textEdit = {
          num: page.num,
          x: existing.x,
          y: existing.y,
          value: existing.text,
          editId: existing.id,
          size: existing.size,
          color: existing.color,
        };
      } else {
        this.textEdit = {
          num: page.num,
          x: point.x,
          y: point.y,
          value: "",
          editId: null,
          size: this.fontSize,
          color: this.color,
        };
      }
      this.$nextTick(() => {
        const input = this.$el.querySelector(".pdf-text-input");
        if (input) {
          input.focus();
          input.select();
        }
      });
    },

    commitText() {
      const edit = this.textEdit;
      this.textEdit = null;
      if (!edit) return;
      const value = (edit.value || "").replace(/\s+$/, "");

      if (edit.editId) {
        const list = this.anns[edit.num] || [];
        const ann = list.find((item) => item.id === edit.editId);
        if (!ann) return;
        if (!value) {
          this.removeAnnotation(edit.num, edit.editId);
          return;
        }
        if (ann.text !== value) {
          ann.text = value;
          ann.color = edit.color;
          this.dirty = true;
        }
        return;
      }

      if (!value) return;
      this.addAnnotation({
        id: nextId(),
        type: "text",
        num: edit.num,
        color: this.color,
        size: this.fontSize,
        width: 0,
        x: edit.x,
        y: edit.y,
        text: value,
      });
    },

    cancelText() {
      this.textEdit = null;
    },

    eraseAt(event) {
      let node = event.target;
      while (node && node !== event.currentTarget) {
        const id = node.getAttribute && node.getAttribute("data-id");
        if (id) {
          this.removeAnnotation(Number(node.getAttribute("data-num")), id);
          return;
        }
        node = node.parentNode;
      }
    },

    addAnnotation(ann) {
      if (!this.anns[ann.num]) {
        this.$set(this.anns, ann.num, []);
      }
      this.anns[ann.num].push(ann);
      this.history.push({ type: "add", num: ann.num, id: ann.id });
      this.dirty = true;
    },

    removeAnnotation(num, id) {
      const list = this.anns[num];
      if (!list) return;
      const index = list.findIndex((item) => item.id === id);
      if (index < 0) return;
      const removed = list.splice(index, 1)[0];
      this.history.push({ type: "remove", num, id, item: removed });
      this.dirty = true;
    },

    undo() {
      const step = this.history.pop();
      if (!step) return;
      if (step.type === "add") {
        const list = this.anns[step.num] || [];
        const index = list.findIndex((item) => item.id === step.id);
        if (index >= 0) list.splice(index, 1);
      } else if (step.type === "remove") {
        if (step.item) {
          if (!this.anns[step.num]) this.$set(this.anns, step.num, []);
          this.anns[step.num].push(step.item);
        }
      } else if (step.type === "clear") {
        this.$set(this.anns, step.num, step.items);
      }
      this.dirty = true;
    },

    clearPage() {
      const num = this.curPage;
      const items = this.anns[num] || [];
      if (!items.length) return;
      this.$set(this.anns, num, []);
      this.history.push({ type: "clear", num, items });
      this.dirty = true;
    },

    pageAnnotationCount(num) {
      const list = this.anns[num];
      return list ? list.length : 0;
    },

    pageAnnotations(num) {
      const list = this.anns[num] || [];
      if (this.draft && this.draft.num === num) {
        return list.concat([this.draft]);
      }
      return list;
    },

    penPoints(points) {
      let out = "";
      for (let i = 0; i < points.length; i++) {
        out += (i === 0 ? "" : " ") + points[i].x + "," + points[i].y;
      }
      return out;
    },

    textLines(ann) {
      return String(ann.text || "").split("\n");
    },

    requestSave() {
      if (!this.dirty || this.saving) return;
      this.confirming = true;
    },

    saveErrorDetail(error) {
      let message = (error && error.message) || "";
      try {
        const parsed = JSON.parse(message);
        message = parsed.message || parsed.error || message;
      } catch (e) {
        /* 非 JSON 响应体，原样使用 */
      }
      message = String(message).replace(/\s+/g, " ").trim();
      if (message.length > 200) {
        message = message.slice(0, 200) + "...";
      }
      const status = error && error.status;
      const prefix =
        status && !message.includes(String(status))
          ? "HTTP " + status + " "
          : "";
      return (prefix + message).trim();
    },

    async doSave() {
      this.confirming = false;
      if (this.saving) return;
      this.saving = true;

      try {
        const bytes = await this.buildAnnotatedPdf();

        await api.put(
          "/files" + this.file.path,
          new Blob([bytes], {
            type: "application/pdf",
          })
        );

        const fresh = new Uint8Array(bytes);
        this.pdfBytes = fresh;

        this.openNoteId = null;
        this.history = [];
        this.dirty = false;

        // 注释直接存在 PDF 里，重新打开后从文件中读回，保证仍可选中编辑
        await this.openDocument(fresh);
        await this.loadAnnotations();
        this.refreshView();
        this.$showSuccess(this.$t("pdfToolbar.saved"));
      } catch (e) {
        this.$showError(
          this.$t("pdfToolbar.saveFailed", {
            error: this.saveErrorDetail(e),
          })
        );
      } finally {
        this.saving = false;
      }
    },

    makeTextImage(ann) {
      const ratio = 4;
      const fontPx = Math.max(1, ann.size) * ratio;
      const lineHeight = fontPx * 1.3;
      const lines = this.textLines(ann);
      const canvas = document.createElement("canvas");
      const ctx = canvas.getContext("2d");

      ctx.font = fontPx + "px sans-serif";
      let maxWidth = 1;
      lines.forEach((line) => {
        maxWidth = Math.max(maxWidth, ctx.measureText(line).width);
      });

      const padding = Math.ceil(fontPx * 0.12) + 1;
      canvas.width = Math.ceil(maxWidth) + padding * 2;
      canvas.height = Math.ceil(lineHeight * lines.length) + padding * 2;

      ctx.font = fontPx + "px sans-serif";
      ctx.fillStyle = ann.color;
      ctx.textBaseline = "top";
      lines.forEach((line, index) => {
        ctx.fillText(line, padding, padding + index * lineHeight);
      });

      return {
        dataUrl: canvas.toDataURL("image/png"),
        width: canvas.width / ratio,
        height: canvas.height / ratio,
      };
    },

    async buildAnnotatedPdf() {
      const pdfLib = await import("pdf-lib");
      const {
        PDFDocument,
        PDFName,
        PDFArray,
        PDFHexString,
        PDFString,
        StandardFonts,
      } = pdfLib;

      const doc = await PDFDocument.load(this.pdfBytes, {
        updateMetadata: false,
      });
      const pages = doc.getPages();
      const lib = { PDFName, PDFArray, PDFHexString, PDFString };
      const helv = await doc.embedFont(StandardFonts.Helvetica);

      // 1) 先摘掉本程序此前写入的注释，避免重复保存时叠加
      const annotsByPage = pages.map((pdfPage) =>
        this.collectOwnAnnots(doc, pdfPage, lib)
      );

      for (const key of Object.keys(this.anns)) {
        const num = Number(key);
        const pdfPage = pages[num - 1];
        const list = this.anns[key] || [];
        if (!pdfPage || !list.length) continue;

        const page = await this.pdfDoc.getPage(num);
        const viewport = page.getViewport({ scale: 1 });
        const entry = annotsByPage[num - 1];

        for (const ann of list) {
          const ref = await this.makeAnnotation(
            doc,
            pdfPage,
            viewport,
            ann,
            lib,
            helv
          );
          if (ref) {
            entry.refs.push(ref);
            entry.changed = true;
          }
        }
        page.cleanup();
      }

      // 2) 写回 /Annots
      pages.forEach((pdfPage, index) => {
        const entry = annotsByPage[index];
        if (!entry.changed) return;
        if (entry.refs.length) {
          pdfPage.node.set(PDFName.of("Annots"), doc.context.obj(entry.refs));
        } else {
          pdfPage.node.delete(PDFName.of("Annots"));
        }
      });

      return await doc.save();
    },

    async makeAnnotation(doc, pdfPage, viewport, ann, lib, helv) {
      const { PDFHexString, PDFString } = lib;
      const color = hexToRgb(ann.color);
      const rgbArray = [color.r, color.g, color.b];
      const convert = (x, y) => viewport.convertToPdfPoint(x, y);
      const boxRect = (x1, y1, x2, y2) => {
        const [ax, ay] = convert(x1, y1);
        const [bx, by] = convert(x2, y2);
        return [
          Math.min(ax, bx),
          Math.min(ay, by),
          Math.max(ax, bx),
          Math.max(ay, by),
        ];
      };
      const base = {
        Type: "Annot",
        T: PDFHexString.fromText(this.noteAuthor),
        P: pdfPage.ref,
        F: 4,
        M: PDFString.fromDate(new Date()),
      };

      if (ann.type === "note") {
        const size = ann.size || this.noteSize;
        return doc.context.register(
          doc.context.obj({
            ...base,
            Subtype: "Text",
            Rect: boxRect(ann.x, ann.y, ann.x + size, ann.y + size),
            Contents: PDFHexString.fromText(ann.text || ""),
            Name: "Comment",
            C: rgbArray,
            Open: false,
          })
        );
      }

      if (ann.type === "text") {
        const image = this.makeTextImage(ann);
        const png = await doc.embedPng(image.dataUrl);
        const w = image.width;
        const h = image.height;
        const form = doc.context.stream(
          `q ${w} 0 0 ${h} 0 0 cm /Im0 Do Q`,
          doc.context.obj({
            Type: "XObject",
            Subtype: "Form",
            FormType: 1,
            BBox: [0, 0, w, h],
            Resources: doc.context.obj({
              XObject: doc.context.obj({ Im0: png.ref }),
            }),
          })
        );
        const formRef = doc.context.register(form);

        return doc.context.register(
          doc.context.obj({
            ...base,
            Subtype: "FreeText",
            Rect: boxRect(ann.x, ann.y, ann.x + w, ann.y + h),
            Contents: PDFHexString.fromText(ann.text || ""),
            DA: PDFString.of(
              `/Helv ${ann.size} Tf ${color.r} ${color.g} ${color.b} rg`
            ),
            DS: PDFString.of(
              `font: sans-serif ${ann.size}pt; color: ${ann.color}`
            ),
            Q: 0,
            C: rgbArray,
            DR: doc.context.obj({
              Font: doc.context.obj({ Helv: helv.ref }),
            }),
            AP: doc.context.obj({ N: formRef }),
          })
        );
      }

      if (ann.type === "highlight") {
        const quad = [
          ...convert(ann.x, ann.y),
          ...convert(ann.x + ann.w, ann.y),
          ...convert(ann.x, ann.y + ann.h),
          ...convert(ann.x + ann.w, ann.y + ann.h),
        ];
        return doc.context.register(
          doc.context.obj({
            ...base,
            Subtype: "Highlight",
            Rect: boxRect(ann.x, ann.y, ann.x + ann.w, ann.y + ann.h),
            QuadPoints: quad,
            C: rgbArray,
            CA: 0.4,
          })
        );
      }

      if (ann.type === "rect") {
        return doc.context.register(
          doc.context.obj({
            ...base,
            Subtype: "Square",
            Rect: boxRect(ann.x, ann.y, ann.x + ann.w, ann.y + ann.h),
            C: rgbArray,
            BS: doc.context.obj({ W: ann.width || 1, S: "S" }),
          })
        );
      }

      if (ann.type === "pen" || ann.type === "penDot") {
        const source =
          ann.type === "penDot"
            ? [
                { x: ann.x, y: ann.y },
                { x: ann.x + 0.01, y: ann.y + 0.01 },
              ]
            : ann.points;
        const flat = [];
        let minX = Infinity;
        let minY = Infinity;
        let maxX = -Infinity;
        let maxY = -Infinity;
        for (const point of source) {
          const [cx, cy] = convert(point.x, point.y);
          flat.push(cx, cy);
          minX = Math.min(minX, cx);
          maxX = Math.max(maxX, cx);
          minY = Math.min(minY, cy);
          maxY = Math.max(maxY, cy);
        }
        if (!flat.length) return null;
        const pad = Math.max(1, ann.width || 1);

        return doc.context.register(
          doc.context.obj({
            ...base,
            Subtype: "Ink",
            Rect: [minX - pad, minY - pad, maxX + pad, maxY + pad],
            InkList: [flat],
            C: rgbArray,
            BS: doc.context.obj({ W: ann.width || 1, S: "S" }),
          })
        );
      }

      return null;
    },

    collectOwnAnnots(doc, pdfPage, lib) {
      const { PDFName, PDFArray } = lib;
      const annots = pdfPage.node.lookupMaybe(PDFName.of("Annots"), PDFArray);
      const entry = { refs: [], changed: false };
      if (!annots) return entry;

      for (let i = 0; i < annots.size(); i++) {
        const ref = annots.get(i);
        const dict = doc.context.lookup(ref);
        let ours = false;

        if (dict && dict.lookup) {
          const title = dict.lookup(PDFName.of("T"));
          const titleText =
            title && typeof title.decodeText === "function"
              ? title.decodeText()
              : String(title || "");
          ours = titleText === this.noteAuthor;
        }

        if (ours) {
          entry.changed = true;
        } else {
          entry.refs.push(ref);
        }
      }

      return entry;
    },

    async loadAnnotations() {
      const result = {};
      if (!this.pdfDoc) {
        this.anns = result;
        return;
      }

      for (let num = 1; num <= this.pdfDoc.numPages; num++) {
        let page = null;
        try {
          page = await this.pdfDoc.getPage(num);
          const viewport = page.getViewport({ scale: 1 });
          const list = await page.getAnnotations();
          const items = [];
          for (const data of list) {
            const ann = this.annotationFromPdf(data, viewport, num);
            if (ann) items.push(ann);
          }
          if (items.length) result[num] = items;
        } catch (e) {
          /* 单页注释读取失败不影响其它页 */
        } finally {
          if (page) page.cleanup();
        }
      }

      this.anns = result;
    },

    annotationFromPdf(data, viewport, num) {
      const title = (data.titleObj && data.titleObj.str) || "";
      if (title !== this.noteAuthor || !data.rect) return null;

      const box = this.pdfBoxToPage(data.rect, viewport);
      const color = this.pdfColorToHex(data.color);
      const contents =
        (data.contentsObj && data.contentsObj.str) || data.contents || "";
      const id = nextId();

      if (data.subtype === "Text") {
        return {
          id,
          type: "note",
          num,
          color,
          x: box.x,
          y: box.y,
          size: Math.max(box.w, box.h) || this.noteSize,
          text: contents,
        };
      }

      if (data.subtype === "FreeText") {
        const lineCount = Math.max(1, contents.split("\n").length);
        const size = Math.max(6, (box.h - 0.5) / (1.3 * lineCount + 0.24));
        return {
          id,
          type: "text",
          num,
          color,
          size,
          width: 0,
          x: box.x,
          y: box.y,
          text: contents,
        };
      }

      if (data.subtype === "Highlight") {
        let area = box;
        const quad = (data.quadPoints || [])[0];
        if (quad && quad.length) {
          const flat = [];
          quad.forEach((point) => flat.push(point.x, point.y));
          area = this.pdfBoxFromPoints(flat, viewport);
        }
        return {
          id,
          type: "highlight",
          num,
          color,
          x: area.x,
          y: area.y,
          w: area.w,
          h: area.h,
          width: 0,
        };
      }

      if (data.subtype === "Square") {
        return {
          id,
          type: "rect",
          num,
          color,
          x: box.x,
          y: box.y,
          w: box.w,
          h: box.h,
          width: (data.borderStyle && data.borderStyle.width) || 1,
        };
      }

      if (data.subtype === "Ink") {
        const points = [];
        const inkList = (data.inkLists || [])[0] || [];
        for (const point of inkList) {
          const [px, py] = viewport.convertToViewportPoint(point.x, point.y);
          points.push({ x: px, y: py });
        }
        if (!points.length) return null;
        return {
          id,
          type: "pen",
          num,
          color,
          points,
          width: (data.borderStyle && data.borderStyle.width) || 1,
        };
      }

      return null;
    },

    pdfBoxToPage(rect, viewport) {
      const [x1, y1] = viewport.convertToViewportPoint(rect[0], rect[1]);
      const [x2, y2] = viewport.convertToViewportPoint(rect[2], rect[3]);
      return {
        x: Math.min(x1, x2),
        y: Math.min(y1, y2),
        w: Math.abs(x2 - x1),
        h: Math.abs(y2 - y1),
      };
    },

    pdfBoxFromPoints(flat, viewport) {
      let minX = Infinity;
      let minY = Infinity;
      let maxX = -Infinity;
      let maxY = -Infinity;
      for (let i = 0; i + 1 < flat.length; i += 2) {
        const [x, y] = viewport.convertToViewportPoint(flat[i], flat[i + 1]);
        minX = Math.min(minX, x);
        maxX = Math.max(maxX, x);
        minY = Math.min(minY, y);
        maxY = Math.max(maxY, y);
      }
      return { x: minX, y: minY, w: maxX - minX, h: maxY - minY };
    },

    pdfColorToHex(color) {
      if (!color) return "#e53935";
      const values = [color[0], color[1], color[2]];
      if (values.some((v) => typeof v !== "number" || isNaN(v))) {
        return "#e53935";
      }
      const scale = Math.max(...values) > 1 ? 1 / 255 : 1;
      return rgbToHex(values[0] * scale, values[1] * scale, values[2] * scale);
    },

    download() {
      window.open(this.downloadUrl);
    },
  },
};
</script>

<style>
.pdf-viewer {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  background: #3c3c3c;
  overflow: hidden;
}

.pdf-scroll {
  flex: 1;
  position: relative;
  overflow: auto;
  padding: 16px 12px 96px;
  text-align: center;
  -webkit-overflow-scrolling: touch;
}

.pdf-page {
  position: relative;
  display: inline-block;
  margin: 0 auto 14px;
  background: #fff;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.45);
  vertical-align: top;
}

.pdf-canvas {
  display: block;
  width: 100%;
  height: 100%;
}

.pdf-layer {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: visible;
}

.pdf-viewer[data-tool="pen"] .pdf-layer,
.pdf-viewer[data-tool="rect"] .pdf-layer,
.pdf-viewer[data-tool="highlight"] .pdf-layer {
  cursor: crosshair;
}

.pdf-viewer[data-tool="text"] .pdf-layer {
  cursor: text;
}

.pdf-viewer[data-tool="note"] .pdf-layer {
  cursor: copy;
}

.pdf-note {
  cursor: pointer;
}

.pdf-ann-hit {
  pointer-events: all;
  cursor: text;
}

.pdf-note-bubble {
  position: absolute;
  z-index: 6;
  width: 240px;
  padding: 10px 12px;
  border: 2px solid #e53935;
  border-radius: 6px;
  background: #fff;
  color: #333;
  font-size: 13px;
  line-height: 1.55;
  text-align: left;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.35);
}

.pdf-note-bubble--edit {
  width: 250px;
}

.pdf-note-text {
  max-height: 200px;
  overflow: auto;
  white-space: pre-wrap;
  word-break: break-word;
  padding-right: 18px;
}

.pdf-note-close {
  position: absolute;
  top: 2px;
  right: 2px;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 22px;
  height: 22px;
  padding: 0;
  border: 0;
  border-radius: 50%;
  background: transparent;
  color: #888;
  cursor: pointer;
}

.pdf-note-close i {
  font-size: 16px;
}

.pdf-note-close:hover {
  background: #eee;
  color: #333;
}

.pdf-note-input {
  width: 100%;
  padding: 4px 6px;
  border: 1px solid #ddd;
  border-radius: 4px;
  outline: none;
  resize: vertical;
  font-family: inherit;
  font-size: 13px;
  line-height: 1.5;
  box-sizing: border-box;
}

.pdf-note-input:focus {
  border-color: var(--blue, #2196f3);
}

.pdf-note-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  margin-top: 8px;
}

.pdf-note-btn {
  padding: 4px 12px;
  border: 0;
  border-radius: 4px;
  background: #e0e0e0;
  color: #333;
  font-size: 12px;
  cursor: pointer;
}

.pdf-note-btn.primary {
  background: var(--blue, #2196f3);
  color: #fff;
}

.pdf-viewer[data-tool="eraser"] .pdf-layer {
  cursor: pointer;
}

.pdf-text-input {
  position: absolute;
  min-width: 120px;
  padding: 0 2px;
  border: 1px dashed currentColor;
  background: rgba(255, 255, 255, 0.9);
  outline: none;
  font-family: sans-serif;
  line-height: 1.25;
}

.pdf-toolbar {
  position: absolute;
  left: 50%;
  bottom: 14px;
  transform: translateX(-50%);
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 4px;
  max-width: calc(100% - 120px);
  padding: 6px 10px;
  border-radius: 8px;
  background: rgba(30, 30, 30, 0.92);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.45);
  z-index: 5;
}

.pdf-group {
  display: flex;
  align-items: center;
  gap: 2px;
}

.pdf-sep {
  width: 1px;
  height: 22px;
  margin: 0 4px;
  background: rgba(255, 255, 255, 0.18);
}

.pdf-tool {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  padding: 0;
  border: 0;
  border-radius: 6px;
  background: transparent;
  color: #d8d8d8;
  cursor: pointer;
  transition:
    background 0.15s ease,
    color 0.15s ease;
}

.pdf-tool i {
  font-size: 20px;
}

.pdf-tool:hover {
  background: rgba(255, 255, 255, 0.14);
  color: #fff;
}

.pdf-tool.active {
  background: var(--blue, #2196f3);
  color: #fff;
}

.pdf-tool:disabled {
  opacity: 0.35;
  cursor: default;
}

.pdf-tool.dirty {
  color: #ffd54f;
}

.pdf-save.dirty {
  background: var(--blue, #2196f3);
  color: #fff;
}

.pdf-color {
  width: 18px;
  height: 18px;
  margin: 0 1px;
  padding: 0;
  border: 2px solid transparent;
  border-radius: 50%;
  cursor: pointer;
}

.pdf-color.active {
  border-color: #fff;
}

.pdf-width {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 26px;
  height: 26px;
  padding: 0;
  border: 0;
  border-radius: 5px;
  background: transparent;
  cursor: pointer;
}

.pdf-width span {
  display: block;
  border-radius: 50%;
  background: #d8d8d8;
}

.pdf-width.active {
  background: rgba(255, 255, 255, 0.16);
}

.pdf-width.active span {
  background: #fff;
}

.pdf-zoom {
  min-width: 46px;
  padding: 0 4px;
  border: 0;
  background: transparent;
  color: #d8d8d8;
  font-size: 12px;
  cursor: pointer;
}

.pdf-zoom:hover {
  color: #fff;
}

.pdf-pageinfo {
  min-width: 52px;
  color: #d8d8d8;
  font-size: 12px;
  text-align: center;
}

.pdf-status {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 24px;
  color: rgba(255, 255, 255, 0.8);
  text-align: center;
}

.pdf-status i {
  font-size: 3em;
  margin-bottom: 0.2em;
}

.pdf-status-hint {
  max-width: 520px;
  font-size: 0.85em;
  color: rgba(255, 255, 255, 0.55);
  word-break: break-all;
}

.pdf-status-actions {
  display: flex;
  gap: 12px;
  margin-top: 12px;
}

.pdf-status-button {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 6px 14px;
  border-radius: 4px;
  background: rgba(255, 255, 255, 0.14);
  color: #fff;
}

.pdf-status-button:hover {
  background: rgba(255, 255, 255, 0.24);
}

.pdf-spinner {
  width: 70px;
  margin-bottom: 10px;
  text-align: center;
}

.pdf-spinner > div {
  display: inline-block;
  width: 12px;
  height: 12px;
  margin: 0 2px;
  border-radius: 100%;
  background: #fff;
  animation: pdf-bouncedelay 1.4s infinite ease-in-out both;
}

.pdf-spinner .bounce1 {
  animation-delay: -0.32s;
}

.pdf-spinner .bounce2 {
  animation-delay: -0.16s;
}

@keyframes pdf-bouncedelay {
  0%,
  80%,
  100% {
    transform: scale(0);
  }
  40% {
    transform: scale(1);
  }
}

.pdf-mask {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.55);
  z-index: 20;
}

.pdf-dialog {
  width: 90%;
  max-width: 420px;
  padding: 20px 22px;
  border-radius: 6px;
  background: #fff;
  color: #333;
  text-align: left;
  box-shadow: 0 8px 28px rgba(0, 0, 0, 0.4);
}

.pdf-dialog h3 {
  margin: 0 0 10px;
  font-size: 1.1em;
}

.pdf-dialog p {
  margin: 0;
  font-size: 0.92em;
  line-height: 1.6;
  color: #555;
  word-break: break-all;
}

.pdf-dialog-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 18px;
}

.pdf-dialog-btn {
  padding: 7px 16px;
  border: 0;
  border-radius: 4px;
  color: #fff;
  cursor: pointer;
  font-size: 0.9em;
}

.pdf-dialog-btn.grey {
  background: #9e9e9e;
}

.pdf-dialog-btn.red {
  background: #f44336;
}

@media (max-width: 768px) {
  .pdf-toolbar {
    max-width: calc(100% - 24px);
    bottom: 8px;
    gap: 2px;
    padding: 4px 6px;
  }

  .pdf-sep {
    margin: 0 2px;
  }

  .pdf-tool {
    width: 28px;
    height: 28px;
  }
}
</style>
