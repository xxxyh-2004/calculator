<template>
  <div class="calculator">
    <div class="display">
      <div class="display-value">0</div>
    </div>
    <div class="buttons">
      <button class="btn btn-memory">%</button>
      <button class="btn btn-memory">√</button>
      <button class="btn btn-memory">x²</button>
      <button class="btn btn-memory">¹⁄ₓ</button>

      <button class="btn btn-clear">CE</button>
      <button class="btn btn-clear">C</button>
      <button class="btn btn-clear">⌫</button>
      <button class="btn btn-operator">÷</button>

      <button class="btn btn-number">7</button>
      <button class="btn btn-number">8</button>
      <button class="btn btn-number">9</button>
      <button class="btn btn-operator">×</button>

      <button class="btn btn-number">4</button>
      <button class="btn btn-number">5</button>
      <button class="btn btn-number">6</button>
      <button class="btn btn-operator">-</button>

      <button class="btn btn-number">1</button>
      <button class="btn btn-number">2</button>
      <button class="btn btn-number">3</button>
      <button class="btn btn-operator">+</button>

      <button class="btn btn-sign">±</button>
      <button class="btn btn-number">0</button>
      <button class="btn btn-number">.</button>
      <button class="btn btn-equals">=</button>
    </div>
  </div>
</template>

<style scoped>
.calculator {
  width: 320px;
  background: #1f1f1f;
  border-radius: 8px;
  overflow: hidden;
}

.display {
  padding: 20px;
  text-align: right;
  min-height: 80px;
  display: flex;
  align-items: flex-end;
  justify-content: flex-end;
}

.display-value {
  font-size: 2.5rem;
  font-weight: 300;
  color: #fff;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1px;
  background: #333;
}

.btn {
  border: none;
  background: #3b3b3b;
  color: #fff;
  font-size: 1rem;
  padding: 16px;
  cursor: pointer;
  transition: background 0.1s;
}

.btn:hover {
  background: #525252;
}

.btn:active {
  background: #666;
}

.btn-number {
  background: #060606;
  font-size: 1.2rem;
  font-weight: 500;
}

.btn-operator {
  background: #323232;
  font-size: 1.2rem;
}

.btn-equals {
  background: #4cc2ff;
  color: #000;
  font-size: 1.2rem;
}

.btn-equals:hover {
  background: #7ad4ff;
}

.btn-clear {
  background: #323232;
}

.btn-memory {
  background: #323232;
}

.btn-sign {
  background: #323232;
}
</style>
