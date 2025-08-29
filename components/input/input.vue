<template>
  <input type="text" class="input" placeholder="Поиск..." />
</template>

<script>
export default {
  name: "ComponentName",
  data() {
    return {};
  },
};
</script>

<style scoped lang="scss">
.input {
  width: 100%;
  background: #0000002e;
  padding: 10px 8px;
  font-size: 16px;
  border-radius: 8px;
  border: none;
  border: 1.5px solid #0c5586;
  color: #fff;
  &:hover {
    border-color: var(--hover-color);
  }
}
</style>
