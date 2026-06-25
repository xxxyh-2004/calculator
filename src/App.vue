<script setup>
import { ref } from 'vue'

const displayValue = ref('0')
const previousValue = ref(null)
const operator = ref(null)
const shouldResetDisplay = ref(false)

const buttons = [
  // Row 1: memory/advanced
  { label: '%', action: 'percent', class: 'btn-memory' },
  { label: '√', action: 'sqrt', class: 'btn-memory' },
  { label: 'x²', action: 'square', class: 'btn-memory' },
  { label: '¹⁄ₓ', action: 'reciprocal', class: 'btn-memory' },
  // Row 2: clear/backspace/divide
  { label: 'CE', action: 'clearEntry', class: 'btn-clear' },
  { label: 'C', action: 'clear', class: 'btn-clear' },
  { label: '⌫', action: 'backspace', class: 'btn-clear' },
  { label: '÷', action: 'operator', class: 'btn-operator', value: '/' },
  // Row 3: 7-9, multiply
  { label: '7', action: 'number', class: 'btn-number', value: '7' },
  { label: '8', action: 'number', class: 'btn-number', value: '8' },
  { label: '9', action: 'number', class: 'btn-number', value: '9' },
  { label: '×', action: 'operator', class: 'btn-operator', value: '*' },
  // Row 4: 4-6, subtract
  { label: '4', action: 'number', class: 'btn-number', value: '4' },
  { label: '5', action: 'number', class: 'btn-number', value: '5' },
  { label: '6', action: 'number', class: 'btn-number', value: '6' },
  { label: '-', action: 'operator', class: 'btn-operator', value: '-' },
  // Row 5: 1-3, add
  { label: '1', action: 'number', class: 'btn-number', value: '1' },
  { label: '2', action: 'number', class: 'btn-number', value: '2' },
  { label: '3', action: 'number', class: 'btn-number', value: '3' },
  { label: '+', action: 'operator', class: 'btn-operator', value: '+' },
  // Row 6: sign, 0, decimal, equals
  { label: '±', action: 'sign', class: 'btn-sign' },
  { label: '0', action: 'number', class: 'btn-number', value: '0' },
  { label: '.', action: 'decimal', class: 'btn-number' },
  { label: '=', action: 'equals', class: 'btn-equals' },
]

const handleNumber = (value) => {
  if (shouldResetDisplay.value) {
    displayValue.value = value
    shouldResetDisplay.value = false
  } else {
    displayValue.value = displayValue.value === '0' ? value : displayValue.value + value
  }
}

const calculate = () => {
  const prev = parseFloat(previousValue.value)
  const curr = parseFloat(displayValue.value)
  switch (operator.value) {
    case '+': return prev + curr
    case '-': return prev - curr
    case '*': return prev * curr
    case '/': return curr !== 0 ? prev / curr : '错误'
  }
}

const handleOperator = (value) => {
  if (operator.value && !shouldResetDisplay.value) {
    const result = calculate()
    displayValue.value = typeof result === 'number' ? String(Number(result.toFixed(10))) : String(result)
    previousValue.value = result
  } else {
    previousValue.value = displayValue.value
  }
  operator.value = value
  shouldResetDisplay.value = true
}

const handleEquals = () => {
  if (operator.value) {
    const result = calculate()
    displayValue.value = typeof result === 'number' ? String(Number(result.toFixed(10))) : String(result)
    previousValue.value = null
    operator.value = null
    shouldResetDisplay.value = true
  }
}

const handleClick = (btn) => {
  if (btn.action === 'number') {
    handleNumber(btn.value)
  } else if (btn.action === 'operator') {
    handleOperator(btn.value)
  } else if (btn.action === 'equals') {
    handleEquals()
  } else if (btn.action === 'clear') {
    displayValue.value = '0'
    previousValue.value = null
    operator.value = null
    shouldResetDisplay.value = false
  } else if (btn.action === 'clearEntry') {
    displayValue.value = '0'
  } else if (btn.action === 'backspace') {
    displayValue.value = displayValue.value.length > 1
      ? displayValue.value.slice(0, -1)
      : '0'
  } else if (btn.action === 'percent') {
    displayValue.value = String(parseFloat(displayValue.value) / 100)
  } else if (btn.action === 'sqrt') {
    const val = parseFloat(displayValue.value)
    displayValue.value = val >= 0 ? String(Math.sqrt(val)) : '错误'
  } else if (btn.action === 'square') {
    displayValue.value = String(Math.pow(parseFloat(displayValue.value), 2))
  } else if (btn.action === 'reciprocal') {
    const val = parseFloat(displayValue.value)
    displayValue.value = val !== 0 ? String(1 / val) : '错误'
  } else if (btn.action === 'sign') {
    displayValue.value = displayValue.value !== '0'
      ? String(-parseFloat(displayValue.value))
      : '0'
  } else if (btn.action === 'decimal') {
    if (shouldResetDisplay.value) {
      displayValue.value = '0.'
      shouldResetDisplay.value = false
    } else if (!displayValue.value.includes('.')) {
      displayValue.value += '.'
    }
  }
}
</script>

<template>
  <div class="calculator">
    <div class="display">
      <div class="display-value" :class="{ 'display-value--small': displayValue.length > 10 }">{{ displayValue }}</div>
    </div>
    <div class="buttons">
      <button
        v-for="(btn, index) in buttons"
        :key="index"
        :class="['btn', btn.class]"
        @click="handleClick(btn)"
      >
        {{ btn.label }}
      </button>
    </div>
  </div>
</template>

<style scoped>
.calculator {
  width: 340px;
  background: #202020;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.5);
}

.display {
  padding: 24px 20px 16px;
  text-align: right;
  min-height: 112px;
  display: flex;
  align-items: flex-end;
  justify-content: flex-end;
}

.display-value {
  font-size: 2.75rem;
  font-weight: 300;
  color: #fff;
  word-break: break-all;
  line-height: 1.2;
}

.display-value--small {
  font-size: 1.75rem;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1px;
  background: #202020;
  padding: 1px;
}

.btn {
  border: none;
  color: #fff;
  font-size: 0.875rem;
  padding: 18px 12px;
  cursor: pointer;
  transition: background 0.08s;
  border-radius: 4px;
  margin: 0.5px;
}

.btn-number {
  background: #060606;
  font-size: 1.25rem;
  font-weight: 400;
}

.btn-number:hover {
  background: #2d2d2d;
}

.btn-number:active {
  background: #4a4a4a;
}

.btn-operator {
  background: #323232;
  font-size: 1.25rem;
}

.btn-operator:hover {
  background: #4a4a4a;
}

.btn-operator:active {
  background: #6a6a6a;
}

.btn-equals {
  background: #4cc2ff;
  color: #000;
  font-size: 1.25rem;
}

.btn-equals:hover {
  background: #7ad4ff;
}

.btn-equals:active {
  background: #a3dfff;
}

.btn-clear {
  background: #323232;
  font-size: 0.875rem;
}

.btn-clear:hover {
  background: #4a4a4a;
}

.btn-clear:active {
  background: #6a6a6a;
}

.btn-memory {
  background: #323232;
  font-size: 0.8rem;
}

.btn-memory:hover {
  background: #4a4a4a;
}

.btn-memory:active {
  background: #6a6a6a;
}

.btn-sign {
  background: #060606;
  font-size: 1rem;
}

.btn-sign:hover {
  background: #2d2d2d;
}

.btn-sign:active {
  background: #4a4a4a;
}
</style>
