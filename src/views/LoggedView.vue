<template>
  <v-app id="inspire">
    <v-app-bar app color="primary" dark>
      <v-app-bar-nav-icon @click="drawer = !drawer"></v-app-bar-nav-icon>
      <v-toolbar-title>Calendário</v-toolbar-title>
      <v-spacer></v-spacer>
      <v-btn @click="logout">
        <v-icon>mdi-login</v-icon>
        <span class="ml-2">Logout</span>
      </v-btn>
    </v-app-bar>

    <v-navigation-drawer v-model="drawer" app class="bg-white">
      <v-list-item>
        <v-list-item-content class="d-flex align-center">
          <v-avatar class="me-3" size="48">
            <v-img src="@/assets/avatar.png" alt="Avatar"></v-img>
          </v-avatar>
          <div>
            <v-list-item-title class="text-h6">
              Gabriel Rodrigues
            </v-list-item-title>
            <v-list-item-subtitle>
              gabriel13@gmail.com
            </v-list-item-subtitle>
          </div>
        </v-list-item-content>
      </v-list-item>

      <v-divider></v-divider>

      <v-list dense nav>
        <v-list-item
          v-for="item in items"
          :key="item.title"
          :to="item.to"
          link
        >
          <v-list-item-icon>
            <v-icon>{{ item.icon }}</v-icon>
          </v-list-item-icon>
          <v-list-item-content>
            <v-list-item-title>{{ item.title }}</v-list-item-title>
          </v-list-item-content>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-main class="bg-white">
      <v-container class="fill-height">
        <v-row align="center" justify="center">
          <v-col cols="12" class="text-center">
            <h1 class="text-h4 font-weight-light">Você está logado!</h1>
            <p class="text-subtitle-1">Parabéns, acesso liberado.</p>
          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';

const drawer = ref(false);
const router = useRouter();

const logout = () => {
  localStorage.removeItem('user');
  router.push('/');
};

const items = ref([
  { title: 'Início', icon: 'mdi-view-dashboard-outline', to: '/dashboard' }, // Ícone para Início
  { title: 'Estados', icon: 'mdi-account-group-outline', to: '/estados' }, // Ícone para Estados
  { title: 'Cidades', icon: 'mdi-home-outline', to: '/cidades' }, // Ícone para Cidades
  { title: 'Campi', icon: 'mdi-map-marker-outline', to: '/campi' }, // Ícone para Campi
  { title: 'Cursos', icon: 'mdi-book-open-variant', to: '/cursos' }, // Ícone para Cursos
  { title: 'Formas de Ensino', icon: 'mdi-wifi', to: '/formas-ensino' }, // Ícone para Formas de Ensino
  { title: 'Calendários', icon: 'mdi-calendar-month-outline', to: '/calendarios' }, // Ícone para Calendários
  { title: 'Professor', icon: 'mdi-account-supervisor-outline', to: '/professor' }, // Ícone para Professor
  { title: 'A', icon: 'mdi-school-outline', to: '/a' }, // Ícone para A
  { title: 'Starred', icon: 'mdi-star-outline', to: '/starred' }, // Ícone para Starred
]);
</script>