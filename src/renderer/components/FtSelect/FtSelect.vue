<template>
  <div
    class="select"
    :data-settings-search-label="placeholder"
  >
    <div class="select-header">
      <label
        v-if="!disabled"
        class="select-label"
        :for="id"
      >
        <FontAwesomeIcon
          :icon="icon"
          class="select-icon"
          :color="iconColor"
        />
        {{ placeholder }}
      </label>
      <FtTooltip
        v-if="tooltip !== ''"
        class="selectTooltip"
        :tooltip="tooltip"
      />
    </div>
    <select
      :id="id"
      :key="selectKey"
      ref="select"
      :aria-describedby="describeById"
      class="select-text"
      :class="{ disabled, 'with-option-preview': $slots['option-preview'] }"
      :value="value"
      :name="id"
      :disabled="disabled"
      @change="change"
    >
      <button
        v-if="$slots['option-preview']"
        type="button"
        class="selected-option-text"
      >
        {{ selectNames[selectValues.indexOf(value)] }}
      </button>
      <option
        v-for="(name, index) in selectNames"
        :key="selectValues[index]"
        :aria-label="$slots['option-preview'] ? name : null"
        :dir="isLocaleSelector ? 'auto' : null"
        :value="selectValues[index]"
        :lang="isLocaleSelector && selectValues[index] !== 'system' ? selectValues[index] : null"
      >
        <slot
          name="option-preview"
          :value="selectValues[index]"
        />
        {{ name }}
        <FontAwesomeIcon
          v-if="$slots['option-preview'] && selectValues[index] === value"
          :icon="['fas', 'check']"
          class="option-check"
          aria-hidden="true"
        />
      </option>
    </select>
    <FontAwesomeIcon
      :icon="['fas', 'sort-down']"
      class="select-down-icon"
    />
    <span class="select-highlight" />
    <span class="select-bar" />
  </div>
</template>

<script setup>
import { FontAwesomeIcon } from '@fortawesome/vue-fontawesome'
import { nextTick, onBeforeUnmount, onMounted, ref, useId, useSlots, useTemplateRef } from 'vue'

import FtTooltip from '../FtTooltip/FtTooltip.vue'

defineProps({
  placeholder: {
    type: String,
    required: true
  },
  value: {
    type: String,
    required: true
  },
  selectNames: {
    type: Array,
    required: true
  },
  selectValues: {
    type: Array,
    required: true
  },
  tooltip: {
    type: String,
    default: ''
  },
  disabled: {
    type: Boolean,
    default: false
  },
  describeById: {
    type: String,
    default: null
  },
  icon: {
    type: Array,
    required: true
  },
  iconColor: {
    type: String,
    default: null
  },
  isLocaleSelector: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['change'])

const id = useId()
const selectKey = ref(0)

if (useSlots()['option-preview'] && CSS.supports('appearance', 'base-select')) {
  const select = useTemplateRef('select')

  async function closePicker() {
    if (!select.value.matches(':open')) return

    // Remount to dismiss the picker before it scrolls over the toolbar
    selectKey.value++
    await nextTick()
    select.value.focus({ preventScroll: true })
  }

  onMounted(() => window.addEventListener('scroll', closePicker))
  onBeforeUnmount(() => window.removeEventListener('scroll', closePicker))
}

/**
 * @param {Event} event
 */
function change(event) {
  emit('change', event.target.value)
}
</script>

<style scoped src="./FtSelect.css" />
