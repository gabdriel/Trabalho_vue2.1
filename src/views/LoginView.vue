<template>
  <v-app>
    <v-main class="bg-white">
      <v-container class="fill-height" fluid>
        <v-row align="center" justify="center">
          <v-col cols="12" sm="10" md="8" lg="7">
            <v-card class="d-flex bg-white" elevation="10" rounded="0">
              <v-col class="pa-8">
                <div class="text-center mb-8">
                  <v-img src="@/assets/vuee.webp" alt="Logo" max-height="110" contain class="mx-auto mb-4"></v-img>
                  <h2 class="text-h5 font-weight-bold">Login</h2>
                </div>
                <v-text-field
                  v-model="email"
                  label="E-mail"
                  outlined
                  dense
                  class="mb-4"
                ></v-text-field>
                <v-text-field
                  v-model="password"
                  label="Senha"
                  outlined
                  dense
                  type="password"
                  class="mb-4"
                ></v-text-field>
                <v-btn
                  color="#1E88E5"
                  class="font-weight-bold"
                  style="color: white !important;"
                  block
                  x-large
                  @click="fazerLogin"
                >
                  LOGIN
                </v-btn>
                <div class="mt-4 text-center">
                  <v-btn
                    text
                    small
                    class="no-border bg-white"
                    style="color: black;"
                    depressed
                  >
                    ESQUECEU A SENHA?
                  </v-btn>
                </div>
              </v-col>
              <v-col class="d-none d-md-flex align-center justify-center pa-8 bg-blue">
                <div class="text-center white--text">
                  <h3 class="text-h5 font-weight-bold mb-2">Bem vindo!</h3>
                  <p>Ainda não possui conta?<br>Faça seu cadastro aqui</p>
                  <v-btn outlined color="white" class="mt-4 rounded-pill">
                    SIGN UP
                  </v-btn>
                </div>
              </v-col>
            </v-card>
          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';

const email = ref('');
const password = ref('');
const router = useRouter();

const fazerLogin = () => {
  localStorage.setItem('user', 'loggedIn');
  router.push('/dashboard');
};
</script>

<style scoped>
.v-card {
  overflow: hidden;
}
.bg-blue {
  background-color: #1E88E5 !important;
}
.v-divider {
  box-shadow: 0px 2px 4px -1px rgba(0, 0, 0, 0.2), 0px 4px 5px 0px rgba(0, 0, 0, 0.14), 0px 1px 10px 0px rgba(0, 0, 0, 0.12);
}
</style>