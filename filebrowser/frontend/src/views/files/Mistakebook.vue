<template>
  <div>
    <div
      v-if="msg.length !== 0"
      style="
        position: fixed;
        z-index: 5889;
        top: 1.5em;
        left: 50%;
        transform: translateX(-50%);
        color: blue;
      "
    >
      {{ msg }}
    </div>

    <div
      v-if="showItem"
      class="test-view"
      :style="{
        height: isMobile ? 'calc(100vh - 7.8em)' : 'calc(100vh - 5.2em)',
        width: isMobile ? '100%' : '80%',
      }"
      style="
        position: fixed;
        z-index: 1889;
        background-color: #d4edda;
        left: 50%;
        transform: translateX(-50%);
        bottom: 0.5em;
      "
    >
      <div class="test-content" style="flex-grow: 1; overflow-y: auto">
        <!-- 当前题目显示 -->
        <div class="current-question">
          <div
            class="question-header"
            style="display: flex; justify-content: space-between"
          >
            <span style="margin: 0">
              题号：{{ showItem?.id }}: {{ showItem?.user }}-{{
                showItem?.subject
              }}-{{ showItem?.subClass }}
            </span>
            <div style="display: flex; align-items: center">
              <button
                style="background: transparent; color: black"
                v-if="
                  !String(showItem.reviewDate).split(',')[1] ||
                  Number(String(showItem.reviewDate).split(',')[1]) == 0
                "
                class="read-btn"
                @click="switchFav(showItem)"
              >
                <i class="material-icons">star_border</i>
              </button>
              <button
                style="background: transparent; color: black"
                v-else
                class="read-btn"
                @click="switchFav(showItem)"
              >
                <i class="material-icons" style="color: blue">star</i>
              </button>
              <div>
                <div class="error-importance">
                  <!-- 掌握程度（9级） -->
                  <div>
                    <label>掌握程度：</label>
                    <span>{{ showItem?.importantLevel }}级</span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- 标签 -->
          <div v-if="showItem.errorType" class="answer-section">
            <strong>标签：</strong>
            <span>{{ showItem.errorType }}</span>
          </div>

          <!-- 题目显示 -->
          <div
            class="original-question"
            @dblclick="openQuestionEditor(showItem, 54)"
          >
            <strong> 题目 </strong>
            <div
              v-html="
                !(
                  showItem.question.replace(/<[^>]*>/g, '').trim().length ==
                    0 && !/(img|video|audio)/i.test(showItem.question || '')
                )
                  ? ex(showItem.question)
                  : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
              "
              @click="handleLinkClick"
              style="
                min-height: 158px;
                padding: 8px;
                margin: 0.25em 0;
                border: 1px solid lightblue;
              "
              :style="{
                background: !(
                  showItem.question.replace(/<[^>]*>/g, '').trim().length ==
                    0 && !/(img|video|audio)/i.test(showItem.question || '')
                )
                  ? 'white'
                  : '#d4edda',
              }"
            ></div>
          </div>

          <!-- 答案显示区域 -->
          <div
            @dblclick="openQuestionEditor(showItem, 52)"
            class="answer-section"
            style="background: beige"
          >
            <strong style="color: blue">答案：</strong>
            <div
              v-html="
                !(
                  showItem.answer.replace(/<[^>]*>/g, '').trim().length == 0 &&
                  !/(img|video|audio)/i.test(showItem.answer || '')
                )
                  ? ex(showItem.answer)
                  : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
              "
              @click="handleLinkClick"
              style="
                min-height: 55px;
                padding: 8px;
                margin: 0.25em 0;
                border: 1px solid lightblue;
              "
              :style="{
                background: !(
                  showItem.answer.replace(/<[^>]*>/g, '').trim().length == 0 &&
                  !/(img|video|audio)/i.test(showItem.answer || '')
                )
                  ? 'white'
                  : '#d4edda',
              }"
            ></div>
          </div>

          <!-- 可编辑解析 -->
          <div
            style="margin-top: 1em"
            @dblclick="openQuestionEditor(showItem, 53)"
          >
            <strong style="color: blue">解析：</strong>
            <div>
              <div
                v-html="
                  !(
                    showItem.correctIdea.replace(/<[^>]*>/g, '').trim()
                      .length == 0 &&
                    !/(img|video|audio)/i.test(showItem.correctIdea || '')
                  )
                    ? ex(showItem.correctIdea)
                    : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                "
                @click="handleLinkClick"
                style="
                  min-height: 55px;
                  padding: 8px;
                  margin: 0.25em 0;
                  border: 1px solid lightblue;
                "
                :style="{
                  background: !(
                    showItem.correctIdea.replace(/<[^>]*>/g, '').trim()
                      .length == 0 &&
                    !/(img|video|audio)/i.test(showItem.correctIdea || '')
                  )
                    ? 'white'
                    : '#d4edda',
                }"
              ></div>
            </div>
          </div>

          <!-- 可编辑完整试卷 -->
          <div
            style="margin-top: 1em"
            @dblclick="openQuestionEditor(showItem, 55)"
          >
            <strong style="color: blue">完整试卷：</strong>
            <div>
              <div
                v-html="
                  !(
                    getOriginalText(showItem)
                      .replace(/<[^>]*>/g, '')
                      .trim().length == 0 &&
                    !/(img|video|audio)/i.test(getOriginalText(showItem) || '')
                  )
                    ? ex(getOriginalText(showItem))
                    : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                "
                @click="handleLinkClick"
                style="
                  min-height: 55px;
                  padding: 8px;
                  margin: 0.25em 0;
                  border: 1px solid lightblue;
                "
                :style="{
                  background: !(
                    getOriginalText(showItem)
                      .replace(/<[^>]*>/g, '')
                      .trim().length == 0 &&
                    !/(img|video|audio)/i.test(getOriginalText(showItem) || '')
                  )
                    ? 'white'
                    : '#d4edda',
                }"
              ></div>
            </div>
          </div>

          <div style="margin: 16px 0">
            <strong style="color: green">考点总结：</strong>
            <div
              class="v-html-content"
              v-html="
                ex(
                  finalQuestionTypeSummary.find(
                    (i) =>
                      i.subject === showItem.subject?.trim() &&
                      i.subClass === showItem.subClass?.trim()
                  )?.questionTypeSummary || '无'
                )
              "
              @click="handleLinkClick"
            ></div>
            <div class="small-imgs-wrap">
              <img
                v-for="(url, idx) in mistaker.find(
                  (i) =>
                    i.subject === showItem.subject?.trim() &&
                    i.subClass === showItem.subClass?.trim()
                )?.questionTypeImgUrls || []"
                :key="idx"
                :src="url"
                alt="原题"
                class="small-img"
                @click="openImageViewer(url)"
              />
            </div>
          </div>
        </div>
      </div>
      <!-- 导航按钮 -->
      <div class="test-navigation">
        <div>
          <button @click="deleteError(showItem.id)" class="check-answer-btn">
            删除
          </button>
        </div>
        <div style="display: flex; gap: 2px">
          <button @click="showItem = null" class="check-answer-btn">
            关闭
          </button>
        </div>
      </div>
    </div>

    <div v-if="editHaveNow !== 0" class="pinyin-converter">
      <div class="converter-header">
        <h2>{{ msg0 }}</h2>
      </div>
      <p>
        {{ msg1 }}
        <input v-model="oldV" type="text" />
      </p>
      <p>
        替换为：
        <input v-model="newV" type="text" />
      </p>
      <p>
        *
        备选项将按正序排列。可在常用的备选项名称前面加数字，使它排在前面，方便选择。
      </p>
      <!-- 操作按钮 -->
      <div class="btn-section" style="justify-content: right">
        <button @click="editHaveDo(editHaveNow)" class="convert-btn">
          确定
        </button>
        <button @click="editHaveNow = 0" class="clear-btn">取消</button>
      </div>

      <!-- 复制成功提示 -->
      <div class="copy-toast" v-if="showToast">复制成功！</div>
    </div>

    <header-bar
      v-if="mindmapPage !== 'mindmap'"
      style="padding: 0.5em; height: 4em; overflow-y: hidden; overflow-x: auto"
    >
      <button
        class="action"
        @click="logout"
        :title="$t('reminder.logout')"
        style="background-color: white"
      >
        <i
          style="padding-left: 0"
          :style="{ color: currentView != 'home' ? 'red' : 'blue' }"
          class="material-icons"
          >close</i
        >
      </button>

      <span style="flex-grow: 1; white-space: nowrap; padding: 0; height: 16px">
        PDJ错题本(共{{ mistakerCount }}题)
      </span>
      <span style="display: flex; gap: 6px">
        <button v-if="currentView == 'add'" @click="cancelNow">取消</button>
        <button v-if="currentView == 'paperAdd'" @click="cancelPaperAdd">
          取消
        </button>
        <button v-if="currentView == 'add'" @click="saveNow">
          {{
            showQuestionTypeSummaryModal
              ? "保存考点总结"
              : isEditing
              ? "保存"
              : batchAdd
              ? "批量保存"
              : "保存题目"
          }}
        </button>
      </span>
      <button
        class="action"
        v-if="currentView == 'list' || currentView == 'questionTypeSummary'"
        @click="switchView('add')"
      >
        <i style="color: blue; font-size: 2em" class="material-icons"
          >add_circle</i
        >
      </button>
      <button
        v-if="!allowSync"
        class="action"
        @click="readFromServer(1)"
        title="从服务器同步错题本内容"
        style="background-color: white"
      >
        <i style="color: blue" class="material-icons">cloud_download</i>
      </button>

      <button
        v-if="!allowSync"
        class="action"
        @click="saveToServer(1)"
        title="错题本内容同步到服务器"
        style="background-color: white"
      >
        <i style="color: blue" class="material-icons">cloud_upload</i>
      </button>
      <button v-if="showTool" class="action" style="background-color: white">
        <i
          style="color: blue"
          class="material-icons"
          @click="showPinYinTool = true"
          >table_bar</i
        >
      </button>
      <button
        class="action"
        style="background-color: white"
        @click="showSetting"
        :title="$t('repeater.settings')"
      >
        <i style="color: blue" class="material-icons">settings</i>
      </button>
    </header-bar>
    <div class="main-content">
      <!-- 首页视图 -->
      <div v-if="currentView === 'home'" style="margin-top: 10vh">
        <div class="home-view">
          <button class="home-btn" @click="openPaperAdd">
            从试卷批量添加题目
          </button>
          <button class="home-btn" @click="switchView('add')">
            添加单独题目
          </button>
        </div>

        <div class="home-view">
          <button class="home-btn" @click="startTest">题卡测验</button>
          <button class="home-btn" @click="switchView('list')">错题列表</button>
          <button class="home-btn" @click="switchView('cardList')">
            题卡列表
          </button>
        </div>
        <div class="home-view">
          <button class="home-btn" @click="switchView('task')">任务列表</button>
          <button class="home-btn" @click="switchView('questionTypeSummary')">
            考点总结
          </button>
          <!--
          <button class="home-btn" @click="switchView('printPaper')">
            举一反三
          </button>
          -->
          <button class="home-btn" @click="switchView('subjectSummary')">
            综合汇总
          </button>
          <!--
          <button class="home-btn" @click="switchView('trapSummary')">
            备用列表
          </button>
          -->
        </div>
        <div class="home-view">
          <!-- 添加CheatSheet按钮 -->
          <button class="home-btn" @click="switchView('cheatSheet')">
            CheatSheet
          </button>
          <button class="home-btn" @click="switchView('paperList')">
            试卷列表
          </button>
          <button class="home-btn" @click="switchView('mindMaps')">
            思维导图
          </button>
        </div>
      </div>
      <div
        v-if="processing"
        style="
          position: fixed;
          z-index: 2900;
          top: 4.2em;
          left: 50%;
          transform: translateX(-50%);
        "
      >
        <span style="background-color: green; color: white; font-size: 1.8em">
          正在传输...
        </span>
      </div>
      <div
        v-if="currentView === 'test'"
        class="test-view"
        :style="{
          height: isMobile ? 'calc(100vh - 5.8em)' : 'calc(100vh - 4.2em)',
        }"
      >
        <div class="test-header">
          <div style="display: flex; align-items: center; gap: 12px">
            <h3>
              题卡测验：{{ testFilterForm.user }}
              {{ testFilterForm.subject }}
            </h3>
            <span class="filter-header" @click="toggleTestFilter">
              <span class="filter-arrow" :class="{ up: showTestFilterPanel }"
                >↓</span
              >
            </span>
          </div>
          <div class="test-controls">
            <div class="test-progress">
              组{{ testRound }}: {{ currentTestIndex + 1 }}/{{
                filteredTestMistaker.length
              }}
              ({{ testLength }})
              <span v-if="isReview" style="color: red; margin-left: 8px"
                >(本轮错题复习)</span
              >
            </div>
          </div>
        </div>

        <!-- 新增测试筛选面板 -->
        <div class="test-filter-panel" v-if="showTestFilterPanel">
          <div class="filter-form">
            <div class="filter-row">
              <div class="filter-item">
                用户：
                <input
                  v-model="testFilterForm.user"
                  @change="applyTestFilter"
                  type="text"
                  placeholder="筛选用户"
                />
                <!-- 用户候选列表（去重） -->
                <div class="candidate-list" v-if="uniqueUsers?.length">
                  <span class="candidate-label">已有：</span>
                  <span
                    class="candidate-item"
                    v-for="item in uniqueUsers"
                    :key="`user-${item}`"
                    @click="append2('user', item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>

              <div class="filter-item">
                科目：
                <input
                  v-model="testFilterForm.subject"
                  @change="applyTestFilter"
                  type="text"
                  placeholder="筛选科目"
                />
                <!-- 科目候选列表（去重） -->
                <div class="candidate-list" v-if="uniqueSubjects?.length">
                  <span class="candidate-label">已有：</span>
                  <span
                    class="candidate-item"
                    v-for="item in uniqueSubjects"
                    :key="`subject-${item}`"
                    @click="append2('subject', item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>
              <div class="filter-item">
                包含关键字：
                <input
                  v-model="testFilterForm.keyword"
                  @change="applyTestFilter"
                  type="text"
                  placeholder="多个关键字用空格分开，搜索考点、题目、答案、解析等"
                />
                <!-- 考点候选列表（去重） -->
                <div class="candidate-list" v-if="uniqueAllSubClasses?.length">
                  <span class="candidate-label">如：</span>
                  <span
                    class="candidate-item"
                    v-for="item in uniqueAllSubClasses"
                    :key="`subClass-${item}`"
                    @click="append2('keyword', item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>

              <div class="filter-item">
                试卷标签：
                <input
                  v-model="testFilterForm.paperTags"
                  @change="applyTestFilter"
                  type="text"
                  placeholder="多值用空格分开"
                />
                <div
                  class="candidate-list"
                  v-if="
                    paperTagsFor(testFilterForm.user, testFilterForm.subject)
                      .length
                  "
                >
                  <span
                    @click="editHave(4)"
                    class="candidate-label paper-candidate-edit"
                    title="点击重命名已有试卷标签"
                    >已有：</span
                  >
                  <span
                    class="candidate-item"
                    v-for="tag in paperTagsFor(
                      testFilterForm.user,
                      testFilterForm.subject
                    )"
                    :key="`test-paper-tags-${tag}`"
                    @click="appendPaperTag(testFilterForm, 'paperTags', tag)"
                  >
                    {{ tag }}
                  </span>
                </div>
              </div>
            </div>

            <div class="filter-row">
              <div>
                <input v-model="reverseList" type="checkbox" />
                题号倒序排列
              </div>
              <div class="filter-checkbox">
                <input
                  v-model="testFilterForm.excludeTodayTested"
                  @change="applyTestFilter"
                  type="checkbox"
                />
                排除今日已测试题卡
              </div>

              <div class="filter-checkbox">
                <input
                  v-model="testFilterForm.fav"
                  @change="applyTestFilter"
                  type="checkbox"
                />
                仅包含收藏的题卡
              </div>
              <div class="filter-checkbox">
                <input
                  v-model="testFilterForm.specialIL"
                  @change="applyTestFilter"
                  type="checkbox"
                />
                仅包含掌握程度为
                <input
                  v-model.lazy="testFilterForm.importantLevel"
                  @change="applyTestFilter"
                  type="number"
                  min="0"
                  style="width: 3em"
                />
                级的题卡
              </div>

              <div class="filter-checkbox">
                <input
                  v-model="testFilterForm.lastWrong"
                  @change="applyTestFilter"
                  type="checkbox"
                />
                仅包含测试中曾错过的题卡
              </div>

              <div class="filter-checkbox">
                <input
                  v-model="testFilterForm.lessThan1"
                  @change="applyTestFilter"
                  type="checkbox"
                />
                仅包含测试次数少于
                <input
                  v-model.lazy="testTimes"
                  @change="applyTestFilter"
                  type="number"
                  min="1"
                  style="width: 3em"
                />
                次的题卡
              </div>

              <div class="filter-checkbox">
                <input
                  v-model="testFilterForm.excludeFiveCorrect"
                  @change="applyTestFilter"
                  type="checkbox"
                />
                排除最后连续
                <input
                  v-model.lazy="correctDays"
                  @change="applyTestFilter"
                  type="number"
                  min="1"
                  style="width: 3em"
                />
                次测试正确的题卡
              </div>
              <div class="filter-checkbox">
                排除关键字
                <input
                  v-model="excludedKeyWord"
                  type="text"
                  style="width: 10em"
                />
              </div>
              <div class="filter-checkbox">
                <input
                  v-model="testFilterForm.allowInterval"
                  @change="applyTestFilter"
                  type="checkbox"
                />
                测试间隔天数:
                <input
                  v-model.lazy="testInterval"
                  @change="applyTestFilter"
                  placeholder="各次测试间隔天数，以空格来分隔。"
                  type="text"
                />
              </div>
            </div>
            <div
              class="filter-actions"
              style="display: flex; justify-content: right"
            >
              <button @click="resetTestFilter" class="reset-btn">重置</button>
            </div>
          </div>
        </div>

        <div
          class="test-content"
          v-if="filteredTestMistaker.length !== 0"
          style="flex-grow: 1; overflow-y: auto"
        >
          <!-- 当前题目显示 -->
          <div class="current-question">
            <div
              class="question-header"
              style="display: flex; justify-content: space-between"
            >
              <span style="margin: 0">
                {{ addToday }}
              </span>
              <div style="display: flex; align-items: center">
                <button
                  style="background: transparent; color: black"
                  v-if="
                    !String(
                      filteredTestMistaker[currentTestIndex].reviewDate
                    ).split(',')[1] ||
                    Number(
                      String(
                        filteredTestMistaker[currentTestIndex].reviewDate
                      ).split(',')[1]
                    ) == 0
                  "
                  class="read-btn"
                  @click="switchFav(filteredTestMistaker[currentTestIndex])"
                >
                  <i class="material-icons">star_border</i>
                </button>
                <button
                  style="background: transparent; color: black"
                  v-else
                  class="read-btn"
                  @click="switchFav(filteredTestMistaker[currentTestIndex])"
                >
                  <i class="material-icons" style="color: blue">star</i>
                </button>
                <div>
                  <div class="error-importance">
                    <!-- 掌握程度（9级） -->
                    <div>
                      <label>掌握程度：</label>
                      <span
                        >{{
                          filteredTestMistaker[currentTestIndex]
                            ?.importantLevel
                        }}级</span
                      >
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- 标签 -->
            <div
              v-if="filteredTestMistaker[currentTestIndex].errorType"
              class="answer-section"
            >
              <strong>标签：</strong>
              <span>{{
                filteredTestMistaker[currentTestIndex].errorType
              }}</span>
            </div>

            <!-- 题目显示 -->
            <div
              class="original-question"
              @dblclick="openQuestionEditor(currentTestIndex, 4)"
            >
              <div style="display: flex; align-items: center; gap: 10px">
                <strong>
                  题目{{ currentTestIndex + 1 }} ( 题号：{{
                    filteredTestMistaker[currentTestIndex]?.id
                  }}) {{ filteredTestMistaker[currentTestIndex]?.user }}-{{
                    filteredTestMistaker[currentTestIndex]?.subject
                  }}-{{ filteredTestMistaker[currentTestIndex]?.subClass }}:
                </strong>
              </div>
              <div
                v-html="
                  !(
                    filteredTestMistaker[currentTestIndex].question
                      .replace(/<[^>]*>/g, '')
                      .trim().length == 0 &&
                    !/(img|video|audio)/i.test(
                      filteredTestMistaker[currentTestIndex].question || ''
                    )
                  )
                    ? ex(filteredTestMistaker[currentTestIndex].question)
                    : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                "
                @click="handleLinkClick"
                style="
                  min-height: 158px;
                  padding: 8px;
                  margin: 0.25em 0;
                  border: 1px solid lightblue;
                "
                :style="{
                  background: !(
                    filteredTestMistaker[currentTestIndex].question
                      .replace(/<[^>]*>/g, '')
                      .trim().length == 0 &&
                    !/(img|video|audio)/i.test(
                      filteredTestMistaker[currentTestIndex].question || ''
                    )
                  )
                    ? 'white'
                    : '#d4edda',
                }"
              ></div>
            </div>

            <!-- 答案显示区域 -->
            <div
              v-if="showAnswer"
              @dblclick="openQuestionEditor(currentTestIndex, 2)"
              class="answer-section"
              style="background: beige"
            >
              <strong style="color: blue">答案：</strong>
              <div
                v-html="
                  !(
                    filteredTestMistaker[currentTestIndex].answer
                      .replace(/<[^>]*>/g, '')
                      .trim().length == 0 &&
                    !/(img|video|audio)/i.test(
                      filteredTestMistaker[currentTestIndex].answer || ''
                    )
                  )
                    ? ex(filteredTestMistaker[currentTestIndex].answer)
                    : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                "
                @click="handleLinkClick"
                style="
                  min-height: 55px;
                  padding: 8px;
                  margin: 0.25em 0;
                  border: 1px solid lightblue;
                "
                :style="{
                  background: !(
                    filteredTestMistaker[currentTestIndex].answer
                      .replace(/<[^>]*>/g, '')
                      .trim().length == 0 &&
                    !/(img|video|audio)/i.test(
                      filteredTestMistaker[currentTestIndex].answer || ''
                    )
                  )
                    ? 'white'
                    : '#d4edda',
                }"
              ></div>
            </div>

            <!-- 可编辑解析 -->
            <div
              style="margin-top: 1em"
              v-if="showAnswer"
              @dblclick="openQuestionEditor(currentTestIndex, 3)"
            >
              <strong style="color: blue">解析：</strong>
              <audio-clips
                :target="filteredTestMistaker[currentTestIndex]"
                field="questionAudios"
                label="题目"
              />
              <div>
                <div
                  v-html="
                    !(
                      filteredTestMistaker[currentTestIndex].correctIdea
                        .replace(/<[^>]*>/g, '')
                        .trim().length == 0 &&
                      !/(img|video|audio)/i.test(
                        filteredTestMistaker[currentTestIndex].correctIdea || ''
                      )
                    )
                      ? ex(filteredTestMistaker[currentTestIndex].correctIdea)
                      : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                  "
                  @click="handleLinkClick"
                  style="
                    min-height: 55px;
                    padding: 8px;
                    margin: 0.25em 0;
                    border: 1px solid lightblue;
                  "
                  :style="{
                    background: !(
                      filteredTestMistaker[currentTestIndex].correctIdea
                        .replace(/<[^>]*>/g, '')
                        .trim().length == 0 &&
                      !/(img|video|audio)/i.test(
                        filteredTestMistaker[currentTestIndex].correctIdea || ''
                      )
                    )
                      ? 'white'
                      : '#d4edda',
                  }"
                ></div>
              </div>
            </div>

            <!-- 可编辑完整试卷 -->
            <div
              style="margin-top: 1em"
              v-if="showAnswer"
              @dblclick="openQuestionEditor(currentTestIndex, 5)"
            >
              <strong style="color: blue">完整试卷：</strong>
              <div>
                <div
                  v-html="
                    !(
                      getOriginalText(filteredTestMistaker[currentTestIndex])
                        .replace(/<[^>]*>/g, '')
                        .trim().length == 0 &&
                      !/(img|video|audio)/i.test(
                        getOriginalText(
                          filteredTestMistaker[currentTestIndex]
                        ) || ''
                      )
                    )
                      ? ex(
                          getOriginalText(
                            filteredTestMistaker[currentTestIndex]
                          )
                        )
                      : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                  "
                  @click="handleLinkClick"
                  style="
                    min-height: 55px;
                    padding: 8px;
                    margin: 0.25em 0;
                    border: 1px solid lightblue;
                  "
                  :style="{
                    background: !(
                      getOriginalText(filteredTestMistaker[currentTestIndex])
                        .replace(/<[^>]*>/g, '')
                        .trim().length == 0 &&
                      !/(img|video|audio)/i.test(
                        getOriginalText(
                          filteredTestMistaker[currentTestIndex]
                        ) || ''
                      )
                    )
                      ? 'white'
                      : '#d4edda',
                  }"
                ></div>
              </div>
            </div>

            <div v-if="showAnswer" style="margin: 16px 0">
              <strong style="color: green">考点总结：</strong>
              <div
                class="v-html-content"
                v-html="
                  ex(
                    finalQuestionTypeSummary.find(
                      (i) =>
                        i.subject ===
                          filteredTestMistaker[
                            currentTestIndex
                          ].subject?.trim() &&
                        i.subClass ===
                          filteredTestMistaker[
                            currentTestIndex
                          ].subClass?.trim()
                    )?.questionTypeSummary || '无'
                  )
                "
                @click="handleLinkClick"
              ></div>
              <div class="small-imgs-wrap">
                <img
                  v-for="(url, idx) in finalQuestionTypeSummary.find(
                    (i) =>
                      i.subject ===
                        filteredTestMistaker[
                          currentTestIndex
                        ].subject?.trim() &&
                      i.subClass ===
                        filteredTestMistaker[currentTestIndex].subClass?.trim()
                  )?.questionTypeImgUrls || []"
                  :key="idx"
                  :src="url"
                  alt="原题"
                  class="small-img"
                  @click="openImageViewer(url)"
                />
              </div>
            </div>
          </div>
        </div>
        <!-- 导航按钮 -->
        <div v-if="filteredTestMistaker.length !== 0" class="test-navigation">
          <div>
            <button @click="finishTest" class="check-answer-btn">
              结束测试
            </button>
          </div>
          <div v-if="testResult == null || !showAnswer" class="answer-buttons">
            <button @click="recordAnswer(true)" class="correct-btn">
              正确
            </button>
            <button @click="recordAnswer(false)" class="wrong-btn">错误</button>
          </div>
          <div v-if="!(testResult == null || !showAnswer)">
            <button @click="nextQuestion" class="next-btn">下一题</button>
          </div>
          <div v-if="!showAnswer" class="check-answer-section">
            <button @click="checkAnswer" class="check-answer-btn">
              查看答案
            </button>
          </div>
          <div v-if="showAnswer" style="display: flex; gap: 2px">
            <button @click="editCurrentTestQuestion" class="check-answer-btn">
              编辑
            </button>
            <button
              @click="deleteError(filteredTestMistaker[currentTestIndex].id)"
              class="check-answer-btn"
            >
              删除
            </button>
          </div>
        </div>
      </div>

      <!-- 综合汇总视图 -->
      <div v-if="currentView === 'subjectSummary'" class="subject-summary-view">
        <div
          style="
            display: flex;
            justify-content: space-between;
            align-items: center;
          "
        >
          <h3>文档汇总</h3>
          <div style="display: flex; align-items: center; gap: 10px">
            <!-- 新增：全部展开/收起按钮 -->
            <span
              v-if="!isAllSubjectSummaryExpanded && finalSubjectSummary.length"
              @click="toggleSubjectSummaryExpandAll"
              style="
                background: white;
                cursor: pointer;
                padding: 4px 8px;
                border-radius: 4px;
              "
            >
              ▶
            </span>
            <span
              v-if="isAllSubjectSummaryExpanded && finalSubjectSummary.length"
              @click="toggleSubjectSummaryExpandAll"
              style="
                background: white;
                cursor: pointer;
                padding: 4px 8px;
                border-radius: 4px;
              "
            >
              ▼
            </span>

            <button @click="openAddSubjectSummaryModal" class="add-task-btn">
              添加
            </button>
          </div>
        </div>

        <div
          class="summary-list"
          style="margin-top: 0px"
          v-if="finalSubjectSummary.length"
        >
          <div
            class="summary-item"
            v-for="(item, index) in finalSubjectSummary"
            :key="index"
          >
            <!-- 修改头部，添加展开/收起按钮 -->
            <div
              class="summary-header"
              style="
                display: flex;
                justify-content: space-between;
                align-items: center;
                cursor: pointer;
              "
              @click="toggleSubjectSummary(index)"
            >
              <div style="display: flex; align-items: center; gap: 10px">
                <span
                  class="collapse-icon"
                  :class="{ rotated: !isSubjectSummaryExpanded(index) }"
                >
                  ▼
                </span>
                <span v-if="item.subject?.trim()" class="subject-title">{{
                  item.subject
                }}</span>
                <span v-if="item.title?.trim()" class="subject-title">{{
                  item.title
                }}</span>
              </div>

              <div
                class="error-actions"
                style="display: flex; flex-wrap: nowrap; flex-shrink: 0"
              >
                <button
                  @click="editSubjectSummary(index)"
                  class="read-btn"
                  title="编辑文档汇总"
                >
                  编辑
                </button>
                <button
                  @click="deleteSubjectSummary(index)"
                  class="read-btn"
                  title="删除文档汇总"
                >
                  删除
                </button>
              </div>
            </div>

            <!-- 内容区域，根据展开状态显示 -->
            <div
              class="summary-content"
              v-show="isSubjectSummaryExpanded(index)"
            >
              <div
                v-if="item.subjectSummary?.trim()"
                class="summary-text"
                v-html="ex(item.subjectSummary)"
                @click="handleLinkClick"
              ></div>
            </div>
            <div
              v-if="item.subjectImgUrls"
              class="small-imgs-wrap"
              v-show="isSubjectSummaryExpanded(index)"
            ></div>
          </div>
        </div>

        <div v-else class="empty-tip">
          暂无文档汇总数据！可在此记录各类信息。
        </div>
        <hr style="border: none; border-top: 1px solid black; height: 0" />
        <div
          style="
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
          "
        >
          <h3 style="margin: 20px 0 10px 0">资料汇总</h3>

          <!-- 上传按钮 -->
          <div style="margin-bottom: 15px">
            <input
              type="file"
              style="display: none"
              accept="*"
              @change="handleBackupFileUpload"
              ref="backupFileInput"
              multiple
            />
            <button
              class="action"
              @click="triggerBackupFileUpload"
              style="
                background-color: #4caf50;
                color: white;
                padding: 2px;
                border-radius: 4px;
                cursor: pointer;
              "
            >
              <i style="color: white; font-size: 1em" class="material-icons"
                >cloud_upload</i
              >
              上传文件
            </button>
            <span style="margin-left: 10px; color: #666; font-size: 14px"
              >支持上传任意类型文件，将保存到mistakebook.json（请尽量不要上传大文件，以免每次与服务器同步时产生过多流量）。</span
            >
          </div>

          <!-- 资料列表 -->
          <div class="backup-list" v-if="backupFiles.length">
            <div
              class="backup-item"
              v-for="(file, index) in backupFiles"
              :key="file.id"
            >
              <div
                style="
                  display: flex;
                  align-items: center;
                  justify-content: space-between;
                  padding: 10px;
                  border-bottom: 1px solid #eee;
                  background: #f5f5f5;
                  margin-bottom: 6px;
                "
              >
                <div style="display: flex; align-items: center">
                  <i
                    class="material-icons"
                    style="color: #4caf50; margin-right: 8px"
                    >description</i
                  >
                  <span class="backup-file-name">{{ file.name }}</span>
                </div>
                <div style="display: flex; flex-wrap: nowrap; flex-shrink: 0">
                  <button
                    class="read-btn"
                    @click="downloadBackupFile(index)"
                    style="
                      background-color: #2196f3;
                      color: white;
                      padding: 4px 12px;
                      border-radius: 4px;
                      font-size: 12px;
                    "
                  >
                    下载
                  </button>
                  <button
                    class="read-btn"
                    @click="deleteBackupFile(index)"
                    style="
                      background-color: #f44336;
                      color: white;
                      padding: 4px 12px;
                      border-radius: 4px;
                      font-size: 12px;
                    "
                  >
                    删除
                  </button>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="empty-tip">
            暂无备份资料，点击上方按钮上传文件。
          </div>
        </div>
      </div>

      <!-- 文档汇总编辑框 -->
      <div class="modal" v-if="showSubjectSummaryModal">
        <div class="modal-content subject-summary-modal">
          <div class="modal-body">
            <div class="form-group">
              <div
                style="
                  display: flex;
                  justify-content: space-between;
                  align-items: center;
                "
              >
                <span>项目：<span class="required">*</span></span>
                <span class="modal-actions">
                  <button @click="cancelNow" class="cancel-btn">取消</button>
                  <button @click="saveNow" class="save-btn">保存</button>
                </span>
              </div>
              <input
                v-model="form.title"
                type="text"
                style="width: 100%"
                placeholder="请输入项目名称"
              />
              <div style="border: 1px solid #ccc">
                <!-- 工具栏 -->
                <Toolbar
                  style="border-bottom: 1px solid #ccc"
                  :editor="editor1"
                  mode="simple"
                  :defaultConfig="toolbarConfig"
                />
                <!-- 编辑器 -->
                <Editor
                  style="height: 500px"
                  :editor="editor1"
                  mode="simple"
                  v-model.lazy="form.subjectSummary"
                  :defaultConfig="editorConfig1"
                  @onCreated="onCreated1"
                />
              </div>
            </div>

            <!-- 文档汇总图片上传 -->
            <div class="form-group">
              <div>
                文档汇总图片：
                <span>
                  <input
                    type="file"
                    style="display: none"
                    accept="image/*"
                    @change="previewImg('subject', $event)"
                    multiple
                    ref="subject"
                  />
                  <button class="action" @click="uploadFile(2)">
                    <i
                      style="color: blue; font-size: 1.2em"
                      class="material-icons"
                      >attachment</i
                    >
                  </button>
                </span>
              </div>

              <!-- 多图预览 + 删除按钮 -->
              <div v-if="form.subjectImgUrls?.length" class="imgs-preview">
                <div
                  class="img-preview-item"
                  v-for="(url, index) in form.subjectImgUrls"
                  :key="`subject-${index}`"
                >
                  <img
                    :src="url"
                    alt="文档汇总图片剪裁"
                    @click="toCropOriginalImage(4, url, index)"
                  />
                  <span
                    class="img-erase-btn"
                    title="手动擦除笔迹"
                    @click="toEraseImage(4, url, index)"
                    >擦</span
                  >
                  <span
                    class="img-delete-btn"
                    @click="deleteImg('subject', index)"
                    >×</span
                  >
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <Mindmap
        v-if="currentView === 'mindMaps'"
        :embedded="true"
        :initial-mind-maps="dtMindMaps"
        @update:mind-maps="onMindMapsUpdated"
        @page-change="mindmapPage = $event"
        @blank-visibility="dtShowAllBlanks = $event"
        @open-question="openLink"
      />

      <!-- 题卡列表视图 -->
      <div v-if="currentView === 'cardList'" class="card-list-view">
        <div class="card-list-header">
          <div style="display: flex; align-items: center">
            <h3>题卡列表({{ questionCards.length }})&nbsp;</h3>
            <span class="filter-header" @click="toggleTestFilter">
              <span class="filter-arrow" :class="{ up: showTestFilterPanel }"
                >↓</span
              >
            </span>
          </div>
          <div style="display: flex; gap: 10px; align-items: center">
            <!-- 新增：展开全部/收起全部按钮 -->
            <span
              v-if="!isAllCardGroupsExpanded"
              @click="expandAllCardGroups"
              style="
                background: white;
                cursor: pointer;
                padding: 4px 8px;
                border-radius: 4px;
              "
            >
              ▶
            </span>
            <span
              v-if="isAllCardGroupsExpanded"
              @click="collapseAllCardGroups"
              style="
                background: white;
                cursor: pointer;
                padding: 4px 8px;
                border-radius: 4px;
              "
            >
              ▼
            </span>
            <button
              @click="switchView('readingCard')"
              class="reading-btn"
              :disabled="questionCards.length === 0"
            >
              <i class="material-icons"></i>
              朗读
            </button>
            <button
              @click="printQuestionCards"
              class="print-cards-btn"
              :disabled="questionCards.length === 0"
            >
              <i class="material-icons"></i>
              打印
            </button>
          </div>
        </div>

        <!-- 新增测试筛选面板 -->
        <div class="test-filter-panel" v-if="showTestFilterPanel">
          <div class="filter-form">
            <div class="filter-row">
              <div class="filter-item">
                用户：
                <input
                  v-model="testFilterForm.user"
                  type="text"
                  placeholder="筛选用户"
                />
                <!-- 用户候选列表（去重） -->
                <div class="candidate-list" v-if="uniqueUsers?.length">
                  <span class="candidate-label">已有：</span>
                  <span
                    class="candidate-item"
                    v-for="item in uniqueUsers"
                    :key="`user-${item}`"
                    @click="append2('user', item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>

              <div class="filter-item">
                科目：
                <input
                  v-model="testFilterForm.subject"
                  type="text"
                  placeholder="筛选科目"
                />
                <!-- 科目候选列表（去重） -->
                <div class="candidate-list" v-if="uniqueSubjects?.length">
                  <span class="candidate-label">已有：</span>
                  <span
                    class="candidate-item"
                    v-for="item in uniqueSubjects"
                    :key="`subject-${item}`"
                    @click="append2('subject', item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>
              <div class="filter-item">
                包含关键字：
                <input
                  v-model="testFilterForm.keyword"
                  type="text"
                  placeholder="多个关键字用空格分开，搜索考点、题目、答案、解析等"
                />
                <!-- 考点候选列表（去重） -->
                <div class="candidate-list" v-if="uniqueAllSubClasses?.length">
                  <span class="candidate-label">如：</span>
                  <span
                    class="candidate-item"
                    v-for="item in uniqueAllSubClasses"
                    :key="`subClass-${item}`"
                    @click="append2('keyword', item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>

              <div class="filter-item">
                试卷标签：
                <input
                  v-model="testFilterForm.paperTags"
                  @change="applyTestFilter"
                  type="text"
                  placeholder="多值用空格分开"
                />
                <div
                  class="candidate-list"
                  v-if="
                    paperTagsFor(testFilterForm.user, testFilterForm.subject)
                      .length
                  "
                >
                  <span
                    @click="editHave(4)"
                    class="candidate-label paper-candidate-edit"
                    title="点击重命名已有试卷标签"
                    >已有：</span
                  >
                  <span
                    class="candidate-item"
                    v-for="tag in paperTagsFor(
                      testFilterForm.user,
                      testFilterForm.subject
                    )"
                    :key="`test-paper-tags-${tag}`"
                    @click="appendPaperTag(testFilterForm, 'paperTags', tag)"
                  >
                    {{ tag }}
                  </span>
                </div>
              </div>
            </div>

            <div class="filter-row">
              <div>
                <input v-model="reverseList" type="checkbox" />
                题号倒序排列
              </div>
              <div class="filter-checkbox">
                <input
                  v-model="testFilterForm.excludeTodayTested"
                  @change="applyTestFilter"
                  type="checkbox"
                />
                排除今日已测试题卡
              </div>
              <div class="filter-checkbox">
                <input v-model="testFilterForm.fav" type="checkbox" />
                仅包含收藏的题卡
              </div>
              <div class="filter-checkbox">
                <input
                  v-model="testFilterForm.specialIL"
                  @change="applyTestFilter"
                  type="checkbox"
                />
                仅包含掌握程度为
                <input
                  v-model.lazy="testFilterForm.importantLevel"
                  @change="applyTestFilter"
                  type="number"
                  min="0"
                  style="width: 3em"
                />
                级的题卡
              </div>

              <div class="filter-checkbox">
                <input v-model="testFilterForm.lastWrong" type="checkbox" />
                仅包含测试中曾错过的题卡
              </div>
              <div class="filter-checkbox">
                <input v-model="testFilterForm.lessThan1" type="checkbox" />
                仅包含测试次数少于
                <input
                  v-model.lazy="testTimes"
                  type="number"
                  min="1"
                  style="width: 3em"
                />
                次的题卡
              </div>

              <div class="filter-checkbox">
                <input
                  v-model="testFilterForm.excludeFiveCorrect"
                  type="checkbox"
                />
                排除最后连续
                <input
                  v-model.lazy="correctDays"
                  type="number"
                  style="width: 3em"
                />
                次测试正确的题卡
              </div>
              <div class="filter-checkbox">
                排除关键字
                <input
                  v-model="excludedKeyWord"
                  type="text"
                  style="width: 10em"
                />
              </div>
              <div class="filter-checkbox">
                <input
                  v-model="testFilterForm.allowInterval"
                  @change="applyTestFilter"
                  type="checkbox"
                />
                测试间隔天数:
                <input
                  v-model.lazy="testInterval"
                  @change="applyTestFilter"
                  placeholder="各次测试间隔天数，以空格来分隔。"
                  type="text"
                />
              </div>
            </div>
            <div
              class="filter-actions"
              style="display: flex; justify-content: right"
            >
              <button @click="resetTestFilter" class="reset-btn">重置</button>
            </div>
          </div>
        </div>

        <div class="table-container">
          <!-- 分组显示 -->
          <div v-if="groupedQuestionCards.length > 0" class="grouped-cards">
            <!-- 遍历每个分组 -->
            <div
              v-for="group in groupedQuestionCards"
              :key="group.key"
              class="question-group"
            >
              <!-- 分组标题 -->
              <div
                class="group-header"
                style="display: block"
                @click="toggleCardGroup(group.key)"
              >
                <div
                  class="group-title"
                  style="display: flex; justify-content: space-between"
                >
                  <span>
                    <span
                      class="collapse-icon"
                      :class="{ rotated: !isGroupExpanded(group.key) }"
                      >▼</span
                    >
                    <span class="group-name">
                      {{ group.user }} - {{ group.subject }} -
                      {{ group.subClass }}
                    </span>
                    <span class="group-count"
                      >（共 {{ group.cards.length }} 题）</span
                    >
                  </span>
                </div>
              </div>

              <!-- 分组内容（可折叠） -->
              <div v-if="isGroupExpanded(group.key)" class="group-content">
                <table class="card-table">
                  <thead>
                    <tr>
                      <th style="width: 4em">题号</th>
                      <!-- 剩余三列瓜分剩下空间，用百分比即可 -->
                      <th style="width: 2.5em">测试历史</th>
                      <th style="width: 45%">题目</th>
                      <th style="width: 45%">答案与解析</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr
                      v-for="item in group.cards"
                      :key="item.id"
                      :class="{
                        expanded: expandedCardIds.has(item.id),
                      }"
                      @click="toggleCardExpand(item.id)"
                    >
                      <td class="text-center">
                        <div
                          style="
                            display: flex;
                            flex-direction: column;
                            align-items: center;
                            gap: 4px;
                          "
                        >
                          <span>{{ item.id }}</span>
                          <button
                            class="read-btn"
                            style="
                              background-color: transparent;
                              margin: 0;
                              padding: 2px;
                            "
                            @click="editError(item, 1)"
                          >
                            <i
                              style="color: blue; font-size: 1.2em"
                              class="material-icons"
                              >edit</i
                            >
                          </button>

                          <button
                            class="read-btn"
                            style="
                              background-color: transparent;
                              margin: 0;
                              padding: 2px;
                            "
                            @click="deleteError(item.id)"
                          >
                            <i
                              style="color: blue; font-size: 1.2em"
                              class="material-icons"
                              >delete</i
                            >
                          </button>

                          <button
                            style="
                              background: transparent;
                              color: black;
                              margin: 0;
                              padding: 2px;
                            "
                            v-if="
                              !String(item.reviewDate).split(',')[1] ||
                              Number(String(item.reviewDate).split(',')[1]) == 0
                            "
                            class="read-btn"
                            @click.stop="switchFav(item, 1)"
                          >
                            <i class="material-icons" style="font-size: 1em"
                              >star_border</i
                            >
                          </button>
                          <button
                            style="
                              background: transparent;
                              color: black;
                              margin: 0;
                              padding: 2px;
                            "
                            v-else
                            class="read-btn"
                            @click.stop="switchFav(item, 1)"
                          >
                            <i
                              class="material-icons"
                              style="font-size: 1em; color: blue"
                              >star</i
                            >
                          </button>
                          <span
                            style="
                              background: springgreen;
                              border-radius: 5px;
                              padding: 2px;
                              cursor: pointer;
                            "
                            @click.stop="addReview(item, 1)"
                            >{{ item.importantLevel }}级</span
                          >
                        </div>
                      </td>
                      <td class="text-center history-test">
                        <div
                          v-if="item.reviewResult && item.reviewResult.length"
                        >
                          <span
                            v-for="(result, idx) in item.reviewResult"
                            :key="idx"
                            class="test-result-icon"
                            :class="result === 1 ? 'correct' : 'wrong'"
                            :title="`第${idx + 1}次测试: ${
                              result === 1 ? '正确' : '错误'
                            }`"
                          >
                            {{ result === 1 ? "对" : "错" }}
                          </span>
                        </div>
                        <div v-else class="no-test">暂无测试</div>
                      </td>

                      <td class="answer-content">
                        <div
                          v-html="ex(item.question)"
                          @click="handleCardImageClick($event)"
                        ></div>
                      </td>
                      <td class="answer-content">
                        <div
                          @click="handleCardImageClick($event)"
                          :style="{
                            visibility: expandedCardIds.has(item.id)
                              ? 'visible'
                              : 'hidden',
                          }"
                        >
                          <div
                            v-html="ex(item.answer)"
                            @click="handleLinkClick"
                          ></div>

                          <div
                            v-if="
                              !(
                                item?.correctIdea.replace(/<[^>]*>/g, '').trim()
                                  .length == 0 &&
                                !/(img|video|audio)/i.test(
                                  item.correctIdea || ''
                                )
                              )
                            "
                          >
                            <hr
                              style="
                                border: none;
                                border-top: 1px solid black;
                                height: 0;
                              "
                            />
                            <div style="color: blue">解析：</div>
                            <div
                              v-html="ex(item.correctIdea)"
                              @click="handleLinkClick"
                            ></div>
                          </div>
                          <span class="no-print">
                            <audio-clips
                              :target="item"
                              field="questionAudios"
                              label="题目"
                            />
                          </span>
                        </div>
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>
          </div>

          <div v-else class="empty-tip">暂无题卡数据，请先添加题卡。</div>
        </div>
      </div>

      <!-- 打印试卷视图 -->
      <div v-if="currentView === 'printPaper'" class="print-paper-view">
        <div class="print-header">
          <h3>试卷生成</h3>
          <div class="print-actions">
            <button @click="selectAllSimilar" class="print-btn">全选</button>
            <button @click="deselectAllSimilar" class="print-btn">
              全不选
            </button>
            <button @click="generatePaper" class="print-btn generate-btn">
              生成试卷
            </button>
          </div>
        </div>

        <div class="similar-list">
          <div v-if="filteredSimilarItems.length === 0" class="empty-tip">
            暂无举一反三题目
          </div>

          <div v-else>
            <div class="similar-count">
              共找到 {{ filteredSimilarItems.length }} 道举一反三题目
            </div>

            <div class="similar-items">
              <div
                v-for="(item, index) in filteredSimilarItems"
                :key="item.id"
                class="similar-item"
              >
                <label class="similar-checkbox">
                  <input
                    type="checkbox"
                    v-model="selectedSimilarIds"
                    :value="item.id"
                    class="checkbox-input"
                  />
                  <span class="checkmark"></span>
                  <span class="item-number">{{ index + 1 }}</span>
                </label>

                <div class="similar-content">
                  <div class="similar-meta">
                    <span class="subject-tag">{{ item.subject }}</span>
                    <span class="subclass-tag">{{ item.subClass }}</span>
                  </div>
                  <div
                    class="similar-actions"
                    style="
                      display: flex;
                      justify-content: flex-end;
                      margin-top: 10px;
                      gap: 8px;
                    "
                  >
                    <button class="read-btn" @click="editSimilarItem(item)">
                      编辑
                    </button>
                    <button
                      class="read-btn"
                      @click="deleteSimilarItem(item.id)"
                    >
                      删除
                    </button>
                  </div>

                  <div
                    class="similar-text"
                    v-if="item.similarText"
                    v-html="ex(item.similarText)"
                    @click="handleLinkClick"
                  ></div>

                  <div
                    v-if="item.similarImgUrls?.length"
                    class="similar-images"
                  ></div>

                  <div v-if="getOriginalText(item)" class="original-reference">
                    <strong>原题参考：</strong>
                    <span
                      v-html="ex(getOriginalText(item))"
                      @click="handleLinkClick"
                    ></span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- 试卷预览弹窗 -->
        <div class="modal" v-if="showPaperPreview">
          <div class="modal-content paper-preview-modal">
            <div class="preview-header">
              <h4>试卷预览</h4>
              <div class="preview-actions">
                <button @click="printPaper" class="print-btn">
                  打印试卷/导出PDF
                </button>
                <button @click="closePaperPreview" class="cancel-btn">
                  关闭
                </button>
              </div>
            </div>

            <div class="paper-content" id="paperContent">
              <div class="paper-header">
                <h2>错题举一反三练习卷</h2>
                <div class="paper-meta">
                  <p>
                    生成时间：{{ new Date().toLocaleDateString() }}
                    {{ new Date().toLocaleTimeString() }}
                  </p>
                  <p>题目数量：{{ selectedSimilarItems.length }} 题</p>
                </div>
              </div>

              <div class="questions-container">
                <div
                  v-for="(item, index) in selectedSimilarItems"
                  :key="item.id"
                  class="question-item"
                >
                  <div class="question-number">{{ index + 1 }}.</div>
                  <div class="question-content">
                    <div
                      v-if="item.similarText"
                      v-html="ex(item.similarText)"
                      @click="handleLinkClick"
                      class="question-text"
                    ></div>

                    <div
                      v-if="item.similarImgUrls?.length"
                      class="question-images"
                    ></div>

                    <div class="answer-space">
                      <p>解：</p>
                      <div class="answer-lines"></div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 从试卷添加题目视图 -->
      <div
        v-if="currentView === 'paperAdd'"
        class="add-view paper-add-view"
        @dblclick="onPaperImageDblClick"
      >
        <div class="paper-add-title-row">
          <h3>{{ paperEditTarget ? "试卷" : "从试卷添加题目" }}</h3>
          <label class="paper-auto-add-toggle">
            <input v-model="paperAutoAdd" type="checkbox" />
            将截图自动填入题卡题目和答案（适合于已订正的试卷）
            <button
              type="button"
              class="paper-auto-add-help-btn"
              title="查看帮助"
              @click.stop="showPaperAutoAddHelp = true"
            >
              ?
            </button>
          </label>
        </div>

        <div class="form-section basic-info-section paper-basic-section">
          <div class="form-group paper-date-group">
            <span class="paper-inline-label">日期</span>
            <span class="paper-date-text">{{
              formatDateWithWeek(paperAddForm.addDate)
            }}</span>
            <input
              style="width: 15em"
              v-model="paperAddForm.addDate"
              type="date"
            />
          </div>
        </div>

        <div
          class="form-section detailed-content-section paper-upload-section"
          style="background-color: #f0f8ff"
        >
          <div class="form-group">
            <label>{{ paperEditTarget ? "试卷" : "添加试卷" }}</label>
            <template v-if="!paperEditTarget">
              <input
                type="file"
                style="display: none"
                accept="image/*"
                multiple
                ref="paperOriginal"
                @change="previewPaperImages"
              />
              <button
                type="button"
                :disabled="paperImageUploading"
                @click="$refs.paperOriginal.click()"
              >
                {{
                  paperImageUploading
                    ? `正在转换 ${paperUploadProgress.current}/${paperUploadProgress.total}...`
                    : "选择并上传试卷"
                }}
              </button>
              <span class="paper-upload-tip"
                >可同时上传多张不同用户和科目的试卷，各题目的完整试卷将根据截图来源自动匹配。</span
              >
            </template>
            <button
              v-else
              type="button"
              class="paper-edit-cancel-btn"
              @click="cancelPaperEdit"
            >
              取消编辑，返回试卷列表
            </button>
            <div v-if="paperAddForm.originalImgUrls.length" class="paper-rows">
              <div
                class="paper-row"
                v-for="(paper, index) in paperAddForm.originalImgUrls"
                :key="paper.id"
              >
                <div class="paper-thumb">
                  <img
                    :src="paper.url"
                    alt="试卷预览"
                    @click="openImageViewer(paper.url)"
                  />
                  <span
                    class="img-edit-btn"
                    title="裁剪试卷图片"
                    @click="toCropOriginalImage(11, paper.url, index)"
                    >✎</span
                  >
                  <span
                    v-if="!paperEditTarget"
                    class="img-delete-btn"
                    @click="deletePaperImage(paper.id)"
                    >×</span
                  >
                </div>
                <div class="paper-meta">
                  <div class="paper-meta-line">
                    <span>第 {{ index + 1 }} 张</span>
                    <audio-clips :target="paper" field="audios" label="试卷" />
                  </div>
                  <div class="paper-meta-line">
                    <span class="paper-meta-label">用户：</span>
                    <div class="paper-meta-combo">
                      <input
                        v-model="paper.user"
                        type="text"
                        placeholder="选择或输入用户"
                        class="paper-meta-input"
                        autocomplete="off"
                        @focus="openPaperMetaMenu(paper, 'user')"
                        @click="openPaperMetaMenu(paper, 'user')"
                      />
                      <span
                        class="paper-meta-caret"
                        @mousedown.prevent
                        @click.stop="togglePaperMetaMenu(paper, 'user')"
                        >▾</span
                      >
                      <div
                        v-if="isPaperMetaMenuOpen(paper, 'user')"
                        class="paper-meta-menu"
                        @mousedown.prevent
                      >
                        <div
                          v-for="opt in paperMetaOptions(paper, 'user')"
                          :key="`paper-user-${paper.id}-${opt}`"
                          class="paper-meta-menu-item"
                          :class="{ active: paper.user === opt }"
                          @click.stop="selectPaperMeta(paper, 'user', opt)"
                        >
                          {{ opt }}
                        </div>
                        <div
                          v-if="!paperMetaOptions(paper, 'user').length"
                          class="paper-meta-menu-empty"
                        >
                          无可选项，直接输入即可
                        </div>
                      </div>
                    </div>
                  </div>
                  <div class="paper-meta-line">
                    <span class="paper-meta-label">科目：</span>
                    <div class="paper-meta-combo">
                      <input
                        v-model="paper.subject"
                        type="text"
                        placeholder="选择或输入科目"
                        class="paper-meta-input"
                        autocomplete="off"
                        @focus="openPaperMetaMenu(paper, 'subject')"
                        @click="openPaperMetaMenu(paper, 'subject')"
                      />
                      <span
                        class="paper-meta-caret"
                        @mousedown.prevent
                        @click.stop="togglePaperMetaMenu(paper, 'subject')"
                        >▾</span
                      >
                      <div
                        v-if="isPaperMetaMenuOpen(paper, 'subject')"
                        class="paper-meta-menu"
                        @mousedown.prevent
                      >
                        <div
                          v-for="opt in paperMetaOptions(paper, 'subject')"
                          :key="`paper-subject-${paper.id}-${opt}`"
                          class="paper-meta-menu-item"
                          :class="{ active: paper.subject === opt }"
                          @click.stop="selectPaperMeta(paper, 'subject', opt)"
                        >
                          {{ opt }}
                        </div>
                        <div
                          v-if="!paperMetaOptions(paper, 'subject').length"
                          class="paper-meta-menu-empty"
                        >
                          无可选项，直接输入即可
                        </div>
                      </div>
                    </div>
                  </div>
                  <div class="paper-meta-line paper-meta-tags-line">
                    <span class="paper-meta-label">试卷标签：</span>
                    <input
                      v-model="paper.paperTags"
                      type="text"
                      placeholder="可不填，多值用空格分开"
                      class="paper-meta-input"
                      autocomplete="off"
                    />
                  </div>
                  <div
                    class="candidate-list"
                    v-if="paperTagsFor(paper.user, paper.subject).length"
                  >
                    <span
                      @click="editHave(4)"
                      class="candidate-label paper-candidate-edit"
                      title="点击重命名已有试卷标签"
                      >已有：</span
                    >
                    <span
                      class="candidate-item"
                      v-for="tag in paperTagsFor(paper.user, paper.subject)"
                      :key="`paper-tags-${paper.id}-${tag}`"
                      @click="appendPaperTag(paper, 'paperTags', tag)"
                    >
                      {{ tag }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div
          v-for="(question, index) in paperAddForm.questions"
          :key="question.uid"
          :id="`paper-question-${question.uid}`"
          class="form-section detailed-content-section paper-question-card"
        >
          <div class="paper-question-heading">
            <h4>题号：{{ paperExpectedIds(question, index) }}</h4>
            <span style="flex: 1"></span>
            <div style="display: flex; align-items: center; gap: 10px">
              <span
                >第 {{ index + 1 }} 道{{
                  paperEditTarget ? "题" : "新题"
                }}</span
              >
              <button
                type="button"
                class="paper-question-delete-btn"
                title="删除此题"
                @click.stop="deletePaperQuestion(index)"
              >
                删除
              </button>
            </div>
          </div>

          <div class="form-group">
            <label>考点（可不填）</label>
            <input
              v-model.lazy="question.subClass"
              type="text"
              placeholder="请输入考点（如：阅读理解）"
            />
            <div
              class="candidate-list"
              v-if="paperSubClassCandidates(question).length"
            >
              <span
                @click="editHave(3)"
                class="candidate-label paper-candidate-edit"
                >已有</span
              >
              <span
                class="candidate-item"
                v-for="item in paperSubClassCandidates(question)"
                :key="`paper-subClass-${question.uid}-${item}`"
                @click="question.subClass = item"
              >
                {{ item }}
              </span>
            </div>
          </div>

          <div class="form-group collapsible-section">
            <div
              class="section-header"
              @click="togglePaperQuestionSection(question, 'questionCard')"
            >
              <label>题卡题目</label>
              <button
                type="button"
                @click="openPaperQuestionCrop(question, 'question')"
                style="margin-left: 1em"
              >
                从试卷截取
              </button>
              <span style="flex-grow: 1"></span>
              <span
                class="collapse-arrow"
                :class="{ rotated: !question.sections.questionCard }"
                >▼</span
              >
            </div>
            <div v-if="question.sections.questionCard">
              <div
                class="paper-wangeditor"
                v-paper-editor="{ question, field: 'question' }"
              ></div>
            </div>
          </div>

          <div class="form-group collapsible-section">
            <div
              class="section-header"
              @click="togglePaperQuestionSection(question, 'answerAnalysis')"
            >
              <label>答案</label>
              <button
                type="button"
                @click="openPaperQuestionCrop(question, 'answer')"
                style="margin-left: 1em"
              >
                从试卷截取
              </button>
              <span style="flex-grow: 1"></span>
              <span
                class="collapse-arrow"
                :class="{ rotated: !question.sections.answerAnalysis }"
                >▼</span
              >
            </div>
            <div v-if="question.sections.answerAnalysis">
              <div
                class="paper-wangeditor"
                v-paper-editor="{ question, field: 'answer' }"
              ></div>
            </div>
          </div>

          <div class="form-group collapsible-section">
            <div
              class="section-header"
              @click="togglePaperQuestionSection(question, 'analysis')"
            >
              <label>解析</label>
              <audio-clips
                style="margin-left: 12px"
                :target="question"
                field="audios"
                label="题目"
              />
              <span style="flex: 1"></span>
              <span
                class="collapse-arrow"
                :class="{ rotated: !question.sections.analysis }"
                >▼</span
              >
            </div>
            <div v-if="question.sections.analysis">
              <div
                class="paper-wangeditor paper-wangeditor-answer"
                v-paper-editor="{ question, field: 'correctIdea' }"
              ></div>
            </div>
          </div>

          <div class="form-group collapsible-section">
            <div
              class="section-header"
              @click="togglePaperQuestionSection(question, 'marks')"
            >
              <label>标识</label>
              <span
                class="collapse-arrow"
                :class="{ rotated: !question.sections.marks }"
                >▼</span
              >
            </div>
            <div v-if="question.sections.marks">
              <div>
                <label>标签：</label>
                <input
                  v-model="question.errorType"
                  type="text"
                  placeholder="请输入标签（多值用空格分割）"
                />
                <div
                  class="candidate-list"
                  v-if="paperErrorTypeCandidates(question).length"
                >
                  <span class="candidate-label">已有：</span>
                  <span
                    class="candidate-item"
                    v-for="item in paperErrorTypeCandidates(question)"
                    :key="`paper-errorType-${question.uid}-${item}`"
                    @click="appendPaperErrorType(question, item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>

              <p style="display: flex; align-items: center">
                <span>收藏：</span>
                <button
                  type="button"
                  style="background: transparent; color: black"
                  class="read-btn"
                  @click.stop="switchFav1(question)"
                >
                  <i
                    class="material-icons"
                    :style="{
                      color:
                        Number(String(question.reviewDate).split(',')[1]) === 1
                          ? 'blue'
                          : 'black',
                    }"
                    >{{
                      Number(String(question.reviewDate).split(",")[1]) === 1
                        ? "star"
                        : "star_border"
                    }}</i
                  >
                </button>
              </p>

              <p style="display: flex; align-items: center">
                <span>掌握程度：</span>&nbsp;&nbsp;&nbsp;&nbsp;
                <span
                  @click="changePaperLevel(question, 0)"
                  class="paper-level-btn"
                  >&#10134;</span
                >&nbsp;
                <span class="candidate-label paper-level-value">{{
                  question.importantLevel
                }}</span
                >&nbsp;
                <span
                  @click="changePaperLevel(question, 1)"
                  class="paper-level-btn"
                  >&#10133;</span
                >
              </p>
            </div>
          </div>
        </div>

        <div class="paper-add-footer">
          <button
            type="button"
            class="paper-add-question-btn"
            @click="addPaperQuestion"
          >
            {{ paperAutoAdd ? "批量添加新题" : "添加新题" }}
          </button>
          <button
            v-if="!paperEditTarget"
            type="button"
            class="paper-draft-btn"
            :disabled="paperDraftSaving || paperImageUploading"
            @click="savePaperAddDraft"
          >
            {{ paperDraftSaving ? "保存中..." : "存为草稿" }}
          </button>
          <button
            type="button"
            class="paper-save-all-btn"
            :disabled="paperAddSaving || paperImageUploading"
            @click="savePaperQuestions"
          >
            {{
              paperAddSaving
                ? "正在保存..."
                : paperEditTarget
                ? "保存修改"
                : "全部保存"
            }}
          </button>
        </div>
      </div>

      <!-- 添加错题视图 -->
      <div v-if="currentView === 'add'" class="add-view">
        <h3 v-if="isEditing">
          {{ showQuestionTypeSummaryModal ? "编辑考点总结" : "编辑题目" }}
          <span
            v-show="!showQuestionTypeSummaryModal"
            style="font-size: 0.8em; margin-left: 10px; color: #666"
          >
            &nbsp;&nbsp;&nbsp;&nbsp;{{ formatDateWithWeek(form.addDate) }}
            <input
              type="date"
              v-model="selectedDate"
              style="margin-left: 8px; font-size: 0.9em"
            />
          </span>
        </h3>
        <h3 v-if="!isEditing" style="align-items: center">
          {{ showQuestionTypeSummaryModal ? "添加考点总结" : "添加题目" }}
          <span
            v-show="!showQuestionTypeSummaryModal"
            style="font-size: 0.8em; margin-left: 10px; color: #666"
          >
            &nbsp;&nbsp;&nbsp;&nbsp;{{ formatDateWithWeek(form.addDate) }}
            <input
              type="date"
              v-model="selectedDate"
              style="margin-left: 8px; font-size: 0.9em"
            />
          </span>
        </h3>
        <!-- 第一部分：题目分类 -->
        <div class="error-form">
          <!-- 第一部分：基本信息 -->
          <div class="form-section basic-info-section">
            <div style="display: flex; gap: 10px">
              <!-- 将原来的用户输入框修改为支持多值 -->
              <div
                v-if="!showQuestionTypeSummaryModal"
                class="form-group"
                style="width: 50%"
              >
                <label>用户：<span class="required">*</span></label>
                <input
                  v-model="form.user"
                  type="text"
                  placeholder="请输入用户名，多个用户用空格分开"
                  required
                />
                <!-- 用户候选列表（去重） -->
                <div class="candidate-list" v-if="uniqueUsers?.length">
                  <span
                    @click="editHave(1)"
                    class="candidate-label"
                    style="
                      cursor: pointer;
                      color: blue;
                      text-decoration: underline;
                    "
                    >已有</span
                  >
                  <span
                    class="candidate-item"
                    v-for="item in uniqueUsers"
                    :key="`user-${item}`"
                    @click="appendCandidate('user', item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>

              <!-- 科目 -->
              <div class="form-group" style="width: 50%">
                <label>科目：<span class="required">*</span> </label>

                <input
                  v-model="form.subject"
                  type="text"
                  placeholder="请输入科目（如：数学）"
                  required
                />

                <!-- 科目候选列表（去重） -->
                <div class="candidate-list" v-if="uniqueSubjects?.length">
                  <span
                    @click="editHave(2)"
                    class="candidate-label"
                    style="
                      cursor: pointer;
                      color: blue;
                      text-decoration: underline;
                    "
                    >已有</span
                  >
                  <span
                    class="candidate-item"
                    v-for="item in uniqueSubjects"
                    :key="`subject-${item}`"
                    @click="appendCandidate('subject', item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>
            </div>
            <div
              style="display: flex; gap: 10px; justify-content: space-between"
            >
              <!-- 考点（单值） -->
              <div class="form-group" style="width: 100%">
                <label>考点：<span class="required">*</span></label>
                <input
                  v-model.lazy="form.subClass"
                  type="text"
                  placeholder="请输入考点（如：函数）"
                  required
                />

                <div class="candidate-list" v-if="uniqueSubClasses?.length">
                  <span
                    @click="editHave(3)"
                    class="candidate-label"
                    style="
                      cursor: pointer;
                      color: blue;
                      text-decoration: underline;
                    "
                    >已有</span
                  >
                  <span
                    class="candidate-item"
                    v-for="item in uniqueSubClasses"
                    :key="`subClass-${item}`"
                    @click="appendCandidate('subClass', item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>
            </div>
            <div
              v-if="!isEditing && !showQuestionTypeSummaryModal"
              style="
                display: flex;
                gap: 1em;
                justify-content: right;
                padding-bottom: 1em;
              "
            >
              <span
                v-if="!batchAdd"
                style="
                  background: springgreen;
                  cursor: pointer;
                  padding: 3px;
                  border-radius: 2em;
                "
                @click="
                  batchQuestion = '';
                  batchAnswer = '';
                  batchAdd = !batchAdd;
                "
              >
                批量添加题目
              </span>
              <span
                style="
                  background: springgreen;
                  cursor: pointer;
                  padding: 3px;
                  border-radius: 2em;
                "
                @click="mergeItem"
              >
                汇总：在已有题目中添加
              </span>
            </div>
          </div>
        </div>

        <div v-if="batchAdd && currentView == 'add'">
          <p style="margin-bottom: 0; color: blue; font-weight: bold">
            题卡题目
          </p>
          <textarea
            style="width: 100%"
            v-model.lazy="batchQuestion"
            rows="5"
            placeholder="必填！每行一题。方便批量添加字词等题卡。"
          ></textarea>
          <p style="margin-bottom: 0; color: blue; font-weight: bold">答案</p>
          <textarea
            style="width: 100%"
            v-model.lazy="batchAnswer"
            rows="5"
            placeholder="选填！每行一题。需要与题卡题目行数一致。"
          ></textarea>
        </div>

        <div v-if="currentView == 'add' && !batchAdd">
          <!-- 考点总结编辑框（当考点不为空时显示） -->
          <div v-if="showQuestionTypeSummaryModal">
            <div class="form-section detailed-content-section">
              <!-- 原题照片（多图上传 + 文字描述） -->
              <div class="form-group">
                <label>考点总结 - {{ form.subClass }}</label>
                <div style="border: 1px solid #ccc">
                  <!-- 工具栏 -->
                  <Toolbar
                    style="border-bottom: 1px solid #ccc"
                    :editor="editor2"
                    mode="simple"
                    :defaultConfig="toolbarConfig"
                  />
                  <!-- 编辑器 -->
                  <Editor
                    style="height: 300px"
                    :editor="editor2"
                    mode="simple"
                    v-model.lazy="form.questionTypeSummary"
                    :defaultConfig="editorConfig2"
                    @onCreated="onCreated2"
                  />
                </div>
              </div>

              <!-- 考点总结图片上传 -->
              <div class="form-group">
                <div>
                  考点总结图片：
                  <span>
                    <input
                      type="file"
                      style="display: none"
                      accept="image/*"
                      @change="previewImg('questionType', $event)"
                      multiple
                      ref="questionType"
                    />
                    <button class="action" @click="uploadFile(1)">
                      <i
                        style="color: blue; font-size: 1.2em"
                        class="material-icons"
                        >attachment</i
                      >
                    </button>
                  </span>
                </div>

                <!-- 多图预览 + 删除按钮 -->
                <div
                  v-if="form.questionTypeImgUrls?.length"
                  class="imgs-preview"
                >
                  <div
                    class="img-preview-item"
                    v-for="(url, index) in form.questionTypeImgUrls"
                    :key="`questionType-${index}`"
                  >
                    <img
                      :src="url"
                      alt="考点总结图片预览"
                      @click="toCropOriginalImage(2, url, index)"
                    />
                    <span
                      class="img-erase-btn"
                      title="手动擦除笔迹"
                      @click="toEraseImage(2, url, index)"
                      >擦</span
                    >
                    <span
                      class="img-delete-btn"
                      @click="deleteImg('questionType', index)"
                      >×</span
                    >
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div v-show="!showQuestionTypeSummaryModal">
            <!-- 第二部分：详细内容 -->
            <div class="form-section detailed-content-section">
              <div class="form-group collapsible-section">
                <div
                  class="section-header"
                  @click="toggleSection('mistakeItem')"
                >
                  <label>完整试卷</label>
                  <audio-clips
                    style="margin-left: 12px"
                    :target="form"
                    field="originalAudios"
                    label="试卷"
                  />
                  <span style="flex: 1"></span>
                  <span
                    class="collapse-arrow"
                    :class="{ rotated: !sections.mistakeItem }"
                  >
                    ▼
                  </span>
                </div>

                <div v-if="sections.mistakeItem">
                  <div style="border: 1px solid #ccc">
                    <!-- 工具栏 -->
                    <Toolbar
                      style="border-bottom: 1px solid #ccc"
                      :editor="editor4"
                      mode="simple"
                      :defaultConfig="toolbarConfig"
                    />
                    <!-- 编辑器 -->
                    <Editor
                      style="height: 300px"
                      :editor="editor4"
                      mode="simple"
                      v-model="form.originalText"
                      :defaultConfig="editorConfig4"
                      @onCreated="onCreated4"
                    />
                  </div>
                  <div class="form-group" style="margin-bottom: 8px">
                    <label style="margin: 6px 0">试卷标签（可不填）</label>
                    <input
                      v-model="form.paperTags"
                      type="text"
                      placeholder="多值用空格分开"
                    />
                    <div
                      class="candidate-list"
                      v-if="paperTagsFor(form.user, form.subject).length"
                    >
                      <span
                        @click="editHave(4)"
                        class="candidate-label paper-candidate-edit"
                        title="点击重命名已有试卷标签"
                        >已有：</span
                      >
                      <span
                        class="candidate-item"
                        v-for="tag in paperTagsFor(form.user, form.subject)"
                        :key="`form-paper-tags-${tag}`"
                        @click="appendPaperTag(form, 'paperTags', tag)"
                      >
                        {{ tag }}
                      </span>
                    </div>
                  </div>
                </div>
              </div>

              <!-- 题卡 -->
              <div class="form-group collapsible-section">
                <div
                  class="section-header"
                  @click="toggleSection('questionCard')"
                >
                  <label>题卡题目</label>
                  <span
                    class="collapse-arrow"
                    :class="{ rotated: !sections.questionCard }"
                  >
                    ▼
                  </span>
                </div>

                <div v-if="sections.questionCard">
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
                      v-model="form.question"
                      :defaultConfig="editorConfig"
                      @onCreated="onCreated"
                    />
                  </div>
                </div>
              </div>

              <div class="form-group collapsible-section">
                <div
                  class="section-header"
                  @click="toggleSection('answerAnalysis')"
                >
                  <label>答案</label>
                  <span
                    class="collapse-arrow"
                    :class="{ rotated: !sections.answerAnalysis }"
                  >
                    ▼
                  </span>
                </div>

                <div v-if="sections.answerAnalysis">
                  <div style="border: 1px solid #ccc">
                    <!-- 工具栏 -->
                    <Toolbar
                      style="border-bottom: 1px solid #ccc"
                      :editor="editor6"
                      mode="simple"
                      :defaultConfig="toolbarConfig"
                    />
                    <!-- 编辑器 -->
                    <Editor
                      style="height: 300px"
                      :editor="editor6"
                      mode="simple"
                      v-model="form.answer"
                      :defaultConfig="editorConfig6"
                      @onCreated="onCreated6"
                    />
                  </div>
                </div>
              </div>

              <div class="form-group collapsible-section">
                <div class="section-header" @click="toggleSection('analysis')">
                  <label>解析</label>
                  <audio-clips
                    style="margin-left: 12px"
                    :target="form"
                    field="questionAudios"
                    label="题目"
                  />
                  <span style="flex: 1"></span>
                  <span
                    class="collapse-arrow"
                    :class="{ rotated: !sections.analysis }"
                  >
                    ▼
                  </span>
                </div>

                <div v-if="sections.analysis">
                  <div style="border: 1px solid #ccc">
                    <Toolbar
                      style="border-bottom: 1px solid #ccc"
                      :editor="editor7"
                      mode="simple"
                      :defaultConfig="toolbarConfig"
                    />
                    <Editor
                      style="height: 300px"
                      :editor="editor7"
                      mode="simple"
                      v-model="form.correctIdea"
                      :defaultConfig="editorConfig7"
                      @onCreated="onCreated7"
                    />
                  </div>
                </div>
              </div>

              <div class="form-group collapsible-section">
                <div class="section-header" @click="toggleSection('marks')">
                  <label>标识</label>
                  <span
                    class="collapse-arrow"
                    :class="{ rotated: !sections.marks }"
                  >
                    ▼
                  </span>
                </div>
                <div v-if="sections.marks">
                  <div>
                    <label> 标签：</label>
                    <input
                      v-model="form.errorType"
                      type="text"
                      placeholder="请输入标签（多值用空格分割）"
                    />
                    <!-- 标签候选列表（拆分多值后去重） -->
                    <div class="candidate-list" v-if="uniqueErrorTypes?.length">
                      <span class="candidate-label">已有：</span>
                      <span
                        class="candidate-item"
                        v-for="item in uniqueErrorTypes"
                        :key="`errorType-${item}`"
                        @click="appendCandidate1('errorType', item)"
                      >
                        {{ item }}
                      </span>
                    </div>
                  </div>

                  <p style="display: flex; align-items: center">
                    <span> 收藏：</span>
                    <button
                      v-if="
                        !String(form.reviewDate).split(',')[1] ||
                        Number(String(form.reviewDate).split(',')[1]) == 0
                      "
                      style="background: transparent; color: black"
                      class="read-btn"
                      @click.stop="switchFav1(form)"
                    >
                      <i class="material-icons">star_border</i>
                    </button>
                    <button
                      v-else
                      style="background: transparent; color: black"
                      class="read-btn"
                      @click.stop="switchFav1(form)"
                    >
                      <i class="material-icons" style="color: blue">star</i>
                    </button>
                  </p>

                  <p style="display: flex; align-items: center">
                    <span> 掌握程度：</span>&nbsp;&nbsp;&nbsp;&nbsp;
                    <span
                      @click="changeLevel(0)"
                      style="color: yellow; font-size: 0.8em; cursor: pointer"
                      >&#10134;</span
                    >&nbsp;
                    <span
                      class="candidate-label"
                      style="color: darkblue; font-size: 1.2em"
                      >{{ form.importantLevel }}</span
                    >&nbsp;
                    <span
                      @click="changeLevel(1)"
                      style="color: yellow; font-size: 0.8em; cursor: pointer"
                      >&#10133;</span
                    >
                  </p>
                </div>
              </div>

              <div class="form-group collapsible-section">
                <div
                  class="section-header"
                  @click="toggleSection('questionTypeSum')"
                >
                  <label>
                    考点总结
                    {{ form.subClass ? "- " + form.subClass : "" }}
                  </label>
                  <span
                    class="collapse-arrow"
                    :class="{ rotated: !sections.questionTypeSum }"
                  >
                    ▼
                  </span>
                </div>

                <div v-if="sections.questionTypeSum">
                  <div style="border: 1px solid #ccc">
                    <!-- 工具栏 -->
                    <Toolbar
                      style="border-bottom: 1px solid #ccc"
                      :editor="editor2"
                      mode="simple"
                      :defaultConfig="toolbarConfig"
                    />
                    <!-- 编辑器 -->
                    <Editor
                      style="height: 300px"
                      :editor="editor2"
                      mode="simple"
                      v-model="form.questionTypeSummary"
                      :defaultConfig="editorConfig2"
                      @onCreated="onCreated2"
                    />
                  </div>
                  <div>
                    考点总结图片：
                    <span>
                      <input
                        type="file"
                        style="display: none"
                        accept="image/*"
                        @change="previewImg('questionType', $event)"
                        multiple
                        ref="questionType"
                      />
                      <button class="action" @click="uploadFile(1)">
                        <i
                          style="color: blue; font-size: 1.2em"
                          class="material-icons"
                          >attachment</i
                        >
                      </button>
                    </span>
                  </div>

                  <!-- 多图预览 + 删除按钮 -->
                  <div
                    v-if="form.questionTypeImgUrls?.length"
                    class="imgs-preview"
                  >
                    <div
                      class="img-preview-item"
                      v-for="(url, index) in form.questionTypeImgUrls"
                      :key="`questionType-${index}`"
                    >
                      <img
                        :src="url"
                        alt="考点总结图片预览"
                        @click="toCropOriginalImage(2, url, index)"
                      />
                      <span
                        class="img-erase-btn"
                        title="手动擦除笔迹"
                        @click="toEraseImage(2, url, index)"
                        >擦</span
                      >
                      <span
                        class="img-delete-btn"
                        @click="deleteImg('questionType', index)"
                        >×</span
                      >
                    </div>
                  </div>
                </div>
              </div>

              <div class="form-group collapsible-section">
                <div
                  class="section-header"
                  @click="toggleSection('cheatsheet')"
                >
                  <label>
                    CheatSheet
                    <template v-if="form.user && form.subject">
                      - {{ form.user }} {{ form.subject }}</template
                    >
                  </label>
                  <span
                    class="collapse-arrow"
                    :class="{ rotated: !sections.cheatsheet }"
                  >
                    ▼
                  </span>
                </div>

                <div v-if="sections.cheatsheet">
                  <div style="border: 1px solid #ccc">
                    <!-- 工具栏 -->
                    <Toolbar
                      style="border-bottom: 1px solid #ccc"
                      :editor="editor1"
                      mode="simple"
                      :defaultConfig="toolbarConfig"
                    />
                    <!-- 编辑器 -->
                    <Editor
                      style="height: 188px"
                      :editor="editor1"
                      mode="simple"
                      v-model.lazy="form.cheatSheet"
                      :defaultConfig="editorConfig1"
                      @onCreated="onCreated1"
                    />
                  </div>
                </div>
              </div>

              <div class="form-group collapsible-section">
                <div
                  class="section-header"
                  @click="toggleSection('improveMethod')"
                >
                  <label>日积月累任务</label>
                  <span
                    class="collapse-arrow"
                    :class="{ rotated: !sections.improveMethod }"
                  >
                    ▼
                  </span>
                </div>
                <div v-if="sections.improveMethod">
                  <textarea
                    :disabled="!(form.subject?.trim() && form.subClass?.trim())"
                    v-model="form.improveMethod"
                    rows="3"
                    placeholder="添加日积月累任务以提高此考点掌握程度。如：每周默写语文课后生词；每日背诵10个英语单词；每日练习一篇完型填空；平日积累语文写作好词好句等。"
                  ></textarea>
                </div>
              </div>
              <!-- 举一反三（可折叠） 
              <div class="form-group collapsible-section">
                <div class="section-header" @click="toggleSection('similar')">
                  <label>举一反三</label>
                  <span
                    class="collapse-arrow"
                    :class="{ rotated: !sections.similar }"
                  >
                    ▼
                  </span>
                </div>
                <div   v-if="sections.similar">
                  <div style="border: 1px solid #ccc">
                    <Toolbar
                      style="border-bottom: 1px solid #ccc"
                      :editor="editor5"
                      mode="simple"
                      :defaultConfig="toolbarConfig"
                    />
                    <Editor
                      style="height: 300px"
                      :editor="editor5"
                      mode="simple"
                      v-model="form.similarText"
                      :defaultConfig="editorConfig5"
                      @onCreated="onCreated5"
                    />
                  </div>

                  <div>
                    举一反三图片：
                    <span>
                      <input
                        type="file"
                        style="display: none"
                        accept="image/*"
                        @change="previewImg('similar', $event)"
                        multiple
                        ref="similar"
                      />
                      <button class="action" @click="uploadFile(5)">
                        <i
                          style="color: blue; font-size: 1.2em"
                          class="material-icons"
                          >attachment</i
                        >
                      </button>
                    </span>
                  </div>
                  <div v-if="form.similarImgUrls?.length" class="imgs-preview">
                    <div
                      class="img-preview-item"
                      v-for="(url, index) in form.similarImgUrls"
                      :key="`similar-${index}`"
                    >
                      <span
                        class="img-delete-btn"
                        @click="deleteImg('similar', index)"
                        >×</span
                      >
                    </div>
                  </div>
                </div>
              </div>
              -->
              <!-- 备用（可折叠） -->
              <div class="form-group collapsible-section">
                <div class="section-header" @click="toggleSection('trap')">
                  <label>备用</label>
                  <span
                    class="collapse-arrow"
                    :class="{ rotated: !sections.trap }"
                  >
                    ▼
                  </span>
                </div>
                <div v-if="sections.trap">
                  <input
                    v-model="form.trap"
                    type="text"
                    placeholder="请输入备用类型"
                  />
                  <!-- 备用候选列表（去重） -->
                  <div class="candidate-list" v-if="uniqueTraps?.length">
                    <span class="candidate-label">已有：</span>
                    <span
                      class="candidate-item"
                      v-for="item in uniqueTraps"
                      :key="`trap-${item}`"
                      @click="appendCandidate('trap', item)"
                    >
                      {{ item }}
                    </span>
                  </div>

                  <!-- 备用详解编辑框（当备用不为空时显示） -->
                  <div class="form-group" v-if="form.trap">
                    <label>备用详解：</label>
                    <textarea v-model="form.trapDetail" rows="3"></textarea>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 裁剪界面 -->
      <div class="image-viewer-modal" v-if="imgSrc">
        <div v-if="paperAutoFlow" class="paper-auto-crop-title">
          <template v-if="cropMode === 'crop'">
            答案截图 （已有{{ paperAutoCrops.length }}道错题）
          </template>
          <template v-else>
            第{{ paperAutoQuestionNoText }}题：题卡题目截图(擦除手写答案)
          </template>
        </div>
        <!-- 已有错题缩略图：点击「截取为错题」后显示，可收起避免遮挡截取区域 -->
        <div
          v-if="paperAutoFlow && cropMode === 'crop' && paperAutoCrops.length"
          class="paper-auto-crop-thumbs-wrap"
          :class="{ 'is-collapsed': paperAutoCropThumbsCollapsed }"
        >
          <div class="paper-auto-crop-thumbs">
            <div class="paper-auto-crop-thumbs-title">
              已有错题（{{ paperAutoCrops.length }}）
            </div>
            <div class="paper-auto-crop-thumbs-list">
              <button
                v-for="(crop, cropIdx) in paperAutoCrops"
                :key="`paper-auto-thumb-${cropIdx}`"
                type="button"
                class="paper-auto-crop-thumb"
                :title="`查看第 ${cropIdx + 1} 张截图`"
                @click.stop="previewPaperAutoCrop(cropIdx)"
              >
                <img :src="crop.answerUrl" :alt="`第 ${cropIdx + 1} 张截图`" />
                <span>{{ cropIdx + 1 }}</span>
              </button>
            </div>
          </div>
          <button
            type="button"
            class="paper-auto-crop-thumbs-toggle"
            :title="
              paperAutoCropThumbsCollapsed ? '展开已有错题' : '收起已有错题'
            "
            @click.stop="togglePaperAutoCropThumbs"
          >
            {{ paperAutoCropThumbsCollapsed ? "▶" : "◀" }}
          </button>
        </div>
        <!-- 图片预览区域 -->
        <div v-show="cropMode === 'crop'" class="crop-stage">
          <img ref="image" :src="imgSrc" alt="Image to crop" />
        </div>
        <!-- 擦除模式画布 -->
        <div v-show="cropMode === 'erase'" class="eraser-stage">
          <canvas
            ref="eraserCanvas"
            :class="{ 'ers-moving': eraserMoveMode }"
            @pointerdown="erStart"
            @pointermove="erMove"
            @pointerup="erEnd"
            @pointerleave="erEnd"
            @pointercancel="erEnd"
            @wheel.prevent="erWheel"
          ></canvas>
        </div>
        <div class="copy-toast" v-if="eraserToastMessage">
          {{ eraserToastMessage }}
        </div>

        <!-- 操作按钮 -->
        <div class="crop-toolbar">
          <div class="crop-toolbar-row" v-if="cropMode === 'crop'">
            <select
              v-if="fromPic === 10 && paperAddForm.originalImgUrls.length > 1"
              :value="tempIndex"
              @change="selectPaperCropPage($event.target.value)"
              title="选择要截取的试卷图片"
            >
              <option
                v-for="(paper, index) in paperAddForm.originalImgUrls"
                :key="`paper-crop-page-${paper.id}`"
                :value="index"
              >
                试卷第 {{ index + 1 }} 张
                <template v-if="paper.user || paper.subject">
                  （{{ paper.user || "—" }} · {{ paper.subject || "—" }}）
                </template>
              </option>
            </select>
            <span style="color: wheat">角度</span>
            <button
              type="button"
              title="左旋（逆时针）"
              @click="rotate(-angle)"
            >
              ↺
            </button>
            <button
              type="button"
              class="crop-angle-btn"
              title="减小角度"
              @pointerdown="startAngleStep(-1)"
              @pointerup="stopAngleStep"
              @pointerleave="stopAngleStep"
              @pointercancel="stopAngleStep"
            >
              ▼
            </button>
            <input
              v-model.number="angle"
              type="number"
              style="width: 3em"
              placeholder="90"
              min="1"
              readonly
            />
            <button
              type="button"
              class="crop-angle-btn"
              title="增大角度"
              @pointerdown="startAngleStep(1)"
              @pointerup="stopAngleStep"
              @pointerleave="stopAngleStep"
              @pointercancel="stopAngleStep"
            >
              ▲
            </button>
            <button type="button" title="右旋（顺时针）" @click="rotate(angle)">
              ↻
            </button>
            <button @click="reset">重置</button>
          </div>
          <div class="crop-toolbar-row eraser-toolbar-row" v-else>
            <span style="color: wheat">笔刷</span>
            <input
              v-model.number="eraserBrushSize"
              type="range"
              min="8"
              max="120"
              step="2"
              style="flex: 1 1 auto"
            />
            <span style="color: wheat; min-width: 3em"
              >{{ eraserBrushSize }}px</span
            >
            <button
              type="button"
              class="eraser-shape-btn"
              :title="
                '笔尖形状：' +
                (eraserBrushShape === 'square' ? '方块' : '圆形') +
                '（点击切换）'
              "
              @click="toggleEraserBrushShape"
            >
              <span
                class="eraser-shape-icon"
                :class="{ 'is-round': eraserBrushShape === 'round' }"
              ></span>
            </button>
            <label
              class="eraser-color-btn"
              title="选择擦除颜色（将记住此颜色）"
            >
              <span
                class="eraser-color-swatch"
                :style="{ backgroundColor: eraserColor }"
              ></span>
              <input
                type="color"
                :value="eraserColor"
                @input="onEraserColorChange"
                @change="onEraserColorCommit"
              />
            </label>
            <button
              type="button"
              class="eraser-reset-color-btn"
              title="恢复默认：自动取当前图片的纸张颜色"
              @click="resetEraserColor"
            >
              <i class="material-icons" style="font-size: 18px; line-height: 1"
                >restart_alt</i
              >
            </button>
            <button
              type="button"
              class="eraser-move-btn"
              :class="{ 'is-active': eraserMoveMode }"
              :title="
                eraserMoveMode
                  ? '恢复涂抹（保留当前缩放与位置）'
                  : '移动/缩放图片（拖拽移动，滚轮或双指缩放）'
              "
              @click="toggleEraserMoveMode"
            >
              <i class="material-icons" style="font-size: 18px; line-height: 1"
                >pan_tool</i
              >
            </button>
          </div>
          <div class="crop-toolbar-row crop-toolbar-actions">
            <template v-if="cropMode === 'crop'">
              <button @click="closeCrop" class="zoom-btn">取消</button>
              <button
                v-if="paperAutoFlow"
                type="button"
                title="保存当前截图并继续截取下一道错题"
                @click="addPaperAutoCrop"
              >
                截取为错题
              </button>
              <button
                @click="crop"
                :disabled="paperAutoFlow && !paperAutoCrops.length"
                :title="
                  paperAutoFlow && !paperAutoCrops.length
                    ? '请先点击「截取为错题」添加截图'
                    : ''
                "
                style="background: wheat"
              >
                {{ paperAutoFlow ? "下一步" : "截取后完成" }}
              </button>
              <button
                v-if="(fromPic === 10 || fromPic === 12) && !paperAutoFlow"
                type="button"
                title="先截取当前区域，再手动擦除笔迹"
                @click="enterEraserMode"
              >
                截取后擦除
              </button>
            </template>
            <template v-else>
              <button v-if="!eraserFromCrop" @click="erCancel" class="zoom-btn">
                取消
              </button>
              <button v-if="paperAutoFlow" @click="closeCrop" class="zoom-btn">
                取消
              </button>
              <button
                v-if="eraserFromCrop && !paperAutoFlow"
                @click="closeCrop"
                class="zoom-btn"
              >
                取消
              </button>
              <button
                @click="erRedo"
                class="zoom-btn"
                title="撤回最后一笔擦除（连按可逐笔回退）"
              >
                重做
              </button>
              <button @click="erDone" style="background: wheat">
                {{
                  paperAutoFlow &&
                  paperAutoCropIndex < paperAutoCrops.length - 1
                    ? "下一步"
                    : "完成"
                }}
              </button>
            </template>
          </div>
        </div>
        <div
          v-if="
            cropMode === 'crop' &&
            fromPic != 10 &&
            fromPic != 11 &&
            fromPic != 12
          "
          class="checkbox-label"
          style="color: wheat"
        >
          <input v-model="cropAsNewImage" type="checkbox" />
          截图作为新图片添加（不替换原图）。
        </div>
        <div
          v-if="cropMode === 'crop' && fromPic == 10 && !paperAutoFlow"
          class="checkbox-label"
          style="color: wheat"
        >
          裁剪完成后，截图将自动放入当前题目的对应输入框。
        </div>
        <div
          v-if="cropMode === 'crop' && fromPic == 11"
          class="checkbox-label"
          style="color: wheat"
        >
          裁剪完成后，将替换当前试卷图片。
        </div>
        <div
          v-if="cropMode === 'crop' && fromPic == 12"
          class="checkbox-label"
          style="color: wheat"
        >
          裁剪完成后，将替换编辑器中的当前图片。
        </div>
        <div
          v-if="cropMode === 'erase'"
          class="checkbox-label eraser-hint"
          style="color: wheat"
          title="用手指/鼠标擦除答案笔迹，颜色默认为纸色。"
        >
          {{
            eraserFromCrop ? "在已截取题目答案上，" : ""
          }}用手指/鼠标擦除答案笔迹，颜色默认为纸色。
        </div>

        <!-- 已有错题预览 -->
        <div
          v-if="
            previewPaperAutoCropIndex !== null &&
            paperAutoCrops[previewPaperAutoCropIndex]
          "
          class="paper-auto-crop-preview"
          @click.self="closePaperAutoCropPreview"
        >
          <div class="paper-auto-crop-preview-inner" @click.stop>
            <div class="paper-auto-crop-preview-head">
              已有错题 第{{ previewPaperAutoCropIndex + 1 }}张 / 共{{
                paperAutoCrops.length
              }}张
            </div>
            <img
              :src="
                paperAutoCrops[previewPaperAutoCropIndex].questionUrl ||
                paperAutoCrops[previewPaperAutoCropIndex].answerUrl
              "
              alt="已有错题预览"
            />
            <div class="paper-auto-crop-preview-actions">
              <button
                type="button"
                @click="deletePaperAutoCrop(previewPaperAutoCropIndex)"
              >
                删除
              </button>
              <button type="button" @click="closePaperAutoCropPreview">
                关闭
              </button>
            </div>
          </div>
        </div>
      </div>

      <div
        v-if="currentView === 'readingCard'"
        class="reading-status-container"
      >
        <!-- 主体内容区域 -->
        <div class="reading-main-content">
          <div v-if="currentReadingCard" class="reading-progress">
            <strong>正在朗读：</strong>
            {{ currentReadingCardIndex + 1 }} / {{ questionCards.length }}
            <span>- 题号：{{ currentReadingCard.id }}</span>
          </div>

          <div
            class="reading-content-wrapper"
            :class="{ 'waiting-for-click': isWaitingForClick }"
          >
            <div class="reading-text-content">{{ currentReadingCardText }}</div>

            <div v-if="isWaitingForClick" class="waiting-click-hint">
              📢 点击屏幕任意位置继续...
            </div>
          </div>
        </div>

        <!-- 控制按钮区域 -->
        <p class="auto-pause-checkbox">
          <input
            type="checkbox"
            v-model="autoPauseAfterReading"
            :disabled="questionCards.length === 0"
          />
          朗读题目后自动暂停，点击后继续。
        </p>
        <div class="reading-controls-container">
          <div class="reading-controls">
            <button @click="lastCurrentCard" class="control-btn">上一题</button>
          </div>
          <button @click="toggleReadingCards" class="primary-btn">
            {{ isReadingCard ? "停止朗读" : "开始朗读" }}
          </button>

          <!-- 朗读控制按钮 -->
          <div class="reading-controls">
            <button @click="skipCurrentCard" class="control-btn">下一题</button>
          </div>
        </div>
        <div style="margin-top: 1em">
          <button
            v-if="
              !String(currentReadingCard.reviewDate).split(',')[1] ||
              Number(String(currentReadingCard.reviewDate).split(',')[1]) == 0
            "
            style="background: transparent; color: black"
            class="read-btn"
            @click.stop="switchFav(currentReadingCard, 1)"
          >
            <i class="material-icons">star_border</i>
          </button>
          <button
            v-if="
              String(currentReadingCard.reviewDate).split(',')[1] &&
              Number(String(currentReadingCard.reviewDate).split(',')[1]) == 1
            "
            style="background: transparent; color: black"
            class="read-btn"
            @click.stop="switchFav(currentReadingCard, 1)"
          >
            <i class="material-icons" style="color: blue">star</i>
          </button>
        </div>
      </div>

      <!-- 错题列表视图 -->
      <div
        v-if="currentView === 'list'"
        class="list-view"
        ref="listViewRef"
        @click="
          stopReading();
          stopVoiceReading();
        "
        style="
          white-space: pre-wrap; /* 关键：保留换行 + 自动换行 */
          word-wrap: break-word;
        "
      >
        <div class="list-view-header">
          <div style="display: flex; align-items: center; gap: 8px">
            <h3 style="margin: 0">错题列表</h3>

            （{{ showMistaker.length }}）
            <span class="filter-header" @click="toggleFilter">
              <span class="filter-arrow" :class="{ up: isFilterOpen }">↓</span>
            </span>
          </div>
          <div class="view-mode-controls">
            <span
              v-if="!isAllExpanded && listViewMode === 'group'"
              @click="toggleExpandAll"
              style="background: white; cursor: pointer"
              >▶</span
            >
            <span
              v-if="isAllExpanded && listViewMode === 'group'"
              @click="toggleExpandAll"
              style="background: white; cursor: pointer"
              >▼</span
            >

            <!-- 显示模式切换按钮 -->
            <div class="view-mode-buttons">
              <button
                @click="switchListView"
                :class="{ active: listViewMode === 'tree' }"
                class="view-mode-btn"
                title="切换列表模式"
              >
                <i class="material-icons">account_tree</i>
              </button>
            </div>
            <div>
              <button
                @click="openPrintOptionsModal"
                class="print-btn1"
                :disabled="currentTreeMistaker.length === 0"
              >
                <i class="material-icons">print</i>
              </button>
            </div>
          </div>
        </div>

        <!-- 筛选区域保持不变 -->
        <div class="test-filter-panel" v-if="isFilterOpen">
          <div class="filter-form">
            <div class="filter-row">
              <div class="filter-item">
                用户：
                <input
                  v-model.lazy="filterForm.user"
                  type="text"
                  placeholder="请输入用户名"
                />
                <!-- 用户候选列表（去重） -->
                <div class="candidate-list" v-if="uniqueUsers?.length">
                  <span class="candidate-label">已有：</span>
                  <span
                    class="candidate-item"
                    v-for="item in uniqueUsers"
                    :key="`user-${item}`"
                    @click="append1('user', item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>
              <div class="filter-item">
                科目：
                <input
                  v-model.lazy="filterForm.subject"
                  type="text"
                  placeholder="请输入科目"
                />
                <!-- 科目候选列表（去重） -->
                <div class="candidate-list" v-if="uniqueSubjects?.length">
                  <span class="candidate-label">已有：</span>
                  <span
                    class="candidate-item"
                    v-for="item in uniqueSubjects"
                    :key="`subject-${item}`"
                    @click="append1('subject', item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>
              <div class="filter-item">
                包含关键字：
                <input
                  v-model="filterForm.keyword"
                  type="text"
                  placeholder="多个关键字用空格分开，搜索考点、题目、答案、解析等"
                />
                <!-- 考点候选列表（去重） -->
                <div class="candidate-list" v-if="uniqueAllSubClasses?.length">
                  <span class="candidate-label">如：</span>
                  <span
                    class="candidate-item"
                    v-for="item in uniqueAllSubClasses"
                    :key="`subClass-${item}`"
                    @click="append1('keyword', item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>

              <div class="filter-item">
                试卷标签：
                <input
                  v-model="filterForm.paperTags"
                  type="text"
                  placeholder="多值用空格分开"
                />
                <div
                  class="candidate-list"
                  v-if="
                    paperTagsFor(filterForm.user, filterForm.subject).length
                  "
                >
                  <span
                    @click="editHave(4)"
                    class="candidate-label paper-candidate-edit"
                    title="点击重命名已有试卷标签"
                    >已有：</span
                  >
                  <span
                    class="candidate-item"
                    v-for="tag in paperTagsFor(
                      filterForm.user,
                      filterForm.subject
                    )"
                    :key="`filter-paper-tags-${tag}`"
                    @click="appendPaperTag(filterForm, 'paperTags', tag)"
                  >
                    {{ tag }}
                  </span>
                </div>
              </div>
            </div>
            <div class="filter-row">
              <div>
                <input v-model="reverseList" type="checkbox" />
                题号倒序排列
              </div>
              <div class="filter-checkbox">
                <input v-model="filterForm.hasCards" type="checkbox" />
                显示包含有题卡的题目(即显示所有题目)
              </div>
              <div class="filter-checkbox">
                <input v-model="filterForm.fav" type="checkbox" />
                仅包含收藏的错题
              </div>
              <div class="filter-checkbox">
                <input v-model="filterForm.specialIL" type="checkbox" />
                仅包含掌握程度为
                <input
                  v-model.lazy="filterForm.importantLevel"
                  type="number"
                  min="0"
                  style="width: 3em"
                />
                级的题目
              </div>

              <div class="filter-checkbox">
                排除关键字
                <input
                  v-model="excludedKeyWord"
                  type="text"
                  style="width: 10em"
                />
              </div>
            </div>
            <div class="filter-row">
              <div class="filter-item">
                添加日期：
                <input
                  v-model="filterForm.startDate"
                  type="date"
                  placeholder="开始日期"
                />
              </div>
              <div class="filter-item">
                <span class="date-sep">至</span>
                <input
                  v-model="filterForm.endDate"
                  type="date"
                  placeholder="结束日期"
                />
              </div>
              <div class="filter-item">
                题号：
                <input
                  v-model.number="filterForm.id"
                  type="number"
                  placeholder="请输入题号"
                  min="1"
                />
              </div>
            </div>
            <div
              class="filter-actions"
              style="display: flex; justify-content: right"
            >
              <button @click="resetFilter" class="reset-btn">重置</button>
            </div>
          </div>
        </div>
        <div
          v-if="filteredMistaker.length == 0"
          style="text-align: center; margin-top: 3em"
        >
          无符合筛选条件的错题。
        </div>
        <!-- 树形导航模式 -->
        <div v-if="listViewMode === 'tree'" class="tree-nav-view">
          <div class="tree-nav-container">
            <!-- 左侧树形导航 -->
            <div class="tree-nav-sidebar">
              <div class="tree-nav-header">
                <h4>导航</h4>
                <div class="tree-nav-buttons">
                  <button
                    @click="expandAllTreeNodes"
                    class="tree-expand-btn"
                    :disabled="isAllTreeNodesExpanded"
                  >
                    全部展开
                  </button>
                  <button
                    @click="collapseAllTreeNodes"
                    class="tree-collapse-btn"
                    :disabled="isAllTreeNodesCollapsed"
                  >
                    全部收起
                  </button>
                </div>
              </div>
              <div class="tree-nav-content">
                <!-- 全部错题根节点 -->
                <div class="tree-node">
                  <div
                    class="tree-item root"
                    :class="{ active: !selectedTreePath }"
                    @click="selectTreeNode('')"
                  >
                    <span class="tree-icon">📚</span>
                    <span class="tree-label">全部错题</span>
                    <span class="tree-count">({{ showMistaker.length }})</span>
                  </div>
                </div>

                <!-- 科目节点 -->
                <div
                  v-for="subject in treeNavigationData"
                  :key="subject.name"
                  class="tree-node"
                >
                  <div
                    class="tree-item subject"
                    :class="{
                      active: selectedTreePath === subject.name,
                      expanded: isTreeNodeExpanded(subject.name),
                    }"
                    @click="toggleTreeNode(subject.name, 'subject')"
                  >
                    <span
                      class="tree-expand-icon"
                      @click.stop="toggleTreeNode(subject.name, 'subject')"
                    >
                      {{ isTreeNodeExpanded(subject.name) ? "▼" : "▶" }}
                    </span>
                    <span class="tree-icon">📖</span>
                    <span class="tree-label">{{ subject.name }}</span>
                    <span class="tree-count">({{ subject.count }})</span>
                  </div>

                  <!-- 考点子节点 -->
                  <div
                    v-if="isTreeNodeExpanded(subject.name)"
                    class="tree-children"
                  >
                    <div
                      v-for="subClass in subject.children"
                      :key="subClass.name"
                      class="tree-node"
                    >
                      <div
                        class="tree-item subclass"
                        :class="{
                          active:
                            selectedTreePath ===
                            `${subject.name}|${subClass.name}`,
                          expanded: isTreeNodeExpanded(
                            `${subject.name}|${subClass.name}`
                          ),
                        }"
                        @click="
                          toggleTreeNode(
                            `${subject.name}|${subClass.name}`,
                            'subClass'
                          )
                        "
                      >
                        <span
                          class="tree-expand-icon"
                          @click.stop="
                            toggleTreeNode(
                              `${subject.name}|${subClass.name}`,
                              'subClass'
                            )
                          "
                        >
                          {{
                            isTreeNodeExpanded(
                              `${subject.name}|${subClass.name}`
                            )
                              ? "▼"
                              : "▶"
                          }}
                        </span>
                        <span class="tree-icon">📋</span>
                        <span class="tree-label">{{ subClass.name }}</span>
                        <span class="tree-count">({{ subClass.count }})</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- 右侧错题列表 -->
            <div class="tree-content-main">
              <div class="tree-content-header">
                <h4>{{ currentTreeTitle }}</h4>
                <div class="tree-content-info">
                  共 {{ currentTreeMistaker.length }} 题
                </div>
              </div>

              <div class="error-list">
                <div
                  class="error-item"
                  v-for="(item, index) in currentTreeMistaker"
                  :key="item.id"
                  :data-id="item.id"
                >
                  <!-- 复用现有的错题项显示代码 -->
                  <div class="error-header">
                    <span
                      >{{ index + 1 }}/{{ currentTreeMistaker.length }}</span
                    >
                    <span class="error-id">题号：{{ item.id }}</span>
                    <span>
                      <strong>{{ item.user }}</strong
                      >&nbsp;-&nbsp;{{ item.subject }}&nbsp;-&nbsp;{{
                        item.subClass
                      }}
                    </span>
                    <span v-if="!isMobile" class="error-date">{{
                      formatDateWithWeek(item.addDate)
                    }}</span>
                  </div>

                  <div class="error-content">
                    <div>
                      <div
                        style="
                          display: flex;
                          justify-content: space-between;
                          align-items: center;
                        "
                      >
                        <div
                          style="display: flex; align-items: center; gap: 8px"
                        >
                          <strong
                            style="color: blue; cursor: pointer"
                            @dblclick="openQuestionEditor(item.id, 15)"
                            @click="togglePaperText(item.id)"
                            >完整试卷：
                            <span
                              v-if="hasRichContent(getOriginalText(item))"
                              class="filter-arrow"
                              :class="{ up: isPaperTextOpen(item.id) }"
                              >↓</span
                            ></strong
                          >
                          <audio-clips
                            :target="resolveOriginalTextHolder(item)"
                            field="originalAudios"
                            label="试卷"
                          />
                        </div>
                        <div v-if="!isMobile" class="error-actions">
                          <button
                            style="
                              background: transparent;
                              color: black;
                              align-items: center;
                              justify-content: center;
                              gap: 2px;
                            "
                            v-if="
                              !String(item.reviewDate).split(',')[1] ||
                              Number(String(item.reviewDate).split(',')[1]) == 0
                            "
                            class="read-btn"
                            @click="switchFav(item)"
                          >
                            <i
                              class="material-icons"
                              style="
                                font-size: 1.88em;
                                color: blue;
                                vertical-align: middle;
                              "
                              >star_border</i
                            >收藏
                          </button>
                          <button
                            style="
                              background: transparent;
                              color: black;
                              align-items: center;
                              justify-content: center;
                              gap: 2px;
                            "
                            v-if="
                              String(item.reviewDate).split(',')[1] &&
                              Number(String(item.reviewDate).split(',')[1]) == 1
                            "
                            class="read-btn"
                            @click="switchFav(item)"
                          >
                            <i
                              class="material-icons"
                              style="
                                font-size: 1.88em;
                                color: blue;
                                vertical-align: middle;
                              "
                              >star</i
                            >收藏
                          </button>
                          <span
                            class="read-btn"
                            @click="addReview(item)"
                            style="background-color: blue"
                          >
                            掌握程度: {{ item.importantLevel }}级
                          </span>
                          <button class="read-btn" @click="editError(item, 2)">
                            编辑
                          </button>
                          <button
                            class="read-btn"
                            @click="deleteError(item.id)"
                          >
                            删除
                          </button>
                          <button
                            class="read-btn"
                            @click.stop="startReading(index)"
                          >
                            朗读
                          </button>
                          <button
                            class="read-btn"
                            @click.stop="toggleVoiceReading(item)"
                          >
                            语音
                          </button>
                        </div>
                      </div>
                      <div
                        v-if="
                          isPaperTextOpen(item.id) &&
                          !(
                            getOriginalText(item)
                              .replace(/<[^>]*>/g, '')
                              .trim().length == 0 &&
                            !/(img|video|audio)/i.test(
                              getOriginalText(item) || ''
                            )
                          )
                        "
                        class="v-html-content"
                        v-html="ex(getOriginalText(item))"
                        @click="handleLinkClick"
                        style="
                          min-height: 60px;
                          padding: 8px;
                          background: white;
                          border: 1px solid lightblue;
                        "
                        :style="{ margin: isMobile ? '0.5em 0' : '0' }"
                        @dblclick="openQuestionEditor(item.id, 15)"
                      ></div>
                      <div
                        v-if="
                          isPaperTextOpen(item.id) &&
                          !hasRichContent(getOriginalText(item))
                        "
                        class="v-html-content"
                        style="
                          min-height: 60px;
                          padding: 8px;
                          background: white;
                          border: 1px solid lightblue;
                        "
                        :style="{ margin: isMobile ? '0.5em 0' : '0' }"
                      >
                        无
                      </div>
                      <br />
                      <div
                        class="small-imgs-wrap"
                        v-if="item.originalImgUrls?.length"
                      >
                        <img
                          v-for="(url, idx) in item.originalImgUrls"
                          :key="`item-original-${item.id}-${idx}`"
                          :src="url"
                          alt="原题"
                          class="small-img"
                          @click="openImageViewer(url)"
                        />
                      </div>
                    </div>

                    <!-- 错题解析 -->
                    <div
                      v-if="item.errorReason && item.errorReason.trim()"
                      style="margin: 16px 0"
                    >
                      <strong style="color: blue">错题解析：</strong>
                      <div
                        class="v-html-content"
                        v-html="ex(item.errorReason)"
                        @click="handleLinkClick"
                        style="
                          min-height: 60px;
                          padding: 8px;
                          margin: 0.5em 0;
                          background: white;
                          border: 1px solid lightblue;
                        "
                      ></div>
                      <!-- 新增：错题解析图片预览 -->
                      <div
                        v-if="item.errorReasonImgUrls?.length"
                        class="small-imgs-wrap"
                      >
                        <img
                          v-for="(url, idx) in item.errorReasonImgUrls"
                          :key="`item-errorReason-${item.id}-${idx}`"
                          :src="url"
                          alt="原题"
                          class="small-img"
                          @click="openImageViewer(url)"
                        />
                      </div>
                    </div>

                    <!-- 标签 -->
                    <p
                      v-if="item.errorType && item.errorType.trim()"
                      style="margin-bottom: 1em"
                    >
                      <strong style="color: blue">标签：</strong
                      >{{ item.errorType }}
                    </p>

                    <!-- 可编辑题卡题目 -->
                    <div @dblclick="openQuestionEditor(item.id, 14)">
                      <strong
                        style="color: blue; cursor: pointer"
                        @click.stop="toggleCardQuestion(item)"
                        >题卡题目：</strong
                      >
                      <div v-if="isCardQuestionOpen(item)">
                        <div
                          v-html="
                            !(
                              item.question.replace(/<[^>]*>/g, '').trim()
                                .length == 0 &&
                              !/(img|video|audio)/i.test(item.question || '')
                            )
                              ? ex(item.question)
                              : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                          "
                          @click="handleLinkClick"
                          style="
                            min-height: 55px;
                            padding: 8px;
                            margin: 0.25em 0 1em 0;
                            border: 1px solid lightblue;
                          "
                          :style="{
                            background: !(
                              item.question.replace(/<[^>]*>/g, '').trim()
                                .length == 0 &&
                              !/(img|video|audio)/i.test(item.question || '')
                            )
                              ? 'white'
                              : '#d4edda',
                          }"
                        ></div>
                      </div>
                    </div>

                    <!-- 可编辑答案 -->
                    <div style="padding: 6px 0">
                      <p
                        @click="toggleFilter1(item)"
                        style="display: flex; cursor: pointer"
                      >
                        <strong style="color: green">答案：</strong>
                      </p>
                      <div v-if="isAnswerTextOpen(item)">
                        <div @dblclick="openQuestionEditor(item.id, 12)">
                          <div>
                            <div
                              v-html="
                                !(
                                  item.answer.replace(/<[^>]*>/g, '').trim()
                                    .length == 0 &&
                                  !/(img|video|audio)/i.test(item.answer || '')
                                )
                                  ? ex(item.answer)
                                  : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                              "
                              @click="handleLinkClick"
                              style="
                                min-height: 55px;
                                padding: 8px;
                                margin: 0.25em 0 1em 0;
                                border: 1px solid lightblue;
                              "
                              :style="{
                                background: !(
                                  item.answer.replace(/<[^>]*>/g, '').trim()
                                    .length == 0 &&
                                  !/(img|video|audio)/i.test(item.answer || '')
                                )
                                  ? 'white'
                                  : '#d4edda',
                              }"
                            ></div>
                          </div>
                        </div>
                      </div>
                    </div>

                    <!-- 可编辑解析 -->
                    <div @dblclick="openQuestionEditor(item.id, 13)">
                      <strong
                        style="color: green; cursor: pointer"
                        @click.stop="toggleAnalysis(item)"
                        >解析：</strong
                      >
                      <audio-clips
                        :target="item"
                        field="questionAudios"
                        label="题目"
                      />
                      <div v-if="isAnalysisOpen(item)">
                        <div
                          v-html="
                            !(
                              item.correctIdea.replace(/<[^>]*>/g, '').trim()
                                .length == 0 &&
                              !/(img|video|audio)/i.test(item.correctIdea || '')
                            )
                              ? ex(item.correctIdea)
                              : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                          "
                          @click="handleLinkClick"
                          style="
                            min-height: 55px;
                            padding: 8px;
                            margin: 0.25em 0;
                            border: 1px solid lightblue;
                          "
                          :style="{
                            background: !(
                              item.correctIdea.replace(/<[^>]*>/g, '').trim()
                                .length == 0 &&
                              !/(img|video|audio)/i.test(item.correctIdea || '')
                            )
                              ? 'white'
                              : '#d4edda',
                          }"
                        ></div>
                      </div>
                    </div>

                    <div v-if="isAnswerTextOpen(item)">
                      <!-- 备用 -->
                      <p v-if="item.trap && item.trap.trim()">
                        <strong style="color: blue">备用：</strong
                        >{{ item.trap }}
                        <span
                          v-if="item.trapDetail && item.trapDetail.trim()"
                          style="color: #666; margin-left: 10px"
                        >
                          | 详解：{{ item.trapDetail }}
                        </span>
                      </p>

                      <div style="margin: 16px 0">
                        <div style="align-items: center; display: flex">
                          <strong style="color: green">考点总结：</strong>
                          <button
                            class="read-btn"
                            style="font-size: 10px"
                            @click="switchQ(index)"
                          >
                            {{ showQ[index] == 1 ? "关闭" : "查看" }}
                          </button>
                        </div>
                        <div
                          v-if="showQ[index] == 1"
                          class="v-html-content"
                          v-html="
                            ex(
                              finalQuestionTypeSummary.find(
                                (i) =>
                                  i.subject === item.subject?.trim() &&
                                  i.subClass === item.subClass?.trim()
                              )?.questionTypeSummary || '无'
                            )
                          "
                          @click="handleLinkClick"
                        ></div>
                        <div class="small-imgs-wrap" v-if="showQ[index] == 1">
                          <img
                            v-for="(url, idx) in finalQuestionTypeSummary.find(
                              (i) =>
                                i.subject === item.subject?.trim() &&
                                i.subClass === item.subClass?.trim()
                            )?.questionTypeImgUrls || []"
                            :key="idx"
                            :src="url"
                            alt="原题"
                            class="small-img"
                            @click="openImageViewer(url)"
                          />
                        </div>
                      </div>

                      <!-- 完善方法 -->
                      <p v-if="item.improveMethod && item.improveMethod.trim()">
                        <strong style="color: blue">日积月累：</strong
                        >{{ item.improveMethod }}
                      </p>
                      <!-- 举一反三 -->
                      <div
                        v-if="
                          (item.similarText && item.similarText.trim()) ||
                          (item.similarImgUrls &&
                            item.similarImgUrls.length > 0)
                        "
                      >
                        <strong style="color: blue">举一反三：</strong>
                        <div
                          class="v-html-content"
                          v-html="ex(item.similarText)"
                          @click="handleLinkClick"
                        ></div>
                        <br />
                        <template
                          v-if="
                            !item.similarImgUrls ||
                            item.similarImgUrls.length === 0
                          "
                        >
                        </template>
                        <template v-else>
                          <div class="small-imgs-wrap">
                            <img
                              v-for="(url, idx) in item.similarImgUrls"
                              :key="`item-similar-${item.id}-${idx}`"
                              :src="url"
                              alt="举一反三"
                              class="small-img"
                              @click="openImageViewer(url)"
                            />
                          </div>
                        </template>
                      </div>
                    </div>
                  </div>
                </div>

                <div v-if="currentTreeMistaker.length === 0" class="empty-tip">
                  该分类下暂无错题
                </div>
              </div>
            </div>
          </div>
        </div>
        <!-- 原有的平铺模式 -->
        <div v-if="listViewMode === 'flat'" class="error-list">
          <div
            class="error-item"
            v-for="(item, index) in pagedMistaker"
            :key="item.id"
            :data-id="item.id"
          >
            <div class="error-header">
              <span
                >{{ (listPage - 1) * listPageSize + index + 1 }}/{{
                  showMistaker.length
                }}</span
              >
              <span class="error-id">题号：{{ item.id }}</span>
              <span>
                <strong>{{ item.user }}</strong
                >&nbsp;-&nbsp;{{ item.subject }}&nbsp;-&nbsp;{{ item.subClass }}
              </span>
              <span v-if="!isMobile" class="error-date">{{
                formatDateWithWeek(item.addDate)
              }}</span>
            </div>

            <div class="error-content">
              <div>
                <div
                  style="
                    display: flex;
                    justify-content: space-between;
                    align-items: center;
                  "
                >
                  <div style="display: flex; align-items: center; gap: 8px">
                    <strong
                      style="color: blue; cursor: pointer"
                      @dblclick="openQuestionEditor(item.id, 15)"
                      @click="togglePaperText(item.id)"
                      >完整试卷：
                      <span
                        v-if="hasRichContent(getOriginalText(item))"
                        class="filter-arrow"
                        :class="{ up: isPaperTextOpen(item.id) }"
                        >↓</span
                      ></strong
                    >
                    <audio-clips
                      :target="resolveOriginalTextHolder(item)"
                      field="originalAudios"
                      label="试卷"
                    />
                  </div>
                  <div v-if="!isMobile" class="error-actions">
                    <button
                      style="
                        background: transparent;
                        color: black;
                        align-items: center;
                        justify-content: center;
                        gap: 2px;
                      "
                      v-if="
                        !String(item.reviewDate).split(',')[1] ||
                        Number(String(item.reviewDate).split(',')[1]) == 0
                      "
                      class="read-btn"
                      @click="switchFav(item)"
                    >
                      <i
                        class="material-icons"
                        style="
                          font-size: 1.88em;
                          color: blue;
                          vertical-align: middle;
                        "
                        >star_border</i
                      >收藏
                    </button>
                    <button
                      style="
                        background: transparent;
                        color: black;
                        align-items: center;
                        justify-content: center;
                        gap: 2px;
                      "
                      v-if="
                        String(item.reviewDate).split(',')[1] &&
                        Number(String(item.reviewDate).split(',')[1]) == 1
                      "
                      class="read-btn"
                      @click="switchFav(item)"
                    >
                      <i
                        class="material-icons"
                        style="
                          font-size: 1.88em;
                          color: blue;
                          vertical-align: middle;
                        "
                        >star</i
                      >收藏
                    </button>
                    <span
                      class="read-btn"
                      @click="addReview(item)"
                      style="background-color: blue"
                    >
                      掌握程度: {{ item.importantLevel }}级
                    </span>
                    <button class="read-btn" @click="editError(item, 2)">
                      编辑
                    </button>
                    <button class="read-btn" @click="deleteError(item.id)">
                      删除
                    </button>
                    <button
                      class="read-btn"
                      @click.stop="startReading(getGlobalIndex(item.id))"
                    >
                      朗读
                    </button>
                    <button
                      class="read-btn"
                      @click.stop="toggleVoiceReading(item)"
                    >
                      语音
                    </button>
                  </div>
                </div>
                <div
                  v-if="
                    isPaperTextOpen(item.id) &&
                    !(
                      getOriginalText(item)
                        .replace(/<[^>]*>/g, '')
                        .trim().length == 0 &&
                      !/(img|video|audio)/i.test(getOriginalText(item) || '')
                    )
                  "
                  class="v-html-content"
                  v-html="ex(getOriginalText(item))"
                  @click="handleLinkClick"
                  style="
                    min-height: 60px;
                    padding: 8px;
                    background: white;
                    border: 1px solid lightblue;
                  "
                  :style="{ margin: isMobile ? '0.5em 0' : '0' }"
                  @dblclick="openQuestionEditor(item.id, 15)"
                ></div>
                <div
                  v-if="
                    isPaperTextOpen(item.id) &&
                    !hasRichContent(getOriginalText(item))
                  "
                  class="v-html-content"
                  style="
                    min-height: 60px;
                    padding: 8px;
                    background: white;
                    border: 1px solid lightblue;
                  "
                  :style="{ margin: isMobile ? '0.5em 0' : '0' }"
                >
                  无
                </div>
                <br />
                <div
                  class="small-imgs-wrap"
                  v-if="item.originalImgUrls?.length"
                >
                  <img
                    v-for="(url, idx) in item.originalImgUrls"
                    :key="`item-original-${item.id}-${idx}`"
                    :src="url"
                    alt="原题"
                    loading="lazy"
                    class="small-img"
                    @click="openImageViewer(url)"
                  />
                </div>
              </div>

              <!-- 错题解析 -->
              <div
                v-if="item.errorReason && item.errorReason.trim()"
                style="margin: 16px 0"
              >
                <strong style="color: blue">错题解析：</strong>
                <div
                  class="v-html-content"
                  v-html="ex(item.errorReason)"
                  @click="handleLinkClick"
                  style="
                    min-height: 60px;
                    padding: 8px;
                    margin: 0.5em 0;
                    background: white;
                    border: 1px solid lightblue;
                  "
                ></div>
                <!-- 新增：错题解析图片预览 -->
                <div
                  v-if="item.errorReasonImgUrls?.length"
                  class="small-imgs-wrap"
                >
                  <img
                    v-for="(url, idx) in item.errorReasonImgUrls"
                    :key="`item-errorReason-${item.id}-${idx}`"
                    :src="url"
                    alt="原题"
                    loading="lazy"
                    class="small-img"
                    @click="openImageViewer(url)"
                  />
                </div>
              </div>

              <!-- 标签 -->
              <p
                v-if="item.errorType && item.errorType.trim()"
                style="margin-bottom: 1em"
              >
                <strong style="color: blue">标签：</strong>{{ item.errorType }}
              </p>

              <!-- 备用 -->
              <p v-if="item.trap && item.trap.trim()">
                <strong style="color: blue">备用：</strong>{{ item.trap }}
                <span
                  v-if="item.trapDetail && item.trapDetail.trim()"
                  style="color: #666; margin-left: 10px"
                >
                  | 详解：{{ item.trapDetail }}
                </span>
              </p>

              <!-- 完善方法 -->
              <p v-if="item.improveMethod && item.improveMethod.trim()">
                <strong style="color: blue">日积月累：</strong
                >{{ item.improveMethod }}
              </p>
              <!-- 修复：p标签不能嵌套div，改为div -->
              <div
                v-if="
                  (item.similarText && item.similarText.trim()) ||
                  (item.similarImgUrls && item.similarImgUrls.length > 0)
                "
              >
                <strong style="color: blue">举一反三：</strong>
                <div
                  class="v-html-content"
                  v-html="ex(item.similarText)"
                  @click="handleLinkClick"
                ></div>
                <br />
                <template
                  v-if="
                    !item.similarImgUrls || item.similarImgUrls.length === 0
                  "
                >
                </template>
                <template v-else>
                  <div class="small-imgs-wrap">
                    <img
                      v-for="(url, idx) in item.similarImgUrls"
                      :key="`item-similar-${item.id}-${idx}`"
                      :src="url"
                      alt="举一反三"
                      loading="lazy"
                      class="small-img"
                      @click="openImageViewer(url)"
                    />
                  </div>
                </template>
              </div>

              <!-- 可编辑题卡题目 -->
              <div @dblclick="openQuestionEditor(item.id, 14)">
                <strong
                  style="color: blue; cursor: pointer"
                  @click.stop="toggleCardQuestion(item)"
                  >题卡题目：</strong
                >
                <div v-if="isCardQuestionOpen(item)">
                  <div
                    v-html="
                      !(
                        item.question.replace(/<[^>]*>/g, '').trim().length ==
                          0 && !/(img|video|audio)/i.test(item.question || '')
                      )
                        ? ex(item.question)
                        : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                    "
                    @click="handleLinkClick"
                    style="
                      min-height: 55px;
                      padding: 8px;
                      margin: 0.25em 0 1em 0;
                      border: 1px solid lightblue;
                    "
                    :style="{
                      background: !(
                        item.question.replace(/<[^>]*>/g, '').trim().length ==
                          0 && !/(img|video|audio)/i.test(item.question || '')
                      )
                        ? 'white'
                        : '#d4edda',
                    }"
                  ></div>
                </div>
              </div>

              <!-- 可编辑答案与解析 -->
              <div style="padding: 6px 0">
                <p
                  @click="toggleFilter1(item)"
                  style="display: flex; cursor: pointer"
                >
                  <strong style="color: green">答案：</strong>
                </p>

                <div v-if="isAnswerTextOpen(item)">
                  <div @dblclick="openQuestionEditor(item.id, 12)">
                    <div>
                      <div
                        v-html="
                          !(
                            item.answer.replace(/<[^>]*>/g, '').trim().length ==
                              0 && !/(img|video|audio)/i.test(item.answer || '')
                          )
                            ? ex(item.answer)
                            : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                        "
                        @click="handleLinkClick"
                        style="
                          min-height: 55px;
                          padding: 8px;
                          margin: 0.25em 0 1em 0;
                          border: 1px solid lightblue;
                        "
                        :style="{
                          background: !(
                            item.answer.replace(/<[^>]*>/g, '').trim().length ==
                              0 && !/(img|video|audio)/i.test(item.answer || '')
                          )
                            ? 'white'
                            : '#d4edda',
                        }"
                      ></div>
                    </div>
                  </div>
                </div>
              </div>

              <!-- 可编辑解析 -->
              <div @dblclick="openQuestionEditor(item.id, 13)">
                <strong
                  style="color: green; cursor: pointer"
                  @click.stop="toggleAnalysis(item)"
                  >解析：</strong
                >
                <audio-clips
                  :target="item"
                  field="questionAudios"
                  label="题目"
                />
                <div v-if="isAnalysisOpen(item)">
                  <div
                    v-html="
                      !(
                        item.correctIdea.replace(/<[^>]*>/g, '').trim()
                          .length == 0 &&
                        !/(img|video|audio)/i.test(item.correctIdea || '')
                      )
                        ? ex(item.correctIdea)
                        : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                    "
                    @click="handleLinkClick"
                    style="
                      min-height: 55px;
                      padding: 8px;
                      margin: 0.25em 0;
                      border: 1px solid lightblue;
                    "
                    :style="{
                      background: !(
                        item.correctIdea.replace(/<[^>]*>/g, '').trim()
                          .length == 0 &&
                        !/(img|video|audio)/i.test(item.correctIdea || '')
                      )
                        ? 'white'
                        : '#d4edda',
                    }"
                  ></div>
                </div>
              </div>

              <div v-if="isAnswerTextOpen(item)">
                <div style="margin: 16px 0">
                  <div style="align-items: center; display: flex">
                    <strong style="color: green">考点总结：</strong>
                    <button
                      class="read-btn"
                      style="font-size: 10px"
                      @click="switchQ(index)"
                    >
                      {{ showQ[index] == 1 ? "关闭" : "查看" }}
                    </button>
                  </div>
                  <div
                    v-if="showQ[index] == 1"
                    class="v-html-content"
                    v-html="
                      ex(
                        finalQuestionTypeSummary.find(
                          (i) =>
                            i.subject === item.subject?.trim() &&
                            i.subClass === item.subClass?.trim()
                        )?.questionTypeSummary || '无'
                      )
                    "
                    @click="handleLinkClick"
                  ></div>
                  <div class="small-imgs-wrap" v-if="showQ[index] == 1">
                    <img
                      v-for="(url, idx) in finalQuestionTypeSummary.find(
                        (i) =>
                          i.subject === item.subject?.trim() &&
                          i.subClass === item.subClass?.trim()
                      )?.questionTypeImgUrls || []"
                      :key="idx"
                      :src="url"
                      alt="原题"
                      class="small-img"
                      @click="openImageViewer(url)"
                    />
                  </div>
                </div>
              </div>
            </div>
            <div v-if="isMobile" class="error-actions">
              <button
                style="
                  background: transparent;
                  color: black;
                  align-items: center;
                  justify-content: center;
                  gap: 2px;
                "
                v-if="
                  !String(item.reviewDate).split(',')[1] ||
                  Number(String(item.reviewDate).split(',')[1]) == 0
                "
                class="read-btn"
                @click="switchFav(item)"
              >
                <i
                  class="material-icons"
                  style="font-size: 1.88em; color: blue; vertical-align: middle"
                  >star_border</i
                >收藏
              </button>
              <button
                style="
                  background: transparent;
                  color: black;
                  align-items: center;
                  justify-content: center;
                  gap: 2px;
                "
                v-if="
                  String(item.reviewDate).split(',')[1] &&
                  Number(String(item.reviewDate).split(',')[1]) == 1
                "
                class="read-btn"
                @click="switchFav(item)"
              >
                <i
                  class="material-icons"
                  style="font-size: 1.88em; color: blue; vertical-align: middle"
                  >star</i
                >收藏
              </button>
              <span
                class="read-btn"
                @click="addReview(item)"
                style="background-color: blue"
              >
                {{ item.importantLevel }}级
              </span>
              <button class="read-btn" @click="editError(item, 2)">编辑</button>
              <button class="read-btn" @click="deleteError(item.id)">
                删除
              </button>
              <button
                class="read-btn"
                @click.stop="startReading(getGlobalIndex(item.id))"
              >
                朗读
              </button>
              <button class="read-btn" @click.stop="toggleVoiceReading(item)">
                语音
              </button>
            </div>
          </div>

          <!-- 分页：一次只渲染一页，避免题目过多时卡顿或崩溃 -->
          <div v-if="listTotalPages > 1" class="list-pager">
            <button
              class="read-btn"
              :disabled="listPage <= 1"
              @click="listPage = 1"
            >
              首页
            </button>
            <button
              class="read-btn"
              :disabled="listPage <= 1"
              @click="listPage = Math.max(1, listPage - 1)"
            >
              上一页
            </button>
            <span class="list-pager-info">
              第 {{ Math.min(listPage, listTotalPages) }} /
              {{ listTotalPages }} 页（共 {{ showMistaker.length }} 题）
            </span>
            <button
              class="read-btn"
              :disabled="listPage >= listTotalPages"
              @click="listPage = Math.min(listTotalPages, listPage + 1)"
            >
              下一页
            </button>
            <button
              class="read-btn"
              :disabled="listPage >= listTotalPages"
              @click="listPage = listTotalPages"
            >
              末页
            </button>
          </div>
        </div>

        <!-- 原有的分组模式 -->
        <div v-if="listViewMode === 'group'" class="error-list">
          <!-- 现有分组模式代码保持不变 -->
          <div
            v-for="subjectGroup in groupedMistaker"
            :key="subjectGroup.subject"
            class="subject-group"
          >
            <!-- 科目标题 -->
            <div
              class="group-header subject-header"
              @click="toggleCollapse('subject', subjectGroup.subject)"
            >
              <div class="header-content">
                <h4>{{ subjectGroup.subject }}</h4>
                <span class="group-count"
                  >（共{{ subjectGroup.errors.length }}题）</span
                >
              </div>
              <span
                class="collapse-icon"
                :class="{
                  collapsed: isCollapsed('subject', subjectGroup.subject),
                }"
              >
                ▼
              </span>
            </div>

            <div
              v-show="!isCollapsed('subject', subjectGroup.subject)"
              class="group-content"
            >
              <div
                v-for="subClassGroup in subjectGroup.subClasses"
                :key="`${subjectGroup.subject}-${subClassGroup.subClass}`"
                class="subclass-group"
              >
                <!-- 考点标题 -->
                <div
                  class="group-header subclass-header"
                  @click="
                    toggleCollapse(
                      'subClass',
                      `${subjectGroup.subject}-${subClassGroup.subClass}`
                    )
                  "
                >
                  <div class="header-content">
                    <h5>考点：{{ subClassGroup.subClass }}</h5>
                    <span class="group-count"
                      >（共{{ subClassGroup.errors.length }}题）</span
                    >
                  </div>
                  <span
                    class="collapse-icon"
                    :class="{
                      collapsed: isCollapsed(
                        'subClass',
                        `${subjectGroup.subject}-${subClassGroup.subClass}`
                      ),
                    }"
                  >
                    ▼
                  </span>
                </div>

                <div
                  v-show="
                    !isCollapsed(
                      'subClass',
                      `${subjectGroup.subject}-${subClassGroup.subClass}`
                    )
                  "
                  class="group-content"
                >
                  <div
                    class="error-item"
                    v-for="item in subClassGroup.errors"
                    :key="item.id"
                    :data-id="item.id"
                  >
                    <div class="error-header">
                      <span class="error-id">题号：{{ item.id }}</span>
                      <span
                        ><strong>{{ item.user }}</strong></span
                      >
                      <span class="error-date">{{
                        formatDateWithWeek(item.addDate)
                      }}</span>
                    </div>

                    <div class="error-content">
                      <!-- 原题 -->
                      <div>
                        <div
                          style="
                            display: flex;
                            justify-content: space-between;
                            align-items: center;
                          "
                        >
                          <div
                            style="display: flex; align-items: center; gap: 8px"
                          >
                            <strong
                              style="color: blue; cursor: pointer"
                              @dblclick="openQuestionEditor(item.id, 15)"
                              @click="togglePaperText(item.id)"
                              >完整试卷：
                              <span
                                v-if="hasRichContent(getOriginalText(item))"
                                class="filter-arrow"
                                :class="{ up: isPaperTextOpen(item.id) }"
                                >↓</span
                              ></strong
                            >
                            <audio-clips
                              :target="resolveOriginalTextHolder(item)"
                              field="originalAudios"
                              label="试卷"
                            />
                          </div>
                          <div v-if="!isMobile" class="error-actions">
                            <button
                              style="
                                background: transparent;
                                color: black;
                                align-items: center;
                                justify-content: center;
                                gap: 2px;
                              "
                              v-if="
                                !String(item.reviewDate).split(',')[1] ||
                                Number(String(item.reviewDate).split(',')[1]) ==
                                  0
                              "
                              class="read-btn"
                              @click="switchFav(item)"
                            >
                              <i
                                class="material-icons"
                                style="
                                  font-size: 1.88em;
                                  color: blue;
                                  vertical-align: middle;
                                "
                                >star_border</i
                              >收藏
                            </button>
                            <button
                              style="
                                background: transparent;
                                color: black;
                                align-items: center;
                                justify-content: center;
                                gap: 2px;
                              "
                              v-if="
                                String(item.reviewDate).split(',')[1] &&
                                Number(String(item.reviewDate).split(',')[1]) ==
                                  1
                              "
                              class="read-btn"
                              @click="switchFav(item)"
                            >
                              <i
                                class="material-icons"
                                style="
                                  font-size: 1.88em;
                                  color: blue;
                                  vertical-align: middle;
                                "
                                >star</i
                              >收藏
                            </button>
                            <span
                              class="read-btn"
                              @click="addReview(item)"
                              style="background-color: blue"
                            >
                              掌握程度: {{ item.importantLevel }}级
                            </span>
                            <button
                              class="read-btn"
                              @click="editError(item, 2)"
                            >
                              编辑
                            </button>
                            <button
                              class="read-btn"
                              @click="deleteError(item.id)"
                            >
                              删除
                            </button>
                            <button
                              class="read-btn"
                              @click.stop="
                                startReading(getGlobalIndex(item.id))
                              "
                            >
                              朗读
                            </button>
                            <button
                              class="read-btn"
                              @click.stop="toggleVoiceReading(item)"
                            >
                              语音
                            </button>
                          </div>
                        </div>
                        <div
                          v-if="
                            isPaperTextOpen(item.id) &&
                            !(
                              getOriginalText(item)
                                .replace(/<[^>]*>/g, '')
                                .trim().length == 0 &&
                              !/(img|video|audio)/i.test(
                                getOriginalText(item) || ''
                              )
                            )
                          "
                          class="v-html-content"
                          v-html="ex(getOriginalText(item))"
                          style="
                            min-height: 60px;
                            padding: 8px;
                            background: white;
                            border: 1px solid lightblue;
                          "
                          @click="handleLinkClick"
                          :style="{ margin: isMobile ? '0.5em 0' : '0' }"
                          @dblclick="openQuestionEditor(item.id, 15)"
                        ></div>
                        <div
                          v-if="
                            isPaperTextOpen(item.id) &&
                            !hasRichContent(getOriginalText(item))
                          "
                          class="v-html-content"
                          style="
                            min-height: 60px;
                            padding: 8px;
                            background: white;
                            border: 1px solid lightblue;
                          "
                          :style="{ margin: isMobile ? '0.5em 0' : '0' }"
                        >
                          无
                        </div>
                        <br />
                        <div
                          class="small-imgs-wrap"
                          v-if="item.originalImgUrls?.length"
                        >
                          <img
                            v-for="(url, idx) in item.originalImgUrls"
                            :key="`item-original-${item.id}-${idx}`"
                            :src="url"
                            alt="原题"
                            class="small-img"
                            @click="openImageViewer(url)"
                          />
                        </div>
                      </div>

                      <!-- 标签 -->
                      <p
                        v-if="item.errorType && item.errorType.trim()"
                        style="margin-bottom: 1em"
                      >
                        <strong style="color: blue">标签：</strong
                        >{{ item.errorType }}
                      </p>

                      <!-- 错题解析 -->
                      <div
                        v-if="item.errorReason && item.errorReason.trim()"
                        style="margin: 16px 0"
                      >
                        <strong style="color: blue">错题解析：</strong>
                        <div
                          class="v-html-content"
                          v-html="ex(item.errorReason)"
                          style="
                            min-height: 60px;
                            padding: 8px;
                            margin: 0.5em 0;
                            background: white;
                            border: 1px solid lightblue;
                          "
                          @click="handleLinkClick"
                        ></div>
                        <div
                          v-if="item.errorReasonImgUrls?.length"
                          class="small-imgs-wrap"
                        ></div>
                      </div>

                      <!-- 备用 -->
                      <p v-if="item.trap && item.trap.trim()">
                        <strong style="color: blue">备用：</strong
                        >{{ item.trap }}
                        <span
                          v-if="item.trapDetail && item.trapDetail.trim()"
                          style="color: #666; margin-left: 10px"
                        >
                          | 详解：{{ item.trapDetail }}
                        </span>
                      </p>

                      <!-- 完善方法 -->
                      <p v-if="item.improveMethod && item.improveMethod.trim()">
                        <strong style="color: blue">本考点提高方法：</strong
                        >{{ item.improveMethod }}
                      </p>

                      <!-- 举一反三 -->
                      <div
                        v-if="
                          (item.similarText && item.similarText.trim()) ||
                          (item.similarImgUrls &&
                            item.similarImgUrls.length > 0)
                        "
                      >
                        <strong style="color: blue">举一反三：</strong>
                        <div
                          class="v-html-content"
                          v-html="ex(item.similarText)"
                          @click="handleLinkClick"
                        ></div>
                        <br />
                        <template v-if="item.similarImgUrls?.length">
                          <div class="small-imgs-wrap"></div>
                        </template>
                      </div>

                      <!-- 可编辑题卡题目 -->
                      <div @dblclick="openQuestionEditor(item.id, 14)">
                        <strong
                          style="color: blue; cursor: pointer"
                          @click.stop="toggleCardQuestion(item)"
                          >题卡题目：</strong
                        >
                        <div v-if="isCardQuestionOpen(item)">
                          <div
                            v-html="
                              !(
                                item.question.replace(/<[^>]*>/g, '').trim()
                                  .length == 0 &&
                                !/(img|video|audio)/i.test(item.question || '')
                              )
                                ? ex(item.question)
                                : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                            "
                            @click="handleLinkClick"
                            style="
                              min-height: 55px;
                              padding: 8px;
                              margin: 0.25em 0 1em 0;
                              border: 1px solid lightblue;
                            "
                            :style="{
                              background: !(
                                item.question.replace(/<[^>]*>/g, '').trim()
                                  .length == 0 &&
                                !/(img|video|audio)/i.test(item.question || '')
                              )
                                ? 'white'
                                : '#d4edda',
                            }"
                          ></div>
                        </div>
                      </div>

                      <!-- 可编辑答案 -->
                      <div style="padding: 6px 0">
                        <p
                          @click="toggleFilter1(item)"
                          style="display: flex; cursor: pointer"
                        >
                          <strong style="color: green">答案：</strong>
                        </p>
                        <div v-if="isAnswerTextOpen(item)">
                          <div @dblclick="openQuestionEditor(item.id, 12)">
                            <div>
                              <div
                                v-html="
                                  !(
                                    item.answer.replace(/<[^>]*>/g, '').trim()
                                      .length == 0 &&
                                    !/(img|video|audio)/i.test(
                                      item.answer || ''
                                    )
                                  )
                                    ? ex(item.answer)
                                    : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                                "
                                @click="handleLinkClick"
                                style="
                                  min-height: 55px;
                                  padding: 8px;
                                  margin: 0.25em 0 1em 0;
                                  border: 1px solid lightblue;
                                "
                                :style="{
                                  background: !(
                                    item.answer.replace(/<[^>]*>/g, '').trim()
                                      .length == 0 &&
                                    !/(img|video|audio)/i.test(
                                      item.answer || ''
                                    )
                                  )
                                    ? 'white'
                                    : '#d4edda',
                                }"
                              ></div>
                            </div>
                          </div>
                        </div>
                      </div>

                      <!-- 可编辑解析 -->
                      <div @dblclick="openQuestionEditor(item.id, 13)">
                        <strong
                          style="color: green; cursor: pointer"
                          @click.stop="toggleAnalysis(item)"
                          >解析：</strong
                        >
                        <audio-clips
                          :target="item"
                          field="questionAudios"
                          label="题目"
                        />
                        <div v-if="isAnalysisOpen(item)">
                          <div
                            v-html="
                              !(
                                item.correctIdea.replace(/<[^>]*>/g, '').trim()
                                  .length == 0 &&
                                !/(img|video|audio)/i.test(
                                  item.correctIdea || ''
                                )
                              )
                                ? ex(item.correctIdea)
                                : '<div style=&quot;color: #999;padding: 4px 0&quot;>无内容！双击可编辑，单击已有图片可放大浏览。</div>'
                            "
                            @click="handleLinkClick"
                            style="
                              min-height: 55px;
                              padding: 8px;
                              margin: 0.25em 0;
                              border: 1px solid lightblue;
                            "
                            :style="{
                              background: !(
                                item.correctIdea.replace(/<[^>]*>/g, '').trim()
                                  .length == 0 &&
                                !/(img|video|audio)/i.test(
                                  item.correctIdea || ''
                                )
                              )
                                ? 'white'
                                : '#d4edda',
                            }"
                          ></div>
                        </div>
                      </div>

                      <div v-if="isAnswerTextOpen(item)">
                        <div style="margin: 16px 0">
                          <div style="align-items: center; display: flex">
                            <strong style="color: green">考点总结：</strong>
                            <button
                              class="read-btn"
                              style="font-size: 10px"
                              @click="switchQ(index)"
                            >
                              {{ showQ[index] == 1 ? "关闭" : "查看" }}
                            </button>
                          </div>
                          <div
                            v-if="showQ[index] == 1"
                            class="v-html-content"
                            v-html="
                              ex(
                                finalQuestionTypeSummary.find(
                                  (i) =>
                                    i.subject === item.subject?.trim() &&
                                    i.subClass === item.subClass?.trim()
                                )?.questionTypeSummary || '无'
                              )
                            "
                            @click="handleLinkClick"
                          ></div>
                          <div class="small-imgs-wrap" v-if="showQ[index] == 1">
                            <img
                              v-for="(
                                url, idx
                              ) in finalQuestionTypeSummary.find(
                                (i) =>
                                  i.subject === item.subject?.trim() &&
                                  i.subClass === item.subClass?.trim()
                              )?.questionTypeImgUrls || []"
                              :key="idx"
                              :src="url"
                              alt="原题"
                              class="small-img"
                              @click="openImageViewer(url)"
                            />
                          </div>
                        </div>
                      </div>
                    </div>

                    <div v-if="isMobile" class="error-actions">
                      <button
                        style="
                          background: transparent;
                          color: black;
                          align-items: center;
                          justify-content: center;
                          gap: 2px;
                        "
                        v-if="
                          !String(item.reviewDate).split(',')[1] ||
                          Number(String(item.reviewDate).split(',')[1]) == 0
                        "
                        class="read-btn"
                        @click="switchFav(item)"
                      >
                        <i
                          class="material-icons"
                          style="
                            font-size: 1.88em;
                            color: blue;
                            vertical-align: middle;
                          "
                          >star_border</i
                        >收藏
                      </button>
                      <button
                        style="
                          background: transparent;
                          color: black;
                          align-items: center;
                          justify-content: center;
                          gap: 2px;
                        "
                        v-if="
                          String(item.reviewDate).split(',')[1] &&
                          Number(String(item.reviewDate).split(',')[1]) == 1
                        "
                        class="read-btn"
                        @click="switchFav(item)"
                      >
                        <i
                          class="material-icons"
                          style="
                            font-size: 1.88em;
                            color: blue;
                            vertical-align: middle;
                          "
                          >star</i
                        >收藏
                      </button>
                      <button class="read-btn" @click="editError(item, 2)">
                        编辑
                      </button>
                      <button class="read-btn" @click="deleteError(item.id)">
                        删除
                      </button>
                      <button
                        class="read-btn"
                        @click.stop="startReading(getGlobalIndex(item.id))"
                      >
                        朗读
                      </button>
                      <button
                        class="read-btn"
                        @click.stop="toggleVoiceReading(item)"
                      >
                        语音
                      </button>
                      <button
                        class="action"
                        @click="editCheatSheet(item.user, item.subject)"
                        style="background-color: white; color: blue"
                      >
                        CS
                      </button>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div v-else class="empty-tip">
          {{ mistaker.length === 0 ? "暂无题目数据，请添加题目" : "" }}
        </div>
      </div>
      <!-- 日积月累任务视图 -->
      <div v-if="currentView === 'task'" class="task-view">
        <div
          class="task-view-header"
          style="
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 10px;
            gap: 12px;
            flex-wrap: wrap;
          "
        >
          <h3 style="margin: 0">日积月累任务列表</h3>
          <div style="display: flex; align-items: center; gap: 8px">
            <button
              @click="shiftTaskMonth(-1)"
              class="read-btn"
              style="padding: 4px 10px"
            >
              ◀
            </button>
            <input
              type="month"
              v-model="currentTaskMonth"
              style="padding: 4px 8px; font-size: 14px"
            />
            <button
              @click="shiftTaskMonth(1)"
              class="read-btn"
              style="padding: 4px 10px"
            >
              ▶
            </button>
          </div>
          <button @click="openAddTaskModal" class="add-task-btn">
            添加任务
          </button>
        </div>

        <div class="task-calendar-wrap" v-if="taskList.length">
          <table class="task-calendar-table">
            <thead>
              <tr>
                <th class="col-task">任务</th>
                <th class="col-action">操作</th>
                <th
                  v-for="d in taskMonthDays"
                  :key="'h-' + d"
                  class="col-day"
                  :class="{
                    today: isTodayInMonth(d),
                  }"
                >
                  {{ d }}
                </th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="(task, index) in taskList" :key="'row-' + index">
                <td class="col-task">
                  <div class="cal-task-header">
                    <span class="task-id">任务{{ index + 1 }}</span>
                    <span class="task-subject">: {{ task.subject }}</span>
                    <span class="task-subject">-{{ task.subClass }}</span>
                  </div>
                  <div class="cal-task-content">{{ task.improveMethod }}</div>
                </td>
                <td class="col-action">
                  <div
                    class="error-actions"
                    style="display: flex; flex-direction: column; gap: 6px"
                  >
                    <button
                      @click="editTask(task, index)"
                      class="read-btn"
                      style="margin-left: 0px"
                      title="编辑任务"
                    >
                      编辑
                    </button>
                    <button
                      @click="deleteTask(index)"
                      class="read-btn"
                      style="margin-left: 0px"
                      title="删除任务"
                    >
                      删除
                    </button>
                  </div>
                </td>
                <td
                  v-for="d in taskMonthDays"
                  :key="'c-' + index + '-' + d"
                  class="col-day"
                  :class="getDayCellClass(task, d)"
                >
                  <div class="dual-checkbox">
                    <input
                      v-if="isTodayInMonth(d)"
                      type="checkbox"
                      title="用户1"
                      :disabled="
                        task.completionHistory1?.includes(buildDateForDay(d))
                      "
                      :checked="
                        task.completionHistory1?.includes(buildDateForDay(d))
                      "
                      @change="toggleTaskCompletionByDate(task, d, 1)"
                      class="completion-checkbox user1"
                    />
                    <input
                      v-else-if="isPastDay(d)"
                      type="checkbox"
                      title="用户1"
                      disabled
                      :checked="
                        task.completionHistory1?.includes(buildDateForDay(d))
                      "
                      class="completion-checkbox user1"
                    />
                    <input
                      v-if="isTodayInMonth(d)"
                      type="checkbox"
                      title="用户2"
                      :disabled="
                        task.completionHistory2?.includes(buildDateForDay(d))
                      "
                      :checked="
                        task.completionHistory2?.includes(buildDateForDay(d))
                      "
                      @change="toggleTaskCompletionByDate(task, d, 2)"
                      class="completion-checkbox user2"
                    />
                    <input
                      v-else-if="isPastDay(d)"
                      type="checkbox"
                      title="用户2"
                      disabled
                      :checked="
                        task.completionHistory2?.includes(buildDateForDay(d))
                      "
                      class="completion-checkbox user2"
                    />
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <div v-else class="empty-tip">暂无日积月累任务。</div>
      </div>

      <!-- 任务编辑弹窗 -->
      <div class="modal" v-if="showTaskModal">
        <div class="modal-content task-modal">
          <span class="close-btn" @click="closeTaskModal">×</span>
          <h4>{{ isEditingTask ? "编辑任务" : "添加任务" }}</h4>

          <div class="task-form">
            <div class="form-group">
              <label>科目：<span class="required">*</span></label>
              <input
                v-model="taskForm.subject"
                type="text"
                placeholder="请输入科目"
                :class="{ error: taskFormErrors.subject }"
              />
              <div class="error-message" v-if="taskFormErrors.subject">
                {{ taskFormErrors.subject }}
              </div>
            </div>

            <div class="form-group">
              <label>考点：<span class="required">*</span></label>
              <input
                v-model="taskForm.subClass"
                type="text"
                placeholder="请输入考点"
                :class="{ error: taskFormErrors.subClass }"
              />
              <div class="error-message" v-if="taskFormErrors.subClass">
                {{ taskFormErrors.subClass }}
              </div>
            </div>
            <div class="form-group">
              <label>日积月累任务：</label>
              <textarea
                v-model="taskForm.improveMethod"
                rows="4"
                placeholder="请输入日积月累任务内容"
              ></textarea>
            </div>

            <div class="modal-actions">
              <button @click="closeTaskModal" class="cancel-btn">取消</button>
              <button @click="saveTask" class="save-btn">
                {{ isEditingTask ? "更新任务" : "保存任务" }}
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- 考点总结视图 -->
      <div
        v-if="currentView === 'questionTypeSummary'"
        class="question-type-summary-view"
        @click="stopReading()"
      >
        <div
          style="
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin: 10px 0px 10px 16px;
          "
        >
          <div style="display: flex; align-items: center; gap: 8px">
            <h3 style="margin: 0">考点总结</h3>
            <div class="filter-header" @click="toggleQuestionTypeSummaryFilter">
              <span
                class="filter-arrow"
                :class="{ up: isQuestionTypeSummaryFilterOpen }"
                >↓</span
              >
            </div>
          </div>
          <div style="display: flex; align-items: center; gap: 10px">
            <!-- 新增：全部展开/收起按钮 -->
            <span
              v-if="
                !isQuestionTypeSummaryAllExpanded &&
                questionTypeMapFiltered.length
              "
              @click="toggleQuestionTypeSummaryExpandAll"
              style="
                background: white;
                cursor: pointer;
                padding: 4px 8px;
                border-radius: 4px;
              "
            >
              ▶
            </span>
            <span
              v-if="
                isQuestionTypeSummaryAllExpanded &&
                questionTypeMapFiltered.length
              "
              @click="toggleQuestionTypeSummaryExpandAll"
              style="
                background: white;
                cursor: pointer;
                padding: 4px 8px;
                border-radius: 4px;
              "
            >
              ▼
            </span>
          </div>
        </div>

        <!-- 筛选区域 -->
        <div class="filter-section" v-if="isQuestionTypeSummaryFilterOpen">
          <div class="filter-form">
            <div class="filter-row">
              <div class="filter-item">
                关键字：
                <input
                  v-model.lazy="questionTypeSummaryFilterForm.keyword"
                  type="text"
                  placeholder="多个关键字(包含用户，科目等)用空格分开"
                />
              </div>
              <div class="filter-actions">
                <button
                  @click="resetQuestionTypeSummaryFilter"
                  class="reset-btn"
                >
                  重置
                </button>
              </div>
            </div>
          </div>
        </div>

        <div class="summary-list" v-if="questionTypeMapFiltered.length">
          <div
            v-for="{
              key: questionType,
              value: summaryData,
            } in questionTypeMapFiltered"
            :key="questionType"
            class="question-type-summary-group"
            :class="{
              reading:
                currentReadingQuestionTypeIndex ===
                getQuestionTypeSummaryIndex(questionType),
            }"
          >
            <!-- 分组标题 -->
            <div
              class="group-header questiontype-summary-header"
              @click="toggleQuestionTypeSummaryGroup(questionType)"
            >
              <div class="header-content">
                <h4>{{ questionType }}</h4>
              </div>
              <span
                class="collapse-icon"
                :class="{
                  collapsed: isQuestionTypeSummaryGroupCollapsed(questionType),
                }"
              >
                ▼
              </span>
            </div>

            <!-- 分组内容 -->
            <div
              v-show="!isQuestionTypeSummaryGroupCollapsed(questionType)"
              class="group-content"
            >
              <div class="summary-item">
                <div class="summary-content">
                  <div style="display: flex; justify-content: space-between">
                    <strong>总结要点：</strong>
                    <div v-if="!isMobile" class="error-importance">
                      <div class="error-actions">
                        <button
                          class="read-btn"
                          @click="editQuestionType(questionType)"
                        >
                          编辑
                        </button>
                        <button
                          class="read-btn"
                          @click="deleteQuestionType(questionType)"
                        >
                          删除
                        </button>
                        <button
                          class="read-btn"
                          @click.stop="
                            startReadingQuestionTypeSummary(
                              getQuestionTypeSummaryIndex(questionType)
                            )
                          "
                        >
                          朗读
                        </button>
                      </div>
                    </div>
                  </div>
                  <div
                    class="summary-text"
                    v-html="ex(summaryData.summary) || '暂无总结'"
                    @click="handleLinkClick"
                  ></div>
                </div>

                <!-- 图片显示 -->
                <div v-if="summaryData.img" class="small-imgs-wrap">
                  <img
                    v-for="(url, idx) in summaryData.img"
                    :key="`item-questionType-${idx}`"
                    :src="url"
                    alt="考点总结图片"
                    class="small-img"
                    @click="openImageViewer(url)"
                  />
                </div>

                <div v-if="isMobile" class="error-importance">
                  <div class="error-actions">
                    <button
                      class="read-btn"
                      @click="editQuestionType(questionType)"
                    >
                      编辑
                    </button>
                    <button
                      class="read-btn"
                      @click="deleteQuestionType(questionType)"
                    >
                      删除
                    </button>
                    <button
                      class="read-btn"
                      @click.stop="
                        startReadingQuestionTypeSummary(
                          getQuestionTypeSummaryIndex(questionType)
                        )
                      "
                    >
                      朗读
                    </button>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div v-else class="empty-tip">
          {{
            questionTypeMapFiltered.length === 0
              ? Object.keys(questionTypeMap).length === 0
                ? "暂无考点总结数据，可在添加题目时填写考点总结"
                : "未找到符合条件的考点总结"
              : ""
          }}
        </div>
      </div>
      <div v-if="currentView === 'trapSummary'" class="trap-summary-view">
        <h3>备用总结</h3>
        <div class="summary-list" v-if="Object.keys(trapMap).length">
          <div
            class="summary-item"
            v-for="(summaryData, trap) in trapMap"
            :key="trap"
          >
            <div class="summary-header">
              <span class="trap-title">{{ trap }}</span>
              <span class="trap-count"
                >（共{{ summaryData.errorIds.length }}题）</span
              >
            </div>
            <div class="summary-content">
              <strong>备用详解：</strong>
              <div class="summary-text">
                {{ summaryData.detail || "暂无详解" }}
              </div>
            </div>
            <p>
              <strong>对应题号：</strong>
              <span v-for="(id, idx) in summaryData.errorIds" :key="id">
                {{ id
                }}<template v-if="idx < summaryData.errorIds.length - 1"
                  >、</template
                >
              </span>
            </p>
          </div>
        </div>

        <div v-else class="empty-tip">
          暂无备用总结数据，请在添加题目时填写备用和备用详解
        </div>
      </div>

      <!-- CheatSheet视图 -->
      <!-- 试卷列表视图 -->
      <div v-if="currentView === 'paperList'" class="paper-list-view">
        <div class="paper-list-header">
          <div style="display: flex; align-items: center; gap: 8px">
            <h3 style="margin: 0">试卷列表（共 {{ totalPaperCount }} 张）</h3>
            <span class="filter-header" @click="togglePaperFilter">
              <span class="filter-arrow" :class="{ up: isPaperFilterOpen }"
                >↓</span
              >
            </span>
          </div>
          <div style="display: flex; align-items: center; gap: 10px">
            <button @click="clearPaperFilter" class="print-cards-btn">
              清空筛选
            </button>
            <button @click="switchView('home')" class="print-cards-btn">
              <i class="material-icons">arrow_back</i>
              返回
            </button>
          </div>
        </div>
        <div
          v-if="isPaperFilterOpen"
          class="test-filter-panel"
          style="margin-bottom: 12px"
        >
          <div class="filter-form">
            <div class="filter-row">
              <div class="filter-item">
                用户：
                <input
                  v-model="paperFilterForm.user"
                  type="text"
                  placeholder="筛选用户"
                />
                <div class="candidate-list" v-if="uniqueUsers?.length">
                  <span class="candidate-label">已有：</span>
                  <span
                    class="candidate-item"
                    v-for="item in uniqueUsers"
                    :key="`paperlist-user-${item}`"
                    @click="setPaperFilter('user', item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>
              <div class="filter-item">
                科目：
                <input
                  v-model="paperFilterForm.subject"
                  type="text"
                  placeholder="筛选科目"
                />
                <div class="candidate-list" v-if="uniqueSubjects?.length">
                  <span class="candidate-label">已有：</span>
                  <span
                    class="candidate-item"
                    v-for="item in uniqueSubjects"
                    :key="`paperlist-subject-${item}`"
                    @click="setPaperFilter('subject', item)"
                  >
                    {{ item }}
                  </span>
                </div>
              </div>
              <div class="filter-item">
                试卷标签：
                <input
                  v-model="paperFilterForm.paperTags"
                  type="text"
                  placeholder="多值用空格分开"
                />
                <div
                  class="candidate-list"
                  v-if="
                    paperTagsFor(paperFilterForm.user, paperFilterForm.subject)
                      .length
                  "
                >
                  <span
                    @click="editHave(4)"
                    class="candidate-label paper-candidate-edit"
                    title="点击重命名已有试卷标签"
                    >已有：</span
                  >
                  <span
                    class="candidate-item"
                    v-for="tag in paperTagsFor(
                      paperFilterForm.user,
                      paperFilterForm.subject
                    )"
                    :key="`paperlist-paper-tags-${tag}`"
                    @click="appendPaperTag(paperFilterForm, 'paperTags', tag)"
                  >
                    {{ tag }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
        <div v-if="filteredGroupedPapers.length" class="paper-list-groups">
          <div
            v-for="group in filteredGroupedPapers"
            :key="group.key"
            class="paper-group"
          >
            <div
              class="paper-group-header"
              @click="togglePaperGroup(group.key)"
            >
              <span class="paper-group-title">
                {{ group.user }} - {{ group.subject }}（{{
                  group.papers.length
                }}
                张）
              </span>
              <span
                class="collapse-icon"
                :class="{ collapsed: !isPaperGroupOpen(group.key) }"
                >▼</span
              >
            </div>
            <div v-if="isPaperGroupOpen(group.key)" class="paper-group-body">
              <div
                v-for="paper in group.papers"
                :key="paper.key"
                class="paper-row"
              >
                <span class="paper-date">{{
                  paper.addDate || "未填写日期"
                }}</span>
                <div class="paper-thumbs">
                  <img
                    v-for="(url, idx) in paper.urls"
                    :key="idx"
                    :src="url"
                    alt="试卷缩略图"
                    class="paper-thumb"
                    @click="openImageViewer(url)"
                  />
                </div>
                <div class="paper-tags-line">
                  试卷标签：{{ paper.paperTags || "无" }} &nbsp;&nbsp;错题数：{{
                    paper.wrongCount
                  }}个
                  <template v-if="paper.wrongIds && paper.wrongIds.length">
                    &nbsp;&nbsp;题号：
                    <a
                      v-for="qid in paper.wrongIds"
                      :key="qid"
                      class="link-tag"
                      style="
                        color: #409eff;
                        cursor: pointer;
                        text-decoration: underline dashed;
                        margin-right: 0.6em;
                      "
                      @click.stop="openLink(qid)"
                      >{{ qid }}</a
                    >
                  </template>
                </div>
                <div class="paper-row-audio">
                  <audio-clips
                    :target="paper.record"
                    field="originalAudios"
                    label="试卷"
                  />
                </div>
                <div class="paper-row-actions">
                  <button
                    type="button"
                    class="paper-row-edit-btn"
                    title="编辑此试卷及其题目"
                    @click.stop="editPaper(paper, group)"
                  >
                    编辑
                  </button>
                  <button
                    type="button"
                    class="paper-row-delete-btn"
                    title="删除此试卷及其题目"
                    @click.stop="deletePaper(paper)"
                  >
                    删除
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
        <p v-else class="paper-list-empty">
          {{ groupedPapers.length ? "没有符合条件的试卷" : "暂无试卷" }}
        </p>
      </div>

      <div v-if="currentView === 'cheatSheet'" class="cheat-sheet-view">
        <div
          style="
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
          "
        >
          <h3 style="margin: 0">CheatSheet</h3>
          <div style="display: flex; align-items: center; gap: 10px">
            <button
              @click="editCheatSheet(form?.user, form?.subject)"
              class="print-cards-btn"
            >
              <i class="material-icons">add_circle</i>
              添加
            </button>
            <button @click="openPrintCheatSheetModal" class="print-cards-btn">
              <i class="material-icons">print</i>
              打印
            </button>
            <!-- 新增：全部展开/收起按钮 -->
            <span
              v-if="!isAllCheatSheetExpanded && groupedCheatSheets.length"
              @click="toggleCheatSheetExpandAll"
              style="
                background: white;
                cursor: pointer;
                padding: 4px 8px;
                border-radius: 4px;
              "
            >
              ▶
            </span>
            <span
              v-if="isAllCheatSheetExpanded && groupedCheatSheets.length"
              @click="toggleCheatSheetExpandAll"
              style="
                background: white;
                cursor: pointer;
                padding: 4px 8px;
                border-radius: 4px;
              "
            >
              ▼
            </span>
          </div>
        </div>

        <div class="cheat-sheet-list" v-if="groupedCheatSheets.length">
          <div
            v-for="(group, index) in groupedCheatSheets"
            :key="group.key"
            class="cheat-sheet-group"
          >
            <!-- 分组标题 -->
            <div
              class="group-header cheat-sheet-header"
              @click="toggleCheatSheetGroup(group.key)"
            >
              <div class="header-content">
                <h4>{{ group.user }} - {{ group.subject }}</h4>
              </div>
              <span
                class="collapse-icon"
                :class="{ collapsed: isCheatSheetGroupCollapsed(group.key) }"
              >
                ▼
              </span>
            </div>

            <!-- 分组内容 -->
            <div
              v-show="!isCheatSheetGroupCollapsed(group.key)"
              class="group-content"
            >
              <div
                v-for="(item, itemIndex) in group.items"
                :key="item.id || itemIndex"
                class="cheat-sheet-item"
              >
                <div class="cheat-sheet-content">
                  <div style="display: flex; justify-content: space-between">
                    <strong>内容：</strong>
                    <div v-if="!isMobile" class="error-actions">
                      <button
                        @click="editCheatSheetItem(item)"
                        class="read-btn"
                        title="编辑"
                      >
                        编辑
                      </button>
                      <button
                        @click="deleteCheatSheetItem(item, index, itemIndex)"
                        class="read-btn"
                        title="删除"
                      >
                        删除
                      </button>
                    </div>
                  </div>
                  <div
                    class="cheat-sheet-text"
                    v-html="ex(item.cheatSheet) || '暂无内容'"
                    @click="handleLinkClick"
                  ></div>
                </div>

                <div v-if="isMobile" class="error-actions">
                  <button
                    @click="editCheatSheetItem(item)"
                    class="read-btn"
                    title="编辑"
                  >
                    编辑
                  </button>
                  <button
                    @click="deleteCheatSheetItem(item, index, itemIndex)"
                    class="read-btn"
                    title="删除"
                  >
                    删除
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div v-else class="empty-tip">
          暂无CheatSheet数据！可在此记录各科思维导图、速记要点、公式等。
        </div>
      </div>

      <!-- CheatSheet编辑弹窗 -->
      <div
        v-if="showCheatSheetModal"
        style="position: fixed; z-index: 2600; bottom: 0.2em; width: 100%"
      >
        <div
          class="modal-content"
          style="
            background-color: #ccc;
            padding: 5px;
            display: flex;
            flex-direction: column;
          "
        >
          <div class="form-group" style="margin-bottom: 0">
            <div
              style="
                display: flex;
                justify-content: space-between;
                align-items: center;
              "
            >
              <span
                >{{ cheatSheetForm.user }} - {{ cheatSheetForm.subject }}</span
              >
              <span class="modal-actions">
                <button @click="closeCheatSheetModal" class="cancel-btn">
                  取消
                </button>
                <button @click="saveCheatSheet" class="save-btn">保存</button>
              </span>
            </div>

            <div style="border: 1px solid #ccc">
              <!-- 工具栏 -->
              <Toolbar
                style="border-bottom: 1px solid #ccc"
                :editor="editorCheatSheet"
                mode="simple"
                :defaultConfig="toolbarConfig"
              />
              <!-- 编辑器 -->
              <Editor
                style="height: 400px"
                :editor="editorCheatSheet"
                mode="simple"
                v-model.lazy="cheatSheetForm.cheatSheet"
                :defaultConfig="editorConfigCheatSheet"
                @onCreated="onCreatedCheatSheet"
              />
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 设置弹窗（新增读取/保存错题本功能） -->
    <div class="settingBoxContainer" v-if="showSettingModal" style="top: 4.2em">
      <div class="settingBox" @touchmove.stop.passive>
        <div style="display: flex; justify-content: space-between">
          <span style="font-weight: 600; padding-top: 1em">系统设置</span>
          <span class="close-btn" @click="showSettingModal = false">×</span>
        </div>
        <!-- 错题本导入导出功能 -->
        <div class="data-manage-section">
          <h5>
            <label
              class="setting-checkbox-row"
              :class="{ 'is-disabled': isMobile }"
            >
              <input
                v-model="autoSync"
                type="checkbox"
                class="completion-checkbox"
                :disabled="isMobile"
              />
              在非离线APP模式下开启服务器自动同步功能
            </label>
          </h5>
          <div style="color: white; text-align: justify">
            为了方便备份错题本，所有文字和图片数据都保存在同一个.json文件中。因此，该文件可能较大。开启此项后，任何对错题本的修改都会自动上传到服务器，可能会消耗大量流量。在移动端将自动禁止开启此项。(此设置仅对当前浏览器有效)
          </div>
          <div v-if="isMobile" style="color: #ffe9a8; text-align: justify">
            mistakebook.json错题本文件建议不要超过500MB(约容纳3000道题和2000张卷子，足够一学期使用)，否则可能引起手机浏览器卡顿（受设备内存影响，老旧手机建议控制在更小体积）；
            <br />移动端已禁用自动同步，请在修改后点击工具栏的云上传按钮手动上传到服务器，否则清除缓存或更换设备后这些修改会丢失。
          </div>
          <br />
          <br />
          <h5>
            <input
              v-model="showTool"
              type="checkbox"
              class="completion-checkbox"
            />
            显示"中文转拼音工具"
          </h5>
          <h5>
            <input
              v-model="showAllAnswer"
              type="checkbox"
              class="completion-checkbox"
            />
            在“错题列表”中自动展开全部答案区域。
          </h5>
          <div class="setting-divider"></div>
          <h5>题卡测验分组设置</h5>
          <div class="setting-item">
            <div style="color: white">
              每组题卡数量：
              <input
                class="input input--repeater"
                type="number"
                min="1"
                style="width: 5em; padding: 0.2em"
                v-model.number.lazy="groupNumber"
              />
            </div>
            <p class="setting-tip">
              设置题卡测验时每组的题目数量，默认为10题。一组测验结束后将复习本组错题(但不改变题目掌握程度)，直到没有错题时，将提示进入下一组测验。
            </p>
          </div>
          <div class="setting-divider"></div>
          <h5>图片压缩设置</h5>
          <div class="setting-item">
            <div style="color: white; margin-bottom: 0.6em">
              图片最大边长(px)：
              <input
                class="input input--repeater"
                type="number"
                min="100"
                max="5000"
                step="50"
                style="width: 6em; padding: 0.2em"
                v-model.number.lazy="imageMaxSide"
                @change="normalizeImageCompressionSettings"
              />
            </div>
            <div style="color: white">
              WebP 图片质量(0.1～1)：
              <input
                class="input input--repeater"
                type="number"
                min="0.1"
                max="1"
                step="0.1"
                style="width: 5em; padding: 0.2em"
                v-model.number.lazy="imageWebpQuality"
                @change="normalizeImageCompressionSettings"
              />
            </div>
            <div style="color: white; margin-top: 0.6em">
              <input
                v-model="imageAutoBrighten"
                type="checkbox"
                class="completion-checkbox"
              />
              自动增亮偏暗的拍照图片（推荐）
            </div>
            <p class="setting-tip">
              上传的图片将被转换为WebP格式存储。默认最大边长 1800px、WebP质量
              0.8。开启自动增亮后，纸面发灰、发黄的暗图会在转换时自动做白平衡和白点校正；仅对非
              WebP 原图生效，已足够亮的图片不会被改动。
            </p>
          </div>
          <div class="setting-divider"></div>
          <h5>错题本备份和还原</h5>
          <!-- 保存错题本 -->
          <div class="setting-item">
            <label>备份服务器错题本到本地：</label>
            <button @click="downloadServerBackup" class="data-btn save-btn">
              导出错题本(JSON)
            </button>
            <p class="setting-tip">
              直接下载服务器上的错题本文件mistakebook.json到本地（不导入）
            </p>
          </div>

          <!-- 读取错题本 -->
          <div class="setting-item">
            <label>从本地读取错题本备份：</label>
            <div class="upload-wrap" style="text-align: center">
              <input
                type="file"
                accept=".json"
                @change="readErrorBook"
                id="errorBookUpload"
                class="upload-input"
              />
              <label for="errorBookUpload" class="upload-btn"
                >选择JSON文件</label
              >
            </div>
            <p class="setting-tip">
              上传本地错题本JSON文件，导入后将覆盖当前数据
            </p>
          </div>
          <div class="setting-divider"></div>
          <div class="setting-item">
            <h5 style="margin: 0">清空题卡测试记录</h5>
            <button @click="clearRecords" class="data-btn save-btn">
              确定
            </button>
            <br />
            <h5 style="margin: 0">清空错题本数据</h5>
            <button
              @click="confirmClearData"
              class="data-btn clear-btn"
              style="background-color: #e74c3c"
            >
              清空当前错题本所有数据
            </button>
            <p class="setting-tip">
              警告：此操作将永久删除所有数据，不可恢复！请在清空前做好备份。并且，若已开启服务器自动同步功能，将会同步清空服务器上的错题本内容！
            </p>
          </div>
        </div>
        <div class="setting-divider"></div>
        <div class="setting-item" style="color: white; text-align: justify">
          <div>
            <span style="color: springgreen; font-weight: bold">使用说明：</span
            >本错题本支持记录完整试卷，支持添加需反复记忆的题卡，支持添加答案和解析，并支持按自定义规律进行错题复习和题卡测试。同时还可对科目（CheatSheet）和考点进行知识总结，并可添加需定期完成的日积月累任务，还能存储各类综合汇总资料。可按需使用。
          </div>
          <div>
            <span style="color: springgreen; font-weight: bold">学习方法：</span
            >认真听课，认真做题！做题的目的在于通过错题找到不足之处。所以，学习的重点应在于分析错题，分析得越透彻越好，找到避免下次同类题再错的解决方法，并把相关知识点进行归纳总结，形成知识体系，并牢记。每日一定要彻底弄懂当日的错题！最不可取的方法是不停地刷题却很少分析和复习错题。
          </div>
          <div>
            <span style="color: springgreen; font-weight: bold"
              >错题本最简整理过程：</span
            >每日把当天的所有错题在相应的卷子侧边（或卷子背面）写上分析，越透彻越好。然后在手机微信中拍照并上传卷子。在电脑版微信中打开卷子图片，用windows自带截图工具(Prt
            Scr键)截取每道错题图片(包括卷子侧边的分析)，分别粘贴到'添加题目'的完整试卷中，并填写相应分类信息，对字词等需反复记忆的知识可进行汇总添加。也可将错题图片粘贴入豆包等，生成原题或同类题，再粘贴入'题卡题目'中，并酌情填写'答案'、'解析'、'考点总结'等其他项。最后，每天花10分钟对以前的错题进行复习和测试。
          </div>
          <div>
            <span style="color: springgreen; font-weight: bold"
              >PDJ错题本优势：</span
            >避免整理纸质错题本时剪卷子错题或抄题等的繁琐操作；可方便地对错题进行归类；可进行复习和题卡测试，能记录复习/测试次数和每次的结果，并可随时对各项目进行编辑；可通过关键词等筛选错题...
          </div>
          <div>
            <span style="color: springgreen; font-weight: bold"
              >PDJ错题本劣势：</span
            >电子错题本需在电脑、平板、手机上使用，难以随手翻阅。而很多需要记忆的知识(如字词句等)需要反复复习(理解、对比、归纳、助记法等可以有效减少复习次数并形成长久记忆)。PDJ错题本虽然提供了打印功能，但版面松散。所以可以准备一个小的纸质错题本，每日把需要反复记忆的知识(如字词等)写在此错题本上，并在每天上下学路上复习一遍，效果最佳。可以定期把小错题本拍照上传到PDJ错题本收藏，并使用批量添加错题的功能形成题目。对于阅读理解，应用题等只需理解，不便抄到小错题本上的题目可直接整理到PDJ错题本。
          </div>
          <div>
            <span style="color: springgreen; font-weight: bold">考前复习：</span
            >提前知道考试内容和考点对于考试非常有帮助。对于期中期末考试，可着重分析考前的期中期末复习卷，这常常是考试的内容和范围。对于中高考，一定要反复练习和透彻分析历年真题(同一套真题可以反复做，越多越好)，并根据每道题的常见考点(是固定的)、解题思路、出题人惯用伎俩等进行有目的的准备。可在平时观看'一数数学','学过石油的语文老师'等网课，以开拓思维方式和解题方法。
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
    <div v-if="showPinYinTool" class="pinyin-converter">
      <div class="converter-header">
        <h2>中文转拼音工具</h2>
      </div>

      <!-- 输入区域 -->
      <div class="input-section">
        <textarea
          v-model="inputText"
          placeholder="请输入需要转换的中文文本..."
          class="input-textarea"
          rows="3"
        ></textarea>
      </div>

      <!-- 结果区域 -->
      <div class="result-section" v-if="resultText">
        <h3>转换结果：</h3>
        <div class="result-text">{{ resultText }}</div>
      </div>

      <!-- 操作按钮 -->
      <div class="btn-section">
        <button @click="convertToPinyin" class="convert-btn">转换拼音</button>
        <button @click="copyResult" class="copy-btn" :disabled="!resultText">
          复制结果
        </button>
        <button @click="clearAll" class="clear-btn">清空</button>
        <button @click="showPinYinTool = false" class="clear-btn">退出</button>
      </div>

      <!-- 复制成功提示 -->
      <div class="copy-toast" v-if="showToast">复制成功！</div>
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

    <div class="modal" v-if="showPaperAutoAddHelp" style="z-index: 2500">
      <div class="modal-content">
        <h3>整理错题本最简步骤：</h3>
        <div style="margin: 15px 0; line-height: 1.8">
          <p>
            1.
            先在每张纸质试卷上用红色或蓝色彩笔圈出错题，使其一目了然。然后在错题边上写下分析，正确答案等。再用手机对所有试卷进行拍照。
          </p>
          <p>
            2.
            在手机浏览器中点击'选择并上传试卷'以批量上传试卷，然后点击'存为草稿'。
          </p>
          <p>
            3.
            可改用电脑浏览器继续编辑，更加清晰、方便。先点击每张试卷缩略图左上角的编辑，截取出规整的试卷，记住试卷科目，种类，并填入用户、科目、试卷标签。
          </p>
          <p>
            4.
            点击'批量添加新题'按钮，可通过切换试卷和点击'截取为错题'来依次截取各张卷子上的所有错题(作为错题答案)。在截取所有错题后，点击下一步，逐一擦除每道错题的答案部分(作为题卡题目)。在完成后将会自动生成所有错题的题卡题目和答案。当然，也可分批处理，每次只截取一张试卷上的错题，以免任务过重(中途无法存为草稿)。
          </p>
          <p>
            5.
            点击'全部保存'按钮，将这些题目和试卷添加入错题本。也可在中途点击'存为草稿'以方便之后继续编辑。
          </p>
          <p>这种方法免费、高效、准确。</p>
        </div>
        <div style="text-align: right">
          <button @click="showPaperAutoAddHelp = false" class="save-btn">
            关闭
          </button>
        </div>
      </div>
    </div>

    <div
      v-if="showCSModal"
      style="position: fixed; z-index: 2600; bottom: 0.2em; width: 100%"
    >
      <div
        class="modal-content"
        style="
          background-color: #ccc;
          padding: 5px;
          display: flex;
          flex-direction: column;
        "
      >
        <div style="display: flex; justify-content: space-between">
          <span> CheatSheet {{ form.user }} {{ form.subject }} </span>
          <span>
            <button
              @click="showCSModal = false"
              class="cancel-btn"
              style="margin-right: 10px"
            >
              取消
            </button>
            <button @click="updateCList" class="save-btn">保存</button>
          </span>
        </div>
        <div
          style="
            flex: 1;
            display: flex;
            flex-direction: column;
            border: 1px solid #ccc;
          "
        >
          <div style="display: flex; gap: 10px; align-items: center">
            <input
              v-model="form.user"
              type="text"
              style="flex: 1"
              placeholder="请输入用户"
              required
            />
            <input
              v-model="form.subject"
              type="text"
              style="flex: 1"
              placeholder="请输入科目"
              required
            />
          </div>

          <!-- 工具栏 -->
          <Toolbar
            style="border-bottom: 1px solid #ccc"
            :editor="editor2"
            mode="simple"
            :defaultConfig="toolbarConfig"
          />
          <!-- 编辑器 -->
          <Editor
            style="height: 300px"
            :editor="editor2"
            mode="simple"
            v-model.lazy="form.cheatSheet"
            :defaultConfig="editorConfig2"
            @onCreated="onCreated2"
          />
        </div>
      </div>
    </div>
    <!-- 错题本体积过大提醒 -->
    <div
      class="modal"
      v-if="showLargeErrorBookWarningModal"
      @click.self="showLargeErrorBookWarningModal = false"
    >
      <div
        class="modal-content large-errorbook-warning-modal"
        role="alertdialog"
        aria-modal="true"
        aria-labelledby="largeErrorBookWarningTitle"
      >
        <h3 id="largeErrorBookWarningTitle">错题本体积过大</h3>
        <p>
          当前错题本体积过大，可能造成手机端浏览器无法读写这个错题本。请尽快备份，并新建空错题本。
        </p>
        <label class="large-errorbook-warning-option">
          <input
            type="checkbox"
            v-model="dontShowLargeErrorBookWarning"
            @change="saveLargeErrorBookWarningPreference"
          />
          以后不再显示
        </label>
        <div class="large-errorbook-warning-actions">
          <button
            class="save-btn"
            @click="showLargeErrorBookWarningModal = false"
          >
            知道了
          </button>
        </div>
      </div>
    </div>

    <!-- 错题列表打印项目选择模态框 -->
    <div class="modal" v-if="showPrintOptionsModal">
      <div class="modal-content" style="max-width: 420px">
        <div
          style="
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
          "
        >
          <h3 style="margin: 0">选择每道题要打印的项目</h3>
          <span class="close-btn" @click="showPrintOptionsModal = false"
            >×</span
          >
        </div>

        <div class="print-option-list">
          <label class="print-option-item">
            <input type="checkbox" v-model="printOptions.originalText" />
            完整试卷
          </label>
          <label class="print-option-item">
            <input type="checkbox" v-model="printOptions.question" />
            题卡题目
          </label>
          <label class="print-option-item">
            <input type="checkbox" v-model="printOptions.answer" />
            答案
          </label>
          <label class="print-option-item">
            <input type="checkbox" v-model="printOptions.correctIdea" />
            解析
          </label>
        </div>

        <div
          style="
            display: flex;
            justify-content: flex-end;
            gap: 10px;
            margin-top: 20px;
          "
        >
          <button class="print-btn" @click="showPrintOptionsModal = false">
            取消
          </button>
          <button class="generate-btn" @click="confirmPrintOptions">
            确定打印
          </button>
        </div>
      </div>
    </div>

    <!-- CheatSheet打印模态框 -->
    <div class="modal" v-if="showPrintCheatSheetModal">
      <div class="modal-content" style="max-width: 800px; max-height: 80vh">
        <div
          style="
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
          "
        >
          <h3 style="margin: 0">选择要打印的CheatSheet</h3>
          <span class="close-btn" @click="closePrintCheatSheetModal">×</span>
        </div>

        <div
          style="
            margin-bottom: 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
          "
        >
          <div>
            <span>已选择 {{ selectedCheatSheetIds.length }} 项</span>
          </div>
          <div style="display: flex; gap: 10px">
            <button @click="toggleSelectAllCheatSheets" class="print-btn">
              {{
                selectedCheatSheetIds.length === printCheatSheetData.length
                  ? "取消全选"
                  : "全选"
              }}
            </button>
            <button
              @click="printSelectedCheatSheets"
              class="generate-btn"
              :disabled="selectedCheatSheetIds.length === 0"
            >
              打印选中项
            </button>
          </div>
        </div>

        <div
          style="
            max-height: 400px;
            overflow-y: auto;
            border: 1px solid #ddd;
            border-radius: 4px;
            padding: 10px;
          "
        >
          <div v-if="printCheatSheetData.length === 0" class="empty-tip">
            暂无CheatSheet数据
          </div>

          <div v-else>
            <!-- 在模板中找到打印CheatSheet模态框的部分，修改复选框的代码 -->
            <div
              v-for="item in printCheatSheetData"
              :key="item.uniqueId"
              class="print-cheatsheet-item"
              :class="{
                selected: selectedCheatSheetIds.includes(item.uniqueId),
              }"
              @click="handleCheatSheetItemClick(item.uniqueId, $event)"
            >
              <label class="cheatsheet-checkbox" @click.stop>
                <input
                  type="checkbox"
                  :checked="selectedCheatSheetIds.includes(item.uniqueId)"
                  @click="handleCheckboxClick(item.uniqueId, $event)"
                />
                <span class="checkmark"></span>
              </label>

              <div class="cheatsheet-preview">
                <div class="cheatsheet-group-info">{{ item.groupInfo }}</div>
                <div
                  class="cheatsheet-text-preview"
                  v-html="ex(item.cheatSheet) || '暂无内容'"
                  @click="handleLinkClick"
                ></div>
              </div>
            </div>
          </div>

          <div
            style="
              text-align: right;
              margin-top: 20px;
              padding-top: 15px;
              border-top: 1px solid #eee;
            "
          >
            <button @click="closePrintCheatSheetModal" class="cancel-btn">
              取消
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { mapState } from "vuex";
import { files as api } from "@/api";
import HeaderBar from "@/components/header/HeaderBar.vue";
import * as auth from "@/utils/auth";
import "cropperjs/dist/cropper.css";
import Cropper from "cropperjs";
import localforage from "localforage";
import VueEasyLightbox from "vue-easy-lightbox";
import { Editor, Toolbar } from "@wangeditor/editor-for-vue";
import {
  Boot,
  DomEditor,
  SlateTransforms,
  createEditor,
} from "@wangeditor/editor";
import { pinyin } from "pinyin-pro";
import AudioClips from "./AudioClips.vue";
import Mindmap from "./Mindmap.vue";

// 体积提醒阈值：前端已做流式下载/分块上传优化，手机端可承载更大文件，
// 从 230MB 上调到 500MB（估算值；实际仍受设备内存限制，超限会有性能风险）。
const LARGE_ERROR_BOOK_BYTES = 500 * 1024 * 1024;

// 在用户手势里先让 audio 播一段 10ms 静音，iOS Safari 之后才允许脚本自动播放后续录音
const SILENT_AUDIO_DATA =
  "data:audio/wav;base64," +
  "UklGRsQAAABXQVZFZm10IBAAAAABAAEAQB8AAIA+AAACABAAZGF0YaAAAAAAAAAAAAAAAAAAAAAAA" +
  "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA" +
  "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA" +
  "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA";

// iOS Safari 解码超长 data URI 音频不稳定，转成 blob URL 再播放
function audioDataToObjectUrl(data) {
  const match = /^data:([^;,]*)[^,]*,([\s\S]*)$/.exec(String(data || ""));
  if (!match || typeof URL?.createObjectURL !== "function") return "";
  const mime = match[1] || "audio/webm";
  const body = match[2];
  try {
    if (String(data).includes(";base64,")) {
      const binary = atob(body);
      const bytes = new Uint8Array(binary.length);
      for (let i = 0; i < binary.length; i += 1) {
        bytes[i] = binary.charCodeAt(i);
      }
      return URL.createObjectURL(new Blob([bytes], { type: mime }));
    }
    return URL.createObjectURL(
      new Blob([decodeURIComponent(body)], { type: mime })
    );
  } catch (error) {
    return "";
  }
}

// 图片悬浮工具条（30%/50%/100% 所在的那条）：在默认菜单最前插入自定义“编辑”按钮，
// 由它打开裁剪弹层并替换图片。必须在任何编辑器创建前设置（模块加载时执行）。
const imageHoverbarKeys = {
  menuKeys: [
    "myImageEdit",
    "imageWidth30",
    "imageWidth50",
    "imageWidth100",
    "editImage",
    "viewImageLink",
    "deleteImage",
  ],
};
const baseHoverbarKeys = {
  link: { menuKeys: ["editLink", "unLink", "viewLink"] },
  image: imageHoverbarKeys,
  pre: { menuKeys: ["enter", "codeBlock", "codeSelectLang"] },
  table: {
    menuKeys: [
      "enter",
      "tableHeader",
      "tableFullWidth",
      "insertTableRow",
      "deleteTableRow",
      "insertTableCol",
      "deleteTableCol",
      "deleteTable",
    ],
  },
  divider: { menuKeys: ["enter"] },
  video: { menuKeys: ["enter", "editVideoSize"] },
};
Boot.setEditorConfig({
  hoverbarKeys: {
    ...baseHoverbarKeys,
    text: {
      menuKeys: [
        "headerSelect",
        "insertLink",
        "bulletedList",
        "|",
        "bold",
        "through",
        "color",
        "bgColor",
        "clearStyle",
      ],
    },
  },
});
Boot.setSimpleEditorConfig({ hoverbarKeys: baseHoverbarKeys });

export default {
  name: "mistakebook",
  components: {
    HeaderBar,
    VueEasyLightbox,
    Editor,
    Toolbar,
    AudioClips,
    Mindmap,
  },
  directives: {
    // 为“从试卷批量添加题目”的题卡内容动态挂载/销毁 wangeditor
    paperEditor: {
      inserted(el, binding, vnode) {
        vnode.context.createPaperEditor(el, binding.value);
      },
      componentUpdated(el, binding) {
        if (!el.__paperEditor) return;
        const { question, field } = binding.value;
        const html = question[field] || "";
        if (html !== el.__paperHtml) {
          el.__paperHtml = html;
          el.__paperEditor.setHtml(html);
        }
      },
      unbind(el) {
        if (el.__paperEditor) {
          el.__paperEditor.destroy();
          el.__paperEditor = null;
        }
      },
    },
  },
  data() {
    return {
      // 思维导图数据（由 Mindmap 子组件编辑，随错题本备份一起保存）
      dtMindMaps: [],
      // 与 Mindmap 子组件的“显示所有填空答案”开关保持联动
      dtShowAllBlanks: false,
      // Mindmap 子组件当前页：编辑页时隐藏错题本顶栏
      mindmapPage: "home",
      showItem: null,
      batchQuestion: "",
      batchAnswer: "",
      batchAdd: false,
      isAnswerOpen: [],
      paperTextOpen: {},
      paperListOpen: {},
      cardQuestionOpen: {},
      analysisOpen: {},
      urla: "",
      oldV: "",
      new: "",
      editHaveNow: 0,
      showQ: [],
      onOffline: Number(window.localStorage.getItem("isOffline")) == 1,
      editAnswer: 0,
      msg: "",
      addToday: new Date().toLocaleDateString("sv-SE"),
      showPrintCheatSheetModal: false,
      showPrintOptionsModal: false,
      printOptions: {
        originalText: true,
        question: true,
        answer: true,
        correctIdea: true,
      },
      selectedCheatSheetIds: [],
      printCheatSheetData: [],
      cheatSheetExpanded: {},
      isAllCheatSheetExpanded: true,
      showCheatSheetModal: false,
      editingCheatSheetIndex: -1,
      editingCheatSheetItemIndex: -1,
      cheatSheetForm: {
        user: "",
        subject: "",
        cheatSheet: "",
      },
      editorCheatSheet: null,
      processing: false,
      isSaving: false,
      // 是否正在从缓存加载数据（加载期间忽略自动保存，避免整份数据被重复序列化写回）
      isLoadingForage: false,
      showLargeErrorBookWarningModal: false,
      dontShowLargeErrorBookWarning:
        window.localStorage.getItem("dontShowLargeErrorBookWarning") === "true",
      subjectSummaryExpanded: {},
      isAllSubjectSummaryExpanded: true,
      showQuestionEditor: false,
      showQuestionEditorHelp: false,
      editingQuestionContent: "",
      editingOriginalTextId: null,
      currentEditingTestIndex: -1,
      editorQuestion: null,
      excludedKeyWord: "",
      correctDays: 5,
      testTimes: 3,
      testInterval: "0 7 14 30 50 80 120 180",
      isWaitingForClick: false,
      continueClickListener: null,
      autoPauseAfterReading: false,
      currentUtterance: null,
      speechState: {
        isPaused: false,
        isSpeaking: false,
      },
      isReadingCard: false,
      currentReadingCardIndex: 0,
      currentReadingCardText: "",
      isAllCardGroupsExpanded: false,
      expandedCardGroups: new Set(),
      expandedCardIds: new Set(),
      inputText: "",
      resultText: "",
      options: {
        withTone: true,
      },
      showToast: false,
      showPinYinTool: false,
      filteredTestMistaker: [],
      showTestFilterPanel: false,
      testFilterForm: {
        keyword: "",
        user: "",
        subject: "",
        paperTags: "",
        lastWrong: false,
        excludeTodayTested: true,
        excludeFiveCorrect: false,
        lessThan1: false,
        allowInterval: true,
        fav: false,
        specialIL: false,
        importantLevel: 0,
      },
      // 试卷列表筛选：用户、科目、试卷标签（标签多值空格分隔）
      isPaperFilterOpen: false,
      paperFilterForm: {
        user: "",
        subject: "",
        paperTags: "",
      },
      currentTestIndex: 0,
      showAnswer: false,
      testResult: null,
      isTesting: false,
      testRound: 1,
      groupNumber: 10,
      imageMaxSide: 1800,
      imageWebpQuality: 0.8,
      imageAutoBrighten: true,
      testLength: 0,
      isReview: false,
      testAllList: [],
      wrongNum: 0,
      roundDone: false,
      listViewMode: "flat",
      // 平铺列表分页：一次只渲染一页，避免上千题时 DOM 节点和图片过多导致卡死/崩溃
      listPage: 1,
      selectedTreePath: "",
      expandedTreeNodes: new Set(),
      imageListeners: [],
      serverModifiedTime: 0,
      lastModifiedTime: 0,
      fromPage: "",
      selectedSimilarIds: [],
      showPaperPreview: false,
      selectedSimilarItems: [],
      reverseList: true,
      cons: true,
      onOff: false,
      timeOutId1: null,
      // 桌面端默认开启自动同步（用户曾手动关闭的保留其选择）；手机端始终关闭
      autoSync:
        window.innerWidth < 736
          ? false
          : window.localStorage.getItem("autoSync") == null ||
            window.localStorage.getItem("autoSync") == "true",
      showTool: window.localStorage.getItem("showTool") == "true" || false,
      showAllAnswer:
        window.localStorage.getItem("showAllAnswer") == "true" || false,
      isReadingQuestionTypeSummary: false,
      currentReadingQuestionTypeIndex: -1,
      tItem: null,
      isQuestionTypeSummaryFilterOpen: false,
      questionTypeSummaryFilterForm: {
        keyword: "",
        importantLevelStart: 0,
        importantLevelEnd: 8,
      },
      questionTypeSummaryCollapsed: {},
      isQuestionTypeSummaryAllExpanded: true,
      isEditingSubjectSummary: false,
      showTaskModal: false,
      isEditingTask: false,
      editingTaskIndex: -1,
      taskForm: {
        subject: "",
        subClass: "",
        improveMethod: "",
      },
      taskFormErrors: {
        subject: "",
        subClass: "",
      },
      sections: {
        mistakeItem: false,
        questionCard: false,
        questionTypeSum: false,
        improveMethod: false,
        similar: false,
        trap: false,
        cheatsheet: false,
        answerAnalysis: false,
        analysis: false,
        marks: false,
      },
      subjectClicked: "",
      lightboxImgsFinal: null,
      editor: null,
      editor1: null,
      editor2: null,
      editor3: null,
      editor4: null,
      editor5: null,
      editor7: null,
      toolbarConfig: {
        excludeKeys: ["uploadVideo", "fullScreen", "insertVideo"],
        insertKeys: {
          index: 0,
          keys: ["myBlank", "myQ", "myMenu", "divider", "fontSize"],
        },
      },
      editorConfig1: {
        placeholder: "请输入此科目的学习要点、重点难点、学习方法等...",
        customPaste: this.handleEditorImagePaste,
        MENU_CONF: {
          uploadImage: {
            fieldName: "your-fileName",
            customUpload: this.handleEditorImageUpload,
            base64LimitSize: 100 * 1024 * 1024, // 100M 以下插入 base64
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
      editorConfig2: {
        placeholder:
          "用于填写考前需快速回顾的易错点等...（此输入框支持直接粘贴图片）",
        autoFocus: true,
        customPaste: this.handleEditorImagePaste,
        MENU_CONF: {
          uploadImage: {
            fieldName: "your-fileName",
            customUpload: this.handleEditorImageUpload,
            base64LimitSize: 100 * 1024 * 1024, // 100M 以下插入 base64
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
      editorConfig3: {
        placeholder:
          "请输入错题解析（写明做题时为什么错？以后怎样避免？出题人想考什么？希望考生犯什么错？并总结：正确思路(思考路线入手点：从已知条件向后推、从所求向前推）；解题方法（如求极值有几种方法、求三角形面积有几种方法等，本题用的是哪种方法，如何才能想到用这种方法）；一题多解等等......最后用彩色加粗标明本题'注意点'，并给别人复述正确思路。错题分析越透彻，学习越轻松！",
        customPaste: this.handleEditorImagePaste,
        MENU_CONF: {
          uploadImage: {
            fieldName: "your-fileName",
            customUpload: this.handleEditorImageUpload,
            base64LimitSize: 100 * 1024 * 1024, // 100M 以下插入 base64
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
      editorConfig4: {
        placeholder: "请粘贴试卷图片，或输入文字题目...",
        // autoFocus: false,
        customPaste: this.handleEditorImagePaste,
        MENU_CONF: {
          uploadImage: {
            fieldName: "your-fileName",
            customUpload: (file, insertFn) =>
              this.handleEditorImageUpload(file, insertFn),
            base64LimitSize: 1000 * 1024 * 1024, // 100M 以下插入 base64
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
      editorConfig5: {
        placeholder: "同类新题，可用于生成新试卷：文字描述（可选）",
        // autoFocus: false,
        customPaste: this.handleEditorImagePaste,
        MENU_CONF: {
          uploadImage: {
            fieldName: "your-fileName",
            customUpload: this.handleEditorImageUpload,
            base64LimitSize: 100 * 1024 * 1024, // 100M 以下插入 base64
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
      editorConfig6: {
        placeholder: "请填写答案。",
        // autoFocus: false,
        customPaste: this.handleEditorImagePaste,
        MENU_CONF: {
          uploadImage: {
            fieldName: "your-fileName",
            customUpload: this.handleEditorImageUpload,
            base64LimitSize: 100 * 1024 * 1024, // 100M 以下插入 base64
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

      editorConfig7: {
        placeholder: "解析：可用于记录每次复习和测验中所犯错误。",
        // autoFocus: false,
        customPaste: this.handleEditorImagePaste,
        MENU_CONF: {
          uploadImage: {
            fieldName: "your-fileName",
            customUpload: this.handleEditorImageUpload,
            base64LimitSize: 100 * 1024 * 1024, // 100M 以下插入 base64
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

      editorConfig: {
        placeholder: "请输入...",
        customPaste: this.handleEditorImagePaste,
        MENU_CONF: {
          uploadImage: {
            fieldName: "your-fileName",
            customUpload: this.handleEditorImageUpload,
            base64LimitSize: 100 * 1024 * 1024, // 100M 以下插入 base64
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

      editorConfigQuestion: {
        placeholder: "请输入...",
        customPaste: this.handleEditorImagePaste,
        MENU_CONF: {
          uploadImage: {
            fieldName: "your-fileName",
            customUpload: this.handleEditorImageUpload,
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

      editorConfigCheatSheet: {
        placeholder: "请输入速记要点、公式、关键知识点等...",
        customPaste: this.handleEditorImagePaste,
        MENU_CONF: {
          uploadImage: {
            fieldName: "your-fileName",
            customUpload: this.handleEditorImageUpload,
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

      collapsedStates: {
        subject: {},
        subClass: {},
      },
      isAllExpanded: false,
      finalSubjectSummary: [],
      finalQuestionTypeSummary: [],
      showCSModal: false,
      finalCheatSheet: [],
      isEditingCheatSheet: false,
      showSubjectSummaryModal: false,
      showQuestionTypeSummaryModal: false,
      questionTypeImgUrls: [],
      paperAddSaving: false,
      paperDraftSaving: false,
      paperImageUploading: false,
      paperUploadProgress: { current: 0, total: 0 },
      paperQuestionSeq: 0,
      paperSeq: 0,
      paperCropQuestionUid: null,
      paperCropField: "",
      paperAutoAdd: true,
      showPaperAutoAddHelp: false,
      paperAutoFlow: false,
      paperAutoBaseQuestionNo: 1,
      paperAutoCropIndex: 0,
      paperAutoCrops: [],
      // 正在预览的已有错题下标；null 表示未打开预览
      previewPaperAutoCropIndex: null,
      // 左侧已有错题悬浮条是否收起
      paperAutoCropThumbsCollapsed: false,
      paperMetaOpen: null,
      // 从试卷列表进入编辑时存放被编辑试卷的信息；为 null 表示普通「从试卷添加题目」
      paperEditTarget: null,
      paperAddForm: {
        addDate: "",
        originalImgUrls: [],
        questions: [],
      },
      cropAsNewImage: true,
      angle: 90,
      selectedDate: "",
      fromPic: 0,
      imgSrc: "",
      cropMode: "crop",
      eraserBrushSize:
        Number(window.localStorage.getItem("mistakebookEraserBrushSize")) || 24,
      eraserBrushShape:
        window.localStorage.getItem("mistakebookEraserBrushShape") === "round"
          ? "round"
          : "square",
      eraserColor: "#ffffff",
      eraserColorAuto: true,
      eraserToastMessage: "",
      eraserMoveMode: false,
      eraserStrokeCount: 0,
      eraserFromCrop: false,
      cropper: null,
      angleStepTimer: null,
      tempIndex: 0,
      isReading: false,
      currentReadingIndex: -1,
      isVoiceReading: false,
      voiceReadingIndex: -1,
      isFilterOpen: false,
      tempUser: "",
      tempSubject: "",
      tempSubClass: "",
      currentView: "home",
      isEditing: false,
      editingId: null,
      mistaker: [],
      filteredMistaker: [],
      taskList: [],
      currentTaskMonth: new Date().toISOString().slice(0, 7),
      backupFiles: [],
      showSettingModal: false,
      showImageViewer: false,
      cardImageClickTimer: null,
      cardImageClickCount: 0,
      form: {
        addDate: "",
        user: "",
        subject: "",
        subClass: "",
        paperTags: "",
        originalText: "",
        originalImgUrls: [],
        originalAudios: [],
        question: "",
        answer: "",
        questionAudios: [],
        questionTypeImgUrls: [],
        errorReasonImgUrls: [],
        questionTypeSummary: "",
        subjectSummary: "",
        subjectImgUrls: [],
        trap: "",
        trapDetail: "",
        errorType: "",
        errorReason: "",
        correctIdea: "",
        improveMethod: "",
        similarText: "",
        similarImgUrls: [],
        importantLevel: 0,
      },
      filterForm: {
        id: "",
        user: "",
        startDate: "",
        endDate: "",
        subject: "",
        keyword: "",
        paperTags: "",
        fav: false,
        hasCards: true,
        specialIL: true,
        importantLevel: 0,
      },
    };
  },
  computed: {
    ...mapState(["req", "user"]),
    // 擦除阶段当前题号：本轮截图的序号（从 1 开始），
    // 不包含「从试卷添加题目」页里已添加的错题
    paperAutoCurrentQuestionNo() {
      return this.paperAutoCropIndex + 1;
    },
    // 擦除阶段显示「本轮序号/本轮截图总数」
    paperAutoQuestionNoText() {
      return `${this.paperAutoCurrentQuestionNo}/${this.paperAutoCrops.length}`;
    },
    allowSync() {
      return this.autoSync && !this.onOffline;
    },
    showMistaker() {
      let list = this.filteredMistaker.length > 0 ? this.filteredMistaker : [];
      // “仅试卷”记录只在试卷列表中显示，不出现在错题列表
      list = list.filter((item) => !item?.standalonePaper);
      if (!this.filterForm.hasCards)
        list = list.filter(
          (item) =>
            item?.question.replace(/<[^>]*>/g, "").trim().length == 0 &&
            !/(img|video|audio)/i.test(item.question || "")
        );
      if (this.filterForm.specialIL) {
        list = list.filter(
          (item) => item?.importantLevel == this.filterForm.importantLevel
        );
      }

      if (!this.reverseList) return list;
      else return list.slice().sort((a, b) => b.id - a.id);
    },
    // 实际错题总数：排除“仅试卷”记录（standalonePaper），这些只在试卷列表中显示，不算错题
    mistakerCount() {
      return this.mistaker.filter((item) => !item?.standalonePaper).length;
    },
    // 平铺列表每页条数（手机端少一些，减少单页 DOM 与图片解码量）
    listPageSize() {
      return this.isMobile ? 20 : 50;
    },
    listTotalPages() {
      const total = Math.ceil(this.showMistaker.length / this.listPageSize);
      return Math.max(1, total);
    },
    // 当前页要渲染的错题（只在平铺模式下使用）
    pagedMistaker() {
      const page = Math.min(Math.max(1, this.listPage), this.listTotalPages);
      const start = (page - 1) * this.listPageSize;
      return this.showMistaker.slice(start, start + this.listPageSize);
    },
    filteredSimilarItems() {
      return this.mistaker.filter(
        (item) =>
          (item.similarText && item.similarText.trim()) ||
          (item.similarImgUrls && item.similarImgUrls.length > 0)
      );
    },
    currentReadingCard() {
      if (
        this.currentReadingCardIndex >= 0 &&
        this.currentReadingCardIndex < this.questionCards.length
      ) {
        return this.questionCards[this.currentReadingCardIndex];
      }
      return null;
    },
    forageName() {
      if (!this.user) return "";
      return "user-" + this.user.username + "-mistakebook";
    },
    questionTypeMapFiltered() {
      let result = { ...this.questionTypeMap };
      const keywordStr = this.questionTypeSummaryFilterForm.keyword
        .trim()
        .toLowerCase();
      if (keywordStr) {
        const keywords = keywordStr?.split(/\s+/).filter(Boolean);
        if (keywords.length > 0) {
          Object.keys(result).forEach((key) => {
            const item = result[key];
            const searchText = [key, item.summary || ""]
              .join(" ")
              .toLowerCase();
            const hasAllKeywords = keywords.every((keyword) =>
              searchText.includes(keyword)
            );
            if (!hasAllKeywords) {
              delete result[key];
            }
          });
        }
      }
      const startLevel = this.questionTypeSummaryFilterForm.importantLevelStart;
      const endLevel = this.questionTypeSummaryFilterForm.importantLevelEnd;

      if (startLevel || endLevel) {
        Object.keys(result).forEach((key) => {
          const item = result[key];
          const level = item.importantLevel || 0;

          if (startLevel && !endLevel) {
            if (level < startLevel) delete result[key];
          } else if (!startLevel && endLevel) {
            if (level > endLevel) delete result[key];
          } else if (startLevel && endLevel) {
            if (level < startLevel || level > endLevel) delete result[key];
          }
        });
      }
      const sortedEntries = Object.entries(result)
        .map(([key, value]) => {
          const summaryItem = this.finalQuestionTypeSummary.find(
            (item) => item.subject?.trim() + "►" + item.subClass?.trim() === key
          );

          return {
            key,
            value: {
              ...value,
              dIndex: summaryItem?.dIndex || 0,
            },
          };
        })
        .sort((a, b) => b.value.dIndex - a.value.dIndex);

      return sortedEntries;
    },

    uniqueSubClasses() {
      if (!this.form.subject?.trim() || !this.form.user?.trim()) {
        return [];
      }
      const currentSubject = this.form.subject.trim();

      const subClassesFromMistaker = [
        ...new Set(
          this.mistaker
            .filter((item) => item.subject?.trim() === currentSubject)
            .map((item) => item.subClass?.trim())
            .filter(Boolean)
        ),
      ];

      const subClassesFromSummary = [
        ...new Set(
          this.finalQuestionTypeSummary
            .filter((item) => item.subject?.trim() === currentSubject)
            .map((item) => item.subClass?.trim())
            .filter(Boolean)
        ),
      ];

      return [
        ...new Set([...subClassesFromMistaker, ...subClassesFromSummary]),
      ].sort((a, b) => a.localeCompare(b, "zh-CN", { numeric: true }));
    },

    questionCards() {
      let result = this.mistaker.filter(
        (item) =>
          !(
            item.question?.replace(/<[^>]*>/g, "").trim() == "" &&
            !/(img)/i.test(item.question || "")
          )
      );
      if (this.reverseList) result.reverse();
      const today = new Date().toLocaleDateString("sv-SE");
      const today1 = new Date();
      today1.setHours(0, 0, 0, 0); // 把时分秒毫秒都置为0，得到今天0点
      const todayTimestamp = today1.getTime();
      // 关键字筛选
      const keywordStr = this.testFilterForm.keyword?.trim().toLowerCase();
      if (keywordStr) {
        const keywords = keywordStr?.split(/\s+/).filter(Boolean);

        if (keywords.length > 0) {
          result = result.filter((item) => {
            const searchText = [
              this.getOriginalText(item),
              item.question || "",
              item.answer || "",
              item.errorReason || "",
              item.similarText || "",
              item.trap || "",
              item.correctIdea || "",
              item.improveMethod || "",
              item.subClass || "",
              item.errorType || "",
            ]
              .join(" ")
              .toLowerCase();
            return keywords.every((keyword) => searchText.includes(keyword));
          });
        }
      }

      if (this.excludedKeyWord.trim()) {
        const exKeyword = this.excludedKeyWord.trim().toLowerCase();
        result = result.filter((item) => {
          const searchText1 = [
            item.question || "",
            item.answer || "",
            item.correctIdea || "",
            item.subClass || "",
          ]
            .join(" ")
            .toLowerCase();
          return !(searchText1 || "").includes(exKeyword);
        });
      }

      // 今日测试到期题卡筛选
      if (this.testFilterForm.allowInterval) {
        result = result.filter((item) => {
          if (item.reviewDate == 0) item.reviewDate = "0,0";
          item.reviewDate = String(item.reviewDate || "0,0");
          const a = Number(item.reviewDate.split(",")[0]);
          const aDate = new Date(a);
          aDate.setHours(0, 0, 0, 0);
          const aTimestamp = aDate.getTime();
          const timeDiff = todayTimestamp - aTimestamp;
          const dayDiff = Math.floor(Math.abs(timeDiff) / 86400000); // 取绝对值后向下取整
          if (!item.reviewResult) item.reviewResult = [];
          if (!this.testInterval) this.testInterval = "0 7 14 30 50 80 120 180";
          if (
            item.reviewResult &&
            this.testInterval?.split(" ")[item.reviewResult?.length] &&
            this.testInterval?.split(" ")[item.reviewResult?.length] <= dayDiff
          )
            return true;
          else return false;
        });
      }
      if (this.testFilterForm.user.trim()) {
        const user = this.testFilterForm.user.trim().toLowerCase();
        result = result.filter((item) =>
          item.user.toLowerCase().includes(user)
        );
      }
      if (this.testFilterForm.subject.trim()) {
        const subject = this.testFilterForm.subject.trim().toLowerCase();
        result = result.filter((item) =>
          item.subject.toLowerCase().includes(subject)
        );
      }

      // 试卷标签筛选：空格分隔多值，要求的标签须全部包含在记录的试卷标签中
      const paperTagsStr = this.testFilterForm.paperTags?.trim();
      if (paperTagsStr) {
        const needTags = paperTagsStr.split(/\s+/).filter(Boolean);
        result = result.filter((item) => {
          const itemTags = String(item.paperTags || "")
            .trim()
            .split(/\s+/)
            .filter(Boolean);
          return needTags.every((tag) => itemTags.includes(tag));
        });
      }

      // 排除今日已测试
      if (this.testFilterForm.excludeTodayTested) {
        result = result.filter((item) => {
          if (item.reviewDate == 0) item.reviewDate = "0,0";
          if (!item.reviewDate || Number(item.reviewDate.split(",")[0]) == 0)
            return true;
          const testDate = new Date(
            Number(item.reviewDate.split(",")[0])
          ).toLocaleDateString("sv-SE");
          return testDate !== today;
        });
      }

      if (this.testFilterForm.fav) {
        result = result.filter((item) => {
          const statusPart = String(item.reviewDate).split(",")[1];
          if (statusPart && Number(statusPart) == 1) {
            return true;
          } else {
            return false;
          }
        });
      }

      if (this.testFilterForm.specialIL) {
        result = result.filter((item) => {
          if (item.importantLevel == this.testFilterForm.importantLevel) {
            return true;
          } else {
            return false;
          }
        });
      }
      if (this.testFilterForm.lastWrong) {
        result = result.filter((item) => {
          if (!item.reviewResult || item.reviewResult.length === 0) {
            return false;
          }
          return item.reviewResult.includes(0);
        });
      }

      if (this.testFilterForm.lessThan1) {
        result = result.filter((item) => {
          if (!item.reviewResult || item.reviewResult?.length < this.testTimes)
            return true;
          else return false;
        });
      }

      if (this.testFilterForm.excludeFiveCorrect) {
        result = result.filter((item) => {
          if (!item.reviewResult || !Array.isArray(item.reviewResult))
            return true;
          let continuousCorrectCount = 0;
          for (let i = item.reviewResult.length - 1; i >= 0; i--) {
            if (item.reviewResult[i] === 1) {
              continuousCorrectCount++;
            } else {
              break;
            }
          }
          return continuousCorrectCount < this.correctDays;
        });
      }
      return result;
    },
    isAllTreeNodesExpanded() {
      if (this.treeNavigationData.length === 0) return true;
      let expectedCount = 0;
      this.treeNavigationData.forEach((subject) => {
        expectedCount++;
        expectedCount += subject.children.length;
      });

      return this.expandedTreeNodes.size >= expectedCount;
    },
    isAllTreeNodesCollapsed() {
      return this.expandedTreeNodes.size === 0;
    },
    uniqueErrorTypes() {
      const defaultErrorTypes = [
        "马虎",
        "审题失误",
        "陷阱",
        "概念不清",
        "知识遗忘",
        "思路错误",
        "易错",
        "时间不足",
        "存疑",
      ];

      if (!this.form.subject?.trim() || !this.form.subClass?.trim()) {
        return defaultErrorTypes;
      }

      const currentSubject = this.form.subject.trim();
      const currentSubClass = this.form.subClass.trim();

      const filteredErrorTypes = [];

      this.mistaker.forEach((item) => {
        if (
          item.subject?.trim() === currentSubject &&
          item.subClass?.trim() === currentSubClass &&
          item.errorType?.trim()
        ) {
          const errorTypeArr = item.errorType
            .trim()
            ?.split(/\s+/)
            .filter(Boolean);
          filteredErrorTypes.push(...errorTypeArr);
        }
      });
      const combinedTypes = [...defaultErrorTypes, ...filteredErrorTypes];
      return [...new Set(combinedTypes)].sort((a, b) =>
        a.localeCompare(b, "zh-CN", { numeric: true })
      );
    },

    isMobile() {
      return window.innerWidth < 736;
    },
    uniqueUsers() {
      const userFromMistaker = [
        ...new Set(
          this.mistaker.map((item) => item.user?.trim()).filter(Boolean)
        ),
      ];

      return [...new Set([...userFromMistaker])].sort((a, b) =>
        a.localeCompare(b, "zh-CN", { numeric: true })
      );
    },
    uniqueSubjects() {
      const subjectsFromMistaker = [
        ...new Set(
          this.mistaker.map((item) => item.subject?.trim()).filter(Boolean)
        ),
      ];

      const subjectsFromSummary = [
        ...new Set(
          this.finalQuestionTypeSummary
            .map((item) => item.subject.trim())
            .filter(Boolean)
        ),
      ];

      return [...new Set([...subjectsFromMistaker, ...subjectsFromSummary])];
    },
    uniqueAllSubClasses() {
      const subClassesFromMistaker = [
        ...new Set(
          this.mistaker.map((item) => item.subClass?.trim()).filter(Boolean)
        ),
      ];

      const subClassesFromSummary = [
        ...new Set(
          this.finalQuestionTypeSummary
            .map((item) => item.subClass?.trim())
            .filter(Boolean)
        ),
      ];

      return [
        ...new Set([...subClassesFromMistaker, ...subClassesFromSummary]),
      ].sort((a, b) => a.localeCompare(b, "zh-CN", { numeric: true }));
    },
    // 试卷标签候选索引：同时按「全部」「用户」「科目」「用户+科目」汇总，用户支持多值
    paperTagsIndex() {
      const index = {
        all: new Set(),
        byUser: new Map(),
        bySubject: new Map(),
        byPair: new Map(),
      };
      const put = (map, key, tags) => {
        if (!key) return;
        let set = map.get(key);
        if (!set) {
          set = new Set();
          map.set(key, set);
        }
        tags.forEach((t) => set.add(t));
      };
      const add = (user, subject, rawTags) => {
        const users = String(user || "")
          .trim()
          .split(/\s+/)
          .filter(Boolean);
        const subj = String(subject || "").trim();
        const tags = String(rawTags || "")
          .trim()
          .split(/\s+/)
          .filter(Boolean);
        if (!tags.length) return;
        tags.forEach((t) => index.all.add(t));
        put(index.bySubject, subj, tags);
        users.forEach((u) => {
          put(index.byUser, u, tags);
          put(index.byPair, `${u}\u0000${subj}`, tags);
        });
      };
      (this.mistaker || []).forEach((item) =>
        add(item.user, item.subject, item.paperTags)
      );
      (this.paperAddForm?.originalImgUrls || []).forEach((p) =>
        add(p.user, p.subject, p.paperTags)
      );
      return index;
    },

    questionTypeMap() {
      const map = {};
      this.finalQuestionTypeSummary.forEach((item) => {
        if (item.subClass?.trim() && item.questionTypeSummary) {
          const type = item.subject?.trim() + "►" + item.subClass?.trim();
          if (!map[type]) {
            map[type] = {
              img: item.questionTypeImgUrls || "",
              summary: item.questionTypeSummary || "",
              errorIds: [],
              importantLevel: item.importantLevel,
            };
          }
          map[type].errorIds.push(item.id);
          // 如果当前错题有总结且不为空，则更新总结（取最新的非空总结）
          if (item.questionTypeSummary?.trim()) {
            map[type].summary = item.questionTypeSummary;
          }
          if (item.questionTypeImgUrls) {
            map[type].img = item.questionTypeImgUrls;
          }
          map[type].importantLevel = item.importantLevel;
        }
      });
      return map;
    },
    groupedMistaker() {
      if (!this.showMistaker.length) return [];
      const sorted = [...this.showMistaker].sort((a, b) => {
        const subjectCompare = (a.subject || "未分类").localeCompare(
          b.subject || "未分类"
        );
        if (subjectCompare !== 0) return subjectCompare;
        // 考点排序
        return (a.subClass || "未分类").localeCompare(b.subClass || "未分类");
      });

      // 分组逻辑
      const grouped = [];

      sorted.forEach((item) => {
        const subject = item.subject || "未分类";
        const subClass = item.subClass || "未分类";

        // 查找或创建科目分组
        let subjectGroup = grouped.find((g) => g.subject === subject);
        if (!subjectGroup) {
          subjectGroup = {
            subject,
            errors: [],
            subClasses: [],
          };
          grouped.push(subjectGroup);
        }
        subjectGroup.errors.push(item);

        // 查找或创建考点分组
        let subClassGroup = subjectGroup.subClasses.find(
          (g) => g.subClass === subClass
        );
        if (!subClassGroup) {
          subClassGroup = {
            subClass,
            errors: [],
          };
          subjectGroup.subClasses.push(subClassGroup);
        }
        subClassGroup.errors.push(item);
      });

      return grouped;
    },
    msg0() {
      if (this.editHaveNow == 1) return "已有用户重命名";
      else if (this.editHaveNow == 2) return "已有科目重命名";
      else if (this.editHaveNow == 3) return "已有考点重命名";
      else if (this.editHaveNow == 4) return "已有试卷标签重命名";
      else return "";
    },
    msg1() {
      if (this.editHaveNow == 1) return "已有用户名：";
      else if (this.editHaveNow == 2) return "已有科目名：";
      else if (this.editHaveNow == 3) return "已有考点名：";
      else if (this.editHaveNow == 4) return "已有试卷标签名：";
      else return "";
    },

    uniqueTraps() {
      return [
        ...new Set(
          this.mistaker.map((item) => item.trap?.trim()).filter(Boolean)
        ),
      ].sort((a, b) => a.localeCompare(b, "zh-CN", { numeric: true }));
    },

    treeNavigationData() {
      // 按科目分组
      const subjectMap = new Map();

      this.showMistaker.forEach((item) => {
        const subject = item.subject || "未分类科目";
        const subClass = item.subClass || "未分类考点";

        if (!subjectMap.has(subject)) {
          subjectMap.set(subject, {
            name: subject,
            type: "subject",
            children: new Map(),
            count: 0,
          });
        }

        const subjectNode = subjectMap.get(subject);
        subjectNode.count++;

        if (!subjectNode.children.has(subClass)) {
          subjectNode.children.set(subClass, {
            name: subClass,
            type: "subClass",
            items: [],
            count: 0,
            parent: subject,
          });
        }

        const subClassNode = subjectNode.children.get(subClass);
        subClassNode.count++;
        subClassNode.items.push(item);
      });

      // ..
      return Array.from(subjectMap.values()).map((subject) => ({
        ...subject,
        children: Array.from(subject.children.values()).map((subClass) => ({
          ...subClass,
          path: `${subject.name}|${subClass.name}`,
        })),
      }));
    },
    groupedQuestionCards() {
      const groups = {};

      this.questionCards.forEach((card) => {
        const groupKey = `${card.user || "未分类用户"}-${
          card.subject || "未分类科目"
        }-${card.subClass || "未分类考点"}`;

        if (!groups[groupKey]) {
          groups[groupKey] = {
            key: groupKey,
            user: card.user || "未分类用户",
            subject: card.subject || "未分类科目",
            subClass: card.subClass || "未分类考点",
            cards: [],
          };
        }

        groups[groupKey].cards.push(card);
      });

      // 转换为数组并排序
      return Object.values(groups).sort((a, b) => {
        // 按用户、科目、考点排序
        return a.key.localeCompare(b.key);
      });
    },
    // 当前选中的错题列表
    currentTreeMistaker() {
      if (!this.selectedTreePath) {
        return this.showMistaker;
      }

      // 确保路径分割正确
      const pathParts = this.selectedTreePath?.split("|");
      const subject = pathParts[0] || "";
      const subClass = pathParts[1] || "";

      return this.showMistaker.filter((item) => {
        const matchSubject =
          !subject || subject === "未分类科目" || item.subject === subject;
        const matchSubClass =
          !subClass || subClass === "未分类考点" || item.subClass === subClass;

        return matchSubject && matchSubClass;
      });
    },

    // 显示当前选中的路径标题
    currentTreeTitle() {
      if (!this.selectedTreePath) {
        return "全部错题";
      }

      const parts = this.selectedTreePath?.split("|");
      return parts.filter((p) => p && !p.includes("未分类")).join(" > ");
    },

    groupedCheatSheets() {
      const groups = {};
      this.finalCheatSheet.forEach((item) => {
        const key = `${item.user}-${item.subject}`;
        if (!groups[key]) {
          groups[key] = {
            key: key,
            user: item.user,
            subject: item.subject,
            items: [],
          };
        }
        groups[key].items.push(item);
      });

      // 转换为数组并按日期降序排序
      return Object.values(groups).map((group) => ({
        ...group,
        items: group.items,
      }));
    },

    todayDate() {
      return new Date().toLocaleDateString("sv-SE");
    },
    // 试卷列表：按用户+科目分类，每份试卷按添加日期从新到旧排序
    groupedPapers() {
      const groups = new Map();
      // paperKey -> 已生成的 paper 对象；同一份试卷被多道题共享时合并其试卷标签
      const seen = new Map();
      (this.mistaker || []).forEach((item) => {
        const html = this.getOriginalText(item);
        if (!html) return;
        const urls = [];
        const re = /<img[^>]+src=["']([^"']+)["']/gi;
        let match;
        while ((match = re.exec(html))) {
          if (match[1]) urls.push(match[1]);
        }
        if (!urls.length) return;
        const user = item.user || "";
        const subject = item.subject || "";
        const groupKey = `${user}►${subject}`;
        // 同一份试卷可能被多道题共享，按图片内容去重
        const paperKey = `${groupKey}►${urls.join("|")}`;
        const tagStr = String(item.paperTags || "");
        const existing = seen.get(paperKey);
        if (existing) {
          // 合并所有引用该试卷的记录上的标签（去重）
          const set = new Set(
            String(existing.paperTags || "")
              .trim()
              .split(/\s+/)
              .filter(Boolean)
          );
          tagStr
            .trim()
            .split(/\s+/)
            .filter(Boolean)
            .forEach((t) => set.add(t));
          existing.paperTags = [...set].join(" ");
          // “仅试卷”记录不算错题，其余共享该试卷的记录各算一道
          if (!item.standalonePaper) {
            existing.wrongCount += 1;
            existing.wrongIds.push(item.id);
          }
          return;
        }
        if (!groups.has(groupKey)) {
          groups.set(groupKey, { key: groupKey, user, subject, papers: [] });
        }
        const paper = {
          key: paperKey,
          addDate: item.addDate || "",
          urls,
          // 试卷标签：跟随保存该试卷的记录，供试卷列表筛选
          paperTags: tagStr,
          // 该试卷关联的错题数（“仅试卷”记录不计）
          wrongCount: item.standalonePaper ? 0 : 1,
          // 对应错题的题号，供试卷列表点击直接调出题目
          wrongIds: item.standalonePaper ? [] : [item.id],
          // 实际保存该试卷内容的记录：朗读所用的音频挂在其 originalAudios 上
          record: this.resolveOriginalTextHolder(item),
        };
        seen.set(paperKey, paper);
        groups.get(groupKey).papers.push(paper);
      });
      const list = [...groups.values()];
      list.forEach((group) => {
        group.papers.sort((a, b) =>
          (b.addDate || "").localeCompare(a.addDate || "")
        );
      });
      list.sort((a, b) =>
        `${a.user}${a.subject}`.localeCompare(`${b.user}${b.subject}`, "zh-CN")
      );
      return list;
    },
    // 试卷列表筛选：用户/科目按包含匹配，试卷标签按“全部包含”（AND）
    filteredGroupedPapers() {
      const f = this.paperFilterForm || {};
      const userKw = String(f.user || "")
        .trim()
        .toLowerCase();
      const subjectKw = String(f.subject || "")
        .trim()
        .toLowerCase();
      const tagTokens = String(f.paperTags || "")
        .trim()
        .split(/\s+/)
        .filter(Boolean);
      return (this.groupedPapers || [])
        .filter((g) => {
          if (
            userKw &&
            !String(g.user || "")
              .toLowerCase()
              .includes(userKw)
          )
            return false;
          if (
            subjectKw &&
            !String(g.subject || "")
              .toLowerCase()
              .includes(subjectKw)
          )
            return false;
          return true;
        })
        .map((g) => {
          if (!tagTokens.length) return g;
          const papers = g.papers.filter((p) => {
            const pTags = String(p.paperTags || "")
              .trim()
              .split(/\s+/)
              .filter(Boolean);
            return tagTokens.every((t) => pTags.indexOf(t) !== -1);
          });
          return { ...g, papers };
        })
        .filter((g) => g.papers.length > 0);
    },
    totalPaperCount() {
      return this.filteredGroupedPapers.reduce(
        (sum, group) => sum + group.papers.length,
        0
      );
    },
    taskMonthDays() {
      const [y, m] = this.currentTaskMonth.split("-").map(Number);
      const total = new Date(y, m, 0).getDate();
      const arr = [];
      for (let i = 1; i <= total; i++) arr.push(i);
      return arr;
    },
    // 按备用分组的数据
    trapMap() {
      const map = {};
      this.mistaker.forEach((item) => {
        if (item.trap?.trim()) {
          const trap = item.trap.trim();
          if (!map[trap]) {
            map[trap] = {
              detail: item.trapDetail || "",
              errorIds: [],
            };
          }
          map[trap].errorIds.push(item.id);
          // 如果当前错题有详解且不为空，则更新详解（取最新的非空详解）
          if (item.trapDetail?.trim()) {
            map[trap].detail = item.trapDetail;
          }
        }
      });
      return map;
    },
    autofill() {
      let afill1 = "";
      let afill2 = [];
      if (
        this.form.user?.trim() &&
        this.form.subject?.trim() &&
        this.form.subClass?.trim()
      ) {
        const foundSummary = this.finalQuestionTypeSummary.find(
          (item) =>
            item.subject === this.form.subject?.trim() &&
            item.subClass === this.form.subClass?.trim()
        );
        if (foundSummary && foundSummary.questionTypeSummary?.trim()) {
          afill1 = foundSummary.questionTypeSummary?.trim();
        }
        if (foundSummary && foundSummary.questionTypeImgUrls) {
          afill2 = foundSummary.questionTypeImgUrls;
        }
      }
      const final = [afill1, afill2];
      return final;
    },
  },

  watch: {
    // 录音目标跟随当前选中；录音期间锁定，避免中途切换选中导致存错节点
    eraserBrushSize(value) {
      window.localStorage.setItem("mistakebookEraserBrushSize", value);
    },
    eraserBrushShape(value) {
      window.localStorage.setItem("mistakebookEraserBrushShape", value);
    },
    autoSync() {
      window.localStorage.setItem("autoSync", this.autoSync);
    },
    showTool() {
      window.localStorage.setItem("showTool", this.showTool);
    },
    showAllAnswer() {
      window.localStorage.setItem("showAllAnswer", this.showAllAnswer);
    },

    testFilterForm: {
      handler(newVal) {
        this.applyTestFilter();
        if (this.filterForm.user !== newVal.user)
          this.filterForm.user = newVal.user;
        if (this.filterForm.subject !== newVal.subject)
          this.filterForm.subject = newVal.subject;
        if (this.filterForm.keyword !== newVal.keyword)
          this.filterForm.keyword = newVal.keyword;
        if (this.filterForm.paperTags !== newVal.paperTags)
          this.filterForm.paperTags = newVal.paperTags;
        if (this.filterForm.fav !== newVal.fav)
          this.filterForm.fav = newVal.fav;
        if (this.filterForm.specialIL !== newVal.specialIL)
          this.filterForm.specialIL = newVal.specialIL;
        if (this.filterForm.importantLevel !== newVal.importantLevel)
          this.filterForm.importantLevel = newVal.importantLevel;
        this.saveTestFilterForm(newVal);
      },
      deep: true, // 开启深度监听（必须）
      immediate: false, // 是否一进页面就立即执行一次
    },
    filterForm: {
      handler(newVal) {
        if (this.testFilterForm.user !== newVal.user)
          this.testFilterForm.user = newVal.user;
        if (this.testFilterForm.subject !== newVal.subject)
          this.testFilterForm.subject = newVal.subject;
        if (this.testFilterForm.keyword !== newVal.keyword)
          this.testFilterForm.keyword = newVal.keyword;
        if (this.testFilterForm.paperTags !== newVal.paperTags)
          this.testFilterForm.paperTags = newVal.paperTags;
        if (this.testFilterForm.fav !== newVal.fav)
          this.testFilterForm.fav = newVal.fav;
        if (this.testFilterForm.specialIL !== newVal.specialIL)
          this.testFilterForm.specialIL = newVal.specialIL;
        if (this.testFilterForm.importantLevel !== newVal.importantLevel)
          this.testFilterForm.importantLevel = newVal.importantLevel;
        this.handleFilter();
        this.saveFilterForm(newVal);
      },
      deep: true, // 开启深度监听（必须）
      immediate: false, // 是否一进页面就立即执行一次
    },

    questionTypeSummaryFilterForm: {
      handler() {
        this.handleQuestionTypeSummaryFilter();
      },
      deep: true, // 开启深度监听（必须）
      immediate: false, // 是否一进页面就立即执行一次
    },

    currentView(newView) {
      if (newView != "add") {
        this.isEditing = false;
        this.editingId = null;
      }
      if (newView == "list") {
        this.handleFilter();
      }
      if (newView == "readingCard") {
        const card = this.currentReadingCard;
        if (!card) return;

        // 构建朗读文本 - 先只朗读题目...
        let textToRead = `题号：${card.id}。。。。。。。。`;

        if (card.question) {
          const tempDiv = document.createElement("div");
          tempDiv.innerHTML = card.question;
          const questionText = tempDiv.textContent || tempDiv.innerText || "";
          textToRead += `题目：${questionText}。。。。。。。`;
        }

        // 更新当前朗读文本
        this.currentReadingCardText = textToRead
          ?.split("。。。。。。。。")[1]
          .replaceAll("。。。。。。。", "\n");
      }
    },

    "form.subject": {
      handler(newSubject, oldSubject) {
        // 只有当科目实际发生变化时才执行检查
        this.editCheatSheet1(this.form?.user, this.form?.subject);
        if (newSubject?.trim() !== oldSubject?.trim()) {
          this.$nextTick(() => {
            this.checkAndClearFields1();
          });
        }
      },
      deep: true,
      immediate: false,
    },

    "form.user": {
      handler(newUser, oldUser) {
        // 只有当科目实际发生变化时才执行检查
        if (newUser?.trim() !== oldUser?.trim()) {
          this.editCheatSheet1(this.form?.user, this.form?.subject);
        }
      },
      deep: true,
      immediate: false,
    },

    "form.subClass": {
      handler(newSubClass, oldSubClass) {
        // 只有当考点实际发生变化时才执行检查
        if (newSubClass?.trim() !== oldSubClass?.trim()) {
          this.$nextTick(() => {
            this.checkAndClearFields2();
          });
        }
      },
      deep: true,
      immediate: false,
    },

    autofill: {
      handler() {
        if (this.autofill[0]) {
          this.form.questionTypeSummary = this.autofill[0];
        } else {
          this.form.questionTypeSummary = "";
        }
        if (this.autofill[1]?.length != 0) {
          this.form.questionTypeImgUrls = this.autofill[1];
        } else {
          this.form.questionTypeImgUrls = [];
        }
      },
      deep: true,
      immediate: false,
    },

    selectedDate(newDate) {
      if (this.currentView == "add") this.form.addDate = newDate;
    },

    mistaker: {
      handler() {
        if (this.timeOutId1) clearTimeout(this.timeOutId1);
        this.timeOutId1 = setTimeout(() => {
          this.saveToForage();
        }, 200);
      },
      deep: true,
      immediate: false,
    },
    testInterval() {
      if (this.currentView == "list") {
        this.handleFilter();
      } else {
        this.applyTestFilter();
      }
      if (this.timeOutId1) clearTimeout(this.timeOutId1);
      this.timeOutId1 = setTimeout(() => {
        this.saveToForage();
      }, 200);
    },
    correctDays() {
      if (this.currentView == "list") {
        this.handleFilter();
      } else {
        this.applyTestFilter();
      }
      if (this.timeOutId1) clearTimeout(this.timeOutId1);
      this.timeOutId1 = setTimeout(() => {
        this.saveToForage();
      }, 200);
    },
    reverseList() {
      if (this.currentView == "list") {
        this.handleFilter();
      } else {
        this.applyTestFilter();
      }
      if (this.timeOutId1) clearTimeout(this.timeOutId1);
      this.timeOutId1 = setTimeout(() => {
        this.saveToForage();
      }, 200);
    },
    groupNumber() {
      if (this.currentView == "test") {
        this.startTest();
      }
      if (this.timeOutId1) clearTimeout(this.timeOutId1);
      this.timeOutId1 = setTimeout(() => {
        this.saveToForage();
      }, 200);
    },
    imageAutoBrighten() {
      if (this.timeOutId1) clearTimeout(this.timeOutId1);
      this.timeOutId1 = setTimeout(() => {
        this.saveToForage();
      }, 200);
    },
    testTimes() {
      if (this.currentView == "list") {
        this.handleFilter();
      } else {
        this.applyTestFilter();
      }
      if (this.timeOutId1) clearTimeout(this.timeOutId1);
      this.timeOutId1 = setTimeout(() => {
        this.saveToForage();
      }, 200);
    },
    excludedKeyWord() {
      if (this.currentView == "list") {
        this.handleFilter();
      } else {
        this.applyTestFilter();
      }

      if (this.timeOutId1) clearTimeout(this.timeOutId1);
      this.timeOutId1 = setTimeout(() => {
        this.saveToForage();
      }, 200);
    },
    finalQuestionTypeSummary: {
      handler() {
        if (this.timeOutId1) clearTimeout(this.timeOutId1);
        this.timeOutId1 = setTimeout(() => {
          this.saveToForage();
        }, 200);
      },
      deep: true,
      immediate: false,
    },
    finalSubjectSummary: {
      handler() {
        if (this.timeOutId1) clearTimeout(this.timeOutId1);
        this.timeOutId1 = setTimeout(() => {
          this.saveToForage();
        }, 200);
      },
      deep: true,
      immediate: false,
    },
    finalCheatSheet: {
      handler() {
        if (this.timeOutId1) clearTimeout(this.timeOutId1);
        this.timeOutId1 = setTimeout(() => {
          this.saveToForage();
        }, 200);
      },
      deep: true,
      immediate: false,
    },
    backupFiles: {
      handler() {
        if (this.timeOutId1) clearTimeout(this.timeOutId1);
        this.timeOutId1 = setTimeout(() => {
          this.saveToForage();
        }, 200);
      },
      deep: true,
      immediate: false,
    },
    taskList: {
      handler() {
        if (this.timeOutId1) clearTimeout(this.timeOutId1);
        this.timeOutId1 = setTimeout(() => {
          this.saveToForage();
        }, 200);
      },
      deep: true,
      immediate: false,
    },

    dtMindMaps: {
      handler() {
        if (this.timeOutId1) clearTimeout(this.timeOutId1);
        this.timeOutId1 = setTimeout(() => {
          this.saveToForage();
        }, 200);
      },
      deep: true,
      immediate: false,
    },

    "form.trap": {
      handler(newTrap) {
        if (newTrap && newTrap.trim()) {
          // 查找对应的备用详解
          const foundTrap = Object.entries(this.trapMap).find(
            ([trap]) => trap === newTrap.trim()
          );
          if (foundTrap && foundTrap[1].detail) {
            this.form.trapDetail = foundTrap[1].detail;
          }
        }
      },
      immediate: false,
    },
    imgSrc() {
      if (this.imgSrc) document.body.style.overflow = "hidden";
      else document.body.style.overflow = "";
    },
  },

  mounted() {
    // 本页路由（/files-MistakeBook）没有配置 requiresAuth，登录过期后直接访问时
    // 页面壳仍会正常渲染，但数据接口因缺少有效凭据而静默失败，表现为“共0题”且无报错。
    // 这里在初始化前统一判断登录态：已过期则提示并退回登录页。
    if (!this.user) {
      this.notifyLoginExpired(true);
      return;
    }
    if (/iPhone/.test(navigator.userAgent)) {
      document.addEventListener("touchstart", this.onTouchStart, {
        passive: false,
      });
      document.addEventListener("touchmove", this.onTouchMove, {
        passive: false,
      });
    }
    document.addEventListener("click", this.closePaperMetaMenu);
    this.$window = window;
    // 手机端不允许开启“服务器自动同步”：每次改动都会把整份 JSON 全量上传，
    // 内存峰值高、流量大，容易把 iOS Safari 撑崩。这里强制关闭（仅影响当前浏览器）。
    // 是否从服务器下载更新改由缓存加载完成后的确认框（confirmMobileServerSync）询问。
    if (this.isMobile) {
      this.autoSync = false;
    }
    this.onOff = true; // 标志位,保证存盘。
    // 本地缓存分片状态（非响应式）：只记录各分片的指纹，不保存数据本身，
    // 避免大字符串常驻内存。cacheState.items 的 key 是错题分片键。
    this.cacheState = {
      metaFp: null,
      items: {},
      backupFp: null,
      mindMapFp: null,
    };
    this._persistChain = Promise.resolve();
    this._legacyKeyPending = false;
    // 读取缓存期间（以及紧接着的一小段时间）忽略 watcher 触发的自动保存：
    // 数据刚从缓存读出来，原样重新序列化再写回 IndexedDB 毫无意义，
    // 但会让整份数据在内存里多存一份，移动端数据量大时极易崩溃。
    this.isLoadingForage = true;
    this.readFromForage()
      .catch((error) => {
        console.warn("读取错题本缓存失败：", error);
      })
      .finally(() => {
        setTimeout(() => {
          this.isLoadingForage = false;
          // 与原先“加载后自动存盘一次”的状态保持一致，避免之后的首次修改不触发服务器同步
          this.onOff = false;
          // 本地缓存加载完成后再询问，避免服务器下载与缓存加载互相覆盖。
          if (this.isMobile) {
            this.confirmMobileServerSync();
          }
        }, 500);
      });
    this.registerCustomMenu();
    // 手机端加载后不再自动检查并提示“服务器有更新，是否下载”：
    // 这个时机正好是列表图片解码渲染的时候，再叠加一次全量下载 + JSON.parse，
    // 内存峰值可达数据文件的 5~8 倍，iOS Safari 很容易被系统杀掉。
    // 需要同步时手动点工具栏的云下载 / 云上传按钮即可。
    if (!this.isMobile) {
      setTimeout(() => {
        this.checkUpdate();
      }, 1500);
    }
    this.$nextTick(() => {
      this.bindImageClick();
    });
    this.loadBaiDuTJScript();
    this.filterForm = this.loadFilterForm();
    this.testFilterForm = this.loadTestFilterForm();
    window.localStorage.setItem("mistakebook_list_scroll", 0);
    this.urla = api.getDownloadURL(this.req, true);
    setTimeout(() => {
      this.handleFilter();
      this.pageView();
    }, 500);
  },
  beforeDestroy() {
    document.removeEventListener("touchstart", this.onTouchStart);
    document.removeEventListener("touchmove", this.onTouchMove);
    document.removeEventListener("click", this.closePaperMetaMenu);
    // 移除 mounted 中注册的具名 touchend（禁用双击缩放）与 voiceschanged 监听，避免组件销毁后残留
    // 题卡朗读的“点击继续”监听与语音播报定时器显式清理（内部均幂等）
    this.removeContinueClickListener();
    this.stopReadingCards();
    this.stopReading();
    this.stopVoiceReading();
    this.clearVoiceTimers();
    this.unbindImageClick();
    this.stopAngleStep();
    if (this.timeOutId1) clearTimeout(this.timeOutId1);
    if (this.cropper) {
      this.cropper.destroy();
    }
    if (this.editor) this.editor.destroy(); // 组件销毁时，及时销毁 editor ，重要！！！
    if (this.editor7) this.editor7.destroy(); // 组件销毁时，及时销毁 editor ，重要！！！
    if (this.editor6) this.editor6.destroy(); // 组件销毁时，及时销毁 editor ，重要！！！
    if (this.editor5) this.editor5.destroy(); // 组件销毁时，及时销毁 editor ，重要！！！
    if (this.editor4) this.editor4.destroy(); // 组件销毁时，及时销毁 editor ，重要！！！
    if (this.editor3) this.editor3.destroy(); // 组件销毁时，及时销毁 editor ，重要！！！
    if (this.editor2) this.editor2.destroy(); // 组件销毁时，及时销毁 editor ，重要！！！
    if (this.editor1) this.editor1.destroy(); // 组件销毁时，及时销毁 editor ，重要！！！
    if (this.editorCheatSheet) this.editorCheatSheet.destroy();
    if (this.editorQuestion) {
      this.editorQuestion.destroy();
    }
  },
  methods: {
    // Mindmap 子组件回传：导图数据仍由错题本统一保存（备份/缓存/导入导出）
    onMindMapsUpdated(list) {
      this.dtMindMaps = Array.isArray(list) ? list : [];
    },
    // 列表页面方法

    onTouchStart(e) {
      this.startY = e.touches[0].clientY;
    },
    onTouchMove(e) {
      if (
        !this.isMobile ||
        (this.currentView === "mindMaps" && this.mindmapPage === "mindmap")
      )
        return;
      const currentY = e.touches[0].clientY;
      if (window.scrollY <= 0 && currentY > this.startY) {
        e.preventDefault();
      }
    },

    triggerBackupFileUpload() {
      this.$refs.backupFileInput.click();
    },

    handleBackupFileUpload(event) {
      const files = event.target.files;
      if (!files || files.length === 0) return;

      Array.from(files).forEach((file) => {
        const reader = new FileReader();
        reader.onload = (e) => {
          const base64Data = e.target.result;
          this.backupFiles.push({
            id: Date.now() + Math.random().toString(36).substr(2, 9),
            name: file.name,
            type: file.type,
            size: file.size,
            base64: base64Data,
            uploadTime: new Date().toLocaleString(),
          });
        };
        reader.readAsDataURL(file);
      });

      event.target.value = "";
    },

    downloadBackupFile(index) {
      const file = this.backupFiles[index];
      if (!file) return;

      const link = document.createElement("a");
      link.href = file.base64;
      link.download = file.name;
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
    },

    deleteBackupFile(index) {
      if (confirm(`确定要删除文件 "${this.backupFiles[index]?.name}" 吗？`)) {
        this.backupFiles.splice(index, 1);
      }
    },

    splitUsers(userStr) {
      if (!userStr) return [];
      return userStr.trim().split(/\s+/).filter(Boolean);
    },

    // 获取第一个用户（用于编辑时保留原题）
    getFirstUser(userStr) {
      const users = this.splitUsers(userStr);
      return users.length > 0 ? users[0] : "";
    },

    getText1() {
      if (this.currentView == "readingCard") {
        const card = this.currentReadingCard;
        if (!card) return;

        // 构建朗读文本 - 先只朗读题目
        let textToRead = `题号：${card.id}。。。。。。。。`;

        // 题目文本（去除HTML标签）
        if (card.question) {
          const tempDiv = document.createElement("div");
          tempDiv.innerHTML = card.question;
          const questionText = tempDiv.textContent || tempDiv.innerText || "";
          textToRead += `题目：${questionText}。。。。。。。`;
        }

        // 更新当前朗读文本
        this.currentReadingCardText = textToRead
          ?.split("。。。。。。。。")[1]
          .replaceAll("。。。。。。。", "\n");
      }
    },

    // 获取其他用户（用于生成新题）
    getOtherUsers(userStr) {
      const users = this.splitUsers(userStr);
      return users.length > 1 ? users.slice(1) : [];
    },
    editCurrentTestQuestion() {
      this.fromPage = "2";
      const currentQuestion = this.filteredTestMistaker[this.currentTestIndex];
      this.editError(currentQuestion);
    },
    renderQuestionContent(item) {
      if (!item.question) return "无";

      // 创建临时div来解析HTML
      const tempDiv = document.createElement("div");
      tempDiv.innerHTML = item.question;

      // 处理所有图片
      const images = tempDiv.querySelectorAll("img");
      images.forEach((img) => {
        img.style.cursor = "pointer";
        img.style.maxWidth = "100%";
        img.style.height = "auto";
      });

      return tempDiv.innerHTML;
    },

    // 渲染答案内容，为图片添加点击事件
    renderAnswerContent(item) {
      if (!item.answer) return "无";

      // 创建临时div来解析HTML
      const tempDiv = document.createElement("div");
      tempDiv.innerHTML = item.answer;

      // 处理所有图片
      const images = tempDiv.querySelectorAll("img");
      images.forEach((img) => {
        img.style.cursor = "pointer";
        img.style.maxWidth = "100%";
        img.style.height = "auto";
      });

      return tempDiv.innerHTML;
    },
    // 打印题卡
    printQuestionCards() {
      if (this.questionCards.length === 0) {
        alert("没有可打印的题卡！");
        return;
      }

      const printWindow = window.open("", "_blank");

      // 构建分组表格形式的打印内容
      const printContent = this.generateGroupedPrintContent();

      const printHtml = `
    <!DOCTYPE html>
    <html>
    <head>
      <title>错题本题卡打印</title>
      <meta charset="utf-8">
      <style>
        @media print {
          @page {
            size: A4 portrait;
            margin: 1cm;
          }
          
          body {
            font-size: 12pt;
            line-height: 1.6;
            margin: 0;
            padding: 0;
          }
          
          .print-container {
            width: 100%;
          }
          
          .group-section {
            margin-bottom: 16px;
            page-break-inside: avoid;
          }
          
          .group-header {
            background-color: #f0f0f0;
            font-weight: 500;
            font-size: 13pt;
          }
          
          .print-table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 20px;
            page-break-inside: avoid;
          }
          
          .print-table th {
            background-color: #f8f9fa;
            border: 1px solid #ddd;
            padding: 8px;
            text-align: center;
            font-weight: bold;
          }
          
          .print-table td {
            border: 1px solid #ddd;
            padding: 8px;
            vertical-align: center;
          }
          
          .card-header {
            background-color: #e3f2fd;
            font-weight: bold;
            text-align: center;
          }
          
          .question-content, .answer-content {
            line-height: 1.4;
          }
          
          .question-content img, .answer-content img {
            width: 100%;
            max-height: 320px;
            display: block;
            margin: 5px 0;
          }
          
          /* 保持v-html的基本样式 */
          .question-content strong, .answer-content strong {
            font-weight: bold;
          }
          
          .question-content em, .answer-content em {
            font-style: italic;
          }
          
          .question-content u, .answer-content u {
            text-decoration: underline;
          }
          
          .question-content p, .answer-content p {
            margin: 5px 0;
          }
          
          .correct-idea {
            background-color: #f8fff8;
            padding: 5px;
            border-left: 3px solid #27ae60;
          }
          
          .page-break {
            page-break-after: always;
          }
        }
        
        @media screen {
          body {
            font-family: Arial, sans-serif;
            padding: 20px;
            background-color: #f5f5f5;
          }
          
          .print-container {
            width: 21cm;
            margin: 0 auto;
            background-color: white;
            padding: 20px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
          }
        }
        
        .print-header {
          text-align: center;
          margin-bottom: 30px;
          padding-bottom: 20px;
          border-bottom: 2px solid #3498db;
        }
        
        .print-title {
          font-size: 24pt;
          color: #2c3e50;
          margin-bottom: 10px;
        }
        
        .print-meta {
          color: #666;
          font-size: 12pt;
        }
      </style>
    </head>
    <body>
      <div class="print-container">
        <div class="print-header">
          <div class="print-meta">
            <p>${new Date().toLocaleDateString()} ${new Date().toLocaleTimeString()}（共 ${
              this.questionCards.length
            } 题）</p>
          </div>
        </div>
        ${printContent}
      </div>
    </body>
    </html>
  `;

      printWindow.document.write(printHtml);
      printWindow.document.close();

      // 等待内容加载完成后打印
      printWindow.onload = () => {
        printWindow.print();
        printWindow.onafterprint = () => {
          printWindow.close();
        };
      };
    },

    // 生成分组表格形式的打印内容
    generateGroupedPrintContent() {
      let content = "";
      const maxPerPage = 18; // 每页最多18个分组

      this.groupedQuestionCards.forEach((group, groupIndex) => {
        if (groupIndex % maxPerPage === 0) {
          if (groupIndex > 0) {
            content += '<div class="page-break"></div>';
          }
        }

        // 添加分组标题
        content += `
      <div class="group-section">
        <div class="group-header">
          第${groupIndex + 1}组：${group.user} - ${group.subject} - ${
            group.subClass
          }
          （共 ${group.cards.length} 题）
        </div>
        <table class="print-table">
          <thead>
            <tr>
              <th width="8%">题号</th>
              <th width="46%">题目</th>
              <th width="46%">答案与解析</th>
            </tr>
          </thead>
          <tbody>
    `;

        // 添加该分组下的题目
        group.cards.forEach((card) => {
          // 处理题目HTML内容，保持基本样式
          const processHtmlContent = (html) => {
            if (!html) return "";

            // 创建一个临时div来解析HTML，保持基本样式
            const tempDiv = document.createElement("div");
            tempDiv.innerHTML = html;

            // 处理图片
            const images = tempDiv.querySelectorAll("img");
            images.forEach((img) => {
              img.style.maxWidth = "100%";
              img.style.maxHeight = "320px";
              img.style.display = "block";
              img.style.margin = "5px 0";
            });

            return tempDiv.innerHTML;
          };

          const questionContent = processHtmlContent(card.question);
          const answerContent = processHtmlContent(card.answer);
          const correctContent = processHtmlContent(card.correctIdea);
          content += `
        <tr>
          <td class="text-center">${card.id}</td>
          <td class="question-content">${questionContent || "无题目内容"}</td>
          <td class="answer-content">
            <div>
              ${answerContent || ""} 
            </div>
            <div>
              ${correctContent || ""}
            </div>
           </td>
        </tr>
      `;
        });

        content += `
          </tbody>
        </table>
      </div>
    `;
      });

      return content;
    },

    toggleCardGroup(groupKey) {
      // 创建新的 Set 实例以确保响应式更新
      const newSet = new Set(this.expandedCardGroups);

      if (newSet.has(groupKey)) {
        newSet.delete(groupKey);
      } else {
        newSet.add(groupKey);
      }

      // 赋值新的 Set 来触发响应式更新
      this.expandedCardGroups = newSet;
    },

    // 检查分组是否展开
    isGroupExpanded(groupKey) {
      return this.expandedCardGroups.has(groupKey);
    },

    // 展开所有分组
    expandAllGroups() {
      this.groupedQuestionCards.forEach((group) => {
        this.expandedCardGroups.add(group.key);
      });
    },

    // 收起所有分组
    collapseAllGroups() {
      this.expandedCardGroups.clear();
    },

    applyTestFilter() {
      this.testAllList = [...this.questionCards];
      this.testLength = this.testAllList.length;
      this.currentTestIndex = 0;
      this.showAnswer = false;
      this.testResult = null;
      this.testRound = 1;
      this.wrongNum = 0;
      this.roundDone = false;
      this.isReview = false;
      this.filteredTestMistaker = this.testAllList.slice(0, this.groupNumber);
    },
    toggleReadingCards() {
      if (this.isReadingCard) {
        this.stopReadingCards();
      } else {
        if (this.currentReadingCardIndex < 0) this.currentReadingCardIndex = 0;
        if (this.currentReadingCardIndex >= this.questionCards.length)
          this.currentReadingCardIndex = this.questionCards.length - 1;
        this.startReadingCards();
        this.switchView("readingCard");
      }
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
        window._hmt.push(["_trackPageview", "/mistakeBook"]);
      }
    },

    // 修改开始朗读题卡方法
    startReadingCards() {
      if (this.questionCards.length === 0) {
        alert("没有可朗读的题卡！");
        return;
      }
      this.isReadingCard = true;
      this.speechState.isPaused = false;
      this.speechState.isSpeaking = true;
      this.readCurrentCard();
    },

    // 修改朗读当前题卡方法
    readCurrentCard() {
      if (
        !this.isReadingCard ||
        this.currentReadingCardIndex < 0 ||
        this.currentReadingCardIndex >= this.questionCards.length
      ) {
        console.log("停止朗读条件触发");
        this.stopReadingCards();
        return;
      }

      const card = this.currentReadingCard;
      if (!card) return;

      // 构建朗读文本 - 先只朗读题目
      let textToRead = `题号：${card.id}。。。。。。。。`;

      // 题目文本（去除HTML标签）
      if (card.question) {
        const tempDiv = document.createElement("div");
        tempDiv.innerHTML = card.question;
        const questionText = tempDiv.textContent || tempDiv.innerText || "";
        textToRead += `题目：${questionText}。。。。。。。`;
      }

      // 更新当前朗读文本
      this.currentReadingCardText = textToRead
        ?.split("。。。。。。。。")[1]
        .replaceAll("。。。。。。。", "\n");
      textToRead = textToRead.replace(/<[^>]*>/g, "");
      const utterance = new SpeechSynthesisUtterance(textToRead);
      utterance.lang = "zh-CN";
      utterance.rate = 0.9;

      // 保存当前utterance的引用
      this.currentUtterance = utterance;

      // 添加语音状态监听
      utterance.onstart = () => {
        this.speechState.isSpeaking = true;
        this.speechState.isPaused = false;
      };

      utterance.onpause = () => {
        this.speechState.isPaused = true;
        this.speechState.isSpeaking = false;
      };

      utterance.onresume = () => {
        this.speechState.isPaused = false;
        this.speechState.isSpeaking = true;
      };

      utterance.onend = () => {
        this.speechState.isSpeaking = false;
        this.speechState.isPaused = false;

        // 如果启用了自动暂停，则暂停朗读并等待点击
        if (this.autoPauseAfterReading) {
          this.isWaitingForClick = true;
          // 添加点击监听器继续朗读答案部分
          this.addContinueClickListener("answer");
        } else {
          // 原来的逻辑：继续朗读答案部分
          this.readAnswerPart();
        }
      };

      utterance.onerror = (event) => {
        console.log("朗读出错:", event);
        this.speechState.isSpeaking = false;
        this.speechState.isPaused = false;
        this.isWaitingForClick = false;
        this.removeContinueClickListener();
        if (this.isReadingCard) {
          this.stopReadingCards();
        }
      };

      window.speechSynthesis.speak(utterance);
    },
    // 新增：朗读答案部分的方法
    readAnswerPart() {
      const card = this.currentReadingCard;
      if (!card) return;

      // 构建答案部分朗读文本
      let answerTextToRead = "";

      // 答案文本（去除HTML标签）
      if (card.answer) {
        const tempDiv = document.createElement("div");
        tempDiv.innerHTML = card.answer;
        const answerText = tempDiv.textContent || tempDiv.innerText || "";
        answerTextToRead += `答案：${answerText}。。。。。。。`;
      }

      // 解析
      if (card.correctIdea) {
        const tempDiv = document.createElement("div");
        tempDiv.innerHTML = card.correctIdea;
        const correctIdeaText = tempDiv.textContent || tempDiv.innerText || "";
        answerTextToRead += `解析：${correctIdeaText}`;
      }
      // 如果没有答案内容，直接进入下一题
      if (!answerTextToRead.trim()) {
        this.moveToNextCard();
        return;
      }

      // 更新当前朗读文本
      this.currentReadingCardText +=
        "\n" + answerTextToRead.replace("。。。。。。。", "\n");
      answerTextToRead = answerTextToRead.replace(/<[^>]*>/g, "");
      const utterance = new SpeechSynthesisUtterance(answerTextToRead);
      utterance.lang = "zh-CN";
      utterance.rate = 0.9;

      this.currentUtterance = utterance;

      utterance.onstart = () => {
        this.speechState.isSpeaking = true;
        this.speechState.isPaused = false;
      };

      utterance.onpause = () => {
        this.speechState.isPaused = true;
        this.speechState.isSpeaking = false;
      };

      utterance.onresume = () => {
        this.speechState.isPaused = false;
        this.speechState.isSpeaking = true;
      };

      utterance.onend = () => {
        this.speechState.isSpeaking = false;
        this.speechState.isPaused = false;

        // 如果启用了自动暂停，则暂停朗读并等待点击
        if (this.autoPauseAfterReading) {
          this.isWaitingForClick = true;
          // 添加点击监听器继续下一题
          this.addContinueClickListener("next");
        } else {
          // 原来的逻辑：延迟1秒后朗读下一题
          this.moveToNextCard();
        }
      };

      utterance.onerror = (event) => {
        console.log("朗读答案部分出错:", event);
        this.speechState.isSpeaking = false;
        this.speechState.isPaused = false;
        this.isWaitingForClick = false;
        this.removeContinueClickListener();
        if (this.isReadingCard) {
          this.stopReadingCards();
        }
      };
      window.speechSynthesis.speak(utterance);
    },

    // 新增：移动到下一题的方法
    moveToNextCard() {
      setTimeout(() => {
        this.currentReadingCardIndex++;
        if (this.currentReadingCardIndex < this.questionCards.length) {
          this.readCurrentCard();
        } else {
          this.stopReadingCards();
          alert("题卡朗读完成！");
        }
      }, 1000);
    },

    addContinueClickListener(type) {
      this.continueClickListener = () => {
        if (this.isWaitingForClick && this.isReadingCard) {
          this.continueReading(type);
        }
      };
      document.addEventListener("click", this.continueClickListener);
    },

    removeContinueClickListener() {
      if (this.continueClickListener) {
        document.removeEventListener("click", this.continueClickListener);
        this.continueClickListener = null;
      }
    },

    // 新增：继续朗读下一题
    continueReading(type) {
      this.isWaitingForClick = false;
      this.removeContinueClickListener();

      if (type === "answer") {
        // 继续朗读答案部分
        this.readAnswerPart();
      } else if (type === "next") {
        // 继续下一题
        this.moveToNextCard();
      }
    },

    // 修改停止朗读题卡方法，清理监听器
    stopReadingCards() {
      this.isWaitingForClick = false;
      this.removeContinueClickListener();
      if (this.currentUtterance) {
        this.currentUtterance.onerror = null;
        this.currentUtterance.onend = null;
        this.currentUtterance = null;
      }
      window.speechSynthesis.cancel();
      this.isReadingCard = false;
      this.speechState.isPaused = false;
      this.speechState.isSpeaking = false;
    },

    editHaveDo(x) {
      if (this.newV == "" || this.oldV == "") return;
      if (x == 1) {
        this.mistaker.forEach((item) => {
          if (item.user === this.oldV) {
            item.user = this.newV;
          }
        });
        this.finalCheatSheet.forEach((item) => {
          if (item.user === this.oldV) {
            item.user = this.newV;
          }
        });
      } else if (x == 2) {
        this.mistaker.forEach((item) => {
          if (item.subject === this.oldV) {
            item.subject = this.newV;
          }
        });
        this.finalCheatSheet.forEach((item) => {
          if (item.subject === this.oldV) {
            item.subject = this.newV;
          }
        });
        this.finalQuestionTypeSummary.forEach((item) => {
          if (item.subject === this.oldV) {
            item.subject = this.newV;
          }
        });
        this.taskList.forEach((item) => {
          if (item.subject === this.oldV) {
            item.subject = this.newV;
          }
        });
      } else if (x == 3) {
        this.mistaker.forEach((item) => {
          if (item.subClass === this.oldV) {
            item.subClass = this.newV;
          }
        });

        this.finalQuestionTypeSummary.forEach((item) => {
          if (item.subClass === this.oldV) {
            item.subClass = this.newV;
          }
        });
        this.taskList.forEach((item) => {
          if (item.subClass === this.oldV) {
            item.subClass = this.newV;
          }
        });
      } else if (x == 4) {
        // 试卷标签重命名：空格分隔多值，逐 token 替换并去重
        const oldTag = String(this.oldV || "").trim();
        const newTag = String(this.newV || "").trim();
        if (!oldTag || !newTag) {
          this.editHaveNow = 0;
          return;
        }
        const replace = (target, field) => {
          const tokens = String(target[field] || "")
            .trim()
            .split(/\s+/)
            .filter(Boolean);
          if (!tokens.includes(oldTag)) return;
          const next = [
            ...new Set(tokens.map((t) => (t === oldTag ? newTag : t))),
          ];
          this.$set(target, field, next.join(" "));
        };
        this.mistaker.forEach((item) => replace(item, "paperTags"));
        (this.paperAddForm?.originalImgUrls || []).forEach((paper) =>
          replace(paper, "paperTags")
        );
        [this.form, this.testFilterForm, this.filterForm, this.paperFilterForm]
          .filter(Boolean)
          .forEach((form) => replace(form, "paperTags"));
      }
      this.editHaveNow = 0;
    },

    lastCurrentCard() {
      if (this.isReadingCard) {
        // 先移除当前utterance的事件监听器，避免触发onerror
        if (this.currentUtterance) {
          this.currentUtterance.onerror = null;
          this.currentUtterance.onend = null;
        }

        window.speechSynthesis.cancel();
        this.speechState.isSpeaking = false;
        this.speechState.isPaused = false;

        this.currentReadingCardIndex--;
        if (this.currentReadingCardIndex > -1) {
          console.log("跳过到上一题");
          this.readCurrentCard();
        } else {
          this.stopReadingCards();
          alert("题卡朗读完成！");
        }
      } else if (this.currentReadingCardIndex > 1) {
        this.currentReadingCardIndex--;
        this.getText1();
      }
    },
    ex(x) {
      if (!x) return x;
      let xx = x
        .replace(/<\/p><p>/g, "</p><br><p>")
        .replace(/<p>/g, "<p style='margin: 0'>")
        .replace(/<img\b([^>]*)>/gi, (match, attrs) => {
          // 合并到已有 style 中，避免重复 style 属性导致编辑器设置的图片宽高被浏览器丢弃
          const stylePattern = /\sstyle\s*=\s*(["'])([\s\S]*?)\1/i;
          let out;
          if (!stylePattern.test(attrs)) {
            out = `<img style='vertical-align: middle'${attrs}>`;
          } else {
            const mergedAttrs = attrs.replace(
              stylePattern,
              (styleAttr, quote, value) =>
                ` style=${quote}vertical-align: middle;${
                  value ? " " + value : ""
                }${quote}`
            );
            out = `<img${mergedAttrs}>`;
          }
          // 图片懒加载：富文本里全是内嵌 base64 大图，视口外图片延后解码可明显
          // 降低打开时的内存与卡顿。仅在尚未声明时注入，不覆盖编辑器已有设置。
          if (!/\sloading\s*=/i.test(out)) {
            out = out.replace(
              /^<img\b/i,
              '<img loading="lazy" decoding="async"'
            );
          }
          return out;
        })
        .replace(/##(\d+)##/g, (match, num) => {
          return `<a class="link-tag" style="color:#409eff;cursor:pointer;text-decoration:underline dashed;" data-id="${num}">题号${num}</a>`;
        });

      const regex = /[＊*]{2}([^＊*]+)[＊*]{2}/g;
      if (this.dtShowAllBlanks) {
        return xx.replace(regex, (match, answer) => {
          return `<span class="dt-blank dt-blank-show">${answer}</span>`;
        });
      }
      return xx.replace(regex, (match, answer) => {
        return `<span class="dt-blank" onclick="this.classList.toggle('dt-blank-show')">${answer}</span>`;
      });
    },

    // 下一题卡
    skipCurrentCard() {
      if (this.isReadingCard) {
        // 先移除当前utterance的事件监听器，避免触发onerror
        if (this.currentUtterance) {
          this.currentUtterance.onerror = null;
          this.currentUtterance.onend = null;
        }

        window.speechSynthesis.cancel();
        this.speechState.isSpeaking = false;
        this.speechState.isPaused = false;

        this.currentReadingCardIndex++;
        if (this.currentReadingCardIndex < this.questionCards.length) {
          console.log("跳过到下一题");
          this.readCurrentCard();
        } else {
          this.stopReadingCards();
          alert("题卡朗读完成！");
        }
      } else if (this.currentReadingCardIndex < this.questionCards.length - 1) {
        this.currentReadingCardIndex++;
        this.getText1();
      }
    },
    openPrintCheatSheetModal() {
      this.showPrintCheatSheetModal = true;
      // 初始化选中状态
      this.selectedCheatSheetIds = [];
      // 准备打印数据
      this.preparePrintData();
    },

    // 准备打印数据
    preparePrintData() {
      this.printCheatSheetData = [];
      this.groupedCheatSheets.forEach((group) => {
        group.items.forEach((item) => {
          const uniqueId = `${group.key}-${item.subject || "no-subject"}`;
          this.printCheatSheetData.push({
            ...item,
            uniqueId: uniqueId,
            groupInfo: `${group.user} - ${group.subject}`,
          });
        });
      });
    },

    changeLevel(x) {
      if (x == 0 && this.form.importantLevel > 0)
        this.form.importantLevel = this.form.importantLevel - 1;
      else if (x == 1 && this.form.importantLevel < 8)
        this.form.importantLevel = this.form.importantLevel + 1;
    },

    // 全选/取消全选
    toggleSelectAllCheatSheets() {
      if (
        this.selectedCheatSheetIds.length === this.printCheatSheetData.length
      ) {
        this.selectedCheatSheetIds = [];
      } else {
        this.selectedCheatSheetIds = this.printCheatSheetData.map(
          (item) => item.uniqueId
        );
      }
    },

    handleLinkClick(e) {
      const el = e.target.closest(".link-tag");
      if (!el) return;
      const id = el.dataset.id;
      this.openLink(id);
    },

    openLink(id) {
      this.showItem = this.mistaker.find((item) => item.id == id);
      if (!this.showItem) alert("未在错题本中找到此题号！");
    },
    switchQ(index) {
      let value = this.showQ[index] == 1 ? 0 : 1;
      this.$set(this.showQ, index, value); // ✅ Vue 能监听
    },
    // 在 methods 中添加以下方法
    handleCheckboxClick(uniqueId, event) {
      // 阻止事件冒泡到父元素
      event.stopPropagation();
      this.toggleCheatSheetSelection(uniqueId);
    },

    editHave(x) {
      this.editHaveNow = x;
    },

    handleCheatSheetItemClick(uniqueId, event) {
      // 检查点击的是否是复选框或复选框标签
      if (
        event.target.type === "checkbox" ||
        event.target.classList.contains("cheatsheet-checkbox") ||
        event.target.classList.contains("checkmark")
      ) {
        return; // 如果是复选框相关元素，不处理
      }
      this.toggleCheatSheetSelection(uniqueId);
    },

    // 修改现有的 toggleCheatSheetSelection 方法
    toggleCheatSheetSelection(uniqueId) {
      const index = this.selectedCheatSheetIds.indexOf(uniqueId);
      if (index > -1) {
        this.selectedCheatSheetIds.splice(index, 1);
      } else {
        this.selectedCheatSheetIds.push(uniqueId);
      }
    },

    // 打印选中的CheatSheet
    printSelectedCheatSheets() {
      if (this.selectedCheatSheetIds.length === 0) {
        alert("请至少选择一项要打印的CheatSheet！");
        return;
      }

      const selectedItems = this.printCheatSheetData.filter((item) =>
        this.selectedCheatSheetIds.includes(item.uniqueId)
      );

      this.generateCheatSheetPrintContent(selectedItems);
    },

    saveFilterForm(form) {
      if (!this.user) return;
      localStorage.setItem(
        this.user.username + "filterForm",
        JSON.stringify(form)
      );
    },
    saveTestFilterForm(form) {
      if (!this.user) return;
      localStorage.setItem(
        this.user.username + "testFilterForm",
        JSON.stringify(form)
      );
    },

    loadTestFilterForm() {
      const defaultForm = {
        keyword: "",
        user: "",
        subject: "",
        paperTags: "",
        lastWrong: false,
        excludeTodayTested: true,
        excludeFiveCorrect: false,
        lessThan1: false,
        allowInterval: true,
        fav: false,
        specialIL: false,
        importantLevel: 0,
      };
      if (!this.user) return defaultForm;

      try {
        const saved = localStorage.getItem(
          this.user.username + "testFilterForm"
        );
        if (saved) {
          return { ...defaultForm, ...JSON.parse(saved) };
        }
      } catch (e) {
        console.error("读取筛选条件失败", e);
      }
      return defaultForm;
    },

    loadFilterForm() {
      let defaultForm = {
        id: "",
        user: "",
        startDate: "",
        endDate: "",
        subject: "",
        keyword: "",
        paperTags: "",
        fav: false,
        hasCards: true,
        specialIL: false,
        importantLevel: 0,
      };
      if (!this.user) return defaultForm;

      try {
        const saved = localStorage.getItem(this.user.username + "filterForm");
        if (saved) {
          return { ...defaultForm, ...JSON.parse(saved) };
        }
      } catch (e) {
        console.error("读取筛选条件失败", e);
      }
      return defaultForm;
    },
    generateCheatSheetPrintContent(selectedItems) {
      const printWindow = window.open("", "_blank");

      let printContent = `
      <!DOCTYPE html>
      <html>
      <head>
        <title>CheatSheet打印</title>
        <meta charset="utf-8">
        <style>
          @media print {
            @page {
              size: A4 portrait;
              margin: 1cm;
            }
            
            body {
              font-family: 'SimSun', serif;
              font-size: 12pt;
              line-height: 1.6;
              margin: 0;
              padding: 0;
            }
            
            .print-container {
              width: 100%;
            }
            
            .cheatsheet-item {
              break-inside: avoid;
              margin-bottom: 20px;
              page-break-inside: avoid;
              padding: 15px;
              border: 1px solid #ddd;
              border-radius: 6px;
            }
            
            .group-header {
              background-color: #f0f0f0;
              padding: 8px 12px;
              font-weight: bold;
              margin-bottom: 10px;
              border-radius: 4px;
            }
            
            .cheatsheet-content {
              line-height: 1.8;
            }
            
            .cheatsheet-content img {
              max-width: 100%;
              height: auto;
              margin: 5px 0;
            }
            
            .page-break {
              page-break-after: always;
            }
            
            .print-header {
              text-align: center;
              margin-bottom: 30px;
              padding-bottom: 20px;
              border-bottom: 2px solid #3498db;
            }
            
            .print-title {
              font-size: 24pt;
              color: #2c3e50;
              margin-bottom: 10px;
            }
            
            .print-meta {
              color: #666;
              font-size: 12pt;
            }
          }
          
          @media screen {
            body {
              font-family: Arial, sans-serif;
              padding: 20px;
              background-color: #f5f5f5;
            }
            
            .print-container {
              width: 21cm;
              margin: 0 auto;
              background-color: white;
              padding: 20px;
              box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            }
          }
          .cheatsheet-content strong {
            font-weight: bold;
          }
          
          .cheatsheet-content em {
            font-style: italic;
          }
          
          .cheatsheet-content u {
            text-decoration: underline;
          }
          
          .cheatsheet-content p {
            margin: 5px 0;
          }
        </style>
      </head>
      <body>
        <div class="print-container">
          <div class="print-header">
            <div class="print-title">CheatSheet速记要点 ${new Date().toLocaleDateString()}</div>
          </div>
    `;

      selectedItems.forEach((item, index) => {
        if (index > 0 && index % 3 === 0) {
          printContent += '<div class="page-break"></div>';
        }

        printContent += `
        <div class="cheatsheet-item">
          <div class="group-header">${item.groupInfo}</div>
          <div class="cheatsheet-content">
            ${item.cheatSheet || "暂无内容"}
          </div>
        </div>
      `;
      });

      printContent += `
        </div>
      </body>
      </html>
    `;

      printWindow.document.write(printContent);
      printWindow.document.close();

      // 等待内容加载完成后打印
      printWindow.onload = () => {
        printWindow.print();
        printWindow.onafterprint = () => {
          printWindow.close();
        };
      };
    },

    // 关闭打印模态框
    closePrintCheatSheetModal() {
      this.showPrintCheatSheetModal = false;
      this.selectedCheatSheetIds = [];
    },

    registerCustomMenu() {
      if (this.hasRegisteredMenu) {
        return;
      }
      const vm = this;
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

      class MyImageEditMenu {
        constructor() {
          this.title = "编辑";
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
          vm.openWangeditorImageCrop(editor);
        }
      }

      try {
        Boot.registerMenu({
          key: "myImageEdit",
          factory() {
            return new MyImageEditMenu();
          },
        });
      } catch (error) {
        if (!error.message.includes("Duplicated key")) {
          console.error("注册myImageEdit菜单失败:", error);
        }
      }
    },

    openWangeditorImageCrop(editor) {
      if (!editor) return;
      const node = DomEditor.getSelectedNodeByType(editor, "image");
      if (!node) return;
      const path = DomEditor.findPath(editor, node);
      if (!path) return;
      this._editorImageTarget = { editor, path };
      this.toCropOriginalImage(12, node.src, 0);
    },

    replaceWangeditorImage(dataUrl) {
      const target = this._editorImageTarget;
      this._editorImageTarget = null;
      if (!target || !target.editor) return;
      try {
        SlateTransforms.setNodes(
          target.editor,
          { src: dataUrl },
          { at: target.path }
        );
      } catch (error) {
        console.error("替换编辑器图片失败:", error);
      }
    },

    async checkUpdate(options) {
      // mobileMode：移动端走“有更新才提示”，且服务器连不上时给出明确提示。
      // 电脑端不传参（mobileMode=false），原有行为保持完全不变。
      const mobileMode = !!(options && options.mobile);
      if (!this.user) return;
      try {
        const file = await api.fetch(
          "/files/!PDJ/user-" + this.user.username + "/"
        );
        // 移动端：离线/异常响应（fetchURL 降级）不会带 items，视为无法连接服务器
        if (mobileMode && (!file || !Array.isArray(file.items))) {
          this.warnServerUnavailableForMobile();
          return;
        }
        const mistakeItem = file?.items?.find(
          (i) => i.name === "mistakebook.json"
        );
        // 服务器上还没有错题本文件时，不做任何下载提示
        if (!mistakeItem) return;
        const lastTime = await api.fetch(
          "/files/!PDJ/user-" +
            this.user.username +
            "/Repeater-backup/mbModifiedTime.txt"
        );
        const sizeb = mistakeItem.size || 0;
        const size = Math.round((sizeb / (1024 * 1024)) * 100) / 100; // 结果：115.74
        if (lastTime) this.serverModifiedTime = Number(lastTime.content);
        if (this.serverModifiedTime < 1) return;
        this.lastModifiedTime =
          Number(
            window.localStorage.getItem(this.user.username + "lastSaved")
          ) || 0;
        if (this.serverModifiedTime > this.lastModifiedTime) {
          const message = mobileMode
            ? "服务器上的错题本比浏览器缓存中的更新，是否下载？移动网络请注意流量！文件大小：" +
              size +
              "MB，点击“取消”将继续使用缓存中的错题本（其中未上传的修改会保留）。\n\n提示：移动端已禁用自动同步，使用后请记得点击工具栏的云上传按钮手动上传到服务器。"
            : "服务器上的错题本与缓存中的错题本内容有差别，是否下载？移动网络请注意流量！文件大小：" +
              size +
              "MB，点击'取消'将继续使用缓存中的错题本。";
          if (confirm(message)) {
            this.readFromServer();
          }
        }
      } catch (error) {
        if (error && error.status === 401) {
          this.notifyLoginExpired(true);
          return;
        }
        console.warn("检查服务器错题本更新失败:", error);
        // 只在网络层错误（status 0，即 fetchURL 的 “No connection”）时提示无法连接；
        // 4xx/5xx 说明服务器可达（例如缺 mbModifiedTime.txt 的 404），不误报为断网。
        if (mobileMode && error && error.status === 0) {
          this.warnServerUnavailableForMobile();
        }
      }
    },
    bindImageClick() {
      const handleDocumentClick = (e) => {
        const target = e.target;
        if (target.tagName === "IMG") {
          const isAttachImg =
            target.classList.contains("small-img") ||
            target.closest(".attachment-wrap") ||
            target.closest(".imgs-preview");
          const isInWangEditor = target.closest(".w-e-image-container");
          if (!isAttachImg && !isInWangEditor && target.src) {
            this.openImageViewer(target.src);
          }
        }
      };
      document.removeEventListener("click", this.documentClickHandler);
      this.documentClickHandler = handleDocumentClick;
      document.addEventListener("click", handleDocumentClick);
    },

    toggleTestFilter() {
      this.showTestFilterPanel = !this.showTestFilterPanel;
    },

    // 重置测试筛选
    resetTestFilter() {
      this.testFilterForm = {
        keyword: "",
        user: "",
        subject: "",
        lastWrong: false,
        excludeTodayTested: true,
        excludeFiveCorrect: false,
        lessThan1: false,
        allowInterval: false,
        fav: false,
        specialIL: false,
        importantLevel: 0,
      };
    },

    // 修改开始测试方法，应用筛选
    startTest() {
      this.applyTestFilter();
      this.isTesting = true;
      this.currentView = "test";
      if (this.testAllList.length === 0) {
        setTimeout(() => {
          alert("无待测试题卡！可改变筛选条件重新选择题卡。");
        }, 100);
        return;
      }
    },

    // 单独的事件处理函数（方便移除）
    vHtmlImgClickHandler(e) {
      e.stopPropagation(); // 阻止冒泡到附件容器
      const img = e.target;
      if (img.src) {
        this.openImageViewer(img.src); // 数组参数
      }
    },

    toggleTreeNode(nodePath, nodeType) {
      // 创建新的Set以确保响应式
      const newSet = new Set(this.expandedTreeNodes);

      if (newSet.has(nodePath)) {
        newSet.delete(nodePath);

        // 如果是科目或考点节点被收起，同时收起其所有子节点
        if (nodeType === "subject" || nodeType === "subClass") {
          // 移除所有以该路径开头的子节点
          Array.from(newSet).forEach((path) => {
            if (path.startsWith(nodePath + "|")) {
              newSet.delete(path);
            }
          });
        }
      } else {
        newSet.add(nodePath);
      }

      this.expandedTreeNodes = newSet;

      // 选中该节点
      this.selectedTreePath = nodePath;
    },

    addReview(x, y) {
      if (y == 1) {
        let iR = this.mistaker.find((item) => item.id == x.id);
        if (iR && iR.importantLevel < 8) {
          iR.importantLevel++;
          const a = iR.importantLevel;
          this.showMsg(1, a);
        }
      } else {
        if (x.importantLevel < 8) x.importantLevel++;
        const a = x.importantLevel;
        this.showMsg(1, a);
      }
      this.readFromCache(true);
    },

    mergeItem() {
      if (
        this.form.user.trim() &&
        this.form.subject.trim() &&
        this.form.subClass.trim()
      ) {
        const mergedItem = this.mistaker.find(
          (item) =>
            item.user == this.form.user.trim() &&
            item.subject == this.form.subject.trim() &&
            item.subClass == this.form.subClass.trim()
        );
        if (mergedItem) {
          this.cancelNow();
          setTimeout(() => {
            this.editError(mergedItem, 5);
          }, 100);
        } else {
          alert("未找到可以汇总合并的已有题目！");
          return;
        }
      } else {
        alert("请先填写完整用户、科目、考点");
        return;
      }
    },

    selectTreeNode(nodePath) {
      this.selectedTreePath = nodePath;
    },

    isTreeNodeExpanded(nodePath) {
      return this.expandedTreeNodes.has(nodePath);
    },
    toggleCardExpand(cardId) {
      const newSet = new Set(this.expandedCardIds);

      if (newSet.has(cardId)) {
        newSet.delete(cardId);
      } else {
        newSet.add(cardId);
      }
      this.expandedCardIds = newSet;
    },

    expandAllTreeNodes() {
      const newSet = new Set();
      this.treeNavigationData.forEach((subject) => {
        newSet.add(subject.name);
        subject.children.forEach((subClass) => {
          const subClassPath = `${subject.name}|${subClass.name}`;
          newSet.add(subClassPath);
        });
      });

      this.expandedTreeNodes = newSet;
    },

    collapseAllTreeNodes() {
      this.expandedTreeNodes = new Set();
    },

    unbindImageClick() {
      // 移除document上的事件监听器
      if (this.documentClickHandler) {
        document.removeEventListener("click", this.documentClickHandler);
        this.documentClickHandler = null;
      }
      // 清理旧的imageListeners（兼容旧代码）
      this.imageListeners.forEach((item) => {
        item.el.removeEventListener("click", item.handler);
        delete item.el.dataset.clickBound;
      });
      this.imageListeners = [];
    },

    toggleQuestionTypeSummaryFilter() {
      this.isQuestionTypeSummaryFilterOpen =
        !this.isQuestionTypeSummaryFilterOpen;
    },

    handleQuestionTypeSummaryFilter() {
      const start = this.questionTypeSummaryFilterForm.importantLevelStart;
      const end = this.questionTypeSummaryFilterForm.importantLevelEnd;

      if (
        (start && (start < 0 || start > 8)) ||
        (end && (end < 0 || end > 8))
      ) {
        alert("掌握程度只能输入0-8之间的数字！");
        return;
      }

      if (start && end && start > end) {
        alert("掌握程度最低值不能大于最高值！");
        return;
      }

      // 计算属性会自动更新，这里不需要额外操作
      if (
        Object.keys(this.questionTypeMapFiltered).length === 0 &&
        Object.keys(this.questionTypeMap).length > 0
      ) {
        alert("未找到符合条件的考点总结！");
      }
    },

    // 新增：重置考点总结筛选
    resetQuestionTypeSummaryFilter() {
      this.questionTypeSummaryFilterForm = {
        keyword: "",
        importantLevelStart: 0,
        importantLevelEnd: 8,
      };
    },
    openAddTaskModal() {
      this.isEditingTask = false;
      this.editingTaskIndex = -1;
      this.taskForm = {
        subject: "",
        subClass: "",
        improveMethod: "",
      };
      this.taskFormErrors = {
        subject: "",
        subClass: "",
      };
      this.showTaskModal = true;
    },

    // 检查并清空不在候选列表中的字段值
    checkAndClearFields1() {
      // 检查考点：如果科目改变且当前考点值不在新科目的考点列表中，则清空考点
      if (this.form.subject?.trim() && this.form.subClass?.trim()) {
        const currentSubClass = this.form.subClass.trim();
        const isSubClassValid = this.uniqueSubClasses.includes(currentSubClass);

        if (!isSubClassValid) {
          this.form.subClass = "";
        }
      }
      this.getTaskListItem();
    },
    // 检查并清空不在候选列表中的字段值
    checkAndClearFields2() {
      this.getTaskListItem();
    },

    getQuestionTypeSummaryIndex(questionType) {
      const questionTypeKeys = this.questionTypeMapFiltered.map(
        (item) => item.key
      );
      return questionTypeKeys.indexOf(questionType);
    },

    openAddSubjectSummaryModal() {
      this.isEditingSubjectSummary = false;
      this.form.title = "";
      this.form.subjectSummary = "";
      this.form.subjectImgUrls = [];
      this.showSubjectSummaryModal = true;
    },

    editCheatSheet(b, c) {
      let cs = this.finalCheatSheet.find((item) => {
        if (item.user == b && item.subject == c) return true;
        else return false;
      });
      if (cs) {
        this.form.subject = cs.subject;
        this.form.user = cs.user;
        this.form.cheatSheet = cs.cheatSheet;
      } else {
        this.form.subject = c;
        this.form.user = b;
        this.form.cheatSheet = "";
      }
      if (this.currentView !== "add") this.showCSModal = true;
    },

    editCheatSheet1(b, c) {
      let cs = this.finalCheatSheet.find((item) => {
        if (item.user == b && item.subject == c) return true;
        else return false;
      });
      if (cs) {
        this.form.subject = cs.subject;
        this.form.user = cs.user;
        this.form.cheatSheet = cs.cheatSheet;
      } else {
        this.form.subject = c;
        this.form.user = b;
        this.form.cheatSheet = "";
      }
    },

    editSubjectSummary(index) {
      this.isEditingSubjectSummary = true;
      this.form.index = index;
      this.form.title = this.finalSubjectSummary[index].title;
      this.form.subjectSummary = this.finalSubjectSummary[index].subjectSummary;
      this.form.subjectImgUrls = this.finalSubjectSummary[index].subjectImgUrls;
      this.showSubjectSummaryModal = true;
    },
    expandAllCardGroups() {
      this.isAllCardGroupsExpanded = true;
      this.groupedQuestionCards.forEach((group) => {
        this.expandedCardGroups.add(group.key);
      });
    },

    // 新增：收起所有题卡分组
    collapseAllCardGroups() {
      this.isAllCardGroupsExpanded = false;
      this.expandedCardGroups.clear();
    },

    // 新增：计算属性，判断是否所有分组都已展开

    startReadingQuestionTypeSummary(index) {
      // 如果正在朗读则先停止
      if (this.isReadingQuestionTypeSummary) {
        this.stopReadingQuestionTypeSummary();
      }

      this.isReadingQuestionTypeSummary = true;
      this.currentReadingQuestionTypeIndex = index;
      this.readQuestionTypeSummaryItem(index);
    },

    // 新增：停止朗读考点总结
    stopReadingQuestionTypeSummary() {
      window.speechSynthesis.cancel();
      this.isReadingQuestionTypeSummary = false;
      this.currentReadingQuestionTypeIndex = -1;
    },

    // 新增：朗读指定索引的考点总结
    readQuestionTypeSummaryItem(index) {
      // 检查索引是否有效
      const questionTypeKeys = Object.keys(this.questionTypeMapFiltered);
      if (index < 0 || index >= questionTypeKeys.length) {
        this.isReadingQuestionTypeSummary = false;
        this.currentReadingQuestionTypeIndex = -1;
        return;
      }

      const summaryItem = this.questionTypeMapFiltered[index];
      const questionType = summaryItem ? summaryItem.key : "";
      const summaryData = summaryItem ? summaryItem.value : null;

      // 构建要朗读的文本内容
      let textToRead = `考点：${questionType.replaceAll("►", "-")}。`;

      if (summaryData && summaryData.summary && summaryData.summary.trim()) {
        // 去除HTML标签，只朗读文本内容
        const div = document.createElement("div");
        div.innerHTML = summaryData.summary;
        const plainText = div.textContent || div.innerText || "";
        textToRead += `总结要点：${plainText}。`;
      } else {
        textToRead += "暂无总结内容。";
      }

      textToRead = textToRead.replace(/<[^>]*>/g, "");
      const utterance = new SpeechSynthesisUtterance(textToRead);
      // 设置语音属性
      utterance.lang = "zh-CN";
      utterance.rate = 0.9; // 语速稍慢便于听清楚

      // 朗读结束时触发
      utterance.onend = () => {
        // 自动朗读下一题
        this.currentReadingQuestionTypeIndex++;
        this.readQuestionTypeSummaryItem(this.currentReadingQuestionTypeIndex);
      };

      // 朗读出错时停止
      utterance.onerror = () => {
        this.isReadingQuestionTypeSummary = false;
        this.currentReadingQuestionTypeIndex = -1;
      };

      // 开始朗读
      window.speechSynthesis.speak(utterance);
    },

    // 修改：停止所有朗读（包括错题列表和考点总结）
    stopReading() {
      window.speechSynthesis.cancel();
      this.isReading = false;
      this.currentReadingIndex = -1;
      this.isReadingQuestionTypeSummary = false;
      this.currentReadingQuestionTypeIndex = -1;
    },

    deleteSubjectSummary(index) {
      if (!confirm(`确定要删除吗？此操作不可恢复！`)) {
        return;
      }

      // 从finalSubjectSummary中删除
      this.finalSubjectSummary.splice(index, 1);

      alert("项目删除成功！");
    },
    // 打开编辑任务弹窗
    editTask(task, index) {
      this.isEditingTask = true;
      this.editingTaskIndex = index;
      this.taskForm = {
        subject: task.subject || "",
        subClass: task.subClass || "",
        improveMethod: task.improveMethod || "",
      };
      this.taskFormErrors = {
        subject: "",
        subClass: "",
      };
      this.showTaskModal = true;
    },

    // 关闭任务弹窗
    closeTaskModal() {
      this.showTaskModal = false;
      this.taskFormErrors = {
        subject: "",
        subClass: "",
      };
    },
    toggleQuestionTypeSummaryGroup(questionType) {
      this.$set(
        this.questionTypeSummaryCollapsed,
        questionType,
        !this.questionTypeSummaryCollapsed[questionType]
      );
    },

    // 新增：检查考点总结分组是否折叠
    isQuestionTypeSummaryGroupCollapsed(questionType) {
      return this.questionTypeSummaryCollapsed[questionType] === true;
    },

    // 新增：切换考点总结全部展开/收起
    toggleQuestionTypeSummaryExpandAll() {
      this.isQuestionTypeSummaryAllExpanded =
        !this.isQuestionTypeSummaryAllExpanded;

      // 遍历数组中的每个项目，使用 item.key 作为键
      this.questionTypeMapFiltered.forEach((item) => {
        this.$set(
          this.questionTypeSummaryCollapsed,
          item.key,
          !this.isQuestionTypeSummaryAllExpanded
        );
      });
    },
    // 验证任务表单
    validateTaskForm() {
      let isValid = true;
      this.taskFormErrors = {
        subject: "",
        subClass: "",
      };

      if (!this.taskForm.subject?.trim()) {
        this.taskFormErrors.subject = "科目为必填项";
        isValid = false;
      }

      if (!this.taskForm.subClass?.trim()) {
        this.taskFormErrors.subClass = "考点为必填项";
        isValid = false;
      }

      return isValid;
    },

    // 保存任务
    saveTask() {
      if (!this.validateTaskForm()) {
        return;
      }

      // 检查科目和考点组合是否已存在
      const subject = this.taskForm.subject.trim();
      const subClass = this.taskForm.subClass.trim();

      // 检查是否已存在相同的科目和考点组合
      const existingTask = this.taskList.find(
        (task, index) =>
          task.subject === subject &&
          task.subClass === subClass &&
          (!this.isEditingTask || index !== this.editingTaskIndex)
      );

      if (existingTask) {
        alert("任务已存在，请修改科目或考点");
        return;
      }

      const taskData = {
        subject: subject,
        subClass: subClass,
        improveMethod: this.taskForm.improveMethod.trim(),
        completedToday: false,
        completionHistory1: [],
        completionHistory2: [],
      };
      if (
        this.isEditingTask &&
        this.editingTaskIndex !== -1 &&
        !this.taskForm.improveMethod?.trim()
      ) {
        this.taskList.splice(this.editingTaskIndex, 1);
      } else if (this.isEditingTask && this.editingTaskIndex !== -1) {
        // 编辑现有任务
        this.taskList[this.editingTaskIndex] = taskData;
      } else if (this.taskForm.improveMethod?.trim()) {
        // 添加新任务
        this.taskList.push(taskData);
      }

      this.closeTaskModal();
      alert(this.isEditingTask ? "任务更新成功！" : "任务添加成功！");
    },
    deleteTask(index) {
      if (confirm("确定要删除这个任务吗？此操作不可恢复！")) {
        this.taskList.splice(index, 1);
        alert("任务删除成功！");
      }
    },
    toggleTaskCompletion(task) {
      if (task.completedToday) {
        if (!task.completionHistory1) {
          task.completionHistory1 = [];
        }
        if (!task.completionHistory2) {
          task.completionHistory2 = [];
        }

        if (!task.completionHistory1?.includes(this.todayDate)) {
          task.completionHistory1.push(this.todayDate);
          task.completionHistory1.sort((a, b) => new Date(b) - new Date(a));
        }
        if (!task.completionHistory2?.includes(this.todayDate)) {
          task.completionHistory2.push(this.todayDate);
          task.completionHistory2.sort((a, b) => new Date(b) - new Date(a));
        }
        task.completedToday = false;
      }
    },
    // ==== 日历视图辅助方法 ====
    shiftTaskMonth(delta) {
      const [y, m] = this.currentTaskMonth.split("-").map(Number);
      const d = new Date(y, m - 1 + delta, 1);
      const yy = d.getFullYear();
      const mm = String(d.getMonth() + 1).padStart(2, "0");
      this.currentTaskMonth = `${yy}-${mm}`;
    },
    getTaskMonthDays() {
      const [y, m] = this.currentTaskMonth.split("-").map(Number);
      return new Date(y, m, 0).getDate();
    },
    buildDateForDay(day) {
      const [y, m] = this.currentTaskMonth.split("-").map(Number);
      const dd = String(day).padStart(2, "0");
      return `${y}-${String(m).padStart(2, "0")}-${dd}`;
    },
    isTodayInMonth(day) {
      return this.buildDateForDay(day) === this.todayDate;
    },
    isPastDay(day) {
      return this.buildDateForDay(day) < this.todayDate;
    },
    isFutureDay(day) {
      return this.buildDateForDay(day) > this.todayDate;
    },
    getDayCellClass(task, day) {
      const cls = [];
      if (this.isTodayInMonth(day)) cls.push("today");
      if (this.isPastDay(day)) cls.push("past");
      if (this.isFutureDay(day)) cls.push("future");
      const dateStr = this.buildDateForDay(day);
      const done1 =
        task.completionHistory1 && task.completionHistory1.includes(dateStr);
      const done2 =
        task.completionHistory2 && task.completionHistory2.includes(dateStr);
      if (done1 && done2) {
        cls.push("done", "done-both");
      } else if (done1 || done2) {
        cls.push("done", "done-partial");
      }
      return cls;
    },
    toggleTaskCompletionByDate(task, day, userIndex) {
      const dateStr = this.buildDateForDay(day);
      const key = userIndex === 2 ? "completionHistory2" : "completionHistory1";
      if (!task[key]) {
        task[key] = [];
      }
      if (!task[key].includes(dateStr)) {
        task[key].push(dateStr);
        task[key].sort((a, b) => new Date(b) - new Date(a));
      }
      const allDone =
        task.completionHistory1?.includes(this.todayDate) &&
        task.completionHistory2?.includes(this.todayDate);
      task.completedToday = allDone;
    },
    migrateTaskCompletionHistory() {
      if (!this.taskList) return;
      this.taskList.forEach((task) => {
        if (
          task.completionHistory &&
          (!task.completionHistory1 || task.completionHistory1.length === 0)
        ) {
          task.completionHistory1 = [...task.completionHistory];
        }
        if (!task.completionHistory1) {
          task.completionHistory1 = [];
        }
        if (!task.completionHistory2) {
          task.completionHistory2 = [];
        }
        task.completionHistory1.sort((a, b) => new Date(b) - new Date(a));
        task.completionHistory2.sort((a, b) => new Date(b) - new Date(a));
      });
    },
    migrateQuestionTypeToSubClass() {
      // 旧数据兼容：把题型合并进考点（用 - 分隔），并删除题型字段
      const mergeItem = (item) => {
        const qt = (item.questionType || "").trim();
        if (qt) {
          const sc = (item.subClass || "").trim();
          item.subClass = sc ? `${sc}-${qt}` : qt;
        }
        delete item.questionType;
      };
      (this.mistaker || []).forEach(mergeItem);
      (this.taskList || []).forEach(mergeItem);
      (this.finalQuestionTypeSummary || []).forEach(mergeItem);
      // 题型合并后按 科目+考点 去重，优先保留有总结内容的，其次 dIndex 较大的
      const better = (a, b) => {
        const aHas = !!(a.questionTypeSummary || "").trim();
        const bHas = !!(b.questionTypeSummary || "").trim();
        if (aHas !== bHas) return bHas;
        return (b.dIndex || 0) > (a.dIndex || 0);
      };
      const map = new Map();
      (this.finalQuestionTypeSummary || []).forEach((item) => {
        const key = `${item.subject || ""}►${item.subClass || ""}`;
        const old = map.get(key);
        if (!old || better(old, item)) {
          map.set(key, item);
        }
      });
      this.finalQuestionTypeSummary = [...map.values()];
    },
    resolveOriginalTextHolder(item) {
      // 若该错题的完整试卷是引用，返回实际保存内容的错题
      if (item && item.originalTextRef) {
        const holder = this.mistaker.find((i) => i.id === item.originalTextRef);
        if (holder) return holder;
      }
      return item;
    },
    getOriginalText(item) {
      // 读取完整试卷：多道错题可共享同一张试卷，引用的从持有者处读取
      if (!item) return "";
      return this.resolveOriginalTextHolder(item)?.originalText || "";
    },
    getOriginalAudios(item) {
      // 读取完整试卷的音频：同样从实际保存内容的错题处读取
      if (!item) return [];
      const holder = this.resolveOriginalTextHolder(item);
      return Array.isArray(holder?.originalAudios) ? holder.originalAudios : [];
    },
    // 兼容旧数据：为错题补齐音频字段，保证后续 $set 能触发视图更新
    normalizeAudioFields() {
      (this.mistaker || []).forEach((item) => {
        if (!Array.isArray(item.originalAudios)) {
          this.$set(item, "originalAudios", []);
        }
        if (!Array.isArray(item.questionAudios)) {
          this.$set(item, "questionAudios", []);
        }
      });
    },
    // 试卷去重时把被合并记录的音频并入持有者（按内容去重，避免重复叠加）
    mergeOriginalAudios(holder, item) {
      const incoming = Array.isArray(item.originalAudios)
        ? item.originalAudios
        : [];
      if (incoming.length) {
        const existing = Array.isArray(holder.originalAudios)
          ? holder.originalAudios.slice()
          : [];
        incoming.forEach((clip) => {
          if (!clip) return;
          if (!existing.some((old) => old && old.data === clip.data)) {
            existing.push(clip);
          }
        });
        this.$set(holder, "originalAudios", existing);
      }
      this.$set(item, "originalAudios", []);
    },
    migrateOriginalText() {
      // 完整试卷去重：内容相同的错题共享一份数据，由题号最小的保存内容，
      // 其余置空并用 originalTextRef 指向持有者；修改持有者的试卷会同步到所有引用者
      this.normalizeAudioFields();
      const groups = new Map();
      (this.mistaker || []).forEach((item) => {
        const text = (item.originalText || "").trim();
        if (!text) return;
        if (!groups.has(text)) groups.set(text, []);
        groups.get(text).push(item);
      });
      groups.forEach((list) => {
        if (list.length < 2) return;
        list.sort((a, b) => a.id - b.id);
        const holder = list[0];
        this.$delete(holder, "originalTextRef");
        for (let i = 1; i < list.length; i++) {
          this.$set(list[i], "originalTextRef", holder.id);
          list[i].originalText = "";
          this.mergeOriginalAudios(holder, list[i]);
        }
      });
    },
    dedupeOriginalText(item) {
      // 保存时去重：若已有其他错题保存着相同内容的完整试卷，则改为引用它；
      // 原本引用本题的错题改指向新的持有者
      if (item.originalTextRef) {
        // 已有引用：持有者仍有效则保持引用、清空自身内容
        const refHolder = this.mistaker.find(
          (i) => i.id === item.originalTextRef && !i.originalTextRef
        );
        if (refHolder) {
          this.mergeOriginalAudios(refHolder, item);
          item.originalText = "";
          return;
        }
        // 引用已失效，清除后按独立内容处理
        this.$delete(item, "originalTextRef");
      }
      const text = (item.originalText || "").trim();
      if (!text) return;
      const holder = this.mistaker.find(
        (i) =>
          i.id !== item.id &&
          !i.originalTextRef &&
          (i.originalText || "").trim() === text
      );
      if (holder) {
        this.$set(item, "originalTextRef", holder.id);
        item.originalText = "";
        this.mergeOriginalAudios(holder, item);
        (this.mistaker || []).forEach((i) => {
          if (i.originalTextRef === item.id) i.originalTextRef = holder.id;
        });
      }
    },
    toggleSubjectSummary(index) {
      this.$set(
        this.subjectSummaryExpanded,
        index,
        !this.subjectSummaryExpanded[index]
      );
    },

    isSubjectSummaryExpanded(index) {
      return this.subjectSummaryExpanded[index] !== false;
    },
    expandAllSubjectSummaries() {
      this.finalSubjectSummary.forEach((_, index) => {
        this.$set(this.subjectSummaryExpanded, index, true);
      });
      this.isAllSubjectSummaryExpanded = true;
    },
    collapseAllSubjectSummaries() {
      this.finalSubjectSummary.forEach((_, index) => {
        this.$set(this.subjectSummaryExpanded, index, false);
      });
      this.isAllSubjectSummaryExpanded = false;
    },
    toggleSubjectSummaryExpandAll() {
      if (this.isAllSubjectSummaryExpanded) {
        this.collapseAllSubjectSummaries();
      } else {
        this.expandAllSubjectSummaries();
      }
    },

    uploadFile(x) {
      if (x == 1) this.$refs.questionType.click();
      if (x == 2) this.$refs.subject.click();
      if (x == 4) this.$refs.errorReason.click();
      if (x == 5) this.$refs.similar.click();
    },
    saveNow() {
      if (this.batchAdd) {
        this.batchSave();
        return;
      }
      if (this.showSubjectSummaryModal) this.updateSList();
      else if (this.showQuestionTypeSummaryModal) {
        this.updateQList();
        this.switchView("questionTypeSummary");
      } else if (this.isEditing) {
        this.updateError();
      } else {
        this.saveError();
      }
    },
    batchSave() {
      if (
        !this.form.user?.trim() ||
        !this.form.subject?.trim() ||
        !this.form.subClass?.trim()
      ) {
        alert("用户、科目、考点为必填项，用以分类题目！");
        return;
      }

      const questionArray = this.batchQuestion.split("\n");
      const answerArray = this.batchAnswer.split("\n");
      if (
        questionArray.length != answerArray.length &&
        this.batchAnswer != ""
      ) {
        if (
          !confirm("答案区有内容，但题目数量与题卡题目数量不符，继续存盘吗？")
        ) {
          return;
        }
      }

      let batchNew = [];
      const baseData = {
        addDate: this.form.addDate,
        user: this.form.user?.trim() || "",
        subject: this.form.subject?.trim() || "",
      };

      for (let i = 0; i < questionArray.length; i++) {
        const maxId =
          this.mistaker.length > 0
            ? Math.max(...this.mistaker.map((item) => item.id))
            : 0;
        const newId = maxId + i + 1;

        const newError = {
          id: newId,
          ...baseData,
          subClass: this.form.subClass?.trim() || "",
          errorReasonImgUrls: [],
          trap: "",
          trapDetail: "",
          originalText: "",
          originalImgUrls: [],
          originalAudios: [],
          errorType: "",
          errorReason: "",
          question: questionArray[i],
          answer: answerArray[i] || "",
          questionAudios: [],
          correctIdea: "",
          improveMethod: "",
          similarText: "",
          similarImgUrls: [],
          importantLevel: 0,
        };
        batchNew.push(newError);
      }
      this.mistaker.push(...batchNew);
      this.switchView("home");
      this.batchAdd = false;
      this.fromPage = "";
      this.isEditing = false;
      alert(`批量添加成功！新增${questionArray.length}道题目`);
    },
    cancelNow() {
      this.batchAdd = false;
      if (this.showSubjectSummaryModal) this.closeSubjectSummaryModal();
      else if (this.isEditing) {
        this.isEditing = false;
        if (this.showQuestionTypeSummaryModal)
          this.switchView("questionTypeSummary");
        else {
          if (this.fromPage == "1") this.switchView("printPaper");
          else if (this.fromPage == "2") this.switchView("test");
          else if (this.fromPage == "4") this.switchView("cardList");
          else if (this.fromPage == "5") this.switchView("home");
          else this.switchView("list");
        }
      } else if (this.showQuestionTypeSummaryModal) {
        this.switchView("questionTypeSummary");
      } else this.switchView("home");
      this.fromPage = "";
    },
    onCreated(editor) {
      this.editor = Object.seal(editor);
    },
    onCreated1(editor) {
      this.editor1 = Object.seal(editor);
    },
    onCreated2(editor) {
      this.editor2 = Object.seal(editor);
    },
    onCreated3(editor) {
      this.editor3 = Object.seal(editor);
    },
    onCreated4(editor) {
      this.editor4 = Object.seal(editor);
    },
    onCreated5(editor) {
      this.editor5 = Object.seal(editor);
    },
    onCreated7(editor) {
      this.editor7 = Object.seal(editor);
    },
    onCreated6(editor) {
      this.editor6 = Object.seal(editor);
    },

    getTaskListItem() {
      if (this.form.subject?.trim() && this.form.subClass?.trim()) {
        this.form.improveMethod =
          this.taskList.find(
            (item) =>
              item.subject === this.form.subject.trim() &&
              item.subClass === this.form.subClass.trim()
          )?.improveMethod || "";
      } else {
        this.form.improveMethod = "";
      }
    },

    getEditorText() {
      const editor = this.editor;
      if (editor == null) return;
      // console.log(editor.getText()); // 执行 editor API..
    },
    initCropper() {
      if (this.cropMode !== "crop") return;
      if (this.$refs.image && this.imgSrc) {
        // 放到下一帧执行，让 modal 先渲染出来再做 Cropper 初始化，减轻移动端卡顿感
        setTimeout(() => {
          if (this.$refs.image && this.imgSrc) {
            this.cropper = new Cropper(this.$refs.image, {
              aspectRatio: 0,
              viewMode: 0,
              dragMode: "move",
              // 仅编辑已有图片（显示「截取并退出 / 截取后擦除」）时默认截取框为 95%，其他入口保持 58%
              autoCropArea:
                (this.fromPic === 10 || this.fromPic === 12) &&
                !this.paperAutoFlow
                  ? 0.98
                  : 0.58,
              background: false,
              responsive: true,
              restore: true,
              checkCrossOrigin: true,
            });
            // Cropper 初始化后再次 blur，防止移动端聚焦到内部 input 触发键盘
            if (document.activeElement && document.activeElement.blur) {
              document.activeElement.blur();
            }
          }
        }, 50);
      }
    },
    toggleSection(sectionName) {
      this.sections[sectionName] = !this.sections[sectionName];
    },

    switchListView() {
      if (this.listViewMode == "group") {
        if (!this.isMobile) this.listViewMode = "tree";
        else this.listViewMode = "flat";
      } else if (this.listViewMode == "tree") this.listViewMode = "flat";
      else if (this.listViewMode == "flat") this.listViewMode = "group";
    },

    toggleExpandAll() {
      this.isAllExpanded = !this.isAllExpanded;
      this.groupedMistaker.forEach((subjectGroup) => {
        const subjectKey = subjectGroup.subject;
        this.$set(
          this.collapsedStates.subject,
          subjectKey,
          !this.isAllExpanded
        );

        subjectGroup.subClasses.forEach((subClassGroup) => {
          const subClassKey = `${subjectGroup.subject}-${subClassGroup.subClass}`;
          this.$set(
            this.collapsedStates.subClass,
            subClassKey,
            !this.isAllExpanded
          );
        });
      });
    },
    editQuestionType(id) {
      this.isEditing = true;
      this.showQuestionTypeSummaryModal = true;
      const subject = id?.split("►")[0];
      const subClass = id?.split("►")[1];
      this.tItem = this.finalQuestionTypeSummary.find(
        (item) => item.subject === subject && item.subClass === subClass
      );
      this.form = {
        user: "all",
        subject: subject,
        subClass: subClass || "",
        questionTypeSummary: this.tItem?.questionTypeSummary || "",
        questionTypeImgUrls: this.tItem?.questionTypeImgUrls || [],
      };
      this.switchView("add");
    },

    deleteQuestionType(id) {
      if (!confirm("确定要删除此项考点总结吗？此操作不可恢复！")) {
        return;
      }
      const subject = id?.split("►")[0];
      const subClass = id?.split("►")[1];
      const tItem = this.finalQuestionTypeSummary.find(
        (item) => item.subject === subject && item.subClass === subClass
      );

      if (tItem) {
        const targetIndex = this.finalQuestionTypeSummary.indexOf(tItem);
        if (targetIndex !== -1) {
          this.finalQuestionTypeSummary.splice(targetIndex, 1);
        }
      }
    },

    getGlobalIndex(id) {
      return this.showMistaker.findIndex((item) => item.id === id);
    },
    showSubjectSummary(x) {
      this.subjectClicked = x;
      this.openSubjectSummaryModal();
    },

    toggleCollapse(type, key) {
      const currentState = this.collapsedStates[type][key];
      this.$set(this.collapsedStates[type], key, !currentState);
      if (!currentState) {
        if (type === "subject") {
          const subjectGroup = this.groupedMistaker.find(
            (group) => group.subject === key
          );
          if (subjectGroup) {
            subjectGroup.subClasses.forEach((subClassGroup) => {
              const subClassKey = `${key}-${subClassGroup.subClass}`;
              this.$set(this.collapsedStates.subClass, subClassKey, true);
            });
          }
        }
      }
    },
    checkAnswer() {
      this.showAnswer = true;
    },

    clearRecords() {
      if (
        !confirm(
          "所有题卡掌握程度将重置为0，测试时的正确错误记录也将清空。确定吗？"
        )
      ) {
        return;
      }
      for (let i = 0; i < this.mistaker.length; i++) {
        let currentQuestion = this.mistaker[i];
        currentQuestion.reviewDate = "0,0";
        currentQuestion.reviewResult = [];
        currentQuestion.reviewResult1 = [];
        currentQuestion.importantLevel = 0;
      }
    },
    recordAnswer(isCorrect) {
      const currentQuestion = this.filteredTestMistaker[this.currentTestIndex];
      if (
        !Object.prototype.hasOwnProperty.call(currentQuestion, "reviewDate")
      ) {
        this.$set(currentQuestion, "reviewDate", "0,0");
      }
      if (
        !Object.prototype.hasOwnProperty.call(currentQuestion, "reviewResult")
      ) {
        this.$set(currentQuestion, "reviewResult", []);
      }
      this.showAnswer = true;

      // 在复习模式下，不改变掌握程度，只记录测试结果用于判断是否还需要复习
      if (!this.isReview) {
        currentQuestion.reviewDate =
          Date.now() + "," + currentQuestion.reviewDate.split(",")[1];
        currentQuestion.reviewResult.push(isCorrect ? 1 : 0);
        if (currentQuestion.importantLevel < 8 && isCorrect) {
          currentQuestion.importantLevel = currentQuestion.importantLevel + 1;
          this.showMsg(1, currentQuestion.importantLevel);
        } else if (!isCorrect) {
          currentQuestion.importantLevel = 0;
          this.showMsg(0, 0);
        }
      }

      // 标记错题用于本轮复习
      if (!isCorrect) {
        this.$set(currentQuestion, "isWrong", true);
        this.wrongNum++;
      } else {
        this.$set(currentQuestion, "isWrong", false);
      }

      this.testResult = isCorrect;
      this.readFromCache(isCorrect);
    },

    readFromCache(x) {
      let audioPath = "";
      let audio = null;
      audio = new Audio();
      if (x) audioPath = this.urla.split("/api/")[0] + "/static/right.mp3";
      else audioPath = this.urla.split("/api/")[0] + "/static/wrong.mp3";
      let vmm = this;
      localforage
        .getItem(audioPath)
        .then(function (value) {
          audio.src = URL.createObjectURL(value);
          audio.play();
        })
        .catch(function () {
          vmm.currentAudioPlay(audioPath);
          return;
        });
    },

    currentAudioPlay(x) {
      let currentAudio = null;
      currentAudio = new Audio(x);
      currentAudio.play();
      this.downloadAndCacheMp3(x);
    },

    async downloadAndCacheMp3(x) {
      const response = await fetch(x);
      if (!response.ok) throw new Error("下载失败");
      const blob = await response.blob();
      localforage
        .setItem(x, blob)
        .then(() => {})
        .catch(() => {});
    },

    showMsg(x, y) {
      if (x == 0) this.msg = "当前题卡掌握程度已降至 0 级！";
      else if (x == 1) this.msg = "当前题卡掌握程度已升至 " + y + "级！";
      setTimeout(() => {
        this.msg = "";
      }, 3000);
    },
    nextQuestion() {
      this.showAnswer = false;
      this.testResult = null;
      if (this.currentTestIndex < this.filteredTestMistaker.length - 1) {
        this.currentTestIndex++;
      } else {
        // 当前组测试完成，检查是否有错题需要复习
        this.checkReview();
      }
    },

    checkReview() {
      // 筛选本轮错题
      const wrongList = this.filteredTestMistaker.filter(
        (item) => item.isWrong
      );

      if (wrongList.length == 0) {
        // 本轮无错题
        this.roundDone = true;
        const isConfirm = window.confirm(
          "本轮无错题！共已完成 " + this.testRound + " 组测试。测试下一组题卡？"
        );
        if (isConfirm) {
          this.toNextGroup();
        } else {
          this.finishTest();
        }
        return;
      }

      // 进入错题复习模式
      this.filteredTestMistaker = wrongList;
      this.isReview = true;
      this.wrongNum = 0;
      this.currentTestIndex = 0;
      this.showAnswer = false;
      this.testResult = null;
    },

    toNextGroup() {
      if (this.testLength - this.groupNumber * this.testRound <= 0) {
        alert("已无未测试题卡，点击'确定'结束测试。");
        this.finishTest();
        return;
      }
      this.wrongNum = 0;
      this.roundDone = false;
      this.testRound = this.testRound + 1;
      this.filteredTestMistaker = this.testAllList.slice(
        this.groupNumber * (this.testRound - 1),
        this.groupNumber * this.testRound
      );
      this.isReview = false;
      this.currentTestIndex = 0;
      this.showAnswer = false;
      this.testResult = null;
    },

    finishTest() {
      alert("测试结束！");
      this.isTesting = false;
      this.currentView = "home";
    },

    isCollapsed(type, key) {
      return this.collapsedStates[type][key] === true;
    },

    openSubjectSummaryModal() {
      this.showSubjectSummaryModal = true;
    },
    closeSubjectSummaryModal() {
      this.showSubjectSummaryModal = false;
      this.isEditingSubjectSummary = false;
    },

    toCropOriginalImage(x, url, index) {
      this.cropMode = "crop";
      this.fromPic = x;
      this.tempIndex = index;
      // 先 blur 当前活跃元素，避免移动端输入法残留
      if (document.activeElement && document.activeElement.blur) {
        document.activeElement.blur();
      }
      this.imgSrc = url;
      this.$nextTick(() => {
        this.initCropper();
      });
    },
    // 直接进入擦除模式（用于表单图片预览上的"擦"入口）
    toEraseImage(x, url, index) {
      this.fromPic = x;
      this.tempIndex = index;
      if (document.activeElement && document.activeElement.blur) {
        document.activeElement.blur();
      }
      this.eraserFromCrop = false;
      this.cropMode = "erase";
      this.imgSrc = url;
      this.$nextTick(() => {
        this.initEraserCanvas();
      });
    },
    // 从截取页进入擦除：先执行截取，用截取结果作为擦除底图
    enterEraserMode() {
      const croppedUrl = this.getCurrentCropDataUrl();
      this.destroyCropper();
      this.eraserFromCrop = true;
      this.cropMode = "erase";
      this.$nextTick(() => {
        this.initEraserCanvas(croppedUrl);
      });
    },
    getCurrentCropDataUrl() {
      if (!this.cropper) return this.imgSrc;
      const { maxSide, quality } = this.imageCompressionSettings();
      const canvas = this.cropper.getCroppedCanvas({
        maxWidth: maxSide,
        maxHeight: maxSide,
      });
      if (!canvas) return this.imgSrc;
      const dataUrl = canvas.toDataURL("image/webp", quality);
      return /^data:image\/webp;base64,/i.test(dataUrl)
        ? dataUrl
        : canvas.toDataURL("image/png");
    },
    destroyCropper() {
      if (this.cropper) {
        this.cropper.destroy();
        this.cropper = null;
      }
    },
    initEraserCanvas(url = this.imgSrc) {
      const canvas = this.$refs.eraserCanvas;
      if (!canvas || !url) return;
      const token = (this._ersLoadToken = (this._ersLoadToken || 0) + 1);
      this._ersStrokes = [];
      this._ersCur = null;
      this._ersBase = null;
      this._ersSrcUrl = url;
      this._ersPaperColor = "#ffffff";
      this.eraserStrokeCount = 0;
      this.eraserMoveMode = false;
      this._ersView = { scale: 1, tx: 0, ty: 0 };
      this._ersPointers = new Map();
      this._ersPanStart = null;
      this._ersPinch = null;
      canvas.style.transform = "";
      const img = new Image();
      img.onload = () => {
        if (token !== this._ersLoadToken || this.cropMode !== "erase") return;
        const maxSide = 2400;
        const scale = Math.min(
          1,
          maxSide / Math.max(img.naturalWidth, img.naturalHeight)
        );
        const w = Math.max(1, Math.round(img.naturalWidth * scale));
        const h = Math.max(1, Math.round(img.naturalHeight * scale));
        canvas.width = w;
        canvas.height = h;
        const stage = canvas.parentElement;
        const displayScale = Math.min(
          stage.clientWidth / w,
          stage.clientHeight / h
        );
        canvas.style.width = `${w * displayScale}px`;
        canvas.style.height = `${h * displayScale}px`;
        const ctx = canvas.getContext("2d");
        ctx.drawImage(img, 0, 0, w, h);
        this._ersBase = img;
        this._ersPaperColor = this.sampleEraserPaperColor(ctx, w, h);
        const savedEraserColor = this.readEraserColor();
        this.eraserColorAuto = !savedEraserColor;
        this.eraserColor =
          savedEraserColor || this.rgbToHexColor(this._ersPaperColor);
      };
      img.onerror = () => {
        if (token !== this._ersLoadToken) return;
        alert("图片加载失败，无法擦除");
        this.closeCrop();
      };
      img.src = url;
    },
    // 取图片边缘的高亮中性像素均值作为"纸张色"，让擦除痕迹与纸面融合
    sampleEraserPaperColor(ctx, w, h) {
      try {
        const bh = Math.max(1, Math.round(h * 0.02));
        const bw = Math.max(1, Math.round(w * 0.02));
        const strips = [
          ctx.getImageData(0, 0, w, bh).data,
          ctx.getImageData(0, h - bh, w, bh).data,
          ctx.getImageData(0, 0, bw, h).data,
          ctx.getImageData(w - bw, 0, bw, h).data,
        ];
        let r = 0,
          g = 0,
          b = 0,
          cnt = 0;
        for (const d of strips) {
          for (let i = 0; i < d.length; i += 4) {
            const lum = 0.2126 * d[i] + 0.7152 * d[i + 1] + 0.0722 * d[i + 2];
            const mx = Math.max(d[i], d[i + 1], d[i + 2]);
            const mn = Math.min(d[i], d[i + 1], d[i + 2]);
            if (lum < 195 || lum > 252 || mx - mn > 40) continue;
            r += d[i];
            g += d[i + 1];
            b += d[i + 2];
            cnt++;
          }
        }
        if (cnt >= 50) {
          return `rgb(${Math.round(r / cnt)}, ${Math.round(
            g / cnt
          )}, ${Math.round(b / cnt)})`;
        }
      } catch (error) {
        console.warn("取样纸张颜色失败：", error);
      }
      return "#ffffff";
    },
    erPos(e) {
      const canvas = this.$refs.eraserCanvas;
      const rect = canvas.getBoundingClientRect();
      return {
        x: (e.clientX - rect.left) * (canvas.width / rect.width),
        y: (e.clientY - rect.top) * (canvas.height / rect.height),
      };
    },
    erStart(e) {
      if (this.eraserMoveMode) {
        this.ersViewStart(e);
        return;
      }
      if (e.pointerType === "mouse" && e.button > 0) return;
      const canvas = this.$refs.eraserCanvas;
      if (!canvas || !this._ersBase) return;
      e.preventDefault();
      try {
        canvas.setPointerCapture(e.pointerId);
      } catch (error) {
        // 某些浏览器不支持指针捕获，忽略
      }
      const rect = canvas.getBoundingClientRect();
      const size = Math.max(
        2,
        this.eraserBrushSize * (canvas.width / Math.max(1, rect.width))
      );
      this._ersCur = {
        size,
        color: this.eraserColor,
        shape: this.eraserBrushShape,
        pts: [this.erPos(e)],
      };
      this.erDrawDot(this._ersCur);
    },
    erMove(e) {
      if (this.eraserMoveMode) {
        this.ersViewMove(e);
        return;
      }
      if (!this._ersCur) return;
      e.preventDefault();
      const stroke = this._ersCur;
      const from = stroke.pts[stroke.pts.length - 1];
      const p = this.erPos(e);
      if (Math.abs(p.x - from.x) < 0.6 && Math.abs(p.y - from.y) < 0.6) return;
      stroke.pts.push(p);
      this.drawEraserSegment(
        this.$refs.eraserCanvas.getContext("2d"),
        stroke,
        from,
        p
      );
    },
    erEnd(e) {
      if (this.eraserMoveMode) {
        this.ersViewEnd(e);
        return;
      }
      if (!this._ersCur) return;
      this._ersStrokes.push(this._ersCur);
      this._ersCur = null;
      this.eraserStrokeCount = this._ersStrokes.length;
    },
    erDrawDot(stroke) {
      const ctx = this.$refs.eraserCanvas.getContext("2d");
      const p = stroke.pts[0];
      ctx.fillStyle = stroke.color;
      if (stroke.shape === "square") {
        const half = stroke.size / 2;
        ctx.fillRect(p.x - half, p.y - half, stroke.size, stroke.size);
        return;
      }
      ctx.beginPath();
      ctx.arc(p.x, p.y, stroke.size / 2, 0, Math.PI * 2);
      ctx.fill();
    },
    // 方块笔尖按小方块盖印铺满轨迹；圆形笔尖按圆头线段绘制
    drawEraserSegment(ctx, stroke, from, to) {
      if (stroke.shape === "square") {
        const half = stroke.size / 2;
        const dx = to.x - from.x;
        const dy = to.y - from.y;
        const dist = Math.hypot(dx, dy);
        const step = Math.max(1, stroke.size / 4);
        const n = Math.max(1, Math.ceil(dist / step));
        ctx.fillStyle = stroke.color;
        for (let i = 1; i <= n; i++) {
          ctx.fillRect(
            from.x + (dx * i) / n - half,
            from.y + (dy * i) / n - half,
            stroke.size,
            stroke.size
          );
        }
        return;
      }
      ctx.strokeStyle = stroke.color;
      ctx.lineWidth = stroke.size;
      ctx.lineCap = "round";
      ctx.lineJoin = "round";
      ctx.beginPath();
      ctx.moveTo(from.x, from.y);
      ctx.lineTo(to.x, to.y);
      ctx.stroke();
    },
    toggleEraserBrushShape() {
      this.eraserBrushShape =
        this.eraserBrushShape === "square" ? "round" : "square";
      this.showEraserToast(
        `笔尖已切换为${this.eraserBrushShape === "square" ? "方形" : "圆形"}`
      );
    },
    showEraserToast(message) {
      if (this._eraserToastTimer) {
        clearTimeout(this._eraserToastTimer);
      }
      this.eraserToastMessage = message;
      this._eraserToastTimer = setTimeout(() => {
        this.eraserToastMessage = "";
        this._eraserToastTimer = null;
      }, 2000);
    },
    // 恢复默认：清掉记住的颜色，之后每张图都自动取纸张色
    resetEraserColor() {
      try {
        window.localStorage.removeItem("mistakebookEraserColor");
      } catch (error) {
        // 隐私模式等缓存不可用时忽略
      }
      this.eraserColorAuto = true;
      this.eraserColor = this.rgbToHexColor(this._ersPaperColor || "#ffffff");
      this.saveToForage();
      this.showEraserToast("颜色已重置为纸张颜色");
    },
    toggleEraserMoveMode() {
      this.eraserMoveMode = !this.eraserMoveMode;
      this._ersPointers = new Map();
      this._ersPanStart = null;
      this._ersPinch = null;
    },
    applyEraserView() {
      const canvas = this.$refs.eraserCanvas;
      if (!canvas) return;
      const { scale, tx, ty } = this._ersView;
      canvas.style.transform = `translate(${tx}px, ${ty}px) scale(${scale})`;
    },
    ersViewStart(e) {
      if (e.pointerType === "mouse" && e.button > 0) return;
      const canvas = this.$refs.eraserCanvas;
      if (!canvas) return;
      e.preventDefault();
      try {
        canvas.setPointerCapture(e.pointerId);
      } catch (error) {
        // 某些浏览器不支持指针捕获，忽略
      }
      this._ersPointers.set(e.pointerId, { x: e.clientX, y: e.clientY });
      if (this._ersPointers.size === 1) {
        this._ersPanStart = {
          x: e.clientX,
          y: e.clientY,
          tx: this._ersView.tx,
          ty: this._ersView.ty,
        };
        this._ersPinch = null;
      } else if (this._ersPointers.size === 2) {
        this._ersPanStart = null;
        const pts = Array.from(this._ersPointers.values());
        const mid = {
          x: (pts[0].x + pts[1].x) / 2,
          y: (pts[0].y + pts[1].y) / 2,
        };
        const rect = canvas.getBoundingClientRect();
        this._ersPinch = {
          dist: Math.hypot(pts[0].x - pts[1].x, pts[0].y - pts[1].y) || 1,
          scale: this._ersView.scale,
          midU: (mid.x - rect.left) / Math.max(1, rect.width),
          midV: (mid.y - rect.top) / Math.max(1, rect.height),
          baseW: rect.width / this._ersView.scale,
          baseH: rect.height / this._ersView.scale,
          l0x: rect.left - this._ersView.tx,
          l0y: rect.top - this._ersView.ty,
        };
      }
    },
    ersViewMove(e) {
      if (!this._ersPointers || !this._ersPointers.has(e.pointerId)) return;
      e.preventDefault();
      this._ersPointers.set(e.pointerId, { x: e.clientX, y: e.clientY });
      if (this._ersPointers.size === 1 && this._ersPanStart) {
        this._ersView.tx =
          this._ersPanStart.tx + (e.clientX - this._ersPanStart.x);
        this._ersView.ty =
          this._ersPanStart.ty + (e.clientY - this._ersPanStart.y);
        this.applyEraserView();
      } else if (this._ersPointers.size >= 2 && this._ersPinch) {
        const pts = Array.from(this._ersPointers.values()).slice(0, 2);
        const mid = {
          x: (pts[0].x + pts[1].x) / 2,
          y: (pts[0].y + pts[1].y) / 2,
        };
        const dist = Math.hypot(pts[0].x - pts[1].x, pts[0].y - pts[1].y) || 1;
        const pin = this._ersPinch;
        const scale = Math.min(8, Math.max(0.2, pin.scale * (dist / pin.dist)));
        this._ersView = {
          scale,
          tx: mid.x - pin.midU * pin.baseW * scale - pin.l0x,
          ty: mid.y - pin.midV * pin.baseH * scale - pin.l0y,
        };
        this.applyEraserView();
      }
    },
    ersViewEnd(e) {
      if (!e || !this._ersPointers) return;
      this._ersPointers.delete(e.pointerId);
      if (this._ersPointers.size === 1) {
        const p = Array.from(this._ersPointers.values())[0];
        this._ersPanStart = {
          x: p.x,
          y: p.y,
          tx: this._ersView.tx,
          ty: this._ersView.ty,
        };
        this._ersPinch = null;
      } else if (this._ersPointers.size === 0) {
        this._ersPanStart = null;
        this._ersPinch = null;
      }
    },
    erWheel(e) {
      if (!this.eraserMoveMode) return;
      const canvas = this.$refs.eraserCanvas;
      if (!canvas || !this._ersBase) return;
      const rect = canvas.getBoundingClientRect();
      const factor = Math.exp(-(e.deltaY || 0) * 0.0015);
      const scale = Math.min(8, Math.max(0.2, this._ersView.scale * factor));
      const u = (e.clientX - rect.left) / Math.max(1, rect.width);
      const v = (e.clientY - rect.top) / Math.max(1, rect.height);
      const baseW = rect.width / this._ersView.scale;
      const baseH = rect.height / this._ersView.scale;
      const l0x = rect.left - this._ersView.tx;
      const l0y = rect.top - this._ersView.ty;
      this._ersView = {
        scale,
        tx: e.clientX - u * baseW * scale - l0x,
        ty: e.clientY - v * baseH * scale - l0y,
      };
      this.applyEraserView();
    },
    readEraserColor() {
      try {
        const saved = window.localStorage.getItem("mistakebookEraserColor");
        return /^#[0-9a-fA-F]{6}$/.test(saved || "") ? saved : "";
      } catch (error) {
        return "";
      }
    },
    saveEraserColor(value) {
      try {
        window.localStorage.setItem("mistakebookEraserColor", value);
      } catch (error) {
        // 隐私模式等缓存不可用时忽略
      }
    },
    // 从导入数据（服务器/本地文件/缓存）恢复擦除颜色
    applyEraserColorSetting(value) {
      const color = String(value || "");
      if (!/^#[0-9a-fA-F]{6}$/.test(color)) return;
      this.eraserColor = color;
      this.eraserColorAuto = false;
      this.saveEraserColor(color);
    },
    // 原生取色器关闭时再落盘，避免拖动取色过程中频繁保存
    onEraserColorCommit() {
      this.saveToForage();
    },
    onEraserColorChange(e) {
      const value = e.target.value;
      if (!/^#[0-9a-fA-F]{6}$/.test(value)) return;
      this.eraserColor = value;
      this.eraserColorAuto = false;
      this.saveEraserColor(value);
    },
    rgbToHexColor(rgb) {
      const match = /^rgb\((\d+),\s*(\d+),\s*(\d+)\)$/.exec(String(rgb));
      if (!match) return "#ffffff";
      const hex = (n) => Number(n).toString(16).padStart(2, "0");
      return "#" + hex(match[1]) + hex(match[2]) + hex(match[3]);
    },
    erCancel() {
      // 放弃本次擦除（仅直接进入擦除时可见）
      this.closeCrop();
    },
    erRedo() {
      // 每次只撤回最后一笔擦除，连按可逐笔回退直至恢复初始状态
      if (!this._ersStrokes.length) return;
      this._ersCur = null;
      this._ersStrokes.pop();
      this.eraserStrokeCount = this._ersStrokes.length;
      this.redrawEraserStrokes();
    },
    redrawEraserStrokes() {
      const canvas = this.$refs.eraserCanvas;
      if (!canvas || !this._ersBase) return;
      const ctx = canvas.getContext("2d");
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.drawImage(this._ersBase, 0, 0, canvas.width, canvas.height);
      for (const stroke of this._ersStrokes) {
        this.erDrawDot(stroke);
        for (let i = 1; i < stroke.pts.length; i++) {
          this.drawEraserSegment(ctx, stroke, stroke.pts[i - 1], stroke.pts[i]);
        }
      }
    },
    async erDone() {
      const canvas = this.$refs.eraserCanvas;
      if (!canvas || !this._ersBase) {
        this.closeCrop();
        return;
      }
      if (this._ersCur) this.erEnd();
      let dataUrl = this._ersSrcUrl;
      if (this.eraserStrokeCount) {
        const { quality } = this.imageCompressionSettings();
        try {
          dataUrl = await this.canvasToWebpDataUrl(
            canvas,
            Math.max(0.85, quality)
          );
        } catch (error) {
          console.warn("擦除结果编码失败：", error);
          alert("图片保存失败：" + (error?.message || error));
          return;
        }
      } else if (!this.eraserFromCrop) {
        // 直接进入且未擦除，无需保存
        this.closeCrop();
        return;
      }
      // 自动添加流程：写回当前截图的擦除结果；还有下一张就继续擦除，否则批量生成题目
      if (this.paperAutoFlow) {
        const crop = this.paperAutoCrops[this.paperAutoCropIndex];
        if (crop) crop.questionUrl = dataUrl;
        if (this.paperAutoCropIndex < this.paperAutoCrops.length - 1) {
          this.paperAutoCropIndex += 1;
          this.startPaperAutoErase();
        } else {
          this.finishPaperAutoAdd();
          this.closeCrop();
        }
        return;
      }
      // 保存为对应项目的内容：截取流程走裁剪写回逻辑，直接进入则替换原图片
      if (this.eraserFromCrop) {
        this.applyCroppedImage(dataUrl);
      } else {
        this.applyErasedImage(dataUrl);
      }
      this.closeCrop();
    },
    applyErasedImage(dataUrl) {
      if (this.fromPic === 10 || this.fromPic === 11) {
        const paper = this.paperAddForm.originalImgUrls[this.tempIndex];
        if (paper) this.$set(paper, "url", dataUrl);
        return;
      }
      if (this.fromPic === 1) {
        this.form.similarImgUrls.splice(this.tempIndex, 1, dataUrl);
      } else if (this.fromPic === 2) {
        this.form.questionTypeImgUrls.splice(this.tempIndex, 1, dataUrl);
      } else if (this.fromPic === 3) {
        this.form.errorReasonImgUrls.splice(this.tempIndex, 1, dataUrl);
      } else if (this.fromPic === 4) {
        this.form.subjectImgUrls.splice(this.tempIndex, 1, dataUrl);
      } else {
        this.form.originalImgUrls.splice(this.tempIndex, 1, dataUrl);
      }
    },
    crop() {
      if (!this.cropper) return;
      // 勾选了「将截图自动填入题卡题目和答案」时，下一步只处理左侧已有错题，
      // 不再截取当前框选区域（当前区域需通过「截取为错题」显式存入）
      if (this.paperAutoFlow) {
        this.proceedPaperAutoErase();
        return;
      }
      this.cropper.crop();
      this.getCroppedImage();
    },
    // 从已有错题队列的第一张开始擦除
    proceedPaperAutoErase() {
      if (!this.paperAutoCrops.length) {
        alert("请先点击「截取为错题」添加至少一张截图。");
        return;
      }
      this.paperAutoCropIndex = 0;
      this.startPaperAutoErase();
    },
    getCroppedImage() {
      if (!this.cropper) return;

      const { maxSide, quality } = this.imageCompressionSettings();
      const canvas = this.cropper.getCroppedCanvas({
        maxWidth: maxSide,
        maxHeight: maxSide,
      });
      if (!canvas) return;
      const dataUrl = canvas.toDataURL("image/webp", quality);
      if (this.paperAutoFlow) {
        this.proceedPaperAutoErase();
        return;
      }
      this.applyCroppedImage(dataUrl);
      this.closeCrop();
    },
    applyCroppedImage(dataUrl) {
      if (this.fromPic === 12) {
        this.replaceWangeditorImage(dataUrl);
        return;
      }

      if (this.fromPic === 10) {
        this.insertPaperCroppedImage(dataUrl);
        return;
      }

      if (this.fromPic === 11) {
        const target = this.paperAddForm.originalImgUrls[this.tempIndex];
        if (target) {
          this.$set(target, "url", dataUrl);
        }
        return;
      }

      if (this.cropAsNewImage) {
        if (this.fromPic === 1) {
          this.form.similarImgUrls.push(dataUrl);
        } else if (this.fromPic === 2) {
          this.form.questionTypeImgUrls.push(dataUrl);
        } else if (this.fromPic === 3) {
          this.form.errorReasonImgUrls.push(dataUrl);
        } else if (this.fromPic === 4) {
          this.form.subjectImgUrls.push(dataUrl);
        } else {
          this.form.originalImgUrls.push(dataUrl);
        }
      } else {
        if (this.fromPic === 1) {
          this.form.similarImgUrls[this.tempIndex] = dataUrl;
        } else if (this.fromPic === 2) {
          this.form.questionTypeImgUrls[this.tempIndex] = dataUrl;
        } else if (this.fromPic === 3) {
          this.form.errorReasonImgUrls[this.tempIndex] = dataUrl;
        } else if (this.fromPic === 4) {
          this.form.subjectImgUrls[this.tempIndex] = dataUrl;
        } else {
          this.form.originalImgUrls[this.tempIndex] = dataUrl;
        }
      }
    },
    reset() {
      if (this.cropper) {
        this.cropper.reset();
      }
    },
    rotate(degrees) {
      if (this.cropper) {
        this.cropper.rotate(degrees);
      }
    },
    stepAngle(delta) {
      const current = Number(this.angle) || 0;
      this.angle = current + delta;
    },
    // 按住角度按钮后持续增大/减小
    startAngleStep(delta) {
      this.stopAngleStep();
      this.stepAngle(delta);
      this.angleStepTimer = setInterval(() => this.stepAngle(delta), 120);
    },
    stopAngleStep() {
      if (this.angleStepTimer) {
        clearInterval(this.angleStepTimer);
        this.angleStepTimer = null;
      }
    },
    scale(scaleX, scaleY) {
      if (this.cropper) {
        this.cropper.scale(scaleX, scaleY || scaleX);
      }
    },

    logout() {
      this.batchAdd = false;
      if (this.currentView == "readingCard") {
        this.stopReadingCards();
        this.stopReading();
        this.stopVoiceReading();
        this.switchView("cardList");
        return;
      }
      if (this.currentView != "home") {
        this.resetForm();
        this.stopReadingCards();
        this.stopReading();
        this.stopVoiceReading();
        this.isFilterOpen = false;
        this.showTestFilterPanel = false;
        this.isQuestionTypeSummaryFilterOpen = false;
        this.switchView("home");
        this.fromPage = "";
        this.selectedDate = "";
        return;
      }
      this.editAnswer = 0;
      this.isEditingSubjectSummary = false;
      this.isEditing = false;
      this.isEditingTask = false;
      auth.logout();
    },
    editSimilarItem(item) {
      this.fromPage = "1";
      this.editError(item);
    },

    deleteSimilarItem(id) {
      this.deleteError(id);
      const index = this.selectedSimilarIds.indexOf(id);
      if (index > -1) {
        this.selectedSimilarIds.splice(index, 1);
      }
    },

    formatDateWithWeek(dateString) {
      const date = new Date(dateString);
      const weekdays = [
        "星期日",
        "星期一",
        "星期二",
        "星期三",
        "星期四",
        "星期五",
        "星期六",
      ];
      const weekDay = weekdays[date.getDay()];
      return `${dateString} ${weekDay}`;
    },

    startReading(index) {
      this.stopVoiceReading();
      if (this.isReading) {
        this.stopReading();
      }

      this.isReading = true;
      this.currentReadingIndex = index;
      this.readItem(index);
    },

    readItem(index) {
      if (index < 0 || index >= this.showMistaker.length) {
        this.isReading = false;
        this.currentReadingIndex = -1;
        return;
      }

      const item = this.showMistaker[index];
      let textToRead = `题号${item.id}。`;
      textToRead += `${item.user}，${item.subject}。`;
      const originalText = this.getOriginalText(item);
      if (originalText) textToRead += `完整试卷：${originalText}。`;
      if (item.errorType) textToRead += `标签：${item.errorType}。`;
      if (item.question) textToRead += `题卡题目：${item.question}。`;
      if (item.answer) textToRead += `答案：${item.answer}。`;
      if (item.errorReason) textToRead += `错题解析：${item.errorReason}。`;
      if (item.improveMethod)
        textToRead += `本考点提高方法：${item.improveMethod}。`;
      if (item.similarText) textToRead += `举一反三：${item.similarText}。`;
      if (item.correctIdea) textToRead += `解析：${item.correctIdea}。`;
      textToRead = textToRead.replace(/<[^>]*>/g, "");
      const utterance = new SpeechSynthesisUtterance(textToRead);
      utterance.lang = "zh-CN";
      utterance.rate = 0.9;
      utterance.onend = () => {
        this.currentReadingIndex++;
        this.readItem(this.currentReadingIndex);
      };
      utterance.onerror = () => {
        this.isReading = false;
        this.currentReadingIndex = -1;
      };
      window.speechSynthesis.speak(utterance);
    },

    // 按当前列表视图的显示顺序获取题目
    voiceReadingList() {
      if (this.listViewMode === "tree") return this.currentTreeMistaker;
      if (this.listViewMode === "flat") return this.pagedMistaker;
      const list = [];
      (this.groupedMistaker || []).forEach((subjectGroup) => {
        (subjectGroup.subClasses || []).forEach((subClassGroup) => {
          (subClassGroup.errors || []).forEach((item) => list.push(item));
        });
      });
      return list;
    },

    toggleVoiceReading(item) {
      if (this.isVoiceReading) this.stopVoiceReading();
      else this.startVoiceReading(item);
    },

    // 从当前题目开始，连播之后每道题的题目语音，
    // 每道题先朗读“题号：xxx”再播放该题 questionAudios 里的录音（不再播试卷录音）
    startVoiceReading(item) {
      this.stopVoiceReading();
      this.stopReading();
      const list = this.voiceReadingList();
      let start = list.findIndex(
        (entry) => entry && item && entry.id === item.id
      );
      if (start < 0) start = 0;
      const queue = [];
      for (let i = start; i < list.length; i++) {
        const entry = list[i];
        if (!entry) continue;
        const clips = (
          Array.isArray(entry.questionAudios) ? entry.questionAudios : []
        ).filter((clip) => clip && clip.data);
        if (!clips.length) continue;
        queue.push({
          type: "tts",
          text: `题号：${entry.id}`,
          itemId: entry.id,
        });
        clips.forEach((clip) =>
          queue.push({ type: "audio", data: clip.data, itemId: entry.id })
        );
      }
      if (!queue.length) {
        alert("从当前题目开始没有可播放的题目语音笔记！");
        return;
      }
      // 点击即处于用户手势中，先解锁复用的 audio 元素
      this.ensureVoiceAudio();
      this.voiceQueue = queue;
      this.voiceReadingIndex = 0;
      this.isVoiceReading = true;
      this.playNextVoiceClip();
    },

    // 整段连播复用同一个 audio 元素：iOS Safari 只允许在用户手势里
    // 触发过的元素上继续自动播放，每段新建 new Audio() 很容易在 iOS 上被拦截
    ensureVoiceAudio() {
      if (!this.voiceAudioEl) {
        const element = new Audio();
        element.preload = "auto";
        this.voiceAudioEl = element;
      }
      if (!this.voiceAudioUnlocked) {
        this.voiceAudioUnlocked = true;
        try {
          this.voiceAudioEl.src = SILENT_AUDIO_DATA;
          const promise = this.voiceAudioEl.play();
          if (promise && typeof promise.catch === "function") {
            promise.catch(() => {});
          }
        } catch (error) {
          // 解锁失败时仍按原方式尝试播放
        }
      }
      return this.voiceAudioEl;
    },

    clearVoiceTimers() {
      if (this.voiceStartTimer) {
        clearTimeout(this.voiceStartTimer);
        this.voiceStartTimer = null;
      }
      if (this.voiceRetryTimer) {
        clearTimeout(this.voiceRetryTimer);
        this.voiceRetryTimer = null;
      }
      if (this.voiceTtsTimer) {
        clearTimeout(this.voiceTtsTimer);
        this.voiceTtsTimer = null;
      }
    },

    releaseVoiceObjectUrl() {
      if (this.voiceObjectUrl) {
        try {
          URL.revokeObjectURL(this.voiceObjectUrl);
        } catch (error) {
          // 忽略释放失败
        }
        this.voiceObjectUrl = "";
      }
    },

    playNextVoiceClip() {
      if (!this.isVoiceReading) return;
      const segment = this.voiceQueue[this.voiceReadingIndex];
      if (!segment) {
        this.stopVoiceReading();
        return;
      }
      this.clearVoiceTimers();
      this.releaseVoiceObjectUrl();
      // 段号令牌：迟到的回调不能推进已被停止/重开的连播
      this.voiceToken = (this.voiceToken || 0) + 1;
      const token = this.voiceToken;
      const isCurrent = () => this.isVoiceReading && token === this.voiceToken;
      // 朗读/播放哪道题，就把该题的题号行滚动到屏幕最上面
      this.scrollVoiceItemToTop(segment.itemId);
      const scheduleNext = () => {
        if (!isCurrent()) return;
        this.voiceReadingIndex += 1;
        // 每段语音之间间隔 1 秒
        this.voiceGapTimer = setTimeout(() => {
          this.voiceGapTimer = null;
          this.playNextVoiceClip();
        }, 1000);
      };
      if (segment.type === "tts") {
        this.speakVoiceAnnouncement(segment.text, scheduleNext, token);
        return;
      }
      const audio = this.ensureVoiceAudio();
      let advanced = false;
      let started = false;
      let retried = false;
      const finish = () => {
        if (advanced) return;
        advanced = true;
        if (!isCurrent()) return;
        this.clearVoiceTimers();
        this.releaseVoiceObjectUrl();
        scheduleNext();
      };
      const play = () => {
        if (!isCurrent()) return;
        let promise;
        try {
          promise = audio.play();
        } catch (error) {
          finish();
          return;
        }
        if (!promise || typeof promise.catch !== "function") return;
        promise.catch(() => {
          // iOS 偶发拦截首次播放，稍等后重试一次，仍失败才跳过
          if (!retried && isCurrent()) {
            retried = true;
            this.voiceRetryTimer = setTimeout(play, 400);
            return;
          }
          finish();
        });
      };
      audio.onended = finish;
      audio.onerror = () => {
        if (!retried && isCurrent()) {
          retried = true;
          try {
            audio.load();
          } catch (error) {
            // 忽略重载异常
          }
          this.voiceRetryTimer = setTimeout(play, 400);
          return;
        }
        finish();
      };
      audio.onplaying = () => {
        started = true;
        if (this.voiceStartTimer) {
          clearTimeout(this.voiceStartTimer);
          this.voiceStartTimer = null;
        }
      };
      const objectUrl = audioDataToObjectUrl(segment.data);
      const src = objectUrl || segment.data;
      if (objectUrl) this.voiceObjectUrl = objectUrl;
      audio.src = src;
      // 长时间没有真正开始播放说明这段被拦截，直接推进下一段
      this.voiceStartTimer = setTimeout(() => {
        this.voiceStartTimer = null;
        if (!started) finish();
      }, 8000);
      play();
    },

    // 用 TTS 朗读题号等提示文字
    speakVoiceAnnouncement(text, onDone, token) {
      const speakToken = token || this.voiceToken;
      if (
        typeof window.speechSynthesis === "undefined" ||
        typeof SpeechSynthesisUtterance === "undefined"
      ) {
        onDone();
        return;
      }
      const utterance = new SpeechSynthesisUtterance(text);
      utterance.lang = "zh-CN";
      utterance.rate = 0.9;
      let finished = false;
      const finish = () => {
        if (finished) return;
        finished = true;
        if (this.voiceTtsTimer) {
          clearTimeout(this.voiceTtsTimer);
          this.voiceTtsTimer = null;
        }
        if (!this.isVoiceReading || speakToken !== this.voiceToken) return;
        if (this.voiceUtterance === utterance) {
          this.voiceUtterance = null;
          try {
            // 超时兜底时停掉仍在朗读的语音，避免和后面的录音叠音
            if (
              window.speechSynthesis.speaking ||
              window.speechSynthesis.pending
            ) {
              window.speechSynthesis.cancel();
            }
          } catch (error) {
            // 忽略取消朗读异常
          }
        }
        onDone();
      };
      utterance.onend = finish;
      utterance.onerror = finish;
      this.voiceUtterance = utterance;
      window.speechSynthesis.speak(utterance);
      // iOS Safari 有时不触发 onend，超时后继续，避免整条队列卡住
      const expected = Math.min(
        15000,
        Math.max(4000, text.length * 400 + 2500)
      );
      this.voiceTtsTimer = setTimeout(finish, expected);
    },

    // 将当前朗读题目的题号行滚动到屏幕顶部（同一题只滚一次）
    scrollVoiceItemToTop(itemId) {
      if (itemId === this.voiceScrolledId) return;
      this.voiceScrolledId = itemId;
      const item = this.showMistaker.find(
        (entry) => entry && entry.id === itemId
      );
      // 分组模式下若题目所在分组被折叠，先展开，保证题目可见
      if (item && this.listViewMode === "group") {
        const subject = item.subject || "未分类";
        const subClass = item.subClass || "未分类";
        if (this.isCollapsed("subject", subject)) {
          this.toggleCollapse("subject", subject);
        }
        const subClassKey = `${subject}-${subClass}`;
        if (this.isCollapsed("subClass", subClassKey)) {
          this.toggleCollapse("subClass", subClassKey);
        }
      }
      this.$nextTick(() => {
        const itemEl = document.querySelector(
          `.list-view .error-item[data-id="${itemId}"]`
        );
        // 题号行位于题目卡片最上方，整卡顶部对齐视口顶部即题号行置顶
        const targetEl = itemEl?.querySelector(".error-header") || itemEl;
        if (targetEl && typeof targetEl.scrollIntoView === "function") {
          targetEl.scrollIntoView({ block: "start", behavior: "smooth" });
        }
      });
    },

    stopVoiceReading() {
      this.isVoiceReading = false;
      this.voiceReadingIndex = -1;
      this.voiceQueue = [];
      this.voiceScrolledId = null;
      this.voiceToken = (this.voiceToken || 0) + 1;
      if (this.voiceGapTimer) {
        clearTimeout(this.voiceGapTimer);
        this.voiceGapTimer = null;
      }
      this.clearVoiceTimers();
      const utterance = this.voiceUtterance;
      this.voiceUtterance = null;
      if (utterance && typeof window.speechSynthesis !== "undefined") {
        try {
          window.speechSynthesis.cancel();
        } catch (error) {
          // 忽略取消朗读异常
        }
      }
      const audio = this.voiceAudioEl;
      if (audio) {
        audio.onended = null;
        audio.onerror = null;
        audio.onplaying = null;
        try {
          audio.pause();
          audio.removeAttribute("src");
          if (typeof audio.load === "function") audio.load();
        } catch (error) {
          // 忽略播放器清理异常
        }
      }
      this.releaseVoiceObjectUrl();
    },

    toggleFilter() {
      this.isFilterOpen = !this.isFilterOpen;
    },

    toggleFilter1(item) {
      // 依据当前实际展开状态取反，避免首次点击因状态未初始化而无效
      this.$set(
        this.isAnswerOpen,
        item.id,
        this.isAnswerTextOpen(item) ? 0 : 1
      );
    },

    hasRichContent(html) {
      const text = String(html || "");
      return !(
        text.replace(/<[^>]*>/g, "").trim() === "" &&
        !/(img|video|audio)/i.test(text)
      );
    },

    isPaperTextOpen(id) {
      return !!this.paperTextOpen[id];
    },

    togglePaperText(id) {
      this.$set(this.paperTextOpen, id, !this.paperTextOpen[id]);
    },

    isPaperGroupOpen(key) {
      return !!this.paperListOpen[key];
    },

    togglePaperGroup(key) {
      this.$set(this.paperListOpen, key, !this.paperListOpen[key]);
    },

    isCardQuestionOpen(item) {
      const state = this.cardQuestionOpen[item.id];
      return state === undefined ? this.hasRichContent(item.question) : !!state;
    },

    toggleCardQuestion(item) {
      this.$set(this.cardQuestionOpen, item.id, !this.isCardQuestionOpen(item));
    },

    isAnswerTextOpen(item) {
      if (this.showAllAnswer) return true;
      const state = this.isAnswerOpen[item.id];
      if (state !== undefined) return state == 1;
      // 题卡题目有内容时默认收起答案，否则保持原逻辑（有答案内容则展开）
      if (this.hasRichContent(item.question)) return false;
      return this.hasRichContent(item.answer);
    },

    isAnalysisOpen(item) {
      const state = this.analysisOpen[item.id];
      if (state !== undefined) return !!state;
      // 开启“自动展开全部答案区域”时保持原逻辑
      if (!this.showAllAnswer && this.hasRichContent(item.question))
        return false;
      return this.hasRichContent(item.correctIdea);
    },

    toggleAnalysis(item) {
      this.$set(this.analysisOpen, item.id, !this.isAnalysisOpen(item));
    },

    updateError() {
      const users = this.splitUsers(this.form.user);
      if (users.length === 0 || !this.form.subject?.trim()) {
        alert("用户、科目为必填项，用以分类题目！");
        return;
      }

      this.updateTList();
      this.updateQList();
      this.updateCList();
      const index = this.mistaker.findIndex(
        (item) => item.id === this.editingId
      );
      if (index !== -1) {
        const firstUser = this.getFirstUser(this.form.user);
        let formData = { ...this.form };
        delete formData.questionTypeSummary;
        delete formData.questionTypeImgUrls;

        // 完整试卷：若本题引用其他错题的试卷，把修改写回持有者，
        // 使所有共享该试卷的错题同步更新，本题保持引用
        const oldHolder = this.resolveOriginalTextHolder(this.mistaker[index]);
        const isRefItem = oldHolder && oldHolder.id !== this.editingId;
        if (isRefItem) {
          oldHolder.originalText = (formData.originalText || "").trim();
          this.$set(
            oldHolder,
            "originalAudios",
            (formData.originalAudios || []).slice()
          );
          formData.originalText = "";
          formData.originalTextRef = oldHolder.id;
          formData.originalAudios = [];
        }

        this.mistaker.splice(index, 1, {
          ...formData,
          id: this.editingId,
          user: firstUser,
        });
        this.dedupeOriginalText(this.mistaker[index]);
        if (isRefItem) this.dedupeOriginalText(oldHolder);
        const otherUsers = this.getOtherUsers(this.form.user);
        if (otherUsers.length > 0) {
          const maxId =
            this.mistaker.length > 0
              ? Math.max(...this.mistaker.map((item) => item.id))
              : 0;

          otherUsers.forEach((user, idx) => {
            const newId = maxId + idx + 1;
            const newError = {
              ...formData,
              id: newId,
              user: user.trim(),
            };
            this.mistaker.push(newError);
            this.dedupeOriginalText(newError);
          });
        }
        this.tempUser = this.form.user.trim();
        this.tempSubject = this.form.subject.trim();
        this.tempSubClass = this.form.subClass.trim();
        this.isEditing = false;
        alert(
          `成功更新错题！${
            otherUsers.length > 0
              ? `并为其他 ${otherUsers.length} 个用户创建了新题`
              : ""
          }`
        );
        if (this.fromPage == "1") this.switchView("printPaper");
        else if (this.fromPage == "2") this.switchView("test");
        else if (this.fromPage == "4") this.switchView("cardList");
        else if (this.fromPage == "5") {
          this.switchView("home");
          setTimeout(() => {
            this.isEditing = false;
            this.switchView("add");
          }, 100);
        } else this.switchView("list");
        this.resetForm();
        this.fromPage = "";
      }
    },

    updateTList() {
      let tl = this.taskList.find(
        (item) =>
          item.subject === this.form.subject.trim() &&
          item.subClass === this.form.subClass.trim()
      );
      if (tl) {
        if (!this.form.improveMethod?.trim()) {
          const index = this.taskList.findIndex(
            (item) =>
              item.subject === this.form.subject.trim() &&
              item.subClass === this.form.subClass.trim()
          );
          if (index > -1) {
            this.taskList.splice(index, 1);
          }
          return;
        }
        tl.improveMethod = this.form.improveMethod?.trim();
      } else if (
        this.form.subClass.trim() &&
        this.form.subject?.trim() &&
        this.form.improveMethod?.trim()
      ) {
        const newA = {
          subject: this.form.subject?.trim(),
          subClass: this.form.subClass?.trim(),
          improveMethod: this.form.improveMethod?.trim(),
          completedToday: false,
          completionHistory1: [],
          completionHistory2: [],
        };
        this.taskList.push(newA);
      }
    },

    updateSList() {
      if (this.isEditingSubjectSummary) {
        let index = this.form.index;
        this.finalSubjectSummary[index].subjectSummary =
          this.form.subjectSummary?.trim() || "";
        this.finalSubjectSummary[index].subjectImgUrls =
          [...this.form.subjectImgUrls] || [];
        this.finalSubjectSummary[index].title = this.form.title?.trim() || "";
        this.isEditingSubjectSummary = false;
      } else {
        const newSubjectSummary = {
          title: this.form.title || "",
          subjectSummary: this.form.subjectSummary?.trim() || "",
          subjectImgUrls: [...this.form.subjectImgUrls] || [],
        };
        this.finalSubjectSummary.push(newSubjectSummary);
      }
      alert("文档汇总已保存！");
      this.closeSubjectSummaryModal();
    },

    updateCList() {
      if (
        this.form.cheatSheet?.replace(/<[^>]*>/g, "").trim() == "" &&
        !/(img|video|audio)/i.test(this.form.cheatSheet || "")
      )
        return;
      const userInput = this.form.user?.trim() || "";

      // 如果用户名包含空格，则分割成多个用户名
      if (userInput.includes(" ")) {
        const userList = userInput
          .split(/\s+/)
          .filter((user) => user.length > 0);

        // 为每个用户名执行保存操作
        userList.forEach((singleUser) => {
          const cs = this.finalCheatSheet.find(
            (item) =>
              item.user === singleUser && item.subject == this.form.subject
          );

          if (cs) {
            cs.cheatSheet = this.form.cheatSheet;
          } else {
            const newItem = {
              subject: this.form.subject?.trim() || "",
              user: singleUser,
              cheatSheet: this.form.cheatSheet || "",
            };
            this.finalCheatSheet.push(newItem);
          }
        });
      } else {
        const cs = this.finalCheatSheet.find(
          (item) => item.user === userInput && item.subject == this.form.subject
        );

        if (cs) {
          cs.cheatSheet = this.form.cheatSheet;
        } else {
          const newItem = {
            subject: this.form.subject?.trim() || "",
            user: userInput,
            cheatSheet: this.form.cheatSheet || "",
          };
          this.finalCheatSheet.push(newItem);
        }
      }

      this.showCSModal = false;
    },

    imageCompressionSettings() {
      const rawSide = Number(this.imageMaxSide);
      const rawQuality = Number(this.imageWebpQuality);
      return {
        maxSide: Number.isFinite(rawSide)
          ? Math.min(5000, Math.max(100, Math.round(rawSide)))
          : 1800,
        quality: Number.isFinite(rawQuality)
          ? Math.min(1, Math.max(0.1, rawQuality))
          : 0.8,
      };
    },
    normalizeImageCompressionSettings() {
      const settings = this.imageCompressionSettings();
      this.imageMaxSide = settings.maxSide;
      this.imageWebpQuality = settings.quality;
      this.saveToForage();
    },
    parseImageCompressionSettings(settings) {
      const parts = String(settings || "").split(":::");
      // 第 9 段为增亮开关标记 b1/b0；旧格式该位置是图片质量（数字，含 0/1），
      // 用正则区分，避免把旧数据误读成开关。
      const brightenFlag = parts.length >= 9 ? parts[8] : "";
      const hasBrightenFlag = /^b[01]$/.test(brightenFlag);
      const legacyPaperSide = Number(parts[6]);
      const legacyOtherSide = Number(parts[7]);
      const rawSide =
        parts.length >= 9 && !hasBrightenFlag && legacyPaperSide > 0
          ? Math.max(legacyPaperSide, legacyOtherSide > 0 ? legacyOtherSide : 0)
          : legacyPaperSide;
      const rawQuality = Number(
        parts[parts.length >= 9 && !hasBrightenFlag ? 8 : 7]
      );
      return {
        maxSide:
          Number.isFinite(rawSide) && rawSide > 0
            ? Math.min(5000, Math.max(100, Math.round(rawSide)))
            : 1800,
        quality:
          Number.isFinite(rawQuality) && rawQuality > 0
            ? Math.min(1, Math.max(0.1, rawQuality))
            : 0.8,
        autoBrighten: hasBrightenFlag ? brightenFlag === "b1" : true,
      };
    },

    // 富文本图片统一先转 WebP，再以 base64 插入，仍沿用现有 JSON 存储方式。
    imageFileToWebpDataUrl(file) {
      const { quality, maxSide } = this.imageCompressionSettings();
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = async (event) => {
          try {
            const dataUrl = String(event.target.result || "");
            resolve(await this.imageDataUrlToWebp(dataUrl, quality, maxSide));
          } catch (error) {
            reject(error);
          }
        };
        reader.onerror = () =>
          reject(reader.error || new Error("图片读取失败"));
        reader.readAsDataURL(file);
      });
    },
    async handleEditorImageUpload(file, insertFn) {
      try {
        const webpUrl = await this.imageFileToWebpDataUrl(file);
        insertFn(webpUrl, file.name, webpUrl);
      } catch (error) {
        console.warn("图片读取或转换失败：", error);
        alert("图片插入失败，请重试！");
      }
    },
    handleEditorImagePaste(editor, event) {
      const clipboard = event.clipboardData;
      if (!clipboard) return true;
      const files = Array.from(clipboard.files || []).filter((file) =>
        /^image\//i.test(file.type)
      );
      const html = clipboard.getData("text/html") || "";
      const hasEmbeddedImage =
        /data:image\/(?!gif;base64|webp;base64)[a-z0-9.+-]+;base64,/i.test(
          html
        );
      if (!files.length && !hasEmbeddedImage) return true;

      event.preventDefault();
      this.insertEditorPasteAsWebp(editor, files, html);
      return false;
    },
    async insertEditorPasteAsWebp(editor, files, html) {
      try {
        editor.restoreSelection();
        if (files.length) {
          // 逐张转换、逐张插入，既保持粘贴顺序，也避免同时解码多张大图。
          for (const file of files) {
            const webpUrl = await this.imageFileToWebpDataUrl(file);
            if (editor.isDestroyed) return;
            editor.dangerouslyInsertHtml(`<img src="${webpUrl}" alt="" />`);
          }
        } else {
          // 从网页或其他富文本复制时，图片可能只存在于 HTML 中而没有 File。
          const { quality, maxSide } = this.imageCompressionSettings();
          const result = await this.compressJsonImagesToWebp(
            { html },
            quality,
            maxSide
          );
          if (editor.isDestroyed) return;
          editor.dangerouslyInsertHtml(result.html);
        }
      } catch (error) {
        console.warn("粘贴图片读取或转换失败：", error);
        alert("图片粘贴失败，请重试！");
      }
    },

    async canvasToWebpDataUrl(canvas, quality) {
      // 优先使用浏览器原生编码；Safari 若回退成 PNG，则改用 WASM 编码器。
      if (!this._useWasmWebpEncoder) {
        try {
          const nativeDataUrl = canvas.toDataURL("image/webp", quality);
          if (/^data:image\/webp;base64,/i.test(nativeDataUrl)) {
            return nativeDataUrl;
          }
        } catch (error) {
          console.warn("浏览器原生 WebP 编码失败，改用 WASM：", error);
        }
        this._useWasmWebpEncoder = true;
      }

      const encode = (await import("@jsquash/webp/encode")).default;
      const ctx = canvas.getContext("2d");
      const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
      const webpBuffer = await encode(imageData, {
        quality: Math.round(quality * 100),
      });
      const webpBlob = new Blob([webpBuffer], { type: "image/webp" });
      const webpDataUrl = await new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = () => resolve(String(reader.result || ""));
        reader.onerror = () =>
          reject(reader.error || new Error("WebP 图片读取失败"));
        reader.readAsDataURL(webpBlob);
      });
      if (!/^data:image\/webp;base64,/i.test(webpDataUrl)) {
        throw new Error("当前浏览器未能生成 WebP 图片");
      }
      return webpDataUrl;
    },

    // 单张图片转 WebP；已有 WebP 仅在超过 maxSide 时缩小，避免重复压缩损失质量。
    // maxSide: 长边上限，超过则等比缩小；传 0 表示不缩放
    async imageDataUrlToWebp(dataUrl, quality = 0.7, maxSide = 800) {
      if (
        !/^data:image\/[a-z0-9.+-]+;base64,/i.test(dataUrl || "") ||
        /^data:image\/gif;base64,/i.test(dataUrl || "")
      )
        return dataUrl;
      try {
        const res = await this.compressJsonImagesToWebp(
          { url: dataUrl },
          quality,
          maxSide,
          false,
          true
        );
        return res.url || dataUrl;
      } catch (error) {
        console.warn("图片转换webp失败，保留原图：", error);
        return dataUrl;
      }
    },

    async compressJsonImagesToWebp(
      jsonData,
      quality = 0.7,
      maxSide = 0,
      strict = false,
      resizeExistingWebp = false
    ) {
      // 直接在原数据上替换图片，避免整份数据 JSON 深拷贝导致内存占用翻倍
      const data = jsonData;

      // 匹配所有 base64 图片；GIF 始终保留，已有 WebP 默认不重复处理
      const base64ImageRegex =
        /data:image\/[a-z0-9.+-]+;base64,[A-Za-z0-9+/=]+/gi;
      const isUnconvertedImage = (value) =>
        /^data:image\/(?!gif;base64)[a-z0-9.+-]+;base64,/i.test(value) &&
        (resizeExistingWebp || !/^data:image\/webp;base64,/i.test(value));
      const resolveMaxSide = (key, obj) =>
        typeof maxSide === "function" ? maxSide(key, obj) : maxSide;
      const markAttachmentAsWebp = (obj) => {
        obj.type = "image/webp";
        if (typeof obj.name === "string" && obj.name) {
          obj.name = obj.name.replace(/\.[^.]+$/, "") + ".webp";
        }
      };
      const encodeCanvas = this.canvasToWebpDataUrl.bind(this);
      const autoBrightenEnabled = this.imageAutoBrighten !== false;
      // 暗图增亮：按整图直方图做逐通道白平衡 + 白点/黑点拉伸，解决拍照试卷
      // 纸面发灰、偏黄的问题。p90 亮度落在 [140,205] 之外（已够亮或本就是
      // 暗色系截图）时跳过；处理后的图 p90 会超出上限，重复转换天然幂等。
      const brightenCanvasIfDark = (ctx, width, height) => {
        const imageData = ctx.getImageData(0, 0, width, height);
        const d = imageData.data;
        const chHist = [
          new Uint32Array(256),
          new Uint32Array(256),
          new Uint32Array(256),
        ];
        const lumHist = new Uint32Array(256);
        for (let i = 0; i < d.length; i += 4) {
          chHist[0][d[i]]++;
          chHist[1][d[i + 1]]++;
          chHist[2][d[i + 2]]++;
          lumHist[
            (0.2126 * d[i] + 0.7152 * d[i + 1] + 0.0722 * d[i + 2]) | 0
          ]++;
        }
        const total = width * height;
        const percentile = (hist, q) => {
          const target = total * q;
          let acc = 0;
          for (let v = 0; v < 256; v++) {
            acc += hist[v];
            if (acc >= target) return v;
          }
          return 255;
        };
        const lumP90 = percentile(lumHist, 0.9);
        if (lumP90 < 140 || lumP90 > 205) return;
        // 强度 0.75：纸面约 175→215，且不会把橙色/浅色批注洗成白色
        const strength = 0.75;
        const targetWhite = 245;
        const black = [0, 1, 2].map((c) =>
          Math.min(percentile(chHist[c], 0.05), 64)
        );
        const white = [0, 1, 2].map((c) => percentile(chHist[c], 0.9));
        const gain = [0, 1, 2].map(
          (c) => targetWhite / Math.max(1, white[c] - black[c])
        );
        for (let i = 0; i < d.length; i += 4) {
          for (let c = 0; c < 3; c++) {
            const inv = d[i + c];
            const corrected = (inv - black[c]) * gain[c];
            d[i + c] = Math.round(
              inv * (1 - strength) +
                Math.min(255, Math.max(0, corrected)) * strength
            );
          }
        }
        ctx.putImageData(imageData, 0, 0);
      };

      // 递归遍历 JSON 所有字段，替换图片
      async function traverseAndReplace(obj) {
        if (!obj || typeof obj !== "object") return obj;

        // 思维导图附件只存裸 base64，需要借助同对象的 type 判断并补齐 data URL。
        const attachmentType = String(obj.type || "");
        if (
          typeof obj.data === "string" &&
          obj.data &&
          /^image\//i.test(attachmentType) &&
          !/^image\/gif(?:;|$)/i.test(attachmentType) &&
          (resizeExistingWebp || !/^image\/webp(?:;|$)/i.test(attachmentType))
        ) {
          try {
            const webpBase64 = await base64ToWebp(
              `data:${attachmentType};base64,${obj.data}`,
              quality,
              resolveMaxSide("data", obj)
            );
            obj.data = webpBase64.slice(webpBase64.indexOf(",") + 1);
            markAttachmentAsWebp(obj);
          } catch (e) {
            console.warn("图片附件压缩失败:", e);
            if (strict) throw e;
          }
          await new Promise((resolve) => setTimeout(resolve, 0));
        }

        for (const key in obj) {
          const value = obj[key];

          if (typeof value === "string") {
            const matches = value.match(base64ImageRegex) || [];
            let newValue = value;
            for (const base64 of matches) {
              if (!isUnconvertedImage(base64)) continue;
              try {
                const webpBase64 = await base64ToWebp(
                  base64,
                  quality,
                  resolveMaxSide(key, obj)
                );
                newValue = newValue.replace(base64, webpBase64);
              } catch (e) {
                console.warn("图片压缩失败:", e);
                if (strict) throw e;
              }
              // 让出一帧，给浏览器回收大图/画布内存的机会，避免内存持续堆积
              await new Promise((resolve) => setTimeout(resolve, 0));
            }
            obj[key] = newValue;
            // 资料附件使用完整 data URL，转换后同步修正 MIME 和扩展名。
            if (
              newValue !== value &&
              key === "base64" &&
              /^image\//i.test(String(obj.type || ""))
            ) {
              markAttachmentAsWebp(obj);
            }
          } else if (typeof value === "object") {
            await traverseAndReplace(value);
          }
        }
        return obj;
      }
      function base64ToWebp(base64, quality, maxSide) {
        return new Promise((resolve, reject) => {
          const img = new Image();
          const isWebp = /^data:image\/webp;base64,/i.test(base64);
          const release = () => {
            if (canvas) {
              canvas.width = 0;
              canvas.height = 0;
            }
            img.src = "";
          };
          let canvas;
          img.crossOrigin = "anonymous";
          img.onload = async () => {
            try {
              let width = img.naturalWidth || img.width;
              let height = img.naturalHeight || img.height;
              const longestSide = Math.max(width, height);
              if (isWebp && (!maxSide || longestSide <= maxSide)) {
                release();
                resolve(base64);
                return;
              }
              // 长边超过上限时等比缩小，直接减少存储体积
              if (maxSide && longestSide > maxSide) {
                const scale = maxSide / longestSide;
                width = Math.max(1, Math.round(width * scale));
                height = Math.max(1, Math.round(height * scale));
              }
              canvas = document.createElement("canvas");
              canvas.width = width;
              canvas.height = height;
              const ctx = canvas.getContext("2d");
              ctx.drawImage(img, 0, 0, width, height);
              // 仅处理非 WebP 源：已转码的图再次经过（如导出重处理）不重复增亮
              if (autoBrightenEnabled && !isWebp) {
                brightenCanvasIfDark(ctx, width, height);
              }
              const webpBase64 = await encodeCanvas(canvas, quality);
              release();
              resolve(webpBase64);
            } catch (e) {
              release();
              reject(e);
            }
          };

          img.onerror = () => reject(new Error("图片解码失败"));
          img.src = base64;
        });
      }

      return await traverseAndReplace(data);
    },

    async normalizeJsonImagesForExport(exportData) {
      // 转换会就地修正响应式数据，期间不触发自动保存，避免重复同步。
      this._normalizingJsonImages = true;
      try {
        const { quality, maxSide } = this.imageCompressionSettings();
        await this.compressJsonImagesToWebp(
          exportData,
          quality,
          maxSide,
          true,
          true
        );
      } finally {
        this._normalizingJsonImages = false;
      }
    },

    updateQList() {
      if (
        this.form.questionTypeSummary?.replace(/<[^>]*>/g, "").trim() == "" &&
        !/(img|video|audio)/i.test(this.form.questionTypeSummary || "") &&
        this.form.questionTypeImgUrls?.length == 0
      ) {
        const index = this.finalQuestionTypeSummary.findIndex(
          (i) =>
            i.subject === this.form.subject?.trim() &&
            i.subClass === this.form.subClass?.trim()
        );
        if (index > -1) {
          this.finalQuestionTypeSummary.splice(index, 1);
        }
        return;
      }

      if (!this.form.subject?.trim() || !this.form.subClass?.trim()) {
        alert("用户名、科目、考点为必填项，用以归纳汇总！");
        return;
      }
      const userArray = this.form.user
        .trim()
        .split(/\s+/)
        .filter((user) => user.trim());

      if (userArray.length === 0) {
        alert("用户名不能为空！");
        return;
      }

      if (this.isEditing && this.showQuestionTypeSummaryModal) {
        const isTItemInNewUsers = userArray.some(
          () =>
            this.form.subject?.trim() === this.tItem.subject &&
            this.form.subClass?.trim() === this.tItem.subClass
        );

        if (!isTItemInNewUsers) {
          const index = this.finalQuestionTypeSummary.findIndex(
            (item) => item === this.tItem
          );
          if (index > -1) {
            this.finalQuestionTypeSummary.splice(index, 1);
          }
        }
      }
      userArray.forEach(() => {
        let qs = this.finalQuestionTypeSummary.find(
          (item) =>
            item.subject === this.form.subject.trim() &&
            item.subClass === this.form.subClass.trim()
        );

        if (qs) {
          qs.dIndex = Date.now();
          qs.questionTypeSummary = this.form.questionTypeSummary?.trim() || "";
          qs.questionTypeImgUrls = [...(this.form.questionTypeImgUrls || [])];
        } else {
          const newA = {
            dIndex: Date.now(),
            subject: this.form.subject.trim(),
            subClass: this.form.subClass.trim(),
            questionTypeSummary: this.form.questionTypeSummary?.trim() || "",
            questionTypeImgUrls: [...(this.form.questionTypeImgUrls || [])],
            importantLevel: 0,
          };
          this.finalQuestionTypeSummary.push(newA);
        }
      });
      if (this.isEditing) this.switchView("questionTypeSummary");
      else this.switchView("home");

      if (this.isEditing) {
        this.isEditing = false;
      }
    },

    switchView(view) {
      // 离开试卷编辑页时清理编辑态，避免下次进入普通添加页仍显示编辑界面
      if (
        this.currentView === "paperAdd" &&
        view !== "paperAdd" &&
        this.paperEditTarget
      ) {
        this.paperEditTarget = null;
        this.paperAddForm = { addDate: "", originalImgUrls: [], questions: [] };
      }
      if (view !== "readingCard" && this.isReadingCard) this.stopReadingCards();
      if (this.currentView == "questionTypeSummary" && view == "add")
        this.showQuestionTypeSummaryModal = true;
      else this.showQuestionTypeSummaryModal = false;
      this.currentView = view;
      // 离开导图视图时恢复错题本顶栏（Mindmap 组件会被 v-if 销毁）
      if (view !== "mindMaps") this.mindmapPage = "home";
      if (view === "add") {
        if (!this.isEditing) {
          this.selectedDate = new Date().toLocaleDateString("sv-SE");
          this.resetForm();
        }
      } else if (view === "list") {
        this.editingCorrectIdeaIds = {};
        this.isAllExpanded = true;
        this.$nextTick(() => {
          const savedScrollRaw = window.localStorage.getItem(
            "mistakebook_list_scroll"
          );
          if (savedScrollRaw) {
            const restoreScroll = () => {
              let scrollData;
              try {
                scrollData = JSON.parse(savedScrollRaw);
              } catch {
                return;
              }
              if (scrollData.questionId) {
                const targetEl = document.querySelector(
                  `.error-item[data-id="${scrollData.questionId}"]`
                );
                if (targetEl) {
                  targetEl.scrollIntoView({
                    behavior: "instant",
                    block: "start",
                  });
                  const emToPx =
                    parseFloat(
                      getComputedStyle(document.documentElement).fontSize
                    ) * 4.2;
                  window.scrollBy({
                    top: -emToPx,
                    behavior: "instant",
                  });
                }
              }
            };
            requestAnimationFrame(() => {
              requestAnimationFrame(() => {
                requestAnimationFrame(() => {
                  restoreScroll();
                });
              });
            });
          }
          window.localStorage.removeItem("mistakebook_list_scroll");
        });
      } else if (view === "subjectSummary") {
        this.collapseAllSubjectSummaries();
      }
    },
    showSetting() {
      this.showSettingModal = true;
    },

    createPaperQuestion() {
      this.paperQuestionSeq += 1;
      return {
        uid: this.paperQuestionSeq,
        subClass: "",
        question: "",
        answer: "",
        correctIdea: "",
        errorType: "",
        reviewDate: "0,0",
        importantLevel: 0,
        sourcePapers: [],
        audios: [],
        lastCropPaperIndex: null,
        sections: {
          questionCard: false,
          answerAnalysis: false,
          analysis: false,
          marks: false,
        },
      };
    },

    async openPaperAdd() {
      this.closeCrop();
      const draft = await this.loadPaperAddDraft();
      if (draft) {
        // 自动加载上次保存的草稿，继续编辑
        this.paperAddForm = draft.form;
        // 兼容旧草稿：补齐新增的试卷标签字段，保证 Vue2 响应式
        (this.paperAddForm.originalImgUrls || []).forEach((p) => {
          if (p.paperTags === undefined) this.$set(p, "paperTags", "");
        });
        this.paperSeq = draft.seq || 0;
        this.paperAddSaving = false;
        this.switchView("paperAdd");
        return;
      }
      this.paperSeq = 0;
      this.paperAddForm = {
        addDate: new Date().toLocaleDateString("sv-SE"),
        originalImgUrls: [],
        questions: [],
      };
      this.paperAddSaving = false;
      this.paperEditTarget = null;
      this.switchView("paperAdd");
    },

    // 试卷列表：找出引用了该试卷任一图片的所有错题记录（含“仅试卷”记录）
    paperMatchingItems(paper) {
      const urls = (paper && paper.urls) || [];
      if (!urls.length) return [];
      const hasUrl = (html) =>
        urls.some(
          (u) =>
            html.indexOf(`src="${u}"`) !== -1 ||
            html.indexOf(`src='${u}'`) !== -1
        );
      return (this.mistaker || []).filter((item) =>
        hasUrl(this.getOriginalText(item) || "")
      );
    },

    // 删除若干错题记录；若外部记录引用了将被删除的持有者，先把试卷内容迁移给它们
    removeMistakerRecordsById(ids) {
      const idSet = new Set(ids);
      if (!idSet.size) return;
      (this.mistaker || []).forEach((item) => {
        const refId = item.originalTextRef;
        if (!refId || idSet.has(item.id) || !idSet.has(refId)) return;
        const holder = this.mistaker.find((i) => i.id === refId);
        if (!holder) return;
        item.originalText = holder.originalText || "";
        this.$set(
          item,
          "originalAudios",
          (holder.originalAudios || []).map((clip) => ({ ...clip }))
        );
        this.$delete(item, "originalTextRef");
      });
      const removeById = (arr) => {
        const idxs = [];
        (arr || []).forEach((item, idx) => {
          if (idSet.has(item.id)) idxs.push(idx);
        });
        idxs.reverse().forEach((idx) => arr.splice(idx, 1));
      };
      removeById(this.mistaker);
      removeById(this.filteredMistaker);
    },

    // 从试卷列表进入编辑：把该试卷及其题目回填到「从试卷添加题目」表单
    editPaper(paper, group) {
      const urls = (paper && paper.urls) || [];
      if (!urls.length) {
        alert("该试卷没有可编辑的图片。");
        return;
      }
      const items = this.paperMatchingItems(paper);
      this.paperSeq = 0;
      const allAudios = (this.getOriginalAudios(paper.record) || []).map(
        (clip) => ({ ...clip })
      );
      const newPapers = urls.map((url, i) => ({
        id: ++this.paperSeq,
        url,
        user: (group && group.user) || paper.user || "",
        subject: (group && group.subject) || paper.subject || "",
        paperTags: String(paper.paperTags || ""),
        // 原试卷音频挂在内容持有者上，整体放到第一张试卷，避免重复
        audios: i === 0 ? allAudios : [],
      }));
      const questions = items
        .filter((item) => !item.standalonePaper)
        .map((item) => {
          const q = this.createPaperQuestion();
          q.subClass = item.subClass || "";
          q.question = item.question || "";
          q.answer = item.answer || "";
          q.correctIdea = item.correctIdea || "";
          q.errorType = item.errorType || "";
          q.reviewDate = item.reviewDate || "0,0";
          q.importantLevel = item.importantLevel || 0;
          q.audios = (item.questionAudios || []).map((clip) => ({ ...clip }));
          const html = this.getOriginalText(item) || "";
          const matched = newPapers
            .map((p, idx) => ({ p, idx }))
            .filter(
              ({ p }) =>
                html.indexOf(`src="${p.url}"`) !== -1 ||
                html.indexOf(`src='${p.url}'`) !== -1
            );
          q.sourcePapers = matched.map(({ p }) => p.id);
          if (matched.length) q.lastCropPaperIndex = matched[0].idx;
          q.sections.questionCard = true;
          q.sections.answerAnalysis = true;
          q.sections.analysis = this.hasRichContent(q.correctIdea);
          // 记住来源记录 id：保存时复用题号，保留历史；未出现的记录即被用户删除
          q._editRecordId = item.id;
          return q;
        });
      this.paperAddForm = {
        addDate:
          paper.record?.addDate ||
          paper.addDate ||
          new Date().toLocaleDateString("sv-SE"),
        originalImgUrls: newPapers,
        questions,
      };
      this.paperEditTarget = {
        urls: urls.slice(),
        itemIds: items.map((item) => item.id),
      };
      this.switchView("paperAdd");
    },

    deletePaper(paper) {
      if (!confirm("删除此试卷和其上所有相关题目吗？")) return;
      const items = this.paperMatchingItems(paper);
      if (!items.length) {
        alert("未找到该试卷的相关记录。");
        return;
      }
      try {
        this.removeMistakerRecordsById(items.map((item) => item.id));
        if (this.currentView === "test") this.startTest();
        const questionCount = items.filter(
          (item) => !item.standalonePaper
        ).length;
        alert(`已删除该试卷及 ${questionCount} 道相关题目。`);
      } catch (error) {
        console.error("删除试卷失败：", error);
        alert("删除失败，请重试！");
      }
    },

    cancelPaperEdit() {
      if (!confirm("放弃本次修改并返回试卷列表吗？")) return;
      this.paperEditTarget = null;
      this.paperAddForm = { addDate: "", originalImgUrls: [], questions: [] };
      this.switchView("paperList");
    },

    // 清理旧版本遗留在浏览器（localStorage / IndexedDB）中的草稿，避免与服务器草稿混淆
    clearLegacyPaperAddDraft() {
      try {
        localStorage.removeItem("mistakebook-paper-add-draft");
        indexedDB.deleteDatabase("mistakebook-drafts");
      } catch (error) {
        console.error("清理旧草稿失败：", error);
      }
    },

    // 草稿在服务器上的路径：与 mistakebook.json 同目录，其它浏览器也可读取
    paperAddDraftPath() {
      if (!this.user) return "";
      return "/files/!PDJ/user-" + this.user.username + "/paperAddDraft.json";
    },

    async loadPaperAddDraft() {
      if (!this.user) return null;
      // 读取阶段只读不写，草稿原样保留
      try {
        const res = await api.fetch(this.paperAddDraftPath());
        let draft;
        if (typeof res.content === "string") {
          draft = JSON.parse(res.content || "{}");
        } else if (typeof res.content === "object" && res.content !== null) {
          draft = res.content;
        } else {
          return null;
        }
        if (!draft || !draft.form || !Array.isArray(draft.form.questions)) {
          return null;
        }
        draft.form.originalImgUrls = (draft.form.originalImgUrls || []).map(
          (paper) => ({
            ...paper,
            audios: Array.isArray(paper.audios) ? paper.audios : [],
          })
        );
        draft.form.questions = draft.form.questions.map((question) => ({
          ...question,
          sections: {
            questionCard: false,
            answerAnalysis: false,
            analysis: false,
            marks: false,
            ...(question.sections || {}),
          },
          sourcePapers: question.sourcePapers || [],
          audios: Array.isArray(question.audios) ? question.audios : [],
        }));
        return draft;
      } catch (error) {
        // 文件不存在（404）或读取失败时，视为无草稿
        console.warn("读取服务器草稿失败：", error);
        return null;
      }
    },

    async removePaperAddDraft() {
      if (!this.user) return;
      try {
        await api.remove(this.paperAddDraftPath());
      } catch (error) {
        // 草稿不存在（404）等情况无需报错
        console.warn("删除服务器草稿失败：", error);
      }
    },

    async savePaperAddDraft() {
      if (this.paperDraftSaving || this.paperImageUploading) return;
      if (!this.user) {
        this.notifyLoginExpired(true);
        return;
      }
      alert(
        "将当前内容暂存到服务器（与错题本同目录），其它浏览器可读取并继续编辑。暂存后将退出当前页面。暂存的草稿将在点击'全部保存'时自动清除。(tips: 可用手机拍照并上传试卷，并存为草稿，然后在电脑浏览器中进行更精准的编辑。)"
      );
      this.paperDraftSaving = true;
      try {
        // 先序列化，避免把响应式代理对象写入
        const draft = JSON.parse(
          JSON.stringify({ form: this.paperAddForm, seq: this.paperSeq })
        );
        const jsonStr = JSON.stringify(draft, null, 2);
        await api.post(this.paperAddDraftPath(), jsonStr, true);
        // 清理旧版本遗留在浏览器中的草稿，避免与服务器草稿混淆
        this.clearLegacyPaperAddDraft();
      } catch (error) {
        console.error("保存草稿到服务器失败：", error);
        alert("草稿保存失败：请检查网络连接后重试。");
        this.paperDraftSaving = false;
        return;
      }
      this.paperDraftSaving = false;
      this.cancelPaperAdd();
    },

    cancelPaperAdd() {
      this.closeCrop();
      this.paperAddForm = {
        addDate: "",
        originalImgUrls: [],
        questions: [],
      };
      this.switchView("home");
    },

    async previewPaperImages(e) {
      if (this.paperImageUploading) return;
      const files = Array.from(e.target.files || []);
      e.target.value = "";
      if (!files.length) return;

      const imageFiles = files.filter((file) => file.type.startsWith("image/"));
      const invalidCount = files.length - imageFiles.length;
      if (!imageFiles.length) {
        alert("请选择图片文件！");
        return;
      }

      // 已有用户/科目只有一个时，自动填入每张新试卷；否则沿用上一次的值
      const defaultUser =
        this.uniqueUsers.length === 1
          ? this.uniqueUsers[0]
          : this.tempUser || "";
      const defaultSubject =
        this.uniqueSubjects.length === 1
          ? this.uniqueSubjects[0]
          : this.tempSubject || "";
      const failedFiles = [];

      this.paperImageUploading = true;
      this.paperUploadProgress = { current: 0, total: imageFiles.length };
      try {
        for (let i = 0; i < imageFiles.length; i++) {
          const file = imageFiles[i];
          this.paperUploadProgress.current = i + 1;
          try {
            const webpUrl = await this.imageFileToWebpDataUrl(file);
            if (!/^data:image\/webp;base64,/i.test(webpUrl || "")) {
              throw new Error("图片未能转换为 WebP");
            }
            this.paperSeq += 1;
            this.paperAddForm.originalImgUrls.push({
              id: this.paperSeq,
              url: webpUrl,
              user: defaultUser,
              subject: defaultSubject,
              paperTags: "",
              audios: [],
            });
            await this.$nextTick();
            await new Promise((resolve) => setTimeout(resolve, 0));
          } catch (error) {
            console.warn("试卷图片转换失败:", file.name, error);
            failedFiles.push(file.name);
          }
        }
      } finally {
        this.paperImageUploading = false;
        this.paperUploadProgress = { current: 0, total: 0 };
      }

      const messages = [];
      if (invalidCount) messages.push(`${invalidCount} 个非图片文件已跳过`);
      if (failedFiles.length) {
        messages.push(
          `${failedFiles.length} 张图片转换失败：${failedFiles.join("、")}`
        );
      }
      if (messages.length) alert(messages.join("；"));
    },

    deletePaperImage(paperId) {
      const idx = this.paperAddForm.originalImgUrls.findIndex(
        (p) => p.id === paperId
      );
      if (idx !== -1) {
        this.paperAddForm.originalImgUrls.splice(idx, 1);
      }
    },

    isPaperMetaMenuOpen(paper, field) {
      const open = this.paperMetaOpen;
      return !!open && open.paper === paper && open.field === field;
    },

    openPaperMetaMenu(paper, field) {
      this.paperMetaOpen = { paper, field };
    },

    togglePaperMetaMenu(paper, field) {
      this.paperMetaOpen = this.isPaperMetaMenuOpen(paper, field)
        ? null
        : { paper, field };
    },

    paperMetaOptions(paper, field) {
      const source = field === "user" ? this.uniqueUsers : this.uniqueSubjects;
      const keyword = String(paper[field] || "")
        .trim()
        .toLowerCase();
      const list = keyword
        ? source.filter((item) => item.toLowerCase().includes(keyword))
        : source;
      return list.slice(0, 60);
    },

    selectPaperMeta(paper, field, value) {
      this.$set(paper, field, value);
      this.paperMetaOpen = null;
      if (document.activeElement && document.activeElement.blur) {
        document.activeElement.blur();
      }
    },

    closePaperMetaMenu(event) {
      const target = event.target;
      if (target && target.closest && target.closest(".paper-meta-combo")) {
        return;
      }
      this.paperMetaOpen = null;
    },

    addPaperQuestion() {
      if (!this.paperAddForm.originalImgUrls.length) {
        alert("请先添加试卷图片！");
        return;
      }
      if (this.paperAutoAdd) {
        this.startPaperAutoAdd();
        return;
      }
      const question = this.createPaperQuestion();
      this.paperAddForm.questions.push(question);
      this.$nextTick(() => {
        document
          .getElementById(`paper-question-${question.uid}`)
          ?.scrollIntoView({ behavior: "smooth", block: "start" });
      });
    },
    // 自动添加：连续截取多张答案截图，再逐张擦除得到题卡题目，最后统一生成多道题
    startPaperAutoAdd() {
      this.paperAutoFlow = true;
      this.paperAutoBaseQuestionNo = this.paperAddForm.questions.length + 1;
      this.paperAutoCropIndex = 0;
      this.paperAutoCrops = [];
      this.paperCropQuestionUid = null;
      this.paperCropField = "";
      const questions = this.paperAddForm.questions;
      const total = this.paperAddForm.originalImgUrls.length;
      let pageIndex = 0;
      for (let i = questions.length - 1; i >= 0; i--) {
        const idx = questions[i].lastCropPaperIndex;
        if (Number.isInteger(idx) && idx >= 0 && idx < total) {
          pageIndex = idx;
          break;
        }
      }
      this.selectPaperCropPage(pageIndex);
    },
    // 把当前裁剪框存为一张答案截图，再重置裁剪框继续框下一道题
    addPaperAutoCrop() {
      if (!this.paperAutoFlow || this.cropMode !== "crop" || !this.cropper)
        return;
      const dataUrl = this.getCurrentCropDataUrl();
      if (!dataUrl || dataUrl === this.imgSrc) return;
      this.paperAutoCrops.push({
        answerUrl: dataUrl,
        cropPaperIndex: this.tempIndex,
        questionUrl: "",
      });
      // 重置裁剪框，保留同一张试卷图片和当前页码
      this.cropper.reset();
      if (document.activeElement && document.activeElement.blur) {
        document.activeElement.blur();
      }
    },
    // 查看已有错题（左侧缩略图入口）
    previewPaperAutoCrop(index) {
      if (!this.paperAutoCrops[index]) return;
      this.previewPaperAutoCropIndex = index;
    },
    closePaperAutoCropPreview() {
      this.previewPaperAutoCropIndex = null;
    },
    // 收起/展开左侧已有错题悬浮条
    togglePaperAutoCropThumbs() {
      this.paperAutoCropThumbsCollapsed = !this.paperAutoCropThumbsCollapsed;
    },
    // 删除一张已有错题；若在擦除阶段删除，顺带修正当前处理下标
    deletePaperAutoCrop(index) {
      if (index < 0 || index >= this.paperAutoCrops.length) return;
      this.paperAutoCrops.splice(index, 1);
      this.previewPaperAutoCropIndex = null;
      if (this.paperAutoCropIndex > index) {
        this.paperAutoCropIndex -= 1;
      } else if (this.paperAutoCropIndex >= this.paperAutoCrops.length) {
        this.paperAutoCropIndex = Math.max(0, this.paperAutoCrops.length - 1);
      }
    },
    // 进入队列中某一张截图的擦除步骤
    startPaperAutoErase() {
      const crop = this.paperAutoCrops[this.paperAutoCropIndex];
      if (!crop) {
        this.closeCrop();
        return;
      }
      this.destroyCropper();
      this.eraserFromCrop = true;
      this.cropMode = "erase";
      this.$nextTick(() => {
        this.initEraserCanvas(crop.answerUrl);
      });
    },
    // 队列全部擦除完成后统一生成题目：每张截图用它自己来源的试卷页
    finishPaperAutoAdd() {
      const imageHtml = (url) =>
        `<p><img src="${url}" alt="试卷截图" style="max-width:100%;height:auto;" /></p>`;
      const questions = this.paperAutoCrops.map((crop) => {
        const question = this.createPaperQuestion();
        question.answer = imageHtml(crop.answerUrl);
        question.question = imageHtml(crop.questionUrl);
        this.$set(question.sections, "questionCard", true);
        this.$set(question.sections, "answerAnalysis", true);
        const sourcePaper =
          this.paperAddForm.originalImgUrls[crop.cropPaperIndex];
        if (sourcePaper) {
          question.sourcePapers = [sourcePaper.id];
          question.lastCropPaperIndex = crop.cropPaperIndex;
        }
        return question;
      });
      if (!questions.length) return;
      this.paperAddForm.questions.push(...questions);
      this.$nextTick(() => {
        document
          .getElementById(`paper-question-${questions[0].uid}`)
          ?.scrollIntoView({ behavior: "smooth", block: "start" });
      });
    },

    deletePaperQuestion(index) {
      const question = this.paperAddForm.questions[index];
      if (!question) return;
      // 已有编辑内容或已截取试卷的题，删除前确认，避免误删
      const hasContent =
        this.hasRichContent(question.question) ||
        this.hasRichContent(question.answer) ||
        this.hasRichContent(question.correctIdea) ||
        (question.audios && question.audios.length > 0) ||
        (question.sourcePapers && question.sourcePapers.length > 0);
      if (
        hasContent &&
        !confirm(`确定删除第 ${index + 1} 道新题吗？已编辑的内容将丢失。`)
      ) {
        return;
      }
      this.paperAddForm.questions.splice(index, 1);
    },

    // 某道题引用的试卷：按当前展示顺序排列（来源试卷 id 稳定，删除其他试卷不影响）
    paperQuestionPapers(question) {
      const ids = (
        question && question.sourcePapers ? question.sourcePapers : []
      ).slice();
      const byId = new Map(
        this.paperAddForm.originalImgUrls.map((p, i) => [
          p.id,
          { paper: p, pos: i },
        ])
      );
      return ids
        .map((id) => byId.get(id))
        .filter(Boolean)
        .sort((a, b) => a.pos - b.pos)
        .map((x) => x.paper);
    },
    // 某道题的用户：来源试卷的用户去重后用空格连接（多用户会拆分生成多道错题）
    paperQuestionUser(question) {
      const set = new Set();
      this.paperQuestionPapers(question).forEach((p) => {
        String(p.user || "")
          .trim()
          .split(/\s+/)
          .filter(Boolean)
          .forEach((u) => set.add(u));
      });
      return [...set].join(" ");
    },
    // 某道题的科目：来源试卷的科目去重后用空格连接
    paperQuestionSubject(question) {
      const set = new Set();
      this.paperQuestionPapers(question).forEach((p) => {
        String(p.subject || "")
          .trim()
          .split(/\s+/)
          .filter(Boolean)
          .forEach((s) => set.add(s));
      });
      return [...set].join(" ");
    },
    // 考点候选：按本题来源试卷的科目过滤；暂无科目时返回全部已有考点
    paperSubClassCandidates(question) {
      const currentSubject = this.paperQuestionSubject(question).trim();
      const subClassesFromMistaker = currentSubject
        ? this.mistaker
            .filter((item) => item.subject?.trim() === currentSubject)
            .map((item) => item.subClass?.trim())
            .filter(Boolean)
        : this.mistaker.map((item) => item.subClass?.trim()).filter(Boolean);
      const subClassesFromSummary = currentSubject
        ? this.finalQuestionTypeSummary
            .filter((item) => item.subject?.trim() === currentSubject)
            .map((item) => item.subClass?.trim())
            .filter(Boolean)
        : this.finalQuestionTypeSummary
            .map((item) => item.subClass?.trim())
            .filter(Boolean);
      return [
        ...new Set([...subClassesFromMistaker, ...subClassesFromSummary]),
      ].sort((a, b) => a.localeCompare(b, "zh-CN", { numeric: true }));
    },

    paperExpectedIds(question, index) {
      // 编辑模式：题号沿用原记录，不显示“将要生成”的新题号
      if (this.paperEditTarget && question._editRecordId) {
        return String(question._editRecordId);
      }
      const maxId = this.mistaker.reduce(
        (max, item) => Math.max(max, Number(item.id) || 0),
        0
      );
      const userCount = Math.max(
        this.splitUsers(this.paperQuestionUser(question)).length,
        1
      );
      const firstId = maxId + index * userCount + 1;
      return userCount > 1
        ? `${firstId}-${firstId + userCount - 1}`
        : String(firstId);
    },

    togglePaperQuestionSection(question, sectionName) {
      this.$set(
        question.sections,
        sectionName,
        !question.sections[sectionName]
      );
    },

    createPaperEditor(el, { question, field }) {
      const placeholders = {
        question:
          "请输入题目，或点击上方按钮从试卷截取。也可使用豆包等为题目图片去除手写，或进行文字识别。",
        answer: "请输入答案，或点击上方按钮从试卷截取",
        correctIdea: "请输入解析",
      };
      const html = question[field] || "";
      el.__paperHtml = html;
      el.__paperEditor = createEditor({
        selector: el,
        html,
        mode: "simple",
        config: {
          placeholder: placeholders[field] || "请输入内容",
          customPaste: this.handleEditorImagePaste,
          MENU_CONF: {
            uploadImage: {
              fieldName: "your-fileName",
              customUpload: this.handleEditorImageUpload,
              base64LimitSize: 100 * 1024 * 1024, // 100M 以下插入 base64
            },
          },
          onChange: (editor) => {
            const value = editor.getHtml();
            el.__paperHtml = value;
            this.$set(question, field, value);
          },
        },
      });
    },

    onPaperImageDblClick(e) {
      const target = e.target;
      if (!target || target.tagName !== "IMG" || !target.src) return;
      e.preventDefault();
      e.stopPropagation();
      this.openImageViewer(target.src);
    },

    // wangeditor 空内容会输出 <p><br></p>，保存前归一化为空串
    normalizePaperHtml(html) {
      const value = (html || "").trim();
      return /^<p>(<br\s*\/?>)?<\/p>$/i.test(value) ? "" : value;
    },

    paperErrorTypeCandidates(question) {
      const defaultErrorTypes = [
        "马虎",
        "审题失误",
        "陷阱",
        "概念不清",
        "知识遗忘",
        "思路错误",
        "易错",
        "时间不足",
        "存疑",
      ];
      const subject = this.paperQuestionSubject(question).trim();
      const subClass = question.subClass?.trim();
      if (!subject || !subClass) return defaultErrorTypes;
      const filteredErrorTypes = [];
      this.mistaker.forEach((item) => {
        if (
          item.subject?.trim() === subject &&
          item.subClass?.trim() === subClass &&
          item.errorType?.trim()
        ) {
          filteredErrorTypes.push(
            ...item.errorType.trim().split(/\s+/).filter(Boolean)
          );
        }
      });
      return [...new Set([...defaultErrorTypes, ...filteredErrorTypes])].sort(
        (a, b) => a.localeCompare(b, "zh-CN", { numeric: true })
      );
    },

    appendPaperErrorType(question, value) {
      const values = (question.errorType || "").split(/\s+/).filter(Boolean);
      this.$set(
        question,
        "errorType",
        [...new Set([...values, value])].join(" ")
      );
    },

    changePaperLevel(question, direction) {
      if (direction === 0 && question.importantLevel > 0) {
        question.importantLevel -= 1;
      } else if (direction === 1 && question.importantLevel < 8) {
        question.importantLevel += 1;
      }
    },

    openPaperQuestionCrop(question, field) {
      if (!this.paperAddForm.originalImgUrls.length) {
        alert("请先添加试卷图片！");
        return;
      }
      this.paperCropQuestionUid = question.uid;
      this.paperCropField = field;
      this.selectPaperCropPage(this.getDefaultCropIndex(question));
    },

    // 计算打开裁剪时默认选中的试卷下标：
    // 优先用本题上次截取的试卷；本题无记录则向前继承最近一道有记录的题；都没有用第一张
    getDefaultCropIndex(question) {
      const total = this.paperAddForm.originalImgUrls.length;
      if (!total) return 0;
      const valid = (idx) => Number.isInteger(idx) && idx >= 0 && idx < total;
      if (valid(question.lastCropPaperIndex)) {
        return question.lastCropPaperIndex;
      }
      const list = this.paperAddForm.questions;
      const pos = list.indexOf(question);
      for (let i = pos - 1; i >= 0; i--) {
        if (valid(list[i].lastCropPaperIndex)) {
          return list[i].lastCropPaperIndex;
        }
      }
      return 0;
    },

    selectPaperCropPage(index) {
      const pageIndex = Number(index);
      const paper = this.paperAddForm.originalImgUrls[pageIndex];
      if (!paper) return;
      this.destroyCropper();
      this.cropMode = "crop";
      this.fromPic = 10;
      this.cropAsNewImage = true;
      this.tempIndex = pageIndex;
      // 先 blur 当前活跃元素，避免移动端输入法残留并在 modal 打开后再次弹出
      if (document.activeElement && document.activeElement.blur) {
        document.activeElement.blur();
      }
      this.imgSrc = paper.url;
      this.$nextTick(() => {
        this.initCropper();
      });
    },

    insertPaperCroppedImage(dataUrl) {
      const question = this.paperAddForm.questions.find(
        (item) => item.uid === this.paperCropQuestionUid
      );
      if (!question || !this.paperCropField) return;
      // 记录本张截图来自哪张试卷（用试卷的稳定 id，避免删除其他试卷后索引错位）
      const sourcePaper = this.paperAddForm.originalImgUrls[this.tempIndex];
      if (sourcePaper) {
        const sources = Array.isArray(question.sourcePapers)
          ? question.sourcePapers.slice()
          : [];
        if (!sources.includes(sourcePaper.id)) {
          sources.push(sourcePaper.id);
          this.$set(question, "sourcePapers", sources);
        }
        // 记住本题最后截取的试卷下标，下次打开裁剪时默认回到这张
        this.$set(question, "lastCropPaperIndex", this.tempIndex);
      }
      const imageHtml = `<p><img src="${dataUrl}" alt="试卷截图" style="max-width:100%;height:auto;" /></p>`;
      // 去掉末尾空段落（编辑器空内容会残留 <p><br></p>），避免图片上方多出空行
      const existing = String(question[this.paperCropField] || "").replace(
        /(?:<p[^>]*>\s*(?:<br\s*\/?>)?\s*<\/p>)+$/gi,
        ""
      );
      this.$set(question, this.paperCropField, existing + imageHtml);
      const sectionMap = { question: "questionCard", answer: "answerAnalysis" };
      const sectionName = sectionMap[this.paperCropField];
      if (sectionName) {
        question.sections[sectionName] = true;
      }
    },

    // 纯文字题（无截图来源）且上传试卷用户/科目不统一时，提示用户选择一张试卷
    // 作为该题的完整试卷；选中后写入 question.sourcePapers，取消则返回 false
    selectPaperForQuestion(question, papers, qIndex) {
      if (!papers || !papers.length) return false;
      const no = qIndex >= 0 ? qIndex + 1 : "?";
      const options = papers
        .map((p, i) => `${i + 1}. ${p.user} / ${p.subject}`)
        .join("\n");
      const input = window.prompt(
        `题号${no}的题目无法通过截图判断来源试卷，且上传的试卷用户/科目不统一。\n` +
          `请选择作为其“完整试卷”的试卷序号（多张用空格分隔）：\n\n${options}\n\n` +
          `（取消则该题不保存完整试卷）`
      );
      if (input == null) return false;
      const ids = [];
      input
        .split(/\s+/)
        .filter(Boolean)
        .forEach((s) => {
          const n = parseInt(s, 10);
          if (!isNaN(n) && n >= 1 && n <= papers.length) {
            const id = papers[n - 1].id;
            if (!ids.includes(id)) ids.push(id);
          }
        });
      if (ids.length) {
        this.$set(question, "sourcePapers", ids);
        return true;
      }
      return false;
    },

    savePaperQuestions() {
      if (this.paperAddSaving || this.paperImageUploading) return;
      // 编辑模式：保存即“替换”该试卷及其题目，而非追加
      const isPaperEdit = !!this.paperEditTarget;
      const activeEl = document.activeElement;
      if (activeEl?.closest?.(".paper-wangeditor")) {
        activeEl.blur();
      }
      // 每张试卷都必须填写用户与科目（每题的用户/科目由其来源试卷决定）
      for (let i = 0; i < this.paperAddForm.originalImgUrls.length; i++) {
        const p = this.paperAddForm.originalImgUrls[i];
        if (!p.user?.trim() || !p.subject?.trim()) {
          alert(`第 ${i + 1} 张试卷的用户、科目为必填项，用以分类题目！`);
          return;
        }
      }
      if (!this.paperAddForm.originalImgUrls.length) {
        alert("请先添加试卷图片！");
        return;
      }
      // 允许只有试卷没有题目：无需强制添加题目

      // 过滤掉题卡题目、答案、解析、音频和来源截图全为空的题目
      const questionsWithContent = this.paperAddForm.questions.filter(
        (question) =>
          this.hasRichContent(question.question) ||
          this.hasRichContent(question.answer) ||
          this.hasRichContent(question.correctIdea) ||
          (question.audios && question.audios.length > 0) ||
          (question.sourcePapers && question.sourcePapers.length > 0)
      );
      if (questionsWithContent.length < this.paperAddForm.questions.length) {
        const ignoreEmpty = confirm(
          "某些题的题卡题目、答案、解析都为空，是否忽略保存这些题目。"
        );
        if (!ignoreEmpty) return;
        // 忽略空题后可能只剩试卷没有题目，仍允许保存
      }

      const allPapers = this.paperAddForm.originalImgUrls;
      // 是否所有上传试卷都是同一个用户、同一个科目
      const uniformUser = allPapers.length ? allPapers[0].user.trim() : "";
      const uniformSubject = allPapers.length
        ? allPapers[0].subject.trim()
        : "";
      const papersUniform =
        allPapers.length > 0 &&
        !!uniformUser &&
        !!uniformSubject &&
        allPapers.every(
          (p) =>
            p.user.trim() === uniformUser && p.subject.trim() === uniformSubject
        );

      try {
        this.paperAddSaving = true;
        // 试卷 id -> 全局序号（用于 originalText 中的 alt 标注）
        const paperPos = new Map(allPapers.map((p, i) => [p.id, i + 1]));
        const buildOriginalText = (papers) =>
          papers
            .map(
              (p) =>
                `<p><img src="${p.url}" alt="试卷第 ${paperPos.get(
                  p.id
                )} 张" style="max-width:100%;height:auto;" /></p>`
            )
            .join("");

        let nextId =
          this.mistaker.reduce(
            (max, item) => Math.max(max, Number(item.id) || 0),
            0
          ) + 1;
        // 编辑模式下保留题号：来自原记录的题沿用旧 id（保留复习历史），新题分配新 id
        const usedIds = new Set();
        const allocId = (question) => {
          const oldId = isPaperEdit ? question._editRecordId : null;
          if (oldId && !usedIds.has(oldId)) {
            usedIds.add(oldId);
            return oldId;
          }
          const id = nextId++;
          usedIds.add(id);
          return id;
        };
        const newItems = [];
        // 记录已被题目引用的试卷 id；未被引用的试卷需单独保存，以便在试卷列表显示
        const referencedPaperIds = new Set();

        questionsWithContent.forEach((question) => {
          let papers = this.paperQuestionPapers(question);
          if (papers.length === 0 && !papersUniform) {
            // 纯文字题且试卷不统一：提示用户选择一张试卷作为其完整试卷
            const qIndex = this.paperAddForm.questions.indexOf(question);
            this.selectPaperForQuestion(question, allPapers, qIndex);
            papers = this.paperQuestionPapers(question);
          }
          let userStr, subjectStr;
          if (papers.length > 0) {
            // 有截图：完整试卷与用户/科目来自截图来源试卷
            userStr = this.paperQuestionUser(question);
            subjectStr = this.paperQuestionSubject(question).trim();
          } else if (papersUniform) {
            // 纯文字题（无截图）：所有试卷用户/科目统一时，把全部试卷作为其完整试卷
            papers = allPapers;
            userStr = uniformUser;
            subjectStr = uniformSubject;
          } else {
            // 纯文字题且试卷不统一、用户未选择试卷：当作没有完整试卷保存
            papers = [];
            userStr = "";
            subjectStr = "";
          }
          papers.forEach((p) => referencedPaperIds.add(p.id));
          const originalText = buildOriginalText(papers);
          // 完整试卷的音频：来源试卷的音频依次合并；题卡题目的音频单独保存
          const paperAudios = papers
            .reduce((acc, p) => acc.concat(p.audios || []), [])
            .map((clip) => ({ ...clip }));
          const questionAudios = (question.audios || []).map((clip) => ({
            ...clip,
          }));
          // 无用户时仍保存一条（无完整试卷的纯文字题），user 留空
          const users = this.splitUsers(userStr);
          const userList = users.length ? users : [""];
          const oldRecord = isPaperEdit
            ? this.mistaker.find((item) => item.id === question._editRecordId)
            : null;
          userList.forEach((user, userIdx) => {
            newItems.push({
              id: userIdx === 0 ? allocId(question) : nextId++,
              addDate: this.paperAddForm.addDate,
              user: user.trim(),
              subject: subjectStr,
              subClass: question.subClass?.trim() || "",
              paperTags: this.collectPaperTags(papers),
              trap: "",
              trapDetail: "",
              originalText,
              originalImgUrls: [],
              originalAudios: paperAudios.map((clip) => ({ ...clip })),
              question: this.normalizePaperHtml(question.question),
              answer: this.normalizePaperHtml(question.answer),
              questionAudios: questionAudios.map((clip) => ({ ...clip })),
              reviewDate: question.reviewDate || "0,0",
              reviewResult: userIdx === 0 ? oldRecord?.reviewResult || [] : [],
              reviewResult1:
                userIdx === 0 ? oldRecord?.reviewResult1 || [] : [],
              errorType: question.errorType?.trim() || "",
              errorReason: "",
              errorReasonImgUrls: [],
              correctIdea: this.normalizePaperHtml(question.correctIdea),
              improveMethod: "",
              similarText: "",
              similarImgUrls: [],
              importantLevel: question.importantLevel || 0,
            });
          });
        });

        // 未被任何题目引用的试卷，单独保存一条记录，使其出现在试卷列表中
        const standalonePapers = allPapers.filter(
          (p) => !referencedPaperIds.has(p.id)
        );
        standalonePapers.forEach((p) => {
          newItems.push({
            id: nextId++,
            addDate: this.paperAddForm.addDate,
            user: p.user.trim(),
            subject: p.subject.trim(),
            subClass: "",
            paperTags: String(p.paperTags || "").trim(),
            trap: "",
            trapDetail: "",
            // 标记为“仅试卷”记录：只在试卷列表显示，不出现在错题列表
            standalonePaper: true,
            originalText: buildOriginalText([p]),
            originalImgUrls: [],
            originalAudios: (p.audios || []).map((clip) => ({ ...clip })),
            question: "",
            answer: "",
            questionAudios: [],
            reviewDate: "0,0",
            reviewResult: [],
            reviewResult1: [],
            errorType: "",
            errorReason: "",
            errorReasonImgUrls: [],
            correctIdea: "",
            improveMethod: "",
            similarText: "",
            similarImgUrls: [],
            importantLevel: 0,
          });
        });

        if (!newItems.length) {
          alert("没有可保存的内容，请检查输入。");
          this.paperAddSaving = false;
          return;
        }

        const standaloneCount = standalonePapers.length;
        const questionItemCount = newItems.length - standaloneCount;

        // 保存前先确认（只有试卷没有题目时同样确认）；取消则留在当前页面
        if (!isPaperEdit) {
          const ok = confirm(
            `是否将${allPapers.length}张试卷和${questionItemCount}道题目存入错题本？` +
              (standaloneCount
                ? `其中${standaloneCount}张试卷未关联题目，可在“试卷列表”中查看。`
                : "")
          );
          if (!ok) return;
          this.removePaperAddDraft();
          this.clearLegacyPaperAddDraft();
        }

        // 记住第一张试卷的用户/科目，作为下次上传新试卷的默认值
        const firstPaper = this.paperAddForm.originalImgUrls[0];
        this.tempUser = firstPaper?.user?.trim() || "";
        this.tempSubject = firstPaper?.subject?.trim() || "";

        if (isPaperEdit) {
          // 替换模式：先删掉该试卷原有记录（含用户删掉的题目），再写入新内容
          this.removeMistakerRecordsById(this.paperEditTarget.itemIds);
          this.mistaker.push(...newItems);
          newItems.forEach((item) => this.dedupeOriginalText(item));
          this.paperEditTarget = null;
          this.paperAddForm = {
            addDate: "",
            originalImgUrls: [],
            questions: [],
          };
          this.switchView("paperList");
          alert(
            `已更新该试卷及 ${questionItemCount} 道题目！` +
              (standaloneCount
                ? `\n另有 ${standaloneCount} 张未关联题目的试卷已保存。`
                : "")
          );
        } else {
          this.mistaker.push(...newItems);
          newItems.forEach((item) => this.dedupeOriginalText(item));
          this.paperAddForm = {
            addDate: "",
            originalImgUrls: [],
            questions: [],
          };
          this.switchView("home");
          this.msg = "全部保存成功";
          setTimeout(() => {
            this.msg = "";
          }, 2000);
        }
      } catch (error) {
        console.error("从试卷保存题目失败：", error);
        alert("保存失败，请检查输入内容后重试！");
      } finally {
        this.paperAddSaving = false;
      }
    },

    previewImg(type, e) {
      const files = e.target.files;
      if (!files || files.length === 0) return;

      Array.from(files).forEach((file) => {
        if (!file.type.startsWith("image/")) {
          alert("请选择图片文件！");
          return;
        }
        let targetList = null;
        if (type === "original") targetList = this.form.originalImgUrls;
        else if (type === "similar") targetList = this.form.similarImgUrls;
        else if (type === "questionType")
          targetList = this.form.questionTypeImgUrls;
        else if (type === "errorReason")
          targetList = this.form.errorReasonImgUrls;
        else if (type === "subject") targetList = this.form.subjectImgUrls;
        if (!targetList) return;

        const reader = new FileReader();
        reader.onload = async (ev) => {
          targetList.push(ev.target.result);
          const index = targetList.length - 1;
          // 所有图片统一使用设置中的尺寸与质量参数。
          const { quality, maxSide } = this.imageCompressionSettings();
          const webpUrl = await this.imageDataUrlToWebp(
            ev.target.result,
            quality,
            maxSide
          );
          if (webpUrl && webpUrl !== targetList[index]) {
            targetList.splice(index, 1, webpUrl);
          }
        };
        reader.readAsDataURL(file);
      });

      e.target.value = "";
    },

    switchFav(item, x) {
      const datePart = String(item.reviewDate).split(",")[0];
      const statusPart = String(item.reviewDate).split(",")[1];

      if (!statusPart || Number(statusPart) == 0) {
        this.$set(item, "reviewDate", datePart + ",1");
      } else {
        this.$set(item, "reviewDate", datePart + ",0");
      }

      if (x == 1) {
        this.editingId = item.id;
        const index = this.mistaker.findIndex(
          (item) => item.id === this.editingId
        );
        if (index !== -1) this.mistaker[index].reviewDate = item.reviewDate;
      }
    },

    switchFav1(item) {
      const datePart = String(item.reviewDate).split(",")[0];
      const statusPart = String(item.reviewDate).split(",")[1];

      if (!statusPart || Number(statusPart) == 0) {
        this.$set(item, "reviewDate", datePart + ",1");
      } else {
        this.$set(item, "reviewDate", datePart + ",0");
      }
    },

    selectAllSimilar() {
      this.selectedSimilarIds = this.filteredSimilarItems.map(
        (item) => item.id
      );
    },
    deselectAllSimilar() {
      this.selectedSimilarIds = [];
    },
    generatePaper() {
      if (this.selectedSimilarIds.length === 0) {
        alert("请至少选择一道题目！");
        return;
      }
      this.selectedSimilarItems = this.mistaker.filter((item) =>
        this.selectedSimilarIds.includes(item.id)
      );

      this.showPaperPreview = true;
    },
    closePaperPreview() {
      this.showPaperPreview = false;
    },
    printPaper() {
      const printWindow = window.open("", "_blank");
      const paperContent = document.getElementById("paperContent").innerHTML;

      const printContent = `
      <!DOCTYPE html>
      <html>
      <head>
        <title>错题举一反三练习卷</title>
        <meta charset="utf-8">
        <style>
          @media print {
            @page {
              size: A4 portrait;
              margin: 1cm;
            }
            
            body {
              font-family: 'SimSun', serif;
              font-size: 12pt;
              line-height: 1.6;
              margin: 0;
              padding: 0;
            }
            
            .paper-container {
              width: 100%;
              column-count: 1;
            }
            
            .question-item {
              break-inside: avoid;
              margin-bottom: 20px;
              page-break-inside: avoid;
            }
            
            .question-number {
              font-weight: bold;
              display: inline;
              margin-right: 5px;
            }
            
            .question-content {
              display: inline;
            }
            
            .question-text {
              display: inline;
            }
            
            .question-images {
              margin: 10px 0;
            }
            
            .question-img {
              max-width: 100%;
              height: auto;
              display: block;
            }
            
            .answer-space {
              margin-top: 10px;
            }
            
            .answer-lines {
              border-bottom: 1px solid #000;
              margin-top: 5px;
              min-height: 20px;
            }
            
            h2 {
              text-align: center;
              column-span: all;
            }
            
            .paper-meta {
              text-align: center;
              column-span: all;
              margin-bottom: 20px;
            }
          }
          
          @media screen {
            body {
              font-family: Arial, sans-serif;
              padding: 20px;
            }
            
            .paper-container {
              width: 21cm;
              margin: 0 auto;
              column-count: 1;
            }
            
            .question-item {
              break-inside: avoid;
              margin-bottom: 20px;
            }
            
            .question-img {
              max-width: 100%;
              height: auto;
            }
          }
        </style>
      </head>
      <body>
        <div class="paper-container">
          ${paperContent}
        </div>
      </body>
      </html>
    `;

      printWindow.document.write(printContent);
      printWindow.document.close();
      printWindow.onload = function () {
        printWindow.print();
        printWindow.onafterprint = function () {
          printWindow.close();
        };
      };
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
    deleteImg(type, index) {
      if (type === "original") {
        this.form.originalImgUrls.splice(index, 1);
      } else if (type === "similar") {
        this.form.similarImgUrls.splice(index, 1);
      } else if (type === "questionType") {
        this.form.questionTypeImgUrls.splice(index, 1);
      } else if (type === "errorReason") {
        this.form.errorReasonImgUrls.splice(index, 1);
      } else if (type === "subject") {
        this.form.subjectImgUrls.splice(index, 1);
      }
    },
    resetForm() {
      this.form = {
        addDate: this.selectedDate,
        user: this.tempUser,
        subject: this.tempSubject,
        subClass: this.tempSubClass,
        paperTags: "",
        originalText: "",
        originalImgUrls: [],
        originalAudios: [],
        question: "",
        answer: "",
        questionAudios: [],
        questionTypeImgUrls: [],
        errorReasonImgUrls: [],
        errorType: "",
        errorReason: "",
        questionTypeSummary: "",
        trap: "",
        trapDetail: "",
        reviewDate: "0,0",
        correctIdea: "",
        improveMethod: "",
        similarText: "",
        similarImgUrls: [],
        importantLevel: 0,
      };
    },
    appendCandidate(field, value) {
      this.$set(this.form, field, value);
    },
    appendCandidate1(field, value) {
      this.$set(this.form, field, this.form[field] + " " + value);
    },
    // 试卷标签：空格分隔多值，点选候选时追加（已存在则不重复）
    appendPaperTag(target, field, value) {
      if (!target || !value) return;
      const cur = String(target[field] || "");
      const tokens = cur.trim().split(/\s+/).filter(Boolean);
      if (tokens.indexOf(value) !== -1) return;
      tokens.push(value);
      this.$set(target, field, tokens.join(" "));
    },
    // 汇总若干试卷对象上的标签（去重、空格分隔），写入保存后的错题记录
    collectPaperTags(papers) {
      const set = new Set();
      (papers || []).forEach((p) => {
        String(p.paperTags || "")
          .trim()
          .split(/\s+/)
          .filter(Boolean)
          .forEach((t) => set.add(t));
      });
      return [...set].join(" ");
    },
    // 已有试卷标签：用户为空则不限用户，科目为空则不限科目，都为空则显示全部
    paperTagsFor(user, subject) {
      const users = String(user || "")
        .trim()
        .split(/\s+/)
        .filter(Boolean);
      const subj = String(subject || "").trim();
      const index = this.paperTagsIndex;
      let sets;
      if (!users.length && !subj) {
        sets = [index.all];
      } else if (!users.length) {
        sets = [index.bySubject.get(subj)];
      } else if (!subj) {
        sets = users.map((u) => index.byUser.get(u));
      } else {
        sets = users.map((u) => index.byPair.get(`${u}\u0000${subj}`));
      }
      const tags = new Set();
      sets.forEach((set) => {
        if (set) set.forEach((t) => tags.add(t));
      });
      return [...tags].sort((a, b) =>
        a.localeCompare(b, "zh-CN", { numeric: true })
      );
    },
    // 试卷列表筛选：单值字段（用户/科目）点选候选时直接赋值
    setPaperFilter(field, value) {
      this.$set(this.paperFilterForm, field, value);
    },
    togglePaperFilter() {
      this.isPaperFilterOpen = !this.isPaperFilterOpen;
    },
    clearPaperFilter() {
      this.$set(this.paperFilterForm, "user", "");
      this.$set(this.paperFilterForm, "subject", "");
      this.$set(this.paperFilterForm, "paperTags", "");
    },
    append1(field, value) {
      this.filterForm[field] = value;
      this.$set(this.filterForm, field, value);
    },

    append2(field, value) {
      this.$set(this.testFilterForm, field, value);
    },

    closeCrop() {
      this.stopAngleStep();
      this.destroyCropper();
      this.cropMode = "crop";
      this.eraserFromCrop = false;
      this._editorImageTarget = null;
      this._ersStrokes = [];
      this._ersCur = null;
      this._ersBase = null;
      this._ersSrcUrl = "";
      this.eraserStrokeCount = 0;
      this.eraserMoveMode = false;
      this.paperAutoFlow = false;
      this.paperAutoBaseQuestionNo = 1;
      this.paperAutoCropIndex = 0;
      this.paperAutoCrops = [];
      this.previewPaperAutoCropIndex = null;
      this.paperAutoCropThumbsCollapsed = false;
      this.imgSrc = "";
      this.paperCropQuestionUid = null;
      this.paperCropField = "";
    },
    saveError() {
      const users = this.splitUsers(this.form.user);
      if (users.length === 0 || !this.form.subject?.trim()) {
        alert("用户、科目为必填项，用以分类题目！");
        return;
      }

      if (
        this.form.originalText?.replace(/<[^>]*>/g, "").trim() === "" &&
        !/(img|video|audio)/i.test(this.form.originalText || "") &&
        this.form.question?.replace(/<[^>]*>/g, "").trim() === "" &&
        !/(img|video|audio)/i.test(this.form.question || "")
      ) {
        alert("'完整试卷'或'题卡题目'须至少填写一项。");
        return;
      }

      const index = this.mistaker.findIndex(
        (item) =>
          item.user === this.form.user &&
          item.question.replace(/<[^>]*>/g, "").trim() != "" &&
          item.question.replace(/<[^>]*>/g, "").trim() ===
            this.form.question.replace(/<[^>]*>/g, "").trim()
      );
      if (index !== -1) {
        const a = this.mistaker[index].id;
        if (
          !confirm(
            `在同一用户下，存在相同的题卡题目，题号为：${a}。点击'确定'将继续保存，点击'取消'将放弃保存。`
          )
        ) {
          return;
        }
      }

      try {
        this.updateTList();
        this.updateQList();
        this.updateCList();
        const maxId =
          this.mistaker.length > 0
            ? Math.max(...this.mistaker.map((item) => item.id))
            : 0;
        users.forEach((user, index) => {
          const newId = maxId + index + 1;
          const newError = {
            id: newId,
            addDate: this.form.addDate,
            user: user.trim(),
            subject: this.form.subject.trim(),
            subClass: this.form.subClass.trim(),
            paperTags: String(this.form.paperTags || "").trim(),
            trap: this.form.trap?.trim() || "",
            trapDetail: this.form.trapDetail?.trim() || "",
            originalText: this.form.originalText.trim(),
            originalImgUrls: [...this.form.originalImgUrls],
            originalAudios: (this.form.originalAudios || []).map((clip) => ({
              ...clip,
            })),
            question: this.form.question.trim(),
            answer: this.form.answer.trim(),
            questionAudios: (this.form.questionAudios || []).map((clip) => ({
              ...clip,
            })),
            reviewDate: this.form.reviewDate,
            reviewResult: [],
            reviewResult1: [],
            errorType: this.form.errorType.trim(),
            errorReason: this.form.errorReason.trim(),
            errorReasonImgUrls: [...this.form.errorReasonImgUrls],
            correctIdea: this.form.correctIdea.trim(),
            improveMethod: this.form.improveMethod?.trim(),
            similarText: this.form.similarText.trim(),
            similarImgUrls: [...this.form.similarImgUrls],
            importantLevel: this.form.importantLevel,
          };
          this.mistaker.push(newError);
          this.dedupeOriginalText(newError);
        });

        this.tempUser = this.form.user.trim();
        this.tempSubject = this.form.subject.trim();
        this.tempSubClass = this.form.subClass.trim();

        this.switchView("home");
        if (users.length == 1) alert(`保存成功！请添加下一题...`);
        else alert(`成功为 ${users.length} 个用户保存错题！`);
        setTimeout(() => {
          this.isEditing = false;
          this.switchView("add");
        }, 100);
      } catch (error) {
        console.error("保存错题失败：", error);
        alert("保存错题失败，请检查输入内容！");
      }
    },
    expandCard() {
      this.sections = {
        mistakeItem: false,
        questionCard: true,
        questionTypeSum: false,
        improveMethod: false,
        similar: false,
        trap: false,
        cheatsheet: false,
        answerAnalysis: false,
        analysis: false,
        marks: false,
      };
    },
    expandMistaker() {
      this.sections = {
        mistakeItem: true,
        questionCard: false,
        questionTypeSum: false,
        improveMethod: false,
        similar: false,
        trap: false,
        cheatsheet: false,
        answerAnalysis: false,
        analysis: false,
        marks: false,
      };
    },

    editError(item, x) {
      if (x == 1) {
        this.fromPage = 4;
        this.expandCard();
      }
      if (x == 5) {
        this.fromPage = 5;
      }
      if (x == 2) {
        this.expandMistaker();
        const scrollData = {
          questionId: item.id,
        };
        window.localStorage.setItem(
          "mistakebook_list_scroll",
          JSON.stringify(scrollData)
        );
      }
      this.isEditing = true;
      this.editingId = item.id;
      this.selectedDate = item.addDate;
      this.showQuestionTypeSummaryModal = false;
      this.form = {
        addDate: item.addDate,
        user: item.user,
        subject: item.subject,
        subClass: item.subClass,
        paperTags: item.paperTags || "",
        originalText: this.getOriginalText(item),
        originalImgUrls: [...item.originalImgUrls],
        originalAudios: this.getOriginalAudios(item).slice(),
        question: item.question,
        answer: item.answer,
        questionAudios: (item.questionAudios || []).slice(),
        errorType: item.errorType,
        questionTypeSummary:
          this.finalQuestionTypeSummary.find(
            (i) =>
              i.subject === item.subject?.trim() &&
              i.subClass === item.subClass?.trim()
          )?.questionTypeSummary || "",
        questionTypeImgUrls:
          this.finalQuestionTypeSummary.find(
            (i) =>
              i.subject === item.subject?.trim() &&
              i.subClass === item.subClass?.trim()
          )?.questionTypeImgUrls || [],
        trap: item.trap || "",
        trapDetail: item.trapDetail || "",
        reviewDate: item.reviewDate || "0,0",
        reviewResult: item.reviewResult || [],
        reviewResult1: item.reviewResult1 || [],
        errorReason: item.errorReason,
        errorReasonImgUrls: [...(item.errorReasonImgUrls || [])],
        correctIdea: item.correctIdea,
        improveMethod: item.improveMethod,
        similarText: item.similarText,
        similarImgUrls: [...item.similarImgUrls],
        importantLevel: item.importantLevel,
      };
      this.switchView("add");
    },
    deleteError(id) {
      if (
        !confirm(
          "确定要删除这道错题吗？此操作不可恢复！注意：删除后其他错题题号不会重排。"
        )
      ) {
        return;
      }

      try {
        const index = this.mistaker.findIndex((item) => item.id === id);
        if (index !== -1) {
          const deleted = this.mistaker[index];
          const refs = this.mistaker.filter((i) => i.originalTextRef === id);
          if (refs.length > 0) {
            // 被删错题是完整试卷的内容持有者，把内容转移给第一个引用者，
            // 其余引用者改指向它，保证共享试卷的错题内容不丢失
            refs[0].originalText = deleted.originalText || "";
            this.$set(
              refs[0],
              "originalAudios",
              (deleted.originalAudios || []).slice()
            );
            this.$delete(refs[0], "originalTextRef");
            for (let k = 1; k < refs.length; k++) {
              refs[k].originalTextRef = refs[0].id;
            }
          }
          this.mistaker.splice(index, 1);
        }
        const filterIndex = this.filteredMistaker.findIndex(
          (item) => item.id === id
        );
        if (filterIndex !== -1) {
          this.filteredMistaker.splice(filterIndex, 1);
        }
        if (this.currentView == "test") this.startTest();
        alert(`题号为${id}的错题删除成功！`);
        this.showItem = null;
      } catch (error) {
        console.error("删除错题失败：", error);
        alert("删除错题失败，请重试！");
      }
    },
    handleFilter() {
      this.filteredMistaker = [];
      this.filterErrors();
      // 筛选条件变化后回到第一页
      this.listPage = 1;
    },

    openPrintOptionsModal() {
      if (this.currentTreeMistaker.length === 0) {
        alert("当前列表为空，无法打印。");
        return;
      }
      this.showPrintOptionsModal = true;
    },

    confirmPrintOptions() {
      const options = this.printOptions;
      if (
        !options.originalText &&
        !options.question &&
        !options.answer &&
        !options.correctIdea
      ) {
        alert("请至少选择一项要打印的项目！");
        return;
      }
      this.showPrintOptionsModal = false;
      this.printCurrentTreeList();
    },

    printCurrentTreeList() {
      if (this.currentTreeMistaker.length === 0) {
        alert("当前列表为空，无法打印。");
        return;
      }
      const options = this.printOptions;
      // 只保留所选项中有内容的题目
      const printableItems = this.currentTreeMistaker.filter((item) => {
        const originalText = this.getOriginalText(item);
        const hasOriginalText = !(
          originalText.replace(/<[^>]*>/g, "").trim() === "" &&
          !/(img)/i.test(originalText)
        );
        return (
          (options.originalText && hasOriginalText) ||
          (options.question && this.hasRichContent(item.question)) ||
          (options.answer && this.hasRichContent(item.answer)) ||
          (options.correctIdea && this.hasRichContent(item.correctIdea))
        );
      });
      if (printableItems.length === 0) {
        alert("所选项目在各道题中均无内容，无需打印。");
        return;
      }

      let printContent = `
    <!DOCTYPE html>
    <html>
    <head>
      <title>错题本打印 - ${this.currentTreeTitle}</title>
      <style>
        body { font-family: SimSun, serif; line-height: 1.6; padding: 20px; }
        h1 { text-align: center; border-bottom: 2px solid #333; padding-bottom: 10px; }
        .question { border: 1px solid #eee; margin-bottom: 20px; padding: 15px; }
        .meta { color: #666; font-size: 0.9em; margin-bottom: 10px; }
        .meta span { margin-right: 15px; }
        .q-title { font-weight: bold; color: #c00; }
        .answer { background-color: #f9f9f9; padding: 10px; margin-top: 10px; }
        .correct-idea { color: #090; font-style: italic; margin-top: 10px; }
        @media print {
          .no-print { display: none; }
        }
      </style>
    </head>
    <body>
      <h1>${this.currentTreeTitle} (共 ${printableItems.length} 题)</h1>
  `;

      printableItems.forEach((item, index) => {
        const originalText = this.getOriginalText(item);
        const hasOriginalText = !(
          originalText.replace(/<[^>]*>/g, "").trim() === "" &&
          !/(img)/i.test(originalText)
        );
        printContent += `
      <div class="question">
        <div class="meta">
          <span>序号: ${index + 1}</span>
          <span>题号: ${item.id}</span>
          <span>用户: ${item.user}</span>
          <span>科目: ${item.subject}</span>
          <span>日期: ${this.formatDateWithWeek(item.addDate)}</span>
        </div>
        ${
          options.originalText && hasOriginalText
            ? `<div class="question-content">
          <strong>完整试卷：</strong>
          <div>${originalText}</div>
        </div>`
            : ""
        }
        ${
          options.question && this.hasRichContent(item.question)
            ? `<div class="question-content">
          <strong>题卡题目：</strong>
          <div>${item.question}</div>
        </div>`
            : ""
        }
        ${
          options.answer && this.hasRichContent(item.answer)
            ? `<div class="question-content">
          <strong>答案：</strong>
          <div>${item.answer}</div>
        </div>`
            : ""
        }
        ${
          options.correctIdea && this.hasRichContent(item.correctIdea)
            ? `<div class="question-content">
          <strong>解析：</strong>
          <div>${item.correctIdea}</div>
        </div>`
            : ""
        }
      </div>
    `;
      });

      printContent += `
      <div class="no-print" style="text-align: center; margin-top: 30px; font-size: 0.8em; color: #999;">
        由 PDJ错题本 生成
      </div>
    </body>
    </html>
  `;

      const printWindow = window.open("", "_blank");
      printWindow.document.write(printContent);
      printWindow.document.close();
      printWindow.focus();
      setTimeout(() => {
        printWindow.print();
      }, 250);
    },

    openQuestionEditor(index, x) {
      this.currentEditingTestIndex = index;
      this.editAnswer = x;
      let iTem = null;
      if (x < 10) iTem = this.filteredTestMistaker[index];
      else if (x < 30)
        iTem = this.mistaker.find(
          (item) => item.id === this.currentEditingTestIndex
        );
      else if (x > 50) iTem = index;

      if (x == 2 || x == 12 || x == 52) {
        this.editingQuestionContent = iTem?.answer || "";
      } else if (x == 3 || x == 13 || x == 53) {
        this.editingQuestionContent = iTem?.correctIdea || "";
      } else if (x == 4 || x == 14 || x == 54) {
        this.editingQuestionContent = iTem?.question || "";
      } else {
        // 完整试卷：解析到实际保存内容的错题，编辑会同步到所有共享该试卷的错题
        const holder = iTem ? this.resolveOriginalTextHolder(iTem) : iTem;
        this.editingOriginalTextId = holder?.id ?? null;
        this.editingQuestionContent = holder?.originalText || "";
      }
      this.showQuestionEditor = true;
      this.$nextTick(() => {
        if (this.editorQuestion) {
          this.editorQuestion.destroy();
        }
      });
    },
    saveQuestionEditor() {
      if (this.editAnswer == 52)
        this.showItem.answer = this.editingQuestionContent;
      else if (this.editAnswer == 53)
        this.showItem.correctIdea = this.editingQuestionContent;
      else if (this.editAnswer == 54)
        this.showItem.question = this.editingQuestionContent;
      else if (this.editAnswer == 55) {
        const holder =
          this.mistaker.find((i) => i.id === this.editingOriginalTextId) ||
          this.showItem;
        holder.originalText = this.editingQuestionContent;
        this.$delete(holder, "originalTextRef");
        this.dedupeOriginalText(holder);
      } else if (this.currentEditingTestIndex !== -1) {
        let originalQuestion = null;
        if (this.editAnswer < 10)
          originalQuestion = this.mistaker.find(
            (item) =>
              item.id ===
              this.filteredTestMistaker[this.currentEditingTestIndex].id
          );
        else
          originalQuestion = this.mistaker.find(
            (item) => item.id === this.currentEditingTestIndex
          );
        if (originalQuestion) {
          if (this.editAnswer == 2 || this.editAnswer == 12)
            originalQuestion.answer = this.editingQuestionContent;
          else if (this.editAnswer == 3 || this.editAnswer == 13)
            originalQuestion.correctIdea = this.editingQuestionContent;
          else if (this.editAnswer == 4 || this.editAnswer == 14)
            originalQuestion.question = this.editingQuestionContent;
          else {
            const holder =
              this.mistaker.find((i) => i.id === this.editingOriginalTextId) ||
              originalQuestion;
            holder.originalText = this.editingQuestionContent;
            this.$delete(holder, "originalTextRef");
            this.dedupeOriginalText(holder);
          }
        }
      }
      this.closeQuestionEditor();
      const t = this.excludedKeyWord;
      this.excludedKeyWord = "。！。！。！。!。!。!。";
      setTimeout(() => {
        this.excludedKeyWord = t;
      }, 100);
    },
    closeQuestionEditor() {
      this.editAnswer = 0;
      this.showQuestionEditor = false;
      this.currentEditingTestIndex = -1;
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
    filterErrors() {
      try {
        let result = [...this.mistaker];
        if (this.filterForm.id && this.filterForm.id > 0) {
          const targetId = Number(this.filterForm.id);
          result = result.filter((item) => item.id === targetId);
        }
        const userKeyword = this.filterForm.user.trim().toLowerCase();
        if (userKeyword) {
          result = result.filter((item) =>
            item.user.toLowerCase().includes(userKeyword)
          );
        }
        if (this.filterForm.startDate || this.filterForm.endDate) {
          result = result.filter((item) => {
            const itemDateArr = item.addDate?.split("-");
            const itemTimestamp = new Date(
              itemDateArr[0],
              itemDateArr[1] - 1,
              itemDateArr[2]
            ).getTime();
            const startTimestamp = this.filterForm.startDate
              ? new Date(this.filterForm.startDate).getTime()
              : 0;
            const endTimestamp = this.filterForm.endDate
              ? new Date(this.filterForm.endDate).getTime() + 86400000 - 1
              : Date.now();
            return (
              itemTimestamp >= startTimestamp && itemTimestamp <= endTimestamp
            );
          });
        }
        const subjectKeyword = this.filterForm.subject.trim().toLowerCase();
        if (subjectKeyword) {
          result = result.filter((item) =>
            item.subject.toLowerCase().includes(subjectKeyword)
          );
        }

        // 试卷标签筛选：空格分隔多值，要求的标签须全部包含在记录的试卷标签中
        const paperTagsStr = this.filterForm.paperTags?.trim();
        if (paperTagsStr) {
          const needTags = paperTagsStr.split(/\s+/).filter(Boolean);
          result = result.filter((item) => {
            const itemTags = String(item.paperTags || "")
              .trim()
              .split(/\s+/)
              .filter(Boolean);
            return needTags.every((tag) => itemTags.includes(tag));
          });
        }

        if (this.filterForm.fav) {
          result = result.filter((item) => {
            const statusPart = String(item.reviewDate).split(",")[1];
            if (statusPart && Number(statusPart) == 1) {
              return true;
            } else {
              return false;
            }
          });
        }

        const keywordStr = this.filterForm.keyword.trim().toLowerCase();
        if (keywordStr) {
          const keywords = keywordStr?.split(/\s+/).filter(Boolean);

          if (keywords.length > 0) {
            result = result.filter((item) => {
              const searchText = [
                this.getOriginalText(item),
                item.question || "",
                item.answer || "",
                item.errorReason || "",
                item.similarText || "",
                item.trap || "",
                item.correctIdea || "",
                item.improveMethod || "",
                item.subClass || "",
                item.errorType || "",
              ]
                .join(" ")
                .toLowerCase();
              return keywords.every((keyword) => searchText.includes(keyword));
            });
          }
        }

        if (this.excludedKeyWord.trim()) {
          const exKeyword = this.excludedKeyWord.trim().toLowerCase();
          result = result.filter((item) => {
            const searchText1 = [
              item.question || "",
              item.answer || "",
              item.correctIdea || "",
              item.subClass || "",
            ]
              .join(" ")
              .toLowerCase();
            return !(searchText1 || "").includes(exKeyword);
          });
        }

        this.filteredMistaker = result;
      } catch (error) {
        console.error("筛选错题失败：", error);
      }
    },

    toggleCheatSheetGroup(groupKey) {
      this.$set(
        this.cheatSheetExpanded,
        groupKey,
        !this.cheatSheetExpanded[groupKey]
      );
    },

    isCheatSheetGroupCollapsed(groupKey) {
      return this.cheatSheetExpanded[groupKey] === true;
    },

    toggleCheatSheetExpandAll() {
      this.isAllCheatSheetExpanded = !this.isAllCheatSheetExpanded;

      this.groupedCheatSheets.forEach((group) => {
        this.$set(
          this.cheatSheetExpanded,
          group.key,
          !this.isAllCheatSheetExpanded
        );
      });
    },

    editCheatSheetItem(item) {
      this.isEditingCheatSheet = true;
      this.editingCheatSheetIndex = this.finalCheatSheet.findIndex(
        (cs) =>
          cs.user === item.user &&
          cs.subject === item.subject &&
          cs.cheatSheet === item.cheatSheet
      );
      this.cheatSheetForm = { ...item };
      this.showCheatSheetModal = true;
    },

    deleteCheatSheetItem(item) {
      if (!confirm("确定要删除这条CheatSheet吗？此操作不可恢复！")) {
        return;
      }
      const index = this.finalCheatSheet.findIndex(
        (cs) =>
          cs.user === item.user &&
          cs.subject === item.subject &&
          cs.cheatSheet === item.cheatSheet
      );

      if (index !== -1) {
        this.finalCheatSheet.splice(index, 1);
        alert("删除成功！");
      }
    },

    saveCheatSheet() {
      if (
        !this.cheatSheetForm.user?.trim() ||
        !this.cheatSheetForm.subject?.trim()
      ) {
        alert("用户和科目为必填项！");
        return;
      }

      let newCheatSheets = [...this.finalCheatSheet];

      if (this.isEditingCheatSheet && this.editingCheatSheetIndex !== -1) {
        newCheatSheets[this.editingCheatSheetIndex] = {
          ...this.cheatSheetForm,
        };
      } else if (this.isEditingCheatSheet) {
        const index = newCheatSheets.findIndex(
          (cs) =>
            cs.user === this.cheatSheetForm.user &&
            cs.subject === this.cheatSheetForm.subject
        );
        if (index !== -1) {
          newCheatSheets[index] = { ...this.cheatSheetForm };
        } else {
          newCheatSheets.push({ ...this.cheatSheetForm });
        }
      } else {
        newCheatSheets.push({ ...this.cheatSheetForm });
      }
      this.finalCheatSheet = newCheatSheets;

      this.closeCheatSheetModal();
      alert("保存成功！");
    },

    closeCheatSheetModal() {
      this.showCheatSheetModal = false;
      this.isEditingCheatSheet = false;
      this.editingCheatSheetIndex = -1;
      this.editingCheatSheetItemIndex = -1;
    },

    onCreatedCheatSheet(editor) {
      this.editorCheatSheet = Object.seal(editor);
    },
    resetFilter() {
      this.filterForm = {
        id: "",
        user: "",
        startDate: "",
        endDate: "",
        subject: "",
        keyword: "",
        fav: false,
        hasCards: true,
        specialIL: false,
        importantLevel: 0,
      };
      this.filteredMistaker = [];
    },

    confirmClearData() {
      if (
        !confirm(
          "⚠️  此操作将永久删除所有错题、考点总结、综合汇总和任务数据等，不可恢复！请在清空前做好备份。并且，若已开启服务器自动同步功能，将会同步清空服务器上的错题本内容！\n\n确定要继续吗？"
        )
      ) {
        return;
      }
      if (
        !confirm("再次确认：您确定要清空此浏览器中当前错题本的所有数据吗？")
      ) {
        return;
      }

      this.clearAllData();
    },
    clearAllData() {
      try {
        this.mistaker = [];
        this.finalQuestionTypeSummary = [];
        this.finalSubjectSummary = [];
        this.finalCheatSheet = [];
        this.taskList = [];
        this.backupFiles = [];
        this.dtMindMaps = [];
        this.testInterval = "0 7 14 30 50 80 120 180";
        this.correctDays = 5;
        this.testTimes = 3;
        this.groupNumber = 10;
        this.excludedKeyWord = "";
        this.filteredMistaker = [];
        this.resetForm();
        this.showSettingModal = false;
        this.switchView("home");

        alert("所有数据已成功清空！");
      } catch (error) {
        console.error("清空数据失败：", error);
        alert("清空数据失败，请重试！");
      }
    },
    warnIfErrorBookTooLarge(byteSize) {
      if (
        byteSize <= LARGE_ERROR_BOOK_BYTES ||
        this.dontShowLargeErrorBookWarning ||
        this.showLargeErrorBookWarningModal
      )
        return;
      this.showLargeErrorBookWarningModal = true;
    },
    saveLargeErrorBookWarningPreference() {
      window.localStorage.setItem(
        "dontShowLargeErrorBookWarning",
        String(this.dontShowLargeErrorBookWarning)
      );
    },
    // 分块序列化导出数据，生成与 JSON.stringify(exportData) 等价的 Blob。
    // 不再一次性拼出整份大字符串（会占一份 ~文件大小的连续内存，且超过 V8
    // 单字符串长度上限时会直接抛 Invalid string length）：
    //   - 逐字段、逐条错题 stringify 成小片段；
    //   - 每累积约 8MB 就固化成一个 Blob 片段并丢掉这些字符串，释放内存；
    //   - 最后 new Blob(片段数组) 合并，Blob 之间合并不再复制内容。
    // 产出的 JSON 与整份 stringify 字节等价（键顺序、转义一致），完全通用。
    async buildExportBlob(exportData) {
      const blobs = [];
      let buf = [];
      let bufLen = 0;
      const FLUSH_BYTES = 8 * 1024 * 1024;
      const flush = () => {
        if (!buf.length) return;
        blobs.push(new Blob(buf, { type: "application/json" }));
        buf = [];
        bufLen = 0;
      };
      const push = (s) => {
        buf.push(s);
        bufLen += s.length;
        if (bufLen >= FLUSH_BYTES) flush();
      };
      let first = true;
      const pushField = (key, value) => {
        const v = JSON.stringify(value);
        if (v === undefined) return; // 与 JSON.stringify 一致：undefined 字段被省略
        if (!first) push(",");
        first = false;
        push(JSON.stringify(key) + ":" + v);
      };

      push("{");
      // 键顺序与 exportData 字面量保持一致
      pushField(
        "finalQuestionTypeSummary",
        exportData.finalQuestionTypeSummary
      );
      pushField("finalSubjectSummary", exportData.finalSubjectSummary);
      pushField("finalCheatSheet", exportData.finalCheatSheet);

      // mistaker 逐条序列化，避免整份数组一次性进内存
      if (!first) push(",");
      first = false;
      push('"mistaker":[');
      const arr = Array.isArray(exportData.mistaker) ? exportData.mistaker : [];
      for (let i = 0; i < arr.length; i++) {
        if (i) push(",");
        const s = JSON.stringify(arr[i]);
        push(s === undefined ? "null" : s); // 数组中的 undefined，JSON.stringify 输出 null
        if (i % 100 === 99) await this.cacheYield(); // 定期让出主线程，避免长任务卡顿
      }
      push("]");

      pushField("taskList", exportData.taskList);
      pushField("backupFiles", exportData.backupFiles);
      pushField("dtMindMaps", exportData.dtMindMaps);
      pushField("eraserColor", exportData.eraserColor);
      pushField("settings", exportData.settings);
      push("}");
      flush();
      return new Blob(blobs, { type: "application/json" });
    },
    async saveToServer(x) {
      if (!this.user) {
        this.notifyLoginExpired(x == 1);
        return;
      }
      if (x == 1) {
        if (
          !confirm("确定将当前错题本内容同步到服务器吗？移动网络请注意流量！")
        )
          return;
        else this.processing = true;
      }

      while (this.isSaving) {
        await new Promise((resolve) => setTimeout(resolve, 100));
      }
      // 同步抢占锁：必须放在任何 await 之前。原写法在 1 秒延时之后才置位，
      // 并发调用会双双通过上面的忙等检查后重复提交（竞态）。
      this.isSaving = true;

      // 延时1秒再执行
      await new Promise((resolve) => setTimeout(resolve, 1000));

      try {
        let exportData = {
          finalQuestionTypeSummary: this.finalQuestionTypeSummary,
          finalSubjectSummary: this.finalSubjectSummary,
          finalCheatSheet: this.finalCheatSheet,
          mistaker: this.mistaker,
          taskList: this.taskList,
          backupFiles: this.backupFiles,
          dtMindMaps: this.dtMindMaps,
          eraserColor: this.eraserColorAuto ? "" : this.eraserColor,
          settings: this.cacheSettingsString(),
        };
        await this.normalizeJsonImagesForExport(exportData);
        // 分块序列化：避免整份大字符串带来的内存峰值与 V8 字符串长度上限
        const blob = await this.buildExportBlob(exportData);
        exportData = null;
        this.warnIfErrorBookTooLarge(blob.size);
        await api.post(
          "/files/!PDJ/user-" + this.user.username + "/mistakebook.json",
          blob,
          true
        );
        this.lastModifiedTime = Date.now() + 200;
        await api.post(
          "/files/!PDJ/user-" +
            this.user.username +
            "/Repeater-backup/mbModifiedTime.txt",
          this.lastModifiedTime,
          true
        );
        window.localStorage.setItem(
          this.user.username + "lastSaved",
          this.lastModifiedTime
        );
        this.processing = false;
        if (!this.allowSync)
          alert(
            "错题本已成功同步到服务器，位于/!PDJ/user-" +
              this.user.username +
              "/mistakebook.json"
          );
      } catch (error) {
        console.error("导出错题本失败：", error);
        this.processing = false;
        if (!this.user) {
          this.notifyLoginExpired();
          return;
        }
        const message = error instanceof Error ? error.message : String(error);
        alert("错题本同步到服务器失败：" + message);
      } finally {
        this.isSaving = false;
      }
    },

    downloadServerBackup() {
      if (!this.user) {
        this.notifyLoginExpired(true);
        return;
      }
      api.download(
        null,
        "/files/!PDJ/user-" + this.user.username + "/mistakebook.json"
      );
    },

    saveToForage() {
      if (this._normalizingJsonImages) return;
      // 加载缓存过程中触发的保存直接跳过（见 readFromForage 调用处）
      if (this.isLoadingForage) return;
      if (this.allowSync && !this.onOff) {
        this.saveToServer();
      }
      this.onOff = false;
      this.persistCache().catch(() => {});
    },

    // ===== 本地缓存分片（v2）=====
    // 服务器上的 mistakebook.json 仍是单文件（备份一个文件即备份全部错题），
    // 这里只改 IndexedDB 本地缓存结构：一条错题一个键，增量写入。
    // 这样每次保存不需要把含全部图片的整份数据序列化成一个超大字符串，
    // 手机端（iOS Safari）不会因内存峰值过高被系统杀掉。
    cacheMetaKey() {
      return this.forageName + "-meta";
    },
    cacheItemKey(shardKey) {
      return this.forageName + "-item-" + shardKey;
    },
    cacheBackupKey() {
      return this.forageName + "-backupFiles";
    },
    cacheMindMapKey() {
      return this.forageName + "-mindMaps";
    },
    // 轻量指纹（长度 + FNV-1a），仅用于判断某个分片内容有没有变化
    cacheFingerprint(str) {
      let h = 0x811c9dc5;
      for (let i = 0; i < str.length; i++) {
        h ^= str.charCodeAt(i);
        h = Math.imul(h, 0x01000193) >>> 0;
      }
      return str.length + ":" + h.toString(36);
    },
    // 让出主线程，避免长时间连续写库把页面卡住
    cacheYield() {
      return new Promise((resolve) => setTimeout(resolve, 0));
    },
    cacheSettingsString() {
      return (
        this.testInterval +
        ":::" +
        this.correctDays +
        ":::" +
        this.excludedKeyWord +
        ":::" +
        this.testTimes +
        ":::" +
        this.reverseList +
        ":::" +
        this.groupNumber +
        ":::" +
        this.imageMaxSide +
        ":::" +
        this.imageWebpQuality +
        ":::" +
        (this.imageAutoBrighten ? "b1" : "b0")
      );
    },
    parseCacheJson(str, fallback) {
      if (str === null || str === undefined) return fallback;
      try {
        return JSON.parse(str);
      } catch (error) {
        return fallback;
      }
    },
    // 串行执行写入：避免并发写导致分片与 meta 不一致
    persistCache() {
      const runner = () => this.writeCacheShards();
      const next = (this._persistChain || Promise.resolve()).then(
        runner,
        runner
      );
      this._persistChain = next.catch(() => {});
      return next;
    },
    async writeCacheShards() {
      if (!this.user || !this.cacheState) return;
      const state = this.cacheState;
      const items = Array.isArray(this.mistaker) ? this.mistaker.slice() : [];
      const itemKeys = [];
      const usedKeys = {};
      const alive = {};
      for (let i = 0; i < items.length; i++) {
        const item = items[i];
        if (!item || typeof item !== "object") continue;
        let str;
        try {
          str = JSON.stringify(item);
        } catch (error) {
          continue;
        }
        let key =
          item.id === undefined || item.id === null ? "" : String(item.id);
        // 极端情况下 id 缺失或重复，用下标兜底，保证每条错题都有独立分片
        if (!key || usedKeys[key]) key = "idx-" + i;
        usedKeys[key] = true;
        alive[key] = true;
        itemKeys.push(key);
        const fp = this.cacheFingerprint(str);
        if (state.items[key] !== fp) {
          await localforage.setItem(this.cacheItemKey(key), str);
          state.items[key] = fp;
        }
        if (i % 20 === 19) await this.cacheYield();
      }
      // 删除已经不存在的错题分片
      const staleKeys = Object.keys(state.items).filter((key) => !alive[key]);
      for (const key of staleKeys) {
        await localforage.removeItem(this.cacheItemKey(key));
        delete state.items[key];
      }
      // backupFiles / dtMindMaps 各占一个分片
      const backupStr = JSON.stringify(this.backupFiles || []);
      const backupFp = this.cacheFingerprint(backupStr);
      if (state.backupFp !== backupFp) {
        await localforage.setItem(this.cacheBackupKey(), backupStr);
        state.backupFp = backupFp;
      }
      const mindMapStr = JSON.stringify(this.dtMindMaps || []);
      const mindMapFp = this.cacheFingerprint(mindMapStr);
      if (state.mindMapFp !== mindMapFp) {
        await localforage.setItem(this.cacheMindMapKey(), mindMapStr);
        state.mindMapFp = mindMapFp;
      }
      // meta 最后写，作为本次写入完成的标志
      const metaStr = JSON.stringify({
        version: 2,
        itemKeys,
        finalQuestionTypeSummary: this.finalQuestionTypeSummary,
        finalSubjectSummary: this.finalSubjectSummary,
        finalCheatSheet: this.finalCheatSheet,
        taskList: this.taskList,
        eraserColor: this.eraserColorAuto ? "" : this.eraserColor,
        settings: this.cacheSettingsString(),
      });
      const metaFp = this.cacheFingerprint(metaStr);
      if (state.metaFp !== metaFp) {
        await localforage.setItem(this.cacheMetaKey(), metaStr);
        state.metaFp = metaFp;
      }
      // 本次是从旧版单键缓存读出来的，分片已完整写入，可以删掉旧键了
      if (this._legacyKeyPending) {
        await localforage.removeItem(this.forageName);
        this._legacyKeyPending = false;
      }
    },
    async readLegacyForageCache() {
      try {
        const value = await localforage.getItem(this.forageName);
        if (!value) return null;
        return JSON.parse(value);
      } catch (error) {
        console.warn("读取旧版缓存失败：", error);
        return null;
      }
    },
    buildCacheData(meta, mistakerList, backupStr, mindMapStr) {
      return {
        finalQuestionTypeSummary: meta.finalQuestionTypeSummary || [],
        finalSubjectSummary: meta.finalSubjectSummary || [],
        finalCheatSheet: meta.finalCheatSheet || [],
        mistaker: mistakerList,
        taskList: meta.taskList || [],
        backupFiles: this.parseCacheJson(backupStr, []),
        dtMindMaps: this.parseCacheJson(mindMapStr, []),
        eraserColor: meta.eraserColor,
        settings: meta.settings,
      };
    },
    async loadCacheFromForage() {
      let meta = null;
      let metaStr = null;
      try {
        metaStr = await localforage.getItem(this.cacheMetaKey());
        if (metaStr) meta = JSON.parse(metaStr);
      } catch (error) {
        console.warn("读取缓存索引失败：", error);
      }
      if (meta && meta.version === 2 && Array.isArray(meta.itemKeys)) {
        if (this.cacheState && metaStr) {
          this.cacheState.metaFp = this.cacheFingerprint(metaStr);
        }
        const keys = meta.itemKeys;
        const list = new Array(keys.length);
        let complete = true;
        // 分批读取，每批之间让出主线程，避免手机端读缓存时长时间无响应
        for (let i = 0; i < keys.length; i += 20) {
          const batchKeys = keys.slice(i, i + 20);
          const batchValues = await Promise.all(
            batchKeys.map((key) =>
              localforage.getItem(this.cacheItemKey(key)).catch(() => null)
            )
          );
          batchValues.forEach((value, index) => {
            if (value === null || value === undefined) {
              complete = false;
              return;
            }
            try {
              list[i + index] = JSON.parse(value);
              // 顺手记下指纹：这样加载后的第一次保存只需要写改动过的错题
              if (this.cacheState) {
                this.cacheState.items[batchKeys[index]] =
                  this.cacheFingerprint(value);
              }
            } catch (error) {
              complete = false;
            }
          });
          if (i + 20 < keys.length) await this.cacheYield();
        }
        if (complete) {
          const [backupStr, mindMapStr] = await Promise.all([
            localforage.getItem(this.cacheBackupKey()).catch(() => null),
            localforage.getItem(this.cacheMindMapKey()).catch(() => null),
          ]);
          if (this.cacheState) {
            if (typeof backupStr === "string") {
              this.cacheState.backupFp = this.cacheFingerprint(backupStr);
            }
            if (typeof mindMapStr === "string") {
              this.cacheState.mindMapFp = this.cacheFingerprint(mindMapStr);
            }
          }
          return this.buildCacheData(meta, list, backupStr, mindMapStr);
        }
        // 分片不完整：优先回退到旧版单键缓存
        console.warn("缓存分片不完整，回退旧版缓存");
        const legacy = await this.readLegacyForageCache();
        if (legacy) {
          this._legacyKeyPending = true;
          return legacy;
        }
        // 旧缓存也读不到（例如迁移后分片损坏），尽量保住已读到的数据
        return this.buildCacheData(
          meta,
          list.filter((item) => item),
          null,
          null
        );
      }
      const legacy = await this.readLegacyForageCache();
      if (!legacy) return {};
      // 本次是从旧版单键读出来的，下次保存成功后可以删掉旧键
      this._legacyKeyPending = true;
      return legacy;
    },
    convertToPinyin() {
      if (!this.inputText.trim()) {
        this.resultText = "";
        return;
      }

      try {
        const pinyinOptions = {
          tone: "num",
          separator: " ",
        };
        let result = pinyin(this.inputText, pinyinOptions);
        this.resultText = result;
      } catch (error) {
        console.error("拼音转换失败：", error);
        this.resultText = "转换失败，请检查输入内容！";
      }
    },
    copyResult() {
      try {
        const tempInput = document.createElement("input");
        tempInput.value = this.resultText;
        document.body.appendChild(tempInput);
        tempInput.select();
        document.execCommand("copy");
        document.body.removeChild(tempInput);
        this.showToast = true;
        setTimeout(() => {
          this.showToast = false;
        }, 2000);
      } catch (error) {
        console.error("复制失败：", error);
        alert("复制失败，请手动复制！");
      }
      this.showPinYinTool = false;
    },
    clearAll() {
      this.inputText = "";
      this.resultText = "";
    },

    readErrorBook(e) {
      const file = e.target.files[0];
      if (!file) return;

      if (file.type !== "application/json" && !file.name.endsWith(".json")) {
        alert("请选择正确的JSON格式错题本文件！");
        e.target.value = "";
        return;
      }

      if (!confirm("导入错题本将覆盖当前错题本所有数据，是否继续？")) {
        e.target.value = "";
        return;
      }
      this.warnIfErrorBookTooLarge(file.size);

      const reader = new FileReader();
      reader.onload = (ev) => {
        try {
          const importData = JSON.parse(ev.target.result || "{}");
          if (!Array.isArray(importData.mistaker)) {
            throw new Error("数据格式错误！");
          }
          const isValidMistaker = importData.mistaker.every((item) => {
            if (typeof item !== "object" || item === null) return false;
            return (
              Object.prototype.hasOwnProperty.call(item, "id") &&
              Object.prototype.hasOwnProperty.call(item, "addDate") &&
              Object.prototype.hasOwnProperty.call(item, "user") &&
              Object.prototype.hasOwnProperty.call(item, "subject")
            );
          });

          if (!isValidMistaker) {
            throw new Error(
              "错题数据格式错误，缺少核心字段（序号/日期/用户/科目）"
            );
          }

          this.finalQuestionTypeSummary =
            importData.finalQuestionTypeSummary || [];
          this.finalSubjectSummary = importData.finalSubjectSummary || [];
          this.finalCheatSheet = importData.finalCheatSheet || [];
          this.mistaker = importData.mistaker || [];
          this.taskList = importData.taskList || [];
          this.migrateTaskCompletionHistory();
          this.migrateQuestionTypeToSubClass();
          this.migrateOriginalText();
          this.backupFiles = importData.backupFiles || [];
          this.dtMindMaps = importData.dtMindMaps || [];
          this.testInterval =
            importData.settings?.split(":::")[0] || "0 7 14 30 50 80 120 180";
          this.correctDays = Number(importData.settings?.split(":::")[1]) || 5;
          this.excludedKeyWord = importData.settings?.split(":::")[2] || "";
          this.testTimes = Number(importData.settings?.split(":::")[3]) || 3;
          this.reverseList =
            (importData.settings?.split(":::")[4] ?? "true") === "true";
          this.groupNumber = Number(importData.settings?.split(":::")[5]) || 10;
          const imageSettings = this.parseImageCompressionSettings(
            importData.settings
          );
          this.imageMaxSide = imageSettings.maxSide;
          this.imageWebpQuality = imageSettings.quality;
          this.imageAutoBrighten = imageSettings.autoBrighten;
          this.applyEraserColorSetting(importData.eraserColor);
          this.resetFilter();
          alert(`导入本地错题本成功！共导入 ${this.mistakerCount} 条错题。`);
          e.target.value = "";
          this.showSettingModal = false;
          this.switchView("list");
        } catch (error) {
          console.error("导入错题本失败：", error);
          alert(`导入失败：${error.message}，请检查文件格式！`);
          e.target.value = "";
        }
      };

      reader.readAsText(file, "utf-8");
    },

    // 登录状态过期提示：force 为 true 时（用户主动操作）每次提示；
    // 后台自动保存等重复触发的场景只提示一次，避免弹窗刷屏
    notifyLoginExpired(force = false) {
      if (!force && this._loginExpiredNotified) return;
      this._loginExpiredNotified = true;
      alert("登陆状态已过期，请重新登陆");
      auth.logout();
    },
    // 移动端登录后：先用轻量元数据比较时间戳，只有服务器确实更新才提示下载；
    // 服务器连不上时给出谨慎使用提示。不再无条件弹“是否下载”。
    confirmMobileServerSync() {
      this.checkUpdate({ mobile: true });
    },

    warnServerUnavailableForMobile() {
      alert("无法连接服务器，浏览器缓存内的错题本可能不是最新的，请谨慎使用。");
    },

    async readFromServer(x) {
      if (!this.user) {
        this.notifyLoginExpired(true);
        return;
      }
      if (x == 1) {
        if (
          !confirm(
            "确定从服务器上更新错题本？当前错题本所有数据将被覆盖。移动网络请注意流量！"
          )
        )
          return;
      }
      this.processing = true;
      this.onOff = true;
      try {
        // 直接走 /api/raw 拿文件原始文本，只做一次 JSON.parse。
        // 原 api.fetch 走 /api/resources + res.json()，会把整份内容先当字符串解析一层，
        // 再 JSON.parse 一次，大文件内存峰值翻倍、手机端易卡死。
        const raw = await api.fetchRawText(
          "/files/!PDJ/user-" + this.user.username + "/mistakebook.json"
        );
        if (typeof raw.size === "number" && isFinite(raw.size)) {
          this.warnIfErrorBookTooLarge(raw.size);
        }
        let importData;
        if (typeof raw.text === "string" && raw.text.trim()) {
          importData = JSON.parse(raw.text);
        } else {
          throw new Error("服务器返回数据格式异常");
        }
        if (!Array.isArray(importData.mistaker)) {
          throw new Error("数据格式错误，缺少错题/任务列表/科目详情列表");
        }
        const isValidMistaker = importData.mistaker.every((item) => {
          if (typeof item !== "object" || item === null) return false;
          return (
            Object.prototype.hasOwnProperty.call(item, "id") &&
            Object.prototype.hasOwnProperty.call(item, "addDate") &&
            Object.prototype.hasOwnProperty.call(item, "user") &&
            Object.prototype.hasOwnProperty.call(item, "subject")
          );
        });
        if (!isValidMistaker) {
          throw new Error(
            "错题数据格式错误，缺少核心字段（题号/日期/用户/科目）"
          );
        }
        this.finalQuestionTypeSummary =
          importData.finalQuestionTypeSummary || [];
        this.finalSubjectSummary = importData.finalSubjectSummary || [];
        this.finalCheatSheet = importData.finalCheatSheet || [];
        this.mistaker = importData.mistaker || [];
        this.taskList = importData.taskList || [];
        this.migrateTaskCompletionHistory();
        this.migrateOriginalText();
        this.backupFiles = importData.backupFiles || [];
        this.dtMindMaps = importData.dtMindMaps || [];
        this.testInterval =
          importData.settings?.split(":::")[0] || "0 7 14 30 50 80 120 180";
        this.correctDays = Number(importData.settings?.split(":::")[1]) || 5;
        this.excludedKeyWord = importData.settings?.split(":::")[2] || "";
        this.testTimes = Number(importData.settings?.split(":::")[3]) || 3;
        this.reverseList =
          (importData.settings?.split(":::")[4] ?? "true") === "true";
        this.groupNumber = Number(importData.settings?.split(":::")[5]) || 10;
        const imageSettings = this.parseImageCompressionSettings(
          importData.settings
        );
        this.imageMaxSide = imageSettings.maxSide;
        this.imageWebpQuality = imageSettings.quality;
        this.imageAutoBrighten = imageSettings.autoBrighten;
        this.applyEraserColorSetting(importData.eraserColor);
        this.resetFilter();
        this.processing = false;
        alert(`从服务器导入成功！共导入 ${this.mistakerCount} 条错题。`);
        this.lastModifiedTime = Date.now();
        window.localStorage.setItem(
          this.user.username + "lastSaved",
          this.lastModifiedTime
        );
      } catch (error) {
        this.processing = false;
        if (!this.user) {
          this.notifyLoginExpired(true);
          return;
        }
        alert(`从服务器导入错题本失败：${error.message}！`);
      }
    },

    async readFromForage() {
      let importData1 = {};
      try {
        importData1 = await this.loadCacheFromForage();
      } catch (error) {
        console.error("从localforage读取数据失败:", error);
        importData1 = {};
      }
      if (!Array.isArray(importData1.mistaker)) {
        throw new Error("数据格式错误！");
      }
      const isValidMistaker = importData1.mistaker.every((item) => {
        if (typeof item !== "object" || item === null) return false;
        return (
          Object.prototype.hasOwnProperty.call(item, "id") &&
          Object.prototype.hasOwnProperty.call(item, "addDate") &&
          Object.prototype.hasOwnProperty.call(item, "user") &&
          Object.prototype.hasOwnProperty.call(item, "subject")
        );
      });

      if (!isValidMistaker) {
        throw new Error(
          "错题数据格式错误，缺少核心字段（题号/日期/用户/科目）"
        );
      }
      // 注意：缓存加载阶段不要再做“整份数据图片转码 + 回写缓存”这类重活。
      // iOS 上数据量大时，解码大图 + 超大画布 + 重新序列化写入 IndexedDB 会让页面内存翻倍，
      // 页面被系统杀掉后浏览器会自动重载，然后又重复同样的操作，于是出现
      // “重复出现问题 / 彻底打不开”的死循环。图片在导入时就已经转成 webp。
      const importData = importData1;
      this.finalQuestionTypeSummary = importData.finalQuestionTypeSummary || [];
      this.finalSubjectSummary = importData.finalSubjectSummary || [];
      this.finalCheatSheet = importData.finalCheatSheet || [];
      this.mistaker = importData.mistaker || [];
      this.taskList = importData.taskList || [];
      this.migrateTaskCompletionHistory();
      this.migrateQuestionTypeToSubClass();
      this.migrateOriginalText();
      this.backupFiles = importData.backupFiles || [];
      this.dtMindMaps = importData.dtMindMaps || [];
      this.testInterval =
        importData.settings?.split(":::")[0] || "0 7 14 30 50 80 120 180";
      this.correctDays = Number(importData.settings?.split(":::")[1]) || 5;
      this.excludedKeyWord = importData.settings?.split(":::")[2] || "";
      this.testTimes = Number(importData.settings?.split(":::")[3]) || 3;
      this.reverseList =
        (importData.settings?.split(":::")[4] ?? "true") === "true";
      this.groupNumber = Number(importData.settings?.split(":::")[5]) || 10;
      const imageSettings = this.parseImageCompressionSettings(
        importData.settings
      );
      this.imageMaxSide = imageSettings.maxSide;
      this.imageWebpQuality = imageSettings.quality;
      this.imageAutoBrighten = imageSettings.autoBrighten;
      this.applyEraserColorSetting(importData.eraserColor);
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
.filter-header {
  display: flex;
  align-items: center;
  cursor: pointer;
  border-radius: 6px;
}

.settingBoxContainer {
  display: flex;
  position: fixed;
  width: 65%;
  left: 50%;
  transform: translate(-50%, 0);
  bottom: 0.2em;
  justify-content: center;
  align-items: center;
  z-index: 1010;
  -webkit-user-select: text;
  -moz-user-select: text;
  -ms-user-select: text;
  user-select: text;
}

.settingBox {
  position: relative;
  width: 100%;
  height: 100%;
  padding: 1em;
  border-radius: 10px;
  overflow-y: auto;
  background: #999;
  max-width: 100vw;
  overflow-x: hidden;
  padding: 0 10px;
  box-sizing: border-box;
}

.filter-arrow {
  margin-right: 16px;
  font-size: 16px;
  transition: transform 0.3s ease;
}

.filter-arrow.up {
  transform: rotate(180deg);
}

.main-content {
  width: 100%;
  padding-top: 3px;
  white-space: pre-wrap; /* 关键：保留换行 + 自动换行 */
  word-wrap: break-word;
}

.home-view {
  display: flex;
  gap: 20px;
  justify-content: center;
  margin-top: 50px;
}

.home-btn {
  width: 120px;
  height: 60px;
  font-size: 18px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s;
}

.home-btn:hover {
  background-color: #2980b9;
  transform: translateY(-2px);
}

.add-view {
  background-color: white;
  padding: 20px 0;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.paper-add-view {
  box-sizing: border-box;
  padding: 20px 10px 160px;
}

.paper-add-title-row {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
}

.paper-add-title-row h3 {
  margin: 0;
}

.paper-auto-add-toggle {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin: 5px 0;
  font-size: 14px;
  color: #333;
  cursor: pointer;
  user-select: none;
}

.paper-auto-add-help-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  width: 16px;
  height: 16px;
  padding: 0;
  border: 1px solid #888;
  border-radius: 50%;
  background: #fff;
  color: #666;
  font-size: 12px;
  line-height: 1;
  cursor: pointer;
}

.paper-auto-add-help-btn:hover {
  border-color: #409eff;
  background: #409eff;
  color: #fff;
}

.paper-auto-crop-title {
  padding: 10px 12px 0;
  color: wheat;
  font-size: 15px;
  font-weight: 600;
  text-align: center;
}

/* 自动添加截图流程：左侧已有错题缩略图（可整体向左收起） */
.paper-auto-crop-thumbs-wrap {
  position: absolute;
  top: 44px;
  left: 0;
  bottom: 96px;
  z-index: 3010;
  display: flex;
  align-items: center;
  pointer-events: none;
}

.paper-auto-crop-thumbs {
  flex: 0 0 auto;
  width: 108px;
  height: 100%;
  margin-left: 8px;
  display: flex;
  flex-direction: column;
  box-sizing: border-box;
  padding: 6px;
  border: 1px solid rgba(245, 222, 179, 0.55);
  border-radius: 6px;
  background: rgba(0, 0, 0, 0.65);
  pointer-events: auto;
  transition:
    transform 0.2s ease,
    opacity 0.2s ease;
}

.paper-auto-crop-thumbs-wrap.is-collapsed .paper-auto-crop-thumbs {
  transform: translateX(-124px);
  opacity: 0;
  pointer-events: none;
}

.paper-auto-crop-thumbs-toggle {
  position: absolute;
  left: 116px;
  top: 50%;
  transform: translateY(-50%);
  width: 18px;
  height: 46px;
  padding: 0;
  border: 1px solid rgba(245, 222, 179, 0.55);
  border-left: none;
  border-radius: 0 4px 4px 0;
  background: rgba(0, 0, 0, 0.65);
  color: wheat;
  font-size: 12px;
  line-height: 1;
  cursor: pointer;
  pointer-events: auto;
  transition: left 0.2s ease;
}

.paper-auto-crop-thumbs-wrap.is-collapsed .paper-auto-crop-thumbs-toggle {
  left: 0;
  border-left: 1px solid rgba(245, 222, 179, 0.55);
  border-right: none;
  border-radius: 0 4px 4px 0;
}

.paper-auto-crop-thumbs-title {
  flex: 0 0 auto;
  margin-bottom: 6px;
  color: wheat;
  font-size: 12px;
  line-height: 1.3;
  text-align: center;
}

.paper-auto-crop-thumbs-list {
  flex: 1 1 auto;
  min-height: 0;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.paper-auto-crop-thumb {
  position: relative;
  flex: 0 0 auto;
  width: 100%;
  height: 88px;
  padding: 0;
  border: 1px solid rgba(245, 222, 179, 0.6);
  border-radius: 4px;
  overflow: hidden;
  background: #222;
  cursor: pointer;
}

.paper-auto-crop-thumb img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.paper-auto-crop-thumb span {
  position: absolute;
  left: 2px;
  bottom: 2px;
  min-width: 16px;
  padding: 0 3px;
  border-radius: 3px;
  background: rgba(0, 0, 0, 0.72);
  color: wheat;
  font-size: 11px;
  line-height: 16px;
  text-align: center;
}

/* 已有错题预览 */
.paper-auto-crop-preview {
  position: absolute;
  inset: 0;
  z-index: 3040;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  background: rgba(0, 0, 0, 0.88);
}

.paper-auto-crop-preview-inner {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  max-width: 100%;
  max-height: 100%;
}

.paper-auto-crop-preview-head {
  flex: 0 0 auto;
  color: wheat;
  font-size: 14px;
  text-align: center;
}

.paper-auto-crop-preview-inner img {
  max-width: 100%;
  max-height: calc(100vh - 160px);
  object-fit: contain;
  background: #fff;
}

.paper-auto-crop-preview-actions {
  display: flex;
  gap: 48px;
  flex: 0 0 auto;
}

.paper-auto-crop-preview-actions button {
  min-width: 96px;
  padding: 8px 16px;
  border: 1px solid wheat;
  border-radius: 4px;
  background: transparent;
  color: wheat;
  cursor: pointer;
}

.paper-auto-crop-preview-actions button:first-child {
  border-color: #e57373;
  color: #ffcdd2;
}

@media (max-width: 600px) {
  .paper-auto-crop-thumbs-wrap {
    bottom: 120px;
  }

  .paper-auto-crop-thumbs {
    width: 76px;
  }

  .paper-auto-crop-thumbs-wrap.is-collapsed .paper-auto-crop-thumbs {
    transform: translateX(-92px);
  }

  .paper-auto-crop-thumbs-toggle {
    left: 84px;
  }

  .paper-auto-crop-thumbs-title {
    font-size: 11px;
  }

  .paper-auto-crop-thumb {
    height: 64px;
  }

  .paper-auto-crop-preview {
    padding: 12px;
  }

  .paper-auto-crop-preview-head {
    font-size: 12px;
  }

  .paper-auto-crop-preview-inner img {
    max-height: calc(100vh - 180px);
  }

  .paper-auto-crop-preview-actions {
    gap: 32px;
  }

  .paper-auto-crop-preview-actions button {
    min-width: 80px;
    padding: 8px 12px;
  }
}

.paper-basic-section {
  padding-bottom: 4px;
}

.paper-section-label {
  display: block;
  margin-bottom: 12px;
  font-weight: 600;
  color: #333;
}

.paper-date-group {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: nowrap;
  overflow-x: auto;
}

.paper-inline-label {
  flex: 0 0 auto;
  font-weight: 500;
  color: #333;
}

.paper-date-text {
  min-width: 0;
  color: #666;
  font-size: 13px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.paper-date-group input {
  flex: 0 0 auto;
  width: auto;
  padding: 6px 8px;
}

.paper-candidate-edit {
  cursor: pointer;
  color: blue;
  text-decoration: underline;
}

.paper-upload-tip {
  margin-left: 10px;
  color: #666;
  font-size: 13px;
}

.paper-edit-cancel-btn {
  margin-left: 10px;
  cursor: pointer;
  padding: 4px 10px;
  border-radius: 4px;
  border: 1px solid #ddd;
  background: #fff;
  color: #555;
}

.paper-question-card {
  scroll-margin-top: 12px;
}

.paper-question-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-bottom: 16px;
  color: #2c3e50;
}

.paper-question-heading h4 {
  margin: 0;
  color: #1976d2;
}

.paper-question-heading span {
  color: #666;
  font-size: 13px;
}

.paper-question-delete-btn {
  padding: 2px 10px;
  font-size: 12px;
  line-height: 1.5;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  background: #fff;
  color: #e53935;
  cursor: pointer;
  transition: all 0.15s ease;
}

.paper-question-delete-btn:hover {
  background: #e53935;
  color: #fff;
  border-color: #e53935;
}

.paper-wangeditor {
  height: 200px;
  box-sizing: border-box;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: white;
}

.paper-wangeditor:focus-within {
  border-color: #3498db;
  box-shadow: 0 0 0 2px rgba(52, 152, 219, 0.12);
}

.paper-wangeditor-answer {
  height: 120px;
}

.crop-toolbar {
  margin: 8px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.crop-toolbar-row {
  display: flex;
  gap: 10px;
  align-items: center;
  flex-wrap: wrap;
}

.crop-toolbar-actions button {
  flex: 1 1 auto;
  min-width: 96px;
  padding: 10px 16px;
}

.crop-toolbar-actions button:disabled {
  background: #888 !important;
  color: #ddd;
  cursor: not-allowed;
  opacity: 0.7;
}

.eraser-toolbar-row {
  flex-wrap: nowrap;
  gap: 6px;
}

.eraser-toolbar-row input[type="range"] {
  min-width: 0;
}

.crop-angle-btn {
  background: black;
  padding: 0;
  color: wheat;
  border-radius: 4px;
  cursor: pointer;
  border: 0;
  font-size: 12px;
}

.crop-angle-btn:active {
  background: #e6cf87;
}

.paper-crop-action {
  margin-top: 8px;
  text-align: right;
}

.paper-crop-action button {
  background: #eaf6ff;
  color: #1976d2;
  border: 1px solid #8ec9f2;
}

.paper-level-btn {
  color: #d8c400;
  font-size: 1.2em;
  cursor: pointer;
}

.paper-level-value {
  color: darkblue;
  font-size: 1.2em;
}

.paper-add-footer {
  position: fixed;
  z-index: 1800;
  left: 50%;
  bottom: 0;
  transform: translateX(-50%);
  display: flex;
  flex-direction: row;
  gap: 8px;
  box-sizing: border-box;
  width: 100%;
  max-width: 900px;
  padding: 10px 16px calc(10px + env(safe-area-inset-bottom));
  border-top: 1px solid #b7dfc2;
  background: rgba(240, 255, 240, 0.97);
  box-shadow: 0 -2px 10px rgba(0, 0, 0, 0.12);
}

.paper-add-footer button {
  flex: 1;
  min-width: 0;
  padding: 10px 16px;
  border: none;
  border-radius: 5px;
  color: white;
  font-size: 16px;
  cursor: pointer;
}

.paper-add-question-btn {
  background: #27ae60;
}

.paper-draft-btn {
  background: coral;
}

.paper-save-all-btn {
  background: #3498db;
}

.paper-add-footer button:disabled {
  cursor: not-allowed;
  opacity: 0.6;
}

.error-form {
  margin-top: 20px;
}

.form-group {
  margin-bottom: 16px;
}

.form-group label {
  display: block;
  margin-bottom: 6px;
  font-weight: 500;
  color: #333;
}

.required {
  color: #e74c3c;
}

.form-group input,
.form-group textarea {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  width: 100%;
}

.form-group textarea {
  resize: vertical;
  min-height: 80px;
}

.checkbox-label {
  align-items: center;
  font-size: 14px;
}

.checkbox-label input {
  margin-right: 8px;
}

.imgs-preview {
  margin-top: 8px;
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.img-preview-item {
  position: relative;
  width: 150px;
  height: 120px;
  border: 1px solid #ddd;
  border-radius: 4px;
  overflow: hidden;
}

.img-preview-item img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.img-delete-btn {
  position: absolute;
  top: 5px;
  right: 5px;
  width: 20px;
  height: 20px;
  background-color: rgba(0, 0, 0, 0.7);
  color: white;
  text-align: center;
  line-height: 20px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.2s;
}

.img-delete-btn:hover {
  background-color: #e74c3c;
}

.img-edit-btn {
  position: absolute;
  top: 5px;
  left: 5px;
  width: 20px;
  height: 20px;
  background-color: rgba(0, 0, 0, 0.7);
  color: white;
  text-align: center;
  line-height: 20px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.2s;
}

.img-edit-btn:hover {
  background-color: #2196f3;
}

.img-erase-btn {
  position: absolute;
  top: 5px;
  left: 5px;
  width: 20px;
  height: 20px;
  background-color: rgba(0, 0, 0, 0.7);
  color: white;
  text-align: center;
  line-height: 20px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 11px;
  transition: background-color 0.2s;
}

.img-erase-btn:hover {
  background-color: #4caf50;
}

.eraser-stage {
  flex: 1 1 0;
  min-height: 0;
  box-sizing: border-box;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
}

.eraser-stage canvas {
  max-width: 100%;
  max-height: 100%;
  width: auto;
  height: auto;
  touch-action: none;
  background: #fff;
  box-shadow: 0 0 8px rgba(255, 255, 255, 0.2);
  transform-origin: 0 0;
}

.eraser-hint {
  height: 2em;
  line-height: 2em;
  font-size: 12px;
  padding: 0 8px;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.eraser-stage canvas.ers-moving {
  cursor: grab;
}

.eraser-move-btn.is-active {
  background: #3498db;
  color: #fff;
  border-color: #3498db;
}

.eraser-color-btn,
.eraser-move-btn {
  height: 30px;
  box-sizing: border-box;
}

.eraser-color-btn {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  padding: 6px 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: #f6f6f6;
  color: #222;
  cursor: pointer;
  user-select: none;
  white-space: nowrap;
}

.eraser-move-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: #f6f6f6;
  color: #222;
  cursor: pointer;
}

.eraser-shape-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  width: 30px;
  height: 30px;
  box-sizing: border-box;
  padding: 0;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: #f6f6f6;
  color: #222;
  cursor: pointer;
  white-space: nowrap;
  font-size: 12px;
}

.eraser-shape-icon {
  display: inline-block;
  width: 12px;
  height: 12px;
  background: #222;
  border-radius: 2px;
}

.eraser-shape-icon.is-round {
  border-radius: 50%;
}

.eraser-color-stack {
  display: flex;
  flex-direction: column;
  align-items: stretch;
  gap: 2px;
}

.eraser-reset-color-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  width: 30px;
  height: 30px;
  box-sizing: border-box;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: #f6f6f6;
  color: #444;
  cursor: pointer;
  padding: 0;
}

.eraser-color-swatch {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  border: 1px solid rgba(0, 0, 0, 0.35);
  box-sizing: border-box;
}

.eraser-color-btn input[type="color"] {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  opacity: 0;
  border: 0;
  padding: 0;
  cursor: pointer;
}

.paper-rows {
  margin-top: 10px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.paper-row {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  padding: 8px;
  border: 1px solid #e0e0e0;
  border-radius: 6px;
  background: #fff;
}

.paper-thumb {
  position: relative;
  flex: 0 0 120px;
  width: 120px;
  height: 150px;
  border: 1px solid #ddd;
  border-radius: 4px;
  overflow: hidden;
  background: #fafafa;
}

.paper-thumb img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  cursor: pointer;
}

.paper-meta {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding-top: 2px;
}

.paper-meta-line {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 0.95em;
}

.paper-meta-label {
  flex: 0 0 auto;
  color: #555;
  white-space: nowrap;
}

.paper-meta-input {
  flex: 1;
  min-width: 0;
  padding: 3px 6px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 0.95em;
}

.paper-meta-combo {
  position: relative;
  flex: 1;
  min-width: 0;
  display: flex;
  align-items: center;
}

.paper-meta-combo .paper-meta-input {
  width: 100%;
  padding-right: 26px;
}

.paper-meta-caret {
  position: absolute;
  right: 1px;
  top: 1px;
  bottom: 1px;
  width: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f6f6f6;
  border-left: 1px solid #ddd;
  border-radius: 0 3px 3px 0;
  color: #666;
  font-size: 0.8em;
  cursor: pointer;
  user-select: none;
  -webkit-user-select: none;
}

.paper-meta-menu {
  position: absolute;
  top: calc(100% + 2px);
  left: 0;
  right: 0;
  z-index: 1200;
  max-height: 240px;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
  background: #fff;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.paper-meta-menu-item {
  padding: 8px 10px;
  font-size: 0.95em;
  color: #333;
  cursor: pointer;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.paper-meta-menu-item:hover,
.paper-meta-menu-item.active {
  background: #e8f2ff;
}

.paper-meta-menu-empty {
  padding: 8px 10px;
  font-size: 0.9em;
  color: #999;
}

.form-actions {
  margin-top: 20px;
  display: flex;
  gap: 10px;
}

.cancel-btn {
  padding: 8px 16px;
  background-color: #e9e3e3;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.candidate-list {
  width: 100%;
  margin-top: 4px;
  padding: 6px 8px;
  background-color: #f8f9fa;
  border-radius: 4px;
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  align-items: center;
  flex-wrap: nowrap;
  overflow-x: auto;
}

.candidate-label {
  font-size: 12px;
  color: #999;
  flex-shrink: 0;
}

.candidate-item {
  font-size: 12px;
  flex-shrink: 0;
  padding: 2px 8px;
  background-color: #e9ecef;
  border-radius: 12px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.candidate-item:hover {
  background-color: #dee2e6;
}

.candidate-item:active {
  background-color: #ced4da;
}

.star-rating {
  display: flex;
  align-items: center;
  gap: 4px;
  margin-top: 4px;
}

.star {
  font-size: 20px;
  color: #ddd;
  cursor: pointer;
  transition: color 0.2s;
}

.star.active {
  color: #e74c3c;
}

.star:hover {
  color: #ff6b6b;
}

.rating-text {
  margin-left: 8px;
  font-size: 14px;
  color: #666;
}

.question-type-summary-view,
.list-view,
.task-view {
  background-color: white;
  padding: 0;
  border-radius: 8px;
}

/* 日积月累任务列表：固定标题行与表头，仅任务表格体滚动 */
.task-view {
  display: flex;
  flex-direction: column;
  max-height: calc(100vh - 90px);
  overflow: hidden;
}

.task-view > .task-view-header {
  flex-shrink: 0;
}

.filter-section {
  margin: 5px 0;
  padding: 8px;
  background-color: #f8f9fa;
  border-radius: 6px;
}

.filter-section h4 {
  margin: 0 0 12px 0;
  font-size: 16px;
  color: #333;
}

.filter-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.filter-row {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  align-items: flex-start;
}

.filter-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-width: 80px;
  flex: 1;
}

.filter-item label {
  font-size: 14px;
  color: #666;
  font-weight: 500;
}

.filter-item input,
.filter-item select {
  padding: 6px 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
}

.range-input {
  display: flex;
  align-items: center;
  gap: 8px;
}

.range-input input {
  width: 60px;
  text-align: center;
}

.range-sep,
.date-sep {
  color: #999;
}

.date-sep {
  margin: 0 8px;
}

.filter-actions {
  display: flex;
  gap: 10px;
}

.filter-btn,
.reset-btn {
  padding: 6px 16px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.filter-btn:hover,
.reset-btn:hover {
  background-color: #2980b9;
}

.error-list,
.task-list {
  margin-top: 0;
}

/* 平铺列表分页条 */
.list-pager {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 8px;
  padding: 12px 4px 20px;
}

.list-pager-info {
  font-size: 0.95em;
  color: #333;
  white-space: nowrap;
}

.list-pager button:disabled {
  background-color: #bbbbbb;
  color: #f0f0f0;
  cursor: not-allowed;
}

.task-calendar-wrap {
  margin-top: 12px;
  overflow: auto;
  flex: 1 1 auto;
  min-height: 0;
  border: 2px solid #90a4ae;
  border-radius: 6px;
  background: white;
}

.task-calendar-table {
  border-collapse: separate;
  border-spacing: 0;
  width: max-content;
  min-width: 100%;
  font-size: 13px;
  table-layout: auto;
}

.task-calendar-table thead th {
  background-color: #e8f0fe;
  color: #1a73e8;
  font-weight: 600;
  padding: 8px 6px;
  border-bottom: 2px solid #1a73e8;
  border-right: 1px solid #b0bec5;
  text-align: center;
  position: sticky;
  top: 0;
  z-index: 2;
  white-space: nowrap;
}

.task-calendar-table thead th:last-child {
  border-right: none;
}

.task-calendar-table thead th.col-task,
.task-calendar-table tbody td.col-task {
  text-align: left;
}

.task-calendar-table thead th.col-task {
  min-width: 240px;
  position: sticky;
  left: 0;
  z-index: 3;
  background-color: #e8f0fe;
  border-right: 2px solid #90a4ae;
}

.task-calendar-table thead th.col-action,
.task-calendar-table tbody td.col-action {
  min-width: 70px;
  border-right: 2px solid #90a4ae;
}

.task-calendar-table thead th.col-day,
.task-calendar-table tbody td.col-day {
  min-width: 36px;
  max-width: 36px;
  padding: 4px 2px;
  text-align: center;
  white-space: nowrap;
  vertical-align: middle;
}

.dual-checkbox {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.task-calendar-table tbody td {
  padding: 8px 6px;
  border-bottom: 1px solid #b0bec5;
  border-right: 1px solid #cfd8dc;
  vertical-align: middle;
}

.task-calendar-table tbody td:last-child {
  border-right: none;
}

.task-calendar-table tbody td.col-task {
  position: sticky;
  left: 0;
  background: white;
  z-index: 2;
  min-width: 240px;
  max-width: 300px;
  border-right: 2px solid #90a4ae;
  box-shadow: 2px 0 4px rgba(0, 0, 0, 0.06);
}

.task-calendar-table tbody tr:hover td {
  background-color: #f8fbff;
}

.task-calendar-table tbody tr:hover td.col-task {
  background-color: #f8fbff;
}

.cal-task-header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 4px;
  font-size: 13px;
  margin-bottom: 4px;
}

.cal-task-header .task-id {
  font-weight: bold;
  color: #3498db;
}

.cal-task-content {
  color: #333;
  font-size: 13px;
  line-height: 1.4;
  white-space: pre-wrap;
  word-break: break-word;
}

.task-calendar-table th.today,
.task-calendar-table td.today {
  background-color: #fff4e5 !important;
  color: #d84315;
  font-weight: bold;
}

.task-calendar-table td.col-day.past {
  background-color: #f2f2f2;
  color: #999;
}

.task-calendar-table td.col-day.past.done-both {
  background-color: #e8f5e9;
  color: #2e7d32;
}

.task-calendar-table td.col-day.past.done-partial {
  background-color: #fff8e1;
  color: #f57f17;
}

.task-calendar-table td.col-day.today.done-both {
  background-color: #c8e6c9 !important;
}

.task-calendar-table td.col-day.today.done-partial {
  background-color: #ffe0b2 !important;
}

.task-calendar-table td.col-day.future {
  background-color: #fafafa;
}

.task-calendar-table td.col-day .completion-checkbox {
  width: 14px;
  height: 14px;
  cursor: pointer;
}

.task-calendar-table td.col-day .completion-checkbox.user1 {
  accent-color: #1976d2;
}

.task-calendar-table td.col-day .completion-checkbox.user2 {
  accent-color: #e91e63;
}

.task-calendar-table td.col-day.past .completion-checkbox {
  cursor: not-allowed;
  opacity: 0.6;
}

.task-calendar-table td.col-day.future {
  color: #bbb;
}

.error-item,
.task-item {
  background-color: #d4edda;
  padding: 16px;
  border: 1px solid cadetblue;
  border-radius: 4px;
  margin: 6px 0;
}

.task-item:has(.completion-checkbox:checked) {
  border-left: 4px solid #27ae60;
  background-color: #f8fff8;
}

.error-header,
.error-footer {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
}

.error-header {
  justify-content: space-between;
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 3px solid black;
}

.error-footer {
  justify-content: right;
  padding-top: 8px;
}

.error-id,
.task-id {
  font-weight: bold;
  color: #3498db;
}

.error-date {
  color: #999;
  font-size: 14px;
}

.error-importance {
  display: flex;
  align-items: center;
  gap: 4px;
  justify-content: right;
}

.importance-label {
  font-size: 14px;
  color: #666;
  flex-shrink: 0;
}

.small-imgs-wrap {
  display: inline-flex;
  gap: 8px;
}

.small-img {
  max-width: 100px;
  max-height: 80px;
  border: 1px solid #ddd;
  border-radius: 4px;
  margin-top: 8px;
}

.empty-tip {
  text-align: center;
  padding: 40px;
  color: #999;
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

.large-errorbook-warning-modal {
  width: calc(100% - 32px);
  max-width: 420px;
  padding: 20px;
  line-height: 1.6;
}

.large-errorbook-warning-modal h3 {
  margin: 0 0 12px;
  color: #333;
}

.large-errorbook-warning-modal p {
  margin: 0;
  color: #333;
}

.large-errorbook-warning-option {
  display: flex;
  align-items: center;
  gap: 8px;
  min-height: 44px;
  margin-top: 16px;
  color: #333;
  cursor: pointer;
}

.large-errorbook-warning-option input {
  width: 20px;
  height: 20px;
  margin: 0;
}

.large-errorbook-warning-actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 16px;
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

.data-manage-section {
  margin: 20px 0;
  padding: 16px;
  background-color: #999;
  border-radius: 6px;
}

.data-manage-section h5 {
  margin: 0 0 16px 0;
  font-size: 15px;
  /* 原来是 #333，在 #999 的底色上对比度太低，手机上看起来像“禁用”状态 */
  color: #fff;
}

/* 勾选框整行都可点，并把点击热区放大到手机好按的尺寸（原来只有 18px 的小方块可点） */
.setting-checkbox-row {
  display: flex;
  align-items: center;
  gap: 8px;
  min-height: 44px;
  cursor: pointer;
  -webkit-tap-highlight-color: transparent;
}

.setting-checkbox-row .completion-checkbox {
  flex-shrink: 0;
  width: 20px;
  height: 20px;
  margin: 0;
}

/* 手机端禁用自动同步选项：置灰并禁止点击 */
.setting-checkbox-row.is-disabled {
  cursor: not-allowed;
  opacity: 0.6;
}

.setting-checkbox-row.is-disabled .completion-checkbox {
  cursor: not-allowed;
}

.setting-item {
  margin-bottom: 16px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.setting-item label {
  font-size: 14px;
  font-weight: 500;
  color: white;
  width: 100%;
}

.data-btn {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.setting-tip {
  font-size: 12px;
  color: #333;
  margin: 4px 0 0 0;
}

.setting-divider {
  height: 1px;
  background-color: #3498db;
  margin: 16px 0;
}

.image-viewer-modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 3000;
  background-color: black;
  display: flex;
  flex-direction: column;
}

.crop-stage {
  position: relative;
  flex: 1 1 0;
  min-height: 0;
  overflow: hidden;
}

.crop-stage :deep(.cropper-modal) {
  opacity: 0.3;
}

.crop-stage > img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.modal-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: black;
}

.image-content {
  width: 90%;
  height: 85vh;
  padding: 3px;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  position: relative;
  z-index: 1001;
  background-color: black;
  border-radius: 8px;
  overflow: hidden;
}

.full-image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  object-position: center;
}

.upload-wrap {
  position: relative;
  display: inline-block;
}

.upload-input {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  opacity: 0;
  cursor: pointer;
}

.upload-btn {
  display: inline-block;
  padding: 8px 16px;
  background-color: #3498db;
  color: white;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

.upload-btn:hover {
  background-color: #2980b9;
}

.read-btn {
  padding: 4px 8px;
  margin-left: 5px;
  background-color: #4caf50;
  color: white;
  border: none;
  border-radius: 3px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

.read-btn:hover {
  background-color: #45a049;
}

.error-item.reading {
  border: 2px solid #4caf50;
  background-color: #f8fff8;
}

.summary-list {
  margin-top: 20px;
}

.summary-item {
  background-color: #f9f9f9;
  padding: 0px;
  border: 1px solid #eee;
  border-radius: 6px;
  margin-bottom: 16px;
}

.summary-header {
  display: flex;
  align-items: center;
  margin-bottom: 12px;
  padding-bottom: 8px;
  border-bottom: 1px solid #ddd;
}

.question-type-title {
  font-size: 18px;
  font-weight: bold;
  color: #2c3e50;
}

.question-count {
  margin-left: 10px;
  color: #7f8c8d;
  font-size: 14px;
}

.summary-content {
  margin: 8px 0;
  line-height: 1.5;
}

.summary-text {
  white-space: pre-line;
  margin-top: 4px;
  padding: 8px;
  background-color: #f8f9fa;
  border-radius: 4px;
  border-left: 3px solid #3498db;
}

.error-content p,
.summary-item p {
  margin: 0;
  line-height: 1.5;
}

.error-content p strong {
  color: #333;
}

.error-content p:nth-child(6) {
  color: #e74c3c;
  font-weight: 500;
}

.trap-summary-view {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.trap-title {
  font-size: 18px;
  font-weight: bold;
  color: #e74c3c;
}

.trap-summary-view .summary-text {
  background-color: #fff5f5;
  border-left: 3px solid #e74c3c;
}

.custom-toolbar {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 10px;
  background: rgba(0, 0, 0, 0.7);
  padding: 10px;
  border-radius: 5px;
  z-index: 1002;
}

.toolbar-btn {
  padding: 8px 12px;
  background: #3498db;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

.toolbar-btn:hover {
  background: #2980b9;
}

:deep(.vel-img) {
  max-width: 90vw;
  max-height: 90vh;
  object-fit: contain;
}

:deep(.vel-btn-close) {
  color: white;
  font-size: 30px;
  top: 20px;
  right: 20px;
}

:deep(.vel-btn-close:hover) {
  color: #ff6b6b;
}

img {
  width: 100%;
  height: 90vh;
  display: block;
}

@media (max-width: 738px) {
  img {
    height: 76vh;
  }

  .settingBoxContainer {
    width: 100%;
  }
}

.input-with-button {
  display: flex;
  align-items: center;
  gap: 8px;
}

.input-with-button input {
  flex: 1;
}

.toggle-summary-btn {
  padding: 6px 8px;
  min-width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #f0f0f0;
  border: 1px solid #ddd;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.toggle-summary-btn:hover {
  background-color: #e0e0e0;
  border-color: #ccc;
}

.toggle-summary-btn .material-icons {
  font-size: 18px;
  color: #666;
}

.subject-summary-view {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.subject-title {
  font-size: 18px;
  font-weight: bold;
  color: #2c3e50;
}

.subject-summary-view .summary-text {
  border-left: 3px solid #3498db;
}

.subject-summary-modal {
  width: 100%;
  height: 100%;
  overflow-y: auto;
}

.subject-summary-modal .modal-body {
  padding: 16px 0;
}

.subject-summary-modal .file-input {
  width: 100%;
  margin-top: 8px;
}

.subject-summary-modal .modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  border-top: 1px solid #eee;
}

.subject-group,
.subclass-group,
.questiontype-group {
  margin: 6px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
}

.subject-group {
  margin: 6px 0;
}

.subclass-group {
  border-color: #d0d0d0;
  border-radius: 6px;
}

.questiontype-group {
  border-color: #c0c0c0;
  border-radius: 4px;
}

.group-count {
  color: #666;
  font-size: 0.9em;
}

.group-header {
  background-color: #f5f5f5;
  border-bottom: 1px solid #e0e0e0;
  cursor: pointer;
  user-select: none;
  transition: background-color 0.3s ease;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
}

.group-header:hover {
  background-color: rgba(0, 0, 0, 0.05);
}

.header-content {
  display: flex;
  align-items: center;
  gap: 10px;
  flex: 1;
}

.collapse-icon {
  transition: transform 0.3s ease;
  font-size: 12px;
  color: #666;
}

.collapse-icon.collapsed {
  transform: rotate(-90deg);
}

.group-content {
  transition: all 0.3s ease;
}

.subject-header {
  background-color: #e3f2fd;
}

.subclass-header {
  background-color: #f3e5f5;
}

.questiontype-header {
  background-color: #e8f5e8;
}

.group-header h4,
.group-header h5,
.group-header h6 {
  margin: 0;
  color: #333;
}

.expand-all-btn {
  padding: 6px 12px;
  background-color: white;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

.expand-all-btn:hover {
  background-color: #2980b9;
}

.form-section {
  padding: 20px 10px 0 10px;
  border-radius: 8px;
  margin-bottom: 20px;
  border: 1px solid #e0e0e0;
}

.basic-info-section {
  background-color: #f0f8ff;
  border-left: 4px solid #3498db;
}

.detailed-content-section {
  background-color: #f0fff0;
  border-left: 4px solid #27ae60;
}

.section-title {
  font-size: 16px;
  font-weight: bold;
  color: #2c3e50;
  margin-bottom: 16px;
  padding-bottom: 8px;
  border-bottom: 1px solid #ddd;
}

.collapsible-section {
  border: 2px solid springgreen;
  border-radius: 6px;
  padding: 12px;
  margin-bottom: 16px;
  background-color: #fafafa;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;
  padding: 8px 0;
  user-select: none;
}

.section-header label {
  margin: 0;
  font-weight: 600;
  color: #333;
  font-size: 16px;
}

.collapse-arrow {
  font-size: 12px;
  color: #666;
  transition: transform 0.3s ease;
}

.collapse-arrow.rotated {
  transform: rotate(-90deg);
}

.collapsible-section .form-group {
  margin-bottom: 12px;
}

.collapsible-section .form-group:last-child {
  margin-bottom: 0;
}

.collapsible-section .candidate-list {
  margin-top: 8px;
}

.collapsible-section textarea,
.collapsible-section input {
  width: 100%;
  box-sizing: border-box;
}

.completion-section {
  margin-top: 12px;
  padding: 12px;
  background-color: #f8f9fa;
  border-radius: 6px;
  border-left: 3px solid #3498db;
}

.completion-label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 500;
  color: #333;
  cursor: pointer;
}

.task-item:has(.completion-checkbox:checked) .completion-label {
  color: #27ae60;
  font-weight: 600;
}

.completion-checkbox {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.completion-history {
  margin-top: 8px;
  padding-top: 8px;
  border-top: 1px dashed #ddd;
}

.history-dates {
  display: flex;
  flex-wrap: nowrap;
  gap: 6px;
  margin-top: 6px;
}

.history-date {
  padding: 4px 8px;
  flex-shrink: 0;
  background-color: #e8f5e8;
  border-radius: 12px;
  font-size: 12px;
  color: #27ae60;
}

.add-task-btn {
  padding: 8px 16px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  font-size: 14px;
  transition: background-color 0.3s;
}

.add-task-btn:hover {
  background-color: #2980b9;
}

.task-actions {
  display: flex;
  gap: 8px;
  margin-left: auto;
}

.edit-task-btn,
.delete-task-btn {
  padding: 6px;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.edit-task-btn {
  background-color: #f39c12;
  color: white;
}

.edit-task-btn:hover {
  background-color: #e67e22;
}

.delete-task-btn {
  background-color: #e74c3c;
  color: white;
}

.delete-task-btn:hover {
  background-color: #c0392b;
}

.task-modal {
  max-width: 500px;
  width: 90%;
}

.task-form {
  margin-top: 20px;
}

.task-form .form-group {
  margin-bottom: 20px;
}

.task-form label {
  display: block;
  margin-bottom: 6px;
  font-weight: 500;
}

.task-form input,
.task-form textarea {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

.task-form input.error,
.task-form textarea.error {
  border-color: #e74c3c;
}

.error-message {
  color: #e74c3c;
  font-size: 12px;
  margin-top: 4px;
}

.task-modal .modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 24px;
  padding-top: 16px;
  border-top: 1px solid #eee;
}

.task-header {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

.question-type-summary-group {
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
  margin-bottom: 16px;
}

.questiontype-summary-header {
  background-color: #e8f5e8;
  cursor: pointer;
  user-select: none;
  transition: background-color 0.3s ease;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
}

.questiontype-summary-header:hover {
  background-color: #d0ebd0;
}

.questiontype-summary-header h4 {
  margin: 0;
  color: #2c3e50;
  font-size: 16px;
}

.question-type-summary-group .group-content {
  padding: 16px;
  background-color: white;
}

.question-type-summary-group .summary-item {
  margin: 0;
  border: none;
  padding: 0;
}

.print-paper-view {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.print-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 16px;
  border-bottom: 1px solid #eee;
}

.print-actions {
  display: flex;
  gap: 10px;
}

.print-btn,
.generate-btn {
  padding: 8px 16px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

.print-btn:hover,
.generate-btn:hover {
  background-color: #2980b9;
}

.print-btn1 {
  padding: 8px;
  background-color: white;
  color: black;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

.print-btn1:hover {
  background-color: #e0e0e0;
}

.generate-btn {
  background-color: #27ae60;
}

.generate-btn:hover {
  background-color: #219653;
}

.similar-count {
  margin-bottom: 16px;
  padding: 8px 12px;
  background-color: #f8f9fa;
  border-radius: 4px;
  font-size: 14px;
  color: #666;
}

.similar-items {
  max-height: 70vh;
  overflow-y: auto;
}

.similar-item {
  display: flex;
  align-items: flex-start;
  padding: 16px;
  margin-bottom: 12px;
  border: 1px solid #e0e0e0;
  border-radius: 6px;
  background-color: #fafafa;
  transition: all 0.3s;
}

.similar-item:hover {
  background-color: #f0f0f0;
  border-color: #3498db;
}

.similar-checkbox {
  display: flex;
  align-items: center;
  margin-right: 16px;
  cursor: pointer;
}

.checkbox-input {
  display: none;
}

.checkmark {
  width: 20px;
  height: 20px;
  border: 2px solid #ddd;
  border-radius: 3px;
  margin-right: 8px;
  position: relative;
  background-color: white;
}

.checkbox-input:checked + .checkmark {
  background-color: #3498db;
  border-color: #3498db;
}

.checkbox-input:checked + .checkmark::after {
  content: "✓";
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: white;
  font-size: 14px;
  font-weight: bold;
}

.item-number {
  font-weight: bold;
  color: #333;
}

.similar-content {
  flex: 1;
}

.similar-meta {
  margin-bottom: 8px;
}

.similar-meta span {
  padding: 2px 8px;
  margin-right: 8px;
  border-radius: 12px;
  font-size: 12px;
  color: white;
}

.subject-tag {
  background-color: #3498db;
}

.subclass-tag {
  background-color: #9b59b6;
}

.question-type-tag {
  background-color: #e74c3c;
}

.similar-text {
  margin-bottom: 8px;
  line-height: 1.5;
}

.similar-images {
  margin: 8px 0;
}

.similar-img {
  max-width: 150px;
  max-height: 100px;
  margin-right: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  cursor: pointer;
}

.original-reference {
  margin-top: 8px;
  padding: 8px;
  background-color: #fff5f5;
  border-radius: 4px;
  border-left: 3px solid #e74c3c;
  font-size: 14px;
  color: #666;
}

.paper-preview-modal {
  width: 90%;
  max-width: 1200px;
  max-height: 90vh;
  overflow: auto;
}

.preview-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 16px;
  border-bottom: 1px solid #eee;
}

.preview-actions {
  display: flex;
  gap: 10px;
}

.paper-content {
  background-color: white;
  padding: 20px;
}

.paper-header {
  text-align: center;
  margin-bottom: 30px;
}

.paper-header h2 {
  margin: 0 0 10px 0;
  color: #2c3e50;
}

.paper-meta {
  color: #666;
  font-size: 14px;
}

.questions-container {
  column-count: 1;
}

.question-item {
  break-inside: avoid;
  page-break-inside: avoid;
  width: 100%;
  margin-bottom: 30px;
  padding: 15px;
  background-color: #f8f9fa;
  border-radius: 6px;
}

.question-number {
  font-weight: bold;
  display: inline;
  margin-right: 5px;
}

.question-content {
  display: inline;
}

.question-text {
  display: inline;
}

.question-images {
  margin: 10px 0;
}

.question-img {
  max-width: 100%;
  height: auto;
  display: block;
  margin: 5px 0;
}

.answer-space {
  margin-top: 15px;
  padding-top: 10px;
  border-top: 1px dashed #ddd;
}

.answer-lines {
  border-bottom: 1px solid #000;
  margin-top: 10px;
  min-height: 50px;
}

.list-view-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 10px 0px 10px 16px;
  flex-wrap: wrap;
  gap: 10px;
}

.view-mode-controls {
  display: flex;
  align-items: center;
}

.view-mode-buttons {
  display: flex;
  gap: 5px;
  border-radius: 6px;
  padding: 4px;
}

.view-mode-btn {
  padding: 8px;
  border: none;
  background: transparent;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s;
}

.view-mode-btn.active {
  background: white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.view-mode-btn:hover {
  background: #e0e0e0;
}

.tree-nav-view {
  overflow: hidden;
}

.tree-nav-container {
  display: flex;
  height: 100%;
  gap: 0;
}

.tree-nav-sidebar {
  width: 300px;
  height: 100%;
  background: #f8f9fa;
  border-right: 1px solid #e0e0e0;
  overflow-y: auto;
}

.tree-nav-header {
  padding: 15px;
  border-bottom: 1px solid #e0e0e0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: white;
}

.tree-nav-header h4 {
  margin: 0;
  color: #333;
}

.tree-expand-btn,
.tree-collapse-btn {
  padding: 4px 8px;
  font-size: 12px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 3px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.tree-expand-btn:hover,
.tree-collapse-btn:hover {
  background: #f0f0f0;
}

.tree-expand-btn:disabled,
.tree-collapse-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.tree-nav-buttons {
  display: flex;
  gap: 8px;
}

.tree-nav-content {
  padding: 10px 0;
}

.tree-node {
  margin: 2px 0;
}

.tree-item {
  display: flex;
  align-items: center;
  padding: 8px 15px;
  cursor: pointer;
  transition: all 0.2s;
  border-left: 3px solid transparent;
  font-weight: 600;
  color: #2c3e50;
}

.tree-item:hover {
  background: rgba(0, 0, 0, 0.03);
}

.tree-item.active {
  background: #e3f2fd;
  border-left-color: #2196f3;
  font-weight: 500;
}

.tree-item.expanded {
  background: #f5f5f5;
}

.tree-expand-icon {
  width: 16px;
  text-align: center;
  font-size: 10px;
  color: #666;
  margin-right: 5px;
}

.tree-icon {
  margin-right: 8px;
  font-size: 14px;
}

.tree-label {
  flex: 1;
  font-size: 14px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.tree-count {
  font-size: 12px;
  color: #666;
  background: #e0e0e0;
  padding: 2px 6px;
  border-radius: 10px;
  min-width: 30px;
  text-align: center;
}

.tree-children {
  margin-left: 20px;
  border-left: 1px dashed #e0e0e0;
}

.tree-item.subject {
  font-weight: 600;
  color: #2c3e50;
}

.tree-item.subclass {
  padding-left: 25px;
  color: #34495e;
}

.tree-item.questiontype {
  padding-left: 40px;
  color: #7f8c8d;
  font-size: 13px;
}

.tree-content-main {
  flex: 1;
  height: 100%;
  overflow-y: auto;
  padding: 0 20px;
}

.tree-content-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 0;
  border-bottom: 1px solid #e0e0e0;
  margin-bottom: 15px;
}

.tree-content-header h4 {
  margin: 0;
  color: #333;
}

.tree-content-info {
  color: #666;
  font-size: 14px;
}

.test-view {
  display: flex;
  flex-direction: column;
  max-width: 1000px;
  margin: 0 auto;
}

.test-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.test-progress {
  font-size: 16px;
  color: #666;
}

.test-controls {
  display: flex;
  align-items: center;
  gap: 15px;
}

.filter-test-btn {
  padding: 6px 12px;
  background-color: #95a5a6;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 14px;
  transition: background-color 0.3s;
}

.filter-test-btn:hover {
  background-color: #7f8c8d;
}

.test-filter-panel {
  margin: 15px 0;
  padding: 15px;
  background-color: #f8f9fa;
  border-radius: 6px;
  border: 1px solid #e0e0e0;
}

.test-filter-panel .filter-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.test-filter-panel .filter-row {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
}

.test-filter-panel .filter-item {
  flex: 1;
  min-width: 150px;
}

.test-filter-panel .filter-item label {
  display: block;
  margin-bottom: 5px;
  font-weight: 500;
  color: #333;
}

.test-filter-panel .filter-item input {
  width: 100%;
  padding: 6px 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
}

.test-filter-panel .filter-checkbox {
  display: flex;
  align-items: center;
  gap: 8px;
}

.test-filter-panel .filter-checkbox label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  font-size: 14px;
}

.test-filter-panel .filter-actions {
  display: flex;
  gap: 10px;
}

.filter-info {
  padding: 8px;
  background-color: #e8f5e8;
  border-radius: 4px;
  font-size: 14px;
  color: #27ae60;
}

.test-content {
  background: #d4edda;
  padding: 10px;
  margin: 0 0 8px 0;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.current-question {
  overflow-y: auto;
}

.question-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
}

.original-question {
  padding: 0px;
  background: #d4edda;
  border-radius: 6px;
  border: 1px solid #d4edda;
}

.question-text {
  margin-top: 10px;
  line-height: 1.6;
}

.question-images {
  margin-top: 10px;
}

.question-img {
  max-width: 200px;
  max-height: 150px;
  margin-right: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  cursor: pointer;
}

.check-answer-btn {
  padding: 6px;
  background: #3498db;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.check-answer-btn:hover {
  background: #2980b9;
}

.answer-section {
  margin: 8px 0;
  padding: 8px;
  background: #f8fff8;
  border: 1px solid #d4edda;
  border-radius: 6px;
}

.answer-buttons {
  display: flex;
  gap: 15px;
  justify-content: center;
  margin: 20px 0;
}

.correct-btn,
.wrong-btn {
  padding: 10px 20px;
  min-width: 100px;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.correct-btn {
  background: #27ae60;
  color: white;
}

.correct-btn:hover {
  background: #219653;
}

.wrong-btn {
  background: #e74c3c;
  color: white;
}

.wrong-btn:hover {
  background: #c0392b;
}

.result-feedback {
  text-align: center;
  margin: 8px 0 0 0;
  font-size: 18px;
  font-weight: bold;
}

.correct-feedback {
  color: #27ae60;
}

.wrong-feedback {
  color: #e74c3c;
}

.question-details {
  margin: 8px 0;
  border: 1px solid #eee;
  border-radius: 6px;
  overflow: hidden;
}

.details-header {
  padding: 12px 15px;
  background: #f8f9fa;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: bold;
}

.test-navigation {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.next-btn {
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  margin: 16px 0;
  transition: background-color 0.3s;
}

.next-btn {
  background: #3498db;
  color: white;
}

.next-btn:disabled {
  background: #bdc3c7;
  cursor: not-allowed;
}

.next-btn:hover:not(:disabled) {
  background: #2980b9;
}

.pinyin-converter {
  position: fixed;
  top: 0;
  right: 0;
  margin: 20px auto;
  padding: 20px;
  width: 50%;
  font-family: "Microsoft Yahei", sans-serif;
  border-radius: 8px;
  background-color: #dbd4d4;
  z-index: 2688;
}

.converter-header h2 {
  text-align: center;
  color: #333;
  margin-bottom: 20px;
}

.input-section .input-textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  resize: vertical;
  font-size: 14px;
  box-sizing: border-box;
}

.options-section {
  margin: 15px 0;
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}

.option-item {
  display: flex;
  align-items: center;
  cursor: pointer;
  color: #555;
}

.option-item input {
  margin-right: 5px;
}

.btn-section {
  margin: 20px 0;
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.convert-btn,
.copy-btn,
.clear-btn {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.2s;
}

.convert-btn {
  background: #409eff;
  color: white;
}

.convert-btn:hover {
  background: #337ecc;
}

.copy-btn {
  background: #67c23a;
  color: white;
}

.copy-btn:disabled {
  background: #a0d98b;
  cursor: not-allowed;
}

.copy-btn:hover:not(:disabled) {
  background: #529b2e;
}

.clear-btn {
  background: #f56c6c;
  color: white;
}

.clear-btn:hover {
  background: #e45656;
}

.result-section {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px dashed #ddd;
}

.result-section h3 {
  color: #333;
  margin-bottom: 10px;
  font-size: 16px;
}

.result-text {
  padding: 10px;
  background: white;
  border: 1px solid #ddd;
  border-radius: 4px;
  min-height: 60px;
  word-wrap: break-word;
  font-size: 14px;
  color: #333;
}

.copy-toast {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: rgba(0, 0, 0, 0.7);
  color: white;
  padding: 10px 20px;
  border-radius: 4px;
  z-index: 9999;
  animation: fade 2s ease;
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

.card-list-view {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.card-list-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  border-bottom: 1px solid #eee;
}

.back-btn {
  padding: 8px 16px;
  background-color: #95a5a6;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.back-btn:hover {
  background-color: #7f8c8d;
}

.table-container {
  width: 100%;
}

.card-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
  table-layout: fixed;
}

.card-table th {
  background-color: #f8f9fa;
  padding: 12px 8px;
  border: 1px solid #dee2e6;
  font-weight: 600;
  text-align: center;
}

.card-table td {
  padding: 12px 8px;
  border: 1px solid #dee2e6;
  word-wrap: break-word;
}

.card-table ::v-deep img {
  max-width: 100% !important;
  height: auto !important;
  object-fit: contain !important;
}

.answer-content ::v-deep img {
  max-width: 100% !important;
  margin: 5px 0;
}

.text-center {
  text-align: center;
}

.answer-content {
  width: 30%;
  overflow-y: auto;
}

.idea-content {
  max-width: 200px;
  word-wrap: break-word;
}

.card-table tbody tr:hover {
  background-color: #f8f9fa;
  cursor: pointer;
}

.card-table tbody tr.expanded {
  background-color: #f0f8ff;
  border-left: 3px solid #3498db;
}

.placeholder {
  color: #999;
  font-style: italic;
  font-size: 12px;
  text-align: center;
  padding: 10px;
}

.expand-btn {
  padding: 4px 8px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 3px;
  cursor: pointer;
  font-size: 12px;
  transition: background-color 0.3s;
}

.expand-btn:hover {
  background-color: #2980b9;
}

.grouped-cards {
  margin-top: 20px;
}

.question-group {
  margin-bottom: 20px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
}

.group-title {
  display: flex;
  align-items: center;
  gap: 10px;
}

.group-name {
  font-weight: bold;
  color: #333;
}

.group-content {
  background-color: white;
}

.history-test {
  vertical-align: middle;
}

.test-result-icon {
  display: inline-block;
  width: 20px;
  height: 20px;
  line-height: 18px;
  text-align: center;
  border-radius: 50%;
  margin: 0 2px;
  font-size: 12px;
  font-weight: bold;
}

.test-result-icon.correct {
  background-color: #27ae60;
  color: white;
  border: 1px solid #219653;
}

.test-result-icon.wrong {
  background-color: #e74c3c;
  color: white;
  border: 1px solid #c0392b;
}

.no-test {
  color: #999;
  font-size: 12px;
}

.reading-btn {
  padding: 6px 12px;
  background-color: #9b59b6;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 14px;
  transition: background-color 0.3s;
}

.reading-btn:hover:not(:disabled) {
  background-color: #8e44ad;
}

.reading-btn:disabled {
  background-color: #bdc3c7;
  cursor: not-allowed;
}

.reading-control-btn {
  padding: 4px 8px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 3px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 3px;
  font-size: 12px;
  transition: background-color 0.3s;
}

.reading-control-btn:hover {
  background-color: #2980b9;
}

.print-cards-btn {
  padding: 6px 12px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 14px;
  transition: background-color 0.3s;
}

.print-cards-btn:hover:not(:disabled) {
  background-color: #2980b9;
}

.print-cards-btn:disabled {
  background-color: #bdc3c7;
  cursor: not-allowed;
}

.reading-status {
  margin: 15px 0;
  padding: 15px;
  background-color: #f8f9fa;
  border-radius: 6px;
  border-left: 4px solid #9b59b6;
}

.reading-status.waiting-for-click {
  border-left-color: #f39c12;
  background-color: #fffaf0;
}

.reading-progress {
  margin-bottom: 10px;
  font-size: 14px;
  color: #333;
}

.current-reading-text {
  font-size: 14px;
}

.reading-text-content {
  margin-top: 8px;
  padding: 10px;
  background-color: white;
  border-radius: 4px;
  border: 1px solid #e0e0e0;
  overflow-y: auto;
  line-height: 1.4;
}

.waiting-click-hint {
  margin-top: 8px;
  padding: 8px;
  background-color: #fff3cd;
  border: 1px solid #ffeaa7;
  border-radius: 4px;
  color: #856404;
  font-size: 14px;
  text-align: center;
}

.auto-pause-checkbox {
  display: flex;
  align-items: center;
  gap: 6px;
  margin-left: 10px;
  font-size: 14px;
  color: #333;
  cursor: pointer;
}

.auto-pause-checkbox input[type="checkbox"] {
  width: 16px;
  height: 16px;
  cursor: pointer;
}

.auto-pause-checkbox:has(input:disabled) {
  opacity: 0.5;
  cursor: not-allowed;
}

.reading-highlight {
  background-color: #fffacd !important;
  border-left: 4px solid #ffeb3b !important;
  animation: pulse 2s infinite;
}

.reading-status-container {
  width: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 1rem;
  box-sizing: border-box;
  background-color: #f8f9fa;
}

.reading-main-content {
  width: 100%;
  height: 60vh;
  background: white;
  padding: 0.5rem;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  margin-bottom: 2rem;
  text-align: center;
}

.reading-content-wrapper {
  margin-top: 1rem;
}

.content-label {
  font-size: 1.3rem;
  color: #2c3e50;
  display: block;
  margin-bottom: 1rem;
}

.reading-text-content {
  font-size: 1.6rem;
  line-height: 1.8;
  color: #2d3748;
  padding: 0.5rem;
  background-color: #fef7fb;
  border-radius: 8px;
  height: 50vh;
  margin-bottom: 1rem;
  white-space: pre-line;
}

.waiting-click-hint {
  font-size: 1.1rem;
  color: #e67e22;
  margin-top: 1rem;
  animation: pulse 1.5s infinite;
}

.reading-controls-container {
  width: 90%;
  max-width: 800px;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 1rem;
}

.reading-controls {
  display: flex;
  gap: 0.8rem;
}

.primary-btn {
  padding: 0.8rem 2rem;
  font-size: 1.1rem;
  background-color: #4299e1;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: background-color 0.3s ease;
}

.primary-btn:hover {
  background-color: #3182ce;
}

.control-btn {
  padding: 0.6rem 1.2rem;
  font-size: 1rem;
  background-color: #f5f5f5;
  color: #333;
  border: 1px solid #ddd;
  border-radius: 6px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 0.4rem;
  transition: all 0.3s ease;
}

.control-btn:hover {
  background-color: #e9e9e9;
  border-color: #ccc;
}

.waiting-for-click .reading-text-content {
  border: 2px dashed #e67e22;
}

@media (max-width: 768px) {
  .tree-nav-container {
    flex-direction: column;
  }

  .tree-nav-sidebar {
    width: 100%;
    height: 200px;
    border-right: none;
    border-bottom: 1px solid #e0e0e0;
  }

  .tree-content-main {
    height: calc(100% - 200px);
  }

  .test-controls {
    flex-direction: column;
    align-items: flex-start;
    gap: 10px;
  }

  .test-filter-panel .filter-row {
    flex-direction: column;
  }

  .test-filter-panel .filter-item {
    min-width: 100%;
  }
  .test-result-icon {
    width: 18px;
    height: 18px;
    line-height: 16px;
    font-size: 10px;
    margin: 0 1px;
  }

  .reading-controls {
    flex-direction: column;
    gap: 3px;
  }

  .reading-status {
    padding: 10px;
  }

  .reading-text-content {
    font-size: 13px;
  }

  .reading-text-content {
    font-size: 1.4rem;
  }

  .reading-main-content {
    padding: 1.5rem;
  }

  .primary-btn {
    padding: 0.7rem 1.5rem;
    font-size: 1rem;
  }

  .pinyin-converter {
    padding: 10px;
    margin: 10px;
  }

  .btn-section {
    flex-direction: column;
  }

  .convert-btn,
  .copy-btn,
  .clear-btn {
    width: 100%;
  }

  .card-list-view {
    padding: 10px;
    margin: 10px;
  }

  .card-table {
    font-size: 12px;
  }

  .card-table th,
  .card-table td {
    padding: 8px 4px;
  }

  .answer-content {
    max-width: 200px;
  }

  .idea-content {
    max-width: 120px;
  }

  .questiontype-summary-header {
    padding: 10px 12px;
  }

  .questiontype-summary-header h4 {
    font-size: 14px;
  }

  .question-type-summary-group .group-content {
    padding: 12px;
  }

  .print-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 10px;
  }

  .questions-container {
    column-count: 1;
  }

  .similar-item {
    flex-direction: column;
  }

  .similar-checkbox {
    margin-bottom: 10px;
  }
}
.form-group input[placeholder*="多个用户"] {
  border-color: #3498db;
  background-color: #f8f9fa;
}

/* 多值显示样式 */
.multi-value-hint {
  font-size: 12px;
  color: #666;
  margin-top: 4px;
}
.original-question {
  transition: background-color 0.3s;
  padding: 0px;
  border-radius: 4px;
}

.original-question:hover {
  background-color: #d4edda;
  border: 1px dashed #ddd;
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

.print-option-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.print-option-item {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  font-size: 16px;
}

.print-option-item input {
  width: 18px;
  height: 18px;
  cursor: pointer;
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
.collapse-icon {
  transition: transform 0.3s ease;
  font-size: 12px;
  color: #666;
  display: inline-block;
}

.collapse-icon.rotated {
  transform: rotate(-90deg);
}

.summary-header {
  padding: 12px;
  background-color: #f5f5f5;
  border-radius: 4px;
  margin-bottom: 0px;
}

.summary-header:hover {
  background-color: #e8e8e8;
}

.subject-title {
  font-weight: bold;
  color: #333;
}

.cheat-sheet-view {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.cheat-sheet-list {
  margin-top: 20px;
}

.cheat-sheet-group {
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
  margin-bottom: 16px;
}

.cheat-sheet-header {
  background-color: #e3f2fd;
  cursor: pointer;
  user-select: none;
  transition: background-color 0.3s ease;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
}

.cheat-sheet-header:hover {
  background-color: #d0ebff;
}

.paper-list-view {
  background-color: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.paper-list-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.paper-list-groups {
  margin-top: 10px;
}

.paper-group {
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
  margin-bottom: 16px;
}

.paper-group-header {
  background-color: #e3f2fd;
  cursor: pointer;
  user-select: none;
  transition: background-color 0.3s ease;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
}

.paper-group-header:hover {
  background-color: #d0ebff;
}

.paper-group-title {
  font-weight: 600;
}

.paper-group-body {
  background-color: white;
}

.paper-row {
  padding: 12px 16px;
  border-bottom: 1px solid #f0f0f0;
}

.paper-row:last-child {
  border-bottom: none;
}

.paper-date {
  display: block;
  color: #666;
  font-size: 14px;
  margin-bottom: 8px;
}

.paper-thumbs {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.paper-thumb {
  width: 90px !important;
  height: 120px !important;
  object-fit: cover;
  border: 1px solid #ddd;
  border-radius: 4px;
  cursor: zoom-in;
}

/* 试卷列表项：试卷标签行 + 右上角编辑/删除 */
.paper-row {
  position: relative;
}

.paper-tags-line {
  margin-top: 8px;
  color: #555;
  font-size: 13px;
}

.paper-row-actions {
  position: absolute;
  top: 10px;
  right: 12px;
  display: flex;
  gap: 6px;
}

.paper-row-actions button {
  cursor: pointer;
  padding: 2px 8px;
  border-radius: 4px;
  border: 1px solid #ddd;
  background: #fff;
  font-size: 12px;
}

.paper-row-actions .paper-row-edit-btn {
  color: #1976d2;
  border-color: #90caf9;
}

.paper-row-actions .paper-row-delete-btn {
  color: #d32f2f;
  border-color: #ef9a9a;
}

.paper-list-empty {
  text-align: center;
  color: #888;
  padding: 30px 0;
}

.cheat-sheet-item {
  padding: 16px;
  border-bottom: 1px solid #f0f0f0;
  background-color: white;
}

.cheat-sheet-item:last-child {
  border-bottom: none;
}

.cheat-sheet-content {
  margin-bottom: 12px;
}

.cheat-sheet-text {
  margin-top: 8px;
  padding: 12px;
  background-color: #f8f9fa;
  border-radius: 6px;
  border-left: 3px solid #4caf50;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .cheat-sheet-view {
    padding: 10px;
    margin: 10px;
  }

  .cheat-sheet-header {
    padding: 10px 12px;
  }

  .cheat-sheet-item {
    padding: 12px;
  }
}
.print-cheatsheet-item {
  display: flex;
  align-items: flex-start;
  padding: 12px;
  margin-bottom: 10px;
  border: 1px solid #e0e0e0;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s;
}

.print-cheatsheet-item:hover {
  background-color: #f5f5f5;
  border-color: #3498db;
}

.print-cheatsheet-item.selected {
  background-color: #e3f2fd;
  border-color: #2196f3;
}

.cheatsheet-checkbox {
  display: flex;
  align-items: center;
  margin-right: 12px;
}

.cheatsheet-checkbox input {
  display: none;
}

.cheatsheet-checkbox .checkmark {
  width: 18px;
  height: 18px;
  border: 2px solid #ddd;
  border-radius: 3px;
  position: relative;
  background-color: white;
}

.cheatsheet-checkbox input:checked + .checkmark {
  background-color: #3498db;
  border-color: #3498db;
}

.cheatsheet-checkbox input:checked + .checkmark::after {
  content: "✓";
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: white;
  font-size: 12px;
  font-weight: bold;
}

.cheatsheet-preview {
  flex: 1;
}

.cheatsheet-group-info {
  font-weight: bold;
  color: #333;
  margin-bottom: 5px;
}

.cheatsheet-text-preview {
  max-height: 60px;
  overflow: hidden;
  font-size: 14px;
  color: #666;
  line-height: 1.4;
}

.cheatsheet-text-preview :deep(img) {
  max-width: 50px;
  max-height: 40px;
  margin: 2px;
}

/* 打印按钮样式 */
.print-btn {
  padding: 8px 16px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

.print-btn:hover {
  background-color: #2980b9;
}

.generate-btn {
  padding: 8px 16px;
  background-color: #27ae60;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

.generate-btn:hover:not(:disabled) {
  background-color: #219653;
}

.generate-btn:disabled {
  background-color: #95a5a6;
  cursor: not-allowed;
}

.cheatsheet-checkbox {
  display: flex;
  align-items: center;
  margin-right: 12px;
  cursor: pointer;
  z-index: 1; /* 确保复选框在最上层 */
  position: relative;
}

.cheatsheet-checkbox input[type="checkbox"] {
  position: absolute;
  opacity: 0;
  cursor: pointer;
  z-index: 2;
  width: 100%;
  height: 100%;
  margin: 0;
  left: 0;
  top: 0;
}

.checkmark {
  width: 18px;
  height: 18px;
  border: 2px solid #ddd;
  border-radius: 3px;
  position: relative;
  background-color: white;
  transition: all 0.3s;
}

.cheatsheet-checkbox input[type="checkbox"]:checked + .checkmark {
  background-color: #3498db;
  border-color: #3498db;
}

.cheatsheet-checkbox input[type="checkbox"]:checked + .checkmark::after {
  content: "✓";
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: white;
  font-size: 12px;
  font-weight: bold;
}

.print-cheatsheet-item {
  position: relative;
  cursor: pointer;
}

/* 确保预览区域不会阻止点击 */
.cheatsheet-preview {
  pointer-events: none; /* 让点击事件穿透到父元素 */
}

/* 但需要让预览区域内的文字可以选择 */
.cheatsheet-text-preview {
  pointer-events: auto;
  user-select: text;
}

@media (min-width: 768px) {
  .cheat-sheet-item,
  .card-table tbody tr,
  .summary-item,
  .error-item,
  .task-item {
    /* 启用内容可见性优化，浏览器自动跳过屏幕外内容的渲染 */
    content-visibility: auto;
    contain-intrinsic-size: 0 400px;
  }
}

@media print {
  .question-item {
    /* 关键：允许题目内容跨页断开 */
    page-break-inside: auto; /* 默认值，可省略，但显式写出更清晰 */
    /* 确保布局是流动的，不会因固定高度导致异常 */
    /* min-height: unset; */ /* 如果原有样式有固定高度，可能需要重置 */
  }
  .question-content img {
    /* 如果图片很大，也允许跨页断开，但可能会被分割 */
    max-width: 100% !important;
    page-break-inside: auto;
  }
  /* 可以添加一些边距控制，使分页处更美观 */
  h1,
  h2,
  h3,
  h4 {
    page-break-after: avoid;
  }
  p,
  li {
    page-break-inside: avoid; /* 通常希望段落、列表项保持完整 */
  }
  /* 打印时隐藏题目音频笔记等交互控件 */
  .no-print {
    display: none !important;
  }
}

/* 题卡音频：位于“题卡题目”上方，靠左显示 */
.card-audio-row {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 8px;
  padding: 2px 0 4px;
}

/* 试卷列表：每张试卷缩略图右侧的音频 */
.paper-row-audio {
  display: flex;
  align-items: center;
  align-self: center;
  flex: 0 0 auto;
}

/* 语音连播滚动定位：题号行下移 4.2em，避开顶部标题条遮挡 */
.list-view .error-item,
.list-view .error-item .error-header {
  scroll-margin-top: 4.2em;
}
</style>

<style src="@wangeditor/editor/dist/css/style.css"></style>

<style>
/* 图片悬浮条上方的自定义“编辑”按钮：占位收缩，按钮绝对定位浮到工具条上方 */
.w-e-hover-bar .w-e-bar-item:has(> button[data-menu-key="myImageEdit"]) {
  width: 0;
  height: 0;
  padding: 0;
  overflow: visible;
}

.w-e-hover-bar button[data-menu-key="myImageEdit"] {
  position: absolute;
  bottom: calc(100% + 6px);
  left: 0;
  z-index: 1;
  height: 28px;
  padding: 0 12px;
  border: 1px solid #ccc;
  border-radius: 4px;
  background: #fff;
  color: #222;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.25);
}

.vel-modal {
  background-color: rgba(0, 0, 0, 0.88) !important;
}

.v-html-content p:first-child {
  margin-block-start: 8px;
}

.v-html-content p:last-child {
  margin-block-end: 4px;
}

.v-html-content img,
.html-content img {
  max-width: 100%;
  height: auto;
}
details details {
  margin-left: 16px;
}

body.mistakebook-no-scroll {
  overflow-y: hidden;
}
</style>
