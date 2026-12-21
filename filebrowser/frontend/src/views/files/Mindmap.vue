<template>
  <div id="mindmapApp" class="mm-app" :class="{ 'mm-embedded': embedded }">
    <div v-if="dtCurrentPage !== 'mindmap'" class="mm-header">
      <div class="mm-header-left">
        <button class="mm-btn" @click="logout" title="返回登录页">✕</button>
        <h1>PDJ富文本思维导图</h1>
      </div>
    </div>

    <div class="mm-body">
      <div
        class="dt-mindmap-root"
        style="width: 100%; height: 100%"
        :class="'dt-theme-' + dtSettings.theme"
      >
        <!-- 列表页面 -->
        <div v-if="dtCurrentPage === 'home'" class="dt-home-wrapper">
          <!-- 顶部背景装饰 -->
          <div class="dt-home-bg-decor">
            <div class="dt-home-bg-circle dt-home-bg-circle-1"></div>
            <div class="dt-home-bg-circle dt-home-bg-circle-2"></div>
            <div class="dt-home-bg-circle dt-home-bg-circle-3"></div>
          </div>
          <div class="dt-home-container">
            <!-- 品牌头部 -->
            <div class="dt-home-brand">
              <div class="dt-home-brand-icon">
                <svg
                  viewBox="0 0 48 48"
                  fill="none"
                  xmlns="http://www.w3.org/2000/svg"
                >
                  <rect
                    width="48"
                    height="48"
                    rx="12"
                    fill="url(#brand-grad)"
                  />
                  <circle
                    cx="24"
                    cy="18"
                    r="5"
                    stroke="#fff"
                    stroke-width="2"
                    fill="none"
                  />
                  <circle
                    cx="14"
                    cy="32"
                    r="4"
                    stroke="#fff"
                    stroke-width="2"
                    fill="none"
                  />
                  <circle
                    cx="34"
                    cy="32"
                    r="4"
                    stroke="#fff"
                    stroke-width="2"
                    fill="none"
                  />
                  <line
                    x1="24"
                    y1="23"
                    x2="14"
                    y2="28"
                    stroke="#fff"
                    stroke-width="2"
                    stroke-linecap="round"
                  />
                  <line
                    x1="24"
                    y1="23"
                    x2="34"
                    y2="28"
                    stroke="#fff"
                    stroke-width="2"
                    stroke-linecap="round"
                  />
                  <defs>
                    <linearGradient
                      id="brand-grad"
                      x1="0"
                      y1="0"
                      x2="48"
                      y2="48"
                    >
                      <stop offset="0%" stop-color="#4facfe" />
                      <stop offset="100%" stop-color="#00f2fe" />
                    </linearGradient>
                  </defs>
                </svg>
              </div>
              <div class="dt-home-brand-text">
                <h1>PDJ 富文本思维导图</h1>
                <p class="dt-home-brand-subtitle">
                  <span v-if="embedded"
                    >本思维导图将保存到错题本中，与登陆页面 思维导图
                    数据不通用</span
                  >
                  <span v-else>高效整理思路，激发创造力</span>
                </p>
              </div>
            </div>

            <!-- 操作栏 -->
            <div class="dt-home-actions">
              <button @click="dtCreateNewMindMap" class="dt-home-btn-create">
                <svg
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <line x1="12" y1="5" x2="12" y2="19" />
                  <line x1="5" y1="12" x2="19" y2="12" />
                </svg>
                新建思维导图
              </button>
              <div class="dt-home-actions-secondary">
                <button @click="dtOpenImport" class="dt-home-btn-outline">
                  <svg
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
                    <polyline points="7 10 12 15 17 10" />
                    <line x1="12" y1="15" x2="12" y2="3" />
                  </svg>
                  导入
                </button>
                <button @click="dtOpenExport" class="dt-home-btn-outline">
                  <svg
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="2"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
                    <polyline points="17 8 12 3 7 8" />
                    <line x1="12" y1="3" x2="12" y2="15" />
                  </svg>

                  导出
                </button>
              </div>
            </div>

            <!-- 列表区域 -->
            <div class="dt-home-list-header" v-if="dtMindMaps.length > 0">
              <h2>我的导图</h2>
              <span class="dt-home-list-count"
                >{{ dtMindMaps.length }} 个导图</span
              >
            </div>
            <div class="dt-mind-map-list" v-if="dtMindMaps.length > 0">
              <div
                v-for="(mindMap, index) in dtMindMaps"
                :key="mindMap.id"
                class="dt-mind-map-item"
                :class="{
                  'dt-mind-map-item-highlight': dtLastOpenedIndex === index,
                }"
                @click="dtOpenMindMap(index)"
              >
                <div class="dt-mind-map-item-icon">
                  <svg
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="1.5"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                  >
                    <circle cx="12" cy="12" r="3" />
                    <circle cx="5" cy="6" r="2" />
                    <circle cx="19" cy="6" r="2" />
                    <circle cx="5" cy="18" r="2" />
                    <line x1="12" y1="9" x2="7" y2="7.5" />
                    <line x1="12" y1="9" x2="17" y2="7.5" />
                    <line x1="12" y1="15" x2="7" y2="16.5" />
                  </svg>
                </div>
                <div class="dt-mind-map-info">
                  <h3>{{ mindMap.name }}</h3>
                  <div class="dt-mind-map-meta">
                    <span class="dt-meta-item">
                      <svg
                        viewBox="0 0 16 16"
                        fill="currentColor"
                        width="12"
                        height="12"
                      >
                        <circle cx="8" cy="8" r="2.5" />
                        <path
                          d="M8 1a7 7 0 100 14A7 7 0 008 1zm0 1a6 6 0 110 12A6 6 0 018 2z"
                          opacity=".4"
                        />
                      </svg>
                      {{ mindMap.nodes.length }} 个节点
                    </span>
                    <span class="dt-meta-divider"></span>
                    <span class="dt-meta-item">
                      <svg
                        viewBox="0 0 16 16"
                        fill="currentColor"
                        width="12"
                        height="12"
                      >
                        <rect
                          x="3"
                          y="2"
                          width="10"
                          height="12"
                          rx="1.5"
                          fill="none"
                          stroke="currentColor"
                          stroke-width="1.2"
                        />
                        <line
                          x1="6"
                          y1="5.5"
                          x2="10"
                          y2="5.5"
                          stroke="currentColor"
                          stroke-width="1.2"
                          stroke-linecap="round"
                        />
                        <line
                          x1="6"
                          y1="8"
                          x2="10"
                          y2="8"
                          stroke="currentColor"
                          stroke-width="1.2"
                          stroke-linecap="round"
                        />
                        <line
                          x1="6"
                          y1="10.5"
                          x2="9"
                          y2="10.5"
                          stroke="currentColor"
                          stroke-width="1.2"
                          stroke-linecap="round"
                        />
                      </svg>
                      {{ dtFormatDate(mindMap.createdAt) }}
                    </span>
                  </div>
                </div>
                <div class="dt-mind-map-item-actions">
                  <button
                    @click.stop="dtDeleteMindMap(index)"
                    class="dt-home-item-btn dt-home-item-btn-delete"
                    title="删除"
                  >
                    <svg
                      viewBox="0 0 24 24"
                      fill="none"
                      stroke="currentColor"
                      stroke-width="2"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    >
                      <polyline points="3 6 5 6 21 6" />
                      <path d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6" />
                      <path d="M10 11v6" />
                      <path d="M14 11v6" />
                      <path d="M9 6V4a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2" />
                    </svg>
                  </button>
                </div>
              </div>
            </div>

            <!-- 空状态 -->
            <div v-if="dtMindMaps.length === 0" class="dt-home-empty">
              <div class="dt-home-empty-icon">
                <svg
                  viewBox="0 0 120 120"
                  fill="none"
                  xmlns="http://www.w3.org/2000/svg"
                >
                  <circle
                    cx="60"
                    cy="60"
                    r="50"
                    stroke="#d0e8ff"
                    stroke-width="2"
                    stroke-dasharray="6 4"
                  />
                  <circle
                    cx="60"
                    cy="42"
                    r="10"
                    stroke="#90caf9"
                    stroke-width="2"
                    fill="#e3f2fd"
                  />
                  <circle
                    cx="40"
                    cy="72"
                    r="7"
                    stroke="#90caf9"
                    stroke-width="2"
                    fill="#e3f2fd"
                  />
                  <circle
                    cx="80"
                    cy="72"
                    r="7"
                    stroke="#90caf9"
                    stroke-width="2"
                    fill="#e3f2fd"
                  />
                  <line
                    x1="60"
                    y1="52"
                    x2="40"
                    y2="65"
                    stroke="#90caf9"
                    stroke-width="2"
                    stroke-linecap="round"
                  />
                  <line
                    x1="60"
                    y1="52"
                    x2="80"
                    y2="65"
                    stroke="#90caf9"
                    stroke-width="2"
                    stroke-linecap="round"
                  />
                  <line
                    x1="44"
                    y1="72"
                    x2="40"
                    y2="82"
                    stroke="#bbdefb"
                    stroke-width="1.5"
                    stroke-linecap="round"
                    stroke-dasharray="3 2"
                  />
                  <line
                    x1="76"
                    y1="72"
                    x2="80"
                    y2="82"
                    stroke="#bbdefb"
                    stroke-width="1.5"
                    stroke-linecap="round"
                    stroke-dasharray="3 2"
                  />
                </svg>
              </div>
              <h3>暂无思维导图</h3>
              <p>点击上方「新建思维导图」按钮开始创建你的第一个导图</p>
            </div>
          </div>

          <!-- 底部版权 -->
          <div class="dt-home-footer">
            PDJ Mind Map &copy; {{ new Date().getFullYear() }}
          </div>
        </div>

        <!-- 思维导图编辑页面 -->
        <div v-else class="dt-mind-map-wrapper">
          <div
            class="dt-toolbar"
            style="touch-action: manipulation"
            @dblclick.stop
          >
            <button @click="dtGoBackHome" class="dt-btn" title="返回列表">
              <svg viewBox="0 0 1024 1024" style="width: 32; height: 32">
                <path
                  d="M811.584 424.128a300.608 300.608 0 0 0-213.952-88.64H262.4L375.808 222.08a40.064 40.064 0 0 0-56.64-56.576l-183.68 183.808a40.064 40.064 0 0 0 0 56.576l178.56 178.56a39.808 39.808 0 0 0 56.576 0 40.064 40.064 0 0 0 0-56.64L258.176 415.488h339.456c59.52 0 115.392 23.232 157.376 65.216a221.12 221.12 0 0 1 65.216 157.44v192a40 40 0 1 0 80 0v-192a300.16 300.16 0 0 0-88.64-214.016z"
                  fill="#1296DB"
                />
              </svg>
            </button>
            <div class="dt-btn-group">
              <button
                @click="dtAddSiblingNode"
                class="dt-btn dt-btn-small"
                :disabled="!dtSelectedNode || dtIsFullscreen"
                title="添加同级节点"
              >
                <svg viewBox="0 0 1024 1024" style="width: 32; height: 32">
                  <path
                    d="M672 432c-120.3 0-219.9 88.5-237.3 204H320c-15.5 0-28-12.5-28-28V244h291c14.2 35.2 48.7 60 89 60 53 0 96-43 96-96s-43-96-96-96c-40.3 0-74.8 24.8-89 60H112v72h108v364c0 55.2 44.8 100 100 100h114.7c17.4 115.5 117 204 237.3 204 132.5 0 240-107.5 240-240S804.5 432 672 432z m128 266c0 4.4-3.6 8-8 8h-86v86c0 4.4-3.6 8-8 8h-52c-4.4 0-8-3.6-8-8v-86h-86c-4.4 0-8-3.6-8-8v-52c0-4.4 3.6-8 8-8h86v-86c0-4.4 3.6-8 8-8h52c4.4 0 8 3.6 8 8v86h86c4.4 0 8 3.6 8 8v52z"
                    fill="#1296DB"
                  />
                </svg>
              </button>
              <button
                @click="dtAddChildNode"
                class="dt-btn dt-btn-small"
                :disabled="!dtSelectedNode || dtIsFullscreen"
                title="添加下级节点"
              >
                <svg viewBox="0 0 1024 1024" style="width: 32; height: 32">
                  <path
                    d="M688 240c-138 0-252 102.8-269.6 236H249c-14.2-35.2-48.7-60-89-60-53 0-96 43-96 96s43 96 96 96c40.3 0 74.8-24.8 89-60h169.3C436 681.2 550 784 688 784c150.2 0 272-121.8 272-272S838.2 240 688 240z m128 298c0 4.4-3.6 8-8 8h-86v86c0 4.4-3.6 8-8 8h-52c-4.4 0-8-3.6-8-8v-86h-86c-4.4 0-8-3.6-8-8v-52c0-4.4 3.6-8 8-8h86v-86c0-4.4 3.6-8 8-8h52c4.4 0 8 3.6 8 8v86h86c4.4 0 8 3.6 8 8v52z"
                    fill="#1296DB"
                  />
                </svg>
              </button>
            </div>
            <div class="dt-btn-group">
              <button
                @click="dtExpandAll"
                class="dt-btn dt-btn-small"
                :disabled="dtIsAllExpanded"
                title="全部展开"
              >
                <svg viewBox="0 0 1024 1024" style="width: 32; height: 32">
                  <path
                    d="M256 512l-170.666667 128V384zM938.666667 938.666667H85.333333v-85.333334h853.333334zM938.666667 426.666667H341.333333V341.333333h597.333334zM938.666667 682.666667H341.333333v-85.333334h597.333334zM938.666667 170.666667H85.333333V85.333333h853.333334z"
                    fill="#1296DB"
                  />
                </svg>
              </button>
              <button
                @click="dtCollapseAll"
                class="dt-btn dt-btn-small"
                :disabled="dtIsAllCollapsed"
                title="全部收起"
              >
                <svg viewBox="0 0 1024 1024" style="width: 32; height: 32">
                  <path
                    d="M96 186.24h832a32 32 0 0 0 0-64H96a32 32 0 0 0 0 64zM96 424.64h250.24a32 32 0 0 0 0-64H96a32 32 0 0 0 0 64zM96 663.36h250.24a32 32 0 0 0 0-64H96a32 32 0 0 0 0 64zM928 837.76H96a32 32 0 0 0 0 64h832a32 32 0 0 0 0-64zM928 486.08H579.52l104.64-113.6a32 32 0 0 0-47.36-43.52l-147.2 160a32 32 0 0 0 0 43.2l150.4 162.88a32 32 0 0 0 45.12 1.6 32 32 0 0 0 1.92-45.12l-93.76-101.44H928a32 32 0 0 0 0-64z"
                    fill="#1296DB"
                  />
                </svg>
              </button>
            </div>
            <div class="dt-btn-group">
              <button
                v-if="!dtNoteNode"
                :disabled="dtIsFullscreen"
                @click="dtAddNote"
                class="dt-btn dt-btn-small"
                title="添加笔记"
              >
                <svg
                  viewBox="0 0 1024 1024"
                  style="width: 32; height: 32; vertical-align: middle"
                >
                  <path
                    d="M553.877457 906.654335v-141.021965L1053.891329 254.520231l88.19422 90.117919s27.819653 26.339884 54.455491 0 0-55.639306 0-55.639306l-115.421965-117.937572s-28.707514-26.191908-54.455491 0-534.048555 545.886705-534.048555 545.886705-15.685549 13.465896-15.685549 40.397688v188.67052s1.183815 33.442775 34.478612 39.36185h196.217342s17.313295-1.479769 33.590751-18.05318l614.843931-630.085549s96.776879-108.910983 5.623121-229.364161c0 0-91.449711-123.116763-238.094798-31.815029 0 0-30.927168 21.604624-31.223121 45.428901-0.295954 23.824277 21.308671 42.913295 44.09711 38.917919 0 0 11.83815-2.36763 21.456647-11.098265 0 0 54.603468-58.154913 126.224278-9.322544 0 0 43.061272 31.223121 38.769942 83.606937 0 0 5.475145 38.473988-51.495954 90.561849L691.791908 906.654335h-137.914451z"
                    fill="#1296DB"
                  />
                </svg>
              </button>
              <button
                v-else
                :disabled="dtIsFullscreen"
                @click="dtDeleteNote"
                class="dt-btn dt-btn-small"
                title="删除笔记"
              >
                ✕
              </button>
            </div>
            <div class="dt-btn-group">
              <button
                @click="dtAddComment"
                class="dt-btn dt-btn-small"
                :disabled="
                  !(
                    dtIsRealNodeSelected &&
                    dtSelectedNode.description.replace(/<[^>]*>/g, '').trim()
                      .length == 0 &&
                    !/(img|video|audio)/i.test(dtSelectedNode.description || '')
                  ) || dtIsFullscreen
                "
                title="添加注释"
              >
                <svg
                  viewBox="0 0 1024 1024"
                  style="width: 32; height: 32; vertical-align: middle"
                >
                  <path
                    d="M832 64 192 64C121.6 64 64 121.6 64 192l0 512c0 70.4 57.6 128 128 128l128 0 132.096 120.448C459.072 957.632 466.88 960 474.432 960 493.824 960 512 944.704 512 922.496L512 832l320 0c70.4 0 128-57.6 128-128L960 192C960 121.6 902.4 64 832 64zM896 704c0 35.328-28.672 64-64 64L512 768c-16.96 0-33.28 6.72-45.248 18.752S448 815.04 448 832l0 30.08-84.864-77.376C351.296 773.952 335.936 768 320 768L192 768c-35.328 0-64-28.672-64-64L128 192c0-35.328 28.672-64 64-64l640 0c35.328 0 64 28.672 64 64L896 704zM736 320l-448 0C270.336 320 256 334.336 256 352S270.336 384 288 384l448 0C753.664 384 768 369.664 768 352S753.664 320 736 320zM736 512l-448 0C270.336 512 256 526.336 256 544S270.336 576 288 576l448 0C753.664 576 768 561.664 768 544S753.664 512 736 512z"
                    fill="#1296DB"
                  />
                </svg>
              </button>
              <button
                @click="dtAddAttachmentBtn"
                class="dt-btn dt-btn-small"
                :disabled="
                  !dtIsRealNodeSelected ||
                  (dtSelectedNode.attachments &&
                    dtSelectedNode.attachments.length > 0) ||
                  dtIsFullscreen
                "
                title="添加附件"
              >
                <svg
                  viewBox="0 0 1024 1024"
                  style="width: 32; height: 32; vertical-align: middle"
                >
                  <path
                    d="M887.1 469.9L535 117.8c-14.1-14.1-36.9-14.1-50.9 0-14.1 14.1-14.1 36.9 0 50.9l352.1 352.1c71.3 71.3 67.3 191.2-8.9 267.4-37.2 37.2-85.7 58.4-136.5 59.8-50.1 1.4-96.6-16.7-130.8-50.9L168.5 405.7c-20.5-20.5-31.3-48.3-30.5-78.4 0.9-30.8 13.8-60.3 36.4-82.9 22.6-22.6 52-35.5 82.9-36.4 30.1-0.8 57.9 10 78.4 30.4l391.2 391.2c14.4 14.4 13.1 39.1-3 55.2-16 16-40.8 17.4-55.2 3-0.1-0.1-0.2-0.1-0.2-0.2L316.9 336c-14.1-14.1-36.9-14.1-50.9 0-14.1 14.1-14.1 36.9 0 50.9l351.9 351.9 0.5 0.5c42.5 42 112.6 40.5 156.5-3.4 44-44 45.4-114.3 3.2-156.8L386.9 187.8l-0.2-0.2c-70.9-70.9-188.9-68.2-263.1 5.9-35.7 35.7-56.1 82.5-57.5 131.8-1.4 50.1 16.9 96.7 51.5 131.3L509 848c46.7 46.7 109 72.1 176.3 72.1 2.5 0 5 0 7.5-0.1 69.4-1.9 135.2-30.7 185.4-80.9 50.2-50.2 79-116.1 80.9-185.4 2-70.1-23.6-135.4-72-183.8z"
                    fill="#1296DB"
                  />
                </svg>
              </button>
              <button
                @click="dtOpenTagEditor"
                class="dt-btn dt-btn-small"
                :disabled="!dtIsRealNodeSelected || dtIsFullscreen"
                title="标签"
              >
                <svg
                  viewBox="0 0 1024 1024"
                  style="width: 32; height: 32; vertical-align: middle"
                >
                  <path
                    d="M243 128.4c-63.4 0-114.6 51.4-114.6 114.6 0 63.4 51.4 114.6 114.6 114.6 63.4 0 114.6-51.4 114.6-114.6 0.2-63.4-51.2-114.6-114.6-114.6z m0 188.6c-40.8 0-74-33.2-74-74s33.2-74 74-74 74 33.2 74 74-33 74-74 74z"
                    p-id="38363"
                  ></path>
                  <path
                    d="M489 59.6c-20.8-23-50-35.4-81.4-35.4L193 22C147.2 22 103.4 38.6 72 72 38.6 103.4 22 147.2 22 193l2 214.8c2 29.2 12.6 58.4 35.4 81.4L572.4 1002 1002 572.4 489 59.6z m81.4 884L86.6 459.8c-14.6-14.6-23-33.4-23-54.2l-2-212.6c0-33.4 14.6-66.8 37.6-91.8 25-25 58.4-39.6 93.8-39.6l212.6 2c20.8 0 39.6 8.4 54.2 23l483.8 483.8-373.2 373.2z"
                    fill="#1296DB"
                  />
                </svg>
              </button>
              <audio-clips
                ref="dtRecorder"
                class="dt-toolbar-recorder"
                :class="{ 'is-disabled': !dtRecordTarget }"
                :target="dtRecordTarget"
                field="audios"
                :label="dtAudioTargetKind === 'note' ? '笔记' : '节点'"
                :missing-target-hint="'请先选中要录音的节点，或点击笔记标题栏以录音到笔记。'"
                name-prefix=""
                mic-only
                hide-caption
                @change="dtSaveCurrentMindMap"
                @recording-change="dtRecordingHint = $event"
              />
              <button
                v-if="
                  dtSelectedNode &&
                  dtSelectedNode.id &&
                  dtSelectedNode.id.startsWith('summary_')
                "
                @click="dtDeleteSummary"
                class="dt-btn dt-btn-small"
                :disabled="dtIsFullscreen"
                title="删除概要"
              >
                <svg
                  viewBox="0 0 1024 1024"
                  style="width: 32; height: 32; vertical-align: middle"
                >
                  <path
                    d="M814.29 136.567H207.664c-55.752 0-101.274 13.3-101.274 56.776v26.086h808.663v-26.086c0.511-42.965-45.011-56.776-100.763-56.776"
                    p-id="3579"
                  ></path>
                  <path
                    d="M723.245 191.808l-19.948-140.66c-3.58-27.62-29.667-50.125-57.287-50.125H376.456c-28.132 0-53.707 22.505-57.799 50.126l-19.948 141.17c-3.58 27.621 15.856 22.506 43.477 22.506h337.07c28.133-0.511 47.57 4.604 43.989-23.017z m-360.6-28.643L377.99 51.66h265.463l15.344 111.505H362.645zM831.17 282.342H190.785c-36.827 0-64.959 30.177-61.378 67.005l55.24 607.648c3.58 36.827 36.316 67.005 73.655 67.005h505.35c36.828 0 70.074-30.178 73.655-67.005l55.24-607.137c3.58-36.827-24.04-67.516-61.378-67.516zM376.456 953.415H245.514l-43.476-592.816h174.418v592.816z m221.474 0H423.512V360.599H597.93v592.816z m177.487 0H646.01V360.599h172.883l-43.476 592.816z"
                    fill="#1296DB"
                  />
                </svg>
              </button>
              <button
                v-else
                @click="dtToggleSummary"
                class="dt-btn dt-btn-small"
                :disabled="
                  !dtIsRealNodeSelected ||
                  dtSelectedNode?.level === 1 ||
                  dtIsFullscreen
                "
                title="添加概要"
              >
                <svg
                  fill="#1296DB"
                  viewBox="0 0 1024 1024"
                  style="width: 32px; height: 32px; vertical-align: middle"
                >
                  <path
                    d="M742.4 189.44h-665.6c-20.48 0-35.84-15.36-35.84-35.84s15.36-35.84 35.84-35.84h665.6c20.48 0 35.84 15.36 35.84 35.84s-15.36 35.84-35.84 35.84zM742.4 547.84h-665.6c-20.48 0-35.84-15.36-35.84-35.84s15.36-35.84 35.84-35.84h665.6c20.48 0 35.84 15.36 35.84 35.84s-15.36 35.84-35.84 35.84zM742.4 906.24h-665.6c-20.48 0-35.84-15.36-35.84-35.84s15.36-35.84 35.84-35.84h665.6c20.48 0 35.84 15.36 35.84 35.84s-15.36 35.84-35.84 35.84zM1018.88 547.84c-81.92 0-143.36-66.56-143.36-143.36v-256c0-30.72-25.6-61.44-61.44-61.44-20.48 0-35.84-15.36-35.84-35.84s15.36-35.84 35.84-35.84c71.68 0 128 56.32 128 128v256c0 40.96 35.84 76.8 76.8 76.8 20.48 0 35.84 15.36 35.84 35.84s-15.36 35.84-35.84 35.84z"
                  />
                  <path
                    d="M814.08 1008.64c-20.48 0-35.84-15.36-35.84-35.84s15.36-35.84 35.84-35.84c30.72 0 61.44-25.6 61.44-61.44v-256c0-81.92 66.56-143.36 143.36-143.36 20.48 0 35.84 15.36 35.84 35.84s-15.36 35.84-35.84 35.84c-40.96 0-76.8 35.84-76.8 76.8v256c5.12 71.68-56.32 128-128 128z"
                  />
                </svg>
              </button>
              <button
                @click="dtToggleFavorite"
                class="dt-btn dt-btn-small"
                :disabled="!dtIsRealNodeSelected"
                :title="
                  dtSelectedNode && dtSelectedNode.isFavorite
                    ? '取消收藏'
                    : '收藏'
                "
              >
                {{ dtSelectedNode && dtSelectedNode.isFavorite ? "★" : "☆" }}
              </button>
            </div>
            <div class="dt-btn-group">
              <button
                @click="dtStartQuiz"
                class="dt-btn dt-btn-small"
                title="开始测验"
              >
                <svg
                  viewBox="0 0 1024 1024"
                  style="width: 32; height: 32; vertical-align: middle"
                >
                  <path
                    d="M337.997521 222.743505 816.959069 222.743505 816.959069 281.243695 337.997521 281.243695 337.997521 222.743505 337.997521 222.743505ZM337.997521 452.396916 816.959069 452.396916 816.959069 510.897105 337.997521 510.897105 337.997521 452.396916 337.997521 452.396916ZM337.731468 682.048698 570.78663 682.048698 570.78663 740.54912 337.731468 740.54912 337.731468 682.048698 337.731468 682.048698ZM147.4267 208.118458 231.326115 208.118458 231.326115 295.868975 147.4267 295.868975 147.4267 208.118458 147.4267 208.118458ZM147.4267 437.771636 231.326115 437.771636 231.326115 525.522153 147.4267 525.522153 147.4267 437.771636 147.4267 437.771636ZM147.159366 667.423651 231.058781 667.423651 231.058781 755.174167 147.159366 755.174167 147.159366 667.423651 147.159366 667.423651ZM83.885638 953.819462C70.204253 953.819462 66.105996 942.220567 66.105996 927.912495L66.105996 83.711535C66.105996 69.403462 70.204253 57.804567 83.885638 57.804567L892.668346 57.804567C906.348428 57.804567 910.446685 69.403462 910.446685 83.711535L910.446685 572.178851C910.446685 588.363636 922.639174 601.117324 937.681501 601.117324 952.722572 601.117324 964.917597 588.363636 964.917597 572.632204 964.917597 572.477207 964.917597 29.250095 964.917597 29.250095 964.917597 13.096029 952.397661 0 936.951133 0L39.602828 0C24.15886 0 11.636364 13.096029 11.636364 29.250095L11.636364 982.373935C11.636364 998.528233 24.15886 1011.624029 39.602828 1011.624029L499.972538 1011.624029C515.234863 1011.624029 527.606435 998.684625 527.606435 982.721862 527.605155 966.760262 515.233583 953.819462 499.971258 953.819462L83.885638 953.819462ZM1004.479209 738.904902C1009.341091 733.642007 1012.363636 726.507287 1012.363636 718.611549 1012.363636 702.457251 999.84114 689.361455 984.397172 689.361455 976.847849 689.361455 970.025076 692.522589 964.994351 697.606284L964.985391 697.598371 964.90226 697.686575C964.728297 697.863215 964.559453 698.041251 964.390609 698.223011L763.319599 908.522124 682.621789 824.12032C677.555247 818.782255 670.540614 815.468451 662.78023 815.468451 647.333702 815.468451 634.813766 828.56448 634.813766 844.718778 634.813766 852.792553 637.941201 860.100887 642.998807 865.393338L642.989847 865.401484 723.769507 949.887535 723.209239 950.472145 762.759331 991.838953 763.319575 991.254342 763.879843 991.838953 803.429935 950.472145 802.869667 949.887535 1004.536762 738.965178 1004.479209 738.904902 1004.479209 738.904902Z"
                    fill="#1296DB"
                  />
                </svg>
              </button>
              <button
                @click="dtToggleShowBlanks"
                class="dt-btn dt-btn-small"
                :title="dtShowAllBlanks ? '隐藏填空答案' : '显示填空答案'"
              >
                <template>
                  <span v-if="dtShowAllBlanks"> 👁 </span>
                  <span v-else>
                    <svg
                      viewBox="0 0 1024 1024"
                      style="width: 32; height: 32; vertical-align: middle"
                    >
                      <path
                        d="M729.7024 286.47424l-56.12032 80.54784c33.42336 38.68672 53.7344 89.39008 53.7344 144.9472 0 121.34912-96.6912 219.776-215.97184 219.776-28.55936 0-55.80288-5.69856-80.75776-15.95904l-36.56704 52.48c37.00224 8.00768 76.12928 12.59008 116.93056 12.57984 263.34208 0 448.09216-183.12192 448.09216-268.98944C959.0784 450.38592 871.53152 345.3696 729.7024 286.47424zM312.27904 744.00256l50.57024-72.58112c-41.4976-40.05888-67.42016-96.6656-67.42016-159.44704 0-121.34912 96.63488-219.71968 215.91552-219.71968 35.58912 0 69.13024 8.81152 98.73408 24.32512l39.40352-56.55552c-42.91584-10.65984-89.28768-16.8704-138.53184-16.8704-255.7696 0-448.09216 179.8656-448.09216 268.70784C62.85824 575.6928 161.59744 686.57152 312.27904 744.00256zM510.9504 651.59168c75.95008 0 137.4976-62.65856 137.4976-139.9552 0-28.22656-8.23296-54.47168-22.35904-76.44672l-147.95776 212.36736C488.64768 650.16832 499.6352 651.59168 510.9504 651.59168zM510.9504 371.73248c-75.95008 0-137.4976 62.66368-137.4976 139.9552 0 36.05504 13.39904 68.90496 35.39968 93.70112l155.24352-222.8224C547.74272 375.59808 529.79712 371.73248 510.9504 371.73248zM250.148983 937.341824l-29.574161-20.600281 540.951265-776.600084 29.574161 20.600281-540.951265 776.600084Z"
                        fill="#1296DB"
                      />
                    </svg>
                  </span>
                </template>
              </button>
            </div>
            <div class="dt-btn-group">
              <button
                @click="dtCloneNode"
                class="dt-btn dt-btn-small"
                :disabled="
                  !dtIsRealNodeSelected ||
                  dtSelectedNode.level === 1 ||
                  dtIsFullscreen
                "
                title="克隆节点"
              >
                <svg
                  viewBox="0 0 1024 1024"
                  style="width: 32; height: 32; vertical-align: middle"
                >
                  <path
                    d="M149.504 767.8976h106.6496v106.7008c0 35.328 28.672 64 64 64h554.7008c35.328 0 64-28.672 64-64V319.8976c0-35.328-28.672-64-64-64h-106.7008V149.248c0-35.328-28.672-64-64-64H149.504c-35.328 0-64 28.672-64 64v554.6496c0 35.328 28.672 64 64 64zM682.8544 170.5984v85.2992H320.1536c-35.328 0-64 28.672-64 64v362.7008H170.8544v-512h512z m-64.2048 256.0512c11.776 0 21.3504 9.5744 21.3504 21.3504v106.6496h106.6496c11.776 0 21.3504 9.5744 21.3504 21.3504v42.6496c0 11.776-9.5744 21.3504-21.3504 21.3504H640v106.6496c0 11.776-9.5744 21.3504-21.3504 21.3504h-42.6496a21.3504 21.3504 0 0 1-21.3504-21.3504V640H448a21.3504 21.3504 0 0 1-21.3504-21.3504v-42.6496c0-11.776 9.5744-21.3504 21.3504-21.3504h106.6496V448c0-11.776 9.5744-21.3504 21.3504-21.3504h42.6496z"
                    fill="#1296DB"
                  />
                </svg>
              </button>
              <button
                @click="dtToggleSpeak"
                class="dt-btn dt-btn-small"
                :disabled="!dtIsRealNodeSelected"
                :title="dtIsSpeaking ? '停止朗读' : '朗读节点'"
              >
                <template>
                  <span v-if="dtIsSpeaking"> 🔇 </span>
                  <span v-else>
                    <svg
                      viewBox="0 0 1024 1024"
                      style="width: 32; height: 32; vertical-align: middle"
                    >
                      <path
                        d="M332.8 792.064c-6.144 0-12.288-2.56-16.896-7.168-82.432-82.432-82.432-215.552 0-297.472 9.216-9.216 24.576-9.216 33.792 0 9.216 9.216 9.216 24.576 0 33.792-62.976 62.976-62.976 166.4 0 229.888 9.216 9.216 9.216 24.576 0 33.792-4.608 5.12-10.24 7.168-16.896 7.168z m90.112-73.728c-6.144 0-12.288-2.56-16.896-7.168-41.472-41.472-41.472-109.056 0-150.016 9.216-9.216 24.576-9.216 33.792 0 9.216 9.216 9.216 24.576 0 33.792-22.528 22.528-22.528 59.392 0 82.944 9.216 9.216 9.216 24.576 0 33.792-4.608 4.096-10.752 6.656-16.896 6.656z m0 0"
                        p-id="13539"
                      ></path>
                      <path
                        d="M243.2 863.744c-6.144 0-12.288-2.56-16.896-7.168-121.856-121.856-121.856-319.488 0-441.344 9.216-9.216 24.576-9.216 33.792 0 9.216 9.216 9.216 24.576 0 33.792-102.912 102.912-102.912 270.848 0 373.248 9.216 9.216 9.216 24.576 0 33.792-4.608 5.12-10.24 7.68-16.896 7.68z m621.056 57.344c-9.216 0-17.92-5.12-21.504-13.824l-32.256-71.168c-5.12-11.264-15.872-17.92-28.16-17.92-42.496 0.512-94.72 1.536-121.344 1.024-28.672-0.512-45.056-12.8-54.272-22.528-12.288-13.824-17.92-32.768-15.872-53.76 1.024-11.776-2.048-15.872-8.704-24.064-5.12-6.144-10.752-13.824-13.824-24.576-4.608-16.384 2.048-34.304 16.384-46.08 0.512-0.512 1.536-1.024 2.048-1.536l47.616-30.208-71.68-27.136c-0.512 0-1.024-0.512-2.048-0.512-16.896-8.192-26.624-26.624-23.04-45.568l9.216-48.64c1.024-5.12 0-10.24-3.072-13.824-3.072-4.096-7.168-6.656-12.288-7.68l-45.568-6.656c-12.8-2.048-24.064-10.24-29.696-22.016-5.632-11.776-5.12-25.6 1.536-36.864L547.84 254.464c13.824-23.04 18.944-50.688 15.36-77.312l-6.144-42.496c-2.048-12.8 7.168-25.088 19.968-27.136 12.8-2.048 25.088 7.168 27.136 19.968l6.144 42.496c5.632 37.376-2.048 75.776-21.504 108.544L503.296 418.816l35.328 5.12c17.92 2.56 33.792 12.288 44.032 27.136 10.752 14.848 14.336 32.768 11.264 50.688l-8.192 43.52 80.384 30.72c14.336 5.632 24.064 17.92 25.6 33.28 1.536 14.848-5.632 29.696-18.432 37.376l-57.344 36.352c1.024 1.536 2.048 3.072 3.584 4.608 8.192 10.24 21.504 27.136 18.432 58.368-0.512 4.096-0.512 11.776 4.096 17.408 4.608 5.12 13.312 6.656 19.456 6.656 25.6 0.512 77.312-0.512 119.296-1.024 31.232-0.512 59.392 17.408 72.192 46.08l32.256 71.168c5.632 11.776 0 26.112-11.776 31.744-2.56 2.048-5.632 3.072-9.216 3.072z m0 0"
                        fill="#1296DB"
                      />
                    </svg>
                  </span>
                </template>
              </button>
              <button
                @click="dtDeleteNode"
                class="dt-btn dt-btn-small"
                :disabled="
                  !dtSelectedNode ||
                  (dtSelectedNode.level === 1 &&
                    dtRootNodesCount <= 1 &&
                    !dtSelectedNode.id.startsWith('summary_')) ||
                  dtIsFullscreen
                "
                title="删除节点"
              >
                <svg
                  viewBox="0 0 1024 1024"
                  style="width: 32; height: 32; vertical-align: middle"
                >
                  <path
                    d="M814.29 136.567H207.664c-55.752 0-101.274 13.3-101.274 56.776v26.086h808.663v-26.086c0.511-42.965-45.011-56.776-100.763-56.776"
                    p-id="3579"
                  ></path>
                  <path
                    d="M723.245 191.808l-19.948-140.66c-3.58-27.62-29.667-50.125-57.287-50.125H376.456c-28.132 0-53.707 22.505-57.799 50.126l-19.948 141.17c-3.58 27.621 15.856 22.506 43.477 22.506h337.07c28.133-0.511 47.57 4.604 43.989-23.017z m-360.6-28.643L377.99 51.66h265.463l15.344 111.505H362.645zM831.17 282.342H190.785c-36.827 0-64.959 30.177-61.378 67.005l55.24 607.648c3.58 36.827 36.316 67.005 73.655 67.005h505.35c36.828 0 70.074-30.178 73.655-67.005l55.24-607.137c3.58-36.827-24.04-67.516-61.378-67.516zM376.456 953.415H245.514l-43.476-592.816h174.418v592.816z m221.474 0H423.512V360.599H597.93v592.816z m177.487 0H646.01V360.599h172.883l-43.476 592.816z"
                    fill="#1296DB"
                  />
                </svg>
              </button>
            </div>
            <div class="dt-btn-group">
              <button
                @click="dtUndo"
                class="dt-btn dt-btn-small"
                :disabled="dtUndoStack.length === 0"
                title="撤销"
              >
                ↩
              </button>
              <button
                @click="dtRedo"
                class="dt-btn dt-btn-small"
                :disabled="dtRedoStack.length === 0"
                title="重做"
              >
                ↪
              </button>
            </div>
            <div class="dt-btn-group dt-zoom-controls">
              <button @click="dtZoomIn()" class="dt-btn dt-btn-small">+</button>
              <span
                class="dt-zoom-level"
                style="color: #1296db; min-width: 42px; text-align: center"
                >{{ Math.round(dtScale * 100) }}%</span
              >
              <button @click="dtZoomOut()" class="dt-btn dt-btn-small">
                -
              </button>
            </div>
            <div class="dt-btn-group">
              <button
                @click="dtOpenSearch"
                class="dt-btn dt-btn-small"
                title="搜索"
              >
                🔍
              </button>
              <button
                @click="dtToggleViewMode"
                class="dt-btn dt-btn-small"
                :title="
                  dtViewMode === 'mindmap' ? '切换到大纲模式' : '切换到导图模式'
                "
              >
                <template>
                  <span v-if="dtViewMode === 'mindmap'">
                    <svg
                      viewBox="0 0 1024 1024"
                      style="width: 32; height: 32; vertical-align: middle"
                    >
                      <path
                        d="M369.590857 230.4h539.501714A41.033143 41.033143 0 0 0 950.857143 190.171429a41.033143 41.033143 0 0 0-41.764572-40.228572H369.590857a41.033143 41.033143 0 0 0-41.764571 40.228572c0 22.235429 18.651429 40.228571 41.691428 40.228571z m0 321.097143H906.971429a41.033143 41.033143 0 0 0 41.837714-40.228572 41.033143 41.033143 0 0 0-41.837714-40.228571H369.590857a41.033143 41.033143 0 0 0-41.837714 40.228571c0 22.162286 18.724571 40.228571 41.837714 40.228572z m539.501714 242.249143H369.590857a41.033143 41.033143 0 0 0-41.764571 40.228571c0 22.235429 18.651429 40.228571 41.691428 40.228572h539.574857a41.033143 41.033143 0 0 0 41.764572-40.228572 41.033143 41.033143 0 0 0-41.764572-40.228571zM73.142857 190.171429c0 44.470857 37.449143 80.530286 83.602286 80.530285 46.08 0 83.529143-36.059429 83.529143-80.457143 0-44.470857-37.376-80.530286-83.529143-80.530285C110.592 109.714286 73.142857 145.773714 73.142857 190.171429zM73.142857 510.756571c0 44.470857 37.449143 80.457143 83.602286 80.457143 46.08 0 83.529143-35.986286 83.529143-80.457143 0-44.470857-37.376-80.457143-83.529143-80.457142-46.153143 0-83.602286 35.986286-83.602286 80.457142zM73.142857 833.828571c0 44.397714 37.449143 80.457143 83.602286 80.457143 46.08 0 83.529143-36.059429 83.529143-80.457143 0-44.470857-37.376-80.530286-83.529143-80.530285-46.153143 0-83.602286 36.059429-83.602286 80.457143z"
                        fill="#1296DB"
                      />
                    </svg>
                  </span>
                  <span v-else
                    ><svg
                      viewBox="0 0 1024 1024"
                      style="width: 32; height: 32; vertical-align: middle"
                    >
                      <path
                        d="M216.234667 549.717333a32 32 0 1 1 37.546666 51.84l-24.405333 17.664c-70.570667 51.114667-37.973333 164.394667 50.944 169.941334l4.565333 0.426666a55.04 55.04 0 0 1 44.928 39.296l1.109334 4.565334 3.712 19.029333a70.656 70.656 0 0 0 140.032-13.482667V193.408c0-32.384-12.970667-63.402667-36.010667-86.144a63.701333 63.701333 0 0 0-66.986667-14.421333l-4.565333 1.92-10.666667 4.949333a80.64 80.64 0 0 0-26.026666 127.146667l16.725333 18.602666a32 32 0 0 1-47.530667 42.837334l-16.725333-18.56A144.64 144.64 0 0 1 329.472 41.685333l10.709333-4.949333 9.173334-3.84a127.701333 127.701333 0 0 1 134.314666 28.842667l6.4 6.656a185.130667 185.130667 0 0 1 48.597334 125.013333v645.546667c0 41.216-18.901333 80.170667-51.2 105.685333-79.189333 62.506667-196.437333 19.072-215.68-79.957333l-2.432-12.373334c-141.653333-14.592-196.394667-198.826667-77.525334-284.928l24.405334-17.664z"
                        fill="#1296DB"
                      ></path>
                      <path
                        d="M265.856 131.882667a32 32 0 0 1 18.773333 60.842666l-3.114666 1.109334-14.208 4.394666a107.349333 107.349333 0 0 0-63.744 151.850667l0.981333 1.962667 2.218667 5.034666a44.288 44.288 0 0 1-28.16 57.514667l-5.333334 1.365333c-81.28 14.976-101.888 121.984-32 166.101334l33.365334 21.034666 2.688 1.92a32 32 0 0 1-34.005334 53.845334l-2.858666-1.621334-33.365334-21.077333c-112-70.741333-87.68-236.117333 30.762667-276.906667a171.349333 171.349333 0 0 1 110.592-222.208l14.250667-4.352 3.157333-0.810666zM778.666667 461.568l3.285333 0.170667a32 32 0 0 1 0 63.658666l-3.328 0.170667H512a32 32 0 0 1 0-64h266.666667z"
                        fill="#1296DB"
                      ></path>
                      <path
                        d="M610.645333 743.978667V266.666667a168.021333 168.021333 0 0 1 168.021334-168.021334 32 32 0 0 1 0 64 103.978667 103.978667 0 0 0-104.021334 104.021334v477.312c0 53.888 40.96 98.133333 93.354667 103.466666l13.952 0.725334a32 32 0 0 1 0 63.658666l-3.328 0.170667-8.618667-0.213333a168.021333 168.021333 0 0 1-159.36-167.808zM973.312 130.645333a64 64 0 1 1-128 0 64 64 0 0 1 128 0zM973.312 490.666667a64 64 0 1 1-128 0 64 64 0 0 1 128 0zM973.312 880a64 64 0 1 1-128 0 64 64 0 0 1 128 0z"
                        fill="#1296DB"
                      /></svg
                  ></span>
                </template>
              </button>
            </div>
            <div class="dt-btn-group">
              <button
                @click="dtOpenAiModal"
                :disabled="dtIsFullscreen"
                class="dt-btn dt-btn-small"
                title="AI生成思维导图"
              >
                <svg
                  viewBox="0 0 1024 1024"
                  style="width: 32; height: 32; vertical-align: middle"
                >
                  <path
                    d="M326.183722 206.500257c19.568414 0 36.788619 9.523295 47.529504 24.177863a41.528523 41.528523 0 0 1 17.394146 18.698707l1.348046 3.391858 249.910392 711.072687c8.088278 22.916787-6.348863 48.529667-32.17917 57.22674-24.525746 8.262219-50.529994-1.652444-60.009803-22.351478l-1.304561-3.348373-64.793194-184.247491H160.460996l-64.706223 184.247491c-8.088278 22.916787-35.527543 34.440409-61.314364 25.699851-24.569231-8.262219-38.788945-31.787802-33.222819-53.791396l1.000164-3.47883L252.08466 252.81217a43.267938 43.267938 0 0 1 30.439756-26.91744A58.574787 58.574787 0 0 1 326.140237 206.500257h0.043485z m459.553336 201.511181c25.960763 0 47.225106 12.958639 49.312404 29.396106l0.130456 2.609122v549.046217c0 17.698544-22.177536 32.005229-49.44286 32.005229-25.960763 0-47.225106-12.915153-49.268918-29.396107l-0.217427-2.609122V440.060152c0-17.698544 22.177536-32.005229 49.486345-32.005229zM322.226554 350.741212l-127.760002 363.494165h255.563489L322.226554 350.697727zM1038.430514 105.52724a14.958966 14.958966 0 0 1 9.697236 9.56678l38.658489 117.801853 120.889315 42.87657a14.958966 14.958966 0 0 1-0.869708 28.482914l-118.410648 33.266304-36.658163 116.018954a14.958966 14.958966 0 0 1-28.439428 0.130456l-38.701975-117.758368-117.323515-37.223473a14.958966 14.958966 0 0 1-0.217426-28.395943l115.975468-39.049858 36.658162-115.975468a14.958966 14.958966 0 0 1 18.742193-9.740721zM772.387051 0.553569a10.436488 10.436488 0 0 1 6.653261 6.827202l22.04708 70.489776 72.490103 24.569232a10.436488 10.436488 0 0 1-0.391368 19.959782l-72.185706 21.48177-23.569067 70.794174a10.436488 10.436488 0 0 1-19.872812-0.173941l-22.04708-70.489777-70.228865-21.220858a10.436488 10.436488 0 0 1-0.434853-19.872811l70.794174-24.873629 23.525582-70.881145a10.436488 10.436488 0 0 1 13.219551-6.609775z"
                    fill="#1296DB"
                  />
                </svg>
              </button>
            </div>
            <div class="dt-btn-group">
              <button
                @click="dtToggleFullscreen"
                class="dt-btn dt-btn-small"
                :title="dtIsFullscreen ? '退出全屏-只读' : '全屏-只读'"
              >
                <template>
                  <span v-if="!dtIsFullscreen">
                    <svg
                      viewBox="0 0 1024 1024"
                      style="width: 32; height: 32; vertical-align: middle"
                    >
                      <path
                        d="M288 256h-64c-17.673 0-32 14.327-32 32v64c0 17.673 14.327 32 32 32h64c17.673 0 32-14.327 32-32v-64c0-17.673-14.327-32-32-32z m0 384h-64c-17.673 0-32 14.327-32 32v64c0 17.673 14.327 32 32 32h64c17.673 0 32-14.327 32-32v-64c0-17.673-14.327-32-32-32z m384-384h-64c-17.673 0-32 14.327-32 32v64c0 17.673 14.327 32 32 32h64c17.673 0 32-14.327 32-32v-64c0-17.673-14.327-32-32-32z m0 384h-64c-17.673 0-32 14.327-32 32v64c0 17.673 14.327 32 32 32h64c17.673 0 32-14.327 32-32v-64c0-17.673-14.327-32-32-32z"
                        fill="#1296DB"
                      />
                    </svg>
                  </span>
                  <span v-else>
                    <svg
                      viewBox="0 0 1024 1024"
                      style="width: 32; height: 32; vertical-align: middle"
                    >
                      <path
                        d="M288 256h-64c-17.673 0-32 14.327-32 32v64c0 17.673 14.327 32 32 32h64c17.673 0 32-14.327 32-32v-64c0-17.673-14.327-32-32-32z m0 384h-64c-17.673 0-32 14.327-32 32v64c0 17.673 14.327 32 32 32h64c17.673 0 32-14.327 32-32v-64c0-17.673-14.327-32-32-32z m384-384h-64c-17.673 0-32 14.327-32 32v64c0 17.673 14.327 32 32 32h64c17.673 0 32-14.327 32-32v-64c0-17.673-14.327-32-32-32z m0 384h-64c-17.673 0-32 14.327-32 32v64c0 17.673 14.327 32 32 32h64c17.673 0 32-14.327 32-32v-64c0-17.673-14.327-32-32-32z"
                        fill="#1296DB"
                      />
                    </svg>
                  </span>
                </template>
              </button>
            </div>
            <div class="dt-btn-group">
              <button
                @click="dtOpenSettings"
                class="dt-btn dt-btn-small"
                title="设置"
              >
                ⚙
              </button>
            </div>
          </div>
          <div v-if="dtRecordingHint" class="dt-recording-hint">
            <i class="material-icons">fiber_manual_record</i>
            <span>录音中...</span>
          </div>
          <div class="dt-mind-map-name-bar">
            <span
              v-if="!dtIsEditingName"
              class="dt-mind-map-title"
              @click="dtStartEditName"
              title="单击编辑名称"
              >{{ dtCurrentMindMapName }}</span
            >
            <input
              v-else
              ref="dtNameInput"
              v-model="dtCurrentMindMapName"
              class="dt-mind-map-title-input"
              @blur="dtSaveMindMapName"
              @keydown.enter="dtSaveMindMapName"
              @keydown.escape="dtCancelEditName"
            />
          </div>
          <div
            v-if="dtViewMode === 'mindmap'"
            class="dt-mind-map-container"
            :style="{ overflow: isMobile ? 'auto' : 'hidden' }"
            ref="dtContainer"
            tabindex="0"
            @mousedown="dtStartDrag"
            @mousemove="dtOnDrag"
            @mouseup="dtEndDrag"
            @mouseleave="dtEndDrag"
            @wheel="dtOnWheel"
            @dblclick="dtHandleCanvasDoubleClick"
            @touchstart="dtHandleTouchStart"
            @touchmove="dtHandleTouchMove"
            @touchend="dtHandleTouchEnd"
            @keydown="dtOnCanvasKeydown"
          >
            <div
              v-if="dtCanvasReady"
              class="dt-canvas"
              :style="{
                transform: `translate(${dtOffsetX}px, ${dtOffsetY}px) scale(${dtScale})`,
                transformOrigin: 'top left',
                width: dtCanvasWidth + 'px',
                height: dtCanvasHeight + 'px',
              }"
            >
              <svg
                class="dt-lines-layer"
                :width="dtCanvasWidth"
                :height="dtCanvasHeight"
                overflow="visible"
              >
                <line
                  v-for="line in dtFilteredLines"
                  :key="line.id"
                  :x1="line.x1"
                  :y1="line.y1"
                  :x2="line.x2"
                  :y2="line.y2"
                  :style="{ stroke: 'var(--line-color)', 'stroke-width': '2' }"
                />
                <path
                  v-for="path in dtPaths"
                  :key="path.id"
                  :d="path.d"
                  :style="{
                    stroke: 'var(--line-color)',
                    'stroke-width': '2',
                    fill: 'none',
                  }"
                />
                <!-- 关联线：只有在全部展开时才显示 -->
                <template v-if="dtCollapsedNodes.length === 0">
                  <g v-for="conn in dtConnectionLines" :key="conn.id">
                    <line
                      :x1="conn.x1"
                      :y1="conn.y1"
                      :x2="conn.x2"
                      :y2="conn.y2"
                      stroke="#e6a23c"
                      stroke-width="2"
                      stroke-dasharray="5,5"
                    />
                    <!-- 节点A端点的箭头：包裹符号是 $$ 时显示（指向节点A的箭头） -->
                    <polygon
                      v-if="conn.end1Suffix === '$$'"
                      :points="
                        dtGetArrowPoints(conn.x2, conn.y2, conn.x1, conn.y1)
                      "
                      fill="#e6a23c"
                      stroke="#d4952f"
                      stroke-width="1"
                    />
                    <!-- 节点B端点的箭头：包裹符号是 $$ 时显示（指向节点B的箭头） -->
                    <polygon
                      v-if="conn.end2Suffix === '$$'"
                      :points="
                        dtGetArrowPoints(conn.x1, conn.y1, conn.x2, conn.y2)
                      "
                      fill="#e6a23c"
                      stroke="#d4952f"
                      stroke-width="1"
                    />
                  </g>
                </template>

                <!-- 概要虚框和连线 -->
                <g v-for="item in dtSummaryLines" :key="item.id">
                  <rect
                    v-if="item.type === 'rect'"
                    :x="item.x"
                    :y="item.y"
                    :width="item.w"
                    :height="item.h"
                    :stroke="item.color || '#e6a23c'"
                    stroke-width="2"
                    stroke-dasharray="6,3"
                    fill="rgba(230, 162, 60, 0.05)"
                    rx="4"
                  />
                  <path
                    v-else
                    :d="item.d"
                    :stroke="item.color || '#e6a23c'"
                    stroke-width="2"
                    fill="none"
                    stroke-linecap="round"
                  />
                </g>
              </svg>
              <!-- 概要节点 -->
              <div
                v-for="summary in dtVisibleSummaries"
                :key="summary.id"
                class="dt-summary-node"
                :class="{
                  'dt-selected':
                    dtSelectedNode && dtSelectedNode.id === summary.id,
                }"
                :style="{
                  left: summary.x + 'px',
                  top: summary.y + 'px',
                  width: (summary.width || 120) + 'px',
                  height: (summary.height || 30) + 'px',
                }"
                @mousedown.stop
                @click.stop="dtSelectNode(summary, $event)"
                @dblclick.stop="dtStartEditSummary(summary)"
              >
                <div class="dt-summary-content" @wheel.stop>
                  <span
                    v-html="ex(summary.content)"
                    @click="handleLinkClick"
                    class="dt-summary-text"
                  ></span>
                </div>
                <div
                  v-if="summary.audios && summary.audios.length > 0"
                  class="dt-node-audios"
                  @mousedown.stop
                  @touchstart.stop
                >
                  <audio-clips
                    :target="summary"
                    field="audios"
                    hide-mic
                    hide-caption
                    @change="dtSaveCurrentMindMap"
                  />
                </div>
                <div
                  class="dt-resize-handle"
                  @mousedown.stop="dtStartSummaryResize($event, summary)"
                  @touchstart.stop.prevent="
                    dtStartSummaryResize($event, summary)
                  "
                  title="调整大小"
                ></div>
              </div>
              <div
                v-for="node in dtVisibleNodes"
                :key="node.id"
                class="dt-node"
                :style="{
                  left: node.x + 'px',
                  top: node.y + 'px',
                  width:
                    (node.width ||
                      dtSettings.maxNodeWidth * dtSettings.defaultFontSize) +
                    'px',
                  height:
                    (node.height ||
                      dtSettings.maxNodeHeight * dtSettings.defaultFontSize) +
                    'px',
                }"
                @click.stop="dtSelectNode(node, $event, 1)"
                @dblclick.stop="dtStartEdit(node)"
              >
                <div
                  class="dt-node-content"
                  :class="{
                    'dt-selected':
                      dtSelectedNode && dtSelectedNode.id === node.id,
                    'dt-scrollable': node.needScroll,
                    'dt-root': node.level === 1,
                    'dt-target-node': node.isTarget,
                    'dt-favorite': node.isFavorite,
                    'dt-tag-highlight':
                      (dtSelectedTag &&
                        dtSelectedTag !== '__favorite__' &&
                        node.tags &&
                        node.tags.includes(dtSelectedTag)) ||
                      (dtSelectedTag === '__favorite__' && node.isFavorite),
                  }"
                  :style="dtSettings.showBorder ? {} : { border: 'none' }"
                  @wheel.capture="defaultAction1(node, $event)"
                  @touchstart="defaultAction(node, $event)"
                  @touchmove="defaultAction(node, $event)"
                  @touchend="defaultAction(node, $event)"
                >
                  <span
                    :style="{
                      display: 'block',
                      whiteSpace: 'normal',
                      fontFamily: dtSettings.defaultFontFamily,
                      fontSize: dtSettings.defaultFontSize + 'px',
                    }"
                    class="html-content"
                    v-html="ex(node.content)"
                    @click="handleLinkClick($event, node)"
                  ></span>
                  <!-- 拖拽放置指示线 -->
                  <div
                    v-if="node.isTarget && dtDropZoneType === 'sibling'"
                    class="dt-drop-indicator dt-drop-indicator-horizontal"
                  ></div>
                  <div
                    v-if="
                      node.isTarget &&
                      (dtDropZoneType === 'child' ||
                        dtDropZoneType === 'moveToLeft')
                    "
                    class="dt-drop-indicator dt-drop-indicator-vertical"
                  ></div>
                </div>
                <div
                  v-if="node.audios && node.audios.length > 0"
                  class="dt-node-audios"
                  @mousedown.stop
                  @touchstart.stop
                >
                  <audio-clips
                    :target="node"
                    field="audios"
                    hide-mic
                    hide-caption
                    @change="dtSaveCurrentMindMap"
                  />
                </div>
                <div
                  v-if="(node.tags && node.tags.length > 0) || node.isFavorite"
                  class="dt-node-tags"
                  @mousedown.stop
                  @touchstart.stop
                >
                  <span v-if="node.isFavorite" class="dt-node-favorite-star"
                    >★</span
                  >
                  <span
                    v-for="(tag, ti) in node.tags"
                    :key="ti"
                    class="dt-node-tag"
                    >{{ tag }}</span
                  >
                </div>
                <div
                  v-if="
                    !(
                      (node.description || '')
                        .replace(/<[^>]*>/g, '')
                        .trim().length == 0 &&
                      !/(img|video|audio)/i.test(node.description || '')
                    )
                  "
                  class="dt-description-icon"
                  :title="(node.description || '').replace(/<[^>]*>/g, '').trim()"
                  @click.stop="dtOpenDescriptionView(node)"
                  @touchstart.stop.prevent="dtOpenDescriptionView(node)"
                >
                  <svg
                    viewBox="0 0 1024 1024"
                    style="width: 12; height: 12; vertical-align: middle"
                  >
                    <path
                      d="M832 64 192 64C121.6 64 64 121.6 64 192l0 512c0 70.4 57.6 128 128 128l128 0 132.096 120.448C459.072 957.632 466.88 960 474.432 960 493.824 960 512 944.704 512 922.496L512 832l320 0c70.4 0 128-57.6 128-128L960 192C960 121.6 902.4 64 832 64zM896 704c0 35.328-28.672 64-64 64L512 768c-16.96 0-33.28 6.72-45.248 18.752S448 815.04 448 832l0 30.08-84.864-77.376C351.296 773.952 335.936 768 320 768L192 768c-35.328 0-64-28.672-64-64L128 192c0-35.328 28.672-64 64-64l640 0c35.328 0 64 28.672 64 64L896 704zM736 320l-448 0C270.336 320 256 334.336 256 352S270.336 384 288 384l448 0C753.664 384 768 369.664 768 352S753.664 320 736 320zM736 512l-448 0C270.336 512 256 526.336 256 544S270.336 576 288 576l448 0C753.664 576 768 561.664 768 544S753.664 512 736 512z"
                      fill="#ffd700"
                    />
                  </svg>
                </div>
                <div
                  v-if="node.attachments && node.attachments.length > 0"
                  class="dt-attachment-icon"
                  :title="`${node.attachments.length} 个附件`"
                  @click.stop="dtOpenAttachmentList(node)"
                  @touchstart.stop.prevent="dtOpenAttachmentList(node)"
                >
                  <svg
                    viewBox="0 0 1024 1024"
                    style="width: 12; height: 12; vertical-align: middle"
                  >
                    <path
                      d="M887.1 469.9L535 117.8c-14.1-14.1-36.9-14.1-50.9 0-14.1 14.1-14.1 36.9 0 50.9l352.1 352.1c71.3 71.3 67.3 191.2-8.9 267.4-37.2 37.2-85.7 58.4-136.5 59.8-50.1 1.4-96.6-16.7-130.8-50.9L168.5 405.7c-20.5-20.5-31.3-48.3-30.5-78.4 0.9-30.8 13.8-60.3 36.4-82.9 22.6-22.6 52-35.5 82.9-36.4 30.1-0.8 57.9 10 78.4 30.4l391.2 391.2c14.4 14.4 13.1 39.1-3 55.2-16 16-40.8 17.4-55.2 3-0.1-0.1-0.2-0.1-0.2-0.2L316.9 336c-14.1-14.1-36.9-14.1-50.9 0-14.1 14.1-14.1 36.9 0 50.9l351.9 351.9 0.5 0.5c42.5 42 112.6 40.5 156.5-3.4 44-44 45.4-114.3 3.2-156.8L386.9 187.8l-0.2-0.2c-70.9-70.9-188.9-68.2-263.1 5.9-35.7 35.7-56.1 82.5-57.5 131.8-1.4 50.1 16.9 96.7 51.5 131.3L509 848c46.7 46.7 109 72.1 176.3 72.1 2.5 0 5 0 7.5-0.1 69.4-1.9 135.2-30.7 185.4-80.9 50.2-50.2 79-116.1 80.9-185.4 2-70.1-23.6-135.4-72-183.8z"
                      fill="#ffd700"
                    />
                  </svg>
                </div>
                <div
                  v-if="dtHasChildren(node)"
                  class="dt-child-count-icon"
                  :class="{
                    'dt-has-collapsed-children': dtHasCollapsedChildren(node),
                    'dt-vertical': dtSettings.expandDirection === 'vertical',
                    'dt-child-count-icon-left':
                      dtSettings.expandDirection === 'both' &&
                      node._side === 'left',
                  }"
                  @click.stop="dtHandleChildCountIconClick(node)"
                  @touchstart.stop.prevent="dtHandleChildCountIconClick(node)"
                  :title="
                    dtHasCollapsedChildren(node) ? '展开下级' : '收起下级'
                  "
                >
                  <template v-if="dtHasCollapsedChildren(node)">{{
                    dtGetChildCount(node)
                  }}</template>
                  <template v-else
                    ><span class="dt-child-line"></span
                  ></template>
                </div>
                <div
                  class="dt-resize-handle"
                  @mousedown.stop="dtStartResize($event, node)"
                  @touchstart.stop.prevent="dtStartResize($event, node)"
                  title="调整大小"
                ></div>
                <div
                  class="dt-drag-handle"
                  @mousedown.stop="dtStartNodeDrag($event, node)"
                  @touchstart.stop.prevent="dtStartNodeDrag($event, node)"
                  title="拖拽节点"
                ></div>
              </div>
            </div>
            <!-- 笔记节点 -->
            <div
              v-if="dtNoteNode"
              class="dt-node dt-note-panel"
              :class="{ 'dt-note-panel-collapsed': dtNoteCollapsed }"
              :style="{
                left: '10px',
                top: '50%',
                transform: 'translateY(-50%)',
                width: dtNoteCollapsed ? '' : dtNoteNode.width + 'px',
                height: dtNoteCollapsed ? '' : dtNoteNode.height + 'px',
              }"
              @dblclick.stop="dtStartEditNote"
              @click="dtSelectNoteForAudio"
              @mousedown.stop
              @touchstart.stop
            >
              <div class="dt-note-panel-header">
                <span v-if="!dtNoteCollapsed">笔记</span>
                <span
                  class="dt-note-panel-toggle"
                  :title="dtNoteCollapsed ? '展开笔记' : '收起笔记'"
                  @click.stop="dtToggleNoteCollapse"
                >
                  {{ dtNoteCollapsed ? "»" : "«" }}
                </span>
              </div>
              <div
                v-if="
                  !dtNoteCollapsed &&
                  dtNoteNode.audios &&
                  dtNoteNode.audios.length > 0
                "
                class="dt-node-audios dt-note-audios"
                @mousedown.stop
                @touchstart.stop
              >
                <audio-clips
                  :target="dtNoteNode"
                  field="audios"
                  hide-mic
                  hide-caption
                  @change="dtSaveCurrentMindMap"
                />
              </div>
              <div
                v-if="!dtNoteCollapsed"
                class="dt-node-content dt-note-content-box"
                @wheel.stop
              >
                <span
                  v-html="ex(dtNoteNode.content)"
                  @click="
                    handleLinkClick($event);
                    handleCardImageClick($event);
                  "
                ></span>
              </div>
              <div
                v-if="!dtNoteCollapsed"
                class="dt-resize-handle"
                @mousedown.stop="dtStartNoteResize($event)"
                @touchstart.stop.prevent="dtStartNoteResize($event)"
                title="调整大小"
              ></div>
            </div>
          </div>

          <!-- 标签列表面板 -->
          <div
            v-if="
              dtViewMode === 'mindmap' &&
              (dtAllTags.length > 0 || dtFavoriteCount > 0)
            "
            class="dt-tag-panel"
            :class="{ 'dt-tag-panel-collapsed': dtTagPanelCollapsed }"
          >
            <div class="dt-tag-panel-header">
              <span v-if="!dtTagPanelCollapsed">标签和收藏</span>
              <span class="dt-tag-panel-toggle" @click="dtToggleTagPanel">
                {{ dtTagPanelCollapsed ? "«" : "»" }}
              </span>
            </div>
            <div
              v-for="tag in dtAllTags"
              :key="tag"
              class="dt-tag-panel-item"
              :class="{ 'dt-selected': dtSelectedTag === tag }"
              @click="dtSelectTag(tag)"
            >
              <span class="dt-tag-panel-name">{{ tag }}</span>
              <span class="dt-tag-panel-count">{{
                dtGetTagNodeCount(tag)
              }}</span>
            </div>
            <div
              class="dt-tag-panel-item"
              :class="{ 'dt-selected': dtSelectedTag === '__favorite__' }"
              @click="dtSelectFavorite"
            >
              <span class="dt-tag-panel-name">★ 收藏</span>
              <span class="dt-tag-panel-count">{{ dtFavoriteCount }}</span>
            </div>
          </div>

          <!-- 大纲模式 -->
          <div v-if="dtViewMode === 'outline'" class="dt-outline-container">
            <div
              v-for="node in dtOutlineNodes"
              :key="node.id"
              class="dt-outline-node"
              :class="{
                'dt-outline-selected':
                  dtSelectedNode && dtSelectedNode.id === node.id,
                'dt-outline-root-node': node.level === 1,
              }"
              :style="{ paddingLeft: (node.level - 1) * 12 + 'px' }"
            >
              <div
                class="dt-outline-node-header"
                @click.stop="dtSelectNode(node, $event, 1)"
                @dblclick.stop="dtStartEdit(node)"
              >
                <span
                  v-if="dtHasChildren(node)"
                  class="dt-outline-toggle"
                  @click.stop="dtHandleChildCountIconClick(node)"
                  >{{ dtHasCollapsedChildren(node) ? "▶" : "▼" }}</span
                >
                <span v-else class="dt-outline-bullet">·</span>
                <span
                  v-if="dtNodeLevelNumbers[node.id]"
                  class="dt-outline-level-number"
                  >{{ dtNodeLevelNumbers[node.id] }}</span
                >
                <span
                  class="dt-outline-node-text"
                  :class="{ 'dt-outline-root-text': node.level === 1 }"
                  :style="{
                    fontFamily: dtSettings.defaultFontFamily,
                    fontSize: dtSettings.defaultFontSize + 'px',
                    textAlign: node.level === 1 ? 'center' : 'left',
                    width: node.level === 1 ? '100%' : 'auto',
                  }"
                  v-html="ex(node.content)"
                  @click="handleLinkClick($event, node)"
                  @wheel.stop
                ></span>
              </div>
              <div
                v-if="
                  !(
                    node.description.replace(/<[^>]*>/g, '').trim().length ==
                      0 && !/(img|video|audio)/i.test(node.description || '')
                  )
                "
                class="dt-outline-meta dt-outline-comment"
                :class="{
                  'dt-outline-meta-selected':
                    dtSelectedNode && dtSelectedNode.id === node.id,
                }"
                @click.stop="dtSelectNode(node, $event)"
                @dblclick.stop="dtOpenDescriptionEdit(node)"
              >
                <span class="dt-outline-meta-label">注释:</span>
                <span
                  class="dt-outline-meta-text"
                  v-html="ex(node.description)"
                  @click="
                    handleLinkClick($event);
                    handleCardImageClick($event);
                  "
                ></span>
              </div>
              <div
                v-if="
                  node.isFavorite ||
                  (node.tags && node.tags.length > 0) ||
                  (node.attachments && node.attachments.length > 0)
                "
                class="dt-outline-meta dt-outline-attachment"
                :class="{
                  'dt-outline-meta-selected':
                    dtSelectedNode && dtSelectedNode.id === node.id,
                }"
                @click.stop="dtSelectNode(node, $event)"
              >
                <span v-if="node.isFavorite" class="dt-outline-favorite"
                  >★</span
                >
                <span
                  v-if="node.tags && node.tags.length > 0"
                  class="dt-outline-tags"
                >
                  <span
                    v-for="(tag, ti) in node.tags"
                    :key="ti"
                    class="dt-outline-tag"
                    >{{ tag }}</span
                  >
                </span>
                <span v-if="node.attachments && node.attachments.length > 0">
                  <span class="dt-outline-meta-label">附件:</span>
                  <span
                    v-for="(att, ai) in node.attachments"
                    :key="ai"
                    class="dt-outline-meta-text"
                    >{{ att.name
                    }}<span v-if="ai < node.attachments.length - 1"
                      >,
                    </span></span
                  >
                </span>
              </div>
            </div>
          </div>
          <!-- 注释查看弹窗 -->
          <div class="dt-edit-modal" v-if="dtIsDescriptionViewOpen">
            <div
              class="dt-edit-modal-content"
              @dblclick="dtOpenDescriptionEdit(dtCurrentDescriptionNode)"
            >
              <div class="dt-modal-header">
                <h3>节点注释</h3>
                <button
                  @click="dtCloseDescriptionView"
                  class="dt-btn dt-btn-secondary"
                >
                  关闭
                </button>
              </div>
              <div class="dt-description-view-content" @click="handleLinkClick">
                <span
                  v-html="ex(dtCurrentDescriptionNode?.description || '')"
                ></span>
              </div>
            </div>
          </div>
          <!-- 附件列表弹窗 -->
          <div class="dt-edit-modal" v-if="dtIsAttachmentListOpen">
            <div class="dt-edit-modal-content">
              <div class="dt-modal-header">
                <h3>附件列表</h3>
                <button @click="dtAddAttachment" class="dt-btn dt-btn-primary">
                  + 添加节点附件
                </button>
                <button
                  @click="dtCloseAttachmentList"
                  class="dt-btn dt-btn-secondary"
                >
                  关闭
                </button>
              </div>
              <div class="dt-attachment-list">
                <div
                  v-if="
                    dtCurrentAttachmentNode &&
                    (!dtCurrentAttachmentNode.attachments ||
                      dtCurrentAttachmentNode.attachments.length === 0)
                  "
                  class="dt-empty-hint"
                >
                  暂无附件，点击"添加附件"上传文件
                </div>
                <div
                  v-else
                  v-for="(
                    attachment, index
                  ) in dtCurrentAttachmentNode.attachments"
                  :key="index"
                  class="dt-attachment-item"
                >
                  <span class="dt-attachment-name">{{ attachment.name }}</span>
                  <button
                    @click="dtDownloadAttachment(attachment)"
                    class="dt-btn"
                  >
                    下载
                  </button>

                  &nbsp;&nbsp;
                  <button
                    @click="dtDeleteAttachment(index)"
                    class="dt-btn dt-btn-danger"
                  >
                    删除
                  </button>
                </div>
              </div>
              <input
                ref="dtAttachmentFileInput"
                type="file"
                class="dt-file-input"
                @change="dtHandleFileUpload"
              />
            </div>
          </div>

          <!-- 标签编辑弹窗 -->
          <div class="dt-edit-modal" v-if="dtIsTagEditorOpen">
            <div class="dt-edit-modal-content">
              <h3>编辑标签</h3>
              <input
                ref="dtTagInput"
                v-model="dtTagEditorContent"
                class="dt-tag-input"
                placeholder="请输入此节点的标签，多个标签请用空格分开"
                @keydown.enter="dtSaveTags"
              />
              <div class="dt-all-tags" v-if="dtAllTags.length > 0">
                <div class="dt-all-tags-title">已有标签（点击追加）：</div>
                <div class="dt-all-tags-list">
                  <span
                    v-for="(tag, ti) in dtAllTags"
                    :key="ti"
                    class="dt-all-tag-item"
                    @click="dtAppendTag(tag)"
                    >{{ tag }}</span
                  >
                </div>
              </div>
              <div class="dt-edit-modal-buttons">
                <button
                  @click="dtCloseTagEditor"
                  class="dt-btn dt-btn-secondary"
                >
                  取消
                </button>
                <button @click="dtSaveTags" class="dt-btn dt-btn-primary">
                  保存
                </button>
              </div>
            </div>
          </div>
          <!-- 概要编辑弹窗 -->
          <div class="dt-edit-modal" v-if="dtIsSummaryEditorOpen">
            <div class="dt-edit-modal-content">
              <h3>编辑概要</h3>
              <p class="dt-summary-hint">
                概要范围仅能选取相同父级的连续子节点。对任意节点进行分组归类可使用标签或关联线(在注释中定义)
              </p>
              <div class="dt-summary-info">
                <div class="dt-summary-info-item">
                  <label>起始节点：</label>
                  <select
                    v-model="dtSummaryStartNodeId"
                    class="dt-summary-select"
                  >
                    <option
                      v-for="node in dtSummaryStartOptions"
                      :key="node.id"
                      :value="node.id"
                    >
                      {{ node.id }}
                    </option>
                  </select>
                </div>
                <div class="dt-summary-info-item">
                  <label>结束节点：</label>
                  <select
                    v-model="dtSummaryEndNodeId"
                    class="dt-summary-select"
                  >
                    <option value="">仅起始节点</option>
                    <option
                      v-for="sibling in dtSummarySiblingOptions"
                      :key="sibling.id"
                      :value="sibling.id"
                    >
                      {{ sibling.id }}
                    </option>
                  </select>
                </div>
              </div>

              <div>
                <div style="border: 1px solid #ccc">
                  <!-- 工具栏 -->
                  <Toolbar
                    style="border-bottom: 1px solid #ccc"
                    :editor="editor"
                    mode="simple"
                    :defaultConfig="toolbarConfig"
                  />
                  <!-- 编辑器 -->
                  <Editor
                    style="height: 300px"
                    :editor="editor"
                    mode="simple"
                    v-model="dtSummaryContent"
                    :defaultConfig="editorConfig"
                    @onCreated="onCreated"
                  />
                </div>
              </div>

              <div class="dt-edit-modal-buttons">
                <button
                  @click="dtCloseSummaryEditor"
                  class="dt-btn dt-btn-secondary"
                >
                  取消
                </button>
                <button @click="dtSaveSummary" class="dt-btn dt-btn-primary">
                  保存
                </button>
              </div>
            </div>
          </div>

          <!-- 测验模式窗口 -->
          <div class="dt-quiz-overlay" v-if="dtIsQuizMode">
            <div class="dt-quiz-toolbar">
              <button @click="dtCloseQuiz" class="dt-btn" title="返回">
                ←
              </button>
              <div class="dt-quiz-mastery-info">
                当前题目掌握程度为：<span
                  class="dt-quiz-mastery-level"
                  :class="dtMasteryLevelAnimating"
                  >{{ dtQuizCurrentMasteryLevel }}</span
                >
                级
              </div>
              <button @click="dtOpenQuizSettings" class="dt-btn" title="设置">
                ⚙
              </button>
            </div>
            <div class="dt-quiz-content-area">
              <div
                style="
                  display: flex;
                  width: 100%;
                  max-width: 800px;
                  justify-content: space-between;
                "
              >
                <span class="dt-quiz-progress">
                  {{ dtQuizCurrentIndex + 1 }} / {{ dtQuizNodes.length }}
                </span>
                <span
                  v-if="
                    dtQuizCurrentNode && dtQuizCurrentNode.quizType !== 'note'
                  "
                  class="dt-quiz-favorite-star"
                  @click="dtQuizToggleFavorite"
                  :title="
                    dtQuizCurrentNode.node.isFavorite ? '取消收藏' : '收藏'
                  "
                >
                  {{ dtQuizCurrentNode.node.isFavorite ? "★" : "☆" }}
                </span>
                <span class="dt-quiz-node-id" v-if="dtQuizCurrentNode">
                  {{ dtQuizCurrentTitle }}
                </span>
              </div>
              <div
                class="dt-quiz-content"
                @wheel.stop
                @dblclick="dtQuizEditContent"
                v-if="dtQuizCurrentNode"
              >
                <span
                  v-html="ex(dtQuizContent)"
                  @click="
                    handleLinkClick($event);
                    handleCardImageClick($event);
                  "
                  class="dt-quiz-content-text"
                ></span>
              </div>
              <div
                class="dt-quiz-options"
                v-if="
                  dtQuizCurrentNode &&
                  dtQuizCurrentNode.displayType === 'choice'
                "
              >
                <div
                  v-for="(option, idx) in dtQuizCurrentNode.options"
                  :key="idx"
                  class="dt-quiz-option"
                  :class="{
                    'dt-quiz-option-selected':
                      !dtQuizCurrentAnswered &&
                      dtQuizUserAnswers[dtQuizCurrentNode.quizId] === option,
                    'dt-quiz-option-correct':
                      dtQuizCurrentAnswered &&
                      option === dtQuizCurrentCorrectAnswer &&
                      dtQuizUserAnswers[dtQuizCurrentNode.quizId] === option,
                    'dt-quiz-option-wrong':
                      dtQuizCurrentAnswered &&
                      dtQuizUserAnswers[dtQuizCurrentNode.quizId] === option &&
                      option !== dtQuizCurrentCorrectAnswer,
                    'dt-quiz-option-correct-border':
                      dtQuizCurrentAnswered &&
                      option === dtQuizCurrentCorrectAnswer &&
                      dtQuizUserAnswers[dtQuizCurrentNode.quizId] !== option,
                  }"
                  @click="dtQuizSelectOption(option)"
                >
                  <span class="dt-quiz-option-label"
                    >{{ String.fromCharCode(65 + idx) }}.</span
                  >
                  <span class="dt-quiz-option-text" v-html="option"></span>
                </div>
              </div>
              <div
                class="dt-quiz-no-blank"
                v-else-if="dtQuizNodes.length === 0"
              >
                当前无已到期的测试题目。测试题目为包含 **填空答案**
                的节点内容、节点注释、笔记和概要。
              </div>
            </div>
            <div class="dt-quiz-bottom-bar" v-if="dtQuizNodes.length > 0">
              <button
                @click="dtQuizPrev"
                class="dt-btn dt-quiz-nav-btn"
                :disabled="dtQuizCurrentIndex <= 0"
              >
                上一题
              </button>
              <template v-if="dtQuizCurrentNode">
                <button
                  v-if="dtQuizCurrentNode.displayType !== 'choice'"
                  @click="dtQuizKnow"
                  class="dt-btn dt-quiz-know-btn"
                  :disabled="dtQuizCurrentAnswered"
                >
                  已会
                </button>
                <button
                  @click="dtQuizToggleAnswer"
                  class="dt-btn dt-quiz-toggle-btn"
                >
                  {{ dtQuizShowAnswer ? "隐藏答案" : "显示答案" }}
                </button>
                <div
                  class="dt-quiz-result-buttons"
                  v-if="dtQuizCurrentNode.displayType !== 'choice'"
                >
                  <button
                    @click="dtQuizDontKnow"
                    class="dt-btn dt-quiz-dontknow-btn"
                    :disabled="dtQuizCurrentAnswered"
                  >
                    不会
                  </button>
                </div>
              </template>
              <button
                @click="dtQuizNext"
                class="dt-btn dt-quiz-nav-btn"
                :disabled="
                  dtQuizCurrentIndex >= dtQuizNodes.length - 1 ||
                  !dtQuizCurrentAnswered
                "
              >
                下一题
              </button>
            </div>
            <!-- 测验设置弹窗 -->
            <div
              class="dt-edit-modal"
              v-if="dtIsQuizSettingsOpen"
              @click.self="dtCloseQuizSettings"
            >
              <div class="dt-edit-modal-content">
                <h3>测验设置</h3>
                <div style="padding: 20px 0; white-space: normal">
                  <p style="color: #606266; margin-bottom: 16px">
                    每道题目都有1-9级掌握程度。答对时掌握程度+1，答错时掌握程度重置为1。
                  </p>
                  <label
                    style="
                      display: flex;
                      align-items: center;
                      margin-bottom: 16px;
                      color: #303133;
                    "
                  >
                    <input
                      type="checkbox"
                      v-model="dtUseEbbinghaus"
                      style="margin-right: 8px"
                      @change="dtOnQuizSettingChange"
                    />
                    使用艾宾浩斯记忆曲线来复习
                  </label>
                  <div style="margin-bottom: 16px">
                    <label
                      style="color: #606266; display: flex; align-items: center"
                    >
                      测试间隔天数：
                      <input
                        type="text"
                        v-model="dtEbbinghausIntervals"
                        style="
                          margin-left: 8px;
                          padding: 6px 10px;
                          border: 1px solid #dcdfe6;
                          border-radius: 4px;
                          width: 200px;
                        "
                      />
                    </label>
                    <p style="color: #909399; font-size: 12px; margin-top: 8px">
                      说明：按掌握程度从1到9的间隔天数，用空格分隔。掌握程度为1时用第1个值，为2时用第2个值，依次类推。
                    </p>
                  </div>
                  <label
                    style="
                      display: flex;
                      align-items: center;
                      margin-bottom: 16px;
                      color: #303133;
                    "
                  >
                    <input
                      type="checkbox"
                      v-model="dtShuffleQuestions"
                      style="margin-right: 8px"
                      @change="dtOnQuizSettingChange"
                    />
                    乱序
                  </label>
                  <div style="margin-bottom: 16px">
                    <div style="color: #303133; margin-bottom: 8px">
                      题型选择：
                    </div>
                    <label
                      style="
                        display: flex;
                        align-items: center;
                        margin-bottom: 6px;
                        color: #606266;
                      "
                    >
                      <input
                        type="radio"
                        v-model="dtQuestionType"
                        value="choice"
                        style="margin-right: 8px"
                        @change="dtOnQuestionTypeChange"
                      />
                      选择题
                    </label>
                    <label
                      style="display: flex; align-items: center; color: #606266"
                    >
                      <input
                        type="radio"
                        v-model="dtQuestionType"
                        value="fill"
                        style="margin-right: 8px"
                        @change="dtOnQuestionTypeChange"
                      />
                      填空题
                    </label>
                  </div>
                </div>
                <div class="dt-edit-modal-buttons">
                  <button
                    @click="dtResetAllMastery"
                    class="dt-btn dt-btn-danger"
                  >
                    重置
                  </button>
                  <button
                    @click="dtCloseQuizSettings"
                    class="dt-btn dt-btn-primary"
                  >
                    关闭
                  </button>
                </div>
              </div>
            </div>
          </div>

          <!-- 设置弹窗 -->
          <div class="dt-edit-modal" v-if="dtIsSettingsOpen">
            <div class="dt-edit-modal-content">
              <h3>设置</h3>
              <div style="overflow-y: auto">
                <div class="dt-settings-form">
                  <div class="dt-settings-item">
                    <label>默认字号：</label>
                    <input
                      type="number"
                      v-model.number="dtSettings.defaultFontSize"
                      min="10"
                      max="32"
                      class="dt-settings-input"
                    />
                    <span class="dt-settings-unit">px</span>
                  </div>
                  <div class="dt-settings-item">
                    <label>字体：</label>
                    <select
                      v-model="dtSettings.defaultFontFamily"
                      class="dt-settings-input"
                    >
                      <option value="Microsoft YaHei">微软雅黑</option>
                      <option value="SimSun">宋体</option>
                      <option value="SimHei">黑体</option>
                      <option value="KaiTi">楷体</option>
                      <option value="Arial">Arial</option>
                      <option value="Times New Roman">Times New Roman</option>
                    </select>
                  </div>
                  <div class="dt-settings-item">
                    <label>节点自动调整时最大宽度：</label>
                    <input
                      type="number"
                      v-model.number="dtSettings.maxNodeWidth"
                      min="4"
                      max="30"
                      class="dt-settings-input"
                    />
                    <span class="dt-settings-unit">em</span>
                  </div>
                  <div class="dt-settings-item">
                    <label>节点自动调整时最大高度：</label>
                    <input
                      type="number"
                      v-model.number="dtSettings.maxNodeHeight"
                      min="4"
                      max="30"
                      class="dt-settings-input"
                    />
                    <span class="dt-settings-unit">em</span>
                  </div>
                  <div class="dt-settings-item">
                    <label>父子节点间距：</label>
                    <input
                      type="number"
                      v-model.number="dtSettings.levelGap"
                      min="50"
                      max="400"
                      class="dt-settings-input"
                    />
                    <span class="dt-settings-unit">px</span>
                  </div>
                  <div class="dt-settings-item">
                    <label>{{
                      dtSettings.expandDirection === "vertical"
                        ? "节点水平间距："
                        : "节点垂直间距："
                    }}</label>
                    <input
                      type="number"
                      v-model.number="dtSettings.nodeGap"
                      min="5"
                      max="100"
                      class="dt-settings-input"
                    />
                    <span class="dt-settings-unit">px</span>
                  </div>
                  <div class="dt-settings-item">
                    <label>连线样式：</label>
                    <select
                      v-model="dtSettings.lineStyle"
                      class="dt-settings-input"
                    >
                      <option value="diverge">折线</option>
                      <option value="straight">直线</option>
                      <option value="curve">曲线</option>
                    </select>
                  </div>
                  <div class="dt-settings-item">
                    <label>展开方向：</label>
                    <select
                      v-model="dtSettings.expandDirection"
                      class="dt-settings-input"
                    >
                      <option value="horizontal">水平</option>
                      <option value="vertical">垂直</option>
                      <option value="both">双侧</option>
                    </select>
                  </div>
                  <div class="dt-settings-item">
                    <label>显示边框：</label>
                    <input
                      type="checkbox"
                      v-model="dtSettings.showBorder"
                      class="dt-settings-checkbox"
                    />
                  </div>
                  <div class="dt-settings-item">
                    <label>主题：</label>
                    <select
                      v-model="dtSettings.theme"
                      class="dt-settings-input"
                    >
                      <option value="default">默认主题</option>
                      <option value="light">白天主题</option>
                      <option value="dark">黑夜主题</option>
                      <option value="clearview">清晰主题</option>
                      <option value="eyecare">护眼主题</option>
                    </select>
                  </div>
                  <div class="dt-settings-divider"></div>
                  <div class="dt-settings-item">
                    <label>朗读语言：</label>
                    <select
                      v-model="dtSettings.speechLang"
                      class="dt-settings-input"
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
                  <div class="dt-settings-item">
                    <label>发音人：</label>
                    <select
                      v-model="dtSettings.speechVoice"
                      class="dt-settings-input"
                    >
                      <option value="">系统默认</option>
                      <option
                        v-for="voice in dtFilteredSpeechVoices"
                        :key="voice.name"
                        :value="voice.name"
                      >
                        {{ voice.name }}
                      </option>
                    </select>
                    <button
                      @click="dtTestSpeechVoice"
                      class="dt-btn dt-btn-secondary"
                      title="测试发音"
                      style="margin-left: 8px; padding: 4px 8px"
                    >
                      🔊
                    </button>
                  </div>
                  <div class="dt-settings-item">
                    <label>朗读速度：</label>
                    <input
                      type="range"
                      v-model.number="dtSettings.speechRate"
                      min="0.5"
                      max="2"
                      step="0.1"
                      class="dt-settings-range"
                    />
                    <span
                      class="dt-settings-unit"
                      style="min-width: 40px; text-align: right"
                      >{{ dtSettings.speechRate }}x</span
                    >
                  </div>
                </div>
                <div class="dt-settings-tips">
                  本思维导图的节点内容、节点注释、笔记、概要都支持富文本(文本、图片、待办列表、表格、链接等)。并可插入**填空答案**变为可测试的填空题。
                </div>
              </div>
              <div class="dt-edit-modal-buttons">
                <button
                  @click="dtResetSettings"
                  class="dt-btn dt-btn-secondary"
                >
                  重置
                </button>
                <button @click="dtCloseSettings" class="dt-btn dt-btn-primary">
                  确定
                </button>
              </div>
            </div>
          </div>
          <!-- 搜索弹窗 -->
          <div class="dt-edit-modal" v-if="dtIsSearchOpen">
            <div class="dt-edit-modal-content dt-search-modal">
              <h3>搜索节点</h3>
              <div class="dt-search-input-wrapper">
                <input
                  type="text"
                  v-model="dtSearchKeyword"
                  placeholder="输入关键词搜索..."
                  class="dt-search-input"
                  @input="dtPerformSearch"
                  ref="dtSearchInput"
                />
                <span class="dt-search-count" v-if="dtSearchResults.length > 0">
                  找到 {{ dtSearchResults.length }} 个结果
                </span>
              </div>
              <div class="dt-search-filter">
                <label class="dt-checkbox-label">
                  <input
                    type="checkbox"
                    v-model="dtSearchMasteryEnabled"
                    @change="dtPerformSearch"
                  />
                  仅显示掌握程度为
                  <input
                    type="number"
                    v-model.number="dtSearchMasteryMin"
                    min="1"
                    max="9"
                    class="dt-mastery-input"
                    @input="dtOnMasteryMinChange"
                  />
                  到
                  <input
                    type="number"
                    v-model.number="dtSearchMasteryMax"
                    min="1"
                    max="9"
                    class="dt-mastery-input"
                    @input="dtOnMasteryMaxChange"
                  />
                  级的节点
                </label>
              </div>
              <div class="dt-search-filter">
                <label class="dt-checkbox-label">
                  <input
                    type="checkbox"
                    v-model="dtSearchFavoritesOnly"
                    @change="dtPerformSearch"
                  />
                  仅显示收藏的节点
                </label>
              </div>
              <div class="dt-search-tags" v-if="dtAllTags.length > 0">
                <div class="dt-search-tags-title">按标签筛选：</div>
                <div class="dt-search-tags-list">
                  <span
                    v-for="(tag, ti) in dtAllTags"
                    :key="ti"
                    class="dt-search-tag-chip"
                    :class="{ 'dt-search-tag-active': dtSearchTag === tag }"
                    @click="dtToggleSearchTag(tag)"
                    >{{ tag }}</span
                  >
                </div>
              </div>
              <div class="dt-search-results" v-if="dtSearchResults.length > 0">
                <div
                  v-for="(result, index) in dtSearchResults"
                  :key="result.id"
                  class="dt-search-result-item"
                  @click="dtLocateNode(result)"
                >
                  <div class="dt-search-result-index">{{ index + 1 }}</div>
                  <div class="dt-search-result-content">
                    <div
                      class="dt-search-result-text"
                      v-html="ex(result.displayContent)"
                      @wheel.stop
                    ></div>
                    <div class="dt-search-result-level">
                      层级: {{ result.level }}
                    </div>
                  </div>
                </div>
              </div>
              <div
                class="dt-search-empty"
                v-else-if="
                  (dtSearchKeyword ||
                    dtSearchTag ||
                    dtSearchFavoritesOnly ||
                    dtSearchMasteryEnabled) &&
                  dtSearchResults.length === 0
                "
              >
                未找到匹配的节点
              </div>
              <div class="dt-edit-modal-buttons">
                <button @click="dtResetSearch" class="dt-btn dt-btn-secondary">
                  重置
                </button>
                <button @click="dtCloseSearch" class="dt-btn dt-btn-secondary">
                  关闭
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- 导入弹窗（全局） -->
        <div class="dt-edit-modal" v-if="dtIsImportOpen">
          <div class="dt-edit-modal-content">
            <h3>导入思维导图</h3>
            <div class="dt-import-warning">
              ⚠️
              导入后将覆盖掉本页面的全部导图数据，不影响错题本中的导图数据。请提前备份本页导图文件PDJ-Mindmap.json。
            </div>
            <div class="dt-import-options">
              <div class="dt-import-item" @click="dtTriggerMindMapJSONImport">
                <div class="dt-import-icon">💾</div>
                <div class="dt-import-info">
                  <h4>pdj-MindMap (.json)</h4>
                  <p>
                    导入完整备份，包含所有思维导图数据。(只能导入从本页导出功能得到的json文件，不能导入错题本的json备份文件。)
                  </p>
                </div>
              </div>
              <div class="dt-import-item" @click="dtTriggerMarkdownImport">
                <div class="dt-import-icon">📝</div>
                <div class="dt-import-info">
                  <h4>Markdown (.md)</h4>
                  <p>支持从 Notion、Obsidian 等笔记软件导入</p>
                </div>
              </div>
            </div>
            <input
              ref="dtImportFileInput"
              type="file"
              accept=".md"
              class="dt-file-input"
              @change="dtHandleMarkdownImport"
            />
            <input
              ref="dtMindMapJSONInput"
              type="file"
              accept=".json"
              class="dt-file-input"
              @change="dtHandleMindMapJSONImport"
            />
            <div class="dt-edit-modal-buttons">
              <button @click="dtCloseImport" class="dt-btn dt-btn-secondary">
                取消
              </button>
            </div>
          </div>
        </div>

        <!-- 导出弹窗（全局） -->
        <div class="dt-edit-modal" v-if="dtIsExportOpen">
          <div class="dt-edit-modal-content">
            <h3>导出思维导图</h3>
            <div class="dt-export-options">
              <div class="dt-export-item" @click="dtExportMindMapJSON">
                <div class="dt-export-icon">💾</div>
                <div class="dt-export-info">
                  <h4>pdj-MindMap (.json)</h4>
                  <p>完整备份格式，包含所有思维导图数据，可用于迁移和恢复</p>
                </div>
              </div>
              <div class="dt-export-item" @click="dtExportHTML">
                <div class="dt-export-icon">📄</div>
                <div class="dt-export-info">
                  <h4>HTML 大纲</h4>
                  <p>竖向排列，保留展开收起功能，可下载附件，离线使用</p>
                </div>
              </div>
              <div class="dt-export-item" @click="dtExportPDF">
                <div class="dt-export-icon">📑</div>
                <div class="dt-export-info">
                  <h4>PDF 文档</h4>
                  <p>全展开状态，适合打印和分享</p>
                </div>
              </div>
              <div class="dt-export-item" @click="dtExportPNG">
                <div class="dt-export-icon">🖼️</div>
                <div class="dt-export-info">
                  <h4>PNG 图片</h4>
                  <p>全展开状态，高清图片格式</p>
                </div>
              </div>
              <div class="dt-export-item" @click="dtExportMarkdown">
                <div class="dt-export-icon">📝</div>
                <div class="dt-export-info">
                  <h4>Markdown (.md)</h4>
                  <p>
                    通用格式，支持 Notion、Obsidian、Typora
                    等笔记软件和xmind等思维导图软件
                  </p>
                </div>
              </div>
            </div>
            <div class="dt-edit-modal-buttons">
              <button @click="dtCloseExport" class="dt-btn dt-btn-secondary">
                关闭
              </button>
            </div>
          </div>
        </div>
        <!-- AI生成思维导图弹窗（全局） -->
        <div class="dt-edit-modal" v-if="dtIsAiModalOpen">
          <div class="dt-edit-modal-content">
            <div class="dt-modal-header">
              <h3>使用豆包AI生成思维导图：</h3>
              <span class="dt-ai-warning"
                >当前思维导图将被替换，请提前备份</span
              >
            </div>
            <div class="dt-ai-form">
              <div class="dt-ai-form-item">
                <textarea
                  v-model="dtAiInputText"
                  class="dt-ai-input-textarea"
                  placeholder="请输入要总结的内容，或导图主题"
                  rows="4"
                ></textarea>
              </div>
              <div class="dt-ai-form-item">
                <label>火山方舟 API Key：</label>
                <input
                  type="password"
                  v-model="dtAiApiKey"
                  autocomplete="off"
                  class="dt-ai-input"
                  placeholder="形如：ark-08eead92-xxx..."
                />
              </div>
              <div class="dt-ai-form-item">
                <label>Endpoint ID：</label>
                <input
                  type="text"
                  v-model="dtAiEndpointId"
                  class="dt-ai-input"
                  placeholder="形如：doubao-seed-2-0-lite-260428"
                />
              </div>
              <div v-if="!dtAiIsGenerating" style="color: #303133">
                <span
                  >*请询问豆包如何获取火山方舟 API Key及Endpoint
                  ID；无法获取时，可在豆包客户端生成导图内容后手动录入。doubao-seed-2-0-lite、doubao-seed-2-0-pro均单独享有新人一次性
                  50 万 token 免费额度。</span
                >
              </div>
            </div>
            <div v-if="dtAiIsGenerating" class="dt-ai-loading">
              <div class="dt-ai-loading-spinner"></div>
              <span>正在生成思维导图...</span>
            </div>
            <div class="dt-edit-modal-buttons">
              <button @click="dtCloseAiModal" class="dt-btn dt-btn-secondary">
                取消
              </button>
              <button
                @click="dtGenerateMindMapWithAi"
                class="dt-btn dt-btn-primary"
                :disabled="dtAiIsGenerating || !dtAiInputText.trim()"
              >
                确认
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 图片查看器模态框 -->
    <div
      v-if="showImageViewer"
      @mousedown.stop
      @mousemove.stop
      @mouseup.stop
      @click.stop
      @touchstart.stop
      @touchmove.stop
      @touchend.stop
      style="position: fixed; inset: 0; z-index: 8998"
    >
      <vue-easy-lightbox
        :visible="showImageViewer"
        :imgs="lightboxImgsFinal"
        :index="0"
        @hide="closeImageViewer"
        :mask-closable="true"
        :moveDisabled="false"
        :zoomScale="0.2"
        :rotate-disabled="false"
        :min-zoom-scale="0.2"
        :max-zoom-scale="10"
        :transition-time="0"
        :zoom-speed="1"
      >
      </vue-easy-lightbox>
    </div>

    <!-- 题目编辑弹窗 -->
    <div class="modal" v-if="showQuestionEditor">
      <div
        class="modal-content"
        style="height: 95vh; display: flex; flex-direction: column"
        :style="{ width: isMobile ? '100%' : '68%' }"
      >
        <div
          style="
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
          "
        >
          <h3>
            {{
              editAnswer == 2 || editAnswer == 12
                ? "编辑答案"
                : editAnswer == 3 || editAnswer == 13
                ? "编辑解析"
                : editAnswer == 4 || editAnswer == 14
                ? "编辑题卡题目"
                : editAnswer == 32
                ? "编辑节点注释"
                : editAnswer == 31
                ? "编辑节点内容"
                : editAnswer == 33
                ? "编辑笔记"
                : "编辑"
            }}
          </h3>
          <span
            class="close-btn"
            @click="closeQuestionEditor"
            style="font-size: 24px; cursor: pointer"
            >×</span
          >
        </div>

        <div
          style="
            flex: 1;
            display: flex;
            flex-direction: column;
            border: 1px solid #ccc;
            height: 81%;
          "
        >
          <!-- 工具栏 -->
          <Toolbar
            style="border-bottom: 1px solid #ccc"
            :editor="editorQuestion"
            mode="simple"
            :defaultConfig="toolbarConfig"
          />
          <!-- 编辑器 -->
          <Editor
            style="height: calc(100% - 40px); overflow-y: auto"
            :editor="editorQuestion"
            mode="simple"
            v-model.lazy="editingQuestionContent"
            :defaultConfig="editorConfigQuestion"
            @onCreated="onCreatedQuestionEditor"
          />
        </div>

        <div
          style="
            text-align: right;
            margin-top: 15px;
            padding-top: 15px;
            border-top: 1px solid #eee;
          "
        >
          <button
            @click="showQuestionEditorHelp = true"
            class="cancel-btn"
            style="margin-right: 10px"
          >
            帮助
          </button>
          <button
            @click="closeQuestionEditor"
            class="cancel-btn"
            style="margin-right: 10px"
          >
            取消
          </button>
          <button @click="saveQuestionEditor" class="save-btn">保存</button>
        </div>
      </div>
    </div>

    <div class="modal" v-if="showQuestionEditorHelp" style="z-index: 2500">
      <div class="modal-content">
        <h3>帮助</h3>
        <div style="margin: 15px 0; line-height: 1.8">
          <p>
            **填空答案**：可迅速将 填空答案
            变成填空题，单击可切换显示和隐藏答案。可直接选中 填空答案 部分，点击
            **A**按钮，迅速生成填空题目。此题目也将用作测试中的题卡。
          </p>
          <p>##题号##：如##1##，可在此处插入链接，点击后显示此题号的题目。</p>
          <p>
            $$关联内容$$ 或
            $关联内容$：仅用于思维导图中的节点注释内，可在具有相同的关联内容的两个节点间建立关联线。$关联内容$
            表无箭头；$$关联内容$$ 表有箭头。
          </p>
        </div>
        <div style="text-align: right">
          <button @click="showQuestionEditorHelp = false" class="save-btn">
            关闭
          </button>
        </div>
      </div>
    </div>

    <div v-if="msg" class="mm-toast">{{ msg }}</div>
  </div>
</template>

<script>
import { mapState } from "vuex";
import { files as api } from "@/api";
import * as auth from "@/utils/auth";
import localforage from "localforage";
import VueEasyLightbox from "vue-easy-lightbox";
import { Editor, Toolbar } from "@wangeditor/editor-for-vue";
import { Boot } from "@wangeditor/editor";
import AudioClips from "./AudioClips.vue";

export default {
  name: "mindmap",
  props: {
    // 嵌入到错题本时使用：数据由父组件（错题本备份）统一管理，
    // 本组件只负责编辑并通过事件回传，不再自行读写 PDJ-Mindmap.json。
    embedded: {
      type: Boolean,
      default: false,
    },
    initialMindMaps: {
      type: Array,
      default: null,
    },
  },
  components: {
    VueEasyLightbox,
    Editor,
    Toolbar,
    AudioClips,
  },
  data() {
    return {
      lastTouchEnd: 0,
      dtCurrentPage: "home",
      dtCurrentMindMapIndex: -1,
      dtLastOpenedIndex: -1,
      dtCurrentMindMapName: "",
      dtIsEditingName: false,
      // 所有思维导图数据
      dtMindMaps: [],
      // 当前思维导图的节点数据
      dtNodes: [],
      dtLines: [],
      dtPaths: [],
      dtSelectedNode: null,
      dtContainerWidth: 0,
      dtContainerHeight: 0,
      dtCanvasWidth: 2000,
      dtCanvasHeight: 2000,
      dtScale: 1,
      dtCanvasReady: false,
      dtMinScale: 0.1,
      dtMaxScale: 50,
      dtChildCount: {},
      dtCollapsedNodes: [],
      // 视图模式: mindmap | outline
      dtViewMode: "mindmap",
      // 撤销重做相关
      dtUndoStack: [],
      dtRedoStack: [],
      // 拖拽相关
      dtIsDragging: false,
      dtDragStartX: 0,
      dtDragStartY: 0,
      dtOffsetX: 0,
      dtOffsetY: 0,
      // resize 相关
      dtIsResizing: false,
      dtResizeNode: null,
      dtResizeStartX: 0,
      dtResizeStartY: 0,
      dtResizeStartWidth: 0,
      dtResizeStartHeight: 0,
      // 编辑相关
      dtEditingNode: null,
      dtEditingContent: "",
      // 注释编辑相关
      dtEditingDescriptionNode: null,
      dtEditingDescription: "",
      // 注释查看弹窗
      dtIsDescriptionViewOpen: false,
      dtCurrentDescriptionNode: null,
      // 附件相关
      dtIsAttachmentListOpen: false,
      dtCurrentAttachmentNode: null,
      // 标签相关
      dtIsTagEditorOpen: false,
      dtTagEditorNode: null,
      dtTagEditorContent: "",
      // 概要相关
      dtSummaries: [],
      dtSummaryLines: [],
      dtIsSummaryEditorOpen: false,
      dtSummaryStartNode: null,
      dtSummaryStartNodeId: "",
      dtSummaryEndNodeId: "",
      dtSummaryContent: "",
      dtSummaryEditingId: null,
      // 朗读相关
      dtIsSpeaking: false,
      dtSpeechUtterance: null,
      dtSpeechTimer: null,
      dtSpeechAutoPaused: false,
      dtSpeechEpoch: 0,
      dtSpeechNodes: [],
      dtSpeechCurrentNodeIndex: -1,
      dtIsSpeechOverlayOpen: false,
      dtIsSpeechPaused: false,
      dtSpeechAutoPause: false,
      dtSpeechVoices: [],
      dtSearchMasteryEnabled: false,
      dtSearchMasteryMin: 1,
      dtSearchMasteryMax: 9,
      // 测验模式相关
      dtIsQuizMode: false,
      dtQuizNodes: [],
      dtQuizCurrentIndex: 0,
      dtQuizShowAnswer: false,
      dtIsQuizSettingsOpen: false,
      dtQuizAnswered: [],
      dtUseEbbinghaus: true,
      dtEbbinghausIntervals: "0 1 2 4 7 12 19 28",
      dtShuffleQuestions: false,
      dtQuestionType: "fill",
      dtMasteryLevelAnimating: "",
      dtQuizUserAnswers: {},
      dtAllBlankAnswers: [],
      // 全屏相关
      dtIsFullscreen: false,
      // 设置相关
      dtIsSettingsOpen: false,
      dtSettings: {
        defaultFontSize: 14,
        defaultFontFamily: "Microsoft YaHei",
        maxNodeWidth: 20,
        maxNodeHeight: 15,
        levelGap: 100,
        nodeGap: 60,
        lineStyle: "diverge",
        expandDirection: "horizontal",
        theme: "default",
        showBorder: true,
        speechLang: "zh-CN",
        speechRate: 1,
        speechVoice: "",
      },
      // 搜索相关
      dtIsSearchOpen: false,
      dtSearchKeyword: "",
      dtSearchResults: [],
      dtSearchFavoritesOnly: false,
      dtSearchTag: "",
      dtSelectedTag: "",
      dtTagPanelCollapsed: true,
      // 导出相关
      dtIsExportOpen: false,
      // 导入相关
      dtIsImportOpen: false,
      // 节点拖拽相关
      dtIsNodeDragging: false,
      dtDragNode: null,
      dtNodeDragStartX: 0,
      dtNodeDragStartY: 0,
      dtDragStartNodeX: 0,
      dtDragStartNodeY: 0,
      dtTargetNode: null,
      dtDropZoneType: null, // 'sibling' | 'child'
      dtDragChildOffsets: null, // 拖拽时子节点的初始偏移记录
      dtDragStartSide: null, // 拖拽开始时一级节点的侧信息（双侧布局用
      // 双指缩放相关
      dtTouchStartDistance: 0,
      dtTouchStartScale: 1,
      // 性能优化相关
      dtUpdatePositionsPending: false,
      // 画布坐标偏移（由 dtUpdateCanvasSize 的负坐标修正产生）
      dtCanvasOffsetX: 0,
      dtCanvasOffsetY: 0,
      // 笔记相关
      dtNoteNode: null,
      dtNoteCollapsed: true,
      // 录音归属：node（当前选中节点）| note（笔记）
      dtAudioTargetKind: "node",
      // 录音目标对象，录音期间锁定，避免中途切换选中导致存错节点
      dtRecordTarget: null,
      // 导航栏下方的“录音中...”提示
      dtRecordingHint: false,
      // 填空答案显示控制
      dtShowAllBlanks: false,
      onOffline: Number(window.localStorage.getItem("isOffline")) == 1,
      editAnswer: 0,
      msg: "",
      showQuestionEditor: false,
      showQuestionEditorHelp: false,
      editingQuestionContent: "",
      editingOriginalTextId: null,
      currentEditingTestIndex: -1,
      editorQuestion: null,
      onOff: false,
      timeOutId1: null,
      lightboxImgsFinal: null,
      toolbarConfig: {
        excludeKeys: ["uploadVideo", "fullScreen", "insertVideo"],
        insertKeys: {
          index: 0,
          // 题号按钮仅在错题本嵌入模式下显示；独立页面不注册到工具栏
          keys: this.embedded
            ? ["myBlank", "myQ", "myMenu", "divider", "fontSize"]
            : ["myBlank", "myMenu", "divider", "fontSize"],
        },
      },
      editorConfigQuestion: {
        placeholder: "请输入...",
        MENU_CONF: {
          uploadImage: {
            fieldName: "your-fileName",
            base64LimitSize: 100 * 1024 * 1024,
          },
          fontSize: {
            fontSizeList: [
              "12px",
              "14px",
              "16px",
              "18px",
              "24px",
              "30px",
              "36px",
              "48px",
            ],
          },
        },
      },
      currentView: "mindMaps",
      editor: null,
      editorConfig: {
        placeholder: "请输入...",
        MENU_CONF: {
          uploadImage: {
            fieldName: "your-fileName",
            base64LimitSize: 100 * 1024 * 1024,
          },
          fontSize: {
            fontSizeList: [
              "12px",
              "14px",
              "16px",
              "18px",
              "24px",
              "30px",
              "36px",
              "48px",
            ],
          },
        },
      },
      showImageViewer: false,
      cardImageClickTimer: null,
      cardImageClickCount: 0,
      dtIsAiModalOpen: false,
      dtAiInputText: "",
      dtAiApiKey: "",
      dtAiEndpointId: "",
      dtAiIsGenerating: false,
      // 思维导图组件补充字段
      hasRegisteredMenu: false,
      dtIsPinch: false,
      dtLastPinchCenter: null,
      serverSyncTimer: null,
      dtPendingAnchorNodeId: null,
      _dtIsDestroyed: false,
      _dtHydrating: false,
      _dtSyncInFlight: null,
      _dtSyncRequestedDuringFlight: false,
    };
  },
  computed: {
    ...mapState(["user"]),
    dtVisibleNodes() {
      return this.dtNodes.filter((node) => !this.dtIsNodeHidden(node));
    },
    dtFilteredLines() {
      return this.dtLines.filter((line) => line.type !== "curve");
    },
    dtConnectionLines() {
      const connections = [];
      const defaultNodeWidth = 120;
      const defaultNodeHeight = 40;
      const getNodeWidth = (node) => node.width || defaultNodeWidth;
      const getNodeHeight = (node) => node.height || defaultNodeHeight;

      // 收集所有带包裹符号的节点
      // 匹配规则：$文本$ 不显示箭头，$$文本$$ 显示箭头
      // groups[key] = [{node, key, prefix, suffix}, ...]
      const groups = {};
      this.dtNodes.forEach((node) => {
        if (!node.description) return;

        // 使用两个独立的正则分别匹配 $$...$$ 和 $...$
        // 先匹配 $$...$$ 格式
        let regex = /\$\$([^$]+)\$\$/g;
        let match;
        while ((match = regex.exec(node.description)) !== null) {
          const key = match[1]; // $$之间的文本
          if (!groups[key]) {
            groups[key] = [];
          }
          groups[key].push({ node, key, prefix: "$$", suffix: "$$" });
        }

        // 再匹配 $...$ 格式（需要排除已被 $$...$$ 匹配的部分）
        regex = /\$([^$]+)\$/g;
        const doubleDollarRanges = [];
        // 重新执行以获取 $$...$$ 的范围
        regex = /\$\$([^$]+)\$\$/g;
        while ((match = regex.exec(node.description)) !== null) {
          doubleDollarRanges.push({
            start: match.index,
            end: match.index + match[0].length,
          });
        }

        regex = /\$([^$]+)\$/g;
        while ((match = regex.exec(node.description)) !== null) {
          const matchStart = match.index;
          const matchEnd = matchStart + match[0].length;
          // 检查是否与 $$...$$ 范围重叠
          const isOverlapping = doubleDollarRanges.some(
            (range) =>
              (matchStart >= range.start && matchStart < range.end) ||
              (matchEnd > range.start && matchEnd <= range.end)
          );
          if (isOverlapping) continue;

          const key = match[1];
          if (!groups[key]) {
            groups[key] = [];
          }
          groups[key].push({ node, key, prefix: "$", suffix: "$" });
        }
      });

      // 对每组中超过1个节点的，只取前两个节点绘制关联线
      Object.keys(groups).forEach((key) => {
        const nodes = groups[key];
        if (nodes.length < 2) return;
        const nodeInfoA = nodes[0];
        const nodeInfoB = nodes[1];
        const nodeA = nodeInfoA.node;
        const nodeB = nodeInfoB.node;

        // 计算两个节点的中心点
        const cx1 = nodeA.x + getNodeWidth(nodeA) / 2;
        const cy1 = nodeA.y + getNodeHeight(nodeA) / 2;
        const cx2 = nodeB.x + getNodeWidth(nodeB) / 2;
        const cy2 = nodeB.y + getNodeHeight(nodeB) / 2;

        // 计算从节点A到节点B的角度
        const angle1 = Math.atan2(cy2 - cy1, cx2 - cx1);
        const angle2 = Math.atan2(cy1 - cy2, cx1 - cx2);

        // 计算节点边缘上的连接点
        const w1 = getNodeWidth(nodeA);
        const h1 = getNodeHeight(nodeA);
        const w2 = getNodeWidth(nodeB);
        const h2 = getNodeHeight(nodeB);

        const dx1 = Math.cos(angle1);
        const dy1 = Math.sin(angle1);
        const dx2 = Math.cos(angle2);
        const dy2 = Math.sin(angle2);

        const dist1 = Math.min(
          w1 / 2 / Math.abs(dx1) || Infinity,
          h1 / 2 / Math.abs(dy1) || Infinity
        );
        const dist2 = Math.min(
          w2 / 2 / Math.abs(dx2) || Infinity,
          h2 / 2 / Math.abs(dy2) || Infinity
        );

        const x1 = cx1 + dx1 * dist1;
        const y1 = cy1 + dy1 * dist1;
        const x2 = cx2 + dx2 * dist2;
        const y2 = cy2 + dy2 * dist2;

        connections.push({
          id: `conn-${key}`,
          x1,
          y1,
          x2,
          y2,
          // 记录每个端点的包裹符号类型，用于决定是否显示箭头
          // '$' 表示该端点不显示箭头，'$$' 表示显示箭头
          end1Prefix: nodeInfoA.prefix,
          end1Suffix: nodeInfoA.suffix,
          end2Prefix: nodeInfoB.prefix,
          end2Suffix: nodeInfoB.suffix,
        });
      });

      return connections;
    },
    dtRootNodesCount() {
      return this.dtNodes.filter((n) => n.level === 1).length;
    },
    dtIsRealNodeSelected() {
      return (
        this.dtSelectedNode && !this.dtSelectedNode.id.startsWith("summary_")
      );
    },
    // 录音按钮当前写入音频的对象：笔记或选中节点
    dtAudioTarget() {
      if (this.dtAudioTargetKind === "note" && this.dtNoteNode) {
        return this.dtNoteNode;
      }
      return this.dtSelectedNode;
    },
    dtQuizCurrentNode() {
      if (this.dtQuizNodes.length === 0) return null;
      return this.dtQuizNodes[this.dtQuizCurrentIndex] || null;
    },
    dtQuizCurrentAnswered() {
      if (!this.dtQuizCurrentNode) return false;
      return this.dtQuizAnswered.includes(this.dtQuizCurrentNode.quizId);
    },
    dtQuizCurrentMasteryLevel() {
      if (!this.dtQuizCurrentNode) return "-";
      const quizItem = this.dtQuizCurrentNode;
      const node = quizItem.node;
      if (quizItem.quizType === "nodeDescription") {
        return node.descriptionMastery ? node.descriptionMastery.level : "-";
      } else {
        return node.masteryLevel ? node.masteryLevel.level : "-";
      }
    },
    dtQuizCurrentTitle() {
      if (!this.dtQuizCurrentNode) return "";
      const quizItem = this.dtQuizCurrentNode;
      const node = quizItem.node;
      switch (quizItem.quizType) {
        case "nodeContent":
          return node.id;
        case "nodeDescription":
          return node.id + " 注释";
        case "note":
          return "笔记";
        case "summary":
          return "概要";
        default:
          return node.id;
      }
    },
    dtQuizCurrentCorrectAnswer() {
      if (!this.dtQuizCurrentNode) return "";
      const quizItem = this.dtQuizCurrentNode;
      const regex = /[＊*]{2}([^＊*]+)[＊*]{2}/g;
      const answers = [];
      let match;
      let content = "";
      switch (quizItem.quizType) {
        case "nodeContent":
          content = quizItem.node.content;
          break;
        case "nodeDescription":
          content = quizItem.node.description;
          break;
        case "note":
          content = this.dtNoteNode?.content || "";
          break;
        case "summary":
          content = quizItem.node.content;
          break;
        default:
          content = quizItem.content;
      }
      regex.lastIndex = 0;
      while ((match = regex.exec(content)) !== null) {
        answers.push(match[1]);
      }
      return answers.join(" / ");
    },
    dtQuizIsChoiceCorrect() {
      if (!this.dtQuizCurrentNode) return false;
      const quizItem = this.dtQuizCurrentNode;
      const userAnswer = this.dtQuizUserAnswers[quizItem.quizId];
      if (!userAnswer) return false;
      return userAnswer === this.dtQuizCurrentCorrectAnswer;
    },
    dtQuizContent() {
      if (!this.dtQuizCurrentNode) return "";
      const quizItem = this.dtQuizCurrentNode;
      const regex = /[＊*]{2}([^＊*]+)[＊*]{2}/g;
      let content = "";
      switch (quizItem.quizType) {
        case "nodeContent":
          content = quizItem.node.content;
          break;
        case "nodeDescription":
          content = quizItem.node.description;
          break;
        case "note":
          content = this.dtNoteNode?.content || "";
          break;
        case "summary":
          content = quizItem.node.content;
          break;
        default:
          content = quizItem.content;
      }

      const showAnswer =
        this.dtQuizShowAnswer ||
        (quizItem.displayType === "choice" &&
          this.dtQuizUserAnswers[quizItem.quizId]);

      if (!showAnswer) {
        content = content.replace(regex, (match, answer) => {
          return `<span class="dt-blank">${this.dtEscapeHtml(answer)}</span>`;
        });
      } else {
        content = content.replace(regex, (match, answer) => {
          return `<span class="dt-blank dt-blank-show">${this.dtEscapeHtml(answer)}</span>`;
        });
      }
      // 如果是节点内容题，且已显示答案，且节点有注释，则追加显示注释内容
      if (showAnswer && quizItem.quizType === "nodeContent") {
        const node = quizItem.node;
        if (node.description) {
          let descContent = node.description;
          descContent = descContent.replace(regex, (match, answer) => {
            return `<span class="dt-blank dt-blank-show">${this.dtEscapeHtml(answer)}</span>`;
          });
          content += `<div class="dt-quiz-description"><div class="dt-quiz-desc-label">注释：</div><div class="dt-quiz-desc-content">${descContent}</div></div>`;
        }
      }
      return content;
    },
    dtIsAllExpanded() {
      return this.dtCollapsedNodes.length === 0;
    },
    dtIsAllCollapsed() {
      const nonRootNodes = this.dtNodes.filter((n) => n.level > 1);
      return nonRootNodes.every((n) => this.dtCollapsedNodes.includes(n.id));
    },
    dtOutlineNodes() {
      const visibleNodes = this.dtNodes.filter(
        (node) => !this.dtIsNodeHidden(node)
      );
      const sortedNodes = [];
      const rootNodes = visibleNodes.filter((n) => n.level === 1);
      const sortedRoots = [...rootNodes].sort((a, b) =>
        a.id.localeCompare(b.id, undefined, { numeric: true })
      );
      const buildTree = (parentId) => {
        const children = visibleNodes
          .filter((n) => n.parentId === parentId)
          .sort((a, b) =>
            a.id.localeCompare(b.id, undefined, { numeric: true })
          );
        children.forEach((child) => {
          sortedNodes.push(child);
          buildTree(child.id);
        });
      };
      sortedRoots.forEach((root) => {
        sortedNodes.push(root);
        buildTree(root.id);
      });
      return sortedNodes;
    },
    dtNodeLevelNumbers() {
      const levelNumbers = {};
      const rootNodes = this.dtNodes.filter((n) => n.level === 1);
      rootNodes.forEach((root, rootIndex) => {
        levelNumbers[root.id] = null;
        const assignLevelNumber = (parentId, parentNumber, level) => {
          const children = this.dtNodes
            .filter((n) => n.parentId === parentId)
            .sort((a, b) =>
              a.id.localeCompare(b.id, undefined, { numeric: true })
            );
          children.forEach((child, index) => {
            const currentNumber =
              level === 1 ? String(index + 1) : `${parentNumber}.${index + 1}`;
            levelNumbers[child.id] = currentNumber;
            assignLevelNumber(child.id, currentNumber, level + 1);
          });
        };
        assignLevelNumber(root.id, String(rootIndex + 1), 1);
      });
      return levelNumbers;
    },
    dtAllTags() {
      const allTags = new Set();
      this.dtNodes.forEach((node) => {
        if (node.tags && Array.isArray(node.tags)) {
          node.tags.forEach((tag) => {
            if (tag && tag.trim()) allTags.add(tag.trim());
          });
        }
      });
      return Array.from(allTags).sort();
    },
    dtFavoriteCount() {
      return this.dtNodes.filter(
        (n) => n.isFavorite && !n.id.startsWith("summary_")
      ).length;
    },
    dtSummaryStartOptions() {
      if (!this.dtSummaryStartNode) return [];
      const parentId = this.dtSummaryStartNode.parentId;
      if (!parentId) return [];
      const siblings = this.dtNodes
        .filter((n) => n.parentId === parentId && !n.id.startsWith("summary_"))
        .sort((a, b) => a.y - b.y);
      return siblings;
    },
    dtSummarySiblingOptions() {
      if (!this.dtSummaryStartNodeId) return [];
      const startNode = this.dtNodes.find(
        (n) => n.id === this.dtSummaryStartNodeId
      );
      if (!startNode) return [];
      const parentId = startNode.parentId;
      if (!parentId) return [];
      const siblings = this.dtNodes
        .filter((n) => n.parentId === parentId && !n.id.startsWith("summary_"))
        .sort((a, b) => a.y - b.y);
      const startIdx = siblings.findIndex(
        (n) => n.id === this.dtSummaryStartNodeId
      );
      if (startIdx < 0) return [];
      return siblings.slice(startIdx + 1);
    },
    dtVisibleSummaries() {
      // 引用dtSelectedNode以触发Vue 2响应式更新
      void this.dtSelectedNode;
      return this.dtSummaries.filter((s) => {
        if (!s.startNodeId) return false;
        const startNode = this.dtNodes.find((n) => n.id === s.startNodeId);
        if (!startNode || this.dtIsNodeHidden(startNode)) return false;
        const endNodeId = s.endNodeId || s.startNodeId;
        const endNode = this.dtNodes.find((n) => n.id === endNodeId);
        if (!endNode || this.dtIsNodeHidden(endNode)) return false;
        return true;
      });
    },
    isMobile() {
      return window.innerWidth < 736;
    },
    dtFilteredSpeechVoices() {
      const lang = this.dtSettings.speechLang;
      if (!lang) return this.dtSpeechVoices;
      return this.dtSpeechVoices.filter((voice) => {
        return voice.lang.startsWith(lang.split("-")[0]);
      });
    },
  },
  watch: {
    dtMindMaps: {
      handler() {
        if (this._dtHydrating) return;
        if (this.embedded) {
          // 嵌入错题本时由父组件负责持久化到 mistakebook.json
          this.$emit(
            "update:mind-maps",
            JSON.parse(JSON.stringify(this.dtMindMaps))
          );
          return;
        }
        this.scheduleServerSync();
      },
      deep: true,
      immediate: false,
    },
    // 父组件导入备份 / 清空数据时推送新的导图数组
    initialMindMaps(list) {
      if (this.embedded && Array.isArray(list)) this.applyExternalMindMaps(list);
    },
    // 让父组件在导图编辑页时隐藏自己的顶栏（与独立页行为一致）
    dtCurrentPage(page) {
      if (this.embedded) this.$emit("page-change", page);
    },
    // 嵌入时同步“显示所有填空答案”，保持错题本原有渲染联动
    dtShowAllBlanks(flag) {
      if (this.embedded) this.$emit("blank-visibility", flag);
    },
    dtSelectedNode(node) {
      if (node) this.dtAudioTargetKind = "node";
    },
    dtAudioTarget(node) {
      const recorder = this.$refs.dtRecorder;
      if (recorder && recorder.isRecording) return;
      this.dtRecordTarget = node;
    },
    dtSettings: {
      handler() {
        if (!this.dtCanvasReady || this._dtHydrating) return;
        this.dtNodes.forEach((node) => {
          if (!node.isManualSize) this.dtAutoResizeNode(node);
        });
        this.dtUpdatePositions();
        this.dtSaveCurrentMindMap();
      },
      deep: true,
    },
  },
  mounted() {
    // 登录过期时直接访问本页：路由未配置 requiresAuth，页面壳会正常渲染但取不到数据。
    // 统一提示并退回登录页，避免出现空页面/空数据且无提示的静默失败。
    // 嵌入错题本时父组件已做登录校验，这里继续渲染。
    if (!this.user && !this.embedded) {
      this.notifyLoginExpired();
      return;
    }
    if (!this.embedded) document.body.classList.add("mindmap-page");
    document.addEventListener(
      "fullscreenchange",
      this.dtHandleFullscreenChange
    );
    document.addEventListener(
      "webkitfullscreenchange",
      this.dtHandleFullscreenChange
    );
    document.addEventListener(
      "msfullscreenchange",
      this.dtHandleFullscreenChange
    );
    window.addEventListener("resize", this.dtUpdateContainerSize);
    if (window.speechSynthesis) {
      this.dtLoadSpeechVoices();
      window.speechSynthesis.addEventListener(
        "voiceschanged",
        this.dtLoadSpeechVoices
      );
    }
    this.registerCustomMenu();
    // 禁用双击缩放（与错题本原有行为一致，具名注册便于销毁时移除）
    document.addEventListener("touchend", this.dtPreventDoubleTap, {
      passive: false,
    });
    this.$nextTick(() => {
      this.dtUpdateContainerSize();
    });
    if (this.embedded) {
      this.applyExternalMindMaps(this.initialMindMaps || []);
      this.$emit("page-change", this.dtCurrentPage);
      this.$emit("blank-visibility", this.dtShowAllBlanks);
    } else this.loadMindmapData();
  },
  beforeDestroy() {
    this._dtIsDestroyed = true;
    // 兜底清理可能残留的拖拽/缩放监听，避免组件销毁后仍响应 document 事件
    document.removeEventListener("mousemove", this.dtOnNodeDrag);
    document.removeEventListener("mouseup", this.dtEndNodeDrag);
    document.removeEventListener("touchmove", this.dtOnNodeDrag);
    document.removeEventListener("touchend", this.dtEndNodeDrag);
    document.removeEventListener("mousemove", this.dtOnResize);
    document.removeEventListener("mouseup", this.dtEndResize);
    document.removeEventListener("touchmove", this.dtOnResize);
    document.removeEventListener("touchend", this.dtEndResize);
    document.removeEventListener("mousemove", this.dtOnNoteResize);
    document.removeEventListener("mouseup", this.dtEndNoteResize);
    document.removeEventListener("touchmove", this.dtOnNoteResize);
    document.removeEventListener("touchend", this.dtEndNoteResize);
    document.removeEventListener("mousemove", this.dtOnSummaryResize);
    document.removeEventListener("mouseup", this.dtEndSummaryResize);
    document.removeEventListener("touchmove", this.dtOnSummaryResize);
    document.removeEventListener("touchend", this.dtEndSummaryResize);
    if (this._dtAiAbortController) {
      this._dtAiAbortController.abort();
      this._dtAiAbortController = null;
    }
    if (this.cardImageClickTimer) clearTimeout(this.cardImageClickTimer);
    if (this.timeOutId1) clearTimeout(this.timeOutId1);
    document.removeEventListener("touchend", this.dtPreventDoubleTap);
    window.removeEventListener("resize", this.dtUpdateContainerSize);
    document.body.classList.remove("mindmap-page");
    document.body.classList.remove("mistakebook-no-scroll");
    document.removeEventListener(
      "fullscreenchange",
      this.dtHandleFullscreenChange
    );
    document.removeEventListener(
      "webkitfullscreenchange",
      this.dtHandleFullscreenChange
    );
    document.removeEventListener(
      "msfullscreenchange",
      this.dtHandleFullscreenChange
    );
    if (window.speechSynthesis) {
      window.speechSynthesis.removeEventListener(
        "voiceschanged",
        this.dtLoadSpeechVoices
      );
      window.speechSynthesis.cancel();
    }
    if (this.dtSpeechTimer) clearTimeout(this.dtSpeechTimer);
    if (this.editorQuestion) {
      this.editorQuestion.destroy();
      this.editorQuestion = null;
    }
    if (this.editor) {
      this.editor.destroy();
      this.editor = null;
    }
    if (this.serverSyncTimer) clearTimeout(this.serverSyncTimer);
    if (this._mmToastTimer) clearTimeout(this._mmToastTimer);
  },
  methods: {
    // 登录状态过期提示：提示后清除登录态并跳转登录页
    notifyLoginExpired() {
      alert("登陆状态已过期，请重新登陆");
      auth.logout();
    },
    // 列表页面方法
    dtCreateNewMindMap() {
      const defaultName = "未命名导图";
      const newMindMap = {
        id: Date.now().toString(),
        name: defaultName,
        createdAt: new Date().toISOString(),
        nodes: [
          {
            id: "1",
            content: this.dtGetDefaultNodeContent(1),
            description: "",
            descriptionMastery: {
              level: 1,
              lastTestDate: this.dtLocalDate(),
            },
            level: 1,
            parentId: null,
            x: 0,
            y: 0,
            isFavorite: false,
            tags: [],
            audios: [],
            masteryLevel: {
              level: 1,
              lastTestDate: this.dtLocalDate(),
            },
          },
        ],
        childCount: { 1: 0 },
        settings: {
          defaultFontSize: 14,
          defaultFontFamily: "Microsoft YaHei",
          maxNodeWidth: 20,
          maxNodeHeight: 15,
          levelGap: 100,
          nodeGap: 60,
          lineStyle: "diverge",
          expandDirection: "horizontal",
          theme: "default",
          showBorder: true,
          bothSideLeftCount: null,
        },
      };
      this.dtMindMaps.push(newMindMap);
      this.dtOpenMindMap(this.dtMindMaps.length - 1);
    },
    dtOpenMindMap(index, skipSave = false) {
      if (
        !skipSave &&
        this.dtCurrentMindMapIndex >= 0 &&
        this.dtCurrentMindMapIndex !== index
      ) {
        this.dtSaveCurrentMindMap();
      }
      this.dtCurrentMindMapIndex = index;
      this.dtCurrentMindMapName = this.dtMindMaps[index].name;
      this.dtRecordingHint = false;
      this.dtLoadCurrentMindMap();
      this.dtCurrentPage = "mindmap";
    },
    dtResetTransientState() {
      if (this.dtIsSpeaking) this.dtStopSpeak();
      this.dtUndoStack = [];
      this.dtRedoStack = [];
      this.dtIsQuizMode = false;
      this.dtQuizNodes = [];
      this.dtQuizCurrentIndex = 0;
      this.dtQuizShowAnswer = false;
      this.dtQuizAnswered = [];
      this.dtQuizUserAnswers = {};
      this.dtIsQuizSettingsOpen = false;
      this.dtIsSummaryEditorOpen = false;
      this.dtSummaryEditingId = null;
      this.dtIsDescriptionViewOpen = false;
      this.dtCurrentDescriptionNode = null;
      this.dtIsAttachmentListOpen = false;
      this.dtCurrentAttachmentNode = null;
      this.dtIsTagEditorOpen = false;
      this.dtTagEditorNode = null;
      this.dtSelectedTag = "";
      this.dtSearchResults = [];
      this.dtEditingNode = null;
      this.dtEditingDescriptionNode = null;
      this.dtAudioTargetKind = "node";
      this.dtRecordTarget = null;
      this.showQuestionEditor = false;
    },
    dtLoadCurrentMindMap() {
      if (this.dtCurrentMindMapIndex < 0) return;
      const mindMap = this.dtMindMaps[this.dtCurrentMindMapIndex];
      if (!mindMap) return;
      this.dtResetTransientState();

      // 先加载设置，避免设置变化时触发自动重算覆盖节点尺寸
      // 合并默认值，防止旧数据缺少语音等新增字段导致 speechRate 为 undefined
      const dtDefaultSettings = {
        defaultFontSize: 14,
        defaultFontFamily: "Microsoft YaHei",
        maxNodeWidth: 20,
        maxNodeHeight: 15,
        levelGap: 100,
        nodeGap: 60,
        lineStyle: "diverge",
        expandDirection: "horizontal",
        theme: "default",
        showBorder: true,
        bothSideLeftCount: null,
        speechLang: "zh-CN",
        speechRate: 1,
        speechVoice: "",
      };
      if (mindMap.settings) {
        this.dtSettings = { ...dtDefaultSettings, ...mindMap.settings };
      } else {
        this.dtSettings = { ...dtDefaultSettings };
      }

      this.dtNodes = JSON.parse(JSON.stringify(mindMap.nodes || []));
      this.dtChildCount = JSON.parse(JSON.stringify(mindMap.childCount || {}));
      this.dtLines = [];
      this.dtSelectedNode = null;
      this.dtCollapsedNodes = [];
      this.dtOffsetX = 0;
      this.dtOffsetY = 0;
      this.dtCanvasOffsetX = 0;
      this.dtCanvasOffsetY = 0;
      this.dtNoteNode = mindMap.noteNode
        ? JSON.parse(JSON.stringify(mindMap.noteNode))
        : null;
      this.dtNoteCollapsed = true;
      this.dtTagPanelCollapsed = true;
      this.dtSummaries = JSON.parse(JSON.stringify(mindMap.summaries || []));
      this.dtSummaryLines = [];

      // 加载quiz设置
      if (mindMap.quizSettings) {
        this.dtUseEbbinghaus = mindMap.quizSettings.useEbbinghaus || false;
        this.dtEbbinghausIntervals =
          mindMap.quizSettings.ebbinghausIntervals || "0 1 2 4 7 12 19 28";
        this.dtShuffleQuestions =
          mindMap.quizSettings.shuffleQuestions || false;
        this.dtQuestionType = mindMap.quizSettings.questionType || "fill";
      }

      // 转换旧格式的masteryLevel为对象格式
      this.dtNodes.forEach((node) => {
        if (typeof node.masteryLevel === "number") {
          node.masteryLevel = {
            level: node.masteryLevel,
            lastTestDate: node.lastTestDate || null,
          };
        } else if (!node.masteryLevel) {
          node.masteryLevel = { level: 1, lastTestDate: null };
        }
        if (typeof node.descriptionMastery === "number") {
          node.descriptionMastery = {
            level: node.descriptionMastery,
            lastTestDate: node.descriptionLastTestDate || null,
          };
        } else if (!node.descriptionMastery) {
          node.descriptionMastery = { level: 1, lastTestDate: null };
        }
        if (!Array.isArray(node.audios)) {
          this.$set(node, "audios", []);
        }
      });

      // 转换笔记节点的masteryLevel
      if (this.dtNoteNode) {
        if (typeof this.dtNoteNode.masteryLevel === "number") {
          this.dtNoteNode.masteryLevel = {
            level: this.dtNoteNode.masteryLevel,
            lastTestDate: null,
          };
        } else if (!this.dtNoteNode.masteryLevel) {
          this.dtNoteNode.masteryLevel = { level: 1, lastTestDate: null };
        }
        if (!Array.isArray(this.dtNoteNode.audios)) {
          this.$set(this.dtNoteNode, "audios", []);
        }
      }

      // 转换概要节点的masteryLevel
      this.dtSummaries.forEach((summary) => {
        if (typeof summary.masteryLevel === "number") {
          summary.masteryLevel = {
            level: summary.masteryLevel,
            lastTestDate: summary.lastTestDate || null,
          };
        } else if (!summary.masteryLevel) {
          summary.masteryLevel = { level: 1, lastTestDate: null };
        }
        if (!Array.isArray(summary.audios)) {
          this.$set(summary, "audios", []);
        }
      });

      // 双侧布局：为没有 side 属性的 level 2 节点初始化 side（兼容旧数据）
      if (this.dtSettings.expandDirection === "both") {
        const rootNodes = this.dtNodes.filter((n) => n.level === 1);
        rootNodes.forEach((rootNode) => {
          const level1Children = this.dtNodes
            .filter((n) => n.parentId === rootNode.id && n.level === 2)
            .sort((a, b) =>
              a.id.localeCompare(b.id, undefined, { numeric: true })
            );
          const noSideChildren = level1Children.filter((n) => !n.side);
          if (noSideChildren.length > 0) {
            const bothSideLeftCount = this.dtSettings.bothSideLeftCount;
            let mid =
              bothSideLeftCount !== null && bothSideLeftCount !== undefined
                ? bothSideLeftCount
                : Math.ceil(level1Children.length / 2);
            mid = Math.max(0, Math.min(mid, level1Children.length));
            // 计算已设置 side 的左侧节点数
            const leftCount = level1Children.filter(
              (n) => n.side === "left"
            ).length;
            // 剩余的左侧名额
            let remainingLeft = mid - leftCount;
            noSideChildren.forEach((child) => {
              if (remainingLeft > 0) {
                child.side = "left";
                remainingLeft--;
              } else {
                child.side = "right";
              }
            });
          }
        });
      }

      // 兼容旧数据：保证 description / tags / audios 字段存在，避免模板空值崩溃
      this.dtNodes.forEach((node) => {
        if (node.description == null) this.$set(node, "description", "");
        if (!Array.isArray(node.tags)) this.$set(node, "tags", []);
        if (!Array.isArray(node.audios)) this.$set(node, "audios", []);
      });
      this.dtNormalizeChildCount();

      // 为没有尺寸的节点自动计算大小
      this.dtNodes.forEach((node) => {
        if (!node.width || !node.height) {
          this.dtAutoResizeNode(node);
        }
      });

      // 初始化：展开所有节点并适配屏幕显示
      this.dtCollapsedNodes = [];
      this.dtCanvasReady = false;

      this.$nextTick(() => {
        this.dtUpdateContainerSize();
        // 等待 dtUpdatePositions 的 requestAnimationFrame 完成后再重置视图
        setTimeout(() => {
          this.dtResetView();
          // 等待 dtResetView 内部的 $nextTick 和 setTimeout 完成后再显示画布
          setTimeout(() => {
            this.dtCanvasReady = true;
          }, 100);
        }, 50);
      });
    },
    dtSaveCurrentMindMap() {
      if (this.dtCurrentMindMapIndex < 0) return;
      this.dtMindMaps[this.dtCurrentMindMapIndex].nodes = JSON.parse(
        JSON.stringify(this.dtNodes)
      );
      this.dtMindMaps[this.dtCurrentMindMapIndex].childCount = JSON.parse(
        JSON.stringify(this.dtChildCount)
      );
      this.dtMindMaps[this.dtCurrentMindMapIndex].settings = {
        ...this.dtSettings,
      };
      this.dtMindMaps[this.dtCurrentMindMapIndex].quizSettings = {
        useEbbinghaus: this.dtUseEbbinghaus,
        ebbinghausIntervals: this.dtEbbinghausIntervals,
        shuffleQuestions: this.dtShuffleQuestions,
        questionType: this.dtQuestionType,
      };
      this.dtMindMaps[this.dtCurrentMindMapIndex].noteNode = this.dtNoteNode
        ? JSON.parse(JSON.stringify(this.dtNoteNode))
        : null;
      this.dtMindMaps[this.dtCurrentMindMapIndex].noteCollapsed =
        this.dtNoteCollapsed;
      this.dtMindMaps[this.dtCurrentMindMapIndex].summaries = JSON.parse(
        JSON.stringify(this.dtSummaries)
      );
    },
    dtDeleteMindMap(index) {
      if (!confirm("确定要删除这个思维导图吗？")) return;
      if (index === this.dtCurrentMindMapIndex) {
        this.dtSaveCurrentMindMap();
      }
      this.dtMindMaps.splice(index, 1);
      if (this.dtMindMaps.length === 0) {
        this.dtCurrentMindMapIndex = -1;
        this.dtLastOpenedIndex = -1;
        this.dtCurrentMindMapName = "";
        return;
      }
      if (index < this.dtCurrentMindMapIndex) {
        this.dtCurrentMindMapIndex--;
      } else if (index === this.dtCurrentMindMapIndex) {
        this.dtCurrentMindMapIndex = Math.min(
          this.dtCurrentMindMapIndex,
          this.dtMindMaps.length - 1
        );
        this.dtCurrentMindMapName =
          this.dtMindMaps[this.dtCurrentMindMapIndex].name;
      }
      if (index <= this.dtLastOpenedIndex) {
        this.dtLastOpenedIndex = Math.max(0, this.dtLastOpenedIndex - 1);
      }
    },
    dtGoBackHome() {
      this.dtSaveCurrentMindMap();
      this.dtLastOpenedIndex = this.dtCurrentMindMapIndex;
      this.dtCurrentPage = "home";
    },
    dtFormatDate(dateStr) {
      const date = new Date(dateStr);
      return `${date.getFullYear()}-${(date.getMonth() + 1)
        .toString()
        .padStart(2, "0")}-${date.getDate().toString().padStart(2, "0")}`;
    },
    dtStartEditName() {
      if (this.dtIsFullscreen) return;
      this.dtIsEditingName = true;
      this.$nextTick(() => {
        this.$refs.dtNameInput.focus();
        this.$refs.dtNameInput.select();
      });
    },
    dtSaveMindMapName() {
      const trimmed = (this.dtCurrentMindMapName || "").trim();
      if (trimmed) {
        if (this.dtCurrentMindMapIndex >= 0) {
          this.dtMindMaps[this.dtCurrentMindMapIndex].name = trimmed;
          this.dtCurrentMindMapName = trimmed;
        }
      } else {
        // 名称为空则恢复原值
        if (this.dtCurrentMindMapIndex >= 0) {
          this.dtCurrentMindMapName =
            this.dtMindMaps[this.dtCurrentMindMapIndex].name;
        }
      }
      this.dtIsEditingName = false;
    },
    dtCancelEditName() {
      // 取消编辑，恢复原值
      if (this.dtCurrentMindMapIndex >= 0) {
        this.dtCurrentMindMapName =
          this.dtMindMaps[this.dtCurrentMindMapIndex].name;
      }
      this.dtIsEditingName = false;
    },
    dtToggleViewMode() {
      this.dtViewMode = this.dtViewMode === "mindmap" ? "outline" : "mindmap";
    },
    dtToggleCollapse(node) {
      if (this.dtCollapsedNodes.includes(node.id)) {
        this.dtCollapsedNodes = this.dtCollapsedNodes.filter(
          (id) => id !== node.id
        );
      } else {
        this.dtCollapsedNodes.push(node.id);
      }
    },
    dtStripHtml(html) {
      if (!html) return "";
      const tmp = document.createElement("div");
      tmp.innerHTML = this.dtSanitizeHtml(html);
      return tmp.textContent || tmp.innerText || "";
    },
    dtGetNodeSubtreeDFS(node) {
      const result = [node];
      const children = this.dtNodes
        .filter((n) => n.parentId === node.id)
        .sort((a, b) => a.id.localeCompare(b.id, undefined, { numeric: true }));
      for (const child of children) {
        result.push(...this.dtGetNodeSubtreeDFS(child));
      }
      return result;
    },
    dtToggleSpeak() {
      if (this.dtIsSpeaking) {
        this.dtStopSpeak();
      } else {
        this.dtStartSpeak();
      }
    },

    dtStartSpeak() {
      if (!this.dtSelectedNode || !this.dtIsRealNodeSelected) return;
      if (!window.speechSynthesis) {
        alert("您的浏览器不支持语音朗读功能");
        return;
      }
      const nodes = this.dtGetNodeSubtreeDFS(this.dtSelectedNode);
      if (nodes.length === 0) return;
      this.dtSpeechNodes = nodes;
      this.dtSpeechCurrentNodeIndex = -1;
      this.dtIsSpeechOverlayOpen = true;
      this.dtIsSpeaking = true;
      this.dtIsSpeechPaused = false;
      this.dtSpeechEpoch++;
      window.speechSynthesis.cancel();
      if (this.dtSpeechTimer) {
        clearTimeout(this.dtSpeechTimer);
        this.dtSpeechTimer = null;
      }
      this._dtSpeakNext(0, nodes);
    },
    _dtSpeakNext(index, nodes) {
      if (index >= nodes.length) return;
      const epoch = this.dtSpeechEpoch;
      const node = nodes[index];
      const contentText = this.dtStripHtml(node.content);
      let nodeText = `${contentText}。`;
      if (node.description) {
        const descText = this.dtStripHtml(node.description);
        nodeText += `注释：${descText}。`;
      }
      const utterance = new SpeechSynthesisUtterance(nodeText);
      utterance.lang = this.dtSettings.speechLang;
      utterance.rate = this.dtGetSpeechRate();
      utterance.pitch = 1;
      if (this.dtSettings.speechVoice) {
        const voice = this.dtSpeechVoices.find(
          (v) => v.name === this.dtSettings.speechVoice
        );
        if (voice) {
          utterance.voice = voice;
        }
      }
      utterance.onstart = () => {
        if (epoch !== this.dtSpeechEpoch) return;
        this.dtSpeechCurrentNodeIndex = index;
      };
      if (index === nodes.length - 1) {
        utterance.onend = () => {
          if (epoch !== this.dtSpeechEpoch) return;
          this.dtIsSpeaking = false;
          this.dtIsSpeechPaused = false;
          this.dtIsSpeechOverlayOpen = false;
          this.dtSpeechNodes = [];
          this.dtSpeechCurrentNodeIndex = -1;
        };
        utterance.onerror = () => {
          if (epoch !== this.dtSpeechEpoch) return;
          this.dtIsSpeaking = false;
          this.dtIsSpeechPaused = false;
          this.dtIsSpeechOverlayOpen = false;
          this.dtSpeechNodes = [];
          this.dtSpeechCurrentNodeIndex = -1;
        };
      } else {
        utterance.onend = () => {
          if (epoch !== this.dtSpeechEpoch) return;
          if (this.dtSpeechAutoPause) {
            // 不调用 pause()（utterance 已结束，pause 无效且 iOS 上 resume 会重播）
            // 直接标记暂停，等用户点继续时触发下一页
            this.dtIsSpeechPaused = true;
            this.dtSpeechAutoPaused = true;
          } else {
            // 非自动暂停时，延迟1秒再读下一页
            this.dtSpeechTimer = setTimeout(() => {
              this._dtSpeakNext(index + 1, nodes);
            }, 1000);
          }
        };
        utterance.onerror = () => {
          if (epoch !== this.dtSpeechEpoch) return;
          this.dtIsSpeaking = false;
          this.dtIsSpeechPaused = false;
          this.dtIsSpeechOverlayOpen = false;
          this.dtSpeechNodes = [];
          this.dtSpeechCurrentNodeIndex = -1;
        };
      }
      window.speechSynthesis.speak(utterance);
    },
    dtTogglePause() {
      if (!window.speechSynthesis) return;
      if (this.dtIsSpeechPaused) {
        if (this.dtSpeechAutoPaused) {
          // 自动暂停：不调 resume()，直接触发下一页
          this.dtSpeechAutoPaused = false;
          this.dtIsSpeechPaused = false;
          if (this.dtSpeechCurrentNodeIndex < this.dtSpeechNodes.length - 1) {
            const nextIndex = this.dtSpeechCurrentNodeIndex + 1;
            this.dtSpeechTimer = setTimeout(() => {
              this._dtSpeakNext(nextIndex, this.dtSpeechNodes);
            }, 1000);
          }
        } else if (window.speechSynthesis.paused) {
          // 页中间手动暂停后继续：正常 resume()
          window.speechSynthesis.resume();
          this.dtIsSpeechPaused = false;
        } else {
          // 翻页后的暂停：从当前页重新开始朗读
          this.dtIsSpeechPaused = false;
          this._dtSpeakNext(this.dtSpeechCurrentNodeIndex, this.dtSpeechNodes);
        }
      } else {
        // 手动暂停：清除可能存在的1秒延迟定时器
        if (this.dtSpeechTimer) {
          clearTimeout(this.dtSpeechTimer);
          this.dtSpeechTimer = null;
        }
        window.speechSynthesis.pause();
        this.dtIsSpeechPaused = true;
        this.dtSpeechAutoPaused = false;
      }
    },
    dtSpeechGoPage(delta) {
      if (!window.speechSynthesis) return;
      const newIndex = this.dtSpeechCurrentNodeIndex + delta;
      if (newIndex < 0 || newIndex >= this.dtSpeechNodes.length) return;
      // 停止当前朗读
      if (this.dtSpeechTimer) {
        clearTimeout(this.dtSpeechTimer);
        this.dtSpeechTimer = null;
      }
      this.dtSpeechEpoch++;
      window.speechSynthesis.cancel();
      // 更新到目标页并暂停
      this.dtSpeechCurrentNodeIndex = newIndex;
      this.dtIsSpeechPaused = true;
      this.dtSpeechAutoPaused = false;
    },

    dtLoadSpeechVoices() {
      if (!window.speechSynthesis) return;
      this.dtSpeechVoices = window.speechSynthesis.getVoices();
    },
    // 禁用双击缩放的具名处理器（对应 mounted 中注册的 touchend 监听）
    dtPreventDoubleTap(e) {
      const now = Date.now();
      if (now - this.lastTouchEnd <= 300) e.preventDefault();
      this.lastTouchEnd = now;
    },
    // 获取安全的朗读语速，防止 undefined/NaN/Infinity 等非有限值导致报错
    dtGetSpeechRate() {
      let rate = parseFloat(this.dtSettings.speechRate);
      if (!isFinite(rate)) rate = 1;
      return Math.max(0.5, Math.min(2, rate));
    },
    dtTestSpeechVoice() {
      if (!window.speechSynthesis) {
        alert("您的浏览器不支持语音朗读功能");
        return;
      }
      window.speechSynthesis.cancel();
      const testText =
        this.dtSettings.speechLang === "zh-CN"
          ? "这是一个测试语音"
          : "This is a test voice.";
      const utterance = new SpeechSynthesisUtterance(testText);
      utterance.lang = this.dtSettings.speechLang;
      utterance.rate = this.dtGetSpeechRate();
      utterance.pitch = 1;
      if (this.dtSettings.speechVoice) {
        const voice = this.dtSpeechVoices.find(
          (v) => v.name === this.dtSettings.speechVoice
        );
        if (voice) {
          utterance.voice = voice;
        }
      }
      window.speechSynthesis.speak(utterance);
    },
    dtStopSpeak() {
      if (this.dtSpeechTimer) {
        clearTimeout(this.dtSpeechTimer);
        this.dtSpeechTimer = null;
      }
      if (window.speechSynthesis) {
        this.dtSpeechEpoch++;
        window.speechSynthesis.cancel();
      }
      this.dtIsSpeaking = false;
      this.dtIsSpeechPaused = false;
      this.dtIsSpeechOverlayOpen = false;
      if (this.dtSpeechCurrentNodeIndex >= 0 && this.dtSpeechNodes.length > 0) {
        const currentNode = this.dtSpeechNodes[this.dtSpeechCurrentNodeIndex];
        this.dtSelectedNode = currentNode;
        if (this.dtHasCollapsedChildren(currentNode)) {
          this.dtExpandAllChildren();
        }
      }
      this.dtSpeechNodes = [];
      this.dtSpeechCurrentNodeIndex = -1;
      this.dtSpeechUtterance = null;
      this.dtSpeechAutoPaused = false;
    },
    dtIncreaseMastery() {
      if (!this.dtSelectedNode || !this.dtIsRealNodeSelected) return;
      if (this.dtSelectedNode.masteryLevel.level >= 9) return;
      this.dtSaveSnapshot();
      const today = this.dtLocalDate();
      this.$set(this.dtSelectedNode, "masteryLevel", {
        level: this.dtSelectedNode.masteryLevel.level + 1,
        lastTestDate: today,
      });
      this.dtSaveCurrentMindMap();
    },
    dtDecreaseMastery() {
      if (!this.dtSelectedNode || !this.dtIsRealNodeSelected) return;
      if (this.dtSelectedNode.masteryLevel.level <= 1) return;
      this.dtSaveSnapshot();
      const today = this.dtLocalDate();
      this.$set(this.dtSelectedNode, "masteryLevel", {
        level: this.dtSelectedNode.masteryLevel.level - 1,
        lastTestDate: today,
      });
      this.dtSaveCurrentMindMap();
    },
    dtResetAllMastery() {
      if (!confirm("确定要将所有节点的掌握程度重置为1吗？")) return;
      this.dtSaveSnapshot();
      const today = this.dtLocalDate();
      for (const node of this.dtNodes) {
        if (!node.id.startsWith("summary_")) {
          this.$set(node, "masteryLevel", { level: 1, lastTestDate: today });
        }
      }
      this.dtSaveCurrentMindMap();
    },
    // 测验模式方法
    dtGetBlankNodes() {
      const regex = /[＊*]{2}[^＊*]+[＊*]{2}/;
      const quizItems = [];

      this.dtNodes
        .filter(
          (n) =>
            !n.id.startsWith("summary_") && n.content && regex.test(n.content)
        )
        .sort((a, b) => a.id.localeCompare(b.id, undefined, { numeric: true }))
        .forEach((node) => {
          quizItems.push({
            quizId: `node_${node.id}`,
            quizType: "nodeContent",
            node: node,
            content: node.content,
          });
        });

      this.dtNodes
        .filter(
          (n) =>
            !n.id.startsWith("summary_") &&
            n.description &&
            regex.test(n.description)
        )
        .sort((a, b) => a.id.localeCompare(b.id, undefined, { numeric: true }))
        .forEach((node) => {
          quizItems.push({
            quizId: `desc_${node.id}`,
            quizType: "nodeDescription",
            node: node,
            content: node.description,
          });
        });

      if (
        this.dtNoteNode &&
        this.dtNoteNode.content &&
        regex.test(this.dtNoteNode.content)
      ) {
        quizItems.push({
          quizId: "note",
          quizType: "note",
          node: this.dtNoteNode,
          content: this.dtNoteNode.content,
        });
      }

      this.dtSummaries
        .filter((s) => s.content && regex.test(s.content))
        .sort((a, b) => a.id.localeCompare(b.id, undefined, { numeric: true }))
        .forEach((summary) => {
          quizItems.push({
            quizId: `summary_${summary.id}`,
            quizType: "summary",
            node: summary,
            content: summary.content,
          });
        });

      return quizItems;
    },
    dtGetAllBlankAnswers() {
      const regex = /[＊*]{2}([^＊*]+)[＊*]{2}/g;
      const allAnswers = [];

      const collectFromText = (text) => {
        if (!text) return;
        let match;
        regex.lastIndex = 0;
        while ((match = regex.exec(text)) !== null) {
          allAnswers.push(match[1]);
        }
      };

      this.dtNodes.forEach((node) => {
        if (node.id.startsWith("summary_")) return;
        collectFromText(node.content);
        collectFromText(node.description);
      });

      if (this.dtNoteNode) {
        collectFromText(this.dtNoteNode.content);
      }

      this.dtSummaries.forEach((summary) => {
        collectFromText(summary.content);
      });

      return [...new Set(allAnswers)];
    },
    dtGetChoiceOptions(quizItem) {
      const regex = /[＊*]{2}([^＊*]+)[＊*]{2}/g;
      const answers = [];
      let match;
      regex.lastIndex = 0;
      const text = quizItem.content;
      while ((match = regex.exec(text)) !== null) {
        answers.push(match[1]);
      }

      if (answers.length === 0) return [];

      const blankCount = answers.length;
      const correctOption = answers.join(" / ");
      const wrongOptions = [];

      let candidatePool;
      if (blankCount > 1) {
        candidatePool = [...this.dtAllBlankAnswers];
      } else {
        candidatePool = this.dtAllBlankAnswers.filter(
          (a) => !answers.includes(a)
        );
      }

      if (candidatePool.length === 0) {
        return [correctOption];
      }

      const targetWrongCount = 3;
      let attempts = 0;
      const maxAttempts = 100;

      if (blankCount > 1) {
        const shuffledAnswers = [...answers].sort(() => Math.random() - 0.5);
        const shuffledOpt = shuffledAnswers.join(" / ");
        if (
          shuffledOpt !== correctOption &&
          !wrongOptions.includes(shuffledOpt)
        ) {
          wrongOptions.push(shuffledOpt);
        }
      }

      while (wrongOptions.length < targetWrongCount && attempts < maxAttempts) {
        attempts++;
        const wrongParts = [];
        for (let j = 0; j < blankCount; j++) {
          const candidate =
            candidatePool[Math.floor(Math.random() * candidatePool.length)];
          wrongParts.push(candidate);
        }
        const wrongOpt = wrongParts.join(" / ");
        if (!wrongOptions.includes(wrongOpt) && wrongOpt !== correctOption) {
          wrongOptions.push(wrongOpt);
        }
      }

      const options = [correctOption, ...wrongOptions];

      return options.sort(() => Math.random() - 0.5);
    },
    dtToggleShowBlanks() {
      this.dtShowAllBlanks = !this.dtShowAllBlanks;
    },
    dtStartQuiz() {
      this.dtAllBlankAnswers = this.dtGetAllBlankAnswers();
      let allNodes = this.dtGetBlankNodes();
      // 如果启用艾宾浩斯记忆曲线，过滤题目
      if (this.dtUseEbbinghaus) {
        const intervals = this.dtEbbinghausIntervals
          .split(/\s+/)
          .map((s) => parseInt(s, 10))
          .filter((n) => !isNaN(n));
        const todayStr = this.dtLocalDate();

        allNodes = allNodes.filter((quizItem) => {
          const node = quizItem.node;
          let lastTestDate = null;
          let masteryLevel = 1;

          if (quizItem.quizType === "nodeDescription") {
            lastTestDate = node.descriptionMastery
              ? node.descriptionMastery.lastTestDate
              : null;
            masteryLevel = node.descriptionMastery
              ? node.descriptionMastery.level
              : 1;
          } else {
            lastTestDate = node.masteryLevel
              ? node.masteryLevel.lastTestDate
              : null;
            masteryLevel = node.masteryLevel ? node.masteryLevel.level : 1;
          }

          // 如果没有测试日期，默认需要测试
          if (!lastTestDate) return true;

          // 获取对应的间隔天数
          const intervalIndex = Math.min(
            masteryLevel - 1,
            intervals.length - 1
          );
          const interval = intervals[intervalIndex] || 0;

          // 计算下次测试日期（按本地日期计算，避免 UTC 偏差）
          const [ly, lm, ld] = String(lastTestDate)
            .split("-")
            .map((v) => parseInt(v, 10));
          const nextDate = new Date(ly, lm - 1, ld);
          nextDate.setDate(nextDate.getDate() + interval);
          const nextTestDateStr = this.dtLocalDate(nextDate);

          return todayStr >= nextTestDateStr;
        });
      }

      // 如果启用乱序，打乱题目顺序
      if (this.dtShuffleQuestions) {
        allNodes.sort(() => Math.random() - 0.5);
      }

      // 为每道题分配显示题型
      allNodes = allNodes.map((quizItem) => {
        const displayType = this.dtQuestionType;
        return {
          ...quizItem,
          displayType: displayType,
          options:
            displayType === "choice" ? this.dtGetChoiceOptions(quizItem) : null,
        };
      });

      this.dtQuizUserAnswers = {};
      this.dtQuizNodes = allNodes;
      this.dtQuizCurrentIndex = 0;
      this.dtQuizShowAnswer = false;
      this.dtQuizAnswered = [];
      this.dtIsQuizMode = true;
      if (this.dtQuizCurrentNode) {
        this.dtSelectedNode = this.dtQuizCurrentNode.node;
      }
    },
    dtCloseQuiz() {
      this.dtIsQuizMode = false;
      this.dtIsQuizSettingsOpen = false;
      if (this.showQuestionEditor) {
        this.closeQuestionEditor();
      }
      if (this.dtIsSummaryEditorOpen) {
        this.dtCloseSummaryEditor();
      }
      if (this.dtIsDescriptionViewOpen) {
        this.dtCloseDescriptionView();
      }
    },
    dtOpenQuizSettings() {
      this.dtIsQuizSettingsOpen = true;
    },
    dtCloseQuizSettings() {
      this.dtIsQuizSettingsOpen = false;
    },
    dtOnQuizSettingChange() {
      this.dtSaveCurrentMindMap();
      if (!this.dtIsQuizMode) return;
      this.dtAllBlankAnswers = this.dtGetAllBlankAnswers();
      let allNodes = this.dtGetBlankNodes();
      if (this.dtUseEbbinghaus) {
        const intervals = this.dtEbbinghausIntervals
          .split(/\s+/)
          .map((s) => parseInt(s, 10))
          .filter((n) => !isNaN(n));
        const todayStr = this.dtLocalDate();

        allNodes = allNodes.filter((quizItem) => {
          const node = quizItem.node;
          let lastTestDate = null;
          let masteryLevel = 1;

          if (quizItem.quizType === "nodeDescription") {
            lastTestDate = node.descriptionMastery
              ? node.descriptionMastery.lastTestDate
              : null;
            masteryLevel = node.descriptionMastery
              ? node.descriptionMastery.level
              : 1;
          } else {
            lastTestDate = node.masteryLevel
              ? node.masteryLevel.lastTestDate
              : null;
            masteryLevel = node.masteryLevel ? node.masteryLevel.level : 1;
          }

          if (!lastTestDate) return true;

          const intervalIndex = Math.min(
            masteryLevel - 1,
            intervals.length - 1
          );
          const interval = intervals[intervalIndex] || 0;

          const [ly, lm, ld] = String(lastTestDate)
            .split("-")
            .map((v) => parseInt(v, 10));
          const nextDate = new Date(ly, lm - 1, ld);
          nextDate.setDate(nextDate.getDate() + interval);
          const nextTestDateStr = this.dtLocalDate(nextDate);

          return todayStr >= nextTestDateStr;
        });
      }

      if (this.dtShuffleQuestions) {
        allNodes.sort(() => Math.random() - 0.5);
      }

      allNodes = allNodes.map((quizItem) => {
        const displayType = this.dtQuestionType;
        return {
          ...quizItem,
          displayType: displayType,
          options:
            displayType === "choice" ? this.dtGetChoiceOptions(quizItem) : null,
        };
      });

      this.dtQuizNodes = allNodes;
      this.dtQuizUserAnswers = {};
      this.dtQuizShowAnswer = false;
      this.dtQuizAnswered = [];
      this.dtQuizCurrentIndex = 0;
    },
    dtOnQuestionTypeChange() {
      this.dtSaveCurrentMindMap();
      if (!this.dtIsQuizMode) return;
      this.dtAllBlankAnswers = this.dtGetAllBlankAnswers();
      this.dtQuizNodes = this.dtQuizNodes.map((quizItem) => {
        const displayType = this.dtQuestionType;
        return {
          ...quizItem,
          displayType: displayType,
          options:
            displayType === "choice" ? this.dtGetChoiceOptions(quizItem) : null,
        };
      });
      this.dtQuizUserAnswers = {};
      this.dtQuizShowAnswer = false;
      this.dtQuizAnswered = [];
      this.dtQuizCurrentIndex = 0;
    },
    dtQuizPrev() {
      if (this.dtQuizCurrentIndex <= 0) return;
      this.dtQuizCurrentIndex--;
      this.dtQuizShowAnswer = false;
      if (this.dtQuizCurrentNode) {
        this.dtSelectedNode = this.dtQuizCurrentNode.node;
      }
    },
    dtQuizNext() {
      if (this.dtQuizCurrentIndex >= this.dtQuizNodes.length - 1) return;
      this.dtQuizCurrentIndex++;
      this.dtQuizShowAnswer = false;
      if (this.dtQuizCurrentNode) {
        this.dtSelectedNode = this.dtQuizCurrentNode.node;
      }
    },
    dtQuizToggleAnswer() {
      this.dtQuizShowAnswer = !this.dtQuizShowAnswer;
    },
    dtPlayCorrectSound() {
      try {
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        const audioCtx = new AudioContext();

        const frequencies = [523.25, 659.25, 783.99];
        frequencies.forEach((freq, i) => {
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.type = "triangle";
          osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
          gain.gain.setValueAtTime(0.5, audioCtx.currentTime + i * 0.05);
          gain.gain.exponentialRampToValueAtTime(
            0.01,
            audioCtx.currentTime + 0.4 + i * 0.05
          );
          osc.start(audioCtx.currentTime + i * 0.05);
          osc.stop(audioCtx.currentTime + 0.4 + i * 0.05);
        });

        setTimeout(() => audioCtx.close(), 700);
      } catch (e) {
        console.warn("无法播放声音:", e);
      }
    },
    dtPlayWrongSound() {
      try {
        const AudioContext = window.AudioContext || window.webkitAudioContext;
        const audioCtx = new AudioContext();
        const osc1 = audioCtx.createOscillator();
        const osc2 = audioCtx.createOscillator();
        const gain1 = audioCtx.createGain();
        const gain2 = audioCtx.createGain();

        osc1.connect(gain1);
        osc2.connect(gain2);
        gain1.connect(audioCtx.destination);
        gain2.connect(audioCtx.destination);

        osc1.type = "square";
        osc1.frequency.setValueAtTime(150, audioCtx.currentTime);
        osc1.frequency.setValueAtTime(100, audioCtx.currentTime + 0.15);
        gain1.gain.setValueAtTime(0.4, audioCtx.currentTime);
        gain1.gain.exponentialRampToValueAtTime(
          0.01,
          audioCtx.currentTime + 0.3
        );

        osc2.type = "square";
        osc2.frequency.setValueAtTime(120, audioCtx.currentTime);
        osc2.frequency.setValueAtTime(80, audioCtx.currentTime + 0.15);
        gain2.gain.setValueAtTime(0.3, audioCtx.currentTime);
        gain2.gain.exponentialRampToValueAtTime(
          0.01,
          audioCtx.currentTime + 0.3
        );

        osc1.start(audioCtx.currentTime);
        osc1.stop(audioCtx.currentTime + 0.3);
        osc2.start(audioCtx.currentTime);
        osc2.stop(audioCtx.currentTime + 0.3);

        setTimeout(() => audioCtx.close(), 300);
      } catch (e) {
        console.warn("无法播放声音:", e);
      }
    },
    dtQuizKnow() {
      const quizItem = this.dtQuizCurrentNode;
      if (!quizItem) return;
      if (this.dtQuizCurrentAnswered) return;
      const today = this.dtLocalDate();
      const node = quizItem.node;
      let masteryObj = null;
      if (quizItem.quizType === "nodeDescription") {
        masteryObj = node.descriptionMastery;
      } else {
        masteryObj = node.masteryLevel;
      }
      if (masteryObj && masteryObj.level < 9) {
        this.dtSaveSnapshot();
        const newMastery = { level: masteryObj.level + 1, lastTestDate: today };
        if (quizItem.quizType === "nodeDescription") {
          this.$set(node, "descriptionMastery", newMastery);
        } else {
          this.$set(node, "masteryLevel", newMastery);
        }
        this.dtSaveCurrentMindMap();
      }
      this.dtQuizAnswered.push(quizItem.quizId);
      this.dtQuizShowAnswer = true;
      this.dtPlayCorrectSound();
      // 触发动画
      this.dtMasteryLevelAnimating = "dt-mastery-correct";
      setTimeout(() => {
        this.dtMasteryLevelAnimating = "";
      }, 600);
    },
    dtQuizDontKnow() {
      const quizItem = this.dtQuizCurrentNode;
      if (!quizItem) return;
      if (this.dtQuizCurrentAnswered) return;
      const today = this.dtLocalDate();
      const node = quizItem.node;
      this.dtSaveSnapshot();
      const newMastery = { level: 1, lastTestDate: today };
      if (quizItem.quizType === "nodeDescription") {
        this.$set(node, "descriptionMastery", newMastery);
      } else {
        this.$set(node, "masteryLevel", newMastery);
      }
      this.dtSaveCurrentMindMap();
      this.dtQuizAnswered.push(quizItem.quizId);
      this.dtQuizShowAnswer = true;
      this.dtPlayWrongSound();
      // 触发动画
      this.dtMasteryLevelAnimating = "dt-mastery-wrong";
      setTimeout(() => {
        this.dtMasteryLevelAnimating = "";
      }, 600);
    },
    dtQuizEditContent() {
      if (this.dtIsFullscreen) return;
      const quizItem = this.dtQuizCurrentNode;
      if (!quizItem) return;
      const showAnswer =
        this.dtQuizShowAnswer ||
        (quizItem.displayType === "choice" &&
          this.dtQuizUserAnswers[quizItem.quizId]);
      if (!showAnswer) return;

      let content = "";
      switch (quizItem.quizType) {
        case "nodeContent":
          content = quizItem.node.content;
          this.dtEditingNode = quizItem.node;
          this.dtEditingContent = content;
          this.openQuestionEditor(content, 31);
          break;
        case "nodeDescription":
          content = quizItem.node.description;
          this.dtEditingDescriptionNode = quizItem.node;
          this.dtEditingDescription = content;
          this.openQuestionEditor(content, 32);
          break;
        case "note":
          content = this.dtNoteNode?.content || "";
          this.dtNoteNode = quizItem.node;
          this.dtEditingContent = content;
          this.openQuestionEditor(content, 33);
          break;
        case "summary":
          this.dtStartEditSummary(quizItem.node);
          break;
      }
    },
    dtQuizSelectOption(option) {
      const quizItem = this.dtQuizCurrentNode;
      if (!quizItem || quizItem.displayType !== "choice") return;
      if (this.dtQuizCurrentAnswered) return;

      const correctAnswer = this.dtQuizCurrentCorrectAnswer;
      const isCorrect = option === correctAnswer;
      const today = this.dtLocalDate();
      const node = quizItem.node;

      this.dtQuizUserAnswers[quizItem.quizId] = option;

      this.dtSaveSnapshot();

      if (isCorrect) {
        let masteryObj = null;
        if (quizItem.quizType === "nodeDescription") {
          masteryObj = node.descriptionMastery;
        } else {
          masteryObj = node.masteryLevel;
        }
        if (masteryObj && masteryObj.level < 9) {
          const newMastery = {
            level: masteryObj.level + 1,
            lastTestDate: today,
          };
          if (quizItem.quizType === "nodeDescription") {
            this.$set(node, "descriptionMastery", newMastery);
          } else {
            this.$set(node, "masteryLevel", newMastery);
          }
        }
        this.dtPlayCorrectSound();
        // 答对动画
        this.dtMasteryLevelAnimating = "dt-mastery-correct";
        setTimeout(() => {
          this.dtMasteryLevelAnimating = "";
        }, 600);
      } else {
        const newMastery = { level: 1, lastTestDate: today };
        if (quizItem.quizType === "nodeDescription") {
          this.$set(node, "descriptionMastery", newMastery);
        } else {
          this.$set(node, "masteryLevel", newMastery);
        }
        this.dtPlayWrongSound();
        // 答错动画
        this.dtMasteryLevelAnimating = "dt-mastery-wrong";
        setTimeout(() => {
          this.dtMasteryLevelAnimating = "";
        }, 600);
      }

      this.dtSaveCurrentMindMap();
      this.dtQuizAnswered.push(quizItem.quizId);
      this.dtQuizShowAnswer = true;
    },

    // 思维导图编辑方法
    dtUpdateContainerSize() {
      if (this.dtCurrentPage === "mindmap") {
        this.dtContainerWidth = window.innerWidth;
        this.dtContainerHeight = window.innerHeight;
        this.dtUpdatePositions();
      }
      if (
        !this.isMobile &&
        this.currentView === "mindMaps" &&
        this.dtCurrentPage === "mindmap"
      ) {
        document.body.classList.add("mistakebook-no-scroll");
      } else {
        document.body.classList.remove("mistakebook-no-scroll");
      }
    },
    // 拖拽方法
    dtStartDrag(e) {
      // 如果正在拖拽节点，则不处理
      if (this.dtIsNodeDragging) return;

      // 检查点击的目标元素（含子元素，如按钮内的图标）
      const excluded = e.target.closest
        ? e.target.closest(
            ".dt-btn, .dt-resize-handle, .dt-drag-handle, .dt-name-input, .dt-node-audios, .dt-node-tags"
          )
        : null;
      if (
        excluded ||
        (e.target.classList &&
          (e.target.classList.contains("dt-btn") ||
            e.target.classList.contains("dt-resize-handle") ||
            e.target.classList.contains("dt-drag-handle") ||
            e.target.classList.contains("dt-name-input")))
      ) {
        return;
      }

      this.dtIsDragging = true;

      // 获取触摸或鼠标位置
      const clientX =
        e.type === "touchstart" ? e.touches[0].clientX : e.clientX;
      const clientY =
        e.type === "touchstart" ? e.touches[0].clientY : e.clientY;

      this.dtDragStartX = clientX - this.dtOffsetX;
      this.dtDragStartY = clientY - this.dtOffsetY;
    },
    dtOnDrag(e) {
      if (!this.dtIsDragging) return;

      // 获取触摸或鼠标位置
      const clientX = e.type === "touchmove" ? e.touches[0].clientX : e.clientX;
      const clientY = e.type === "touchmove" ? e.touches[0].clientY : e.clientY;

      this.dtOffsetX = clientX - this.dtDragStartX;
      this.dtOffsetY = clientY - this.dtDragStartY;
    },
    dtEndDrag() {
      this.dtIsDragging = false;
    },
    // 节点拖拽方法
    dtStartNodeDrag(e, node) {
      if (this.dtIsFullscreen) return;
      // 阻止默认行为，防止触发触摸事件
      if (e.type === "touchstart") {
        e.preventDefault();
      }

      this.dtIsNodeDragging = true;
      this.dtDragNode = node;
      this._dtDragSnapshotTaken = false;

      // 获取触摸或鼠标位置
      const clientX =
        e.type === "touchstart" ? e.touches[0].clientX : e.clientX;
      const clientY =
        e.type === "touchstart" ? e.touches[0].clientY : e.clientY;

      this.dtNodeDragStartX = clientX;
      this.dtNodeDragStartY = clientY;
      this.dtDragStartNodeX = node.x;
      this.dtDragStartNodeY = node.y;
      // 记录拖拽开始时一级节点的侧信息（用于双侧布局检测跨侧移动）
      this.dtDragStartSide = node._side || null;

      // 记录所有展开的子节点相对于拖拽节点的偏移
      this.dtDragChildOffsets = {};
      const collectChildOffsets = (parentId) => {
        const children = this.dtNodes.filter(
          (n) => n.parentId === parentId && !this.dtIsNodeHidden(n)
        );
        children.forEach((child) => {
          this.dtDragChildOffsets[child.id] = {
            dx: child.x - node.x,
            dy: child.y - node.y,
          };
          collectChildOffsets(child.id);
        });
      };
      collectChildOffsets(node.id);

      document.addEventListener("mousemove", this.dtOnNodeDrag);
      document.addEventListener("mouseup", this.dtEndNodeDrag);
      document.addEventListener("touchmove", this.dtOnNodeDrag, {
        passive: false,
      });
      document.addEventListener("touchend", this.dtEndNodeDrag);
    },
    dtOnNodeDrag(e) {
      if (!this.dtIsNodeDragging || !this.dtDragNode) return;

      // 阻止默认行为
      if (e.type === "touchmove") {
        e.preventDefault();
      }

      // 获取触摸或鼠标位置
      const clientX = e.type === "touchmove" ? e.touches[0].clientX : e.clientX;
      const clientY = e.type === "touchmove" ? e.touches[0].clientY : e.clientY;

      const deltaX = clientX - this.dtNodeDragStartX;
      const deltaY = clientY - this.dtNodeDragStartY;

      // 考虑画布缩放比例，鼠标移动的像素需要除以缩放比例
      const scale = this.dtScale || 1;
      const newX = this.dtDragStartNodeX + deltaX / scale;
      const newY = this.dtDragStartNodeY + deltaY / scale;
      if (!this._dtDragSnapshotTaken) {
        this.dtSaveSnapshot();
        this._dtDragSnapshotTaken = true;
      }
      this.dtDragNode.x = newX;
      this.dtDragNode.y = newY;

      // 子节点跟着一起移动
      if (this.dtDragChildOffsets) {
        Object.keys(this.dtDragChildOffsets).forEach((childId) => {
          const child = this.dtNodes.find((n) => n.id === childId);
          if (child) {
            const offset = this.dtDragChildOffsets[childId];
            child.x = newX + offset.dx;
            child.y = newY + offset.dy;
          }
        });
      }

      // 检测目标节点
      const targetNode = this.dtFindNodeAtPosition(
        this.dtDragNode.x,
        this.dtDragNode.y,
        this.dtDragNode
      );

      // 更新高亮状态
      if (this.dtTargetNode) {
        this.$set(this.dtTargetNode, "isTarget", false);
      }
      if (targetNode && targetNode.id !== this.dtDragNode.id) {
        this.$set(targetNode, "isTarget", true);
        this.dtTargetNode = targetNode;

        // 计算拖拽节点左上角相对于目标节点的位置
        const dragX = this.dtDragNode.x;
        const dragY = this.dtDragNode.y;
        const targetW = targetNode.width || 120;
        const targetH = targetNode.height || 40;
        const targetCenterX = targetNode.x + targetW / 2;
        const targetCenterY = targetNode.y + targetH / 2;

        // 归一化到 [-1, 1]
        const relX = (dragX - targetCenterX) / (targetW / 2);
        const relY = (dragY - targetCenterY) / (targetH / 2);

        // 情形一：左下半部分 -> 同级节点（水平虚线）
        // 左半部分: relX < 0, 下半部分: relY > 0
        if (relX < 0 && relY > 0) {
          this.dtDropZoneType = "sibling";
        } else if (relX >= 0) {
          // 情形二：右半部分 -> 子节点（垂直虚线）
          this.dtDropZoneType = "child";
        } else if (
          // 情形三：双侧模式下，根节点的右侧一级子节点拖拽到根节点左半侧（左上区域）-> 移动到左侧（垂直虚线）
          this.dtSettings.expandDirection === "both" &&
          targetNode.level === 1 &&
          this.dtDragNode.level === 2 &&
          this.dtDragNode.parentId === targetNode.id &&
          this.dtDragStartSide === "right"
        ) {
          this.dtDropZoneType = "moveToLeft";
        } else {
          this.dtDropZoneType = null;
        }
      } else {
        this.dtTargetNode = null;
        this.dtDropZoneType = null;
      }

      // 拖拽过程中只更新被拖拽节点与子节点之间的连线，不更新与父节点的连线
      this.dtUpdateDragSubtreeLines(this.dtDragNode);
    },
    dtEndNodeDrag() {
      if (!this.dtIsNodeDragging || !this.dtDragNode) return;

      const draggedNode = this.dtDragNode;
      const targetNode = this.dtFindNodeAtPosition(
        draggedNode.x,
        draggedNode.y,
        draggedNode
      );

      // 保存放置区域类型并清除
      const dropZoneType = this.dtDropZoneType;

      // 清除高亮状态
      if (this.dtTargetNode) {
        this.$set(this.dtTargetNode, "isTarget", false);
        this.dtTargetNode = null;
      }
      this.dtDropZoneType = null;

      if (targetNode && targetNode.id !== draggedNode.id) {
        if (dropZoneType === "sibling") {
          // 情形一：变成同级节点，放于目标节点下方
          const isRootTarget = targetNode.level === 1;
          if (isRootTarget && draggedNode.level === 1) {
            alert("当前节点已经是根节点！");
          } else {
            const msg = isRootTarget
              ? "是否将当前节点变为高亮根节点的同级节点，即新的根节点？"
              : "是否将当前节点变成该节点的同级节点，并放在其下方？";
            if (confirm(msg)) {
              this.dtSaveSnapshot();
              this.dtRunWithIdSync(() =>
                this.dtMakeNodeSibling(draggedNode, targetNode)
              );
            }
          }
        } else if (dropZoneType === "child") {
          // 情形二：变成子节点（以前的逻辑）
          if (targetNode.id !== draggedNode.parentId) {
            if (confirm("确定要将当前节点移动为高亮节点的子节点吗？")) {
              this.dtSaveSnapshot();
              this.dtRunWithIdSync(() =>
                this.dtMoveNodeToTarget(draggedNode, targetNode)
              );
            }
          }
        } else if (dropZoneType === "moveToLeft") {
          // 情形三：双侧模式下，将根节点的右侧一级子节点移动到根节点左侧
          if (confirm("是否将当前一级节点移动到根节点左侧？")) {
            draggedNode.side = "left";
            // 标记为已处理跨侧移动，避免后续自动检测重复调整
            this.dtDragStartSide = "left";
          }
        }
      } else if (!targetNode && draggedNode.level === 1) {
        // 根节点拖拽无覆盖，标记为手动定位
        draggedNode._manualX = draggedNode.x;
        draggedNode._manualY = draggedNode.y;
      }
      // 检测一级节点跨侧移动（双侧布局模式）- 直接修改 side 属性
      if (
        this.dtSettings.expandDirection === "both" &&
        draggedNode.level === 2
      ) {
        const rootNode = this.dtNodes.find(
          (n) => n.id === draggedNode.parentId
        );
        if (rootNode && this.dtDragStartSide !== null) {
          const rootX = rootNode.x + (rootNode.width || 120) / 2;
          // 根据拖拽节点的x位置判断用户意图的侧
          const endSide = draggedNode.x < rootX ? "left" : "right";
          if (this.dtDragStartSide !== endSide) {
            const msg =
              endSide === "left"
                ? "是否将当前一级节点移动到根节点左侧？"
                : "是否将当前一级节点移动到根节点右侧？";
            if (confirm(msg)) {
              draggedNode.side = endSide;
            }
          }
        }
      }
      this.dtUpdatePositions();
      this.dtSaveCurrentMindMap();

      this.dtIsNodeDragging = false;
      this.dtDragNode = null;
      this.dtDragChildOffsets = null;
      this.dtDragStartSide = null;

      document.removeEventListener("mousemove", this.dtOnNodeDrag);
      document.removeEventListener("mouseup", this.dtEndNodeDrag);
      document.removeEventListener("touchmove", this.dtOnNodeDrag);
      document.removeEventListener("touchend", this.dtEndNodeDrag);
    },
    dtFindNodeAtPosition(x, y, excludeNode) {
      const nodeWidth = excludeNode.width || 120;
      const nodeHeight = excludeNode.height || 40;

      for (const node of this.dtNodes) {
        if (node.id === excludeNode.id) continue;
        if (this.dtIsNodeHidden(node)) continue;

        const nw = node.width || 120;
        const nh = node.height || 40;

        if (
          x < node.x + nw &&
          x + nodeWidth > node.x &&
          y < node.y + nh &&
          y + nodeHeight > node.y
        ) {
          return node;
        }
      }
      return null;
    },
    dtMoveNodeToTarget(draggedNode, targetNode) {
      if (this.dtIsDescendant(targetNode.id, draggedNode.id)) return;
      if (draggedNode.parentId === targetNode.id) return;

      const oldId = draggedNode.id;
      const newParentId = targetNode.id;
      const newLevel = targetNode.level + 1;

      draggedNode.parentId = newParentId;
      draggedNode.level = newLevel;

      if (!this.dtChildCount[newParentId]) {
        this.dtChildCount[newParentId] = 0;
      }
      this.dtChildCount[newParentId]++;
      const newId = `${newParentId}.${this.dtChildCount[newParentId]}`;

      this.dtUpdateChildrenId(oldId, newId, newLevel);
      draggedNode.id = newId;
    },
    dtMakeNodeRoot(draggedNode) {
      if (draggedNode.level === 1) return;

      const oldId = draggedNode.id;
      const rootNodes = this.dtNodes.filter((n) => n.level === 1);
      const maxRootId = rootNodes.reduce((max, node) => {
        const num = parseInt(node.id, 10);
        return !isNaN(num) && num > max ? num : max;
      }, 0);
      const newId = String(maxRootId + 1);

      // 更新当前节点
      draggedNode.id = newId;
      draggedNode.level = 1;
      draggedNode.parentId = null;

      // 递归更新子节点的 id、level 和 parentId
      const updateChildren = (parentId, newParentId, parentLevel) => {
        const children = this.dtNodes.filter((n) => n.parentId === parentId);
        children.forEach((child) => {
          child.level = parentLevel + 1;
          child.parentId = newParentId;
          if (!this.dtChildCount[newParentId]) {
            this.dtChildCount[newParentId] = 0;
          }
          this.dtChildCount[newParentId]++;
          const newChildId = `${newParentId}.${this.dtChildCount[newParentId]}`;
          const oldChildId = child.id;
          child.id = newChildId;
          updateChildren(oldChildId, newChildId, child.level);
        });
      };

      updateChildren(oldId, newId, 1);
      this.dtChildCount[newId] = 0;
    },
    dtMakeNodeSibling(draggedNode, targetNode) {
      // 将 draggedNode 变成 targetNode 的同级节点（相同父节点），并放在其下方
      // 不能把节点移到自己的子树里
      if (this.dtIsDescendant(targetNode.id, draggedNode.id)) return;

      const newParentId = targetNode.parentId || null;
      const newLevel = targetNode.level;

      // 如果已经是同级节点（相同父节点），不需要改变 parentId 和 level
      if (draggedNode.parentId !== newParentId) {
        // 从原父节点移除
        draggedNode.parentId = newParentId;
        draggedNode.level = newLevel;

        // 生成新 id
        if (newParentId) {
          if (!this.dtChildCount[newParentId]) {
            this.dtChildCount[newParentId] = 0;
          }
          this.dtChildCount[newParentId]++;
          const newId = `${newParentId}.${this.dtChildCount[newParentId]}`;
          this.dtUpdateChildrenId(draggedNode.id, newId, newLevel);
          draggedNode.id = newId;
        } else {
          // 变成根节点
          const rootNodes = this.dtNodes.filter((n) => n.level === 1);
          const maxRootId = rootNodes.reduce((max, node) => {
            const num = parseInt(node.id, 10);
            return !isNaN(num) && num > max ? num : max;
          }, 0);
          const newId = String(maxRootId + 1);
          const oldId = draggedNode.id;
          draggedNode.id = newId;

          // 递归更新子节点
          const updateChildren = (parentId, newParentId, parentLevel) => {
            const children = this.dtNodes.filter(
              (n) => n.parentId === parentId
            );
            children.forEach((child) => {
              child.level = parentLevel + 1;
              child.parentId = newParentId;
              if (!this.dtChildCount[newParentId]) {
                this.dtChildCount[newParentId] = 0;
              }
              this.dtChildCount[newParentId]++;
              const newChildId = `${newParentId}.${this.dtChildCount[newParentId]}`;
              const oldChildId = child.id;
              child.id = newChildId;
              updateChildren(oldChildId, newChildId, child.level);
            });
          };
          updateChildren(oldId, newId, 1);
          this.dtChildCount[newId] = 0;
        }
      }

      // 将 draggedNode 移动到 targetNode 下方（紧跟在 targetNode 之后）
      if (newParentId) {
        const siblings = this.dtNodes.filter((n) => n.parentId === newParentId);
        siblings.sort((a, b) =>
          a.id.localeCompare(b.id, undefined, { numeric: true })
        );
        const currentIndex = siblings.findIndex((n) => n.id === targetNode.id);
        const newNodeIndex = siblings.findIndex((n) => n.id === draggedNode.id);

        if (newNodeIndex !== currentIndex + 1) {
          // 需要调整位置：将 draggedNode 移动到 targetNode 紧后方
          if (newNodeIndex > currentIndex + 1) {
            // draggedNode 在 targetNode 之后超过1位，向前移动
            for (let i = newNodeIndex; i > currentIndex + 1; i--) {
              const nodeA = siblings[i];
              const nodeB = siblings[i - 1];
              const idA = nodeA.id;
              const idB = nodeB.id;
              const childrenA = this.dtNodes.filter((n) => n.parentId === idA);
              const childrenB = this.dtNodes.filter((n) => n.parentId === idB);

              this.$set(nodeA, "id", idB);
              this.$set(nodeB, "id", idA);

              childrenA.forEach((child) => {
                this.$set(child, "parentId", idB);
              });
              childrenB.forEach((child) => {
                this.$set(child, "parentId", idA);
              });
              this.dtSyncNodeIdMap({ [idA]: idB, [idB]: idA });

              siblings[i] = nodeB;
              siblings[i - 1] = nodeA;
            }
          } else if (newNodeIndex < currentIndex) {
            // draggedNode 在 targetNode 之前，向后移动到 targetNode 之后
            for (let i = newNodeIndex; i < currentIndex; i++) {
              const nodeA = siblings[i];
              const nodeB = siblings[i + 1];
              const idA = nodeA.id;
              const idB = nodeB.id;
              const childrenA = this.dtNodes.filter((n) => n.parentId === idA);
              const childrenB = this.dtNodes.filter((n) => n.parentId === idB);

              this.$set(nodeA, "id", idB);
              this.$set(nodeB, "id", idA);

              childrenA.forEach((child) => {
                this.$set(child, "parentId", idB);
              });
              childrenB.forEach((child) => {
                this.$set(child, "parentId", idA);
              });
              this.dtSyncNodeIdMap({ [idA]: idB, [idB]: idA });

              siblings[i] = nodeB;
              siblings[i + 1] = nodeA;
            }
          }
          // 如果 newNodeIndex === currentIndex + 1，不需要移动
        }
      }
    },
    dtIsDescendant(nodeId, ancestorId) {
      const node = this.dtNodes.find((n) => n.id === nodeId);
      if (!node || !node.parentId) return false;
      if (node.parentId === ancestorId) return true;
      return this.dtIsDescendant(node.parentId, ancestorId);
    },
    dtSyncNodeIdMap(idMap) {
      const mapId = (id) =>
        id != null && Object.prototype.hasOwnProperty.call(idMap, id)
          ? idMap[id]
          : id;
      this.dtCollapsedNodes = [
        ...new Set(this.dtCollapsedNodes.map(mapId)),
      ];
      this.dtSummaries.forEach((s) => {
        ["startNodeId", "endNodeId", "parentId"].forEach((field) => {
          const mapped = mapId(s[field]);
          if (mapped !== s[field]) this.$set(s, field, mapped);
        });
      });
      // ID 变更后原测验队列中的 quizId/题目引用会失效，直接退出测验
      if (this.dtIsQuizMode) this.dtCloseQuiz();
    },
    dtRunWithIdSync(mutator) {
      const oldIds = new Map();
      this.dtNodes.forEach((n) => oldIds.set(n, n.id));
      mutator();
      const idMap = {};
      let changed = false;
      this.dtNodes.forEach((n) => {
        const oldId = oldIds.get(n);
        if (oldId !== undefined && oldId !== n.id) {
          idMap[oldId] = n.id;
          changed = true;
        }
      });
      if (changed) this.dtSyncNodeIdMap(idMap);
    },
    dtNormalizeChildCount() {
      this.dtNodes.forEach((node) => {
        if (!node.parentId) return;
        const suffix = String(node.id).split(".").pop();
        const index = parseInt(suffix, 10);
        if (!isNaN(index)) {
          this.dtChildCount[node.parentId] = Math.max(
            this.dtChildCount[node.parentId] || 0,
            index
          );
        }
      });
    },
    dtUpdateChildrenId(parentId, newParentId, parentLevel) {
      const children = this.dtNodes.filter((n) => n.parentId === parentId);
      children.forEach((child) => {
        child.level = parentLevel + 1;
        child.parentId = newParentId;
        if (!this.dtChildCount[newParentId]) {
          this.dtChildCount[newParentId] = 0;
        }
        this.dtChildCount[newParentId]++;
        const newChildId = `${newParentId}.${this.dtChildCount[newParentId]}`;
        const oldChildId = child.id;
        child.id = newChildId;
        this.dtUpdateChildrenId(oldChildId, newChildId, child.level);
      });
    },
    // resize 方法
    dtStartResize(e, node) {
      if (this.dtIsFullscreen) return;
      // 阻止默认行为
      if (e.type === "touchstart") {
        e.preventDefault();
      }

      this.dtSaveSnapshot();
      this.dtIsResizing = true;
      this.dtResizeNode = node;

      // 获取触摸或鼠标位置
      const clientX =
        e.type === "touchstart" ? e.touches[0].clientX : e.clientX;
      const clientY =
        e.type === "touchstart" ? e.touches[0].clientY : e.clientY;

      this.dtResizeStartX = clientX;
      this.dtResizeStartY = clientY;
      this.dtResizeStartWidth = node.width || 120;
      this.dtResizeStartHeight = node.height || 40;

      document.addEventListener("mousemove", this.dtOnResize);
      document.addEventListener("mouseup", this.dtEndResize);
      document.addEventListener("touchmove", this.dtOnResize, {
        passive: false,
      });
      document.addEventListener("touchend", this.dtEndResize);
    },
    dtOnResize(e) {
      if (!this.dtIsResizing) return;

      // 阻止默认行为
      if (e.type === "touchmove") {
        e.preventDefault();
      }

      // 获取触摸或鼠标位置
      const clientX = e.type === "touchmove" ? e.touches[0].clientX : e.clientX;
      const clientY = e.type === "touchmove" ? e.touches[0].clientY : e.clientY;

      const deltaX = clientX - this.dtResizeStartX;
      const deltaY = clientY - this.dtResizeStartY;

      // 考虑画布缩放比例，鼠标移动的像素需要除以缩放比例
      const scale = this.dtScale || 1;
      const newWidth = Math.max(80, this.dtResizeStartWidth + deltaX / scale);
      const newHeight = Math.max(30, this.dtResizeStartHeight + deltaY / scale);

      this.dtResizeNode.width = newWidth;
      this.dtResizeNode.height = newHeight;
      this.dtResizeNode.isManualSize = true;

      this.dtUpdatePositions();
    },
    dtEndResize() {
      this.dtIsResizing = false;
      this.dtResizeNode = null;
      this.dtSaveCurrentMindMap();

      document.removeEventListener("mousemove", this.dtOnResize);
      document.removeEventListener("mouseup", this.dtEndResize);
      document.removeEventListener("touchmove", this.dtOnResize);
      document.removeEventListener("touchend", this.dtEndResize);
    },
    // 编辑方法
    dtStartEdit(node) {
      if (this.dtIsFullscreen) return;
      this.dtEditingNode = node;
      const level = node.level - 1;
      this.dtEditingContent =
        (node.level == 1 && node.content == "<p>中心主题</p>") ||
        (node.level !== 1 && node.content == "<p>" + level + "级主题</p>")
          ? ""
          : node.content;
      this.openQuestionEditor(this.dtEditingContent, 31);
    },
    dtSaveEdit() {
      if (this.dtEditingNode) {
        this.dtSaveSnapshot();

        this.dtEditingNode.content = this.dtEditingContent;

        // 笔记节点不参与自动调整和布局更新
        if (this.dtEditingNode.id !== "__note__") {
          // 宽度优先：先扩展宽度到最大，再扩展高度到最大
          const emSize = this.dtSettings.defaultFontSize || 16;
          const maxWidth = this.dtSettings.maxNodeWidth * emSize;
          const maxHeight = this.dtSettings.maxNodeHeight * emSize;
          const minWidth = 80;
          const minHeight = 40;
          const extraWidth = this.dtEditingNode.level === 1 ? emSize * 0.5 : 0;
          const paddingX = 24;
          const paddingY = 16;
          const borderWidth = 4;
          const extraHeight = 12;
          const contentHtml = this.ex(this.dtEditingNode.content);

          // 第一次：不限制宽度，测量单行内容宽度
          const tempEl1 = document.createElement("div");
          tempEl1.innerHTML = contentHtml;
          tempEl1.style.visibility = "hidden";
          tempEl1.style.position = "absolute";
          tempEl1.style.display = "inline-block";
          tempEl1.style.fontSize = this.dtSettings.defaultFontSize + "px";
          tempEl1.style.fontFamily = this.dtSettings.defaultFontFamily;
          tempEl1.style.whiteSpace = "nowrap";
          tempEl1.style.wordBreak = "break-word";
          tempEl1.style.lineHeight = "1.5";
          document.body.appendChild(tempEl1);
          const singleLineWidth = tempEl1.offsetWidth;
          const singleLineHeight = tempEl1.offsetHeight;
          document.body.removeChild(tempEl1);

          let targetWidth;
          let targetHeight;
          let contentHeightAtTargetWidth;

          const neededSingleLineWidth =
            singleLineWidth + paddingX + extraWidth + borderWidth;

          if (neededSingleLineWidth <= maxWidth) {
            // 内容一行就能放下，宽度 = 内容宽度 + padding + border
            targetWidth = Math.max(minWidth, neededSingleLineWidth);
            contentHeightAtTargetWidth = singleLineHeight;
            targetHeight = Math.min(
              Math.max(
                minHeight,
                singleLineHeight + paddingY + borderWidth + extraHeight
              ),
              maxHeight
            );
          } else {
            // 内容一行放不下，宽度设为最大宽度，计算换行后的高度
            targetWidth = maxWidth;
            const contentWidth = targetWidth - paddingX - borderWidth;
            const tempEl2 = document.createElement("div");
            tempEl2.innerHTML = contentHtml;
            tempEl2.style.visibility = "hidden";
            tempEl2.style.position = "absolute";
            tempEl2.style.display = "inline-block";
            tempEl2.style.fontSize = this.dtSettings.defaultFontSize + "px";
            tempEl2.style.fontFamily = this.dtSettings.defaultFontFamily;
            tempEl2.style.whiteSpace = "pre-wrap";
            tempEl2.style.wordBreak = "break-word";
            tempEl2.style.lineHeight = "1.5";
            tempEl2.style.width = contentWidth + "px";
            document.body.appendChild(tempEl2);
            contentHeightAtTargetWidth = tempEl2.offsetHeight;
            document.body.removeChild(tempEl2);
            targetHeight = Math.min(
              Math.max(
                minHeight,
                contentHeightAtTargetWidth +
                  paddingY +
                  borderWidth +
                  extraHeight
              ),
              maxHeight
            );
          }

          // 应用新尺寸，使用$set确保响应式更新
          this.$set(this.dtEditingNode, "width", targetWidth);
          this.$set(this.dtEditingNode, "height", targetHeight);

          // 设置滚动标记
          this.$set(
            this.dtEditingNode,
            "needScroll",
            contentHeightAtTargetWidth + paddingY + borderWidth + extraHeight >
              maxHeight
          );

          // 重置手动调整标记，因为内容变了
          this.$set(this.dtEditingNode, "isManualSize", false);

          this.dtUpdatePositions();
        }
        if (
          this.dtIsQuizMode &&
          this.dtQuizCurrentNode &&
          this.dtQuizCurrentNode.quizType === "nodeContent" &&
          this.dtQuizCurrentNode.node.id === this.dtEditingNode.id
        ) {
          this.$set(
            this.dtQuizNodes[this.dtQuizCurrentIndex],
            "content",
            this.dtEditingNode.content
          );
          this.dtAllBlankAnswers = this.dtGetAllBlankAnswers();
          if (this.dtQuizCurrentNode.displayType === "choice") {
            const newOptions = this.dtGetChoiceOptions(
              this.dtQuizNodes[this.dtQuizCurrentIndex]
            );
            this.$set(
              this.dtQuizNodes[this.dtQuizCurrentIndex],
              "options",
              newOptions
            );
            if (this.dtQuizUserAnswers[this.dtQuizCurrentNode.quizId]) {
              this.$delete(
                this.dtQuizUserAnswers,
                this.dtQuizCurrentNode.quizId
              );
            }
          }
        }
        this.dtSaveCurrentMindMap();
      }
      this.dtCancelEdit();
    },
    dtAutoResizeNode(node) {
      if (node.isManualSize) return;

      const emSize = this.dtSettings.defaultFontSize || 16;
      const maxWidth = this.dtSettings.maxNodeWidth * emSize;
      const maxHeight = this.dtSettings.maxNodeHeight * emSize;
      const minWidth = 80;
      const minHeight = 40;
      const extraWidth = node.level === 1 ? emSize * 0.5 : 0;
      const paddingX = 24;
      const paddingY = 16;
      const borderWidth = 4;
      const extraHeight = 12;
      const contentHtml = this.ex(node.content);

      // 第一次：不限制宽度，测量单行内容宽度
      const tempEl1 = document.createElement("div");
      tempEl1.innerHTML = contentHtml;
      tempEl1.style.visibility = "hidden";
      tempEl1.style.position = "absolute";
      tempEl1.style.display = "inline-block";
      tempEl1.style.fontSize = this.dtSettings.defaultFontSize + "px";
      tempEl1.style.fontFamily = this.dtSettings.defaultFontFamily;
      tempEl1.style.whiteSpace = "nowrap";
      tempEl1.style.wordBreak = "break-word";
      tempEl1.style.lineHeight = "1.5";
      tempEl1.style.maxWidth = "none";
      document.body.appendChild(tempEl1);
      const singleLineWidth = tempEl1.offsetWidth;
      const singleLineHeight = tempEl1.offsetHeight;
      document.body.removeChild(tempEl1);

      let targetWidth;
      let targetHeight;
      let contentHeightAtTargetWidth;

      const neededSingleLineWidth =
        singleLineWidth + paddingX + extraWidth + borderWidth;

      if (neededSingleLineWidth <= maxWidth) {
        // 内容一行就能放下，宽度 = 内容宽度 + padding + border
        targetWidth = Math.max(minWidth, neededSingleLineWidth);
        contentHeightAtTargetWidth = singleLineHeight;
        targetHeight = Math.min(
          Math.max(
            minHeight,
            singleLineHeight + paddingY + borderWidth + extraHeight
          ),
          maxHeight
        );
      } else {
        // 内容一行放不下，宽度设为最大宽度，计算换行后的高度
        targetWidth = maxWidth;
        const contentWidth = targetWidth - paddingX - borderWidth;
        const tempEl2 = document.createElement("div");
        tempEl2.innerHTML = contentHtml;
        tempEl2.style.visibility = "hidden";
        tempEl2.style.position = "absolute";
        tempEl2.style.display = "inline-block";
        tempEl2.style.fontSize = this.dtSettings.defaultFontSize + "px";
        tempEl2.style.fontFamily = this.dtSettings.defaultFontFamily;
        tempEl2.style.whiteSpace = "pre-wrap";
        tempEl2.style.wordBreak = "break-word";
        tempEl2.style.lineHeight = "1.5";
        tempEl2.style.width = contentWidth + "px";
        tempEl2.style.maxWidth = contentWidth + "px";
        document.body.appendChild(tempEl2);
        contentHeightAtTargetWidth = tempEl2.offsetHeight;
        document.body.removeChild(tempEl2);
        targetHeight = Math.min(
          Math.max(
            minHeight,
            contentHeightAtTargetWidth + paddingY + borderWidth + extraHeight
          ),
          maxHeight
        );
      }

      // 应用新尺寸，使用$set确保响应式更新
      this.$set(node, "width", targetWidth);
      this.$set(node, "height", targetHeight);

      // 设置滚动标记
      this.$set(
        node,
        "needScroll",
        contentHeightAtTargetWidth + paddingY + borderWidth + extraHeight >
          maxHeight
      );
    },
    dtCancelEdit() {
      this.dtEditingNode = null;
      this.dtEditingContent = "";
    },
    // 注释编辑方法
    dtAddComment() {
      if (this.dtSelectedNode) {
        this.dtOpenDescriptionEdit(this.dtSelectedNode);
      }
    },
    dtOpenDescriptionView(node) {
      this.dtCurrentDescriptionNode = node;
      this.dtIsDescriptionViewOpen = true;
    },
    dtCloseDescriptionView() {
      this.dtIsDescriptionViewOpen = false;
      this.dtCurrentDescriptionNode = null;
    },
    dtOpenDescriptionEdit(node) {
      if (this.dtIsFullscreen) return;
      this.dtEditingDescriptionNode = node;
      this.dtEditingDescription = node.description || "";
      this.openQuestionEditor(this.dtEditingDescription, 32);
    },
    dtSaveDescription() {
      if (this.dtEditingDescriptionNode) {
        this.dtSaveSnapshot();

        this.$set(
          this.dtEditingDescriptionNode,
          "description",
          this.dtEditingDescription
        );
        const today = this.dtLocalDate();
        if (!this.dtEditingDescriptionNode.descriptionMastery) {
          this.$set(this.dtEditingDescriptionNode, "descriptionMastery", {
            level: 1,
            lastTestDate: today,
          });
        } else {
          this.$set(this.dtEditingDescriptionNode, "descriptionMastery", {
            level: this.dtEditingDescriptionNode.descriptionMastery.level,
            lastTestDate: today,
          });
        }
        if (
          this.dtIsQuizMode &&
          this.dtQuizCurrentNode &&
          this.dtQuizCurrentNode.quizType === "nodeDescription" &&
          this.dtQuizCurrentNode.node.id === this.dtEditingDescriptionNode.id
        ) {
          this.$set(
            this.dtQuizNodes[this.dtQuizCurrentIndex],
            "content",
            this.dtEditingDescriptionNode.description
          );
          this.dtAllBlankAnswers = this.dtGetAllBlankAnswers();
          if (this.dtQuizCurrentNode.displayType === "choice") {
            const newOptions = this.dtGetChoiceOptions(
              this.dtQuizNodes[this.dtQuizCurrentIndex]
            );
            this.$set(
              this.dtQuizNodes[this.dtQuizCurrentIndex],
              "options",
              newOptions
            );
            if (this.dtQuizUserAnswers[this.dtQuizCurrentNode.quizId]) {
              this.$delete(
                this.dtQuizUserAnswers,
                this.dtQuizCurrentNode.quizId
              );
            }
          }
        }
        this.dtSaveCurrentMindMap();
      }
    },
    dtCancelDescriptionEdit() {
      this.dtEditingDescriptionNode = null;
      this.dtEditingDescription = "";
    },
    // 附件相关方法
    dtAddAttachmentBtn() {
      if (this.dtSelectedNode) {
        this.dtOpenAttachmentList(this.dtSelectedNode);
      }
    },
    dtOpenAttachmentList(node) {
      this.dtIsAttachmentListOpen = true;
      this.dtCurrentAttachmentNode = node;
    },
    dtCloseAttachmentList() {
      this.dtIsAttachmentListOpen = false;
      this.dtCurrentAttachmentNode = null;
    },
    // 标签相关方法
    dtOpenTagEditor() {
      if (!this.dtSelectedNode) return;
      this.dtTagEditorNode = this.dtSelectedNode;
      const tags = this.dtSelectedNode.tags || [];
      this.dtTagEditorContent = tags.join(" ");
      this.dtIsTagEditorOpen = true;
      this.$nextTick(() => {
        if (this.$refs.dtTagInput) {
          this.$refs.dtTagInput.focus();
        }
      });
    },
    dtCloseTagEditor() {
      this.dtIsTagEditorOpen = false;
      this.dtTagEditorNode = null;
      this.dtTagEditorContent = "";
    },
    dtSaveTags() {
      if (!this.dtTagEditorNode) return;
      const tags = this.dtTagEditorContent
        .split(/\s+/)
        .map((t) => t.trim())
        .filter((t) => t);
      this.$set(this.dtTagEditorNode, "tags", tags);
      this.dtSaveCurrentMindMap();
      this.dtCloseTagEditor();
    },
    dtAppendTag(tag) {
      const current = this.dtTagEditorContent.trim();
      if (current) {
        this.dtTagEditorContent = current + " " + tag;
      } else {
        this.dtTagEditorContent = tag;
      }
    },
    dtSelectTag(tag) {
      if (this.dtSelectedTag === "__favorite__") {
        // 如果之前选的是收藏，先清除收藏高亮
        this.dtClearFavoriteHighlight();
      }
      this.dtSelectedTag = this.dtSelectedTag === tag ? "" : tag;
      if (this.dtSelectedTag) {
        this.dtHighlightNodesWithTag(this.dtSelectedTag);
      }
    },
    dtSelectFavorite() {
      if (this.dtSelectedTag === "__favorite__") {
        // 再次点击取消选择
        this.dtClearFavoriteHighlight();
        this.dtSelectedTag = "";
      } else {
        // 清除标签高亮
        this.dtClearTagHighlight();
        this.dtSelectedTag = "__favorite__";
        this.dtHighlightFavoriteNodes();
      }
    },
    dtHighlightFavoriteNodes() {
      const favoriteNodes = this.dtNodes.filter(
        (n) => n.isFavorite && !n.id.startsWith("summary_")
      );
      favoriteNodes.forEach((node) => {
        this.$set(node, "isHighlighted", true);
      });
    },
    dtClearFavoriteHighlight() {
      this.dtNodes.forEach((node) => {
        this.$set(node, "isHighlighted", false);
      });
    },
    dtHighlightNodesWithTag(tag) {
      this.dtNodes.forEach((node) => {
        if (node.tags && node.tags.includes(tag)) {
          this.$set(node, "isHighlighted", true);
        } else {
          this.$set(node, "isHighlighted", false);
        }
      });
    },
    dtClearTagHighlight() {
      this.dtNodes.forEach((node) => {
        this.$set(node, "isHighlighted", false);
      });
    },
    dtToggleTagPanel() {
      this.dtTagPanelCollapsed = !this.dtTagPanelCollapsed;
    },
    dtGetTagNodeCount(tag) {
      return this.dtNodes.filter((n) => n.tags && n.tags.includes(tag)).length;
    },
    // 设置相关方法
    dtOpenSettings() {
      this.dtIsSettingsOpen = true;
    },
    dtCloseSettings() {
      this.dtIsSettingsOpen = false;
    },
    dtToggleFullscreen() {
      if (!this.dtIsFullscreen) {
        this.dtEnterFullscreen();
      } else {
        this.dtExitFullscreen();
      }
    },
    dtEnterFullscreen() {
      const element = document.documentElement;
      const request =
        element.requestFullscreen ||
        element.webkitRequestFullscreen ||
        element.msRequestFullscreen;
      if (!request) {
        alert("当前浏览器不支持全屏模式");
        return;
      }
      Promise.resolve(request.call(element))
        .then(() => {
          this.dtIsFullscreen = true;
        })
        .catch(() => {
          this.dtIsFullscreen = !!(
            document.fullscreenElement ||
            document.webkitFullscreenElement ||
            document.msFullscreenElement
          );
        });
    },
    dtExitFullscreen() {
      const exit =
        document.exitFullscreen ||
        document.webkitExitFullscreen ||
        document.msExitFullscreen;
      this.dtIsFullscreen = false;
      if (!exit) return;
      Promise.resolve(exit.call(document)).catch(() => {
        this.dtHandleFullscreenChange();
      });
    },
    dtHandleFullscreenChange() {
      this.dtIsFullscreen = !!(
        document.fullscreenElement ||
        document.webkitFullscreenElement ||
        document.msFullscreenElement
      );
    },

    dtResetSettings() {
      this.dtSettings = {
        defaultFontSize: 14,
        defaultFontFamily: "Microsoft YaHei",
        maxNodeWidth: 20,
        maxNodeHeight: 15,
        levelGap: 100,
        nodeGap: 60,
        lineStyle: "diverge",
        expandDirection: "horizontal",
        theme: "default",
        showBorder: true,
        bothSideLeftCount: null,
        speechLang: "zh-CN",
        speechRate: 1,
        speechVoice: "",
      };
    },
    // 搜索相关方法
    dtOpenSearch() {
      this.dtIsSearchOpen = true;
      if (
        this.dtSearchKeyword ||
        this.dtSearchFavoritesOnly ||
        this.dtSearchTag
      ) {
        this.dtPerformSearch();
      }
      this.$nextTick(() => {
        if (this.$refs.dtSearchInput) {
          this.$refs.dtSearchInput.focus();
        }
      });
    },
    dtCloseSearch() {
      this.dtIsSearchOpen = false;
      // 保留搜索条件，下次打开时仍可使用
    },
    dtToggleSearchTag(tag) {
      if (this.dtSearchTag === tag) {
        this.dtSearchTag = "";
      } else {
        this.dtSearchTag = tag;
      }
      this.dtPerformSearch();
    },
    dtClearSearchTag() {
      this.dtSearchTag = "";
      this.dtPerformSearch();
    },
    dtResetSearch() {
      this.dtClearSearchTag();
      this.dtSearchKeyword = "";
      this.dtSearchFavoritesOnly = false;
      this.dtSearchMasteryEnabled = false;
      this.dtSearchMasteryMin = 1;
      this.dtSearchMasteryMax = 9;
    },
    dtOnMasteryMinChange() {
      if (this.dtSearchMasteryMin < 1) this.dtSearchMasteryMin = 1;
      if (this.dtSearchMasteryMin > 9) this.dtSearchMasteryMin = 9;
      if (this.dtSearchMasteryMin > this.dtSearchMasteryMax) {
        this.dtSearchMasteryMax = this.dtSearchMasteryMin;
      }
      if (this.dtSearchMasteryEnabled) {
        this.dtPerformSearch();
      }
    },
    dtOnMasteryMaxChange() {
      if (this.dtSearchMasteryMax < 1) this.dtSearchMasteryMax = 1;
      if (this.dtSearchMasteryMax > 9) this.dtSearchMasteryMax = 9;
      if (this.dtSearchMasteryMax < this.dtSearchMasteryMin) {
        this.dtSearchMasteryMin = this.dtSearchMasteryMax;
      }
      if (this.dtSearchMasteryEnabled) {
        this.dtPerformSearch();
      }
    },
    dtPerformSearch() {
      const keyword = this.dtSearchKeyword.trim().toLowerCase();
      const favoritesOnly = this.dtSearchFavoritesOnly;
      const tagFilter = this.dtSearchTag;
      const masteryEnabled = this.dtSearchMasteryEnabled;
      const masteryMin = this.dtSearchMasteryMin;
      const masteryMax = this.dtSearchMasteryMax;

      // 如果没有任何筛选条件，则清空结果
      if (!keyword && !favoritesOnly && !tagFilter && !masteryEnabled) {
        this.dtSearchResults = [];
        return;
      }

      // 收集所有收藏的节点ID（用于快速判断）
      const favoriteIds = new Set(
        this.dtNodes.filter((n) => n.isFavorite).map((n) => n.id)
      );

      this.dtSearchResults = this.dtNodes
        .filter((node) => {
          // 检查概要节点，跳过
          if (node.id.startsWith("summary_")) {
            return false;
          }

          // 检查掌握程度筛选
          if (masteryEnabled) {
            const level =
              node.masteryLevel && node.masteryLevel.level
                ? node.masteryLevel.level
                : 1;
            if (level < masteryMin || level > masteryMax) {
              return false;
            }
          }

          // 首先检查收藏筛选
          if (favoritesOnly && !favoriteIds.has(node.id)) {
            return false;
          }

          // 检查标签筛选
          if (tagFilter) {
            const nodeTags = node.tags || [];
            if (!nodeTags.includes(tagFilter)) {
              return false;
            }
          }

          // 如果有关键字，检查是否匹配
          if (keyword) {
            const content = this.dtStripHtml(node.content).toLowerCase();
            const description = this.dtStripHtml(
              node.description || ""
            ).toLowerCase();
            return content.includes(keyword) || description.includes(keyword);
          }

          // 没有关键字但有其他筛选，返回匹配节点
          return true;
        })
        .map((node) => {
          const plainContent = this.dtStripHtml(node.content);

          // 先转义 HTML，再高亮已转义的纯文本，避免正则注入与 XSS
          let displayContent = this.dtEscapeHtml(plainContent);
          if (keyword) {
            const escapedKeyword = keyword.replace(
              /[.*+?^${}()|[\]\\]/g,
              "\\$&"
            );
            const regex = new RegExp(`(${escapedKeyword})`, "gi");
            displayContent = displayContent.replace(
              regex,
              (match) => `<span class="dt-search-highlight">${match}</span>`
            );
          }

          // 添加收藏标识
          const isFav = node.isFavorite ? " ★" : "";

          return {
            ...node,
            displayContent: displayContent + (isFav && !keyword ? " ★" : ""),
          };
        });
    },
    dtLocateNode(node) {
      // 选中节点
      this.dtSelectNode(node);

      // 展开所有父节点以确保目标节点可见
      this.dtExpandPathToNode(node);

      // 计算画布中心位置
      const containerWidth = this.$refs.dtContainer
        ? this.$refs.dtContainer.clientWidth
        : 800;
      const containerHeight = this.$refs.dtContainer
        ? this.$refs.dtContainer.clientHeight
        : 600;

      // 计算节点中心位置
      const nodeWidth = node.width || 120;
      const nodeHeight = node.height || 40;
      const nodeCenterX = node.x + nodeWidth / 2;
      const nodeCenterY = node.y + nodeHeight / 2;

      // 设置偏移使节点居中
      this.dtOffsetX = containerWidth / 2 - nodeCenterX * this.dtScale;
      this.dtOffsetY = containerHeight / 2 - nodeCenterY * this.dtScale;

      // 关闭搜索弹窗
      this.dtCloseSearch();
    },
    dtExpandPathToNode(node) {
      // 找到从根节点到目标节点的路径
      const path = [];
      let current = node;

      while (current) {
        path.unshift(current.id);
        current = this.dtNodes.find((n) => n.id === current.parentId);
      }

      // 移除路径中所有节点的折叠状态
      path.forEach((id) => {
        const index = this.dtCollapsedNodes.indexOf(id);
        if (index > -1) {
          this.dtCollapsedNodes.splice(index, 1);
        }
      });

      // 更新位置
      this.$nextTick(() => {
        this.dtUpdatePositions();
      });
    },
    // 导入相关方法
    dtOpenImport() {
      this.dtIsImportOpen = true;
    },
    dtCloseImport() {
      this.dtIsImportOpen = false;
    },
    dtTriggerMarkdownImport() {
      this.$refs.dtImportFileInput.click();
    },
    dtTriggerMindMapJSONImport() {
      this.$refs.dtMindMapJSONInput.click();
    },
    dtHandleMarkdownImport(event) {
      const file = event.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = (e) => {
        const content = e.target.result;
        this.dtParseMarkdown(content);
      };
      reader.readAsText(file, "utf-8");
    },
    dtHandleMindMapJSONImport(event) {
      const file = event.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const content = e.target.result;
          const data = JSON.parse(content);

          if (data.type !== "pdj-MindMap") {
            alert("无效的 pdj-MindMap 文件格式");
            return;
          }

          if (
            data.data &&
            Array.isArray(data.data) &&
            data.data.every(
              (item) =>
                item &&
                typeof item === "object" &&
                Array.isArray(item.nodes) &&
                typeof item.name === "string"
            )
          ) {
            if (
              !confirm(
                "导入将替换当前所有思维导图，确定继续吗？建议先使用「导出 JSON」备份。"
              )
            ) {
              return;
            }
            this.dtSaveCurrentMindMap();
            this._dtHydrating = true;
            this.dtMindMaps = data.data;
            this.$nextTick(() => {
              this._dtHydrating = false;
            });
            this.dtCloseImport();
            alert("导入成功！");
          } else {
            alert("文件数据格式不正确");
          }
        } catch (error) {
          alert("文件解析失败，请确保是有效的 JSON 文件");
        }
      };
      reader.readAsText(file, "utf-8");
    },
    dtParseMarkdown(content) {
      const lines = content.split("\n");
      const nodes = [];

      let rootCounter = 0;
      const childCounters = {};
      let parentStack = [];
      let lastNode = null;
      let currentDescription = "";
      let inNoteBlock = false;

      lines.forEach((line) => {
        // 匹配标题
        const titleMatch = line.match(/^(#{1,6})\s+(.*)$/);
        if (titleMatch) {
          // 如果有未保存的注释，保存到上一个节点
          if (currentDescription && lastNode) {
            lastNode.description = this.dtMarkdownTextToHtml(
              currentDescription.trim()
            );
            currentDescription = "";
          }

          const level = titleMatch[1].length;
          const text = titleMatch[2].trim();

          // 调整父节点栈
          while (parentStack.length >= level) {
            parentStack.pop();
          }
          const parentId =
            parentStack.length > 0 ? parentStack[parentStack.length - 1] : null;
          // 与导图其它逻辑保持一致的层级 ID（1、1.1、1.1.1）
          let nodeId;
          if (parentId) {
            childCounters[parentId] = (childCounters[parentId] || 0) + 1;
            nodeId = `${parentId}.${childCounters[parentId]}`;
          } else {
            rootCounter++;
            nodeId = String(rootCounter);
          }

          const node = {
            id: nodeId,
            content: `<p>${this.dtEscapeHtml(text)}</p>`,
            description: "",
            descriptionMastery: {
              level: 1,
              lastTestDate: this.dtLocalDate(),
            },
            level: level,
            parentId: parentId,
            x: 0,
            y: 0,
            isFavorite: false,
            tags: [],
            audios: [],
            masteryLevel: {
              level: 1,
              lastTestDate: this.dtLocalDate(),
            },
          };

          nodes.push(node);
          parentStack.push(nodeId);
          lastNode = node;
          inNoteBlock = false;
          return;
        }

        // 匹配注释块开始（> **注释:**）
        const noteStartMatch = line.match(/^>\s*\*\*注释:\*\*\s*(.+)/);
        if (noteStartMatch) {
          inNoteBlock = true;
          currentDescription = noteStartMatch[1];
          return;
        }

        // 如果在注释块中，继续收集内容
        if (inNoteBlock && line.startsWith(">")) {
          const content = line.replace(/^>\s*/, "");
          if (content && !content.startsWith("**附件:**")) {
            currentDescription += "\n" + content;
          }
        }
      });

      // 保存最后一个节点的注释
      if (currentDescription && lastNode) {
        lastNode.description = this.dtMarkdownTextToHtml(
          currentDescription.trim()
        );
      }
      if (nodes.length === 0) {
        alert("Markdown 文件中没有可导入的标题");
        return;
      }

      // 替换当前思维导图内容（清空旧的，使用新导入的）
      const mindMapName = "导入的思维导图";
      const updatedMindMap = {
        id: String(Date.now()),
        name: mindMapName,
        createdAt: new Date().toISOString(),
        nodes: nodes,
        childCount: { ...childCounters },
        settings: {
          defaultFontSize: 14,
          defaultFontFamily: "Microsoft YaHei",
          maxNodeWidth: 20,
          maxNodeHeight: 15,
          levelGap: 100,
          nodeGap: 60,
          lineStyle: "diverge",
          expandDirection: "horizontal",
          theme: "default",
        },
      };

      // 直接替换当前思维导图
      if (this.dtCurrentMindMapIndex >= 0) {
        this.$set(this.dtMindMaps, this.dtCurrentMindMapIndex, updatedMindMap);
      } else {
        // 如果没有当前思维导图，添加一个新的
        this.dtMindMaps.push(updatedMindMap);
        this.dtCurrentMindMapIndex = this.dtMindMaps.length - 1;
      }

      this.dtOpenMindMap(this.dtCurrentMindMapIndex, true);

      this.$nextTick(() => {
        this.dtUpdatePositions();
      });

      this.dtCloseImport();

      alert("导入成功！");
    },
    // 导出相关方法
    dtOpenExport() {
      this.dtIsExportOpen = true;
    },
    dtCloseExport() {
      this.dtIsExportOpen = false;
    },
    dtExportHTML() {
      const mindMapName = this.dtCurrentMindMapName || "思维导图";
      const nodes = JSON.parse(JSON.stringify(this.dtNodes));
      const collapsedNodes = [...this.dtCollapsedNodes];

      // 生成HTML内容
      const htmlContent = this.dtGenerateHTMLOutline(
        nodes,
        collapsedNodes,
        mindMapName
      );

      // 创建并下载文件
      const blob = new Blob([htmlContent], { type: "text/html;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `${this.dtSafeFilename(mindMapName)}.html`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);

      this.dtCloseExport();
    },
    dtGenerateHTMLOutline(nodes, collapsedNodes, title) {
      // 构建节点树
      const buildTree = (parentId, level) => {
        return nodes
          .filter((n) => n.parentId === parentId)
          .sort((a, b) =>
            a.id.localeCompare(b.id, undefined, { numeric: true })
          )
          .map((node) => {
            const children = buildTree(node.id, level + 1);
            const isCollapsed = collapsedNodes.includes(node.id);
            return {
              node,
              children,
              isCollapsed,
              level,
            };
          });
      };

      const tree = buildTree(null, 1);

      // 生成节点HTML
      const generateNodeHTML = (item) => {
        const hasChildren = item.children.length > 0;
        const nodeId = this.dtEscapeHtml(`node-${item.node.id}`);
        const childrenId = this.dtEscapeHtml(`children-${item.node.id}`);
        const paddingLeft = (item.level - 1) * 30;

        let html = `<div class="outline-item" style="padding-left: ${paddingLeft}px;">`;

        if (hasChildren) {
          html += `<span class="toggle-btn" onclick="toggleNode('${nodeId}', '${childrenId}')">${
            item.isCollapsed ? "+" : "-"
          }</span>`;
        } else {
          html += `<span class="toggle-placeholder"></span>`;
        }

        html += `<span class="node-content">${this.dtSanitizeHtml(item.node.content)}</span>`;

        const hasMeta =
          item.node.description ||
          (item.node.attachments && item.node.attachments.length > 0) ||
          item.node.isFavorite ||
          (item.node.tags && item.node.tags.length > 0);

        if (hasMeta) {
          html += `<div class="meta-row">`;

          if (item.node.isFavorite) {
            html += `<span class="favorite">★</span>`;
          }

          if (item.node.description) {
            html += `<span class="description" title="${this.dtEscapeHtml(item.node.description)}">[注释]</span>`;
          }

          if (item.node.tags && item.node.tags.length > 0) {
            html += `<span class="tags">`;
            item.node.tags.forEach((tag) => {
              html += `<span class="tag">${this.dtEscapeHtml(tag)}</span>`;
            });
            html += `</span>`;
          }

          if (item.node.attachments && item.node.attachments.length > 0) {
            html += `<span class="attachments">`;
            item.node.attachments.forEach((att) => {
              const safeName = this.dtEscapeHtml(att.name);
              const safeData = /^[A-Za-z0-9+/=\s]+$/.test(att.data || "")
                ? att.data
                : "";
              const safeType = /^[\w.+-]+\/[\w.+-]+$/.test(att.type || "")
                ? att.type
                : "application/octet-stream";
              html += `<a class="attachment-link" download="${safeName}" href="data:${safeType};base64,${safeData}">${safeName}</a>`;
            });
            html += `</span>`;
          }

          html += `</div>`;
        }

        html += `</div>`;

        if (hasChildren) {
          html += `<div id="${childrenId}" class="children-container" style="display: ${
            item.isCollapsed ? "none" : "block"
          };">`;
          item.children.forEach((child) => {
            html += generateNodeHTML(child);
          });
          html += `</div>`;
        }

        return html;
      };

      const nodesHTML = tree.map((item) => generateNodeHTML(item)).join("");

      // 使用数组拼接避免解析问题
      const htmlParts = [
        "<!DOCTYPE html>",
        '<html lang="zh-CN">',
        "<head>",
        '  <meta charset="UTF-8">',
        '  <meta name="viewport" content="width=device-width, initial-scale=1.0">',
        "  <title>" + this.dtEscapeHtml(title) + "</title>",
        "  <style>",
        "    body { font-family: 'Microsoft YaHei', sans-serif; padding: 20px; background: #f5f5f5; }",
        "    .outline-container { max-width: 800px; margin: 0 auto; background: #fff; padding: 20px; border-radius: 8px; box-shadow: 0 2px 12px rgba(0,0,0,0.1); }",
        "    h1 { text-align: center; color: #333; margin-bottom: 20px; }",
        "    .note-section { max-width: 800px; margin: 20px auto 0; background: #fff; padding: 20px; border-radius: 8px; box-shadow: 0 2px 12px rgba(0,0,0,0.1); }",
        "    .note-section h2 { color: #333; margin-bottom: 15px; font-size: 18px; border-bottom: 1px solid #eee; padding-bottom: 10px; }",
        "    .note-content { font-size: 14px; line-height: 1.6; color: #333; }",
        "    .note-content p { margin-bottom: 10px; }",
        "    .note-content ul, .note-content ol { margin-left: 20px; margin-bottom: 10px; }",
        "    .outline-item { padding: 10px 0; border-bottom: 1px solid #eee; }",
        "    .outline-item:last-child { border-bottom: none; }",
        "    .item-row { display: flex; align-items: center; flex-wrap: wrap; }",
        "    .toggle-btn { width: 20px; height: 20px; background: #409eff; color: white; border-radius: 4px; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; margin-right: 10px; font-weight: bold; }",
        "    .toggle-btn:hover { background: #66b1ff; }",
        "    .toggle-placeholder { width: 20px; margin-right: 10px; }",
        "    .node-content { flex: 1; min-width: 200px; }",
        "    .meta-row { margin-top: 5px; margin-left: 30px; display: flex; align-items: center; flex-wrap: wrap; gap: 10px; }",
        "    .favorite { color: #000; font-size: 14px; }",
        "    .description { color: #67c23a; font-size: 12px; }",
        "    .tags { display: flex; align-items: center; flex-wrap: wrap; gap: 5px; }",
        "    .tag { display: inline-block; padding: 1px 5px; background-color: #e6f7ff; color: #1890ff; border: 1px solid #91d5ff; border-radius: 3px; font-size: 10px; white-space: nowrap; }",
        "    .attachments { display: flex; align-items: center; flex-wrap: wrap; gap: 10px; }",
        "    .attachment-link { color: #409eff; font-size: 12px; text-decoration: none; }",
        "    .attachment-link:hover { text-decoration: underline; }",
        "    .children-container { margin-left: 20px; }",
        "  </style>",
        "</head>",
        "<body>",
        '  <div class="outline-container">',
        "    <h1>" + this.dtEscapeHtml(title) + "</h1>",
        "    " + nodesHTML,
        "  </div>",
        ...(this.dtNoteNode && this.dtNoteNode.content
          ? [
              '  <div class="note-section">',
              "    <h2>笔记</h2>",
              '    <div class="note-content">' +
                this.dtSanitizeHtml(this.dtNoteNode.content) +
                "</div>",
              "  </div>",
            ]
          : []),
        "  <scr" + "ipt>",
        "    function toggleNode(nodeId, childrenId) {",
        "      var btn = document.querySelector('[onclick=\"toggleNode(' + nodeId + ', ' + childrenId + ')\"]');",
        "      var children = document.getElementById(childrenId);",
        "      if (children.style.display === 'none') {",
        "        children.style.display = 'block';",
        "        btn.textContent = '-';",
        "      } else {",
        "        children.style.display = 'none';",
        "        btn.textContent = '+';",
        "      }",
        "    }",
        "  </scr" + "ipt>",
        "</body>",
        "</html>",
      ];

      return htmlParts.join("\n");
    },
    dtExportPDF() {
      // 打印内容按节点树生成，不依赖画布坐标，无需改动折叠状态
      const printContent = this.dtGeneratePrintContent();
      const printWindow = window.open("", "_blank");
      if (!printWindow) {
        alert("浏览器拦截了打印窗口，请允许弹出窗口后重试");
        return;
      }
      try {
        printWindow.document.write(printContent);
        printWindow.document.close();
        printWindow.print();
      } finally {
        this.dtCloseExport();
      }
    },
    dtGeneratePrintContent() {
      const mindMapName = this.dtCurrentMindMapName || "思维导图";
      const nodes = JSON.parse(JSON.stringify(this.dtNodes));

      // 构建节点树（全展开状态）
      const buildTree = (parentId, level) => {
        return nodes
          .filter((n) => n.parentId === parentId)
          .sort((a, b) =>
            a.id.localeCompare(b.id, undefined, { numeric: true })
          )
          .map((node) => {
            const children = buildTree(node.id, level + 1);
            return { node, children, level };
          });
      };

      const tree = buildTree(null, 1);

      // 生成节点HTML
      const generateNodeHTML = (item) => {
        const paddingLeft = (item.level - 1) * 30;
        let html = `<div class="outline-item" style="padding-left: ${paddingLeft}px;">`;
        html += `<span class="node-content">${this.dtSanitizeHtml(item.node.content)}</span>`;

        if (item.node.description) {
          html += `<span class="description">[注释: ${this.dtEscapeHtml(
            this.dtStripHtml(item.node.description)
          )}]</span>`;
        }

        if (item.node.attachments && item.node.attachments.length > 0) {
          html += `<span class="attachments">[附件: ${item.node.attachments
            .map((att) => this.dtEscapeHtml(att.name))
            .join(", ")}]</span>`;
        }

        html += `</div>`;

        if (item.children.length > 0) {
          item.children.forEach((child) => {
            html += generateNodeHTML(child);
          });
        }

        return html;
      };

      const nodesHTML = tree.map((item) => generateNodeHTML(item)).join("");

      return `<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>${this.dtEscapeHtml(mindMapName)}</title>
  <style>
    body { font-family: 'Microsoft YaHei', sans-serif; padding: 20px; background: #fff; }
    .outline-container { max-width: 800px; margin: 0 auto; }
    h1 { text-align: center; color: #333; margin-bottom: 20px; }
    .outline-item { padding: 10px 0; border-bottom: 1px solid #eee; }
    .outline-item:last-child { border-bottom: none; }
    .node-content { font-weight: 500; }
    .description { color: #67c23a; font-size: 12px; margin-left: 10px; }
    .attachments { color: #409eff; font-size: 12px; margin-left: 10px; }
    @media print { body { padding: 0; } }
  </style>
</head>
<body>
  <div class="outline-container">
    <h1>${this.dtEscapeHtml(mindMapName)}</h1>
    ${nodesHTML}
  </div>
</body>
</html>`;
    },
    dtExportPNG() {
      if (this.dtNodes.length === 0) {
        alert("当前导图没有节点");
        return;
      }
      // 先展开所有节点，并同步重算布局与连线，避免 rAF 异步导致截图错位
      const originalCollapsed = [...this.dtCollapsedNodes];
      try {
        this.dtCollapsedNodes = [];
        this.dtContainerWidth = window.innerWidth;
        this.dtContainerHeight = window.innerHeight;
        this.dtComputePositions();
        this.dtCaptureCanvas();
      } finally {
        this.dtCollapsedNodes = originalCollapsed;
        this.dtComputePositions();
        this.dtCloseExport();
      }
    },
    dtExportMarkdown() {
      const mindMapName = this.dtCurrentMindMapName || "思维导图";
      const nodes = JSON.parse(JSON.stringify(this.dtNodes));

      // 生成 Markdown 内容
      const mdContent = this.dtGenerateMarkdown(nodes, mindMapName);

      // 创建并下载文件
      const blob = new Blob([mdContent], {
        type: "text/markdown;charset=utf-8",
      });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `${this.dtSafeFilename(mindMapName)}.md`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);

      this.dtCloseExport();
    },
    dtExportMindMapJSON() {
      const allData = {
        version: "1.0",
        type: "pdj-MindMap",
        data: JSON.parse(JSON.stringify(this.dtMindMaps)),
        exportedAt: new Date().toISOString(),
      };

      const blob = new Blob([JSON.stringify(allData, null, 2)], {
        type: "application/json;charset=utf-8",
      });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `pdj-MindMap-${this.dtLocalDate()}.json`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);

      this.dtCloseExport();
    },
    dtGenerateMarkdown(nodes, title) {
      // HTML 转 Markdown（简化处理）
      const htmlToMarkdown = (html) => {
        if (!html) return "";
        // 保留加粗、斜体、删除线
        let text = html
          .replace(/<b>(.*?)<\/b>/gi, "**$1**")
          .replace(/<strong>(.*?)<\/strong>/gi, "**$1**")
          .replace(/<i>(.*?)<\/i>/gi, "*$1*")
          .replace(/<em>(.*?)<\/em>/gi, "*$1*")
          .replace(/<u>(.*?)<\/u>/gi, "_$1_")
          .replace(/<del>(.*?)<\/del>/gi, "~~$1~~")
          .replace(/<s>(.*?)<\/s>/gi, "~~$1~~")
          .replace(/<br\s*\/?>/gi, "\n")
          .replace(
            /<img[^>]+src=["']([^"']+)["'][^>]*alt=["']([^"']*)["'][^>]*>/gi,
            "![$2]($1)"
          )
          .replace(/<img[^>]+src=["']([^"']+)["'][^>]*>/gi, "![]($1)")
          // 移除其他 HTML 标签
          .replace(/<[^>]+>/g, "");
        // 解码 HTML 实体
        text = text
          .replace(/&nbsp;/g, " ")
          .replace(/&amp;/g, "&")
          .replace(/&lt;/g, "<")
          .replace(/&gt;/g, ">")
          .replace(/&quot;/g, '"')
          .replace(/&#39;/g, "'");
        return text;
      };

      // 生成节点 Markdown
      const generateNodeMarkdown = (node, level) => {
        const prefix = "#".repeat(level) + " ";
        let md = prefix + htmlToMarkdown(node.content);

        // 添加注释
        if (node.description) {
          md += "\n\n> **注释:** " + node.description;
        }

        // 添加附件信息
        if (node.attachments && node.attachments.length > 0) {
          const attList = node.attachments
            .map((att) => `- ${att.name} (${att.type || "file"})`)
            .join("\n");
          md += "\n\n> **附件:**\n" + attList;
        }

        return md;
      };

      // 找到所有根节点
      const rootNodes = nodes.filter((n) => n.level === 1);
      if (rootNodes.length === 0) {
        return "# " + title + "\n\n_无内容_";
      }

      rootNodes.sort((a, b) =>
        a.id.localeCompare(b.id, undefined, { numeric: true })
      );

      // 构建 Markdown（每个根节点作为一级标题）
      let md = "";

      // 递归生成子节点
      const generateChildren = (parentId, level) => {
        const children = nodes
          .filter((n) => n.parentId === parentId)
          .sort((a, b) =>
            a.id.localeCompare(b.id, undefined, { numeric: true })
          );

        children.forEach((child) => {
          md += "\n" + generateNodeMarkdown(child, level) + "\n";
          generateChildren(child.id, level + 1);
        });
      };

      // 遍历所有根节点
      rootNodes.forEach((rootNode, index) => {
        if (index > 0) {
          md += "\n---\n";
        }
        md += generateNodeMarkdown(rootNode, 1) + "\n";
        generateChildren(rootNode.id, 2);
      });

      return md;
    },
    dtCaptureCanvas() {
      const mindMapName = this.dtCurrentMindMapName || "思维导图";

      // 创建一个临时canvas来绘制
      const canvas = document.createElement("canvas");
      const ctx = canvas.getContext("2d");

      // 计算画布实际尺寸
      const nodes = this.dtNodes;
      let minX = Infinity,
        maxX = -Infinity,
        minY = Infinity,
        maxY = -Infinity;
      nodes.forEach((node) => {
        const w = node.width || 120;
        const h = node.height || 40;
        minX = Math.min(minX, node.x);
        maxX = Math.max(maxX, node.x + w);
        minY = Math.min(minY, node.y);
        maxY = Math.max(maxY, node.y + h);
      });
      if (minX === Infinity) return;

      const padding = 50;
      const width = maxX - minX + padding * 2;
      const height = maxY - minY + padding * 2;

      canvas.width = width;
      canvas.height = height;

      // 绘制白色背景
      ctx.fillStyle = "#fff";
      ctx.fillRect(0, 0, width, height);

      // 绘制标题
      ctx.fillStyle = "#333";
      ctx.font = "bold 24px Microsoft YaHei";
      ctx.textAlign = "center";
      ctx.fillText(mindMapName, width / 2, 30);

      // 绘制连线
      ctx.strokeStyle = "#409eff";
      ctx.lineWidth = 2;
      this.dtLines.forEach((line) => {
        ctx.beginPath();
        ctx.moveTo(line.x1 - minX + padding, line.y1 - minY + padding + 30);
        ctx.lineTo(line.x2 - minX + padding, line.y2 - minY + padding + 30);
        ctx.stroke();
      });

      // 绘制节点
      nodes.forEach((node) => {
        const x = node.x - minX + padding;
        const y = node.y - minY + padding + 30;
        const w = node.width || 120;
        const h = node.height || 40;

        // 绘制节点背景
        ctx.fillStyle = "#fff";
        ctx.strokeStyle = "#409eff";
        ctx.lineWidth = 2;
        ctx.beginPath();
        if (typeof ctx.roundRect === "function") {
          ctx.roundRect(x, y, w, h, 8);
        } else {
          ctx.rect(x, y, w, h);
        }
        ctx.fill();
        ctx.stroke();

        // 绘制节点文本（简化处理，去除HTML标签）
        ctx.fillStyle = "#333";
        ctx.font = "14px Microsoft YaHei";
        ctx.textAlign = "center";
        ctx.textBaseline = "middle";
        const text = this.dtStripHtml(node.content);
        ctx.fillText(text, x + w / 2, y + h / 2, Math.max(1, w - 10));
      });

      // 下载图片
      const url = canvas.toDataURL("image/png");
      const a = document.createElement("a");
      a.href = url;
      a.download = `${this.dtSafeFilename(mindMapName)}.png`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
    },
    dtAddAttachment() {
      if (this.$refs.dtAttachmentFileInput) {
        this.$refs.dtAttachmentFileInput.click();
      }
    },
    dtHandleFileUpload(event) {
      const file = event.target.files[0];
      event.target.value = "";
      if (!file) return;
      if (file.size > 10 * 1024 * 1024) {
        alert("单个附件不能超过 10MB");
        return;
      }
      const targetNode = this.dtCurrentAttachmentNode;
      if (!targetNode) return;

      this.dtSaveSnapshot();

      const reader = new FileReader();
      reader.onload = (e) => {
        const base64Data = String(e.target.result || "").split(",")[1] || "";
        // 弹窗可能在读取期间被关闭或切换节点，此时放弃写入，避免存错节点
        if (this.dtCurrentAttachmentNode !== targetNode) return;
        if (!targetNode.attachments) {
          this.$set(targetNode, "attachments", []);
        }
        targetNode.attachments.push({
          name: file.name,
          data: base64Data,
          type: file.type,
        });
        this.dtSaveCurrentMindMap();
      };
      reader.readAsDataURL(file);
    },
    dtDownloadAttachment(attachment) {
      const blob = this.dtBase64ToBlob(attachment.data, attachment.type);
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = attachment.name;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    },
    dtBase64ToBlob(base64, type) {
      try {
        const byteCharacters = atob(String(base64 || ""));
        const byteNumbers = new Array(byteCharacters.length);
        for (let i = 0; i < byteCharacters.length; i++) {
          byteNumbers[i] = byteCharacters.charCodeAt(i);
        }
        const byteArray = new Uint8Array(byteNumbers);
        return new Blob([byteArray], { type: type || "application/octet-stream" });
      } catch (e) {
        console.error("附件数据解析失败", e);
        return new Blob([], { type: "application/octet-stream" });
      }
    },
    dtDeleteAttachment(index) {
      if (!confirm("确定要删除这个附件吗？")) return;

      this.dtSaveSnapshot();

      this.dtCurrentAttachmentNode.attachments.splice(index, 1);
      this.dtSaveCurrentMindMap();
    },
    dtGetDefaultNodeContent(level) {
      if (level === 1) {
        return "<p>中心主题</p>";
      }
      const displayLevel = level - 1;
      return `<p>${displayLevel}级主题</p>`;
    },
    dtAddChildNode() {
      if (!this.dtSelectedNode) {
        alert("请先选中一个节点");
        return;
      }

      // 如果当前节点的子节点都是收起状态，先展开它们
      const children = this.dtNodes.filter(
        (n) => n.parentId === this.dtSelectedNode.id
      );
      if (children.length > 0) {
        const allCollapsed = children.every((child) =>
          this.dtCollapsedNodes.includes(child.id)
        );
        if (allCollapsed) {
          children.forEach((child) => {
            const index = this.dtCollapsedNodes.indexOf(child.id);
            if (index > -1) {
              this.dtCollapsedNodes.splice(index, 1);
            }
          });
        }
      }

      this.dtSaveSnapshot();

      const parentId = this.dtSelectedNode.id;
      if (!this.dtChildCount[parentId]) {
        this.dtChildCount[parentId] = 0;
      }
      this.dtChildCount[parentId]++;

      const newId = `${parentId}.${this.dtChildCount[parentId]}`;
      const today = this.dtLocalDate();
      const newNode = {
        id: newId,
        content: this.dtGetDefaultNodeContent(this.dtSelectedNode.level + 1),
        description: "",
        descriptionMastery: { level: 1, lastTestDate: today },
        level: this.dtSelectedNode.level + 1,
        parentId: parentId,
        x: 0,
        y: 0,
        isFavorite: false,
        tags: [],
        audios: [],
        masteryLevel: { level: 1, lastTestDate: today },
      };
      // 双侧布局下，根节点的子节点默认添加到右侧
      if (
        this.dtSelectedNode.level === 1 &&
        this.dtSettings.expandDirection === "both"
      ) {
        newNode.side = "right";
      }
      this.dtNodes.push(newNode);
      this.dtChildCount[newId] = 0;
      this.dtAutoResizeNode(newNode);
      this.dtUpdatePositions();
      this.dtSaveCurrentMindMap();
    },
    dtAddSiblingNode() {
      if (!this.dtSelectedNode) {
        alert("请先选中一个节点");
        return;
      }

      this.dtSaveSnapshot();

      if (this.dtSelectedNode.level === 1) {
        // 根节点：添加一个新的根节点
        const rootNodes = this.dtNodes.filter((n) => n.level === 1);
        const maxRootId = rootNodes.reduce((max, node) => {
          const num = parseInt(node.id, 10);
          return !isNaN(num) && num > max ? num : max;
        }, 0);
        const newId = String(maxRootId + 1);
        const today = this.dtLocalDate();

        const newNode = {
          id: newId,
          content: this.dtGetDefaultNodeContent(1),
          description: "",
          descriptionMastery: { level: 1, lastTestDate: today },
          level: 1,
          parentId: null,
          x: 0,
          y: 0,
          isFavorite: false,
          tags: [],
          audios: [],
          masteryLevel: { level: 1, lastTestDate: today },
        };

        this.dtNodes.push(newNode);
        this.dtChildCount[newId] = 0;
        this.dtAutoResizeNode(newNode);
      } else {
        // 子节点：在相同父节点下添加新子节点
        const parentId = this.dtSelectedNode.parentId;
        if (!this.dtChildCount[parentId]) {
          this.dtChildCount[parentId] = 0;
        }
        this.dtChildCount[parentId]++;

        const newId = `${parentId}.${this.dtChildCount[parentId]}`;
        const today = this.dtLocalDate();
        const newNode = {
          id: newId,
          content: this.dtGetDefaultNodeContent(this.dtSelectedNode.level),
          description: "",
          descriptionMastery: { level: 1, lastTestDate: today },
          level: this.dtSelectedNode.level,
          parentId: parentId,
          x: 0,
          y: 0,
          isFavorite: false,
          tags: [],
          audios: [],
          masteryLevel: { level: 1, lastTestDate: today },
        };

        this.dtNodes.push(newNode);
        this.dtChildCount[newId] = 0;
        this.dtAutoResizeNode(newNode);

        // 将新节点移动到当前节点后面
        const siblings = this.dtNodes.filter((n) => n.parentId === parentId);
        siblings.sort((a, b) =>
          a.id.localeCompare(b.id, undefined, { numeric: true })
        );

        const currentIndex = siblings.findIndex(
          (n) => n.id === this.dtSelectedNode.id
        );
        const newNodeIndex = siblings.findIndex((n) => n.id === newId);

        // 如果新节点不在当前节点后面一位，则向前交换到正确位置
        if (newNodeIndex > currentIndex + 1) {
          for (let i = newNodeIndex; i > currentIndex + 1; i--) {
            const nodeA = siblings[i];
            const nodeB = siblings[i - 1];

            const idA = nodeA.id;
            const idB = nodeB.id;
            const childrenA = this.dtNodes.filter((n) => n.parentId === idA);
            const childrenB = this.dtNodes.filter((n) => n.parentId === idB);

            this.$set(nodeA, "id", idB);
            this.$set(nodeB, "id", idA);

            childrenA.forEach((child) => {
              this.$set(child, "parentId", idB);
            });
            childrenB.forEach((child) => {
              this.$set(child, "parentId", idA);
            });
            this.dtSyncNodeIdMap({ [idA]: idB, [idB]: idA });

            // 同步交换数组位置，以便下一轮循环正确
            siblings[i] = nodeB;
            siblings[i - 1] = nodeA;
          }
        }
      }

      this.dtUpdatePositions();
      this.dtSaveCurrentMindMap();
    },
    dtDeleteNode() {
      if (!this.dtSelectedNode) return;
      // 如果选中的是概要节点，删除概要
      if (
        this.dtSelectedNode.id &&
        this.dtSelectedNode.id.startsWith("summary_")
      ) {
        if (!confirm("确定要删除该概要吗？")) return;
        this.dtSaveSnapshot();
        this.dtSummaries = this.dtSummaries.filter(
          (s) => s.id !== this.dtSelectedNode.id
        );
        this.dtSelectedNode = null;
        this.dtUpdateSummaryPositions();
        this.dtUpdateSummaryLines();
        this.dtSaveCurrentMindMap();
        return;
      }
      if (this.dtSelectedNode.level === 1 && this.dtRootNodesCount <= 1) {
        alert("唯一的根节点不能删除");
        return;
      }

      if (!confirm("点击确认将删除当前所选节点及其所有子节点")) {
        return;
      }

      this.dtSaveSnapshot();

      const nodesToDelete = [];
      const collectNodesToDelete = (nodeId) => {
        nodesToDelete.push(nodeId);
        const children = this.dtNodes.filter((n) => n.parentId === nodeId);
        children.forEach((child) => collectNodesToDelete(child.id));
      };
      collectNodesToDelete(this.dtSelectedNode.id);

      const deletedIds = new Set(nodesToDelete);
      this.dtNodes = this.dtNodes.filter((n) => !deletedIds.has(n.id));
      this.dtCollapsedNodes = this.dtCollapsedNodes.filter(
        (id) => !deletedIds.has(id)
      );
      this.dtSummaries = this.dtSummaries.filter(
        (s) => !deletedIds.has(s.startNodeId) && !deletedIds.has(s.endNodeId)
      );
      deletedIds.forEach((id) => {
        this.$delete(this.dtChildCount, id);
      });
      if (this.dtIsQuizMode) this.dtCloseQuiz();
      this.dtSelectedNode = null;
      this.dtUpdatePositions();
      this.dtSaveCurrentMindMap();
    },
    dtToggleFavorite() {
      if (!this.dtSelectedNode) return;

      this.dtSaveSnapshot();

      this.$set(
        this.dtSelectedNode,
        "isFavorite",
        !this.dtSelectedNode.isFavorite
      );
      this.dtSaveCurrentMindMap();
    },
    dtQuizToggleFavorite() {
      if (!this.dtQuizCurrentNode) return;
      const node = this.dtQuizCurrentNode.node;
      if (!node) return;

      this.dtSaveSnapshot();

      this.$set(node, "isFavorite", !node.isFavorite);
      this.dtSaveCurrentMindMap();
    },
    dtCloneNode() {
      if (!this.dtSelectedNode) return;
      if (this.dtSelectedNode.level === 1) {
        alert("中心节点不能克隆");
        return;
      }

      if (
        !confirm(
          "克隆后，将在父级节点下出现与当前节点及其子节点完全一样的节点。如果需要，可以再把新节点移动到需要的位置。"
        )
      ) {
        return;
      }

      this.dtSaveSnapshot();

      const parentId = this.dtSelectedNode.parentId;

      const collectNodes = (nodeId) => {
        const node = this.dtNodes.find((n) => n.id === nodeId);
        if (!node) return [];

        const nodes = [node];
        const children = this.dtNodes.filter((n) => n.parentId === nodeId);
        children.forEach((child) => {
          nodes.push(...collectNodes(child.id));
        });
        return nodes;
      };

      const nodesToClone = collectNodes(this.dtSelectedNode.id);

      const idMap = {};
      const newNodes = [];
      const today = this.dtLocalDate();

      nodesToClone.forEach((node) => {
        const newNode = JSON.parse(JSON.stringify(node));
        newNode.x = 0;
        newNode.y = 0;
        if (newNode.masteryLevel) {
          newNode.masteryLevel.lastTestDate = today;
        }
        if (newNode.descriptionMastery) {
          newNode.descriptionMastery.lastTestDate = today;
        }
        newNodes.push(newNode);
      });

      if (!this.dtChildCount[parentId]) {
        this.dtChildCount[parentId] = 0;
      }
      this.dtChildCount[parentId]++;

      const newRootId = `${parentId}.${this.dtChildCount[parentId]}`;
      const oldRootId = this.dtSelectedNode.id;

      newNodes.forEach((node) => {
        if (node.id === oldRootId) {
          idMap[node.id] = newRootId;
          node.id = newRootId;
          node.parentId = parentId;
        } else {
          const newParentId = idMap[node.parentId] || node.parentId;
          idMap[node.id] = `${newParentId}.${
            (this.dtChildCount[newParentId] || 0) + 1
          }`;
          this.dtChildCount[newParentId] =
            (this.dtChildCount[newParentId] || 0) + 1;
          node.id = idMap[node.id];
          node.parentId = newParentId;
        }

        this.dtChildCount[node.id] = 0;
      });

      this.dtNodes.push(...newNodes);

      this.dtUpdatePositions();
      this.dtSaveCurrentMindMap();
    },
    dtToggleSummary() {
      if (!this.dtSelectedNode) return;
      // 如果选中的是概要节点，编辑概要
      if (
        this.dtSelectedNode.id &&
        this.dtSelectedNode.id.startsWith("summary_")
      ) {
        const summary = this.dtSummaries.find(
          (s) => s.id === this.dtSelectedNode.id
        );
        if (summary) {
          this.dtStartEditSummary(summary);
        }
      } else if (this.dtSelectedNode.level > 1) {
        // 如果选中的是普通节点（且不是根节点），添加概要
        this.dtStartAddSummary();
      }
    },

    dtDeleteSummary() {
      if (
        !this.dtSelectedNode ||
        !this.dtSelectedNode.id ||
        !this.dtSelectedNode.id.startsWith("summary_")
      )
        return;
      if (!confirm("确定要删除这个概要吗？")) return;
      this.dtSaveSnapshot();
      const idx = this.dtSummaries.findIndex(
        (s) => s.id === this.dtSelectedNode.id
      );
      if (idx > -1) {
        this.dtSummaries.splice(idx, 1);
      }
      this.dtSelectedNode = null;
      this.dtUpdateSummaryPositions();
      this.dtUpdateSummaryLines();
      this.dtSaveCurrentMindMap();
    },

    dtStartAddSummary() {
      if (!this.dtSelectedNode || this.dtSelectedNode.level === 1) return;
      this.dtSummaryStartNode = this.dtSelectedNode;
      this.dtSummaryStartNodeId = this.dtSelectedNode.id;
      this.dtSummaryEndNodeId = "";
      this.dtSummaryContent = "";
      this.dtIsSummaryEditorOpen = true;
    },
    dtCloseSummaryEditor() {
      this.dtIsSummaryEditorOpen = false;
      this.dtSummaryStartNode = null;
      this.dtSummaryStartNodeId = "";
      this.dtSummaryEndNodeId = "";
      this.dtSummaryContent = "";
    },
    dtSaveSummary() {
      if (!this.dtSummaryStartNodeId) return;
      const content = this.dtSummaryContent.trim();
      if (!content) {
        alert("请输入概要内容");
        return;
      }
      this.dtSaveSnapshot();

      const startNode = this.dtNodes.find(
        (n) => n.id === this.dtSummaryStartNodeId
      );
      const parentId = startNode ? startNode.parentId : null;

      // 如果是编辑模式，更新现有概要
      const editingSummaryId = this.dtSummaryEditingId;
      if (editingSummaryId) {
        const existing = this.dtSummaries.find(
          (s) => s.id === editingSummaryId
        );
        if (existing) {
          existing.content = content;
          existing.startNodeId = this.dtSummaryStartNodeId;
          existing.endNodeId = this.dtSummaryEndNodeId || null;
          existing.parentId = parentId;
          existing._autoSize = true;
        }
        this.dtSummaryEditingId = null;
      } else {
        const summaryId = `summary_${Date.now()}`;
        const today = this.dtLocalDate();
        const summary = {
          id: summaryId,
          content: content,
          startNodeId: this.dtSummaryStartNodeId,
          endNodeId: this.dtSummaryEndNodeId || null,
          parentId: parentId,
          x: 0,
          y: 0,
          width: 120,
          height: 30,
          masteryLevel: { level: 1, lastTestDate: today },
        };
        this.dtSummaries.push(summary);
      }
      this.dtUpdateSummaryPositions();
      this.dtUpdateSummaryLines();
      if (
        this.dtIsQuizMode &&
        this.dtQuizCurrentNode &&
        this.dtQuizCurrentNode.quizType === "summary" &&
        editingSummaryId &&
        this.dtQuizCurrentNode.node.id === editingSummaryId
      ) {
        const updatedSummary = this.dtSummaries.find(
          (s) => s.id === editingSummaryId
        );
        if (updatedSummary) {
          this.$set(
            this.dtQuizNodes[this.dtQuizCurrentIndex],
            "content",
            updatedSummary.content
          );
          this.$set(
            this.dtQuizNodes[this.dtQuizCurrentIndex],
            "node",
            updatedSummary
          );
          this.dtAllBlankAnswers = this.dtGetAllBlankAnswers();
          if (this.dtQuizCurrentNode.displayType === "choice") {
            const newOptions = this.dtGetChoiceOptions(
              this.dtQuizNodes[this.dtQuizCurrentIndex]
            );
            this.$set(
              this.dtQuizNodes[this.dtQuizCurrentIndex],
              "options",
              newOptions
            );
            if (this.dtQuizUserAnswers[this.dtQuizCurrentNode.quizId]) {
              this.$delete(
                this.dtQuizUserAnswers,
                this.dtQuizCurrentNode.quizId
              );
            }
          }
        }
      }
      this.dtSaveCurrentMindMap();
      this.dtCloseSummaryEditor();
    },
    dtStartEditSummary(summary) {
      if (this.dtIsFullscreen) return;
      const startNode = this.dtNodes.find((n) => n.id === summary.startNodeId);
      if (!startNode) return;
      this.dtSelectedNode = summary;
      this.dtSummaryStartNode = startNode;
      this.dtSummaryStartNodeId = summary.startNodeId;
      this.dtSummaryEndNodeId = summary.endNodeId || "";
      this.dtSummaryContent = summary.content.replace(/<[^>]*>/g, "");
      this.dtIsSummaryEditorOpen = true;
      // 删除旧的概要，保存时会重新创建
      const idx = this.dtSummaries.findIndex((s) => s.id === summary.id);
      if (idx > -1) {
        this.dtSummaryEditingId = summary.id;
      }
    },
    dtUpdateSummaryPositions() {
      const defaultNodeWidth = 120;
      const defaultNodeHeight = 40;

      this.dtSummaries.forEach((summary) => {
        const startNode = this.dtNodes.find(
          (n) => n.id === summary.startNodeId
        );
        if (!startNode) return;

        const endNode = summary.endNodeId
          ? this.dtNodes.find((n) => n.id === summary.endNodeId)
          : startNode;
        if (!endNode) return;

        // 收集范围内所有节点（包括它们的子树）
        const rangeNodes = this.dtGetRangeNodes(
          startNode.id,
          summary.endNodeId
        );

        // 计算所有范围节点及其子节点的边界框
        let minX = Infinity,
          minY = Infinity,
          maxX = -Infinity,
          maxY = -Infinity;
        rangeNodes.forEach((nodeId) => {
          const node = this.dtNodes.find((n) => n.id === nodeId);
          if (!node) return;
          const w = node.width || defaultNodeWidth;
          const h = node.height || defaultNodeHeight;
          minX = Math.min(minX, node.x);
          minY = Math.min(minY, node.y);
          maxX = Math.max(maxX, node.x + w);
          maxY = Math.max(maxY, node.y + h);
        });

        if (minX === Infinity) return;

        // 保存边界框用于虚框绘制
        summary._bounds = { minX, minY, maxX, maxY };

        // 概要节点位置：水平方向在右外侧，垂直方向在下外侧
        const expandDirection = this.dtSettings.expandDirection || "horizontal";
        // 判断起始节点所属侧（双侧布局用）
        const startNodeSide = startNode._side || "right";
        if (expandDirection === "vertical") {
          summary.x = (minX + maxX) / 2 - (summary.width || 80) / 2;
          summary.y = maxY + 20;
        } else if (expandDirection === "both" && startNodeSide === "left") {
          // 双侧布局左侧：概要节点放在左外侧居中
          summary.x = minX - 20 - (summary.width || 80);
          summary.y = (minY + maxY) / 2 - (summary.height || 30) / 2;
        } else {
          // 水平/双侧右侧：概要节点放在右外侧居中
          summary.x = maxX + 20;
          summary.y = (minY + maxY) / 2 - (summary.height || 30) / 2;
        }

        // 仅在未手动调整过时自动计算宽度（与 dtAutoResizeNode 相同逻辑）
        if (summary._autoSize !== false) {
          const emSize = this.dtSettings.defaultFontSize || 16;
          const maxWidth = this.dtSettings.maxNodeWidth * emSize;
          const maxHeight = this.dtSettings.maxNodeHeight * emSize;
          const minWidth = 80;
          const minHeight = 30;
          const paddingX = 24;
          const paddingY = 8;
          const extraHeight = 4;
          const contentHtml = this.ex(summary.content);

          // 测量单行内容宽度
          const tempEl1 = document.createElement("div");
          tempEl1.innerHTML = contentHtml;
          tempEl1.style.visibility = "hidden";
          tempEl1.style.position = "absolute";
          tempEl1.style.display = "inline-block";
          tempEl1.style.fontSize = this.dtSettings.defaultFontSize + "px";
          tempEl1.style.fontFamily = this.dtSettings.defaultFontFamily;
          tempEl1.style.whiteSpace = "nowrap";
          tempEl1.style.wordBreak = "break-word";
          tempEl1.style.lineHeight = "1.5";
          tempEl1.style.maxWidth = "none";
          document.body.appendChild(tempEl1);
          const singleLineWidth = tempEl1.offsetWidth;
          const singleLineHeight = tempEl1.offsetHeight;
          document.body.removeChild(tempEl1);

          const neededWidth = singleLineWidth + paddingX;

          if (neededWidth <= maxWidth) {
            summary.width = Math.max(minWidth, neededWidth);
            summary.height = Math.max(
              minHeight,
              singleLineHeight + paddingY + extraHeight
            );
          } else {
            summary.width = maxWidth;
            const contentWidth = maxWidth - paddingX;
            const tempEl2 = document.createElement("div");
            tempEl2.innerHTML = contentHtml;
            tempEl2.style.visibility = "hidden";
            tempEl2.style.position = "absolute";
            tempEl2.style.display = "inline-block";
            tempEl2.style.fontSize = this.dtSettings.defaultFontSize + "px";
            tempEl2.style.fontFamily = this.dtSettings.defaultFontFamily;
            tempEl2.style.whiteSpace = "pre-wrap";
            tempEl2.style.wordBreak = "break-word";
            tempEl2.style.lineHeight = "1.5";
            tempEl2.style.width = contentWidth + "px";
            tempEl2.style.maxWidth = contentWidth + "px";
            document.body.appendChild(tempEl2);
            const contentHeight = tempEl2.offsetHeight;
            document.body.removeChild(tempEl2);
            summary.height = Math.min(
              Math.max(minHeight, contentHeight + paddingY + extraHeight),
              maxHeight
            );
          }
        }
      });
    },
    dtGetRangeNodes(startNodeId, endNodeId) {
      // 获取从 startNode 到 endNode 之间的所有同级节点，以及它们的所有后代
      const startNode = this.dtNodes.find((n) => n.id === startNodeId);
      if (!startNode) return [];

      const parentId = startNode.parentId;
      const expandDirection = this.dtSettings.expandDirection || "horizontal";
      const siblings = this.dtNodes
        .filter((n) => n.parentId === parentId)
        .sort((a, b) =>
          expandDirection === "vertical" ? a.x - b.x : a.y - b.y
        );

      const startIdx = siblings.findIndex((n) => n.id === startNodeId);
      const endIdx = endNodeId
        ? siblings.findIndex((n) => n.id === endNodeId)
        : startIdx;

      if (startIdx < 0) return [];
      const effectiveEnd = endIdx >= startIdx ? endIdx : startIdx;

      const rangeSiblings = siblings.slice(startIdx, effectiveEnd + 1);

      // 收集每个兄弟节点及其所有可见后代
      const allNodes = new Set();
      const collectDescendants = (nodeId) => {
        allNodes.add(nodeId);
        this.dtNodes
          .filter((n) => n.parentId === nodeId && !this.dtIsNodeHidden(n))
          .forEach((child) => collectDescendants(child.id));
      };
      rangeSiblings.forEach((s) => collectDescendants(s.id));

      return Array.from(allNodes);
    },
    dtUpdateSummaryLines() {
      this.dtSummaryLines = [];
      const bracketGap = 6;

      this.dtSummaries.forEach((summary) => {
        if (!summary._bounds) return;
        // 跳过应该隐藏的概要（起始/结束节点被隐藏）
        const startNode = this.dtNodes.find(
          (n) => n.id === summary.startNodeId
        );
        if (!startNode || this.dtIsNodeHidden(startNode)) return;
        const endNodeId = summary.endNodeId || summary.startNodeId;
        const endNode = this.dtNodes.find((n) => n.id === endNodeId);
        if (!endNode || this.dtIsNodeHidden(endNode)) return;
        const { minX, minY, maxX, maxY } = summary._bounds;
        const padding = 4; // 虚框内边距

        // 绘制虚框（覆盖范围内所有节点及子节点）
        this.dtSummaryLines.push({
          id: `summary-${summary.id}-rect`,
          type: "rect",
          x: minX - padding,
          y: minY - padding,
          w: maxX - minX + padding * 2,
          h: maxY - minY + padding * 2,
          color: "#e6a23c",
        });

        // 连线方向：水平从虚框右侧出，垂直从虚框下侧出，双侧左侧从虚框左边出
        const expandDirection = this.dtSettings.expandDirection || "horizontal";
        // 判断概要起始节点的侧（双侧布局用）
        const summaryStartNode = this.dtNodes.find(
          (n) => n.id === summary.startNodeId
        );
        const summarySide = summaryStartNode
          ? summaryStartNode._side || "right"
          : "right";
        let d;
        if (expandDirection === "vertical") {
          // 从虚框下边中心连接到概要节点上边中心
          const rectBottomY = maxY + padding;
          const rectCenterX = (minX + maxX) / 2;
          const summaryTopY = summary.y;
          const summaryCenterX = summary.x + (summary.width || 80) / 2;

          const midY = rectBottomY + bracketGap;
          d =
            `M ${rectCenterX} ${rectBottomY} ` +
            `L ${rectCenterX} ${midY} ` +
            `L ${summaryCenterX} ${midY} ` +
            `L ${summaryCenterX} ${summaryTopY}`;
        } else if (expandDirection === "both" && summarySide === "left") {
          // 双侧布局左侧：从虚框左边中心连接到概要节点右边中心
          const rectLeftX = minX - padding;
          const rectCenterY = (minY + maxY) / 2;
          const summaryRightX = summary.x + (summary.width || 80);
          const summaryCenterY = summary.y + (summary.height || 30) / 2;

          const midX = rectLeftX - bracketGap;
          d =
            `M ${rectLeftX} ${rectCenterY} ` +
            `L ${midX} ${rectCenterY} ` +
            `L ${midX} ${summaryCenterY} ` +
            `L ${summaryRightX} ${summaryCenterY}`;
        } else {
          // 从虚框右边中心连接到概要节点左边中心
          const rectRightX = maxX + padding;
          const rectCenterY = (minY + maxY) / 2;
          const summaryLeftX = summary.x;
          const summaryCenterY = summary.y + (summary.height || 30) / 2;

          // 括号路径：从虚框右侧中间 → 向右到拐点 → 到概要节点
          const midX = rectRightX + bracketGap;
          d =
            `M ${rectRightX} ${rectCenterY} ` +
            `L ${midX} ${rectCenterY} ` +
            `L ${midX} ${summaryCenterY} ` +
            `L ${summaryLeftX} ${summaryCenterY}`;
        }

        this.dtSummaryLines.push({
          id: `summary-${summary.id}-line`,
          d: d,
          color: "#e6a23c",
        });
      });
    },
    defaultAction1(node, e) {
      if (this.dtSelectedNode && this.dtSelectedNode.id === node.id) {
        const target = e.currentTarget;
        const isAtTop = target.scrollTop === 0;
        const isAtBottom =
          target.scrollTop + target.clientHeight >= target.scrollHeight;
        const scrollingDown = e.deltaY > 0;
        const scrollingUp = e.deltaY < 0;
        if ((isAtTop && scrollingUp) || (isAtBottom && scrollingDown)) {
          e.preventDefault();
        }
        e.stopPropagation();
      }
    },
    defaultAction(node, e) {
      if (this.dtSelectedNode && this.dtSelectedNode.id === node.id) {
        e.stopPropagation();
      }
    },
    dtUpdateChildrenParentId(oldParentId, newParentId) {
      this.dtNodes.forEach((node) => {
        if (node.parentId === oldParentId) {
          this.$set(node, "parentId", newParentId);
        }
      });
    },
    dtSelectNode(node, e, x) {
      // 清除标签/收藏高亮
      this.dtSelectedTag = "";
      this.dtClearTagHighlight();
      this.dtAudioTargetKind = "node";
      if (x == 1) {
        if (this.dtSelectedNode == node) {
          this.handleCardImageClick(e);
        } else {
          this.dtSelectedNode = node;
          // 消耗图片点击计数，但不打开浏览框
          if (e) this.handleCardImageClick(e, false);
        }
      } else {
        this.dtSelectedNode = node;
        if (e) this.handleCardImageClick(e);
      }
    },
    dtIsNodeHidden(node) {
      if (node.level === 1) return false;

      if (this.dtCollapsedNodes.includes(node.id)) return true;

      const checkAncestors = (parentId) => {
        if (!parentId) return false;
        if (this.dtCollapsedNodes.includes(parentId)) return true;
        const parent = this.dtNodes.find((n) => n.id === parentId);
        if (!parent) return false;
        return checkAncestors(parent.parentId);
      };

      return checkAncestors(node.parentId);
    },
    dtHasChildren(node) {
      return this.dtNodes.some((n) => n.parentId === node.id);
    },
    dtHasCollapsedChildren(node) {
      return this.dtNodes.some(
        (n) => n.parentId === node.id && this.dtCollapsedNodes.includes(n.id)
      );
    },
    dtGetChildCount(node) {
      return this.dtNodes.filter((n) => n.parentId === node.id).length;
    },
    dtHandleChildCountIconClick(node) {
      if (this.dtHasCollapsedChildren(node)) {
        this.dtSelectedNode = node;
        this.dtExpandAllChildren();
      } else {
        this.dtSelectedNode = node;
        this.dtCollapseAllChildren();
      }
    },
    dtExpandAllChildren() {
      if (!this.dtSelectedNode) return;

      this.dtSaveSnapshot();

      // 记录当前节点的屏幕坐标，展开后保持该位置不变
      const anchorNode = this.dtSelectedNode;
      anchorNode._anchorScreenX = anchorNode.x * this.dtScale + this.dtOffsetX;
      anchorNode._anchorScreenY = anchorNode.y * this.dtScale + this.dtOffsetY;

      const children = this.dtNodes.filter(
        (n) => n.parentId === this.dtSelectedNode.id
      );
      children.forEach((child) => {
        this.dtCollapsedNodes = this.dtCollapsedNodes.filter(
          (id) => id !== child.id
        );
      });
      this.dtUpdatePositions(anchorNode.id);
      this.dtSaveCurrentMindMap();
    },
    dtCollapseAllChildren() {
      if (!this.dtSelectedNode) return;

      this.dtSaveSnapshot();

      // 记录当前节点的屏幕坐标，收起后保持该位置不变
      const anchorNode = this.dtSelectedNode;
      anchorNode._anchorScreenX = anchorNode.x * this.dtScale + this.dtOffsetX;
      anchorNode._anchorScreenY = anchorNode.y * this.dtScale + this.dtOffsetY;

      const collapseNode = (nodeId) => {
        if (!this.dtCollapsedNodes.includes(nodeId)) {
          this.dtCollapsedNodes.push(nodeId);
        }
        const children = this.dtNodes.filter((n) => n.parentId === nodeId);
        children.forEach((child) => collapseNode(child.id));
      };
      const children = this.dtNodes.filter(
        (n) => n.parentId === this.dtSelectedNode.id
      );
      children.forEach((child) => collapseNode(child.id));
      this.dtUpdatePositions(anchorNode.id);
      this.dtSaveCurrentMindMap();
    },
    dtExpandAll() {
      this.dtSaveSnapshot();

      this.dtCollapsedNodes = [];
      this.dtUpdatePositions();
      this.dtSaveCurrentMindMap();
    },
    dtCollapseAll() {
      this.dtSaveSnapshot();

      const collapseNode = (nodeId) => {
        if (!this.dtCollapsedNodes.includes(nodeId)) {
          this.dtCollapsedNodes.push(nodeId);
        }
        const children = this.dtNodes.filter((n) => n.parentId === nodeId);
        children.forEach((child) => collapseNode(child.id));
      };

      this.dtNodes.forEach((node) => {
        if (node.level > 1) {
          collapseNode(node.id);
        }
      });

      this.dtUpdatePositions();
      this.dtSaveCurrentMindMap();
    },
    dtAddNote() {
      this.dtSaveSnapshot();
      const today = this.dtLocalDate();
      this.dtNoteNode = {
        id: "__note__",
        content: "<p>双击可编辑笔记内容</p>",
        width: 200,
        height: 300,
        audios: [],
        masteryLevel: { level: 1, lastTestDate: today },
      };
      this.dtNoteCollapsed = false;
      this.dtSaveCurrentMindMap();
    },
    dtDeleteNote() {
      if (!confirm("确定要删除笔记吗？此操作不可恢复！")) return;
      this.dtSaveSnapshot();
      this.dtNoteNode = null;
      this.dtNoteCollapsed = false;
      this.dtAudioTargetKind = "node";
      this.dtSaveCurrentMindMap();
    },
    dtToggleNoteCollapse() {
      this.dtNoteCollapsed = !this.dtNoteCollapsed;
      this.dtSaveCurrentMindMap();
    },
    dtSelectNoteForAudio() {
      this.dtAudioTargetKind = "note";
    },
    dtStartEditNote() {
      if (this.dtIsFullscreen) return;
      if (!this.dtNoteNode) return;
      this.dtEditingNode = this.dtNoteNode;
      this.dtEditingContent = this.dtNoteNode.content;
      this.openQuestionEditor(this.dtEditingContent, 33);
    },
    dtStartNoteResize(e) {
      if (this.dtIsFullscreen) return;
      if (e.type === "touchstart") {
        e.preventDefault();
      }

      this.dtIsResizing = true;
      this.dtResizeNode = this.dtNoteNode;
      this._dtNoteResizeSnapshotTaken = false;

      const clientX =
        e.type === "touchstart" ? e.touches[0].clientX : e.clientX;
      const clientY =
        e.type === "touchstart" ? e.touches[0].clientY : e.clientY;

      this.dtResizeStartX = clientX;
      this.dtResizeStartY = clientY;
      this.dtResizeStartWidth = this.dtNoteNode.width || 200;
      this.dtResizeStartHeight = this.dtNoteNode.height || 300;

      document.addEventListener("mousemove", this.dtOnNoteResize);
      document.addEventListener("mouseup", this.dtEndNoteResize);
      document.addEventListener("touchmove", this.dtOnNoteResize, {
        passive: false,
      });
      document.addEventListener("touchend", this.dtEndNoteResize);
    },
    dtOnNoteResize(e) {
      if (!this.dtIsResizing || !this.dtNoteNode) return;

      if (e.type === "touchmove") {
        e.preventDefault();
      }

      const clientX = e.type === "touchmove" ? e.touches[0].clientX : e.clientX;
      const clientY = e.type === "touchmove" ? e.touches[0].clientY : e.clientY;

      const deltaX = clientX - this.dtResizeStartX;
      const deltaY = clientY - this.dtResizeStartY;

      // 宽度变化（左侧不动），高度变化（垂直居中由CSS translateY(-50%)保证）
      const newWidth = Math.max(120, this.dtResizeStartWidth + deltaX);
      const newHeight = Math.max(80, this.dtResizeStartHeight + deltaY);
      if (!this._dtNoteResizeSnapshotTaken) {
        this.dtSaveSnapshot();
        this._dtNoteResizeSnapshotTaken = true;
      }

      this.dtNoteNode.width = newWidth;
      this.dtNoteNode.height = newHeight;
    },
    dtEndNoteResize() {
      this.dtIsResizing = false;
      this.dtResizeNode = null;

      document.removeEventListener("mousemove", this.dtOnNoteResize);
      document.removeEventListener("mouseup", this.dtEndNoteResize);
      document.removeEventListener("touchmove", this.dtOnNoteResize);
      document.removeEventListener("touchend", this.dtEndNoteResize);
      this.dtSaveCurrentMindMap();
    },
    dtStartSummaryResize(e, summary) {
      if (this.dtIsFullscreen) return;
      if (e.type === "touchstart") {
        e.preventDefault();
      }

      this.dtIsResizing = true;
      this.dtResizeNode = summary;
      this._dtSummaryResizeSnapshotTaken = false;

      const clientX =
        e.type === "touchstart" ? e.touches[0].clientX : e.clientX;
      const clientY =
        e.type === "touchstart" ? e.touches[0].clientY : e.clientY;

      this.dtResizeStartX = clientX;
      this.dtResizeStartY = clientY;
      this.dtResizeStartWidth = summary.width || 120;
      this.dtResizeStartHeight = summary.height || 30;

      document.addEventListener("mousemove", this.dtOnSummaryResize);
      document.addEventListener("mouseup", this.dtEndSummaryResize);
      document.addEventListener("touchmove", this.dtOnSummaryResize, {
        passive: false,
      });
      document.addEventListener("touchend", this.dtEndSummaryResize);
    },
    dtOnSummaryResize(e) {
      if (!this.dtIsResizing || !this.dtResizeNode) return;

      if (e.type === "touchmove") {
        e.preventDefault();
      }

      const clientX = e.type === "touchmove" ? e.touches[0].clientX : e.clientX;
      const clientY = e.type === "touchmove" ? e.touches[0].clientY : e.clientY;

      const deltaX = clientX - this.dtResizeStartX;
      const deltaY = clientY - this.dtResizeStartY;

      const newWidth = Math.max(80, this.dtResizeStartWidth + deltaX);
      const newHeight = Math.max(30, this.dtResizeStartHeight + deltaY);

      if (!this._dtSummaryResizeSnapshotTaken) {
        this.dtSaveSnapshot();
        this._dtSummaryResizeSnapshotTaken = true;
      }
      this.dtResizeNode.width = newWidth;
      this.dtResizeNode.height = newHeight;
      this.dtResizeNode._autoSize = false;

      this.dtUpdateSummaryLines();
    },
    dtEndSummaryResize() {
      this.dtIsResizing = false;
      this.dtResizeNode = null;

      document.removeEventListener("mousemove", this.dtOnSummaryResize);
      document.removeEventListener("mouseup", this.dtEndSummaryResize);
      document.removeEventListener("touchmove", this.dtOnSummaryResize);
      document.removeEventListener("touchend", this.dtEndSummaryResize);

      this.dtUpdatePositions();
      this.dtSaveCurrentMindMap();
    },
    dtCaptureState() {
      return {
        nodes: JSON.parse(JSON.stringify(this.dtNodes)),
        collapsedNodes: [...this.dtCollapsedNodes],
        childCount: JSON.parse(JSON.stringify(this.dtChildCount)),
        summaries: JSON.parse(JSON.stringify(this.dtSummaries)),
        noteNode: this.dtNoteNode
          ? JSON.parse(JSON.stringify(this.dtNoteNode))
          : null,
        settings: { ...this.dtSettings },
      };
    },
    dtPushSnapshot(snapshot) {
      this.dtUndoStack.push(snapshot || this.dtCaptureState());
      this.dtRedoStack = [];
      if (this.dtUndoStack.length > 50) {
        this.dtUndoStack.shift();
      }
    },
    dtSaveSnapshot() {
      this.dtPushSnapshot();
    },
    dtApplySnapshot(snapshot) {
      this.dtNodes = snapshot.nodes;
      this.dtCollapsedNodes = snapshot.collapsedNodes;
      this.dtChildCount = snapshot.childCount;
      this.dtSummaries = snapshot.summaries || [];
      if (Object.prototype.hasOwnProperty.call(snapshot, "noteNode")) {
        this.dtNoteNode = snapshot.noteNode;
      }
      if (snapshot.settings) {
        this.dtSettings = { ...snapshot.settings };
      }
      if (this.dtIsQuizMode) this.dtCloseQuiz();
      if (
        this.dtSelectedNode &&
        this.dtSelectedNode.id !== "__note__" &&
        !this.dtNodes.some((n) => n.id === this.dtSelectedNode.id) &&
        !this.dtSummaries.some((s) => s.id === this.dtSelectedNode.id)
      ) {
        this.dtSelectedNode = null;
      }
      this.dtUpdatePositions();
      this.dtSaveCurrentMindMap();
    },
    dtUndo() {
      if (this.dtUndoStack.length === 0) return;
      this.dtRedoStack.push(this.dtCaptureState());
      this.dtApplySnapshot(this.dtUndoStack.pop());
    },
    dtRedo() {
      if (this.dtRedoStack.length === 0) return;
      this.dtUndoStack.push(this.dtCaptureState());
      this.dtApplySnapshot(this.dtRedoStack.pop());
    },
    dtZoomIn(step = 0.01) {
      if (this.dtScale < this.dtMaxScale) {
        const newScale = Math.min(this.dtScale + step, this.dtMaxScale);

        // 获取缩放锚点：优先使用选中节点，否则使用中心节点
        let anchorNode = this.dtSelectedNode;
        if (!anchorNode) {
          anchorNode = this.dtNodes.find((n) => n.level === 1);
        }

        if (anchorNode) {
          const nodeWidth = anchorNode.width || 120;
          const nodeHeight = anchorNode.height || 40;
          // 节点中心点在画布上的坐标
          const nodeCenterX = anchorNode.x + nodeWidth / 2;
          const nodeCenterY = anchorNode.y + nodeHeight / 2;

          // 节点中心点在屏幕上的坐标
          const screenAnchorX = nodeCenterX * this.dtScale + this.dtOffsetX;
          const screenAnchorY = nodeCenterY * this.dtScale + this.dtOffsetY;

          // 以节点中心为基准点调整偏移
          this.dtOffsetX = screenAnchorX - nodeCenterX * newScale;
          this.dtOffsetY = screenAnchorY - nodeCenterY * newScale;
        }

        this.dtScale = newScale;
      }
    },
    dtZoomOut(step = 0.01) {
      if (this.dtScale > this.dtMinScale) {
        const newScale = Math.max(this.dtScale - step, this.dtMinScale);

        // 获取缩放锚点：优先使用选中节点，否则使用中心节点
        let anchorNode = this.dtSelectedNode;
        if (!anchorNode) {
          anchorNode = this.dtNodes.find((n) => n.level === 1);
        }

        if (anchorNode) {
          const nodeWidth = anchorNode.width || 120;
          const nodeHeight = anchorNode.height || 40;
          // 节点中心点在画布上的坐标
          const nodeCenterX = anchorNode.x + nodeWidth / 2;
          const nodeCenterY = anchorNode.y + nodeHeight / 2;

          // 节点中心点在屏幕上的坐标
          const screenAnchorX = nodeCenterX * this.dtScale + this.dtOffsetX;
          const screenAnchorY = nodeCenterY * this.dtScale + this.dtOffsetY;

          // 以节点中心为基准点调整偏移
          this.dtOffsetX = screenAnchorX - nodeCenterX * newScale;
          this.dtOffsetY = screenAnchorY - nodeCenterY * newScale;
        }

        this.dtScale = newScale;
      }
    },
    dtOnWheel(e) {
      e.preventDefault();
      if (e.deltaY < 0) {
        this.dtZoomIn(0.08);
      } else {
        this.dtZoomOut(0.08);
      }
    },

    // 双指缩放处理方法
    dtHandleTouchStart(e) {
      // 只在思维导图编辑页面处理
      if (this.dtCurrentPage !== "mindmap") return;

      // 双指触摸时处理缩放
      if (e.touches.length === 2) {
        e.preventDefault();
        this.dtIsPinch = true;
        // 确保双指时不进入单指拖拽
        this.dtIsDragging = false;

        const touch1 = e.touches[0];
        const touch2 = e.touches[1];

        // 记录双指中心点作为缩放锚点
        this.dtLastPinchCenter = {
          x: (touch1.clientX + touch2.clientX) / 2,
          y: (touch1.clientY + touch2.clientY) / 2,
        };

        const dx = touch1.clientX - touch2.clientX;
        const dy = touch1.clientY - touch2.clientY;
        this.dtTouchStartDistance = Math.sqrt(dx * dx + dy * dy);
        this.dtTouchStartScale = this.dtScale;
        return;
      }

      // 检查点击的目标元素，如果是节点或交互控件则不处理画布拖拽
      const excluded = e.target.closest
        ? e.target.closest(
            ".dt-node-content, .dt-node, .dt-btn, .dt-resize-handle, .dt-drag-handle, .dt-name-input, .dt-description-icon, .dt-attachment-icon, .dt-child-count-icon, .dt-node-audios, .dt-node-tags"
          )
        : null;
      if (excluded) return;

      // 单指触摸时启动拖拽
      this.dtIsDragging = true;
      this.dtDragStartX = e.touches[0].clientX - this.dtOffsetX;
      this.dtDragStartY = e.touches[0].clientY - this.dtOffsetY;
    },
    dtHandleTouchMove(e) {
      // 只在思维导图编辑页面处理
      if (this.dtCurrentPage !== "mindmap") return;

      // 双指触摸时处理缩放（优先级最高，即使手指在节点上也要能缩放）
      if (e.touches.length === 2) {
        e.preventDefault();

        // 双指时强制禁用单指拖拽
        this.dtIsDragging = false;

        const touch1 = e.touches[0];
        const touch2 = e.touches[1];
        const dx = touch1.clientX - touch2.clientX;
        const dy = touch1.clientY - touch2.clientY;
        const distance = Math.sqrt(dx * dx + dy * dy);

        if (this.dtTouchStartDistance > 0 && this.dtLastPinchCenter) {
          const scaleChange = distance / this.dtTouchStartDistance;
          const newScale = Math.max(
            this.dtMinScale,
            Math.min(this.dtMaxScale, this.dtTouchStartScale * scaleChange)
          );

          // 使用双指中心点作为缩放锚点，保持缩放中心不变

          // 以初始双指中心为基准调整偏移，使该点在缩放前后位于屏幕同一位置
          this.dtOffsetX =
            this.dtLastPinchCenter.x -
            (this.dtLastPinchCenter.x - this.dtOffsetX) *
              (newScale / this.dtScale);
          this.dtOffsetY =
            this.dtLastPinchCenter.y -
            (this.dtLastPinchCenter.y - this.dtOffsetY) *
              (newScale / this.dtScale);

          this.dtScale = newScale;
        }
        return;
      }

      // 单指触摸时处理拖拽（只有明确在拖拽时才执行）
      if (e.touches.length === 1 && this.dtIsDragging && !this.dtIsPinch) {
        e.preventDefault();
        this.dtOffsetX = e.touches[0].clientX - this.dtDragStartX;
        this.dtOffsetY = e.touches[0].clientY - this.dtDragStartY;
      }
    },

    dtHandleTouchEnd(e) {
      // 只在思维导图编辑页面处理
      if (this.dtCurrentPage !== "mindmap") return;

      // 只有所有手指全部抬起才结束缩放/拖拽
      if (e.touches.length === 0) {
        this.dtIsPinch = false;
        this.dtIsDragging = false;
        this.dtTouchStartDistance = 0;
        this.dtLastPinchCenter = null;
      }
    },
    dtGetArrowPoints(x1, y1, x2, y2) {
      const angle = Math.atan2(y2 - y1, x2 - x1);
      const arrowLength = 12;

      const px1 = x2 - arrowLength * Math.cos(angle - Math.PI / 6);
      const py1 = y2 - arrowLength * Math.sin(angle - Math.PI / 6);
      const px2 = x2 - arrowLength * Math.cos(angle + Math.PI / 6);
      const py2 = y2 - arrowLength * Math.sin(angle + Math.PI / 6);

      return `${x2},${y2} ${px1},${py1} ${px2},${py2}`;
    },
    // 画布键盘事件处理
    dtOnCanvasKeydown(e) {
      // 确保焦点不在富文本编辑器中
      if (e.target.contentEditable === "true") return;
      if (e.target.tagName === "INPUT" || e.target.tagName === "TEXTAREA")
        return;

      if (
        (e.key === "Delete" || e.key === "Backspace") &&
        this.dtSelectedNode
      ) {
        e.preventDefault();
        this.dtDeleteNode();
      }
    },
    // 鼠标双击画布空白区域处理
    dtHandleCanvasDoubleClick(e) {
      const target = e.target;
      if (
        target.classList.contains("dt-mind-map-container") ||
        target.classList.contains("dt-canvas") ||
        target.tagName === "svg" ||
        target.tagName === "line" ||
        target.tagName === "path"
      ) {
        this.dtResetView();
      }
    },
    // 缩放所有展开的节点使其完整显示在屏幕中
    dtResetView() {
      if (this.dtNodes.length === 0) return;

      this.dtUpdateContainerSize();

      const visibleNodes = this.dtNodes.filter((node) => {
        let current = node;
        while (current) {
          if (this.dtCollapsedNodes.includes(current.id)) {
            return false;
          }
          current = this.dtNodes.find((n) => n.id === current.parentId);
        }
        return true;
      });

      if (visibleNodes.length === 0) return;

      let minX = Infinity,
        maxX = -Infinity,
        minY = Infinity,
        maxY = -Infinity;

      visibleNodes.forEach((node) => {
        const w = node.width || 120;
        const h = node.height || 40;
        minX = Math.min(minX, node.x);
        maxX = Math.max(maxX, node.x + w);
        minY = Math.min(minY, node.y);
        maxY = Math.max(maxY, node.y + h);
      });

      const nodesWidth = maxX - minX;
      const nodesHeight = maxY - minY;

      const containerWidth = this.dtContainerWidth;
      const containerHeight = this.dtContainerHeight;

      const safeAreaInsetTop =
        parseInt(
          window
            .getComputedStyle(document.body)
            .getPropertyValue("--safe-area-inset-top")
        ) || 0;
      const safeAreaInsetBottom =
        parseInt(
          window
            .getComputedStyle(document.body)
            .getPropertyValue("--safe-area-inset-bottom")
        ) || 0;
      const adjustedContainerHeight =
        containerHeight - safeAreaInsetTop - safeAreaInsetBottom;
      // 计算缩放比例，四边留 8% 的空白
      const padding = 0.08;
      let scaleX = (containerWidth * (1 - 2 * padding)) / nodesWidth;
      let scaleY = (adjustedContainerHeight * (1 - 2 * padding)) / nodesHeight;

      if (isNaN(scaleX) || scaleX <= 0) scaleX = 1;
      if (isNaN(scaleY) || scaleY <= 0) scaleY = 1;

      const newScale = Math.min(scaleX, scaleY, 1);

      const nodesCenterX = (minX + maxX) / 2;
      const nodesCenterY = (minY + maxY) / 2;

      this.dtScale = newScale;
      this.dtOffsetX = containerWidth / 2 - nodesCenterX * newScale;
      const emSize = this.dtSettings.defaultFontSize || 14;
      this.dtOffsetY =
        adjustedContainerHeight / 2 -
        nodesCenterY * newScale +
        safeAreaInsetTop +
        2.6 * emSize;
      this.$nextTick(() => {
        this.dtUpdatePositions();
        setTimeout(() => {
          this.dtScrollContainerToCenter();
        }, 0);
      });
    },

    dtScrollContainerToCenter() {
      // 1. body垂直滚动条居中
      const scrollTop = (document.body.scrollHeight - window.innerHeight) / 2;
      document.body.scrollTop = scrollTop;
      window.scrollTo({ top: scrollTop, left: 0, behavior: "instant" });

      // 2. .dt-mind-map-container水平滚动条移到最左边
      const container = document.querySelector(".dt-mind-map-container");
      if (container) {
        container.scrollLeft = 0;
        if (typeof container.scrollTo === "function") {
          container.scrollTo({
            top: container.scrollTop,
            left: 0,
            behavior: "instant",
          });
        }
      }

      // 递归调用确保生效（针对iOS Safari的特殊处理）
      requestAnimationFrame(() => {
        // 确保body垂直滚动条居中
        if (Math.abs(document.body.scrollTop - scrollTop) > 1) {
          document.body.scrollTop = scrollTop;
          window.scrollTo(0, scrollTop);
        }
        // 确保.container水平滚动条在最左边
        if (container && container.scrollLeft !== 0) {
          container.scrollLeft = 0;
        }
      });
    },
    dtUpdatePositions(anchorNodeId) {
      if (this.dtUpdatePositionsPending) {
        if (anchorNodeId) this.dtPendingAnchorNodeId = anchorNodeId;
        return;
      }
      this.dtUpdatePositionsPending = true;
      const anchor =
        anchorNodeId || this.dtPendingAnchorNodeId || null;
      this.dtPendingAnchorNodeId = null;
      requestAnimationFrame(() => {
        try {
          this.dtComputePositions(anchor);
        } finally {
          this.dtUpdatePositionsPending = false;
        }
      });
    },
    dtComputePositions(anchorNodeId) {
      if (this.dtNodes.length === 0) return;

        const centerX = this.dtContainerWidth / 2 + this.dtCanvasOffsetX;
        const centerY = this.dtContainerHeight / 2 + this.dtCanvasOffsetY;
        const defaultNodeWidth = 120;
        const defaultNodeHeight = 40;
        const levelGap = this.dtSettings.levelGap;
        const nodeGap = this.dtSettings.nodeGap;
        const expandDirection = this.dtSettings.expandDirection || "horizontal";

        const getNodeWidth = (node) => node.width || defaultNodeWidth;
        const getNodeHeight = (node) => node.height || defaultNodeHeight;

        const isNodeVisible = (nodeId) => {
          if (!nodeId) return true;
          return !this.dtCollapsedNodes.includes(nodeId);
        };

        const getGroupHeight = (nodeId) => {
          const node = this.dtNodes.find((n) => n.id === nodeId);
          const nodeHeight = node ? getNodeHeight(node) : defaultNodeHeight;

          if (!isNodeVisible(nodeId)) {
            return nodeHeight + nodeGap;
          }

          const children = this.dtNodes
            .filter((n) => n.parentId === nodeId && isNodeVisible(n.id))
            .sort((a, b) =>
              a.id.localeCompare(b.id, undefined, { numeric: true })
            );
          if (children.length === 0) {
            return nodeHeight + nodeGap;
          }
          const childrenHeight = children.reduce((sum, child) => {
            return sum + getGroupHeight(child.id);
          }, 0);
          return Math.max(nodeHeight + nodeGap, childrenHeight);
        };

        const updateNodePositionHorizontal = (parentId) => {
          if (!isNodeVisible(parentId)) {
            return;
          }

          const parentNode = this.dtNodes.find((n) => n.id === parentId);
          const parentWidth = parentNode
            ? getNodeWidth(parentNode)
            : defaultNodeWidth;
          const parentHeight = parentNode
            ? getNodeHeight(parentNode)
            : defaultNodeHeight;
          const parentX = parentNode ? parentNode.x : centerX - parentWidth / 2;
          const parentCenterY = parentNode
            ? parentNode.y + parentHeight / 2
            : centerY;

          const children = this.dtNodes
            .filter((n) => n.parentId === parentId && isNodeVisible(n.id))
            .sort((a, b) =>
              a.id.localeCompare(b.id, undefined, { numeric: true })
            );
          if (children.length === 0) return;

          const totalGroupHeight = children.reduce((sum, child) => {
            return sum + getGroupHeight(child.id);
          }, 0);

          let currentY = parentCenterY - totalGroupHeight / 2;

          children.forEach((child) => {
            const childHeight = getNodeHeight(child);
            const groupHeight = getGroupHeight(child.id);

            child.x = parentX + parentWidth + levelGap;
            child.y = currentY + (groupHeight - childHeight) / 2;

            updateNodePositionHorizontal(child.id);

            currentY += groupHeight;
          });
        };

        const getGroupWidth = (nodeId) => {
          const node = this.dtNodes.find((n) => n.id === nodeId);
          const nodeWidth = node ? getNodeWidth(node) : defaultNodeWidth;

          if (!isNodeVisible(nodeId)) {
            return nodeWidth + nodeGap;
          }

          const children = this.dtNodes
            .filter((n) => n.parentId === nodeId && isNodeVisible(n.id))
            .sort((a, b) =>
              a.id.localeCompare(b.id, undefined, { numeric: true })
            );
          if (children.length === 0) {
            return nodeWidth + nodeGap;
          }

          const childrenWidth = children.reduce((sum, child) => {
            return sum + getGroupWidth(child.id);
          }, 0);

          return Math.max(nodeWidth + nodeGap, childrenWidth);
        };

        const updateNodePositionVertical = (parentId) => {
          if (!isNodeVisible(parentId)) {
            return;
          }

          const parentNode = this.dtNodes.find((n) => n.id === parentId);
          const parentWidth = parentNode
            ? getNodeWidth(parentNode)
            : defaultNodeWidth;
          const parentHeight = parentNode
            ? getNodeHeight(parentNode)
            : defaultNodeHeight;
          const parentCenterX = parentNode
            ? parentNode.x + parentWidth / 2
            : centerX;
          const parentY = parentNode
            ? parentNode.y
            : centerY - parentHeight / 2;

          const children = this.dtNodes
            .filter((n) => n.parentId === parentId && isNodeVisible(n.id))
            .sort((a, b) =>
              a.id.localeCompare(b.id, undefined, { numeric: true })
            );
          if (children.length === 0) return;

          const totalGroupWidth = children.reduce((sum, child) => {
            return sum + getGroupWidth(child.id);
          }, 0);

          let currentX = parentCenterX - totalGroupWidth / 2;

          children.forEach((child) => {
            const childWidth = getNodeWidth(child);
            const childHeight = getNodeHeight(child);
            const groupWidth = getGroupWidth(child.id);

            child.x = currentX + (groupWidth - childWidth) / 2;
            child.y = parentY + parentHeight + levelGap;
            child.width = childWidth;
            child.height = childHeight;

            updateNodePositionVertical(child.id);

            currentX += groupWidth;
          });
        };

        const rootNodes = this.dtNodes.filter((n) => n.level === 1);
        if (rootNodes.length > 0) {
          rootNodes.sort((a, b) =>
            a.id.localeCompare(b.id, undefined, { numeric: true })
          );

          if (expandDirection === "horizontal") {
            // 多个根节点垂直排列在画布中央，间距基于子树总高度
            const totalRootHeight = rootNodes.reduce((sum, node) => {
              return sum + getGroupHeight(node.id);
            }, 0);
            let currentY = centerY - totalRootHeight / 2;

            const idealPositions = {};
            rootNodes.forEach((rootNode) => {
              const rWidth = getNodeWidth(rootNode);
              const rHeight = getNodeHeight(rootNode);
              const groupHeight = getGroupHeight(rootNode.id);
              idealPositions[rootNode.id] = {
                x: centerX - rWidth / 2,
                y: currentY + (groupHeight - rHeight) / 2,
              };
              currentY += groupHeight;
            });

            // 计算手动定位根节点带来的偏移（以第一个根节点为锚点）
            let offsetX = 0;
            let offsetY = 0;
            const anchor = rootNodes[0];
            if (
              anchor._manualX !== undefined &&
              anchor._manualY !== undefined
            ) {
              offsetX = anchor._manualX - idealPositions[anchor.id].x;
              offsetY = anchor._manualY - idealPositions[anchor.id].y;
            }

            rootNodes.forEach((rootNode) => {
              if (
                rootNode._manualX !== undefined &&
                rootNode._manualY !== undefined
              ) {
                rootNode.x = rootNode._manualX;
                rootNode.y = rootNode._manualY;
              } else {
                rootNode.x = idealPositions[rootNode.id].x + offsetX;
                rootNode.y = idealPositions[rootNode.id].y + offsetY;
              }

              updateNodePositionHorizontal(rootNode.id);
            });
          } else if (expandDirection === "vertical") {
            // 多个根节点水平排列在画布中央，间距基于子树总宽度
            const totalRootWidth = rootNodes.reduce((sum, node) => {
              return sum + getGroupWidth(node.id);
            }, 0);
            let currentX = centerX - totalRootWidth / 2;

            const idealPositions = {};
            rootNodes.forEach((rootNode) => {
              const rWidth = getNodeWidth(rootNode);
              const rHeight = getNodeHeight(rootNode);
              const groupWidth = getGroupWidth(rootNode.id);
              idealPositions[rootNode.id] = {
                x: currentX + (groupWidth - rWidth) / 2,
                y: centerY - rHeight / 2,
              };
              currentX += groupWidth;
            });

            // 计算手动定位根节点带来的偏移（以第一个根节点为锚点）
            let offsetX = 0;
            let offsetY = 0;
            const anchorV = rootNodes[0];
            if (
              anchorV._manualX !== undefined &&
              anchorV._manualY !== undefined
            ) {
              offsetX = anchorV._manualX - idealPositions[anchorV.id].x;
              offsetY = anchorV._manualY - idealPositions[anchorV.id].y;
            }

            rootNodes.forEach((rootNode) => {
              if (
                rootNode._manualX !== undefined &&
                rootNode._manualY !== undefined
              ) {
                rootNode.x = rootNode._manualX;
                rootNode.y = rootNode._manualY;
              } else {
                rootNode.x = idealPositions[rootNode.id].x + offsetX;
                rootNode.y = idealPositions[rootNode.id].y + offsetY;
              }

              updateNodePositionVertical(rootNode.id);
            });
          } else if (expandDirection === "both") {
            // 双侧布局：根节点居中，一级子节点分配到左右双侧
            // 计算所有根节点的总高度（垂直排列）
            const totalRootHeight = rootNodes.reduce((sum, node) => {
              return sum + getGroupHeight(node.id);
            }, 0);
            let currentY = centerY - totalRootHeight / 2;

            // 放置根节点并计算一级子节点的左右分配
            const idealPositions = {};
            const leftChildrenMap = {}; // rootId -> [level1 children on left]
            const rightChildrenMap = {}; // rootId -> [level1 children on right]

            rootNodes.forEach((rootNode) => {
              const rWidth = getNodeWidth(rootNode);
              const rHeight = getNodeHeight(rootNode);
              const groupHeight = getGroupHeight(rootNode.id);
              idealPositions[rootNode.id] = {
                x: centerX - rWidth / 2,
                y: currentY + (groupHeight - rHeight) / 2,
              };
              currentY += groupHeight;

              // 获取一级子节点，按 side 属性分组（已设置 side 的优先），未设置的按 bothSideLeftCount 分配
              const level1Children = this.dtNodes.filter(
                (n) => n.parentId === rootNode.id && isNodeVisible(n.id)
              );
              const leftChildren = [];
              const rightChildren = [];
              const noSideChildren = [];
              level1Children.forEach((n) => {
                if (n.side === "left") leftChildren.push(n);
                else if (n.side === "right") rightChildren.push(n);
                else noSideChildren.push(n);
              });
              // 未设置 side 的节点，按 bothSideLeftCount 分配
              const bothSideLeftCount = this.dtSettings.bothSideLeftCount;
              let mid =
                bothSideLeftCount !== null && bothSideLeftCount !== undefined
                  ? bothSideLeftCount
                  : Math.ceil(noSideChildren.length / 2);
              mid = Math.max(0, Math.min(mid, noSideChildren.length));
              noSideChildren.sort((a, b) =>
                a.id.localeCompare(b.id, undefined, { numeric: true })
              );
              leftChildren.push(...noSideChildren.slice(0, mid));
              rightChildren.push(...noSideChildren.slice(mid));
              // 各自内部按 id 排序
              leftChildren.sort((a, b) =>
                a.id.localeCompare(b.id, undefined, { numeric: true })
              );
              rightChildren.sort((a, b) =>
                a.id.localeCompare(b.id, undefined, { numeric: true })
              );
              leftChildrenMap[rootNode.id] = leftChildren;
              rightChildrenMap[rootNode.id] = rightChildren;
            });

            // 计算手动定位根节点带来的偏移
            let offsetX = 0;
            let offsetY = 0;
            const anchorB = rootNodes[0];
            if (
              anchorB._manualX !== undefined &&
              anchorB._manualY !== undefined
            ) {
              offsetX = anchorB._manualX - idealPositions[anchorB.id].x;
              offsetY = anchorB._manualY - idealPositions[anchorB.id].y;
            }

            // 双侧布局的子节点位置更新：side='left'向左展开，side='right'向右展开
            const updateNodePositionBoth = (parentId, side) => {
              if (!isNodeVisible(parentId)) return;

              const parentNode = this.dtNodes.find((n) => n.id === parentId);
              const parentWidth = parentNode
                ? getNodeWidth(parentNode)
                : defaultNodeWidth;
              const parentHeight = parentNode
                ? getNodeHeight(parentNode)
                : defaultNodeHeight;
              const parentX = parentNode
                ? parentNode.x
                : centerX - parentWidth / 2;
              const parentCenterY = parentNode
                ? parentNode.y + parentHeight / 2
                : centerY;

              // 标记节点所属侧
              if (parentNode) {
                parentNode._side = side;
              }

              const children = this.dtNodes
                .filter((n) => n.parentId === parentId && isNodeVisible(n.id))
                .sort((a, b) =>
                  a.id.localeCompare(b.id, undefined, { numeric: true })
                );
              if (children.length === 0) return;

              const totalGroupHeight = children.reduce((sum, child) => {
                return sum + getGroupHeight(child.id);
              }, 0);

              let currentY = parentCenterY - totalGroupHeight / 2;

              children.forEach((child) => {
                const childHeight = getNodeHeight(child);
                const groupHeight = getGroupHeight(child.id);

                if (side === "left") {
                  // 左侧：子节点在父节点的左边
                  child.x = parentX - levelGap - getNodeWidth(child);
                } else {
                  // 右侧：子节点在父节点的右边
                  child.x = parentX + parentWidth + levelGap;
                }
                child.y = currentY + (groupHeight - childHeight) / 2;

                updateNodePositionBoth(child.id, side);
                currentY += groupHeight;
              });
            };

            rootNodes.forEach((rootNode) => {
              if (
                rootNode._manualX !== undefined &&
                rootNode._manualY !== undefined
              ) {
                rootNode.x = rootNode._manualX;
                rootNode.y = rootNode._manualY;
              } else {
                rootNode.x = idealPositions[rootNode.id].x + offsetX;
                rootNode.y = idealPositions[rootNode.id].y + offsetY;
              }

              rootNode._side = "root";

              // 分别处理左右双侧的一级子节点
              // 左侧子树：整体垂直居中对齐
              const leftChildren = leftChildrenMap[rootNode.id] || [];
              if (leftChildren.length > 0) {
                const leftTotalGroupHeight = leftChildren.reduce((sum, c) => {
                  return sum + getGroupHeight(c.id);
                }, 0);
                const rootCenterY = rootNode.y + getNodeHeight(rootNode) / 2;
                let leftCurrentY = rootCenterY - leftTotalGroupHeight / 2;

                leftChildren.forEach((child) => {
                  const childWidth = getNodeWidth(child);
                  const groupHeight = getGroupHeight(child.id);
                  // 左侧：子节点在根节点左边
                  child.x = rootNode.x - levelGap - childWidth;
                  child.y =
                    leftCurrentY + (groupHeight - getNodeHeight(child)) / 2;
                  child._side = "left";
                  updateNodePositionBoth(child.id, "left");
                  leftCurrentY += groupHeight;
                });
              }

              // 右侧子树
              const rightChildren = rightChildrenMap[rootNode.id] || [];
              if (rightChildren.length > 0) {
                const rightTotalGroupHeight = rightChildren.reduce((sum, c) => {
                  return sum + getGroupHeight(c.id);
                }, 0);
                const rootCenterY = rootNode.y + getNodeHeight(rootNode) / 2;
                let rightCurrentY = rootCenterY - rightTotalGroupHeight / 2;

                rightChildren.forEach((child) => {
                  const childHeight = getNodeHeight(child);
                  const groupHeight = getGroupHeight(child.id);
                  // 右侧：子节点在根节点右边
                  child.x = rootNode.x + getNodeWidth(rootNode) + levelGap;
                  child.y = rightCurrentY + (groupHeight - childHeight) / 2;
                  child._side = "right";
                  updateNodePositionBoth(child.id, "right");
                  rightCurrentY += groupHeight;
                });
              }
            });
          }
        }

        this.dtUpdateLines();
        this.dtUpdateCanvasSize();
        this.dtUpdateSummaryPositions();
        this.dtUpdateSummaryLines();

        // 如果指定了锚点节点，调整偏移使该节点的屏幕位置保持不变
        if (anchorNodeId) {
          const anchorNode = this.dtNodes.find((n) => n.id === anchorNodeId);
          if (anchorNode) {
            this.dtOffsetX =
              anchorNode._anchorScreenX - anchorNode.x * this.dtScale;
            this.dtOffsetY =
              anchorNode._anchorScreenY - anchorNode.y * this.dtScale;
            delete anchorNode._anchorScreenX;
            delete anchorNode._anchorScreenY;
          }
        }

    },
    dtUpdateCanvasSize() {
      if (this.dtNodes.length === 0) {
        this.dtCanvasWidth = 2000;
        this.dtCanvasHeight = 2000;
        return;
      }

      const defaultNodeWidth = 120;
      const defaultNodeHeight = 40;
      const padding = 100;

      const getNodeWidth = (node) => node.width || defaultNodeWidth;
      const getNodeHeight = (node) => node.height || defaultNodeHeight;

      let minX = Infinity;
      let minY = Infinity;
      let maxX = -Infinity;
      let maxY = -Infinity;

      this.dtNodes.forEach((node) => {
        const nodeWidth = getNodeWidth(node);
        const nodeHeight = getNodeHeight(node);
        minX = Math.min(minX, node.x);
        minY = Math.min(minY, node.y);
        maxX = Math.max(maxX, node.x + nodeWidth);
        maxY = Math.max(maxY, node.y + nodeHeight);
      });

      if (minX < 0 || minY < 0) {
        const offsetX = minX < 0 ? -minX + padding : 0;
        const offsetY = minY < 0 ? -minY + padding : 0;

        this.dtNodes.forEach((node) => {
          node.x += offsetX;
          node.y += offsetY;
          if (node._manualX !== undefined) node._manualX += offsetX;
          if (node._manualY !== undefined) node._manualY += offsetY;
        });
        // 记录累计偏移，供 dtUpdatePositions 计算 idealPosition 时使用
        this.dtCanvasOffsetX += offsetX;
        this.dtCanvasOffsetY += offsetY;
        this.dtCanvasWidth = Math.max(
          maxX + offsetX + padding,
          this.dtContainerWidth,
          2000
        );
        this.dtCanvasHeight = Math.max(
          maxY + offsetY + padding,
          this.dtContainerHeight,
          2000
        );

        this.dtUpdateLines();
      } else {
        this.dtCanvasWidth = Math.max(
          maxX + padding,
          this.dtContainerWidth,
          2000
        );
        this.dtCanvasHeight = Math.max(
          maxY + padding,
          this.dtContainerHeight,
          2000
        );
      }
    },
    dtUpdateDragSubtreeLines(dragNode) {
      const defaultNodeWidth = 120;
      const defaultNodeHeight = 40;
      const expandDirection = this.dtSettings.expandDirection || "horizontal";
      const lineStyle = this.dtSettings.lineStyle || "curve";
      const levelGap = this.dtSettings.levelGap;

      const getNodeWidth = (node) => node.width || defaultNodeWidth;
      const getNodeHeight = (node) => node.height || defaultNodeHeight;

      const isCollapsed = (nodeId) => this.dtCollapsedNodes.includes(nodeId);

      const isNodeHidden = (node) => {
        if (isCollapsed(node.id)) return true;
        const checkAncestors = (parentId) => {
          if (!parentId) return false;
          if (isCollapsed(parentId)) return true;
          const parent = this.dtNodes.find((n) => n.id === parentId);
          if (!parent) return false;
          return checkAncestors(parent.parentId);
        };
        return checkAncestors(node.parentId);
      };

      // 收集被拖拽节点的所有后代节点ID
      const descendantIds = new Set();
      const collectDescendants = (parentId) => {
        const children = this.dtNodes.filter((n) => n.parentId === parentId);
        children.forEach((child) => {
          descendantIds.add(child.id);
          collectDescendants(child.id);
        });
      };
      collectDescendants(dragNode.id);

      // 从dtLines中移除与被拖拽节点及其后代相关的连线
      this.dtLines = this.dtLines.filter((line) => {
        // 连线id格式: parentId-nodeId 或 parentId-h 或 parentId-v
        const parts = line.id.split("-");
        const firstPart = parts[0];
        // 如果连线的一端是被拖拽节点或其后代，移除
        if (firstPart === dragNode.id || descendantIds.has(firstPart))
          return false;
        const secondPart = parts.slice(1).join("-");
        if (descendantIds.has(secondPart)) return false;
        return true;
      });

      // 从dtPaths中移除与被拖拽节点及其后代相关的路径
      this.dtPaths = this.dtPaths.filter((path) => {
        const parts = path.id.split("-");
        const firstPart = parts[0];
        if (firstPart === dragNode.id || descendantIds.has(firstPart))
          return false;
        const secondPart = parts.slice(1).join("-");
        if (descendantIds.has(secondPart)) return false;
        return true;
      });

      // 为被拖拽节点的子树重新计算连线（不包括被拖拽节点与父节点的连线）
      const subtreeNodes = [
        dragNode,
        ...this.dtNodes.filter((n) => descendantIds.has(n.id)),
      ];

      const drawSubtreeLines = (isHorizontal) => {
        subtreeNodes.forEach((node) => {
          // 跳过被拖拽节点自身（不画它与父节点的连线）
          if (node.id === dragNode.id) return;
          if (!node.parentId) return;
          if (isNodeHidden(node)) return;

          const parentNode = this.dtNodes.find((n) => n.id === node.parentId);
          if (!parentNode) return;

          // 双侧布局下判断当前节点所属侧
          const isBothSide = expandDirection === "both";
          const side = isBothSide ? node._side || "right" : "right";

          if (isHorizontal) {
            // 双侧布局左侧：从父节点左边出线到子节点右边（镜像）
            const isLeft = isBothSide && side === "left";
            if (lineStyle === "diverge") {
              const parentWidth = getNodeWidth(parentNode);
              const parentHeight = getNodeHeight(parentNode);
              const nodeHeight = getNodeHeight(node);

              // 检查是否是parentNode下第一个可见子节点（在子树范围内）
              const visibleSiblings = subtreeNodes.filter(
                (n) => n.parentId === node.parentId && !isNodeHidden(n)
              );
              if (visibleSiblings.length === 0) return;

              // 只有当parentNode是被拖拽节点时才需要画分支结构
              // 对于更深层级的节点，它们的分支线可能已由非子树节点负责
              const isFirstSibling = visibleSiblings[0].id === node.id;

              if (isFirstSibling && parentNode.id === dragNode.id) {
                const midX = isLeft
                  ? parentNode.x - levelGap / 2
                  : parentNode.x + parentWidth + levelGap / 2;
                const branchKey = isBothSide ? side : "branch";

                this.dtLines.push({
                  id: `${parentNode.id}-${branchKey}-h`,
                  x1: isLeft ? parentNode.x : parentNode.x + parentWidth,
                  y1: parentNode.y + parentHeight / 2,
                  x2: midX,
                  y2: parentNode.y + parentHeight / 2,
                });

                visibleSiblings.sort((a, b) => a.y - b.y);
                const topChild = visibleSiblings[0];
                const bottomChild = visibleSiblings[visibleSiblings.length - 1];
                const topY = topChild.y + getNodeHeight(topChild) / 2;
                const bottomY = bottomChild.y + getNodeHeight(bottomChild) / 2;

                this.dtLines.push({
                  id: `${parentNode.id}-${branchKey}-v`,
                  x1: midX,
                  y1: topY,
                  x2: midX,
                  y2: bottomY,
                });
              }

              const midX = isLeft
                ? parentNode.x - levelGap / 2
                : parentNode.x + getNodeWidth(parentNode) + levelGap / 2;

              this.dtLines.push({
                id: `${parentNode.id}-${node.id}`,
                x1: midX,
                y1: node.y + nodeHeight / 2,
                x2: isLeft ? node.x + getNodeWidth(node) : node.x,
                y2: node.y + nodeHeight / 2,
              });
            } else if (lineStyle === "curve") {
              const parentWidth = getNodeWidth(parentNode);
              const parentHeight = getNodeHeight(parentNode);
              const nodeHeight = getNodeHeight(node);
              const nodeWidth = getNodeWidth(node);

              const startX = isLeft ? parentNode.x : parentNode.x + parentWidth;
              const startY = parentNode.y + parentHeight / 2;
              const endX = isLeft ? node.x + nodeWidth : node.x;
              const endY = node.y + nodeHeight / 2;

              const cpOffset = Math.min(
                levelGap * 0.5,
                Math.abs(endX - startX) * 0.4
              );
              const cpDir = isLeft ? -1 : 1;
              const cp1x = startX + cpDir * cpOffset;
              const cp1y = startY;
              const cp2x = endX - cpDir * cpOffset;
              const cp2y = endY;

              this.dtPaths.push({
                id: `${parentNode.id}-${node.id}`,
                d: `M ${startX} ${startY} C ${cp1x} ${cp1y}, ${cp2x} ${cp2y}, ${endX} ${endY}`,
              });
            } else {
              const parentWidth = getNodeWidth(parentNode);
              const parentHeight = getNodeHeight(parentNode);
              const nodeHeight = getNodeHeight(node);
              const nodeWidth = getNodeWidth(node);

              this.dtLines.push({
                id: `${parentNode.id}-${node.id}`,
                x1: isLeft ? parentNode.x : parentNode.x + parentWidth,
                y1: parentNode.y + parentHeight / 2,
                x2: isLeft ? node.x + nodeWidth : node.x,
                y2: node.y + nodeHeight / 2,
              });
            }
          } else {
            // 垂直布局
            if (lineStyle === "diverge") {
              const parentWidth = getNodeWidth(parentNode);
              const parentHeight = getNodeHeight(parentNode);
              const nodeWidth = getNodeWidth(node);

              const visibleSiblings = subtreeNodes.filter(
                (n) => n.parentId === node.parentId && !isNodeHidden(n)
              );
              if (visibleSiblings.length === 0) return;

              const isFirstSibling = visibleSiblings[0].id === node.id;

              if (isFirstSibling && parentNode.id === dragNode.id) {
                const midY = parentNode.y + parentHeight + levelGap / 2;

                this.dtLines.push({
                  id: `${parentNode.id}-v`,
                  x1: parentNode.x + parentWidth / 2,
                  y1: parentNode.y + parentHeight,
                  x2: parentNode.x + parentWidth / 2,
                  y2: midY,
                });

                visibleSiblings.sort((a, b) => a.x - b.x);
                const leftChild = visibleSiblings[0];
                const rightChild = visibleSiblings[visibleSiblings.length - 1];
                const leftX = leftChild.x + getNodeWidth(leftChild) / 2;
                const rightX = rightChild.x + getNodeWidth(rightChild) / 2;

                this.dtLines.push({
                  id: `${parentNode.id}-h`,
                  x1: leftX,
                  y1: midY,
                  x2: rightX,
                  y2: midY,
                });
              }

              const midY =
                parentNode.y + getNodeHeight(parentNode) + levelGap / 2;

              this.dtLines.push({
                id: `${parentNode.id}-${node.id}`,
                x1: node.x + nodeWidth / 2,
                y1: midY,
                x2: node.x + nodeWidth / 2,
                y2: node.y,
              });
            } else if (lineStyle === "curve") {
              const parentWidth = getNodeWidth(parentNode);
              const parentHeight = getNodeHeight(parentNode);
              const nodeWidth = getNodeWidth(node);

              const startX = parentNode.x + parentWidth / 2;
              const startY = parentNode.y + parentHeight;
              const endX = node.x + nodeWidth / 2;
              const endY = node.y;

              const cpOffset = Math.min(
                levelGap * 0.5,
                Math.abs(endY - startY) * 0.4
              );
              const cp1x = startX;
              const cp1y = startY + cpOffset;
              const cp2x = endX;
              const cp2y = endY - cpOffset;

              this.dtPaths.push({
                id: `${parentNode.id}-${node.id}`,
                d: `M ${startX} ${startY} C ${cp1x} ${cp1y}, ${cp2x} ${cp2y}, ${endX} ${endY}`,
              });
            } else {
              const parentWidth = getNodeWidth(parentNode);
              const parentHeight = getNodeHeight(parentNode);
              const nodeWidth = getNodeWidth(node);

              this.dtLines.push({
                id: `${parentNode.id}-${node.id}`,
                x1: parentNode.x + parentWidth / 2,
                y1: parentNode.y + parentHeight,
                x2: node.x + nodeWidth / 2,
                y2: node.y,
              });
            }
          }
        });
      };

      if (expandDirection === "vertical") {
        drawSubtreeLines(false);
      } else if (expandDirection === "both") {
        // 双侧布局拖拽：用水平方向作为基础（后续可按_side区分左右）
        drawSubtreeLines(true);
      } else {
        drawSubtreeLines(true);
      }
    },
    dtUpdateLines() {
      this.dtLines = [];
      this.dtPaths = [];
      const defaultNodeWidth = 120;
      const defaultNodeHeight = 40;
      const expandDirection = this.dtSettings.expandDirection || "horizontal";

      const getNodeWidth = (node) => node.width || defaultNodeWidth;
      const getNodeHeight = (node) => node.height || defaultNodeHeight;

      const isCollapsed = (nodeId) => this.dtCollapsedNodes.includes(nodeId);

      const isNodeHidden = (node) => {
        if (isCollapsed(node.id)) return true;
        const checkAncestors = (parentId) => {
          if (!parentId) return false;
          if (isCollapsed(parentId)) return true;
          const parent = this.dtNodes.find((n) => n.id === parentId);
          if (!parent) return false;
          return checkAncestors(parent.parentId);
        };
        return checkAncestors(node.parentId);
      };

      // 水平布局的连线绘制
      const drawHorizontalLines = () => {
        if (this.dtSettings.lineStyle === "diverge") {
          this.dtNodes.forEach((node) => {
            if (node.parentId) {
              if (isNodeHidden(node)) return;

              const parentNode = this.dtNodes.find(
                (n) => n.id === node.parentId
              );
              if (parentNode) {
                const parentWidth = getNodeWidth(parentNode);
                const parentHeight = getNodeHeight(parentNode);
                const nodeHeight = getNodeHeight(node);

                const siblings = this.dtNodes.filter(
                  (n) => n.parentId === node.parentId && !isNodeHidden(n)
                );
                if (siblings.length === 0) return;

                const isFirstSibling = siblings[0].id === node.id;

                if (isFirstSibling) {
                  const levelGap = this.dtSettings.levelGap;
                  const midX = parentNode.x + parentWidth + levelGap / 2;

                  this.dtLines.push({
                    id: `${parentNode.id}-h`,
                    x1: parentNode.x + parentWidth,
                    y1: parentNode.y + parentHeight / 2,
                    x2: midX,
                    y2: parentNode.y + parentHeight / 2,
                  });

                  siblings.sort((a, b) => a.y - b.y);
                  const topChild = siblings[0];
                  const bottomChild = siblings[siblings.length - 1];
                  const topY = topChild.y + getNodeHeight(topChild) / 2;
                  const bottomY =
                    bottomChild.y + getNodeHeight(bottomChild) / 2;

                  this.dtLines.push({
                    id: `${parentNode.id}-v`,
                    x1: midX,
                    y1: topY,
                    x2: midX,
                    y2: bottomY,
                  });
                }

                const levelGap = this.dtSettings.levelGap;
                const midX = parentNode.x + parentWidth + levelGap / 2;

                this.dtLines.push({
                  id: `${parentNode.id}-${node.id}`,
                  x1: midX,
                  y1: node.y + nodeHeight / 2,
                  x2: node.x,
                  y2: node.y + nodeHeight / 2,
                });
              }
            }
          });
        } else if (this.dtSettings.lineStyle === "curve") {
          const levelGap = this.dtSettings.levelGap;
          this.dtNodes.forEach((node) => {
            if (node.parentId) {
              if (isNodeHidden(node)) return;

              const parentNode = this.dtNodes.find(
                (n) => n.id === node.parentId
              );
              if (parentNode) {
                const parentWidth = getNodeWidth(parentNode);
                const parentHeight = getNodeHeight(parentNode);
                const nodeHeight = getNodeHeight(node);

                const startX = parentNode.x + parentWidth;
                const startY = parentNode.y + parentHeight / 2;
                const endX = node.x;
                const endY = node.y + nodeHeight / 2;

                const cpOffset = Math.min(
                  levelGap * 0.5,
                  Math.abs(endX - startX) * 0.4
                );
                const cp1x = startX + cpOffset;
                const cp1y = startY;
                const cp2x = endX - cpOffset;
                const cp2y = endY;

                this.dtPaths.push({
                  id: `${parentNode.id}-${node.id}`,
                  d: `M ${startX} ${startY} C ${cp1x} ${cp1y}, ${cp2x} ${cp2y}, ${endX} ${endY}`,
                });
              }
            }
          });
        } else {
          this.dtNodes.forEach((node) => {
            if (node.parentId) {
              if (isNodeHidden(node)) return;

              const parentNode = this.dtNodes.find(
                (n) => n.id === node.parentId
              );
              if (parentNode) {
                const parentWidth = getNodeWidth(parentNode);
                const parentHeight = getNodeHeight(parentNode);
                const nodeHeight = getNodeHeight(node);

                this.dtLines.push({
                  id: `${parentNode.id}-${node.id}`,
                  x1: parentNode.x + parentWidth,
                  y1: parentNode.y + parentHeight / 2,
                  x2: node.x,
                  y2: node.y + nodeHeight / 2,
                });
              }
            }
          });
        }
      };

      // 垂直布局的连线绘制
      const drawVerticalLines = () => {
        if (this.dtSettings.lineStyle === "diverge") {
          this.dtNodes.forEach((node) => {
            if (node.parentId) {
              if (isNodeHidden(node)) return;

              const parentNode = this.dtNodes.find(
                (n) => n.id === node.parentId
              );
              if (parentNode) {
                const parentWidth = getNodeWidth(parentNode);
                const parentHeight = getNodeHeight(parentNode);
                const nodeWidth = getNodeWidth(node);

                const siblings = this.dtNodes.filter(
                  (n) => n.parentId === node.parentId && !isNodeHidden(n)
                );
                if (siblings.length === 0) return;

                const isFirstSibling = siblings[0].id === node.id;

                if (isFirstSibling) {
                  const levelGap = this.dtSettings.levelGap;
                  const midY = parentNode.y + parentHeight + levelGap / 2;

                  this.dtLines.push({
                    id: `${parentNode.id}-v`,
                    x1: parentNode.x + parentWidth / 2,
                    y1: parentNode.y + parentHeight,
                    x2: parentNode.x + parentWidth / 2,
                    y2: midY,
                  });

                  siblings.sort((a, b) => a.x - b.x);
                  const leftChild = siblings[0];
                  const rightChild = siblings[siblings.length - 1];
                  const leftX = leftChild.x + getNodeWidth(leftChild) / 2;
                  const rightX = rightChild.x + getNodeWidth(rightChild) / 2;

                  this.dtLines.push({
                    id: `${parentNode.id}-h`,
                    x1: leftX,
                    y1: midY,
                    x2: rightX,
                    y2: midY,
                  });
                }

                const levelGap = this.dtSettings.levelGap;
                const midY = parentNode.y + parentHeight + levelGap / 2;

                this.dtLines.push({
                  id: `${parentNode.id}-${node.id}`,
                  x1: node.x + nodeWidth / 2,
                  y1: midY,
                  x2: node.x + nodeWidth / 2,
                  y2: node.y,
                });
              }
            }
          });
        } else if (this.dtSettings.lineStyle === "curve") {
          const levelGap = this.dtSettings.levelGap;
          this.dtNodes.forEach((node) => {
            if (node.parentId) {
              if (isNodeHidden(node)) return;

              const parentNode = this.dtNodes.find(
                (n) => n.id === node.parentId
              );
              if (parentNode) {
                const parentWidth = getNodeWidth(parentNode);
                const parentHeight = getNodeHeight(parentNode);
                const nodeWidth = getNodeWidth(node);

                const startX = parentNode.x + parentWidth / 2;
                const startY = parentNode.y + parentHeight;
                const endX = node.x + nodeWidth / 2;
                const endY = node.y;

                const cpOffset = Math.min(
                  levelGap * 0.5,
                  Math.abs(endY - startY) * 0.4
                );
                const cp1x = startX;
                const cp1y = startY + cpOffset;
                const cp2x = endX;
                const cp2y = endY - cpOffset;

                this.dtPaths.push({
                  id: `${parentNode.id}-${node.id}`,
                  d: `M ${startX} ${startY} C ${cp1x} ${cp1y}, ${cp2x} ${cp2y}, ${endX} ${endY}`,
                });
              }
            }
          });
        } else {
          this.dtNodes.forEach((node) => {
            if (node.parentId) {
              if (isNodeHidden(node)) return;

              const parentNode = this.dtNodes.find(
                (n) => n.id === node.parentId
              );
              if (parentNode) {
                const parentWidth = getNodeWidth(parentNode);
                const parentHeight = getNodeHeight(parentNode);
                const nodeWidth = getNodeWidth(node);

                this.dtLines.push({
                  id: `${parentNode.id}-${node.id}`,
                  x1: parentNode.x + parentWidth / 2,
                  y1: parentNode.y + parentHeight,
                  x2: node.x + nodeWidth / 2,
                  y2: node.y,
                });
              }
            }
          });
        }
      };

      // 双侧布局的连线绘制
      const drawBothLines = () => {
        this.dtNodes.forEach((node) => {
          if (node.parentId) {
            if (isNodeHidden(node)) return;
            const parentNode = this.dtNodes.find((n) => n.id === node.parentId);
            if (!parentNode) return;
            const parentWidth = getNodeWidth(parentNode);
            const parentHeight = getNodeHeight(parentNode);
            const nodeWidth = getNodeWidth(node);
            const nodeHeight = getNodeHeight(node);
            const side = node._side || "right";

            if (this.dtSettings.lineStyle === "diverge") {
              const siblings = this.dtNodes.filter(
                (n) =>
                  n.parentId === node.parentId &&
                  !isNodeHidden(n) &&
                  (n._side || "right") === side
              );
              if (siblings.length === 0) return;
              const isFirstSibling = siblings[0].id === node.id;
              if (isFirstSibling) {
                const levelGap = this.dtSettings.levelGap;
                let midX;
                if (side === "left") {
                  midX = parentNode.x - levelGap / 2;
                  this.dtLines.push({
                    id: `${parentNode.id}-${side}-h`,
                    x1: parentNode.x,
                    y1: parentNode.y + parentHeight / 2,
                    x2: midX,
                    y2: parentNode.y + parentHeight / 2,
                  });
                } else {
                  midX = parentNode.x + parentWidth + levelGap / 2;
                  this.dtLines.push({
                    id: `${parentNode.id}-${side}-h`,
                    x1: parentNode.x + parentWidth,
                    y1: parentNode.y + parentHeight / 2,
                    x2: midX,
                    y2: parentNode.y + parentHeight / 2,
                  });
                }
                siblings.sort((a, b) => a.y - b.y);
                const topY = siblings[0].y + getNodeHeight(siblings[0]) / 2;
                const bottomY =
                  siblings[siblings.length - 1].y +
                  getNodeHeight(siblings[siblings.length - 1]) / 2;
                this.dtLines.push({
                  id: `${parentNode.id}-${side}-v`,
                  x1: midX,
                  y1: topY,
                  x2: midX,
                  y2: bottomY,
                });
              }
              const midX =
                side === "left"
                  ? parentNode.x - this.dtSettings.levelGap / 2
                  : parentNode.x + parentWidth + this.dtSettings.levelGap / 2;
              this.dtLines.push({
                id: `${parentNode.id}-${node.id}`,
                x1: midX,
                y1: node.y + nodeHeight / 2,
                x2: side === "left" ? node.x + nodeWidth : node.x,
                y2: node.y + nodeHeight / 2,
              });
            } else if (this.dtSettings.lineStyle === "curve") {
              const levelGap = this.dtSettings.levelGap;
              let startX, endX, cpDir;
              if (side === "left") {
                startX = parentNode.x;
                endX = node.x + nodeWidth;
                cpDir = -1;
              } else {
                startX = parentNode.x + parentWidth;
                endX = node.x;
                cpDir = 1;
              }
              const startY = parentNode.y + parentHeight / 2;
              const endY = node.y + nodeHeight / 2;
              const cpOffset = Math.min(
                levelGap * 0.5,
                Math.abs(endX - startX) * 0.4
              );
              this.dtPaths.push({
                id: `${parentNode.id}-${node.id}`,
                d: `M ${startX} ${startY} C ${
                  startX + cpDir * cpOffset
                } ${startY}, ${
                  endX - cpDir * cpOffset
                } ${endY}, ${endX} ${endY}`,
              });
            } else {
              let startX, endX;
              if (side === "left") {
                startX = parentNode.x;
                endX = node.x + nodeWidth;
              } else {
                startX = parentNode.x + parentWidth;
                endX = node.x;
              }
              this.dtLines.push({
                id: `${parentNode.id}-${node.id}`,
                x1: startX,
                y1: parentNode.y + parentHeight / 2,
                x2: endX,
                y2: node.y + nodeHeight / 2,
              });
            }
          }
        });
      };

      if (expandDirection === "vertical") {
        drawVerticalLines();
      } else if (expandDirection === "both") {
        drawBothLines();
      } else {
        drawHorizontalLines();
      }
    },

    dtOpenAiModal() {
      this.dtIsAiModalOpen = true;
    },
    dtCloseAiModal() {
      this.dtIsAiModalOpen = false;
      if (this._dtAiAbortController) {
        this._dtAiAbortController.abort();
        this._dtAiAbortController = null;
      }
      this.dtAiIsGenerating = false;
    },
    async dtGenerateMindMapWithAi() {
      if (!this.dtAiInputText.trim() || !this.dtAiApiKey.trim()) {
        alert("请填写内容和API Key");
        return;
      }

      this.dtAiIsGenerating = true;
      if (this._dtAiAbortController) this._dtAiAbortController.abort();
      this._dtAiAbortController = new AbortController();

      try {
        const prompt = `请根据以下内容生成一个思维导图的JSON数据：

用户输入：${this.dtAiInputText}

要求：
1. 返回纯JSON格式，不要包含markdown代码块标记
2. JSON结构：{"root": {"content": "根节点内容", "children": [{"content": "子节点1", "children": [...]}, ...]}}
3. 支持无限层级的子节点
4. 节点内容要简洁明了，符合思维导图的结构
5. 如果用户输入是一个主题，请围绕该主题展开生成详细的思维导图`;

        const endpointId =
          this.dtAiEndpointId.trim() || "doubao-seed-2-0-lite-260428";
        const apiKey = this.dtAiApiKey.trim();

        const response = await fetch(
          `https://ark.cn-beijing.volces.com/api/v3/chat/completions`,
          {
            method: "POST",
            headers: {
              "Content-Type": "application/json",
              Authorization: `Bearer ${apiKey}`,
            },
            body: JSON.stringify({
              model: endpointId,
              messages: [
                {
                  role: "user",
                  content: prompt,
                },
              ],
              stream: false,
              max_tokens: 4096,
              temperature: 0.7,
            }),
            signal: this._dtAiAbortController.signal,
          }
        );

        if (!response.ok) {
          throw new Error(`API调用失败: ${response.status}`);
        }

        const result = await response.json();
        const aiResponse = result.choices?.[0]?.message?.content;

        if (!aiResponse) {
          throw new Error("AI返回数据为空");
        }

        let mindMapData;
        try {
          const jsonMatch = aiResponse.match(/\{[\s\S]*\}/);
          if (jsonMatch) {
            mindMapData = JSON.parse(jsonMatch[0]);
          } else {
            mindMapData = JSON.parse(aiResponse);
          }
        } catch (e) {
          throw new Error("解析AI返回的JSON失败");
        }

        this.dtCreateMindMapFromAiData(mindMapData);
        this.dtCloseAiModal();
        setTimeout(() => {
          this.dtResetView();
        }, 300);
      } catch (error) {
        if (error.name === "AbortError") return;
        console.error("生成思维导图失败:", error);
        alert("生成思维导图失败: " + error.message);
      } finally {
        this._dtAiAbortController = null;
        this.dtAiIsGenerating = false;
      }
    },
    dtCreateMindMapFromAiData(data) {
      this.dtResetTransientState();
      const today = this.dtLocalDate();
      const nodes = [];
      const childCount = {};
      let nextRootId =
        this.dtNodes.reduce((max, node) => {
          if (node.level !== 1) return max;
          const num = parseInt(node.id, 10);
          return !isNaN(num) && num > max ? num : max;
        }, 0) + 1;

      const buildNode = (nodeData, parentId, level) => {
        const nodeId = parentId
          ? `${parentId}.${(childCount[parentId] || 0) + 1}`
          : String(nextRootId++);

        if (parentId) {
          if (!childCount[parentId]) {
            childCount[parentId] = 0;
          }
          childCount[parentId]++;
        }

        const node = {
          id: nodeId,
          content: `<p>${this.dtEscapeHtml(
            nodeData && nodeData.content ? nodeData.content : "未命名节点"
          )}</p>`,
          description: "",
          descriptionMastery: { level: 1, lastTestDate: today },
          level: level,
          parentId: parentId,
          x: 0,
          y: 0,
          isFavorite: false,
          tags: [],
          audios: [],
          masteryLevel: { level: 1, lastTestDate: today },
        };

        if (level === 1 && this.dtSettings.expandDirection === "both") {
          node.side = "right";
        }

        nodes.push(node);
        childCount[nodeId] = 0;

        if (nodeData.children && nodeData.children.length > 0) {
          nodeData.children.forEach((child) => {
            buildNode(child, nodeId, level + 1);
          });
        }

        return node;
      };

      if (data.root) {
        buildNode(data.root, null, 1);
      } else if (data.content) {
        buildNode(data, null, 1);
      } else if (Array.isArray(data)) {
        data.forEach((item) => {
          buildNode(item, null, 1);
        });
      }

      this.dtNodes = nodes;
      this.dtChildCount = childCount;
      this.dtLines = [];
      this.dtPaths = [];
      this.dtSummaries = [];
      this.dtSummaryLines = [];
      this.dtNoteNode = null;
      this.dtNoteCollapsed = true;
      this.dtSelectedNode = null;
      this.dtCollapsedNodes = [];
      this.dtOffsetX = 0;
      this.dtOffsetY = 0;
      this.dtCanvasOffsetX = 0;
      this.dtCanvasOffsetY = 0;

      nodes.forEach((node) => {
        this.dtAutoResizeNode(node);
      });

      this.dtUpdatePositions();
      this.dtSaveCurrentMindMap();
    },
    // ===== 复用：思维导图依赖的共用方法 =====
    dtEscapeHtml(str) {
      return String(str == null ? "" : str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    },
    dtSafeFilename(name) {
      const cleaned = String(name || "思维导图")
        .replace(/[<>:"/\\|?*\u0000-\u001f]/g, "_")
        .replace(/^\.+/, "_")
        .trim()
        .slice(0, 120);
      return cleaned || "思维导图";
    },
    dtLocalDate(date = new Date()) {
      const y = date.getFullYear();
      const m = String(date.getMonth() + 1).padStart(2, "0");
      const d = String(date.getDate()).padStart(2, "0");
      return `${y}-${m}-${d}`;
    },
    dtIsSafeUrl(url) {
      const trimmed = String(url || "")
        .trim()
        .replace(/[\u0000-\u001f\u007f]/g, "");
      if (!trimmed) return false;
      return /^(https?:|mailto:|\/|\.\.?\/|#|data:image\/(png|jpe?g|gif|webp|bmp);base64,)/i.test(
        trimmed
      );
    },
    dtIsSafeStyle(style) {
      const s = String(style || "");
      return !/expression|javascript:|vbscript:|behavior\s*:|-moz-binding|@import|url\s*\(/i.test(
        s
      );
    },
    dtSanitizeHtml(html) {
      if (!html) return "";
      const input = String(html);
      if (!this._dtSanitizeCache) this._dtSanitizeCache = new Map();
      if (this._dtSanitizeCache.has(input)) {
        return this._dtSanitizeCache.get(input);
      }
      if (typeof DOMParser === "undefined") {
        return this.dtEscapeHtml(input);
      }

      const allowedTags = new Set([
        "p", "br", "span", "div", "section", "article", "strong", "b", "em",
        "i", "u", "s", "del", "ins", "mark", "sub", "sup", "code", "pre",
        "blockquote", "ul", "ol", "li", "dl", "dt", "dd", "h1", "h2", "h3",
        "h4", "h5", "h6", "hr", "a", "img", "table", "thead", "tbody",
        "tfoot", "tr", "td", "th", "colgroup", "col", "font", "figure",
        "figcaption", "small", "big", "abbr", "cite", "q", "time",
      ]);
      const dropTreeTags = new Set([
        "script", "style", "iframe", "object", "embed", "svg", "math",
        "template", "noscript", "link", "meta", "base", "form", "input",
        "button", "textarea", "select", "option", "audio", "video",
        "source", "canvas", "portal",
      ]);
      const allowedAttrs = new Set([
        "class", "style", "href", "target", "rel", "src", "alt", "title",
        "width", "height", "colspan", "rowspan", "align", "valign",
        "data-id", "start", "dir", "lang", "scope",
      ]);

      const doc = new DOMParser().parseFromString(input, "text/html");
      const sanitizeChildren = (parent) => {
        Array.from(parent.childNodes).forEach((child) => {
          if (child.nodeType === 3) return;
          if (child.nodeType !== 1) {
            parent.removeChild(child);
            return;
          }
          const tag = child.tagName.toLowerCase();
          if (dropTreeTags.has(tag)) {
            parent.removeChild(child);
            return;
          }
          if (!allowedTags.has(tag)) {
            sanitizeChildren(child);
            while (child.firstChild) parent.insertBefore(child.firstChild, child);
            parent.removeChild(child);
            return;
          }
          Array.from(child.attributes).forEach((attr) => {
            const name = attr.name.toLowerCase();
            const value = attr.value;
            if (name.startsWith("on") || !allowedAttrs.has(name)) {
              child.removeAttribute(attr.name);
            } else if (
              (name === "href" || name === "src") &&
              !this.dtIsSafeUrl(value)
            ) {
              child.removeAttribute(attr.name);
            } else if (name === "style" && !this.dtIsSafeStyle(value)) {
              child.removeAttribute(attr.name);
            }
          });
          sanitizeChildren(child);
        });
      };
      sanitizeChildren(doc.body);
      const result = doc.body.innerHTML;
      if (this._dtSanitizeCache.size >= 500) {
        this._dtSanitizeCache.clear();
      }
      this._dtSanitizeCache.set(input, result);
      return result;
    },
    dtMarkdownTextToHtml(text) {
      return String(text || "")
        .split(/\r?\n/)
        .map((line) => `<p>${this.dtEscapeHtml(line)}</p>`)
        .join("");
    },
    ex(x) {
      if (!x) return "";
      let xx = this.dtSanitizeHtml(x)
        .replace(/<\/p><p>/g, "</p><br><p>")
        .replace(/<p>/g, "<p style='margin: 0'>")
        .replace(/<img/g, "<img style='vertical-align: middle'")
        .replace(/##(\d+)##/g, (match, num) => {
          return `<a class="link-tag" style="color:#409eff;cursor:pointer;text-decoration:underline dashed;" data-id="${num}">题号${num}</a>`;
        });

      const regex = /[＊*]{2}([^＊*]+)[＊*]{2}/g;
      if (this.dtShowAllBlanks) {
        return xx.replace(regex, (match, answer) => {
          return `<span class="dt-blank dt-blank-show">${this.dtEscapeHtml(answer)}</span>`;
        });
      } else {
        return xx.replace(regex, (match, answer) => {
          return `<span class="dt-blank" onclick="this.classList.toggle('dt-blank-show')">${this.dtEscapeHtml(answer)}</span>`;
        });
      }
    },
    registerCustomMenu() {
      if (this.hasRegisteredMenu) {
        return;
      }
      class MyMenu {
        constructor() {
          this.title = "📅";
          this.tag = "button";
        }

        getValue() {
          return "";
        }

        isActive() {
          return false;
        }

        isDisabled() {
          return false;
        }

        exec(editor) {
          if (this.isDisabled(editor)) return;
          const now = new Date();
          const year = now.getFullYear();
          const month = String(now.getMonth() + 1).padStart(2, "0");
          const day = String(now.getDate()).padStart(2, "0");

          const weekDays = [
            "星期日",
            "星期一",
            "星期二",
            "星期三",
            "星期四",
            "星期五",
            "星期六",
          ];
          const weekDay = weekDays[now.getDay()];
          const dateStr = `${year}-${month}-${day} ${weekDay}`;

          editor.insertText(dateStr);
        }
      }

      const menuConf = {
        key: "myMenu",
        factory() {
          return new MyMenu();
        },
      };

      try {
        Boot.registerMenu(menuConf);
        this.hasRegisteredMenu = true; // 注册成功后才设置标志位
      } catch (error) {
        if (error.message.includes("Duplicated key")) {
          this.hasRegisteredMenu = true; // 即使重复也视为已注册
        } else {
          console.error("注册菜单失败:", error);
        }
      }

      class MyQMenu {
        constructor() {
          this.title = "🗂️";
          this.tag = "button";
        }

        getValue() {
          return "";
        }

        isActive() {
          return false;
        }

        isDisabled() {
          return false;
        }

        exec(editor) {
          if (this.isDisabled(editor)) return;
          const qStr = `##输入题号##`;
          editor.insertText(qStr);
        }
      }

      const menuConfQ = {
        key: "myQ",
        factory() {
          return new MyQMenu();
        },
      };

      try {
        Boot.registerMenu(menuConfQ);
        this.hasRegisteredMenu = true;
      } catch (error) {
        if (error.message.includes("Duplicated key")) {
          this.hasRegisteredMenu = true;
        } else {
          console.error("注册myQ菜单失败:", error);
        }
      }

      class MyBlankMenu {
        constructor() {
          this.title = "**A**";
          this.tag = "button";
        }

        getValue() {
          return "";
        }

        isActive() {
          const selection = window.getSelection();
          if (selection && selection.rangeCount > 0) {
            const range = selection.getRangeAt(0);
            if (!range.collapsed && range.toString().trim().length > 0) {
              const text = range.toString();
              if (
                text.startsWith("**") &&
                text.endsWith("**") &&
                text.length > 4
              ) {
                return true;
              }
            }
          }
          return false;
        }

        isDisabled() {
          return false;
        }

        exec(editor) {
          const selection = window.getSelection();
          if (!selection || selection.rangeCount === 0) {
            editor.insertText("****");
            return;
          }

          const range = selection.getRangeAt(0);
          const text = range.toString();

          if (range.collapsed || text.trim().length === 0) {
            editor.insertText("****");
          } else if (
            text.startsWith("**") &&
            text.endsWith("**") &&
            text.length > 4
          ) {
            const newText = text.slice(2, -2);
            editor.deleteFragment();
            editor.insertText(newText);
          } else {
            const newText = `**${text}**`;
            editor.deleteFragment();
            editor.insertText(newText);
          }
        }
      }

      const menuConfBlank = {
        key: "myBlank",
        factory() {
          return new MyBlankMenu();
        },
      };

      try {
        Boot.registerMenu(menuConfBlank);
        this.hasRegisteredMenu = true;
      } catch (error) {
        if (error.message.includes("Duplicated key")) {
          this.hasRegisteredMenu = true;
        } else {
          console.error("注册myBlank菜单失败:", error);
        }
      }
    },
    handleCardImageClick(event, allowOpen = true) {
      if (event.target.tagName !== "IMG") return;
      this.cardImageClickCount++;
      if (this.cardImageClickCount === 1) {
        this.cardImageClickTimer = setTimeout(() => {
          this.cardImageClickCount = 0;
          if (allowOpen) {
            event.stopPropagation();
            this.openImageViewer(event.target.src);
          }
        }, 300);
      } else if (this.cardImageClickCount === 2) {
        clearTimeout(this.cardImageClickTimer);
        this.cardImageClickCount = 0;
        // 双击时什么也不做，事件自然传递到上一层
      }
    },
    // ===== 独立组件新增：退出登录 / 服务器同步 =====
    async logout() {
      if (this.serverSyncTimer) {
        clearTimeout(this.serverSyncTimer);
        this.serverSyncTimer = null;
      }
      if (this._dtSyncInFlight) {
        await this._dtSyncInFlight;
      } else if (this.serverSyncTimer === null && !this.onOffline) {
        // 无待写定时器且无在途请求时，确保最后一次编辑已落盘
        await this.syncToServer();
      }
      auth.logout();
    },
    getBackupPath() {
      return "/files/!PDJ/user-" + this.user.username + "/PDJ-Mindmap.json";
    },
    getBackupCacheKey() {
      return this.user.username + "/PDJ-Mindmap.json";
    },
    // 导出结构必须与 pdj-MindMap-xxxx-xx-xx.json 逐字段一致
    buildBackupData() {
      return {
        version: "1.0",
        type: "pdj-MindMap",
        data: JSON.parse(JSON.stringify(this.dtMindMaps)),
        exportedAt: new Date().toISOString(),
      };
    },
    isValidBackup(data) {
      return !!data && data.type === "pdj-MindMap" && Array.isArray(data.data);
    },
    applyBackupData(data) {
      this._dtHydrating = true;
      this.dtMindMaps = data.data;
      this.$nextTick(() => {
        this._dtHydrating = false;
      });
    },
    // 嵌入错题本：父组件（备份/缓存/导入）是数据源，这里只接收并回传编辑结果
    applyExternalMindMaps(list) {
      this._dtHydrating = true;
      this.dtMindMaps = JSON.parse(JSON.stringify(list || []));
      this.$nextTick(() => {
        this._dtHydrating = false;
      });
    },
    async loadMindmapData() {
      if (!this.user || !this.user.username) return;
      if (!this.onOffline) {
        try {
          const res = await api.fetch(this.getBackupPath());
          const text =
            typeof res.content === "string"
              ? res.content
              : JSON.stringify(res.content);
          const data = JSON.parse(text);
          if (this.isValidBackup(data)) {
            this.applyBackupData(data);
            await localforage.setItem(this.getBackupCacheKey(), text);
            return;
          }
        } catch (e) {
          // 文件不存在或读取失败，走缓存兜底；绝不在此处主动覆盖服务端
        }
      }
      if (this._dtIsDestroyed) return;
      const cached = await localforage.getItem(this.getBackupCacheKey());
      if (this._dtIsDestroyed) return;
      if (cached) {
        try {
          const data = JSON.parse(cached);
          if (this.isValidBackup(data)) {
            this.applyBackupData(data);
            this.mmToast("未能读取服务器文件，当前使用本地缓存数据");
            return;
          }
        } catch (e) {
          // 缓存损坏
        }
      }
      // 服务端与本地均无备份时保持空列表，等待用户首次编辑后由 watcher 触发同步
    },
    scheduleServerSync() {
      if (this.embedded) return;
      if (!this.user || !this.user.username || this._dtIsDestroyed) return;
      if (this._dtSyncInFlight) {
        this._dtSyncRequestedDuringFlight = true;
        return;
      }
      if (this.serverSyncTimer) clearTimeout(this.serverSyncTimer);
      this.serverSyncTimer = setTimeout(() => {
        this.serverSyncTimer = null;
        this.syncToServer();
      }, 2000);
    },
    async syncToServer() {
      if (this.embedded) return;
      if (!this.user || !this.user.username || this._dtIsDestroyed) return;
      if (this._dtSyncInFlight) {
        this._dtSyncRequestedDuringFlight = true;
        return this._dtSyncInFlight;
      }
      const task = (async () => {
        try {
          const username = this.user.username;
          const backup = this.buildBackupData();
          const text = JSON.stringify(backup, null, 2);
          const path = "/files/!PDJ/user-" + username + "/PDJ-Mindmap.json";
          await localforage.setItem(username + "/PDJ-Mindmap.json", text);
          if (!this.onOffline) {
            await api.post(path, text, true);
          }
        } catch (e) {
          console.error("向服务器保存思维导图失败：" + this.getBackupPath(), e);
        }
      })();
      this._dtSyncInFlight = task;
      try {
        await task;
      } finally {
        if (this._dtSyncInFlight === task) {
          this._dtSyncInFlight = null;
        }
        if (this._dtSyncRequestedDuringFlight && !this._dtIsDestroyed) {
          this._dtSyncRequestedDuringFlight = false;
          this.scheduleServerSync();
        }
      }
    },
    mmToast(text) {
      this.msg = text;
      if (this._mmToastTimer) clearTimeout(this._mmToastTimer);
      this._mmToastTimer = setTimeout(() => {
        this.msg = "";
      }, 3000);
    },
    // ===== 复用：节点富文本编辑（仅保留思维导图相关入口） =====
    openQuestionEditor(content, x) {
      this.editAnswer = x;
      this.editingQuestionContent = content || "";
      this.showQuestionEditor = true;
      this.$nextTick(() => {
        if (this.editorQuestion) {
          this.editorQuestion.destroy();
        }
      });
    },
    saveQuestionEditor() {
      if (this.editAnswer == 31) {
        this.dtEditingContent = this.editingQuestionContent;
        this.dtSaveEdit();
        this.closeQuestionEditor();
        return;
      }
      if (this.editAnswer == 32) {
        this.dtEditingDescription = this.editingQuestionContent;
        this.dtSaveDescription();
        this.closeQuestionEditor();
        return;
      }
      if (this.editAnswer == 33) {
        this.dtEditingContent = this.editingQuestionContent;
        if (this.dtNoteNode) {
          this.dtNoteNode.content = this.dtEditingContent;
          if (
            this.dtIsQuizMode &&
            this.dtQuizCurrentNode &&
            this.dtQuizCurrentNode.quizType === "note" &&
            this.dtQuizCurrentNode.node.id === this.dtNoteNode.id
          ) {
            this.$set(
              this.dtQuizNodes[this.dtQuizCurrentIndex],
              "content",
              this.dtNoteNode.content
            );
            this.dtAllBlankAnswers = this.dtGetAllBlankAnswers();
            if (this.dtQuizCurrentNode.displayType === "choice") {
              const newOptions = this.dtGetChoiceOptions(
                this.dtQuizNodes[this.dtQuizCurrentIndex]
              );
              this.$set(
                this.dtQuizNodes[this.dtQuizCurrentIndex],
                "options",
                newOptions
              );
              if (this.dtQuizUserAnswers[this.dtQuizCurrentNode.quizId]) {
                this.$delete(
                  this.dtQuizUserAnswers,
                  this.dtQuizCurrentNode.quizId
                );
              }
            }
          }
          this.dtSaveCurrentMindMap();
        }
        this.closeQuestionEditor();
      }
    },
    closeQuestionEditor() {
      if (this.editAnswer == 31) {
        this.dtCancelEdit();
      } else if (this.editAnswer == 32) {
        this.dtCancelDescriptionEdit();
      } else if (this.editAnswer == 33) {
        this.dtCancelEdit();
      }
      this.editAnswer = 0;
      this.showQuestionEditor = false;
      this.editingQuestionContent = "";
      this.editingOriginalTextId = null;
      if (this.editorQuestion) {
        this.editorQuestion.destroy();
        this.editorQuestion = null;
      }
    },
    onCreatedQuestionEditor(editor) {
      this.editorQuestion = Object.seal(editor);
    },
    onCreated(editor) {
      this.editor = Object.seal(editor);
    },
    // 嵌入错题本时，题号链接回传题号给父组件调出对应错题；独立页面忽略
    handleLinkClick(e, node) {
      const el = e.target.closest(".link-tag");
      if (!el) return;
      if (this.embedded) {
        this.$emit("open-question", el.dataset.id);
        return;
      }
      if (node && this.dtSelectedNode !== node) return;
    },
    openImageViewer(url) {
      if (this.showImageViewer) {
        this.closeImageViewer();
        setTimeout(() => {
          this.openImage(url);
        }, 100);
      } else {
        this.openImage(url);
      }
    },
    openImage(url) {
      try {
        this.lightboxImgsFinal = url;
        this.$nextTick(() => {
          this.showImageViewer = true;
        });
      } catch (error) {
        console.error("打开图片失败:", error);
      }
    },
    closeImageViewer() {
      this.showImageViewer = false;
    },
  },
};
</script>

<style scoped>
.cancel-btn {
  padding: 8px 16px;
  background-color: #e9e3e3;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 2000;
}

.modal-content {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  position: relative;
}

.close-btn {
  position: absolute;
  top: 10px;
  right: 10px;
  font-size: 32px;
  cursor: pointer;
  color: #333;
  background: none;
  border: none;
  padding: 5px;
}

.close-btn:hover {
  color: #111;
}

.image-content .close-btn {
  top: -40px;
  right: 0;
  color: white;
  font-size: 24px;
}

.modal-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: black;
}

.subject-summary-modal .modal-body {
  padding: 16px 0;
}

.subject-summary-modal .modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  border-top: 1px solid #eee;
}

.task-modal .modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 24px;
  padding-top: 16px;
  border-top: 1px solid #eee;
}

@keyframes fade {
  0%,
  100% {
    opacity: 0;
  }
  20%,
  80% {
    opacity: 1;
  }
}

.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 2000;
}

.modal-content {
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
}

.cancel-btn {
  padding: 8px 16px;
  background-color: #95a5a6;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.cancel-btn:hover {
  background-color: #7f8c8d;
}

.save-btn {
  padding: 8px 16px;
  background-color: #27ae60;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.save-btn:hover {
  background-color: #219653;
}

.dt-home-wrapper {
  width: 100%;
  height: 100%;
  background: linear-gradient(160deg, #f0f5ff 0%, #e8f4f8 40%, #f5f0ff 100%);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  padding: 0;
  position: relative;
  overflow: hidden;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC",
    "Hiragino Sans GB", "Microsoft YaHei", sans-serif;
}

.dt-home-bg-decor {
  position: absolute;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
}

.dt-home-bg-circle {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.45;
}

.dt-home-bg-circle-1 {
  width: 500px;
  height: 500px;
  background: radial-gradient(circle, #4facfe 0%, transparent 70%);
  top: -180px;
  right: -100px;
  animation: dt-bg-float 12s ease-in-out infinite;
}

.dt-home-bg-circle-2 {
  width: 400px;
  height: 400px;
  background: radial-gradient(circle, #00f2fe 0%, transparent 70%);
  bottom: -120px;
  left: -80px;
  animation: dt-bg-float 15s ease-in-out infinite reverse;
}

.dt-home-bg-circle-3 {
  width: 300px;
  height: 300px;
  background: radial-gradient(circle, #a78bfa 0%, transparent 70%);
  top: 40%;
  left: 50%;
  transform: translateX(-50%);
  animation: dt-bg-float 10s ease-in-out infinite 3s;
}

@keyframes dt-bg-float {
  0%,
  100% {
    transform: translate(0, 0);
  }
  33% {
    transform: translate(30px, -20px);
  }
  66% {
    transform: translate(-20px, 15px);
  }
}

.dt-home-container {
  width: 720px;
  max-width: 98%;
  max-height: calc(100vh - 60px);
  background: rgba(255, 255, 255, 0.82);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-radius: 20px;
  border: 1px solid rgba(255, 255, 255, 0.6);
  padding: 40px 36px;
  box-shadow:
    0 4px 24px rgba(0, 0, 0, 0.06),
    0 1px 2px rgba(0, 0, 0, 0.04);
  overflow-y: auto;
  margin-top: 40px;
  margin-bottom: 20px;
  position: relative;
  z-index: 1;
}

.dt-home-container::-webkit-scrollbar {
  width: 5px;
}

.dt-home-container::-webkit-scrollbar-track {
  background: transparent;
}

.dt-home-container::-webkit-scrollbar-thumb {
  background: rgba(0, 0, 0, 0.12);
  border-radius: 10px;
}

.dt-home-brand {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 32px;
}

.dt-home-brand-icon {
  width: 56px;
  height: 56px;
  flex-shrink: 0;
  animation: dt-brand-pulse 3s ease-in-out infinite;
}

@keyframes dt-brand-pulse {
  0%,
  100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
}

.dt-home-brand-icon svg {
  width: 100%;
  height: 100%;
  filter: drop-shadow(0 4px 12px rgba(79, 172, 254, 0.4));
}

.dt-home-brand-text h1 {
  margin: 0;
  font-size: 26px;
  font-weight: 700;
  color: #1a1a2e;
  letter-spacing: -0.5px;
  line-height: 1.3;
}

.dt-home-brand-subtitle {
  margin: 4px 0 0;
  font-size: 14px;
  color: #8892a4;
  font-weight: 400;
  letter-spacing: 0.5px;
}

.dt-home-actions {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 32px;
}

.dt-home-btn-create {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 12px 28px;
  font-size: 15px;
  font-weight: 600;
  color: #fff;
  background: linear-gradient(135deg, #4facfe 0%, #00c6fb 100%);
  border: none;
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 4px 16px rgba(79, 172, 254, 0.35);
  white-space: nowrap;
}

.dt-home-btn-create svg {
  width: 18px;
  height: 18px;
  flex-shrink: 0;
}

.dt-home-btn-create:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(79, 172, 254, 0.45);
  background: linear-gradient(135deg, #3d9be8 0%, #00b8e8 100%);
}

.dt-home-btn-create:active {
  transform: translateY(0);
  box-shadow: 0 2px 8px rgba(79, 172, 254, 0.3);
}

.dt-home-actions-secondary {
  display: flex;
  gap: 8px;
  margin-left: auto;
}

.dt-home-btn-outline {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 10px 20px;
  font-size: 14px;
  font-weight: 500;
  color: #5a6b80;
  background: rgba(255, 255, 255, 0.7);
  border: 1px solid rgba(0, 0, 0, 0.08);
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.25s ease;
  white-space: nowrap;
}

.dt-home-btn-outline svg {
  width: 16px;
  height: 16px;
  flex-shrink: 0;
  opacity: 0.6;
}

.dt-home-btn-outline:hover {
  color: #4facfe;
  border-color: rgba(79, 172, 254, 0.3);
  background: rgba(79, 172, 254, 0.06);
  box-shadow: 0 2px 8px rgba(79, 172, 254, 0.12);
}

.dt-home-btn-outline:hover svg {
  opacity: 1;
}

.dt-home-list-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 16px;
  padding-bottom: 12px;
  border-bottom: 1px solid rgba(0, 0, 0, 0.05);
}

.dt-home-list-header h2 {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  color: #2c3e50;
}

.dt-home-list-count {
  font-size: 13px;
  color: #a0aec0;
  font-weight: 400;
}

.dt-mind-map-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.dt-mind-map-item {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 16px 18px;
  background: rgba(255, 255, 255, 0.7);
  border: 1px solid rgba(0, 0, 0, 0.04);
  border-radius: 14px;
  cursor: pointer;
  transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

.dt-mind-map-item::before {
  content: "";
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 3px;
  background: linear-gradient(180deg, #4facfe, #00f2fe);
  border-radius: 0 2px 2px 0;
  opacity: 0;
  transition: opacity 0.25s ease;
}

.dt-mind-map-item:hover {
  background: rgba(255, 255, 255, 0.95);
  border-color: rgba(79, 172, 254, 0.15);
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.06);
  transform: translateX(4px);
}

.dt-mind-map-item:hover::before {
  opacity: 1;
}

.dt-mind-map-item:active {
  transform: translateX(2px);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
}

.dt-mind-map-item-highlight {
  background: rgba(79, 172, 254, 0.08);
  border-color: rgba(79, 172, 254, 0.2);
  box-shadow:
    0 0 0 2px rgba(79, 172, 254, 0.15),
    0 4px 16px rgba(79, 172, 254, 0.1);
  animation: dt-highlight-pulse 0.6s ease-out;
}

.dt-mind-map-item-highlight::before {
  opacity: 1;
}

@keyframes dt-highlight-pulse {
  0% {
    box-shadow: 0 0 0 0 rgba(79, 172, 254, 0.4);
  }
  100% {
    box-shadow:
      0 0 0 2px rgba(79, 172, 254, 0.15),
      0 4px 16px rgba(79, 172, 254, 0.1);
  }
}

.dt-mind-map-item-icon {
  width: 44px;
  height: 44px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #eef6ff 0%, #e0f4ff 100%);
  border-radius: 12px;
  color: #4facfe;
  transition: all 0.25s ease;
}

.dt-mind-map-item:hover .dt-mind-map-item-icon {
  background: linear-gradient(135deg, #4facfe 0%, #00c6fb 100%);
  color: #fff;
  box-shadow: 0 4px 12px rgba(79, 172, 254, 0.3);
}

.dt-mind-map-item-icon svg {
  width: 24px;
  height: 24px;
}

.dt-mind-map-info {
  flex: 1;
  overflow: hidden;
  min-width: 0;
}

.dt-mind-map-info h3 {
  margin: 0 0 6px;
  font-size: 15px;
  font-weight: 600;
  color: #1a202c;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  line-height: 1.4;
}

.dt-mind-map-meta {
  display: flex;
  align-items: center;
  gap: 0;
  font-size: 13px;
  color: #8892a4;
}

.dt-meta-item {
  display: inline-flex;
  align-items: center;
  gap: 5px;
}

.dt-meta-item svg {
  opacity: 0.5;
  flex-shrink: 0;
}

.dt-meta-divider {
  width: 1px;
  height: 12px;
  background: rgba(0, 0, 0, 0.08);
  margin: 0 10px;
}

.dt-mind-map-item-actions {
  display: flex;
  align-items: center;
  gap: 6px;
  opacity: 0;
  transform: translateX(8px);
  transition: all 0.25s ease;
}

.dt-mind-map-item:hover .dt-mind-map-item-actions {
  opacity: 1;
  transform: translateX(0);
}

.dt-home-item-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.2s ease;
  flex-shrink: 0;
}

.dt-home-item-btn svg {
  width: 16px;
  height: 16px;
}

.dt-home-item-btn-delete {
  background: rgba(245, 101, 101, 0.06);
  color: #f56565;
}

.dt-home-item-btn-delete:hover {
  background: linear-gradient(135deg, #f56565 0%, #fc8181 100%);
  color: #fff;
  box-shadow: 0 2px 8px rgba(245, 101, 101, 0.3);
}

.dt-home-empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 48px 20px 36px;
  animation: dt-empty-fade-in 0.6s ease;
}

@keyframes dt-empty-fade-in {
  from {
    opacity: 0;
    transform: translateY(12px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.dt-home-empty-icon {
  width: 120px;
  height: 120px;
  margin-bottom: 20px;
  animation: dt-empty-bob 4s ease-in-out infinite;
}

@keyframes dt-empty-bob {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-8px);
  }
}

.dt-home-empty-icon svg {
  width: 100%;
  height: 100%;
}

.dt-home-empty h3 {
  margin: 0 0 8px;
  font-size: 17px;
  font-weight: 600;
  color: #2c3e50;
}

.dt-home-empty p {
  margin: 0;
  font-size: 14px;
  color: #a0aec0;
  text-align: center;
  line-height: 1.6;
}

.dt-home-footer {
  position: relative;
  z-index: 1;
  font-size: 12px;
  color: rgba(0, 0, 0, 0.2);
  padding: 16px 0;
  letter-spacing: 0.5px;
}

@media screen and (max-width: 600px) {
  .dt-home-wrapper {
    justify-content: flex-start;
  }

  .dt-home-bg-circle-1 {
    width: 280px;
    height: 280px;
    top: -100px;
    right: -60px;
    filter: blur(60px);
  }

  .dt-home-bg-circle-2 {
    width: 220px;
    height: 220px;
    bottom: -60px;
    left: -40px;
    filter: blur(60px);
  }

  .dt-home-bg-circle-3 {
    width: 180px;
    height: 180px;
    filter: blur(50px);
  }

  .dt-home-container {
    max-width: 96%;
    padding: 16px 8px;
    border-radius: 16px;
    margin-top: 20px;
    margin-bottom: 12px;
    max-height: calc(100vh - 40px);
  }

  .dt-home-brand {
    gap: 12px;
    margin-bottom: 20px;
  }

  .dt-home-brand-icon {
    width: 44px;
    height: 44px;
  }

  .dt-home-brand-text h1 {
    font-size: 20px;
    letter-spacing: -0.3px;
  }

  .dt-home-brand-subtitle {
    font-size: 12px;
    margin-top: 2px;
  }

  .dt-home-actions {
    flex-wrap: wrap;
    gap: 10px;
    margin-bottom: 24px;
  }

  .dt-home-btn-create {
    flex: 1 1 100%;
    justify-content: center;
    padding: 12px 20px;
    font-size: 15px;
    border-radius: 12px;
  }

  .dt-home-actions-secondary {
    flex: 1 1 100%;
    margin-left: 0;
  }

  .dt-home-btn-outline {
    flex: 1;
    justify-content: center;
    padding: 10px 12px;
    font-size: 13px;
  }

  .dt-home-list-header {
    margin-bottom: 12px;
    padding-bottom: 10px;
  }

  .dt-home-list-header h2 {
    font-size: 15px;
  }

  .dt-home-list-count {
    font-size: 12px;
  }

  .dt-mind-map-item {
    gap: 12px;
    padding: 14px 14px;
    border-radius: 12px;
  }

  .dt-mind-map-item:hover {
    transform: none;
  }

  .dt-mind-map-item:active {
    transform: none;
    background: rgba(79, 172, 254, 0.06);
  }

  .dt-mind-map-item-icon {
    width: 40px;
    height: 40px;
    border-radius: 10px;
  }

  .dt-mind-map-item-icon svg {
    width: 20px;
    height: 20px;
  }

  .dt-mind-map-info h3 {
    font-size: 14px;
    margin-bottom: 4px;
  }

  .dt-mind-map-meta {
    font-size: 12px;
  }

  .dt-meta-divider {
    margin: 0 8px;
  }

  .dt-mind-map-item-actions {
    opacity: 1;
    transform: none;
  }

  .dt-home-item-btn {
    width: 32px;
    height: 32px;
  }

  .dt-home-empty {
    padding: 32px 16px 24px;
  }

  .dt-home-empty-icon {
    width: 90px;
    height: 90px;
    margin-bottom: 16px;
  }

  .dt-home-empty h3 {
    font-size: 15px;
  }

  .dt-home-empty p {
    font-size: 13px;
  }

  .dt-home-footer {
    font-size: 11px;
    padding: 12px 0;
  }
}

@media screen and (max-width: 360px) {
  .dt-home-container {
    padding: 18px 14px;
    border-radius: 14px;
  }

  .dt-home-brand-icon {
    width: 38px;
    height: 38px;
  }

  .dt-home-brand-text h1 {
    font-size: 18px;
  }

  .dt-home-brand-subtitle {
    font-size: 11px;
  }

  .dt-mind-map-item {
    gap: 10px;
    padding: 12px 12px;
  }

  .dt-mind-map-item-icon {
    width: 36px;
    height: 36px;
    border-radius: 8px;
  }
}

.dt-empty-hint {
  text-align: center;
  color: #999;
  padding: 40px 0;
}

.dt-mind-map-wrapper {
  width: 100%;
  height: 100vh;
  background-color: #f5f5f5;
  position: fixed;
  top: 0;
  left: 0;
  z-index: 1;
}

.dt-toolbar {
  position: fixed;
  top: 5px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 100;
  display: flex;
  height: 4em;
  align-items: center;
  gap: 0;
  padding: 6px 12px;
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
  overflow-x: auto;
  user-select: none;
  max-width: calc(100% - 40px);
}

.dt-toolbar::-webkit-scrollbar {
  height: 4px;
}

.dt-toolbar::-webkit-scrollbar-track {
  background: transparent;
}

.dt-toolbar::-webkit-scrollbar-thumb {
  background: rgba(0, 0, 0, 0.15);
  border-radius: 2px;
}

.dt-toolbar::-webkit-scrollbar-thumb:hover {
  background: rgba(0, 0, 0, 0.25);
}

.dt-mastery-controls {
  display: flex;
  align-items: center;
  gap: 4px;
}

.dt-mastery-level {
  font-size: 14px;
  font-weight: 600;
  color: #409eff;
  min-width: 20px;
  text-align: center;
  user-select: none;
}

.dt-quiz-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  z-index: 1000;
  display: flex;
  flex-direction: column;
  backdrop-filter: blur(4px);
}

.dt-quiz-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 20px;
  background: rgba(255, 255, 255, 0.95);
  border-bottom: 1px solid #e4e7ed;
}

.dt-quiz-mastery-info {
  font-size: 15px;
  color: #606266;
  display: flex;
  align-items: center;
}

.dt-quiz-mastery-level {
  font-size: 20px;
  font-weight: 600;
  color: #409eff;
  min-width: 24px;
  text-align: center;
  user-select: none;
  margin: 0 4px;
}

@keyframes dtMasteryPop {
  0% {
    transform: scale(1);
    color: #409eff;
  }
  50% {
    transform: scale(1.5);
    color: #67c23a;
  }
  100% {
    transform: scale(1);
    color: #409eff;
  }
}

@keyframes dtMasteryShake {
  0% {
    transform: scale(1) rotate(0deg);
    color: #409eff;
  }
  20% {
    transform: scale(1.3) rotate(-10deg);
    color: #f56c6c;
  }
  40% {
    transform: scale(1.1) rotate(10deg);
    color: #f56c6c;
  }
  60% {
    transform: scale(1.2) rotate(-5deg);
    color: #f56c6c;
  }
  80% {
    transform: scale(1.1) rotate(5deg);
    color: #f56c6c;
  }
  100% {
    transform: scale(1) rotate(0deg);
    color: #409eff;
  }
}

.dt-mastery-correct {
  display: inline-block;
  animation: dtMasteryPop 0.6s ease-out;
}

.dt-mastery-wrong {
  display: inline-block;
  animation: dtMasteryShake 0.6s ease-out;
}

.dt-quiz-content-area {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 8px 8px 0 8px;
  overflow-y: auto;
}

.dt-quiz-progress {
  font-size: 14px;
  color: white;
  margin-bottom: 6px;
}

.dt-quiz-favorite-star {
  font-size: 18px;
  color: #ffd700;
  cursor: pointer;
  user-select: none;
  margin-bottom: 6px;
  line-height: 1;
}

.dt-quiz-node-id {
  font-size: 14px;
  color: #ffffff;
  margin-bottom: 6px;
  font-weight: 500;
  text-align: left;
}

.dt-quiz-content {
  background: #e6ffef;
  border-radius: 12px;
  padding: 16px 16px;
  max-width: 800px;
  width: 100%;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  overflow-y: auto;
  height: 100%;
  margin-bottom: 0.5em;
}

.dt-quiz-content-text {
  font-size: 20px;
  line-height: 1.8;
  color: #303133;
}

.dt-quiz-no-blank {
  color: #ffffff;
  font-size: 16px;
}

.dt-quiz-options {
  width: 100%;
  max-width: 800px;
  height: 40vh;
  overflow-y: auto;
}

.dt-quiz-option {
  background: white;
  border: 2px solid #e4e7ed;
  border-radius: 8px;
  padding: 6px 20px;
  margin-bottom: 6px;
  cursor: pointer;
  display: flex;
  align-items: flex-start;
}

.dt-quiz-option-selected {
  border-color: #409eff;
  background: #ecf5ff;
}

.dt-quiz-option-correct {
  border-color: #67c23a;
  background: #67c23a;
  color: #ffffff;
}

.dt-quiz-option-correct .dt-quiz-option-label,
.dt-quiz-option-correct .dt-quiz-option-text {
  color: #ffffff;
}

.dt-quiz-option-wrong {
  border-color: #f56c6c;
  background: #f56c6c;
  color: #ffffff;
}

.dt-quiz-option-wrong .dt-quiz-option-label,
.dt-quiz-option-wrong .dt-quiz-option-text {
  color: #ffffff;
}

.dt-quiz-option-correct-border {
  border-color: #67c23a;
  background: springgreen;
}

.dt-quiz-option-correct-border .dt-quiz-option-label,
.dt-quiz-option-correct-border .dt-quiz-option-text {
  color: #000000;
}

.dt-quiz-option-label {
  font-weight: bold;
  margin-right: 12px;
  color: #606266;
  min-width: 24px;
}

.dt-quiz-option-text {
  color: #303133;
  line-height: 1.5;
}

.dt-quiz-description {
  margin-top: 16px;
  padding: 12px 16px;
  background: #f5f7fa;
  border-radius: 6px;
  border-left: 3px solid #409eff;
}

.dt-quiz-desc-label {
  font-weight: bold;
  color: #409eff;
  margin-bottom: 8px;
}

.dt-quiz-desc-content {
  color: #606266;
  line-height: 1.6;
}

.dt-quiz-bottom-bar {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 16px 0;
  background: rgba(255, 255, 255, 0.95);
  border-top: 1px solid #e4e7ed;
}

.dt-quiz-nav-btn {
  min-width: 80px;
  font-size: 14px;
}

.dt-quiz-toggle-btn {
  min-width: 100px;
  font-size: 14px;
}

.dt-quiz-result-buttons {
  display: flex;
  gap: 24px;
}

.dt-quiz-know-btn {
  min-width: 80px;
  font-size: 16px;
  background: #67c23a !important;
  color: white !important;
  border-color: #67c23a !important;
}

.dt-quiz-know-btn:hover:not(:disabled) {
  background: #5daf34 !important;
  border-color: #5daf34 !important;
  box-shadow: 0 2px 8px rgba(103, 194, 58, 0.35) !important;
}

.dt-quiz-dontknow-btn {
  min-width: 80px;
  font-size: 16px;
  background: #f56c6c !important;
  color: white !important;
  border-color: #f56c6c !important;
}

.dt-quiz-dontknow-btn:hover:not(:disabled) {
  background: #dd6161 !important;
  border-color: #dd6161 !important;
  box-shadow: 0 2px 8px rgba(245, 108, 108, 0.35) !important;
}

.dt-history-controls {
  display: flex;
  align-items: center;
  gap: 5px;
}

.dt-btn-group {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 0 10px;
  position: relative;
}

.dt-btn-group:not(:last-child)::after {
  content: "";
  position: absolute;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 1px;
  height: 20px;
  background-color: #e4e7ed;
}

.dt-btn-group:first-child {
  padding-left: 0;
}

.dt-btn-group:last-child {
  padding-right: 0;
}

.dt-btn-group:last-child::after {
  display: none;
}

.dt-history-controls .dt-btn:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}

.dt-mastery-level {
  font-size: 14px;
  color: #333;
  min-width: 30px;
  text-align: center;
  font-weight: bold;
  color: #409eff;
}

.dt-cursor-pointer {
  cursor: pointer;
}

.dt-mind-map-title {
  font-size: 18px;
  color: #333;
  cursor: pointer;
  padding: 8px 16px;
  margin: 0;
}

.dt-mind-map-title:hover {
  color: #409eff;
}

.dt-name-input {
  font-size: 18px;
  padding: 8px 16px;
  border: 2px solid #409eff;
  border-radius: 4px;
  outline: none;
  width: 200px;
}

.dt-btn {
  padding: 6px 10px;
  font-size: 16px;
  background-color: #fff;
  color: #409eff;
  border: 1px solid #409eff;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s ease;
  white-space: nowrap;
  flex-shrink: 0;
  line-height: 1;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 32px;
  height: 32px;
  box-shadow: 0 1px 2px rgba(64, 158, 255, 0.08);
}

.dt-btn:hover:not(:disabled) {
  border-color: #409eff;
  transform: translateY(-1px);
  box-shadow: 0 2px 8px rgba(64, 158, 255, 0.35);
}

.dt-btn:active:not(:disabled) {
  transform: translateY(0);
}

.dt-btn:disabled {
  background-color: #b6c0bc;
  color: white !important;
  border-color: #ebeef5 !important;
  cursor: not-allowed;
  opacity: 0.35;
  box-shadow: none;
}

.dt-btn-small {
  padding: 0;
  font-size: 32px;
  height: 42px;
  width: 42px;
}

.dt-btn-primary {
  background-color: #409eff;
  color: white;
}

.dt-btn-secondary {
  background-color: #409eff;
  color: white;
}

.dt-btn-secondary:hover {
  background-color: #409eff;
}

.dt-btn-back {
  background-color: springgreen;
  color: white;
}

.dt-btn-back:hover {
  background-color: #00cc6a;
}

.dt-mind-map-name-bar {
  position: fixed;
  top: 4.8em;
  left: 5px;
  z-index: 99;
}

/* 导航栏录音按钮：复用 AudioClips，视觉与相邻 dt-btn 统一 */
.dt-toolbar-recorder {
  display: inline-flex;
  align-items: center;
  vertical-align: middle;
  flex-shrink: 0;
}

.audio-clips.dt-toolbar-recorder::v-deep .audio-mic-btn {
  width: 42px;
  height: 42px;
  padding: 0;
  line-height: 1;
  flex-shrink: 0;
  border: 1px solid #409eff;
  border-radius: 8px;
  background: #fff;
  color: #409eff;
}

.audio-clips.dt-toolbar-recorder::v-deep .audio-mic-btn:hover {
  background: #ecf5ff;
}

.audio-clips.dt-toolbar-recorder::v-deep .audio-mic-btn .material-icons {
  font-size: 32px;
}

.audio-clips.dt-toolbar-recorder::v-deep .audio-mic-btn.is-recording {
  background: #e53935;
  border-color: #e53935;
  color: #fff;
}

.dt-toolbar-recorder.is-disabled {
  opacity: 0.45;
}

.dt-theme-dark .audio-clips.dt-toolbar-recorder::v-deep .audio-mic-btn {
  background: black;
  border: none;
  color: #1296db;
  box-shadow: 0 2px 6px rgba(64, 158, 255, 0.25);
}

.dt-theme-dark .audio-clips.dt-toolbar-recorder::v-deep .audio-mic-btn:hover {
  background: skyblue;
  color: #fff;
}

.dt-theme-dark
  .audio-clips.dt-toolbar-recorder::v-deep
  .audio-mic-btn.is-recording {
  background: #e53935;
  color: #fff;
  box-shadow: none;
}

/* 录音中提示，显示在导航栏下方，避免挤坏按钮图标 */
.dt-recording-hint {
  position: fixed;
  top: calc(4em + 12px);
  left: 50%;
  transform: translateX(-50%);
  z-index: 100;
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 3px 10px;
  border-radius: 12px;
  background: rgba(229, 57, 53, 0.9);
  color: #fff;
  font-size: 13px;
  white-space: nowrap;
  pointer-events: none;
  user-select: none;
  animation: dt-recording-blink 1.2s ease-in-out infinite;
}

.dt-recording-hint .material-icons {
  font-size: 14px;
}

@keyframes dt-recording-blink {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}

/* 节点上边框的录音条，与下边框的标签/收藏位置对称 */
.dt-node-audios {
  position: absolute;
  left: 50%;
  bottom: 100%;
  margin-bottom: 1px;
  display: flex;
  flex-wrap: nowrap;
  align-items: center;
  gap: 3px;
  z-index: 10;
  pointer-events: auto;
  overflow-x: auto;
  max-width: 100%;
  transform: translateX(-50%);
  user-select: none;
}

.dt-node-audios::-webkit-scrollbar {
  height: 3px;
}

.dt-node-audios::-webkit-scrollbar-thumb {
  background-color: #c1c1c1;
  border-radius: 2px;
}

.dt-node-audios::v-deep .audio-clips {
  flex-wrap: nowrap;
  gap: 3px;
}

.dt-node-audios::v-deep .audio-clips .audio-clip {
  padding: 0 1px 0 4px;
  border: 1px solid #91d5ff;
  border-radius: 3px;
  background-color: #e6f7ff;
  color: #1890ff;
  font-size: 10px;
  line-height: 1.3;
  flex-shrink: 0;
}

.dt-node-audios::v-deep .audio-clips .audio-clip.is-playing {
  border-color: #67c23a;
  background-color: #f0f9eb;
  color: #529b2e;
}

.dt-node-audios::v-deep .audio-clips .audio-clip-name .material-icons,
.dt-node-audios::v-deep .audio-clips .audio-clip-delete .material-icons {
  font-size: 12px;
}

.dt-node-audios.dt-note-audios {
  position: static;
  left: auto;
  bottom: auto;
  margin: 0 0 6px;
  transform: none;
  flex: 0 0 auto;
}

.dt-mind-map-title {
  font-size: 20px;
  font-weight: bold;
  color: steelblue;
  cursor: pointer;
  padding: 4px 8px;
  border-radius: 4px;
  border: 1px solid #409eff;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  display: inline-block;
}

.dt-mind-map-title:hover {
  border-color: #409eff;
  background-color: #ecf5ff;
}

.dt-mind-map-title-input {
  font-size: 16px;
  font-weight: bold;
  color: #333;
  padding: 4px 8px;
  border: 1px solid #409eff;
  border-radius: 4px;
  outline: none;
  background-color: #ecf5ff;
  max-width: 300px;
}

.dt-btn-danger {
  background-color: red;
  color: white;
}

.dt-btn-danger:hover {
  background-color: #f78989;
}

.dt-mind-map-container {
  width: 100%;
  height: 100%;
  position: relative;
  overflow: hidden;
  cursor: grab;
  will-change: transform;
  outline: none;
}

.dt-mind-map-container:active {
  cursor: grabbing;
}

.dt-note-panel {
  position: fixed;
  left: 10px;
  min-width: 80px;
  background-color: rgba(255, 255, 255, 0.95);
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
  padding: 8px;
  z-index: 100;
  transition:
    width 0.2s,
    height 0.2s;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.dt-note-panel.dt-note-panel-collapsed {
  width: 20px;
  min-width: 20px;
  height: auto !important;
  padding: 4px;
}

.dt-note-panel-header {
  font-size: 13px;
  font-weight: bold;
  color: #666;
  padding-bottom: 6px;
  border-bottom: 1px solid #eee;
  margin-bottom: 6px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.dt-note-panel-collapsed .dt-note-panel-header {
  border-bottom: none;
  margin-bottom: 0;
  justify-content: center;
}

.dt-note-panel-toggle {
  cursor: pointer;
  color: #409eff;
  font-size: 14px;
  padding: 2px 4px;
  border-radius: 4px;
}

.dt-note-panel-toggle:hover {
  background-color: #e6f7ff;
}

.dt-note-panel .dt-node-content {
  flex: 1;
  width: 100%;
  height: auto;
  justify-content: flex-start;
  align-items: flex-start;
  overflow-y: auto;
  user-select: text;
  background-color: rgba(255, 255, 255, 0.6);
  box-sizing: border-box;
}

.dt-note-panel .dt-node-content span {
  display: block;
  white-space: pre-wrap;
  word-break: break-word;
}

.dt-note-panel .dt-node-content::-webkit-scrollbar {
  width: 6px;
}

.dt-note-panel .dt-node-content::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 3px;
}

.dt-note-panel .dt-node-content::-webkit-scrollbar-thumb {
  background: #c1c1c1;
  border-radius: 3px;
}

.dt-outline-container {
  position: absolute;
  top: 108px;
  left: 0px;
  right: 0px;
  bottom: 20px;
  overflow-y: auto;
  overflow-x: hidden;
  padding: 0px 5px;
  margin: 5px 0;
  z-index: 10;
  box-sizing: border-box;
}

.dt-outline-node {
  border-radius: 6px;
  padding: 8px 12px;
  margin-bottom: 4px;
  cursor: pointer;
  transition: all 0.2s ease;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
}

.dt-outline-node-header {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 14px;
}

.dt-outline-toggle {
  font-size: 10px;
  cursor: pointer;
  transition: transform 0.2s ease;
  width: 16px;
  height: 16px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.dt-outline-bullet {
  font-size: 10px;
  width: 16px;
  height: 16px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.dt-outline-level-number {
  font-size: 12px;
  padding: 2px 8px;
  border-radius: 4px;
  margin-right: 8px;
  font-weight: 500;
  flex-shrink: 0;
}

.dt-outline-node-text {
  font-size: 14px;
  word-break: break-all;
  overflow-y: auto;
  max-height: 168px;
  min-height: 18px;
  flex-grow: 1;
  white-space: pre-wrap;
}

.dt-outline-root-text {
  font-weight: bold;
  font-size: 16px;
}

.dt-outline-favorite {
  color: #e6a23c;
  font-size: 14px;
  margin-right: 4px;
  flex-shrink: 0;
}

.dt-outline-tags {
  display: inline-flex;
  flex-wrap: wrap;
  gap: 3px;
  margin-right: 6px;
}

.dt-outline-tag {
  display: inline-block;
  padding: 0px 4px;
  background-color: #e6f7ff;
  color: #1890ff;
  border: 1px solid #91d5ff;
  border-radius: 3px;
  font-size: 10px;
  line-height: 1.3;
  white-space: nowrap;
}

.dt-outline-meta {
  margin-top: 6px;
  padding: 8px 12px;
  border-radius: 6px;
  font-size: 13px;
  cursor: pointer;
}

.dt-outline-meta:hover {
  background-color: #e8f5e9;
}

.dt-outline-meta-selected {
  background-color: #c8e6c9 !important;
  outline: 1px solid #66bb6a;
}

.dt-outline-comment {
  background-color: #fff7e6;
  border-left: 3px solid #e6a23c;
  margin-left: 1.5em;
  max-height: 128px;
  overflow-y: auto;
}

.dt-outline-attachment {
  background-color: #f0f9eb;
  border-left: 3px solid #67c23a;
  margin-left: 1.5em;
}

.dt-outline-meta-label {
  color: #888;
  font-weight: 600;
  margin-right: 6px;
}

.dt-outline-meta-text {
  color: #555;
  word-break: break-all;
}

.dt-canvas {
  position: relative;
  min-width: 100%;
  min-height: 100%;
  user-select: none;
}

.dt-lines-layer {
  position: absolute;
  top: 0;
  left: 0;
  pointer-events: none;
}

.dt-node {
  position: absolute;
  cursor: pointer;
}

.dt-description-icon {
  position: absolute;
  top: -8px;
  left: -8px;
  width: 18px;
  height: 18px;
  background-color: #409eff;
  color: #ffd700;
  border: 2px solid #409eff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: bold;
  cursor: pointer;
  z-index: 20;
  transition: all 0.3s;
}

.dt-description-icon:hover {
  background-color: #66b1ff;
  transform: scale(1.005);
}

.dt-child-count-icon {
  position: absolute;
  right: -8px;
  top: 50%;
  transform: translateY(-50%);
  width: 18px;
  height: 18px;
  background-color: #409eff;
  color: #ffd700;
  border: 2px solid #409eff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: bold;
  cursor: pointer;
  z-index: 20;
  transition: all 0.3s;
}

.dt-child-count-icon:hover {
  background-color: #66b1ff;
  transform: translateY(-50%) scale(1.01);
}

.dt-child-line {
  display: inline-block;
  width: 8px;
  height: 2px;
  background-color: #ffd700;
  border-radius: 1px;
}

.dt-child-count-icon.dt-has-collapsed-children {
  color: #ffd700;
  border-color: #409eff;
}

.dt-child-count-icon.dt-has-collapsed-children:hover {
  background-color: #66b1ff;
}

.dt-child-count-icon.dt-vertical {
  right: auto;
  top: auto;
  bottom: -8px;
  left: 50%;
  transform: translateX(-50%);
}

.dt-child-count-icon.dt-vertical:hover {
  transform: translateX(-50%) scale(1.1);
}

.dt-child-count-icon.dt-child-count-icon-left {
  right: auto;
  left: -8px;
}

.dt-child-count-icon.dt-child-count-icon-left:hover {
  transform: translateY(-50%) scale(1.01);
}

.dt-resize-handle {
  position: absolute;
  right: -8px;
  bottom: -8px;
  width: 18px;
  height: 18px;
  background-color: transparent;
  color: transparent;
  border: 2px solid transparent;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: nwse-resize;
  z-index: 20;
  user-select: none;
  transition: all 0.3s;
}

.dt-resize-handle:hover {
  background-color: rgba(64, 158, 255, 0.3);
  transform: scale(1.005);
}

.dt-drag-handle {
  position: absolute;
  right: -8px;
  top: -8px;
  width: 18px;
  height: 18px;
  background-color: transparent;
  color: transparent;
  border: 2px solid transparent;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: move;
  z-index: 20;
  user-select: none;
  transition: all 0.3s;
}

.dt-drag-handle:hover {
  background-color: rgba(64, 158, 255, 0.3);
  transform: scale(1.005);
}

.dt-node-content.dt-target-node {
  background-color: #e6f7ff;
  border-color: #1890ff;
  border-width: 3px;
  transform: scale(1.005);
  box-shadow: 0 0 12px rgba(24, 144, 255, 0.4);
}

.dt-drop-indicator {
  position: absolute;
  pointer-events: none;
  z-index: 10;
}

.dt-drop-indicator-horizontal {
  left: 0;
  right: 0;
  top: 50%;
  height: 0;
  border-top: 3px dashed #000;
}

.dt-drop-indicator-vertical {
  top: 0;
  bottom: 0;
  left: 50%;
  width: 0;
  border-left: 3px dashed #000;
}

.dt-node-content {
  width: 100%;
  height: 100%;
  background-color: #fff;
  border: 2px solid #409eff;
  border-radius: 8px;
  font-size: 14px;
  color: #333;
  user-select: none;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  padding: 8px 12px;
  overflow: hidden;
  position: relative;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: center;
}

.dt-node-content-text {
  color: #333;
  line-height: 1.5;
  text-align: justify;
}

.dt-node-favorite-star {
  color: #409eff;
  font-size: 12px;
  flex-shrink: 0;
  line-height: 1.3;
}

.dt-node-content.dt-tag-highlight {
  background: #409eff !important;
  border-color: #409eff !important;
}

.dt-node-content.dt-tag-highlight .dt-blank {
  border-bottom-color: rgba(255, 255, 255, 0.6);
}

.dt-node-content.dt-tag-highlight .dt-blank-show {
  color: #fff;
}

.dt-node-content > span {
  position: relative;
  z-index: 1;
}

.dt-node-content span {
  display: block;
  word-break: break-word;
  white-space: pre-wrap;
}

.dt-node-content .dt-blank {
  display: inline-block;
  word-break: normal;
  white-space: nowrap;
}

.dt-node-content.dt-scrollable {
  overflow-y: auto;
  overflow-x: hidden;
  align-items: flex-start;
  justify-content: flex-start;
}

.dt-node-content.dt-scrollable::-webkit-scrollbar {
  width: 6px;
}

.dt-node-content.dt-scrollable::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 3px;
}

.dt-node-content.dt-scrollable::-webkit-scrollbar-thumb {
  background: #c1c1c1;
  border-radius: 3px;
}

.dt-node-content.dt-scrollable::-webkit-scrollbar-thumb:hover {
  background: #a8a8a8;
}

.dt-node-content:hover {
  background-color: #f0f2f5;
  box-shadow:
    0 0 4px #8c8c8c,
    0 0 12px #666666,
    0 0 20px rgba(100, 100, 100, 0.3);
}

.dt-node-content.dt-selected:hover {
  box-shadow:
    0 0 5px #0099ff,
    0 0 15px #0099ff,
    0 0 25px rgba(0, 153, 255, 0.5);
}

.dt-node-content.dt-selected {
  outline: 2px dashed #4caf50;
  outline-offset: 2px;
}

.dt-node-content.dt-root {
  background-color: navy;
  color: #fff;
}

.dt-edit-modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.dt-edit-modal-content {
  background-color: #fff;
  padding: 10px;
  border-radius: 8px;
  width: 1000px;
  max-width: 100%;
  height: 95vh;
  display: flex;
  flex-direction: column;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.dt-edit-modal-content h3 {
  margin: 0 0 15px 0;
  font-size: 16px;
  color: #333;
}

.dt-edit-modal-buttons {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 15px;
}

.dt-attachment-icon {
  position: absolute;
  bottom: -8px;
  left: -8px;
  width: 18px;
  height: 18px;
  background-color: #409eff;
  color: #ffd700;
  border: 2px solid #409eff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  cursor: pointer;
  z-index: 20;
  transition: all 0.3s;
}

.dt-attachment-icon:hover {
  background-color: #66b1ff;
  transform: scale(1.005);
}

.dt-modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 15px;
}

.dt-modal-header h3 {
  margin: 0;
}

.dt-attachment-list {
  max-height: 300px;
  overflow-y: auto;
}

.dt-description-view-content {
  flex: 1;
  overflow-y: auto;
  padding: 10px;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  cursor: pointer;
}

.dt-description-view-content:hover {
  border-color: #999;
}

.dt-attachment-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px;
  border-bottom: 1px solid #f0f0f0;
}

.dt-attachment-item:last-child {
  border-bottom: none;
}

.dt-attachment-name {
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  font-size: 14px;
  color: #333;
}

.dt-file-input {
  display: none;
}

.dt-summary-node {
  position: absolute;
  cursor: pointer;
  z-index: 10;
}

.dt-summary-content {
  background-color: rgba(230, 162, 60, 0.1);
  border: 2px solid #e6a23c;
  border-radius: 6px;
  padding: 4px 10px;
  font-size: 12px;
  color: #e6a23c;
  white-space: normal;
  word-break: break-all;
  user-select: none;
  overflow: auto;
  height: 100%;
  box-sizing: border-box;
}

.dt-summary-text {
  display: block;
  white-space: pre-wrap;
  word-break: break-word;
}

.dt-summary-node.dt-selected .dt-summary-content {
  border-color: #409eff;
  background-color: rgba(64, 158, 255, 0.1);
  box-shadow: 0 0 0 2px rgba(64, 158, 255, 0.3);
}

.dt-summary-hint {
  color: #909399;
  font-size: 12px;
  margin: 0 0 10px 0;
}

.dt-summary-info {
  margin-bottom: 10px;
}

.dt-summary-info-item {
  display: flex;
  align-items: center;
  margin-bottom: 6px;
  font-size: 13px;
}

.dt-summary-info-item label {
  font-weight: bold;
  margin-right: 8px;
  white-space: nowrap;
}

.dt-summary-select {
  flex: 1;
  padding: 4px 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 13px;
  max-width: 250px;
}

.dt-summary-textarea {
  width: 100%;
  min-height: 60px;
  padding: 8px 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 13px;
  resize: vertical;
  box-sizing: border-box;
  flex-grow: 1;
}

.dt-summary-textarea:focus {
  border-color: #409eff;
  outline: none;
}

.dt-settings-form {
  margin-bottom: 15px;
}

.dt-settings-item {
  display: flex;
  align-items: center;
  margin-bottom: 12px;
}

.dt-settings-item:last-child {
  margin-bottom: 0;
}

.dt-settings-item label {
  width: 120px;
  font-size: 14px;
  color: #666;
}

.dt-settings-input {
  flex: 1;
  padding: 6px 10px;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  font-size: 14px;
  outline: none;
}

.dt-settings-divider {
  height: 1px;
  background-color: #eee;
  margin: 16px 0;
}

.dt-settings-range {
  flex: 1;
  height: 6px;
  border-radius: 3px;
  background-color: #e4e7ed;
  outline: none;
  -webkit-appearance: none;
  appearance: none;
}

.dt-settings-range::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background-color: #409eff;
  cursor: pointer;
  border: 2px solid #fff;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.dt-settings-range::-moz-range-thumb {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background-color: #409eff;
  cursor: pointer;
  border: 2px solid #fff;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.dt-settings-input:focus {
  border-color: #409eff;
}

.dt-settings-unit {
  margin-left: 8px;
  font-size: 14px;
  color: #666;
}

.dt-settings-tips {
  background-color: #f5f7fa;
  border-left: 4px solid #409eff;
  padding: 10px 12px;
  margin-bottom: 15px;
  font-size: 13px;
  color: #666;
  line-height: 1.5;
}

.dt-export-options {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 15px;
}

.dt-export-item {
  display: flex;
  align-items: center;
  padding: 15px;
  border: 2px solid #e4e7ed;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
}

.dt-export-item:hover {
  border-color: #409eff;
  background-color: #ecf5ff;
}

.dt-export-icon {
  font-size: 32px;
  margin-right: 15px;
  width: 40px;
  text-align: center;
}

.dt-export-info h4 {
  margin: 0 0 5px 0;
  font-size: 16px;
  color: #333;
}

.dt-export-info p {
  margin: 0;
  font-size: 13px;
  color: #666;
}

.dt-import-warning {
  background-color: #fff7e6;
  border-left: 4px solid #e6a23c;
  padding: 10px 12px;
  margin-bottom: 15px;
  font-size: 13px;
  color: #ad8b3c;
  line-height: 1.5;
}

.dt-import-options {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 15px;
}

.dt-import-item {
  display: flex;
  align-items: center;
  padding: 15px;
  border: 2px solid #e4e7ed;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
}

.dt-import-item:hover {
  border-color: #409eff;
  background-color: #ecf5ff;
}

.dt-import-icon {
  font-size: 32px;
  margin-right: 15px;
}

.dt-import-info h4 {
  margin: 0 0 5px 0;
  font-size: 16px;
  color: #333;
}

.dt-import-info p {
  margin: 0;
  font-size: 13px;
  color: #666;
}

.dt-theme-default {
  --line-color: #409eff;
}

.dt-theme-default .dt-node-content {
  --node-color: #409eff;
  background-color: #fff;
  border: 2px solid #409eff;
  color: #333;
}

.dt-theme-default .dt-node-content-text {
  color: #333;
}

.dt-theme-default .dt-node-content.dt-root {
  --node-color: navy;
  background: linear-gradient(135deg, #00ffff 0%, #00bfff 100%);
  color: black;
  border-color: navy;
}

.dt-theme-default .dt-node-content.dt-root .dt-node-content-text {
  color: black;
}

.dt-theme-default .dt-node-content.dt-selected {
  outline: 2px dashed green;
  outline-offset: 5px;
}

.dt-theme-default .dt-node-content.dt-selected:hover {
  background-color: #fff;
}

.dt-theme-default .dt-node-content.dt-root.dt-selected:hover {
  background-color: cyan;
}

.dt-theme-light {
  --line-color: #66b1ff;
}

.dt-theme-light .dt-node-content {
  --node-color: #409eff;
  background: linear-gradient(135deg, #ffffff 0%, #f5faff 100%);
  border: 2px solid #409eff;
  color: #303133;
  box-shadow: 0 2px 8px rgba(64, 158, 255, 0.15);
  border-radius: 6px;
}

.dt-theme-light .dt-node-content-text {
  color: #303133;
}

.dt-theme-light .dt-node-content.dt-root {
  --node-color: #409eff;
  background: linear-gradient(135deg, #66b1ff 0%, #409eff 100%);
  color: #fff;
  border-color: #409eff;
  box-shadow: 0 4px 12px rgba(64, 158, 255, 0.3);
}

.dt-theme-light .dt-node-content.dt-root .dt-node-content-text {
  color: #ffffff;
}

.dt-theme-light .dt-node-content.dt-selected {
  outline: 3px dashed #e6a23c;
  outline-offset: 3px;
  box-shadow: 0 4px 16px rgba(64, 158, 255, 0.25);
}

.dt-theme-light .dt-node-content:hover {
  background-color: #f0f2f5;
  box-shadow:
    0 0 4px #8c8c8c,
    0 0 12px #666666,
    0 0 20px rgba(100, 100, 100, 0.3);
}

.dt-theme-light .dt-node-content.dt-selected:hover {
  background: linear-gradient(135deg, #ffffff 0%, #f5faff 100%);
}

.dt-theme-light .dt-node-content.dt-root.dt-selected:hover {
  background: linear-gradient(135deg, #66b1ff 0%, #409eff 100%);
}

.dt-theme-light .dt-mind-map-wrapper {
  background: #e6ffef;
}

.dt-theme-light .dt-toolbar {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid #e4e7ed;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
}

.dt-theme-light .dt-btn {
  color: #1296db;
  border: none;
  box-shadow: 0 2px 6px rgba(64, 158, 255, 0.25);
  transition: all 0.2s ease;
}

.dt-theme-light .dt-btn:hover {
  background: linear-gradient(135deg, #79bbff 0%, #66b1ff 100%);
  box-shadow: 0 4px 12px rgba(64, 158, 255, 0.35);
  transform: translateY(-1px);
}

.dt-theme-light .dt-btn-primary {
  background-color: #409eff;
  color: white;
}

.dt-theme-light .dt-btn-secondary {
  background-color: #409eff;
  color: white;
}

.dt-theme-dark {
  --line-color: #66b1ff;
}

.dt-theme-dark .dt-node-content {
  --node-color: #409eff;
  background: linear-gradient(135deg, #2a2a2a 0%, #1f1f1f 100%);
  border: 2px solid #409eff;
  color: #ffffff;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
  border-radius: 6px;
}

.dt-theme-dark .dt-node-content-text {
  color: #ffffff;
}

.dt-theme-dark .dt-node-content.dt-root {
  --node-color: #409eff;
  background: linear-gradient(135deg, #409eff 0%, #337ecc 100%);
  color: #ffffff;
  border-color: #409eff;
  box-shadow: 0 4px 12px rgba(64, 158, 255, 0.3);
}

.dt-theme-dark .dt-node-content.dt-root .dt-node-content-text {
  color: #ffffff;
}

.dt-theme-dark .dt-node-content.dt-selected {
  outline: 3px dashed #e6a23c;
  outline-offset: 3px;
  box-shadow: 0 4px 16px rgba(64, 158, 255, 0.3);
}

.dt-theme-dark .dt-node-content:hover {
  background-color: rgba(64, 158, 255, 0.15);
  box-shadow:
    0 0 6px #409eff,
    0 0 18px #0099ff,
    0 0 30px rgba(0, 153, 255, 0.6);
}

.dt-theme-dark .dt-node-content.dt-selected:hover {
  background: linear-gradient(135deg, #2a2a2a 0%, #1f1f1f 100%);
}

.dt-theme-dark .dt-node-content.dt-root.dt-selected:hover {
  background: linear-gradient(135deg, #409eff 0%, #337ecc 100%);
}

.dt-theme-dark .dt-mind-map-wrapper {
  background: linear-gradient(180deg, #121212 0%, #1a1a1a 100%);
}

.dt-theme-dark .dt-toolbar {
  background: rgba(30, 30, 30, 0.95);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid #333;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
}

.dt-theme-dark .dt-btn {
  background: black;
  color: #1296db;
  border: none;
  box-shadow: 0 2px 6px rgba(64, 158, 255, 0.25);
}

.dt-theme-dark .dt-btn:hover {
  background: skyblue;
}

.dt-theme-dark .dt-home-wrapper {
  background: linear-gradient(180deg, #121212 0%, #1a1a1a 100%);
}

.dt-theme-dark .dt-home-container {
  background: linear-gradient(135deg, #2a2a2a 0%, #1f1f1f 100%);
  color: #ffffff;
  border: 1px solid #333;
}

.dt-theme-dark .dt-home-container h1 {
  color: #ffffff;
}

.dt-theme-dark .dt-mind-map-item {
  background: linear-gradient(135deg, #2a2a2a 0%, #1f1f1f 100%);
  color: #ffffff;
  border: 1px solid #333;
}

.dt-theme-dark .dt-mind-map-item:hover {
  background: linear-gradient(135deg, #333333 0%, #2a2a2a 100%);
  border-color: #409eff;
}

.dt-theme-dark .dt-edit-modal-content {
  background: linear-gradient(135deg, #2a2a2a 0%, #1f1f1f 100%);
  color: #ffffff;
  border: 1px solid #333;
}

.dt-theme-dark .dt-edit-modal-content h3 {
  color: #ffffff;
}

.dt-theme-dark .dt-description-view-content {
  border-color: #444;
  color: #ffffff;
}

.dt-theme-dark .dt-description-view-content:hover {
  border-color: #666;
}

.dt-theme-dark .dt-settings-item label {
  color: #ffffff;
}

.dt-theme-dark .dt-settings-input {
  background: #2a2a2a;
  color: #ffffff;
  border: 1px solid #444;
}

.dt-theme-dark .dt-settings-input option {
  background: #2a2a2a;
  color: #ffffff;
}

.dt-theme-dark .dt-search-input {
  background: linear-gradient(135deg, #333333 0%, #2a2a2a 100%);
  color: #ffffff;
  border: 1px solid #444;
}

.dt-theme-dark .dt-search-results {
  border-color: #444;
  background: linear-gradient(135deg, #2a2a2a 0%, #1f1f1f 100%);
}

.dt-theme-dark .dt-search-result-text {
  color: #ffffff;
}

.dt-theme-dark .dt-search-result-level {
  color: #aaa;
}

.dt-theme-dark .dt-search-result-item {
  border-bottom-color: #444;
}

.dt-theme-dark .dt-search-result-item:hover {
  background: linear-gradient(135deg, #333333 0%, #2a2a2a 100%);
}

.dt-theme-dark .dt-search-empty {
  color: #888;
}

.dt-theme-clearview {
  --line-color: #4a5568;
}

.dt-theme-clearview .dt-node-content {
  --node-color: #2d3748;
  background-color: #ffffff;
  border: 2px solid #4a5568;
  color: #2d3748;
  font-size: 14px !important;
}

.dt-theme-clearview .dt-node-content-text {
  color: #2d3748;
  font-size: 14px !important;
}

.dt-theme-clearview .dt-node-content.dt-root {
  --node-color: #2b6cb0;
  background-color: cyan;
  color: #fff;
  border-color: #2b6cb0;
  font-size: 16px !important;
}

.dt-theme-clearview .dt-node-content.dt-root .dt-node-content-text {
  font-size: 16px !important;
}

.dt-theme-clearview .dt-node-content.dt-selected {
  outline: 2px dashed #38a169;
  outline-offset: 2px;
}

.dt-theme-clearview .dt-node-content.dt-selected:hover {
  background-color: #ffffff;
}

.dt-theme-clearview .dt-node-content.dt-root.dt-selected:hover {
  background-color: cyan;
}

.dt-theme-clearview .dt-mind-map-wrapper {
  background-color: #f7fafc;
}

.dt-theme-clearview .dt-toolbar {
  background-color: #edf2f7;
  border-bottom: 2px solid #cbd5e0;
}

.dt-theme-clearview .dt-btn {
  background-color: beige;
  color: #1296db;
}

.dt-theme-clearview .dt-btn:hover {
  background-color: wheat;
}

.dt-theme-clearview .dt-home-container h1 {
  font-size: 22px;
}

.dt-theme-clearview .dt-mind-map-item {
  font-size: 14px;
}

.dt-theme-clearview .dt-search-input {
  font-size: 14px;
  padding: 8px 12px;
  border-width: 2px;
}

.dt-theme-clearview .dt-search-result-text {
  font-size: 14px;
}

.dt-theme-clearview .dt-search-result-level {
  font-size: 13px;
}

.dt-theme-clearview .dt-btn:disabled {
  font-size: 14px;
  padding: 6px 14px;
  background-color: #bfc9c5;
  color: black;
}

.dt-theme-eyecare {
  --line-color: #6b8e23;
}

.dt-theme-eyecare .dt-node-content {
  --node-color: #6b8e23;
  background-color: #f0f8f2;
  border: 2px solid #6b8e23;
  color: #333;
}

.dt-theme-eyecare .dt-node-content-text {
  color: #333;
}

.dt-theme-eyecare .dt-node-content.dt-root {
  --node-color: #556b2f;
  background-color: #c3e6cb;
  color: black;
  border-color: #556b2f;
}

.dt-theme-eyecare .dt-node-content.dt-selected {
  outline: 2px dashed #4caf50;
  outline-offset: 2px;
}

.dt-theme-eyecare .dt-node-content:hover {
  background-color: #e8f5e9;
}

.dt-theme-eyecare .dt-mind-map-wrapper {
  background-color: #d4edda;
}

.dt-theme-eyecare .dt-toolbar {
  background-color: transparent;
  border-bottom: none;
}

.dt-theme-eyecare .dt-home-wrapper {
  background-color: #f5f5dc;
}

.dt-theme-eyecare .dt-home-container {
  background-color: #fffff0;
}

.dt-theme-eyecare .dt-edit-modal-content {
  background-color: #fffff0;
}

.dt-theme-eyecare .dt-btn {
  background-color: #81d4a8;
  color: #1296db;
}

.dt-theme-default .dt-outline-container {
  background-color: #f5f7fa;
}

.dt-theme-default .dt-outline-node {
  background-color: #fff;
  border: 2px solid #409eff;
}

.dt-theme-default .dt-outline-node:hover {
  background-color: #ecf5ff;
}

.dt-theme-default .dt-outline-root-node {
  background-color: cyan;
  border-color: navy;
  color: white;
}

.dt-theme-default .dt-outline-selected {
  background-color: lightgoldenrodyellow !important;
  border-color: #e6a23c !important;
}

.dt-theme-default .dt-outline-root-node.dt-outline-selected {
  color: #333;
}

.dt-theme-default .dt-outline-level-number {
  background-color: #409eff;
  color: #fff;
}

.dt-theme-default .dt-outline-bullet {
  color: #c0c4cc;
}

.dt-theme-default .dt-outline-toggle {
  color: #909399;
}

.dt-theme-default .dt-outline-toggle:hover {
  color: #409eff;
}

.dt-theme-default .dt-outline-node-text {
  color: #303133;
}

.dt-theme-default .dt-outline-root-text {
  color: #303133;
}

.dt-theme-default .dt-outline-favorite {
  color: #e6a23c;
}

.dt-theme-default .dt-outline-meta {
  color: #909399;
}

.dt-theme-default .dt-outline-description {
  color: #606266;
}

.dt-theme-default .dt-outline-attachments {
  color: #606266;
}

.dt-theme-light .dt-outline-container {
  background: linear-gradient(180deg, #f5f7fa 0%, #ebeef5 100%);
  border-left: 1px solid #e4e7ed;
}

.dt-theme-light .dt-outline-node {
  background: linear-gradient(135deg, #ffffff 0%, #f5faff 100%);
  border: 1px solid #dcdfe6;
  border-radius: 6px;
  transition: all 0.2s ease;
}

.dt-theme-light .dt-outline-node:hover {
  background: linear-gradient(135deg, #ecf5ff 0%, #d9ecff 100%);
  border-color: #409eff;
  transform: translateX(2px);
  box-shadow: 0 2px 8px rgba(64, 158, 255, 0.15);
}

.dt-theme-light .dt-outline-root-node {
  background: linear-gradient(135deg, #66b1ff 0%, #409eff 100%);
  border-color: #409eff;
  color: #fff;
  box-shadow: 0 2px 8px rgba(64, 158, 255, 0.25);
}

.dt-theme-light .dt-outline-selected {
  background: linear-gradient(135deg, #ecf5ff 0%, #d9ecff 100%) !important;
  border-color: #409eff !important;
  box-shadow: 0 2px 12px rgba(64, 158, 255, 0.2);
}

.dt-theme-light .dt-outline-root-node.dt-outline-selected {
  color: #fff;
  background: linear-gradient(135deg, #66b1ff 0%, #409eff 100%) !important;
}

.dt-theme-light .dt-outline-level-number {
  background: linear-gradient(135deg, #66b1ff 0%, #409eff 100%);
  color: #fff;
  border-radius: 4px;
  box-shadow: 0 2px 4px rgba(64, 158, 255, 0.2);
}

.dt-theme-light .dt-outline-bullet {
  color: #409eff;
}

.dt-theme-light .dt-outline-toggle {
  color: #909399;
  transition: color 0.2s ease;
}

.dt-theme-light .dt-outline-toggle:hover {
  color: #409eff;
}

.dt-theme-light .dt-outline-node-text {
  color: #303133;
}

.dt-theme-light .dt-outline-root-text {
  color: #fff;
}

.dt-theme-light .dt-outline-favorite {
  color: #e6a23c;
}

.dt-theme-light .dt-outline-meta {
  color: #67c23a;
}

.dt-theme-light .dt-outline-description {
  color: #909399;
}

.dt-theme-light .dt-outline-attachments {
  color: #909399;
}

.dt-theme-dark .dt-outline-container {
  background: linear-gradient(180deg, #121212 0%, #1a1a1a 100%);
  border-left: 1px solid #333;
}

.dt-theme-dark .dt-outline-node {
  background: linear-gradient(135deg, #2a2a2a 0%, #1f1f1f 100%);
  border: 1px solid #333;
  color: #ffffff;
  border-radius: 6px;
  transition: all 0.2s ease;
}

.dt-theme-dark .dt-outline-node:hover {
  background: linear-gradient(135deg, #333333 0%, #2a2a2a 100%);
  border-color: #409eff;
  transform: translateX(2px);
  box-shadow: 0 2px 8px rgba(64, 158, 255, 0.15);
}

.dt-theme-dark .dt-outline-root-node {
  background: linear-gradient(135deg, #409eff 0%, #337ecc 100%);
  border-color: #409eff;
  color: #ffffff;
  box-shadow: 0 2px 8px rgba(64, 158, 255, 0.25);
}

.dt-theme-dark .dt-outline-selected {
  background: linear-gradient(135deg, #333333 0%, #2a2a2a 100%) !important;
  border-color: #409eff !important;
  box-shadow: 0 2px 12px rgba(64, 158, 255, 0.2);
}

.dt-theme-dark .dt-outline-root-node.dt-outline-selected {
  color: #ffffff;
}

.dt-theme-dark .dt-outline-level-number {
  background: linear-gradient(135deg, #409eff 0%, #337ecc 100%);
  color: #ffffff;
  border-radius: 4px;
  box-shadow: 0 2px 4px rgba(64, 158, 255, 0.2);
}

.dt-theme-dark .dt-outline-bullet {
  color: #409eff;
}

.dt-theme-dark .dt-outline-toggle {
  color: #888;
  transition: color 0.2s ease;
}

.dt-theme-dark .dt-outline-toggle:hover {
  color: #409eff;
}

.dt-theme-dark .dt-outline-node-text {
  color: #ffffff;
}

.dt-theme-dark .dt-outline-root-text {
  color: #ffffff;
}

.dt-theme-dark .dt-outline-favorite {
  color: #e6a23c;
}

.dt-theme-dark .dt-outline-meta {
  color: #67c23a;
}

.dt-theme-dark .dt-outline-description {
  color: #aaa;
}

.dt-theme-dark .dt-outline-attachments {
  color: #aaa;
}

.dt-theme-clearview .dt-outline-container {
  background-color: #f7fafc;
}

.dt-theme-clearview .dt-outline-node {
  background-color: #ffffff;
  border: 2px solid #4a5568;
  color: #2d3748;
  font-size: 14px !important;
}

.dt-theme-clearview .dt-outline-node:hover {
  background-color: #ebf8ff;
}

.dt-theme-clearview .dt-outline-root-node {
  background-color: #3182ce;
  border-color: #2b6cb0;
  color: #fff;
  font-size: 16px !important;
}

.dt-theme-clearview .dt-outline-selected {
  background-color: #ebf8ff !important;
  border-color: #3182ce !important;
  border-width: 2px !important;
}

.dt-theme-clearview .dt-outline-root-node.dt-outline-selected {
  color: #fff;
}

.dt-theme-clearview .dt-outline-level-number {
  background-color: #3182ce;
  color: #fff;
  font-size: 13px;
  padding: 2px 10px;
}

.dt-theme-clearview .dt-outline-bullet {
  color: #718096;
}

.dt-theme-clearview .dt-outline-toggle {
  color: #718096;
  font-size: 13px;
}

.dt-theme-clearview .dt-outline-toggle:hover {
  color: #2d3748;
}

.dt-theme-clearview .dt-outline-node-text {
  color: #2d3748;
  font-size: 14px !important;
}

.dt-theme-clearview .dt-outline-root-text {
  color: #fff;
  font-size: 16px !important;
}

.dt-theme-clearview .dt-outline-favorite {
  color: #ecc94b;
  font-size: 14px;
}

.dt-theme-clearview .dt-outline-meta {
  color: #718096;
}

.dt-theme-clearview .dt-outline-description {
  color: #4a5568;
}

.dt-theme-clearview .dt-outline-attachments {
  color: #4a5568;
}

.dt-theme-eyecare .dt-outline-container {
  background-color: #f5f5dc;
}

.dt-theme-eyecare .dt-outline-node {
  background-color: #fffff0;
  border: 2px solid #5d4037;
  color: #5d4037;
}

.dt-theme-eyecare .dt-outline-node:hover {
  background-color: #fff8dc;
}

.dt-theme-eyecare .dt-outline-root-node {
  background-color: #5d4037;
  border-color: #5d4037;
  color: #fff;
}

.dt-theme-eyecare .dt-outline-selected {
  background-color: #fff8dc !important;
  border-color: #e6a23c !important;
}

.dt-theme-eyecare .dt-outline-root-node.dt-outline-selected {
  color: #333;
}

.dt-theme-eyecare .dt-outline-level-number {
  background-color: #5d4037;
  color: #fff;
}

.dt-theme-eyecare .dt-outline-bullet {
  color: #a1887f;
}

.dt-theme-eyecare .dt-outline-toggle {
  color: #8d6e63;
}

.dt-theme-eyecare .dt-outline-toggle:hover {
  color: #5d4037;
}

.dt-theme-eyecare .dt-outline-node-text {
  color: #5d4037;
}

.dt-theme-eyecare .dt-outline-root-text {
  color: #5d4037;
}

.dt-theme-eyecare .dt-outline-favorite {
  color: #e6a23c;
}

.dt-theme-eyecare .dt-outline-meta {
  color: #8d6e63;
}

.dt-theme-eyecare .dt-outline-description {
  color: #5d4037;
}

.dt-theme-eyecare .dt-outline-attachments {
  color: #5d4037;
}

.dt-search-modal {
  width: 500px;
  max-width: 90%;
}

.dt-search-input-wrapper {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 15px;
}

.dt-search-input {
  flex: 1;
  padding: 10px 15px;
  font-size: 14px;
  border: 2px solid #409eff;
  border-radius: 4px;
  outline: none;
  transition: border-color 0.3s;
}

.dt-search-input:focus {
  border-color: #66b1ff;
}

.dt-search-count {
  color: #409eff;
  font-size: 13px;
  white-space: nowrap;
}

.dt-search-filter {
  margin-bottom: 10px;
}

.dt-checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  font-size: 14px;
  color: #606266;
}

.dt-checkbox-label input[type="checkbox"] {
  width: 16px;
  height: 16px;
  cursor: pointer;
}

.dt-mastery-input {
  width: 40px;
  height: 24px;
  padding: 0 4px;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  font-size: 13px;
  text-align: center;
  outline: none;
}

.dt-mastery-input:focus {
  border-color: #409eff;
}

.dt-search-results {
  max-height: 300px;
  overflow-y: auto;
  border: 1px solid #eee;
  border-radius: 4px;
}

.dt-search-result-item {
  display: flex;
  align-items: flex-start;
  padding: 10px 15px;
  cursor: pointer;
  border-bottom: 1px solid #eee;
  transition: background-color 0.3s;
}

.dt-search-result-item:last-child {
  border-bottom: none;
}

.dt-search-result-item:hover {
  background-color: #ecf5ff;
}

.dt-search-result-index {
  width: 24px;
  height: 24px;
  background-color: #409eff;
  color: #fff;
  border-radius: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: bold;
  margin-right: 10px;
}

.dt-search-result-content {
  flex: 1;
}

.dt-search-result-text {
  font-size: 14px;
  color: #333;
  margin-bottom: 5px;
  word-break: break-word;
  overflow-y: auto;
  max-height: 80px;
}

.dt-search-highlight {
  background-color: #ffeb3b;
  color: #000;
  padding: 1px 2px;
  border-radius: 2px;
}

.dt-search-result-level {
  font-size: 12px;
  color: #999;
}

.dt-search-empty {
  text-align: center;
  color: #999;
  padding: 20px;
  font-size: 14px;
}

.dt-search-tags {
  margin-bottom: 12px;
}

.dt-search-tags-title {
  font-size: 12px;
  color: #999;
  margin-bottom: 6px;
}

.dt-search-tags-list {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.dt-search-tag-chip {
  display: inline-block;
  padding: 3px 10px;
  background-color: #f0f9ff;
  color: #409eff;
  border: 1px solid #b3d8ff;
  border-radius: 4px;
  font-size: 12px;
  cursor: pointer;
  transition: all 0.2s;
}

.dt-search-tag-chip:hover {
  background-color: #e6f7ff;
  border-color: #409eff;
}

.dt-search-tag-active {
  background-color: #409eff;
  color: #fff;
  border-color: #409eff;
}

.dt-search-tag-active:hover {
  background-color: #66b1ff;
  border-color: #66b1ff;
}

.dt-search-tag-clear {
  display: inline-block;
  padding: 3px 10px;
  color: #999;
  font-size: 12px;
  cursor: pointer;
  transition: color 0.2s;
}

.dt-search-tag-clear:hover {
  color: #f56c6c;
}

.dt-node-tags {
  position: absolute;
  left: 50%;
  top: 100%;
  margin-top: 1px;
  display: flex;
  flex-wrap: nowrap;
  gap: 3px;
  align-items: center;
  z-index: 10;
  pointer-events: auto;
  overflow-x: auto;
  max-width: 100%;
  transform: translateX(-50%);
}

.dt-node-tags::-webkit-scrollbar {
  height: 3px;
}

.dt-node-tags::-webkit-scrollbar-thumb {
  background-color: #c1c1c1;
  border-radius: 2px;
}

.dt-node-tag {
  display: inline-block;
  padding: 0px 4px;
  background-color: #e6f7ff;
  color: #1890ff;
  border: 1px solid #91d5ff;
  border-radius: 3px;
  font-size: 10px;
  line-height: 1.3;
  white-space: nowrap;
  pointer-events: auto;
  flex-shrink: 0;
}

.dt-tag-input {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  font-size: 14px;
  outline: none;
  margin-bottom: 15px;
}

.dt-tag-input:focus {
  border-color: #409eff;
}

.dt-all-tags {
  margin-bottom: 15px;
}

.dt-all-tags-title {
  font-size: 13px;
  color: #666;
  margin-bottom: 8px;
}

.dt-all-tags-list {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.dt-all-tag-item {
  display: inline-block;
  padding: 3px 10px;
  background-color: #f0f9ff;
  color: #409eff;
  border: 1px solid #b3d8ff;
  border-radius: 4px;
  font-size: 13px;
  cursor: pointer;
  transition: all 0.2s;
}

.dt-all-tag-item:hover {
  background-color: #409eff;
  color: #fff;
  border-color: #409eff;
}

.dt-tag-panel {
  position: fixed;
  right: 10px;
  top: 60px;
  width: 140px;
  max-height: calc(100vh - 80px);
  background-color: rgba(255, 255, 255, 0.95);
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
  padding: 8px;
  z-index: 100;
  overflow-y: auto;
  transition: width 0.2s;
}

.dt-tag-panel.dt-tag-panel-collapsed {
  width: 20px;
  min-width: 20px;
  padding: 4px;
  overflow: hidden;
}

.dt-tag-panel-header {
  font-size: 13px;
  font-weight: bold;
  color: #666;
  padding-bottom: 6px;
  border-bottom: 1px solid #eee;
  margin-bottom: 6px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.dt-tag-panel-collapsed .dt-tag-panel-header {
  border-bottom: none;
  margin-bottom: 0;
  justify-content: center;
}

.dt-tag-panel-toggle {
  cursor: pointer;
  color: #409eff;
  font-size: 14px;
  padding: 2px 4px;
  border-radius: 4px;
}

.dt-tag-panel-toggle:hover {
  background-color: #e6f7ff;
}

.dt-tag-panel-collapsed .dt-tag-panel-item {
  display: none;
}

.dt-tag-panel-item {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 5px 6px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  transition: background-color 0.2s;
}

.dt-tag-panel-item:hover {
  background-color: #f0f0f0;
}

.dt-tag-panel-item.dt-selected {
  background-color: #e6f7ff;
}

.dt-tag-panel-name {
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  color: #333;
}

.dt-tag-panel-count {
  font-size: 11px;
  color: #999;
  flex-shrink: 0;
}

/* ===== 独立标题区（与 Reading.vue 一致） ===== */
#mindmapApp.mm-app {
  display: flex;
  flex-direction: column;
  height: 100vh;
  width: 100%;
  overflow: hidden;
}

/* 嵌入错题本时隐藏独立页面顶栏（错题本自带返回按钮），主体占满视口 */
#mindmapApp.mm-app.mm-embedded .mm-header {
  display: none;
}
#mindmapApp.mm-app.mm-embedded .mm-toast {
  top: 10px;
}
.mm-header {
  flex: none;
  height: 60px;
  background: linear-gradient(135deg, #4a90d9, #7b68ee);
  color: #fff;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 24px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
  box-sizing: border-box;
}
.mm-header-left {
  display: flex;
  align-items: center;
  gap: 12px;
}
.mm-header h1 {
  font-size: 24px;
  font-weight: 700;
  letter-spacing: 2px;
  color: #fff;
  margin: 0;
}
.mm-btn {
  background: rgba(255, 255, 255, 0.2);
  color: #fff;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  padding: 6px 10px;
  cursor: pointer;
  transition: background 0.2s;
}
.mm-btn:hover {
  background: rgba(255, 255, 255, 0.35);
}
.mm-body {
  flex: 1;
  min-height: 0;
  position: relative;
}
.mm-toast {
  position: fixed;
  z-index: 5889;
  top: 70px;
  left: 50%;
  transform: translateX(-50%);
  color: #fff;
  background: rgba(0, 0, 0, 0.75);
  padding: 8px 16px;
  border-radius: 8px;
  font-size: 14px;
}
</style>

<style>
body.mindmap-page {
  padding-top: 0;
}

.vel-modal {
  background-color: rgba(0, 0, 0, 0.88) !important;
}

body.mistakebook-no-scroll {
  overflow-y: hidden;
}

.dt-blank {
  display: inline-block;
  color: transparent;
  border-bottom: 2px solid #666;
  cursor: pointer;
  user-select: none;
  padding: 0;
  margin: 0 1px;
  transition: color 0.2s;
  white-space: nowrap;
  line-height: 1.2;
  vertical-align: baseline;
  text-align: center;
}

.dt-blank-show {
  color: #000;
}

.dt-modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.dt-ai-warning {
  font-size: 12px;
  color: red;
  width: 30%;
  text-align: left;
}

.dt-ai-form {
  margin-bottom: 20px;
}

.dt-ai-form-item {
  margin-bottom: 16px;
}

.dt-ai-form-item label {
  display: block;
  margin-bottom: 6px;
  font-size: 14px;
  color: #303133;
}

.dt-ai-input-textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  font-size: 14px;
  resize: vertical;
  box-sizing: border-box;
}

.dt-ai-input-textarea:focus {
  outline: none;
  border-color: #409eff;
}

.dt-ai-input {
  width: 100%;
  padding: 8px 10px;
  border: 1px solid #dcdfe6;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

.dt-ai-input:focus {
  outline: none;
  border-color: #409eff;
}

.dt-ai-loading {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  color: #606266;
}

.dt-ai-loading-spinner {
  width: 20px;
  height: 20px;
  border: 2px solid #f3f3f3;
  border-top: 2px solid #409eff;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin-right: 10px;
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

.dt-speech-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1800;
  display: flex;
  align-items: center;
  justify-content: center;
}

.dt-speech-overlay-mask {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  backdrop-filter: blur(5px);
}

.dt-speech-overlay-content {
  position: relative;
  display: flex;
  flex-direction: column;
  background-color: #fff;
  border-radius: 16px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  width: 100%;
  max-width: 1000px;
  height: 90vh;
  overflow: hidden;
  animation: speechOverlayIn 0.3s ease-out;
}

@keyframes speechOverlayIn {
  0% {
    opacity: 0;
    transform: scale(0.9) translateY(20px);
  }
  100% {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}

.dt-speech-overlay-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 24px;
  background: linear-gradient(135deg, #1296db 0%, #1890ff 100%);
  color: #fff;
}

.dt-speech-overlay-title {
  font-size: 18px;
  font-weight: bold;
}

.dt-speech-overlay-counter {
  font-size: 14px;
  opacity: 0.9;
  background-color: rgba(255, 255, 255, 0.2);
  padding: 4px 12px;
  border-radius: 20px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.dt-speech-counter-separator {
  color: rgba(255, 255, 255, 0.6);
  font-weight: bold;
}

.dt-speech-overlay-body {
  padding: 24px;
  overflow-y: auto;
  flex-grow: 1;
}

.dt-speech-current-node {
  line-height: 1.8;
}

.dt-speech-label {
  font-weight: bold;
  color: #666;
  display: inline-block;
  min-width: 50px;
}

.dt-speech-node-content {
  font-size: 16px;
  color: #333;
  margin-bottom: 16px;
}

.dt-speech-node-description {
  font-size: 15px;
  color: #666;
  padding: 12px;
  background-color: #f5f7fa;
  border-radius: 8px;
  border-left: 4px solid #1296db;
}

.dt-speech-loading {
  text-align: center;
  color: #999;
  font-size: 16px;
  padding: 40px;
}

.dt-speech-overlay-footer {
  padding: 20px 24px;
  border-top: 1px solid #eee;
  display: flex;
  justify-content: center;
  gap: 12px;
}

.dt-btn-large {
  padding: 12px 40px;
  font-size: 16px;
}

.dt-btn-secondary {
  background-color: #f5f7fa;
  color: #606266;
  border: 1px solid #dcdfe6;
}

.dt-btn-secondary:hover {
  background-color: #ecf5ff;
  color: white;
  border-color: #b3d8ff;
}
</style>
