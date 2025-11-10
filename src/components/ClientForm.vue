<template>
  <div class="modal-overlay" @click.self="$emit('close')">
    <div class="modal-content">
      <h3>{{ isEdit ? 'Edit Client' : 'Add New Client' }}</h3>

      <div v-if="errorMessage" class="error-alert">
        {{ errorMessage }}
      </div>

      <form @submit.prevent="handleSubmit">
        <div class="form-row">
          <div class="form-group">
            <label for="first_name">First Name *</label>
            <input
              type="text"
              id="first_name"
              v-model="formData.first_name"
              :class="{ 'error': errors.first_name }"
            />
            <span v-if="errors.first_name" class="error-text">{{ errors.first_name[0] }}</span>
          </div>

          <div class="form-group">
            <label for="last_name">Last Name *</label>
            <input
              type="text"
              id="last_name"
              v-model="formData.last_name"
              :class="{ 'error': errors.last_name }"
            />
            <span v-if="errors.last_name" class="error-text">{{ errors.last_name[0] }}</span>
          </div>
        </div>

        <div class="form-group">
          <label for="email">Email *</label>
          <input
            type="email"
            id="email"
            v-model="formData.email"
            :class="{ 'error': errors.email }"
          />
          <span v-if="errors.email" class="error-text">{{ errors.email[0] }}</span>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="contact_no">Contact Number</label>
            <input
              type="text"
              id="contact_no"
              v-model="formData.contact_no"
              :class="{ 'error': errors.contact_no }"
            />
            <span v-if="errors.contact_no" class="error-text">{{ errors.contact_no[0] }}</span>
          </div>

          <div class="form-group">
            <label for="birthday">Birthday</label>
            <input
              type="date"
              id="birthday"
              v-model="formData.birthday"
              :class="{ 'error': errors.birthday }"
            />
            <span v-if="errors.birthday" class="error-text">{{ errors.birthday[0] }}</span>
          </div>
        </div>

        <div class="form-group">
          <label>Interests</label>
          <div class="interests-grid">
            <label v-for="interest in interests" :key="interest.id" class="interest-checkbox">
              <input
                type="checkbox"
                :value="interest.id"
                v-model="formData.interests"
              />
              <span>{{ interest.name }}</span>
            </label>
          </div>
        </div>

        <div class="modal-actions">
          <button type="button" @click="$emit('close')" class="btn-cancel">
            Cancel
          </button>
          <button type="submit" :disabled="loading" class="btn-submit">
            {{ loading ? 'Saving...' : 'Save Client' }}
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue';
import apiClient from '../api/axios';

const props = defineProps({
  client: Object,
  interests: Array
});

const emit = defineEmits(['close', 'saved']);

const loading = ref(false);
const errorMessage = ref('');
const errors = ref({});

const isEdit = computed(() => !!props.client);

const formData = ref({
  first_name: '',
  last_name: '',
  email: '',
  contact_no: '',
  birthday: '',
  interests: []
});

// Populate form if editing
watch(() => props.client, (client) => {
  if (client) {
    formData.value = {
      first_name: client.first_name || '',
      last_name: client.last_name || '',
      email: client.email || '',
      contact_no: client.contact_no || '',
      birthday: client.birthday || '',
      interests: client.interests?.map(i => i.id) || []
    };
  }
}, { immediate: true });

const handleSubmit = async () => {
  loading.value = true;
  errors.value = {};
  errorMessage.value = '';

  try {
    if (isEdit.value) {
      await apiClient.put(`/clients/${props.client.id}`, formData.value);
    } else {
      await apiClient.post('/clients', formData.value);
    }

    emit('saved');
  } catch (error) {
    if (error.response?.status === 422) {
      errors.value = error.response.data.errors || {};
      errorMessage.value = error.response.data.message || 'Validation error';
    } else {
      errorMessage.value = error.response?.data?.message || 'Failed to save client';
    }
  } finally {
    loading.value = false;
  }
};
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 20px;
}

.modal-content {
  background: white;
  padding: 30px;
  border-radius: 10px;
  width: 100%;
  max-width: 600px;
  max-height: 90vh;
  overflow-y: auto;
}

.modal-content h3 {
  margin: 0 0 20px 0;
  color: #333;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 15px;
}

.form-group {
  margin-bottom: 20px;
}

label {
  display: block;
  margin-bottom: 5px;
  color: #555;
  font-weight: 500;
}

input[type="text"],
input[type="email"],
input[type="date"] {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 14px;
  box-sizing: border-box;
}

input:focus {
  outline: none;
  border-color: #667eea;
}

input.error {
  border-color: #e74c3c;
}

.error-text {
  color: #e74c3c;
  font-size: 12px;
  margin-top: 5px;
  display: block;
}

.error-alert {
  background: #fee;
  color: #c33;
  padding: 12px;
  border-radius: 5px;
  margin-bottom: 20px;
  font-size: 14px;
}

.interests-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10px;
  margin-top: 10px;
}

.interest-checkbox {
  display: flex;
  align-items: center;
  cursor: pointer;
}

.interest-checkbox input {
  margin-right: 8px;
  cursor: pointer;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 30px;
}

.btn-cancel, .btn-submit {
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.btn-cancel {
  background: #e0e0e0;
  color: #333;
}

.btn-cancel:hover {
  background: #d0d0d0;
}

.btn-submit {
  background: #667eea;
  color: white;
}

.btn-submit:hover:not(:disabled) {
  background: #5568d3;
}

.btn-submit:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
</style>
