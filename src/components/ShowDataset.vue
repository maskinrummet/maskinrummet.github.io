<template>
  <div v-if="inputTexts" class="dataset-sentences">
    <h4>{{ $t("inputTexts") }} <small class="sentence-count">{{ $t("sentenceCount", { count: inputTexts.length }) }}</small></h4>
    <ul class="sentences">
      <li v-for="sentence in inputTexts" :key="sentence.text" class="sentence">
        {{ sentence.text }}
      </li>
      <p v-if="!inputTexts.length" class="empty-dataset">{{ $t("emptyDataset") }}</p>
    </ul>
  </div>
  <div v-else>{{ $t("loading") }}</div>
</template>

<style>
.dataset-sentences {
  .sentence-count {
    font-weight: normal;
    font-size: 0.8rem;
    margin-left: 0.5rem;
  }

  .sentences {
    list-style: none;
    padding: 0.5rem;
    margin: 0;
    max-height: min(600px, 60vh);
    overflow-y: auto;
    border: 1px solid var(--surface-border);
    border-radius: 0.375rem;
  
    .empty-dataset {
      font-style: italic;
      text-align: center;
      font-weight: 500;
    }
  
    .sentence {
      padding: 0.5rem;
      border-bottom: 1px solid var(--surface-border);
  
      &:last-child {
        border-bottom: none;
      }
    }
  }
}
</style>

<script>

export default {
  name: "ShowDataset",
  props: {
    dataset: {
      type: Object,
      required: true,
      default: () => ({
        id: "",
        name: "",
        json_string: "",
        is_open: false,
      }),
    },
  },
  data() {
    return {};
  },
  computed: {
    inputTexts() {
      if (!this.dataset) {
        return null;
      }
      return this.dataset.sentences.map((x) => ({
        text: x.text,
      }));
    },
    open() {
      return this.dataset.is_open;
    },
  },
};
</script>
