<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Toast -->
    <Toast v-if="toast" :message="toast.message" :type="toast.type" @close="toast = null" />

    <!-- Navbar -->
    <nav class="bg-white shadow-sm">
      <div class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16">
          <div class="text-2xl font-bold text-indigo-600">TicketFlow</div>
          <div class="flex gap-4">
            <button
              @click="() => onNavigate('dashboard')"
              class="px-4 py-2 text-gray-700 hover:text-gray-900"
            >
              Dashboard
            </button>

            <button
              @click="onLogout"
              class="flex items-center gap-2 px-4 py-2 text-red-600 hover:bg-red-50 rounded-lg"
            >
              <LogOutIcon class="w-5 h-5" />
              Logout
            </button>
          </div>
        </div>
      </div>
    </nav>

    <!-- Main Content -->
    <div class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8 py-12">
      <div class="flex justify-between items-center mb-8">
        <h1 class="text-4xl font-bold text-gray-800">Ticket Management</h1>

        <button
          @click="openCreateForm"
          class="flex items-center gap-2 px-6 py-3 bg-indigo-600 text-white rounded-lg hover:bg-indigo-700 font-semibold"
        >
          <PlusIcon class="w-5 h-5" />
          New Ticket
        </button>
      </div>

      <!-- Ticket Form -->
      <div v-if="showForm" class="bg-white p-6 rounded-2xl shadow-lg mb-8">
        <h2 class="text-2xl font-bold mb-6 text-gray-800">
          {{ editingTicket ? 'Edit Ticket' : 'Create New Ticket' }}
        </h2>

        <form @submit.prevent="handleSubmit" class="space-y-6">
          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">Title *</label>
            <input
              title="title"
              type="text"
              v-model="formData.title"
              @input="errors.title = ''"
              class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent"
            />
            <p v-if="errors.title" class="text-red-500 text-sm mt-1">{{ errors.title }}</p>
          </div>

          <div>
            <label class="block text-sm font-medium text-gray-700 mb-2">Description</label>
            <textarea
              title="description"
              v-model="formData.description"
              class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent"
              rows="4"
            />
          </div>

          <div class="grid md:grid-cols-2 gap-6">
            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">Status *</label>
              <select
                title="status"
                v-model="formData.status"
                @change="errors.status = ''"
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent"
              >
                <option value="open">Open</option>
                <option value="in_progress">In Progress</option>
                <option value="closed">Closed</option>
              </select>
              <p v-if="errors.status" class="text-red-500 text-sm mt-1">{{ errors.status }}</p>
            </div>

            <div>
              <label class="block text-sm font-medium text-gray-700 mb-2">Priority</label>
              <select
                title="priority"
                v-model="formData.priority"
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-500 focus:border-transparent"
              >
                <option value="low">Low</option>
                <option value="medium">Medium</option>
                <option value="high">High</option>
              </select>
            </div>
          </div>

          <div class="flex justify-end gap-4">
            <button
              type="button"
              @click="() => (showForm = false)"
              class="px-6 py-3 bg-gray-200 text-gray-700 rounded-lg hover:bg-gray-300 font-semibold"
            >
              Cancel
            </button>
            <button
              type="submit"
              class="px-6 py-3 bg-indigo-600 text-white rounded-lg hover:bg-indigo-700 font-semibold"
            >
              {{ editingTicket ? 'Update Ticket' : 'Create Ticket' }}
            </button>
          </div>
        </form>
      </div>

      <!-- Ticket List -->
      <div v-if="tickets.length > 0" class="grid gap-6">
        <div v-for="ticket in tickets" :key="ticket.id" class="bg-white p-6 rounded-2xl shadow-lg">
          <div class="flex justify-between items-start mb-4">
            <h3 class="text-xl font-bold text-gray-800">{{ ticket.title }}</h3>
            <span :class="`px-3 py-1 rounded-full text-xs font-semibold ${getStatusColor(ticket.status)}`">
              {{ ticket.status.replace('_', ' ').toUpperCase() }}
            </span>
          </div>

          <p v-if="ticket.description" class="text-gray-600 mb-4">{{ ticket.description }}</p>

          <div class="flex items-center justify-between">
            <span class="text-sm text-gray-500 capitalize">Priority: {{ ticket.priority }}</span>

            <div class="flex gap-2">
              <button
                @click="() => handleEdit(ticket)"
                class="p-2 text-blue-600 hover:bg-blue-50 rounded-lg"
                aria-label="Edit ticket"
              >
                <Edit2Icon class="w-4 h-4" />
              </button>

              <button
                @click="() => (deleteConfirm = ticket.id)"
                class="p-2 text-red-600 hover:bg-red-50 rounded-lg"
                aria-label="Delete ticket"
              >
                <Trash2Icon class="w-4 h-4" />
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Empty State -->
      <div v-if="tickets.length === 0 && !showForm" class="text-center py-20">
        <p class="text-gray-500 text-xl mb-4">No tickets yet</p>
        <p class="text-gray-400">Create your first ticket to get started</p>
      </div>
    </div>

    <!-- Delete Confirmation Modal -->
    <div v-if="deleteConfirm" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 px-4">
      <div class="bg-white p-8 rounded-2xl shadow-xl max-w-md w-full">
        <h3 class="text-2xl font-bold mb-4 text-gray-800">Confirm Delete</h3>
        <p class="text-gray-600 mb-6">
          Are you sure you want to delete this ticket? This action cannot be undone.
        </p>

        <div class="flex gap-4">
          <button
            @click="() => handleDelete(deleteConfirm)"
            class="flex-1 px-6 py-3 bg-red-600 text-white rounded-lg hover:bg-red-700 font-semibold"
          >
            Delete
          </button>

          <button
            @click="() => (deleteConfirm = null)"
            class="flex-1 px-6 py-3 bg-gray-200 text-gray-700 rounded-lg hover:bg-gray-300 font-semibold"
          >
            Cancel
          </button>
        </div>
      </div>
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
import { ref, reactive, onMounted } from "vue";
import { LogOut as LogOutIcon, Plus as PlusIcon, Edit2 as Edit2Icon, Trash2 as Trash2Icon } from "lucide-vue-next";
import Toast from "./Toast.vue";

const props = defineProps({
  onNavigate: {
    type: Function,
    required: true,
  },
  onLogout: {
    type: Function,
    required: true,
  },
});

const tickets = ref([]);
const showForm = ref(false);
const editingTicket = ref(null);
const formData = reactive({ title: "", description: "", status: "open", priority: "medium" });
const errors = reactive({});
const toast = ref(null);
const deleteConfirm = ref(null);

onMounted(() => {
  const stored = localStorage.getItem("tickets");
  if (stored) tickets.value = JSON.parse(stored);
});

const saveTickets = (newTickets) => {
  localStorage.setItem("tickets", JSON.stringify(newTickets));
  tickets.value = newTickets;
};

const validate = () => {
  const newErrors = {};
  if (!formData.title || !formData.title.trim()) newErrors.title = "Title is required";
  if (!formData.status) newErrors.status = "Status is required";
  if (!["open", "in_progress", "closed"].includes(formData.status)) {
    newErrors.status = "Invalid status value";
  }
  return newErrors;
};

const handleSubmit = () => {
  const newErrors = validate();

  if (Object.keys(newErrors).length > 0) {
    // overwrite reactive errors object
    Object.keys(errors).forEach(k => delete errors[k]);
    Object.assign(errors, newErrors);
    return;
  }

  if (editingTicket.value) {
    const updated = tickets.value.map((t) => (t.id === editingTicket.value.id ? { ...formData, id: t.id } : t));
    saveTickets(updated);
    toast.value = { message: "Ticket updated successfully!", type: "success" };
  } else {
    const newTicket = { ...formData, id: Date.now() };
    saveTickets([...tickets.value, newTicket]);
    toast.value = { message: "Ticket created successfully!", type: "success" };
  }

  // reset form
  formData.title = "";
  formData.description = "";
  formData.status = "open";
  formData.priority = "medium";
  showForm.value = false;
  editingTicket.value = null;

  // clear errors
  Object.keys(errors).forEach(k => delete errors[k]);
};

const handleEdit = (ticket) => {
  editingTicket.value = ticket;
  formData.title = ticket.title || "";
  formData.description = ticket.description || "";
  formData.status = ticket.status || "open";
  formData.priority = ticket.priority || "medium";
  showForm.value = true;
};

const handleDelete = (id) => {
  const updated = tickets.value.filter((t) => t.id !== id);
  saveTickets(updated);
  toast.value = { message: "Ticket deleted successfully!", type: "success" };
  deleteConfirm.value = null;
};

const getStatusColor = (status) => {
  switch (status) {
    case "open":
      return "bg-green-100 text-green-800";
    case "in_progress":
      return "bg-amber-100 text-amber-800";
    case "closed":
      return "bg-gray-100 text-gray-800";
    default:
      return "bg-gray-100 text-gray-800";
  }
};

const openCreateForm = () => {
  editingTicket.value = null;
  formData.title = "";
  formData.description = "";
  formData.status = "open";
  formData.priority = "medium";
  showForm.value = true;
};

const onNavigate = props.onNavigate;
const onLogout = props.onLogout;
</script>
