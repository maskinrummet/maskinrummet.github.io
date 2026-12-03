<template>
  <form @submit="checkDataset" class="edit-dataset-modal">
    <h3 class="mb-3">{{ $t("settings") }}</h3>
    <div class="flex gap-6 mb-5 w-full align-items-end">
      <div class="flex flex-column gap-2 flex-1">
        <label> {{ $t("datasetName") }} </label>
        <InputText v-model="datasetCopy.name" class="w-full" />
      </div>
      <div class="flex align-items-center mb-2 gap-2 flex-1">
        <label for="openToggle">{{ $t("createDataset.form.open.label") }}</label>
        <InputSwitch v-model="datasetCopy.is_open" pt:input:id="openToggle" />
      </div>
    </div>

    <h3>{{ $t("inputTexts") }} <small class="sentence-count">{{ $t("sentenceCount", { count: sentencesList.length }) }}</small></h3>

    <ul class="sentences">
      <li
        v-for="sentence in sentencesList.map((x, i) => {
          return { ...x, pos: i };
        })"
        :key="sentence.text" class="sentence"
      >
        <span
          v-if="!isEditingRow(sentence.pos)"
          class="text"
        >
          {{ sentence.text }}
        </span>

        <Textarea
          v-else
          v-model="sentence.text"
          :class="sentence.text && sentence.text.length < 250 ? '' : 'p-invalid'"
          class="w-full sentence-edit"
          @keydown.enter.prevent
          @keyup.enter="e => onRowEditSave({ newData: sentence, originalEvent: e })"
          :rows="1"
          autoResize
          autofocus
        />

        <div class="row-actions">
          <template v-if="!isEditingRow(sentence.pos)">
            <Button
              @click="() => editingRows.push(sentence)"
              icon="pi pi-pencil"
              severity="secondary"
              text
              rounded
            />
            <Button
              severity="danger"
              icon="pi pi-trash"
              text
              rounded
              @click="() => deleteRow(sentence)"
            />
          </template>
          <template v-else>
            <Button 
              @click="e => onRowEditSave({ newData: sentence, originalEvent: e })"
              icon="pi pi-check"
              severity="success"
              text
              rounded
            />
            <Button
              @click="() => this.stopEditingRow(sentence.pos)"
              icon="pi pi-times"
              severity="danger"
              text
              rounded
            />
          </template>
        </div>
      </li>
      <p v-if="!sentencesList.length" class="empty-dataset">{{ $t("emptyDataset") }}</p>
    </ul>

    <DatasetBulkInsert
      @update:sentences="onSentenceInserted"
      @update:error="error = $event"
    ></DatasetBulkInsert>

    <transition-group name="p-message" tag="div">
      <Message severity="error" v-if="error" :closable="false">
        <template #container
          ><div class="p-2">{{ error }}</div></template
        >
      </Message>
    </transition-group>
    <div class="flex justify-content-between mt-3">
      <Button
        :label="$t('deleteDataset')"
        severity="danger"
        @click="confirmDelete"
        v-if="showDelete"
      ></Button>
      <Button
        :label="$t('saveChanges')"
        severity="success"
        type="submit"
      ></Button>
    </div>
  </form>
</template>

<style>
.CodeMirror {
  font-family: var(--font-family) !important;
  font-size: 1rem !important;
  font-weight: normal !important;
}

.edit-dataset-modal {
  label {
    font-size: 0.95em;
    font-weight: 600;
  }

  .sentence-count {
    font-weight: normal;
    font-size: 0.8rem;
    margin-left: 0.5rem;
  }

  .sentences {
    list-style: none;
    padding: 0.5rem;
    margin: 0;
    max-height: min(600px, 40vh);
    overflow-y: auto;
    border: 1px solid var(--surface-border);
    border-radius: 0.375rem;

    @media (max-height: 1400px) {
      max-height: min(600px, 35vh);
    }

    @media (max-height: 1000px) {
      max-height: min(600px, 25vh);
    }
    
    .empty-dataset {
      font-style: italic;
      text-align: center;
      font-weight: 500;
    }
    
    .sentence {
      display: flex;
      justify-content: space-between;
      gap: 1rem;
      padding: 0 0.5rem;
      border-bottom: 1px solid var(--surface-border);
      min-height: 40px;
      align-items: center;
      
      &:last-child {
        border-bottom: none;
      }

      &:has(.sentence-edit) {
        padding: 0.2rem 0.5rem 0.2rem 0;
      }

      .text {
        padding: 0.5rem 0;
      }

      .sentence-edit {
        padding: 0.3rem 0.5rem;
      }
      
      &:hover .row-actions,
      &:has(.sentence-edit) .row-actions,
      &:focus-within .row-actions {
        opacity: 1;
      }
  
      .row-actions {
        display: flex;
        gap: 0.5rem;
        opacity: 0;
  
        button {
          width: 1.75rem;
          height: 1.75rem;
        }
      }
    }

  }
}
</style>

<script>
import DatasetBulkInsert from "@/components/DatasetBulkInsert.vue";

export default {
  name: "EditDataset",
  components: {
    DatasetBulkInsert,
  },
  props: {
    dataset: {
      type: Object,
      required: true,
    },
    password: {
      type: String,
      required: true,
    },
    showDelete: {
      type: Boolean,
      default: false,
    },
  },
  data() {
    return {
      datasetCopy: { ...this.dataset },
      error: "",
      sentencesList: this.dataset.sentences.map((x) => {
        return { text: x.text, id: x.id, value: x.value || 0 };
      }),
      numRows: 10,
      editingRows: [],
      deletedIds: [],
    };
  },
  methods: {
    onSentenceInserted(newSentence) {
      this.sentencesList.push(...newSentence.map((x) => ({ text: x, value: 0 })));
    },
    checkDataset(e) {
      e.preventDefault();
      if (this.datasetCopy.name === "") {
        this.error = this.$t("emptyDatasetName");
        return;
      }
      if (this.datasetCopy.name.length > 150) {
        this.error = this.$t("longDatasetName");
        return;
      }
      for (let x of this.sentencesList) {
        if (x.text.length == 0) {
          this.error = this.$t("emptySentences");
          return;
        }
        if (x.text.length > 250) {
          this.error = this.$t("longSentences");
          return;
        }
      }
      let sentencesToAdd = [];
      let sentencesToEdit = [];
      for (let x of this.sentencesList) {
        if (!x.id) {
          sentencesToAdd.push(x);
        } else {
          for (let s of this.dataset.sentences) {
            if (s.id == x.id && s.text != x.text) {
              sentencesToEdit.push(x);
              break;
            }
          }
        }
      }
      this.$emit("update", {
        ...this.datasetCopy,
        sentencesToEdit,
        sentencesToAdd,
        deletedIds: this.deletedIds,
      });
    },
    onRowEditSave({ newData, originalEvent }) {
      const normalizedText = newData.text.replaceAll('\n', ' ').trim();
      newData.text = normalizedText;
      if (!normalizedText || normalizedText.length >= 250) {
        originalEvent.preventDefault();
        this.error = this.$i18n.t(
          !normalizedText ? "emptySentences" : "longSentences"
        );
        return;
      }
      this.stopEditingRow(newData.pos);
      this.sentencesList[newData.pos] = newData;
    },
    stopEditingRow(pos) {
      this.editingRows = this.editingRows.filter((x) => x.pos != pos);
    },
    isEditingRow(pos) {
      return this.editingRows.map((x) => x.pos).includes(pos);
    },
    deleteRow(data) {
      if (data.id) this.deletedIds.push(data.id);
      this.sentencesList.splice(data.pos, 1);
    },
    confirmDelete() {
      if (window.confirm(this.$i18n.t("areYouSureDelete")))
        this.$emit("delete");
    },
  }
};
</script>
