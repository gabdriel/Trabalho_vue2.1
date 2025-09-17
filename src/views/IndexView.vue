<template>
  <v-app class="bg-white">
    <v-app-bar app color="primary" dark>
      <v-toolbar-title>Calendário</v-toolbar-title>
      <v-spacer></v-spacer>
      <v-btn @click="goToLogin">
        <v-icon>mdi-login</v-icon>
        <span class="ml-2">Login</span>
      </v-btn>
    </v-app-bar>
    <v-main>
      <v-container class="fill-height" fluid>
        <v-row align="center" justify="center">
          <v-col class="text-center">
            <h1>Bem-vindo ao meu aplicativo!</h1>
            <p>Este é o conteúdo principal da página.</p>
          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { useRouter } from 'vue-router';

const router = useRouter();

const goToLogin = () => {
  router.push('/login');
};
</script>