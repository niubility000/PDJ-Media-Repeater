<template>
  <div id="editor-container">
    <header-bar>
      <action icon="close" :label="$t('buttons.close')" @action="close()" />
      <title>{{ req.name }}</title>

      <action
        :icon="showPreview ? 'visibility_off' : 'visibility'"
        :label="showPreview ? $t('files.closePreview') : $t('buttons.preview')"
        @action="showPreview = !showPreview"
      />

      <action
        v-if="user.perm.modify"
        id="save-button"
        icon="save"
        :label="$t('buttons.save')"
        @action="save()"
      />
    </header-bar>
    <textarea
      v-show="!showPreview"
      ref="textarea"
      v-model="content"
      class="editor-textarea"
      :readonly="req.type === 'textImmutable'"
      spellcheck="false"
      @keydown.tab.prevent="insertTab"
    ></textarea>
    <div
      v-show="showPreview"
      class="editor-preview"
      v-html="renderedContent"
    ></div>
  </div>
</template>

<script>
import { mapState } from "vuex";
import MarkdownIt from "markdown-it";
import { files as api } from "@/api";
import buttons from "@/utils/buttons";

import HeaderBar from "@/components/header/HeaderBar.vue";
import Action from "@/components/header/Action.vue";

const md = new MarkdownIt({ html: false, linkify: true, breaks: true });
const renderLinkOpen =
  md.renderer.rules.link_open ||
  ((tokens, idx, options, env, self) => self.renderToken(tokens, idx, options));

md.renderer.rules.link_open = (tokens, idx, options, env, self) => {
  tokens[idx].attrSet("target", "_blank");
  tokens[idx].attrSet("rel", "noopener noreferrer");
  return renderLinkOpen(tokens, idx, options, env, self);
};

export default {
  name: "editor",
  components: {
    HeaderBar,
    Action,
  },
  data: function () {
    return {
      content: "",
      originalContent: "",
      showPreview: false,
    };
  },
  computed: {
    ...mapState(["req", "user"]),
    renderedContent() {
      return md.render(this.content);
    },
  },
  created() {
    this.content = this.req.content || "";
    this.originalContent = this.req.content || "";
    window.addEventListener("keydown", this.keyEvent);
  },
  beforeDestroy() {
    window.removeEventListener("keydown", this.keyEvent);
  },
  methods: {
    keyEvent(event) {
      if (event.code === "Escape") {
        this.close();
      }

      if (!event.ctrlKey && !event.metaKey) {
        return;
      }

      if (String.fromCharCode(event.which).toLowerCase() !== "s") {
        return;
      }

      event.preventDefault();
      this.save();
    },
    insertTab() {
      if (this.req.type === "textImmutable") {
        return;
      }

      const textarea = this.$refs.textarea;
      const start = textarea.selectionStart;
      const end = textarea.selectionEnd;
      const tab = "    ";

      this.content =
        this.content.substring(0, start) + tab + this.content.substring(end);

      this.$nextTick(() => {
        textarea.selectionStart = textarea.selectionEnd = start + tab.length;
      });
    },
    async save() {
      const button = "save";
      buttons.loading("save");

      try {
        await api.put(this.$route.path, this.content);
        this.originalContent = this.content;
        buttons.success(button);
      } catch (e) {
        buttons.done(button);
        console.log(e);
      }
    },
    close() {
      if (this.content !== this.originalContent) {
        if (!confirm("有未保存的修改，是否放弃？")) {
          return;
        }
      }

      this.$store.commit("updateRequest", {});
      history.back();
    },
  },
};
</script>

<style>
#editor-container {
  height: 100%;
  display: flex;
  flex-direction: column;
}

.editor-textarea {
  flex: 1;
  width: 100%;
  margin: 0;
  padding: 1em;
  border: 0;
  resize: none;
  font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
  font-size: 14px;
  line-height: 1.6;
  color: #333;
  background: #fff;
  tab-size: 4;
  -moz-tab-size: 4;
  white-space: pre-wrap;
  overflow: auto;
}

.editor-textarea:focus {
  outline: none;
}

.editor-textarea[readonly] {
  background: #fafafa;
}

.editor-preview {
  flex: 1;
  overflow: auto;
  padding: 1.5em 2em;
  background: #fff;
  color: #333;
  font-size: 15px;
  line-height: 1.7;
  word-wrap: break-word;
}

.editor-preview > :first-child {
  margin-top: 0;
}

.editor-preview h1,
.editor-preview h2,
.editor-preview h3,
.editor-preview h4,
.editor-preview h5,
.editor-preview h6 {
  margin: 1.2em 0 0.6em;
  line-height: 1.3;
  font-weight: 600;
}

.editor-preview h1,
.editor-preview h2 {
  padding-bottom: 0.3em;
  border-bottom: 1px solid #eee;
}

.editor-preview h1 {
  font-size: 1.8em;
}

.editor-preview h2 {
  font-size: 1.5em;
}

.editor-preview h3 {
  font-size: 1.25em;
}

.editor-preview p {
  margin: 0.8em 0;
}

.editor-preview a {
  color: var(--blue);
}

.editor-preview code {
  font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
  font-size: 0.9em;
  padding: 0.15em 0.35em;
  border-radius: 0.2em;
  background: rgba(0, 0, 0, 0.06);
}

.editor-preview pre {
  margin: 1em 0;
  padding: 1em;
  border-radius: 0.3em;
  background: #f6f8fa;
  overflow: auto;
}

.editor-preview pre code {
  padding: 0;
  background: none;
}

.editor-preview blockquote {
  margin: 0.8em 0;
  padding: 0 1em;
  color: #6f6f6f;
  border-left: 0.25em solid #ddd;
}

.editor-preview ul,
.editor-preview ol {
  margin: 0.8em 0;
  padding-left: 1.6em;
}

.editor-preview table {
  border-collapse: collapse;
  margin: 1em 0;
}

.editor-preview th,
.editor-preview td {
  padding: 0.4em 0.8em;
  border: 1px solid #ddd;
}

.editor-preview img {
  max-width: 100%;
}

.editor-preview hr {
  margin: 1.5em 0;
  border: 0;
  border-top: 1px solid #eee;
}
</style>
