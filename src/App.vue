<template>
  <v-app>
    <!-- Optional: Add a navigation bar -->
    <v-app-bar app color="primary" dark>
      <v-toolbar-title>Lost Pet Notices</v-toolbar-title>
    </v-app-bar>

    <!-- Main content -->
    <v-main>
      <LostPetNotices />
    </v-main>
  </v-app>
</template>

<script setup>
import LostPetNotices from '@/components/LostPetNotices.vue'
</script>
