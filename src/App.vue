<template>
  <div class="p-4">
    <h2 class="text-xl font-bold mb-4">តារាង Interface</h2>

    <!-- Toolbar -->
    <div class="flex items-center justify-between mb-3">
      <div class="flex items-center space-x-2">
        <label class="text-sm">បង្ហាញចំនួន</label>
        <select v-model="pageSize" class="border rounded px-2 py-1 text-sm">
          <option :value="25">25</option>
          <option :value="50">50</option>
          <option :value="100">100</option>
        </select>
      </div>

      <div class="flex items-center space-x-2 w-1/2">
        <input v-model="keyword" placeholder="ស្វែងរក..." class="border rounded px-2 py-1 w-full text-sm" />
        <button class="bg-purple-500 text-white px-3 py-1 rounded text-sm">ស្វែងរក</button>
      </div>

      <button 
        @click="openAddForm" 
        class="bg-purple-600 text-white px-3 py-1 rounded"
      >
        + បន្ថែម
      </button>
    </div>

    <!-- Table -->
    <table class="w-full border-collapse border">
      <thead>
        <tr>
          <th class="border p-2 w-16 text-center">ល.រ</th>
          <th class="border p-2 text-left">កាលបរិច្ឆេទ</th>
          <th class="border p-2 text-left">ឈ្មោះអង់គ្លេស</th>
          <th class="border p-2 text-left">ឈ្មោះខ្មែរ</th>
          <th class="border p-2 text-left">អសយដ្ឋាន</th>
          <th class="border p-2 text-center w-24">ស្ថានភាព</th>
          <th class="border p-2 text-center w-28">មុខងារ</th>
        </tr>
        <!-- Filter row (visual only) -->
        <tr class="bg-gray-50">
          <th class="border p-2"></th>
          <th class="border p-2"><input class="border rounded px-2 py-1 w-full text-sm" placeholder="dd-mm-yyyy" /></th>
          <th class="border p-2"><input class="border rounded px-2 py-1 w-full text-sm" placeholder="ឈ្មោះអង់គ្លេស" /></th>
          <th class="border p-2"><input class="border rounded px-2 py-1 w-full text-sm" placeholder="ឈ្មោះខ្មែរ" /></th>
          <th class="border p-2"><input class="border rounded px-2 py-1 w-full text-sm" placeholder="អសយដ្ឋាន" /></th>
          <th class="border p-2"></th>
          <th class="border p-2 text-center"><button class="bg-purple-500 text-white px-3 py-1 rounded text-sm">ស្វែងរក</button></th>
        </tr>
      </thead>
      <tbody>
        <tr 
          v-for="(item, index) in records" 
          :key="item.id"
          :class="index % 2 === 1 ? 'row-alt' : ''"
        >
          <td class="border p-2 text-center">{{ index + 1 }}</td>
          <td class="border p-2">{{ formatDate(item.date) }}</td>
          <td class="border p-2">{{ item.nameEn }}</td>
          <td class="border p-2">{{ item.nameKh }}</td>
          <td class="border p-2">{{ item.address }}</td>
          <td class="border p-2 text-center">
            <span v-if="item.active" class="inline-block h-3 w-3 rounded-full bg-green-500"></span>
          </td>
          <td class="border p-2">
            <div class="flex items-center justify-center space-x-3 text-lg">
              <button @click="editItem(item)" class="text-blue-500">✏️</button>
              <button @click="deleteItem(item.id)" class="text-red-500">🗑️</button>
            </div>
          </td>
        </tr>
      </tbody>
    </table>

    <!-- Footer / Pagination (visual) -->
    <div class="flex items-center justify-end mt-3 space-x-4 text-sm">
      <span>ទំព័រ</span>
      <button class="px-3 py-1 rounded bg-purple-600 text-white">1</button>
      <span>បន្ទាប់</span>
    </div>

    <!-- Add/Edit Form Modal -->
    <div v-if="showForm" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center">
      <div class="bg-white p-4 rounded w-96">
        <h3 class="text-lg font-bold mb-2">
          {{ editing ? "កែប្រែទិន្នន័យ" : "បន្ថែមទិន្នន័យ" }}
        </h3>

        <input v-model="form.date" type="date" class="border p-2 w-full mb-2" />
        <input v-model="form.nameEn" placeholder="ឈ្មោះអង់គ្លេស" class="border p-2 w-full mb-2" />
        <input v-model="form.nameKh" placeholder="ឈ្មោះខ្មែរ" class="border p-2 w-full mb-2" />
        <input v-model="form.address" placeholder="អសយដ្ឋាន" class="border p-2 w-full mb-2" />

        <label class="flex items-center mb-2">
          <input type="checkbox" v-model="form.active" class="mr-2" /> ស្ថានភាព
        </label>

        <div class="flex justify-end space-x-2">
          <button @click="saveItem" class="bg-green-500 text-white px-3 py-1 rounded">រក្សាទុក</button>
          <button @click="closeForm" class="bg-gray-400 text-white px-3 py-1 rounded">បិទ</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue"

const formatDate = (iso) => {
  if (!iso) return ""
  const date = new Date(iso)
  if (Number.isNaN(date.getTime())) return iso
  return date.toLocaleDateString("km-KH", { year: "numeric", month: "2-digit", day: "2-digit" })
}

const records = ref([
  { id: 1, date: "2025-07-03", nameEn: "Ya Phuc", nameKh: "យ៉ា Phuc", address: "", active: true },
  { id: 2, date: "2025-07-03", nameEn: "Loang", nameKh: "ឡួង", address: "", active: true },
  { id: 3, date: "2025-07-03", nameEn: "Duy", nameKh: "ឌុយ Duy", address: "", active: true },
])

const showForm = ref(false)
const editing = ref(false)
const form = ref({ id: null, date: "", nameEn: "", nameKh: "", address: "", active: false })

// UI state (visual only)
const pageSize = ref(25)
const keyword = ref("")

const openAddForm = () => {
  editing.value = false
  const today = new Date()
  const yyyy = today.getFullYear()
  const mm = String(today.getMonth() + 1).padStart(2, "0")
  const dd = String(today.getDate()).padStart(2, "0")
  form.value = { id: null, date: `${yyyy}-${mm}-${dd}`, nameEn: "", nameKh: "", address: "", active: false }
  showForm.value = true
}

const editItem = (item) => {
  editing.value = true
  form.value = { ...item }
  showForm.value = true
}

const saveItem = () => {
  if (editing.value) {
    const index = records.value.findIndex(r => r.id === form.value.id)
    records.value[index] = { ...form.value }
  } else {
    form.value.id = Date.now()
    records.value.push({ ...form.value })
  }
  closeForm()
}

const deleteItem = (id) => {
  records.value = records.value.filter(r => r.id !== id)
}

const closeForm = () => {
  showForm.value = false
}
</script>

<style>
table th, table td {
  font-size: 14px;
}

/* Enhanced table styling */
table {
  border: 1px solid #e5e7eb; /* light gray */
  background-color: #ffffff;
}

table thead th {
  background-color: #f3f4f6; /* header gray */
  font-weight: 600;
}

table tbody tr:hover {
  background-color: #ede9fe; /* light purple hover */
}

table th, table td {
  border: 1px solid #e5e7eb;
}

/* Purple zebra for even rows like screenshot */
.row-alt {
  background-color: #e9d5ff; /* purple-200 */
}
</style>
