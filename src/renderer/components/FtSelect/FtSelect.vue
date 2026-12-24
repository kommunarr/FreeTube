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
      v-observe-visibility="usesOptionPreviews ? observeVisibilityOptions : false"
      :aria-describedby="describeById"
      class="select-text"
      :class="{ disabled, 'with-option-preview': $slots['option-preview'] }"
      :value="value"
      :name="id"
      :disabled="disabled"
      @change="change"
      v-on="usesOptionPreviews ? { pointermove: focusHoveredOption } : {}"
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
        :dir="isLocaleSelector ? 'auto' : null"
        :value="selectValues[index]"
        :lang="isLocaleSelector && selectValues[index] !== 'system' ? selectValues[index] : null"
      >
        <slot
          name="option-preview"
          :value="selectValues[index]"
        />
        {{ name }}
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
import { ref, useId, useSlots } from 'vue'
import { ObserveVisibility as vObserveVisibility } from 'vue-observe-visibility'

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

const usesOptionPreviews = !!useSlots()['option-preview'] && CSS.supports('appearance', 'base-select') && CSS.supports('selector(::picker(select))')
const selectKey = ref(0)
const observeVisibilityOptions = {
  callback: (isVisible, entry) => {
    if (!isVisible && entry.target.matches(':open')) {
      // remount the select because the browser has no API to close its dropdown
      selectKey.value++
    }
  },
  intersection: {
    rootMargin: '-60px 0px 0px 0px'
  }
}

/**
 * @param {PointerEvent} event
 */
function focusHoveredOption(event) {
  if (event.pointerType !== 'mouse') return

  const option = event.target.closest('option')
  if (option && option !== document.activeElement) {
    option.focus({ preventScroll: true })
  }
}

/**
 * @param {Event} event
 */
function change(event) {
  emit('change', event.target.value)
}
</script>

<style scoped src="./FtSelect.css" />
