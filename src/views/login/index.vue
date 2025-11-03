<script setup>
import { ref } from 'vue'
import loginLeftImg from '@/assets/images/login-left.png'
import { loginApi } from '@/api/login/index.js'
import router from '@/router'

const loginFormRef = ref(null)

const loginFormData = ref({
  account: '',
  password: '',
})

const loginFormRules = ref({
  account: [
    { required: true, message: '请输入账户', trigger: ['blur', 'change'] },
  ],
  password: [
    { required: true, message: '请输入密码', trigger: ['blur', 'change'] },
  ],
})

const handleLogin = () => {
  loginFormRef.value?.validate((valid, fields) => {
    if (valid) {
      loading.value = true;
      loginApi(loginFormData).then((res) => {
        // 跳转至 Home 画面
        router.push({ name: 'Home' });
      }).catch(() => {
        loginFormData.password = '';
      }).finally(() => {
        loading.value = false;
      })
    } else {
      console.error('表单校验不通过', fields);
    }
  });
}

const forgetPasswordClick = () => {

}
</script>

<template>
  <div class="login-container">
    <div class="login-form">
      <el-image class="left-img" :src="loginLeftImg" fit="contain" />

      <div class="form-content">
        <el-form ref="loginFormRef" :model="loginFormData" :rules="loginFormRules"
          @keyup.enter="handleLogin(loginFormRef)">
          <div class="title">Hello!</div>
          <div class="title-tips">欢迎来到!</div>

          <el-form-item prop="account">
            <el-input type="text" v-model.trim="loginFormData.account" placeholder="请输入账户"></el-input>
          </el-form-item>

          <el-form-item prop="password">
            <el-input type="password" v-model.trim="loginFormData.password" placeholder="请输入密码"></el-input>
          </el-form-item>

          <el-form-item>
            <el-button class="submit" type="primary" @click="handleLogin(loginFormRef)">登 录</el-button>
          </el-form-item>
          <el-form-item>
            <el-link class="forgetPassword link" type="info" @click="forgetPasswordClick">忘记密码</el-link>
          </el-form-item>
        </el-form>
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.login-container {
  background-color: var(--v3-login-bg);
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;

  .login-form {
    box-sizing: border-box;
    max-width: 1000px;
    max-height: 550px;
    width: 60vw;
    height: 60vh;
    background: var(--v3-login-form-bg);
    border-radius: 10px;
    display: flex;
    padding: 40px;

    .left-img,
    .form-content {
      flex: 1;
    }

    .form-content {

      .title,
      .title-tips {
        color: var(--v3-login-text-color);
        margin: 10px 0;
      }

      .title {
        font-size: 48px;
      }

      .title-tips {
        font-size: 20px;
      }

      .el-input {
        height: 48px;
        font-size: 16px;

        :deep(.el-input__inner) {
          &:-webkit-autofill {
            -webkit-box-shadow: 0 0 0 1000px white inset !important;
            /* 强制覆盖背景 */
            -webkit-text-fill-color: #000 !important;
            /* 保证文字颜色正常 */
            transition: background-color 5000s ease-in-out 0s;
            /* 防止闪烁 */
          }
        }
      }

      .submit {
        width: 100%;
        height: 50px;
      }

      .link {
        color: var(--v3-login-link-color);
      }

      :deep(.el-input-group__append) {
        padding: 0;

        .el-image {
          height: 40px;
          width: 120px;
        }
      }
    }
  }
}
</style>
