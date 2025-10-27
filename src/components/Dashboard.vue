<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Navbar -->
    <nav class="bg-white shadow-sm">
      <div class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16">
          <div class="text-2xl font-bold text-indigo-600">TicketFlow</div>
          <button
            @click="onLogout"
            class="flex items-center gap-2 px-4 py-2 text-red-600 hover:bg-red-50 rounded-lg"
          >
            <LogOutIcon class="w-5 h-5" />
            Logout
          </button>
        </div>
      </div>
    </nav>

    <!-- Dashboard Stats -->
    <div class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <h1 class="text-4xl font-bold mb-8 text-gray-800">Dashboard</h1>

      <div class="grid md:grid-cols-3 gap-6 mb-12">
        <!-- Total Tickets -->
        <div class="bg-white p-6 rounded-2xl shadow-lg">
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-lg font-semibold text-gray-700">Total Tickets</h3>
            <div class="w-12 h-12 bg-indigo-100 rounded-full flex items-center justify-center">
              <span class="text-2xl font-bold text-indigo-600">{{ tickets.length }}</span>
            </div>
          </div>
          <p class="text-3xl font-bold text-gray-800">{{ tickets.length }}</p>
        </div>

        <!-- Open Tickets -->
        <div class="bg-white p-6 rounded-2xl shadow-lg">
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-lg font-semibold text-gray-700">Open Tickets</h3>
            <div class="w-12 h-12 bg-green-100 rounded-full flex items-center justify-center">
              <span class="text-2xl font-bold text-green-600">{{ openTickets }}</span>
            </div>
          </div>
          <p class="text-3xl font-bold text-gray-800">{{ openTickets }}</p>
        </div>

        <!-- Resolved Tickets -->
        <div class="bg-white p-6 rounded-2xl shadow-lg">
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-lg font-semibold text-gray-700">Resolved Tickets</h3>
            <div class="w-12 h-12 bg-gray-100 rounded-full flex items-center justify-center">
              <span class="text-2xl font-bold text-gray-600">{{ closedTickets }}</span>
            </div>
          </div>
          <p class="text-3xl font-bold text-gray-800">{{ closedTickets }}</p>
        </div>
      </div>

      <button
        @click="() => onNavigate('tickets')"
        class="w-full md:w-auto px-8 py-4 bg-indigo-600 text-white rounded-lg hover:bg-indigo-700 font-semibold text-lg"
      >
        Manage Tickets →
      </button>
    </div>

    <!-- Footer -->
    <footer class="bg-gray-800 text-white py-8 mt-20">
      <div class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8 text-center">
        <p class="text-gray-400">© 2025 TicketFlow. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { computed, ref, onMounted } from "vue";
import { LogOut as LogOutIcon } from "lucide-vue-next";

const props = defineProps({
  onNavigate: Function,
  onLogout: Function,
});

// Reactive tickets list
const tickets = ref([]);

onMounted(() => {
  const storedTickets = localStorage.getItem("tickets");
  tickets.value = storedTickets ? JSON.parse(storedTickets) : [];
});

// Derived stats
const openTickets = computed(() =>
  tickets.value.filter((t) => t.status === "open").length
);
const inProgressTickets = computed(() =>
  tickets.value.filter((t) => t.status === "in_progress").length
);
const closedTickets = computed(() =>
  tickets.value.filter((t) => t.status === "closed").length
);
</script>
