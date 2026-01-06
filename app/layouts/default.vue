<template>
    <div>
        <v-app>

            <!-- NAVIGATION DRAWER -->
             <v-navigation-drawer
      >
        <v-list>
          <v-list-item
            prepend-avatar="https://randomuser.me/api/portraits/men/22.jpg"
            subtitle="anthongarong9@gmail.com"
            title="Anthon Garong"
          ></v-list-item>
        </v-list>

        <v-divider></v-divider>

        <v-list density="compact" nav>
          <v-list-item to="/" prepend-icon="mdi-folder" title="Dashboard" value="dashboard"></v-list-item>
          <v-list-item to="/inventory" prepend-icon="mdi-view-list" title="Inventory" value="inventory"></v-list-item>
          <v-list-item to="/category" prepend-icon="mdi-list-box" title="Category" value="category"></v-list-item>
          <v-list-item to="/users" prepend-icon="mdi-account-multiple" title="Users" value="users"></v-list-item>
        </v-list>


      </v-navigation-drawer>


            <!-- APP BAR -->
             <v-app-bar :elevation="2">
  <template v-slot:prepend>
    <v-app-bar-nav-icon @click.stop="drawer =! drawer"></v-app-bar-nav-icon>
  </template>

  <v-app-bar-title>Inventory Management System</v-app-bar-title>
</v-app-bar>
            <v-main>
                <slot />
            </v-main>
        </v-app>
    </div>
</template>


<style>
</style>

<script setup>
const drawer = ref(false)
</script>