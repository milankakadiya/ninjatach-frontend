<template>
  <div class="client-list">
    <div class="list-header">
      <h3>Clients List</h3>
      <button @click="openCreateModal" class="btn-add">+ Add Client</button>
    </div>

    <div v-if="loading" class="loading">Loading clients...</div>

    <div v-else-if="clients.length === 0" class="empty-state">
      No clients found. Create your first client!
    </div>

    <div v-else class="table-container">
      <table class="clients-table">
        <thead>
          <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
            <th>Contact</th>
            <th>Birthday</th>
            <th>Interests</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="client in clients" :key="client.id">
            <td>{{ client.id }}</td>
            <td>{{ client.first_name }} {{ client.last_name }}</td>
            <td>{{ client.email }}</td>
            <td>{{ client.contact_no || 'N/A' }}</td>
            <td>{{ client.birthday || 'N/A' }}</td>
            <td>
              <span v-if="client.interests.length > 0" class="interests">
                {{ client.interests.map(i => i.name).join(', ') }}
              </span>
              <span v-else class="no-interests">No interests</span>
            </td>
            <td class="actions">
              <button @click="openEditModal(client)" class="btn-edit">Edit</button>
              <button @click="deleteClient(client.id)" class="btn-delete">Delete</button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- Pagination -->
    <Pagination
      v-if="pagination.total > pagination.per_page"
      :current-page="pagination.current_page"
      :total-pages="pagination.last_page"
      @page-changed="changePage"
    />

    <!-- Client Form Modal -->
    <ClientForm
      v-if="showModal"
      :client="selectedClient"
      :interests="allInterests"
      @close="closeModal"
      @saved="handleClientSaved"
    />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import apiClient from '../api/axios';
import Pagination from './Pagination.vue';
import ClientForm from './ClientForm.vue';

const loading = ref(false);
const clients = ref([]);
const allInterests = ref([]);
const showModal = ref(false);
const selectedClient = ref(null);

const pagination = ref({
  current_page: 1,
  last_page: 1,
  per_page: 10,
  total: 0
});

const fetchClients = async (page = 1) => {
  loading.value = true;
  try {
    const response = await apiClient.get(`/clients?page=${page}`);
    clients.value = response.data.data;
    pagination.value = {
      current_page: response.data.current_page,
      last_page: response.data.last_page,
      per_page: response.data.per_page,
      total: response.data.total
    };
  } catch (error) {
    console.error('Failed to fetch clients:', error);
    alert('Failed to load clients');
  } finally {
    loading.value = false;
  }
};

const fetchInterests = async () => {
  try {
    // Assuming you have an interests endpoint
    const response = await apiClient.get('/interests');
    allInterests.value = response.data;
  } catch (error) {
    console.error('Failed to fetch interests:', error);
  }
};

const openCreateModal = () => {
  selectedClient.value = null;
  showModal.value = true;
};

const openEditModal = (client) => {
  selectedClient.value = { ...client };
  showModal.value = true;
};

const closeModal = () => {
  showModal.value = false;
  selectedClient.value = null;
};

const handleClientSaved = () => {
  closeModal();
  fetchClients(pagination.value.current_page);
};

const deleteClient = async (id) => {
  if (!confirm('Are you sure you want to delete this client?')) return;

  try {
    await apiClient.delete(`/clients/${id}`);
    fetchClients(pagination.value.current_page);
    alert('Client deleted successfully');
  } catch (error) {
    console.error('Failed to delete client:', error);
    alert('Failed to delete client');
  }
};

const changePage = (page) => {
  fetchClients(page);
};

onMounted(() => {
  fetchClients();
  fetchInterests();
});
</script>

<style scoped>
.client-list {
  padding: 20px;
}

.list-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
}

.list-header h3 {
  margin: 0;
  color: #333;
  font-size: 24px;
}

.btn-add {
  padding: 10px 20px;
  background: #27ae60;
  color: white;
  border: none;
  border-radius: 5px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s;
}

.btn-add:hover {
  background: #229954;
}

.loading, .empty-state {
  text-align: center;
  padding: 40px;
  color: #666;
  font-size: 16px;
}

.table-container {
  overflow-x: auto;
  background: white;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.clients-table {
  width: 100%;
  border-collapse: collapse;
}

.clients-table thead {
  background: #f8f9fa;
}

.clients-table th {
  padding: 15px;
  text-align: left;
  font-weight: 600;
  color: #555;
  border-bottom: 2px solid #dee2e6;
}

.clients-table td {
  padding: 15px;
  border-bottom: 1px solid #dee2e6;
}

.interests {
  display: inline-block;
  padding: 4px 8px;
  background: #e3f2fd;
  color: #1976d2;
  border-radius: 4px;
  font-size: 13px;
}

.no-interests {
  color: #999;
  font-style: italic;
}

.actions {
  white-space: nowrap;
}

.btn-edit, .btn-delete {
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  margin-right: 8px;
  transition: all 0.3s;
}

.btn-edit {
  background: #3498db;
  color: white;
}

.btn-edit:hover {
  background: #2980b9;
}

.btn-delete {
  background: #e74c3c;
  color: white;
}

.btn-delete:hover {
  background: #c0392b;
}
</style>
