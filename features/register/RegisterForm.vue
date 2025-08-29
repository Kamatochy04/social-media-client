<template>
  <div class="container">
    <div class="form">
      <div class="form__info">
        <h1 class="form__info-title">Logotype</h1>
        <p class="form__info-text">
          Lorem, ipsum dolor sit amet consectetur adipisicing elit. At tempora
          alias sapiente temporibus hic. Minus cum aliquam unde eos iure ut
          totam illum adipisci, rem temporibus harum eligendi velit impedit?
        </p>
      </div>
      <form class="form__main">
        <div class="form__main-container">
          <h2 class="form__main-title">Форма авторизации</h2>
          <div class="inputs">
            <Input
              v-model="email"
              label="Email"
              type="email"
              placeholder="Enter your name"
            />
            <Input
              v-model="email"
              label="Email"
              type="email"
              placeholder="Enter your email"
            />
            <Input
              v-model="password"
              label="Password"
              type="password"
              placeholder="Enter your password"
            />
            <Input
              v-model="password"
              label="Password"
              type="password"
              placeholder="Repeat password"
            />
          </div>

          <Button type="submit" class="form__main-button"
            >Зарегестрироваться</Button
          >
          <p class="form__main-register">
            У вас уже есть аккаунта?
            <a href="/login" class="form__main-register-link"
              >Зарегистрироваться</a
            >
          </p>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

const email = ref("");
const password = ref("");
</script>

<style scoped lang="scss">
.container {
  min-height: 100vh;
}

.inputs {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-direction: column;
  margin-bottom: 30px;
}
.form {
  background: #92f6ff16;
  display: grid;
  grid-template-columns: 5fr 4fr;
  gap: 10px;
  &__info {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 10px;
    height: 100vh;
    text-align: center;
    gap: 20px;
    &-title {
      font-size: 32px;
      font-weight: 600;
    }
    &-text {
      font-size: 18px;
      max-width: 90%;
    }
  }
  &__main {
    height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 100%;
    background: #031e40;
    &-container {
      display: flex;
      justify-content: center;
      flex-direction: column;
      gap: 10px;
      width: 90%;
    }
    &-title {
      font-size: 28px;
      margin-bottom: 10px;
      text-align: left;
      color: #fff;
    }
    &-button {
      padding: 12px 20px;
      font-size: 16px;
      font-weight: 600;
      color: #fff;
      background: #3b82f6;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: background 0.3s ease;

      &:hover {
        background: #2563eb;
      }
    }
    &-register {
      font-size: 14px;
      color: #d1d5db;
      text-align: center;

      &-link {
        color: #3b82f6;
        text-decoration: none;
        font-weight: 600;

        &:hover {
          text-decoration: underline;
        }
      }
    }
  }
}
</style>
