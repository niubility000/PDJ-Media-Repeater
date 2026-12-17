<template>
  <div id="readingApp" class="reading-app">
    <!-- ===== HEADER ===== -->
    <div class="header">
      <div style="display: flex; align-items: center; gap: 12px">
        <button
          class="btn btn-secondary"
          id="headerLogoutBtn"
          @click="logout"
          style="font-size: 16px; padding: 6px 10px"
          title="返回登录页"
        >
          ✕
        </button>
        <button
          class="btn btn-secondary"
          id="headerHomeBtn"
          @click="goHome()"
          style="font-size: 16px; padding: 6px 10px; display: none"
          title="返回首页"
        >
          🏠
        </button>
        <h1>PDJ阅读天天练</h1>
      </div>
      <div class="header-actions">
        <button
          class="btn btn-secondary"
          id="headerSearchBtn"
          @click="toggleSearch()"
          style="font-size: 16px; padding: 6px 10px; display: none"
          title="搜索"
        >
          🔍
        </button>
        <button
          class="btn btn-secondary"
          id="headerEditBtn"
          @click="toggleEditMode()"
          style="font-size: 16px; padding: 6px 10px; display: none"
          title="编辑"
        >
          ✏
        </button>
        <button
          class="btn btn-secondary"
          @click="toggleCollections()"
          style="font-size: 16px; padding: 6px 10px; position: relative"
          title="收藏夹"
        >
          ⭐<span
            id="colCount"
            style="
              position: absolute;
              top: -4px;
              right: -6px;
              background: #ff7043;
              color: #fff;
              font-size: 10px;
              padding: 0 4px;
              border-radius: 8px;
              line-height: 1.3;
              min-width: 16px;
              text-align: center;
            "
            >0</span
          >
        </button>
        <button
          class="btn btn-secondary"
          @click="toggleSettings()"
          style="font-size: 16px; padding: 6px 10px"
          title="设置"
        >
          ⚙
        </button>
      </div>
    </div>

    <!-- Search bar -->
    <div class="search-bar" id="searchBar">
      <input
        type="text"
        id="searchInput"
        placeholder="搜索..."
        @keyup.enter="performSearch()"
      />
      <span class="search-count" id="searchCount"></span>
      <button @click="performSearch()">查找</button>
      <button id="searchPrevBtn" @click="searchPrev()" disabled>↑</button>
      <button id="searchNextBtn" @click="searchNext()" disabled>↓</button>
      <button @click="closeSearch()" style="background: #999">✕</button>
    </div>

    <!-- ===== USER SWITCHER ===== -->
    <div
      id="userSwitcher"
      style="
        max-width: 600px;
        margin: 8px auto 0px;
        padding: 0 24px;
        text-align: center;
      "
    >
      <div
        style="
          display: inline-flex;
          gap: 8px;
          background: #fff;
          padding: 4px;
          border-radius: 12px;
          box-shadow: 0 1px 4px rgba(0, 0, 0, 0.06);
        "
      >
        <button
          class="user-btn active"
          id="user1Btn"
          @click="switchUser('user1')"
          style="
            padding: 8px 20px;
            border: none;
            border-radius: 10px;
            font-size: 15px;
            cursor: pointer;
            background: transparent;
            color: #666;
            transition: all 0.2s;
          "
        >
          👶 用户一
        </button>
        <button
          class="user-btn"
          id="user2Btn"
          @click="switchUser('user2')"
          style="
            padding: 8px 20px;
            border: none;
            border-radius: 10px;
            font-size: 15px;
            cursor: pointer;
            background: transparent;
            color: #666;
            transition: all 0.2s;
          "
        >
          👶 用户二
        </button>
      </div>
      <div
        id="currentUserLabel"
        style="margin-top: 8px; font-size: 13px; color: #999"
      >
        <span id="currentUserName">当前：用户一</span> &nbsp;|&nbsp; 今日已读
        <strong id="todayReadWords" style="color: #4a90d9">0</strong> 字
        &nbsp;|&nbsp; 共读
        <strong
          id="totalReadWords"
          class="total-read-clickable"
          style="color: #66bb6a"
          @click="openHistoryModal()"
          title="点击查看历史阅读统计"
          >0</strong
        >
        字
      </div>
    </div>

    <!-- ===== UPLOAD AREA ===== -->
    <div class="upload-area" id="uploadArea" @click="$refs.fileInput.click()">
      <div class="icon">📖</div>
      <h2>选择一个 TXT 文件开始阅读</h2>
      <p>支持拖拽文件到此处，或点击选择文件</p>
      <input
        type="file"
        id="fileInput"
        ref="fileInput"
        accept=".txt"
        @change="handleFile($event.currentTarget.files[0])"
      />
    </div>

    <!-- ===== PASTE AREA ===== -->
    <div class="paste-area" id="pasteArea">
      <h3>📋 或直接粘贴文本开始阅读</h3>
      <textarea
        id="pasteTextarea"
        placeholder="在此粘贴文章内容。支持中文文章、英文文章、中英对照文本(格式为一行英文，一行中文...)。若为pdf，可截取图片后使用豆包提取文字。"
      ></textarea>
      <button class="paste-btn" @click="handlePasteText()">开始阅读</button>
    </div>

    <!-- ===== ARTICLE LIST ===== -->
    <div class="article-list" id="articleList" style="display: none">
      <h3 style="font-size: 16px; color: #888; margin-bottom: 12px">
        📂 已阅读文章列表
      </h3>
      <div id="articleListBody"></div>
    </div>

    <!-- ===== READER ===== -->
    <div class="reader" id="reader">
      <div class="reader-content" id="readerContent"></div>
    </div>

    <!-- ===== CHARACTER MODAL ===== -->
    <div class="modal-overlay" id="modalOverlay" @click.self="closeModal()">
      <div class="modal" id="charModal">
        <div class="modal-header">
          <div class="header-actions">
            <button
              class="star-btn"
              id="modalStar"
              @click="toggleCollect()"
              title="收藏此字"
            >
              ☆
            </button>
            <div
              class="category-selector"
              id="modalCategorySelector"
              @click="toggleModalCategoryDropdown($event)"
            >
              <span class="category-label">类别</span>
              <span class="category-value" id="modalCategoryValue">未掌握</span>
              <span class="category-arrow">▾</span>
              <div
                class="category-dropdown"
                id="modalCategoryDropdown"
                @click.stop
              ></div>
            </div>
            <button class="modal-close" @click="closeModal()">✕</button>
          </div>
          <span class="char-display" id="modalChar">字</span>
        </div>
        <div class="modal-body">
          <div class="modal-section">
            <h3 id="modalPinyinLabel">汉语拼音</h3>
            <p
              class="pinyin"
              id="modalPinyin"
              @click="speakChar()"
              title="点击朗读"
              style="cursor: pointer; user-select: none"
            >
              加载中...
            </p>
          </div>
          <div class="modal-section">
            <h3>笔画顺序</h3>
            <div style="text-align: center">
              <img
                id="strokeImg"
                style="
                  width: 180px;
                  height: 180px;
                  border: 2px solid var(--border);
                  border-radius: 12px;
                  background: #fafafa;
                  display: block;
                  margin: 0 auto 8px;
                  object-fit: contain;
                "
                alt="笔画动画加载中..."
              />
              <div
                id="strokeLoading"
                style="color: #999; font-size: 13px; margin-bottom: 8px"
              >
                加载中...
              </div>
              <div class="stroke-controls">
                <button
                  class="btn btn-primary"
                  @click="replayStrokeAnimation()"
                >
                  ▶ 重新播放
                </button>
              </div>
            </div>
          </div>
          <div class="modal-section">
            <h3>
              我的笔记
              <a
                href="https://www.doubao.com"
                target="_blank"
                style="
                  font-size: 13px;
                  color: #4a90d9;
                  text-decoration: none;
                  margin-left: 8px;
                  font-weight: normal;
                "
                >问AI</a
              >
            </h3>
            <textarea
              id="modalNotes"
              placeholder="助记法、要点、多音字区分方法等..."
              @input="saveCurrentNote()"
            ></textarea>
          </div>
          <div class="modal-section">
            <h3>基本解释</h3>
            <p id="modalDefinition">加载中...</p>
          </div>
        </div>
      </div>
    </div>

    <!-- ===== SETTINGS PANEL ===== -->
    <div
      class="settings-overlay"
      id="settingsOverlay"
      @click="closeSettings()"
    ></div>
    <div class="settings-panel" id="settingsPanel">
      <div class="collections-header">
        <h2>⚙ 阅读设置</h2>
        <button
          class="btn btn-primary"
          @click="closeSettings()"
          style="font-size: 13px; padding: 6px 14px"
        >
          关闭
        </button>
      </div>
      <div
        style="
          padding: 24px 20px;
          overflow-y: auto;
          overscroll-behavior: contain;
          flex: 1;
        "
      >
        <div style="margin-bottom: 24px">
          <label
            style="
              font-size: 15px;
              color: #555;
              display: block;
              margin-bottom: 10px;
            "
            >字号：<strong id="fontSizeVal">32</strong>px</label
          >
          <input
            type="range"
            id="fontSizeRange"
            min="18"
            max="80"
            value="32"
            @input="updateFontSize($event.currentTarget.value)"
            style="width: 100%; cursor: pointer"
          />
        </div>
        <div style="margin-bottom: 24px">
          <label
            style="
              font-size: 15px;
              color: #555;
              display: block;
              margin-bottom: 10px;
            "
            >字体</label
          >
          <select
            id="fontFamilySelect"
            @change="updateFontFamily($event.currentTarget.value)"
            style="
              width: 100%;
              padding: 8px 12px;
              border: 1px solid #ddd;
              border-radius: 8px;
              font-size: 15px;
              font-family: inherit;
            "
          >
            <option value="Microsoft YaHei, PingFang SC, sans-serif">
              微软雅黑
            </option>
            <option value="楷体, KaiTi, STKaiti">楷体</option>
            <option value="宋体, SimSun, STSong">宋体</option>
            <option value="黑体, SimHei, STHeiti">黑体</option>
            <option value="仿宋, FangSong, STFangsong">仿宋</option>
            <optgroup label="── 英文字体 ──">
              <option value="Times New Roman, Times, serif">
                Times New Roman
              </option>
              <option value="Georgia, serif">Georgia</option>
              <option value="Arial, Helvetica, sans-serif">Arial</option>
              <option value="Verdana, Geneva, sans-serif">Verdana</option>
              <option value="Trebuchet MS, Helvetica, sans-serif">
                Trebuchet MS
              </option>
              <option value="Tahoma, Geneva, sans-serif">Tahoma</option>
              <option value="Segoe UI, Helvetica, Arial, sans-serif">
                Segoe UI
              </option>
              <option value="Calibri, Segoe UI, sans-serif">Calibri</option>
              <option value="Cambria, Georgia, serif">Cambria</option>
              <option value="Consolas, Monaco, monospace">Consolas</option>
              <option value="Courier New, Courier, monospace">
                Courier New
              </option>
              <option value="Garamond, Times New Roman, serif">Garamond</option>
              <option value="Palatino Linotype, Palatino, serif">
                Palatino
              </option>
              <option value="Book Antiqua, Palatino, serif">
                Book Antiqua
              </option>
            </optgroup>
          </select>
        </div>
        <div style="border-top: 1px solid #eee; margin: 20px 0"></div>
        <div style="margin-bottom: 24px">
          <label
            style="
              font-size: 15px;
              color: #555;
              display: block;
              margin-bottom: 10px;
            "
            >🔊 语音朗读设置</label
          >
        </div>
        <div style="margin-bottom: 20px">
          <label
            style="
              font-size: 14px;
              color: #666;
              display: block;
              margin-bottom: 8px;
            "
            >朗读语言</label
          >
          <select
            id="speechLangSelect"
            @change="
              onSpeechLangChange();
              saveSettings();
            "
            style="
              width: 100%;
              padding: 8px 12px;
              border: 1px solid #ddd;
              border-radius: 8px;
              font-size: 15px;
              font-family: inherit;
            "
          >
            <option value="zh-CN">中文</option>
            <option value="en-US">英文</option>
            <option value="ja-JP">日语</option>
            <option value="ko-KR">韩语</option>
            <option value="fr-FR">法语</option>
            <option value="de-DE">德语</option>
            <option value="es-ES">西班牙语</option>
            <option value="ru-RU">俄语</option>
          </select>
        </div>
        <div style="margin-bottom: 20px">
          <label
            style="
              font-size: 14px;
              color: #666;
              display: block;
              margin-bottom: 8px;
            "
            >发音人</label
          >
          <div
            style="display: flex; gap: 8px; align-items: center; min-width: 0"
          >
            <select
              id="speechVoiceSelect"
              @change="onSpeechVoiceChange"
              style="
                flex: 1;
                min-width: 0;
                padding: 8px 12px;
                border: 1px solid #ddd;
                border-radius: 8px;
                font-size: 15px;
                font-family: inherit;
              "
            >
              <option value="">系统默认</option>
            </select>
            <button
              @click="testSpeechVoice()"
              style="
                flex-shrink: 0;
                padding: 6px 10px;
                border: 1px solid #ddd;
                border-radius: 8px;
                background: #fff;
                cursor: pointer;
                font-size: 16px;
              "
              title="测试发音"
            >
              🔊
            </button>
          </div>
        </div>
        <div style="margin-bottom: 24px">
          <label
            style="
              font-size: 14px;
              color: #666;
              display: flex;
              align-items: center;
              gap: 8px;
              margin-bottom: 8px;
            "
            >朗读速度：<strong id="speechRateVal">0.6</strong>x</label
          >
          <input
            type="range"
            id="speechRateRange"
            min="0.5"
            max="2"
            step="0.1"
            value="0.6"
            @input="updateSpeechRate($event.currentTarget.value)"
            style="width: 100%; cursor: pointer"
          />
        </div>
        <div style="margin-bottom: 20px">
          <label
            style="
              font-size: 14px;
              color: #666;
              display: block;
              margin-bottom: 8px;
            "
            >朗读模式</label
          >
          <select
            id="speechModeSelect"
            @change="saveSettings()"
            style="
              width: 100%;
              padding: 8px 12px;
              border: 1px solid #ddd;
              border-radius: 8px;
              font-size: 15px;
              font-family: inherit;
            "
          >
            <option value="continuous">连续朗读（读完后继续下一段）</option>
            <option value="loop">循环朗读（重复当前段）</option>
            <option value="single">单段朗读（读完当前段停止）</option>
          </select>
        </div>
        <div style="margin-bottom: 24px">
          <label
            style="
              font-size: 14px;
              color: #666;
              display: flex;
              align-items: center;
              gap: 8px;
              margin-bottom: 8px;
            "
            >段间停顿：<strong id="speechPauseVal">0.5</strong>秒</label
          >
          <input
            type="range"
            id="speechPauseRange"
            min="0"
            max="5"
            step="0.1"
            value="0.5"
            @input="updateSpeechPause($event.currentTarget.value)"
            style="width: 100%; cursor: pointer"
          />
        </div>
        <div style="border-top: 1px solid #eee; margin: 24px 0"></div>
        <div style="margin-bottom: 20px">
          <label
            style="
              font-size: 15px;
              color: #555;
              display: block;
              margin-bottom: 10px;
            "
            >🔍 查询引擎设置</label
          >
          <select
            id="queryEngineSelect"
            @change="
              onQueryEngineChange();
              saveSettings();
            "
            style="
              width: 100%;
              padding: 8px 12px;
              border: 1px solid #ddd;
              border-radius: 8px;
              font-size: 15px;
              font-family: inherit;
            "
          >
            <option value="zh">中文（查询汉字拼音和释义）</option>
            <option value="en">英文（查询英语单词音标和翻译）</option>
          </select>
          <div style="color: red; font-size: 12px; margin-top: 4px">
            请正确设置，否则阅读时无法点击查询。
          </div>
        </div>
        <div style="border-top: 1px solid #eee; margin: 24px 0"></div>
        <div style="margin-bottom: 20px">
          <label
            style="
              font-size: 15px;
              color: #555;
              display: block;
              margin-bottom: 12px;
            "
            >⭐ 收藏设置</label
          >
          <label
            style="
              display: flex;
              align-items: center;
              gap: 10px;
              font-size: 14px;
              color: #666;
              cursor: pointer;
            "
          >
            <input
              type="checkbox"
              id="autoCollectCheckbox"
              @change="saveSettings()"
              checked
              style="width: 18px; height: 18px; cursor: pointer"
            />
            查询单字或词组时自动加入收藏
          </label>
          <p>
            *
            点击单词可快速查询此单词；用鼠标选择多个单词后，点击可快速查询此词组。
          </p>
        </div>
        <div style="border-top: 1px solid #eee; margin: 24px 0"></div>
        <div style="margin-bottom: 16px">
          <label
            style="
              font-size: 15px;
              color: #555;
              display: block;
              margin-bottom: 12px;
            "
            >📦 数据备份与恢复</label
          >
          <p style="font-size: 12px; color: #999; margin-bottom: 12px">
            导出或导入全部数据，包括已读文章、收藏夹和设置参数
          </p>
        </div>
        <div style="display: flex; gap: 10px">
          <button
            class="btn btn-primary"
            @click="exportAllData()"
            style="flex: 1; background: #4a90d9; color: #fff"
          >
            📤 导出全部数据
          </button>
          <button
            class="btn btn-primary"
            @click="$refs.importAllInput.click()"
            style="flex: 1; background: #4a90d9; color: #fff"
          >
            📥 导入全部数据
          </button>
          <input
            type="file"
            id="importAllInput"
            ref="importAllInput"
            accept=".json"
            style="display: none"
            @change="importAllData($event.currentTarget.files[0])"
          />
        </div>
        <div style="margin-top: 16px">
          <button
            class="btn btn-primary"
            @click="clearAllData()"
            style="width: 100%; background: #e74c3c; color: #fff"
          >
            🗑️ 清空当前用户的数据
          </button>
        </div>
        <div style="margin-top: 24px">
          <label
            style="
              font-size: 15px;
              color: #555;
              display: block;
              margin-bottom: 8px;
            "
            >🔄 软件更新地址</label
          >
          <a
            href="https://note.youdao.com/s/MI81scdr"
            target="_blank"
            style="font-size: 14px; color: #4a90d9; text-decoration: none"
            >https://note.youdao.com/s/MI81scdr</a
          >
        </div>
      </div>
    </div>

    <!-- ===== HISTORY STATS MODAL ===== -->
    <div
      class="history-modal-overlay"
      id="historyModalOverlay"
      @click.self="closeHistoryModal()"
    >
      <div class="history-modal">
        <div class="history-modal-header">
          <h2>📊 阅读历史统计</h2>
          <button class="history-modal-close" @click="closeHistoryModal()">
            ✕
          </button>
        </div>
        <div class="history-modal-body" id="historyModalBody">
          <!-- Content will be rendered by JS -->
        </div>
      </div>
    </div>

    <!-- ===== COLLECTIONS PANEL ===== -->
    <div
      class="collections-overlay"
      id="collectionsOverlay"
      @click="closeCollections()"
    ></div>
    <div class="collections-panel" id="collectionsPanel">
      <div class="collections-header">
        <h2>
          <span
            id="colPanelToggle"
            @click="toggleCollectionsFullscreen()"
            style="
              cursor: pointer;
              display: inline-block;
              transition: transform 0.2s;
            "
            title="展开/收起"
            >◀</span
          >
          收藏夹<span class="col-filter-wrap">
            <button class="col-filter-btn" @click="toggleColFilter($event)">
              <span class="filter-arrow" id="filterArrow">0 ▾</span>
            </button>
            <div class="col-filter-dropdown" id="colFilterDropdown"></div>
          </span>
        </h2>
        <button
          class="btn btn-primary"
          @click="exportCollectionsToWordList()"
          style="font-size: 13px; padding: 6px 14px; margin-right: 6px"
        >
          导出
        </button>
        <button
          class="btn btn-primary"
          @click="closeCollections()"
          style="font-size: 13px; padding: 6px 14px"
        >
          关闭
        </button>
      </div>
      <div class="collections-body" id="collectionsBody"></div>
    </div>
  </div>
</template>

<script>
import { mapState } from "vuex";
import { files as api } from "@/api";
import * as auth from "@/utils/auth";
import localforage from "localforage";
import { pinyin as getPinyin } from "pinyin-pro";

const DB_VERSION = 7;
const DB_STORE = "articles";
const defaultCategories = ["未掌握", "好词好句"];

export default {
  name: "reading",
  data() {
    return {
      collections: {},
      removedNotes: {},
      colCategoryFilter: "",
      colSearchText: "",
      userCategories: [],
      lastUsedCategory: "未掌握",
      currentChar: "",
      queryEngine: "zh",
      ecdictLoaded: false,
      rawText: "",
      speechVoices: [],
      speechWarmedUp: false,
      speechWarmUpPending: false,
      lastReadStartIndex: -1,
      justSelectedWord: false,
      voiceByLang: {},
      searchResults: [],
      currentSearchIndex: -1,
      currentUser: "user1",
      currentArticleName: "",
      paraReadRecords: {},
      scrollSaveTimer: null,
      currentAlternateMode: null,
      isReadAloud: false,
      isEditMode: false,
      readAloudTimer: null,
      lastSpeakingEl: null,
      collectionLowerIdx: null,
      persistCollectionsTimer: null,
      serverSyncTimer: null,
      syncInProgress: false,
      onOffline: Number(window.localStorage.getItem("isOffline")) == 1,
    };
  },
  computed: {
    ...mapState(["user"]),
  },
  created() {
    // 词典数据体积很大，放在实例上而非 data 中，避免 Vue 深度观测造成卡顿
    this.ecdictData = null;
  },
  async mounted() {
    // 登录过期时直接访问本页：路由未配置 requiresAuth，页面壳会正常渲染但取不到数据。
    // 统一提示并退回登录页，避免出现空页面/空数据且无提示的静默失败。
    if (!this.user) {
      this.notifyLoginExpired();
      return;
    }
    this.exposeGlobalHandlers();
    await this.init();
    // 进入后先读取服务器备份（覆盖本地缓存），失败再用本地缓存兜底
    await this.loadReadingData();
  },
  beforeDestroy() {
    if (this.serverSyncTimer) {
      clearTimeout(this.serverSyncTimer);
      this.serverSyncTimer = null;
      // 卸载前把待写入的改动立即回写一次
      this.syncToServer();
    }
    this.removeDocumentListeners();
    this.unexposeGlobalHandlers();
  },
  methods: {
    // 登录状态过期提示：提示后清除登录态并跳转登录页
    notifyLoginExpired() {
      alert("登陆状态已过期，请重新登陆");
      auth.logout();
    },
    // 动态生成的 HTML（innerHTML）中的内联事件仍按全局函数调用，
    // 这里在挂载时把对应方法挂到 window，卸载时恢复，行为与 b.html 一致
    exposeGlobalHandlers() {
      this._globalHandlersBackup = {};
      [
        "openArticle",
        "copyArticleToClipboard",
        "deleteArticle",
        "readFromPara",
        "openEnglishSpan",
        "openCharModal",
        "openWordModal",
        "toggleZhEnTranslation",
        "onParaCheckboxChange",
        "toggleCollectionDetail",
        "deleteCollection",
        "setColFilter",
        "setColSearch",
        "selectModalCategory",
        "createModalCustomCategory",
      ].forEach((name) => {
        this._globalHandlersBackup[name] = window[name];
        window[name] = this[name].bind(this);
      });
    },
    unexposeGlobalHandlers() {
      if (!this._globalHandlersBackup) return;
      Object.keys(this._globalHandlersBackup).forEach((name) => {
        window[name] = this._globalHandlersBackup[name];
      });
      this._globalHandlersBackup = null;
    },
    removeDocumentListeners() {
      this.stopReadAloud();
      if (this.scrollSaveTimer) clearTimeout(this.scrollSaveTimer);
      if (this.readAloudTimer) clearTimeout(this.readAloudTimer);
      if (this.persistCollectionsTimer)
        clearTimeout(this.persistCollectionsTimer);
      if (window.speechSynthesis) window.speechSynthesis.cancel();
      if (this._warmUpOnceHandler) {
        document.removeEventListener(
          "pointerdown",
          this._warmUpOnceHandler,
          true
        );
        this._warmUpOnceHandler = null;
      }
      window.removeEventListener("scroll", this.onWindowScroll);
      document.removeEventListener("click", this.handleOutsideClick);
      document.removeEventListener("touchmove", this.onTouchMove);
      document.removeEventListener("touchend", this.onTouchEnd);
      document.removeEventListener("gesturestart", this.onGestureStart);
      document.removeEventListener("gesturechange", this.onGestureChange);
      document.removeEventListener("gestureend", this.onGestureEnd);
      document.removeEventListener("visibilitychange", this.onVisibilityChange);
    },
    // 页面隐藏时立即回写，降低直接关闭页面导致改动未落盘的概率
    onVisibilityChange() {
      if (document.visibilityState === "hidden" && this.serverSyncTimer) {
        clearTimeout(this.serverSyncTimer);
        this.serverSyncTimer = null;
        this.syncToServer();
      }
    },
    onTouchMove(e) {
      if (e.touches.length > 1) e.preventDefault();
    },
    onTouchEnd(e) {
      const now = Date.now();
      if (now - (this._lastTouchEnd || 0) <= 300) e.preventDefault();
      this._lastTouchEnd = now;
    },
    onGestureStart(e) {
      e.preventDefault();
    },
    onGestureChange(e) {
      e.preventDefault();
    },
    onGestureEnd(e) {
      e.preventDefault();
    },
    // 退出登录：复用项目既有的 auth.logout（清除 JWT/用户信息并跳转 /login）
    // 退出前若有待回写的改动，先同步一次，避免登录态清除后请求失败
    async logout() {
      if (this.serverSyncTimer) {
        clearTimeout(this.serverSyncTimer);
        this.serverSyncTimer = null;
        await this.syncToServer();
      }
      auth.logout();
    },
    // 所有内容统一保存在同一个 PDJ-Reading.json 中，按本地用户（user1/user2）分区
    getBackupPath() {
      return "/files/!PDJ/user-" + this.user.username + "/PDJ-Reading.json";
    },
    getBackupCacheKey() {
      return this.user.username + "/PDJ-Reading.json";
    },
    // 校验 PDJ-Reading.json 结构：{ _type, users: { user1: {...}, user2: {...} } }
    isReadingFile(data) {
      return (
        !!data &&
        data._type === "PDJ阅读天天练备份" &&
        !!data.users &&
        typeof data.users === "object"
      );
    },
    // 读取某个本地用户的全部数据（用于写入 JSON 中 users[该用户] 分区）
    async buildProfileData(user) {
      const articles = await this.dbGetAll("articles", user);
      const collectionsItems = await this.dbGetAll("collections", user);
      const settings = await this.dbGet("settings", "app_settings", user);
      const paraRead = await this.dbGetAll("para_read", user);
      const removedNotes = await this.dbGetAll("removed_notes", user);
      const scrollPos = await this.dbGetAll("scroll_pos", user);
      const articleLang = await this.dbGetAll("article_lang", user);
      return {
        articles: articles,
        collections: collectionsItems,
        settings: settings || null,
        paraRead: paraRead,
        removedNotes: removedNotes,
        scrollPos: scrollPos,
        articleLang: articleLang,
      };
    },
    // 组装完整的 PDJ-Reading.json：用户一、用户二的数据一起写入同一个文件
    async buildBackupData() {
      return {
        _type: "PDJ阅读天天练备份",
        _version: 4,
        _date: new Date().toISOString(),
        users: {
          user1: await this.buildProfileData("user1"),
          user2: await this.buildProfileData("user2"),
        },
      };
    },
    // 用某个用户分区的数据整体替换该用户的本地数据（登录读取/导入备份时使用）
    async replaceLocalWithProfile(profile, user) {
      const db = await this.openDB(user);
      const stores = [
        "articles",
        "collections",
        "settings",
        "para_read",
        "removed_notes",
        "scroll_pos",
        "article_lang",
      ];
      await new Promise((resolve, reject) => {
        const tx = db.transaction(stores, "readwrite");
        stores.forEach((name) => tx.objectStore(name).clear());
        tx.oncomplete = resolve;
        tx.onerror = (e) => reject(e.target.error);
      });
      const data = profile || {};
      for (const article of data.articles || []) {
        if (article && article.name)
          await this.dbPut("articles", article, user);
      }
      for (const item of data.collections || []) {
        if (!item || !item.char) continue;
        await this.dbPut(
          "collections",
          { ...item, category: item.category || "未掌握" },
          user
        );
      }
      for (const rec of data.paraRead || []) {
        if (rec && rec.id) await this.dbPut("para_read", rec, user);
      }
      for (const note of data.removedNotes || []) {
        if (note && note.char) await this.dbPut("removed_notes", note, user);
      }
      for (const pos of data.scrollPos || []) {
        if (pos && pos.id) await this.dbPut("scroll_pos", pos, user);
      }
      for (const lang of data.articleLang || []) {
        if (lang && lang.name) await this.dbPut("article_lang", lang, user);
      }
      if (data.settings) await this.dbPut("settings", data.settings, user);
    },
    // 刷新当前用户界面（合并/导入数据后调用）
    async refreshReadingUI() {
      this.invalidateCollectionLowerIdx();
      await this.loadCollections();
      await this.loadRemovedNotes();
      await this.loadParaReadRecords();
      this.updateReadStatsDisplay();
      this.renderCollections();
      await this.loadSettings();
      await this.renderArticleList();
      if (this.rawText) this.renderText(this.rawText);
    },
    // 登录/刷新后：从服务器读取 PDJ-Reading.json，并用它覆盖浏览器里两个用户的全部数据
    async loadReadingData() {
      if (!this.user || !this.user.username) return;
      let serverData = null;
      let serverText = null;
      if (!this.onOffline) {
        try {
          const res = await api.fetch(this.getBackupPath());
          const text =
            typeof res.content === "string"
              ? res.content
              : JSON.stringify(res.content);
          const data = JSON.parse(text);
          if (this.isReadingFile(data)) {
            serverData = data;
            serverText = text;
          }
        } catch (e) {
          // 文件不存在或读取失败，走缓存兜底
        }
      }

      const cachedText = await localforage.getItem(this.getBackupCacheKey());
      let cachedData = null;
      if (cachedText) {
        try {
          const data = JSON.parse(cachedText);
          if (this.isReadingFile(data)) cachedData = data;
        } catch (e) {
          // 缓存内容损坏，忽略
        }
      }

      // 服务器与缓存都有内容且不一致：交给用户选择以哪一份为准
      if (serverData && cachedData) {
        if (
          this.normalizeReadingFileText(serverText) !==
          this.normalizeReadingFileText(cachedText)
        ) {
          const useServer = window.confirm(
            "服务器内容与浏览器缓存中的内容不同！点击确定将使用服务器中的内容；点击取消将使用缓存中的内容并同步到服务器。"
          );
          if (!useServer) {
            // 使用缓存内容覆盖本地，并把缓存内容同步到服务器
            await this.useReadingFile(cachedData, cachedText);
            await this.syncToServer();
            this.showToast("已使用浏览器缓存中的内容，并同步到服务器");
            return;
          }
        }
        // 使用服务器内容覆盖本地
        await this.useReadingFile(serverData, serverText);
        return;
      }

      if (serverData) {
        await this.useReadingFile(serverData, serverText);
        return;
      }
      if (cachedData) {
        await this.useReadingFile(cachedData, cachedText);
        this.showToast("未能读取服务器文件，当前使用本地缓存数据");
        return;
      }

      // 服务器与缓存都没有可用数据：保留本地数据，并标记待回写
      window.localStorage.setItem("readingNeedUpdate", "1");
      this.scheduleServerSync();
    },
    // 比较文件内容时忽略每次上传都会更新的 _date，避免误判为“内容不同”
    normalizeReadingFileText(text) {
      try {
        const data = JSON.parse(text);
        if (data && typeof data === "object") delete data._date;
        return JSON.stringify(data);
      } catch (e) {
        return text;
      }
    },
    // 用指定文件内容覆盖两个用户的本地数据与浏览器缓存
    async useReadingFile(fileData, text) {
      if (fileData.users.user1) {
        await this.replaceLocalWithProfile(fileData.users.user1, "user1");
      }
      if (fileData.users.user2) {
        await this.replaceLocalWithProfile(fileData.users.user2, "user2");
      }
      if (text) await localforage.setItem(this.getBackupCacheKey(), text);
      window.localStorage.setItem("readingNeedUpdate", "0");
      await this.refreshReadingUI();
    },
    // 内容变动后防抖回写：只在有实际写入时触发，不做任何轮询
    scheduleServerSync() {
      if (!this.user || !this.user.username) return;
      if (this.serverSyncTimer) clearTimeout(this.serverSyncTimer);
      this.serverSyncTimer = setTimeout(() => {
        this.serverSyncTimer = null;
        this.syncToServer();
      }, 1000);
    },
    async syncToServer() {
      if (!this.user || !this.user.username) return;
      if (this.syncInProgress) return;
      this.syncInProgress = true;
      try {
        // 两个用户的数据一起读写进同一个文件，任何变化都整份上传
        const backup = await this.buildBackupData();
        const text = JSON.stringify(backup, null, 2);
        await localforage.setItem(this.getBackupCacheKey(), text);
        window.localStorage.setItem("readingNeedUpdate", "1");
        if (!this.onOffline) {
          await api.post(this.getBackupPath(), text, true);
          window.localStorage.setItem("readingNeedUpdate", "0");
        }
      } catch (e) {
        window.localStorage.setItem("readingNeedUpdate", "1");
        console.error("向服务器保存文件失败：" + this.getBackupPath(), e);
      } finally {
        this.syncInProgress = false;
      }
    },

    // ============================================================
    //  STATE
    // ============================================================
    getDBName(user) {
      return "PDJReadingDB_" + (user || this.currentUser);
    },

    // ============================================================
    //  INDEXEDDB HELPERS
    // ============================================================
    openDB(user) {
      const dbName = this.getDBName(user);
      return new Promise((resolve, reject) => {
        const req = indexedDB.open(dbName, DB_VERSION);
        req.onupgradeneeded = (e) => {
          const db = e.target.result;
          const oldVersion = e.oldVersion;
          if (oldVersion < 1) {
            if (!db.objectStoreNames.contains("articles")) {
              db.createObjectStore("articles", { keyPath: "name" });
            }
          }
          if (oldVersion < 2) {
            if (!db.objectStoreNames.contains("collections")) {
              db.createObjectStore("collections", { keyPath: "char" });
            }
            if (!db.objectStoreNames.contains("settings")) {
              db.createObjectStore("settings", { keyPath: "id" });
            }
          }
          if (oldVersion < 3) {
            if (!db.objectStoreNames.contains("para_read")) {
              db.createObjectStore("para_read", { keyPath: "id" });
            }
          }
          if (oldVersion < 4) {
            if (!db.objectStoreNames.contains("scroll_pos")) {
              db.createObjectStore("scroll_pos", { keyPath: "id" });
            }
          }
          if (oldVersion < 5) {
            if (!db.objectStoreNames.contains("removed_notes")) {
              db.createObjectStore("removed_notes", { keyPath: "char" });
            }
          }
          if (oldVersion < 6) {
            if (!db.objectStoreNames.contains("ecdict_cache")) {
              db.createObjectStore("ecdict_cache", { keyPath: "id" });
            }
            if (!db.objectStoreNames.contains("article_lang")) {
              db.createObjectStore("article_lang", { keyPath: "name" });
            }
          }
          if (oldVersion < 7) {
            // 版本 7：与原页面一致，仅预留升级位
          }
        };
        req.onsuccess = (e) => resolve(e.target.result);
        req.onerror = (e) => {
          const err = e.target.error;
          if (err.name === "VersionError") {
            const req2 = indexedDB.open(dbName);
            req2.onsuccess = (e2) => resolve(e2.target.result);
            req2.onerror = (e2) => reject(e2.target.error);
          } else {
            reject(err);
          }
        };
      });
    },

    async dbPut(storeName, data, user) {
      const db = await this.openDB(user);
      return new Promise((resolve, reject) => {
        const tx = db.transaction(storeName, "readwrite");
        tx.objectStore(storeName).put(data);
        tx.oncomplete = resolve;
        tx.onerror = (e) => reject(e.target.error);
      });
    },

    async dbGet(storeName, key, user) {
      const db = await this.openDB(user);
      return new Promise((resolve, reject) => {
        const tx = db.transaction(storeName, "readonly");
        const req = tx.objectStore(storeName).get(key);
        req.onsuccess = () => resolve(req.result);
        req.onerror = (e) => reject(e.target.error);
      });
    },

    async dbGetAll(storeName, user) {
      const db = await this.openDB(user);
      return new Promise((resolve, reject) => {
        const tx = db.transaction(storeName, "readonly");
        const req = tx.objectStore(storeName).getAll();
        req.onsuccess = () => resolve(req.result);
        req.onerror = (e) => reject(e.target.error);
      });
    },

    async dbDelete(storeName, key, user) {
      const db = await this.openDB(user);
      return new Promise((resolve, reject) => {
        const tx = db.transaction(storeName, "readwrite");
        tx.objectStore(storeName).delete(key);
        tx.oncomplete = resolve;
        tx.onerror = (e) => reject(e.target.error);
      });
    },

    async dbSaveArticle(name, content) {
      await this.dbPut(DB_STORE, { name, content, time: Date.now() });
      this.scheduleServerSync();
    },

    async dbDeleteArticle(name) {
      return this.dbDelete(DB_STORE, name);
    },

    // ============================================================
    //  PARAGRAPH READ RECORDS
    // ============================================================
    getParaRecordId(articleName, paraIndex) {
      return articleName + "::" + paraIndex;
    },

    getTodayStr() {
      const d = new Date();
      const y = d.getFullYear();
      const m = String(d.getMonth() + 1).padStart(2, "0");
      const day = String(d.getDate()).padStart(2, "0");
      return y + "-" + m + "-" + day;
    },

    async loadParaReadRecords() {
      try {
        const all = await this.dbGetAll("para_read");
        this.paraReadRecords = {};
        for (const rec of all) {
          this.paraReadRecords[rec.id] = {
            wordCount: rec.wordCount,
            date: rec.date,
            count: rec.count || 1,
          };
        }
      } catch (e) {
        console.error("Load para read records failed:", e);
      }
    },

    async saveParaReadRecord(articleName, paraIndex, wordCount, count) {
      const id = this.getParaRecordId(articleName, paraIndex);
      const date = this.getTodayStr();
      const record = { id, wordCount, date, count };
      try {
        await this.dbPut("para_read", record);
        this.paraReadRecords[id] = { wordCount, date, count };
        this.scheduleServerSync();
      } catch (e) {
        console.error("Save para read record failed:", e);
      }
      return date;
    },

    getParaReadRecord(articleName, paraIndex) {
      const id = this.getParaRecordId(articleName, paraIndex);
      return this.paraReadRecords[id] || null;
    },

    countWordsWithoutPunctuation(text) {
      // Remove punctuation and whitespace, count remaining characters
      // CJK chars count as 1 each, English words count as 1 each
      let count = 0;
      // Count CJK characters
      const cjkMatch = text.match(/[\u4e00-\u9fff\u3400-\u4dbf]/g);
      if (cjkMatch) count += cjkMatch.length;
      // Count English words (sequences of letters)
      const enWords = text.match(/[a-zA-Z]+/g);
      if (enWords) count += enWords.length;
      return count;
    },

    getTodayReadWords() {
      const today = this.getTodayStr();
      let total = 0;
      for (const id in this.paraReadRecords) {
        if (this.paraReadRecords[id].date === today) {
          total += this.paraReadRecords[id].wordCount;
        }
      }
      return total;
    },

    getTotalReadWords() {
      let total = 0;
      for (const id in this.paraReadRecords) {
        total += this.paraReadRecords[id].wordCount;
      }
      return total;
    },

    updateReadStatsDisplay() {
      const todayWords = this.getTodayReadWords();
      const totalWords = this.getTotalReadWords();
      const todayEl = document.getElementById("todayReadWords");
      const totalEl = document.getElementById("totalReadWords");
      if (todayEl) todayEl.textContent = todayWords;
      if (totalEl) totalEl.textContent = totalWords;
    },

    getDailyReadStats() {
      const daily = {};
      for (const id in this.paraReadRecords) {
        const record = this.paraReadRecords[id];
        if (!daily[record.date]) {
          daily[record.date] = 0;
        }
        daily[record.date] += record.wordCount;
      }
      // Sort by date descending
      const sorted = Object.entries(daily).sort((a, b) =>
        b[0].localeCompare(a[0])
      );
      return sorted;
    },

    // ============================================================
    //  SCROLL POSITION PERSISTENCE
    // ============================================================
    saveScrollPos() {
      if (!this.currentArticleName) return;
      this.dbPut("scroll_pos", {
        id: this.currentArticleName,
        scrollY: window.scrollY,
      });
      // 阅读进度也是文件内容的一部分，滚动停止后再防抖上传
      this.scheduleServerSync();
    },

    restoreScrollPos(articleName) {
      return this.dbGet("scroll_pos", articleName)
        .then((record) => {
          if (record && record.scrollY > 0) {
            window.scrollTo(0, record.scrollY);
          }
        })
        .catch(() => {});
    },

    startScrollTracking() {
      window.addEventListener("scroll", this.onWindowScroll);
    },

    onWindowScroll() {
      if (this.scrollSaveTimer) clearTimeout(this.scrollSaveTimer);
      this.scrollSaveTimer = setTimeout(() => this.saveScrollPos(), 300);
    },

    getWeekdayStr(dateStr) {
      const weekdays = ["周日", "周一", "周二", "周三", "周四", "周五", "周六"];
      const d = new Date(dateStr + "T00:00:00");
      return weekdays[d.getDay()];
    },

    getReadDaysCount() {
      const days = new Set();
      for (const id in this.paraReadRecords) {
        days.add(this.paraReadRecords[id].date);
      }
      return days.size;
    },

    openHistoryModal() {
      const overlay = document.getElementById("historyModalOverlay");
      const body = document.getElementById("historyModalBody");
      const dailyStats = this.getDailyReadStats();
      const totalWords = this.getTotalReadWords();
      const daysCount = this.getReadDaysCount();

      let html = "";

      // Summary section
      html += `<div class="history-summary">
    <div class="history-summary-item">
      <div class="num">${totalWords}</div>
      <div class="label">累计阅读（字）</div>
    </div>
    <div class="history-summary-item">
      <div class="num">${daysCount}</div>
      <div class="label">阅读天数</div>
    </div>
    <div class="history-summary-item">
      <div class="num">${
        dailyStats.length > 0 ? Math.round(totalWords / daysCount) : 0
      }</div>
      <div class="label">日均阅读（字）</div>
    </div>
  </div>`;

      // Daily list
      if (dailyStats.length === 0) {
        html +=
          '<div class="history-empty">暂无阅读记录<br>开始阅读后这里会显示统计数据</div>';
      } else {
        html +=
          '<div style="font-size:14px;color:#888;margin-bottom:8px;">每日阅读详情</div>';
        for (const [date, words] of dailyStats) {
          const isToday = date === this.getTodayStr();
          const weekday = this.getWeekdayStr(date);
          html += `<div class="history-day-item">
        <div class="history-day-date">${date}<span class="weekday">${weekday}${
          isToday ? " · 今天" : ""
        }</span></div>
        <div class="history-day-words">${words} 字</div>
      </div>`;
        }
      }

      // Reference reading guide
      html += `<div class="reading-guide">
    <div class="reading-guide-title">九年义务教育推荐最低课外阅读量</div>
    <div class="reading-guide-section">
      <div class="reading-guide-grade">低年级（1-2 年级，合计 5 万字）</div>
      <div class="reading-guide-row"><span class="guide-year">一年级</span><span>约 2 万字，日均 150 字，每日 15 分钟</span></div>
      <div class="reading-guide-row"><span class="guide-year">二年级</span><span>约 3 万字，日均 250 字，每日 20 分钟</span></div>
    </div>
    <div class="reading-guide-section">
      <div class="reading-guide-grade">中年级（3-4 年级，合计 40 万字）</div>
      <div class="reading-guide-row"><span class="guide-year">三年级</span><span>约 19 万字，日均 1300 字，每日 25–30 分钟</span></div>
      <div class="reading-guide-row"><span class="guide-year">四年级</span><span>约 21 万字，日均 1500 字，每日 30 分钟</span></div>
    </div>
    <div class="reading-guide-section">
      <div class="reading-guide-grade">高年级（5-6 年级，合计 100 万字）</div>
      <div class="reading-guide-row"><span class="guide-year">五年级</span><span>45 万字，日均 2000 字</span></div>
      <div class="reading-guide-row"><span class="guide-year">六年级</span><span>55 万字，日均 2200 字</span></div>
    </div>
    <div class="reading-guide-section">
      <div class="reading-guide-grade">初中三年（合计 260 万字）</div>
      <div class="reading-guide-row"><span class="guide-year">七年级</span><span>80 万字</span></div>
      <div class="reading-guide-row"><span class="guide-year">八年级</span><span>90 万字</span></div>
      <div class="reading-guide-row"><span class="guide-year">九年级</span><span>90 万字</span></div>
      <div class="reading-guide-note">日均阅读 2500–3500 字，兼顾名著精读与泛读。</div>
    </div>
  </div>`;

      body.innerHTML = html;
      overlay.classList.add("show");
    },

    closeHistoryModal() {
      document.getElementById("historyModalOverlay").classList.remove("show");
    },

    async dbGetAllArticles() {
      return this.dbGetAll(DB_STORE);
    },

    async renderArticleList() {
      const articles = await this.dbGetAllArticles();
      const container = document.getElementById("articleList");
      const body = document.getElementById("articleListBody");

      if (articles.length === 0) {
        container.style.display = "none";
        return;
      }

      container.style.display = "";
      // Sort by time desc
      articles.sort((a, b) => (b.time || 0) - (a.time || 0));

      let html = "";
      articles.forEach((a) => {
        const date = a.time ? new Date(a.time).toLocaleString("zh-CN") : "";
        const size = a.content ? a.content.length : 0;
        const jsName = this.jsArg(a.name);
        html += `<div class="article-item" onclick="openArticle(${jsName})" oncontextmenu="event.preventDefault();copyArticleToClipboard(${jsName})">
      <span class="art-icon">📄</span>
      <div class="art-info">
        <div class="art-name">${this.escapeHtml(a.name)}</div>
        <div class="art-meta">${date} · ${size} 字</div>
      </div>
      <button class="art-del" onclick="event.stopPropagation();deleteArticle(${jsName})" title="删除">✕</button>
    </div>`;
      });
      body.innerHTML = html;
    },

    async openArticle(name) {
      const db = await this.openDB();
      const tx = db.transaction(DB_STORE, "readonly");
      const req = tx.objectStore(DB_STORE).get(name);
      req.onsuccess = async () => {
        if (!req.result) return;
        this.rawText = req.result.content;
        this.currentArticleName = name;
        await this.detectAndSetLanguage(this.rawText);
        this.currentAlternateMode = this.detectAlternateZhEn(this.rawText);
        this.renderText(this.rawText);
        document.getElementById("uploadArea").style.display = "none";
        document.getElementById("pasteArea").style.display = "none";
        document.getElementById("articleList").style.display = "none";
        document.getElementById("userSwitcher").style.display = "none";
        document.getElementById("reader").classList.add("show");
        this.setHeaderHomeVisible(true);
        document.getElementById("headerSearchBtn").style.display = "";
        document.getElementById("headerEditBtn").style.display = "";
        this.restoreScrollPos(name);
      };
    },

    async deleteArticle(name) {
      if (
        !confirm("确定要删除这篇文章吗？\n\n单击右键可先复制到剪贴板以便备份。")
      )
        return;
      await this.dbDeleteArticle(name);
      this.dbDelete("scroll_pos", name).catch(() => {});
      this.renderArticleList();
      this.scheduleServerSync();
    },

    async copyArticleToClipboard(name) {
      const db = await this.openDB();
      const tx = db.transaction(DB_STORE, "readonly");
      const req = tx.objectStore(DB_STORE).get(name);
      req.onsuccess = () => {
        if (!req.result) return;
        const text = req.result.content;
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard
            .writeText(text)
            .then(() => this.showToast("文章已复制到剪贴板"))
            .catch(() => this.fallbackCopy(text));
        } else {
          this.fallbackCopy(text);
        }
      };
    },

    fallbackCopy(text) {
      const ta = document.createElement("textarea");
      ta.value = text;
      ta.style.position = "fixed";
      ta.style.opacity = "0";
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand("copy");
        this.showToast("文章已复制到剪贴板");
      } catch (err) {
        this.showToast("复制失败");
      }
      document.body.removeChild(ta);
    },

    showToast(msg) {
      let toast = document.getElementById("globalToast");
      if (!toast) {
        toast = document.createElement("div");
        toast.id = "globalToast";
        toast.className = "toast";
        // 组件样式以 #readingApp 为前缀，toast 需挂到组件根节点内
        this.$el.appendChild(toast);
      }
      toast.textContent = msg;
      toast.classList.add("show");
      setTimeout(() => toast.classList.remove("show"), 2000);
    },

    async init() {
      await this.loadCollections();
      await this.loadRemovedNotes();
      this.renderCollections();
      await this.loadSettings();
      await this.loadParaReadRecords();
      this.updateReadStatsDisplay();
      await this.renderArticleList();

      // Load speech voices
      if (window.speechSynthesis) {
        this.loadSpeechVoices();
        window.speechSynthesis.addEventListener("voiceschanged", () => {
          this.loadSpeechVoices();
          this.warmUpSpeech();
        });
        // 预热语音引擎：先静默试一次（部分浏览器允许），
        // 再在首次用户点击时预热一次，保证之后点词能立刻出声
        this.warmUpSpeech();
        this._warmUpOnceHandler = () => {
          this.warmUpSpeech();
          document.removeEventListener(
            "pointerdown",
            this._warmUpOnceHandler,
            true
          );
          this._warmUpOnceHandler = null;
        };
        document.addEventListener("pointerdown", this._warmUpOnceHandler, true);
      }

      // Drag & drop
      const area = document.getElementById("uploadArea");
      area.addEventListener("dragover", (e) => {
        e.preventDefault();
        area.classList.add("dragover");
      });
      area.addEventListener("dragleave", () =>
        area.classList.remove("dragover")
      );
      area.addEventListener("drop", (e) => {
        e.preventDefault();
        area.classList.remove("dragover");
        if (e.dataTransfer.files.length)
          this.handleFile(e.dataTransfer.files[0]);
      });

      // Text selection (划词选字)
      document
        .getElementById("readerContent")
        .addEventListener("mouseup", (e) => {
          if (this.isEditMode) return;
          this.handleTextSelection(e);
        });

      // Click blank area to stop read aloud / clear word selection
      document
        .getElementById("readerContent")
        .addEventListener("click", (e) => {
          // In edit mode, do nothing (allow normal text cursor)
          if (this.isEditMode) return;
          // Skip clearing if a word was just selected (mouseup -> click sequence)
          if (this.justSelectedWord) {
            this.justSelectedWord = false;
            return;
          }
          if (!e.target.classList.contains("word-selection")) {
            this.clearWordSelection();
          }
          if (
            this.isReadAloud &&
            !e.target.classList.contains("char") &&
            !e.target.classList.contains("para-speaker")
          ) {
            this.stopReadAloud();
          }
        });
      // Prevent pinch-zoom and double-tap zoom on mobile
      document.addEventListener("touchmove", this.onTouchMove, {
        passive: false,
      });
      document.addEventListener("touchend", this.onTouchEnd, false);
      document.addEventListener("gesturestart", this.onGestureStart);
      document.addEventListener("gesturechange", this.onGestureChange);
      document.addEventListener("gestureend", this.onGestureEnd);

      // 点击组件外部区域时关闭收藏筛选 / 类别下拉
      document.addEventListener("click", this.handleOutsideClick);

      // 页面切到后台/关闭前，把待回写的改动立即写入服务器
      document.addEventListener("visibilitychange", this.onVisibilityChange);

      this.startScrollTracking();
    },

    // ============================================================
    //  INIT
    // ============================================================

    // ============================================================
    //  FILE HANDLING
    // ============================================================
    handleFile(file) {
      if (!file) return;
      const reader = new FileReader();
      reader.onload = async (e) => {
        this.rawText = e.target.result
          .replace(/\r\n/g, "\n")
          .replace(/\r/g, "\n");
        const name = file.name.replace(/\.txt$/i, "");
        this.currentArticleName = name;
        await this.detectAndSetLanguage(this.rawText);
        this.renderText(this.rawText);
        this.showReader();
        await this.dbSaveArticle(name, this.rawText);
      };
      reader.readAsText(file, "UTF-8");
    },

    handlePasteText() {
      const textarea = document.getElementById("pasteTextarea");
      const text = textarea.value.trim();
      if (!text) return;
      this.rawText = text;
      // Generate a name from first 20 chars
      const firstLine = text.split("\n")[0].trim();
      const name =
        "粘贴文本_" +
        (firstLine.length > 20 ? firstLine.substring(0, 20) : firstLine);
      this.currentArticleName = name;
      this.detectAndSetLanguage(this.rawText);
      this.renderText(this.rawText);
      this.showReader();
      this.dbSaveArticle(name, this.rawText);
    },

    // 「返回首页」按钮与「退出登录」按钮互斥：显示前者时隐藏后者
    setHeaderHomeVisible(visible) {
      document.getElementById("headerHomeBtn").style.display = visible
        ? ""
        : "none";
      document.getElementById("headerLogoutBtn").style.display = visible
        ? "none"
        : "";
    },

    showReader() {
      document.getElementById("uploadArea").style.display = "none";
      document.getElementById("pasteArea").style.display = "none";
      document.getElementById("articleList").style.display = "none";
      document.getElementById("reader").classList.add("show");
      this.setHeaderHomeVisible(true);
      document.getElementById("headerEditBtn").style.display = "";
      document.getElementById("headerSearchBtn").style.display = "";
    },

    goHome() {
      if (this.isReadAloud) this.stopReadAloud();
      if (this.isEditMode) this.exitEditMode();
      this.saveScrollPos();
      this.closeModal();
      this.closeCollections();
      this.closeSettings();
      this.closeSearch();
      document.getElementById("uploadArea").style.display = "";
      document.getElementById("pasteArea").style.display = "";
      document.getElementById("userSwitcher").style.display = "";
      document.getElementById("reader").classList.remove("show");
      this.setHeaderHomeVisible(false);
      document.getElementById("headerEditBtn").style.display = "none";
      document.getElementById("headerSearchBtn").style.display = "none";
      document.getElementById("fileInput").value = "";
      document.getElementById("pasteTextarea").value = "";
      this.rawText = "";
      this.currentArticleName = "";
      this.lastReadStartIndex = -1;
      window.scrollTo(0, 0);
      this.updateReadStatsDisplay();
      this.renderArticleList();
    },

    // ============================================================
    //  EDIT MODE
    // ============================================================
    toggleEditMode() {
      if (this.isEditMode) {
        this.exitEditMode();
      } else {
        this.enterEditMode();
      }
    },

    // Helper: find the raw text index of the first visible char in reading mode
    getFirstVisibleRawIdx() {
      const chars = document.querySelectorAll("#readerContent .char");
      for (const char of chars) {
        const rect = char.getBoundingClientRect();
        if (rect.bottom >= 80) {
          return parseInt(char.dataset.rawIdx) || 0;
        }
      }
      return 0;
    },

    // Helper: scroll to a raw text index inside the editable (plain text) container
    scrollToRawIdxInEditable(rawIdx) {
      const container = document.getElementById("readerContent");
      // Walk text nodes, accumulating character offset to find the one containing rawIdx
      const walker = document.createTreeWalker(container, NodeFilter.SHOW_TEXT);
      let cumulative = 0;
      let node;
      while ((node = walker.nextNode())) {
        const text = node.textContent;
        const startIdx = cumulative;
        const endIdx = cumulative + text.length;
        if (rawIdx >= startIdx && rawIdx <= endIdx) {
          const range = document.createRange();
          const offset = Math.min(rawIdx - startIdx, text.length);
          range.setStart(node, offset);
          range.collapse(true);
          const rect = range.getBoundingClientRect();
          if (rect.top !== 0 || rect.left !== 0) {
            window.scrollTo(0, rect.top + window.scrollY - 80);
            return;
          }
        }
        cumulative = endIdx;
      }
    },

    // Helper: find the raw text index at the top of the viewport in editable mode
    getRawIdxAtViewportTopEditable() {
      const container = document.getElementById("readerContent");
      const containerRect = container.getBoundingClientRect();
      const tryY = Math.max(10, containerRect.top + 35);
      let targetNode = null,
        targetOffset = 0;

      if (document.caretRangeFromPoint) {
        const range = document.caretRangeFromPoint(50, tryY);
        if (range && range.startContainer.nodeType === 3) {
          targetNode = range.startContainer;
          targetOffset = range.startOffset;
        }
      }

      if (!targetNode) {
        const walker = document.createTreeWalker(
          container,
          NodeFilter.SHOW_TEXT
        );
        targetNode = walker.nextNode();
        targetOffset = 0;
      }
      if (!targetNode) return 0;

      // Walk text nodes, accumulating offset to find the raw index of targetNode
      const walker = document.createTreeWalker(container, NodeFilter.SHOW_TEXT);
      let cumulative = 0;
      let node;
      while ((node = walker.nextNode())) {
        const text = node.textContent;
        if (node === targetNode) {
          return cumulative + Math.min(targetOffset, text.length);
        }
        cumulative += text.length;
      }
      return 0;
    },

    // Helper: scroll to a raw text index in reading mode (find nearest char span)
    scrollToRawIdxInReading(rawIdx) {
      const chars = document.querySelectorAll("#readerContent .char");
      let bestChar = null;
      let bestIdx = Infinity;
      for (const char of chars) {
        const idx = parseInt(char.dataset.rawIdx) || 0;
        if (idx >= rawIdx && idx < bestIdx) {
          bestIdx = idx;
          bestChar = char;
        }
      }
      if (!bestChar && chars.length > 0) {
        // Find the closest char before rawIdx
        let closestIdx = -1;
        for (const char of chars) {
          const idx = parseInt(char.dataset.rawIdx) || 0;
          if (idx <= rawIdx && idx > closestIdx) {
            closestIdx = idx;
            bestChar = char;
          }
        }
      }
      if (bestChar) {
        const rect = bestChar.getBoundingClientRect();
        window.scrollTo(0, rect.top + window.scrollY - 80);
      }
    },

    enterEditMode() {
      this.isEditMode = true;
      if (this.isReadAloud) this.stopReadAloud();
      const container = document.getElementById("readerContent");
      // Record the pixel scroll position before editing (for exact restore on exit)
      container._scrollTopBeforeEdit = window.scrollY;
      // Also record the first visible character's raw index (for editing alignment)
      const firstVisibleIdx = this.getFirstVisibleRawIdx();
      // Switch to plain text editing: fill with rawText
      container.setAttribute("contenteditable", "true");
      container.innerText = this.rawText;
      container.style.outline = "2px solid #4A90D9";
      container.style.borderRadius = "16px";
      // Scroll to the same text position after DOM settles
      requestAnimationFrame(() => {
        this.scrollToRawIdxInEditable(firstVisibleIdx);
      });
      // Update button text
      document.getElementById("headerEditBtn").textContent = "💾";
      document.getElementById("headerEditBtn").title = "保存";
      document.getElementById("headerEditBtn").style.background = "#4CAF50";
      document.getElementById("headerEditBtn").style.color = "#fff";
    },

    exitEditMode() {
      const container = document.getElementById("readerContent");
      // Get the pixel scroll position saved when entering edit mode
      const savedWindowScroll = container._scrollTopBeforeEdit || 0;
      // Get edited text
      const newText = container.innerText;
      container.removeAttribute("contenteditable");
      container.style.outline = "";
      this.isEditMode = false;

      // Restore button
      document.getElementById("headerEditBtn").textContent = "✏";
      document.getElementById("headerEditBtn").title = "编辑";
      document.getElementById("headerEditBtn").style.background = "";
      document.getElementById("headerEditBtn").style.color = "";

      // Check if text changed
      if (newText !== this.rawText) {
        this.rawText = newText;
        // Re-render with char spans
        this.renderText(this.rawText);
        // Save to database
        if (this.currentArticleName) {
          this.dbSaveArticle(this.currentArticleName, this.rawText);
        }
      } else {
        // No change, just re-render to restore char spans
        this.renderText(this.rawText);
      }
      // Restore exact pixel scroll position (layout is identical if text unchanged)
      requestAnimationFrame(() => {
        window.scrollTo(0, savedWindowScroll);
      });
    },

    async switchUser(user) {
      if (user === this.currentUser) return;
      if (this.isReadAloud) this.stopReadAloud();

      // 切换前先把当前用户尚未回写的改动写入服务器，避免丢失
      if (this.serverSyncTimer) {
        clearTimeout(this.serverSyncTimer);
        this.serverSyncTimer = null;
        await this.syncToServer();
      }

      this.currentUser = user;

      // Update UI
      document
        .getElementById("user1Btn")
        .classList.toggle("active", user === "user1");
      document
        .getElementById("user2Btn")
        .classList.toggle("active", user === "user2");
      document.getElementById("currentUserName").textContent =
        "当前：" + (user === "user1" ? "用户一" : "用户二");

      // Go back to home and reload data for the new user
      document.getElementById("uploadArea").style.display = "";
      document.getElementById("userSwitcher").style.display = "";
      document.getElementById("reader").classList.remove("show");
      this.setHeaderHomeVisible(false);
      document.getElementById("fileInput").value = "";
      this.rawText = "";
      this.lastReadStartIndex = -1;

      // Reload all user data
      await this.loadCollections();
      await this.loadRemovedNotes();
      this.renderCollections();
      await this.loadSettings();
      await this.loadParaReadRecords();
      this.updateReadStatsDisplay();
      await this.renderArticleList();
      // 读取该用户对应的服务器备份并合并到本地
      await this.loadReadingData();
    },

    openSettings() {
      this.closeCollections();
      document.getElementById("settingsOverlay").classList.add("show");
      document.getElementById("settingsPanel").classList.add("show");
    },

    toggleSettings() {
      const isOpen = document
        .getElementById("settingsPanel")
        .classList.contains("show");
      if (isOpen) {
        this.closeSettings();
      } else {
        this.openSettings();
      }
    },

    closeSettings() {
      document.getElementById("settingsOverlay").classList.remove("show");
      document.getElementById("settingsPanel").classList.remove("show");
    },

    // ============================================================
    //  SEARCH
    // ============================================================
    toggleSearch() {
      const searchBar = document.getElementById("searchBar");
      if (searchBar.classList.contains("show")) {
        this.closeSearch();
      } else {
        searchBar.classList.add("show");
        document.getElementById("searchInput").focus();
      }
    },

    closeSearch() {
      this.clearSearchHighlights();
      document.getElementById("searchBar").classList.remove("show");
      document.getElementById("searchInput").value = "";
      document.getElementById("searchCount").textContent = "";
      this.searchResults = [];
      this.currentSearchIndex = -1;
    },

    clearSearchHighlights() {
      const highlights = document.querySelectorAll(".search-highlight");
      highlights.forEach((el) => {
        const parent = el.parentNode;
        parent.insertBefore(document.createTextNode(el.textContent), el);
        parent.removeChild(el);
        parent.normalize();
      });
    },

    performSearch() {
      const keyword = document.getElementById("searchInput").value.trim();
      if (!keyword) {
        this.clearSearchHighlights();
        document.getElementById("searchCount").textContent = "";
        this.searchResults = [];
        this.currentSearchIndex = -1;
        return;
      }

      this.clearSearchHighlights();

      if (!this.isEditMode) {
        const container = document.getElementById("readerContent");
        const textNodes = [];
        const textParts = [];

        const walker = document.createTreeWalker(
          container,
          NodeFilter.SHOW_TEXT,
          null,
          false
        );
        let node;
        while ((node = walker.nextNode())) {
          textNodes.push(node);
          textParts.push(node.textContent);
        }

        const domText = textParts.join("");
        const regex = new RegExp(this.escapeRegex(keyword), "gi");
        let match;
        this.searchResults = [];

        while ((match = regex.exec(domText)) !== null) {
          const matchStart = match.index;
          const matchEnd = matchStart + match[0].length;
          const resultSpans = [];

          let currentPos = 0;
          for (let i = 0; i < textNodes.length; i++) {
            const textNode = textNodes[i];
            const nodeLen = textNode.textContent.length;
            const nodeEnd = currentPos + nodeLen;

            if (nodeEnd > matchStart && currentPos < matchEnd) {
              const spanStart = Math.max(0, matchStart - currentPos);
              const spanEnd = Math.min(nodeLen, matchEnd - currentPos);
              const spanText = textNode.textContent.substring(
                spanStart,
                spanEnd
              );

              const span = document.createElement("span");
              span.className = "search-highlight";
              span.textContent = spanText;

              if (spanStart === 0 && spanEnd === nodeLen) {
                textNode.parentNode.replaceChild(span, textNode);
                textNodes[i] = span;
              } else if (spanStart === 0) {
                textNode.textContent = textNode.textContent.substring(spanEnd);
                textNode.parentNode.insertBefore(span, textNode);
                textNodes.splice(i, 0, span);
                i++;
              } else if (spanEnd === nodeLen) {
                textNode.textContent = textNode.textContent.substring(
                  0,
                  spanStart
                );
                textNode.parentNode.insertBefore(span, textNode.nextSibling);
                textNodes.splice(i + 1, 0, span);
                i++;
              } else {
                const before = document.createTextNode(
                  textNode.textContent.substring(0, spanStart)
                );
                const after = document.createTextNode(
                  textNode.textContent.substring(spanEnd)
                );
                textNode.parentNode.insertBefore(before, textNode);
                textNode.parentNode.insertBefore(span, textNode);
                textNode.parentNode.insertBefore(after, textNode.nextSibling);
                textNode.parentNode.removeChild(textNode);
                textNodes.splice(i, 1, before, span, after);
                i += 2;
              }
              resultSpans.push(span);
            }
            currentPos = nodeEnd;
          }

          if (resultSpans.length > 0) {
            this.searchResults.push(resultSpans);
          }
        }
      } else {
        const container = document.getElementById("readerContent");
        const text = container.innerText;
        const regex = new RegExp(this.escapeRegex(keyword), "gi");
        let match;
        this.searchResults = [];
        while ((match = regex.exec(text)) !== null) {
          this.searchResults.push({
            start: match.index,
            end: regex.lastIndex,
            text: match[0],
          });
        }
        container.focus();
        window.find(keyword, false, false, true, false, false, false);
      }

      this.currentSearchIndex = this.searchResults.length > 0 ? 0 : -1;
      this.updateSearchCount();
    },

    updateSearchCount() {
      const keyword = document.getElementById("searchInput").value.trim();
      if (!keyword || this.searchResults.length === 0) {
        document.getElementById("searchCount").textContent = "";
        document.getElementById("searchPrevBtn").disabled = true;
        document.getElementById("searchNextBtn").disabled = true;
      } else {
        document.getElementById("searchCount").textContent = `${
          this.currentSearchIndex >= 0 ? this.currentSearchIndex + 1 : 0
        }/${this.searchResults.length}`;
        document.getElementById("searchPrevBtn").disabled = false;
        document.getElementById("searchNextBtn").disabled = false;
      }
    },

    searchNext() {
      if (this.searchResults.length === 0) return;
      this.currentSearchIndex =
        (this.currentSearchIndex + 1) % this.searchResults.length;
      if (this.isEditMode) {
        const keyword = document.getElementById("searchInput").value.trim();
        window.find(keyword, false, false, true, false, false, false);
      } else {
        this.scrollToSearchResult();
      }
      this.updateSearchCount();
    },

    searchPrev() {
      if (this.searchResults.length === 0) return;
      this.currentSearchIndex =
        (this.currentSearchIndex - 1 + this.searchResults.length) %
        this.searchResults.length;
      if (this.isEditMode) {
        const keyword = document.getElementById("searchInput").value.trim();
        window.find(keyword, false, true, true, false, false, false);
      } else {
        this.scrollToSearchResult();
      }
      this.updateSearchCount();
    },

    scrollToSearchResult() {
      if (!this.isEditMode) {
        const resultSpans = this.searchResults[this.currentSearchIndex];
        if (resultSpans && resultSpans.length > 0) {
          resultSpans[0].scrollIntoView({
            behavior: "smooth",
            block: "center",
          });
        }
      } else {
        const result = this.searchResults[this.currentSearchIndex];
        if (result) {
          const container = document.getElementById("readerContent");
          container.focus();
          const selection = window.getSelection();
          const range = document.createRange();

          const walker = document.createTreeWalker(
            container,
            NodeFilter.SHOW_TEXT,
            null,
            false
          );
          let textNode = walker.nextNode();
          let currentPos = 0;

          while (textNode) {
            const nodeLen = textNode.textContent.length;
            if (currentPos + nodeLen > result.start) {
              const offset = result.start - currentPos;
              range.setStart(textNode, offset);

              let endNode = textNode;
              let endOffset = offset + result.end - result.start;
              while (endOffset > endNode.textContent.length) {
                endOffset -= endNode.textContent.length;
                endNode = walker.nextNode();
                if (!endNode) break;
              }

              if (endNode) {
                range.setEnd(endNode, endOffset);
                selection.removeAllRanges();
                selection.addRange(range);
                range.startContainer.scrollIntoView({
                  behavior: "smooth",
                  block: "center",
                });
              }
              break;
            }
            currentPos += nodeLen;
            textNode = walker.nextNode();
          }
        }
      }
    },

    escapeRegex(str) {
      return str.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");
    },

    // ============================================================
    //  ARTICLE LANGUAGE SETTINGS (per-article persistence)
    // ============================================================
    async saveArticleLangSettings() {
      if (!this.currentArticleName) return;
      try {
        const db = await this.openDB();
        const tx = db.transaction("article_lang", "readwrite");
        tx.objectStore("article_lang").put({
          name: this.currentArticleName,
          queryEngine: document.getElementById("queryEngineSelect").value,
          speechLang: document.getElementById("speechLangSelect").value,
          speechVoice: document.getElementById("speechVoiceSelect").value,
          speechRate: document.getElementById("speechRateRange").value,
          speechMode: document.getElementById("speechModeSelect").value,
          speechPause: document.getElementById("speechPauseRange").value,
        });
        tx.oncomplete = () => {
          this.scheduleServerSync();
        };
      } catch (e) {
        /* silent */
      }
    },

    async loadArticleLangSettings(name) {
      try {
        const db = await this.openDB();
        const tx = db.transaction("article_lang", "readonly");
        const req = tx.objectStore("article_lang").get(name);
        return new Promise((resolve) => {
          req.onsuccess = () => resolve(req.result || null);
          req.onerror = () => resolve(null);
        });
      } catch (e) {
        return null;
      }
    },

    applyArticleLangSettings(settings) {
      if (!settings) return;
      if (settings.queryEngine) {
        this.queryEngine = settings.queryEngine;
        document.getElementById("queryEngineSelect").value =
          settings.queryEngine;
      }
      const pendingVoice = settings.speechVoice;
      if (settings.speechLang) {
        document.getElementById("speechLangSelect").value = settings.speechLang;
        this.populateVoices();
      }
      if (pendingVoice) {
        document.getElementById("speechVoiceSelect").value = pendingVoice;
        window._pendingSpeechVoice = pendingVoice;
      }
      if (settings.speechRate) {
        document.getElementById("speechRateRange").value = settings.speechRate;
        document.getElementById("speechRateVal").textContent =
          settings.speechRate;
      }
      if (settings.speechMode) {
        document.getElementById("speechModeSelect").value = settings.speechMode;
      }
      if (settings.speechPause) {
        document.getElementById("speechPauseRange").value =
          settings.speechPause;
        document.getElementById("speechPauseVal").textContent =
          settings.speechPause;
      }
      this.populateVoices();
    },

    // ============================================================
    //  TEXT RENDER
    // ============================================================
    // Auto-detect language (Chinese vs English) and switch query engine + TTS language
    // Detect if article text follows an alternating Chinese-English line pattern
    detectAlternateZhEn(text) {
      const lines = text.split(/\n/).filter((l) => l.trim().length > 0);
      if (lines.length < 2) return null;

      // Classify each line: if >= 80% of non-whitespace, non-punctuation chars are English letters → English line, else Chinese
      function isEnLine(line) {
        let enCount = 0,
          total = 0;
        for (const ch of line) {
          if (/\s/.test(ch)) continue;
          if (/[a-zA-Z]/.test(ch)) {
            enCount++;
            total++;
          } else if (/[\u4e00-\u9fff\u3400-\u4dbf]/.test(ch)) {
            total++;
          }
          // punctuation is ignored for ratio
        }
        if (total === 0) return false;
        return enCount / total >= 0.8;
      }

      const types = lines.map((l) => (isEnLine(l) ? "en" : "zh"));

      // Check if it strictly alternates (en,zh,en,zh,... or zh,en,zh,en,...)
      let matchCount = 0;
      for (let i = 1; i < types.length; i++) {
        if (types[i] !== types[i - 1]) matchCount++;
      }
      // For alternating pattern, matchCount should be lines.length - 1
      if (matchCount < lines.length - 2) return null; // allow at most 1 break in alternation

      // Determine first line type
      const firstType = types[0];
      // Build mapping: for each English line, find its paired Chinese line
      const enToZh = {};
      for (let i = 0; i < lines.length; i++) {
        if (types[i] === "en") {
          // paired Chinese is next line if next is zh, else previous line
          let pairedZh = null;
          if (i + 1 < lines.length && types[i + 1] === "zh")
            pairedZh = lines[i + 1];
          else if (i - 1 >= 0 && types[i - 1] === "zh") pairedZh = lines[i - 1];
          enToZh[i] = pairedZh;
        }
      }

      return { types, enToZh, firstType };
    },

    async detectAndSetLanguage(text) {
      // First, try to restore per-article language settings
      if (this.currentArticleName) {
        const saved = await this.loadArticleLangSettings(
          this.currentArticleName
        );
        if (saved) {
          this.applyArticleLangSettings(saved);
          return;
        }
      }
      // No saved settings: auto-detect
      let cnCount = 0,
        enCount = 0;
      for (const ch of text) {
        if (/[\u4e00-\u9fff\u3400-\u4dbf]/.test(ch)) cnCount++;
        else if (/[a-zA-Z]/.test(ch)) enCount++;
      }
      if (cnCount + enCount === 0) return; // no detectable chars
      const isEnglish = enCount > cnCount;
      const newEngine = isEnglish ? "en" : "zh";
      this.queryEngine = newEngine;
      document.getElementById("queryEngineSelect").value = newEngine;
      // Auto-switch TTS language
      const newLang = isEnglish ? "en-US" : "zh-CN";
      document.getElementById("speechLangSelect").value = newLang;
      this.populateVoices();
      // Switch to saved voice for this language, or use default
      if (this.voiceByLang[newLang]) {
        document.getElementById("speechVoiceSelect").value =
          this.voiceByLang[newLang];
      }
      // Save system settings to update voiceByLang mapping
      await this.saveSettings();
      // Save as this article's language settings
      await this.saveArticleLangSettings();
    },

    renderText(text) {
      const container = document.getElementById("readerContent");
      // Set language mode class for paragraph indentation
      container.classList.toggle("zh-mode", this.queryEngine === "zh");
      // Split into paragraphs for speaker icons
      const paragraphs = text.split(/\n/);

      // In alternate Zh-En mode, build a mapping of non-empty line indices
      let altMode = null;
      let nonEmptyIndices = []; // maps non-empty line index -> paragraph array index
      if (this.currentAlternateMode) {
        altMode = this.currentAlternateMode;
        for (let i = 0; i < paragraphs.length; i++) {
          if (paragraphs[i].trim().length > 0) nonEmptyIndices.push(i);
        }
      }

      let html = "";
      let rawIdx = 0; // track position in rawText
      let paraIndex = 0; // actual paragraph index (skipping empty lines)
      let nonEmptyIdx = 0; // index into nonEmptyIndices (for alternate mode)
      let lastWasEmpty = false; // for collapsing consecutive empty lines to at most 1

      for (let p = 0; p < paragraphs.length; p++) {
        const para = paragraphs[p];

        // Empty line = line break (collapse consecutive empty lines to at most 1)
        if (para.trim().length === 0) {
          if (!lastWasEmpty) {
            html += '<span class="para-gap empty-line"></span>';
          }
          lastWasEmpty = true;
          rawIdx += para.length + 1; // +1 for the \n
          continue;
        }
        lastWasEmpty = false;

        // In alternate mode, skip Chinese lines
        if (altMode) {
          const neIdx = nonEmptyIdx; // position in the non-empty filtered list
          nonEmptyIdx++;
          if (altMode.types[neIdx] === "zh") {
            // Advance rawIdx same as normal: para.length for chars + 1 for \n
            rawIdx += para.length + 1;
            continue;
          }
        }

        const currentParaIdx = paraIndex;
        paraIndex++;

        // Check for # heading prefix (1 or more #, treated as heading)
        const headingMatch = para.match(/^(#+)\s*/);
        let paraContent = para;
        let headingLevel = 0;
        if (headingMatch) {
          const prefixLen = headingMatch[0].length;
          headingLevel = headingMatch[1].length;
          paraContent = para.substring(prefixLen);
          rawIdx += prefixLen; // advance rawIdx past the # prefix
        }

        // Start paragraph block wrapper for content-visibility optimization
        // Chinese mode: skip text-indent if original paragraph already has leading whitespace
        const hasLeadingSpace = this.queryEngine === "zh" && /^\s/.test(para);
        const headingClass = headingMatch
          ? headingLevel >= 2
            ? " para-heading-large"
            : " para-heading-bold"
          : "";
        html += `<div class="para-block${
          hasLeadingSpace ? " no-indent" : ""
        }${headingClass}">`;

        // In alternate mode, wrap with zh-en-para for tooltip
        if (altMode) {
          // We'll close the wrapper after word count and checkbox
          html += `<span class="zh-en-para">`;
          // Store the zh text to append later; use a data attribute approach
          // Actually, let's build the content first, then close with tooltip
        }

        // Add paragraph speaker icon
        const paraStartRawIdx = rawIdx;
        html += `<span class="para-speaker" data-para-start="${paraStartRawIdx}" onclick="readFromPara(${paraStartRawIdx})" title="从此段开始朗读">🔈</span>`;

        // Render characters in this paragraph
        let engBuf = "";
        let engStartIdx = 0;
        const flushEngBuf = () => {
          if (engBuf) {
            const ew = engBuf.trim();
            if (ew.length > 0) {
              const colKey = this.resolveCollectionKey(ew);
              const isCollected = colKey
                ? this.isInFilteredCollection(colKey)
                : false;
              html += `<span class="char${
                isCollected ? " collected" : ""
              }" data-char="${ew}" data-raw-idx="${engStartIdx}" onclick="openEnglishSpan(this)" style="cursor:pointer;">${this.escapeHtml(
                engBuf
              )}`;
              if (isCollected) {
                const item = this.collections[colKey];
                const pinyin = item.pinyin || "";
                const translation = item.translation || "";
                const note = item.note || "";
                const firstMeaning = this.getFirstChineseWord(translation);
                let tip = pinyin;
                if (firstMeaning) tip += (tip ? " | " : "") + firstMeaning;
                if (note) tip += (tip ? " | " : "") + note;
                html += `<span class="char-tooltip">${this.escapeHtml(
                  tip
                )}</span>`;
              }
              html += "</span>";
            }
            engBuf = "";
          }
        };
        for (let i = 0; i < paraContent.length; i++) {
          const ch = paraContent[i];
          rawIdx++;
          if (ch === " " || ch === "\t" || ch === "\r") {
            flushEngBuf();
            html += ch;
          } else {
            const isCJK = /[\u4e00-\u9fff\u3400-\u4dbf]/.test(ch);
            const isEng = /[a-zA-Z'-]/.test(ch);
            if (isCJK) {
              flushEngBuf();
              const isCollected = this.isInFilteredCollection(ch);
              html += `<span class="char${
                isCollected ? " collected" : ""
              }" data-char="${ch}" data-raw-idx="${
                rawIdx - 1
              }" onclick="openCharModal(this)">${ch}`;
              if (isCollected) {
                const pinyin = this.collections[ch].pinyin || "";
                const note = this.collections[ch].note || "";
                let tip = pinyin;
                if (note) tip += " | " + note;
                html += `<span class="char-tooltip">${this.escapeHtml(
                  tip
                )}</span>`;
              }
              html += "</span>";
            } else if (isEng && this.queryEngine === "en") {
              if (!engBuf) engStartIdx = rawIdx - 1;
              engBuf += ch;
            } else {
              flushEngBuf();
              html += this.escapeHtml(ch);
            }
          }
        }
        flushEngBuf();

        // Add word count (superscript, small font)
        const wordCount = this.countWordsWithoutPunctuation(paraContent);
        if (altMode) {
          const neIdx = nonEmptyIdx - 1;
          const zhText = altMode.enToZh[neIdx] || "";
          html += `<span class="para-word-count zh-en-toggle" onclick="toggleZhEnTranslation(this)">${wordCount}字</span>`;
          html += `<span class="zh-en-tooltip">${this.escapeHtml(
            zhText
          )}</span>`;
        } else {
          html += `<span class="para-word-count">${wordCount}字</span>`;
        }

        // Add read-count label + checkbox (always clickable, date as title)
        const record = this.getParaReadRecord(
          this.currentArticleName,
          currentParaIdx
        );
        const readCount = record ? record.count || 1 : 0;
        const isChecked = readCount > 0 ? "checked " : "";
        const readClass = readCount > 0 ? " para-read-done" : "";
        const dateTitle = record ? ` title="${record.date} 已读"` : "";
        const countLabel =
          readCount > 0
            ? `<span class="para-read-times">已读${readCount}次</span>`
            : "";
        html += `${countLabel}<input type="checkbox" class="para-checkbox${readClass}" data-para-index="${currentParaIdx}" data-word-count="${wordCount}" data-read-count="${readCount}" ${isChecked}${dateTitle} onchange="onParaCheckboxChange(this)">`;

        // Close zh-en-para wrapper
        if (altMode) {
          html += `</span>`;
        }

        // Close paragraph block wrapper
        html += `</div>`;

        // Add line break after paragraph (unless last or next is empty line)
        if (p < paragraphs.length - 1 && paragraphs[p + 1].trim().length > 0) {
          html += '<span class="para-gap"></span>';
          rawIdx++; // for the \n
        }
      }
      container.innerHTML = html;

      // Highlight collected multi-char words in the text
      this.highlightCollectedWords();
    },

    toggleZhEnTranslation(el) {
      const paraWrap = el.closest(".zh-en-para");
      if (!paraWrap) return;
      paraWrap.classList.toggle("active");
    },

    // 同步段落已读状态：勾选状态、已读次数标签与边框样式
    applyParaReadState(checkbox, count, date) {
      checkbox.checked = count > 0;
      checkbox.dataset.readCount = String(count);
      checkbox.classList.toggle("para-read-done", count > 0);
      if (date) checkbox.title = date + " 已读";
      let label = checkbox.previousElementSibling;
      if (label && !label.classList.contains("para-read-times")) label = null;
      if (count > 0) {
        if (!label) {
          label = document.createElement("span");
          label.className = "para-read-times";
          checkbox.parentNode.insertBefore(label, checkbox);
        }
        label.textContent = "已读" + count + "次";
      } else if (label) {
        label.remove();
      }
    },

    async onParaCheckboxChange(checkbox) {
      const paraIndex = parseInt(checkbox.dataset.paraIndex);
      const wordCount = parseInt(checkbox.dataset.wordCount);
      const record = this.getParaReadRecord(this.currentArticleName, paraIndex);
      const prevCount = record ? record.count || 1 : 0;

      // 始终可点击：点击后保持勾选，并累加已读次数
      checkbox.checked = true;

      // 首次阅读时，提示是否把此段前的未读段落一并标记为已读
      if (prevCount === 0) {
        const allCheckboxes = document.querySelectorAll(".para-checkbox");
        const unreadBefore = [];
        allCheckboxes.forEach((cb) => {
          const idx = parseInt(cb.dataset.paraIndex);
          if (idx < paraIndex && !cb.checked) {
            unreadBefore.push(cb);
          }
        });

        if (unreadBefore.length > 0) {
          const confirmed = confirm(
            '是否将此段前所有未读段落都标记为已读？\n选择"取消"则只标记当前段。'
          );
          if (confirmed) {
            for (const cb of unreadBefore) {
              const idx = parseInt(cb.dataset.paraIndex);
              const wc = parseInt(cb.dataset.wordCount);
              const date = await this.saveParaReadRecord(
                this.currentArticleName,
                idx,
                wc,
                1
              );
              this.applyParaReadState(cb, 1, date);
            }
          }
        }
      }

      // 记录当前段落（重复点击即累加已读次数）
      const date = await this.saveParaReadRecord(
        this.currentArticleName,
        paraIndex,
        wordCount,
        prevCount + 1
      );
      this.applyParaReadState(checkbox, prevCount + 1, date);

      // Update stats display
      this.updateReadStatsDisplay();
    },

    highlightCollectedWords() {
      const wordKeys = Object.keys(this.collections).filter(
        (k) => k.length > 1 && this.isInFilteredCollection(k)
      );
      if (wordKeys.length === 0) return;

      const chars = document.querySelectorAll("#readerContent .char");
      if (chars.length === 0) return;

      const charList = Array.from(chars);
      const text = charList.map((span) => span.dataset.char).join("");
      const textLower = text.toLowerCase();

      for (const word of wordKeys) {
        // English word/phrase: match case-insensitively (e.g. "there" highlights "There")
        const isEn = /^[a-zA-Z'\u2018\u2019\- ]+$/.test(word);
        const needle = isEn ? word.toLowerCase() : word;
        const haystack = isEn ? textLower : text;

        // English multi-word phrase (contains space): match consecutive word spans separated by space text nodes
        if (word.indexOf(" ") !== -1) {
          const parts = word.split(" ");
          const partsLower = parts.map((p) => p.toLowerCase());
          for (let si = 0; si <= charList.length - parts.length; si++) {
            let match = true;
            for (let p = 0; p < parts.length; p++) {
              const spanChar = charList[si + p]
                ? charList[si + p].dataset.char
                : null;
              if (
                spanChar === null ||
                (isEn
                  ? spanChar.toLowerCase() !== partsLower[p]
                  : spanChar !== parts[p])
              ) {
                match = false;
                break;
              }
              // Check that word spans are adjacent (only whitespace between them)
              if (p > 0) {
                const prevSpan = charList[si + p - 1];
                const currSpan = charList[si + p];
                const between = document.createRange();
                between.setStartAfter(prevSpan);
                between.setEndBefore(currSpan);
                const betweenText = between.toString();
                if (!/^\s*$/.test(betweenText)) {
                  match = false;
                  break;
                }
              }
            }
            if (match) {
              for (let p = 0; p < parts.length; p++) {
                charList[si + p].classList.add("collected", "collected-phrase");
                if (this.isInFilteredCollection(charList[si + p].dataset.char))
                  charList[si + p].classList.add("collected-single");
              }
            }
          }
          continue;
        }

        let idx = 0;
        while ((idx = haystack.indexOf(needle, idx)) !== -1) {
          // For English word span (one span = whole word), match directly
          if (
            charList[idx] &&
            (isEn
              ? charList[idx].dataset.char.toLowerCase() === needle
              : charList[idx].dataset.char === word)
          ) {
            charList[idx].classList.add("collected", "collected-phrase");
          } else {
            // For Chinese multi-char word: highlight each individual char span,
            // but only if the word fits within consecutive single-char spans
            let valid = true;
            for (let i = 0; i < word.length; i++) {
              if (
                !charList[idx + i] ||
                charList[idx + i].dataset.char.length > 1
              ) {
                valid = false;
                break;
              }
            }
            if (valid) {
              for (let i = 0; i < word.length; i++) {
                const span = charList[idx + i];
                span.classList.add("collected", "collected-phrase");
                if (this.isInFilteredCollection(span.dataset.char))
                  span.classList.add("collected-single");
              }
            }
          }
          idx += 1;
        }
      }
    },

    updateFontSize(val) {
      document.getElementById("readerContent").style.fontSize = val + "px";
      document.getElementById("fontSizeVal").textContent = val;
      this.saveSettings();
    },

    updateFontFamily(val) {
      document.getElementById("readerContent").style.fontFamily = val;
      this.saveSettings();
    },

    escapeHtml(s) {
      return s
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    },

    // 生成可安全嵌入 HTML 内联事件脚本的字符串字面量
    // （处理单引号、双引号、反斜杠、换行等，避免标题/单词里的特殊字符破坏脚本）
    jsArg(s) {
      return JSON.stringify(String(s))
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    },

    // Extract the first Chinese word/phrase from a definition string (e.g. "vt. 采用；收养" -> "采用")
    getFirstChineseWord() {
      return "";
      // if (!text) return '';
      // // Remove leading English POS tags like "vt.", "n.", "adj." etc.
      // text1 = text.replace(/^[a-zA-Z]+\.\s*/, '');
      // // Match the first continuous Chinese character sequence
      // const match = text1.match(/[\u4e00-\u9fff]+/);
      // return match ? text.split(match[0])[0] + match[0] : '';
    },

    // ============================================================
    //  CHARACTER MODAL
    // ============================================================
    openCharModal(el) {
      // In edit mode, do not open char modal
      if (this.isEditMode) return;
      // Support both DOM element and plain char string
      let ch,
        isElement = false;
      if (typeof el === "string") {
        ch = el;
        // Close existing modal when opened from collection
        this.closeModal();
      } else {
        ch = el.dataset.char;
        isElement = true;
      }
      if (!ch) return;

      // If this char is part of a word selection, open word modal instead
      if (
        isElement &&
        el.classList.contains("word-selection") &&
        el.dataset.selectedWord
      ) {
        this.openWordModal(el.dataset.selectedWord);
        return;
      }

      this.currentChar = ch;

      // Find paragraph start index in rawText (only when clicking from reader)
      if (isElement && this.rawText) {
        const allChars = document.querySelectorAll("#readerContent .char");
        const charIndex = Array.from(allChars).indexOf(el);
        if (charIndex >= 0) {
          let domIdx = 0;
          for (let i = 0; i < this.rawText.length; i++) {
            if (/[\u4e00-\u9fff\u3400-\u4dbf]/.test(this.rawText[i])) {
              if (domIdx === charIndex) {
                let paraStart = i;
                while (paraStart > 0 && this.rawText[paraStart - 1] !== "\n")
                  paraStart--;
                while (
                  paraStart < this.rawText.length &&
                  (this.rawText[paraStart] === " " ||
                    this.rawText[paraStart] === "\t")
                )
                  paraStart++;
                this.lastReadStartIndex = paraStart;
                break;
              }
              domIdx++;
            }
          }
        }
      }

      document.getElementById("modalChar").textContent = ch;
      // Restore note: prefer active collection, fall back to saved removed note
      const restoredNote = this.collections[ch]
        ? this.collections[ch].note || ""
        : this.removedNotes[ch] || "";
      document.getElementById("modalNotes").value = restoredNote;

      // Update labels for Chinese
      document.getElementById("modalPinyinLabel").textContent = "汉语拼音";

      // Star state
      const starBtn = document.getElementById("modalStar");
      starBtn.textContent = this.collections[ch] ? "★" : "☆";
      starBtn.className = "star-btn" + (this.collections[ch] ? " active" : "");

      // Category selector
      const categorySelector = document.getElementById("modalCategorySelector");
      const categoryVal = document.getElementById("modalCategoryValue");
      categoryVal.textContent = this.collections[ch]
        ? this.collections[ch].category || "未掌握"
        : this.lastUsedCategory;
      categorySelector.classList.toggle("disabled", !this.collections[ch]);

      // Auto-collect immediately if enabled (pinyin will be filled in later by fetchCharInfo)
      const autoCollect = document.getElementById("autoCollectCheckbox");
      if (autoCollect && autoCollect.checked && !this.collections[ch]) {
        this.collections[ch] = {
          pinyin: "",
          translation: "",
          note: this.removedNotes[ch] || "",
          category: this.lastUsedCategory,
          order: Date.now(),
        };
        this.persistCollections();
        this.renderCollections();
        starBtn.textContent = "★";
        starBtn.className = "star-btn active";
        categorySelector.classList.remove("disabled");
        if (this.rawText) this.renderText(this.rawText);
      }

      // Load stroke animation for Chinese
      this.loadStrokeAnimation(ch);

      document.getElementById("modalOverlay").classList.add("show");

      // Show loading and fetch using Chinese engine
      document.getElementById("modalPinyin").textContent = "加载中...";
      document.getElementById("modalDefinition").textContent = "加载中...";
      this.fetchCharInfo(ch);

      // 立即朗读，不再等待 1 秒
      this.speakSingleChar(ch);
    },

    clearWordSelection() {
      document
        .querySelectorAll("#readerContent .word-selection")
        .forEach((el) => {
          el.classList.remove("word-selection");
          el.removeAttribute("data-selected-word");
        });
    },

    handleTextSelection(e) {
      const selection = window.getSelection();
      if (!selection || selection.isCollapsed || selection.rangeCount === 0)
        return;

      const selectedText = selection.toString().trim();

      if (this.queryEngine === "en") {
        // English mode: detect English words, highlight them like Chinese word selection
        const engWords = selectedText.match(/[a-zA-Z'-]+/g);
        if (!engWords || engWords.length === 0) return;
        const word = engWords.join(" ").trim();
        if (word.length < 2) return;
        this.clearWordSelection();

        // Find all .char spans within the selection range and highlight them
        const range = selection.getRangeAt(0);
        const chars = [];
        document.querySelectorAll("#readerContent .char").forEach((span) => {
          const spanRange = document.createRange();
          spanRange.selectNodeContents(span);
          const isBefore =
            range.compareBoundaryPoints(Range.START_TO_END, spanRange) < 0;
          const isAfter =
            range.compareBoundaryPoints(Range.END_TO_START, spanRange) > 0;
          if (!isBefore && !isAfter) chars.push(span);
        });
        if (chars.length < 1) return;

        chars.forEach((span) => {
          span.classList.add("word-selection");
          span.dataset.selectedWord = word;
        });
        selection.removeAllRanges();
        this.justSelectedWord = true;
        e.stopPropagation();
        return;
      }

      // Chinese mode: Filter only CJK chars
      const cjkText = selectedText.replace(
        /[^\u4e00-\u9fff\u3400-\u4dbf]/g,
        ""
      );
      if (cjkText.length < 2) return;

      // Clear previous selection highlight
      this.clearWordSelection();

      // Find all .char spans within the selection range
      const range = selection.getRangeAt(0);
      const chars = [];
      // Walk through all char spans in readerContent and check if inside range
      document.querySelectorAll("#readerContent .char").forEach((span) => {
        const spanRange = document.createRange();
        spanRange.selectNodeContents(span);
        // Check overlap
        const isBefore =
          range.compareBoundaryPoints(Range.START_TO_END, spanRange) < 0;
        const isAfter =
          range.compareBoundaryPoints(Range.END_TO_START, spanRange) > 0;
        if (!isBefore && !isAfter) {
          chars.push(span);
        }
      });

      if (chars.length < 2) return;

      // Highlight and attach click handler
      chars.forEach((span) => {
        span.classList.add("word-selection");
        span.dataset.selectedWord = cjkText;
      });

      // Clear native selection
      selection.removeAllRanges();

      // Mark that a word was just selected so the upcoming click event
      // knows not to clear the highlight immediately
      this.justSelectedWord = true;

      // Prevent the click event from opening single-char modal immediately
      // (the click will be handled by the .word-selection handler instead)
      e.stopPropagation();
    },

    // English span click handler: use selected phrase if available, else single word
    openEnglishSpan(el) {
      if (el.classList.contains("word-selection") && el.dataset.selectedWord) {
        this.openWordModal(el.dataset.selectedWord);
      } else {
        this.openWordModal(el.dataset.char);
      }
    },

    openWordModal(word) {
      if (!word) return;
      // 句首大写等统一转小写后再查询，加入收藏夹时也保存小写
      word = word.toLowerCase();
      // Close existing modal
      this.closeModal();
      this.currentChar = word; // reuse currentChar for simplicity

      document.getElementById("modalChar").textContent = word;
      // Restore note: prefer active collection, fall back to saved removed note
      const restoredNote = this.collections[word]
        ? this.collections[word].note || ""
        : this.removedNotes[word] || "";
      document.getElementById("modalNotes").value = restoredNote;

      // Update labels for English
      document.getElementById("modalPinyinLabel").textContent =
        "音标 (Phonetic)";

      // Star state
      const starBtn = document.getElementById("modalStar");
      starBtn.style.visibility = "";
      starBtn.textContent = this.collections[word] ? "★" : "☆";
      starBtn.className =
        "star-btn" + (this.collections[word] ? " active" : "");

      // Category selector
      const categorySelector = document.getElementById("modalCategorySelector");
      const categoryVal = document.getElementById("modalCategoryValue");
      categoryVal.textContent = this.collections[word]
        ? this.collections[word].category || "未掌握"
        : this.lastUsedCategory;
      categorySelector.classList.toggle("disabled", !this.collections[word]);

      // Auto-collect immediately if enabled (pinyin will be filled in later by fetchWordInfo)
      const autoCollect = document.getElementById("autoCollectCheckbox");
      if (autoCollect && autoCollect.checked && !this.collections[word]) {
        this.collections[word] = {
          pinyin: "",
          translation: "",
          note: this.removedNotes[word] || "",
          category: this.lastUsedCategory,
          order: Date.now(),
        };
        this.persistCollections();
        this.renderCollections();
        starBtn.textContent = "★";
        starBtn.className = "star-btn active";
        categorySelector.classList.remove("disabled");
        if (this.rawText) this.renderText(this.rawText);
      }

      // Hide stroke animation section for multi-char words
      document.getElementById(
        "strokeImg"
      ).parentElement.parentElement.style.display = "none";

      document.getElementById("modalOverlay").classList.add("show");

      // If already in collections, load phonetic directly
      if (this.collections[word]) {
        document.getElementById("modalPinyin").textContent =
          this.collections[word].pinyin || "未知";
        document.getElementById("modalDefinition").textContent = "加载中...";
        this.fetchEnglishWordInfo(word);
      } else {
        // Show loading and fetch using English engine
        document.getElementById("modalPinyin").textContent = "加载中...";
        document.getElementById("modalDefinition").textContent = "加载中...";
        this.fetchEnglishWordInfo(word);
      }

      // 立即朗读，不再等待 1 秒
      this.speakSingleChar(word);
    },

    async fetchWordInfo(word) {
      let pinyin = "";

      // Priority 1: local pinyin-pro
      try {
        pinyin = getPinyin(word) || "";
      } catch (e) {
        /* 忽略 */
      }

      // Try moedict for word definition (moedict supports multi-char entries)
      let defText = "";
      try {
        const res = await fetch(
          `https://www.moedict.tw/raw/${encodeURIComponent(word)}`
        );
        if (res.ok) {
          const data = await res.json();
          const defs =
            data.heteronyms &&
            data.heteronyms[0] &&
            data.heteronyms[0].definitions;
          if (defs && defs.length) {
            defs.forEach((d, i) => {
              if (d.type) defText += `【${d.type}】`;
              defText += d.def;
              if (d.example) defText += `\n例：${d.example}`;
              if (i < defs.length - 1) defText += "\n";
            });
          }
          // Use online pinyin if local missing
          if (!pinyin) {
            pinyin =
              (data.heteronyms &&
                data.heteronyms[0] &&
                data.heteronyms[0].pinyin) ||
              "";
          }
        }
      } catch (err) {
        console.error("Word dictionary fetch error:", err);
      }

      // Fallback: query each char separately
      if (!defText) {
        const charDefs = [];
        for (const ch of word) {
          if (/[\u4e00-\u9fff\u3400-\u4dbf]/.test(ch)) {
            try {
              const res = await fetch(
                `https://www.moedict.tw/raw/${encodeURIComponent(ch)}`
              );
              if (res.ok) {
                const data = await res.json();
                const defs =
                  data.heteronyms &&
                  data.heteronyms[0] &&
                  data.heteronyms[0].definitions;
                if (defs && defs.length) {
                  const firstDef = defs[0];
                  let d = firstDef.def;
                  if (firstDef.type) d = `【${firstDef.type}】${d}`;
                  charDefs.push(`${ch}：${d}`);
                }
              }
            } catch (e) {
              /* 忽略 */
            }
          }
        }
        if (charDefs.length) {
          defText = charDefs.join("\n");
        }
      }

      // Fallback pinyin
      if (!pinyin) {
        try {
          const pyRes = await fetch(
            `https://pinyinapi.sstration.cn/api/v1/pinyin/${encodeURIComponent(
              word
            )}`
          );
          if (pyRes.ok) {
            const pyData = await pyRes.json();
            if (pyData && pyData.pinyin) pinyin = pyData.pinyin;
          }
        } catch (e) {
          /* 忽略 */
        }
      }

      // Display pinyin
      if (this.currentChar === word) {
        document.getElementById("modalPinyin").textContent = pinyin || "未知";
        document.getElementById("modalDefinition").textContent =
          defText || "暂无释义";
      }

      // Auto-collect (respect user setting)
      const autoCollect = document.getElementById("autoCollectCheckbox");
      if (pinyin && autoCollect && autoCollect.checked) {
        this.autoCollectChar(word, pinyin);
      } else if (this.collections[word] && pinyin) {
        this.collections[word].pinyin = pinyin;
        this.persistCollections();
        this.updateCharTooltip(word);
      }
    },

    closeModal() {
      document.getElementById("modalOverlay").classList.remove("show");
      if (window.speechSynthesis) window.speechSynthesis.cancel();
      // Save note if any
      this.saveCurrentNote();
      this.currentChar = "";
      // Reset star button visibility
      document.getElementById("modalStar").style.visibility = "";
      // Show stroke animation section back
      document.getElementById(
        "strokeImg"
      ).parentElement.parentElement.style.display = "";
      // Refresh collections panel to show updated notes
      this.renderCollections();
    },

    // 静音预热语音引擎：读一个极短字符（音量 0），
    // 让浏览器提前加载发音人、初始化音频通道，之后点词朗读就没有冷启动延迟
    warmUpSpeech(force = false) {
      if (!window.speechSynthesis) return;
      if (force) {
        this.speechWarmedUp = false;
        this.speechWarmUpPending = false;
      }
      if (this.speechWarmedUp || this.speechWarmUpPending) return;
      const synth = window.speechSynthesis;
      // 正在朗读真实内容时不打断，避免破坏正常朗读
      if (synth.speaking || synth.pending) return;

      const utt = new SpeechSynthesisUtterance("a");
      utt.volume = 0;
      utt.rate = 1;
      utt.pitch = 1;
      const langEl = document.getElementById("speechLangSelect");
      if (langEl && langEl.value) utt.lang = langEl.value;
      const voiceEl = document.getElementById("speechVoiceSelect");
      if (voiceEl && voiceEl.value) {
        const voice = this.speechVoices.find((v) => v.name === voiceEl.value);
        if (voice) utt.voice = voice;
      }
      // 只有引擎真正开始发声才算预热成功（无用户手势时可能被浏览器拦截）
      this.speechWarmUpPending = true;
      utt.onstart = () => {
        this.speechWarmedUp = true;
      };
      utt.onend = () => {
        this.speechWarmUpPending = false;
      };
      utt.onerror = () => {
        this.speechWarmUpPending = false;
      };
      synth.speak(utt);
    },

    speakSingleChar(ch) {
      if (!ch || !window.speechSynthesis) return;
      const synth = window.speechSynthesis;
      // 只在确实有朗读任务时才打断，空转的 cancel 会额外增加起播延迟；
      // 若排队的只是静音预热，则让它自然读完（取消正在出队的语音在 iOS 上可能吞掉下一句）
      if ((synth.speaking || synth.pending) && !this.speechWarmUpPending) {
        synth.cancel();
      }
      if (synth.paused) synth.resume();
      const utt = new SpeechSynthesisUtterance(ch);

      const systemLang = document.getElementById("speechLangSelect").value;
      const hasChinese = /[\u4e00-\u9fa5]/.test(ch);
      let useLang = systemLang;

      if (hasChinese && systemLang !== "zh-CN") {
        useLang = "zh-CN";
      } else if (!hasChinese && systemLang !== "en-US") {
        useLang = "en-US";
      }

      utt.lang = useLang;
      utt.rate = parseFloat(document.getElementById("speechRateRange").value);
      utt.pitch = 1;

      if (useLang === systemLang) {
        const voiceName = document.getElementById("speechVoiceSelect").value;
        if (voiceName) {
          const voice = this.speechVoices.find((v) => v.name === voiceName);
          if (voice) utt.voice = voice;
        }
      } else {
        if (this.voiceByLang[useLang]) {
          const savedVoice = this.speechVoices.find(
            (v) => v.name === this.voiceByLang[useLang]
          );
          if (savedVoice) utt.voice = savedVoice;
        }
        if (!utt.voice) {
          const defaultVoice = this.speechVoices.find((v) =>
            v.lang.startsWith(useLang.split("-")[0])
          );
          if (defaultVoice) utt.voice = defaultVoice;
        }
      }

      synth.speak(utt);
      // 真实朗读已启动，引擎肯定已就绪
      this.speechWarmedUp = true;
    },

    speakChar() {
      if (!this.currentChar) return;
      this.speakSingleChar(this.currentChar);
    },

    updateSpeechRate(val) {
      document.getElementById("speechRateVal").textContent = val;
      this.saveSettings();
    },

    updateSpeechPause(val) {
      document.getElementById("speechPauseVal").textContent = val;
      this.saveSettings();
    },

    onSpeechLangChange() {
      const newLang = document.getElementById("speechLangSelect").value;
      this.populateVoices();
      if (this.voiceByLang[newLang]) {
        document.getElementById("speechVoiceSelect").value =
          this.voiceByLang[newLang];
      }
      // 换了发音语言，重新预热
      this.warmUpSpeech(true);
    },

    onSpeechVoiceChange() {
      this.saveSettings();
      // 换了发音人，重新预热
      this.warmUpSpeech(true);
    },

    onQueryEngineChange() {
      this.queryEngine = document.getElementById("queryEngineSelect").value;
      if (this.rawText) this.renderText(this.rawText);
      this.saveArticleLangSettings();
    },

    populateVoices() {
      const lang = document.getElementById("speechLangSelect").value;
      const select = document.getElementById("speechVoiceSelect");
      const savedVoice = select.value;
      select.innerHTML = '<option value="">系统默认</option>';
      const filtered = this.speechVoices.filter((v) =>
        v.lang.startsWith(lang.split("-")[0])
      );
      filtered.forEach((v) => {
        const opt = document.createElement("option");
        opt.value = v.name;
        opt.textContent = v.name;
        select.appendChild(opt);
      });
      if (savedVoice) {
        select.value = savedVoice;
      }
    },

    loadSpeechVoices() {
      this.speechVoices = window.speechSynthesis.getVoices();
      this.populateVoices();
      // Restore saved voice
      if (window._pendingSpeechVoice) {
        document.getElementById("speechVoiceSelect").value =
          window._pendingSpeechVoice;
        window._pendingSpeechVoice = null;
      }
    },

    testSpeechVoice() {
      if (!window.speechSynthesis) {
        alert("您的浏览器不支持语音朗读");
        return;
      }
      window.speechSynthesis.cancel();
      const lang = document.getElementById("speechLangSelect").value;
      const testText =
        lang === "zh-CN"
          ? "你好，这是一个语音测试"
          : lang === "en-US"
          ? "Hello, this is a speech test"
          : "测试";
      const utt = new SpeechSynthesisUtterance(testText);
      utt.lang = lang;
      utt.rate = parseFloat(document.getElementById("speechRateRange").value);
      utt.pitch = 1;
      const voiceName = document.getElementById("speechVoiceSelect").value;
      if (voiceName) {
        const voice = this.speechVoices.find((v) => v.name === voiceName);
        if (voice) utt.voice = voice;
      }
      window.speechSynthesis.speak(utt);
    },

    // Read from a specific paragraph start index (called by para speaker icons)
    readFromPara(startIdx) {
      if (this.isReadAloud) {
        this.stopReadAloud();
      }
      this.lastReadStartIndex = startIdx;
      this.toggleReadAloud();
    },

    // Highlight the active para speaker icon
    setActiveParaSpeaker(paraStart) {
      document
        .querySelectorAll(".para-speaker")
        .forEach((el) => el.classList.remove("active"));
      const el = document.querySelector(
        `.para-speaker[data-para-start="${paraStart}"]`
      );
      if (el) el.classList.add("active");
    },

    clearActiveParaSpeaker() {
      document
        .querySelectorAll(".para-speaker")
        .forEach((el) => el.classList.remove("active"));
    },

    // ============================================================
    //  READ ALOUD
    // ============================================================
    clearSpeakingHighlight() {
      document
        .querySelectorAll("#readerContent .char.speaking")
        .forEach((el) => {
          el.classList.remove("speaking");
        });
      this.lastSpeakingEl = null;
    },

    highlightCharAtRawIdx(idx) {
      this.clearSpeakingHighlight();
      if (idx < 0 || idx >= this.rawText.length) return;
      const el = document.querySelector(
        `#readerContent .char[data-raw-idx="${idx}"]`
      );
      if (el) {
        el.classList.add("speaking");
        // Only scroll when the element is outside the visible viewport
        const rect = el.getBoundingClientRect();
        const viewH = window.innerHeight;
        if (rect.top < 80 || rect.bottom > viewH - 40) {
          el.scrollIntoView({ block: "center", behavior: "smooth" });
        }
        this.lastSpeakingEl = el;
      }
    },

    // Move to the next CJK char in rawText starting from idx (inclusive)
    nextCjkIdx(idx) {
      let i = idx;
      while (i < this.rawText.length) {
        if (/[\u4e00-\u9fff\u3400-\u4dbf]/.test(this.rawText[i])) return i;
        i++;
      }
      return -1;
    },

    // Split a paragraph text into sentence segments by punctuation
    // Returns array of {start, end, text} where start/end are offsets within paraText
    splitIntoSentences(paraText) {
      const segments = [];
      let segStart = 0;
      for (let i = 0; i < paraText.length; i++) {
        const ch = paraText[i];
        // After a punctuation mark, end the current segment (include the punctuation)
        if (
          /[，。、；：！？,.;?!;:…—·\u3001\uff01\uff0c\u3002\uff1b\uff1f\uff1a]/.test(
            ch
          )
        ) {
          segments.push({
            start: segStart,
            end: i + 1,
            text: paraText.substring(segStart, i + 1),
          });
          segStart = i + 1;
        }
      }
      // Remaining text after last punctuation
      if (segStart < paraText.length) {
        segments.push({
          start: segStart,
          end: paraText.length,
          text: paraText.substring(segStart),
        });
      }
      return segments;
    },

    // Highlight all .char elements within a sentence range [segStart, segEnd) in rawText coordinates
    highlightSentenceAtRawRange(rawStart, rawEnd) {
      this.clearSpeakingHighlight();
      // Find the first char element inside the range and the last, then highlight all between
      const allChars = document.querySelectorAll("#readerContent .char");
      let firstInRange = null;
      for (const el of allChars) {
        const idx = parseInt(el.dataset.rawIdx);
        if (idx >= rawStart && idx < rawEnd) {
          if (!firstInRange) firstInRange = el;
          el.classList.add("speaking");
        }
      }
      // Scroll to the first highlighted element
      if (firstInRange) {
        const rect = firstInRange.getBoundingClientRect();
        const viewH = window.innerHeight;
        if (rect.top < 80 || rect.bottom > viewH - 40) {
          firstInRange.scrollIntoView({ block: "center", behavior: "smooth" });
        }
        this.lastSpeakingEl = firstInRange;
      }
    },

    toggleReadAloud() {
      if (!window.speechSynthesis) {
        alert("您的浏览器不支持语音朗读");
        return;
      }

      if (this.isReadAloud) {
        this.stopReadAloud();
        return;
      }

      if (!this.rawText) {
        alert("请先导入文件");
        return;
      }

      // Determine start position
      let startIdx = 0;
      if (
        this.lastReadStartIndex >= 0 &&
        this.lastReadStartIndex < this.rawText.length
      ) {
        startIdx = this.lastReadStartIndex;
      }

      // Split text into paragraphs from startIdx
      const remaining = this.rawText.substring(startIdx);
      const paragraphs = remaining
        .split(/\n+/)
        .filter((p) => p.trim().length > 0);

      if (paragraphs.length === 0) {
        alert("没有可朗读的内容");
        return;
      }

      this.isReadAloud = true;

      const lang = document.getElementById("speechLangSelect").value;
      const rate = parseFloat(document.getElementById("speechRateRange").value);
      const voiceName = document.getElementById("speechVoiceSelect").value;

      let paraIdx = 0;
      let paraRawStart = startIdx;
      // Sentence-level highlight state
      let sentences = [];

      const startHighlightTimer = (paraText) => {
        // Split paragraph into sentence segments
        sentences = this.splitIntoSentences(paraText);
        if (sentences.length > 0) {
          this.highlightSentenceAtRawRange(
            paraRawStart + sentences[0].start,
            paraRawStart + sentences[0].end
          );
        }
      };

      const advanceToNextSentence = (rawIdx) => {
        // Find the next sentence whose start is >= rawIdx
        for (let i = 0; i < sentences.length; i++) {
          const s = sentences[i];
          const sRawStart = paraRawStart + s.start;
          const sRawEnd = paraRawStart + s.end;
          if (sRawStart >= rawIdx) {
            this.highlightSentenceAtRawRange(sRawStart, sRawEnd);
            return;
          }
          // If rawIdx falls within this sentence, highlight it and move to next
          if (rawIdx >= sRawStart && rawIdx < sRawEnd) {
            this.highlightSentenceAtRawRange(sRawStart, sRawEnd);
            return;
          }
        }
        // If no sentence found ahead, highlight the last one
        if (sentences.length > 0) {
          const last = sentences[sentences.length - 1];
          this.highlightSentenceAtRawRange(
            paraRawStart + last.start,
            paraRawStart + last.end
          );
        }
      };

      const stopHighlightTimer = () => {
        // No interval to clear anymore
      };

      const speakNextPara = () => {
        if (!this.isReadAloud || paraIdx >= paragraphs.length) {
          this.stopReadAloud();
          return;
        }

        // Strip ## heading prefix for TTS (consistent with renderText display)
        let rawParaText = paragraphs[paraIdx];
        const headingMatch = rawParaText.match(/^##(?!#)\s*/);
        if (headingMatch) {
          paraRawStart += headingMatch[0].length;
          rawParaText = rawParaText.substring(headingMatch[0].length);
        }

        this.setActiveParaSpeaker(paraRawStart);

        const text = rawParaText.trim();
        const utt = new SpeechSynthesisUtterance(text);

        const hasChinese = /[\u4e00-\u9fa5]/.test(text);
        let useLang = lang;

        if (hasChinese && lang !== "zh-CN") {
          useLang = "zh-CN";
        } else if (!hasChinese && lang !== "en-US") {
          useLang = "en-US";
        }

        utt.lang = useLang;
        utt.rate = rate;
        utt.pitch = 1;

        if (useLang === lang) {
          if (voiceName) {
            const voice = this.speechVoices.find((v) => v.name === voiceName);
            if (voice) utt.voice = voice;
          }
        } else {
          if (this.voiceByLang[useLang]) {
            const savedVoice = this.speechVoices.find(
              (v) => v.name === this.voiceByLang[useLang]
            );
            if (savedVoice) utt.voice = savedVoice;
          }
          if (!utt.voice) {
            const defaultVoice = this.speechVoices.find((v) =>
              v.lang.startsWith(useLang.split("-")[0])
            );
            if (defaultVoice) utt.voice = defaultVoice;
          }
        }

        // Use boundary event to advance sentence highlight when TTS reaches a word boundary
        utt.onboundary = (e) => {
          if (e.name === "word" && e.charIndex >= 0) {
            const rawIdx = paraRawStart + e.charIndex;
            advanceToNextSentence(rawIdx);
          }
        };

        utt.onend = () => {
          stopHighlightTimer();
          this.clearSpeakingHighlight();

          const mode = document.getElementById("speechModeSelect").value;
          const pauseSec = parseFloat(
            document.getElementById("speechPauseRange").value
          );

          if (mode === "loop") {
            // Repeat current paragraph
            if (this.isReadAloud) {
              this.readAloudTimer = setTimeout(speakNextPara, pauseSec * 1000);
            }
          } else if (mode === "single") {
            this.stopReadAloud();
          } else {
            // continuous: advance to next paragraph
            paraIdx++;
            paraRawStart += text.length;
            while (
              paraRawStart < this.rawText.length &&
              (this.rawText[paraRawStart] === "\n" ||
                this.rawText[paraRawStart] === "\r")
            ) {
              paraRawStart++;
            }
            if (paraIdx < paragraphs.length && this.isReadAloud) {
              this.readAloudTimer = setTimeout(speakNextPara, pauseSec * 1000);
            } else {
              this.stopReadAloud();
            }
          }
        };
        utt.onerror = () => {
          this.stopReadAloud();
        };

        // Start highlight timer
        startHighlightTimer(text);
        window.speechSynthesis.speak(utt);
      };

      speakNextPara();
    },

    stopReadAloud() {
      this.isReadAloud = false;
      if (this.readAloudTimer) {
        clearTimeout(this.readAloudTimer);
        this.readAloudTimer = null;
      }
      if (window.speechSynthesis) window.speechSynthesis.cancel();
      this.clearSpeakingHighlight();
      this.clearActiveParaSpeaker();
    },

    saveCurrentNote() {
      if (!this.currentChar) return;
      const note = document.getElementById("modalNotes").value;
      if (this.collections[this.currentChar]) {
        this.collections[this.currentChar].note = note;
      }
      this.persistCollections();
      this.updateCharTooltip(this.currentChar);
    },

    // ============================================================
    //  AUTO COLLECT
    // ============================================================
    autoCollectChar(char, pinyin, translation) {
      const wasNew = !this.collections[char];
      // Only keep translation for English mode
      const newTranslation = this.queryEngine !== "zh" ? translation || "" : "";

      if (this.collections[char]) {
        this.collections[char].pinyin = pinyin;
        if (newTranslation) this.collections[char].translation = newTranslation;
      } else {
        const oldNote = this.removedNotes[char] || "";
        this.collections[char] = {
          pinyin: pinyin,
          translation: newTranslation,
          note: oldNote,
          category: this.lastUsedCategory,
          order: Date.now(),
        };
      }

      // Clear saved note since it's been restored
      if (this.removedNotes[char]) {
        delete this.removedNotes[char];
        this.removeRemovedNote(char);
      }
      // If still viewing this char, fill the textarea with restored note
      if (this.currentChar === char && this.collections[char].note) {
        const notesArea = document.getElementById("modalNotes");
        if (notesArea && !notesArea.value)
          notesArea.value = this.collections[char].note;
      }
      this.persistCollections();
      this.renderCollections();
      if (wasNew && this.rawText) this.renderText(this.rawText);
      this.updateCharTooltip(char);
      // Light up the star only if still viewing this char
      if (this.currentChar === char) {
        const starBtn = document.getElementById("modalStar");
        starBtn.textContent = "★";
        starBtn.classList.add("active");
      }
    },

    // ============================================================
    //  DICTIONARY API
    // ============================================================

    // --- ECDICT Local Dictionary ---
    async loadEcdict() {
      if (this.ecdictLoaded) return;
      try {
        const db = await this.openDB();
        const tx = db.transaction("ecdict_cache", "readonly");
        const store = tx.objectStore("ecdict_cache");
        const req = store.get("data");
        return new Promise((resolve) => {
          req.onsuccess = () => {
            if (req.result && req.result.data) {
              this.ecdictData = req.result.data;
              this.ecdictLoaded = true;
              console.log("ECDICT loaded from IndexedDB cache");
              resolve(true);
            } else {
              resolve(false);
            }
          };
          req.onerror = () => resolve(false);
        });
      } catch (e) {
        console.error("Load ECDICT from cache failed:", e);
        return false;
      }
    },

    fetchAndCacheEcdict() {
      return new Promise((resolve) => {
        // 若词典已被其他入口（如 b.html）加载过，直接复用
        if (typeof window.ECDICT_DATA !== "undefined") {
          this.ecdictData = window.ECDICT_DATA;
          this.ecdictLoaded = true;
          resolve(true);
          return;
        }
        // Use script tag to bypass file:// CORS restriction
        const script = document.createElement("script");
        // ecdict.js 位于 public/，生产环境由 /static/ 前缀提供（且构建后只剩 .gz，
        // 由 Go 端静态服务按 .js 路径回源）。这里必须用 StaticURL 拼接绝对路径，
        // 相对路径 "./ecdict.js" 会按当前路由（/files-Reading）解析成 /ecdict.js 而 404。
        const staticURL =
          (window.FileBrowser && window.FileBrowser.StaticURL) || "";
        script.src = `${staticURL}/ecdict.js`;
        script.onload = () => {
          if (typeof window.ECDICT_DATA !== "undefined") {
            this.ecdictData = window.ECDICT_DATA;
            this.ecdictLoaded = true;
            // Cache to IndexedDB in background
            try {
              this.openDB().then((db) => {
                const tx = db.transaction("ecdict_cache", "readwrite");
                tx.objectStore("ecdict_cache").put({
                  id: "data",
                  data: this.ecdictData,
                });
              });
            } catch (e) {
              console.error("Cache ECDICT failed:", e);
            }
            console.log("ECDICT loaded from script and cached");
            resolve(true);
          } else {
            resolve(false);
          }
        };
        script.onerror = () => {
          console.error("Failed to load ecdict.js");
          resolve(false);
        };
        document.head.appendChild(script);
      });
    },

    // Query a word from ECDICT. Returns { phonetic, translation, exchange, tag, bnc, frq } or null
    queryEcdict(word) {
      if (!this.ecdictData || !word) return null;
      let entry = this.ecdictData[word.toLowerCase()];
      if (!entry) return null;
      // Handle @ redirect (e.g. "ages" -> "@age" -> lookup "age")
      if (entry.startsWith("@")) {
        const lemma = entry.substring(1);
        entry = this.ecdictData[lemma] || null;
        if (!entry) return null;
      }
      const parts = entry.split("|");
      return {
        phonetic: parts[0] || "",
        translation: parts[1] || "",
        exchange: parts[2] || "",
        tag: parts[3] || "",
        bnc: parts[4] || "",
        frq: parts[5] || "",
      };
    },

    // Ensure ECDICT is loaded (tries cache first, then fetches file)
    async ensureEcdictLoaded() {
      if (this.ecdictLoaded) return true;
      const cached = await this.loadEcdict();
      if (cached) return true;
      return await this.fetchAndCacheEcdict();
    },

    // --- English Dictionary (ECDICT local + Online API fallback) ---
    async fetchEnglishWordInfo(word) {
      let phonetic = "";
      let translation = "";
      let fromLocal = false;

      // Priority 1: Query ECDICT local dictionary
      await this.ensureEcdictLoaded();
      const local = this.queryEcdict(word);
      if (local) {
        phonetic = local.phonetic || "";
        translation = local.translation || "";
        fromLocal = true;
      }

      // Priority 2: Online API fallback (if local not found)
      if (!fromLocal) {
        // Fetch Chinese translation from MyMemory API
        try {
          const trRes = await fetch(
            `https://api.mymemory.translated.net/get?q=${encodeURIComponent(
              word
            )}&langpair=en|zh-CN`
          );
          if (trRes.ok) {
            const trData = await trRes.json();
            if (trData.responseStatus === 200 && trData.responseData) {
              translation = trData.responseData.translatedText || "";
            }
          }
        } catch (err) {
          console.error("Translation fetch error:", err);
        }

        // Fetch phonetic from Free Dictionary API
        try {
          const res = await fetch(
            `https://api.dictionaryapi.dev/api/v2/entries/en/${encodeURIComponent(
              word.toLowerCase()
            )}`
          );
          if (res.ok) {
            const data = await res.json();
            if (Array.isArray(data) && data.length > 0) {
              const entry = data[0];
              if (entry.phonetic) {
                phonetic = entry.phonetic;
              } else if (entry.phonetics && entry.phonetics.length > 0) {
                const ph =
                  entry.phonetics.find((p) => p.text) || entry.phonetics[0];
                phonetic = ph.text || "";
              }
            }
          }
        } catch (err) {
          console.error("Phonetic fetch error:", err);
        }
      }

      // Display phonetic
      if (this.currentChar === word) {
        document.getElementById("modalPinyin").textContent = phonetic || "未知";
      }

      // Display definition + extra info if from ECDICT
      if (this.currentChar === word) {
        let defHtml = "";
        if (translation) {
          defHtml += this.escapeHtml(translation).replace(/\\n/g, "<br>");
        }
        if (fromLocal && local) {
          // Show tag labels
          if (local.tag) {
            const tagLabels = local.tag.split(/\s+/).map((t) => {
              const names = {
                zk: "中考",
                gk: "高考",
                cet4: "四级",
                cet6: "六级",
                ky: "考研",
                toefl: "托福",
                gre: "GRE",
                ielts: "雅思",
              };
              return names[t] || t;
            });
            defHtml +=
              '<br><span style="color:#888;font-size:12px;">📚 ' +
              tagLabels.join(" | ") +
              "</span>";
          }
          // Show word frequency
          if (local.bnc || local.frq) {
            let freqParts = [];
            if (local.bnc) freqParts.push("BNC:" + local.bnc);
            if (local.frq) freqParts.push("FRQ:" + local.frq);
            defHtml +=
              '<br><span style="color:#888;font-size:12px;">📊 ' +
              freqParts.join(" | ") +
              "</span>";
          }
          // Show word forms
          if (local.exchange) {
            const formNames = {
              p: "过去式",
              d: "过去分词",
              i: "现在分词",
              3: "三单",
              s: "复数",
              r: "比较级",
              t: "最高级",
              0: "原形",
              1: "变形",
            };
            const forms = local.exchange.split("/").map((f) => {
              const parts = f.split(":");
              const name = formNames[parts[0]] || parts[0];
              return name + ":" + parts[1];
            });
            defHtml +=
              '<br><span style="color:#888;font-size:12px;">🔄 ' +
              forms.join(" | ") +
              "</span>";
          }
        }
        document.getElementById("modalDefinition").innerHTML =
          defHtml || "暂无释义";
      }

      // Auto-collect (respect user setting)
      const autoCollect = document.getElementById("autoCollectCheckbox");
      // Clean translation for single-line display
      const cleanTranslation = translation
        .replace(/[\n\r]+/g, " ")
        .replace(/\s+/g, " ")
        .trim();
      if (phonetic && autoCollect && autoCollect.checked) {
        this.autoCollectChar(word, phonetic, cleanTranslation);
      } else if (this.collections[word]) {
        if (phonetic) this.collections[word].pinyin = phonetic;
        if (cleanTranslation)
          this.collections[word].translation = cleanTranslation;
        this.persistCollections();
        this.updateCharTooltip(word);
      }
    },

    // --- Chinese Dictionary (existing logic) ---
    async fetchCharInfo(char) {
      let pinyin = "";

      // Priority 1: local pinyin-pro library
      try {
        pinyin = getPinyin(char) || "";
      } catch (e) {
        // silent fail
      }

      // Priority 2: online API (moedict)
      let defs = null;
      try {
        const res = await fetch(
          `https://www.moedict.tw/raw/${encodeURIComponent(char)}`
        );
        if (res.ok) {
          const data = await res.json();
          // Use online pinyin if local is missing
          if (!pinyin) {
            pinyin =
              (data.heteronyms &&
                data.heteronyms[0] &&
                data.heteronyms[0].pinyin) ||
              "";
          }
          defs =
            data.heteronyms &&
            data.heteronyms[0] &&
            data.heteronyms[0].definitions;

          // Definition
          if (defs && defs.length) {
            let defText = "";
            defs.forEach((d, i) => {
              if (d.type) defText += `【${d.type}】`;
              defText += d.def;
              if (d.example) defText += `\n例：${d.example}`;
              if (i < defs.length - 1) defText += "\n";
            });
            if (this.currentChar === char) {
              document.getElementById("modalDefinition").textContent =
                defText.trim();
            }
          } else {
            if (this.currentChar === char) {
              document.getElementById("modalDefinition").textContent =
                "暂无释义";
            }
          }
        }
      } catch (err) {
        console.error("Dictionary fetch error:", err);
        if (this.currentChar === char) {
          document.getElementById("modalDefinition").textContent =
            "网络异常，请检查网络连接";
        }
      }

      // Fallback: online pinyin-only API
      if (!pinyin) {
        try {
          const pyRes = await fetch(
            `https://pinyinapi.sstration.cn/api/v1/pinyin/${encodeURIComponent(
              char
            )}`
          );
          if (pyRes.ok) {
            const pyData = await pyRes.json();
            if (pyData && pyData.pinyin) {
              pinyin = pyData.pinyin;
            }
          }
        } catch (e2) {
          // silent fallback
        }
      }

      // Display pinyin
      if (this.currentChar === char) {
        document.getElementById("modalPinyin").textContent = pinyin || "未知";
      }

      // Auto-collect (respect user setting)
      const autoCollect = document.getElementById("autoCollectCheckbox");
      if (pinyin && autoCollect && autoCollect.checked) {
        this.autoCollectChar(char, pinyin);
      } else if (this.collections[char] && pinyin) {
        this.collections[char].pinyin = pinyin;
        this.persistCollections();
        this.updateCharTooltip(char);
      }
    },

    generateAiTips(char) {
      // Simple AI-style mnemonic generation based on character structure
      const tips = this.generateMnemonic(char);
      document.getElementById("modalAiTips").textContent = tips;
    },

    generateMnemonic(char) {
      const code = char.charCodeAt(0);

      // Left/right radical extraction (simplified)
      let tip = `"${char}"字的记忆小技巧：\n`;

      // Try to decompose
      if (char.length === 1) {
        // Check if it looks like a simple character
        if (code < 0x4e00 || code > 0x9fff) {
          tip += `这个字符比较特别，不属于常用汉字范围。`;
          return tip;
        }
        tip += `这个字的部首可以从字形结构来理解。`;
        tip += `\n试着联想它的形状和意思之间的联系。`;
        tip += `\n多写几遍、多读几遍，加深印象！`;
      }

      return tip;
    },

    // ============================================================
    //  STROKE ANIMATION (from strokeorder.cc)
    // ============================================================
    loadStrokeAnimation(ch) {
      const img = document.getElementById("strokeImg");
      const loading = document.getElementById("strokeLoading");
      const url = `https://www.strokeorder.cc/assets/bishun/animation/bishun-${encodeURIComponent(
        ch
      )}.gif`;

      loading.style.display = "";
      loading.textContent = "加载中...";
      img.style.opacity = "0.3";

      img.onload = () => {
        loading.style.display = "none";
        img.style.opacity = "1";
      };
      img.onerror = () => {
        loading.textContent = "暂无笔画动画";
        loading.style.display = "";
        img.style.opacity = "0";
      };

      img.src = url;
    },

    replayStrokeAnimation() {
      if (!this.currentChar) return;
      this.loadStrokeAnimation(this.currentChar);
    },

    // Update tooltip content for a character/word in the reader without full re-render
    updateCharTooltip(ch) {
      const chars = this.findReaderCharSpans(ch);
      const key = this.resolveCollectionKey(ch);
      chars.forEach((el) => {
        const coll = key ? this.collections[key] : null;
        if (!coll || !this.isInFilteredCollection(ch)) {
          el.classList.remove("collected");
          const tip = el.querySelector(".char-tooltip");
          if (tip) tip.remove();
          return;
        }
        el.classList.add("collected");
        let tip = el.querySelector(".char-tooltip");
        if (!tip) {
          tip = document.createElement("span");
          tip.className = "char-tooltip";
          el.appendChild(tip);
        }
        const pinyin = coll.pinyin || "";
        const translation = coll.translation || "";
        const note = coll.note || "";
        const firstMeaning = this.getFirstChineseWord(translation);
        let text = pinyin;
        if (firstMeaning) text += (text ? " | " : "") + firstMeaning;
        if (note) text += (text ? " | " : "") + note;
        tip.textContent = text;
      });
    },

    // Find reader .char spans by data-char; for English words/phrases,
    // collect BOTH exact and case-variant matches (text may show both "acne" and "Acne")
    findReaderCharSpans(ch) {
      const safeCh = ch.replace(/\\/g, "\\\\").replace(/"/g, '\\"');
      const els = document.querySelectorAll(
        '.reader-content .char[data-char="' + safeCh + '"]'
      );
      // Non-English (Chinese): exact match only
      if (!/^[a-zA-Z'\u2018\u2019\- ]+$/.test(ch)) return els;
      const lower = ch.toLowerCase();
      const matched = [];
      els.forEach((el) => matched.push(el));
      document.querySelectorAll("#readerContent .char").forEach((el) => {
        if (
          (el.dataset.char || "").toLowerCase() === lower &&
          !matched.includes(el)
        )
          matched.push(el);
      });
      return matched;
    },

    // Remove highlight from a character/word in the reader without full re-render
    removeCharHighlight(ch) {
      const els = this.findReaderCharSpans(ch);
      if (els.length > 0) {
        els.forEach((el) => {
          // 先还原为「仅按单字/单词收藏判断」的状态，词组状态随后统一重建
          el.classList.remove(
            "collected",
            "collected-phrase",
            "collected-single"
          );
          const spanChar = el.dataset.char;
          if (this.isInFilteredCollection(spanChar)) {
            el.classList.add("collected");
            this.updateCharTooltip(spanChar);
          } else {
            const tip = el.querySelector(".char-tooltip");
            if (tip) tip.remove();
          }
        });
        // 重新应用仍被其他已收藏词组覆盖的高亮，避免把另一种收藏状态一起取消
        this.highlightCollectedWords();
        return;
      }
      // For multi-char word with no direct span match, try localized removal
      if (ch.length > 1 && ch.indexOf(" ") !== -1) {
        // English multi-word phrase: find and unhighlight consecutive word spans
        const parts = ch.split(" ");
        const charList = Array.from(
          document.querySelectorAll("#readerContent .char")
        );
        for (let si = 0; si <= charList.length - parts.length; si++) {
          let match = true;
          for (let p = 0; p < parts.length; p++) {
            const spanChar = charList[si + p]
              ? charList[si + p].dataset.char
              : null;
            if (
              spanChar === null ||
              (spanChar !== parts[p] &&
                spanChar.toLowerCase() !== parts[p].toLowerCase())
            ) {
              match = false;
              break;
            }
            if (p > 0) {
              const between = document.createRange();
              between.setStartAfter(charList[si + p - 1]);
              between.setEndBefore(charList[si + p]);
              if (!/^\s*$/.test(between.toString())) {
                match = false;
                break;
              }
            }
          }
          if (match) {
            for (let p = 0; p < parts.length; p++) {
              const span = charList[si + p];
              const spanChar = span.dataset.char;
              span.classList.remove(
                "collected",
                "collected-phrase",
                "collected-single"
              );
              if (this.isInFilteredCollection(spanChar)) {
                span.classList.add("collected");
                this.updateCharTooltip(spanChar);
              } else {
                const tip = span.querySelector(".char-tooltip");
                if (tip) tip.remove();
              }
            }
          }
        }
        // 重新应用仍被其他已收藏词组覆盖的高亮，避免把另一种收藏状态一起取消
        this.highlightCollectedWords();
        return;
      }
      // Fallback: full re-render for other multi-char words (Chinese phrases)
      if (ch.length > 1) {
        this.renderText(this.rawText);
      }
    },

    // ============================================================
    //  COLLECTIONS
    // ============================================================
    toggleCollect() {
      const ch = this.currentChar;
      if (!ch) return;
      // 兼容历史大小写不同的条目：优先解析为实际存在的 key（新增时用小写 ch）
      const key = this.resolveCollectionKey(ch);

      const starBtn = document.getElementById("modalStar");
      const categorySelector = document.getElementById("modalCategorySelector");

      if (key) {
        // Remove — save note to removedNotes for future re-add
        const note = document.getElementById("modalNotes").value;
        if (note) {
          this.removedNotes[key] = note;
          this.persistRemovedNote(key, note);
        }
        delete this.collections[key];
        starBtn.textContent = "☆";
        starBtn.classList.remove("active");
        categorySelector.classList.add("disabled");
      } else {
        // Add — use saved note if available, move to end of object
        const savedNote = this.removedNotes[ch] || "";
        // Get definition text only for English mode
        let definition = "";
        if (this.queryEngine !== "zh") {
          const defEl = document.getElementById("modalDefinition");
          if (defEl) {
            definition = defEl.innerText || defEl.textContent || "";
            definition = definition
              .replace(/[\n\r]+/g, " ")
              .replace(/\s+/g, " ")
              .trim();
          }
        }
        this.collections[ch] = {
          pinyin: document.getElementById("modalPinyin").textContent,
          translation: definition,
          note: document.getElementById("modalNotes").value || savedNote,
          category:
            document.getElementById("modalCategoryValue").textContent ||
            "未掌握",
          order: Date.now(),
        };
        // If there was a saved note and the textarea was empty, fill it in
        if (savedNote && !document.getElementById("modalNotes").value) {
          document.getElementById("modalNotes").value = savedNote;
        }
        // Clear the saved note since it's been restored
        if (this.removedNotes[ch]) {
          delete this.removedNotes[ch];
          this.removeRemovedNote(ch);
        }
        starBtn.textContent = "★";
        starBtn.classList.add("active");
        categorySelector.classList.remove("disabled");
      }

      this.persistCollections();
      this.renderCollections();
      if (this.collections[ch]) {
        this.updateCharTooltip(ch);
      } else {
        this.removeCharHighlight(ch); //局部移除高亮，避免全文重渲染
      }
    },

    deleteCollection(ch) {
      // Save note to removedNotes for future re-add
      if (this.collections[ch] && this.collections[ch].note) {
        this.removedNotes[ch] = this.collections[ch].note;
        this.persistRemovedNote(ch, this.collections[ch].note);
      }
      delete this.collections[ch];
      this.persistCollections();
      this.renderCollections();
      this.removeCharHighlight(ch); //局部移除高亮，避免全文重渲染
    },

    openCollections() {
      this.closeSettings();
      document
        .getElementById("collectionsPanel")
        .classList.remove("fullscreen");
      document.getElementById("colPanelToggle").textContent = "◀";
      document.getElementById("collectionsOverlay").classList.add("show");
      document.getElementById("collectionsPanel").classList.add("show");
      this.renderCollections();
    },

    toggleCollectionsFullscreen() {
      const panel = document.getElementById("collectionsPanel");
      const toggle = document.getElementById("colPanelToggle");
      if (panel.classList.contains("fullscreen")) {
        panel.classList.remove("fullscreen");
        toggle.textContent = "◀";
      } else {
        this.closeModal();
        panel.classList.add("fullscreen");
        toggle.textContent = "▶";
      }
    },

    toggleCollections() {
      const isOpen = document
        .getElementById("collectionsPanel")
        .classList.contains("show");
      if (isOpen) {
        this.closeCollections();
      } else {
        this.openCollections();
      }
    },

    closeCollections() {
      document.getElementById("collectionsOverlay").classList.remove("show");
      document.getElementById("collectionsPanel").classList.remove("show");
    },

    toggleCollectionDetail(itemEl) {
      const detail = itemEl.querySelector(".col-detail");
      const category = itemEl.querySelector(".col-category");
      if (!detail) return;
      const isExpanding = detail.style.display === "none";
      detail.style.display = isExpanding ? "" : "none";
      if (category) category.style.display = isExpanding ? "none" : "";

      // Speak the character when expanding detail
      if (isExpanding) {
        const ch = itemEl.querySelector(".col-char")?.textContent;
        if (ch) this.speakSingleChar(ch);
      }
    },

    renderCollections() {
      const body = document.getElementById("collectionsBody");
      const allKeys = Object.keys(this.collections);
      document.getElementById("colCount").textContent = allKeys.length;

      // Skip expensive list rendering if panel is closed
      const panel = document.getElementById("collectionsPanel");
      if (panel && !panel.classList.contains("show")) {
        return;
      }

      if (allKeys.length === 0) {
        body.innerHTML =
          '<div class="empty-hint">还没有收藏任何字/词<br>阅读时单击一个字或选中的文本都可调出查询窗口，点击五角星即可加入取消收藏</div>';
        return;
      }

      // Apply category filter
      let keys = allKeys;
      if (this.colCategoryFilter && this.colCategoryFilter !== "") {
        keys = allKeys.filter(
          (ch) =>
            (this.collections[ch].category || "未掌握") ===
            this.colCategoryFilter
        );
      }

      // Apply search filter
      if (this.colSearchText) {
        const q = this.colSearchText.toLowerCase();
        keys = keys.filter((ch) => {
          const item = this.collections[ch];
          return (
            ch.toLowerCase().includes(q) ||
            (item.pinyin || "").toLowerCase().includes(q) ||
            (item.translation || "").toLowerCase().includes(q) ||
            (item.note || "").toLowerCase().includes(q) ||
            (item.category || "").toLowerCase().includes(q)
          );
        });
      }

      if (keys.length === 0) {
        if (this.colSearchText) {
          body.innerHTML = `<div class="empty-hint">没有匹配"${this.escapeHtml(
            this.colSearchText
          )}"的字/词<br>点击下拉箭头修改搜索</div>`;
        } else if (this.colCategoryFilter) {
          body.innerHTML = `<div class="empty-hint">没有类别为"${this.colCategoryFilter}"的字/词<br>点击下拉箭头切换筛选条件</div>`;
        } else {
          body.innerHTML = `<div class="empty-hint">还没有收藏任何字/词</div>`;
        }
        document.getElementById("filterArrow").textContent = "全部 0 ▾";
        return;
      }

      const categoryText = this.colCategoryFilter
        ? this.colCategoryFilter
        : "全部";
      document.getElementById("filterArrow").textContent =
        categoryText + " " + keys.length + " ▾";

      // Use array join instead of string concatenation for better performance with large lists
      const parts = [];
      for (let i = keys.length - 1; i >= 0; i--) {
        const ch = keys[i];
        const item = this.collections[ch];
        const hasChinese = /[\u4e00-\u9fa5]/.test(ch);
        // 中文词组（多个汉字）时，展开只显示拼音和笔记，不显示基本解释
        const isZhWord = hasChinese && ch.length > 1;
        const dblClick = hasChinese
          ? `openCharModal(${this.jsArg(ch)})`
          : `openWordModal(${this.jsArg(ch)})`;
        parts.push(`<div class="collection-item" onclick="toggleCollectionDetail(this)">
      <span class="col-char" lang="${
        hasChinese ? "zh" : "en"
      }" style="cursor:pointer;" onclick="event.stopPropagation();${dblClick}">${this.escapeHtml(
        ch
      )}</span>
      <div class="col-info">
        <div class="col-detail" style="display:none;">
          <div class="col-pinyin">${this.escapeHtml(item.pinyin || "")}</div>
          ${
            !isZhWord && item.translation
              ? `<div class="col-translation">${this.escapeHtml(
                  item.translation.replace(/\\n/g, "; ").replace(/\n/g, "; ")
                )}</div>`
              : ""
          }
          ${
            item.note
              ? `<div class="col-note">${this.escapeHtml(
                  item.note.replace(/\n/g, "; ")
                )}</div>`
              : ""
          }
        </div>
      </div>
      <div class="col-category">
        ${this.escapeHtml(item.category || "未掌握")}
      </div>
      <button class="col-del" onclick="event.stopPropagation();deleteCollection(${this.jsArg(
        ch
      )})" title="删除">✕</button>
    </div>`);
      }
      body.innerHTML = parts.join("");
    },

    // 收藏夹“导出”：把收藏中的英文单词写入一生词表（PDJ-WordList.txt）
    // 交互与写入方式参照 Wordreciter.vue「添加新词 → 从自定义词表添加」
    async exportCollectionsToWordList() {
      const englishKeys = Object.keys(this.collections).filter(
        (k) => !/[\u4e00-\u9fa5]/.test(k) && /[A-Za-z]/.test(k)
      );
      if (englishKeys.length === 0) {
        this.showToast("收藏夹中没有英文单词");
        return;
      }
      const answer = window.prompt(
        "本操作会将当前收藏夹中的所有英文项添加到一生词表单词本中，自建分类为阅读天天练(可在下方修改)，同时笔记内容将追加到单词的助记&笔记部分。",
        "阅读天天练"
      );
      // 点“取消”直接退出，不做任何操作
      if (answer === null) return;
      const category = answer.trim() || "阅读天天练";
      await this.addCollectionsToWordList(category);
    },

    async addCollectionsToWordList(category) {
      if (!this.user || !this.user.username) return;
      const tokens = String(category || "阅读天天练")
        .trim()
        .split(/\s+/)
        .filter(Boolean);
      if (tokens.length === 0) tokens.push("阅读天天练");

      // 读取现有词表：本地有未回写改动时优先缓存，否则优先服务器，再回退缓存
      const cacheKey = this.user.username + "/PDJ-WordList.txt";
      const serverPath =
        "/files/!PDJ/user-" + this.user.username + "/PDJ-WordList.txt";
      let text = "";
      try {
        if (window.localStorage.getItem("needUpdate") == "1") {
          text = (await localforage.getItem(cacheKey)) || "";
        } else if (!this.onOffline) {
          const res = await api.fetch(serverPath);
          text = typeof res.content === "string" ? res.content : "";
        } else {
          text = (await localforage.getItem(cacheKey)) || "";
        }
      } catch (e) {
        text = (await localforage.getItem(cacheKey)) || "";
      }

      const lines = String(text).split(/\r?\n/);
      // 解析文件头（顺序表 / 设置头），与 Wordreciter.getNewWordList 的格式一致
      let tables = { levels: {}, categories: {} };
      let settingsRaw =
        window.localStorage.getItem("wordReciterSettings") || "[]";
      let i = 0;
      while (i < lines.length) {
        const line = lines[i];
        if (line.trim() === "") {
          lines.splice(i, 1);
          continue;
        }
        if (line.startsWith("##WORD_ORDER||")) {
          try {
            const parsed = JSON.parse(line.slice("##WORD_ORDER||".length));
            if (parsed && typeof parsed === "object") {
              tables = {
                levels:
                  parsed.levels && typeof parsed.levels === "object"
                    ? parsed.levels
                    : {},
                categories:
                  parsed.categories && typeof parsed.categories === "object"
                    ? parsed.categories
                    : {},
              };
            }
          } catch (e) {
            console.warn("顺序表头解析失败，将按词表顺序重建", e);
          }
          lines.splice(i, 1);
          continue;
        }
        if (line.startsWith("##WORD_SETTINGS||")) {
          const raw = line.slice("##WORD_SETTINGS||".length);
          try {
            JSON.parse(raw);
            settingsRaw = raw;
          } catch (e) {
            console.warn("词表头中的设置解析失败，将沿用本地缓存", e);
          }
          lines.splice(i, 1);
          continue;
        }
        break;
      }

      // 解析词条（18 个字段，与 Wordreciter.saveToLocal / writeWordListFile 对应）
      const records = [];
      const byWord = new Map();
      for (const line of lines) {
        if (!line.trim()) continue;
        const parts = line.split("||");
        if (parts.length < 11 || parts.length > 18) continue;
        const rec = {
          number: parts[0] || "20002",
          word: parts[1] || "",
          pronunciation: parts[2] || "-",
          phoneticSplit: parts[3] || "-",
          syllable: parts[4] || "-",
          roots: parts[5] || "-",
          partOfSpeech: parts[6] || "-",
          collocation: parts[7] || "-",
          exampleSentence: parts[8] || "-",
          exampleTranslation: parts[9] || "-",
          level:
            [
              ...new Set(
                String(parts[10] || "")
                  .split("；")[0]
                  .trim()
                  .split(/\s+/)
                  .filter(Boolean)
              ),
            ].join(" ") || "0",
          noteRaw: parts.length >= 12 ? parts[11] : "-",
          user1: parts.length >= 13 ? parts[12] : "0,0,0",
          date: parts.length >= 14 ? parts[13] : "0",
          require: parts.length >= 15 ? parts[14] : "0",
          favorite: parts.length >= 16 ? parts[15] : "0",
          user2: parts.length >= 17 ? parts[16] : "0,0,0",
          temp3: parts.length >= 18 ? parts[17] : "0,0",
        };
        if (!rec.word || rec.word === "-") continue;
        const key = rec.word.toLowerCase();
        if (byWord.has(key)) continue;
        byWord.set(key, rec);
        records.push(rec);
      }

      let added = 0;
      let updated = 0;
      for (const ch of Object.keys(this.collections)) {
        if (/[\u4e00-\u9fa5]/.test(ch) || !/[A-Za-z]/.test(ch)) continue;
        const item = this.collections[ch] || {};
        const note = item.note || "";
        const rec = byWord.get(ch.toLowerCase());
        if (rec) {
          // 已有词：合并分类标签；笔记以追加方式写入“助记&笔记”
          const cur = String(rec.require || "").trim();
          const curTokens =
            cur && cur !== "0" ? cur.split(/\s+/).filter(Boolean) : [];
          rec.require = [...new Set([...curTokens, ...tokens])].join(" ");
          if (note.trim() !== "") {
            const prevNote = this.decodeWordNoteValue(rec.noteRaw);
            const mergedNote =
              prevNote.trim() === ""
                ? note
                : prevNote.replace(/[\s\n]+$/, "") + "\n" + note;
            rec.noteRaw = this.encodeWordNoteValue(mergedNote);
          }
          // 按“不改变指定分类中已有单词的排列顺序”未勾选的分支：
          // 先移出该分类顺序表，由对账机制追加到末尾（允许重排）
          tokens.forEach((name) =>
            this.removeOrderKeyFrom(tables.categories, name, rec.word)
          );
          updated++;
        } else {
          const newRec = {
            number: "20002",
            word: ch,
            pronunciation: item.pinyin || "-",
            phoneticSplit: "-",
            syllable: "-",
            roots: "-",
            partOfSpeech: item.translation || "-",
            collocation: "-",
            exampleSentence: "-",
            exampleTranslation: "-",
            level: "0",
            noteRaw: note.trim() === "" ? "-" : this.encodeWordNoteValue(note),
            user1: "0,0,0",
            date: 0,
            require: tokens.join(" "),
            favorite: 0,
            user2: "0,0,0",
            temp3: "0,0",
          };
          byWord.set(ch.toLowerCase(), newRec);
          records.push(newRec);
          added++;
        }
      }

      this.reconcileWordOrderTables(tables, records);
      const outLines = records.map((r) =>
        [
          r.number || "20002",
          r.word,
          r.pronunciation,
          r.phoneticSplit,
          r.syllable,
          r.roots,
          r.partOfSpeech,
          r.collocation,
          r.exampleSentence,
          r.exampleTranslation,
          r.level || "0",
          r.noteRaw || "-",
          r.user1 || "0,0,0",
          r.date || 0,
          r.require || "0",
          r.favorite || 0,
          r.user2 || "0,0,0",
          r.temp3 || "0,0",
        ].join("||")
      );
      const textContent =
        "##WORD_ORDER||" +
        JSON.stringify(tables) +
        "\n##WORD_SETTINGS||" +
        settingsRaw +
        (outLines.length === 0 ? "" : "\n" + outLines.join("\n"));

      try {
        await localforage.setItem(cacheKey, textContent);
        window.localStorage.setItem("needUpdate", "1");
        if (!this.onOffline) {
          await api.post(serverPath, textContent, true);
          window.localStorage.setItem("needUpdate", "0");
        }
        this.showToast(
          `已导出 ${added + updated} 个英文单词到「${tokens.join(" ")}」分类`
        );
      } catch (e) {
        window.localStorage.setItem("needUpdate", "1");
        console.error("导出一生词表失败", e);
        this.showToast("导出失败，请稍后重试");
      }
    },

    // 与 Wordreciter.encodeWordNote 一致：换行编码为 \n，转义反斜杠与竖线
    encodeWordNoteValue(value) {
      const s = String(value == null ? "" : value);
      if (s.trim() === "") return "-";
      return s
        .replace(/\r\n?/g, "\n")
        .replace(/[\\\n|]/g, (m) =>
          m === "\\" ? "\\\\" : m === "\n" ? "\\n" : "\\p"
        );
    },

    // 与 Wordreciter.decodeWordNote 一致：还原 \n、\p、\\ 转义，空值哨兵 "-" 视为空
    decodeWordNoteValue(value) {
      const s = String(value == null ? "" : value);
      if (s === "-" || s === "") return "";
      return s.replace(/\\([\\np])/g, (m, c) =>
        c === "\\" ? "\\" : c === "n" ? "\n" : "|"
      );
    },

    // 与 Wordreciter.removeOrderKeyFrom 一致
    removeOrderKeyFrom(table, name, key) {
      if (!table || !Array.isArray(table[name])) return;
      const idx = table[name].indexOf(key);
      if (idx !== -1) table[name].splice(idx, 1);
    },

    // 与 Wordreciter.reconcileOrderTables 一致：已有的保持原位，
    // 缺失的按词表数组顺序追加到末尾，失效/重复的 key 被清除
    reconcileWordOrderTables(tables, records) {
      if (!tables || !tables.levels || !tables.categories) return;
      const info = new Map();
      for (const r of records) {
        if (!r || !r.word) continue;
        if (!info.has(r.word)) {
          info.set(r.word, {
            levels: new Set(
              String(r.level || "")
                .split("；")[0]
                .trim()
                .split(/\s+/)
                .filter(Boolean)
            ),
            cats: new Set(
              String(r.require || "")
                .trim()
                .split(/\s+/)
                .filter(Boolean)
            ),
          });
        }
      }
      const ensure = (tableName, memberName) => {
        const table = tables[tableName];
        for (const [wordText, meta] of info) {
          for (const name of meta[memberName]) {
            if (!Array.isArray(table[name])) table[name] = [];
            if (!table[name].includes(wordText)) table[name].push(wordText);
          }
        }
        for (const name of Object.keys(table)) {
          const seen = new Set();
          const kept = [];
          for (const key of table[name]) {
            const meta = info.get(key);
            if (!meta || !meta[memberName].has(name) || seen.has(key)) continue;
            seen.add(key);
            kept.push(key);
          }
          if (kept.length === 0) delete table[name];
          else table[name] = kept;
        }
      };
      ensure("levels", "levels");
      ensure("categories", "cats");
    },

    // Check if a collected char/word matches the current collection filter (category + search).
    // Used to decide whether to apply color highlight in the reading body.
    isInFilteredCollection(ch) {
      const key = this.resolveCollectionKey(ch);
      if (!key) return false;
      if (this.colCategoryFilter && this.colCategoryFilter !== "") {
        if (
          (this.collections[key].category || "未掌握") !==
          this.colCategoryFilter
        )
          return false;
      }
      if (this.colSearchText) {
        const q = this.colSearchText.toLowerCase();
        const item = this.collections[key];
        const matches =
          key.toLowerCase().includes(q) ||
          (item.pinyin || "").toLowerCase().includes(q) ||
          (item.translation || "").toLowerCase().includes(q) ||
          (item.note || "").toLowerCase().includes(q) ||
          (item.category || "").toLowerCase().includes(q);
        if (!matches) return false;
      }
      return true;
    },

    // Cached lowercase -> actual-key index for case-insensitive English lookup
    invalidateCollectionLowerIdx() {
      this.collectionLowerIdx = null;
    },

    getCollectionLowerIdx() {
      if (!this.collectionLowerIdx) {
        this.collectionLowerIdx = {};
        for (const k of Object.keys(this.collections)) {
          if (/^[a-zA-Z'\u2018\u2019\- ]+$/.test(k)) {
            const lk = k.toLowerCase();
            if (!(lk in this.collectionLowerIdx))
              this.collectionLowerIdx[lk] = k;
          }
        }
      }
      return this.collectionLowerIdx;
    },

    // Resolve the actual collections key for a word: exact match first,
    // then case-insensitive match for English words (so "There" matches "there")
    resolveCollectionKey(word) {
      if (!word) return null;
      if (this.collections[word]) return word;
      if (!/^[a-zA-Z'\u2018\u2019\- ]+$/.test(word)) return null;
      return this.getCollectionLowerIdx()[word.toLowerCase()] || null;
    },

    // ============================================================
    //  COLLECTIONS CATEGORY FILTER
    // ============================================================
    toggleColFilter(e) {
      e.stopPropagation();
      const dd = document.getElementById("colFilterDropdown");
      const arrow = document.getElementById("filterArrow");
      const isOpen = dd.classList.contains("show");
      if (isOpen) {
        dd.classList.remove("show");
        arrow.classList.remove("open");
      } else {
        this.buildFilterDropdown();
        dd.classList.add("show");
        arrow.classList.add("open");
      }
    },

    buildFilterDropdown() {
      const dd = document.getElementById("colFilterDropdown");
      let html = "";
      html += `<div class="col-filter-option${
        !this.colCategoryFilter ? " active" : ""
      }" onclick="setColFilter('')">全部类别</div>`;
      const allCategories = this.getAllCategories();
      for (const cat of allCategories) {
        const active = this.colCategoryFilter === cat ? " active" : "";
        html += `<div class="col-filter-option${active}" onclick="setColFilter(${this.jsArg(
          cat
        )})">${this.escapeHtml(cat)}</div>`;
      }
      html += `<div class="col-filter-search" onclick="event.stopPropagation()">
    <input type="text" id="colSearchInput" placeholder="搜索字/拼音/笔记/类别" value="${this.escapeHtml(
      this.colSearchText
    )}" onkeydown="if(event.key==='Enter'){setColSearch();}">
    <button onclick="setColSearch()">确定</button>
  </div>`;
      dd.innerHTML = html;
    },

    getAllCategories() {
      const cats = new Set([...defaultCategories, ...this.userCategories]);
      for (const ch in this.collections) {
        if (this.collections[ch].category) {
          cats.add(this.collections[ch].category);
        }
      }
      return Array.from(cats).sort();
    },

    setColFilter(category) {
      this.colCategoryFilter = category;
      this.colSearchText = "";
      document.getElementById("colFilterDropdown").classList.remove("show");
      document.getElementById("filterArrow").classList.remove("open");
      this.renderCollections();
      if (this.rawText) this.renderText(this.rawText);
    },

    setColSearch() {
      const input = document.getElementById("colSearchInput");
      this.colSearchText = input ? input.value.trim() : "";
      document.getElementById("colFilterDropdown").classList.remove("show");
      document.getElementById("filterArrow").classList.remove("open");
      this.renderCollections();
      if (this.rawText) this.renderText(this.rawText);
    },

    handleOutsideClick(e) {
      const target = e.target;
      if (
        target.closest(".category-dropdown") ||
        target.closest(".category-selector")
      ) {
        return;
      }
      const dd = document.getElementById("colFilterDropdown");
      if (dd && dd.classList.contains("show")) {
        dd.classList.remove("show");
        document.getElementById("filterArrow").classList.remove("open");
      }
      const modalDd = document.getElementById("modalCategoryDropdown");
      if (modalDd && modalDd.classList.contains("show")) {
        modalDd.classList.remove("show");
      }
    },

    // Close dropdown when clicking outside
    toggleModalCategoryDropdown(e) {
      if (e) e.stopPropagation();
      const dd = document.getElementById("modalCategoryDropdown");
      const isOpen = dd.classList.contains("show");
      if (isOpen) {
        dd.classList.remove("show");
      } else {
        this.buildModalCategoryDropdown();
        dd.classList.add("show");
      }
    },

    buildModalCategoryDropdown() {
      const dd = document.getElementById("modalCategoryDropdown");
      const currentVal =
        document.getElementById("modalCategoryValue").textContent;
      let html = "";
      const allCats = this.getAllCategories();
      for (const cat of allCats) {
        const active = cat === currentVal ? " active" : "";
        html += `<div class="category-option${active}" onclick="event.stopPropagation();selectModalCategory(${this.jsArg(
          cat
        )})">${this.escapeHtml(cat)}</div>`;
      }
      html += `<div style="border-top:1px solid var(--border);margin:4px 0;"></div>
    <input type="text" class="category-custom-input" id="modalCustomCategoryInput" placeholder="新建类别..." onkeydown="if(event.key==='Enter'){createModalCustomCategory();}" onclick="event.stopPropagation()">
    <button class="category-custom-btn" onclick="event.stopPropagation();createModalCustomCategory()">创建</button>`;
      dd.innerHTML = html;
    },

    selectModalCategory(cat) {
      document.getElementById("modalCategoryValue").textContent = cat;
      document.getElementById("modalCategoryDropdown").classList.remove("show");
      // 记录最后一次使用的类别并持久化
      if (this.lastUsedCategory !== cat) {
        this.lastUsedCategory = cat;
        this.saveSettings();
      }
      if (this.currentChar && this.collections[this.currentChar]) {
        this.collections[this.currentChar].category = cat;
        this.persistCollections();
        this.renderCollections();
      }
    },

    createModalCustomCategory() {
      const input = document.getElementById("modalCustomCategoryInput");
      const val = input.value.trim();
      if (!val) return;
      if (!this.userCategories.includes(val)) {
        this.userCategories.push(val);
        this.persistUserCategories();
      }
      this.selectModalCategory(val);
    },

    // ============================================================
    //  SETTINGS PERSISTENCE
    // ============================================================
    async saveSettings() {
      try {
        const currentLang = document.getElementById("speechLangSelect").value;
        const currentVoice = document.getElementById("speechVoiceSelect").value;
        if (currentLang && currentVoice) {
          this.voiceByLang[currentLang] = currentVoice;
        }
        const settings = {
          id: "app_settings",
          fontSize: document.getElementById("fontSizeRange").value,
          fontFamily: document.getElementById("fontFamilySelect").value,
          speechLang: document.getElementById("speechLangSelect").value,
          speechVoice: document.getElementById("speechVoiceSelect").value,
          speechRate: document.getElementById("speechRateRange").value,
          speechMode: document.getElementById("speechModeSelect").value,
          speechPause: document.getElementById("speechPauseRange").value,
          autoCollect: document.getElementById("autoCollectCheckbox").checked,
          queryEngine: document.getElementById("queryEngineSelect").value,
          userCategories: this.userCategories,
          voiceByLang: this.voiceByLang,
          lastUsedCategory: this.lastUsedCategory,
        };
        await this.dbPut("settings", settings);
        this.scheduleServerSync();
        // Also save per-article language settings
        if (this.currentArticleName) await this.saveArticleLangSettings();
      } catch (e) {
        console.error("Save settings failed:", e);
      }
    },

    async loadSettings() {
      try {
        const data = await this.dbGet("settings", "app_settings");
        if (data) {
          if (data.fontSize) {
            document.getElementById("fontSizeRange").value = data.fontSize;
            document.getElementById("fontSizeVal").textContent = data.fontSize;
            document.getElementById("readerContent").style.fontSize =
              data.fontSize + "px";
          }
          if (data.fontFamily) {
            document.getElementById("fontFamilySelect").value = data.fontFamily;
            document.getElementById("readerContent").style.fontFamily =
              data.fontFamily;
          }
          if (data.speechLang) {
            document.getElementById("speechLangSelect").value = data.speechLang;
          }
          if (data.speechRate) {
            document.getElementById("speechRateRange").value = data.speechRate;
            document.getElementById("speechRateVal").textContent =
              data.speechRate;
          }
          if (data.speechVoice) {
            window._pendingSpeechVoice = data.speechVoice;
          }
          if (data.speechMode) {
            document.getElementById("speechModeSelect").value = data.speechMode;
          }
          if (data.speechPause) {
            document.getElementById("speechPauseRange").value =
              data.speechPause;
            document.getElementById("speechPauseVal").textContent =
              data.speechPause;
          }
          if (data.autoCollect !== undefined) {
            document.getElementById("autoCollectCheckbox").checked =
              data.autoCollect;
          }
          if (data.queryEngine) {
            document.getElementById("queryEngineSelect").value =
              data.queryEngine;
            this.queryEngine = data.queryEngine;
          }
          if (data.userCategories) {
            this.userCategories = data.userCategories;
          }
          if (data.voiceByLang) {
            this.voiceByLang = data.voiceByLang;
          }
          if (data.lastUsedCategory) {
            this.lastUsedCategory = data.lastUsedCategory;
          }
        }
      } catch (e) {
        console.error("Load settings failed:", e);
      }
    },

    async persistUserCategories() {
      try {
        await this.openDB();
        const data = await this.dbGet("settings", "app_settings");
        if (data) {
          await this.dbPut("settings", {
            ...data,
            userCategories: this.userCategories,
          });
          this.scheduleServerSync();
        }
      } catch (e) {
        console.error("Save user categories failed:", e);
      }
    },

    // ============================================================
    //  PERSISTENCE
    // ============================================================
    async persistCollections() {
      this.invalidateCollectionLowerIdx();
      if (this.persistCollectionsTimer)
        clearTimeout(this.persistCollectionsTimer);
      this.persistCollectionsTimer = setTimeout(async () => {
        this.persistCollectionsTimer = null;
        try {
          const db = await this.openDB();
          const tx = db.transaction("collections", "readwrite");
          const store = tx.objectStore("collections");

          // 获取当前数据库中所有已存的 key
          const existingKeys = new Set();
          await new Promise((resolve, reject) => {
            const req = store.getAllKeys();
            req.onsuccess = () => {
              req.result.forEach((k) => existingKeys.add(k));
              resolve();
            };
            req.onerror = (e) => reject(e.target.error);
          });

          // 遍历当前 collections，upsert
          for (const [char, val] of Object.entries(this.collections)) {
            store.put({ char, ...val });
            existingKeys.delete(char); // 标记为仍需要
          }
          // 删除已不在 collections 中的条目
          for (const key of existingKeys) {
            store.delete(key);
          }

          await new Promise((resolve, reject) => {
            tx.oncomplete = resolve;
            tx.onerror = (e) => reject(e.target.error);
          });
          // 收藏（含笔记/拼音/释义/分类）变化：防抖后整份上传
          this.scheduleServerSync();
        } catch (e) {
          console.error("Save collections failed:", e);
        }
      }, 400);
    },

    async loadCollections() {
      try {
        const items = await this.dbGetAll("collections");
        this.collections = {};
        this.invalidateCollectionLowerIdx();
        items.sort((a, b) => (a.order || 0) - (b.order || 0));
        items.forEach((item) => {
          const category = item.category || "未掌握";
          this.collections[item.char] = {
            pinyin: item.pinyin || "",
            translation: item.translation || "",
            note: item.note || "",
            category: category,
            order: item.order || 0,
          };
          if (!item.category) {
            this.dbPut("collections", { ...item, category: category });
          }
        });
      } catch (e) {
        console.error("Load collections failed:", e);
        this.collections = {};
        this.invalidateCollectionLowerIdx();
      }
    },

    // ============================================================
    //  REMOVED NOTES (已删除收藏的笔记缓存)
    // ============================================================
    async loadRemovedNotes() {
      try {
        const items = await this.dbGetAll("removed_notes");
        this.removedNotes = {};
        items.forEach((item) => {
          this.removedNotes[item.char] = item.note || "";
        });
      } catch (e) {
        console.error("Load removed notes failed:", e);
        this.removedNotes = {};
      }
    },

    async persistRemovedNote(char, note) {
      try {
        await this.dbPut("removed_notes", { char, note });
        this.scheduleServerSync();
      } catch (e) {
        console.error("Save removed note failed:", e);
      }
    },

    async removeRemovedNote(char) {
      try {
        const db = await this.openDB();
        const tx = db.transaction("removed_notes", "readwrite");
        tx.objectStore("removed_notes").delete(char);
        tx.oncomplete = () => this.scheduleServerSync();
        tx.onerror = (e) =>
          console.error("Delete removed note failed:", e.target.error);
      } catch (e) {
        console.error("Delete removed note failed:", e);
      }
    },

    // ============================================================
    //  EXPORT / IMPORT (全量备份恢复)
    // ============================================================
    async exportAllData() {
      try {
        const backup = await this.buildBackupData();

        const json = JSON.stringify(backup, null, 2);
        const blob = new Blob([json], { type: "application/json" });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = "PDJ-Reading.json";
        a.click();
        URL.revokeObjectURL(url);
      } catch (e) {
        alert("导出失败：" + e.message);
      }
    },

    async importAllData(file) {
      if (!file) return;
      const reader = new FileReader();
      reader.onload = async (e) => {
        try {
          const data = JSON.parse(e.target.result);
          if (!this.isReadingFile(data)) {
            alert("文件格式不正确，请选择正确的 PDJ-Reading.json 备份文件。");
            return;
          }

          // 用户一、用户二的数据同时导入，各自写入对应的本地库
          await this.replaceLocalWithProfile(data.users.user1, "user1");
          await this.replaceLocalWithProfile(data.users.user2, "user2");
          await this.refreshReadingUI();
          this.scheduleServerSync();

          const countOf = (profile, key) =>
            profile && Array.isArray(profile[key]) ? profile[key].length : 0;
          alert(
            `导入成功！\n- 用户一：文章 ${countOf(
              data.users.user1,
              "articles"
            )} 篇，收藏 ${countOf(
              data.users.user1,
              "collections"
            )} 个，已读记录 ${countOf(
              data.users.user1,
              "paraRead"
            )} 条\n- 用户二：文章 ${countOf(
              data.users.user2,
              "articles"
            )} 篇，收藏 ${countOf(
              data.users.user2,
              "collections"
            )} 个，已读记录 ${countOf(data.users.user2, "paraRead")} 条`
          );
        } catch (err) {
          alert("导入失败：" + err.message);
        }
      };
      reader.readAsText(file, "UTF-8");
      document.getElementById("importAllInput").value = "";
    },

    async clearAllData() {
      if (!confirm("是否要清空当前用户的数据？请提前做好备份。")) return;
      try {
        const db = await this.openDB();
        const storeNames = Array.from(db.objectStoreNames);
        await new Promise((resolve, reject) => {
          const tx = db.transaction(storeNames, "readwrite");
          storeNames.forEach((name) => tx.objectStore(name).clear());
          tx.oncomplete = resolve;
          tx.onerror = (e) => reject(e.target.error);
        });
        db.close();

        // 重置内存状态
        this.collections = {};
        this.invalidateCollectionLowerIdx();
        this.paraReadRecords = {};
        this.rawText = "";
        this.currentArticleName = "";
        this.lastReadStartIndex = -1;
        this.userCategories = [];
        this.lastUsedCategory = "未掌握";
        this.colCategoryFilter = "";
        this.colSearchText = "";

        // 刷新 UI
        this.renderCollections();
        await this.loadSettings();
        this.goHome();
        // 立即回写：当前用户分区为空，另一用户的数据照常从本地库读入文件
        await this.syncToServer();
        alert(
          "当前用户的数据已清空（PDJ-Reading.json 中另一用户的数据保持不变）。"
        );
      } catch (e) {
        alert("清空失败：" + e.message);
      }
    },
  },
};
</script>

<style>
/* 选择器统一加 #readingApp 前缀：组件内大量 DOM 由 innerHTML 动态生成，
     无法使用 scoped 样式，前缀可避免影响应用其它页面 */
#readingApp {
  --primary: #4a90d9;
  --primary-dark: #357abd;
  --bg: #f5f0e8;
  --card-bg: #ffffff;
  --text: #333;
  --border: #ddd;
  --star-color: #ffb300;
  --highlight-bg: #fff9c4;
}
#readingApp,
#readingApp * {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
#readingApp {
  font-family: "Microsoft YaHei", "PingFang SC", "Noto Sans CJK SC", sans-serif;
  background: var(--bg);
  color: var(--text);
  padding: 1em 0;
  min-height: calc(100vh - 4em);
}

/* ===== HEADER ===== */
#readingApp .header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 800;
  background: linear-gradient(135deg, #4a90d9, #7b68ee);
  color: #fff;
  padding: 16px 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}
#readingApp .header h1 {
  font-size: 24px;
  font-weight: 700;
  letter-spacing: 2px;
}
#readingApp .header-actions {
  display: flex;
  gap: 10px;
}

/* Search bar */
#readingApp .search-bar {
  position: fixed;
  top: 60px;
  left: 50%;
  transform: translateX(-50%);
  background: #fff;
  padding: 12px 16px;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
  display: none;
  z-index: 850;
  gap: 8px;
  align-items: center;
}
#readingApp .search-bar.show {
  display: flex;
}
#readingApp .search-bar input {
  border: 1px solid #ddd;
  border-radius: 6px;
  padding: 6px 12px;
  font-size: 14px;
  width: 200px;
}
#readingApp .search-bar input:focus {
  outline: none;
  border-color: #4a90d9;
}
#readingApp .search-bar .search-count {
  font-size: 12px;
  color: #666;
  min-width: 50px;
}
#readingApp .search-bar button {
  background: #4a90d9;
  color: #fff;
  border: none;
  border-radius: 6px;
  padding: 6px 10px;
  cursor: pointer;
  font-size: 14px;
}
#readingApp .search-bar button:hover {
  background: #3a7bc8;
}
#readingApp .search-bar button:disabled {
  background: #ccc;
  cursor: not-allowed;
}
#readingApp .search-highlight {
  background: yellow;
  border-radius: 2px;
}

/* ===== BUTTONS ===== */
#readingApp .btn {
  padding: 8px 18px;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.2s;
  font-family: inherit;
}
#readingApp .btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.15);
}
#readingApp .btn-primary {
  background: #fff;
  color: var(--primary-dark);
  font-weight: 600;
}
#readingApp .btn-secondary {
  background: rgba(255, 255, 255, 0.2);
  color: #fff;
}
#readingApp .btn-secondary:hover {
  background: rgba(255, 255, 255, 0.35);
}
#readingApp .btn-star {
  font-size: 22px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  transition: transform 0.2s;
}
#readingApp .btn-star:hover {
  transform: scale(1.2);
}
#readingApp .btn-star.active {
  animation: starPop 0.4s ease;
}
@keyframes starPop {
  0% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.4);
  }
  100% {
    transform: scale(1);
  }
}

/* ===== TOOLBAR (removed, now in settings panel) ===== */

/* ===== FILE UPLOAD AREA ===== */
#readingApp .upload-area {
  max-width: 600px;
  margin: 10px auto 16px;
  padding: 30px 40px;
  text-align: center;
  background: var(--card-bg);
  border: 3px dashed var(--border);
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.3s;
}
#readingApp .upload-area:hover,
#readingApp .upload-area.dragover {
  border-color: var(--primary);
  background: #edf4fb;
  transform: scale(1.01);
}
#readingApp .upload-area .icon {
  font-size: 48px;
  margin-bottom: 10px;
}
#readingApp .upload-area h2 {
  font-size: 20px;
  color: #555;
  margin-bottom: 8px;
}
#readingApp .upload-area p {
  font-size: 14px;
  color: #999;
}
#readingApp .upload-area input[type="file"] {
  display: none;
}
#readingApp .paste-area {
  max-width: 600px;
  margin: 8px auto;
  background: var(--card-bg);
  border: 2px solid var(--border);
  border-radius: 16px;
  padding: 10px;
  text-align: center;
}
#readingApp .paste-area h3 {
  font-size: 15px;
  color: #555;
  margin-bottom: 10px;
}
#readingApp .paste-area textarea {
  width: 100%;
  height: 120px;
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 10px;
  font-size: 14px;
  resize: vertical;
  box-sizing: border-box;
  font-family: inherit;
  line-height: 1.6;
}
#readingApp .paste-area textarea:focus {
  outline: none;
  border-color: var(--primary);
}
#readingApp .paste-area .paste-btn {
  margin-top: 10px;
  padding: 8px 24px;
  font-size: 14px;
  background: var(--primary);
  color: #fff;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.2s;
}
#readingApp .paste-area .paste-btn:hover {
  background: var(--primary-dark);
}

/* ===== READER ===== */
#readingApp .reader {
  max-width: 900px;
  margin: 0 auto;
  padding: 24px;
  display: none;
}
#readingApp .reader.show {
  display: block;
}
#readingApp .reader-content {
  background: var(--card-bg);
  border-radius: 16px;
  padding: 32px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.06);
  line-height: 2;
  white-space: pre-wrap;
  word-break: normal;
  overflow-wrap: break-word;
  text-align: justify;
  cursor: default;
}
#readingApp .reader-content .para-gap {
  display: block;
  height: 4px;
}
#readingApp .reader-content .para-gap.empty-line {
  height: 2em;
}
#readingApp .reader-content .para-block {
  contain: layout;
}
#readingApp .reader-content .para-block.para-heading-bold {
  font-weight: bold;
}
#readingApp .reader-content .para-block.para-heading-large {
  font-weight: bold;
  font-size: 1.4em;
  margin: 0.5em 0;
}
#readingApp .reader-content.zh-mode .para-block {
  text-indent: 0em;
}
#readingApp .reader-content.zh-mode .para-block.no-indent {
  text-indent: 0;
}
#readingApp .reader-content.zh-mode .para-block:not(.no-indent) .para-speaker {
  margin-left: 3em;
}
#readingApp .reader-content .char {
  cursor: pointer;
  transition:
    background 0.15s,
    color 0.15s,
    border-radius 0.15s;
  display: inline;
  position: relative;
}
#readingApp .reader-content .char:hover {
  background: rgba(74, 144, 217, 0.12);
  border-radius: 2px;
}
#readingApp .reader-content .char.collected {
  font-weight: 900;
  color: #ff0000;
}
#readingApp .reader-content .char.collected.collected-phrase {
  font-weight: normal;
  color: inherit;
  text-decoration: underline 3px wavy #00f;
  text-underline-offset: 10px;
}
#readingApp .reader-content .char.collected.collected-phrase.collected-single {
  font-weight: 900;
  color: #ff0000;
}
#readingApp .reader-content .char.speaking {
  background: rgba(74, 144, 217, 0.18);
  border-radius: 2px;
}

/* Paragraph speaker icon */
#readingApp .para-speaker {
  display: inline-block;
  cursor: pointer;
  opacity: 0.6;
  font-size: 14px;
  vertical-align: middle;
  margin-right: 4px;
  transition: opacity 0.2s;
  line-height: 2;
  user-select: none;
}
#readingApp .para-speaker:hover {
  opacity: 1;
}
#readingApp .para-speaker.active {
  opacity: 1;
  color: var(--primary-dark);
}

/* User switcher buttons */
#readingApp .user-btn.active {
  background: linear-gradient(135deg, #4a90d9, #7b68ee) !important;
  color: #fff !important;
  box-shadow: 0 2px 8px rgba(74, 144, 217, 0.3);
}

/* Paragraph word count and checkbox */
#readingApp .para-word-count {
  font-size: 0.6em;
  vertical-align: super;
  color: #999;
  margin-left: 4px;
  user-select: none;
}
/* Alternate Zh-En mode: click word-count to toggle Chinese translation */
#readingApp .zh-en-tooltip {
  display: none;
  position: absolute;
  bottom: 100%;
  left: 0;
  background: #333;
  color: #fff;
  font-size: 14px;
  line-height: 1.6;
  padding: 8px 14px;
  border-radius: 8px;
  white-space: pre-wrap;
  max-width: 90vw;
  min-width: 120px;
  z-index: 900;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.25);
  word-break: break-all;
  font-family: "Microsoft YaHei", "PingFang SC", "Noto Sans CJK SC", sans-serif;
}
#readingApp .zh-en-tooltip::after {
  content: "";
  position: absolute;
  top: 100%;
  left: 20px;
  border: 6px solid transparent;
  border-top-color: #333;
}
#readingApp .para-word-count.zh-en-toggle {
  cursor: pointer;
  color: var(--primary);
  text-decoration: underline dotted;
}
#readingApp .zh-en-para.active .zh-en-tooltip {
  display: block;
}
#readingApp .zh-en-para {
  position: relative;
  display: inline-block;
  vertical-align: top;
}
#readingApp .para-checkbox {
  -webkit-appearance: none;
  appearance: none;
  display: inline-block;
  width: 16px;
  height: 16px;
  margin-left: 6px;
  vertical-align: middle;
  cursor: pointer;
  border: 2px solid black;
  border-radius: 3px;
  background: #fff;
  box-sizing: border-box;
  transition:
    border-color 0.2s,
    background 0.2s;
}
#readingApp .para-checkbox.para-read-done {
  border-color: lightgrey;
}
#readingApp .para-read-times {
  font-size: 0.6em;
  vertical-align: super;
  color: #66bb6a;
  margin-left: 4px;
  user-select: none;
}
#readingApp .para-read-stats {
  font-size: 13px;
  color: #888;
  margin-top: 6px;
}
#readingApp .para-read-stats strong {
  color: var(--primary-dark);
}

/* Clickable total read words */
#readingApp .total-read-clickable {
  cursor: pointer;
  text-decoration: underline dotted;
  transition: color 0.2s;
}
#readingApp .total-read-clickable:hover {
  color: var(--primary) !important;
}

/* History stats modal */
#readingApp .history-modal-overlay {
  display: none;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.45);
  z-index: 1000;
  justify-content: center;
  align-items: center;
  animation: fadeIn 0.2s;
}
#readingApp .history-modal-overlay.show {
  display: flex;
}

#readingApp .history-modal {
  background: var(--card-bg);
  border-radius: 20px;
  width: 420px;
  max-width: 90vw;
  max-height: 80vh;
  overflow-y: auto;
  overscroll-behavior: contain;
  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.2);
  animation: slideUp 0.3s ease;
}
@keyframes slideUp {
  from {
    transform: translateY(30px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

#readingApp .history-modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 24px;
  border-bottom: 1px solid var(--border);
  position: sticky;
  top: 0;
  background: var(--card-bg);
  border-radius: 20px 20px 0 0;
  z-index: 1;
}
#readingApp .history-modal-header h2 {
  font-size: 18px;
  color: #333;
}
#readingApp .history-modal-close {
  font-size: 22px;
  background: none;
  border: none;
  color: #999;
  cursor: pointer;
  padding: 2px 6px;
  line-height: 1;
  transition: color 0.2s;
}
#readingApp .history-modal-close:hover {
  color: #333;
}

#readingApp .history-modal-body {
  padding: 16px 24px 24px;
}

#readingApp .history-summary {
  display: flex;
  gap: 16px;
  margin-bottom: 16px;
  padding: 12px 16px;
  background: linear-gradient(135deg, #e3f2fd, #e8f5e9);
  border-radius: 12px;
}
#readingApp .history-summary-item {
  flex: 1;
  text-align: center;
}
#readingApp .history-summary-item .num {
  font-size: 24px;
  font-weight: 700;
  color: var(--primary-dark);
}
#readingApp .history-summary-item .label {
  font-size: 12px;
  color: #888;
  margin-top: 2px;
}

#readingApp .history-day-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 0;
  border-bottom: 1px solid #f0f0f0;
}
#readingApp .history-day-item:last-child {
  border-bottom: none;
}

#readingApp .history-day-date {
  font-size: 14px;
  color: #555;
}
#readingApp .history-day-date .weekday {
  font-size: 12px;
  color: #999;
  margin-left: 8px;
}

#readingApp .history-day-words {
  font-size: 16px;
  font-weight: 600;
  color: var(--primary-dark);
}

#readingApp .history-empty {
  text-align: center;
  padding: 40px 20px;
  color: #999;
  font-size: 14px;
}

/* Reading guide */
#readingApp .reading-guide {
  margin-top: 20px;
  padding: 16px;
  background: #f9fafb;
  border-radius: 10px;
  border: 1px solid #eef0f2;
}
#readingApp .reading-guide-title {
  font-size: 14px;
  font-weight: 600;
  color: #555;
  margin-bottom: 12px;
}
#readingApp .reading-guide-section {
  margin-bottom: 12px;
}
#readingApp .reading-guide-section:last-child {
  margin-bottom: 0;
}
#readingApp .reading-guide-grade {
  font-size: 13px;
  font-weight: 600;
  color: #666;
  margin-bottom: 4px;
}
#readingApp .reading-guide-row {
  display: flex;
  align-items: baseline;
  gap: 8px;
  font-size: 12px;
  color: #888;
  padding: 2px 0 2px 16px;
  line-height: 1.8;
}
#readingApp .reading-guide-row .guide-year {
  flex-shrink: 0;
  width: 48px;
  font-weight: 500;
  color: #777;
}
#readingApp .reading-guide-note {
  font-size: 12px;
  color: #999;
  padding: 4px 0 0 16px;
  font-style: italic;
}

/* Word selection highlight */
#readingApp .word-selection {
  background: rgba(255, 193, 7, 0.35) !important;
  border-radius: 3px;
  cursor: pointer;
  transition: background 0.15s;
}
#readingApp .word-selection:hover {
  background: rgba(255, 193, 7, 0.55) !important;
}

/* Hover tooltip for collected chars */
#readingApp .char-tooltip {
  display: none;
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: #fff;
  color: #333;
  padding: 6px 14px;
  border-radius: 8px;
  font-size: 15px;
  white-space: nowrap;
  z-index: 850;
  pointer-events: none;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.18);
  line-height: 1.4;
  border: 1px solid #e0e0e0;
  max-width: 500px;
  overflow: hidden;
  text-overflow: ellipsis;
}
#readingApp .char-tooltip::after {
  content: "";
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  border: 6px solid transparent;
  border-top-color: #fff;
}
#readingApp .reader-content .char.collected:hover .char-tooltip {
  display: block;
}

/* ===== MODAL ===== */
#readingApp .modal-overlay {
  display: none;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.45);
  z-index: 1000;
  justify-content: center;
  align-items: center;
  animation: fadeIn 0.2s;
}
#readingApp .modal-overlay.show {
  display: flex;
}
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

#readingApp .modal {
  background: var(--card-bg);
  border-radius: 20px;
  width: 480px;
  max-width: 95vw;
  max-height: 90vh;
  overflow-y: auto;
  overscroll-behavior: contain;
  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.2);
  animation: slideLeft 0.3s ease;
  position: fixed;
  top: 80px;
  left: 24px;
}
@keyframes slideLeft {
  from {
    transform: translateX(-30px);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

#readingApp .modal-header {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  padding: 16px 24px 12px;
  border-bottom: 1px solid var(--border);
  position: sticky;
  top: 0;
  background: var(--card-bg);
  z-index: 1;
  border-radius: 20px 20px 0 0;
}
#readingApp .modal-header .header-actions {
  width: 100%;
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
}
#readingApp .category-selector {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 0 8px;
  background: rgba(74, 144, 217, 0.1);
  border-radius: 6px;
  cursor: pointer;
  font-size: 13px;
  transition: background 0.2s;
  position: relative;
  height: 28px;
  line-height: 1;
}
#readingApp .category-selector:hover {
  background: rgba(74, 144, 217, 0.2);
}
#readingApp .category-selector.disabled {
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;
}
#readingApp .category-label {
  color: #666;
}
#readingApp .category-value {
  color: var(--primary-dark);
  font-weight: 600;
  min-width: 40px;
}
#readingApp .category-arrow {
  font-size: 11px;
  color: #999;
}
#readingApp .category-dropdown {
  display: none;
  position: absolute;
  top: 100%;
  right: 0;
  margin-top: 4px;
  background: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: 8px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
  padding: 6px 0;
  z-index: 950;
  min-width: 140px;
  max-height: 240px;
  overflow-y: auto;
}
#readingApp .category-dropdown.show {
  display: block;
}
#readingApp .category-option {
  padding: 8px 14px;
  font-size: 14px;
  cursor: pointer;
  color: #333;
  white-space: nowrap;
}
#readingApp .category-option:hover {
  background: #f0f4ff;
}
#readingApp .category-option.active {
  color: var(--primary-dark);
  font-weight: 600;
  background: rgba(74, 144, 217, 0.1);
}
#readingApp .category-custom-input {
  margin: 6px 8px;
  padding: 6px 8px;
  border: 1px solid var(--border);
  border-radius: 4px;
  font-size: 13px;
  width: calc(100% - 16px);
  outline: none;
}
#readingApp .category-custom-input:focus {
  border-color: var(--primary);
}
#readingApp .category-custom-btn {
  margin: 0 8px 6px;
  padding: 6px 12px;
  background: var(--primary);
  color: #fff;
  border: none;
  border-radius: 4px;
  font-size: 13px;
  cursor: pointer;
  width: calc(100% - 16px);
}
#readingApp .category-custom-btn:hover {
  opacity: 0.85;
}
#readingApp .modal-header .char-display {
  font-size: 48px;
  font-weight: 700;
  color: var(--primary-dark);
  line-height: 1;
}
#readingApp .modal-header .star-btn {
  font-size: 28px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 2px 4px;
  transition: transform 0.25s;
  display: flex;
  align-items: center;
  justify-content: center;
  line-height: 1;
  height: 28px;
}
#readingApp .modal-header .star-btn:hover {
  transform: scale(1.25);
}
#readingApp .modal-header .star-btn.active {
  color: var(--star-color);
}

#readingApp .modal-close {
  font-size: 24px;
  background: none;
  border: none;
  color: #999;
  cursor: pointer;
  padding: 2px 4px;
  transition: color 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
  line-height: 1;
  height: 28px;
}
#readingApp .modal-close:hover {
  color: #333;
}

#readingApp .modal-body {
  padding: 16px 24px 24px;
}

#readingApp .modal-section {
  margin-bottom: 16px;
}
#readingApp .modal-section h3 {
  font-size: 14px;
  color: #888;
  margin-bottom: 8px;
  font-weight: 500;
}
#readingApp .modal-section p {
  font-size: 16px;
  line-height: 1.8;
}
#readingApp .modal-section .pinyin {
  font-size: 28px;
  color: var(--primary-dark);
  font-weight: 600;
  letter-spacing: 4px;
}

/* Stroke canvas */
#readingApp .stroke-controls {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-top: 8px;
}
#readingApp .stroke-controls .btn {
  font-size: 13px;
  padding: 6px 14px;
}

#readingApp .modal-section .ai-tips {
  background: linear-gradient(135deg, #e8f5e9, #fff8e1);
  border-left: 4px solid #66bb6a;
  padding: 12px 16px;
  border-radius: 0 8px 8px 0;
  font-size: 15px;
  line-height: 1.8;
  color: #555;
}
#readingApp .modal-section .ai-tips::before {
  content: "💡 ";
}

#readingApp .modal-section textarea {
  width: 100%;
  min-height: 120px;
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 10px 12px;
  font-size: 14px;
  font-family: inherit;
  resize: vertical;
  transition: border-color 0.2s;
}
#readingApp .modal-section textarea:focus {
  outline: none;
  border-color: var(--primary);
}

#readingApp .loading-hint {
  text-align: center;
  padding: 12px;
  color: #999;
  font-size: 14px;
}

/* ===== COLLECTIONS PANEL ===== */
#readingApp .collections-overlay {
  display: none;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.4);
  z-index: 900;
  animation: fadeIn 0.2s;
}
#readingApp .collections-overlay.show {
  display: block;
}

#readingApp .collections-panel {
  position: fixed;
  top: 0;
  right: -420px;
  width: 400px;
  max-width: 90vw;
  height: 100vh;
  background: var(--card-bg);
  box-shadow: -4px 0 20px rgba(0, 0, 0, 0.15);
  z-index: 901;
  transition: right 0.3s ease;
  display: flex;
  flex-direction: column;
}
#readingApp .collections-panel.show {
  right: 0;
}
#readingApp .collections-panel.show.fullscreen {
  width: 100vw;
  max-width: 100vw;
}

#readingApp .collections-header {
  padding: 20px;
  border-bottom: 1px solid var(--border);
  display: flex;
  justify-content: space-between;
  align-items: center;
}
#readingApp .collections-header h2 {
  font-size: 18px;
  margin: 0;
}
#readingApp .col-filter-wrap {
  position: relative;
  display: inline-block;
  margin-left: 8px;
}
#readingApp .col-filter-btn {
  display: inline-flex;
  align-items: center;
  gap: 2px;
  background: none;
  border: none;
  cursor: pointer;
  font-size: 14px;
  color: #888;
  padding: 2px 4px;
  vertical-align: middle;
}
#readingApp .col-filter-btn:hover {
  color: var(--primary-dark);
}
#readingApp .col-filter-btn .filter-arrow {
  font-size: 12px;
  transition: transform 0.2s;
}
#readingApp .col-filter-btn .filter-arrow.open {
  transform: rotate(180deg);
}
#readingApp .col-filter-dropdown {
  display: none;
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: var(--card-bg);
  border: 1px solid var(--border);
  border-radius: 8px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
  padding: 6px 0;
  z-index: 910;
  min-width: 120px;
}
#readingApp .col-filter-dropdown.show {
  display: block;
}
#readingApp .col-filter-option {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 14px;
  font-size: 14px;
  cursor: pointer;
  color: #333;
  white-space: nowrap;
}
#readingApp .col-filter-option:hover {
  background: #f0f4ff;
}
#readingApp .col-filter-option.active {
  color: var(--primary-dark);
  font-weight: 600;
}
#readingApp .col-filter-search {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 6px 10px;
  margin-top: 2px;
  border-top: 1px solid var(--border);
}
#readingApp .col-filter-search input {
  flex: 1;
  min-width: 0;
  border: 1px solid var(--border);
  border-radius: 4px;
  padding: 4px 6px;
  font-size: 13px;
  outline: none;
}
#readingApp .col-filter-search input:focus {
  border-color: var(--primary);
}
#readingApp .col-filter-search button {
  flex-shrink: 0;
  border: none;
  border-radius: 4px;
  padding: 4px 10px;
  font-size: 13px;
  cursor: pointer;
  background: var(--primary);
  color: #fff;
}
#readingApp .col-filter-search button:hover {
  opacity: 0.85;
}
#readingApp .collections-body {
  flex: 1;
  overflow-y: auto;
  overscroll-behavior: contain;
  padding: 12px 16px;
}
#readingApp .collection-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  border-radius: 10px;
  transition: background 0.2s;
  border-bottom: 1px solid #f0f0f0;
}
#readingApp .collection-item:hover {
  background: #f5f5f5;
}
#readingApp .collection-item .col-char {
  font-size: 26px;
  font-weight: 700;
  color: var(--primary-dark);
  text-align: left;
  max-width: 50%;
  overflow-wrap: break-word;
  word-break: break-word;
  hyphens: auto;
  -webkit-hyphens: auto;
}
#readingApp .collection-item .col-info {
  flex: 1;
}
#readingApp .collection-item .col-pinyin {
  font-size: 16px;
  color: blue;
  font-weight: bold;
}
#readingApp .collection-item .col-translation {
  font-size: 14px;
  color: #555;
  margin-top: 4px;
  word-break: break-all;
}
#readingApp .collection-item .col-note {
  font-size: 16px;
  color: red;
  font-weight: bold;
  margin-top: 4px;
  white-space: pre-wrap;
  word-break: break-all;
}
#readingApp .collection-item .col-del {
  background: none;
  border: none;
  font-size: 18px;
  color: #ccc;
  cursor: pointer;
  padding: 4px;
  transition: color 0.2s;
}
#readingApp .collection-item .col-del:hover {
  color: #e53935;
}

/* Category display in collection items */
#readingApp .col-category {
  padding: 4px 8px;
  background: rgba(74, 144, 217, 0.1);
  border-radius: 6px;
  font-size: 13px;
  color: var(--primary-dark);
  font-weight: 500;
  margin-right: 8px;
  flex-shrink: 0;
}

#readingApp .collections-footer {
  padding: 16px 20px;
  border-top: 1px solid var(--border);
  display: flex;
  gap: 10px;
}

#readingApp .empty-hint {
  text-align: center;
  padding: 40px 20px;
  color: #bbb;
  font-size: 15px;
}

/* ===== SETTINGS PANEL ===== */
#readingApp .settings-overlay {
  display: none;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.4);
  z-index: 900;
  animation: fadeIn 0.2s;
}
#readingApp .settings-overlay.show {
  display: block;
}
#readingApp .settings-panel {
  position: fixed;
  top: 0;
  right: -420px;
  width: 340px;
  max-width: 90vw;
  height: 100vh;
  background: var(--card-bg);
  box-shadow: -4px 0 20px rgba(0, 0, 0, 0.15);
  z-index: 901;
  transition: right 0.3s ease;
  display: flex;
  flex-direction: column;
}
#readingApp .settings-panel.show {
  right: 0;
}

/* ===== SCROLLBAR ===== */
#readingApp ::-webkit-scrollbar {
  width: 6px;
}
#readingApp ::-webkit-scrollbar-thumb {
  background: #ccc;
  border-radius: 3px;
}
#readingApp ::-webkit-scrollbar-thumb:hover {
  background: #aaa;
}

/* ===== ARTICLE LIST ===== */
#readingApp .article-list {
  max-width: 600px;
  margin: 0 auto 40px;
  padding: 0 24px;
}
#readingApp .article-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 16px;
  background: var(--card-bg);
  border-radius: 12px;
  margin-bottom: 8px;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.06);
  transition: box-shadow 0.2s;
  cursor: pointer;
}
#readingApp .article-item:hover {
  box-shadow: 0 3px 12px rgba(0, 0, 0, 0.1);
}
#readingApp .article-item .art-icon {
  font-size: 24px;
  flex-shrink: 0;
}
#readingApp .article-item .art-info {
  flex: 1;
  min-width: 0;
}
#readingApp .article-item .art-name {
  font-size: 15px;
  color: #333;
  font-weight: 500;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
#readingApp .article-item .art-meta {
  font-size: 12px;
  color: #aaa;
  margin-top: 4px;
}
#readingApp .article-item .art-del {
  background: none;
  border: none;
  font-size: 18px;
  color: #ccc;
  cursor: pointer;
  padding: 4px 8px;
  border-radius: 6px;
  transition: all 0.2s;
  flex-shrink: 0;
}
#readingApp .article-item .art-del:hover {
  color: #e53935;
  background: #ffebee;
}

/* ===== TOAST ===== */
#readingApp .toast {
  position: fixed;
  bottom: 80px;
  left: 50%;
  transform: translateX(-50%) translateY(20px);
  background: rgba(0, 0, 0, 0.75);
  color: #fff;
  padding: 10px 20px;
  border-radius: 8px;
  font-size: 14px;
  opacity: 0;
  pointer-events: none;
  transition:
    opacity 0.3s,
    transform 0.3s;
  z-index: 10000;
  white-space: nowrap;
}
#readingApp .toast.show {
  opacity: 1;
  transform: translateX(-50%) translateY(0);
}

/* ===== DESKTOP LAYOUT (3-column) ===== */
@media (min-width: 769px) {
  #readingApp .reader {
    max-width: 60%;
    width: 60%;
  }

  /* Char modal (query) - left 20% */
  #readingApp .modal-overlay {
    left: 0;
    right: auto;
    top: 84px;
    bottom: 0;
    width: 20%;
    justify-content: flex-start;
    align-items: flex-start;
  }
  #readingApp .modal-overlay.show {
    display: flex;
  }
  #readingApp .modal {
    position: relative;
    top: 0;
    left: 0;
    width: 100%;
    max-width: 100%;
    height: 100%;
    max-height: 100%;
    border-radius: 0;
    animation: slideLeft 0.3s ease;
  }

  /* Settings panel - right 20% */
  #readingApp .settings-overlay {
    left: auto;
    right: 0;
    top: 84px;
    bottom: 0;
    width: 20%;
  }
  #readingApp .settings-panel {
    top: 84px;
    right: -20vw;
    width: 20%;
    max-width: 20%;
    height: calc(100vh - 84px);
  }
  #readingApp .settings-panel.show {
    right: 0;
  }

  /* Collections panel - right 20% */
  #readingApp .collections-overlay {
    left: auto;
    right: 0;
    top: 84px;
    bottom: 0;
    width: 20%;
  }
  #readingApp .collections-panel {
    top: 84px;
    right: -20vw;
    width: 20%;
    max-width: 20%;
    height: calc(100vh - 84px);
  }
  #readingApp .collections-panel.show {
    right: 0;
  }

  /* History modal - center overlay on the 60% area */
  #readingApp .history-modal-overlay {
    left: 20%;
    right: 20%;
    top: 84px;
    bottom: 0;
    width: 60%;
  }
}

/* ===== MOBILE ADAPTATION ===== */
@media (max-width: 768px) {
  #readingApp .header {
    padding: 10px 12px;
    flex-wrap: wrap;
    gap: 6px;
  }
  #readingApp .header h1 {
    font-size: 18px;
    letter-spacing: 1px;
  }
  #readingApp .header-actions {
    gap: 6px;
  }
  #readingApp .btn {
    padding: 8px 12px;
    font-size: 13px;
    min-height: 40px;
  }

  #readingApp .upload-area {
    margin: 8px auto;
    padding: 40px 20px;
    border-radius: 14px;
  }
  #readingApp .upload-area .icon {
    font-size: 36px;
  }
  #readingApp .upload-area h2 {
    font-size: 17px;
  }
  #readingApp .paste-area {
    margin: 12px auto;
    padding: 14px;
  }
  #readingApp .paste-area textarea {
    height: 90px;
    font-size: 13px;
  }
  #readingApp .paste-area .paste-btn {
    padding: 7px 18px;
    font-size: 13px;
  }

  #readingApp .reader {
    padding: 12px;
  }
  #readingApp .reader-content {
    padding: 16px;
    border-radius: 12px;
    line-height: 1.8;
  }
  #readingApp .reader-content .char {
    font-size: inherit;
  }

  #readingApp .modal {
    width: calc(100vw - 24px);
    max-height: 85vh;
    border-radius: 14px;
  }
  #readingApp .modal-header .char-display {
    font-size: 36px;
  }
  #readingApp .modal-body {
    padding: 12px 16px 16px;
  }
  #readingApp .modal-section textarea {
    min-height: 60px;
  }

  #readingApp .collections-panel,
  #readingApp .settings-panel {
    width: 100vw;
    max-width: 100vw;
    right: -110vw;
  }
  #readingApp .collections-panel.show,
  #readingApp .settings-panel.show {
    right: 0;
  }

  #readingApp .collection-item {
    padding: 10px;
    gap: 8px;
  }
  #readingApp .collection-item .col-char {
    font-size: 26px;
  }
  #readingApp .user-btn {
    padding: 6px 14px !important;
    font-size: 14px !important;
  }
}
</style>
