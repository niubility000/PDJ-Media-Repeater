<template>
  <span class="audio-clips" @dblclick.stop.prevent>
    <span v-if="captionText" class="audio-caption">{{ captionText }}</span>
    <button
      v-if="!hideMic"
      type="button"
      class="audio-mic-btn"
      :class="{ 'is-recording': isRecording }"
      :title="
        target
          ? isRecording
            ? '点击停止录音'
            : `录制${label}音频`
          : missingTargetHint || `录制${label}音频`
      "
      @click.stop.prevent="toggleRecord"
    >
      <i class="material-icons">{{ isRecording ? "stop" : "mic" }}</i>
    </button>
    <span
      v-if="!hideMic && !micOnly && isRecording"
      class="audio-recording-hint"
      >录音中...</span
    >
    <span
      v-for="(clip, index) in visibleClips"
      :key="index"
      class="audio-clip"
      :class="{ 'is-playing': playingIndex === index }"
    >
      <span
        class="audio-clip-name"
        :title="playingIndex === index ? '点击停止播放' : '点击播放'"
        @click.stop.prevent="togglePlay(index)"
      >
        <i class="material-icons">{{
          playingIndex === index ? "stop" : "play_arrow"
        }}</i>
        {{ clip.name || "录音" }}
      </span>
      <button
        type="button"
        class="audio-clip-delete"
        title="删除音频"
        @click.stop.prevent="removeClip(index)"
      >
        <i class="material-icons">close</i>
      </button>
    </span>
  </span>
</template>

<script>
import Vue from "vue";

// 同一页面只允许一处录音、一处播放，避免多个音频叠加
const recorderState = Vue.observable({ ownerId: null });
const playerState = Vue.observable({ ownerId: null, index: -1 });
const hub = { starting: false, active: null, player: null };

const MIME_CANDIDATES = [
  "audio/webm;codecs=opus",
  "audio/webm",
  "audio/mp4",
  "audio/ogg;codecs=opus",
];

function pickMimeType() {
  if (
    typeof MediaRecorder === "undefined" ||
    typeof MediaRecorder.isTypeSupported !== "function"
  ) {
    return "";
  }
  return (
    MIME_CANDIDATES.find((type) => MediaRecorder.isTypeSupported(type)) || ""
  );
}

function createRecorder(stream) {
  const mimeType = pickMimeType();
  if (mimeType) {
    try {
      return new MediaRecorder(stream, {
        mimeType,
        audioBitsPerSecond: 32000,
      });
    } catch (error) {
      // 部分浏览器不支持自定义码率，退回默认配置
    }
    try {
      return new MediaRecorder(stream, { mimeType });
    } catch (error) {
      // 继续退回浏览器默认配置
    }
  }
  return new MediaRecorder(stream);
}

function cleanupSession(session) {
  if (hub.active === session) hub.active = null;
  if (recorderState.ownerId === session.ownerId) recorderState.ownerId = null;
  try {
    session.stream.getTracks().forEach((track) => track.stop());
  } catch (error) {
    // 停止麦克风失败时忽略
  }
}

function finishActiveRecording(save) {
  const session = hub.active;
  if (!session) return;
  session.saveOnStop = !!save;
  try {
    if (session.recorder.state !== "inactive") {
      session.recorder.stop();
    } else {
      cleanupSession(session);
    }
  } catch (error) {
    cleanupSession(session);
  }
}

export default {
  name: "AudioClips",
  props: {
    // 持有音频数组的对象（表单对象或错题记录）
    target: { type: Object, default: null },
    // 音频数组字段名
    field: { type: String, default: "originalAudios" },
    // 用于提示文案，如“试卷”“题目”
    label: { type: String, default: "试卷" },
    // 麦克风图标前的说明文字，默认按 label 生成
    caption: { type: String, default: "" },
    // 子工具栏等紧凑场景下不显示说明文字
    hideCaption: { type: Boolean, default: false },
    // 只显示录音按钮（录音文件列表由别处渲染）
    micOnly: { type: Boolean, default: false },
    // 只显示录音文件列表（录音按钮由别处放置）
    hideMic: { type: Boolean, default: false },
    // 自动命名的前缀，如“录音1”；传空字符串则只编号“1”
    namePrefix: { type: String, default: "录音" },
    // 目标为空时的提示，默认不提示，保持其他页面行为不变
    missingTargetHint: { type: String, default: "" },
  },
  data() {
    return {
      // $set 新增字段时强制刷新，兼容实时导入等未提前初始化的旧数据
      revision: 0,
    };
  },
  computed: {
    captionText() {
      if (this.hideCaption) return "";
      if (this.caption) return this.caption;
      return this.label === "题目" ? "题目语音笔记" : "试卷语音笔记";
    },
    clips() {
      void this.revision;
      const value = this.target ? this.target[this.field] : null;
      return Array.isArray(value) ? value : [];
    },
    visibleClips() {
      return this.micOnly ? [] : this.clips;
    },
    isRecording() {
      return recorderState.ownerId === this._uid;
    },
    playingIndex() {
      return playerState.ownerId === this._uid ? playerState.index : -1;
    },
  },
  watch: {
    isRecording(value) {
      this.$emit("recording-change", value);
    },
  },
  beforeDestroy() {
    if (recorderState.ownerId === this._uid) this.stopRecording(false);
    if (playerState.ownerId === this._uid) this.stopPlayback();
  },
  methods: {
    toggleRecord() {
      if (this.isRecording) this.stopRecording(true);
      else this.startRecording();
    },
    async startRecording() {
      if (hub.starting) return;
      if (!this.target) {
        if (this.missingTargetHint) alert(this.missingTargetHint);
        return;
      }
      if (
        !navigator.mediaDevices?.getUserMedia ||
        typeof MediaRecorder === "undefined"
      ) {
        alert(
          "当前页面未在安全上下文(https)环境下打开，无法调用系统录音功能！请参考登陆页面的说明页来为网站开启安全上下文。"
        );
        return;
      }
      hub.starting = true;
      try {
        // 若其他位置正在录音，先结束并保存那一段
        if (hub.active) finishActiveRecording(true);
        const stream = await navigator.mediaDevices.getUserMedia({
          audio: true,
        });
        let recorder;
        try {
          recorder = createRecorder(stream);
        } catch (error) {
          stream.getTracks().forEach((track) => track.stop());
          throw error;
        }
        const session = {
          owner: this,
          ownerId: this._uid,
          recorder,
          stream,
          chunks: [],
          saveOnStop: true,
          fallbackMimeType: pickMimeType() || "audio/webm",
        };
        recorder.ondataavailable = (event) => {
          if (event.data && event.data.size > 0)
            session.chunks.push(event.data);
        };
        recorder.onstop = () => {
          const shouldSave = session.saveOnStop;
          const mimeType =
            recorder.mimeType || session.fallbackMimeType || "audio/webm";
          const chunks = session.chunks.slice();
          const owner = session.owner;
          cleanupSession(session);
          if (!shouldSave || !chunks.length) return;
          const blob = new Blob(chunks, { type: mimeType });
          const reader = new FileReader();
          reader.onload = () => {
            const data = String(reader.result || "");
            if (data) owner.addClipFromData(data);
          };
          reader.onerror = () => alert("录音保存失败，请重试！");
          reader.readAsDataURL(blob);
        };
        hub.active = session;
        recorderState.ownerId = this._uid;
        recorder.start();
      } catch (error) {
        console.error("启动录音失败：", error);
        alert("无法启动录音，请检查麦克风权限或录音设备！");
      } finally {
        hub.starting = false;
      }
    },
    stopRecording(save = true) {
      const session = hub.active;
      if (!session || session.ownerId !== this._uid) return;
      session.saveOnStop = !!save;
      finishActiveRecording(!!save);
    },
    addClipFromData(data) {
      if (!this.target || !data) return;
      const list = this.clips.slice();
      list.push({ name: this.nextClipName(list), data });
      this.$set(this.target, this.field, list);
      this.revision += 1;
      this.$emit("change", list);
    },
    nextClipName(list) {
      const names = new Set(list.map((clip) => clip.name));
      let num = list.length + 1;
      while (names.has(`${this.namePrefix}${num}`)) num += 1;
      return `${this.namePrefix}${num}`;
    },
    togglePlay(index) {
      const clip = this.clips[index];
      if (!clip || !clip.data) return;
      if (playerState.ownerId === this._uid && playerState.index === index) {
        this.stopPlayback();
        return;
      }
      this.stopPlayback();
      try {
        const audio = new Audio();
        const handleFailure = () => {
          // 已被停止或切换播放时（含正常播放完毕后的清理）忽略
          if (hub.player !== audio) return;
          this.stopPlayback();
          alert("音频播放失败！");
        };
        audio.onended = () => {
          if (hub.player === audio) this.stopPlayback();
        };
        audio.onerror = handleFailure;
        audio.src = clip.data;
        hub.player = audio;
        playerState.ownerId = this._uid;
        playerState.index = index;
        const playPromise = audio.play();
        if (playPromise && typeof playPromise.catch === "function") {
          playPromise.catch(handleFailure);
        }
      } catch (error) {
        this.stopPlayback();
        alert("音频播放失败！");
      }
    },
    stopPlayback() {
      const audio = hub.player;
      hub.player = null;
      playerState.ownerId = null;
      playerState.index = -1;
      if (audio) {
        // 先解绑事件再清空 src，避免清理动作触发 error 回调误报播放失败
        audio.onended = null;
        audio.onerror = null;
        try {
          audio.pause();
          audio.currentTime = 0;
          audio.src = "";
          if (typeof audio.load === "function") audio.load();
        } catch (error) {
          // 忽略播放器清理异常
        }
      }
    },
    removeClip(index) {
      const clip = this.clips[index];
      if (!clip) return;
      if (!confirm(`确定要删除音频“${clip.name || "录音"}”吗？`)) return;
      if (playerState.ownerId === this._uid && playerState.index === index) {
        this.stopPlayback();
      }
      const list = this.clips.slice();
      list.splice(index, 1);
      this.$set(this.target, this.field, list);
      this.revision += 1;
      this.$emit("change", list);
    },
  },
};
</script>

<style>
.audio-clips {
  display: inline-flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 6px;
  vertical-align: middle;
}

.audio-clips .audio-caption {
  font-size: 12px;
  color: #555;
  white-space: nowrap;
}

.audio-clips .audio-mic-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 26px;
  height: 26px;
  padding: 0;
  border: 1px solid #90caf9;
  border-radius: 50%;
  background: #e3f2fd;
  color: #1565c0;
  cursor: pointer;
  flex: 0 0 auto;
}

.audio-clips .audio-mic-btn .material-icons {
  font-size: 16px;
}

.audio-clips .audio-mic-btn.is-recording {
  background: #e53935;
  border-color: #e53935;
  color: #fff;
  animation: audio-mic-pulse 1s ease-in-out infinite;
}

@keyframes audio-mic-pulse {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.45;
  }
}

.audio-clips .audio-recording-hint {
  font-size: 12px;
  color: #e53935;
  animation: audio-mic-pulse 1s ease-in-out infinite;
}

.audio-clips .audio-clip {
  display: inline-flex;
  align-items: center;
  padding: 1px 2px 1px 8px;
  border: 1px solid #bbdefb;
  border-radius: 12px;
  background: #eef6ff;
  color: #0d47a1;
  font-size: 12px;
  line-height: 1.6;
  max-width: 100%;
}

.audio-clips .audio-clip.is-playing {
  border-color: #81c784;
  background: #e8f5e9;
  color: #1b5e20;
}

.audio-clips .audio-clip-name {
  display: inline-flex;
  align-items: center;
  gap: 1px;
  cursor: pointer;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  color: inherit;
  font-size: inherit;
}

.audio-clips .audio-clip-name:hover {
  text-decoration: underline;
}

.audio-clips .audio-clip-name .material-icons {
  font-size: 14px;
}

.audio-clips .audio-clip-delete {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  margin-left: 2px;
  padding: 0 1px;
  border: none;
  background: transparent;
  color: #c62828;
  cursor: pointer;
  flex: 0 0 auto;
}

.audio-clips .audio-clip-delete .material-icons {
  font-size: 14px;
}
</style>
