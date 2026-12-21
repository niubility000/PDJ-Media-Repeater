<template>
  <div id="repeater" class="no-select" @touchmove.prevent>
    <!-- 全屏遮罩：批量添加中拦截所有点击，避免重复操作或页面跳转 -->
    <div
      v-if="batchSaving"
      style="
        position: fixed;
        z-index: 5999;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.25);
      "
    ></div>
    <div
      v-if="batchSaving"
      style="
        position: fixed;
        z-index: 6000;
        top: 7.5em;
        left: 50%;
        transform: translateX(-50%);
        background-color: #333;
        color: white;
        padding: 0.4em 1.2em;
        border-radius: 0.4em;
        font-size: 2.5em;
        pointer-events: none;
      "
    >
      正在添加...
    </div>
    <!-- 批量添加后的非阻塞提示 Modal：替换原生 alert，
         保证"正在添加..."在提示出现前已经从屏幕上真正消失 -->
    <div
      v-if="batchAlertMsg"
      style="
        position: fixed;
        z-index: 6100;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.35);
        display: flex;
        align-items: center;
        justify-content: center;
      "
      @click.self="batchAlertMsg = ''"
    >
      <div
        style="
          background: white;
          color: black;
          padding: 1.5em 2em;
          border-radius: 0.5em;
          box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
          min-width: 240px;
          max-width: 80vw;
          text-align: center;
          z-index: 6101;
        "
      >
        <p style="margin: 0 0 1em 0; font-size: 1.1em">{{ batchAlertMsg }}</p>
        <button class="action" name="buttons" @click.stop="batchAlertMsg = ''">
          确定
        </button>
      </div>
    </div>
    <div v-if="alertVisible" class="custom-alert" @click.self="closeAlert">
      <div
        class="custom-alert-content"
        :style="{ width: isMobile ? '90%' : '50%' }"
      >
        <div class="allow-select" style="overflow-y: auto; flex: 1">
          <p
            style="
              word-wrap: break-word;
              word-break: break-all;
              text-align: justify;
              margin-bottom: 10px;
            "
          >
            {{ alertMessage }}
          </p>
        </div>
        <div>
          <button @click="closeAlert">{{ $t("buttons.ok") }}</button>
        </div>
      </div>
    </div>
    <div
      v-if="
        isStudying &&
        toMedia &&
        selectedMedia == 2 &&
        hasMedia &&
        !isMobile &&
        autoLoop &&
        showMsg
      "
      style="
        position: absolute;
        z-index: 5000;
        width: 100%;
        top: 1em;
        color: black;
        font-size: 1.18em;
        text-align: center;
      "
    >
      双击视频可全屏播放
    </div>
    <div
      v-if="mobileFull"
      style="
        position: absolute;
        z-index: 5000;
        width: 100%;
        bottom: 1em;
        left: 1em;
        color: black;
        font-size: 1.18em;
      "
    >
      <button
        v-if="toMedia && selectedMedia == 2 && isMobile"
        class="action"
        style="background-color: transparent"
        @click="isFullScreen = !isFullScreen"
      >
        <i style="color: blue" class="material-icons">fullscreen</i>
      </button>
    </div>
    <div
      v-if="!mobileFull"
      style="
        background: white;
        align-items: center;
        display: flex;
        height: 4em;
        justify-content: space-between;
      "
    >
      <span>
        <button class="action" @click="close" :title="$t('buttons.close')">
          <i
            :style="{
              color: isSetting ? 'red' : 'blue',
            }"
            class="material-icons"
            >close</i
          >
        </button>

        <span
          v-if="
            !initReciter &&
            studyWordList.length > 0 &&
            !addWord &&
            !insertWord &&
            !isUser2
          "
          class="head-word-info"
        >
          &nbsp;
          {{ studyWordList[wordIndex - 1].user1.split(",")[0]
          }}<span style="font-size: 0.7em">级</span>
          &nbsp;&nbsp;[<span style="font-size: 0.7em">{{
            studyWordList[wordIndex - 1].number
          }}</span>&nbsp;&nbsp;{{
            studyWordList[wordIndex - 1].level.split(" ")[0]
          }}&nbsp;&nbsp;{{ studyWordList[wordIndex - 1].require }}]
        </span>

        <span
          v-if="
            !initReciter &&
            studyWordList.length > 0 &&
            !addWord &&
            !insertWord &&
            isUser2
          "
          class="head-word-info"
        >
          &nbsp;
          {{ studyWordList[wordIndex - 1].user2.split(",")[0]
          }}<span style="font-size: 0.7em">级</span>
          &nbsp;&nbsp;[<span style="font-size: 0.7em">{{
            studyWordList[wordIndex - 1].number
          }}</span>&nbsp;&nbsp;{{
            studyWordList[wordIndex - 1].level.split(" ")[0]
          }}&nbsp;&nbsp;{{ studyWordList[wordIndex - 1].require }}]
        </span>
        <span
          style="
            display: inline-block;
            max-width: 58vw;
            overflow-x: auto;
            white-space: nowrap;
            vertical-align: middle;
          "
        >
          <span v-if="initReciter && wordList.length > 0 && !disableAwareness">
            &nbsp;今日需学习：{{ dailyNewWordCount - awarenessTodayCount }}/{{
              dailyNewWordCount
            }}&nbsp;({{ remainNewWordCount }}) &nbsp;&nbsp;
          </span>
          <span v-if="initReciter && wordList.length > 0">
            需复习：{{ initTList.length }}
          </span>
        </span>
      </span>

      <button
        v-if="toMedia && selectedMedia == 2 && isMobile"
        class="action"
        @click="isFullScreen = !isFullScreen"
      >
        <i style="color: blue" class="material-icons">fullscreen</i>
      </button>
      <span>
        <span
          @click="switchShowList()"
          :style="{
            pointerEvents: isSetting ? 'none' : 'auto',
          }"
          style="cursor: pointer"
        >
          <span
            v-if="!initReciter && !addWord"
            style="
              display: inline-block;
              text-align: right;
              border: none;
              padding: 0;
              margin: 0;
            "
            :style="{
              color: isSetting ? 'grey' : 'blue',
            }"
            >{{ nb }}/</span
          >

          <span
            v-if="!initReciter && !addWord"
            style="
              display: inline-block;
              text-align: right;
              border: none;
              padding: 0;
              margin: 0 0.5em 0 0;
            "
            :style="{
              color: isSetting ? 'grey' : 'blue',
            }"
            >{{ ttl }}</span
          >
          <span
            v-if="isTesting"
            style="
              display: inline-block;
              text-align: right;
              border: none;
              padding: 0;
              margin: 0 0.5em 0 0;
            "
            :style="{
              color: isSetting ? 'grey' : 'blue',
            }"
            >({{ testedNewCount }}/{{ testLength }})</span
          >
          <span
            v-if="initReciter || addWord"
            style="
              display: inline-block;
              text-align: right;
              border: none;
              padding: 0;
              margin: 0 0.5em 0 0;
            "
            :style="{
              color: isSetting ? 'grey' : 'blue',
            }"
            >共{{ initSList.length }}词</span
          >
        </span>
        <button
          v-if="isStudying"
          class="action"
          @click="toFavList"
          @dblclick.prevent
          :title="学习收藏列表"
        >
          <i
            :style="{
              color: showFav ? 'springgreen' : 'blue',
            }"
            class="material-icons"
            >folder_special</i
          >
        </button>
        <button
          class="action"
          @click="onSetting"
          @dblclick.prevent
          :title="$t('repeater.settings')"
        >
          <i
            :style="{
              color: isSetting ? 'red' : 'blue',
            }"
            class="material-icons"
            >settings</i
          >
        </button>
      </span>
    </div>

    <div v-if="ttsWrong" class="showMsg" style="bottom: 2.5em">
      <p style="color: red">
        {{ $t("repeater.ttsWrong") }}
      </p>
    </div>

    <div v-if="prOutput" id="prWordExcelGenerator" @touchmove.stop.passive>
      <div class="prContainer">
        <header class="prHeader">
          <button class="action" @click="close" :title="$t('buttons.close')">
            <i style="color: blue" class="material-icons">close</i>
          </button>
          <span>PDJ单词默写表</span>
        </header>

        <div class="prContent">
          <div class="prSection">
            <h2 class="prSectionTitle"><i>📚</i> 单词列表</h2>
            <div class="prSelectAll1">
              <p style="margin-bottom: 0; color: #888">
                当前在词表设置中已选词表共<span
                  style="color: blue; font-weight: bold"
                  >{{ prWordList.length }}</span
                >词。
              </p>
            </div>
            <div
              class="prSelectAll"
              style="display: flex; justify-content: space-between"
            >
              <div>
                <input
                  type="checkbox"
                  id="prSelectAll"
                  v-model="prAllSelected"
                  @change="prToggleSelectAll"
                />
                <label for="prSelectAll"
                  >选择全部单词 ({{ prSelectedWords.length }}/{{
                    prWordList.length
                  }})</label
                >
              </div>
              <button
                class="action"
                style="color: blue"
                name="buttons"
                @click.stop="
                  toShuffle(4);
                  prToggleSelectAll();
                "
              >
                逆序
              </button>
              <button
                class="action"
                style="color: blue"
                name="buttons"
                @click.stop="
                  toShuffle(3);
                  prToggleSelectAll();
                "
              >
                乱序
              </button>
            </div>
            <div class="prWordList" @touchmove.stop.passive>
              <div
                class="prWordItem"
                v-for="(word, index) in prWordList"
                :key="index"
              >
                <input
                  type="checkbox"
                  :id="'prWord-' + index"
                  v-model="prSelectedIndexes[index]"
                />
                <label :for="'prWord-' + index" class="prWordText">{{
                  word.word
                }}</label>
                <span class="prPartOfSpeech">{{ word.partOfSpeech }}</span>
              </div>
            </div>
          </div>

          <div class="prSection">
            <h2 class="prSectionTitle"><i>📊</i> 表格设置</h2>

            <div class="prExcelOptions">
              <div class="prOptionGroup">
                <label for="prFileName">文件名:</label>
                <input
                  type="text"
                  id="prFileName"
                  v-model="prFileName"
                  placeholder="PDJ单词默写练习"
                />
              </div>
              <div class="prOptionGroup">
                <label for="prLayout">表格布局:</label>
                <select id="prLayout" v-model="selectedLayout">
                  <option value="layout1">单词默写布局 (A4横向打印)</option>
                  <option value="layout2">单词卡布局 (A4横向打印)</option>
                  <option value="layout3">单词卡布局 (A4纵向打印)</option>
                </select>
              </div>
            </div>
            <p>
              <input type="checkbox" v-model="printWithPron" />
              包含音标
            </p>
            <div class="prPreview">
              <h3 class="prPreviewTitle">
                {{
                  selectedLayout === "layout1"
                    ? "单词默写布局 (A4横向打印)"
                    : selectedLayout === "layout2"
                    ? "单词卡布局 (A4横向打印)"
                    : "单词卡布局 (A4纵向打印)"
                }}
                <button
                  class="action"
                  @click="handleConfirm(3)"
                  :title="$t('buttons.help')"
                >
                  <i style="color: blue" class="material-icons">help</i>
                </button>
              </h3>
              <div class="prPreviewContent" @touchmove.stop.passive>
                <table
                  class="prPreviewTable"
                  v-if="selectedLayout === 'layout1'"
                >
                  <tr v-for="i in 3" :key="i">
                    <td v-for="j in 10" :key="j" class="prPreviewCell">
                      <div v-if="j === 9">单词</div>
                      <div v-else-if="j === 8">释义</div>
                      <div v-else-if="j === 7">对错记录区</div>
                      <div v-else-if="j === 1">序号</div>
                      <div v-else-if="j === 10">对错记录区</div>
                      <div v-else>书写区</div>
                    </td>
                  </tr>
                </table>

                <!-- 布局2预览 -->
                <div
                  v-else-if="selectedLayout === 'layout2'"
                  class="layout2-container"
                >
                  <table class="prPreviewTable layout2-table">
                    <tr v-for="i in 3" :key="i">
                      <td v-for="j in 4" :key="j" class="prPreviewCell">
                        <div v-if="j === 1">序号</div>
                        <div v-else-if="j === 2">释义</div>
                        <div v-else-if="j === 3">单词</div>
                        <div v-else class="prCheckboxCell">
                          <div class="prCheckbox" v-for="k in 1" :key="k"></div>
                        </div>
                      </td>
                    </tr>
                  </table>
                  <table class="prPreviewTable layout2-table">
                    <tr v-for="i in 3" :key="i">
                      <td v-for="j in 4" :key="j" class="prPreviewCell">
                        <div v-if="j === 1">序号</div>
                        <div v-else-if="j === 2">释义</div>
                        <div v-else-if="j === 3">单词</div>
                        <div v-else class="prCheckboxCell">
                          <div class="prCheckbox" v-for="k in 1" :key="k"></div>
                        </div>
                      </td>
                    </tr>
                  </table>
                </div>

                <!-- 布局3预览（纵向，左右两栏） -->
                <div v-else class="layout3-container">
                  <table class="prPreviewTable layout3-table">
                    <tr v-for="i in 4" :key="i">
                      <td v-for="j in 4" :key="j" class="prPreviewCell">
                        <div v-if="j === 1">序号</div>
                        <div v-else-if="j === 2">释义</div>
                        <div v-else-if="j === 3">单词</div>
                        <div v-else class="prCheckboxCell">
                          <div class="prCheckbox" v-for="k in 1" :key="k"></div>
                        </div>
                      </td>
                    </tr>
                  </table>
                  <table class="prPreviewTable layout3-table">
                    <tr v-for="i in 4" :key="i">
                      <td v-for="j in 4" :key="j" class="prPreviewCell">
                        <div v-if="j === 1">序号</div>
                        <div v-else-if="j === 2">释义</div>
                        <div v-else-if="j === 3">单词</div>
                        <div v-else class="prCheckboxCell">
                          <div class="prCheckbox" v-for="k in 1" :key="k"></div>
                        </div>
                      </td>
                    </tr>
                  </table>
                </div>
              </div>
            </div>

            <div class="prStats">
              <span>已选择单词: {{ prSelectedWords.length }} 个</span>
              <span
                >预计页数: 约
                {{
                  Math.ceil(
                    prSelectedWords.length /
                      (selectedLayout === "layout1"
                        ? 18
                        : selectedLayout === "layout2"
                        ? 36
                        : 60)
                  )
                }}
                页</span
              >
            </div>

            <div class="prExportButtons">
              <button
                class="prExportBtn prHtmlBtn"
                @click="prGenerateHTML"
                :disabled="prSelectedWords.length === 0"
              >
                {{
                  prSelectedWords.length === 0 ? "请选择单词" : "生成HTML表格"
                }}
              </button>
              <button
                class="prExportBtn prPrintBtn"
                @click="prPrintDirectly"
                :disabled="prSelectedWords.length === 0"
              >
                {{ prSelectedWords.length === 0 ? "请选择单词" : "直接打印" }}
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div
      v-if="isWordReciter && showNewWordList && studyWordList.length > 0"
      style="
        width: 100%;
        height: calc(100% - 4.2em);
        bottom: 0;
        background-color: black;
        position: fixed;
        z-index: 1010;
      "
      @click="switchShowList()"
    >
      <div
        style="
          background-color: gray;
          color: whitesmoke;
          display: flex;
          flex-direction: column;
          position: fixed;
          left: 50%;
          transform: translate(-50%, 0);
          bottom: 0.2em;
          border-radius: 10px;
          top: 4.2em;
        "
        :style="{
          width: mobileScreen ? '100%' : '65%',
        }"
        @click.stop
      >
        <p
          style="
            padding: 0 1em;
            color: yellow;
            display: flex;
            flex-direction: row;
            align-items: center;
            justify-content: space-between;
          "
        >
          <span>快速刷词</span>
          <span
            style="cursor: pointer"
            :style="{
              color: !isTrans ? 'springgreen' : 'red',
            }"
            @click="switchOToT"
            >汉译英</span
          >
        </p>
        <p
          style="
            margin: 0;
            padding-right: 0.2em;
            background-color: white;
            color: black;
            display: flex;
            align-items: center;
          "
        >
          <button class="action" name="buttons" :title="$t('repeater.search')">
            <i style="color: green; font-size: 1em" class="material-icons"
              >find_replace</i
            >
          </button>
          <input
            style="height: 2em; border-width: 1px; min-width: 3em; flex-grow: 1"
            type="text"
            placeholder="搜索（忽略大小写）"
            v-model="keyWord"
          />
        </p>

        <ul
          v-if="studyWordList.length > 0"
          id="myWordList"
          style="
            position: relative;
            width: 100%;
            height: 100%;
            padding: 0 1em;
            overflow-y: auto;
            list-style-type: none;
          "
          @click.self="tested[wordIndex - 1] = 0"
          @touchmove.stop.passive
        >
          <template v-for="(newWord, index) in studyWordList">
            <li
              v-if="
                (newWord.word || '')
                  .toLowerCase()
                  .includes((keyWord || '').toLowerCase()) ||
                (newWord.partOfSpeech || '')
                  .toLowerCase()
                  .includes((keyWord || '').toLowerCase())
              "
              :key="index"
              :id="index + 1"
              @click.stop="chooseSentence(index)"
              @dblclick="toDetail(index)"
              style="align-items: center"
            >
              <div style="display: flex; align-items: center">
                <span> {{ index + 1 }}. </span>
                <button
                  v-if="!isUser2 && Number(newWord.user1.split(',')[1]) == 1"
                  class="action"
                  name="buttons"
                  @click.stop="
                    studyWordList[index].user1 =
                      studyWordList[index].user1.split(',')[0] +
                      ',0,' +
                      studyWordList[index].user1.split(',')[2]
                  "
                >
                  <i
                    style="color: yellow; font-size: 1em"
                    class="material-icons"
                    >star</i
                  >
                </button>
                <button
                  v-if="isUser2 && Number(newWord.user2.split(',')[1]) == 1"
                  class="action"
                  name="buttons"
                  @click.stop="
                    studyWordList[index].user2 =
                      studyWordList[index].user2.split(',')[0] +
                      ',0,' +
                      studyWordList[index].user2.split(',')[2]
                  "
                >
                  <i
                    style="color: yellow; font-size: 1em"
                    class="material-icons"
                    >star</i
                  >
                </button>
                <button
                  v-if="!isUser2 && Number(newWord.user1.split(',')[1]) == 0"
                  class="action"
                  name="buttons"
                  @click.stop="
                    studyWordList[index].user1 =
                      studyWordList[index].user1.split(',')[0] +
                      ',1,' +
                      studyWordList[index].user1.split(',')[2]
                  "
                >
                  <i
                    style="color: springgreen; font-size: 1em"
                    class="material-icons"
                    >star_outline</i
                  >
                </button>

                <button
                  v-if="isUser2 && Number(newWord.user2.split(',')[1]) == 0"
                  class="action"
                  name="buttons"
                  @click.stop="
                    studyWordList[index].user2 =
                      studyWordList[index].user2.split(',')[0] +
                      ',1,' +
                      studyWordList[index].user2.split(',')[2]
                  "
                >
                  <i
                    style="color: springgreen; font-size: 1em"
                    class="material-icons"
                    >star_outline</i
                  >
                </button>

                <span
                  v-if="!isTrans || (tested[index] && tested[index] !== 0)"
                  style="
                    display: inline-block;
                    width: 40%;
                    margin-right: 0.5em;
                    font-size: 1.2em;
                    color: greenyellow;
                    cursor: pointer;
                  "
                  >{{ newWord.word }}</span
                >
                <span
                  v-if="isTrans && (!tested[index] || tested[index] == 0)"
                  style="
                    display: inline-block;
                    width: 40%;
                    margin-right: 0.5em;
                    font-size: 1.2em;
                    color: greenyellow;
                    cursor: pointer;
                  "
                ></span>
                <span
                  v-if="(tested[index] && tested[index] !== 0) || isTrans"
                  style="
                    display: inline-block;
                    flex-grow: 1;
                    color: wheat;
                    cursor: pointer;
                  "
                  >{{ newWord.partOfSpeech }}</span
                >
              </div>
              <hr
                v-if="(index + 1) % 5 != 0"
                style="border: none; border-top: 1px solid black; height: 0"
              />
              <hr
                v-if="(index + 1) % 5 == 0"
                style="border: none; border-top: 1px solid wheat; height: 0"
              />
            </li>
          </template>
        </ul>
      </div>
    </div>
    <div
      v-if="showReadAll && studyWordList.length > 0"
      class="setting-box-backdrop"
      @click="closeReadSetting()"
    ></div>
    <div
      class="settingBoxContainer"
      v-if="showReadAll && studyWordList.length > 0"
      style="top: 4.2em"
    >
      <div class="settingBox" @touchmove.stop.passive>
        <div style="text-align: right; margin-top: 0; font-size: 1.25em">
          <button
            class="action"
            name="buttons"
            style="color: yellow"
            @click.stop="closeReadSetting"
          >
            关闭
          </button>
        </div>
        <div>
          <hr style="border: none; border-top: 1px solid black; height: 0" />
        </div>
        <p>
          点击
          <i style="font-size: 1em; color: springgreen" class="material-icons"
            >volume_up</i
          >时的朗读设置
        </p>
        <p style="padding-bottom: 0">朗读内容和顺序</p>
        <div class="dynamic-select-container" @touchmove.stop.passive>
          <!-- 下拉框容器 -->

          <div class="select-list">
            <div
              v-for="(item, index) in selectList"
              :key="index"
              class="select-item"
              :class="{ 'fade-out': item.isRemoving }"
            >
              <select v-model="item.value" class="select-field">
                <option value="">请选择...</option>
                <option
                  v-for="option in options"
                  :key="option.value"
                  :value="option.value"
                >
                  {{ option.label }}
                </option>
              </select>
              <button
                type="button"
                class="remove-btn"
                @click.stop="handleRemove(index)"
              >
                ×
              </button>
            </div>
          </div>

          <!-- 添加按钮 -->
          <button class="add-btn" @click.stop="handleAdd">
            <span class="add-icon">+</span> 添加选择框
          </button>
        </div>
        <p>
          朗读间隔时间（秒）：
          <input
            class="input input--repeater"
            type="number"
            min="0"
            max="1000"
            v-model.number.lazy="interval"
          />
        </p>
        <p>
          <input type="checkbox" v-model="isAutoNext" />
          自动切换下一个单词
        </p>
        <div>
          <hr style="border: none; border-top: 1px solid black; height: 0" />
          <p>
            <input type="checkbox" v-model="showCardSen" />
            词卡正面显示例句
          </p>
          <hr style="border: none; border-top: 1px solid black; height: 0" />
          <p>
            <input type="checkbox" v-model="isFromLocal" />
            使用浏览器内置语音识别引擎进行语音校对（否则将调用azure语音识别服务）
          </p>
          <hr style="border: none; border-top: 1px solid black; height: 0" />
          <p>
            <input type="checkbox" v-model="isDicTest" />
            点击时朗读释义，以进行汉译英练习。
          </p>
          <hr style="border: none; border-top: 1px solid black; height: 0" />
          <p>
            <input type="checkbox" v-model="showMedia" />
            开启单词图片、音频和视频浏览
          </p>
          <div
            style="margin-left: 1em"
            :style="{ color: showMedia ? 'white' : 'darkgray' }"
          >
            <p>
              <input
                :disabled="!showMedia"
                type="radio"
                id="pic"
                value="1"
                v-model="selectedMedia"
              />
              单词助记图片
            </p>
            <p>
              <input
                :disabled="!showMedia"
                type="radio"
                id="pic"
                value="3"
                v-model="selectedMedia"
              />
              单词助记音频
            </p>
            <p>
              <input
                :disabled="!showMedia"
                type="radio"
                id="video"
                value="2"
                v-model="selectedMedia"
              />
              单词助记视频
            </p>
            <p>
              <input type="checkbox" v-model="autoLoop" />
              自动连播：播放音视频时，将在两秒后自动重播，重播
              <input
                class="input input--repeater"
                type="number"
                min="1"
                max="1000"
                v-model.number.lazy="maxCount"
              />
              次后，自动切换到下一有助记音视频的单词。
            </p>
            <p>
              * 将在
              <i
                style="font-size: 1.2em; color: springgreen"
                class="material-icons"
                >volume_up</i
              >
              前显示按钮
              <i
                style="font-size: 1.2em; color: springgreen"
                class="material-icons"
                >perm_media</i
              >。
              单词助记图片、音频和视频资源需自行准备，可用豆包等ai生成，并命名为相应'单词名.jpg'、'单词名.mp3'或
              '单词名.mp4'
              (全小写，如skate.mp3。同一单词，最多支持四个同类型助记文件，须依次命名为：skate.mp4,skate-1.mp4,skate-2.mp4,skate-3.mp4)，并放入服务器上的!PDJ/media文件夹内，系统将自动调用。在单词图片、音频或视频浏览页面切换单词时，将自动寻找下一个有相应媒体的单词。在视频播放界面，单击可以播放/暂停，双击可以全屏。
            </p>
            <p>
              *
              豆包AI生成视频可使用提示词（也可使用自己修改的提示词）：请帮我生成一个展示mouth的含义“嘴巴”的动画视频，不要用对话，旁白等展示。最后再慢速朗读两遍这个单词和一遍中文含义，每次朗读间隔1.5秒。总时长为10秒。动画形象要逼真，朗读时要配字幕(注意拼写要正确)，朗读要慢速，大声，明亮，清晰，英语朗读要用美音。视频大小要9:16的。
            </p>
          </div>
          <hr style="border: none; border-top: 1px solid black; height: 0" />
          <p>
            *
            纯键盘操作指南：左箭头--上一词；右箭头：下一词；向下箭头--朗读当前单词；回车键--朗读当前单词或切换到下一词；向上箭头(或点击相应区域)--在纠音、排序、填空、听写等页面切换显示单词和释义，以方便核对或进行打字练习。
          </p>

          <hr style="border: none; border-top: 1px solid black; height: 0" />
          <p>
            *
            自然拼读功能中的点读对应表由ai生成，存在少量错误，可在单词编辑页面修正。
          </p>
        </div>
      </div>
    </div>

    <div v-if="isWordReciter" style="height: 100%; width: 100%">
      <div
        v-if="initReciter && !prOutput"
        style="height: 100%; margin: auto"
        :style="{ width: isMobile ? '100%' : '60%' }"
      >
        <div
          style="
            width: 100%;
            height: 10vh;
            color: whitesmoke;
            font-size: 3em;
            text-align: center;
          "
        >
          <p style="margin-top: 18vh">PDJ一生词表</p>
        </div>
        <p style="text-align: center; margin: 0; height: 10vh">
          <button
            class="action"
            name="buttons"
            style="font-size: 1.2em; color: chartreuse"
            @click="showUsage = true"
          >
            使用说明
          </button>
        </p>
        <p
          style="
            display: flex;
            justify-content: space-around;
            padding: 24px 0 58px 0;
          "
        >
          <button
            class="action"
            name="buttons"
            :disabled="awarenessDone"
            @click="toAwareness()"
            style="font-size: 2em"
            :style="{
              color: awarenessDone ? 'gray' : '#3498db',
            }"
          >
            新词学习
          </button>
          <button
            :disabled="loadT"
            class="action"
            name="buttons"
            @click="isTest"
            style="font-size: 2em"
            :style="{
              color: loadT ? 'gray' : '#3498db',
            }"
          >
            旧词复习
          </button>
        </p>
        <p style="display: flex; justify-content: space-around">
          <button
            class="action"
            name="buttons"
            @click="
              newWord = '';
              switchShow();
              isInstruction = true;
            "
            style="font-size: 1.5em; color: springgreen"
          >
            词表设置
          </button>
          <button
            class="action"
            name="buttons"
            @click="
              newWord = '';
              switchShow();
              toAddWord();
            "
            style="font-size: 1.5em; color: springgreen"
          >
            添加新词
          </button>
        </p>
        <p style="display: flex; justify-content: space-around">
          <button
            class="action"
            name="buttons"
            :disabled="initSList.length == 0"
            @click="
              switchShow();
              tested = [];
              testDone = [];
              toStudy();
            "
            style="font-size: 1.5em"
            :style="{
              color: initSList.length == 0 ? 'gray' : 'springgreen',
            }"
          >
            单词演练
          </button>
          <button
            class="action"
            name="buttons"
            @click="
              newWord = '';
              prOutput = true;
            "
            style="font-size: 1.5em; color: springgreen"
          >
            词表打印
          </button>
        </p>
        <p
          style="
            position: fixed;
            bottom: 2em;
            right: 2em;
            margin: 0;
            color: aqua;
            z-index: 100;
            margin-left: 2em;
          "
        >
          <input type="checkbox" v-model="isUser2" />
          使用第二用户(与主用户单词表一致，但学习进度不同)
        </p>
      </div>
      <div
        v-if="addWord || insertWord"
        @touchmove.stop.prevent
        :style="{
          width: isMobile ? '99%' : '60%',
        }"
        style="
          height: 100%;
          z-index: 1007;
          color: white;
          text-align: center;
          margin: auto;
          overflow-y: auto;
        "
      >
        <p
          v-if="addWord"
          style="width: 100%; display: flex; align-items: center; margin: 0.3em"
        >
          <span
            v-if="!addBatchWord"
            style="
              margin-left: auto;
              margin-right: auto;
              font-size: 1.5em;
              color: springgreen;
            "
            @click="toAddBatchWord"
            >词表末尾添加一个新词</span
          >
          <span
            v-if="addBatchWord"
            style="
              margin-left: auto;
              margin-right: auto;
              font-size: 1.5em;
              color: springgreen;
            "
            >词表末尾批量添加新词</span
          >
          <button class="action" name="buttons" @click.stop="toAddBatchWord">
            <i style="font-size: 0.9em; color: yellow; margin-right: 0.5em"
              >切换</i
            >
          </button>
        </p>
        <p v-if="insertWord">在当前单词后添加新词(按正序位置)</p>

        <div v-if="addBatchWord" style="text-align: left">
          <p style="display: flex; justify-content: space-evenly">
            <button
              class="action"
              name="buttons"
              @click.stop="fromBuildIn = true"
            >
              <i
                style="font-size: 1.2em"
                :style="{
                  color: !fromBuildIn ? 'yellow' : 'springgreen',
                }"
                class="material-icons"
                >从内置词库添加</i
              >
            </button>
            <button
              class="action"
              name="buttons"
              @click.stop="fromBuildIn = false"
            >
              <i
                style="font-size: 1.2em"
                :style="{
                  color: fromBuildIn ? 'yellow' : 'springgreen',
                }"
                class="material-icons"
                >从自定义词表添加</i
              >
            </button>
          </p>
          <p style="text-align: left">
            <input type="checkbox" v-model="batchKeepOrder" />
            不改变指定分类中已有单词的排列顺序
          </p>
          <div v-if="fromBuildIn">
            <p style="display: flex; align-items: center; margin-top: 1em">
              <span>选择内置分类：</span>
              <input
                class="input input--repeater"
                style="flex-grow: 1"
                type="text"
                :placeholder="availableDictLevel"
                v-model="prFilterLevel"
              />
            </p>
            <p
              class="category-chips"
              @touchmove.stop
              style="
                margin-top: 0.5em;
                display: flex;
                flex-wrap: wrap;
                align-items: center;
                gap: 0.5em;
              "
            >
              <span style="margin-right: 0.5em; color: wheat">可选分类：</span>
              <span
                v-for="(option, idx) in availableDictLevelOptions"
                :key="idx"
                @click="addBatchLevelOption(option)"
                style="
                  cursor: pointer;
                  background-color: #4a5568;
                  color: white;
                  padding: 0.25em 0.75em;
                  border-radius: 1em;
                  font-size: 0.9em;
                  white-space: nowrap;
                "
                :style="{
                  backgroundColor: prFilterLevel.split(/\s+/).includes(option)
                    ? 'green'
                    : '#4a5568',
                }"
              >
                {{ option }}
              </span>
            </p>
            <p>
              将新添加{{ this.batchNewList.length }}个单词；另有{{
                this.batchExistingCount
              }}个已在单词本中（不改变其学习进度）
            </p>
            <p>添加前建议先备份单词本。</p>
          </div>
          <div v-if="!fromBuildIn">
            <p style="margin-bottom: 0">
              请在下方输入，每行一个单词或词组(也可以是句子，将作为一个单词处理)
            </p>
            <textarea
              placeholder="...can't leave blank..."
              rows="10"
              style="
                color: blue;
                font-size: 1.2em;
                padding: 0.5em;
                border: none;
                resize: none;
                width: 100%;
                text-align: justify;
              "
              v-model="batchAddSelf"
            ></textarea>
            <p style="display: flex; align-items: center">
              <span class="cl1">自建分类：</span>
              <input
                style="flex-grow: 1; text-align: left"
                class="input input--repeater addNew"
                type="text"
                placeholder="多个分类值请用空格分隔。"
                v-model.lazy="batchRequire"
              />
            </p>
            <p
              class="category-chips"
              @touchmove.stop
              style="
                margin-top: 0.5em;
                display: flex;
                flex-wrap: wrap;
                align-items: center;
                gap: 0.5em;
              "
            >
              <span style="margin-right: 0.5em; color: wheat">已有分类：</span>
              <span
                v-for="(option, idx) in availableRequireOptions"
                :key="idx"
                @click="addRequireOption(option, 3)"
                style="
                  cursor: pointer;
                  background-color: #4a5568;
                  color: white;
                  padding: 0.25em 0.75em;
                  border-radius: 1em;
                  font-size: 0.9em;
                  white-space: nowrap;
                "
                :style="{
                  backgroundColor: batchRequire.split(' ').includes(option)
                    ? 'green'
                    : '#4a5568',
                }"
              >
                {{ option }}
              </span>
            </p>
          </div>
        </div>

        <div
          v-if="!addBatchWord"
          style="height: 76vh; overflow-y: auto; margin-bottom: 0; padding: 0"
        >
          <p class="cl2">
            <span class="cl1">单词：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater addNew"
              type="text"
              v-model.lazy="newWord"
            />
          </p>
          <p class="cl2">
            <span class="cl1">释义：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater addNew"
              type="text"
              v-model.lazy="addNewWord.partOfSpeech"
            />
          </p>
          <p class="cl2">
            <span class="cl1">音标：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater addNew"
              type="text"
              v-model.lazy="addNewWord.pronunciation"
            />
          </p>
          <p class="cl2">
            <span class="cl1">拼读拆分：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater addNew"
              type="text"
              v-model.lazy="addNewWord.syllable"
            />
          </p>
          <p class="cl2">
            <span class="cl1">自然拼读：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater addNew"
              type="text"
              v-model.lazy="addNewWord.phoneticSplit"
            />
          </p>
          <p class="cl2">
            <span class="cl1">助记&笔记：</span>
            <textarea
              style="
                flex-grow: 1;
                text-align: left;
                resize: vertical;
                min-height: 2.6em;
                border-color: white;
              "
              class="input input--repeater addNew"
              rows="2"
              v-model.lazy="addNewWord.wordNote"
            ></textarea>
          </p>
          <p class="cl2">
            <span class="cl1">词根词缀：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater addNew"
              type="text"
              v-model.lazy="addNewWord.roots"
            />
          </p>
          <p class="cl2">
            <span class="cl1">固定搭配：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater addNew"
              type="text"
              v-model.lazy="addNewWord.collocation"
            />
          </p>
          <p class="cl2">
            <span class="cl1">例句：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater addNew"
              type="text"
              v-model.lazy="addNewWord.exampleSentence"
            />
          </p>
          <p class="cl2">
            <span class="cl1">例句译文：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater addNew"
              type="text"
              v-model.lazy="addNewWord.exampleTranslation"
            />
          </p>
          <p class="cl2">
            <span class="cl1">词序：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater addNew"
              type="number"
              v-model.lazy="addNewWord.number"
            />
          </p>
          <p class="cl2">
            <span class="cl1">内置分类：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater addNew"
              type="text"
              v-model.lazy="addNewWord.level"
            />
          </p>
          <p class="cl2">
            <span class="cl1">自建分类：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater addNew"
              type="text"
              placeholder="多个分类值请用空格分隔。"
              v-model.lazy="addNewWord.require"
            />
          </p>
          <p
            class="category-chips"
            @touchmove.stop
            style="
              margin-top: 0.5em;
              display: flex;
              flex-wrap: wrap;
              align-items: center;
              gap: 0.5em;
              margin: 0 1em;
            "
          >
            <span style="margin-right: 0.5em; color: wheat">已有分类：</span>
            <span
              v-for="(option, idx) in availableRequireOptions"
              :key="idx"
              @click="addRequireOption(option, 4)"
              style="
                cursor: pointer;
                background-color: #4a5568;
                color: white;
                padding: 0.25em 0.75em;
                border-radius: 1em;
                font-size: 0.9em;
                white-space: nowrap;
              "
              :style="{
                backgroundColor: addNewWord.require.split(' ').includes(option)
                  ? 'green'
                  : '#4a5568',
              }"
            >
              {{ option }}
            </span>
          </p>
        </div>
        <p style="margin: 0">
          <button
            class="action"
            :disabled="!allSet || batchSaving"
            name="buttons"
            @click.stop="saveToWordList()"
          >
            <i
              style="font-size: 1.5em"
              :style="{
                color: allSet && !batchSaving ? 'springgreen' : 'gray',
              }"
              class="material-icons"
              >保存</i
            >
          </button>
          &nbsp;&nbsp;&nbsp;&nbsp;
          <button
            class="action"
            :disabled="!allSet || batchSaving"
            name="buttons"
            @click.stop="close()"
          >
            <i
              style="font-size: 1.5em"
              :style="{
                color: allSet && !batchSaving ? 'springgreen' : 'gray',
              }"
              class="material-icons"
              >退出</i
            >
          </button>
        </p>
      </div>
      <div
        v-if="isTesting && studyWordList.length > 0 && !showQuickTest1"
        style="
          height: 100%;
          width: 100%;
          color: white;
          display: flex;
          flex-direction: column;
          text-align: center;
          position: absolute;
          font-size: 1.2em;
          top: 4.2em;
        "
        @click="readTestWord"
        @touchmove.stop.prevent
      >
        <div style="flex-grow: 1"></div>
        <div style="height: 80%">
          <div
            v-if="showSelectT && !showSelfTestT && !showCombineT"
            class="clz-vocabulary-test"
            style="height: auto; overflow-y: hidden; flex-direction: column"
          >
            <div class="clz-test-container allow-select" @click.stop>
              <div v-if="!showCToET">
                <div class="clz-word-display">
                  <h3
                    v-if="!clzIsAnswered"
                    @touchmove.stop
                    style="overflow-x: auto; white-space: nowrap"
                  >
                    {{ clzCurrentWord.word }}
                  </h3>
                  <h3
                    v-if="clzIsAnswered"
                    @touchmove.stop
                    style="overflow-x: auto; white-space: nowrap"
                  >
                    {{ clzCurrentWord.word }}&nbsp;&nbsp;{{
                      clzCurrentWord.partOfSpeech
                    }}
                  </h3>
                </div>
                <div class="clz-options">
                  <div
                    v-for="(option, index) in clzOptions"
                    :key="index"
                    class="clz-option"
                    :class="{
                      'clz-correct':
                        clzIsAnswered &&
                        option.partOfSpeech === clzCorrectAnswer,
                      'clz-incorrect':
                        clzIsAnswered &&
                        clzSelectedOption === option.partOfSpeech &&
                        option.partOfSpeech !== clzCorrectAnswer,
                      'clz-disabled': clzIsAnswered,
                    }"
                    style="padding: 0; display: flex"
                  >
                    <span
                      style="
                        color: blue;
                        text-align: left;
                        cursor: help;
                        padding: 1em 0 1em 0.5em;
                        max-width: 70%;
                      "
                      @click.stop="readOption(1, option.partOfSpeech)"
                    >
                      {{
                        index == 0
                          ? "A."
                          : index == 1
                          ? "B."
                          : index == 2
                          ? "C."
                          : index == 3
                          ? "D."
                          : "E."
                      }}&nbsp;{{ option.partOfSpeech }}
                    </span>
                    <span
                      @click.stop="clzHandleSelect(option.partOfSpeech)"
                      style="flex-grow: 1; color: #f8f9fa; padding: 1em 0"
                    >
                      .</span
                    >
                    <span
                      @click.stop="readOption(0, option.word)"
                      class="clz-original-word"
                      style="cursor: help; padding: 1em 0.5em 1em 0"
                      v-if="clzIsAnswered && option.word"
                    >
                      {{ option.word }}
                    </span>
                  </div>
                </div>
              </div>
              <div v-if="showCToET">
                <div class="clz-word-display">
                  <h3
                    v-if="!clzIsAnswered"
                    @touchmove.stop
                    style="overflow-x: auto; white-space: nowrap"
                  >
                    {{ clzCurrentWord.partOfSpeech }}
                  </h3>
                  <h3
                    v-if="clzIsAnswered"
                    @touchmove.stop
                    style="overflow-x: auto; white-space: nowrap"
                  >
                    {{ clzCurrentWord.word }}&nbsp;&nbsp;{{
                      clzCurrentWord.partOfSpeech
                    }}
                  </h3>
                </div>
                <div class="clz-options">
                  <div
                    v-for="(option, index) in clzOptions"
                    :key="index"
                    class="clz-option"
                    :class="{
                      'clz-correct':
                        clzIsAnswered && option.word === clzCorrectAnswer,
                      'clz-incorrect':
                        clzIsAnswered &&
                        clzSelectedOption === option.word &&
                        option.word !== clzCorrectAnswer,
                      'clz-disabled': clzIsAnswered,
                    }"
                    style="padding: 0; display: flex"
                  >
                    <span
                      style="
                        color: blue;
                        text-align: left;
                        cursor: help;
                        padding: 1em 0 1em 0.5em;
                        max-width: 70%;
                      "
                      @click.stop="readOption(0, option.word)"
                    >
                      {{
                        index == 0
                          ? "A."
                          : index == 1
                          ? "B."
                          : index == 2
                          ? "C."
                          : index == 3
                          ? "D."
                          : "E."
                      }}&nbsp;{{ option.word }}
                    </span>
                    <span
                      @click.stop="clzHandleSelect(option.word)"
                      style="flex-grow: 1; color: #f8f9fa; padding: 1em 0"
                    >
                      .</span
                    >
                    <span
                      @click.stop="readOption(1, option.partOfSpeech)"
                      class="clz-original-meaning"
                      style="cursor: help; padding: 1em 0.5em 1em 0"
                      v-if="clzIsAnswered && option.partOfSpeech"
                    >
                      {{ option.partOfSpeech }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
            <p
              v-if="!clzIsAnswered"
              @click.stop="clzHandleSelect('888888')"
              style="
                color: white;
                background: red;
                padding: 0.2em;
                cursor: pointer;
                font-weight: 500;
              "
            >
              不会
            </p>
          </div>

          <div
            v-if="showSelfTestT"
            class="clz-vocabulary-test"
            style="height: auto; overflow-y: hidden; flex-direction: column"
          >
            <div class="clz-test-container allow-select" @click.stop>
              <div
                class="clz-word-display"
                style="
                  min-height: 30vh;
                  display: flex;
                  flex-direction: column;
                  justify-content: center;
                  align-items: center;
                "
              >
                <h3
                  v-if="!clzIsAnswered && clzShowWord"
                  @touchmove.stop
                  @click.stop="clzShowWord = !clzShowWord"
                  style="font-size: 3em; cursor: pointer"
                >
                  {{ clzCurrentWord.word }}
                </h3>
                <h3
                  v-if="!clzIsAnswered && !clzShowWord"
                  @touchmove.stop
                  @click.stop="clzShowWord = !clzShowWord"
                  style="font-size: 3em; cursor: pointer"
                >
                  {{ clzCurrentWord.partOfSpeech }}
                </h3>
                <h3 v-if="clzIsAnswered" @touchmove.stop style="font-size: 3em">
                  {{ clzCurrentWord.word }}&nbsp;&nbsp;{{
                    clzCurrentWord.partOfSpeech
                  }}
                </h3>
                <p
                  v-if="
                    showExampleSenTest &&
                    clzCurrentWord &&
                    clzCurrentWord.exampleSentence &&
                    clzCurrentWord.exampleSentence !== '-'
                  "
                  @click.stop="clzShowExampleTrans = !clzShowExampleTrans"
                  style="
                    color: black;
                    cursor: pointer;
                    font-size: 1.2em;
                    padding: 0.3em 1em;
                    border: 1px solid #bbdefb;
                    border-radius: 0.5em;
                    text-align: center;
                  "
                >
                  {{
                    clzShowExampleTrans
                      ? clzCurrentWord.exampleTranslation ||
                        clzCurrentWord.exampleSentence
                      : clzCurrentWord.exampleSentence
                  }}
                </p>
              </div>
            </div>
            <div
              v-if="!clzIsAnswered"
              style="display: flex; justify-content: center; gap: 1em"
            >
              <p
                @click.stop="clzHandleSelect(clzCorrectAnswer)"
                style="
                  color: white;
                  background: green;
                  padding: 0.2em 1em;
                  cursor: pointer;
                  font-weight: 500;
                "
              >
                会
              </p>
              <p
                @click.stop="clzHandleSelect('888888')"
                style="
                  color: white;
                  background: red;
                  padding: 0.2em 1em;
                  cursor: pointer;
                  font-weight: 500;
                "
              >
                不会
              </p>
            </div>
          </div>

          <!-- 题型八：字母排序 + 选择题(选择释义) 组合 -->
          <div
            v-if="showCombineT"
            class="clz-vocabulary-test"
            style="height: auto; overflow-y: hidden; flex-direction: column"
          >
            <!-- 上半部分：字母排序（不含中文释义和提交按钮） -->
            <div
              style="
                display: flex;
                flex-direction: column;
                justify-content: flex-end;
                height: 24vh;
              "
            >
              <div v-if="inputByLetters" class="game-container">
                <div v-if="showGame" class="spelling-area">
                  <div class="current-spelling">
                    <div
                      v-for="(letter, index) in currentSpelling"
                      :key="index"
                      class="spelled-letter"
                      :style="{
                        backgroundColor: isAnswered
                          ? combineLetterCorrect
                            ? 'springgreen'
                            : 'red'
                          : 'white',
                      }"
                      :title="letter === ' ' ? '空格' : ''"
                      @click.stop="removeFromSpelling(index)"
                    >
                      {{ letter === " " ? "␣" : letter }}
                    </div>
                  </div>
                  <div class="shuffled-items" style="margin-bottom: 0px">
                    <button
                      v-for="(item, index) in shuffledItems"
                      :disabled="isAnswered"
                      :key="index"
                      @click.stop="addToSpelling(item)"
                      class="letter-btn"
                      :title="item === ' ' ? '空格' : ''"
                    >
                      {{ item === " " ? "␣" : item }}
                    </button>
                  </div>
                </div>
              </div>
              <!-- 回答后显示单词和释义 -->
              <p
                v-if="isAnswered && studyWordList.length > 0"
                style="text-align: center; font-size: 1.2em; margin: 0"
              >
                <span style="color: yellow; font-size: 1.5em">{{
                  studyWordList[wordIndex - 1].word
                }}</span>
                &nbsp;&nbsp;
                <span style="color: yellowgreen">{{
                  studyWordList[wordIndex - 1].partOfSpeech
                }}</span>
              </p>
              <!-- 音标（不含中文释义） -->
              <p
                v-if="studyWordList.length > 0"
                style="text-align: center; font-size: 1em; margin: 0.5em"
              >
                <span style="color: yellow">
                  英{{
                    studyWordList[wordIndex - 1].pronunciation.split(" ")[0]
                  }}
                </span>
                <span
                  v-if="
                    studyWordList[wordIndex - 1].pronunciation.split(' ')[1]
                  "
                  style="color: yellow"
                >
                  &nbsp;&nbsp;&nbsp;美{{
                    studyWordList[wordIndex - 1].pronunciation.split(" ")[1]
                  }}
                </span>
              </p>
            </div>

            <!-- 下半部分：题型二选择题（不显示最上方的单词） -->
            <div class="clz-test-container allow-select" @click.stop>
              <div v-if="!showCToET">
                <div class="clz-options">
                  <div
                    v-for="(option, index) in clzOptions"
                    :key="index"
                    class="clz-option"
                    :class="{
                      'clz-correct':
                        clzIsAnswered &&
                        option.partOfSpeech === clzCorrectAnswer,
                      'clz-incorrect':
                        clzIsAnswered &&
                        clzSelectedOption === option.partOfSpeech &&
                        option.partOfSpeech !== clzCorrectAnswer,
                      'clz-disabled': clzIsAnswered,
                    }"
                    style="padding: 0; display: flex; height: 2.5em"
                  >
                    <span
                      style="
                        color: blue;
                        text-align: left;
                        cursor: help;
                        padding: 1em 0 1em 0.5em;
                        max-width: 70%;
                      "
                      @click.stop="readOption(1, option.partOfSpeech)"
                    >
                      {{
                        index == 0
                          ? "A."
                          : index == 1
                          ? "B."
                          : index == 2
                          ? "C."
                          : index == 3
                          ? "D."
                          : "E."
                      }}&nbsp;{{ option.partOfSpeech }}
                    </span>
                    <span
                      @click.stop="clzHandleSelect(option.partOfSpeech)"
                      style="flex-grow: 1; color: #f8f9fa; padding: 1em 0"
                    >
                      .</span
                    >
                    <span
                      @click.stop="readOption(0, option.word)"
                      class="clz-original-word"
                      style="cursor: help; padding: 0.7em 0.5em 0.7em 0"
                      v-if="clzIsAnswered && option.word"
                    >
                      {{ option.word }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
            <p
              v-if="!clzIsAnswered"
              @click.stop="clzHandleSelect('888888')"
              style="
                color: white;
                background: red;
                padding: 0.2em;
                cursor: pointer;
                font-weight: 500;
              "
            >
              不会
            </p>
          </div>

          <div v-if="!showSelectT">
            <div
              style="
                height: 38vh;
                display: flex;
                flex-direction: column;
                justify-content: flex-end;
              "
            >
              <div v-if="inputByLetters" class="game-container">
                <div v-if="showGame" class="spelling-area">
                  <div class="current-spelling">
                    <div
                      v-for="(letter, index) in currentSpelling"
                      :key="index"
                      class="spelled-letter"
                      :style="{
                        backgroundColor: isAnswered
                          ? isCorrect
                            ? 'springgreen'
                            : 'red'
                          : 'white',
                      }"
                      :title="letter === ' ' ? '空格' : ''"
                      @click.stop="removeFromSpelling(index)"
                    >
                      {{ letter === " " ? "␣" : letter }}
                    </div>
                  </div>
                  <div class="shuffled-items" style="margin-bottom: 0px">
                    <button
                      v-for="(item, index) in shuffledItems"
                      :disabled="isAnswered"
                      :key="index"
                      @click.stop="addToSpelling(item)"
                      class="letter-btn"
                      :title="item === ' ' ? '空格' : ''"
                    >
                      {{ item === " " ? "␣" : item }}
                    </button>
                  </div>
                </div>
              </div>

              <div v-if="!inputByLetters">
                <p style="align-items: center; margin-top: 5em">
                  <input
                    class="input input--repeater autoFocus"
                    :disabled="isAnswered"
                    :style="{
                      color:
                        isAnswered && isCorrect
                          ? 'springgreen'
                          : isAnswered && !isCorrect
                          ? 'red'
                          : 'white',
                    }"
                    style="
                      text-align: center;
                      width: 90%;
                      background-color: #000;
                      border: 0;
                      font-size: 2rem;
                      border-bottom: 1px solid gray;
                    "
                    type="text"
                    placeholder="请输入单词"
                    v-model="answerWord"
                  />
                </p>
              </div>

              <p
                v-if="studyWordList.length > 0"
                :style="{
                  color: !showLToET || isAnswered ? 'yellowgreen' : 'black',
                }"
              >
                {{ studyWordList[wordIndex - 1].partOfSpeech }}
              </p>
            </div>
            <div
              :style="{
                color: isAnswered ? 'yellow' : 'black',
              }"
            >
              <p style="text-align: center">
                <span style="font-size: 2em">
                  {{ studyWordList[wordIndex - 1].word }}
                </span>
              </p>
              <p style="text-align: center; font-size: 1em">
                <span
                  :style="{
                    color: inputByLetters || isAnswered ? 'yellow' : 'black',
                  }"
                >
                  英{{
                    studyWordList[wordIndex - 1].pronunciation.split(" ")[0]
                  }}
                </span>
                <span
                  v-if="
                    inputByLetters ||
                    (isAnswered &&
                      studyWordList[wordIndex - 1].pronunciation.split(' ')[1])
                  "
                  style="color: yellow"
                >
                  &nbsp;&nbsp;&nbsp;美{{
                    studyWordList[wordIndex - 1].pronunciation.split(" ")[1]
                  }}
                </span>
              </p>
            </div>
          </div>
          <p
            style="
              text-align: center;
              overflow-x: auto;
              white-space: nowrap;
              margin: 0;
            "
            @touchmove.stop
          >
            <button
              v-if="
                !isUser2 &&
                Number(studyWordList[wordIndex - 1].user1.split(',')[1]) == 1
              "
              class="action"
              name="buttons"
              @click.stop="
                studyWordList[wordIndex - 1].user1 =
                  studyWordList[wordIndex - 1].user1.split(',')[0] +
                  ',0,' +
                  studyWordList[wordIndex - 1].user1.split(',')[2]
              "
            >
              <i style="font-size: 1.2em; color: yellow" class="material-icons"
                >star</i
              >
            </button>
            <button
              v-if="
                isUser2 &&
                Number(studyWordList[wordIndex - 1].user2.split(',')[1]) == 1
              "
              class="action"
              name="buttons"
              @click.stop="
                studyWordList[wordIndex - 1].user2 =
                  studyWordList[wordIndex - 1].user2.split(',')[0] +
                  ',0,' +
                  studyWordList[wordIndex - 1].user2.split(',')[2]
              "
            >
              <i style="font-size: 1.2em; color: yellow" class="material-icons"
                >star</i
              >
            </button>

            <button
              v-if="
                !isUser2 &&
                Number(studyWordList[wordIndex - 1].user1.split(',')[1]) == 0
              "
              class="action"
              name="buttons"
              @click.stop="
                studyWordList[wordIndex - 1].user1 =
                  studyWordList[wordIndex - 1].user1.split(',')[0] +
                  ',1,' +
                  studyWordList[wordIndex - 1].user1.split(',')[2]
              "
            >
              <i
                style="font-size: 1.2em; color: springgreen"
                class="material-icons"
                >star_outline</i
              >
            </button>

            <button
              v-if="
                isUser2 &&
                Number(studyWordList[wordIndex - 1].user2.split(',')[1]) == 0
              "
              class="action"
              name="buttons"
              @click.stop="
                studyWordList[wordIndex - 1].user2 =
                  studyWordList[wordIndex - 1].user2.split(',')[0] +
                  ',1,' +
                  studyWordList[wordIndex - 1].user2.split(',')[2]
              "
            >
              <i
                style="font-size: 1.2em; color: springgreen"
                class="material-icons"
                >star_outline</i
              >
            </button>
          </p>
          <span
            v-if="
              isAnswered &&
              studyWordList[wordIndex - 1].wordNote.replace(/\\s|-/g, '')
            "
            @touchmove.stop
            style="
              color: aqua;
              white-space: pre-wrap;
              max-height: 5em;
              overflow-y: auto;
              display: block;
              margin-bottom: 0.5em;
              touch-action: pan-y;
              overscroll-behavior: contain;
              -webkit-overflow-scrolling: touch;
            "
            >{{ studyWordList[wordIndex - 1].wordNote }}</span
          >

          <p v-if="!isAnswered" style="color: black">-</p>
          <p
            v-if="isCorrect && isAnswered && !isUser2 && !isReview"
            style="color: green; margin: 0"
          >
            正确，此单词已升级至{{
              studyWordList[wordIndex - 1].user1.split(",")[0]
            }}级！
          </p>
          <p
            v-if="isCorrect && isAnswered && isUser2 && !isReview"
            style="color: green; margin: 0"
          >
            正确，此单词已升级至{{
              studyWordList[wordIndex - 1].user2.split(",")[0]
            }}级！
          </p>
          <p
            v-if="!isCorrect && isAnswered && !isReview"
            style="color: red; margin: 0"
          >
            错误，此单词已降至0级！
          </p>
          <p
            v-if="isAnswered && isReview"
            style="color: wheat; margin: 0; font-size: 0.8em"
          >
            错题复习，掌握程度不变。
          </p>
          <p style="text-align: center; margin: 0">
            <button
              v-if="!isAnswered && !showSelectT"
              class="action"
              style="
                border-radius: 5px;
                cursor: pointer;
                padding: 5px;
                background: blue;
                color: white;
              "
              @click.stop="checkAnswser"
            >
              提交
            </button>
            <button
              v-if="isAnswered"
              class="action"
              name="buttons"
              @click.stop="editWord = true"
            >
              <i
                style="font-size: 1.5em"
                :style="{
                  color: !editWord ? 'springgreen' : 'red',
                }"
                class="material-icons"
                >drive_file_rename_outline</i
              >
            </button>
            <span v-if="isAnswered"> &nbsp;&nbsp; </span>
            <button
              v-if="isAnswered && wordIndex <= studyWordList.length - 1"
              :disabled="wordIndex > studyWordList.length - 1"
              class="action"
              :style="
                answerLocked
                  ? {
                      borderRadius: '5px',
                      cursor: 'not-allowed',
                      padding: '5px',
                      lineHeight: 'normal',
                      background: 'gray',
                      color: '#dddddd',
                    }
                  : {
                      borderRadius: '5px',
                      cursor: 'pointer',
                      padding: '5px',
                      lineHeight: 'normal',
                      background: 'blue',
                      color: 'white',
                    }
              "
              @click.stop="toNextWord"
            >
              下一词
            </button>
            <button
              v-if="
                wordIndex > studyWordList.length - 1 && isAnswered && !roundDone
              "
              class="action"
              :style="
                answerLocked
                  ? {
                      borderRadius: '5px',
                      cursor: 'not-allowed',
                      padding: '5px',
                      lineHeight: 'normal',
                      background: 'gray',
                      color: '#dddddd',
                    }
                  : {
                      borderRadius: '5px',
                      cursor: 'pointer',
                      padding: '5px',
                      lineHeight: 'normal',
                      background: 'green',
                      color: 'white',
                    }
              "
              @click.stop="getWrong"
            >
              本组错题复习
            </button>
            <span v-if="isAnswered"> &nbsp;&nbsp; </span>
            <button
              v-if="isAnswered"
              class="action"
              name="buttons"
              @click.stop="practicePhonics"
            >
              <i
                style="font-size: 1.5em"
                :style="{
                  color: !editWord ? 'springgreen' : 'red',
                }"
                class="material-icons"
                >audiotrack</i
              >
            </button>
          </p>
        </div>
        <div style="height: 30vh"></div>
      </div>
      <div
        v-if="isTesting && studyWordList.length > 0 && showQuickTest1"
        style="
          width: 100%;
          height: calc(100% - 4.2em);
          bottom: 0;
          background-color: black;
          position: fixed;
        "
      >
        <div
          style="
            background-color: gray;
            color: whitesmoke;
            display: flex;
            flex-direction: column;
            position: fixed;
            left: 50%;
            transform: translate(-50%, 0);
            bottom: 0.2em;
            border-radius: 10px;
            top: 4.2em;
          "
          :style="{
            width: mobileScreen ? '100%' : '65%',
          }"
        >
          <p
            style="
              padding: 0 1em;
              color: yellow;
              display: flex;
              flex-direction: row;
              align-items: center;
              justify-content: space-between;
            "
          >
            <span>快速刷词自测</span>
            <span
              style="cursor: pointer"
              :style="{
                color: !isTrans ? 'springgreen' : 'red',
              }"
              @click="switchOToT"
              >汉译英</span
            >
          </p>
          <ul
            v-if="studyWordList.length > 0"
            id="myWordList"
            style="
              position: relative;
              width: 100%;
              max-height: 100%;
              padding: 0 1em;
              overflow-y: auto;
              list-style-type: none;
            "
            @click.self="tested[wordIndex - 1] = 0"
            @touchmove.stop.passive
          >
            <li
              v-for="(newWord, index) in studyWordList"
              :key="index"
              :id="index + 1"
              @click.stop="chooseSentence(index)"
              style="align-items: center"
            >
              <div
                style="
                  align-items: center;
                  display: flex;
                  justify-content: space-between;
                  min-height: 2.7em;
                "
                :style="{
                  background: !testDone[index]
                    ? 'gray'
                    : testDone[index] == 2
                    ? 'forestgreen'
                    : 'red',
                }"
              >
                <div style="display: flex; align-items: center; flex-grow: 1">
                  <span> &nbsp;&nbsp;{{ index + 1 }}. </span>
                  <button
                    v-if="!isUser2 && Number(newWord.user1.split(',')[1]) == 1"
                    class="action"
                    name="buttons"
                    @click.stop="
                      studyWordList[index].user1 =
                        studyWordList[index].user1.split(',')[0] +
                        ',0,' +
                        studyWordList[index].user1.split(',')[2]
                    "
                  >
                    <i
                      style="color: yellow; font-size: 1em"
                      class="material-icons"
                      >star</i
                    >
                  </button>
                  <button
                    v-if="isUser2 && Number(newWord.user2.split(',')[1]) == 1"
                    class="action"
                    name="buttons"
                    @click.stop="
                      studyWordList[index].user2 =
                        studyWordList[index].user2.split(',')[0] +
                        ',0,' +
                        studyWordList[index].user2.split(',')[2]
                    "
                  >
                    <i
                      style="color: yellow; font-size: 1em"
                      class="material-icons"
                      >star</i
                    >
                  </button>
                  <button
                    v-if="!isUser2 && Number(newWord.user1.split(',')[1]) == 0"
                    class="action"
                    name="buttons"
                    @click.stop="
                      studyWordList[index].user1 =
                        studyWordList[index].user1.split(',')[0] +
                        ',1,' +
                        studyWordList[index].user1.split(',')[2]
                    "
                  >
                    <i
                      style="color: springgreen; font-size: 1em"
                      class="material-icons"
                      >star_outline</i
                    >
                  </button>

                  <button
                    v-if="isUser2 && Number(newWord.user2.split(',')[1]) == 0"
                    class="action"
                    name="buttons"
                    @click.stop="
                      studyWordList[index].user2 =
                        studyWordList[index].user2.split(',')[0] +
                        ',1,' +
                        studyWordList[index].user2.split(',')[2]
                    "
                  >
                    <i
                      style="color: springgreen; font-size: 1em"
                      class="material-icons"
                      >star_outline</i
                    >
                  </button>

                  <span
                    v-if="
                      !isTrans ||
                      testDone[index] ||
                      (tested[index] && tested[index] !== 0)
                    "
                    style="
                      display: inline-block;
                      width: 45%;
                      margin-right: 0.5em;
                      font-size: 1.5em;
                      color: yellow;
                      cursor: pointer;
                    "
                    >{{ newWord.word
                    }}<span
                      v-if="
                        (testDone[index] ||
                          (tested[index] && tested[index] !== 0)) &&
                        getUkPhonetic(newWord)
                      "
                      style="
                        margin-left: 0.5em;
                        font-size: 0.8em;
                        color: greenyellow;
                      "
                      >{{ getUkPhonetic(newWord) }}</span
                    ></span
                  >
                  <span
                    v-if="
                      isTrans &&
                      !testDone[index] &&
                      (!tested[index] || tested[index] == 0)
                    "
                    style="
                      display: inline-block;
                      width: 45%;
                      margin-right: 0.5em;
                      font-size: 1.5em;
                      color: yellow;
                      cursor: pointer;
                    "
                  ></span>
                  <span
                    v-if="
                      testDone[index] ||
                      (tested[index] && tested[index] !== 0) ||
                      isTrans
                    "
                    style="
                      display: inline-block;
                      flex-grow: 1;
                      color: wheat;
                      cursor: pointer;
                    "
                    >{{ newWord.partOfSpeech }}</span
                  >
                  <span
                    v-if="
                      (!tested[index] || tested[index] == 0) &&
                      !isTrans &&
                      !testDone[index]
                    "
                    style="
                      display: inline-block;
                      flex-grow: 1;
                      color: wheat;
                      cursor: pointer;
                    "
                  ></span>
                </div>
                <div>
                  <button
                    v-if="!testDone[index]"
                    class="action"
                    name="buttons"
                    title="编辑"
                    @click.stop="
                      tested[wordIndex - 1] = 0;
                      wordIndex = index + 1;
                      editWord = true;
                    "
                  >
                    <i
                      style="font-size: 1.5em"
                      :style="{
                        color: !editWord ? 'springgreen' : 'red',
                      }"
                      class="material-icons"
                      >drive_file_rename_outline</i
                    >
                  </button>
                  <button
                    v-if="!testDone[index]"
                    class="action"
                    name="buttons"
                    title="拼读练习"
                    @click.stop="
                      wordIndex = index + 1;
                      practicePhonics();
                    "
                  >
                    <i
                      style="font-size: 1.5em"
                      :style="{
                        color: !editWord ? 'springgreen' : 'red',
                      }"
                      class="material-icons"
                      >audiotrack</i
                    >
                  </button>
                  <!-- 答题后保留「不会/会」占位（不可见不可点），使右侧按钮组宽度
                       与答题前一致，避免左侧 flex 区变宽导致释义位置漂移 -->
                  <button
                    :style="{
                      borderRadius: '5px',
                      background: 'white',
                      color: 'red',
                      visibility: testDone[index] ? 'hidden' : 'visible',
                    }"
                    @click.stop="answered(index, 0)"
                  >
                    不会
                  </button>
                  &nbsp;&nbsp;
                  <button
                    :style="{
                      borderRadius: '5px',
                      background: 'white',
                      color: 'green',
                      visibility: testDone[index] ? 'hidden' : 'visible',
                    }"
                    @click.stop="answered(index, 1)"
                  >
                    会
                  </button>
                  <button
                    v-if="testDone[index]"
                    class="action"
                    name="buttons"
                    @click.stop="
                      tested[wordIndex - 1] = 0;
                      wordIndex = index + 1;
                      editWord = true;
                    "
                  >
                    <i
                      style="font-size: 1.5em"
                      :style="{
                        color: !editWord ? 'springgreen' : 'red',
                      }"
                      class="material-icons"
                      >drive_file_rename_outline</i
                    >
                  </button>
                  <button
                    v-if="testDone[index]"
                    class="action"
                    name="buttons"
                    title="拼读练习"
                    @click.stop="
                      wordIndex = index + 1;
                      practicePhonics();
                    "
                  >
                    <i
                      style="font-size: 1.5em"
                      :style="{
                        color: !editWord ? 'springgreen' : 'red',
                      }"
                      class="material-icons"
                      >audiotrack</i
                    >
                  </button>
                </div>
              </div>
              <hr
                v-if="(index + 1) % 5 != 0"
                style="border: none; border-top: 1px solid black; height: 0"
              />
              <hr
                v-if="(index + 1) % 5 == 0"
                style="border: none; border-top: 1px solid wheat; height: 0"
              />
            </li>
          </ul>
          <p style="text-align: center">
            <button
              v-if="quickAllDone"
              class="action"
              style="
                border-radius: 5px;
                cursor: pointer;
                padding: 5px;
                background: green;
                color: white;
              "
              @click.stop="close"
            >
              已全部完成
            </button>
            <button
              v-else-if="quickCanGoNextGroup"
              class="action"
              :disabled="!quickAllAnswered"
              :style="
                quickAllAnswered
                  ? {
                      borderRadius: '5px',
                      cursor: 'pointer',
                      padding: '5px',
                      background: 'green',
                      color: 'white',
                    }
                  : {
                      borderRadius: '5px',
                      cursor: 'not-allowed',
                      padding: '5px',
                      background: 'gray',
                      color: '#dddddd',
                    }
              "
              @click.stop="toNextGroup"
            >
              下一组
            </button>
          </p>
        </div>
      </div>

      <div
        v-if="editWord && studyWordList.length > 0"
        style="height: 100%; width: 100%; display: flex; flex-direction: column"
      >
        <div
          @touchmove.stop.prevent
          style="
            width: 100%;
            height: calc(100% - 4.2em);
            z-index: 1007;
            color: white;
            text-align: center;
            overflow-y: auto;
            background: black;
          "
          @click.self="
            readContent = studyWordList[wordIndex - 1].word
              ? studyWordList[wordIndex - 1].word
              : 'empty';
            readPart(0);
          "
        >
          <p
            style="
              text-align: center;
              color: wheat;
              font-size: 3em;
              font-weight: bold;
              margin: 5px;
            "
          >
            <input
              style="
                width: 90%;
                text-align: center;
                font-size: inherit;
                font-weight: inherit;
                color: inherit;
                background: transparent;
                border: none;
                border-bottom: 1px dashed wheat;
                outline: none;
              "
              type="text"
              v-model.lazy="editWordDraft.word"
              @blur="lookupEditWord"
              @keyup.enter="$event.target.blur()"
            />
          </p>
          <p class="cl2">
            <span class="cl1">释义：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater"
              type="text"
              v-model.lazy="editWordDraft.partOfSpeech"
            />
          </p>
          <p class="cl2">
            <span class="cl1">音标：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater"
              type="text"
              v-model.lazy="editWordDraft.pronunciation"
            />
          </p>
          <p class="cl2">
            <span class="cl1">拼读拆分：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater"
              type="text"
              v-model.lazy="editWordDraft.syllable"
            />
          </p>
          <p class="cl2">
            <span class="cl1">自然拼读：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater"
              type="text"
              v-model.lazy="editWordDraft.phoneticSplit"
            />
          </p>
          <p class="cl2">
            <span class="cl1">助记&笔记：</span>
            <textarea
              style="
                flex-grow: 1;
                text-align: left;
                resize: vertical;
                min-height: 2.6em;
                border-color: white;
              "
              class="input input--repeater"
              rows="2"
              v-model.lazy="editWordDraft.wordNote"
            ></textarea>
          </p>
          <p class="cl2">
            <span class="cl1">词根词缀：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater"
              type="text"
              v-model.lazy="editWordDraft.roots"
            />
          </p>
          <p class="cl2">
            <span class="cl1">固定搭配：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater"
              type="text"
              v-model.lazy="editWordDraft.collocation"
            />
          </p>
          <p class="cl2">
            <span class="cl1">例句：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater"
              type="text"
              v-model.lazy="editWordDraft.exampleSentence"
            />
          </p>
          <p class="cl2">
            <span class="cl1">例句译文：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater"
              type="text"
              v-model.lazy="editWordDraft.exampleTranslation"
            />
          </p>
          <p class="cl2">
            <span class="cl1">词序：</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater"
              type="number"
              v-model.lazy="editWordDraft.number"
            />
          </p>
          <p class="cl2">
            <span class="cl1">内置分类</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater"
              type="text"
              v-model.lazy="editWordDraft.level"
            />
          </p>
          <p class="cl2">
            <span class="cl1">自建分类:</span>
            <input
              style="flex-grow: 1; text-align: left"
              class="input input--repeater"
              type="text"
              placeholder="多个分类值请用空格分隔。"
              v-model.lazy="editWordDraft.require"
            />
          </p>
          <div style="display: flex; justify-content: space-around">
            <span
              style="
                color: white;
                font-size: 2rem;
                width: 1.5em;
                text-align: center;
              "
              @click.stop="toLastWord"
            >
              &#8249;
            </span>
            <button class="action" name="buttons" @click.stop="saveEditWord()">
              <i
                style="font-size: 1.25em; color: springgreen"
                class="material-icons"
                >保存</i
              >
            </button>
            <button
              class="action"
              name="buttons"
              @click.stop="cancelEditWord()"
            >
              <i style="font-size: 1.25em; color: red" class="material-icons"
                >取消</i
              >
            </button>
            <span
              style="
                color: white;
                font-size: 2rem;
                width: 1.5em;
                text-align: center;
              "
              @click.stop="toNextWord"
            >
              &#8250;
            </span>
          </div>
        </div>
      </div>
      <div
        v-if="isStudying && studyWordList.length > 0"
        style="height: 100%; width: 100%; display: flex; flex-direction: column"
      >
        <div
          v-if="!editWord && toMedia"
          @mousedown="startDrag"
          @mouseup="endDrag"
          @touchstart="startTouch"
          @touchend="endTouch"
          style="display: flex; flex-direction: column; align-items: center"
          :style="{
            height: mobileFull ? '100%' : 'calc(100% - 4.2em)',
          }"
        >
          <div
            v-if="selectedMedia == 1"
            style="flex-grow: 1; width: 100%; height: 100%; overflow: hidden"
          >
            <img
              v-if="hasMedia"
              :src="imgSrc"
              @error="hasMedia = !hasMedia"
              style="
                width: 100%;
                height: 100%;
                object-fit: contain;
                display: block;
                color: white;
                font-size: 1.18em;
                text-align: center;
              "
            />
          </div>
          <div
            v-if="selectedMedia == 3"
            style="flex-grow: 1; width: 100%; height: 100%; overflow: hidden"
          >
            <audio
              v-if="hasMedia"
              ref="player"
              :src="audSrc"
              controls
              autoplay
              @error="hasMedia = !hasMedia"
              @ended="mediaLoop"
              style="
                width: 80%;
                height: 100%;
                object-fit: contain;
                display: block;
                color: white;
                font-size: 1.18em;
                margin: auto;
                height: 50%;
              "
            />
          </div>
          <div
            v-if="selectedMedia == 2"
            style="flex-grow: 1; width: 100%; height: 100%; overflow: hidden"
          >
            <video
              v-if="hasMedia"
              ref="player"
              :src="vidSrc"
              autoplay
              :playsinline="isMobile && autoLoop"
              :webkit-playsinline="isMobile && autoLoop"
              @error="hasMedia = !hasMedia"
              @dblclick="fullScreen"
              @ended="mediaLoop"
              class="fullscreen-video"
              style="
                width: 100%;
                height: 100%;
                object-fit: contain;
                display: block;
                color: white;
                font-size: 1.18em;
                text-align: center;
              "
            ></video>
          </div>
          <div
            v-if="!hasMedia"
            style="color: white; height: 100%; text-align: center; width: 90%"
          >
            <p>
              当前单词无相应媒体资源，点击左右箭头将自动切换到上一个或下一个有资源的单词。
            </p>
            <p style="color: mediumspringgreen">
              单词助记图片、音频和视频资源需自行准备，可用豆包等ai生成，并命名为相应'单词名.jpg'、'单词名.mp3'或
              '单词名.mp4'
              (全小写，如skate.mp3。同一单词，最多支持四个同类型助记文件，须依次命名为：skate.mp4,skate-1.mp4,skate-2.mp4,skate-3.mp4)，并放入服务器上的!PDJ/media文件夹内，系统将自动调用。
            </p>
          </div>
          <p
            v-if="!isFullScreen"
            @touchstart.stop
            @touchend.stop
            @mousedown.stop
            @mouseup.stop
            @click.stop="click"
            style="
              width: 100%;
              font-size: 2em;
              font-weight: 600;
              margin: 0.5em 0;
              color: wheat;
              display: flex;
              justify-content: space-between;
            "
          >
            <span
              style="
                color: white;
                font-size: 2rem;
                width: 2em;
                text-align: center;
              "
              @touchstart.stop
              @touchend.stop
              @click.stop="toLastWord"
            >
              &#8249;
            </span>
            <span
              v-if="showW"
              @touchstart.stop
              @touchend.stop
              @mousedown.stop
              @mouseup.stop
              @click.stop="switchShowW"
              style="text-align: center"
            >
              {{ studyWordList[wordIndex - 1].word }}
            </span>
            <span
              v-if="!showW"
              @touchstart.stop
              @touchend.stop
              @mousedown.stop
              @mouseup.stop
              @click.stop="switchShowW"
              style="text-align: center"
            >
              {{ studyWordList[wordIndex - 1].partOfSpeech }}
            </span>
            <span
              style="
                color: white;
                font-size: 2rem;
                width: 2em;
                text-align: center;
              "
              @touchstart.stop
              @touchend.stop
              @click.stop="toNextWord"
            >
              &#8250;
            </span>
          </p>
        </div>
        <div
          v-if="!editWord && !toMedia"
          style="
            width: 100%;
            height: calc(100% - 4.2em);
            display: flex;
            flex-direction: column;
          "
        >
          <div
            style="height: 60%; display: flex; flex-direction: column"
            :style="{ alignItems: !showSelect ? 'center' : 'normal' }"
            @click="click"
            @touchmove.stop.prevent
          >
            <div style="flex-grow: 1">
              <div
                style="
                  margin: 0 auto;
                  color: gray;
                  padding: 8px 0px;
                  font-size: 1.58em;
                  display: flex;
                  flex-direction: column;
                  padding-top: 3em;
                  gap: 16px;
                "
                v-if="
                  (showRead || showCloze || showDic || showSpell) && !isMobile
                "
              >
                <button
                  @click.stop="onTransO = !onTransO"
                  style="
                    text-align: center;
                    display: block;
                    border: 0;
                    background-color: black;
                    font-size: 1.5em;
                  "
                  :style="{
                    color: onTransO ? 'cyan' : 'black',
                  }"
                >
                  {{ studyWordList[wordIndex - 1].word }}
                </button>
                <button
                  @click.stop="onTransT = !onTransT"
                  style="
                    text-align: center;
                    display: block;
                    border: 0;
                    background-color: black;
                  "
                  :style="{
                    color: onTransT ? 'cyan' : 'black',
                  }"
                >
                  {{ studyWordList[wordIndex - 1].partOfSpeech }}
                </button>
              </div>
            </div>

            <div
              v-if="showGeneral"
              class="word-card allow-select flip-container"
              :class="{ flip: showAll }"
              :style="{
                width: isMobile ? '100%' : '60%',
              }"
              @click="showAll = !showAll"
            >
              <!-- 正面：只显示单词 -->
              <div
                class="flip-front no-select"
                style="
                  padding: 1em;
                  color: blue;
                  align-items: center;
                  display: flex;
                  flex-direction: row;
                  justify-content: center;
                "
              >
                <div class="word-title">
                  <p
                    style="
                      margin: 60px 0;
                      font-weight: 500;
                      cursor: pointer;
                      word-break: normal;
                      overflow-wrap: break-word;
                    "
                    :style="{
                      fontSize: !isMobile
                        ? '8em'
                        : studyWordList[wordIndex - 1].word.length <= 9
                        ? '5em'
                        : '3em',
                    }"
                  >
                    {{ studyWordList[wordIndex - 1].word }}
                  </p>
                  <p
                    v-if="
                      studyWordList[wordIndex - 1].exampleSentence.replace(
                        /\\s|-/g,
                        ''
                      ) && showCardSen
                    "
                    style="
                      margin: 60px 0;
                      font-weight: 500;
                      cursor: pointer;
                      word-break: normal;
                      overflow-wrap: break-word;
                      font-size: 3em;
                    "
                  >
                    {{ studyWordList[wordIndex - 1].exampleSentence }}
                  </p>
                </div>
              </div>
              <!-- 反面：完整信息 -->
              <div
                class="flip-back"
                style="
                  padding: 1em;
                  color: blue;
                  display: flex;
                  flex-direction: column;
                  justify-content: space-around;
                "
              >
                <div
                  class="word-title"
                  style="
                    display: flex;
                    flex-direction: column;
                    justify-content: space-around;
                  "
                >
                  <span
                    v-if="studyWordList[wordIndex - 1].pronunciation != '-'"
                    style="font-size: 1em"
                  >
                    英{{
                      studyWordList[wordIndex - 1].pronunciation.split(
                        "] ["
                      )[0]
                    }}]&nbsp;&nbsp;&nbsp;&nbsp; 美[{{
                      studyWordList[wordIndex - 1].pronunciation.split("] [")[1]
                    }}
                  </span>
                  <p
                    style="margin: 8px 0; font-weight: 500; cursor: pointer"
                    :style="{ fontSize: !isMobile ? '5em' : '3.5em' }"
                  >
                    {{ studyWordList[wordIndex - 1].word }}
                  </p>
                  <span
                    style="font-size: 2em; color: darkolivegreen"
                    :style="{ fontSize: !isMobile ? '2em' : '1.5em' }"
                    >{{ studyWordList[wordIndex - 1].partOfSpeech }}</span
                  >
                </div>
                <span
                  @touchmove.stop
                  style="
                    white-space: pre-wrap;
                    color: green;
                    max-height: 6em;
                    overflow-y: auto;
                    touch-action: pan-y;
                    overscroll-behavior: contain;
                    -webkit-overflow-scrolling: touch;
                  "
                  v-if="
                    studyWordList[wordIndex - 1].wordNote.replace(/\\s|-/g, '')
                  "
                  >{{ studyWordList[wordIndex - 1].wordNote }}
                </span>
                <p
                  class="pHeight"
                  style="
                    display: flex;
                    justify-content: space-between;
                    gap: 0.5em;
                  "
                >
                  <span
                    v-if="
                      studyWordList[wordIndex - 1].roots.replace(/\\s|-/g, '')
                    "
                    style="width: 50%"
                  >
                    词根词缀：{{ studyWordList[wordIndex - 1].roots }}
                  </span>
                  <span
                    v-if="
                      studyWordList[wordIndex - 1].collocation.replace(
                        /\\s|-/g,
                        ''
                      )
                    "
                    style="width: 50%"
                  >
                    固定搭配：{{ studyWordList[wordIndex - 1].collocation }}
                  </span>
                </p>
                <p class="pHeight">
                  <span
                    v-if="
                      studyWordList[wordIndex - 1].exampleSentence.replace(
                        /\\s|-/g,
                        ''
                      )
                    "
                  >
                    例句：{{ studyWordList[wordIndex - 1].exampleSentence }}
                  </span>
                </p>
                <p class="pHeight">
                  <span
                    v-if="
                      studyWordList[wordIndex - 1].exampleTranslation.replace(
                        /\\s|-/g,
                        ''
                      )
                    "
                  >
                    译文：{{ studyWordList[wordIndex - 1].exampleTranslation }}
                  </span>
                </p>
              </div>
            </div>

            <div
              v-if="showPhonics && !canGenerate"
              class="word-card"
              style="padding: 16px"
              :style="{
                width: isMobile ? '100%' : '60%',
              }"
            >
              <div class="word-title">
                <h2 style="font-size: 3em">
                  {{ wordData.word }}
                </h2>
              </div>
              <p style="text-align: center; margin: 0">
                {{ wordData.partOfSpeech }}
              </p>
              <p style="text-align: center; margin: 0">
                无相应自然拼读信息，请重新编辑...
              </p>
            </div>
            <div
              v-if="showPhonics && canGenerate"
              class="word-card"
              style="padding: 16px"
              :style="{
                width: isMobile ? '100%' : '60%',
              }"
              @click.stop="readWord"
            >
              <div class="word-title">
                <h2 style="font-size: 3em">
                  {{ wordData.word }}
                </h2>
              </div>
              <div class="section phonetics-section">
                <div class="phonetics-content">
                  <span class="phonetic-item" v-if="wordData.phonetics.uk"
                    >英 [{{ wordData.phonetics.uk }}]</span
                  >
                  <span class="phonetic-item" v-if="wordData.phonetics.us"
                    >美 [{{ wordData.phonetics.us }}]</span
                  >
                </div>
              </div>
              <p style="text-align: center; margin: 0">
                {{ wordData.partOfSpeech }}
              </p>
              <div class="section syllables-section">
                <div class="syllables-content">
                  <span
                    v-for="(syllable, sIndex) in wordData.syllables"
                    :key="sIndex"
                    class="syllable-item"
                    @click.stop="readsyllable(syllable.sIndex)"
                    :class="{
                      highlighted:
                        highlightedIndex !== null && syllable.sIndex == groupI,
                    }"
                    style="cursor: pointer"
                  >
                    {{ syllable.text }}
                  </span>
                  <span
                    v-for="(separator, sIndex) in wordData.syllables.length - 1"
                    :key="'sep' + sIndex"
                    class="syllable-separator"
                  >
                    <i class="fa fa-minus"></i>
                  </span>
                </div>
              </div>
              <div class="section phonemes-section">
                <div class="phonemes-content" style="align-items: center">
                  <span
                    v-for="(phonics, index) in wordData.phonics"
                    :key="'phoneme' + index"
                    class="phoneme-item"
                    style="background-color: springgreen"
                    :class="{ highlighted: highlightedIndex === index }"
                    @click.stop="handleItemClick(index, phonics.groupIndex)"
                  >
                    {{ phonics.phoneme }}
                  </span>
                </div>
              </div>
              <div class="section letters-section">
                <div class="letters-content">
                  <span
                    v-for="(phonics, index) in wordData.phonics"
                    :key="'letter' + index"
                    class="letter-item"
                    :class="{ highlighted: highlightedIndex === index }"
                    @click.stop="
                      handleItemClick(index, phonics.groupIndex);
                      showMemoForLetters(phonics.letters);
                    "
                  >
                    {{ phonics.letters }}
                  </span>
                </div>
              </div>
            </div>

            <input
              v-if="!showSpell && !showCloze && (showDic || showRead)"
              class="autoFocus"
              id="editArea3"
              v-model="dictationContent"
              :placeholder="defaultDictation"
              style="
                width: 60%;
                font-size: 1.88em;
                background-color: black;
                color: white;
                border-top: none;
                border-left: none;
                border-right: none;
                border-bottom-width: 2px;
                border-bottom-color: wheat;
                text-align: center;
                padding: 0px 0px 8px;
              "
              :style="{
                color: !isDictationReady ? 'white' : isRight ? 'green' : 'red',
                margin: showDic && !isMobile ? '0px 0px 58px' : '0px 0px 18px',
              }"
            />

            <div v-if="showCloze" class="cloze-section">
              <div class="feedback" v-if="showFeedback">
                <p
                  :style="{
                    color:
                      Math.round((correctCount / totalBlanks) * 100) == 100
                        ? 'green'
                        : 'red',
                  }"
                >
                  正确率: {{ correctCount }}/{{ totalBlanks }} ({{
                    Math.round((correctCount / totalBlanks) * 100)
                  }}%)
                </p>
              </div>
              <!-- 单词模式：字母挖空 -->
              <div class="cloze-word">
                <div class="letters-container">
                  <template v-for="(letter, index) in processedLetters">
                    <template v-if="letter.isBlank">
                      <input
                        :key="`input-${index}`"
                        type="text"
                        v-model="userLetterAnswers[index]"
                        class="autoFocus"
                        :class="{
                          'letter-input': true,
                          correct: letter.isChecked && letter.isCorrect,
                          incorrect: letter.isChecked && !letter.isCorrect,
                        }"
                        @click.stop
                        @input="handleLetterInput(index, $event)"
                        maxlength="1"
                        size="1"
                        style="padding: 0"
                      />
                    </template>
                    <template v-else>
                      <span :key="`char-${index}`" class="fixed-letter">{{
                        letter.char
                      }}</span>
                    </template>
                  </template>
                </div>
              </div>
            </div>

            <div v-if="showSpell" class="game-container">
              <div
                v-if="isAwareness"
                style="
                  text-align: center;
                  cursor: pointer;
                  color: gold;
                  font-size: 1.5em;
                  min-height: 1.5em;
                  margin: 0.2em 0;
                "
                title="点击隐藏/显示音标"
                @click.stop="awarenessShowPhonetic = !awarenessShowPhonetic"
              >
                <span v-show="awarenessShowPhonetic">{{
                  studyWordList[wordIndex - 1].pronunciation
                }}</span>
              </div>
              <div v-if="showGame" class="spelling-area">
                <div
                  class="current-spelling"
                  :class="{ 'is-correct': isCorrect }"
                >
                  <div
                    v-for="(letter, index) in currentSpelling"
                    :key="index"
                    class="spelled-letter"
                    :title="letter === ' ' ? '空格' : ''"
                    @click.stop="!isCorrect && removeFromSpelling(index)"
                  >
                    {{ letter === " " ? "␣" : letter }}
                  </div>
                </div>
                <div
                  v-if="currentSpelling.length === originalItems.length"
                  :class="{
                    'correct-message': isCorrect,
                    'error-message': !isCorrect,
                  }"
                >
                  <i
                    class="fas"
                    :class="isCorrect ? 'fa-check-circle' : 'fa-times-circle'"
                  ></i>
                  {{ isCorrect ? "拼写正确！" : "拼写错误！" }}
                </div>
                <div class="shuffled-items">
                  <button
                    v-for="(item, index) in shuffledItems"
                    :key="index"
                    @click.stop="addToSpelling(item)"
                    :disabled="!item || isCorrect"
                    class="letter-btn"
                    :title="item === ' ' ? '空格' : ''"
                  >
                    {{ item === " " ? "␣" : item }}
                  </button>
                </div>
              </div>
            </div>

            <div
              style="
                margin: 0 auto;
                color: gray;
                padding: 8px 0px;
                font-size: 1.18em;
                display: flex;
                flex-direction: column;
                gap: 6px;
              "
              v-if="(showRead || showCloze || showDic || showSpell) && isMobile"
            >
              <button
                @click.stop="onTransO = !onTransO"
                style="
                  text-align: center;
                  display: block;
                  border: 0;
                  background-color: darkslategrey;
                "
                :style="{
                  color: onTransO ? 'cyan' : 'darkslategrey',
                }"
              >
                {{ studyWordList[wordIndex - 1].word }}
              </button>
              <button
                @click.stop="onTransT = !onTransT"
                style="
                  text-align: center;
                  display: block;
                  border: 0;
                  background-color: darkslategrey;
                "
                :style="{
                  color: onTransT ? 'cyan' : 'darkslategrey',
                }"
              >
                {{ studyWordList[wordIndex - 1].partOfSpeech }}
              </button>
            </div>
            <p
              v-if="showRead"
              style="display: flex; justify-content: center; text-align: center"
            >
              <button
                v-if="canRecording"
                class="action"
                @click.stop="recording"
                :title="$t('repeater.recording')"
              >
                <i
                  style="font-size: 1.88em"
                  :style="{
                    color: isRecording ? 'red' : 'springgreen',
                  }"
                  class="material-icons"
                  >mic</i
                >
              </button>
              <button
                v-if="!canRecording"
                class="action"
                @click.stop="handleConfirm(2)"
                :title="$t('repeater.cannotRecording')"
              >
                <i
                  style="font-size: 1.88em; color: green"
                  class="material-icons"
                  >mic_off</i
                >
              </button>
              <button
                :disabled="isSetting || isRecording || !audioUrl"
                class="action"
                @click.stop="playRecording"
                :title="$t('repeater.playRecording')"
              >
                <i
                  style="font-size: 1.88em"
                  :style="{
                    color:
                      !isRecording && audioUrl && !onRecPlay
                        ? 'springgreen'
                        : onRecPlay
                        ? 'red'
                        : 'grey',
                  }"
                  class="material-icons"
                  >campaign</i
                >
              </button>
            </p>

            <div v-if="showSelect" class="clz-vocabulary-test">
              <div class="clz-test-container allow-select" @click.stop>
                <div class="clz-header" style="justify-content: right">
                  <span>
                    <input type="checkbox" v-model="showCToE" />
                    将单词作为选项
                  </span>
                </div>
                <div v-if="!showCToE">
                  <div class="clz-word-display">
                    <h3
                      v-if="!clzIsAnswered"
                      @touchmove.stop
                      style="overflow-x: auto; white-space: nowrap"
                    >
                      {{ clzCurrentWord.word }}
                    </h3>
                    <h3
                      v-if="clzIsAnswered"
                      @touchmove.stop
                      style="overflow-x: auto; white-space: nowrap"
                    >
                      {{ clzCurrentWord.word }}&nbsp;&nbsp;{{
                        clzCurrentWord.partOfSpeech
                      }}
                    </h3>
                  </div>
                  <div
                    class="clz-options"
                    style="height: 35vh; justify-content: space-around"
                  >
                    <div
                      v-for="(option, index) in clzOptions"
                      :key="index"
                      class="clz-option"
                      :class="{
                        'clz-correct':
                          clzIsAnswered &&
                          option.partOfSpeech === clzCorrectAnswer,
                        'clz-incorrect':
                          clzIsAnswered &&
                          clzSelectedOption === option.partOfSpeech &&
                          option.partOfSpeech !== clzCorrectAnswer,
                        'clz-disabled': clzIsAnswered,
                      }"
                      style="padding: 0; display: flex"
                    >
                      <span
                        style="
                          color: blue;
                          text-align: left;
                          cursor: help;
                          padding: 1em 0 1em 0.5em;
                          max-width: 70%;
                        "
                        @click.stop="readOption(1, option.partOfSpeech)"
                      >
                        {{
                          index == 0
                            ? "A."
                            : index == 1
                            ? "B."
                            : index == 2
                            ? "C."
                            : index == 3
                            ? "D."
                            : "E."
                        }}&nbsp;{{ option.partOfSpeech }}
                      </span>
                      <span
                        @click.stop="clzHandleSelect(option.partOfSpeech)"
                        style="flex-grow: 1; color: #f8f9fa; padding: 1em 0"
                      >
                        .</span
                      >
                      <span
                        @click.stop="readOption(0, option.word)"
                        class="clz-original-word"
                        style="cursor: help; padding: 1em 0.5em 1em 0"
                        v-if="clzIsAnswered && option.word"
                        >{{ option.word }}
                      </span>
                    </div>
                  </div>
                </div>
                <div v-if="showCToE">
                  <div class="clz-word-display">
                    <h3
                      v-if="!clzIsAnswered"
                      @touchmove.stop
                      style="overflow-x: auto; white-space: nowrap"
                    >
                      {{ clzCurrentWord.partOfSpeech }}
                    </h3>
                    <h3
                      v-if="clzIsAnswered"
                      @touchmove.stop
                      style="overflow-x: auto; white-space: nowrap"
                    >
                      {{ clzCurrentWord.word }}&nbsp;&nbsp;{{
                        clzCurrentWord.partOfSpeech
                      }}
                    </h3>
                  </div>
                  <div
                    class="clz-options"
                    style="height: 35vh; justify-content: space-around"
                  >
                    <div
                      v-for="(option, index) in clzOptions"
                      :key="index"
                      class="clz-option"
                      :class="{
                        'clz-correct':
                          clzIsAnswered && option.word === clzCorrectAnswer,
                        'clz-incorrect':
                          clzIsAnswered &&
                          clzSelectedOption === option.word &&
                          option.word !== clzCorrectAnswer,
                        'clz-disabled': clzIsAnswered,
                      }"
                      style="padding: 0; display: flex"
                    >
                      <span
                        style="
                          color: blue;
                          text-align: left;
                          cursor: help;
                          padding: 1em 0 1em 0.5em;
                          max-width: 70%;
                        "
                        @click.stop="readOption(0, option.word)"
                      >
                        {{
                          index == 0
                            ? "A."
                            : index == 1
                            ? "B."
                            : index == 2
                            ? "C."
                            : index == 3
                            ? "D."
                            : "E."
                        }}&nbsp;{{ option.word }}</span
                      >
                      <span
                        @click.stop="clzHandleSelect(option.word)"
                        style="flex-grow: 1; color: #f8f9fa; padding: 1em 0"
                      >
                        .</span
                      >
                      <span
                        @click.stop="readOption(1, option.partOfSpeech)"
                        class="clz-original-meaning"
                        style="cursor: help; padding: 1em 0.5em 1em 0"
                        v-if="clzIsAnswered && option.partOfSpeech"
                        >{{ option.partOfSpeech }}
                      </span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div
            v-if="isAwareness"
            @click="click"
            style="
              display: flex;
              flex-direction: column;
              align-items: center;
              gap: 0.4em;
              padding: 0.4em 0;
            "
          >
            <div style="color: #f8f9fa; font-size: 1.1rem">
              进度：{{ awarenessStep }}/4 ｜ 今日已完成
              {{ awarenessTodayCount }}/{{ dailyNewWordCount }} ｜ 剩余
              {{ studyWordList.length }} 个
            </div>
            <button
              class="action"
              name="buttons"
              @click.stop="editWord = true"
              style="font-size: 1rem; color: springgreen; padding: 0.5em"
            >
              编辑
            </button>
            <template v-if="awarenessResultMsg">
              <div
                :style="{
                  color: awarenessResultCorrect ? 'springgreen' : 'red',
                  fontSize: '0.9rem',
                }"
              >
                {{ awarenessResultMsg }}
              </div>
              <button
                class="action"
                name="buttons"
                @click.stop="awarenessResultNext()"
                :style="
                  answerLocked
                    ? 'font-size: 1.4rem; color: gray; cursor: not-allowed'
                    : 'font-size: 1.4rem; color: springgreen'
                "
              >
                下一词
              </button>
            </template>
            <button
              v-if="awarenessStep < 4"
              class="action"
              name="buttons"
              @click.stop="awarenessNextStep()"
              style="font-size: 1.4rem; color: springgreen"
            >
              下一步
            </button>
          </div>
          <p
            v-if="!isAwareness"
            style="
              display: flex;
              justify-content: space-around;
              text-align: center;
              align-items: center;
            "
          >
            <span
              style="
                color: white;
                font-size: 2rem;
                width: 1.5em;
                text-align: center;
              "
              @click.stop="toLastWord"
            >
              &#8249;
            </span>
            <span>
              <button
                v-if="showMedia"
                class="action"
                name="buttons"
                @click.stop="
                  toNext = true;
                  toMedia = true;
                "
              >
                <i
                  style="font-size: 1.5em; color: springgreen"
                  :style="{ color: mediaAvailable ? 'springgreen' : 'green' }"
                  class="material-icons"
                  >perm_media</i
                >
              </button>
              <button class="action" name="buttons" @click.stop="playAll">
                <i
                  style="font-size: 1.5em"
                  :style="{
                    color: readCount == 0 ? 'springgreen' : 'red',
                  }"
                  class="material-icons"
                  >volume_up</i
                >
              </button>
              <button
                class="action"
                name="buttons"
                @click.stop="editWord = true"
              >
                <i
                  style="font-size: 1.5em"
                  :style="{
                    color: !editWord ? 'springgreen' : 'red',
                  }"
                  class="material-icons"
                  >drive_file_rename_outline</i
                >
              </button>

              <button
                class="action"
                name="buttons"
                @click.stop="
                  editWord = false;
                  newWord = '';
                  cleanUp();
                  insertWord = true;
                "
              >
                <i
                  style="font-size: 1.5em"
                  :style="{
                    color: !editWord ? 'springgreen' : 'red',
                  }"
                  class="material-icons"
                  >alt_route</i
                >
              </button>

              <button
                class="action"
                name="buttons"
                @click.stop="handleConfirm(1)"
              >
                <i
                  style="font-size: 1.5em; color: springgreen"
                  class="material-icons"
                  >delete</i
                >
              </button>
              <button
                class="action"
                name="buttons"
                @click.stop="switchReadAll()"
              >
                <i
                  style="font-size: 1.5em; color: springgreen"
                  class="material-icons"
                  >settings_applications</i
                >
              </button>
            </span>
            <span
              style="
                color: white;
                font-size: 2rem;
                width: 1.5em;
                text-align: center;
              "
              @click.stop="toNextWord"
            >
              &#8250;
            </span>
          </p>

          <div
            @mousedown.self="startDrag"
            @mouseup.self="endDrag"
            @touchstart.self="startTouch"
            @touchend.self="endTouch"
            style="flex-grow: 1; text-align: center; font-size: 1.2em"
          >
            <button
              v-if="
                !isUser2 &&
                Number(studyWordList[wordIndex - 1].user1.split(',')[1]) == 1
              "
              class="action"
              name="buttons"
              @click.stop="
                studyWordList[wordIndex - 1].user1 =
                  studyWordList[wordIndex - 1].user1.split(',')[0] +
                  ',0,' +
                  studyWordList[wordIndex - 1].user1.split(',')[2]
              "
            >
              <i style="font-size: 1.5em; color: yellow" class="material-icons"
                >star</i
              >
            </button>
            <button
              v-if="
                isUser2 &&
                Number(studyWordList[wordIndex - 1].user2.split(',')[1]) == 1
              "
              class="action"
              name="buttons"
              @click.stop="
                studyWordList[wordIndex - 1].user2 =
                  studyWordList[wordIndex - 1].user2.split(',')[0] +
                  ',0,' +
                  studyWordList[wordIndex - 1].user2.split(',')[2]
              "
            >
              <i style="font-size: 1.5em; color: yellow" class="material-icons"
                >star</i
              >
            </button>

            <button
              v-if="
                !isUser2 &&
                Number(studyWordList[wordIndex - 1].user1.split(',')[1]) == 0
              "
              class="action"
              name="buttons"
              @click.stop="
                studyWordList[wordIndex - 1].user1 =
                  studyWordList[wordIndex - 1].user1.split(',')[0] +
                  ',1,' +
                  studyWordList[wordIndex - 1].user1.split(',')[2]
              "
            >
              <i
                style="font-size: 1.5em; color: springgreen"
                class="material-icons"
                >star_outline</i
              >
            </button>

            <button
              v-if="
                isUser2 &&
                Number(studyWordList[wordIndex - 1].user2.split(',')[1]) == 0
              "
              class="action"
              name="buttons"
              @click.stop="
                studyWordList[wordIndex - 1].user2 =
                  studyWordList[wordIndex - 1].user2.split(',')[0] +
                  ',1,' +
                  studyWordList[wordIndex - 1].user2.split(',')[2]
              "
            >
              <i
                style="font-size: 1.5em; color: springgreen"
                class="material-icons"
                >star_outline</i
              >
            </button>
          </div>

          <p
            v-if="!isAwareness"
            @touchmove.stop.passive
            style="display: flex; overflow-x: auto; justify-content: center"
          >
            <button
              class="action"
              name="buttons"
              @click.stop="
                switchShow();
                showGeneral = true;
              "
            >
              <i
                style="font-size: 1.2rem"
                :style="{
                  color: !showGeneral ? 'springgreen' : 'red',
                }"
                class="material-icons"
                >词卡</i
              >
            </button>
            <button class="action" name="buttons" @click.stop="testPhonics">
              <i
                style="font-size: 1.2rem"
                :style="{
                  color: !showPhonics ? 'springgreen' : 'red',
                }"
                class="material-icons"
                >拼读</i
              >
            </button>
            <button
              class="action"
              name="buttons"
              @click.stop="
                switchShow();
                showRead = true;
              "
            >
              <i
                style="font-size: 1.2rem"
                :style="{
                  color: !showRead ? 'springgreen' : 'red',
                }"
                class="material-icons"
                >纠音</i
              >
            </button>
            <button
              class="action"
              name="buttons"
              @click.stop="
                switchShow();
                showSpell = true;
                splitInput();
              "
            >
              <i
                style="font-size: 1.2rem"
                :style="{
                  color: !showSpell ? 'springgreen' : 'red',
                }"
                class="material-icons"
                >排序</i
              >
            </button>

            <button
              class="action"
              name="buttons"
              @click.stop="
                switchShow();
                showCloze = true;
              "
            >
              <i
                style="font-size: 1.2rem"
                :style="{
                  color: !showCloze ? 'springgreen' : 'red',
                }"
                class="material-icons"
                >填空</i
              >
            </button>

            <button
              class="action"
              name="buttons"
              @click.stop="
                switchShow();
                showSelect = true;
                clzGenerateOptions();
              "
            >
              <i
                style="font-size: 1.2rem"
                :style="{
                  color: !showSelect ? 'springgreen' : 'red',
                }"
                class="material-icons"
                >选择</i
              >
            </button>

            <button class="action" name="buttons" @click.stop="toDic">
              <i
                style="font-size: 1.2rem"
                :style="{
                  color: !showDic ? 'springgreen' : 'red',
                }"
                class="material-icons"
                >听写</i
              >
            </button>
          </p>
        </div>
      </div>
    </div>
    <div
      v-if="isSetting"
      class="setting-box-backdrop"
      @click="onSetting()"
    ></div>
    <div class="settingBoxContainer" v-if="isSetting" style="top: 4.2em">
      <div class="settingBox" @touchmove.stop.passive>
        <p style="text-align: justify; text-align-last: left; color: white">
          {{ $t("repeater.note1") }}
        </p>
        <hr style="border: none; border-top: 1px solid black; height: 0" />
        <div :style="{ width: isMobile ? '100%' : '70%' }">
          <p>
            <span style="color: white">{{ $t("repeater.ttsConfig") }} </span>
            <span style="color: white">
              (<input type="checkbox" v-model="isAutoDetectLang" />
              {{ $t("repeater.autoDetect") }}
              )
            </span>
          </p>
          <div
            style="
              display: flex;
              flex-direction: row;
              align-items: center;
              width: 100%;
            "
          >
            <span style="margin-left: 1em; color: white" class="subject">
              单词所用语言：
            </span>
            <input
              :disabled="isAutoDetectLang"
              :style="{
                width: isMobile ? '7em' : '8em',
              }"
              class="input input--repeater"
              type="text"
              :placeholder="langInOriginLinedefault"
              v-model="langInOriginLine"
            />
          </div>

          <div
            style="
              display: flex;
              flex-direction: row;
              align-items: center;
              width: 100%;
            "
          >
            <span style="margin-left: 1em; color: white" class="subject">
              释义所用语言：
            </span>
            <input
              :disabled="isAutoDetectLang"
              :style="{
                width: isMobile ? '7em' : '8em',
              }"
              class="input input--repeater"
              type="text"
              :placeholder="zh - CN"
              v-model="langInTransLine"
            />
          </div>

          <div style="color: white">
            <p style="margin-bottom: 0">
              <input
                :disabled="!hasSpeechSynthesis"
                style="margin-left: 1em"
                type="radio"
                value="Yes"
                v-model="isSystemTTS"
              />
              <span
                :style="{
                  color: hasSpeechSynthesis ? 'white' : '#bbbaba',
                }"
                >{{ $t("repeater.systemTTS") }}</span
              >
            </p>

            <p
              v-if="!hasSpeechSynthesis"
              style="color: red; margin-left: 2rem; font-size: 0.8em"
            >
              {{ $t("repeater.speechsynthesisAlert") }}
            </p>

            <p
              style="margin: 0.5em 0 1em 2rem; font-size: 0.8em"
              :style="{
                color: isSystemTTS == 'Yes' ? 'white' : '#bbbaba',
              }"
            >
              {{ $t("repeater.SystemTTSnote") }}
            </p>

            <div
              style="
                display: flex;
                flex-direction: row;
                align-items: center;
                width: 100%;
              "
            >
              <span
                :style="{
                  color:
                    isSystemTTS == 'No' || !hasSpeechSynthesis
                      ? '#bbbaba'
                      : 'white',
                }"
                style="margin-left: 2em"
                class="subject"
              >
                单词朗读嗓音{{
                  $t("repeater.voiceO", {
                    totalvoicesO: totalReadersO,
                  })
                }}
              </span>
              <input
                :disabled="isSystemTTS == 'No' || !hasSpeechSynthesis"
                class="input input--repeater"
                type="number"
                v-model.number.lazy="readerO"
                :style="{
                  width: isMobile ? '5.5em' : '6.5em',
                }"
              />
              <button
                :disabled="isSystemTTS == 'No' || !hasSpeechSynthesis"
                class="action"
                style="height: 1.5em"
                @click.stop="
                  readContent = studyWordList[wordIndex - 1].word
                    ? studyWordList[wordIndex - 1].word
                    : 'empty';
                  readPart(0);
                "
                :title="$t('repeater.testTTSVoice')"
              >
                <i
                  :style="{
                    color: isSystemTTS == 'No' ? '#bbbaba' : 'blue',
                  }"
                  style="width: 1em; padding: 0; margin: 0"
                  class="material-icons"
                  >play_circle_outline</i
                >
              </button>
            </div>

            <div
              style="
                display: flex;
                flex-direction: row;
                align-items: center;
                width: 100%;
              "
            >
              <span
                :style="{
                  color:
                    isSystemTTS == 'No' || !hasSpeechSynthesis
                      ? '#bbbaba'
                      : 'white',
                }"
                style="margin-left: 2em"
                class="subject"
              >
                释义朗读嗓音：{{
                  $t("repeater.voice", {
                    totalvoices: totalReaders,
                  })
                }}
              </span>
              <input
                :disabled="isSystemTTS == 'No' || !hasSpeechSynthesis"
                class="input input--repeater"
                type="number"
                v-model.number.lazy="reader"
                :style="{
                  width: isMobile ? '5.5em' : '6.5em',
                }"
              />
              <button
                :disabled="isSystemTTS == 'No' || !hasSpeechSynthesis"
                class="action"
                style="height: 1.5em"
                @click.stop="
                  readContent = studyWordList[wordIndex - 1].partOfSpeech
                    ? studyWordList[wordIndex - 1].partOfSpeech
                    : 'empty';
                  readPart(1);
                "
                :title="$t('repeater.testTTSVoice')"
              >
                <i
                  :style="{
                    color: isSystemTTS == 'No' ? '#bbbaba' : 'blue',
                  }"
                  style="width: 1em; padding: 0; margin: 0"
                  class="material-icons"
                  >play_circle_outline</i
                >
              </button>
            </div>

            <p style="margin-bottom: 0">
              <input
                style="margin-left: 1em"
                type="radio"
                value="No"
                v-model="isSystemTTS"
              />
              <span>{{ $t("repeater.notSystemTTS") }}</span>
              <button
                :disabled="isSystemTTS == 'Yes'"
                class="action"
                @click="resetTTSurl"
                :title="$t('repeater.resetTTSurl')"
              >
                <i
                  style="font-size: 1.2em"
                  :style="{
                    color: isSystemTTS == 'Yes' ? '#bbbaba' : 'blue',
                  }"
                  class="material-icons"
                  >settings_backup_restore</i
                >
              </button>
            </p>
            <div
              :style="{
                color: isSystemTTS == 'No' ? 'white' : '#bbbaba',
              }"
            >
              <span style="margin: 0px 0px 0.5em 2em">{{
                $t("repeater.origin")
              }}</span>
              <p style="margin: 0 0 4px 0">
                <input
                  style="
                    margin: 0 0 0.5em 2em;
                    width: calc(100% - 5em);
                    text-align: left;
                  "
                  :disabled="isSystemTTS == 'Yes'"
                  class="input input--repeater"
                  type="text"
                  v-model.lazy="TTSurlO"
                />
                <button
                  :disabled="isSystemTTS == 'Yes'"
                  class="action"
                  @click="
                    readContent = studyWordList[wordIndex - 1].word
                      ? studyWordList[wordIndex - 1].word
                      : 'empty';
                    readPart(0);
                  "
                  :title="$t('repeater.testUrl')"
                >
                  <i
                    style="font-size: 1.2em"
                    :style="{
                      color: isSystemTTS == 'Yes' ? '#bbbaba' : 'blue',
                    }"
                    class="material-icons"
                    >play_circle_outline</i
                  >
                </button>
              </p>

              <span style="margin: 0px 0px 0.5em 2em">{{
                $t("repeater.trans")
              }}</span>
              <p style="margin: 0 0 4px 0">
                <input
                  style="
                    margin: 0 0 0.5em 2em;
                    width: calc(100% - 5em);
                    text-align: left;
                  "
                  :disabled="isSystemTTS == 'Yes'"
                  class="input input--repeater"
                  type="text"
                  v-model.lazy="TTSurl"
                />
                <button
                  :disabled="isSystemTTS == 'Yes'"
                  class="action"
                  @click="
                    readContent = studyWordList[wordIndex - 1].partOfSpeech
                      ? studyWordList[wordIndex - 1].partOfSpeech
                      : 'empty';
                    readPart(1);
                  "
                  :title="$t('repeater.testUrl')"
                >
                  <i
                    style="font-size: 1.2em"
                    :style="{
                      color: isSystemTTS == 'Yes' ? '#bbbaba' : 'blue',
                    }"
                    class="material-icons"
                    >play_circle_outline</i
                  >
                </button>
              </p>
            </div>

            <p
              style="
                margin: 0 0 1em 2rem;
                text-align: justify;
                text-align-last: left;
                word-wrap: break-word;
                overflow-wrap: break-word;
                word-break: break-all;
                font-size: 0.8em;
              "
              :style="{
                color: isSystemTTS == 'No' ? 'white' : '#bbbaba',
              }"
            >
              {{
                $t("repeater.notSystemTTSnote", {
                  key1: key1,
                })
              }}
              &nbsp;&nbsp;&nbsp;

              <button
                class="action"
                @click="showTTSSetting"
                :title="$t('repeater.help')"
              >
                <i
                  style="padding: 0; font-size: 1.2em"
                  :style="{
                    color: isSystemTTS == 'Yes' ? '#bbbaba' : 'blue',
                  }"
                  class="material-icons"
                  >help</i
                >
              </button>
            </p>
          </div>
        </div>
        <p style="align-items: center">
          <span style="margin-left: 1em; color: white" class="subject">
            原文朗读速度：
          </span>
          <input
            class="input input--repeater"
            type="number"
            v-model.number.lazy="speedOfOrigin"
          />
        </p>
        <p style="align-items: center">
          <span style="margin-left: 1em; color: white" class="subject">
            {{ $t("repeater.speedOfUttering") }}
          </span>
          <input
            class="input input--repeater"
            type="number"
            v-model.number.lazy="speedOfUtter"
          />
        </p>

        <hr style="border: none; border-top: 1px solid black; height: 0" />

        <p style="text-align: justify; text-align-last: left; color: white">
          <input type="checkbox" v-model="typingSound" />
          输入时开启键盘音效
        </p>
        <hr style="border: none; border-top: 1px solid black; height: 0" />
        <span style="margin-bottom: 0; color: white; align-items: center">
          <p
            style="
              display: flex;
              flex-direction: row;
              text-align: justify;
              text-align-last: left;
              margin-bottom: 0;
              align-items: center;
            "
          >
            {{ $t("repeater.transUrl") }}
            <button
              class="action"
              @click="testTransUrl"
              :title="$t('repeater.testUrl')"
            >
              <i style="font-size: 1.2em; color: blue" class="material-icons"
                >play_circle_outline</i
              >
            </button>
          </p>
          <p style="margin: 0">
            <input
              style="flex-grow: 1; text-align: left; width: 100%"
              class="input input--repeater"
              type="text"
              v-model.lazy="transUrl"
            />
          </p>

          <p
            style="
              margin: 0 0 1em 0;
              text-align: justify;
              text-align-last: left;
              word-wrap: break-word;
              overflow-wrap: break-word;
              word-break: break-all;
              font-size: 0.8em;
              color: white;
            "
          >
            {{ $t("repeater.transUrlNote") }}
          </p>
        </span>
        <span>
          <p
            style="
              display: flex;
              flex-direction: row;
              text-align: justify;
              text-align-last: left;
              margin-bottom: 0;
              color: white;
              align-items: center;
            "
          >
            {{ $t("repeater.translator0") }}
            <button
              class="action"
              name="buttons"
              @click="resetTranslatorurl"
              :title="$t('repeater.resetTTSurl')"
            >
              <i style="color: blue; font-size: 1.2em" class="material-icons"
                >settings_backup_restore</i
              >
            </button>
            <button
              class="action"
              @click="testTranslatorUrl"
              :title="$t('repeater.testUrl')"
            >
              <i style="font-size: 1.2em; color: blue" class="material-icons"
                >play_circle_outline</i
              >
            </button>
            <button
              class="action"
              name="buttons"
              @click="alertTranslatorUrl1"
              :title="$t('repeater.help')"
            >
              <i style="color: blue; font-size: 1.2em" class="material-icons"
                >help</i
              >
            </button>
          </p>
          <p style="margin-top: 0">
            <input
              style="flex-grow: 1; text-align: left; width: 100%"
              class="input input--repeater"
              type="text"
              v-model.lazy="translatorUrl"
            />
          </p>
        </span>
        <hr style="border: none; border-top: 1px solid black; height: 0" />

        <p>PDJ一生词表备份和还原</p>
        <!-- 保存单词表 -->
        <div class="setting-item">
          <label>备份单词表到本地：</label>
          <button @click="saveToLocal" class="data-btn save-btn">
            导出单词表(TXT)
          </button>
        </div>
        <div class="setting-item">
          <label>从本地备份文件恢复单词表：</label>
          <div class="upload-wrap" style="text-align: center">
            <input
              type="file"
              accept=".txt"
              @change="readBackUp"
              id="errorBookUpload"
              class="upload-input"
            />
            <label for="errorBookUpload" class="upload-btn"
              >选择备份文件(TXT)</label
            >
          </div>
          <p class="setting-tip">
            上传本地单词表TXT文件。导入后将覆盖服务器上的!PDJ/user-{{
              user.username
            }}/PDJ-WordList.txt文件，如必要，请提前备份。
          </p>
        </div>
        <div class="setting-item">
          <label>清空单词表：</label>
          <div class="upload-wrap" style="text-align: center">
            <label
              class="upload-btn"
              @click.stop="clearAll"
              style="background: red"
              >清空</label
            >
          </div>
          <p class="setting-tip">
            此操作将直接清空服务器上的!PDJ/user-{{
              user.username
            }}/PDJ-WordList.txt文件，请谨慎操作。如必要，请提前备份。
          </p>
        </div>

        <hr style="border: none; border-top: 1px solid black; height: 0" />

        <div style="color: white">
          <p style="color: blue; font-weight: bold">导出当前词表单词</p>
          <p style="margin: 0 0 0.6em 0">
            当前词表共
            <span style="color: springgreen; font-weight: bold">{{
              exportCurrentList.length
            }}</span>
            词。勾选需要导出的项目，导出为 TXT 文件，各项之间用 ||
            分隔，每行一个单词。
          </p>
          <div
            style="
              display: flex;
              flex-wrap: wrap;
              gap: 0.5em 1.2em;
              margin: 0.4em 0 0.8em 0;
            "
          >
            <label
              v-for="f in exportWordFields"
              :key="f.key"
              style="display: inline-flex; align-items: center; gap: 0.35em"
            >
              <input type="checkbox" v-model="f.checked" />
              <span>{{ f.label }}</span>
            </label>
          </div>
          <div style="margin: 0.4em 0 0.6em 0">
            <button class="data-btn save-btn" @click="exportCurrentWordList">
              确定并下载
            </button>
          </div>
        </div>

        <hr style="border: none; border-top: 1px solid black; height: 0" />

        <div style="color: white">
          <p style="color: blue; font-weight: bold; padding-top: 2em">
            {{ $t("repeater.updatesandComments") }}
          </p>
          <p>
            {{ $t("repeater.github") }}
            <a
              href="https://github.com/niubility000/PDJ-Media-Repeater"
              target="_blank"
              style="color: blue"
            >
              https://github.com/niubility000/PDJ-Media-Repeater</a
            >
          </p>
          <p>
            {{ $t("repeater.youdao") }}
            <a
              href="https://note.youdao.com/s/MI81scdr"
              target="_blank"
              style="color: blue"
            >
              https://note.youdao.com/s/MI81scdr</a
            >
          </p>
          <p>
            {{ $t("repeater.baiduyun") }}
            <a
              href="https://pan.baidu.com/s/1EMm3C3rcWnqqxutBV9W0Mw?pwd=s0wa"
              target="_blank"
              style="color: blue"
            >
              Baidu NetDisk</a
            >
          </p>
        </div>
      </div>
    </div>
    <div
      v-if="showUsage"
      class="setting-box-backdrop"
      @click="showUsage = false"
    ></div>
    <div class="settingBoxContainer" v-if="showUsage" style="top: 4.2em">
      <div class="settingBox" @touchmove.stop.passive>
        <p style="text-align: right; margin-top: 0; font-size: 1.25em">
          <button
            class="action"
            name="buttons"
            style="color: yellow"
            @click.stop="showUsage = false"
          >
            关闭
          </button>
        </p>
        <p style="text-align: justify; text-align-last: left; color: white">
          "PDJ一生词表"的设计目的是将用户学过的所有单词放到同一单词本中(PDJ-wordlist.txt)，以便不断复习。每个单词的释义、助记&笔记(用于填写助记法和各类笔记)、固定搭配、图片、音视频等属性都可由用户修改，以方便使用。
        </p>
        <p style="text-align: justify; text-align-last: left; color: white">
          1.
          此单词本初始值为空。请先使用添加新词功能添加单词（逐词或批量添加。批量添加可从内置词表中添加，也可自定义添加）。添加的新词掌握程度为0。
        </p>
        <p style="text-align: justify; text-align-last: left; color: white">
          2. 请在 词表设置
          中通过指定分类来选择要学习的词表范围，并设置每日新词学习个数等。
        </p>
        <p style="text-align: justify; text-align-last: left; color: white">
          3.
          每日任务：可先进行新词学习，再进行旧词复习。(也可关闭新词学习功能，直接在旧词复习板块通过以练带学来掌握新词，巩固旧词。)
        </p>
        <p
          style="
            text-align: justify;
            text-align-last: left;
            color: white;
            padding-left: 1.2em;
          "
        >
          在新词学习中，将对新词(掌握程度为0)进行自然拼读练习(由ai生成。若不准，可自行编辑)和词意记忆(主要是通过构词法或自己编写的助记法)。在旧词复习时，答错的词将自动朗读单词和释义，并会在之后重测。同时，当日答错的词会在第二日再次重测，这样可以大量反复记忆不会的单词，以达到最佳记忆效果。
        </p>
        <p
          style="
            text-align: justify;
            text-align-last: left;
            color: white;
            padding-left: 1.2em;
          "
        >
          在旧词复习中，将对旧词(掌握程度大于0)按照自定义的记忆曲线进行复习测验(测验通过后掌握程度将提升一级，测验失败时掌握程度将降为1级(若选中了"停用新词学习"则降为0级新词))。旧词复习功能提供了多种复习题型，以进行拼写、发音和翻译练习。每次答错的词将自动加入收藏，并朗读单词和释义，并会在之后重测。同时，当日答错的词会在第二日再次重测，以期达到最佳记忆效果。同时，可定期在单词演练的收藏列表中练习所有错过的单词。
        </p>
        <hr style="border: none; border-top: 1px solid black; height: 0" />
        <p style="text-align: justify; text-align-last: left; color: white">
          关于助记&笔记：好的助记法可以有效减少复习次数，并增强长久记忆效果。助记方法可以使用1.
          '谐音法'，比如yank，可以谐音成"淹客：酒店发大水把客人淹了，就要'猛拽'他们救出来"；2.
          可以和熟词进行比较记忆，比如yank可以和yankee(洋基)一起记忆，'美国佬'的意思。也可和bank一起记，bank是银行，河岸。河岸边的纤夫'猛拽'着船往前走。还可和pull一起记，pull是轻拉，yank是猛拽；3.
          可以用词根词缀法来记忆。然后是精简释义，每层意思只保留一个就行，比如yank的'猛拉，猛拽；美国佬'。'猛拉','猛拽'是一个意思，只记
          '猛拽；美国佬'就行了。当然，对于最常用的单词，直接死记硬背更好，重复次数多了，就记住了。
        </p>
        <p style="text-align: justify; text-align-last: left; color: white">
          注：助记方法如果自己想不出来，可以参考“墨墨背单词”app里的助记法部分，每个词都有网友提供的大量助记法。也可参考刘一男、王易、'老牛速记单词'、刘晓燕(千万别跟她学发音)等老师的助记法讲解，或着'超图解秒记7000英语单词'等图书。当然，也可以问豆包等AI。
        </p>
        <hr style="border: none; border-top: 1px solid black; height: 0" />
        <p style="text-align: justify; text-align-last: left; color: white">
          另一种旧词复习方案：若感觉按照记忆曲线复习太过复杂，后期任务过重，推荐将'掌握程度最高等级'设为2，每日旧词复习至少20个。若所选词表有200词，则10日内可完成一轮复习。然后可'清空当前用户当前词表的掌握程度'，重新再来一轮(可提高每日旧词复习量)。
        </p>
      </div>
    </div>
    <div
      v-if="isInstruction"
      class="setting-box-backdrop"
      @click="closeInstruction()"
    ></div>
    <div class="settingBoxContainer" v-if="isInstruction" style="top: 4.2em">
      <div class="settingBox" @touchmove.stop.passive>
        <p style="text-align: right; margin-top: 0; font-size: 1.25em">
          <button
            class="action"
            name="buttons"
            style="color: yellow"
            @click.stop="closeInstruction"
          >
            关闭
          </button>
        </p>
        <p
          style="
            padding: 0em;
            color: yellow;
            display: flex;
            flex-direction: row;
            align-items: center;
            justify-content: space-between;
          "
        >
          <span
            >选择词表：(总词表共{{ wordList.length }}词，当前选定词表共<span
              style="color: blue; font-size: 1.5em"
              >{{ selectedWordCountBeforeRange }}</span
            >词，已选择<span style="color: blue; font-size: 1.5em">{{
              initSList.length
            }}</span
            >词)</span
          >
        </p>
        <p style="margin-bottom: 0em">
          内置分类选择：留空代表选择全部，多值用空格分隔
        </p>
        <p style="margin-top: 0em">
          <input
            class="input input--repeater"
            type="text"
            style="width: 100%"
            v-model.lazy="filterLevel"
          />
        </p>
        <p
          class="category-chips"
          @touchmove.stop
          style="
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 0.5em;
            margin: 0.5em 0;
          "
        >
          <span style="margin: 0 0 0 1em; color: wheat">可选分类：</span>
          <span
            v-for="(option, idx) in availableLevelOptions"
            :key="idx"
            @click="addFilterOption(option, 2)"
            style="
              cursor: pointer;
              background-color: #4a5568;
              color: white;
              padding: 0.25em 0.75em;
              border-radius: 1em;
              font-size: 0.9em;
              white-space: nowrap;
            "
            :style="{
              backgroundColor: filterLevel.split(' ').includes(option)
                ? 'green'
                : '#4a5568',
            }"
          >
            {{ option }}
          </span>
        </p>
        <p style="margin-bottom: 0em">
          自建分类选择：留空代表选择全部，多值用空格分隔
        </p>
        <p style="margin: 0em">
          <input
            class="input input--repeater"
            style="width: 100%"
            type="text"
            v-model.lazy="requireLevel"
          />
        </p>
        <p
          class="category-chips"
          @touchmove.stop
          style="
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 0.5em;
            margin: 0.5em 0;
          "
        >
          <span
            style="margin: 0 0 0 1em; color: wheat; cursor: pointer"
            @click.stop="openRenameCategoryModal"
            >可选分类：</span
          >
          <span
            v-for="(option, idx) in availableRequireOptions"
            :key="idx"
            @click="addRequireOption(option, 2)"
            style="
              cursor: pointer;
              background-color: #4a5568;
              color: white;
              padding: 0.25em 0.75em;
              border-radius: 1em;
              font-size: 0.9em;
              white-space: nowrap;
            "
            :style="{
              backgroundColor: requireLevel.split(' ').includes(option)
                ? 'green'
                : '#4a5568',
            }"
          >
            {{ option }}
          </span>
        </p>
        <p style="margin-bottom: 0em">
          排除分类选择：留空代表不排除任何单词；命中任一字段（内置分类或自建分类）的单词将被整体排除；多值用空格分隔
        </p>
        <p style="margin: 0em">
          <input
            class="input input--repeater"
            style="width: 100%"
            type="text"
            v-model.lazy="excludeLevel"
          />
        </p>
        <p
          class="category-chips"
          @touchmove.stop
          style="
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 0.5em;
            margin: 0.5em 0;
          "
        >
          <span style="margin: 0 0 0 1em; color: wheat"
            >可选分类（含内置+自建）：</span
          >
          <span
            v-for="(option, idx) in availableExcludeOptions"
            :key="idx"
            @click="addExcludeOption(option)"
            style="
              cursor: pointer;
              background-color: #4a5568;
              color: white;
              padding: 0.25em 0.75em;
              border-radius: 1em;
              font-size: 0.9em;
              white-space: nowrap;
            "
            :style="{
              backgroundColor: excludeLevel.split(' ').includes(option)
                ? 'green'
                : '#4a5568',
            }"
          >
            {{ option }}
          </span>
        </p>
        <p>
          掌握程度：
          <input
            class="input input--repeater"
            type="number"
            min="0"
            max="1000"
            v-model.number.lazy="filterFam1"
          />
          to
          <input
            class="input input--repeater"
            type="number"
            min="0"
            max="1000"
            v-model.number.lazy="filterFam2"
          />
        </p>
        <p>
          单词添加日期范围：在
          <input type="date" v-model="earlyDate1" /> 到<input
            type="date"
            v-model="earlyDate2"
          />
          之间添加的单词&nbsp;&nbsp;
          <button
            class="action"
            style="color: red"
            name="buttons"
            @click.stop="
              earlyDate1 = '';
              earlyDate2 = '';
            "
          >
            重置
          </button>
        </p>
        <p>
          <input type="checkbox" v-model="sequence2" />
          词表逆序 &nbsp;&nbsp;
          <input type="checkbox" v-model="sequence1" />
          词表乱序
        </p>
        <p>
          <input type="checkbox" v-model="wordRangeEnabled" />
          词表分段：从
          <input
            class="input input--repeater"
            type="number"
            min="1"
            style="width: 5em"
            v-model.number.lazy="wordRangeStart"
          />
          到
          <input
            class="input input--repeater"
            type="number"
            min="2"
            style="width: 5em"
            v-model.number.lazy="wordRangeEnd"
          />
          词（若当前选定词表单词量过大，可用此功能逐段学习。）
          <span v-if="wordRangeEnabled && wordRangeInvalid" style="color: red"
            >范围无效</span
          >&nbsp;&nbsp;
          <button
            class="action"
            style="color: red"
            name="buttons"
            @click.stop="
              wordRangeStart = 1;
              wordRangeEnd = 99999;
            "
          >
            重置
          </button>
        </p>
        <p style="color: blue; margin: 0.5em 0 0.3em">学习日志：</p>
        <textarea
          v-model="studyLog"
          rows="5"
          placeholder="在此记录学习历史"
          style="
            width: 100%;
            max-width: 100%;
            box-sizing: border-box;
            display: block;
            resize: vertical;
            min-height: 3em;
            padding: 0.4em;
            text-align: left;
            line-height: 1.4;
            background: white;
            color: black;
            border: 1px solid #888;
            border-radius: 3px;
          "
        ></textarea>
        <hr style="border: none; border-top: 1px solid black; height: 0" />
        <p
          style="
            padding: 0em;
            color: yellow;
            display: flex;
            flex-direction: row;
            align-items: center;
            justify-content: space-between;
          "
        >
          <span>新词学习：</span>
        </p>
        <p>
          每日新词学习个数：
          <input
            class="input input--repeater"
            type="number"
            min="0"
            style="width: 4em"
            v-model.number.lazy="dailyNewWordCount"
          />
        </p>
        <p>
          <input type="checkbox" v-model="disableAwareness" />
          停用新词学习(新词将直接在旧词复习功能中进行学习、巩固。)
        </p>
        <hr style="border: none; border-top: 1px solid black; height: 0" />
        <p
          style="
            padding: 0em;
            color: yellow;
            display: flex;
            flex-direction: row;
            align-items: center;
            justify-content: space-between;
          "
        >
          <span>旧词复习：</span>
        </p>
        <p>
          旧词复习分组单词数：(组内随机打乱出题)
          <input
            class="input input--repeater"
            type="number"
            min="1"
            style="width: 4em"
            v-model.number.lazy="groupNumber"
          />
        </p>
        <p>
          掌握程度最高等级：
          <input
            class="input input--repeater"
            type="number"
            min="0"
            style="width: 4em"
            v-model.number.lazy="maxLevel"
          />
        </p>
        <p style="display: flex; align-items: center">
          旧词复习每级间隔天数(第0级须为0)：
          <input
            class="input input--repeater"
            type="text"
            style="flex-grow: 1"
            v-model.lazy="testInterval"
          />
          <button
            class="action"
            style="color: red; margin-left: 0.5em"
            name="buttons"
            title="恢复默认间隔天数"
            @click.stop="testInterval = generateReviewIntervals(maxLevel)"
          >
            重置
          </button>
        </p>
        <p>
          <input type="checkbox" v-model="readAfterRight" />
          旧词复习中，答对题后朗读单词和释义。
        </p>
        <p>
          <input type="checkbox" v-model="readAfterWrong" />
          旧词复习中，答错题后朗读单词和释义。
        </p>
        <p>
          旧词复习中，单词答错
          <input
            class="input input--repeater"
            type="number"
            min="1"
            style="width: 4em"
            v-model.number.lazy="wrongAddToFav"
          />次后自动加入收藏列表。
        </p>
        <hr style="border: none; border-top: 1px solid black; height: 0" />
        <p
          style="
            padding: 0em;
            color: yellow;
            display: flex;
            flex-direction: row;
            align-items: center;
            justify-content: space-between;
          "
        >
          <span>'旧词复习'题型设置(由易到难)：</span>
        </p>
        <p>纯键盘操作：可使用回车键'提交'和切换到'下一题'。</p>
        <div style="color: white">
          <div
            :style="{
              color: showSelectT ? 'darkgray' : 'white',
            }"
          >
            <div style="color: white; display: flex; flex-direction: column">
              <span class="radio-item">
                <input type="radio" v-model="selectedValue" :value="2" />
                题型一：字母排序，看释义拼单词。干扰字符比例：(0为无干扰字符)
                <input
                  class="input input--repeater"
                  :disabled="selectedValue != 2 && selectedValue != 8"
                  type="number"
                  min="0"
                  max="2"
                  step="0.1"
                  style="width: 4em; margin: 0; padding: 0"
                  v-model.lazy.number="moreLetters"
                />
              </span>
              <span class="radio-item">
                <input type="radio" v-model="selectedValue" :value="3" />
                题型二：选择题(根据单词选释义)
              </span>
              <span class="radio-item">
                <input type="radio" v-model="selectedValue" :value="4" />
                题型三：选择题(根据释义选单词)
              </span>
              <span class="radio-item">
                <input type="radio" v-model="selectedValue" :value="7" />
                题型四：单词自测。选择"会"或"不会"进行自测。
                <input
                  type="checkbox"
                  :disabled="selectedValue != 7"
                  v-model="showExampleSenTest"
                />
                显示例句
              </span>
              <span class="radio-item">
                <input type="radio" v-model="selectedValue" :value="6" />
                题型五：快刷列表自测
              </span>
              <span class="radio-item">
                <input type="radio" v-model="selectedValue" :value="8" />
                题型六：字母排序+选择题(选择释义)。干扰字符比例：(0为无干扰字符)
                <input
                  class="input input--repeater"
                  :disabled="selectedValue != 2 && selectedValue != 8"
                  type="number"
                  min="0"
                  max="2"
                  step="0.1"
                  style="width: 4em; margin: 0; padding: 0"
                  v-model.lazy.number="moreLetters"
                />
              </span>
              <span class="radio-item">
                <input type="radio" v-model="selectedValue" :value="5" />
                题型七：听单词默写单词(可同时自行说释义)，可使用键盘，或系统输入法的语音输入、手写输入来进行单词输入。
              </span>
              <span class="radio-item">
                <input type="radio" v-model="selectedValue" :value="1" />
                题型八：看释义默写单词，可使用键盘，或系统输入法的语音输入、手写输入来进行单词输入。
              </span>
            </div>
          </div>
        </div>
        <hr style="border: none; border-top: 1px solid black; height: 0" />
        <p
          style="
            padding: 0em;
            color: yellow;
            display: flex;
            flex-direction: row;
            align-items: center;
            justify-content: space-between;
          "
        >
          <span>'单词演练'词表范围：</span>
        </p>
        <p>已选分类中的所有单词。</p>
        <p>* 若需练习所有错过的单词，可在'单词演练'中选择收藏夹。</p>
        <hr style="border: none; border-top: 1px solid black; height: 0" />
        <p>
          <input type="checkbox" v-model="autoRead" />
          切换单词后自动朗读
        </p>
        <hr style="border: none; border-top: 1px solid black; height: 0" />
        <p>
          重置<span style="color: blue; font-weight: bold">当前用户</span
          >当前词表的掌握程度和收藏状态，以重新学习(请谨慎操作，可提前备份)：
        </p>
        <p style="margin-left: 1em; color: beige">
          掌握程度重置为
          <input
            id="resetMasteryTargetInput"
            class="input input--repeater"
            type="number"
            min="0"
            :max="resetTargetMax"
            step="1"
            style="width: 4em; margin-left: 0.5em"
            v-model.number.lazy="resetMasteryTarget"
          />&nbsp;&nbsp;
          <button
            class="action"
            style="color: red; font-size: 1.1em; margin-left: 1em"
            name="buttons"
            @click.stop="resetAll"
          >
            重置
          </button>
        </p>
      </div>
    </div>

    <!-- 自建分类更名弹窗 -->
    <div
      v-if="showRenameCategoryModal"
      class="rename-category-modal-overlay"
      @click.self="closeRenameCategoryModal"
    >
      <div class="rename-category-modal">
        <h3 style="margin-top: 0; color: springgreen; text-align: center">
          自建分类管理
        </h3>
        <div class="rename-category-tabs">
          <button
            class="rename-category-tab"
            :class="{ active: renameCategoryTab === 1 }"
            @click="renameCategoryTab = 1"
          >
            自建分类更名
          </button>
          <button
            class="rename-category-tab"
            :class="{ active: renameCategoryTab === 2 }"
            @click="renameCategoryTab = 2"
          >
            删除自建分类
          </button>
        </div>
        <template v-if="renameCategoryTab === 1">
          <p style="display: flex; align-items: center">
            <label
              style="
                width: 7em;
                text-align: right;
                margin-right: 0.5em;
                color: white;
              "
              >原自建分类名：</label
            >
            <input
              class="input input--repeater"
              style="flex-grow: 1"
              type="text"
              v-model.lazy="renameOldCategory"
            />
          </p>
          <p style="display: flex; align-items: center">
            <label
              style="
                width: 7em;
                text-align: right;
                margin-right: 0.5em;
                color: white;
              "
              >新自建分类名：</label
            >
            <input
              class="input input--repeater"
              style="flex-grow: 1"
              type="text"
              v-model.lazy="renameNewCategory"
            />
          </p>
          <p style="text-align: right; margin-bottom: 0">
            <button
              class="action"
              name="buttons"
              style="color: springgreen"
              @click="confirmRenameCategory"
            >
              确定
            </button>
            &nbsp;&nbsp;
            <button
              class="action"
              name="buttons"
              style="color: red"
              @click="closeRenameCategoryModal"
            >
              取消
            </button>
          </p>
        </template>
        <template v-else>
          <p style="display: flex; align-items: center">
            <label
              style="
                width: 7em;
                text-align: right;
                margin-right: 0.5em;
                color: white;
              "
              >要删除的分类名：</label
            >
            <input
              class="input input--repeater"
              style="flex-grow: 1"
              type="text"
              v-model.lazy="deleteCategoryName"
            />
          </p>
          <p style="text-align: right; margin-bottom: 0">
            <button
              class="action"
              name="buttons"
              style="color: springgreen"
              @click="confirmDeleteCategory"
            >
              确认
            </button>
            &nbsp;&nbsp;
            <button
              class="action"
              name="buttons"
              style="color: red"
              @click="closeRenameCategoryModal"
            >
              取消
            </button>
          </p>
        </template>
      </div>
    </div>

    <!-- 自然拼读规则(levelMemo)提醒框：固定在左侧，需同时覆盖新词学习与旧词复习 -->
    <div
      v-if="
        showLevelMemoBox && (showPhonics || showTestPhonics || showPhonicsModal)
      "
      class="levelMemoBox"
      :style="{ zIndex: showPhonicsModal ? 3500 : 1008 }"
      @click.stop
      @mousedown.stop
      @mouseup.stop
      @touchstart.stop
      @touchend.stop
    >
      <div class="levelMemoContent">
        <template v-if="levelMemoMatches.length > 0">
          <div
            v-for="(part, idx) in levelMemoMatches"
            :key="idx"
            class="levelMemoPart"
          >
            <span
              v-for="(seg, sIdx) in part.segments"
              :key="sIdx"
              :class="{ levelMemoKey: seg.key }"
              >{{ seg.text }}</span
            >
          </div>
        </template>
        <div v-else style="color: gray">无相关拼读规则</div>
      </div>
      <p style="text-align: right; margin: 0.3em 0 0">
        <button
          class="action"
          name="buttons"
          style="color: springgreen; font-size: 1rem"
          @click.stop="openLevelMemoEditor"
        >
          编辑
        </button>
      </p>
    </div>

    <!-- 自然拼读规则(levelMemo)编辑弹窗 -->
    <div
      v-if="showLevelMemoEditor"
      class="phonics-modal-overlay"
      style="background: rgba(0, 0, 0, 0.85); z-index: 4000"
      @touchmove.stop
    >
      <div
        class="word-card"
        :style="{ width: isMobile ? '95%' : '60%' }"
        style="
          padding: 1em;
          max-height: 85vh;
          display: flex;
          flex-direction: column;
        "
        @click.stop
      >
        <p style="margin: 0 0 0.5em; color: #2d3748; text-align: left">
          编辑自然拼读规则：以空行分段，每段首行用 #字母或字母组合# 标记关键词
        </p>
        <textarea
          v-model="levelMemoDraft"
          rows="14"
          style="
            width: 100%;
            box-sizing: border-box;
            color: blue;
            font-size: 1.1em;
            padding: 0.5em;
            border: none;
            resize: none;
            text-align: left;
            flex-grow: 1;
          "
        ></textarea>
        <p style="text-align: right; margin: 0.5em 0 0">
          <button
            class="action"
            name="buttons"
            style="color: blue"
            @click.stop="openLevelMemoResetConfirm"
          >
            恢复默认
          </button>
          &nbsp;&nbsp;
          <button
            class="action"
            name="buttons"
            :disabled="levelMemoDraft === levelMemo"
            :style="{
              color: levelMemoDraft !== levelMemo ? 'blue' : 'gray',
            }"
            @click.stop="saveLevelMemo"
          >
            保存
          </button>
          &nbsp;&nbsp;
          <button
            class="action"
            name="buttons"
            style="color: blue"
            @click.stop="closeLevelMemoEditor"
          >
            退出
          </button>
        </p>
      </div>
    </div>

    <!-- 自然拼读规则(levelMemo)编辑弹窗退出确认 -->
    <div
      v-if="showLevelMemoExitConfirm"
      class="rename-category-modal-overlay"
      style="z-index: 4100"
    >
      <div class="rename-category-modal">
        <p style="color: white; text-align: center; margin-top: 0">
          有未保存的内容，关闭前是否保存？
        </p>
        <p style="text-align: right; margin-bottom: 0">
          <button
            class="action"
            name="buttons"
            style="color: springgreen"
            @click="saveLevelMemoAndClose"
          >
            保存并退出
          </button>
          &nbsp;&nbsp;
          <button
            class="action"
            name="buttons"
            style="color: red"
            @click="discardLevelMemoAndClose"
          >
            放弃修改
          </button>
          &nbsp;&nbsp;
          <button
            class="action"
            name="buttons"
            style="color: wheat"
            @click="cancelLevelMemoExit"
          >
            取消
          </button>
        </p>
      </div>
    </div>

    <!-- 自然拼读规则(levelMemo)恢复默认确认 -->
    <div
      v-if="showLevelMemoResetConfirm"
      class="rename-category-modal-overlay"
      style="z-index: 4100"
    >
      <div class="rename-category-modal">
        <p style="color: white; text-align: center; margin-top: 0">
          是否将内容恢复为默认自然拼读规则？请提前做好备份。
        </p>
        <p style="text-align: right; margin-bottom: 0">
          <button
            class="action"
            name="buttons"
            style="color: springgreen"
            @click="confirmResetLevelMemo"
          >
            确认
          </button>
          &nbsp;&nbsp;
          <button
            class="action"
            name="buttons"
            style="color: red"
            @click="cancelResetLevelMemo"
          >
            取消
          </button>
        </p>
      </div>
    </div>

    <!-- 旧词复习中拼读练习弹窗 -->
    <div
      v-if="showPhonicsModal"
      class="phonics-modal-overlay"
      @click.self="closePhonicsModal"
      @touchmove.stop.prevent
    >
      <i
        class="material-icons phonics-modal-close"
        @click.stop="closePhonicsModal"
        >close</i
      >
      <div
        v-if="!canGenerate"
        class="word-card phonics-modal-card"
        style="padding: 58px; height: 58%"
        :style="{ width: isMobile ? '100%' : '60%' }"
      >
        <div class="word-title">
          <h2 style="font-size: 3em">
            {{ wordData.word }}
          </h2>
        </div>
        <p style="text-align: center; margin: 0">
          {{ wordData.partOfSpeech }}
        </p>
        <p style="text-align: center; margin: 0">
          无相应自然拼读信息，请重新编辑...
        </p>
      </div>
      <div
        v-else
        class="word-card phonics-modal-card"
        style="padding: 58px; height: 58%"
        :style="{ width: isMobile ? '100%' : '60%' }"
        @click.stop="readWord"
      >
        <div class="word-title">
          <h2 style="font-size: 3em">
            {{ wordData.word }}
          </h2>
        </div>
        <div class="section phonetics-section">
          <div class="phonetics-content">
            <span class="phonetic-item" v-if="wordData.phonetics.uk"
              >英 [{{ wordData.phonetics.uk }}]</span
            >
            <span class="phonetic-item" v-if="wordData.phonetics.us"
              >美 [{{ wordData.phonetics.us }}]</span
            >
          </div>
        </div>
        <p style="text-align: center; margin: 0">
          {{ wordData.partOfSpeech }}
        </p>
        <div class="section syllables-section">
          <div class="syllables-content">
            <span
              v-for="(syllable, sIndex) in wordData.syllables"
              :key="sIndex"
              class="syllable-item"
              @click.stop="readsyllable(syllable.sIndex)"
              :class="{
                highlighted:
                  highlightedIndex !== null && syllable.sIndex == groupI,
              }"
              style="cursor: pointer"
            >
              {{ syllable.text }}
            </span>
            <span
              v-for="(separator, sIndex) in wordData.syllables.length - 1"
              :key="'sep' + sIndex"
              class="syllable-separator"
            >
              <i class="fa fa-minus"></i>
            </span>
          </div>
        </div>
        <div class="section phonemes-section">
          <div class="phonemes-content" style="align-items: center">
            <span
              v-for="(phonics, index) in wordData.phonics"
              :key="'phoneme' + index"
              class="phoneme-item"
              style="background-color: springgreen"
              :class="{ highlighted: highlightedIndex === index }"
              @click.stop="handleItemClick(index, phonics.groupIndex)"
            >
              {{ phonics.phoneme }}
            </span>
          </div>
        </div>
        <div class="section letters-section">
          <div class="letters-content">
            <span
              v-for="(phonics, index) in wordData.phonics"
              :key="'letter' + index"
              class="letter-item"
              :class="{ highlighted: highlightedIndex === index }"
              @click.stop="
                handleItemClick(index, phonics.groupIndex);
                showMemoForLetters(phonics.letters);
              "
            >
              {{ phonics.letters }}
            </span>
          </div>
        </div>
      </div>
    </div>
    <!-- 答题朗读期间锁定全屏点击 -->
    <div v-if="answerLocked" class="answer-lock-overlay"></div>
  </div>
</template>

<script>
import { mapState } from "vuex";
import { files as api } from "@/api";
import url from "@/utils/url";
import { setTimeout } from "core-js";
import { Howl } from "howler";
import localforage from "localforage";
import CryptoJS from "crypto-js";
import wavEncoder from "wav-encoder";
import * as auth from "@/utils/auth";

export default {
  name: "wordreciter",
  data: function () {
    return {
      needSave: false,
      onOffline: Number(window.localStorage.getItem("isOffline")) == 1,
      isFullScreen: false,
      itemName: "",
      suf: "",
      showW: true,
      showMsg: true,
      autoLoop: true,
      playCount: 0,
      maxCount: 3,
      hasMedia: true,
      mediaList: null,
      toNext: true,
      prEarlyDate1: "",
      earlyDate1: "",
      prEarlyDate2: "",
      earlyDate2: "",
      wordRangeStart: 1,
      wordRangeEnd: 99999,
      wordRangeEnabled: false,
      allSet: true,
      selectedMedia: 1,
      showMedia: false,
      toMedia: false,
      totalSelectedList: [],
      wrongAddToFav: 1,
      readAfterRight: false,
      readAfterWrong: true,
      wrongNum: 1,
      groupI: 0,
      roundDone: false,
      testAllList: [],
      testRound: 1,
      sRange: "option5",
      isReview: false,
      groupNumber: 10,
      // 题型五（快刷列表自测）：新词游标指向 testAllList 中尚未取用的起点，
      // carryOverWords 保存上一组带过来的错题对象引用（再次作答时不改掌握程度/收藏），
      // wrongOnlyGroup 表示本组全是上一组错题（没有新词），按钮需常驻直到全答对
      quickNewWordCursor: 0,
      quickCarryOverWords: [],
      quickWrongOnlyGroup: false,
      // 题型五：每个词累计答错次数（{ word, count }，按对象引用跨组累计），
      // 用于按"答错 N 次后收藏"阈值判定收藏；不写入词表文件
      quickWrongCounts: [],
      // 本次旧词复习已完成测试的新词数（错题重测不计，跨组累计）
      testedNewCount: 0,
      // 已计数的词对象引用，防止同一词被多个答题入口或重复作答重复计数
      testedCountedWords: [],
      keyWord: "",
      fromOnline: false,
      wordDataResolver: null,
      wordDataTimeoutTimer: null,
      batchSaveTimer: null,
      settingsSaveTimer: null,
      initQueueTimer: null,
      batchAddSelf: "",
      batchRequire: "",
      batchKeepOrder: true,
      batchSaving: false,
      batchAlertMsg: "",
      // 导出当前词表单词：可选项目（顺序即导出列顺序）
      exportWordFields: [
        { key: "word", label: "单词", field: "word", checked: true },
        {
          key: "partOfSpeech",
          label: "释义",
          field: "partOfSpeech",
          checked: true,
        },
        {
          key: "pronunciation",
          label: "音标",
          field: "pronunciation",
          checked: true,
        },
        {
          key: "syllable",
          label: "拼读拆分",
          field: "syllable",
          checked: true,
        },
        {
          key: "phoneticSplit",
          label: "自然拼读",
          field: "phoneticSplit",
          checked: true,
        },
        {
          key: "wordNote",
          label: "助记&笔记",
          field: "wordNote",
          checked: true,
        },
        { key: "roots", label: "词根词缀", field: "roots", checked: true },
        {
          key: "collocation",
          label: "固定搭配",
          field: "collocation",
          checked: true,
        },
        {
          key: "exampleSentence",
          label: "例句",
          field: "exampleSentence",
          checked: true,
        },
        {
          key: "exampleTranslation",
          label: "例句译文",
          field: "exampleTranslation",
          checked: true,
        },
        { key: "level", label: "内置分类", field: "level", checked: true },
        { key: "require", label: "自建分类", field: "require", checked: true },
      ],
      // 通用提示弹窗（TTS/翻译引擎的设置说明等）
      alertVisible: false,
      alertMessage: "",
      fromBuildIn: true,
      sequence1: false,
      sequence2: true,
      settingLoaded: false,
      tested: [],
      testDone: [],
      showQuickTest1: false,
      isUser2: false,
      levelMemo: this.getDefaultLevelMemo(),
      showLevelMemoBox: false,
      levelMemoKey: "",
      showLevelMemoEditor: false,
      showLevelMemoExitConfirm: false,
      showLevelMemoResetConfirm: false,
      levelMemoDraft: "",
      toEditWord: false,
      showAll: false,
      printWithPron: false,
      activeInput: false,
      addBatchWord: false,
      isAwareness: false,
      showUsage: false,
      awarenessStep: 1,
      awarenessTodayCount: 0,
      awarenessDate: 0,
      awarenessTimerId: null,
      awarenessResultMsg: "",
      awarenessResultCorrect: null,
      awarenessAnswerCommit: false,
      awarenessShowPhonetic: true,
      resetMasteryTarget: 0,
      dailyNewWordCount: 15,
      disableAwareness: false,
      showLToET: false,
      selectedValue: 0,
      isDicTest: false,
      onTransT: false,
      onTransO: false,
      selectedLayout: "layout1",
      prWordList: null,
      prFileName: "PDJ单词默写练习",
      prAllSelected: true,
      prSelectedIndexes: {},
      prOutput: false,
      showPhonics: false,
      showPhonicsModal: false,
      showSelect: false,
      showSelectT: false,
      showSelfTestT: false,
      showCombineT: false,
      combineLetterCorrect: false,
      clzShowWord: true,
      clzShowExampleTrans: false,
      urla: "",
      showCToE: false,
      showCToET: false,
      clzOptions: [],
      clzSelectedOption: null,
      clzIsAnswered: false,
      clzCorrectAnswer: "",
      moreLetters: 0.5,
      inputByLetters: false,
      showTestSetting: false,
      requireLevel: "",
      prRequireLevel: "",
      maxLevel: 8,
      isInstruction: false,
      showRenameCategoryModal: false,
      renameCategoryTab: 1,
      renameOldCategory: "",
      renameNewCategory: "",
      deleteCategoryName: "",
      filterLevel: "",
      excludeLevel: "",
      filterFam1: 0,
      filterFam2: 8,
      prFilterLevel: "",
      prFilterFam1: 0,
      prFilterFam2: 8,
      showFav: false,
      isAutoNext: true,
      showCardSen: true,
      showExampleSenTest: false,
      readCount: 0,
      options: [
        { value: "option1", label: "单词" },
        { value: "option2", label: "字母拼写" },
        { value: "option9", label: "自然拼读" },
        { value: "option3", label: "释义" },
        { value: "option4", label: "助记&笔记" },
        { value: "option5", label: "词根词缀" },
        { value: "option6", label: "固定搭配" },
        { value: "option7", label: "例句原文" },
        { value: "option8", label: "例句译文" },
      ],
      selectList: [
        { value: "option1", isRemoving: false },
        { value: "option2", isRemoving: false },
        { value: "option3", isRemoving: false },
      ],
      showReadAll: false,
      readContent: "No content",
      isTrans: false,
      currentAudio: null,
      addMore: true,
      addWord: false,
      insertWord: false,
      showGeneral: false,
      editWord: false,
      editWordDraft: {},
      editLookupTarget: false,
      addNewWord: {
        number: 20002,
        word: "",
        pronunciation: "",
        phoneticSplit: "",
        syllable: "",
        roots: "",
        partOfSpeech: "",
        collocation: "",
        exampleSentence: "",
        exampleTranslation: "",
        level: "",
        wordNote: "",
        user1: "0,0,0",
        date: "",
        require: window.localStorage.getItem("require") || "0",
        favorite: 0,
        user2: "0,0,0",
        temp3: "0,0",
      },
      formData: {
        word: "",
        partOfSpeech: "",
        phonetics: {
          uk: "",
          us: "",
        },
        syllablesInput: "",
        phonicsInput: "",
      },
      wordData: {
        word: "",
        partOfSpeech: "",
        phonetics: {
          uk: "",
          us: "",
        },
        syllables: [],
        phonics: [],
      },
      highlightedIndex: null,
      speechInterval: null,
      autoRead: true,
      showDic: false,
      wordIndex: 1,
      isStudying: false,
      showRead: false,
      isAnswered: false,
      answerWord: "",
      studyWordList: [],
      testLength: "0",
      testInterval: "0 1 2 4 8 16 32 64",
      // 学习日志：用户自记录的学习历史，随其它设置一起持久化
      studyLog: "",
      isWordReciter: true,
      initReciter: true,
      isTesting: false,
      listWord: null,
      dictionaryWord: null,
      dictionary: [],
      wordList: [],
      // 选词缓存版本号：只在真正改动词条数据时递增；
      // 答题只更新 user1/user2，不递增，避免重新生成列表时打乱顺序
      segmentCacheVersion: 0,
      wordOrderTables: { levels: {}, categories: {} },
      percentage: 30,
      dRead: 1,
      originalWords: [],
      blankIndices: [],
      processedLetters: [],
      userLetterAnswers: [],
      originalLetters: [],
      blankLetterIndices: [],
      showCloze: false,
      showFeedback: false,
      originalValue: "",
      originalItems: [],
      shuffledItems: [],
      currentSpelling: [],
      showGame: false,
      isCorrect: false,
      historyStack: [],
      showDicSetting: false,
      showSpell: false,
      showAlert: false,
      fakeAudio: false,
      tempFakeAudio: false,
      showFakeAlert: false,
      tempUrl: "",
      tempType: 1,
      fakeStatus: false,
      audioEnded: true,
      keySound: null,
      typingSound: true,
      recognition1: null,
      isRecordingTrans: false,
      speechRecognitionSupported: false,
      isFromLocal: false,
      isProcessing1: false,
      isProcessing2: false,
      transcriptionResult: "",
      sK: "",
      sR: "",
      isDragging: false,
      deleteNewWord: "",
      selectedReplaceLine: "1,2,3",
      optionsReplace: ["1,2,3", "1", "2"],
      searchIndex: 0,
      rNewWord: "",
      rOldWord: "",
      isSearchReplace: false,
      isCaseSensitive: false,
      quotaUsed: -2,
      accessKeyId: "",
      accessKeySecret: "",
      endpointAli: "https://mt.cn-hangzhou.aliyuncs.com",
      endpointAzure: "",
      isOriginalLine1: 1,
      tempIndex: 1,
      clickTimer: null,
      timeOutId3: null,
      inSubProcess: false,
      selectedOption: null,
      textToTranslate: "",
      targetLanguage: "aa",
      originTargetLanguage: "bb",
      translatedText: "",
      originLine: 0,
      apiKey: "",
      region: "",
      ttsWrong: false,
      translatorUrl: "ali-translator:default",
      hoverNavLeft: false,
      hoverNavRight: false,
      showModal: false,
      onRecPlay: false,
      canDownload: false,
      netStatus: true,
      audioRecordArray: [],
      audioRecorded: null,
      mediaRecorder: null,
      mediaStream: null,
      audioChunks: [],
      audioBlob: null,
      audioUrl: null,
      isRecording: false,
      fromRetrace: false,
      retraceTime: 2,
      showArrow: false,
      showRetracePlay: false,
      normalSpeed: 1,
      onTempSpeed: false,
      tempSpeed: 0.5,
      showTempSpeed: false,
      isCheck: false,
      dictationContent: "",
      fromClick: true,
      hasConfirmed: false,
      moveAll1: 0,
      moveAll2: 0,
      shrinkAll: 1,
      hasMoveAll: false,
      audioContext: null,
      minPxPerSec: 45,
      scrollbar: false,
      fillParent: false,
      cont: true,
      startTime: null,
      startX: null,
      startY: null,
      timeDiff: null,
      distanceX: null,
      distanceY: null,
      interval: 2,
      intervalId: null,
      // 词表是否已从文件/服务器加载完成：加载完成前 wordList 监听器不做对账与保存
      wordListLoaded: false,
      // 从 PDJ-WordList.txt 词表头解析出的设置 JSON（设置已并入词表文件保存）
      wordListSettingsRaw: "",
      timeOutId2: null,
      timeOutId4: null,
      timeOutId5: null,
      timeOutId6: null,
      timeOutId7: null,
      answerLocked: false,
      random: false,
      listing: null,
      isSetting: false,
      isEmpty: false,
      isSingle: true,
      isFav: false,
      isFavOnPlay: false,
      isReadyToPlay: true,
      subtitleLang: 1,
      isShowLine1: true,
      isShowLine2: true,
      isShowLine3: false,
      pauseTimeTransLine: 3,
      speedOfUtter: 1,
      speedOfOrigin: 1,
      langInOriginLine: "en-US",
      langInOriginLinedefault: "en-US",
      langInTransLine: navigator.language || navigator.userLanguage,
      isAutoDetectLang: false,
      touches: 0,
      isPauseAfterFirstDone: false,
      pauseAfterFirstDone: false,
      resized: false,
      isFirstClick: true,
      hasSpeechSynthesis:
        !!window.speechSynthesis || "speechSynthesis" in window,
      utterThis: null,
      audio: null,
      isSystemTTS: "Yes",
      note: "     ",
      showSubtitleList: false,
      showNewWordList: false,
      sessionLength: null,
      isSlowInternet: false,
      isDictation: false,
      subFirstLine: "     ",
      startTimeTemp: 0,
      subSecLine: "     ",
      reader: 0,
      readerO: 0,
      newWord: "",
      newTranslation: "",
      viewportWidth: window.innerWidth,
      mobileScreen: this.checkMobileScreen(),
      transUrl: "https://fanyi.baidu.com/#auto/auto/",
      transcribeUrl: "defaultkey1,eastasia",
      TTSurl: "azure-tts:defaultkey1,eastasia,zh-CN-YunyiMultilingualNeural",
      TTSurlO: "azure-tts:defaultkey1,eastasia,en-US-GuyNeural",
    };
  },

  computed: {
    ...mapState(["req", "user", "oldReq"]),

    // 题型五：当前组是否全部作答（testDone 用 $set 写入，保证这里能及时重算）
    quickAllAnswered() {
      return (
        this.studyWordList.length > 0 &&
        this.studyWordList.every(
          (w, i) => this.testDone[i] === 2 || this.testDone[i] === 3
        )
      );
    },

    // 题型五：本组是否有错题
    quickHasWrong() {
      return this.studyWordList.some((w, i) => this.testDone[i] === 3);
    },

    // 题型五：是否还显示"下一组"。还有未取用的新词、本组是纯错题组、
    // 或本组已出现错题时一直显示（未答完则禁用），循环刷到全对为止。
    quickCanGoNextGroup() {
      return (
        this.quickNewWordCursor < this.testAllList.length ||
        this.quickWrongOnlyGroup ||
        this.quickHasWrong
      );
    },

    // 题型五：新词已用尽且本组全部答对 → 按钮变为"已全部完成"，点击回首页
    quickAllDone() {
      return (
        this.quickAllAnswered &&
        !this.quickHasWrong &&
        this.quickNewWordCursor >= this.testAllList.length
      );
    },

    // 当前词表：与“单词演练”使用同一份词表，不受旧词复习分组影响
    exportCurrentList() {
      return this.initSList;
    },

    prSelectedWords() {
      return this.prWordList.filter(
        (word, index) => this.prSelectedIndexes[index]
      );
    },
    availableRequireOptions() {
      const allRequires = this.wordList
        .map((word) => word.require) // 获取每个单词的 require 字符串
        .filter((req) => req && req.trim() !== "") // 过滤掉空值
        .flatMap((req) =>
          req
            .split(" ")
            .map((s) => s.trim())
            .filter((s) => s !== "")
        ); // 按空格分割并展平为一维数组

      // 使用 Set 去重并返回数组
      return [...new Set(allRequires)];
    },

    availableLevelOptions() {
      const allLevels = this.wordList
        .map((word) => String(word.level || "").split("；")[0]) // 获取每个单词的内置分类字符串（level 缺失时按空串处理）
        .filter((lev) => lev && lev.trim() !== "") // 过滤掉空值
        .flatMap((lev) =>
          lev
            .split(" ")
            .map((s) => s.trim())
            .filter((s) => s !== "")
        ); // 按空格展平为一维数组

      // 使用 Set 去重并返回数组
      return [...new Set(allLevels)];
    },
    // 排除分类的可选集：合并所有内置分类 + 自建分类，供"排除分类"选择
    availableExcludeOptions() {
      return [
        ...new Set([
          ...this.availableLevelOptions,
          ...this.availableRequireOptions,
        ]),
      ];
    },
    availableDictLevelOptions() {
      const seen = new Set();
      const options = [];
      for (const item of this.dictionary || []) {
        String(item.level || "")
          .split("；")[0]
          .trim()
          .split(/\s+/)
          .filter(Boolean)
          .forEach((token) => {
            if (!seen.has(token)) {
              seen.add(token);
              options.push(token);
            }
          });
      }
      return options;
    },

    availableDictLevel() {
      return (
        "可输入或点击下方分类：" + this.availableDictLevelOptions.join(" ")
      );
    },

    levelMemoParts() {
      const memo = this.levelMemo || "";
      return memo
        .split(/\n\s*\n+/) // 以空行分段
        .map((p) => p.trim())
        .filter((p) => p !== "")
        .map((p) => {
          const firstLine = p.split("\n")[0];
          const keys = [];
          const re = /#([^#]+)#/g;
          let m;
          while ((m = re.exec(firstLine)) !== null) {
            const k = m[1].trim();
            if (k) keys.push(k);
          }
          // 成对 # 之间的内容拆成独立片段，供放大加粗显示；# 本身不显示
          const segments = [];
          const segRe = /#([^#]+)#/g;
          let segLast = 0;
          while ((m = segRe.exec(p)) !== null) {
            if (m.index > segLast) {
              segments.push({ key: false, text: p.slice(segLast, m.index) });
            }
            segments.push({ key: true, text: m[1] });
            segLast = m.index + m[0].length;
          }
          if (segLast < p.length) {
            segments.push({ key: false, text: p.slice(segLast) });
          }
          // 落单的 # 也不显示
          segments.forEach((seg) => {
            if (!seg.key) seg.text = seg.text.replace(/#/g, "");
          });
          return { keys, segments };
        });
    },

    levelMemoMatches() {
      if (!this.levelMemoKey) return [];
      return this.levelMemoParts.filter((part) =>
        part.keys.includes(this.levelMemoKey)
      );
    },

    // 听写输入长度是否已达到当前单词长度（原与音效方法同名 realCheck，
    // 会因 Vue 初始化顺序被方法遮蔽，故改名区分）
    isDictationReady() {
      if (
        this.studyWordList.length != 0 &&
        this.studyWordList[this.wordIndex - 1] &&
        this.dictationContent.length >=
          this.studyWordList[this.wordIndex - 1].word.length
      )
        return true;
      else return false;
    },
    imgSrc() {
      let a = this.urla;
      const word = this.studyWordList[this.wordIndex - 1];
      if (this.itemName == "" && !word) return "";
      if (this.itemName == "")
        a =
          a.split("/api")[0] +
          "/api/raw/!PDJ/media/" +
          word.word.toLowerCase().trim() +
          ".jpg" +
          a.split("rawundefined")[1];
      else
        a =
          a.split("/api")[0] +
          "/api/raw/!PDJ/media/" +
          this.itemName +
          ".jpg" +
          a.split("rawundefined")[1];
      return a;
    },
    mobileFull() {
      return (
        this.toMedia &&
        this.selectedMedia == 2 &&
        this.isMobile &&
        this.isFullScreen
      );
    },
    audSrc() {
      let a = this.urla;
      const word = this.studyWordList[this.wordIndex - 1];
      if (this.itemName == "" && !word) return "";
      if (this.itemName == "")
        a =
          a.split("/api")[0] +
          "/api/raw/!PDJ/media/" +
          word.word.toLowerCase().trim() +
          ".mp3" +
          a.split("rawundefined")[1];
      else
        a =
          a.split("/api")[0] +
          "/api/raw/!PDJ/media/" +
          this.itemName +
          ".mp3" +
          a.split("rawundefined")[1];
      return a;
    },

    vidSrc() {
      let a = this.urla;
      const word = this.studyWordList[this.wordIndex - 1];
      if (this.itemName == "" && !word) return "";
      if (this.itemName == "")
        a =
          a.split("/api")[0] +
          "/api/raw/!PDJ/media/" +
          word.word.toLowerCase().trim() +
          ".mp4" +
          a.split("rawundefined")[1];
      else
        a =
          a.split("/api")[0] +
          "/api/raw/!PDJ/media/" +
          this.itemName +
          ".mp4" +
          a.split("rawundefined")[1];
      return a;
    },

    clzCurrentWord() {
      return this.studyWordList[this.wordIndex - 1];
    },
    settingArr() {
      return [
        this.interval,
        this.isAutoNext,
        this.autoRead,
        this.inputByLetters,
        this.moreLetters,
        this.isAutoDetectLang,
        this.langInOriginLine,
        this.langInTransLine,
        this.isSystemTTS,
        this.readerO,
        this.reader,
        this.TTSurlO,
        this.TTSurl,
        this.speedOfUtter,
        this.typingSound,
        this.transUrl,
        this.translatorUrl,
        this.maxLevel,
        this.testInterval,
        this.filterLevel,
        this.requireLevel,
        this.filterFam1,
        this.filterFam2,
        this.sRange,
        this.isFromLocal,
        this.showSelectT,
        this.showCToET,
        this.showCToE,
        this.selectList,
        this.speedOfOrigin,
        this.isDicTest,
        this.onTransO,
        this.showLToET,
        this.selectedValue,
        this.levelMemo,
        this.sequence1,
        this.sequence2,
        this.groupNumber,
        this.isUser2,
        this.wrongAddToFav,
        this.showMedia,
        this.selectedMedia,
        this.earlyDate1,
        this.earlyDate2,
        this.prEarlyDate1,
        this.prEarlyDate2,
        this.maxCount,
        this.autoLoop,
        this.showCardSen,
        this.showExampleSenTest,
        this.dailyNewWordCount,
        this.disableAwareness,
        this.readAfterRight,
        this.readAfterWrong,
        this.excludeLevel,
        this.wordRangeStart,
        this.wordRangeEnd,
        this.wordRangeEnabled,
        this.resetMasteryTarget,
        this.studyLog,
      ];
    },
    mediaAvailable() {
      if (this.isStudying && this.mediaList) {
        let hz = "";
        if (this.selectedMedia == 1) hz = ".jpg";
        else if (this.selectedMedia == 2) hz = ".mp4";
        else hz = ".mp3";
        const has = this.mediaList.items.some(
          (item) =>
            item.name ===
            this.studyWordList[this.wordIndex - 1].word.toLowerCase().trim() +
              hz
        );

        if (has) return true;
        else return false;
      } else return false;
    },
    // —— 选词链路：基础顺序词表 → 分段词表 → 各功能候选 ——
    // 原先是方法链，每次设置变更都会在多处重复跑全表遍历，且每处都要先拼一遍
    // 全表签名来判断缓存是否有效；改为 computed 后由 Vue 统一做依赖缓存，
    // 一次变更只算一遍，词表设置里的复选框不再卡顿。
    selectedBaseOrderedList() {
      // 显式失效版本号仅用于建立响应式依赖：重置掌握程度/改分类/增删词等
      // 操作递增它即可强制刷新（正常答题只改 user1/user2，不递增）
      if (this.segmentCacheVersion < 0) return [];
      if (this.wordList.length === 0) return [];
      const list = this.wordList.filter((obj) => {
        if (
          this.earlyDate1.length !== 0 &&
          this.beijingDateStrToTs(this.earlyDate1) > obj.date
        )
          return false;
        if (
          this.earlyDate2.length !== 0 &&
          this.beijingDateStrToTs(this.earlyDate2) < obj.date
        )
          return false;
        if (this.isExcludedByLevel(obj)) return false;
        let k = false;
        let kk = this.requireLevel.trim().split(/\s+/).filter(Boolean);
        for (let i = 0; i < kk.length; i++) {
          if (obj.require.trim().split(" ").includes(kk[i])) k = true;
        }
        // 自建/内置分类的交集 → 并集：两个都选时命中任一即可
        const hasRequire = this.requireLevel.trim() !== "";
        const hasFilter = this.filterLevel.split("；")[0].trim() !== "";
        let d = false;
        let dd = this.filterLevel
          .split("；")[0]
          .trim()
          .split(/\s+/)
          .filter(Boolean);
        for (let i = 0; i < dd.length; i++) {
          if (obj.level.split("；")[0].trim().split(" ").includes(dd[i]))
            d = true;
        }
        if (hasRequire && hasFilter) {
          if (!k && !d) return false;
        } else {
          if (hasRequire && !k) return false;
          if (hasFilter && !d) return false;
        }
        return true;
      });
      return this.applySequence(
        this.applyOrder(list, this.requireLevel, this.filterLevel)
      );
    },
    // 分段词表：基础词表按「单词范围」截取第 x 到 y 个
    selectedSegmentList() {
      return this.sliceWordRange(this.selectedBaseOrderedList);
    },
    // 新词学习候选：分段词表中掌握程度为 0 的单词
    awarenessCandidates() {
      return this.selectedSegmentList.filter((obj) => {
        let a = 0;
        if (!this.isUser2) a = Number(obj.user1.split(",")[0]);
        else a = Number(obj.user2.split(",")[0]);
        return a === 0;
      });
    },
    // 旧词复习候选：分段词表内再筛到期/掌握程度/复习范围
    reviewCandidates() {
      const todayTimestamp = this.beijingStartOfDay();
      return this.selectedSegmentList.filter((obj) => {
        let a = 0;
        if (!this.isUser2) a = Number(obj.user1.split(",")[0]);
        else a = Number(obj.user2.split(",")[0]);
        let c = 0;
        if (!this.isUser2) c = Number(obj.temp3.split(",")[0]);
        else c = Number(obj.temp3.split(",")[1]);
        if (a >= this.maxLevel) return false;
        let days = Number(this.testInterval.split(" ")[a]);
        let b = 0;
        if (!this.isUser2) b = Number(obj.user1.split(",")[2]);
        else b = Number(obj.user2.split(",")[2]);
        const dateZeroTimestamp = this.beijingStartOfDay(b);
        const timeDiff = todayTimestamp - dateZeroTimestamp;
        if (dateZeroTimestamp == todayTimestamp && c == 1) return false;
        return (
          timeDiff >= 24 * 60 * 60 * 1000 * days &&
          a >= (this.disableAwareness ? 0 : 1) &&
          a >= this.filterFam1 &&
          a <= this.filterFam2
        );
      });
    },
    // 单词演练候选：分段词表内再筛掌握程度范围
    practiceCandidates() {
      return this.selectedSegmentList.filter((obj) =>
        this.inPracticeMasteryRange(obj)
      );
    },
    initTList() {
      if (this.initReciter && this.wordList.length != 0) {
        return this.reviewCandidates;
      } else return [];
    },
    initSList() {
      if (this.initReciter && this.wordList.length != 0) {
        return this.practiceCandidates;
      } else return [];
    },

    // 当前词表中剩余新词数（掌握程度为0的单词数，受日期范围/自建分类/内置分类筛选）
    remainNewWordCount() {
      if (!this.initReciter || this.wordList.length === 0) return 0;
      return this.awarenessCandidates.length;
    },

    // 分段前的当前选定词表词数（即未勾选「单词范围」时的词汇数量）
    selectedWordCountBeforeRange() {
      if (!this.initReciter || this.wordList.length === 0) return 0;
      return this.selectedBaseOrderedList.filter((obj) =>
        this.inPracticeMasteryRange(obj)
      ).length;
    },

    prTempList() {
      return this.prGetStudyWordList();
    },
    fromLocal() {
      if (this.isFromLocal) return this.$t("repeater.subTranscribe00");
      else return this.$t("repeater.subTranscribe01");
    },
    canGenerate() {
      const word = this.studyWordList[this.wordIndex - 1];
      if (!word || !word.pronunciation || !word.phoneticSplit || !word.syllable)
        return false;
      if (
        !(
          word.pronunciation.split("[")[2] &&
          word.phoneticSplit.includes("=") &&
          word.syllable != "" &&
          !word.syllable.split(" ")[1]
        )
      )
        return false;
      if (
        !this.formData.word.trim() ||
        !this.formData.partOfSpeech.trim() ||
        !this.formData.syllablesInput.trim() ||
        !this.formData.phonicsInput.trim()
      ) {
        return false;
      }

      const pairs = this.formData.phonicsInput.split(";");
      return pairs.every((pair) => {
        const [letters, phoneme] = pair.split("=").map((part) => part.trim());
        return letters && phoneme !== undefined;
      });
    },
    // 旧词复习题型一提交答案后，展示新词学习第一步的拼读三行（音节/音素/字母）
    showTestPhonics() {
      return (
        this.isTesting &&
        this.isAnswered &&
        this.inputByLetters &&
        !this.showSelectT &&
        this.canGenerate
      );
    },
    nb() {
      if (this.showQuickTest1 && this.isTesting) {
        // 题型五：wordIndex 只是最近点击的行号，改按本组实际已作答数统计
        return this.studyWordList.filter(
          (w, i) => this.testDone[i] === 2 || this.testDone[i] === 3
        ).length;
      }
      return this.wordIndex;
    },
    ttl() {
      if (this.initReciter)
        return this.initTList.length + this.initSList.length;
      else if (this.addWord) return this.wordList.length;
      else return this.studyWordList.length;
    },

    inputSentence() {
      if (this.isStudying && this.showCloze)
        return this.studyWordList[this.wordIndex - 1].word;
      else return null;
    },
    loadT() {
      return (
        this.initTList.length == 0 ||
        this.studyWordList.length == 0 ||
        this.studyWordList.length > this.groupNumber
      );
    },
    awarenessDone() {
      if (this.disableAwareness) return true;
      const quota = Number(this.dailyNewWordCount) || 0;
      if (quota <= 0) return true;
      if (this.awarenessTodayCount >= quota) return true;
      return this.awarenessCandidates.length === 0;
    },
    inputWord() {
      if (
        (!this.showSpell && this.isStudying) ||
        (!this.inputByLetters && this.isTesting) ||
        !this.studyWordList[this.wordIndex - 1]
      )
        return null;
      else return this.studyWordList[this.wordIndex - 1].word;
    },

    oldTextHighLight() {
      let contentAll =
        this.originLine == 1 ? this.subFirstLine : this.subSecLine;
      if (!contentAll) return;
      const contentDictation = this.transcriptionResult;
      if (contentDictation == "" || contentDictation.includes("error:")) {
        return contentAll;
      }

      const highlightWords = contentDictation.split(" ");
      highlightWords.forEach((word) => {
        const processedWord = word;
        if (processedWord.trim() !== "") {
          const processLine = (line) => {
            const temp = ` ${line}`;
            const searchWord = word;
            let highlight = searchWord;
            return temp.replace(` ${highlight}`, ` #@${highlight}@#`).trim();
          };
          contentAll = processLine(contentAll);
        }
      });

      const cleanHighlight = (line) => {
        for (let i = 0; i < 5; i++) {
          line = line.replaceAll("#@#@", "#@").replaceAll("@#@#", "@#");
        }
        return line
          .replaceAll("#@", "<span style='color: blue'>")
          .replaceAll("@#", "</span>");
      };
      contentAll = cleanHighlight(contentAll);
      return contentAll;
    },

    batchNewList() {
      if (this.addBatchWord) {
        // 未指定分级时不匹配任何词，避免把整个内置词库导入
        if (!String(this.prFilterLevel || "").trim()) return [];
        // 与 findWord 保持一致：忽略大小写查重；seen 用于内置词库内部去重
        const aWordSet = new Set(
          this.wordList.map((item) => item.word && item.word.toLowerCase())
        );
        const seen = new Set();
        return this.dictionary.filter((item) => {
          const key = (item.word || "").toLowerCase();
          if (seen.has(key)) return false;
          seen.add(key);
          return (
            !aWordSet.has(key) && this.levelHasAllTags(item, this.prFilterLevel)
          );
        });
      } else return null;
    },

    // 字典中匹配所选分级、且已在总词表里的单词数（这些词不管原来有没有带该分级标签，
    // 都不会作为"新添加"入库，所以算作"已在单词本中"）
    batchExistingCount() {
      if (this.addBatchWord) {
        const byWord = new Set(
          this.wordList.map((item) => item.word && item.word.toLowerCase())
        );
        const seen = new Set();
        let count = 0;
        for (const item of this.dictionary) {
          if (!this.levelHasAllTags(item, this.prFilterLevel)) continue;
          const key = (item.word || "").toLowerCase();
          if (!key || seen.has(key)) continue;
          seen.add(key);
          if (byWord.has(key)) count++;
        }
        return count;
      } else return 0;
    },

    isMobile() {
      // 读取 data 中的窗口宽度，窗口 resize 时由 handleResize 更新，保证 computed 响应
      return this.viewportWidth < 738;
    },

    defaultDictation() {
      if (!this.isRecording && this.isWordReciter && this.showRead)
        return "请点击录音按钮开始，或使用语音输入";
      if (this.showDic) return "请在此输入";
      if (this.isRecording && this.isFromLocal)
        return this.$t("repeater.dictationDefault2");
      if (this.isRecording && !this.isFromLocal)
        return this.$t("repeater.dictationDefault3");
      if (this.isFavOnPlay) return this.$t("repeater.dictationDefault1");
      else return this.$t("repeater.dictationDefault");
    },

    showCasePlaceHolder() {
      if (this.isCaseSensitive) return this.$t("repeater.caseSensitive");
      else return this.$t("repeater.caseInSensitive");
    },

    favNotUpload() {
      return this.user.username + "favNotUpload";
    },

    key1() {
      return this.getValue2(2)[0];
    },

    targetLine() {
      if (this.originLine < 1.5) return 2;
      else return 1;
    },

    canRecording() {
      return navigator.mediaDevices && navigator.mediaDevices.getUserMedia;
    },

    reqF() {
      return this.req;
    },

    tokenFromServer() {
      return this.$route.path;
    },

    totalReaders() {
      if (this.hasSpeechSynthesis) {
        let voices = window.speechSynthesis.getVoices();
        let formattedLang =
          this.langInTransLine.substring(0, 3) +
          this.langInTransLine.substring(3).toUpperCase();
        return voices.filter(function (voice) {
          return voice.lang.includes(formattedLang);
        }).length;
      } else return 0;
    },

    totalReadersO() {
      if (this.hasSpeechSynthesis) {
        let voices = window.speechSynthesis.getVoices();
        let formattedLang =
          this.langInOriginLine.substring(0, 3) +
          this.langInOriginLine.substring(3).toUpperCase();
        return voices.filter(function (voice) {
          return voice.lang.includes(formattedLang);
        }).length;
      } else return 0;
    },

    // 单词范围是否无效（须满足 1 <= x < y）
    wordRangeInvalid() {
      const s = Number(this.wordRangeStart);
      const e = Number(this.wordRangeEnd);
      return !Number.isFinite(s) || !Number.isFinite(e) || s < 1 || s >= e;
    },

    // 掌握程度的合法上限：0 ~ maxLevel-1
    resetTargetMax() {
      const max = Number(this.maxLevel);
      return Number.isFinite(max) && max >= 1 ? max - 1 : 0;
    },

    totalSelected() {
      if (this.initReciter) {
        const list = this.wordList.filter((obj) => {
          if (
            this.earlyDate1.length !== 0 &&
            this.beijingDateStrToTs(this.earlyDate1) > obj.date
          )
            return false;
          if (
            this.earlyDate2.length !== 0 &&
            this.beijingDateStrToTs(this.earlyDate2) < obj.date
          )
            return false;
          let a = 0;
          if (!this.isUser2) a = Number(obj.user1.split(",")[0]);
          else a = Number(obj.user2.split(",")[0]);
          if (
            a >= this.maxLevel ||
            a < 0 ||
            a < this.filterFam1 ||
            a > this.filterFam2
          )
            return false;
          if (this.isExcludedByLevel(obj)) return false;
          let k = false;
          let kk = this.requireLevel.trim().split(/\s+/).filter(Boolean);
          for (let i = 0; i < kk.length; i++) {
            if (obj.require.trim().split(" ").includes(kk[i])) k = true;
          }
          let hasRequire = this.requireLevel.trim() !== "";
          let hasFilter = this.filterLevel.split("；")[0].trim() !== "";
          let d = false;
          let dd = this.filterLevel
            .split("；")[0]
            .trim()
            .split(/\s+/)
            .filter(Boolean);
          for (let i = 0; i < dd.length; i++) {
            if (obj.level.split("；")[0].trim().split(" ").includes(dd[i]))
              d = true;
          }
          if (hasRequire && hasFilter) {
            if (!k && !d) return false;
          } else {
            if (hasRequire && !k) return false;
            if (hasFilter && !d) return false;
          }
          return true;
        });
        return this.applyOrder(list, this.requireLevel, this.filterLevel);
      } else return [];
    },

    totalBlanks() {
      return this.blankLetterIndices.length;
    },
    correctCount() {
      if (this.showFeedback) {
        return this.processedLetters.filter(
          (letter) => letter.isChecked && letter.isCorrect
        ).length;
      } else return 0;
    },

    isClozeRight() {
      return Math.round((this.correctCount / this.totalBlanks) * 100) == 100;
    },

    sh() {
      return "ZDMyYzUyMzczMzMxNDMyNzhaMzdiYWI2ZTc5MTZkZmY=".replace(
        "a",
        this.tokenFromServer.charAt(3)
      );
    },
    po() {
      return "YWYyZDRhYTazNDhiNGI3M2I2MDQ4N2M3M2UwZWI0MzE=".replace(
        "a",
        this.tokenFromServer.charAt(2).toUpperCase()
      );
    },
    re() {
      return "OGa3MzM1ZTRjMWNmNDcwOGE0ODQ1M2Y4NzhhNmM4MDI=".replace(
        "a",
        this.tokenFromServer.charAt(2).toUpperCase()
      );
    },

    aa() {
      return "TFRBSTV0QWFoWkQzZ0d1Ta1xb1RvcHYx".replace(
        "a",
        this.tokenFromServer.charAt(4).toUpperCase()
      );
    },
    pm() {
      return "M0dDZDajWXJMOUR0VUV0V2d1b2VuMGVlTlZOVGVoaHdTdTd2V3NlWEp4eXFIdFVlaFhyRkpRUUo5OUJEQUNVTHlDcFhKM3czQUFBYkFDT0d0STVO".replace(
        "a",
        this.tokenFromServer.charAt(1).toUpperCase()
      );
    },
    ab() {
      return "WjA2OGdjY0ZaYkNodU1hSURSY2o5cUp1bkVFTTQy".replace(
        "a",
        this.tokenFromServer.charAt(5)
      );
    },

    at() {
      return "NkRrY3aCN29KUWtoUlBHMEM0NDgzNzdPakNjMGJSRnFyZUJta1hwR2J4TE9Ia3dmWXhzMUpRUUo5OUJEQUMzcEthUlhKM3czQUFBWUFDT0dkaXlZ".replace(
        "a",
        this.tokenFromServer.charAt(3)
      );
    },

    action() {
      if (this.translatorUrl.includes("Ali-translator:default")) {
        return "Translate";
      } else return "TranslateGeneral";
    },

    apiName() {
      if (this.translatorUrl.includes("Ali-translator:default")) {
        return "translate_ecommerce";
      } else return "translate_standard";
    },

    isRight() {
      if (
        this.dictationContent.length >=
          this.studyWordList[this.wordIndex - 1].word.length &&
        this.isStudying
      ) {
        if (
          this.isStudying &&
          this.studyWordList[this.wordIndex - 1].word
            .replace(/[\p{P}]+/gu, "")
            .toLowerCase() ==
            this.dictationContent.replace(/[\p{P}]+/gu, "").toLowerCase()
        )
          return true;
        else return false;
      } else return false;
    },

    isTouchDevice() {
      return (
        "ontouchstart" in window ||
        navigator.maxTouchPoints > 0 ||
        navigator.msMaxTouchPoints > 0
      );
    },

    isIphone() {
      return /iPhone/i.test(navigator.userAgent);
    },
  },

  watch: {
    selectedValue() {
      if (this.selectedValue == 1) {
        this.inputByLetters = false;
        this.showSelectT = false;
        this.showCToET = false;
        this.showLToET = false;
        this.showQuickTest1 = false;
        this.showSelfTestT = false;
        this.showCombineT = false;
      } else if (this.selectedValue == 2) {
        this.inputByLetters = true;
        this.showSelectT = false;
        this.showCToET = false;
        this.showLToET = false;
        this.showQuickTest1 = false;
        this.showSelfTestT = false;
        this.showCombineT = false;
      } else if (this.selectedValue == 3) {
        this.inputByLetters = false;
        this.showSelectT = true;
        this.showCToET = false;
        this.showLToET = false;
        this.showQuickTest1 = false;
        this.showSelfTestT = false;
        this.showCombineT = false;
      } else if (this.selectedValue == 4) {
        this.inputByLetters = false;
        this.showSelectT = true;
        this.showCToET = true;
        this.showLToET = false;
        this.showQuickTest1 = false;
        this.showSelfTestT = false;
        this.showCombineT = false;
      } else if (this.selectedValue == 5) {
        this.inputByLetters = false;
        this.showSelectT = false;
        this.showCToET = false;
        this.showLToET = true;
        this.showQuickTest1 = false;
        this.showSelfTestT = false;
        this.showCombineT = false;
      } else if (this.selectedValue == 6) {
        this.inputByLetters = false;
        this.showSelectT = false;
        this.showCToET = false;
        this.showLToET = false;
        this.showQuickTest1 = true;
        this.showSelfTestT = false;
        this.showCombineT = false;
      } else if (this.selectedValue == 7) {
        this.inputByLetters = false;
        this.showSelectT = true;
        this.showCToET = false;
        this.showLToET = false;
        this.showQuickTest1 = false;
        this.showSelfTestT = true;
        this.showCombineT = false;
      } else if (this.selectedValue == 8) {
        this.inputByLetters = true;
        this.showSelectT = true;
        this.showCToET = false;
        this.showLToET = false;
        this.showQuickTest1 = false;
        this.showSelfTestT = false;
        this.showCombineT = true;
      }
    },
    prTempList() {
      // 词表打印面板的词源：沿用"单词演练"当前正在练的词表，
      // 省得再让用户重新筛选一遍。
      // - 首页（initReciter=true）：用 initSList，它已经按 requireLevel / filterLevel
      //   / earlyDate / 掌握程度 / 当前用户 等条件筛选并排序
      // - 学习中（initReciter=false）：用 studyWordList（当前正练的那份）
      // - 兜底：整个词表
      if (!this.prOutput) return;
      let src;
      if (this.initReciter && this.initSList && this.initSList.length > 0) {
        src = this.initSList;
      } else if (this.studyWordList && this.studyWordList.length > 0) {
        src = this.studyWordList;
      } else {
        src = this.wordList;
      }
      // 拷贝一份，避免打印面板的乱序/逆序操作直接改动词表的顺序
      this.prWordList = src.slice();
      this.prToggleSelectAll();
    },
    prOutput() {
      // 打开打印面板时触发：真正的选词逻辑交给 prTempList computed
      // （上面那个 watcher 里处理），这里不再把 prWordList 强制塞成整表。
      if (!this.prOutput) return;
      // 等 prTempList computed 更新后再选
      const src = this.prTempList;
      this.prWordList = src.slice();
      this.prToggleSelectAll();
    },

    prSelectedIndexes: {
      handler(newPrSelectedIndexes) {
        const selectedCount =
          Object.values(newPrSelectedIndexes).filter(Boolean).length;
        this.prAllSelected = selectedCount === this.prWordList.length;
      },
      deep: true,
    },
    showSelectT() {
      if (this.showSelectT && this.isTesting) this.clzGenerateOptions();
      else if (!this.showSelectT && this.isTesting && this.inputByLetters) {
        this.splitInput();
      }
    },
    showSelect() {
      if (this.showSelect && this.showCToE && this.isStudying)
        this.clzGenerateOptions();
    },

    showCToE() {
      if (this.isStudying) this.clzGenerateOptions();
    },
    showCToET() {
      if (this.showSelectT && this.isTesting) this.clzGenerateOptions();
    },
    showRead() {
      if (this.showRead) this.initSpeechRecognition();
      else if (this.recognition1 && this.isRecordingTrans) {
        // stopRecognition 会先复位 isRecordingTrans，避免 onend 回调看到 true 又重启
        this.stopRecognition();
      }
    },

    settingArr: {
      handler(newVal) {
        if (this.settingLoaded) {
          window.localStorage.setItem(
            "wordReciterSettings",
            JSON.stringify(newVal)
          );
          this.saveSettingsDebounced();
        }
      },
      deep: true,
      immediate: false,
    },

    totalSelected: {
      handler(newVal) {
        if (newVal.length !== 0) {
          this.totalSelectedList = newVal;
        }
      },
      deep: true,
      immediate: true,
    },

    inputByLetters() {
      if (this.inputByLetters) {
        this.splitInput();
      }
    },
    "addNewWord.require"() {
      if (!this.addNewWord.require.includes(" "))
        window.localStorage.setItem("require", this.addNewWord.require);
    },

    // 听写/默写输入达到单词长度后自动播放对错音效并朗读。
    // 旧的 realCheck 与旧 computed 同名被遮蔽，watcher 永不触发；
    // 改为监视改名后的 computed isDictationReady
    isDictationReady(newVal) {
      if (newVal && this.isStudying) {
        setTimeout(() => {
          let audioPath = "";
          if (this.isRight)
            audioPath = this.urla.split("/api/")[0] + "/static/right.mp3";
          else audioPath = this.urla.split("/api/")[0] + "/static/wrong.mp3";
          this.readFromCache(audioPath);
          this.readWordThenDef(this.isRight);
        }, 10);
      }
    },

    wordList: {
      handler() {
        // 未加载完成时跳过（加载用整体替换赋值；
        // 原先的 oldVal.length==0 判断对深度监听的原地变更同样成立，
        // 会导致删除最后一个单词时不触发保存）
        if (!this.wordListLoaded) return;
        this.reconcileOrderTables();
        // 无论批量添加还是答题改掌握程度，都合并到一次延迟写入：
        // 答题时 user1/user2 高频变动，逐次全表重写既慢又占 I/O。
        // beforeDestroy 会补存尚未触发的 timer，不会丢数据。
        if (this.batchSaveTimer) {
          clearTimeout(this.batchSaveTimer);
          this.batchSaveTimer = null;
        }
        const saveDelay = this.addBatchWord && !this.fromBuildIn ? 3000 : 800;
        this.batchSaveTimer = setTimeout(() => {
          this.batchSaveTimer = null;
          this.saveToWordListFile();
        }, saveDelay);
        if (this.isStudying && this.showPhonics) {
          this.setFormdata();
        } else if (this.isStudying && this.showSelect) {
          // 初记选择题作答引起的掌握程度更新不重新出题（否则会清空所选答案）
          if (this.awarenessAnswerCommit) {
            this.awarenessAnswerCommit = false;
          } else {
            this.clzGenerateOptions();
          }
        }
      },
      deep: true,
      immediate: false,
    },

    filterLevel() {
      this.filterLevel = this.filterLevel.trim();
    },

    initTList: {
      handler(newVal) {
        // 复习间隔输入不合法时回退为默认间隔（原先在取词方法里边取边修复），
        // 修复后 testInterval 变化会让本监听再跑一次
        if (
          this.testInterval == "输入值不符合要求" ||
          this.testInterval == "Need more numbers..."
        ) {
          this.testInterval = this.generateReviewIntervals(this.maxLevel);
          return;
        }
        if (newVal.length !== 0) {
          // 连续勾选多个选项时合并成一次重建，避免重复 initTest/重复渲染
          if (this.initQueueTimer) clearTimeout(this.initQueueTimer);
          this.initQueueTimer = setTimeout(() => {
            this.initQueueTimer = null;
            // 100ms 内用户可能已离开首页（initReciter=false）且不在复习中，
            // 此时不要用过期的词表覆盖当前会话队列
            if (!this.initReciter && !this.isTesting) return;
            // 复制一份：computed 返回的候选列表会被复用，不能被会话队列改写
            this.studyWordList = newVal.slice();
            this.initTest();
          }, 100);
        }
      },
      // initTList 已是 computed：依赖变化时会返回新数组并触发本监听，
      // 无需 deep 递归遍历整张词表的每个字段
      immediate: false,
    },

    groupNumber() {
      // 学习/复习进行中 initReciter=false，initTList 为空，
      // 此时重建会把当前会话队列清空；只在首页且词表非空时重建
      if (!this.initReciter) return;
      const list = this.initTList;
      if (list.length === 0) return;
      this.studyWordList = list.slice();
      this.initTest();
    },

    testInterval() {
      this.testInterval = this.testInterval.trim().replace(/\s+/g, " ");
      if (this.testInterval == "") {
        this.testInterval = this.generateReviewIntervals(this.maxLevel);
        return;
      }
      const nums = this.testInterval.split(" ");
      if (nums.length != this.maxLevel || nums[0] != "0")
        this.testInterval = "输入值不符合要求";
    },
    maxLevel() {
      if (this.maxLevel < 1) this.maxLevel = 1;
      if (this.testInterval == "") {
        this.testInterval = this.generateReviewIntervals(this.maxLevel);
        return;
      }
      if (this.testInterval.split(" ").length != this.maxLevel)
        this.testInterval = "输入值不符合要求";
    },
    showMedia() {
      if (this.showMedia) {
        this.getMediaList();
      }
    },
    readCount() {
      if (this.readCount != 0) {
        if (this.selectList[this.readCount - 1].value == "option1") {
          this.readContent = this.studyWordList[this.wordIndex - 1].word
            ? this.studyWordList[this.wordIndex - 1].word
            : "";
          this.readPart(0);
        } else if (this.selectList[this.readCount - 1].value == "option2") {
          this.readContent = this.studyWordList[this.wordIndex - 1].word
            ? this.studyWordList[this.wordIndex - 1].word
            : "";
          this.letterRead(this.readContent);
        } else if (this.selectList[this.readCount - 1].value == "option3") {
          this.readContent =
            this.studyWordList[this.wordIndex - 1].partOfSpeech != "-"
              ? this.studyWordList[this.wordIndex - 1].partOfSpeech
              : "";
          this.readPart(1);
        } else if (this.selectList[this.readCount - 1].value == "option4") {
          this.readContent = String(
            this.studyWordList[this.wordIndex - 1].wordNote || ""
          )
            .replace(/^-$/, "")
            .replace(/\r?\n/g, "，");
          this.readPart(1);
        } else if (this.selectList[this.readCount - 1].value == "option5") {
          this.readContent =
            this.studyWordList[this.wordIndex - 1].roots != "-"
              ? this.studyWordList[this.wordIndex - 1].roots
              : "";
          this.readPart(1);
        } else if (this.selectList[this.readCount - 1].value == "option6") {
          this.readContent =
            this.studyWordList[this.wordIndex - 1].collocation != "-"
              ? this.studyWordList[this.wordIndex - 1].collocation
              : "";
          this.readPart(0);
        } else if (this.selectList[this.readCount - 1].value == "option7") {
          this.readContent =
            this.studyWordList[this.wordIndex - 1].exampleSentence != "-"
              ? this.studyWordList[this.wordIndex - 1].exampleSentence
              : "";
          this.readPart(0);
        } else if (this.selectList[this.readCount - 1].value == "option8") {
          this.readContent =
            this.studyWordList[this.wordIndex - 1].exampleTranslation != "-"
              ? this.studyWordList[this.wordIndex - 1].exampleTranslation
              : "";
          this.readPart(1);
        } else if (this.selectList[this.readCount - 1].value == "option9") {
          if (
            !this.showPhonics &&
            this.studyWordList[this.wordIndex - 1].pronunciation.split(
              "["
            )[2] &&
            this.studyWordList[this.wordIndex - 1].phoneticSplit.includes(
              "="
            ) &&
            this.studyWordList[this.wordIndex - 1].syllable != ""
          ) {
            this.formData.word =
              this.studyWordList[this.wordIndex - 1].word.trim();
            this.formData.partOfSpeech =
              this.studyWordList[this.wordIndex - 1].partOfSpeech.trim();
            this.formData.phonetics.uk = this.studyWordList[
              this.wordIndex - 1
            ].pronunciation
              .split("[")[1]
              .split("]")[0];
            this.formData.phonetics.us = this.studyWordList[
              this.wordIndex - 1
            ].pronunciation
              .split("[")[2]
              .split("]")[0];
            this.formData.syllablesInput =
              this.studyWordList[this.wordIndex - 1].syllable;
            this.formData.phonicsInput = this.studyWordList[
              this.wordIndex - 1
            ].phoneticSplit.replaceAll(",", ";");

            const pairs = this.formData.phonicsInput
              .split(";")
              .filter((pair) => pair.trim());
            this.wordData.phonics = pairs.map((item, index) => {
              const [letters, phoneme] = item
                .split("=")
                .map((part) => part.trim());
              return {
                letters: letters || "",
                phoneme: phoneme || "-",
                index,
              };
            });
          }
          if (this.canGenerate) {
            this.readWord();
          } else {
            this.readContent = this.studyWordList[this.wordIndex - 1].word
              ? this.studyWordList[this.wordIndex - 1].word
              : "";
            this.readPart(0);
          }
        }
      }
    },
    $route: function () {
      this.updatePreview();
    },

    inputWord() {
      if (this.inputWord && this.inputWord.trim() !== "") {
        this.splitInput();
      }
    },

    inputSentence() {
      if (this.inputSentence && this.inputSentence.trim() !== "")
        this.generateCloze();
    },

    transcriptionResult() {
      this.dictationContent = this.transcriptionResult;
    },

    originLine: function () {
      this.originLine = Math.floor(this.originLine);
      if (this.originLine < 1) this.originLine = 1;
      else if (this.originLine > 2) this.originLine = 2;
    },

    translatorUrl() {
      this.translatorUrl = this.translatorUrl.replaceAll(" ", "");
      if (this.translatorUrl.trim() == "")
        this.translatorUrl = "ali-translator:default";
    },

    newWord() {
      if (this.readCount !== 0) return;
      this.newWord = this.newWord.replace(/^[\s\p{P}]+|[\s\p{P}]+$/gu, "");
      const date = Date.now();
      if (this.newWord.trim() == "") {
        this.addNewWord.number = 20002;
        this.addNewWord.word = "";
        this.addNewWord.pronunciation = "";
        this.addNewWord.phoneticSplit = "";
        this.addNewWord.syllable = "";
        this.addNewWord.roots = "";
        this.addNewWord.partOfSpeech = "";
        this.addNewWord.collocation = "";
        this.addNewWord.exampleSentence = "";
        this.addNewWord.exampleTranslation = "";
        this.addNewWord.level = "";
        this.addNewWord.wordNote = "";
        this.addNewWord.user1 = "0,0," + date;
        this.addNewWord.date = date;
        this.addNewWord.require = window.localStorage.getItem("require") || "0";
        this.addNewWord.favorite = 0;
        this.addNewWord.user2 = "0,0," + date;
        this.addNewWord.temp3 = "0,0";
        if (this.addBatchWord && !this.fromBuildIn) this.getPromise();
        return; //This one is important to save too many requests, can't be ignored.
      }
      this.cleanUp();
      this.getOriginLang();
      this.listWord = null;
      if (this.wordList.length > 0) {
        this.listWord = this.findWord(this.wordList, this.newWord);
      }
      if (this.listWord) {
        this.addNewWord = { ...this.listWord };
        this.addNewWord.word = this.newWord;
        if (this.addWord) {
          if (!this.addBatchWord) {
            const isConfirm = window.confirm(
              "此单词已在词表中。点击确定后，保存时此单词位置将更新到单词表末尾；点击取消后，保存时将不改变在词表中的位置，仅更新释义等内容。"
            );
            if (!isConfirm) this.toEditWord = true;
          }
          if (window.localStorage.getItem("require")) {
            // 合并分类并去重，避免重复的 token
            this.addNewWord.require = this.mergeCategoryTokens(
              this.addNewWord.require,
              window.localStorage.getItem("require")
            );
          }
        }
        if (this.insertWord) {
          alert(
            "已在词表中，保存后将只更新释义等内容(学习进度与总词表位置不变)；在当前查看的分类/分级中，此单词会排列到当前单词之后。"
          );
          // 补齐当前查看的自建分类/内置分级标签（去重、不新建分类），
          // 使保存后该词确实属于当前分类，才会排到当前单词之后
          this.inheritActiveTags(this.addNewWord);
        }
        if (this.addBatchWord && !this.fromBuildIn) this.getPromise();
      } else {
        this.dictionaryWord = null;
        this.dictionaryWord = this.findWord(this.dictionary, this.newWord);
        const date = Date.now();
        if (this.dictionaryWord) {
          this.addNewWord.number = this.dictionaryWord.number;
          // 保留用户输入的原始大小写（如 Alice 等专有名词），不采用词典中的写法
          this.addNewWord.word = this.newWord;
          this.addNewWord.pronunciation = this.dictionaryWord.pronunciation;
          this.addNewWord.phoneticSplit = this.dictionaryWord.phoneticSplit;
          this.addNewWord.syllable = this.dictionaryWord.syllable;
          this.addNewWord.roots = this.dictionaryWord.roots;
          this.addNewWord.partOfSpeech = this.dictionaryWord.partOfSpeech;
          this.addNewWord.collocation = this.dictionaryWord.collocation;
          this.addNewWord.exampleSentence = this.dictionaryWord.exampleSentence;
          this.addNewWord.exampleTranslation =
            this.dictionaryWord.exampleTranslation;
          this.addNewWord.level = this.dictionaryWord.level;
          // 词典中的助记法自动填入（哨兵值"-"视为未填写，填为空串便于编辑）
          this.addNewWord.wordNote =
            this.dictionaryWord.wordNote === "-"
              ? ""
              : this.dictionaryWord.wordNote;
          this.addNewWord.user1 = "0,0," + date;
          this.addNewWord.date = date;
          this.addNewWord.require =
            window.localStorage.getItem("require") || "0";
          this.addNewWord.favorite = 0;
          this.addNewWord.user2 = "0,0," + date;
          this.addNewWord.temp3 = "0,0";
          if (this.addBatchWord && !this.fromBuildIn) this.getPromise();
        } else {
          this.addNewWord.word = this.newWord;
          this.addNewWord.number = 20001;
          this.addNewWord.user1 = "0,0," + date;
          this.addNewWord.date = date;
          this.addNewWord.user2 = "0,0," + date;
          if (this.translatorUrl.includes("zure-translator"))
            this.azureTranslate();
          else this.aliTranslate(2);
        }
      }
      if (!this.addBatchWord) {
        this.readContent = this.newWord;
        this.readPart(0);
      }
    },

    urla() {
      this.testCache();
    },
    TTSurl: function () {
      this.TTSurl = this.TTSurl.replaceAll(" ", "");
      // 未填写（为空）时恢复为当前的默认值
      if (this.TTSurl == "")
        this.TTSurl =
          "azure-tts:defaultkey1,eastasia,zh-CN-YunyiMultilingualNeural";
    },

    TTSurlO: function () {
      this.TTSurlO = this.TTSurlO.replaceAll(" ", "");
      // 未填写（为空）时恢复为当前的默认值
      if (this.TTSurlO == "")
        this.TTSurlO = "azure-tts:defaultkey1,eastasia,en-US-GuyNeural";
    },
    transcribeUrl: function () {
      if (this.transcribeUrl == "") this.transcribeUrl = "defaultkey1,eastasia";
    },

    speedOfUtter: function () {
      if (this.speedOfUtter < 0.1) this.speedOfUtter = 0.1;
    },
    speedOfOrigin: function () {
      if (this.speedOfOrigin < 0.1) this.speedOfOrigin = 0.1;
    },
    isAutoDetectLang: function () {
      if (this.isAutoDetectLang) {
        this.langInTransLine = navigator.language || navigator.userLanguage;
      }
    },

    transUrl: function () {
      if (this.transUrl.trim() == "")
        this.transUrl = "https://fanyi.baidu.com/#zh/en/";
    },

    reader() {
      if (this.hasSpeechSynthesis) {
        if (this.reader < 1) this.reader = 1;
        this.reader = Math.floor(this.reader);
      } else this.reader = 0;
    },
    toMedia() {
      if (this.toMedia && this.hasMedia && !this.isMobile && this.autoLoop) {
        this.showMsg = true;
        setTimeout(() => {
          this.showMsg = false;
        }, 2000);
      }
    },

    wordIndex() {
      // 先钳制到合法范围，后续逻辑不再访问越界的 studyWordList[wordIndex-1]
      if (this.wordIndex > this.studyWordList.length)
        this.wordIndex = this.studyWordList.length;
      this.clzShowExampleTrans = false;
      if (this.editWord) this.snapshotEditDraft();
      if (
        (this.isTesting && this.autoRead) ||
        (this.isStudying &&
          this.autoRead &&
          this.readCount == 0 &&
          !this.toMedia)
      ) {
        this.readTestWord();
      }
      if (this.showPhonics && this.studyWordList[this.wordIndex - 1]) {
        this.readContent = this.studyWordList[this.wordIndex - 1].word;
        this.setFormdata();
      }
      if (this.isStudying && this.toMedia && this.showNewWordList) {
        this.suf = "";
        this.toNextWord();
      }
      this.transcriptionResult = "";
      this.dictationContent = "";
    },
    editWord(val) {
      if (val) this.snapshotEditDraft();
      else {
        this.editWordDraft = {};
        this.editLookupTarget = false;
      }
    },
    readerO() {
      if (this.hasSpeechSynthesis) {
        if (this.readerO < 1) this.readerO = 1;
        this.readerO = Math.floor(this.readerO);
      } else this.readerO = 0;
    },
  },

  async mounted() {
    // 登录过期时直接访问本页：路由未配置 requiresAuth。
    // 之前依赖 updatePreview 的偶然 401 才跳登录，这里改为显式校验，提示后跳登录页。
    if (!this.user) {
      this.notifyLoginExpired();
      return;
    }
    window.addEventListener("resize", this.handleResize);
    window.addEventListener("keydown", this.key);
    this.urla = api.getDownloadURL(this.req, true);
    let typeUrl = this.urla.split("/api/")[0] + "/static/type.mp3";
    this.keySound = new Howl({
      src: [typeUrl],
      volume: 0.5, //0-1
      preload: true,
    });
    document.addEventListener("keydown", this.handleKeyPress);
    this.listing = this.oldReq.items;
    this.updatePreview();
    this.initUtter();
    this.getNewWordList();
    this.getDictionary();
    if (!this.checkLocalStorageSpace()) {
      alert(
        "本浏览器用于存储字幕、配置文件等的缓存空间剩余不足200KB，请尽快在登陆页面清除第三项缓存，以避免造成内容读取混乱。(如有必要，可先在非离线APP模式下将未保存的字幕文件同步到服务器)。"
      );
    }
    if (this.translatorUrl.includes("li-translator:"))
      this.getTranslateReport();
    this.loadBaiDuTJScript();
    this.initConfig();
    setTimeout(() => {
      this.pageView();
    }, 500);
  },

  beforeDestroy() {
    window.removeEventListener("resize", this.handleResize);
    window.removeEventListener("keydown", this.key);
    document.removeEventListener("keydown", this.handleKeyPress);
    if (this.awarenessTimerId) {
      clearTimeout(this.awarenessTimerId);
      this.awarenessTimerId = null;
    }
    // 批量添加的防抖保存尚未触发时补存一次，避免组件销毁后丢数据
    if (this.batchSaveTimer) {
      clearTimeout(this.batchSaveTimer);
      this.batchSaveTimer = null;
      this.saveToWordListFile();
    }
    // 设置防抖保存尚未触发时补存一次
    if (this.settingsSaveTimer) {
      clearTimeout(this.settingsSaveTimer);
      this.settingsSaveTimer = null;
      this.saveNow();
    }
    if (this.initQueueTimer) {
      clearTimeout(this.initQueueTimer);
      this.initQueueTimer = null;
    }
    if (this.wordDataTimeoutTimer) {
      clearTimeout(this.wordDataTimeoutTimer);
      this.wordDataTimeoutTimer = null;
    }
    if (this.clickTimer) {
      clearTimeout(this.clickTimer);
      this.clickTimer = null;
    }
    if (this.keySound) {
      this.keySound.unload();
    }
    // 离开页面释放语音识别与录音占用的麦克风
    this.isRecordingTrans = false;
    try {
      if (this.recognition1) {
        this.recognition1.onend = null;
        this.recognition1.onerror = null;
        this.recognition1.stop();
        this.recognition1 = null;
      }
    } catch (e) {
      console.warn("停止语音识别失败", e);
    }
    try {
      if (this.mediaRecorder && this.mediaRecorder.state !== "inactive") {
        this.mediaRecorder.stop();
      }
    } catch (e) {
      console.warn("停止录音失败", e);
    }
    if (this.mediaStream) {
      this.mediaStream.getTracks().forEach((track) => track.stop());
      this.mediaStream = null;
    }
    this.cleanUp();
    if (this.audioContext) {
      this.audioContext.close();
    }
  },

  methods: {
    // 登录状态过期提示：提示后清除登录态并跳转登录页
    notifyLoginExpired() {
      alert("登陆状态已过期，请重新登陆");
      auth.logout();
    },
    async initConfig() {
      // 设置随词表保存在 PDJ-WordList.txt 中，词表加载时会暂存原始 JSON；
      // 词表尚未加载完成时回退到浏览器本地缓存
      let PDJcontent = this.wordListSettingsRaw || "";
      if (!PDJcontent)
        PDJcontent = localStorage.getItem("wordReciterSettings") || "";
      this.applySettings(PDJcontent);
      setTimeout(() => {
        this.settingLoaded = true;
        if (!this.selectedValue) this.selectedValue = 3;
      }, 300);
      this.loadAwarenessDaily();
    },

    // 将设置 JSON 应用到各配置项（来源为词表头或浏览器本地缓存）
    applySettings(PDJcontent) {
      if (!PDJcontent || PDJcontent === this._appliedSettingsRaw) return;
      try {
        if (PDJcontent != "") {
          const arr = JSON.parse(PDJcontent);
          // 旧版本设置数组可能缺项：仅 undefined/null 才取默认值，
          // 保证 false/0 等合法值不被 || 覆盖，也避免 undefined 进入 .trim()
          const pick = (val, fallback) =>
            val === undefined || val === null ? fallback : val;
          const pickStr = (val, fallback) => String(pick(val, fallback));
          this.interval = arr[0];
          this.isAutoNext = arr[1];
          this.autoRead = arr[2];
          this.inputByLetters = arr[3];
          this.moreLetters = arr[4];
          this.isAutoDetectLang = arr[5];
          this.langInOriginLine = arr[6];
          this.langInTransLine = arr[7];
          this.isSystemTTS = arr[8];
          this.readerO = arr[9];
          this.reader = arr[10];
          this.TTSurlO = arr[11];
          this.TTSurl = arr[12];
          this.speedOfUtter = arr[13];
          this.typingSound = arr[14];
          this.transUrl = arr[15];
          this.translatorUrl = arr[16];
          this.maxLevel = pick(arr[17], this.maxLevel);
          this.testInterval = pickStr(arr[18], this.testInterval);
          this.filterLevel = pickStr(arr[19], "");
          this.requireLevel = pickStr(arr[20], "");
          this.filterFam1 = arr[21];
          this.filterFam2 = arr[22];
          this.sRange = arr[23];
          this.isFromLocal = arr[24];
          this.showSelectT = arr[25];
          this.showCToET = arr[26];
          this.showCToE = arr[27];
          this.selectList = arr[28];
          this.speedOfOrigin = arr[29] || 1;
          this.isDicTest = arr[30];
          this.onTransO = arr[31];
          this.showLToET = arr[32];
          this.selectedValue = arr[33];
          this.levelMemo = arr[34] || this.getDefaultLevelMemo();
          this.sequence1 = arr[35];
          this.sequence2 = arr[36];
          this.groupNumber = arr[37] || 10;
          this.isUser2 = arr[38] || false;
          this.wrongAddToFav = pick(arr[39], 1);
          this.showMedia = arr[40] || false;
          this.selectedMedia = arr[41] || 1;
          this.earlyDate1 = arr[42] || "";
          this.earlyDate2 = arr[43] || "";
          this.prEarlyDate1 = arr[44] || "";
          this.prEarlyDate2 = arr[45] || "";
          this.maxCount = arr[46] || 3;
          this.autoLoop = pick(arr[47], true);
          this.showCardSen = pick(arr[48], true);
          this.showExampleSenTest = arr[49] || false;
          this.dailyNewWordCount = arr[50] != null ? Number(arr[50]) : 15;
          this.disableAwareness = arr[51] || false;
          this.readAfterRight = arr[52] != null ? arr[52] : false;
          this.readAfterWrong = arr[53] != null ? arr[53] : true;
          this.excludeLevel = String(arr[54] || "");
          const rangeStart = Number(arr[55]);
          const rangeEnd = Number(arr[56]);
          this.wordRangeStart =
            Number.isFinite(rangeStart) && rangeStart >= 1 ? rangeStart : 1;
          this.wordRangeEnd =
            Number.isFinite(rangeEnd) && rangeEnd > 1
              ? rangeEnd === 10000
                ? 99999
                : rangeEnd
              : 99999;
          this.wordRangeEnabled = arr[57] === true;
          // 重置目标值兼容旧配置：旧版本未持久化该字段（旧界面固定 0/1 两项），
          // 缺失时按默认 0；若字段存在（数字或数字字符串）则校验后映射到对应 x
          const resetTargetRaw = arr[58];
          const resetTarget = Number(resetTargetRaw);
          let maxLevelForReset = 8;
          const maxLevelNum = Number(this.maxLevel);
          if (Number.isFinite(maxLevelNum) && maxLevelNum >= 1)
            maxLevelForReset = maxLevelNum;
          this.resetMasteryTarget =
            resetTargetRaw !== undefined &&
            resetTargetRaw !== null &&
            resetTargetRaw !== "" &&
            Number.isInteger(resetTarget) &&
            resetTarget >= 0 &&
            resetTarget < maxLevelForReset
              ? resetTarget
              : 0;
          // 学习日志（旧版本无此字段时为空）
          this.studyLog = arr[59] != null ? String(arr[59]) : "";
          this._appliedSettingsRaw = PDJcontent;
        }
      } catch (e) {
        // 设置数据损坏时沿用默认值，不影响后续保存
      }
    },

    testCache() {
      let vmm = this;
      const audioPath = this.urla.split("/api/")[0] + "/static/ipa/0.mp3";
      localforage
        .getItem(audioPath)
        .then(function (value) {
          if (value === null) {
            vmm.cacheMedia();
          }
        })
        .catch(function () {});
    },

    addRequireOption(option, x) {
      let currentVal;
      if (x == 2) currentVal = this.requireLevel || "";
      else if (x == 1) currentVal = this.prRequireLevel || "";
      else if (x == 3) currentVal = this.batchRequire || "";
      else currentVal = this.addNewWord.require || "";
      const values = currentVal.split(" ").filter((v) => v.trim() !== "");

      // 如果点击的选项已存在，则移除它（实现点击切换）...........................................................................................................................
      if (values.includes(option)) {
        if (x == 2)
          this.requireLevel = values.filter((v) => v !== option).join(" ");
        else if (x == 1)
          this.prRequireLevel = values.filter((v) => v !== option).join(" ");
        else if (x == 3)
          this.batchRequire = values.filter((v) => v !== option).join(" ");
        else
          this.addNewWord.require = values
            .filter((v) => v !== option)
            .join(" ");
      } else {
        // 否则添加它
        values.push(option);
        if (x == 2) this.requireLevel = values.join(" ");
        else if (x == 1) this.prRequireLevel = values.join(" ");
        else if (x == 3) this.batchRequire = values.join(" ");
        else this.addNewWord.require = values.join(" ");
      }
    },

    addFilterOption(option, x) {
      let currentVal;
      if (x == 2) currentVal = this.filterLevel || "";
      else currentVal = this.prFilterLevel || "";
      const values = currentVal.split(" ").filter((v) => v.trim() !== "");

      // 如果点击的选项已存在，则移除它（实现点击切换）
      if (values.includes(option)) {
        const newVal = values.filter((v) => v !== option).join(" ");
        if (x == 1) this.prFilterLevel = newVal;
        this.filterLevel = newVal;
      } else {
        // 否则添加它
        values.push(option);
        const newVal = values.join(" ");
        if (x == 1) this.prFilterLevel = newVal;
        this.filterLevel = newVal;
      }
    },

    // 内置词库批量添加面板中点击分类：仅切换 prFilterLevel，
    // 不联动修改学习范围筛选 filterLevel（addFilterOption 会联动，故单独实现）
    addBatchLevelOption(option) {
      const values = String(this.prFilterLevel || "")
        .trim()
        .split(/\s+/)
        .filter(Boolean);
      const i = values.indexOf(option);
      if (i !== -1) values.splice(i, 1);
      else values.push(option);
      this.prFilterLevel = values.join(" ");
    },

    // 排除分类 chips 点击：切换加入/移除 excludeLevel
    addExcludeOption(option) {
      const values = String(this.excludeLevel || "")
        .trim()
        .split(/\s+/)
        .filter(Boolean);
      const i = values.indexOf(option);
      if (i !== -1) values.splice(i, 1);
      else values.push(option);
      this.excludeLevel = values.join(" ");
    },

    // 判断某单词是否命中任一排除分类（内置分类或自建分类任一字段出现就算）
    isExcludedByLevel(obj) {
      const exclude = String(this.excludeLevel || "")
        .trim()
        .split(/\s+/)
        .filter(Boolean);
      if (exclude.length === 0) return false;
      const builtin = String((obj.level || "").split("；")[0] || "")
        .trim()
        .split(/\s+/)
        .filter(Boolean);
      const custom = String((obj.require || "").trim() || "")
        .split(/\s+/)
        .filter(Boolean);
      for (const ex of exclude) {
        if (builtin.includes(ex) || custom.includes(ex)) return true;
      }
      return false;
    },

    getDefaultLevelMemo() {
      return [
        "=========================================================",
        "通用规则：",
        "=========================================================",
        "",
        "#在非重读音节中，所有的元音字母、元音字母组合或R音节等都只有一种发音[ə]，e,i,y还可发[ɪ]。",
        "",
        "#单个辅音字母# #b#, #c#, #d#, #f#, #g#, #h#, #j#, #k#, #l#, #m#, #n#, #p#, #q#, #r#, #s#, #t#, #v#, #w#, #x#, #y#, #z# #发音规则：#",
        "☑️都是字母音去掉元音部分(除了三个：h, w, y)",
        "☑️几乎都只有一种读音。有几种读音的：c[k/s/ʃ], g[ɡ/dʒ], n[n/ŋ], s[s/z/ʃ/ʒ], x[ks/ɡz]",
        "",
        "#辅音字母组合# #th#, #ch#, #tch#, #sh#, #ph#, #gh#, #ds#, #ts#, #dr#, #tr#, #sc#, #ck#, #dg#, #ng#, #wh#, #gn#, #kn#, #mb#, #bt#, #mn#, #ps#, #rh#, #wr#, #qu#, #gu# #的基本发音规则：#",
        "☑️发一个音素：th, ch/tch, sh, ph, ds, ts, dr, tr, sc, ck, dg, ng, wh, qu",
        "☑️有一个字母不发音的：gh, gn, kn, mb, bt, mn, ps, rh, wr, gu",
        "",
        "#单个元音字母# #a#, #e#, #i#, #o#, #u# #的基本发音规则：#",
        "☑️重读开音节中分别读 [eɪ] [iː] [aɪ] [əʊ] [juː]/[uː]，如：cake, be, bike, home, use",
        "☑️重读闭音节中分别读 [æ] [e] [ɪ] [ɒ] [ʌ]/[ʊ]，如：bad, bed, bid, dog, cup",
        "☑️非重读音节中一般读 [ə] 或 [ɪ]，如：about, item, possible, police, support",
        "",
        "#元音字母组合# #ai#, #ay#, #au#, #aw#, #ea#, #ee#, #ei#, #ey#, #eo#, #eu#, #ew#, #ie#, #oa#, #oe#, #oi#, #oy#, #oo#, #ou#, #ow#, #ue#, #ui#, #uy# #的基本发音规则：#",
        "☑️重读音节中读第一个字母的大名或两字母各自的其他发音。如：rain, beef, pie, boat, cue",
        "☑️非重读音节中一般读 [ə] 或 [ɪ]。",
        "",
        "#元音字母+辅音字母的组合# #al#, #ar#, #er#, #ir#, #or#, #ur#, #are#, #ere#, #ire#, #ore#, #ure#, #air#, #ear#, #eer#, #eir#, #oar#, #oor#, #our#, #ier# #的发音规则：#",
        "☑️r音节重读时 ar[ɑː]、or[ɔː]、er/ir/ur[ɜː]，非重读都读[ə]；re音节和元音组合+r 除带 o 的发[ɔː]外，末尾多带[ə]，发[ɪə]/[eə]/[ʊə]/[aɪə]。",
        "===================",
        "一、单个辅音字母：",
        "===================",
        "",
        "#b#",
        "☑️[b] bat [bæt] 蝙蝠；球棒, bed [bed] 床",
        "",
        "#c#",
        "☑️[k] cat [kæt] 猫, cup [kʌp] 杯子",
        "✅[s] e / i / y 前：city [ˈsɪti] 城市, face [feɪs] 脸",
        "✅[ʃ] ✤ 词尾，ia，ie，io前：social [ˈsəʊʃl] 社会的；社交的, precious [ˈpreʃəs] 珍贵的",
        "",
        "#d#",
        "☑️[d] dog [dɒɡ] 狗, day [deɪ] 天；白天",
        "",
        "#f#",
        "☑️[f] fish [fɪʃ] 鱼, five [faɪv] 五",
        "",
        "#g#",
        "☑️[ɡ] go [ɡəʊ] 去, game [ɡeɪm] 游戏",
        "✅[dʒ] e / i / y 前：giraffe [dʒəˈrɑːf] 长颈鹿, age [eɪdʒ] 年龄",
        "",
        "#h#",
        "☑️[h] hat [hæt] 帽子, hot [hɒt] 热的",
        "",
        "#j#",
        "☑️[dʒ] jump [dʒʌmp] 跳, jam [dʒæm] 果酱；堵塞",
        "",
        "#k#",
        "☑️[k] key [kiː] 钥匙；关键, king [kɪŋ] 国王",
        "",
        "#l#",
        "☑️[l] level [ˈlevl] 水平；层次, like [laɪk] 喜欢；像",
        "* 词尾的 l 发舔上颚的字母O的音。",
        "",
        "#m#",
        "☑️[m] man [mæn] 男人, mum [mʌm] 妈妈",
        "",
        "#n#",
        "☑️[n] name [neɪm] 名字, net [net] 网",
        "✅[ŋ] 在k，g前：think [θɪŋk] 想, English [ˈɪŋɡlɪʃ] 英语；英国的",
        "",
        "#p#",
        "☑️[p] pen [pen] 钢笔, pig [pɪɡ] 猪",
        "",
        "#q#",
        "☑️[kw] queen [kwiːn] 女王, quick [kwɪk] 快的",
        "* q 通常与 u 连用，读 /kw/。",
        "",
        "#r#",
        "☑️[r] red [red] 红色, run [rʌn] 跑",
        "* 美音中单词中有r要读成儿化韵",
        "",
        "#s#",
        "☑️[s] 词首，或清辅音[p t k f θ]后：sun [sʌn] 太阳, see [siː] 看见",
        "☑️[z] is [ɪz] 是, rose [rəʊz] 玫瑰",
        "✅[ʃ] ✤ 极少：sure [ʃʊə] 确定的, sugar [ˈʃʊɡə] 糖",
        "✅[ʒ] ✤ 极少：usually [ˈjuːʒuəli] 通常, vision [ˈvɪʒən] 视力；愿景",
        "",
        "#t#",
        "☑️[t] top [tɒp] 顶部, ten [ten] 十",
        "",
        "#v#",
        "☑️[v] van [væn] 货车, five [faɪv] 五",
        "",
        "#w#",
        "☑️[w] wet [wet] 湿的, win [wɪn] 赢",
        "* w是半元音，有时当辅音用，有时当元音用(相当于元音字母u）。",
        "",
        "#x#",
        "☑️[ks] box [bɒks] 盒子, six [sɪks] 六",
        "✅[gz] 在重读元音前：exam [ɪɡˈzæm] 考试, exist [ɪɡˈzɪst] 存在；生存",
        "",
        "#y#",
        "☑️[j] yes [jes] 是, you [juː] 你",
        "* y是半元音，词首当辅音；非词首作元音，与 i 的发音规则相同。",
        "* y 在词首当辅音字母用，发辅音。",
        "",
        "#z#",
        "☑️[z] zoo [zuː] 动物园, zip [zɪp] 拉链",
        "",
        "",
        "===================",
        "二、单个元音字母：",
        "===================",
        "",
        "#a#",
        "☑️[eɪ] 重读开音节：cake [keɪk] 蛋糕, name [neɪm] 名字",
        "☑️[æ] 重读闭音节：bad [bæd] 坏的, cat [kæt] 猫",
        "☑️[ə] 弱读：around [əˈraʊnd] 周围；大约, about [əˈbaʊt] 关于；大约",
        "☑️[ɪ] 弱读,在-age,ange中：orange [ˈɒrɪndʒ] 橙子；橙色, village [ˈvɪlɪdʒ] 村庄",
        "✅[ɑː] s、n、f、th、ph前大多发[ɑː]：ask [ɑːsk] 问, father [ˈfɑːðə] 父亲",
        "✅[ɒ] w 后：what [wɒt] 什么, wash [wɒʃ] 洗, want",
        "✅[ɔː] ✤ w后, 极少：water [ˈwɔːtə] 水",
        "✅[e] ✤ 极少：any [ˈeni] 任何, many [ˈmeni] 许多",
        "* 除了大小名，注意在ss/st/f/n/th前、在w后的发音。",
        "",
        "#e#",
        "☑️[iː] 重读开音节：she [ʃiː] 她, he [hiː] 他",
        "☑️[e] 重读闭音节：bed [bed] 床, pen [pen] 钢笔",
        "☑️[ə] 弱读，在l,m,n,r前：open [ˈəʊpən] 打开；开放的, problem [ˈprɒbləm] 问题",
        "☑️[ɪ] 弱读,常见：begin [bɪˈɡɪn] 开始, before [bɪˈfɔː] 在……之前",
        "☑️不发音 词尾魔法 e：bike [baɪk] 自行车, cake [keɪk] 蛋糕",
        "* 基本就是大小名。",
        "",
        "#i#, #y#",
        "☑️[aɪ] 重读开音节;或闭音节nd,ld,gh前：bike [baɪk] 自行车, by [baɪ] 通过；在……旁, kind [kaɪnd] 善良的；种类, light [laɪt] 光；轻的",
        "☑️[ɪ] 重读闭音节：sit [sɪt] 坐, gym [dʒɪm] 健身房；体育馆",
        "☑️[ə] 弱读：family [ˈfæməli] 家庭, holiday [ˈhɒlədeɪ] 假日",
        "☑️[i] 词尾弱读y；注意发音是[i](短一)，不是[ɪ]：lovely [ˈlʌvli] 可爱的, happy [ˈhæpi] 快乐的",
        "✅[iː] 重读开音节，特例：police [pəˈliːs] 警察, machine [məˈʃiːn] 机器",
        "✅不发音 ✤ 特例：business [ˈbɪznəs] 生意；事务",
        "* y是半元音，在非词首时用作元音字母，与 i 的发音规则相同。除了大小名之外还有一个特例。",
        "",
        "#o#",
        "☑️[əʊ] 重读开音节; 或闭音节st、ld、ll前：go [ɡəʊ] 去, home [həʊm] 家, cold [kəʊld] 冷的, roll",
        "☑️[ɒ] 重读闭音节：hot [hɒt] 热的, dog [dɒɡ] 狗",
        "☑️[ə] 弱读：today [təˈdeɪ] 今天, tonight [təˈnaɪt] 今晚",
        "☑️[ʌ] 重读开音节, m/n/v/th 前：love [lʌv] 爱, money [ˈmʌni] 钱",
        "✅[uː] 很少：do [duː] 做, move [muːv] 移动, to [tuː] 到；向, who [huː] 谁",
        "✅[ʊ] ✤ 极少：woman [ˈwʊmən] 女人, wolf [wʊlf] 狼",
        "✅[ɪ] ✤ 特例, women：women [ˈwɪmɪn] 女人（复数）",
        "✅[ʌ] ✤ w 后, 特例：one [wʌn] 一；一个, once [wʌns] 一次；曾经",
        "* o弱读不会发[ɪ]。除了三个基本发音，记住m/n/v/th 前的即可。",
        "",
        "#u#",
        "☑️[juː] 重读开音节：cute [kjuːt] 可爱的, music [ˈmjuːzɪk] 音乐",
        "☑️[ʌ] 重读闭音节：cup [kʌp] 杯子, bus [bʌs] 公共汽车",
        "☑️[ə] 弱读：support [səˈpɔːt] 支持, supply [səˈplaɪ] 供应",
        "✅[ɪ] ✤ 弱读,极少：minute [ˈmɪnɪt] 分钟",
        "☑️[uː] 重读开音节, s/l/j/r(山岭巨人)后(这些辅音后发不出[ju:]，会发[u:])：rule [ruːl] 规则, June [dʒuːn] 六月",
        "✅[ʊ] put/push/full等，p/b/f后大部分发[ʊ]：put [pʊt] 放, pull [pʊl] 拉",
        "✅[e] ✤ 特例：bury [ˈberi] 埋葬",
        "* w也是半元音，但不能单独用做元音，所以未列在此处；除了大小名，还能读[uː]或[ʊ]（U是元音字母，但其字母音[ju:]不是一个元音，是辅音[j]+元音[u:]，所以也可只发元音[u:]。而[ʌ]是由[ʊ]演变而来，但有些词还保留了发[ʊ]，所以也能发[ʊ]。[uː][ʊ]也能算作字母U的大小名）。",
        "",
        "",
        "===================",
        "三、辅音字母组合：",
        "===================",
        "",
        "变音（CHANGED SOUNDS）：",
        "",
        "* 组合后发一个新的音，不再读原来的字母音。",
        "",
        "#th#",
        "✅[θ] 在两头：think [θɪŋk] 想, three [θriː] 三",
        "✅[ð] 在中间；在代介连副冠中：this [ðɪs] 这个, mother [ˈmʌðə] 母亲",
        "",
        "#ch#",
        "☑️[tʃ] chair [tʃeə] 椅子",
        "✅[k] 少数词，s后或r前：school [skuːl] 学校, Christmas [ˈkrɪsməs] 圣诞节",
        "✅[ʃ] ✤ 极少：chef [ʃef] 厨师",
        "✅[dʒ] ✤ 极少：sandwich [ˈsændwɪdʒ] 三明治",
        "",
        "#tch#",
        "☑️[tʃ] watch [wɒtʃ] 观看；手表, catch [kætʃ] 抓住",
        "",
        "#sh#",
        "☑️[ʃ] fish [fɪʃ] 鱼, sheep [ʃiːp] 绵羊",
        "",
        "#ph#",
        "☑️[f] phone [fəʊn] 电话, photo [ˈfəʊtəʊ] 照片",
        "",
        "#gh#",
        "☑️[g] 词首、音节头部：ghost [ɡəʊst] 鬼；幽灵, spaghetti [spəˈɡeti] 意大利面",
        "✅不发音 在ght, igh, eigh, 一些ough中：night [naɪt] 夜晚, high [haɪ] 高的, though [ðəʊ] 虽然；不过, through [θruː] 穿过；通过",
        "☑️[f] 在词尾：rough [rʌf] 粗糙的；艰难的, laugh [lɑːf] 笑",
        "",
        "#ds#",
        "☑️[dz] woods [wʊdz] 树林, words [wɜːdz] 单词（复数）",
        "",
        "#ts#",
        "☑️[ts] its [ɪts] 它的, cats [kæts] 猫（复数）",
        "",
        "#dr#",
        "☑️[dr] draw [drɔː] 画；拉, dream [driːm] 梦；做梦",
        "",
        "#tr#",
        "☑️[tr] tree [triː] 树, try [traɪ] 尝试；努力",
        "",
        "#sc#",
        "✅[sk] 需浊化成[sg]：scare [skeə] 惊吓；使害怕, scale [skeɪl] 规模；秤；鳞片",
        "✅[s] e/i/y前：scene [siːn] 场景；景色, science [ˈsaɪəns] 科学",
        "",
        "有不发音的字母（SILENT LETTERS）：",
        "",
        "* 组合中有一个字母“沉默”，只读剩下的音。",
        "",
        "#ck#",
        "☑️[k] duck [dʌk] 鸭子, clock [klɒk] 钟",
        "",
        "#dg#",
        "☑️[dʒ] bridge [brɪdʒ] 桥, judge [dʒʌdʒ] 法官；判断",
        "",
        "#ng#",
        "✅[ŋ] ng结尾：sing [sɪŋ] 唱歌, long [lɒŋ] 长的",
        "✅[ŋg] ng在词中，后接元音：singer [ˈsɪŋə] 歌手, longer [ˈlɒŋɡə] 更长的；更久的",
        "",
        "#wh#",
        "✅[w] h 不发音：what [wɒt] 什么, white [waɪt] 白色",
        "✅[h] 后接o时, w不发音：who [huː] 谁, whole [həʊl] 整个的；全部的",
        "",
        "#gn#",
        "✅[n] g 不发音：gnome [nəʊm] 土地神；小矮人, sign [saɪn] 标志；签名",
        "",
        "#kn#",
        "✅[n] k 不发音：knee [niː] 膝盖, know [nəʊ] 知道",
        "",
        "#mb#",
        "✅[m] b 不发音：lamb [læm] 羔羊, comb [kəʊm] 梳子",
        "",
        "#bt#",
        "✅[t] b 不发音：debt [det] 债务（b 不发音）, doubt [daʊt] 怀疑（b 不发音）",
        "",
        "#mn#",
        "✅[m] n 不发音：autumn [ˈɔːtəm] 秋天, column [ˈkɒləm] 柱；专栏",
        "",
        "#ps#",
        "✅[s] p 不发音：psalm [sɑːm] 赞美诗；圣歌, psychology [saɪˈkɒlədʒi] 心理学",
        "",
        "#rh#",
        "✅[r] h 不发音：rhyme [raɪm] 韵；押韵, rhythm [ˈrɪðəm] 节奏",
        "",
        "#wr#",
        "✅[r] w 不发音：write [raɪt] 写, wrong [rɒŋ] 错误的",
        "",
        "特殊的（SPECIAL）：",
        "",
        "#qu#",
        "☑️[kw] queen [kwiːn] 女王, quick [kwɪk] 快的",
        "",
        "#gu#",
        "✅[ɡ] u 不发音：guest [ɡest] 客人, guide [ɡaɪd] 导游；引导",
        "",
        "===================",
        "四、元音字母组合：",
        "===================",
        "",
        "* 通用规律：重读音节中一般读第一个字母的大名或闭音节短音；非重读音节中一般读 [ə] 或 [ɪ]。",
        "",
        "#ai#, #ay#",
        "☑️[eɪ] rain [reɪn] 雨, day [deɪ] 天；白天",
        "✅[e] ✤ 极少：said [sed] 说（say 过去式）, says [sez] 说（say 第三人称单数）, again [əˈɡen] 再一次；又, against [əˈɡenst] 反对；靠着",
        "",
        "#au#, #aw#",
        "☑️[ɔː] autumn [ˈɔːtəm] 秋天, saw [sɔː] 锯；看见（see 过去式）",
        "",
        "#au#",
        "✅[ɑː] 美音常发为[æ]：laugh [lɑːf] 笑, aunt [ɑːnt] 姑妈；阿姨",
        "✅[ɒ] ✤ 极少。多音节中，s前：sausage [ˈsɒsɪdʒ] 香肠, because [bɪˈkɒz] 因为",
        "",
        "#ea#",
        "☑️[iː] tea [tiː] 茶, eat [iːt] 吃",
        "✅[e] 后跟th/d/t(太后打他)：head [hed] 头, bread [bred] 面包, weather [ˈweðə] 天气",
        "✅[eɪ] ✤ 极少：break [breɪk] 打破；休息, great [ɡreɪt] 伟大的；极好的, steak [steɪk] 牛排",
        "✅[ɪə] ✤ 极少：idea [aɪˈdɪə] 主意；想法, theater [ˈθiːətə] 剧院；戏剧, area [ˈeəriə] 区域；面积",
        "✅[iːə] ✤ 极少：real [rɪəl] 真实的",
        "",
        "#ee#",
        "☑️[iː] see [siː] 看见, tree [triː] 树",
        "",
        "#ei#, #ey#",
        "☑️[eɪ] eight [eɪt] 八, they [ðeɪ] 他们",
        "✅[iː] ei在s/c(生菜)后：key [kiː] 钥匙；关键, receive [rɪˈsiːv] 收到",
        "☑️[i] 词尾弱读，变[ɪ]为[i]：valley [ˈvæli] 山谷, monkey [ˈmʌŋki] 猴子",
        "✅[aɪ] ✤ 极少：height [haɪt] 高度, either [ˈaɪðə] 两者之一；任一",
        "",
        "#eo#",
        "✅[iː] ✤ 极少：people [ˈpiːpl] 人们",
        "✅[e] ✤ 极少：leopard [ˈlepəd] 豹",
        "✅[ɪə] ✤ 极少：theory [ˈθɪəri] 理论；学说",
        "✅[ɪ] ✤ 极少：pigeon [ˈpɪdʒɪn] 鸽子",
        "✅[ɪəʊ] ✤ 极少：video [ˈvɪdɪəʊ] 视频；电视",
        "",
        "#eu#, #ew#",
        "☑️[juː] neutral [ˈnjuːtrəl] 中立的, new [njuː] 新的",
        "✅[uː] ew在l/j/ch/r(辣椒炒肉)后：pseudo [ˈsjuːdəʊ] 假的；冒充的, blew [bluː] 吹（blow 过去式）",
        "",
        "#ew#",
        "✅[aʊ] ✤ 极少：sew [səʊ] 缝纫",
        "",
        "#ie#",
        "☑️[aɪ] 在词尾：pie [paɪ] 馅饼, tie [taɪ] 领带；系",
        "☑️[iː] chief [tʃiːf] 首领；主要的, field [fiːld] 田野；领域",
        "✅[e] ✤ 极少：friend [frend] 朋友",
        "✅[aɪə] ✤ 在n/t(牛头)前：quiet [ˈkwaɪət] 安静的, diet [ˈdaɪət] 饮食；节食",
        "",
        "#oa#",
        "☑️[əʊ] boat [bəʊt] 小船, coat [kəʊt] 外套",
        "✅[ɔː] ✤ 极少：broad [brɔːd] 宽的；广泛的, abroad [əˈbrɔːd] 在国外；到国外",
        "",
        "#oe#",
        "☑️[əʊ] toe [təʊ] 脚趾, goes [ɡəʊz] 去（go 的第三人称单数）",
        "✅[uː] ✤ 极少：shoe [ʃuː] 鞋, canoe [kəˈnuː] 独木舟",
        "✅[iː] ✤ 极少：phoenix [ˈfiːnɪks] 凤凰；不死鸟, Phoebe [ˈfiːbi] 福柏；月亮",
        "",
        "#oi#, #oy#",
        "✅[ɔɪ] [ɔɪ]是oi/oy的专属音；oi/oy也是[ɔɪ]的专属字母组合：oil [ɔɪl] 油, boy [bɔɪ] 男孩",
        "",
        "#oo#",
        "☑️[uː] moon [muːn] 月亮, food [fuːd] 食物",
        "☑️[ʊ] book [bʊk] 书, good [ɡʊd] 好的",
        "✅[ʌ] ✤ 极少：blood [blʌd] 血, flood [flʌd] 洪水",
        "",
        "#ou#, #ow#",
        "✅[aʊ] [aʊ]是ou/ow的专属音：out [aʊt] 出去；外面, how [haʊ] 怎样；如何",
        "☑️[əʊ] shoulder [ˈʃəʊldə] 肩膀, snow [snəʊ] 雪",
        "",
        "#ou#",
        "☑️[ʌ] touch [tʌtʃ] 触摸, young [jʌŋ] 年轻的",
        "☑️[uː] soup [suːp] 汤, group [ɡruːp] 组；群",
        "✅[ʊ] oul中, l不发音：could [kʊd] 能（can 过去式）, should [ʃʊd] 应该, would [wʊd] 将会（will 过去式）",
        "☑️[ɔː] bought [bɔːt] 买（buy 过去式）, fought [fɔːt] 打（fight 过去式）",
        "☑️[ə] 弱读(非重读)时：famous [ˈfeɪməs] 著名的, nervous [ˈnɜːvəs] 紧张的",
        "",
        "#ue#",
        "☑️[uː] blue [bluː] 蓝色, true [truː] 真实的",
        "☑️[juː] cue [kjuː] 提示；球杆, due [djuː] 到期的；预期的",
        "",
        "#ui#",
        "☑️[uː] fruit [fruːt] 水果, juice [dʒuːs] 果汁",
        "☑️[juː] nuisance [ˈnjuːsəns] 麻烦事；讨厌的人",
        "✅[ɪ] ✤ 少数：build [bɪld] 建造, biscuit [ˈbɪskɪt] 饼干, quilt [kwɪlt] 被子, guitar [ɡɪˈtɑː] 吉他",
        "✅[uːɪ] ✤ 极少：fluid [ˈfluːɪd] 液体；流动的, ruin [ˈruːɪn] 毁坏；废墟",
        "",
        "#uy#",
        "☑️[aɪ] buy [baɪ] 买, guy [ɡaɪ] 家伙；小伙子",
        "",
        "===================",
        "五、元音+辅音字母组合：",
        "===================",
        "",
        "r 音节：",
        "",
        "#ar#",
        "☑️[ɑː] car [kɑː] 汽车, star [stɑː] 星星",
        "☑️[ə] 弱读：dollar [ˈdɒlə] 美元",
        "✅[ɔː] w后：war [wɔː] 战争, quarter [ˈkwɔːtə] 四分之一；一刻钟",
        "",
        "#er#",
        "☑️[ɜː] her [hɜː] 她的；她, term [tɜːm] 学期；术语",
        "☑️[ə] 弱读：teacher [ˈtiːtʃə] 老师, water [ˈwɔːtə] 水",
        "",
        "#ir#",
        "☑️[ɜː] bird [bɜːd] 鸟, girl [ɡɜːl] 女孩",
        "",
        "#or#",
        "☑️[ɔː] fork [fɔːk] 叉子, horse [hɔːs] 马",
        "☑️[ə] 弱读：doctor [ˈdɒktə] 医生",
        "✅[ɜː] w 后：word [wɜːd] 单词, work [wɜːk] 工作",
        "",
        "#ur#",
        "☑️[ɜː] nurse [nɜːs] 护士, turn [tɜːn] 转；轮流",
        "☑️[ə] 弱读：Saturday [ˈsætədeɪ] 星期六, surprise [səˈpraɪz] 惊讶；使惊讶",
        "",
        "元音组合 + r：",
        "",
        "#air#",
        "☑️[eə] air [eə] 空气, hair [heə] 头发",
        "",
        "#ear#",
        "☑️[ɪə] ear [ɪə] 耳朵, hear [hɪə] 听见",
        "✅[eə] 在b/p/w(背叛我)后：bear [beə] 熊；忍受, pear [peə] 梨",
        "✅[ɜː] 在单词开头或中间：earth [ɜːθ] 地球；泥土, learn [lɜːn] 学习",
        "✅[ɑː] ✤ 就heart及其变形：heart [hɑːt] 心脏, hearty [ˈhɑːti] 丰盛的；真诚的",
        "",
        "#our#",
        "☑️[ɔː] four [fɔː] 四, your [jɔː] 你的",
        "☑️[aʊə] hour [ˈaʊə] 小时, our [ˈaʊə] 我们的",
        "✅[ʊə] ✤ 极少：tour [tʊə] 旅行；观光",
        "✅[ɜː] ✤ 极少：journey [ˈdʒɜːni] 旅程；旅行",
        "",
        "#eir#",
        "☑️[eə] their [ðeə] 他们的, heir [eə] 继承人",
        "✅[ɪə] s/w后：weird [wɪəd] 怪异的",
        "",
        "#eer#",
        "☑️[ɪə] deer [dɪə] 鹿, beer [bɪə] 啤酒",
        "",
        "#oar#",
        "☑️[ɔː] board [bɔːd] 板；董事会, roar [rɔː] 吼叫；咆哮",
        "",
        "#oor#",
        "☑️[ɔː] door [dɔː] 门, floor [flɔː] 地板；楼层",
        "",
        "#ier#",
        "☑️[ɪə] fierce [fɪəs] 凶猛的；猛烈的",
        "",
        "re 音节：",
        "",
        "#are#",
        "☑️[eə] care [keə] 关心；照顾, dare [deə] 敢于",
        "✅[ɑː] ✤ 单词 are 本身：are [ɑː] 是（be 动词）",
        "",
        "#ere#",
        "☑️[ɪə] here [hɪə] 这里",
        "✅[eə] th/wh后：there [ðeə] 那里, where [weə] 哪里",
        "✅[ɜː] ✤ 极少：were [wɜː] 是（be 的过去式）",
        "",
        "#ire#",
        "☑️[aɪə] fire [ˈfaɪə] 火, tired [ˈtaɪəd] 疲倦的",
        "",
        "#ore#",
        "☑️[ɔː] more [mɔː] 更多",
        "",
        "#ure#",
        "☑️[jʊə] pure [pjʊə] 纯的, cure [kjʊə] 治愈；治疗",
        "✅[ʊə] ✤ 极少，s后(发不出j音)：sure [ʃʊə] 确定的",
        "",
        "特例：r 前后均为元音字母：",
        "",
        "* r 前后均为元音字母时，r 前的元音字母有时读对应的短音，有时读 re 音节中的发音，需要按单词记。",
        "",
        "#a#",
        "☑️[eə] parent [ˈpeərənt] 父亲；母亲, Mary [ˈmeəri] 玛丽",
        "☑️[æ] paragraph [ˈpærəɡrɑːf] 段落, Paris [ˈpærɪs] 巴黎",
        "",
        "#e#",
        "☑️[ɪə] zero [ˈzɪərəʊ] 零, serious [ˈsɪəriəs] 严肃的；严重的",
        "☑️[e] very [ˈveri] 非常, America [əˈmerɪkə] 美国；美洲",
        "",
        "#i#",
        "☑️[aɪə] environment [ɪnˈvaɪərənmənt] 环境",
        "☑️[ɪ] spirit [ˈspɪrɪt] 精神；心灵",
        "",
        "#o#",
        "☑️[ɔː] story [ˈstɔːri] 故事, boring [ˈbɔːrɪŋ] 令人厌烦的",
        "☑️[ɒ] forest [ˈfɒrɪst] 森林, orange [ˈɒrɪndʒ] 橙子；橙色",
        "",
        "#u#",
        "☑️[jʊə] during [ˈdjʊərɪŋ] 在……期间",
        "",
        "元音 + l：",
        "",
        "#al#",
        "✅[ɔː] 在l/k(冷库)前：ball [bɔːl] 球, talk [tɔːk] 谈话",
        "✅[ɑː] 在m/f(麻烦)前：half [hɑːf] 一半, calm [kɑːm] 平静的",
        "✅[ɔːl] 不在冷库和麻烦前时：also [ˈɔːlsəʊ] 也；而且, salt [sɔːlt] 盐",
        "✅[æl] ✤ 特例：shall [ʃæl] 将；会",
        "",
        "===================",
        "六、特殊结构：",
        "===================",
        "",
        "其他特殊组合（EX · IND · ILD · IGH · OLD · OST · OUL）：",
        "",
        "#ex#",
        "☑️[ɪks] 弱读：excuse [ɪksˈkjuːz] 原谅；借口, expensive [ɪksˈpensɪv] 昂贵的",
        "✅[eks] 重读：excellent [ˈeksələnt] 极好的, exercise [ˈeksəsaɪz] 锻炼；练习",
        "☑️[ɪɡz] example [ɪɡˈzɑːmpl] 例子, exact [ɪɡˈzækt] 精确的",
        "",
        "#ind#",
        "☑️[aɪnd] find [faɪnd] 找到, behind [bɪˈhaɪnd] 在……后面",
        "",
        "#ild#",
        "☑️[aɪld] child [tʃaɪld] 孩子, wild [waɪld] 野生的",
        "",
        "#igh#",
        "☑️[aɪ] high [haɪ] 高的, light [laɪt] 光；轻的",
        "",
        "#old#",
        "☑️[əʊld] told [təʊld] 告诉（tell 过去式）, cold [kəʊld] 冷的",
        "",
        "#ost#",
        "☑️[əʊst] most [məʊst] 大多数, post [pəʊst] 邮政；邮寄",
        "",
        "常见词尾发音：",
        "",
        "#ture#",
        "☑️[tʃə] picture [ˈpɪktʃə] 图画；照片, nature [ˈneɪtʃə] 自然",
        "",
        "#sure#",
        "✅[ʒə] 元音后：measure [ˈmeʒə] 测量, pleasure [ˈpleʒə] 快乐",
        "☑️[ʃə] censure [ˈsenʃə] 责难；指责",
        "",
        "#tion#",
        "☑️[ʃn] station [ˈsteɪʃən] 车站, action [ˈækʃən] 行动",
        "✅[tʃən] s 后：question [ˈkwestʃən] 问题",
        "",
        "#sion#",
        "☑️[ʃən] mission [ˈmɪʃən] 任务；使命, tension [ˈtenʃən] 紧张",
        "✅[ʒən] 元音后：vision [ˈvɪʒən] 视力；愿景, decision [dɪˈsɪʒən] 决定",
        "",
        "#stle#",
        "✅[sl] t 不发音：whistle [ˈwɪsl] 口哨, castle [ˈkɑːsl] 城堡",
        "",
        "#sten#",
        "✅[sən] t 不发音：listen [ˈlɪsn] 听, fasten [ˈfɑːsn] 系紧；扣牢",
        "",
        "#ous#",
        "☑️[əs] 弱读：famous [ˈfeɪməs] 著名的, nervous [ˈnɜːvəs] 紧张的",
        "",
        "#ful#",
        "☑️[fəl] helpful [ˈhelpfl] 有帮助的, careful [ˈkeəfl] 小心的",
        "",
        "#ign#",
        "✅[aɪn] g 不发音：sign [saɪn] 标志；签名, design [dɪˈzaɪn] 设计",
        "",
        "#ing#",
        "☑️[ɪŋ] 弱读：singing [ˈsɪŋɪŋ] 唱歌, playing [ˈpleɪɪŋ] 玩（现在分词）",
        "",
        "#ed#",
        "✅[t] 清辅音后：worked [wɜːkt] 工作（work 过去式）",
        "✅[d] 浊辅音、元音后：played [pleɪd] 玩（play 过去式）",
        "☑️[ɪd] t、d 后, 弱读：wanted [ˈwɒntɪd] 想要（want 过去式）",
        "",
        "#ment#",
        "☑️[mənt] movement [ˈmuːvmənt] 运动；移动, development [dɪˈveləpmənt] 发展",
        "",
        "#ness#",
        "☑️[nəs] happiness [ˈhæpinəs] 幸福, kindness [ˈkaɪndnəs] 善良",
        "",
        "#dom#",
        "☑️[dəm] freedom [ˈfriːdəm] 自由, kingdom [ˈkɪŋdəm] 王国",
        "",
        "#able#",
        "☑️[əbəl] 弱读：comfortable [ˈkʌmftəbl] 舒适的, readable [ˈriːdəbl] 可读的",
        "",
        "#tial#",
        "☑️[ʃəl] partial [ˈpɑːʃl] 部分的；偏袒的, essential [ɪˈsenʃl] 必要的",
        "",
        "#que#",
        "☑️[k] unique [juˈniːk] 独特的, technique [tekˈniːk] 技术；技巧",
        "",
        "#gue#",
        "✅[ɡ] u 不发音：dialogue [ˈdaɪəlɒɡ] 对话, catalogue [ˈkætəlɒɡ] 目录",
        "",
        "#cial#",
        "☑️[ʃəl] special [ˈspeʃl] 特别的；特殊的, social [ˈsəʊʃl] 社会的；社交的",
        "",
        "#tious#, #cious#",
        "☑️[ʃəs] cautious [ˈkɔːʃəs] 谨慎的, precious [ˈpreʃəs] 珍贵的",
        "",
        "#ic#",
        "☑️[ɪk] 弱读：music [ˈmjuːzɪk] 音乐, magic [ˈmædʒɪk] 魔法；魔术",
        "",
        "#ive#",
        "☑️[ɪv] 弱读：active [ˈæktɪv] 积极的；活跃的, give [ɡɪv] 给",
        "",
        "#ity#",
        "☑️[əti] 弱读：ability [əˈbɪləti] 能力",
        "",
        "#age#",
        "☑️[ɪdʒ] 弱读：village [ˈvɪlɪdʒ] 村庄, message [ˈmesɪdʒ] 消息；信息",
        "",
        "#ate#",
        "☑️[ət] 弱读：chocolate [ˈtʃɒklət] 巧克力, private [ˈpraɪvət] 私人的；私有的",
        "",
        "#ible#",
        "☑️[əbl] 弱读：possible [ˈpɒsəbl] 可能的, terrible [ˈterəbl] 可怕的；糟糕的",
        "",
        "#ance#, #ence#",
        "☑️[əns] 弱读：distance [ˈdɪstəns] 距离, difference [ˈdɪfrəns] 不同；差异",
        "",
        "#al#",
        "☑️[əl] 弱读：natural [ˈnætʃrəl] 自然的",
        "",
        "#less#",
        "☑️[ləs] careless [ˈkeələs] 粗心的, useless [ˈjuːsləs] 无用的",
        "",
        "#er#, #est#",
        "☑️[ə] 弱读：teacher [ˈtiːtʃə] 老师",
        "☑️[ɪst] 弱读：fastest [ˈfɑːstɪst] 最快的",
        "",
        "#ly#",
        "☑️[li] quickly [ˈkwɪkli] 迅速地；快地, happily [ˈhæpɪli] 高兴地；快乐地",
        "",
        "#ies#",
        "☑️[ɪz] 弱读：families [ˈfæmɪliz] 家庭（复数）",
        "",
        "#ves#",
        "☑️[vz] knives [naɪvz] 刀（复数）, leaves [liːvz] 叶子（复数）",
      ].join("\n");
    },

    showMemoForLetters(letters) {
      this.levelMemoKey = (letters || "").trim();
      this.showLevelMemoBox = true;
    },

    openLevelMemoEditor() {
      this.levelMemoDraft = this.levelMemo;
      this.showLevelMemoExitConfirm = false;
      this.showLevelMemoResetConfirm = false;
      this.showLevelMemoEditor = true;
    },

    openLevelMemoResetConfirm() {
      this.showLevelMemoResetConfirm = true;
    },

    confirmResetLevelMemo() {
      this.levelMemoDraft = this.getDefaultLevelMemo();
      // 恢复后直接保存：把默认值写入 levelMemo 触发 settingArr watcher 落盘，
      // 无需用户再手动点「保存」按钮
      this.saveLevelMemo();
      this.showLevelMemoResetConfirm = false;
    },

    cancelResetLevelMemo() {
      this.showLevelMemoResetConfirm = false;
    },

    saveLevelMemo() {
      // 仅保存，不关闭编辑弹窗
      this.levelMemo = this.levelMemoDraft;
    },

    closeLevelMemoEditor() {
      // 点击「关闭」：有未保存内容时先确认是否保存
      if (this.levelMemoDraft === this.levelMemo) {
        this.showLevelMemoEditor = false;
        return;
      }
      this.showLevelMemoExitConfirm = true;
    },

    saveLevelMemoAndClose() {
      this.showLevelMemoExitConfirm = false;
      this.saveLevelMemo();
      this.showLevelMemoEditor = false;
    },

    discardLevelMemoAndClose() {
      this.levelMemoDraft = this.levelMemo;
      this.showLevelMemoExitConfirm = false;
      this.showLevelMemoEditor = false;
    },

    cancelLevelMemoExit() {
      this.showLevelMemoExitConfirm = false;
    },

    openRenameCategoryModal() {
      this.renameCategoryTab = 1;
      this.renameOldCategory = "";
      this.renameNewCategory = "";
      this.deleteCategoryName = "";
      this.showRenameCategoryModal = true;
    },

    closeRenameCategoryModal() {
      this.showRenameCategoryModal = false;
    },

    // 删除自建分类：仅移除单词上的该分类标记与分类顺序表，不删除任何单词
    confirmDeleteCategory() {
      const name = (this.deleteCategoryName || "").trim();
      if (!name) {
        this.closeRenameCategoryModal();
        return;
      }
      const newList = this.wordList.map((word) => {
        if (!word.require) return { ...word };
        const parts = word.require
          .split(" ")
          .map((s) => s.trim())
          .filter((s) => s !== "");
        if (!parts.includes(name)) return { ...word };
        return { ...word, require: parts.filter((p) => p !== name).join(" ") };
      });
      // 重新赋值给 wordList，触发自动存盘并自动更新可选分类
      this.wordList = newList;
      this.invalidateSegmentCache();
      // 删除该分类的顺序表
      const cats = this.wordOrderTables.categories;
      if (Object.prototype.hasOwnProperty.call(cats, name))
        this.$delete(cats, name);
      // 同步移除筛选框中的该分类
      if (this.requireLevel) {
        const lv = this.requireLevel
          .split(" ")
          .map((s) => s.trim())
          .filter((s) => s !== "");
        this.requireLevel = lv.filter((p) => p !== name).join(" ");
      }
      this.closeRenameCategoryModal();
    },

    confirmRenameCategory() {
      const oldName = (this.renameOldCategory || "").trim();
      const newName = (this.renameNewCategory || "").trim();
      if (!oldName || !newName || oldName === newName) {
        this.closeRenameCategoryModal();
        return;
      }
      // 将 wordList 复制到新数组，避免修改过程中触发保存
      const newList = this.wordList.map((word) => {
        if (word.require) {
          const parts = word.require
            .split(" ")
            .map((s) => s.trim())
            .filter((s) => s !== "");
          const updated = parts.map((p) => (p === oldName ? newName : p));
          return { ...word, require: updated.join(" ") };
        }
        return { ...word };
      });
      // 重新赋值给 wordList，触发自动存盘并自动更新可选分类
      this.wordList = newList;
      this.invalidateSegmentCache();
      // 同步重命名顺序表中的分类 key，保持该分类内原有顺序
      const cats = this.wordOrderTables.categories;
      const oldOrder = cats[oldName] ? cats[oldName].slice() : [];
      const merged = cats[newName] ? cats[newName].slice() : [];
      for (const key of oldOrder) {
        if (!merged.includes(key)) merged.push(key);
      }
      if (merged.length) this.$set(cats, newName, merged);
      if (Object.prototype.hasOwnProperty.call(cats, oldName))
        this.$delete(cats, oldName);
      // 同步更新筛选框中的分类名
      if (this.requireLevel) {
        const lv = this.requireLevel
          .split(" ")
          .map((s) => s.trim())
          .filter((s) => s !== "");
        this.requireLevel = lv
          .map((p) => (p === oldName ? newName : p))
          .join(" ");
      }
      this.closeRenameCategoryModal();
    },

    async cacheMedia() {
      const arrAllSound = [
        0,
        1,
        2,
        3,
        4,
        5,
        6,
        7,
        8,
        9,
        10,
        11,
        12,
        13,
        14,
        15,
        16,
        17,
        18,
        19,
        21,
        22,
        23,
        24,
        25,
        26,
        27,
        28,
        29,
        31,
        32,
        33,
        34,
        35,
        36,
        37,
        38,
        39,
        51,
        52,
        53,
        54,
        55,
        56,
        57,
        58,
        59,
        60,
        61,
        62,
        63,
        64,
        201,
        "a",
        "b",
        "c",
        "d",
        "e",
        "f",
        "g",
        "h",
        "i",
        "j",
        "k",
        "l",
        "m",
        "n",
        "o",
        "p",
        "q",
        "r",
        "s",
        "t",
        "u",
        "v",
        "w",
        "x",
        "y",
        "z",
        "wrong",
        "right",
      ];
      for (let i = 0; i < arrAllSound.length; i++) {
        let audioPath = "";
        if (arrAllSound[i] == "wrong" || arrAllSound[i] == "right")
          audioPath =
            this.urla.split("/api/")[0] + "/static/" + arrAllSound[i] + ".mp3";
        else
          audioPath =
            this.urla.split("/api/")[0] +
            "/static/ipa/" +
            arrAllSound[i] +
            ".mp3";
        const response = await fetch(audioPath);
        if (!response.ok) throw new Error("下载失败");
        const blob = await response.blob();
        localforage
          .setItem(audioPath, blob)
          .then(() => {})
          .catch(() => {});
      }
    },

    readFromCache(audioPath) {
      let vmm = this;
      localforage
        .getItem(audioPath)
        .then(function (value) {
          vmm.audio.src = URL.createObjectURL(value);
          vmm.audio.play();
        })
        .catch(function () {
          vmm.currentAudioPlay(audioPath);
          return;
        });
    },

    letterRead(item) {
      if (window.speechSynthesis) window.speechSynthesis.cancel();
      if (this.audio) this.audio.pause();
      if (this.currentAudio) {
        this.currentAudio.pause();
        this.currentAudio = null;
      }
      if (this.audioRecorded) this.audioRecorded.pause();
      if (this.onRecPlay) this.onRecPlay = false;
      if (this.intervalId) clearInterval(this.intervalId);
      if (this.speechInterval) clearInterval(this.speechInterval);
      if (this.audioRecorded && this.audioRecorded.removeEventListener) {
        this.audioRecorded.removeEventListener("ended", this.endRecPlay, false);
      }
      // 单词朗读/释义朗读的 ended 回调注册在 hookWordEnd / hookDefEnd 里，
      // 旧代码移除的 endUtter 从未注册过，导致这些回调残留。改为移除真实回调。
      this.removeWordEndHooks();
      this.removeDefEndHooks();
      if (item && item.trim() !== "") {
        let i = 0;
        item = item + " ";
        const max = item.length;
        this.intervalId = setInterval(() => {
          if (this.currentAudio) {
            this.currentAudio.pause();
            this.currentAudio = null;
          }
          if (item[i] !== " ") {
            const audioPath =
              this.urla.split("/api/")[0] +
              "/static/ipa/" +
              item[i].toLowerCase() +
              ".mp3";
            this.readFromCache(audioPath);
          }
          i++;
          if (i >= max) {
            clearInterval(this.intervalId);
            this.handleRead();
          }
        }, 1000);
      } else this.handleRead();
    },

    // 题型五：从上一组带过来的错题再次作答时，只记录对错，
    // 不再改掌握程度/检测日期/收藏（与"本组错题复习"的 isReview 行为一致）
    isQuickCarryOver(word) {
      return this.showQuickTest1 && this.quickCarryOverWords.indexOf(word) !== -1;
    },

    // 右上角进度 x：累计已完成测试的新词数。
    // 同一个词只计一次；错题重测（isReview / 题型五接力错题）不计。
    countTestedNew(word) {
      if (!this.isTesting) return;
      if (this.isReview || this.isQuickCarryOver(word)) return;
      if (!word || this.testedCountedWords.indexOf(word) !== -1) return;
      this.testedCountedWords.push(word);
      this.testedNewCount = this.testedCountedWords.length;
    },

    // 统一解析逗号分隔的掌握程度字段：user1/user2 为"级别,收藏标记,日期"，
    // temp3 为"user1错标,user2错标"。缺字段时回退默认值，避免散落的
    // split(",")[n] 取到 undefined 拼出 "xxx,undefined" 之类脏数据。
    parseMastery(str) {
      const parts = String(str == null ? "" : str).split(",");
      const pick = (i, fallback) =>
        parts[i] === undefined || parts[i] === "" ? fallback : parts[i];
      return { level: pick(0, "0"), fav: pick(1, "0"), date: pick(2, "0") };
    },

    // 题型五：某词累计答错次数 +1，返回累计值。按词对象引用计数，
    // 跨组接力仍是同一对象，因此切组不会丢失累计；不写入词表文件。
    bumpQuickWrongCount(word) {
      if (!word) return 0;
      let entry = null;
      for (let i = 0; i < this.quickWrongCounts.length; i++) {
        if (this.quickWrongCounts[i].word === word) {
          entry = this.quickWrongCounts[i];
          break;
        }
      }
      if (!entry) {
        entry = { word: word, count: 0 };
        this.quickWrongCounts.push(entry);
      }
      entry.count += 1;
      return entry.count;
    },

    // 题型五收藏判定：累计答错次数达到"答错 N 次后收藏"阈值（wrongAddToFav，
    // 默认 1 即首次答错）才写收藏位。接力错题重测也计入累计，否则"累计"
    // 无从生效；但掌握程度/检测日期仍由 skipMastery 控制，接力错题不改。
    favByQuickWrongCount(word) {
      const n = parseInt(this.wrongAddToFav, 10);
      const threshold = Number.isInteger(n) && n >= 1 ? n : 1;
      const count = this.bumpQuickWrongCount(word);
      if (count < threshold) return;
      const field = this.isUser2 ? "user2" : "user1";
      const fav = this.parseMastery(word[field]);
      if (fav.fav === "1") return;
      word[field] = fav.level + ",1," + fav.date;
    },

    answered(index, an) {
      // 同步守卫：同一行只结算一次。模板的 v-if 更新是异步的，
      // 同一 tick 内双击会在 DOM 更新前二次调用，导致掌握程度被加两次。
      if (this.testDone[index] === 2 || this.testDone[index] === 3) return;
      this.$set(this.tested, this.wordIndex - 1, 0);
      this.wordIndex = index + 1;
      this.$set(this.tested, index, 1);
      const word = this.studyWordList[index];
      this.countTestedNew(word);
      const skipMastery = this.isReview || this.isQuickCarryOver(word);
      const date = Date.now();
      const field = this.isUser2 ? "user2" : "user1";
      if (an == 1) {
        this.$set(this.testDone, index, 2);
        if (this.isTesting && !skipMastery) {
          const m = this.parseMastery(word[field]);
          const t = this.parseMastery(word.temp3);
          word[field] = Number(m.level) + 1 + "," + m.fav + "," + date;
          word.temp3 = this.isUser2 ? t.level + ",0" : "0," + t.fav;
        }
      } else {
        this.$set(this.testDone, index, 3);
        if (this.isTesting) {
          // 掌握程度/检测日期：isReview 与题型五接力错题均不改
          if (!skipMastery) {
            const m = this.parseMastery(word[field]);
            const t = this.parseMastery(word.temp3);
            word.temp3 = this.isUser2 ? t.level + ",1" : "1," + t.fav;
            word[field] =
              (this.disableAwareness ? "0," : "1,") + m.fav + "," + date;
          }
          // 收藏判定：题型五按每词累计答错次数（接力错题重测也计入），
          // 其他题型沿用原有的错题轮次判断
          if (this.showQuickTest1) {
            this.favByQuickWrongCount(word);
          } else if (!this.isReview && this.wrongNum == this.wrongAddToFav) {
            const fav = this.parseMastery(word[field]);
            word[field] = fav.level + ",1," + fav.date;
          }
        }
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
        window._hmt.push(["_trackPageview", "/wordReciter"]);
      }
    },

    // 设置落盘防抖：连续修改多个选项时合并成一次写入，
    // 避免设置面板里每点一下复选框就发一次 POST（本地缓存仍即时更新）
    saveSettingsDebounced() {
      if (this.settingsSaveTimer) clearTimeout(this.settingsSaveTimer);
      this.settingsSaveTimer = setTimeout(() => {
        this.settingsSaveTimer = null;
        this.saveNow();
      }, 500);
    },

    async saveNow() {
      // 设置先无条件落到浏览器本地缓存。settingArr 监听器在 settingLoaded
      // 为 false 时尚未写入，销毁前的最后一次改动会在这里兜底，避免丢失。
      window.localStorage.setItem(
        "wordReciterSettings",
        JSON.stringify(this.settingArr)
      );
      // 设置随词表一起写入 PDJ-WordList.txt，备份/还原词表时可同时恢复设置；
      // 词表尚未加载完成时不写文件（避免用空词表覆盖服务器文件），
      // 设置已保留在浏览器本地缓存，待后续保存时一并写入
      if (!this.wordListLoaded) return;
      await this.saveToWordListFile();
    },

    mediaClick() {
      const el = this.$refs.player;
      if (el.paused) {
        el.play();
      } else {
        el.pause();
      }
    },

    switchShowW() {
      this.showW = !this.showW;
      this.click();
    },
    async fullScreen() {
      if (this.isMobile && this.autoLoop) return;
      const el = this.$refs.player;
      try {
        if (!document.fullscreenElement) {
          // 进入全屏
          if (el.webkitEnterFullscreen) {
            // iOS 专用
            el.webkitEnterFullscreen();
          } else {
            await el.requestFullscreen();
          }
        } else {
          // 退出全屏
          await document.exitFullscreen();
        }
      } catch (err) {
        console.log("全屏失败", err);
      }
    },
    mediaLoop() {
      if (!this.autoLoop) return;
      this.playCount++;
      const el = this.$refs.player;
      if (this.playCount < this.maxCount) {
        setTimeout(() => {
          el.currentTime = 0;
          el.play();
        }, 2000);
      } else {
        this.playCount = 0;
        setTimeout(() => {
          this.toNextWord();
        }, 2000);
      }
    },

    toDic() {
      if (!this.isStudying) return;
      this.switchShow();
      this.dictationContent = "";
      this.showDic = true;
    },
    switchReadAll() {
      this.showReadAll = true;
      if (this.readCount !== 0) this.click();
    },

    prToggleSelectAll() {
      const newPrSelectedIndexes = {};
      if (this.prAllSelected) {
        this.prWordList.forEach((word, index) => {
          newPrSelectedIndexes[index] = true;
        });
      }
      this.prSelectedIndexes = newPrSelectedIndexes;
    },

    prGenerateHTML() {
      if (this.prSelectedWords.length === 0) {
        alert("请至少选择一个单词");
        return;
      }

      const htmlContent = this.prCreateHTMLTable();
      const blob = new Blob([htmlContent], { type: "text/html" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = `${this.prFileName}.html`;
      a.click();
      URL.revokeObjectURL(url);
    },

    prPrintDirectly() {
      if (this.prSelectedWords.length === 0) {
        alert("请至少选择一个单词");
        return;
      }

      const htmlContent = this.prCreateHTMLTable();
      const printWindow = window.open("", "_blank", "width=0,height=0");
      if (!printWindow) {
        alert("无法打开打印窗口，请允许浏览器弹窗权限");
        return;
      }
      printWindow.document.open();
      printWindow.document.write(htmlContent);
      printWindow.document.close();
      setTimeout(() => {
        printWindow.focus();
        printWindow.print();
        setTimeout(() => {
          printWindow.close();
        }, 500);
      }, 500);
    },

    prCreateHTMLTable() {
      if (this.selectedLayout === "layout1") {
        return this.createLayout1();
      } else if (this.selectedLayout === "layout2") {
        return this.createLayout2();
      } else {
        return this.createLayout3();
      }
    },

    createLayout1() {
      const columns = 10;
      const rowsPerPage = 100000;
      const totalSheets = Math.ceil(this.prSelectedWords.length / rowsPerPage);
      let html = `
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>${this.prFileName}</title>
    <style>
        @page {
            size: A4 landscape; /* A4横向排版 */
        }
        body {
            font-family: 'Microsoft YaHei', Arial, sans-serif;
            margin: 0;
            padding: 20px;
            background: white;
        }
        .prPage {
            page-break-after: always;
            margin-bottom: 20px;
        }
        .prPage:last-child {
            page-break-after: auto;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            border: 1px solid #000;
        }
        th, td {
            border-top: 1px solid #000;
            border-bottom: 1px solid #000;
            border-left: 1px dashed #000;
            border-right: 1px dashed #000;
            padding: 3px;
            text-align: left;
            font-size: 12px;
            height: 30px;
        }
        tr {
            page-break-inside: avoid;
        }
        thead {
            display: table-header-group;
        }
        thead th {
            border-top: 1px solid #000;
        }
        th:first-child, td:first-child {
            border-left: 1px solid #000;
        }
        th:last-child, td:last-child {
            border-right: 1px solid #000;
        }
        /* 单词列（第8列）左侧显示两条实线 */
        th:nth-child(9), td:nth-child(9) {
            border-left: 1px solid #000;
        }
        th {
            background-color: #f0f0f0;
            font-weight: bold;
            text-align: center;
        }
        .prRowNumber {
            text-align: center;
            width: 40px;
        }
        .prWordCell {
            font-weight: bold;
            width: 150px;
            font-size: 1em;
            text-align: center;
        }
        .prMeaningCell {
            width: 150px;
        }
        .prWritingCell {
            width: 80px;
        }
        .prCheckboxCell {
            text-align: center;
            width: 97px;
        }
        .prPageHeader {
            text-align: center;
            margin-bottom: 10px;
            font-size: 16px;
            font-weight: bold;
        }
        @media print {
            body {
                padding: 0;
            }
            .prPage {
                margin: 0;
            }
            @page {
              margin-top: 15mm; /* 上页边距（mm单位更适合打印） */
              margin-bottom: 15mm; /* 下页边距 */
            }
        }
    </style>
</head>
<body>
    `;

      for (let sheetIndex = 0; sheetIndex < totalSheets; sheetIndex++) {
        html += `<div class="prPage">`;
        html += `<div class="prPageHeader">${this.prFileName}</div>`;
        html += `<table>`;
        html += `<thead><tr>`;
        for (let col = 0; col < columns; col++) {
          if (col === 0) {
            html += `<th class="prRowNumber">序号</th>`;
          } else if (col === columns - 1) {
            html += `<th class="prCheckboxCell" style="width:61px">对错记录区</th>`;
          } else if (col === columns - 2) {
            html += `<th class="prWordCell">单词</th>`;
          } else if (col === columns - 3) {
            html += `<th class="prMeaningCell">释义</th>`;
          } else if (col === columns - 4) {
            html += `<th class="prCheckboxCell">对错记录区</th>`;
          } else {
            html += `<th class="prWritingCell">书写区${col}</th>`;
          }
        }
        html += `</tr></thead>`;
        html += `<tbody>`;
        const startIndex = sheetIndex * rowsPerPage;
        const endIndex = Math.min(
          startIndex + rowsPerPage,
          this.prSelectedWords.length
        );

        for (let i = startIndex; i < endIndex; i++) {
          const word = this.prSelectedWords[i];
          html += `<tr>`;

          for (let col = 0; col < columns; col++) {
            if (col === 0) {
              html += `<td class="prRowNumber">${i + 1}</td>`;
            } else if (col === columns - 1) {
              html += `<td class="prCheckboxCell" style="width:61px">□ □ □</td>`;
            } else if (col === columns - 2) {
              if (this.printWithPron && word.pronunciation?.split(" ")[1])
                html += `<td class="prWordCell">${
                  word.word
                }  <span style="font-weight: normal; font-size: 0.7em">${
                  word.pronunciation.split(" ")[1]
                }</span></td>`;
              else html += `<td class="prWordCell">${word.word}</td>`;
            } else if (col === columns - 3) {
              html += `<td class="prMeaningCell">${word.partOfSpeech}</td>`;
            } else if (col === columns - 4) {
              html += `<td class="prCheckboxCell">□ □ □ □ □</td>`;
            } else {
              html += `<td class="prWritingCell">&nbsp;</td>`;
            }
          }

          html += `</tr>`;
        }
        html += `</tbody>`;

        html += `</table></div>`;
      }

      html += `</body></html>`;
      return html;
    },
    clzGenerateOptions() {
      this.clzSelectedOption = null;
      this.clzIsAnswered = false;
      this.clzShowWord = true;
      this.clzShowExampleTrans = false;
      const includeCorrect = Math.random() < 0.95;
      let otherWords;
      let poolList;
      if (this.totalSelectedList.length >= 4) poolList = this.totalSelectedList;
      else poolList = this.wordList;
      if (
        (this.isStudying && !this.showCToE) ||
        (this.isTesting && !this.showCToET)
      ) {
        this.clzCorrectAnswer =
          includeCorrect && this.clzCurrentWord
            ? this.clzCurrentWord?.partOfSpeech
            : "以上全不对";
        otherWords = poolList.filter(
          (word) => word.partOfSpeech !== this.clzCurrentWord?.partOfSpeech
        );
      } else {
        this.clzCorrectAnswer =
          includeCorrect && this.clzCurrentWord
            ? this.clzCurrentWord.word
            : "以上全不对";
        otherWords = poolList.filter(
          (word) => word.word !== this.clzCurrentWord.word
        );
      }
      let needCount = 1;
      if (this.isTesting) needCount = includeCorrect ? 3 : 4;
      else needCount = includeCorrect ? 2 : 3;
      const randomOptions = [];
      while (randomOptions.length < needCount && otherWords.length > 0) {
        const randomIndex = Math.floor(Math.random() * otherWords.length);
        const selected = otherWords.splice(randomIndex, 1)[0];
        if (
          (((this.isStudying && !this.showCToE) ||
            (this.isTesting && !this.showCToET)) &&
            !randomOptions.some(
              (opt) => opt.partOfSpeech === selected.partOfSpeech
            )) ||
          (((this.isStudying && this.showCToE) ||
            (this.isTesting && this.showCToET)) &&
            !randomOptions.some((opt) => opt.word === selected.word))
        ) {
          randomOptions.push({
            partOfSpeech: selected.partOfSpeech,
            word: selected.word,
          });
        }
      }

      let mainOptions = includeCorrect
        ? [
            ...randomOptions,
            {
              partOfSpeech: this.clzCurrentWord?.partOfSpeech,
              word: this.clzCurrentWord.word,
            },
          ]
        : randomOptions;
      mainOptions = this.clzShuffleArray(mainOptions);
      if (
        (this.isStudying && !this.showCToE) ||
        (this.isTesting && !this.showCToET)
      )
        this.clzOptions = [
          ...mainOptions,
          { partOfSpeech: "以上全不对", word: null },
        ];
      else
        this.clzOptions = [
          ...mainOptions,
          { word: "以上全不对", partOfSpeech: null },
        ];
    },

    createLayout2() {
      let html = `
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>${this.prFileName}</title>
    <style>
        @page {
            size: A4 landscape;
            margin: 10mm;
        }
        body {
            font-family: 'Microsoft YaHei', Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: white;
        }
        .flow-container {
            column-count: 2;
            column-gap: 60px;
            column-fill: auto;
        }
        .flow-item {
            display: flex;
            page-break-inside: avoid;
            break-inside: avoid;
            border: 1px solid #000;
            margin-top: -1px;
            font-size: 12px;
            line-height: 28px;
            min-height: 28px;
        }
        .flow-num {
            text-align: center;
            width: 40px;
            border-right: 1px solid #000;
            flex-shrink: 0;
            padding: 3px 0;
        }
        .flow-meaning {
            flex: 1;
            border-right: 1px solid #000;
            padding: 3px 5px;
            word-break: break-all;
        }
        .flow-word {
            font-weight: bold;
            text-align: center;
            width: 165px;
            border-right: 1px solid #000;
            flex-shrink: 0;
            padding: 3px 5px;
            word-break: break-all;
        }
        .flow-check {
            text-align: center;
            width: 40px;
            flex-shrink: 0;
            padding: 3px 0;
        }
        @media print {
            body {
                margin: 0;
                padding: 10mm;
            }
        }
    </style>
</head>
<body>
    <div class="flow-container">
    `;

      for (let i = 0; i < this.prSelectedWords.length; i++) {
        const word = this.prSelectedWords[i];
        html += `<div class="flow-item">`;
        html += `<span class="flow-num">${i + 1}</span>`;
        html += `<span class="flow-meaning">${word.partOfSpeech}</span>`;
        if (this.printWithPron && word.pronunciation?.split(" ")[1])
          html += `<span class="flow-word">${
            word.word
          } <span style="font-weight:normal;font-size:0.7em">${
            word.pronunciation.split(" ")[1]
          }</span></span>`;
        else html += `<span class="flow-word">${word.word}</span>`;
        html += `<span class="flow-check">□</span>`;
        html += `</div>`;
      }

      html += `</div></body></html>`;
      return html;
    },

    createLayout3() {
      let html = `
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>${this.prFileName}</title>
    <style>
        @page {
            size: A4 portrait;
            margin: 10mm;
        }
        body {
            font-family: 'Microsoft YaHei', Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: white;
        }
        .flow-container {
            column-count: 2;
            column-gap: 40px;
            column-fill: auto;
        }
        .flow-item {
            display: flex;
            page-break-inside: avoid;
            break-inside: avoid;
            border: 1px solid #000;
            margin-top: -1px;
            font-size: 11px;
            line-height: 20px;
            min-height: 20px;
        }
        .flow-num {
            text-align: center;
            width: 28px;
            border-right: 1px solid #000;
            flex-shrink: 0;
            padding: 1px 0;
        }
        .flow-meaning {
            flex: 1;
            border-right: 1px solid #000;
            padding: 1px 3px;
            word-break: break-all;
        }
        .flow-word {
            font-weight: bold;
            text-align: center;
            width: 130px;
            border-right: 1px solid #000;
            flex-shrink: 0;
            padding: 1px 3px;
            word-break: break-all;
        }
        .flow-check {
            text-align: center;
            width: 28px;
            flex-shrink: 0;
            padding: 1px 0;
        }
        @media print {
            body {
                margin: 0;
                padding: 10mm;
            }
        }
    </style>
</head>
<body>
    <div class="flow-container">
    `;

      for (let i = 0; i < this.prSelectedWords.length; i++) {
        const word = this.prSelectedWords[i];
        html += `<div class="flow-item">`;
        html += `<span class="flow-num">${i + 1}</span>`;
        html += `<span class="flow-meaning">${word.partOfSpeech}</span>`;
        if (this.printWithPron && word.pronunciation?.split(" ")[1])
          html += `<span class="flow-word">${
            word.word
          } <span style="font-weight:normal;font-size:0.7em">${
            word.pronunciation.split(" ")[1]
          }</span></span>`;
        else html += `<span class="flow-word">${word.word}</span>`;
        html += `<span class="flow-check">□</span>`;
        html += `</div>`;
      }

      html += `</div></body></html>`;
      return html;
    },

    clzShuffleArray(array) {
      const newArray = [...array];
      for (let i = newArray.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [newArray[i], newArray[j]] = [newArray[j], newArray[i]];
      }
      return newArray;
    },

    clzHandleSelect(option) {
      if (this.clzIsAnswered) return;
      if (this.isTesting) this.countTestedNew(this.studyWordList[this.wordIndex - 1]);
      this.clzSelectedOption = option;
      this.clzIsAnswered = true;
      if (this.isTesting) this.isAnswered = true;
      let audioPath = "";
      // 题型八：字母排序和选择题组合，两部分都正确才算正确
      var combineLetterCorrect = this.showCombineT
        ? this.currentSpelling.join("").toLowerCase() ===
          this.studyWordList[this.wordIndex - 1].word.toLowerCase()
        : true;
      this.combineLetterCorrect = combineLetterCorrect;
      const word = this.studyWordList[this.wordIndex - 1];
      const field = this.isUser2 ? "user2" : "user1";
      if (option === this.clzCorrectAnswer && combineLetterCorrect) {
        if (this.isTesting) {
          this.isCorrect = true;
          this.tested[this.wordIndex - 1] = 0;
          if (!this.isReview) {
            const m = this.parseMastery(word[field]);
            const t = this.parseMastery(word.temp3);
            word.temp3 = this.isUser2 ? t.level + ",0" : "0," + t.fav;
            word[field] = Number(m.level) + 1 + "," + m.fav + "," + Date.now();
          }
        }
        audioPath = this.urla.split("/api/")[0] + "/static/right.mp3";
        this.readFromCache(audioPath);
      } else {
        if (this.isTesting) {
          this.isCorrect = false;
          this.tested[this.wordIndex - 1] = 1;
          if (!this.isReview) {
            const m = this.parseMastery(word[field]);
            const t = this.parseMastery(word.temp3);
            word.temp3 = this.isUser2 ? t.level + ",1" : "1," + t.fav;
            word[field] =
              (this.disableAwareness ? "0," : "1,") + m.fav + "," + Date.now();
          }
          if (this.wrongNum == this.wrongAddToFav) {
            const fav = this.parseMastery(word[field]);
            word[field] = fav.level + ",1," + fav.date;
          }
        }
        audioPath = this.urla.split("/api/")[0] + "/static/wrong.mp3";
        this.readFromCache(audioPath);
      }
      this.readWordThenDef(
        option === this.clzCorrectAnswer && combineLetterCorrect
      );

      if (this.isAwareness) {
        this.awarenessOnSelect(
          option === this.clzCorrectAnswer && combineLetterCorrect
        );
      }
    },
    openAlert(a, x) {
      this.alertMessage = x;
      this.alertVisible = true;
    },

    closeAlert() {
      this.alertVisible = false;
    },
    clearAll() {
      const isConfirm = window.confirm(
        "此操作将直接清空服务器上的!PDJ/user-" +
          this.user.username +
          "/PDJ-WordList.txt文件，请谨慎操作。如必要，请提前备份。"
      );
      if (!isConfirm) return;
      // 直接清空内存总词表：wordList 监听器会做顺序表对账并写入空内容，
      // 同步清空本地缓存并覆盖服务器文件。
      // 注意：不能再调用 getNewWordList(0)，因为 0 是假值，会被当作普通加载
      // 重新从服务器拉取原词表，导致“清空”实际无效。
      this.wordListLoaded = true;
      this.wordOrderTables = { levels: {}, categories: {} };
      this.wordList = [];
      this.invalidateSegmentCache();
    },
    handleConfirm(x) {
      if (x == 1) {
        // 提示该词还属于多少分类/分级，避免误删其他分类中的记录
        const cur = this.studyWordList[this.wordIndex - 1];
        let extra = "";
        if (cur) {
          const cats = this.getWordCategories(cur).filter((c) => c !== "0");
          const levels = this.getWordLevels(cur);
          const seg = [];
          if (cats.length) seg.push(cats.length + " 个自建分类");
          if (levels.length) seg.push(levels.length + " 个内置分级");
          if (seg.length)
            extra =
              "该词同时属于" +
              seg.join("、") +
              "，删除后将从这些分类/分级中一并移除。";
        }
        const isConfirm = window.confirm(
          "将从一生词表中彻底删除此单词。" + extra
        );
        if (isConfirm) {
          this.delCurrentWord();
        }
      }
      if (x == 2) {
        alert(this.$t("repeater.noRecordPermission"));
      }
      if (x == 3) {
        alert(
          "单词默写表使用方法：左侧为汉译英练习区域，右侧为英译汉练习区域。可沿单词列左侧竖实线折叠后进行练习。错误时可在对错记录区画X。在书写区1练习完成单词默写后，可沿其右侧的虚线裁剪或折叠，下次在书写区2继续默写。在全部练习完成后。单词卡布局使用方法：沿竖中线剪开，每部分再对折，每三行剪开，在对错记录区打孔，即可做成单词卡。注1：单词释义可在单词编辑页面进行修改。注2：可用excel打开生成的html文件并进行编辑和打印。注3：完整单词本文件位于服务器上的!PDJ/user-{{user.username}}/PDJ-WordList.txt(请经常备份，以免丢失或损毁)，可将其内容复制到excel表格中(用||分割)，并根据需要删除多余的属性行和单词列，自行制作打印格式。"
        );
      }
    },
    delCurrentWord() {
      // 学习中的“删除”：从总词表中彻底删除该单词；
      // 该词在所有分类/等级顺序表中的记录由 wordList 监听器的对账机制自动清理。
      const cur = this.studyWordList[this.wordIndex - 1];
      if (!cur) return;
      let index = this.wordList.findIndex((item) => item === cur);
      if (index === -1) {
        // 防御：对象可能因去重等操作游离，按词文本查找保留的同名条目
        const twin = this.findWord(this.wordList, cur.word);
        if (twin) index = this.wordList.indexOf(twin);
      }
      if (index !== -1) {
        this.wordList.splice(index, 1);
        this.invalidateSegmentCache();
      }
      // 只从当前学习队列移除该项，保持其余词既有顺序（不重新洗牌）；
      // 即使总词表中未找到，也从队列移除以免卡住
      const listIndex = this.studyWordList.indexOf(cur);
      if (listIndex !== -1) this.studyWordList.splice(listIndex, 1);
      if (this.wordIndex > this.studyWordList.length)
        this.wordIndex = this.studyWordList.length || 1;
    },

    // 编辑弹窗打开或切换单词时，把当前单词的可编辑字段快照到草稿
    snapshotEditDraft() {
      const cur = this.studyWordList[this.wordIndex - 1];
      if (!cur) {
        this.editWordDraft = {};
        return;
      }
      this.editWordDraft = {
        word: cur.word,
        partOfSpeech: cur.partOfSpeech,
        pronunciation: cur.pronunciation,
        syllable: cur.syllable,
        phoneticSplit: cur.phoneticSplit,
        wordNote: cur.wordNote,
        roots: cur.roots,
        collocation: cur.collocation,
        exampleSentence: cur.exampleSentence,
        exampleTranslation: cur.exampleTranslation,
        number: cur.number,
        level: cur.level,
        require: cur.require,
      };
    },

    // 编辑单词时失焦/回车：按总词表→内置词典→联网查询的顺序填充草稿字段
    lookupEditWord() {
      const cur = this.studyWordList[this.wordIndex - 1];
      if (!cur) return;
      const text = String(this.editWordDraft.word || "").trim();
      if (!text || text === cur.word) return; // 未改动
      // 1) 总词表
      const found = this.findWord(this.wordList, text);
      if (found && found !== cur) {
        const d = this.editWordDraft;
        d.partOfSpeech = found.partOfSpeech;
        d.pronunciation = found.pronunciation;
        d.syllable = found.syllable;
        d.phoneticSplit = found.phoneticSplit;
        d.wordNote = found.wordNote;
        d.roots = found.roots;
        d.collocation = found.collocation;
        d.exampleSentence = found.exampleSentence;
        d.exampleTranslation = found.exampleTranslation;
        d.number = found.number;
        const mergedLevel = this.mergeCategoryTokens(d.level, found.level);
        d.level = mergedLevel === "0" ? "" : mergedLevel;
        d.require = this.mergeCategoryTokens(d.require, found.require);
        return;
      }
      // 2) 内置词典
      const dic = this.findWord(this.dictionary, text);
      if (dic) {
        const d = this.editWordDraft;
        d.partOfSpeech = dic.partOfSpeech;
        d.pronunciation = dic.pronunciation;
        d.syllable = dic.syllable;
        d.phoneticSplit = dic.phoneticSplit;
        d.wordNote = dic.wordNote === "-" ? "" : dic.wordNote;
        d.roots = dic.roots;
        d.collocation = dic.collocation;
        d.exampleSentence = dic.exampleSentence;
        d.exampleTranslation = dic.exampleTranslation;
        d.number = dic.number;
        const mergedLevel = this.mergeCategoryTokens(d.level, dic.level);
        d.level = mergedLevel === "0" ? "" : mergedLevel;
        return;
      }
      // 3) 联网查询
      this.editLookupTarget = true;
      this.newWord = text;
      if (this.translatorUrl.includes("zure-translator")) this.azureTranslate();
      else this.aliTranslate(2);
      // 翻译函数已同步捕获 newWord，恢复以免影响添加弹窗
      this.$nextTick(() => {
        if (this.editWord) this.newWord = "";
      });
    },

    // 联网查询结果回填到编辑草稿（清空已有字段，避免旧单词内容残留）
    fillEditDraftFromOnline(text) {
      const d = this.editWordDraft;
      d.word = this.newWord || d.word;
      d.partOfSpeech = text;
      d.pronunciation = "";
      d.phoneticSplit = "";
      d.syllable = "";
      d.roots = "";
      d.collocation = "";
      d.exampleSentence = "";
      d.exampleTranslation = "";
      d.number = 20002;
      d.wordNote = "";
      d.level = "";
    },

    // 保存：处理改名（含冲突合并）与原地修改
    saveEditWord() {
      this.editLookupTarget = false;
      const cur = this.studyWordList[this.wordIndex - 1];
      if (!cur || !this.editWordDraft) {
        this.editWord = false;
        return;
      }
      const d = this.editWordDraft;
      const newText = (d.word || "").trim();
      const oldText = cur.word;

      // 未修改单词本体：原地更新其他字段
      if (!newText || newText === oldText) {
        cur.partOfSpeech = d.partOfSpeech;
        cur.pronunciation = d.pronunciation;
        cur.syllable = d.syllable;
        cur.phoneticSplit = d.phoneticSplit;
        cur.wordNote = d.wordNote;
        cur.roots = d.roots;
        cur.collocation = d.collocation;
        cur.exampleSentence = d.exampleSentence;
        cur.exampleTranslation = d.exampleTranslation;
        cur.number = d.number;
        cur.level = String(d.level || "").trim();
        cur.require = this.mergeCategoryTokens(d.require, "");
        this.editWord = false;
        return;
      }

      // 查找同名冲突（忽略大小写，排除自身）
      const conflict = this.wordList.find(
        (item) =>
          item !== cur &&
          item.word &&
          item.word.toLowerCase() === newText.toLowerCase()
      );

      if (conflict) {
        // 冲突合并：用冲突词 B 替代当前位置
        const B = conflict;
        const oldBKey = B.word; // B 的旧 key
        // 更新 B 的字段：取并集
        B.word = newText;
        if (d.partOfSpeech) B.partOfSpeech = d.partOfSpeech;
        if (d.pronunciation) B.pronunciation = d.pronunciation;
        if (d.syllable) B.syllable = d.syllable;
        if (d.phoneticSplit) B.phoneticSplit = d.phoneticSplit;
        if (d.wordNote) B.wordNote = d.wordNote;
        if (d.roots) B.roots = d.roots;
        if (d.collocation) B.collocation = d.collocation;
        if (d.exampleSentence) B.exampleSentence = d.exampleSentence;
        if (d.exampleTranslation) B.exampleTranslation = d.exampleTranslation;
        if (d.number) B.number = d.number;
        const mergedLevel = this.mergeCategoryTokens(B.level, d.level);
        B.level = mergedLevel === "0" ? "" : mergedLevel;
        B.require = this.mergeCategoryTokens(B.require, d.require);
        // 收藏并集
        const favOf = (s) => String(s || "").split(",")[1] || "0";
        const withFav = (s, fav) => {
          const parts = String(s || "0,0," + Date.now()).split(",");
          parts[1] = fav;
          return parts.join(",");
        };
        if (favOf(cur.user1) !== "0" && favOf(B.user1) === "0")
          B.user1 = withFav(B.user1, favOf(cur.user1));
        if (favOf(cur.user2) !== "0" && favOf(B.user2) === "0")
          B.user2 = withFav(B.user2, favOf(cur.user2));
        // 总词表：删除 B 旧位置，再把 B 放到 A 的位置
        const idxB = this.wordList.indexOf(B);
        if (idxB !== -1) this.wordList.splice(idxB, 1);
        const idxA = this.wordList.indexOf(cur);
        if (idxA !== -1) this.wordList.splice(idxA, 1, B);
        else this.wordList.push(B);
        // 顺序表：先删 B 旧 key，再用新文本替换 A 的 key（保留位置）
        const replaceInTable = (table) => {
          for (const name of Object.keys(table)) {
            const arr = table[name];
            let iB = arr.indexOf(oldBKey);
            const posB = iB; // 记录 B 的旧位置（用于无 A 时回插）
            if (iB !== -1) arr.splice(iB, 1);
            const iA = arr.indexOf(oldText);
            if (iA !== -1) arr.splice(iA, 1, newText);
            else if (posB !== -1 && posB <= arr.length)
              arr.splice(posB, 0, newText);
          }
        };
        replaceInTable(this.wordOrderTables.levels);
        replaceInTable(this.wordOrderTables.categories);
        // studyWordList：把当前位置换成 B，并移除 B 的其他出现
        let posA = this.studyWordList.indexOf(cur);
        if (posA !== -1) this.studyWordList.splice(posA, 1, B);
        for (let i = this.studyWordList.length - 1; i >= 0; i--) {
          if (this.studyWordList[i] === B && i !== posA) {
            this.studyWordList.splice(i, 1);
            if (i < posA) posA--;
          }
        }
        if (posA !== -1) this.wordIndex = posA + 1;
        this.editWord = false;
        return;
      }

      // 无冲突：原地改名，保留学习进度
      cur.word = newText;
      cur.partOfSpeech = d.partOfSpeech;
      cur.pronunciation = d.pronunciation;
      cur.syllable = d.syllable;
      cur.phoneticSplit = d.phoneticSplit;
      cur.wordNote = d.wordNote;
      cur.roots = d.roots;
      cur.collocation = d.collocation;
      cur.exampleSentence = d.exampleSentence;
      cur.exampleTranslation = d.exampleTranslation;
      cur.number = d.number;
      cur.level = String(d.level || "").trim();
      cur.require = this.mergeCategoryTokens(d.require, "");
      this.renameOrderKey(oldText, newText);
      this.editWord = false;
    },

    // 取消：丢弃草稿，不写回
    cancelEditWord() {
      this.editLookupTarget = false;
      this.editWord = false;
    },

    readTestWord() {
      this.cleanUp();
      if (
        !this.inputByLetters &&
        ((this.isTesting &&
          !this.isAnswered &&
          !this.showSelectT &&
          !this.showLToET &&
          !this.showQuickTest1) ||
          (this.isTesting &&
            !this.isAnswered &&
            this.showSelectT &&
            this.showCToET) ||
          (this.isTesting &&
            this.isAnswered &&
            this.showSelectT &&
            !this.showCToET) ||
          (this.isStudying &&
            !this.showNewWordList &&
            !this.clzIsAnswered &&
            this.showSelect &&
            this.showCToE) ||
          (this.isStudying &&
            !this.showNewWordList &&
            this.clzIsAnswered &&
            this.showSelect &&
            !this.showCToE) ||
          (this.isStudying &&
            !this.showNewWordList &&
            this.isDicTest &&
            (((this.showDic || this.showRead) && !this.isDictationReady) ||
              this.showGeneral ||
              this.showPhonics ||
              (this.showSpell && !this.isCorrect) ||
              (this.showCloze && !this.isClozeRight))))
      ) {
        this.readContent = this.studyWordList[this.wordIndex - 1].partOfSpeech
          ? this.studyWordList[this.wordIndex - 1].partOfSpeech
          : "empty";
        this.readPart(1);
      } else {
        this.readContent = this.studyWordList[this.wordIndex - 1].word;
        this.readPart(0);
      }
    },
    toShuffle(x) {
      if (x == 1) this.shuffleList();
      else if (x == 3) this.shuffleList(1);
      else if (x == 4) this.shuffleList(2);
      else if (x == 2) this.shuffleList(3);
    },
    generateReviewIntervals(times) {
      const baseIntervals = [
        0, 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048,
      ];
      const targetIntervals =
        times <= baseIntervals.length
          ? baseIntervals.slice(0, times)
          : baseIntervals;
      return targetIntervals.join(" ");
    },

    toFavList() {
      if (!this.showFav) {
        const tempList = this.getFavWordList();
        if (tempList.length == 0) {
          alert("单词收藏列表为空！请添加单词收藏后再试！");
          return;
        }
        // 仅在收藏非空时备份原学习全集，避免空收藏覆盖 testAllList
        this.testAllList = this.studyWordList;
        this.studyWordList = tempList;
        this.tempIndex = this.wordIndex;
        this.wordIndex = 1;
      } else {
        this.studyWordList = this.testAllList;
        this.wordIndex = this.tempIndex;
      }
      this.showFav = !this.showFav;
    },
    closeReadSetting() {
      this.showReadAll = false;
      this.selectList = this.selectList.filter((item) => item.value !== "");
    },

    currentAudioPlay(x) {
      this.currentAudio = null;
      this.currentAudio = new Audio(x);
      this.currentAudio.play();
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

    initTest() {
      this.testLength = this.studyWordList.length;
      this.testAllList = this.studyWordList;
      this.testRound = 1;
      // 进入新一轮复习：进度计数从此刻选定词表重新开始
      this.testedNewCount = 0;
      this.testedCountedWords = [];
      // 分组单词数钳制为≥1的整数（清空输入或手输负数时避免空组/丢词）
      const gn = parseInt(this.groupNumber, 10);
      const safeGn = Number.isInteger(gn) && gn >= 1 ? gn : 1;
      this.studyWordList = this.studyWordList.slice(0, safeGn);
      // 题型五：新词游标指向本组之后，清空上一轮的错题接力状态
      this.quickNewWordCursor = this.studyWordList.length;
      this.quickCarryOverWords = [];
      this.quickWrongOnlyGroup = false;
      // 新一轮复习：每个词的答错累计重新计数
      this.quickWrongCounts = [];
      // 每组按单词演练的词表顺序依次选取，组内随机打乱出题
      this.toShuffle(1);
      // 队列被替换后索引必须回到首词，否则会按旧索引取到 undefined；
      // 空队列没有首词，保持原索引，避免 wordIndex 监听器访问空数组
      if (this.studyWordList.length > 0) this.wordIndex = 1;
    },

    playAll() {
      if (this.readCount == 0) {
        this.cleanUp();
        this.readCount = 1;
        this.showReadAll = false;
      } else {
        this.cleanUp();
      }
    },
    handleAdd() {
      this.selectList.push({
        value: "",
        isRemoving: false,
      });

      this.$nextTick(() => {
        const selects = document.getElementsByClassName("select-field");
        if (selects.length > 0) {
          selects[selects.length - 1].focus();
        }
      });
    },
    handleRemove(index) {
      if (this.selectList.length > 1) {
        // 捕获词条对象，延迟删除时按对象重新定位，避免列表变化后按旧索引删错
        const item = this.selectList[index];
        if (!item) return;
        item.isRemoving = true;
        setTimeout(() => {
          const currentIndex = this.selectList.indexOf(item);
          if (currentIndex !== -1) this.selectList.splice(currentIndex, 1);
        }, 300);
      } else {
        this.selectList[index].value = "";
        this.$nextTick(() => {
          document.getElementsByClassName("select-field")[0].focus();
        });
      }
    },

    switchOToT() {
      this.tested[this.wordIndex - 1] = 0;
      this.isTrans = !this.isTrans;
    },
    chooseSentence(index) {
      this.tested[this.wordIndex - 1] = 0;
      this.wordIndex = index;
      this.wordIndex = index + 1;
      this.tested[index] = 1;
      this.click();
    },
    getUkPhonetic(word) {
      // pronunciation 形如 "[英音] [美音]"，取第一个方括号内的英音
      if (!word || !word.pronunciation) return "";
      const parts = String(word.pronunciation).split("[");
      if (parts.length < 2) return "";
      const uk = parts[1].split("]")[0].trim();
      return uk ? `[${uk}]` : "";
    },
    testPhonics() {
      this.switchShow();
      this.setFormdata();
    },
    removeFromSpelling(index) {
      if (this.isCorrect) return;
      this.historyStack.push({
        currentSpelling: [...this.currentSpelling],
        shuffledItems: [...this.shuffledItems],
      });

      const item = this.currentSpelling.splice(index, 1)[0];
      this.shuffledItems.push(item);
      this.checkCorrectness();
    },
    setFormdata() {
      this.preparePhonicsData();
      this.showPhonics = true;
    },
    preparePhonicsData() {
      this.formData.word = this.studyWordList[this.wordIndex - 1].word.trim();
      this.formData.partOfSpeech =
        this.studyWordList[this.wordIndex - 1].partOfSpeech.trim();
      if (
        this.studyWordList[this.wordIndex - 1].pronunciation.split("[")[2] &&
        this.studyWordList[this.wordIndex - 1].phoneticSplit.includes("=") &&
        this.studyWordList[this.wordIndex - 1].syllable != ""
      ) {
        this.formData.phonetics.uk = this.studyWordList[
          this.wordIndex - 1
        ].pronunciation
          .split("[")[1]
          .split("]")[0];
        this.formData.phonetics.us = this.studyWordList[
          this.wordIndex - 1
        ].pronunciation
          .split("[")[2]
          .split("]")[0];
        this.formData.phonicsInput = this.studyWordList[
          this.wordIndex - 1
        ].phoneticSplit.replaceAll(",", ";");
        this.formData.syllablesInput =
          this.studyWordList[this.wordIndex - 1].syllable;
      }
      this.generatePhonicsCard();
    },
    practicePhonics() {
      this.preparePhonicsData();
      this.showPhonicsModal = true;
    },
    closePhonicsModal() {
      this.showPhonicsModal = false;
      this.highlightedIndex = null;
      this.showLevelMemoBox = false;
    },
    generatePhonicsCard() {
      this.wordData.syllables = [];
      this.wordData.phonics = [];
      this.wordData.phonetics = [];
      this.wordData.word = this.formData.word;
      this.wordData.partOfSpeech = this.formData.partOfSpeech;
      if (!this.canGenerate) return;
      this.wordData.phonetics = { ...this.formData.phonetics };
      const syllablesText = this.formData.syllablesInput.trim().split("-");
      this.wordData.syllables = syllablesText.map((text, sIndex) => {
        return { text, sIndex };
      });
      const pairs = this.formData.phonicsInput
        .split(";")
        .filter((pair) => pair.trim());
      let deepC = [...syllablesText];
      let k = 0;
      this.wordData.phonics = pairs.map((item, index) => {
        let groupIndex;
        const [letters, phoneme] = item.split("=").map((part) => part.trim());
        let ii = 0;
        while (ii < syllablesText.length) {
          if (
            item.split("=")[0].trim() &&
            deepC[k] &&
            deepC[k]
              .toLowerCase()
              .includes(item.split("=")[0].trim().toLowerCase())
          ) {
            deepC[k] = deepC[k]
              .toLowerCase()
              .replace(item.split("=")[0].trim().toLowerCase(), "");
            groupIndex = k;
            ii = ii + 1;
            break;
          } else if (deepC[k].length !== "") {
            deepC[k] = "";
            if (item.split("=")[0].startsWith("-")) {
              groupIndex = k;
            } else {
              groupIndex = k + 1;
              k = k + 1;
            }
            ii = ii + 1;
            break;
          } else {
            ii = ii + 1;
            k = k + 1;
            break;
          }
        }
        return {
          letters: letters || "",
          phoneme: phoneme || "-",
          index,
          groupIndex,
        };
      });
      this.highlightedIndex = null;
    },
    handleItemClick(index, x) {
      this.groupI = x;
      this.cleanUp();
      this.highlightedIndex = index;
      this.playPhonemeAudio(index);
    },
    playPhonemeAudio(index) {
      let phoneme = this.wordData.phonics[index].phoneme;
      if (phoneme == "l") {
        if (!this.wordData.phonics[index + 1]) {
          phoneme = "l2";
        } else {
          let phonemeNext = this.wordData.phonics[index + 1].phoneme.replace(
            /\(.*?\)/g,
            ""
          );
          let targetPhones = [
            "eɪ",
            "aɪ",
            "ɔɪ",
            "ɪə",
            "eə",
            "ʊə",
            "əʊ",
            "aʊ",
            "ɑː",
            "ʌ",
            "ɔː",
            "ɒ",
            "ɜː",
            "ə",
            "iː",
            "i",
            "ɪ",
            "uː",
            "ʊ",
            "e",
            "æ",
          ];
          const phoneSet = new Set(targetPhones);
          if (phoneSet.has(phonemeNext)) phoneme = "l1";
          else phoneme = "l2";
        }
      }

      if (this.currentAudio) {
        this.currentAudio.pause();
        this.currentAudio = null;
      }

      if (phoneme === "-") return;
      let a = phoneme.replace(/\(.*?\)/g, "");
      const safeFileName = this.getSafeFileName(a);
      const audioPath =
        this.urla.split("/api/")[0] + "/static/ipa/" + safeFileName + ".mp3";
      this.readFromCache(audioPath);
    },

    getSafeFileName(phoneme) {
      const charMap = {
        ɔːr: "51",
        ɑːr: "53",
        juː: "64",
        dz: "61",
        ts: "60",
        dr: "59",
        tr: "58",
        tʃ: "28",
        dʒ: "7",
        ɪə: "56",
        eə: "57",
        ʊə: "62",
        ɔɪ: "13",
        aɪ: "9",
        aʊ: "10",
        eɪ: "16",
        əʊ: "23",
        iː: "38",
        uː: "39",
        ɑː: "37",
        ɔː: "12",
        ə: "5",
        ɛ: "eh",
        ɜː: "52",
        ɪ: "2",
        i: "2",
        n: "1",
        t: "3",
        ʌ: "54",
        θ: "36",
        ð: "4",
        ʃ: "26",
        ŋ: "22",
        æ: "8",
        g: "6",
        ɡ: "6",
        b: "11",
        d: "14",
        e: "15",
        f: "17",
        j: "18",
        k: "19",
        l1: "63",
        l2: "201",
        m: "21",
        p: "24",
        r: "25",
        s: "27",
        ʊ: "29",
        v: "31",
        w: "32",
        z: "33",
        h: "34",
        ʒ: "35",
        ɒ: "55",
      };

      let fileName = phoneme;
      for (const [char, replacement] of Object.entries(charMap)) {
        fileName = fileName.replace(char, replacement);
      }

      return fileName.replace(/[^a-zA-Z0-9]/g, "");
    },

    readWord() {
      if (this.readCount == 0) this.cleanUp();
      let index = 0;
      const totalPhonemes = this.wordData.phonics.length;

      if (index < totalPhonemes) {
        this.highlightedIndex = index;
        if (
          this.wordData.phonics[index] &&
          this.wordData.phonics[index].phoneme !== "-"
        ) {
          this.groupI = this.wordData.phonics[index].groupIndex;
          this.playPhonemeAudio(index);
        }
        index++;
      }

      this.speechInterval = setInterval(() => {
        if (index < totalPhonemes) {
          this.highlightedIndex = index;
          if (
            this.wordData.phonics[index] &&
            this.wordData.phonics[index].phoneme !== "-"
          ) {
            this.groupI = this.wordData.phonics[index].groupIndex;
            this.playPhonemeAudio(index);
          }
          index++;
        } else {
          clearInterval(this.speechInterval);
          if (this.timeOutId3) clearTimeout(this.timeOutId3);
          this.timeOutId3 = setTimeout(() => {
            this.highlightedIndex = null;
            if (this.readCount != 0) {
              this.handleRead();
            }
          }, 500);
        }
      }, 800);
    },

    readsyllable(x) {
      this.cleanUp();
      let index = 0;
      const totalPhonemes = this.wordData.phonics.length;
      while (index < totalPhonemes) {
        if (
          this.wordData.phonics[index] &&
          this.wordData.phonics[index].phoneme !== "-" &&
          x !== this.wordData.phonics[index].groupIndex
        ) {
          index++;
        } else {
          if (
            this.wordData.phonics[index] &&
            this.wordData.phonics[index].phoneme !== "-" &&
            x == this.wordData.phonics[index].groupIndex
          ) {
            this.highlightedIndex = index;
            this.groupI = this.wordData.phonics[index].groupIndex;
            this.playPhonemeAudio(index);
          }
          index++;
          break;
        }
      }
      this.speechInterval = setInterval(() => {
        if (index < totalPhonemes) {
          if (
            this.wordData.phonics[index] &&
            this.wordData.phonics[index].phoneme !== "-" &&
            x == this.wordData.phonics[index].groupIndex
          ) {
            this.highlightedIndex = index;
            this.groupI = this.wordData.phonics[index].groupIndex;
            this.playPhonemeAudio(index);
          }
          index++;
        } else {
          clearInterval(this.speechInterval);
          setTimeout(() => {
            this.highlightedIndex = null;
          }, 500);
        }
      }, 800);
    },

    checkAnswser() {
      // 同一个词只判一次，防止回车连按或重复触发造成重复计数
      if (this.isAnswered) return;
      if (this.isTesting) this.countTestedNew(this.studyWordList[this.wordIndex - 1]);
      this.cleanUp();
      let audioPath = null;
      let resultStr = "";
      if (
        (this.showSpell && this.isStudying) ||
        (this.inputByLetters && this.isTesting)
      )
        resultStr = this.currentSpelling.join("");
      const date = Date.now();
      if (
        (this.showSpell &&
          this.isStudying &&
          resultStr.trim().toLowerCase() ==
            this.studyWordList[this.wordIndex - 1].word.toLowerCase()) ||
        (this.inputByLetters &&
          this.isTesting &&
          resultStr.trim().toLowerCase() ==
            this.studyWordList[this.wordIndex - 1].word.toLowerCase()) ||
        (!this.showSpell &&
          this.isStudying &&
          (this.showCloze
            ? this.isClozeRight
            : this.isDictationReady && this.isRight)) ||
        (!this.inputByLetters &&
          this.isTesting &&
          this.answerWord.trim().toLowerCase() ==
            this.studyWordList[this.wordIndex - 1].word.toLowerCase())
      ) {
        this.isCorrect = true;
        this.tested[this.wordIndex - 1] = 0;
        if (!this.isReview) {
          const word = this.studyWordList[this.wordIndex - 1];
          const field = this.isUser2 ? "user2" : "user1";
          const m = this.parseMastery(word[field]);
          const t = this.parseMastery(word.temp3);
          word.temp3 = this.isUser2 ? t.level + ",0" : "0," + t.fav;
          word[field] = Number(m.level) + 1 + "," + m.fav + "," + date;
        }
        audioPath = this.urla.split("/api/")[0] + "/static/right.mp3";
      } else {
        this.isCorrect = false;
        this.tested[this.wordIndex - 1] = 1;
        const word = this.studyWordList[this.wordIndex - 1];
        const field = this.isUser2 ? "user2" : "user1";
        if (!this.isReview) {
          const m = this.parseMastery(word[field]);
          const t = this.parseMastery(word.temp3);
          word.temp3 = this.isUser2 ? t.level + ",1" : "1," + t.fav;
          word[field] =
            (this.disableAwareness ? "0," : "1,") + m.fav + "," + date;
        }
        if (this.wrongNum == this.wrongAddToFav) {
          const fav = this.parseMastery(word[field]);
          word[field] = fav.level + ",1," + fav.date;
        }
        audioPath = this.urla.split("/api/")[0] + "/static/wrong.mp3";
      }
      // 题型一（字母排序拼单词）：提交后准备拼读数据，供音节/音素/字母三行展示
      if (this.isTesting && this.inputByLetters && !this.showSelectT) {
        this.preparePhonicsData();
      }
      this.isAnswered = true;
      this.readFromCache(audioPath);
      this.readWordThenDef(this.isCorrect);
    },

    switchShow() {
      this.cleanUp();
      this.showPhonics = false;
      this.showGeneral = false;
      // 每次切换面板都恢复默认正面，避免初识流程置真的 showAll 影响后续卡片
      this.showAll = false;
      this.editWord = false;
      this.showSpell = false;
      this.showCloze = false;
      this.dictationContent = "";
      this.showDic = false;
      this.showRead = false;
      this.showSelect = false;
      if (this.timeOutId3) clearTimeout(this.timeOutId3);
      this.timeOutId3 = setTimeout(() => {
        if (
          this.isStudying &&
          this.autoRead &&
          this.readCount == 0 &&
          !this.toMedia
        )
          this.readTestWord();
      }, 100);
    },

    // 对错音效播放后：1秒后朗读单词，单词读完再等0.5秒朗读释义；期间锁定全屏点击
    // 仅旧词复习(isTesting)受"答对/答错后朗读"设置控制；新词学习、演练场等保持原逻辑
    readWordThenDef(correct) {
      if (
        this.isTesting &&
        !(correct ? this.readAfterRight : this.readAfterWrong)
      )
        return;
      this.answerLocked = true;
      if (this.timeOutId5) clearTimeout(this.timeOutId5);
      if (this.timeOutId6) clearTimeout(this.timeOutId6);
      if (this.timeOutId7) clearTimeout(this.timeOutId7);
      this.removeWordEndHooks();
      this.removeDefEndHooks();
      // 兜底：6秒后无论朗读是否结束都解除锁定
      this.timeOutId7 = setTimeout(() => {
        this.unlockAnswer();
      }, 6000);
      this.timeOutId5 = setTimeout(() => {
        if (!this.studyWordList[this.wordIndex - 1]) return;
        const idx = this.wordIndex;
        this.readContent = this.studyWordList[idx - 1].word;
        this.readPart(0);
        this.hookWordEnd(idx);
      }, 1000);
    },

    // 监听单词朗读结束（音频元素 / 系统TTS两条路径），结束后0.5秒朗读释义
    hookWordEnd(idx) {
      let done = false;
      const trigger = () => {
        // 已触发或已切换单词时不再朗读释义
        if (done || this.wordIndex !== idx) return;
        done = true;
        this.removeWordEndHooks();
        if (this.timeOutId6) clearTimeout(this.timeOutId6);
        this.timeOutId6 = setTimeout(() => {
          const obj = this.studyWordList[this.wordIndex - 1];
          if (!obj) return;
          this.readContent = obj.partOfSpeech ? obj.partOfSpeech : "empty";
          this.hookDefEnd();
          this.readPart(1);
        }, 500);
      };
      // 音频开始播放后再挂ended，避免上一个对错音效自然结束时误触发
      this._onWordPlayStart = () => {
        this.audio.removeEventListener("play", this._onWordPlayStart);
        this.audio.addEventListener("ended", this._onWordPlayEnd);
      };
      this._onWordPlayEnd = trigger;
      this.audio.addEventListener("play", this._onWordPlayStart);
      // 系统TTS路径（缓存未命中时经utterThis朗读）
      if (this.utterThis) {
        this._boundUtterEnd = trigger;
        this.utterThis.onend = trigger;
      }
    },

    removeWordEndHooks() {
      if (this.audio) {
        if (this._onWordPlayStart)
          this.audio.removeEventListener("play", this._onWordPlayStart);
        if (this._onWordPlayEnd)
          this.audio.removeEventListener("ended", this._onWordPlayEnd);
      }
      if (this.utterThis && this.utterThis.onend === this._boundUtterEnd) {
        this.utterThis.onend = null;
      }
      this._onWordPlayStart = null;
      this._onWordPlayEnd = null;
      this._boundUtterEnd = null;
    },

    // 监听释义朗读结束（音频元素 / 系统TTS），结束后解除按钮锁定
    hookDefEnd() {
      let done = false;
      const unlock = () => {
        if (done) return;
        done = true;
        this.removeDefEndHooks();
        this.unlockAnswer();
      };
      // 此时单词音频已结束，直接挂ended即可
      this._onDefAudioEnd = unlock;
      if (this.audio) this.audio.addEventListener("ended", this._onDefAudioEnd);
      if (this.utterThis) {
        this._boundDefEnd = unlock;
        this.utterThis.onend = unlock;
      }
    },

    removeDefEndHooks() {
      if (this.audio && this._onDefAudioEnd)
        this.audio.removeEventListener("ended", this._onDefAudioEnd);
      if (this.utterThis && this.utterThis.onend === this._boundDefEnd)
        this.utterThis.onend = null;
      this._onDefAudioEnd = null;
      this._boundDefEnd = null;
    },

    unlockAnswer() {
      this.answerLocked = false;
      if (this.timeOutId7) clearTimeout(this.timeOutId7);
      this.removeDefEndHooks();
    },

    readPart(x) {
      if (x == 1)
        this.readContent = this.readContent.replace(/\[[\s\S]*?\]/g, "");
      if (this.isSystemTTS !== "Yes") {
        let vmm = this;
        const ttsName =
          x == 0
            ? this.TTSurlO + this.readContent
            : this.TTSurl + this.readContent;
        localforage
          .getItem(ttsName)
          .then(function (value) {
            const blob = value && value.ttsBlob;
            if (!(blob instanceof Blob)) {
              vmm.readNow(x);
              return;
            }
            vmm.audio.src = URL.createObjectURL(blob);
            vmm.audio.playbackRate = vmm.speedOfOrigin;
            vmm.audio.play();
            if (vmm.readCount != 0)
              vmm.audio.onended = () => {
                vmm.handleRead();
              };
          })
          .catch(function () {
            vmm.readNow(x);
            return;
          });
      } else this.readNow(x);
    },
    readOption(x, y) {
      this.readContent = y.replace(/\[.*?\]/g, " ").trim();
      this.readNow(x);
    },
    readNow(x) {
      if (x == 0) {
        if (this.addWord || this.insertWord) this.readContent = this.newWord;
        if (
          this.addWord ||
          this.insertWord ||
          this.studyWordList[this.wordIndex - 1].word
        ) {
          if (this.isSystemTTS == "Yes") this.testTTSVoiceO();
          else this.testTTSurlO();
        }
      } else if (x == 1) {
        if (this.studyWordList[this.wordIndex - 1].partOfSpeech) {
          if (this.isSystemTTS == "Yes") this.testTTSVoice();
          else this.testTTSurl();
        }
      }
    },

    prGetStudyWordList() {
      // 词表打印 / 打印面板的词源沿用"单词演练"当前正在练的词表：
      // - 首页：initSList（已按分类/日期/掌握程度/当前用户筛选）
      // - 学习中：studyWordList（当前正练的）
      // - 兜底：整个词表
      if (this.initReciter && this.initSList && this.initSList.length > 0) {
        return this.initSList.slice();
      }
      if (this.studyWordList && this.studyWordList.length > 0) {
        return this.studyWordList.slice();
      }
      return this.wordList.slice();
    },

    getFavWordList() {
      return this.studyWordList.filter((obj) => {
        if (!this.isUser2 && obj.user1.split(",")[1] == "1") return true;
        else if (this.isUser2 && obj.user2.split(",")[1] == "1") return true;
        else return false;
      });
    },

    // 取词列表：索引复位改由调用方负责（不再在 computed 求值过程中写响应式数据，
    // 避免每次求值都多排一次渲染）
    getStudyWordList(x) {
      return this.getStudyWordList1(x);
    },

    beijingStartOfDay(t = Date.now()) {
      const OFFSET = 8 * 60 * 60 * 1000;
      const DAY = 24 * 60 * 60 * 1000;
      return Math.floor((t + OFFSET) / DAY) * DAY - OFFSET;
    },

    beijingDateStrToTs(dateStr) {
      const [y, m, d] = dateStr.split("-").map(Number);
      return Date.UTC(y, m - 1, d) - 8 * 60 * 60 * 1000;
    },

    // 新词学习每日进度：读取本地记录，跨日自动归零
    loadAwarenessDaily() {
      try {
        const key = "wordReciterAwareness::" + this.user.username;
        const raw = window.localStorage.getItem(key);
        const today = this.beijingStartOfDay();
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && parsed.date === today) {
            this.awarenessTodayCount = Number(parsed.count) || 0;
            this.awarenessDate = today;
            return;
          }
        }
      } catch (e) {
        console.warn("新词学习进度读取失败", e);
      }
      this.awarenessTodayCount = 0;
      this.awarenessDate = this.beijingStartOfDay();
    },

    // 新词学习每日进度：写入本地记录
    saveAwarenessDaily() {
      try {
        const key = "wordReciterAwareness::" + this.user.username;
        window.localStorage.setItem(
          key,
          JSON.stringify({
            date: this.beijingStartOfDay(),
            count: this.awarenessTodayCount,
          })
        );
        this.awarenessDate = this.beijingStartOfDay();
      } catch (e) {
        console.warn("新词学习进度保存失败", e);
      }
    },

    // 对完整的已选词表应用乱序/逆序设置（须在截取单词范围之前调用）
    applySequence(list) {
      const arr = list.slice();
      if (this.sequence1) {
        for (let i = arr.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [arr[i], arr[j]] = [arr[j], arr[i]];
        }
      }
      if (this.sequence2) {
        for (let i = 0; i < Math.floor(arr.length / 2); i++) {
          const j = arr.length - 1 - i;
          [arr[i], arr[j]] = [arr[j], arr[i]];
        }
      }
      return arr;
    },

    // 在当前筛选结果（已选择单词列表）中取第 x 到 y 个（从 1 开始，含起止）
    sliceWordRange(list) {
      if (!this.wordRangeEnabled) return list;
      if (this.wordRangeInvalid) return [];
      return list.slice(
        Number(this.wordRangeStart) - 1,
        Number(this.wordRangeEnd)
      );
    },

    // 「已选 z 词」完整列表：日期范围 + 自建/内置分类 + 排除分类，
    // 再按分类顺序表排序、应用乱序/逆序（尚未截取单词范围）。
    // 实际计算在 selectedBaseOrderedList computed 中完成（Vue 负责缓存与失效），
    // 保留本方法供各处调用，语义与返回值不变。
    getSelectedBaseOrderedList() {
      // 同一筛选条件下复用同一份排序/乱序结果：乱序时若每个功能各乱一次，
      // 新词学习与旧词复习会取自不同的随机分段，违反"都从同一分段里选"的约定
      return this.selectedBaseOrderedList;
    },

    // 分段词表：完整已选词表按「单词范围」截取第 x 到 y 个。
    // 新词学习、旧词复习、单词演练都在此分段词表内再按各自规则筛选，
    // 保证分段先作用于完整已选词表，而不是在已缩小的结果上编号。
    getSelectedSegmentList() {
      return this.selectedSegmentList;
    },

    // 单词演练的掌握程度范围判断（下限从 0 即待初识的新词开始）
    inPracticeMasteryRange(obj) {
      let a = 0;
      if (!this.isUser2) a = Number(obj.user1.split(",")[0]);
      else a = Number(obj.user2.split(",")[0]);
      return !(a >= this.maxLevel || a < 0 || a > this.filterFam2);
    },

    // 新词学习列表：在分段词表中取掌握程度为 0 的词，取前 n 个
    getAwarenessList(n) {
      return n
        ? this.awarenessCandidates.slice(0, n)
        : this.awarenessCandidates;
    },

    getStudyWordList1(x) {
      if (x == 1) {
        // 旧词复习：分段词表内再筛到期/掌握程度/复习范围
        return this.reviewCandidates;
      } else if (x == 2) {
        // 单词演练：分段词表内再筛掌握程度范围
        return this.practiceCandidates;
      }
      return [];
    },

    shuffleList(x) {
      if (x == 1) {
        for (let i = this.prWordList.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [this.prWordList[i], this.prWordList[j]] = [
            this.prWordList[j],
            this.prWordList[i],
          ];
        }
      } else if (x == 2) {
        for (let i = 0; i < Math.floor(this.prWordList.length / 2); i++) {
          const j = this.prWordList.length - 1 - i;
          [this.prWordList[i], this.prWordList[j]] = [
            this.prWordList[j],
            this.prWordList[i],
          ];
        }
      } else if (x == 3) {
        for (let i = 0; i < Math.floor(this.studyWordList.length / 2); i++) {
          const j = this.studyWordList.length - 1 - i;
          [this.studyWordList[i], this.studyWordList[j]] = [
            this.studyWordList[j],
            this.studyWordList[i],
          ];
        }
      } else {
        for (let i = this.studyWordList.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [this.studyWordList[i], this.studyWordList[j]] = [
            this.studyWordList[j],
            this.studyWordList[i],
          ];
        }
      }
    },

    toStudy() {
      // initSList 现在来自 computed 缓存，必须复制一份再练，
      // 否则练习中的增删改会污染缓存的候选列表
      this.studyWordList = this.initSList.slice();
      // 演练词表与之前会话的词表长度可能不同，索引复位到首词
      if (this.studyWordList.length > 0) this.wordIndex = 1;
      this.isStudying = true;
      this.initReciter = false;
      this.isTesting = false;
      this.showGeneral = true;
      this.isAwareness = false;
    },

    // 进入新词学习流程
    toAwareness() {
      const quota = Number(this.dailyNewWordCount) || 0;
      const remain = quota - this.awarenessTodayCount;
      const list = remain > 0 ? this.getAwarenessList(remain) : [];
      if (remain <= 0 || list.length === 0) {
        alert("今日新词都已学习，请进入旧词复习中进行复习");
        return;
      }
      this.isAwareness = true;
      this.isStudying = true;
      this.isTesting = false;
      this.initReciter = false;
      this.awarenessStep = 1;
      this.wordIndex = 1;
      // 取单词演练的词表顺序中的前 N 个（N=今日剩余任务数），不打乱、按顺序出题
      this.studyWordList = list.slice();
      this.applyAwarenessStep();
    },

    // 退出新词学习流程，返回首页
    awarenessExit() {
      if (this.awarenessTimerId) {
        clearTimeout(this.awarenessTimerId);
        this.awarenessTimerId = null;
      }
      this.awarenessResultMsg = "";
      this.awarenessResultCorrect = null;
      this.isAwareness = false;
      this.isStudying = false;
      this.isTesting = false;
      this.awarenessStep = 1;
      this.initReciter = true;
      this.switchShow();
    },

    // 应用当前初识步骤：按顺序展示 拼读 / 词卡(反面) / 排序 / 选择
    applyAwarenessStep() {
      this.switchShow();
      this.wordIndex = 1;
      this.awarenessResultMsg = "";
      this.awarenessResultCorrect = null;
      if (this.awarenessStep === 1) {
        this.showPhonics = true;
        this.preparePhonicsData();
      } else if (this.awarenessStep === 2) {
        this.showGeneral = true;
        this.showAll = true;
      } else if (this.awarenessStep === 3) {
        this.showSpell = true;
        this.splitInput();
      } else if (this.awarenessStep === 4) {
        this.showSelect = true;
        this.clzGenerateOptions();
      }
    },

    // 初识下一步
    awarenessNextStep() {
      if (this.awarenessStep < 4) {
        this.awarenessStep++;
        this.applyAwarenessStep();
      }
    },

    // 初识“选择”步骤作答结果处理
    awarenessOnSelect(correct) {
      const cur = this.studyWordList[this.wordIndex - 1];
      if (!cur) return;
      // 先保留与单词演练一致的对/错颜色显示，延迟后在编辑按钮下方提示结果
      this.awarenessTimerId = setTimeout(() => {
        this.awarenessTimerId = null;
        if (!this.isAwareness) return;
        // 期间当前词已变化（如已退出/切换）则放弃处理
        if (this.studyWordList[this.wordIndex - 1] !== cur) return;
        if (correct) {
          // 标记本次数据变化来自作答本身，wordList深度监听将跳过重新出题
          this.awarenessAnswerCommit = true;
          const t3 = cur.temp3 || "0,0";
          if (!this.isUser2) {
            const fav = Number(cur.user1.split(",")[0]) + 1;
            cur.user1 = fav + "," + cur.user1.split(",")[1] + "," + Date.now();
            cur.temp3 = "0," + t3.split(",")[1];
          } else {
            const fav = Number(cur.user2.split(",")[0]) + 1;
            cur.user2 = fav + "," + cur.user2.split(",")[1] + "," + Date.now();
            cur.temp3 = t3.split(",")[0] + ",0";
          }
          this.$nextTick(() => {
            this.awarenessAnswerCommit = false;
          });
          this.awarenessResultCorrect = true;
          this.awarenessResultMsg = "选择正确，此单词完成新词学习";
        } else {
          this.awarenessResultCorrect = false;
          this.awarenessResultMsg = "选择错误，将在之后重新学习";
        }
      }, 1500);
    },

    // 初识结果提示下的“下一词”按钮：执行原alert确定后的流程
    awarenessResultNext() {
      if (this.awarenessResultCorrect === null) return;
      const correct = this.awarenessResultCorrect;
      this.awarenessResultMsg = "";
      this.awarenessResultCorrect = null;
      if (correct) {
        this.studyWordList.splice(this.wordIndex - 1, 1);
        this.awarenessTodayCount++;
        this.saveAwarenessDaily();
        if (this.studyWordList.length === 0) {
          alert("今日新词都已学习，请进入旧词复习中进行复习");
          this.awarenessExit();
          return;
        }
        this.awarenessStep = 1;
        this.applyAwarenessStep();
      } else {
        const w = this.studyWordList.splice(this.wordIndex - 1, 1)[0];
        this.studyWordList.push(w);
        this.awarenessStep = 1;
        this.applyAwarenessStep();
      }
    },
    toAddWord() {
      this.newWord = "";
      this.addWord = true;
      this.initReciter = false;
      this.isTesting = false;
    },
    toAddBatchWord() {
      this.newWord = "";
      this.prFilterLevel = "";
      this.addBatchWord = !this.addBatchWord;
    },

    toLastWord() {
      this.cleanUp();
      this.playCount = 0;
      if (this.isStudying && this.wordIndex > 1) {
        if (!this.toMedia) this.wordIndex = this.wordIndex - 1;
        this.isAnswered = false;
        this.answerWord = "";
        this.isCorrect = false;
        this.combineLetterCorrect = false;
      }
      if (this.showSelect || this.showSelectT) this.clzGenerateOptions();
      if (this.toMedia) {
        this.toNext = false;
        this.searchNext();
        this.hasMedia = true;
      }
    },

    toNextWord() {
      this.cleanUp();
      this.playCount = 0;
      if (
        (this.isTesting || this.isStudying) &&
        this.wordIndex <= this.studyWordList.length - 1
      ) {
        if (!this.toMedia) this.wordIndex = this.wordIndex + 1;
        this.isAnswered = false;
        this.answerWord = "";
        this.isCorrect = false;
        this.combineLetterCorrect = false;
      }
      if (this.showSelect || this.showSelectT) this.clzGenerateOptions();

      if (
        (this.activeInput &&
          this.isTesting &&
          !this.showSelectT &&
          !this.inputByLetters &&
          !this.isAnswered) ||
        (this.isStudying &&
          !this.showSpell &&
          (this.showCloze || this.showDic || this.showRead))
      ) {
        this.$nextTick(() => {
          document.getElementsByClassName("autoFocus")[0].focus();
          this.activeInput = false;
        });
      }
      if (this.toMedia) {
        this.toNext = true;
        this.searchNext();
        this.hasMedia = true;
      }
    },
    getWrong() {
      this.wrongNum = this.wrongNum + 1;
      let tempList;
      if (!this.isUser2)
        tempList = this.studyWordList.filter((item, i) => {
          return item.user1.split(",")[0] == "0" && this.tested[i] == 1;
        });
      else
        tempList = this.studyWordList.filter((item, i) => {
          return item.user2.split(",")[0] == "0" && this.tested[i] == 1;
        });
      if (tempList.length == 0) {
        this.roundDone = true;
        const isConfirm = window.confirm(
          "本轮无错题！共已完成 " + this.testRound + " 组测试。测试下一组单词？"
        );
        if (isConfirm) {
          this.toNextGroup();
        } else this.close();
        return;
      }
      this.studyWordList = tempList;
      this.isReview = true;
      this.tested = [];
      this.testDone = [];
      this.initReciter = false;
      this.isStudying = false;
      this.isAnswered = false;
      this.answerWord = "";
      this.isCorrect = false;
      this.combineLetterCorrect = false;
      this.wordIndex = 1;
      if (this.showSelectT) {
        this.clzGenerateOptions();
      }
    },

    // 题型五：只打乱新词副本，上一组的错题保持置顶
    shuffleWordCopy(list) {
      const arr = list.slice();
      for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      return arr;
    },

    toNextGroup() {
      // 与 initTest 相同的钳制，保证分组切片正确
      const gn = parseInt(this.groupNumber, 10);
      const safeGn = Number.isInteger(gn) && gn >= 1 ? gn : 1;

      if (this.showQuickTest1) {
        // 题型五：本组错题置顶，再用未取用的新词补足到每组数量；
        // 新词用尽时只带错题（若既无错题也无新词则结束测试）
        const wrongWords = this.studyWordList.filter(
          (w, i) => this.testDone[i] === 3
        );
        const needNew = Math.max(0, safeGn - wrongWords.length);
        const newWords = this.testAllList.slice(
          this.quickNewWordCursor,
          this.quickNewWordCursor + needNew
        );
        if (wrongWords.length === 0 && newWords.length === 0) {
          alert("已无未测试单词和错题，点击'确定'结束测试。");
          this.close();
          return;
        }
        this.quickNewWordCursor += newWords.length;
        this.quickCarryOverWords = wrongWords.slice();
        this.quickWrongOnlyGroup = newWords.length === 0;
        this.studyWordList = wrongWords.concat(this.shuffleWordCopy(newWords));
        this.wrongNum = 1;
        this.roundDone = false;
        this.testRound = this.testRound + 1;
        this.isTest();
        return;
      }

      if (this.testLength - safeGn * this.testRound <= 0) {
        alert("已无未测试单词，点击'确定'结束测试。");
        this.close();
        return;
      }
      this.wrongNum = 1;
      this.roundDone = false;
      this.testRound = this.testRound + 1;
      this.studyWordList = this.testAllList.slice(
        safeGn * (this.testRound - 1),
        safeGn * this.testRound
      );
      // 每组按单词演练的词表顺序依次选取，组内随机打乱出题
      this.toShuffle(1);
      this.isTest();
    },

    // 不再接收参数：模板 @click="isTest" 会把 PointerEvent 传进来，
    // 之前用 x 判断是否为数字导致索引复位分支永远不成立
    isTest() {
      if (this.isInstruction) return;
      // 从首页进入新一轮复习时重置进度计数；切组（toNextGroup 调用）时
      // initReciter 已为 false，不会清零，保证 x 跨组累计
      if (this.initReciter) {
        this.testedNewCount = 0;
        this.testedCountedWords = [];
        // 从首页重新进入时清空每词答错累计（切组时不清，保留累计）
        this.quickWrongCounts = [];
      }
      // 题型五：从首页再次进入复习时重新开第一组，避免沿用上次会话的
      // 新词游标/接力错题状态导致分组错乱
      if (
        this.initReciter &&
        this.showQuickTest1 &&
        this.testAllList.length > 0
      ) {
        this.studyWordList = this.testAllList.slice();
        this.initTest();
      }
      this.wrongNum = 1;
      this.roundDone = false;
      this.tested = [];
      this.testDone = [];
      this.initReciter = false;
      this.isStudying = false;
      this.isAnswered = false;
      this.answerWord = "";
      this.isCorrect = false;
      this.combineLetterCorrect = false;
      this.isReview = false;
      this.isTesting = true;
      this.isAwareness = false;
      // 无论从首页「旧词复习」进入，还是切换到下一组，都从首词开始，
      // 避免新词表比上一次的索引短时取到 undefined；空队列没有首词，保持原索引
      if (this.studyWordList.length > 0) this.wordIndex = 1;
      if (this.showSelectT) {
        this.clzGenerateOptions();
      }
      if (this.inputByLetters) {
        this.splitInput();
      }

      if (!this.showQuickTest1 && this.autoRead) {
        setTimeout(() => {
          this.readTestWord();
        }, 200);
      }
    },

    generateCloze() {
      this.reset(false);
      this.showCloze = true;
      this.showFeedback = false;

      const trimmedInput = this.inputSentence.trim();
      this.processWord(trimmedInput);
    },

    checkIfSingleWord(input) {
      return (
        !/\s+/.test(input) &&
        /^[a-zA-Z'-]+$/.test(input.replace(/[^a-zA-Z']/g, ""))
      );
    },

    processWord(word) {
      const letters = word.split("");
      this.originalLetters = [...letters];
      const nonSpaceIndexes = [];
      letters.forEach((char, index) => {
        if (char !== " ") {
          nonSpaceIndexes.push(index);
        }
      });
      const nonSpaceCount = nonSpaceIndexes.length;
      if (nonSpaceCount === 0) {
        this.processedLetters = letters.map((char) => ({
          char,
          isBlank: false,
          isAnswered: false,
          isCorrect: false,
        }));
        this.userLetterAnswers = Array(letters.length).fill("");
        return;
      }

      const blankCount = Math.max(
        1,
        Math.min(
          nonSpaceCount - 1,
          Math.round((nonSpaceCount * this.percentage) / 100)
        )
      );
      this.selectRandomLetterBlanks(nonSpaceIndexes, blankCount);
      this.processedLetters = letters.map((char, index) => {
        const isBlank =
          char === " " ? false : this.blankLetterIndices.includes(index);
        return {
          char,
          isBlank,
          isAnswered: false,
          isCorrect: false,
        };
      });

      this.userLetterAnswers = Array(letters.length).fill("");
    },

    tokenizeSentence(sentence) {
      return sentence.match(/\b\w+\b|[^\w\s]|\s+/g) || [];
    },

    isWord(token) {
      return /\b\w+\b/.test(token) && token.trim() !== "";
    },

    selectRandomBlanks(tokens, count) {
      const wordIndices = [];
      tokens.forEach((token, index) => {
        if (this.isWord(token)) {
          wordIndices.push(index);
        }
      });

      const actualCount = Math.min(count, wordIndices.length);
      const shuffled = [...wordIndices].sort(() => 0.5 - Math.random());
      this.blankIndices = shuffled.slice(0, actualCount);
    },

    selectRandomLetterBlanks(availableIndexes, blankCount) {
      this.blankLetterIndices = [];
      const tempIndexes = [...availableIndexes];
      while (
        this.blankLetterIndices.length < blankCount &&
        tempIndexes.length > 0
      ) {
        const randomIdx = Math.floor(Math.random() * tempIndexes.length);
        const selectedIndex = tempIndexes.splice(randomIdx, 1)[0];
        this.blankLetterIndices.push(selectedIndex);
      }
    },

    handleLetterInput(index, event) {
      const originalCase = this.originalLetters[index];
      let userInput = this.userLetterAnswers[index] || "";

      userInput =
        originalCase === originalCase.toUpperCase()
          ? userInput.toUpperCase()
          : userInput.toLowerCase();
      this.userLetterAnswers[index] = userInput;
      setTimeout(() => {
        this.checkLetterAnswer(index);
      }, 10);
      this.$nextTick(() => {
        const allInputs = this.$el.querySelectorAll(
          ".cloze-word .letter-input"
        );
        const inputsArray = Array.from(allInputs);
        const currentInputIndex = inputsArray.indexOf(event.target);
        if (
          currentInputIndex > -1 &&
          currentInputIndex < inputsArray.length - 1
        ) {
          const nextInput = inputsArray[currentInputIndex + 1];
          nextInput.focus();
          nextInput.select();
        }
      });
    },

    checkLetterAnswer(index) {
      const userInput = this.userLetterAnswers[index] || "";
      this.processedLetters[index].isChecked = true;
      this.processedLetters[index].isCorrect =
        userInput === this.originalLetters[index];
      this.checkAllAnswered();
    },

    checkAllAnswers() {
      this.blankLetterIndices.forEach((index) => {
        this.checkLetterAnswer(index);
      });
      this.showFeedback = true;
    },

    checkAllAnswered() {
      let allAnswered = false;
      allAnswered = this.blankLetterIndices.every(
        (index) => this.userLetterAnswers[index] !== ""
      );
      if (allAnswered) {
        this.showFeedback = true;
      }
    },

    reset(clearInput = true) {
      if (clearInput) {
        this.inputSentence = "";
      }
      this.originalWords = [];
      this.blankIndices = [];
      this.processedLetters = [];
      this.userLetterAnswers = [];
      this.originalLetters = [];
      this.blankLetterIndices = [];
      this.showCloze = false;
      this.showFeedback = false;
    },

    splitInput() {
      if (!this.inputWord || this.inputWord.trim() == "") return;
      const processedInput = this.inputWord.trim();
      let processedChars = processedInput;
      if (processedChars.length < 1) {
        return;
      }
      this.originalItems = processedChars.split("");

      this.originalValue = this.originalItems.join("");
      this.showGame = true;
      this.resetSpelling();
    },

    addToSpelling(item) {
      if (item && item.trim() !== "") {
        this.cleanUp();
        if (this.currentAudio) {
          this.currentAudio.pause();
          this.currentAudio = null;
        }
        const audioPath =
          this.urla.split("/api/")[0] +
          "/static/ipa/" +
          item.trim().toLowerCase() +
          ".mp3";
        this.readFromCache(audioPath);
      }
      if (this.isCorrect) return;

      this.historyStack.push({
        currentSpelling: [...this.currentSpelling],
        shuffledItems: [...this.shuffledItems],
      });

      const index = this.shuffledItems.indexOf(item);
      if (index !== -1) {
        this.shuffledItems.splice(index, 1);
        this.currentSpelling.push(item);
        this.checkCorrectness();
      }
    },

    undoLastStep() {
      if (
        (this.showSpell && this.isStudying) ||
        (this.inputByLetters && this.isTesting)
      ) {
        if (!this.historyStack.length) return;

        const lastState = this.historyStack.pop();
        this.currentSpelling = lastState.currentSpelling;
        this.shuffledItems = lastState.shuffledItems;
        this.checkCorrectness();
      }
    },

    checkCorrectness() {
      const currentValue = this.currentSpelling.join("");
      this.isCorrect = currentValue === this.originalValue;
    },

    resetSpelling() {
      if (
        (this.showSpell && this.isStudying) ||
        (this.inputByLetters && this.isTesting)
      ) {
        this.currentSpelling = [];
        this.isCorrect = false;
        this.shuffledItems = this.shuffleItems([...this.originalItems]);
        if (this.isWordReciter && this.addMore) {
          const addCount = Math.floor(
            this.shuffledItems.length * this.moreLetters
          );
          for (let i = 0; i < addCount; i++) {
            const randomLetter = this.getRandomLetter();
            const insertIndex = Math.floor(
              Math.random() * (this.shuffledItems.length + 1)
            );
            this.shuffledItems.splice(insertIndex, 0, randomLetter);
          }
        }

        this.historyStack = [];
      } else if (this.showCloze) {
        this.generateCloze();
      }
    },

    getRandomLetter() {
      return String.fromCharCode(97 + Math.floor(Math.random() * 26));
    },

    shuffleItems(items) {
      const shuffled = [...items];
      for (let i = shuffled.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
      }
      return shuffled;
    },

    handleKeyPress(event) {
      const isInput = event.target.tagName === "INPUT";
      if (!isInput || this.prOutput) {
        return;
      }
      if (this.typingSound) {
        const isLetterOrPunctuation = /^[a-zA-Z ,.;:?]$/.test(event.key);
        if (isLetterOrPunctuation) {
          this.keySound.play();
        }
      }
    },

    formatTranscriptionResult() {
      this.transcriptionResult = this.transcriptionResult
        .replaceAll(". ", ".")
        .replaceAll(".", ". ");
      this.transcriptionResult = this.transcriptionResult
        .replaceAll(", ", ",")
        .replaceAll(",", ", ");
      this.transcriptionResult = this.transcriptionResult
        .replaceAll("? ", "?")
        .replaceAll("?", "? ");
      this.transcriptionResult = this.transcriptionResult
        .replaceAll("! ", "!")
        .replaceAll("!", "! ");
      this.transcriptionResult = this.transcriptionResult
        .replaceAll("; ", ";")
        .replaceAll(";", "; ");
      this.transcriptionResult = this.transcriptionResult.trim();
    },

    async transcribe() {
      if (this.isFromLocal) this.startRecognition();
      else await this.transcribeSegment();
    },

    startRecognition() {
      if (!this.speechRecognitionSupported || this.isMobile) {
        alert("非https网站，无法获取麦克风权限。");
        return;
      }
      if (!this.recognition1) this.initSpeechRecognition();
      if (!this.recognition1) {
        alert("当前浏览器不支持语音识别。");
        return;
      }
      this.isRecordingTrans = true;
      this.transcriptionResult = "";
      this.recognition1.start();
    },

    stopRecognition() {
      // 必须先复位标志，onend 里才不会再次自动重启
      this.isRecordingTrans = false;
      this.isProcessing2 = false;
      if (!this.recognition1) return;
      try {
        this.recognition1.stop();
      } catch (e) {
        console.warn("停止语音识别失败", e);
      }
    },

    initSpeechRecognition() {
      // 复用已有实例，重复进入朗读面板不重建，避免旧实例回调泄漏
      if (this.recognition1) return;
      if (
        "SpeechRecognition" in window ||
        "webkitSpeechRecognition" in window
      ) {
        this.speechRecognitionSupported = true;
      } else return;
      // generate a voice recognition instance
      const SpeechRecognition =
        window.SpeechRecognition || window.webkitSpeechRecognition;
      this.recognition1 = new SpeechRecognition();
      // config
      this.recognition1.continuous = true;
      this.recognition1.interimResults = true;
      this.recognition1.lang = this.langInOriginLine;
      //callback
      this.recognition1.onresult = (event) => {
        const transcript = [];
        for (let i = 0; i < event.results.length; i++) {
          transcript.push(event.results[i][0].transcript);
        }
        this.transcriptionResult = transcript.join("");
        this.formatTranscriptionResult();
      };

      this.recognition1.onerror = (event) => {
        if (event.error == "not-allowed")
          this.transcriptionResult =
            "error: not-allowed! " + this.$t("repeater.tsc02");
        else this.transcriptionResult = "error:" + event.error;
        if (this.intervalId) {
          clearInterval(this.intervalId);
        }
        this.stopRecognition();
        return;
      };

      this.recognition1.onend = () => {
        if (this.isRecordingTrans) {
          this.recognition1.start();
        }
      };
    },

    async transcribeSegment() {
      this.isProcessing1 = true;
      if (!this.transcribeUrl) this.transcribeUrl = "defaultkey1,eastasia";
      this.transcribeUrl = this.transcribeUrl.toString();
      if (this.transcribeUrl.includes("defaultkey")) {
        this.showAlert = true;
        setTimeout(() => {
          this.showAlert = false;
        }, 2000);
      }
      this.transcriptionResult = "";
      if (!this.audioBlob || this.audioBlob.size === 0) {
        this.transcriptionResult = "error: no audio data";
        this.isProcessing1 = false;
        return;
      }
      try {
        let audioBlob = null;
        try {
          const wavBlob = await this.mp3ToWav(this.audioBlob);
          audioBlob = wavBlob;
        } catch (error) {
          console.error("处理音频时出错:", error);
        }
        const result = await this.callAzureSpeechService(audioBlob);
        this.transcriptionResult = result;
        this.formatTranscriptionResult();
      } catch (error) {
        console.error("error:", error);
        this.transcriptionResult = "error:" + error;
      } finally {
        this.isProcessing1 = false;
      }
    },

    mp3ToWav(mp3Blob) {
      function convertAudioBufferToWav(audioBuffer) {
        const numChannels = audioBuffer.numberOfChannels;
        const sampleRate = audioBuffer.sampleRate;
        let interleaved;
        if (numChannels === 2) {
          interleaved = interleave(
            audioBuffer.getChannelData(0),
            audioBuffer.getChannelData(1)
          );
        } else {
          interleaved = audioBuffer.getChannelData(0);
        }

        const buffer = new ArrayBuffer(44 + interleaved.length * 2);
        const view = new DataView(buffer);

        writeWavFileHeader(view, interleaved.length, numChannels, sampleRate);

        let offset = 44;
        for (let i = 0; i < interleaved.length; i++) {
          const sample = Math.max(-1, Math.min(1, interleaved[i]));
          view.setInt16(
            offset,
            sample < 0 ? sample * 0x8000 : sample * 0x7fff,
            true
          );
          offset += 2;
        }

        return buffer;
      }

      function interleave(left, right) {
        const length = left.length + right.length;
        const result = new Float32Array(length);

        let index = 0;
        let inputIndex = 0;

        while (index < length) {
          result[index++] = left[inputIndex];
          result[index++] = right[inputIndex];
          inputIndex++;
        }

        return result;
      }

      function writeWavFileHeader(view, length, numChannels, sampleRate) {
        view.setUint8(0, "R".charCodeAt(0));
        view.setUint8(1, "I".charCodeAt(0));
        view.setUint8(2, "F".charCodeAt(0));
        view.setUint8(3, "F".charCodeAt(0));

        const fileSize = 36 + length * 2;
        view.setUint32(4, fileSize, true);

        view.setUint8(8, "W".charCodeAt(0));
        view.setUint8(9, "A".charCodeAt(0));
        view.setUint8(10, "V".charCodeAt(0));
        view.setUint8(11, "E".charCodeAt(0));

        view.setUint8(12, "f".charCodeAt(0));
        view.setUint8(13, "m".charCodeAt(0));
        view.setUint8(14, "t".charCodeAt(0));
        view.setUint8(15, " ".charCodeAt(0));

        view.setUint32(16, 16, true);

        view.setUint16(20, 1, true);

        view.setUint16(22, numChannels, true);

        view.setUint32(24, sampleRate, true);

        view.setUint32(28, sampleRate * numChannels * 2, true);

        view.setUint16(32, numChannels * 2, true);

        view.setUint16(34, 16, true);

        view.setUint8(36, "d".charCodeAt(0));
        view.setUint8(37, "a".charCodeAt(0));
        view.setUint8(38, "t".charCodeAt(0));
        view.setUint8(39, "a".charCodeAt(0));

        view.setUint32(40, length * 2, true);
      }

      return new Promise((resolve, reject) => {
        const audioContext = new (window.AudioContext ||
          window.webkitAudioContext)();
        const fileReader = new FileReader();

        fileReader.onload = function () {
          audioContext.decodeAudioData(
            this.result,
            (audioBuffer) => {
              const wavBuffer = convertAudioBufferToWav(audioBuffer);
              const wavBlob = new Blob([wavBuffer], { type: "audio/wav" });
              resolve(wavBlob);
              audioContext.close();
            },
            (error) => {
              audioContext.close();
              reject(new Error(error.message));
            }
          );
        };

        fileReader.onerror = function () {
          reject(new Error(this.error.message));
        };

        fileReader.readAsArrayBuffer(mp3Blob);
      });
    },

    async extractAudioSegment(video) {
      return new Promise((resolve, reject) => {
        try {
          const mediaRecorderChunks = [];
          const audioContext = new (window.AudioContext ||
            window.webkitAudioContext)();
          const source = audioContext.createMediaElementSource(video);
          const destination = audioContext.createMediaStreamDestination();
          source.connect(destination);

          let supportedMimeType = "";
          const mimeTypes = [
            "audio/mp4; codecs=mp4a.40.5",
            "audio/webm;codecs=opus",
            "audio/webm",
            "audio/ogg;codecs=opus",
          ];
          for (const mimeType of mimeTypes) {
            if (MediaRecorder.isTypeSupported(mimeType)) {
              supportedMimeType = mimeType;
              break;
            }
          }
          if (!supportedMimeType) {
            throw new Error("no support mimeType");
          }

          const mediaRecorder = new MediaRecorder(destination.stream, {
            mimeType: supportedMimeType,
          });
          mediaRecorder.ondataavailable = (event) => {
            if (event.data.size > 0) {
              mediaRecorderChunks.push(event.data);
            }
          };
          mediaRecorder.onstop = async () => {
            try {
              const blob = new Blob(mediaRecorderChunks, {
                type: supportedMimeType,
              });
              const audioBuffer = await this.blobToAudioBuffer(
                blob,
                audioContext
              );
              const resampledBuffer = await this.resampleAudio(
                audioBuffer.getChannelData(0),
                audioBuffer.sampleRate,
                16000
              );
              const wavBlob = await wavEncoder.encode({
                sampleRate: 16000,
                channelData: [resampledBuffer],
                bitDepth: 16,
              });
              resolve(new Blob([wavBlob], { type: "audio/wav" }));
            } catch (e) {
              reject(e);
            }
          };
        } catch (error) {
          reject(error);
        }
      });
    },

    searchNext() {
      let hz = "";
      if (this.selectedMedia == 1) hz = ".jpg";
      else if (this.selectedMedia == 2) hz = ".mp4";
      else hz = ".mp3";
      // 媒体列表获取失败时会保持 null，先判空避免 TypeError
      if (!this.mediaList || !Array.isArray(this.mediaList.items)) return;
      // 同一单词最多四个媒体文件：单词名.ext、单词名-1.ext、-2、-3
      const suffixes = ["", "-1", "-2", "-3"];
      const baseOf = (i) => {
        const obj = this.studyWordList[i - 1];
        return obj && obj.word ? String(obj.word).toLowerCase().trim() : "";
      };
      const trySuffix = (i, s) => {
        const base = baseOf(i);
        if (!base) return false;
        const name = base + suffixes[s] + hz;
        if (!this.mediaList.items.some((item) => item.name === name))
          return false;
        this.wordIndex = i;
        this.suf = suffixes[s];
        this.itemName = name.slice(0, name.length - hz.length);
        return true;
      };
      const currentSuffix = suffixes.includes(this.suf) ? this.suf : "";
      if (this.toNext && this.wordIndex < this.studyWordList.length) {
        for (let i = this.wordIndex; i <= this.studyWordList.length; i++) {
          if (i === this.wordIndex) {
            // 当前词：从当前后缀往后继续切换同词的 -1/-2/-3 变体
            for (
              let s = suffixes.indexOf(currentSuffix) + 1;
              s < suffixes.length;
              s++
            ) {
              if (trySuffix(i, s)) return;
            }
          } else {
            // 其他词：从无后缀开始，避免只有 -1/-2/-3 命名的文件被跳过
            for (let s = 0; s < suffixes.length; s++) {
              if (trySuffix(i, s)) return;
            }
          }
        }
      } else if (!this.toNext && this.wordIndex > 1) {
        for (let i = this.wordIndex; i >= 1; i--) {
          if (i === this.wordIndex) {
            // 当前词：从当前后缀往前切换（-2 → -1 → 无后缀）
            for (let s = suffixes.indexOf(currentSuffix) - 1; s >= 0; s--) {
              if (trySuffix(i, s)) return;
            }
          } else {
            for (let s = 0; s < suffixes.length; s++) {
              if (trySuffix(i, s)) return;
            }
          }
        }
      }
    },

    async blobToAudioBuffer(blob, audioContext) {
      try {
        const arrayBuffer = await blob.arrayBuffer();
        return await audioContext.decodeAudioData(arrayBuffer);
      } catch (error) {
        console.error(error);
        alert("Error: unsupported audio format!");
      }
    },
    // merge the cached audio
    mergeBuffers(buffers) {
      const totalLength = buffers.reduce((acc, buf) => acc + buf.length, 0);
      const result = new Float32Array(totalLength);
      let offset = 0;

      buffers.forEach((buf) => {
        result.set(buf, offset);
        offset += buf.length;
      });

      return result;
    },

    // resample
    async resampleAudio(inputBuffer, inputSampleRate, outputSampleRate) {
      const ratio = outputSampleRate / inputSampleRate;
      const outputLength = Math.floor(inputBuffer.length * ratio);
      const outputBuffer = new Float32Array(outputLength);

      for (let i = 0; i < outputLength; i++) {
        const index = i / ratio;
        const intIndex = Math.floor(index);
        const frac = index - intIndex;

        if (intIndex + 1 < inputBuffer.length) {
          outputBuffer[i] =
            inputBuffer[intIndex] * (1 - frac) +
            inputBuffer[intIndex + 1] * frac;
        } else {
          outputBuffer[i] = inputBuffer[intIndex];
        }
      }

      return outputBuffer;
    },

    async callAzureSpeechService(audioBlob) {
      this.getTranscribeKey();
      // send Blob data to server.
      const response = await fetch(
        `https://${this.sR}.stt.speech.microsoft.com/speech/recognition/conversation/cognitiveservices/v1?language=${this.langInOriginLine}`,
        {
          method: "POST",
          headers: {
            "Ocp-Apim-Subscription-Key": this.sK,
            "Content-Type": "audio/wav; codec=audio/pcm; samplerate=16000",
            Accept: "application/json", // add header
          },
          body: audioBlob,
        }
      );

      if (!response.ok) {
        const errorText = await response.text();
        throw new Error(`Azure API error: ${response.status} - ${errorText}`);
      }
      const result = await response.json();

      if (!result.RecognitionStatus) {
        alert("提取音频失败，请彻底重启浏览器后重试，或更换浏览器。");
        return "";
      } else
        return result.RecognitionStatus === "Success"
          ? result.DisplayText
          : `${result.RecognitionStatus}`;
    },

    closeInstruction() {
      this.isInstruction = false;
    },
    highlightWord(text, type) {
      if (!text) {
        return "";
      }
      if (type == 1 && !this.selectedReplaceLine.includes("1")) return text;
      if (type == 2 && !this.selectedReplaceLine.includes("2")) return text;

      if (!this.isCaseSensitive) {
        const regex = new RegExp(this.rOldWord, "gi");
        return text.replace(
          regex,
          (match) => `<span style="color: springgreen;">${match}</span>`
        );
      } else {
        const regex = new RegExp(this.rOldWord, "g");
        return text.replace(
          regex,
          `<span style="color: springgreen;">${this.rOldWord}</span>`
        );
      }
    },

    switchCaseSensitive() {
      this.isCaseSensitive = !this.isCaseSensitive;
    },

    switchSearchReplace() {
      this.isSearchReplace = !this.isSearchReplace;
    },
    testTransUrl() {
      this.newWord = "Hello";
      this.showTransPage();
      setTimeout(() => {
        this.newWord = "";
      }, 1000);
    },

    testTranslatorUrl() {
      this.newWord = "success!";
      if (this.translatorUrl.includes("zure-translator:"))
        this.azureTranslate(1);
      else if (this.translatorUrl.includes("li-translator:")) {
        this.quotaUsed = 0;
        this.aliTranslate(2, 1);
      } else {
        alert("翻译失败：请检查网络连接或字幕翻译引擎设置！");
      }
      setTimeout(() => {
        this.newWord = "";
      }, 1000);
    },

    aliTranslate(type, onTest) {
      if (this.quotaUsed > 75000) {
        return;
      }
      if (type > 1) {
        if (this.translatorUrl.includes(",")) {
          if (this.translatorUrl.split("ali-translator:")[1].split(",")[0])
            this.accessKeyId = this.translatorUrl
              .split("ali-translator:")[1]
              .split(",")[0];
          else this.accessKeyId = "";

          if (this.translatorUrl.split("ali-translator:")[1].split(",")[1])
            this.accessKeySecret = this.translatorUrl
              .split("ali-translator:")[1]
              .split(",")[1];
          else this.accessKeySecret = "";
        } else if (
          this.translatorUrl == "ali-translator:default" ||
          this.translatorUrl == "Ali-translator:default"
        ) {
          let x = this.getKeyFromServer(4);
          this.accessKeyId = x[0];
          this.accessKeySecret = x[1];
        } else {
          this.accessKeyId = "";
          this.accessKeySecret = "";
        }
      } else if (this.accessKeyId == "") {
        alert("字幕翻译引擎设置不正确！或读取失败，可刷新浏览器后重试！");
        return;
      }
      const timestamp = new Date().toISOString().replace(/\.\d{3}/, "");
      const nonce = Math.random().toString(36).substr(2, 15);
      let filteredArray = "";
      if (type == 2) {
        if (this.targetLanguage == "aa") {
          this.targetLanguage = this.langInTransLine.replace(/-[^-]*$/, "");
        }
        filteredArray = this.newWord;
      }
      let targetLang = this.langInTransLine.split("-")[0];
      const params = {
        FormatType: "text",
        SourceLanguage: "auto",
        TargetLanguage: targetLang,
        SourceText: filteredArray,
        Version: "2018-10-12",
        Action: this.action,
        Scene: "general",
        AccessKeyId: this.accessKeyId,
        SignatureMethod: "HMAC-SHA1",
        SignatureNonce: nonce,
        SignatureVersion: "1.0",
        Timestamp: timestamp,
      };

      const sortedParams = {};
      Object.keys(params)
        .sort()
        .forEach((key) => {
          sortedParams[key] = params[key];
        });

      const queryString = Object.keys(sortedParams)
        .map(
          (key) =>
            `${this.percentEncode(key)}=${this.percentEncode(
              sortedParams[key]
            )}`
        )
        .join("&");

      const stringToSign = `GET&${this.percentEncode("/")}&${this.percentEncode(
        queryString
      )}`;
      const signature = CryptoJS.HmacSHA1(
        stringToSign,
        `${this.accessKeySecret}&`
      ).toString(CryptoJS.enc.Base64);

      const finalUrl = `${
        this.endpointAli
      }/?${queryString}&Signature=${this.percentEncode(signature)}`;

      fetch(finalUrl)
        .then((response) => response.text())
        .then((data) => {
          try {
            const parser = new DOMParser();
            const xmlDoc = parser.parseFromString(data, "text/xml");
            const translatedElement = xmlDoc.querySelector("Translated");
            const detectedLanguageElement =
              xmlDoc.querySelector("DetectedLanguage");
            if (translatedElement) {
              var detectedLanguage = "zh";
              if (detectedLanguageElement) {
                detectedLanguage = detectedLanguageElement.textContent;
              } else if (type == 3) {
                return;
              }
              if (type == 3) {
                if (
                  detectedLanguage.includes(
                    this.langInTransLine.split("-")[0]
                  ) ||
                  this.langInTransLine.split("-")[0].includes(detectedLanguage)
                ) {
                  this.isOriginalLine1 = 0;
                } else {
                  this.isOriginalLine1 = 1;
                }
                this.autoSet();
              } else if (type == 2) {
                if (onTest == 1) {
                  this.openAlert(1, translatedElement.textContent);
                  return;
                }

                if (this.isWordReciter) {
                  if (this.editLookupTarget) {
                    this.fillEditDraftFromOnline(translatedElement.textContent);
                    this.editLookupTarget = false;
                    return;
                  }
                  const date = Date.now();
                  this.addNewWord.word = this.newWord;
                  this.addNewWord.partOfSpeech = translatedElement.textContent;
                  this.addNewWord.number = 20002;
                  this.addNewWord.pronunciation = "";
                  this.addNewWord.phoneticSplit = "";
                  this.addNewWord.syllable = "";
                  this.addNewWord.roots = "";
                  this.addNewWord.collocation = "";
                  this.addNewWord.exampleSentence = "";
                  this.addNewWord.exampleTranslation = "";
                  this.addNewWord.level = "";
                  this.addNewWord.wordNote = "";
                  this.addNewWord.user1 = "0,0," + date;
                  this.addNewWord.date = date;
                  this.addNewWord.require =
                    window.localStorage.getItem("require") || "0";
                  this.addNewWord.favorite = 0;
                  this.addNewWord.user2 = "0,0," + date;
                  this.addNewWord.temp3 = "0,0";
                  if (this.addBatchWord && !this.fromBuildIn) {
                    this.fromOnline = true;
                    this.getPromise();
                  }
                }
              } else {
                this.translatedText = translatedElement.textContent;
              }
            } else {
              if (type == 2) {
                if (onTest == 1) {
                  this.openAlert(1, this.$t("repeater.alert007"));
                  return;
                }
              }
              return;
            }
          } catch (error) {
            if (type == 2) {
              if (onTest == 1) {
                this.openAlert(1, this.$t("repeater.alert004"));
                return;
              }
            }

            if (this.addBatchWord && !this.fromBuildIn) {
              this.fromOnline = true;
              this.getPromise();
            }
            return;
          }
        })
        .catch(() => {
          if (type == 2) {
            if (this.addBatchWord && !this.fromBuildIn) {
              this.fromOnline = true;
              this.getPromise();
            }
            if (onTest == 1) {
              this.openAlert(1, this.$t("repeater.alert005"));
              return;
            }
          } else {
            this.openAlert(1, this.$t("repeater.alert005"));
            this.translatedText = "";
            this.inSubProcess = false;
          }
        });
    },

    getTranslateReport() {
      if (
        this.translatorUrl.includes("ali-translator:default") ||
        this.translatorUrl.includes("Ali-translator:default")
      ) {
        let x = this.getKeyFromServer(4);
        this.accessKeyId = x[0];
        this.accessKeySecret = x[1];
      } else if (this.translatorUrl.includes("ali-translator:")) {
        if (this.translatorUrl.split("ali-translator:")[1].split(",")[0])
          this.accessKeyId = this.translatorUrl
            .split("ali-translator:")[1]
            .split(",")[0];
        else this.accessKeyId = "";
        if (this.translatorUrl.split("ali-translator:")[1].split(",")[1])
          this.accessKeySecret = this.translatorUrl
            .split("ali-translator:")[1]
            .split(",")[1];
        else this.accessKeySecret = "";
      } else {
        this.accessKeyId = "";
        this.quotaUsed = -1;
        return;
      }
      const now = new Date();
      const firstDayOfMonth = new Date(now.getFullYear(), now.getMonth(), 1);
      const today = new Date(now.getTime());

      const formatDate = (date) => {
        const year = date.getFullYear();
        const month = String(date.getMonth() + 1).padStart(2, "0");
        const day = String(date.getDate()).padStart(2, "0");
        return `${year}-${month}-${day} 00:00:00`;
      };

      const beginTime = formatDate(firstDayOfMonth);
      const endTime = formatDate(today).replace("00:00:00", "23:59:59");

      const timestamp = new Date().toISOString().replace(/\.\d{3}/, "");
      const nonce = Math.random().toString(36).substr(2, 15);
      const params = {
        Action: "GetTranslateReport",
        BeginTime: beginTime,
        EndTime: endTime,
        ApiName: this.apiName,
        Group: "day",
        Version: "2018-10-12",
        AccessKeyId: this.accessKeyId,
        SignatureMethod: "HMAC-SHA1",
        SignatureNonce: nonce,
        SignatureVersion: "1.0",
        Timestamp: timestamp,
      };

      const sortedParams = {};
      Object.keys(params)
        .sort()
        .forEach((key) => {
          sortedParams[key] = params[key];
        });

      const queryString = Object.keys(sortedParams)
        .map(
          (key) =>
            `${this.percentEncode(key)}=${this.percentEncode(
              sortedParams[key]
            )}`
        )
        .join("&");

      const stringToSign = `GET&${this.percentEncode("/")}&${this.percentEncode(
        queryString
      )}`;
      const signature = CryptoJS.HmacSHA1(
        stringToSign,
        `${this.accessKeySecret}&`
      ).toString(CryptoJS.enc.Base64);

      const finalUrl = `${
        this.endpointAli
      }/?${queryString}&Signature=${this.percentEncode(signature)}`;

      fetch(finalUrl)
        .then((response) => {
          if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
          }
          return response.text();
        })
        .then((data) => {
          let totalSum = 0;
          let dailyArray = data.split("<total>");
          for (let i = 1; i < dailyArray.length; i++) {
            let dailyTotal = Number(dailyArray[i].split("</total>")[0]);
            totalSum = totalSum + dailyTotal;
          }
          if (this.quotaUsed == -2) {
            this.quotaUsed = totalSum;
          } else this.quotaUsed = totalSum;
        })
        .catch(() => {
          if (this.quotaUsed == -2) {
            this.quotaUsed = -1;
          } else this.quotaUsed = -1;
        });
    },

    percentEncode(str) {
      return encodeURIComponent(str)
        .replace(/\+/g, "%20")
        .replace(/\*/g, "%2A")
        .replace(/%7E/g, "~")
        .replace(/!/g, "%21")
        .replace(/\(/g, "%28")
        .replace(/\)/g, "%29")
        .replace(/'/g, "%27");
    },

    async azureTranslate(onTest) {
      if (this.translatorUrl.includes("Azure-translator")) {
        let x = this.getKeyFromServer(5);
        this.apiKey = x[0];
        this.region = x[1];
        this.endpointAzure = "https://api.cognitive.microsofttranslator.com/";
      } else if (this.translatorUrl.includes("azure-translator:")) {
        if (this.translatorUrl.split("azure-translator:")[1].split(",")[0])
          this.apiKey = this.translatorUrl
            .split("azure-translator:")[1]
            .split(",")[0];
        else this.apiKey = "";
        if (this.translatorUrl.split("azure-translator:")[1].split(",")[1])
          this.region = this.translatorUrl
            .split("azure-translator:")[1]
            .split(",")[1];
        else this.region = "";
        if (this.translatorUrl.split("azure-translator:")[1].split(",")[2])
          this.endpointAzure = this.translatorUrl
            .split("azure-translator:")[1]
            .split(",")[2];
        else this.endpointAzure = "";
      } else {
        this.openAlert(1, this.$t("repeater.alert002"));
        return;
      }
      let filteredArray = "";
      if (onTest == 1) {
        filteredArray = this.newWord;
      }
      this.textToTranslate = filteredArray;
      let targetLang =
        this.originTargetLanguage !== "bb"
          ? this.originTargetLanguage
          : this.targetLanguage;
      this.originTargetLanguage = "bb";
      const url = `${this.endpointAzure}/translate?api-version=3.0&to=${targetLang}`;
      const headers = {
        "Content-Type": "application/json",
        "Ocp-Apim-Subscription-Key": this.apiKey,
        "Ocp-Apim-Region": this.region,
      };
      const body = [{ text: this.textToTranslate }];

      try {
        const response = await fetch(url, {
          method: "POST",
          headers: headers,
          body: JSON.stringify(body),
        });

        if (!response.ok) {
          this.openAlert(1, this.$t("repeater.alert002"));
          this.inSubProcess = false;
          return;
        }
        const translations = await response.json();
        this.translatedText = translations[0].translations[0].text;
        if (onTest == 1) {
          this.openAlert(1, this.translatedText);
          return;
        }
        const date = Date.now();
        if (this.editLookupTarget) {
          this.fillEditDraftFromOnline(this.translatedText);
          this.editLookupTarget = false;
          return;
        }
        this.addNewWord.word = this.newWord;
        this.addNewWord.partOfSpeech = this.translatedText;
        this.addNewWord.number = 20002;
        this.addNewWord.pronunciation = "";
        this.addNewWord.phoneticSplit = "";
        this.addNewWord.syllable = "";
        this.addNewWord.roots = "";
        this.addNewWord.collocation = "";
        this.addNewWord.exampleSentence = "";
        this.addNewWord.exampleTranslation = "";
        this.addNewWord.level = "";
        this.addNewWord.wordNote = "";
        this.addNewWord.user1 = "0,0," + date;
        this.addNewWord.date = date;
        this.addNewWord.require = window.localStorage.getItem("require") || "0";
        this.addNewWord.favorite = 0;
        this.addNewWord.user2 = "0,0," + date;
        this.addNewWord.temp3 = "0,0";
      } catch (error) {
        this.translatedText = "";
        this.openAlert(1, this.$t("repeater.alert007"));
        this.inSubProcess = false;
      } finally {
        if (this.addBatchWord && !this.fromBuildIn) {
          this.fromOnline = true;
          this.getPromise();
        }
      }
    },

    async getDictionary() {
      try {
        let url = this.urla.split("/api/")[0] + "/static/dictionary10.txt";
        const date = Date.now();
        let textContent;
        textContent = await localforage.getItem(url);
        if (!textContent) {
          const res = await fetch(url);
          if (!res.ok) throw new Error(res.status);
          textContent = await res.text();
          // 存到本地，下次离线可用
          await localforage.setItem(url, textContent);
        }
        const lines = textContent.split(/\r?\n/);
        const wordList = lines
          .filter((line) => line.trim() !== "")
          .map((line, index) => {
            let parts = line.split("||");
            // 兼容12项格式（含助记法）与18项格式（与总词表一致）：
            // 保留前11项词典内容及第12项助记法，舍弃多余的学习进度字段
            let dictWordNote = "-";
            if (parts.length >= 12) {
              dictWordNote = String(parts[11]).trim();
              // 空助记法归一化为哨兵值"-"，与显示/朗读/落盘的判空约定一致
              if (dictWordNote === "") dictWordNote = "-";
              parts = parts.slice(0, 11);
              // 18项格式的 level 可能带"；"备注后缀，与总词表解析一致地去掉
              parts[10] = String(parts[10]).split("；")[0].trim();
            }
            if (parts.length != 11) {
              console.warn(`row ${index + 1} WrongFormat: ${line}`);
              return null;
            }
            return {
              number: parts[0],
              word: parts[1],
              pronunciation: parts[2],
              phoneticSplit: parts[3],
              syllable: parts[4],
              roots: parts[5],
              partOfSpeech: parts[6],
              collocation: parts[7],
              exampleSentence: parts[8],
              exampleTranslation: parts[9],
              level: parts[10],
              wordNote: dictWordNote,
              user1: "0,0," + date,
              date: date,
              require: "0",
              favorite: 0,
              user2: "0,0," + date,
              temp3: "0,0",
            };
          })
          .filter((item) => item !== null);
        this.dictionary = wordList;
      } catch (e) {
        console.error(e);
      }
    },

    async getNewWordList(xx) {
      const date = Date.now();
      try {
        let content = {};
        if (!xx && this.onOffline) {
          content.content = await localforage.getItem(
            this.user.username + "/PDJ-WordList.txt"
          );
        } else if (
          !xx &&
          window.localStorage.getItem("needUpdate") == "1" &&
          !this.onOffline
        ) {
          if (
            confirm(
              "浏览器缓存中的单词本与服务器上的单词本不一致！点击'确定'将使用缓存中的单词本并更新至服务器；点击'取消'将使用服务器中的版本，并更新至缓存中。"
            )
          ) {
            content.content = await localforage.getItem(
              this.user.username + "/PDJ-WordList.txt"
            );
            this.needSave = true;
          } else {
            content = await api.fetch(
              "/files/!PDJ/user-" + this.user.username + "/PDJ-WordList.txt"
            );
            await localforage.setItem(
              this.user.username + "/PDJ-WordList.txt",
              content.content
            );
            window.localStorage.setItem("needUpdate", "0");
          }
        } else {
          if (!xx && !this.onOffline)
            content = await api.fetch(
              "/files/!PDJ/user-" + this.user.username + "/PDJ-WordList.txt"
            );
          else {
            if (xx) content.content = xx;
            if (xx == 0) content.content = "";
          }
          await localforage.setItem(
            this.user.username + "/PDJ-WordList.txt",
            content.content
          );
          window.localStorage.setItem("needUpdate", "0");
        }
        const lines = content.content.split(/\r?\n/);
        // 解析文件开头的元信息行（顺序表、设置）；旧格式文件没有这些行，
        // 顺序表将按词表数组顺序无损重建，设置沿用浏览器本地缓存
        this.wordOrderTables = { levels: {}, categories: {} };
        let settingsRaw = "";
        for (let i = 0; i < lines.length; ) {
          const line = lines[i];
          if (line.trim() === "") {
            lines.splice(i, 1);
          } else if (line.startsWith("##WORD_ORDER||")) {
            try {
              const parsed = JSON.parse(line.slice("##WORD_ORDER||".length));
              if (parsed && typeof parsed === "object") {
                this.wordOrderTables = {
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
          } else if (line.startsWith("##WORD_SETTINGS||")) {
            const raw = line.slice("##WORD_SETTINGS||".length);
            try {
              JSON.parse(raw);
              settingsRaw = raw;
              window.localStorage.setItem("wordReciterSettings", raw);
            } catch (e) {
              console.warn("词表头中的设置解析失败，将沿用本地缓存", e);
            }
            lines.splice(i, 1);
          } else {
            break;
          }
        }
        this.wordListSettingsRaw = settingsRaw;
        const wordList = lines
          .filter((line) => line.trim() !== "")
          .map((line, index) => {
            const parts = line.split("||");
            let result2 = [
              ...new Set(
                String(parts[10])
                  .split("；")[0]
                  .trim()
                  .split(/\s+/)
                  .filter(Boolean)
              ),
            ].join(" ");
            // 11~18 项均兼容：11 项为纯词典内容，12 项起依次为助记、掌握度、日期、
            // 分类、收藏、user2、temp3；不足 18 项的缺省字段用默认值补齐，避免整行丢弃
            if (parts.length >= 11 && parts.length <= 18) {
              const requirePart =
                parts.length >= 15 ? String(parts[14]).trim() : "";
              return {
                number: parts[0],
                word: parts[1],
                pronunciation: parts[2],
                phoneticSplit: parts[3],
                syllable: parts[4],
                roots: parts[5],
                partOfSpeech: parts[6],
                collocation: parts[7],
                exampleSentence: parts[8],
                exampleTranslation: parts[9],
                level: result2,
                wordNote:
                  parts.length >= 12 ? this.decodeWordNote(parts[11]) : "-",
                user1:
                  parts.length >= 13 &&
                  String(parts[12]).length >= 5 &&
                  parts[12] != "0,0,0"
                    ? parts[12]
                    : "0,0," + date,
                date:
                  parts.length >= 14 && Number(parts[13]) != 0
                    ? parts[13]
                    : date,
                require: requirePart
                  ? [...new Set(requirePart.split(/\s+/).filter(Boolean))].join(
                      " "
                    )
                  : "0",
                favorite:
                  parts.length >= 16 && parts[15] !== "" ? parts[15] : 0,
                user2:
                  parts.length >= 17 &&
                  String(parts[16]).length >= 5 &&
                  Number(parts[16]) != 0 &&
                  parts[16] != "0,0,0"
                    ? parts[16]
                    : "0,0," + date,
                temp3:
                  parts.length >= 18 && parts[17] != 0 && parts[17] !== ""
                    ? parts[17]
                    : "0,0",
              };
            }
            console.warn(`row ${index + 1} WrongFormat: ${line}`);
            return null;
          })
          .filter((item) => item !== null);
        this.wordList = wordList;
        // 词表头中的设置随备份一起还原：应用后覆盖本地缓存中的旧值
        if (settingsRaw) this.applySettings(settingsRaw);
        this.invalidateSegmentCache();
        this.reconcileOrderTables();
        // 监听器回调在 nextTick 中执行，晚于本行：确保加载这次赋值不触发保存
        this.$nextTick(() => {
          this.wordListLoaded = true;
        });
        if (this.needSave) {
          setTimeout(() => {
            this.needSave = false;
            this.saveToWordListFile();
          }, 1000);
        }
      } catch (e) {
        const status = e && typeof e.status === "number" ? e.status : null;
        // 401/403：登录态已失效，统一走“登陆状态已过期”提示并退回登录页，
        // 不再用“无法连接服务器”这类误导性文案。
        if (status === 401 || status === 403) {
          this.notifyLoginExpired();
          return;
        }
        // 只有 404（文件确实不存在），以及离线模式下本地缓存为空，才算首次使用；
        // 离线模式的保存只写本地缓存、不发服务器请求，因此不会覆盖服务器文件
        const firstUse = status === 404 || (this.onOffline && !xx);
        if (firstUse) {
          this.$nextTick(() => {
            this.wordListLoaded = true;
          });
          if (!xx)
            alert(
              status === 404
                ? "未在服务器找到生词表PDJ-WordList.txt文件，若首次使用，将在添加新词时自动新建，并请阅读'使用说明'。或点击浏览器刷新按钮重试！"
                : "离线模式下本地没有缓存的词表，若首次使用，将在添加新词时自动缓存，并请阅读'使用说明'。恢复联网后请确认是否同步到服务器。"
            );
        } else {
          // 其他失败（网络异常 / 服务端异常）：不能当作首次使用。
          // 保持 wordListLoaded=false，自动保存会被拦截，避免用空词表覆盖服务器文件
          console.error("单词表加载失败：", e);
          if (!xx) {
            this.wordListLoaded = false;
            const reason =
              status === null ? "网络连接异常" : "服务器返回 " + status;
            alert(
              "单词表加载失败（" +
                reason +
                "）。为避免用不完整的词表覆盖服务器上的文件，本次不会保存任何改动，请稍后刷新页面重试。"
            );
          }
        }
      }
    },

    readBackUp(e) {
      const file = e.target.files[0];
      if (!file) return;

      if (file.type !== "text/plain" && !file.name.endsWith(".txt")) {
        alert("请选择正确的TXT格式单词表文件！");
        e.target.value = "";
        return;
      }

      const reader = new FileReader();
      reader.onload = (ev) => {
        try {
          const importData = ev.target.result;
          if (!confirm("导入单词表后将覆盖当前单词表的所有数据，是否继续？")) {
            e.target.value = "";
            return;
          }
          this.getNewWordList(importData);
          // 重置 value，保证同一个文件再次选择时仍会触发 change
          e.target.value = "";
        } catch (error) {
          console.error("导入失败：", error);
          alert(`导入失败：${error.message}，请检查文件内容！`);
          e.target.value = "";
        }
      };

      reader.readAsText(file, "utf-8");
    },

    findWord(dictionary, targetWord) {
      if (!Array.isArray(dictionary)) return [];
      else
        return dictionary.find((item) => {
          return (
            item.word && item.word.toLowerCase() === targetWord.toLowerCase()
          );
        });
    },

    selectOption(option) {
      this.subtitleLang = Number(option.split(".")[0]);
      this.showModal = false;
    },

    showOnLineTscNote() {
      this.openAlert(1, this.$t("repeater.tsc03"));
    },

    alertTranslatorUrl1() {
      this.openAlert(
        1,
        "翻译功能默认使用阿里云机器翻译引擎，并自带默认设置（ali-translator:default）。默认设置仅供测试，请勿大量使用，以免造成超过每月免费限额。 用户也可自己申请阿里云账户，并开通机器翻译服务（在实名认证后通用版每月有100万字符免费额度，超额部分将扣费），填写格式为：ali-translator:AccessKey ID,AccessKey Secret。字幕翻译功能还可以使用微软azure的翻译服务。用户可自行申请免费的azure账户，需visa,mastercard国际信用卡（如中信银行颜卡标准万事达金卡，免年费）或学生邮箱，并开通azure AI service下的translator免费(F0)服务,区域请选择global（每月免费额度为100万字符，超额部分将扣费），填写格式为:azure-translator:subscription-Key,global,endpoint。如：azure-translator:d5da5b312758xxxxxxxxxxxxxxxx,global,https://api.cognitive.microsofttranslator.com/"
      );
    },
    async recording() {
      this.showSpell = false;
      this.showCloze = false;
      this.cleanUp();
      if (this.isRecording) {
        if (!this.isFromLocal) {
          // 等 onstop 落盘 audioBlob 后再转写，不用固定延时
          await this.stopRecording();
          await this.transcribe();
        } else {
          await this.stopRecording();
          this.stopRecognition();
        }
      } else {
        this.transcriptionResult = "";
        this.startRecording();
        if (this.isFromLocal) this.transcribe();
      }
    },

    async startRecording() {
      this.cleanUp();
      try {
        const stream = await navigator.mediaDevices.getUserMedia({
          audio: true,
        });
        this.mediaStream = stream;
        this.mediaRecorder = new MediaRecorder(stream);
        this.mediaRecorder.start();
        this.isRecording = true;

        this.mediaRecorder.ondataavailable = (event) => {
          this.audioChunks.push(event.data);
        };

        this.mediaRecorder.onstop = () => {
          this.audioBlob = new Blob(this.audioChunks, { type: "audio/mp3" });
          this.audioUrl = URL.createObjectURL(this.audioBlob);
          this.audioChunks = [];
          this.isRecording = false;
        };
      } catch (error) {
        this.openAlert(1, this.$t("repeater.noRecordFound"));
      }
    },

    stopRecording() {
      return new Promise((resolve) => {
        const recorder = this.mediaRecorder;
        if (!recorder || recorder.state === "inactive") {
          resolve();
          return;
        }
        const prevOnStop = recorder.onstop;
        recorder.onstop = (event) => {
          if (prevOnStop) prevOnStop(event);
          // 录音已落盘，释放麦克风轨道
          if (this.mediaStream) {
            this.mediaStream.getTracks().forEach((track) => track.stop());
            this.mediaStream = null;
          }
          resolve();
        };
        try {
          recorder.stop();
        } catch (e) {
          // stop 抛错时也要 resolve，避免调用方一直等待
          console.warn("停止录音失败", e);
          resolve();
        }
      });
    },

    playRecording() {
      this.showSpell = false;
      this.showCloze = false;
      if (this.audioUrl) {
        this.cleanUp();
        this.audioRecorded = new Audio(this.audioUrl);
        this.audioRecorded.play();
        setTimeout(() => {
          this.onRecPlay = true;
        }, 100);
        this.audioRecorded.addEventListener("ended", this.endRecPlay, false);
      }
    },
    endRecPlay() {
      this.audioRecorded.removeEventListener("ended", this.endRecPlay, false);
      this.onRecPlay = false;
    },

    showTTSSetting() {
      this.openAlert(1, this.$t("repeater.TTSSetting"));
    },

    showTscSetting() {
      this.openAlert(1, this.$t("repeater.tsc05"));
    },

    checkLocalStorageSpace() {
      try {
        localStorage.setItem("__checkSpace", new Array(512 * 512).join("x"));
        return true;
      } catch (e) {
        return false;
      }
    },

    autoSet() {
      if (this.isAutoDetectLang) {
        this.langInTransLine = navigator.language || navigator.userLanguage;
      }
    },

    checkMobileScreen() {
      return window.matchMedia("(max-width: 1000px)").matches;
    },

    showTransPage() {
      let url = this.transUrl + this.newWord;
      window.open(url, "_blank");
    },

    getOriginLang() {
      this.originTargetLanguage = this.langInOriginLine.split("-")[0];
    },

    async getTrans() {
      this.getOriginLang();
      try {
        let targetLang =
          this.originTargetLanguage !== "bb"
            ? this.originTargetLanguage
            : this.targetLanguage;
        this.originTargetLanguage = "bb";
        const response = await fetch(
          "https://translate.googleapis.com/translate_a/single?client=gtx&dt=t&sl=auto&tl=" +
            targetLang +
            "&q=" +
            this.newWord
        );

        if (!response.ok) {
          throw new Error(`HTTP error: ${response.status}`);
        }

        const text = await response.text();
        const jsonStart = text.indexOf("[");
        const jsonEnd = text.lastIndexOf("]") + 1;
        const jsonContent = text.substring(jsonStart, jsonEnd);
        const result = JSON.parse(jsonContent);
        this.newTranslation = result[0][0][0];
      } catch (error) {
        console.error("translation request error:", error);
      }
    },

    async saveToWordList() {
      if (this.batchSaving) return;
      if (this.addBatchWord) {
        // 批量添加可能耗时较长：先立即置灰保存按钮并显示"正在添加..."，
        // 让出一帧等界面刷新后再执行，避免按钮长时间保持可点击状态
        this.batchSaving = true;
        await new Promise((resolve) => setTimeout(resolve, 0));
      }
      try {
        // 添加新词各入口默认先对总词表去重（各分类顺序表由对账机制同步清理）
        this.dedupeWordList();
        if (this.addBatchWord && this.fromBuildIn) {
          const level = (this.prFilterLevel || "").trim();
          if (!level) {
            this.batchSaving = false;
            this.batchAlertMsg = "请先填写要添加的内置分类";
            return;
          }
          const levelTokens = level.split(/\s+/).filter(Boolean);
          // 快照本次添加前已在词表中的词（忽略大小写），避免把新加入的词当作已有单词处理
          const beforeSet = new Set(
            this.wordList.map((w) => w.word && w.word.toLowerCase())
          );
          // 小写词 -> 单词对象 的查找表，避免对内置词库每个词都线性扫描总词表
          const byWord = new Map();
          for (const w of this.wordList) {
            if (w.word) byWord.set(w.word.toLowerCase(), w);
          }
          const dictRefs = new Set(this.dictionary);
          // 1. 新单词：深拷贝后追加到总词表末尾（不共享内置词库对象，
          //    否则学习进度、释义修改会写回词库；对账机制会自动把它们
          //    追加到该分级顺序表末尾）
          for (const item of this.batchNewList) {
            const copy = JSON.parse(JSON.stringify(item));
            this.wordList.push(copy);
            byWord.set(copy.word.toLowerCase(), copy);
          }
          // 2. 该分级中已在词表里的单词：只补分级标签，
          //    不改变释义内容、掌握程度等学习进度、总词表位置
          for (const item of this.dictionary) {
            if (!this.levelHasAllTags(item, level)) continue;
            if (!beforeSet.has(item.word.toLowerCase())) continue;
            let existing = byWord.get(item.word.toLowerCase());
            if (!existing) continue;
            // 防御：历史数据里若仍引用着词库对象，先脱离引用再修改
            if (dictRefs.has(existing)) {
              const idx = this.wordList.indexOf(existing);
              if (idx !== -1) {
                existing = JSON.parse(JSON.stringify(existing));
                this.wordList.splice(idx, 1, existing);
                byWord.set(existing.word.toLowerCase(), existing);
              }
            }
            // 补上所选分级标签（保留原有标签及中文分号后缀）
            const parts = String(existing.level || "").split("；");
            const tags = String(parts[0] || "")
              .trim()
              .split(/\s+/)
              .filter(Boolean);
            let changed = false;
            levelTokens.forEach((token) => {
              if (!tags.includes(token)) {
                tags.push(token);
                changed = true;
              }
            });
            if (changed) {
              parts[0] = tags.join(" ");
              existing.level = parts.join("；");
            }
            // 未勾选"不改变已有单词的排列顺序"时，把它从该分级顺序表移除，
            // 由对账机制重新追加到该分级末尾；勾选时保持原顺序不变
            if (!this.batchKeepOrder) {
              levelTokens.forEach((token) =>
                this.removeOrderKeyFrom(
                  { table: this.wordOrderTables.levels, name: token },
                  existing.word
                )
              );
            }
          }
          this.addBatchWord = false;
          this.prFilterLevel = "";
          // 两个同步赋值：Vue 会把它们合并成一次 re-render，
          // 浏览器一次 paint 就把遮罩/提示消失 + Modal 出现同时画出来，
          // 避免再用 $nextTick / requestAnimationFrame 引入额外等待。
          this.batchSaving = false;
          this.batchAlertMsg = "批量添加成功!";
        } else if (this.addBatchWord && !this.fromBuildIn) {
          this.allSet = false;
          await this.addSelfBatch();
        } else this.saveToWordList1();
      } finally {
        // 兜底：异常或提前返回时也要恢复保存按钮
        this.batchSaving = false;
        // 批量添加/批量补充分类等入口已改动词条数据，显式失效选词缓存
        this.invalidateSegmentCache();
      }
    },

    // 隐藏"正在添加..."提示（仅在需要单独隐藏时调用，
    // 批量添加完成路径现在都用"同步赋值合并"方案，不再需要这个方法）
    async hideBatchSavingTip() {
      this.batchSaving = false;
      await this.$nextTick();
    },

    async addSelfBatch() {
      // 批量添加前默认先对总词表去重
      this.dedupeWordList();
      let selfList = this.batchAddSelf.split(/\r?\n/);
      // 粘贴的单词表也去重：忽略大小写与空行，保留首次出现的原始行，
      // 避免重复查词/翻译请求与重复处理
      const seenLines = new Set();
      selfList = selfList.filter((line) => {
        const key = line.trim().toLowerCase();
        if (key === "" || seenLines.has(key)) return false;
        seenLines.add(key);
        return true;
      });
      for (let i = 0; i < selfList.length; ++i) {
        window.localStorage.setItem("require", this.batchRequire);
        if (selfList[i] !== "" && this.newWord !== selfList[i]) {
          this.newWord = selfList[i];
          await new Promise((resolve) => {
            this.wordDataResolver = resolve;
            this.wordDataTimeoutTimer = setTimeout(() => {
              resolve();
              this.wordDataResolver = null;
            }, 5000);
          });
          this.saveToWordList1();
        }
        if (this.fromOnline) {
          await new Promise((resolve) => setTimeout(resolve, 500));
          this.fromOnline = false;
        }
      }
      this.newWord = "";
      // 清理临时分类：否则后续单个添加新词会误套用本次批量的分类
      window.localStorage.removeItem("require");
      // 立即落盘，不依赖 3 秒防抖定时器：避免用户随即刷新/关闭页面丢数据
      if (this.batchSaveTimer) {
        clearTimeout(this.batchSaveTimer);
        this.batchSaveTimer = null;
      }
      this.saveToWordListFile();
      this.allSet = true;
      // 两个同步赋值合并成一次 re-render，遮罩消失 + Modal 同时出现，
      // Modal 的"确定"按钮随 Modal 一起被放进 DOM，点击立即生效。
      this.batchSaving = false;
      this.batchAlertMsg = "批量添加成功!";
    },

    getPromise() {
      if (this.wordDataResolver) {
        this.wordDataResolver();
        this.wordDataResolver = null;
        if (this.wordDataTimeoutTimer) {
          clearTimeout(this.wordDataTimeoutTimer);
          this.wordDataTimeoutTimer = null;
        }
      }
    },

    // —— 各等级/分类独立顺序表（3-lite）维护方法：开始 ——
    getWordLevels(word) {
      return String(word.level || "")
        .split("；")[0]
        .trim()
        .split(/\s+/)
        .filter(Boolean);
    },

    getWordCategories(word) {
      return String(word.require || "")
        .trim()
        .split(/\s+/)
        .filter(Boolean);
    },

    // 把两个空格分隔的分类串合并去重；结果为空时返回约定值 "0"
    mergeCategoryTokens(a, b) {
      const set = new Set();
      for (const src of [a, b]) {
        String(src || "")
          .trim()
          .split(/\s+/)
          .filter(Boolean)
          .forEach((token) => set.add(token));
      }
      const arr = [...set];
      return arr.length ? arr.join(" ") : "0";
    },

    // 单词是否包含指定的全部分级 token（空格分隔、精确匹配；未指定分级视为不匹配）
    levelHasAllTags(word, wantStr) {
      const want = String(wantStr || "")
        .trim()
        .split(/\s+/)
        .filter(Boolean);
      if (!want.length) return false;
      const tags = this.getWordLevels(word || {});
      return want.every((token) => tags.includes(token));
    },

    // 把单词插到当前学习队列的当前词之后（保持其余词既有顺序，不重新洗牌）
    insertWordIntoSession(word) {
      if (!word || !word.word) return;
      const cur = this.studyWordList[this.wordIndex - 1];
      if (word === cur) return;
      const existIdx = this.studyWordList.indexOf(word);
      if (existIdx !== -1) this.studyWordList.splice(existIdx, 1);
      const curIdx = this.studyWordList.indexOf(cur);
      if (curIdx !== -1) this.studyWordList.splice(curIdx + 1, 0, word);
      else this.studyWordList.push(word);
    },

    // 新插入的词默认并入当前查看的自建分类/内置分级，避免保存后从当前词表消失
    inheritActiveTags(word) {
      if (!word) return;
      const cats = String(this.requireLevel || "")
        .trim()
        .split(/\s+/)
        .filter(Boolean);
      if (cats.length) {
        word.require = this.mergeCategoryTokens(word.require, cats.join(" "));
      }
      const levels = String(this.filterLevel || "")
        .split("；")[0]
        .trim()
        .split(/\s+/)
        .filter(Boolean);
      if (levels.length) {
        const parts = String(word.level || "").split("；");
        const tags = String(parts[0] || "")
          .trim()
          .split(/\s+/)
          .filter(Boolean);
        levels.forEach((token) => {
          if (!tags.includes(token)) tags.push(token);
        });
        parts[0] = tags.join(" ");
        word.level = parts.length > 1 ? parts.join("；") : parts[0];
      }
    },

    // 对账：把顺序表与 wordList 当前的隶属关系对齐。
    // 已在表中的词保持原位；缺失的按数组顺序追加到末尾；失效/重复的 key 被清除。
    reconcileOrderTables() {
      const tables = this.wordOrderTables;
      if (!tables || !tables.levels || !tables.categories) return;
      const info = new Map(); // 词文本 -> { levels:Set, cats:Set }，按数组顺序
      for (const w of this.wordList) {
        if (!w || !w.word) continue;
        if (!info.has(w.word)) {
          info.set(w.word, {
            levels: new Set(this.getWordLevels(w)),
            cats: new Set(this.getWordCategories(w)),
          });
        }
      }
      const ensure = (tableName, memberSetName) => {
        const table = tables[tableName];
        for (const [wordText, meta] of info) {
          for (const name of meta[memberSetName]) {
            if (!Object.prototype.hasOwnProperty.call(table, name))
              this.$set(table, name, []);
            if (!table[name].includes(wordText)) table[name].push(wordText);
          }
        }
        for (const name of Object.keys(table)) {
          const seen = new Set();
          const kept = [];
          for (const key of table[name]) {
            const meta = info.get(key);
            if (!meta || !meta[memberSetName].has(name) || seen.has(key))
              continue;
            seen.add(key);
            kept.push(key);
          }
          if (kept.length !== table[name].length) {
            if (kept.length === 0) this.$delete(table, name);
            else this.$set(table, name, kept);
          }
        }
      };
      ensure("levels", "levels");
      ensure("categories", "cats");
    },

    // 总词表去重：忽略大小写保留首次出现的单词，移除后面的重复项；
    // 各分类顺序表由对账机制自动同步清理
    dedupeWordList() {
      const seen = new Set();
      const kept = [];
      let removed = 0;
      for (const w of this.wordList) {
        if (!w || !w.word) continue;
        const key = w.word.toLowerCase();
        if (seen.has(key)) {
          removed++;
          continue;
        }
        seen.add(key);
        kept.push(w);
      }
      if (removed > 0) {
        // 整体替换（不用展开参数，避免词表过大时超出参数上限）
        console.warn(
          "总词表中存在重复单词（忽略大小写），已保留首次出现的条目：" +
            removed +
            " 个"
        );
        this.wordList = kept;
        this.invalidateSegmentCache();
      }
      return removed;
    },

    // 改词名时在所有顺序表中原位替换 key，保持位置不变
    renameOrderKey(oldKey, newKey) {
      if (!oldKey || oldKey === newKey) return;
      const rename = (table) => {
        for (const name of Object.keys(table)) {
          const arr = table[name];
          const i = arr.indexOf(oldKey);
          if (i === -1) continue;
          if (arr.includes(newKey)) arr.splice(i, 1);
          else arr.splice(i, 1, newKey);
        }
      };
      rename(this.wordOrderTables.levels);
      rename(this.wordOrderTables.categories);
    },

    // 当前筛选恰好是单个分类或单个等级时，返回对应的顺序表引用 { table, name }，否则返回 null
    getActiveOrderRef(reqStr, levStr) {
      const reqs = String(reqStr || "")
        .trim()
        .split(/\s+/)
        .filter(Boolean);
      if (reqs.length === 1)
        return { table: this.wordOrderTables.categories, name: reqs[0] };
      const levs = String(levStr || "")
        .split("；")[0]
        .trim()
        .split(/\s+/)
        .filter(Boolean);
      if (levs.length === 1)
        return { table: this.wordOrderTables.levels, name: levs[0] };
      return null;
    },

    // 仅从指定顺序表中移除 key（主动调序只影响当前查看的等级/分类，不波及其他分类）
    removeOrderKeyFrom(ref, key) {
      if (!ref || !key) return;
      const arr = ref.table[ref.name];
      if (!arr) return;
      const i = arr.indexOf(key);
      if (i !== -1) arr.splice(i, 1);
    },

    // 把词插入到指定顺序表中：尽量插在 afterKey 之后，否则追加到末尾
    insertOrderKeyAfterIn(ref, word, afterKey) {
      if (!ref || !word || !word.word) return;
      if (!Object.prototype.hasOwnProperty.call(ref.table, ref.name))
        this.$set(ref.table, ref.name, []);
      const arr = ref.table[ref.name];
      const exist = arr.indexOf(word.word);
      if (exist !== -1) arr.splice(exist, 1);
      const at = afterKey ? arr.indexOf(afterKey) : -1;
      if (at !== -1) arr.splice(at + 1, 0, word.word);
      else arr.push(word.word);
    },

    // 构建排序桶：按"分类输入项里的先后顺序"排列
    // 1) 先内置分类（filterLevel 里按书写顺序）
    // 2) 再自建分类（requireLevel 里按书写顺序）
    // 每个桶对应一个分类自己的顺序表；单词归入第一个包含它的桶
    buildOrderBuckets(reqStr, levStr) {
      const levs = String(levStr || "")
        .split("；")[0]
        .trim()
        .split(/\s+/)
        .filter(Boolean);
      const reqs = String(reqStr || "")
        .trim()
        .split(/\s+/)
        .filter(Boolean);
      const buckets = [];
      const push = (table, name) => {
        const order = table && table[name];
        if (!order || !order.length) return;
        buckets.push({
          name,
          pos: new Map(order.map((w, i) => [w, i])),
        });
      };
      levs.forEach((name) => push(this.wordOrderTables.levels, name));
      reqs.forEach((name) => push(this.wordOrderTables.categories, name));
      return buckets;
    },

    // 按各分类顺序表对过滤结果做稳定排序：
    // 先按"命中哪个桶"（内置分类按输入顺序优先，其次自建分类），
    // 桶内按该分类自己的顺序表；哪个桶都没命中的词保持原相对顺序排在最后
    applyOrder(list, reqStr, levStr) {
      const buckets = this.buildOrderBuckets(reqStr, levStr);
      if (!buckets.length) return list;
      const cache = new Map();
      const keyOf = (word) => {
        if (cache.has(word.word)) return cache.get(word.word);
        let key = [buckets.length, 0];
        for (let b = 0; b < buckets.length; b++) {
          const p = buckets[b].pos.get(word.word);
          if (p !== undefined) {
            key = [b, p];
            break;
          }
        }
        cache.set(word.word, key);
        return key;
      };
      // 注意 Infinity 相减会得到 NaN，这里统一用三态比较
      const cmp = (x, y) => (x === y ? 0 : x < y ? -1 : 1);
      return list.slice().sort((a, b) => {
        const ka = keyOf(a);
        const kb = keyOf(b);
        return cmp(ka[0], kb[0]) || cmp(ka[1], kb[1]);
      });
    },
    // —— 各等级/分类独立顺序表维护方法：结束 ——

    async saveToWordList1() {
      const date = Date.now();
      let newW = null;
      if (this.insertWord) {
        // 总词表负责单词内容：先判断该单词是否已在总词表中
        let existingIndex = -1;
        if (this.listWord) {
          existingIndex = this.wordList.findIndex(
            (item) => item === this.listWord
          );
        }
        // 防御：listWord 可能因去重等操作成为游离对象，按词文本再查一次
        if (existingIndex === -1 && this.addNewWord.word) {
          const twin = this.findWord(this.wordList, this.addNewWord.word);
          if (twin) existingIndex = this.wordList.indexOf(twin);
        }
        newW = {
          number: this.addNewWord.number,
          word: this.addNewWord.word,
          pronunciation: this.addNewWord.pronunciation,
          phoneticSplit: this.addNewWord.phoneticSplit,
          syllable: this.addNewWord.syllable,
          roots: this.addNewWord.roots,
          partOfSpeech: this.addNewWord.partOfSpeech,
          collocation: this.addNewWord.collocation,
          exampleSentence: this.addNewWord.exampleSentence,
          exampleTranslation: this.addNewWord.exampleTranslation,
          level: this.addNewWord.level,
          wordNote: this.addNewWord.wordNote,
          user1: "0,0," + date,
          date: date,
          require: this.addNewWord.require,
          favorite: 0,
          user2: "0,0," + date,
          temp3: "0,0",
        };

        if (existingIndex !== -1) {
          // 已存在：只更新释义等内容（掌握程度等学习进度保持不变），
          // 总词表位置不动——显示顺序由各分类词表负责
          const existing = this.wordList[existingIndex];
          const oldKey = existing.word;
          existing.number = newW.number;
          existing.word = newW.word;
          existing.pronunciation = newW.pronunciation;
          existing.phoneticSplit = newW.phoneticSplit;
          existing.syllable = newW.syllable;
          existing.roots = newW.roots;
          existing.partOfSpeech = newW.partOfSpeech;
          existing.collocation = newW.collocation;
          existing.exampleSentence = newW.exampleSentence;
          existing.exampleTranslation = newW.exampleTranslation;
          existing.level = newW.level;
          existing.wordNote = newW.wordNote;
          existing.require = newW.require;
          // 与新词一致：并入当前查看的分类/分级，使其在当前分类中
          // 真正排到当前词之后（否则对账会因"不属于该分类"把它从顺序表移除）
          this.inheritActiveTags(existing);
          // 词文本仅大小写变化时，其余顺序表原位改名以保持位置
          this.renameOrderKey(oldKey, existing.word);
          this.insertWordIntoSession(existing);
        } else {
          // 不存在：内容追加到总词表末尾，并并入当前查看的分类/分级，
          // 避免保存后从当前词表中消失
          this.inheritActiveTags(newW);
          this.wordList.push(newW);
          this.insertWordIntoSession(newW);
        }
        // 各分类词汇表负责显示顺序：只在当前查看的等级/分类内，
        // 先删除该词以免重复，再插入到当前词之后；其他分类/等级中的顺序不受影响
        const targetWord =
          this.studyWordList[this.wordIndex - 1] &&
          this.studyWordList[this.wordIndex - 1].word;
        const insertRef = this.getActiveOrderRef(
          this.requireLevel,
          this.filterLevel
        );
        // 插入的就是当前词时无需调序（否则会把当前词挤到分类末尾）
        if (insertRef && newW.word !== targetWord) {
          this.removeOrderKeyFrom(insertRef, newW.word);
          this.insertOrderKeyAfterIn(insertRef, newW, targetWord);
        }
      } else {
        // 判断所添加的单词是否已在词表中
        let existingIndex = -1;
        let oldKey = null;
        if (this.listWord && this.addWord) {
          existingIndex = this.wordList.findIndex(
            (item) => item === this.listWord
          );
        }
        // 防御：listWord 可能因去重等操作成为游离对象，按词文本再查一次
        if (existingIndex === -1 && this.addWord && this.addNewWord.word) {
          const twin = this.findWord(this.wordList, this.addNewWord.word);
          if (twin) existingIndex = this.wordList.indexOf(twin);
        }
        if (existingIndex !== -1) oldKey = this.wordList[existingIndex].word;
        if (existingIndex !== -1) {
          // 已在词表中：原位更新释义等内容与分类/等级标签，
          // 掌握程度等学习进度（user1/user2/temp3）、收藏状态与检测日期保持不变
          const existing = this.wordList[existingIndex];
          existing.number = this.addNewWord.number;
          existing.word = this.addNewWord.word;
          existing.pronunciation = this.addNewWord.pronunciation;
          existing.phoneticSplit = this.addNewWord.phoneticSplit;
          existing.syllable = this.addNewWord.syllable;
          existing.roots = this.addNewWord.roots;
          existing.partOfSpeech = this.addNewWord.partOfSpeech;
          existing.collocation = this.addNewWord.collocation;
          existing.exampleSentence = this.addNewWord.exampleSentence;
          existing.exampleTranslation = this.addNewWord.exampleTranslation;
          existing.level = this.addNewWord.level;
          existing.wordNote = this.addNewWord.wordNote;
          existing.require = this.addNewWord.require;
          if (this.addBatchWord) {
            // 批量添加：未勾选"不改变已有单词的排列顺序"时，
            // 把该词从各指定分类顺序表中移除，由对账机制重新追加到各指定分类末尾；
            // 勾选时保持其在各分类中的原有顺序不变
            if (!this.batchKeepOrder) {
              const cats = String(this.batchRequire || "")
                .trim()
                .split(/\s+/)
                .filter(Boolean);
              for (const c of cats) {
                this.removeOrderKeyFrom(
                  { table: this.wordOrderTables.categories, name: c },
                  oldKey
                );
              }
            }
          } else if (!this.toEditWord) {
            // 单个添加且点击"确定"：位置更新到词表末尾
            //（总词表末尾；当前查看的分类/等级顺序表末尾由对账机制补回）
            this.wordList.splice(existingIndex, 1);
            this.wordList.push(existing);
            const moveRef = this.getActiveOrderRef(
              this.requireLevel,
              this.filterLevel
            );
            if (moveRef) this.removeOrderKeyFrom(moveRef, oldKey);
          }
          // 词文本被修改时，在其余顺序表中原位改名以保持位置
          this.renameOrderKey(oldKey, existing.word);
          this.toEditWord = false;
        } else {
          // 不在词表中的新单词：按正常逻辑添加到词表末尾
          newW = {
            number: this.addNewWord.number,
            word: this.addNewWord.word,
            pronunciation: this.addNewWord.pronunciation,
            phoneticSplit: this.addNewWord.phoneticSplit,
            syllable: this.addNewWord.syllable,
            roots: this.addNewWord.roots,
            partOfSpeech: this.addNewWord.partOfSpeech,
            collocation: this.addNewWord.collocation,
            exampleSentence: this.addNewWord.exampleSentence,
            exampleTranslation: this.addNewWord.exampleTranslation,
            level: this.addNewWord.level,
            wordNote: this.addNewWord.wordNote,
            user1: "0,0," + date,
            date: date,
            require: this.addNewWord.require,
            favorite: 0,
            user2: "0,0," + date,
            temp3: "0,0",
          };
          this.wordList.push(newW);
        }
        // 插入单词后队列重建，索引复位到首词（原先由 getStudyWordList 内部完成）
        this.wordIndex = 1;
        this.studyWordList = this.getStudyWordList(1).slice();
      }
      if (this.addWord && !this.addBatchWord) {
        this.addWord = false;
        this.initReciter = true;
        setTimeout(() => {
          this.newWord = "";
          this.switchShow();
          this.toAddWord();
        }, 300);
      } else if (this.insertWord) {
        this.insertWord = false;
      }
      // 单词内容/分类标签/词表成员已改变，显式失效选词缓存
      this.invalidateSegmentCache();
    },

    // 助记&笔记字段编解码：词表文件是"一行一条记录、字段用 || 分隔"的纯文本，
    // 所以把真实换行编码为字面 "\n"，并把反斜杠、竖线一并转义，避免破坏行/字段分隔。
    // 空内容（含仅空白、仅空行）统一落盘为哨兵 "-"，与历史格式保持一致。
    encodeWordNote(value) {
      const s = String(value == null ? "" : value);
      if (s.trim() === "") return "-";
      return s
        .replace(/\r\n?/g, "\n")
        .replace(/[\\\n|]/g, (m) =>
          m === "\\" ? "\\\\" : m === "\n" ? "\\n" : "\\p"
        );
    },

    // 与 encodeWordNote 对称的解码。历史单行数据不含转义序列，会原样返回，因此兼容旧词表。
    decodeWordNote(value) {
      const s = String(value == null ? "" : value);
      if (s === "-" || s === "") return "";
      return s.replace(/\\([\\np])/g, (m, c) =>
        c === "\\" ? "\\" : c === "n" ? "\n" : "|"
      );
    },

    // 导出字段清洗：换行归一为空格，半角 | 转全角 ｜，避免破坏 || 分隔与“每行一个单词”
    cleanExportField(value) {
      return String(value == null ? "" : value)
        .replace(/\r\n?/g, "\n")
        .replace(/\n/g, " ")
        .replace(/\|/g, "｜");
    },

    // 导出当前词表单词为 TXT：勾选项用 || 分隔，每行一个单词
    exportCurrentWordList() {
      const fields = this.exportWordFields.filter((f) => f.checked);
      if (!fields.length) {
        alert("请至少勾选一个导出项目。");
        return;
      }
      const list = this.exportCurrentList;
      if (!list || !list.length) {
        alert("当前词表为空，没有可导出的单词。");
        return;
      }
      const lines = list.map((item) =>
        fields
          .map((f) => {
            let v = item[f.field];
            if (f.key === "wordNote") v = this.decodeWordNote(v);
            return this.cleanExportField(v);
          })
          .join("||")
      );
      const text = lines.join("\n");
      const blob = new Blob([text], { type: "text/plain;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const now = new Date();
      const pad = (n) => String(n).padStart(2, "0");
      const stamp =
        now.getFullYear() +
        pad(now.getMonth() + 1) +
        pad(now.getDate()) +
        pad(now.getHours()) +
        pad(now.getMinutes());
      const fileName = "PDJ-WordList-export_" + stamp + ".txt";
      const link = document.createElement("a");
      link.href = url;
      link.download = fileName;
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      URL.revokeObjectURL(url);
      alert("已下载到本地：" + fileName);
    },

    saveToLocal() {
      try {
        const lines = this.wordList.map((item) => {
          const parts = [
            item.number || 20002,
            item.word != "" ? item.word : "-",
            item.pronunciation != "" ? item.pronunciation : "-",
            item.phoneticSplit != "" ? item.phoneticSplit : "-",
            item.syllable != "" ? item.syllable : "-",
            item.roots != "" ? item.roots : "-",
            item.partOfSpeech != "" ? item.partOfSpeech : "-",
            item.collocation != "" ? item.collocation : "-",
            item.exampleSentence != "" ? item.exampleSentence : "-",
            item.exampleTranslation != "" ? item.exampleTranslation : "-",
            item.level || "0",
            this.encodeWordNote(item.wordNote),
            item.user1 || "0,0,0",
            item.date || 0,
            item.require || "0",
            item.favorite || 0,
            item.user2 || "0,0,0",
            item.temp3 || "0,0",
          ];
          return parts.join("||");
        });
        // 首行写入顺序表头，导出后再导入可恢复各等级/分类的展示顺序；
        // 第二行写入设置头，使恢复备份时同时还原所有设置
        const orderHeader =
          "##WORD_ORDER||" + JSON.stringify(this.wordOrderTables);
        const settingsHeader =
          "##WORD_SETTINGS||" +
          (window.localStorage.getItem("wordReciterSettings") || "[]");
        const textContent =
          orderHeader + "\n" + settingsHeader + "\n" + lines.join("\n");
        const blob = new Blob([textContent], { type: "text/plain" });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        const now = new Date();
        const fileName = `PDJ-WordList_${now.getFullYear()}${(
          now.getMonth() + 1
        )
          .toString()
          .padStart(2, "0")}${now.getDate().toString().padStart(2, "0")}${now
          .getHours()
          .toString()
          .padStart(2, "0")}${now
          .getMinutes()
          .toString()
          .padStart(2, "0")}.txt`;
        a.download = fileName;
        a.click();
        URL.revokeObjectURL(url);
      } catch (error) {
        console.error("导出单词表失败：", error);
        alert("导出单词表失败，请重试！");
      }
    },

    saveToWordListFile() {
      // 词表未成功加载时禁止保存：此时 wordList 可能为空或不完整，
      // 直接写入会覆盖服务器上的完整词表
      if (!this.wordListLoaded) {
        alert(
          "单词表尚未成功加载，为避免覆盖服务器上的词表，本次改动未保存。请刷新页面或恢复网络后重试。"
        );
        return Promise.resolve();
      }
      // 串行化写入：上一次写完再执行下一次，执行时读取当时最新的 wordList，
      // 保证快速连续修改时最后一次修改是最终内容；存储格式不变
      const run = () => this.writeWordListFile();
      this._wordListSaveChain = (
        this._wordListSaveChain || Promise.resolve()
      ).then(run, run);
      return this._wordListSaveChain;
    },

    async writeWordListFile() {
      try {
        const lines = this.wordList.map((item) => {
          const parts = [
            item.number || 20002,
            item.word != "" ? item.word : "-",
            item.pronunciation != "" ? item.pronunciation : "-",
            item.phoneticSplit != "" ? item.phoneticSplit : "-",
            item.syllable != "" ? item.syllable : "-",
            item.roots != "" ? item.roots : "-",
            item.partOfSpeech != "" ? item.partOfSpeech : "-",
            item.collocation != "" ? item.collocation : "-",
            item.exampleSentence != "" ? item.exampleSentence : "-",
            item.exampleTranslation != "" ? item.exampleTranslation : "-",
            item.level || "0",
            this.encodeWordNote(item.wordNote),
            item.user1 || "0,0,0",
            item.date || 0,
            item.require || "0",
            item.favorite || 0,
            item.user2 || "0,0,0",
            item.temp3 || "0,0",
          ];
          return parts.join("||");
        });
        // 首行写入顺序表头，第二行写入设置头，保证展示顺序与设置均可持久化；
        // 词表为空时仍保留这两行头，确保“清空单词表”后设置不丢失
        const orderHeader =
          "##WORD_ORDER||" + JSON.stringify(this.wordOrderTables);
        const settingsHeader =
          "##WORD_SETTINGS||" +
          (window.localStorage.getItem("wordReciterSettings") || "[]");
        const textContent =
          orderHeader +
          "\n" +
          settingsHeader +
          (lines.length === 0 ? "" : "\n" + lines.join("\n"));
        await localforage.setItem(
          this.user.username + "/PDJ-WordList.txt",
          textContent
        );
        window.localStorage.setItem("needUpdate", "1");
        if (!this.onOffline) {
          await api.post(
            "/files/!PDJ/user-" + this.user.username + "/PDJ-WordList.txt",
            textContent,
            true
          );
          window.localStorage.setItem("needUpdate", "0");
        }
      } catch (error) {
        window.localStorage.setItem("needUpdate", "1");
        alert(
          "向服务器保存文件失败：/!PDJ/user-" +
            this.user.username +
            "/PDJ-WordList.txt",
          error
        );
      }
    },
    resetAll() {
      const rawTarget = this.resetMasteryTarget;
      const targetLevel = Number(rawTarget);
      // 非数字、负数或超出掌握程度合法上限（0 ~ maxLevel-1）时拒绝写入
      if (
        rawTarget === "" ||
        rawTarget === null ||
        rawTarget === undefined ||
        !Number.isInteger(targetLevel) ||
        targetLevel < 0 ||
        targetLevel > this.resetTargetMax
      ) {
        window.alert(
          "掌握程度必须为 0 到 " + this.resetTargetMax + " 之间的整数。"
        );
        return;
      }
      // 单词范围本身无效时不重置，避免误把全量当成范围结果
      if (this.wordRangeEnabled && this.wordRangeInvalid) {
        window.alert(
          "单词范围无效（需满足 1 ≤ 起始序号 < 结束序号），本次未做任何修改。"
        );
        return;
      }
      // 与学习取词共用 getSelectedSegmentList：日期/分类/分类排除筛选 + 单词范围截取
      // 都在同一条链路上完成，重置范围与学习范围保持一致
      const targetList = this.getSelectedSegmentList();
      if (targetList.length === 0) {
        window.alert(
          this.wordRangeEnabled
            ? "当前「单词范围」第 " +
                this.wordRangeStart +
                "–" +
                this.wordRangeEnd +
                " 个内没有符合筛选条件的单词，本次未做任何修改。"
            : "当前筛选条件下没有符合条件的单词，本次未做任何修改。"
        );
        return;
      }
      const rangeText = this.wordRangeEnabled
        ? "当前词表中按「单词范围」截取的第 " +
          this.wordRangeStart +
          "–" +
          this.wordRangeEnd +
          " 个（共 " +
          targetList.length +
          " 个）单词"
        : "当前词表中的所有单词";
      const isConfirm = window.confirm(
        rangeText +
          "，其掌握程度将重置为" +
          targetLevel +
          "，收藏状态将一并清空，检测日期重置为当前日期；今日新词学习已完成数也将清零。确定吗？"
      );
      if (!isConfirm) return;
      const date = Date.now();
      let resetCount = 0;
      for (let i = 0; i < targetList.length; i++) {
        const obj = targetList[i];
        if (!this.isUser2) {
          // user1 格式为"掌握程度,收藏状态,检测日期"，第二段是收藏状态(0未收藏/1已收藏)
          obj.user1 = targetLevel + ",0," + date;
          obj.temp3 = "0," + obj.temp3.split(",")[1];
        } else {
          obj.user2 = targetLevel + ",0," + date;
          obj.temp3 = obj.temp3.split(",")[0] + ",0";
        }
        resetCount++;
      }
      // 掌握程度/收藏/检测日期已被整体改写，显式失效选词缓存
      this.invalidateSegmentCache();
      // 同步清零今日新词学习已完成数（内存态 + 本地记录）
      this.awarenessTodayCount = 0;
      this.awarenessDate = this.beijingStartOfDay();
      try {
        window.localStorage.removeItem(
          "wordReciterAwareness::" + this.user.username
        );
      } catch (e) {
        console.warn("新词学习进度清除失败", e);
      }
      const rangeSuffix = this.wordRangeEnabled
        ? "（已按「单词范围」第 " +
          this.wordRangeStart +
          "–" +
          this.wordRangeEnd +
          " 个执行）"
        : "";
      window.alert(
        "重置完成：" +
          resetCount +
          "个单词的掌握程度已重置为" +
          targetLevel +
          "，收藏状态已清除，今日新词学习已完成数已清零" +
          rangeSuffix +
          "。"
      );
    },

    // 显式失效选词计算（selectedBaseOrderedList 依赖本版本号，递增即强制重算）：
    // 只在真正改动词条数据的操作里调用；答题只更新 user1/user2（computed 自身会跟踪），
    // 不调用本方法，避免列表重算时重新乱序
    invalidateSegmentCache() {
      this.segmentCacheVersion++;
    },

    updateWordProperty(targetWord, newProperties) {
      const target = this.wordList.find(
        (item) => item.word.toLowerCase() === targetWord.word.toLowerCase()
      );

      if (!target) {
        console.warn(`not found: ${targetWord.word}`);
        return;
      }
      Object.assign(target, newProperties);
      this.invalidateSegmentCache();
    },

    initUtter() {
      this.audio = new Audio();
      if (this.hasSpeechSynthesis) {
        this.utterThis = new SpeechSynthesisUtterance();
      }
    },

    switchShowList() {
      if (this.initReciter || this.isTesting) return;
      this.cleanUp();
      this.tested = [];
      this.testDone = [];
      this.showNewWordList = !this.showNewWordList;
      setTimeout(() => {
        // 关闭列表时元素已随 v-if 卸载，需判空避免 TypeError
        const el = document.getElementById(this.wordIndex);
        if (el) el.scrollIntoView({ block: "start", behavior: "smooth" });
      }, 100);
    },

    toDetail(index) {
      this.tested[this.wordIndex - 1] = 0;
      this.tested[index] = 0;
      this.wordIndex = index + 1;
      this.showNewWordList = !this.showNewWordList;
    },

    testTTSurl() {
      let text = this.readContent;
      if (this.TTSurl.includes("zure-tts:")) {
        this.azureTTS(text, 2);
      } else {
        let ttsFullUrl = this.TTSurl + text;
        this.audio.src = ttsFullUrl;
        this.audio.playbackRate = this.speedOfUtter;
        this.audio.play().catch(() => {
          this.openAlert(1, this.$t("repeater.alert008"));
        });
        if (this.readCount != 0) {
          this.timeOutId2 = setTimeout(() => {
            this.handleRead();
          }, 18000);
          this.audio.onended = () => {
            this.handleRead();
          };
        }
      }
    },

    testTTSurlO() {
      let text = this.readContent;
      if (this.TTSurlO.includes("zure-tts:")) {
        this.azureTTSO(text);
      } else {
        let ttsFullUrlO = this.TTSurlO + text;
        this.audio.src = ttsFullUrlO;
        this.audio.playbackRate = this.speedOfOrigin;
        this.audio.play().catch(() => {
          this.openAlert(1, this.$t("repeater.alert008"));
        });
        if (this.readCount != 0) {
          this.timeOutId2 = setTimeout(() => {
            this.handleRead();
          }, 18000);
          this.audio.onended = () => {
            this.handleRead();
          };
        }
      }
    },
    handleRead() {
      if (this.timeOutId2) clearTimeout(this.timeOutId2);
      if (this.timeOutId4) clearTimeout(this.timeOutId4);
      if (this.timeOutId3) clearTimeout(this.timeOutId3);
      if (window.speechSynthesis) window.speechSynthesis.cancel();
      if (this.audio) this.audio.pause();
      if (this.currentAudio) this.currentAudio.pause();
      this.timeOutId2 = setTimeout(() => {
        if (this.readCount < this.selectList.length && this.readCount > 0)
          this.readCount++;
        else if (
          this.readCount == this.selectList.length &&
          this.isAutoNext &&
          this.wordIndex < this.studyWordList.length
        ) {
          this.wordIndex++;
          this.readCount = 0;
          setTimeout(() => {
            this.readCount = 1;
          }, 10);
        } else {
          this.cleanUp();
          this.readCount = 0;
        }
      }, this.interval * 1000);
    },
    getTranscribeKey() {
      let r = "";
      let s = "";
      let x;
      if (this.transcribeUrl.startsWith("defaultkey1")) {
        x = this.getKeyFromServer(1);
        s = x[0];
        r = x[1];
      } else if (this.transcribeUrl.startsWith("defaultkey2")) {
        x = this.getKeyFromServer(2);
        s = x[0];
        r = x[1];
      } else if (this.transcribeUrl.startsWith("defaultkey3")) {
        x = this.getKeyFromServer(3);
        s = x[0];
        r = x[1];
      } else if (this.transcribeUrl.startsWith("Default")) {
        x = this.getKeyFromServer(6);
        s = x[0];
        r = x[1];
      } else if (this.transcribeUrl.includes(",")) {
        s = this.transcribeUrl.split(",")[0].trim();
        if (this.transcribeUrl.split(",")[1])
          r = this.transcribeUrl.split(",")[1].trim();
      }
      this.sK = s;
      this.sR = r;
    },

    azureTTS(text, type) {
      let r = "";
      let v = "";
      let s = "";
      let x;
      if (this.TTSurl.startsWith("azure-tts:defaultkey1")) {
        x = this.getKeyFromServer(1);
        s = x[0];
        r = x[1];
        if (this.TTSurl.split(",")[2]) v = this.TTSurl.split(",")[2].trim();
        else v = "";
      } else if (this.TTSurl.startsWith("azure-tts:defaultkey2")) {
        x = this.getKeyFromServer(2);
        s = x[0];
        r = x[1];
        if (this.TTSurl.split(",")[2]) v = this.TTSurl.split(",")[2].trim();
        else v = "";
      } else if (this.TTSurl.startsWith("azure-tts:defaultkey3")) {
        x = this.getKeyFromServer(3);
        s = x[0];
        r = x[1];
        if (this.TTSurl.split(",")[2]) v = this.TTSurl.split(",")[2].trim();
        else v = "";
      } else if (this.TTSurl.startsWith("Azure-tts:defaultkey")) {
        x = this.getKeyFromServer(6);
        s = x[0];
        r = x[1];
        if (this.TTSurl.split(",")[2]) v = this.TTSurl.split(",")[2].trim();
        else v = "";
      } else {
        s = this.TTSurl.split("azure-tts:")[1].split(",")[0].trim();

        if (this.TTSurl.split(",")[1]) r = this.TTSurl.split(",")[1].trim();
        else r = "";

        if (this.TTSurl.split(",")[2]) v = this.TTSurl.split(",")[2].trim();
        else v = "";
      }

      const endpoint = `https://${r}.tts.speech.microsoft.com/cognitiveservices/v1`;
      const accessToken = this.gT(s, r);

      accessToken
        .then((token) => {
          const headers = {
            Authorization: `Bearer ${token}`,
            "Content-Type": "application/ssml+xml",
            "X-Microsoft-OutputFormat": "audio-16khz-128kbitrate-mono-mp3",
            "User-Agent": "YourAppName",
          };

          const body = `
          <speak version='1.0' xml:lang='${v.replace(/-[^-]*$/, "")}'>
            <voice name='${v}'>
              ${text}
            </voice>
          </speak>
        `;

          fetch(endpoint, {
            method: "POST",
            headers: headers,
            body: body,
          })
            .then((response) => response.blob())
            .then((blob) => {
              if (blob.size == 0) {
                console.log("too many requests to azure TTS!!!!");
                if (type == 1) {
                  this.ttsWrong = true;
                  if (this.timeOutId4) clearTimeout(this.timeOutId4);
                  this.timeOutId4 = setTimeout(() => {
                    this.ttsWrong = false;
                  }, 1000);
                }
                // 空音频不能直接卡住，跳过当前项继续后续朗读
                if (this.readCount != 0) this.handleRead();
                return;
              }
              localforage
                .setItem(this.TTSurl + text, { ttsBlob: blob })
                .then(() => {})
                .catch(() => {});

              this.audio.src = URL.createObjectURL(blob);
              this.audio.playbackRate = this.speedOfUtter;
              this.audio.play();
              if (this.readCount != 0) {
                this.timeOutId2 = setTimeout(() => {
                  this.handleRead();
                }, 18000);
                this.audio.onended = () => {
                  this.handleRead();
                };
              }
            })
            .catch((error) => {
              if (type == 1) {
                this.ttsWrong = true;
                if (this.timeOutId4) clearTimeout(this.timeOutId4);
                this.timeOutId4 = setTimeout(() => {
                  this.ttsWrong = false;
                }, 1000);
                return;
              } else {
                this.openAlert(
                  1,
                  "Wrong Azure TTS settings, or network error!",
                  error
                );
                return;
              }
            });
        })
        .catch(() => {
          if (type == 1) {
            this.ttsWrong = true;
            if (this.timeOutId4) clearTimeout(this.timeOutId4);
            this.timeOutId4 = setTimeout(() => {
              this.ttsWrong = false;
            }, 1000);
            if (this.readCount != 0) this.handleRead();
            return;
          } else {
            this.openAlert(1, this.$t("repeater.alert010"));
            return;
          }
        });
    },

    azureTTSO(text) {
      let r = "";
      let v = "";
      let s = "";
      let x;
      if (this.TTSurlO.startsWith("azure-tts:defaultkey1")) {
        x = this.getKeyFromServer(1);
        s = x[0];
        r = x[1];
        if (this.TTSurlO.split(",")[2]) v = this.TTSurlO.split(",")[2].trim();
        else v = "";
      } else if (this.TTSurlO.startsWith("azure-tts:defaultkey2")) {
        x = this.getKeyFromServer(2);
        s = x[0];
        r = x[1];
        if (this.TTSurlO.split(",")[2]) v = this.TTSurlO.split(",")[2].trim();
        else v = "";
      } else if (this.TTSurlO.startsWith("azure-tts:defaultkey3")) {
        x = this.getKeyFromServer(3);
        s = x[0];
        r = x[1];
        if (this.TTSurlO.split(",")[2]) v = this.TTSurlO.split(",")[2].trim();
        else v = "";
      } else if (this.TTSurlO.startsWith("Azure-tts:defaultkey")) {
        x = this.getKeyFromServer(6);
        s = x[0];
        r = x[1];
        if (this.TTSurlO.split(",")[2]) v = this.TTSurlO.split(",")[2].trim();
        else v = "";
      } else {
        s = this.TTSurlO.split("azure-tts:")[1].split(",")[0].trim();

        if (this.TTSurlO.split(",")[1]) r = this.TTSurlO.split(",")[1].trim();
        else r = "";

        if (this.TTSurlO.split(",")[2]) v = this.TTSurlO.split(",")[2].trim();
        else v = "";
      }

      const endpoint = `https://${r}.tts.speech.microsoft.com/cognitiveservices/v1`;
      const accessToken = this.gT(s, r);

      accessToken
        .then((token) => {
          const headers = {
            Authorization: `Bearer ${token}`,
            "Content-Type": "application/ssml+xml",
            "X-Microsoft-OutputFormat": "audio-16khz-128kbitrate-mono-mp3",
            "User-Agent": "YourAppName",
          };

          const body = `
          <speak version='1.0' xml:lang='${v.replace(/-[^-]*$/, "")}'>
            <voice name='${v}'>
              ${text}
            </voice>
          </speak>
        `;

          fetch(endpoint, {
            method: "POST",
            headers: headers,
            body: body,
          })
            .then((response) => response.blob())
            .then((blob) => {
              if (blob.size == 0) {
                console.log("too many requests to azure TTS");
                // 空音频跳过当前项，继续后续朗读
                if (this.readCount != 0) this.handleRead();
                return;
              }

              localforage
                .setItem(this.TTSurlO + text, { ttsBlob: blob })
                .then(() => {})
                .catch(() => {});

              this.audio.src = URL.createObjectURL(blob);
              this.audio.playbackRate = this.speedOfOrigin;
              this.audio.play();
              if (this.readCount != 0) {
                this.timeOutId2 = setTimeout(() => {
                  this.handleRead();
                }, 18000);
                this.audio.onended = () => {
                  this.handleRead();
                };
              }
            })
            .catch((error) => {
              this.openAlert(
                1,
                "Wrong Azure TTS settings, or network error!",
                error
              );
              return;
            });
        })
        .catch(() => {
          this.openAlert(1, this.$t("repeater.alert010"));
          if (this.readCount != 0) this.handleRead();
          return;
        });
    },

    async gT(s, r) {
      const tokenEndpoint = `https://${r}.api.cognitive.microsoft.com/sts/v1.0/issueToken`;
      const headers = {
        "Ocp-Apim-Subscription-Key": s,
      };

      const response = await fetch(tokenEndpoint, {
        method: "POST",
        headers: headers,
      });
      return response.text();
    },

    getKeyFromServer(x) {
      const encryptedMap = {
        1: [atob(this.sh), atob("amFwYW5lYXN0")],
        2: [atob(this.po), atob("ZWFzdHVz")],
        3: [atob(this.re), atob("c291dGhlYXN0YXNpYQ==")],
        4: [atob(this.aa), atob(this.ab)],
        5: [atob(this.pm), atob("Z2xvYmFs")],
        6: [atob(this.at), atob("ZWFzdGFzaWE=")],
      };
      return encryptedMap[x];
    },

    getValue2(x) {
      const encryptedMap = {
        2: [
          atob("YzNjMDU5ZWNmNDdlNDg5YzhkYjBkMDM4ODY3ZTc1YzE="),
          atob("ZWFzdHVz"),
        ],
      };
      return encryptedMap[x];
    },

    testTTSVoice() {
      if (this.readCount == 0) this.cleanUp();
      this.utterThis.text = this.readContent;
      if (this.langInTransLine == "") {
        this.langInTransLine = navigator.language || navigator.userLanguage;
      }
      this.utterThis.lang = this.langInTransLine;
      this.utterThis.rate = this.speedOfUtter;
      let voices = window.speechSynthesis.getVoices();
      let formattedLang =
        this.utterThis.lang.substring(0, 3) +
        this.utterThis.lang.substring(3).toUpperCase();
      this.utterThis.voice = voices.filter(function (voice) {
        return voice.lang.includes(formattedLang);
      })[this.reader - 1];
      window.speechSynthesis.speak(this.utterThis);

      if (this.readCount != 0) {
        this.timeOutId2 = setTimeout(() => {
          this.handleRead();
        }, 18000);
        this.utterThis.onend = () => {
          this.handleRead();
        };
      }
    },

    testTTSVoiceO() {
      if (this.readCount == 0) this.cleanUp();
      this.utterThis.text = this.readContent;
      if (this.langInOriginLine == "") {
        this.langInOriginLine = "en-US";
      }
      this.utterThis.lang = this.langInOriginLine;
      this.utterThis.rate = this.speedOfOrigin;
      let voices = window.speechSynthesis.getVoices();
      let formattedLang =
        this.utterThis.lang.substring(0, 3) +
        this.utterThis.lang.substring(3).toUpperCase();
      this.utterThis.voice = voices.filter(function (voice) {
        return voice.lang.includes(formattedLang);
      })[this.readerO - 1];
      window.speechSynthesis.speak(this.utterThis);
      if (this.readCount != 0) {
        this.timeOutId2 = setTimeout(() => {
          this.handleRead();
        }, 18000);
        this.utterThis.onend = () => {
          this.handleRead();
        };
      }
    },

    resetTTSurl() {
      this.TTSurl =
        "azure-tts:defaultkey1,eastasia,zh-CN-YunyiMultilingualNeural";
      this.TTSurlO = "azure-tts:defaultkey1,eastasia,en-US-GuyNeural";
    },
    resetTranslatorurl() {
      this.translatorUrl = "ali-translator:default";
    },
    cleanUp() {
      this.showLevelMemoBox = false;
      // 正常清理即解除答题锁定，避免只能等 6 秒兜底
      if (this.timeOutId7) clearTimeout(this.timeOutId7);
      this.timeOutId7 = null;
      this.answerLocked = false;
      if (window.speechSynthesis) window.speechSynthesis.cancel();
      if (this.audio) this.audio.pause();
      if (this.currentAudio) this.currentAudio.pause();
      if (this.audioRecorded) this.audioRecorded.pause();
      if (this.timeOutId2) clearTimeout(this.timeOutId2);
      if (this.timeOutId4) clearTimeout(this.timeOutId4);
      if (this.timeOutId5) clearTimeout(this.timeOutId5);
      if (this.timeOutId6) clearTimeout(this.timeOutId6);
      if (this.timeOutId3) clearTimeout(this.timeOutId3);
      if (this.onRecPlay) this.onRecPlay = false;
      if (this.intervalId) clearInterval(this.intervalId);
      if (this.speechInterval) clearInterval(this.speechInterval);
      if (this.audioRecorded && this.audioRecorded.removeEventListener) {
        this.audioRecorded.removeEventListener("ended", this.endRecPlay, false);
      }
      // 单词朗读/释义朗读的 ended 回调注册在 hookWordEnd / hookDefEnd 里，
      // 旧代码移除的 endUtter 从未注册过，导致这些回调残留。改为移除真实回调。
      this.removeWordEndHooks();
      this.removeDefEndHooks();
      if (this.readCount != 0) {
        this.touches = 0;
        if (this.timeOutId2) clearTimeout(this.timeOutId2);
        this.readCount = 0;
        return;
      }
    },
    onSetting() {
      this.isSetting = !this.isSetting;
      this.cleanUp();
    },

    click() {
      this.touches++;
      this.cleanUp();
      if (!this.clickTimer) {
        this.clickTimer = setTimeout(() => {
          this.clickTimer = null;
        }, 300);
        this.touches = 0;
        this.readTestWord();
      } else {
        clearTimeout(this.clickTimer);
        this.clickTimer = null;
        //double click
        this.cleanUp();
      }
    },

    dblClick(event) {
      event.preventDefault();
      this.cleanUp();
      this.touches = 0;
      return;
    },

    startDrag(event) {
      if (this.isTouchDevice) return;
      event.preventDefault();

      this.startTime = new Date().getTime();
      this.startX = event.clientX;
      this.startY = event.clientY;
    },
    endDrag(event) {
      if (this.isTouchDevice) return;
      event.preventDefault();
      let timeNow = new Date().getTime();
      if (timeNow - this.startTime < 1000) {
        if (this.isSetting) {
          this.isSetting = false;
          this.showTestSetting = false;
          this.click();
          return;
        }
      }
      this.timeDiff = new Date().getTime() - this.startTime;
      this.distanceX = event.clientX - this.startX;
      this.distanceY = event.clientY - this.startY;
      if (
        this.timeDiff < 300 &&
        Math.abs(this.distanceX) > Math.abs(this.distanceY) &&
        Math.abs(this.distanceX) > 30
      ) {
        this.checkNav(this.distanceX, "SWITCHIMG");
        return;
      }
      if (timeNow - this.startTime < 1000)
        window.getSelection().removeAllRanges();
      if (Math.abs(this.distanceX) < 5 && Math.abs(this.distanceY) < 5) {
        if (!(this.toMedia && this.hasMedia && this.selectedMedia !== 1))
          this.click();
        else this.mediaClick();
      }
    },

    startTouch(event) {
      event.preventDefault();
      this.startTime = new Date().getTime();
      this.startX = event.touches[0].clientX;
      this.startY = event.touches[0].clientY;
    },

    endTouch(event) {
      event.preventDefault();
      let timeNow = new Date().getTime();
      if (timeNow - this.startTime < 1000) {
        if (this.isSetting) {
          this.isSetting = false;
          this.showTestSetting = false;
          return;
        }
      }
      this.timeDiff = new Date().getTime() - this.startTime;
      this.distanceX = event.changedTouches[0].clientX - this.startX;
      this.distanceY = event.changedTouches[0].clientY - this.startY;
      if (
        this.timeDiff < 300 &&
        Math.abs(this.distanceX) > Math.abs(this.distanceY) &&
        Math.abs(this.distanceX) > 30
      ) {
        this.checkNav(this.distanceX, "SWITCHIMG");
        return;
      }

      if (timeNow - this.startTime < 1000)
        window.getSelection().removeAllRanges();
      if (Math.abs(this.distanceX) < 5 && Math.abs(this.distanceY) < 5)
        if (!(this.toMedia && this.hasMedia && this.selectedMedia !== 1))
          this.click();
        else this.mediaClick();
    },

    shuffle(arr) {
      let res = [...arr];
      for (let i = res.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [res[i], res[j]] = [res[j], res[i]];
      }
      return res;
    },

    checkNav(x, mode) {
      if (x > 0 && mode == "SWITCHIMG") {
        this.toLastWord();
      } else if (x < 0 && mode == "SWITCHIMG") {
        this.toNextWord();
      }
    },

    async updatePreview() {
      if (window.speechSynthesis) window.speechSynthesis.cancel();
      let dirs = this.$route.fullPath.split("/");
      this.name = decodeURIComponent(dirs[dirs.length - 1]);
      if (!this.listing) {
        try {
          const path = url.removeLastDir(this.$route.path);
          const res = await api.fetch(path);
          this.listing = res.items;
        } catch (e) {
          this.$showError(e);
        }
      }
    },

    async getMediaList() {
      try {
        this.mediaList = await api.fetch("/files/!PDJ/media/");
      } catch (e) {
        console.warn("获取媒体列表失败", e);
      }
    },

    blurActiveInput() {
      const activeEl = document.activeElement;
      if (activeEl.tagName === "INPUT") {
        activeEl.blur();
      }
    },

    key(event) {
      // 自然拼读规则编辑弹窗打开期间，禁用方向键切词与朗读、回车跳词
      if (
        this.isSetting ||
        this.isInstruction ||
        this.showReadAll ||
        this.showLevelMemoEditor
      )
        return;
      if (event.which === 39 || event.key === "Enter" || event.keyCode === 13) {
        if (this.editWord || this.addWord) return;
        if (
          (event.key === "Enter" || event.keyCode === 13) &&
          (this.showDic || this.showRead || this.showSpell || this.showCloze)
        ) {
          // 可提交条件：听写输满、拼写字母填满、填空已完成作答
          const answerReady = this.showSpell
            ? this.isStudying
              ? this.currentSpelling.length === this.originalItems.length &&
                this.originalItems.length > 0
              : this.isCorrect
            : this.showCloze
            ? this.showFeedback
            : this.isDictationReady;
          if (!answerReady) {
            if (this.showSpell) event.preventDefault();
            this.readTestWord();
            return;
          }
          // 学习/测试模式先提交判题，避免直接跳词；判过一次后不再重复
          if (!this.isAnswered) {
            this.checkAnswser();
            return;
          }
        } else if (
          (event.key === "Enter" || event.keyCode === 13) &&
          this.isTesting &&
          !this.showSelectT &&
          !this.isAnswered
        ) {
          this.checkAnswser();
          return;
        } else if (this.isTesting && !this.isAnswered) {
          return;
        }
        this.blurActiveInput();
        setTimeout(() => {
          this.activeInput = true;
          this.toNextWord();
        }, 100);
      } else if (event.which === 37) {
        if (this.editWord) return;
        if (this.isTesting && !this.isAnswered) {
          return;
        }
        this.toLastWord();
      } else if (event.which === 40) {
        this.readTestWord();
      } else if (event.which === 38) {
        this.onTransO = !this.onTransO;
        this.onTransT = !this.onTransT;
      }
    },

    handleResize() {
      this.viewportWidth = window.innerWidth;
      this.mobileScreen = this.checkMobileScreen();
      this.resized = true;
    },
    close() {
      this.cleanUp();
      if (this.toMedia) {
        this.itemName = "";
        // 后缀状态也要复位，否则下次进入媒体浏览会从上次的 -1/-2 变体继续
        this.suf = "";
        this.cleanUp();
        this.playCount = 0;
        if (
          (this.isTesting || this.isStudying) &&
          this.wordIndex <= this.studyWordList.length - 1
        ) {
          this.isAnswered = false;
          this.answerWord = "";
          this.isCorrect = false;
          this.combineLetterCorrect = false;
        }
        if (this.showSelect || this.showSelectT) this.clzGenerateOptions();

        if (
          (this.activeInput &&
            this.isTesting &&
            !this.showSelectT &&
            !this.inputByLetters &&
            !this.isAnswered) ||
          (this.isStudying &&
            !this.showSpell &&
            (this.showCloze || this.showDic || this.showRead))
        ) {
          this.$nextTick(() => {
            document.getElementsByClassName("autoFocus")[0].focus();
            this.activeInput = false;
          });
        }
        this.toMedia = false;

        return;
      }
      if (this.showNewWordList) {
        this.showNewWordList = !this.showNewWordList;
        return;
      }
      if (this.addBatchWord) {
        this.addBatchWord = false;
        this.prFilterLevel = "";
        return;
      }
      if (this.prOutput) {
        this.prOutput = false;
        return;
      }
      if (this.isSetting) {
        this.onSetting();
        return;
      }
      if (this.showReadAll) {
        this.closeReadSetting();
        return;
      }
      if (this.insertWord) {
        this.insertWord = false;
        return;
      }
      if (this.editWord) {
        this.editWord = false;
        return;
      }
      if (this.isInstruction) {
        this.closeInstruction();
        return;
      }
      if (this.showFav) {
        // 从收藏列表退出时恢复进入前的学习全集与位置
        this.studyWordList = this.testAllList;
        this.wordIndex = this.tempIndex;
        this.showFav = false;
        return;
      }
      if (this.isStudying) {
        this.isStudying = false;
        this.initReciter = true;
        this.switchShow();
        return;
      }
      if (this.isTesting) {
        this.isTesting = false;
        this.initReciter = true;
        this.switchShow();
        return;
      }
      if (this.addWord) {
        this.addWord = false;
        this.toEditWord = false;
        this.initReciter = true;
        this.switchShow();
        return;
      }
      auth.logout();
    },
  },
};
</script>

<style scoped>
/* 顶部单词信息（掌握程度/序号/等级/分类）：最宽不超过网页的一半，超出用 ... 省略 */
.head-word-info {
  display: inline-block;
  max-width: 50vw;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  vertical-align: middle;
}
.radio-item {
  font-weight: 300;
  color: beige;
  margin-bottom: 8px;
}
#prWordExcelGenerator {
  background-color: #f5f7fa;
  color: #333;
  line-height: 1.6;
  padding: 20px;
  overflow-y: auto;
  height: calc(100% - 4.2em);
  top: 4.2em;
  position: absolute;
  width: 100%;
}
.addNew {
  background: rgba(52, 152, 219, 0.2);
  color: yellow;
}

.prContainer {
  max-width: 1200px;
  margin: 0 auto;
  background-color: white;
  border-radius: 12px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
  overflow: hidden;
}

.prHeader {
  background: linear-gradient(135deg, #00b894 0%, #00cec9 100%);
  color: white;
  padding: 0;
  text-align: center;
  display: -webkit-box;
}

.layout2-container {
  display: flex;
}

h1 {
  font-size: 2.2rem;
  margin-bottom: 10px;
}

.prContent {
  display: flex;
  flex-direction: column;
  padding: 0;
}

.prSection {
  padding: 25px;
  border-bottom: 1px solid #eaeaea;
}

.prSectionTitle {
  font-size: 1.4rem;
  margin-bottom: 20px;
  color: #2c3e50;
  display: flex;
  align-items: center;
}

.prSectionTitle i {
  margin-right: 10px;
  color: #00b894;
}

.prWordList {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 15px;
  max-height: 300px;
  overflow-y: auto;
  padding: 10px;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  background-color: #fafafa;
}

.prWordItem {
  display: flex;
  align-items: center;
  padding: 10px 15px;
  background-color: white;
  border-radius: 6px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
  transition: all 0.2s;
}

.prWordItem:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.prWordItem input[type="checkbox"] {
  margin-right: 12px;
  transform: scale(1.2);
}

.prWordText {
  font-weight: 600;
  color: #2c3e50;
}

.prPartOfSpeech {
  margin-left: 10px;
  font-style: italic;
  color: #7f8c8d;
  font-size: 0.9rem;
}

.prSelectAll {
  display: flex;
  align-items: center;
  margin-bottom: 15px;
  padding: 10px 15px;
  background-color: #e8f4fc;
  border-radius: 6px;
}

.prSelectAll1 {
  display: flex;
  flex-direction: column;
  margin-bottom: 15px;
  padding: 10px 15px;
  background-color: #e8f4fc;
  border-radius: 6px;
}

.prSelectAll input[type="checkbox"] {
  margin-right: 10px;
  transform: scale(1.2);
}

.prExcelOptions {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  margin-bottom: 25px;
}

.prOptionGroup {
  display: flex;
  flex-direction: column;
}

label {
  font-weight: 600;
  color: #2c3e50;
}

input[type="number"],
input[type="text"] {
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 1rem;
}

.prPreview {
  margin-top: 20px;
  padding: 20px;
  background-color: #f8f9fa;
  border-radius: 8px;
  border: 1px dashed #ccc;
}

.prPreviewTitle {
  font-size: 1.2rem;
  margin-bottom: 15px;
  color: #2c3e50;
}

.prPreviewContent {
  background-color: white;
  padding: 20px;
  border-radius: 6px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
  min-height: 200px;
  overflow-x: auto;
}

.prPreviewTable {
  width: 100%;
  border-collapse: collapse;
  border: 1px solid #000;
}

.prPreviewTable td {
  border-top: 1px solid #000;
  border-bottom: 1px solid #000;
  border-left: 1px dashed #000;
  border-right: 1px dashed #000;
  padding: 3px;
  text-align: center;
  height: 30px;
}
.prPreviewTable td:nth-child(9) {
  border-left: 1px solid #000;
}

.prPreviewTable td:first-child {
  border-left: 1px solid #000;
}

.prPreviewTable td:last-child {
  border-right: 1px solid #000;
}

.prCheckboxCell {
  justify-content: space-around;
}

.prCheckbox {
  width: 12px;
  height: 12px;
  border: 1px solid #7f8c8d;
  border-radius: 2px;
  display: inline-block;
  margin: 0 2px;
}

.prExportButtons {
  display: flex;
  gap: 15px;
  justify-content: center;
  margin-top: 25px;
}

.prExportBtn {
  padding: 12px 25px;
  font-size: 1.1rem;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s;
  font-weight: 600;
  border: none;
  min-width: 180px;
}

.prHtmlBtn {
  background: linear-gradient(135deg, #00b894 0%, #00cec9 100%);
  color: white;
}

.prPrintBtn {
  background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
  color: white;
}

.prExportBtn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 206, 201, 0.4);
}

.prExportBtn:active {
  transform: translateY(0);
}

.prExportBtn:disabled {
  background: #bdc3c7;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

.prStats {
  display: flex;
  justify-content: space-between;
  margin-top: 15px;
  color: #7f8c8d;
  font-size: 0.9rem;
  flex-wrap: wrap;
  gap: 10px;
}

@media (max-width: 768px) {
  #prWordExcelGenerator {
    padding: 10px;
  }

  .prWordList {
    grid-template-columns: 1fr;
  }

  .prExcelOptions {
    grid-template-columns: 1fr;
  }

  .prSection {
    padding: 15px;
  }

  .prExportButtons {
    flex-direction: column;
    align-items: center;
  }

  .prStats {
    flex-direction: column;
    align-items: center;
  }
}

/* 样式部分保持不变 */
.clz-vocabulary-test {
  display: flex;
  justify-content: center;
  box-shadow: 0 10px 15px -3px rgba(37, 99, 235, 0.1);
  align-items: center;
  height: 99%;
  padding: 0;
  overflow-y: auto;
}

.clz-test-container {
  display: flex;
  flex-direction: column;
  justify-content: center;
  width: 100vh;
  background-color: white;
  padding: 6px;
  border-radius: 6px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
  height: 100%;
}

.clz-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
  flex-wrap: wrap;
  gap: 6px;
}

/* 开关样式 */
.clz-switch {
  display: flex;
  align-items: center;
  gap: 5px;
  cursor: pointer;
}

.clz-switch input {
  opacity: 0;
  width: 0;
  height: 0;
}

.clz-slider {
  width: 30px;
  height: 14px;
  background-color: #ccc;
  border-radius: 14px;
  transition: 0.4s;
  position: relative;
}

.clz-slider:before {
  position: absolute;
  content: "";
  height: 10px;
  width: 10px;
  left: 2px;
  bottom: 2px;
  background-color: white;
  border-radius: 50%;
  transition: 0.4s;
}

input:checked + .clz-slider {
  background-color: #42b983;
}

input:checked + .clz-slider:before {
  transform: translateX(16px);
}

.clz-switch-text {
  font-size: 11px;
  color: #666;
}

.clz-word-display {
  background-color: #f0f5ff;
  padding: 5px;
  border-radius: 4px;
  margin-bottom: 10px;
  text-align: center;
}

.clz-word-display h3 {
  font-size: 1.5em;
  color: blue;
  margin: 0;
  min-height: 1.2em;
}

.clz-options {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 12px;
}

.clz-option {
  padding: 18px 10px;
  background-color: #f8f9fa;
  border: 1px solid #e9ecef;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1em;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.clz-correct {
  background-color: springgreen;
  border-color: #a5d6a7;
  color: blue;
  font-weight: bold;
}

.clz-incorrect {
  background-color: tomato;
  border-color: #ef9a9a;
  color: blue;
}

.clz-disabled {
  cursor: not-allowed;
}

/* 原文显示样式 */
.clz-original-meaning,
.clz-original-word {
  color: blue;
  font-style: italic;
  margin-left: 6px;
  padding-left: 6px;
  border-left: 1px dashed #ddd;
}

.clz-next-btn {
  width: 100%;
  padding: 6px;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 13px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.clz-next-btn:hover {
  background-color: #359e75;
}

/* 小屏幕适配 */
@media (max-width: 480px) {
  .clz-header {
    flex-direction: column;
    align-items: flex-start;
  }

  .clz-option {
    font-size: 1em;
    padding: 7px 8px;
  }
}
.no-select {
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}
.allow-select {
  -webkit-user-select: text;
  -moz-user-select: text;
  -ms-user-select: text;
  user-select: text;
}
.cl1 {
  width: 6em;
  text-align: left;
}
.cl2 {
  display: flex;
  margin: 0 1em;
  align-items: center;
}
.cloze-section {
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.word-item {
  margin: 0;
}

.blank-input {
  width: 9rem;
  padding: 6px 2px;
  background: gray;
  border: 2px solid #bdc3c7;
  border-radius: 4px;
  margin: 0 5px;
  text-align: center;
  transition: all 0.3s;
}

/* 单词模式样式 */
.cloze-word {
  text-align: center;
  margin-bottom: 45px;
}

.letters-container {
  color: wheat;
  font-size: 24px;
  letter-spacing: 8px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
}

.letter-input {
  width: 30px;
  height: 30px;
  padding: 0;
  border: 2px solid #bdc3c7;
  border-radius: 4px;
  font-size: 20px;
  text-align: center;
  margin: 0 2px;
  transition: all 0.3s;
}

.fixed-letter {
  min-width: 30px;
  text-align: center;
}

/* 通用输入样式 */
.blank-input:focus,
.letter-input:focus {
  outline: none;
  border-color: #3498db;
  box-shadow: 0 0 0 2px rgba(52, 152, 219, 0.2);
}

.blank-input.correct,
.letter-input.correct {
  border-color: #2ecc71;
  background-color: rgba(46, 204, 113);
}

.blank-input.incorrect,
.letter-input.incorrect {
  border-color: #e74c3c;
  background-color: #e66666;
}

.feedback {
  border-radius: 4px;
  text-align: center;
  font-size: 17px;
}

.game-container {
  width: 100%;
  border-radius: 12px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.05);
  padding: 0 10px;
}
.spelling-area {
  animation: fadeIn 0.5s ease;
}
.current-spelling {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  justify-content: center;
  min-height: 65px;
  align-items: center;
  border-radius: 0 0 8px 0;
}
.spelled-letter {
  width: 50px;
  height: 50px;
  background-color: #f1f5f9;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 35px;
  font-weight: 600;
  color: #2c3e50;
  transition: all 0.3s ease;
  position: relative;
  cursor: pointer;
}

.spelled-word {
  padding: 3px 8px;
  background-color: #f1f5f9;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 18px;
  font-weight: 600;
  color: #2c3e50;
  transition: all 0.3s ease;
  cursor: pointer;
}
.spelled-word:not(.is-correct):hover {
  background-color: #e1e8ed;
  transform: scale(1.05);
}
.is-correct .spelled-letter,
.is-correct .spelled-word {
  background-color: #2ecc71;
  color: white;
  cursor: default;
}
.correct-message {
  text-align: center;
  color: #2ecc71;
  font-size: 18px;
  margin-bottom: 20px;
  padding: 10px;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}
.error-message {
  text-align: center;
  color: #e74c3c;
  font-size: 18px;
  margin-bottom: 20px;
  padding: 10px;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}
.shuffled-items {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  justify-content: center;
  margin-bottom: 28px;
}
.letter-btn {
  width: 35px;
  height: 35px;
  border: none;
  border-radius: 6px;
  background-color: #3498db;
  color: white;
  font-size: 20px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
  box-shadow: 0 4px 6px rgba(52, 152, 219, 0.1);
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}
.letter-btn:disabled,
.word-btn:disabled {
  background-color: #ecf0f1;
  color: #bdc3c7;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}
.letter-btn:not(:disabled):hover,
.word-btn:not(:disabled):hover {
  background-color: #2980b9;
  transform: translateY(-2px);
  box-shadow: 0 6px 8px rgba(52, 152, 219, 0.2);
}
.letter-btn:not(:disabled):active,
.word-btn:not(:disabled):active {
  transform: translateY(0);
  box-shadow: 0 2px 4px rgba(52, 152, 219, 0.1);
}
.control-buttons {
  display: flex;
  gap: 15px;
  justify-content: center;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.spelled-letter[title="空格"]::after,
.letter-btn[title="空格"]::after {
  content: attr(title);
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  background-color: #2c3e50;
  color: white;
  padding: 2px 6px;
  border-radius: 4px;
  font-size: 12px;
  white-space: nowrap;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.2s ease;
}
.spelled-letter[title="空格"]:hover::after,
.letter-btn[title="空格"]:hover::after {
  opacity: 1;
}
#repeater {
  background-color: rgba(0, 0, 0, 0.99);
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1005;
  overflow: hidden;
}

/* 分类多选列表（可选分类/已有分类/排除分类）：固定两行高，超出纵向滚动 */
.category-chips {
  /* 行高固定为 1.2，行高 + 上下内边距(0.25em×0.9em)≈1.53em，两行加间距 0.5em ≈ 3.56em */
  line-height: 1.2;
  max-height: 3.56em;
  overflow-y: auto;
  touch-action: pan-y;
  overscroll-behavior: contain;
  -webkit-overflow-scrolling: touch;
}

#repeater .repeater {
  text-align: center;
  height: 100%;
  margin: 0 1em 0 1em;
  display: flex;
  flex-direction: column;
  justify-content: space-evenly;
}

#repeater .spinner {
  text-align: center;
  position: fixed;
  top: calc(50% + 1.85em);
  left: 50%;
  transform: translate(-50%, -50%);
}

#repeater .spinner > div {
  width: 18px;
  height: 18px;
  background-color: white;
}

input.input.input--repeater,
textarea.input.input--repeater {
  margin: 0.3em 0;
  display: inline;
  width: 8em;
  padding: 0.2em;
  border-radius: 3px;
}
.videoFullScreen {
  text-shadow: 2px 2px 2px #000;
  z-index: 1000;
}
span.subject {
  flex-grow: 1;
  margin: 0;
  display: inline-block;
  width: 15em;
  color: white;
}

span.headSubject {
  display: inline;
  color: black;
}

header {
  background: transparent;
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

/* 设置框背后的全屏透明遮罩：点击框外关闭设置框 */
.setting-box-backdrop {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 1009;
  background: transparent;
}

.settingBox {
  position: relative;
  color: white;
  width: 100%;
  height: 100%;
  padding: 1em;
  border-radius: 10px;
  overflow-y: auto;
  background: grey;
  max-width: 100vw;
  overflow-x: hidden;
  padding: 0 10px;
  box-sizing: border-box;
}

.rename-category-modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 2000;
}

.rename-category-modal {
  background: #2d3748;
  color: white;
  padding: 1.5em;
  border-radius: 10px;
  width: 90%;
  max-width: 30em;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
}

.rename-category-tabs {
  display: flex;
  gap: 0.5em;
  margin-bottom: 1em;
}
.rename-category-tab {
  flex: 1;
  padding: 0.5em;
  border: none;
  border-radius: 6px;
  background: #4a5568;
  color: white;
  font-size: 1em;
  cursor: pointer;
}
.rename-category-tab.active {
  background: springgreen;
  color: #1a202c;
  font-weight: bold;
}

/* 旧词复习中拼读练习弹窗 */
.phonics-modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: #000;
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 3000;
}

.phonics-modal-close {
  position: fixed;
  top: 0.5em;
  right: 0.5em;
  color: #fff;
  font-size: 2em;
  cursor: pointer;
  z-index: 3001;
  background: rgba(0, 0, 0, 0.4);
  border-radius: 50%;
  padding: 0.2em;
}

.phonics-modal-card {
  max-height: 85vh;
}

/* 自然拼读规则提醒框：悬浮固定在屏幕左侧，宽 30%、高 100% */
.levelMemoBox {
  position: fixed;
  left: 0;
  top: 0em;
  width: 20%;
  height: 100%;
  margin: 0;
  padding: 0.5em 0.8em;
  background-color: #2d3748;
  border: 1px solid #4a5568;
  border-radius: 0.5em;
  box-sizing: border-box;
  color: white;
  font-size: 1rem;
  text-align: left;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  z-index: 1008;
}

.levelMemoContent {
  flex: 1 1 auto;
  min-height: 0;
  overflow-y: auto;
  white-space: pre-line;
  line-height: 1.5;
}

.levelMemoPart + .levelMemoPart {
  margin-top: 0.6em;
  padding-top: 0.6em;
  border-top: 1px dashed #4a5568;
}

/* 自然拼读规则中成对 # 标记的关键词：放大加粗显示 */
.levelMemoKey {
  font-size: 1.28em;
  font-weight: bold;
  color: yellow;
}

.showMsg {
  z-index: 1025;
  position: fixed;
  text-align: center;
  width: 100%;
  left: 50%;
  transform: translate(-50%, 0);
}

input:disabled {
  background-color: #bbbaba;
}

.custom-alert {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.1);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 3000;
}

.custom-alert-content {
  background-color: white;
  padding: 20px;
  border-radius: 5px;
  text-align: center;
  max-height: 60vh;
  display: flex;
  flex-direction: column;
}

.custom-alert-content button {
  margin-top: 10px;
  width: auto;
  max-width: 200px;
  align-self: center;
}

.subTools-overlay {
  z-index: 2010;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: top;
}

.subTools {
  display: flex;
  flex-direction: column;
  background-color: white;
  padding: 20px;
  border-radius: 5px;
  width: 51%;
  margin-top: 1em;
  height: 18.8em;
  font-size: 0.9em;
}
.subTools-content {
  flex-grow: 1;
}

.subTools-tabs {
  display: flex;
  justify-content: space-around;
  border-bottom: 1px solid #ccc;
  position: relative;
}

.subTools-tabs button {
  background: none;
  border: 1px solid transparent;
  border-bottom: none;
  cursor: pointer;
  padding: 8px 16px;
  border-top-left-radius: 4px;
  border-top-right-radius: 4px;
  position: relative;
  bottom: -1px;
}

.subTools-tabs button.active {
  font-weight: bold;
  border-color: #ccc;
  border-bottom: 1px solid white;
  background-color: white;
}

.subTools-buttons {
  display: flex;
  justify-content: flex-end;
}

.subTools-buttons button {
  margin-left: 3px;
}

.option-item {
  cursor: pointer;
  padding: 12px;
  margin: 8px 0;
  font-size: 16px;
  color: #555;
  background: #f0f0f0;
  border-radius: 8px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  transition:
    transform 0.3s,
    box-shadow 0.3s;
}

.option-item:hover {
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
  background: #e8e8e8;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}

@keyframes scaleIn {
  from {
    transform: scale(0);
    opacity: 0;
  }
  to {
    transform: scale(1);
    opacity: 1;
  }
}

@media (max-width: 738px) {
  #repeater .repeater {
    margin: 0;
  }
  /* 手机端屏幕过窄，拼读规则提醒框显示不下，仅电脑端显示 */
  .levelMemoBox {
    display: none;
  }
  .layout2-container {
    flex-direction: column;
  }

  .layout2-table {
    width: 100%;
    margin-bottom: 10px;
  }

  .layout3-container {
    flex-direction: column;
  }

  .layout3-table {
    width: 100%;
    margin-bottom: 10px;
  }

  header {
    display: flex;
    justify-content: space-around !important;
  }

  span.subject {
    width: 13em;
  }

  .subTools {
    width: 95%;
  }

  .settingBoxContainer {
    width: 100%;
  }
  .clz-test-container {
    width: 100%;
  }

  input.input.input--repeater,
  textarea.input.input--repeater {
    width: 7em;
    margin: 0.3em 0;
    border-radius: 3px;
  }
}
/* 通用卡片样式 */
.word-card {
  background: white;
  border-radius: 6px;
  box-shadow: 0 10px 15px -3px rgba(37, 99, 235, 0.1);
  height: 99%;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  margin: auto;
  overflow-y: auto;
}

.word-card:hover {
  box-shadow:
    0 20px 25px -5px rgba(37, 99, 235, 0.1),
    0 10px 10px -5px rgba(37, 99, 235, 0.04);
}

/* 单词标题 */
.word-title {
  text-align: center;
}

.word-title h2 {
  font-weight: bold;
  color: #2563eb;
  letter-spacing: 0.05em;
  margin: 0;
}
/* 音标部分 */
.phonetics-content {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.75rem;
  font-size: 1.125rem;
  color: #374151;
}

.phonetic-item {
  background: white;
  padding: 0;
  border-radius: 0.5rem;
  box-shadow: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
}

/* 拼读拆分部分 */
.syllables-content {
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 1.125rem;
  font-weight: 500;
}

.syllable-item {
  display: inline-block;
  padding: 0.25rem 0.5rem;
  transition: all 0.3s ease;
}

.syllable-separator {
  margin: 0 0.5rem;
  color: #9ca3af;
  display: flex;
  align-items: center;
}

/* 字母行 */
.letters-content {
  display: flex;
  justify-content: center;
  font-size: 1.2em;
  font-weight: 600;
  gap: 0.25rem;
}

.letter-item {
  display: inline-block;
  text-align: center;
  padding: 0.375rem 0.375rem;
  cursor: pointer;
  transition: all 0.3s ease;
  border-radius: 0.5rem;
  min-width: 1.75rem;
  font-size: 1.6em;
}

.letter-item:hover {
  background-color: rgba(37, 99, 235, 0.1);
}

/* 发音行 */
.phonemes-content {
  display: flex;
  justify-content: center;
  font-size: 1.5rem;
  font-weight: 500;
  color: blue;
  gap: 0.58rem;
}

.phoneme-item {
  display: inline-block;
  text-align: center;
  padding: 0.375rem 0.375rem;
  cursor: pointer;
  transition: all 0.3s ease;
  border-radius: 0.5rem;
  min-width: 1.75rem;
}

.phoneme-item:hover {
  background-color: rgba(37, 99, 235, 0.1);
}

/* 朗读按钮 */
.read-all-container {
  text-align: center;
  margin-top: 2rem;
}

.read-all-btn {
  background-color: #2563eb;
  color: white;
  font-weight: 500;
  padding: 0.75rem 2rem;
  border-radius: 9999px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: none;
  cursor: pointer;
  transition: all 0.3s ease;
}

.read-all-btn:hover {
  background-color: rgba(37, 99, 235, 0.9);
  transform: scale(1.05);
  box-shadow: 0 10px 15px -3px rgba(37, 99, 235, 0.2);
}

.read-all-btn i {
  margin-right: 0.5rem;
}

/* 页脚 */

/* 高亮样式 */
.highlighted {
  background-color: #2563eb;
  color: white;
  font-weight: bold;
  transform: scale(1.1);
  box-shadow:
    0 4px 6px -1px rgba(0, 0, 0, 0.1),
    0 2px 4px -1px rgba(0, 0, 0, 0.06);
  border-radius: 0.5rem;
}

/* 响应式调整 */
@media (min-width: 768px) {
  .syllable-item {
    padding: 0.25rem 1rem;
  }

  .letter-item,
  .phoneme-item {
    padding: 0.375rem 0.75rem;
    min-width: 2.5rem;
    font-size: 1.6em;
  }

  .phonetics-content,
  .syllables-content {
    font-size: 1.25rem;
    margin: 0 0 5px 0;
  }

  .letters-content,
  .phonemes-content {
    font-size: 1.2em;
    margin: 8px 0 8px 0;
  }
}
.dynamic-select-container {
  width: 99%;
  margin: 5px auto;
  padding: 25px;
  border-radius: 10px;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
  overflow-y: auto;
  min-height: 18em;
}

.title {
  margin: 0 0 20px;
  color: #333;
  font-size: 22px;
  text-align: center;
  font-weight: 600;
}

/* 选择框列表 */
.select-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-bottom: 20px;
}

.select-item {
  position: relative;
  transition: all 0.3s ease-out;
  opacity: 1;
  transform: translateY(0);
}

/* 选择框样式 */
.select-field {
  width: calc(100% - 28px);
  padding: 12px 40px 12px 15px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 15px;
  background-color: #fff;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 24 24' fill='none' stroke='%23333' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpolyline points='6 9 12 15 18 9'%3E%3C/polyline%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 12px center;
  transition:
    border-color 0.2s,
    box-shadow 0.2s;
}

.select-field:focus {
  outline: none;
  border-color: #4285f4;
  box-shadow: 0 0 0 2px rgba(66, 133, 244, 0.2);
}

/* 移除按钮 */
.remove-btn {
  position: absolute;
  right: 0px;
  top: 50%;
  transform: translateY(-50%);
  width: 28px;
  height: 28px;
  padding: 0;
  background: none;
  border: none;
  border-radius: 50%;
  color: #999;
  font-size: 20px;
  cursor: pointer;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1;
}

.remove-btn:hover {
  color: #e53935;
  background-color: rgba(229, 57, 53, 0.1);
}

/* 添加按钮 */
.add-btn {
  width: 100%;
  padding: 12px;
  background-color: #4285f4;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition:
    background-color 0.2s,
    transform 0.1s;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.add-btn:hover {
  background-color: #3367d6;
}

.add-btn:active {
  transform: scale(0.98);
}

.add-icon {
  font-weight: bold;
  font-size: 18px;
}

/* 动画效果 */
.fade-out {
  opacity: 0;
  transform: translateY(10px);
}

/* 新添加元素的入场动画 */
.select-list .select-item:last-child:not(.fade-out) {
  animation: fadeIn 0.3s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.layout2-table {
  width: 48%;
}

.layout3-container {
  display: flex;
}

.layout3-table {
  width: 48%;
}

/* 翻转卡片容器 */
.flip-container {
  position: relative;
  min-height: 300px;
  perspective: 1000px;
  cursor: pointer;
  /* 🔥 关键：隐藏容器溢出 + 防止滚动条 */
  overflow: hidden !important;
}

/* 正反面通用样式 */
.flip-front,
.flip-back {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  transition: transform 0.6s ease;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
  /* 🔥 关键：正反面自身也禁止滚动条 */
  overflow: hidden !important;
  box-sizing: border-box; /* 防止内边距撑出滚动条 */
}

/* 正面 */
.flip-front {
  transform: rotateX(0deg);
}

/* 反面 */
.flip-back {
  transform: rotateX(180deg);
}

/* 激活翻转 */
.flip .flip-front {
  transform: rotateX(-180deg);
}
.flip .flip-back {
  transform: rotateX(0deg);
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

.setting-tip {
  font-size: 12px;
  color: beige;
  margin: 4px 0 0 0;
}
.pHeight {
  min-height: 24px;
  line-height: 24px;
  margin: 0;
}
.fullscreen-video {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.fullscreen-video::-webkit-media-controls,
.fullscreen-video::-webkit-media-controls-enclosure,
.fullscreen-video::-webkit-media-controls-panel,
.fullscreen-video::-webkit-media-controls-overlay-play-button {
  display: none !important;
  opacity: 0 !important;
  visibility: hidden !important;
}
.fullscreen-video::-moz-media-controls {
  display: none !important;
}
/* 答题朗读期间的全屏点击锁定层 */
.answer-lock-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 6000;
  background: transparent;
}
</style>
