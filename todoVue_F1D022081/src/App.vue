<template>
  <div class="board-bg">
    <div class="board-container">
      <h1 class="board-title">To Do List</h1>

      <div class="board-row">
        <div
          v-for="stat in statuses"
          :key="stat"
          class="board-col"
        >
          <div class="col-title">{{ statusLabels[stat] }}</div>

          <div class="tasks-col">
            <!-- Task Cards -->
            <div
              v-for="task in tasksByStatus[stat]"
              :key="task.id"
              class="task-card"
            >
              <div class="task-header">
                <span class="chip" :class="task.label">{{ task.label }}</span>

                <!-- Menu Button -->
                <button class="icon-btn three-dots-btn" @click="toggleMenu(task)">⋯</button>

                <!-- Popup Menu -->
                <div
                  v-if="task.showMenu"
                  class="menu-popup"
                  @mouseleave="task.showMenu = false"
                >
                  <div class="menu-item" @click="startEdit(task)">Edit</div>
                  <div class="menu-item delete" @click="deleteTask(task)">Delete</div>

                  <div
                    class="menu-item move"
                    v-for="move in statuses.filter(s => s !== stat)"
                    :key="move"
                    @click="moveTask(task, move)"
                  >
                    Move to {{ statusLabels[move] }}
                  </div>
                </div>
              </div>

              <!-- Task Content -->
              <div class="task-main" :class="{ completed: stat === 'done' }">
                <template v-if="editTask && editTask.id === task.id">
                  <input
                    v-model="editText"
                    class="edit-input"
                    @keyup.enter="saveEdit(task)"
                    @keyup.esc="cancelEdit"
                  />
                  <button @click="saveEdit(task)" class="icon-btn">✔</button>
                  <button @click="cancelEdit" class="icon-btn">✖</button>
                </template>

                <span v-else>{{ task.content }}</span>
              </div>

              <div class="task-meta-row">
                <span class="task-meta">{{ formatDate(task.timestamp) }}</span>
              </div>
            </div>

            <!-- Add New Task -->
            <div class="add-task-row">
              <button class="add-task-btn" @click="openAdd(stat)">+ Add Card</button>

              <div v-if="addStatus === stat" class="add-form">
                <select v-model="newLabel" class="dropdown-custom">
                  <option disabled value="">Pilih kategori</option>
                  <option v-for="lab in labels" :key="lab" :value="lab">{{ lab }}</option>
                </select>

                <input
                  v-model="newTask"
                  placeholder="Task content..."
                  class="add-input"
                />

                <button @click="addTask(stat)" class="done-btn">Done</button>
                <button @click="addStatus = null" class="cancel-btn">Cancel</button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from "vue";

const statuses = ["todo", "progress", "done"];

const statusLabels = {
  todo: "Task To Do",
  progress: "On Progress",
  done: "Done",
};

const labels = ["Tugas Kuliah", "Kerja", "Event/Lomba"];

const tasks = ref([]);
const addStatus = ref(null);
const newTask = ref("");
const newLabel = ref(labels[0]);

// Group tasks by status
const tasksByStatus = computed(() =>
  Object.fromEntries(
    statuses.map(stat => [stat, tasks.value.filter(task => task.status === stat)])
  )
);

function openAdd(status) {
  addStatus.value = status;
  newTask.value = "";
  newLabel.value = labels[0];
}

function addTask(status) {
  if (!newTask.value.trim()) return;

  tasks.value.push({
    id: Date.now() + Math.random(),
    content: newTask.value,
    label: newLabel.value,
    status,
    timestamp: Date.now(),
    showMenu: false,
  });

  addStatus.value = null;
  newTask.value = "";
  newLabel.value = labels[0];
}

function toggleMenu(task) {
  tasks.value.forEach(t => (t.showMenu = false));
  task.showMenu = true;
}

function moveTask(task, newStatus) {
  task.status = newStatus;
  task.showMenu = false;
}

function deleteTask(task) {
  tasks.value = tasks.value.filter(t => t.id !== task.id);
}

const editTask = ref(null);
const editText = ref("");

function startEdit(task) {
  editTask.value = task;
  editText.value = task.content;
  task.showMenu = false;
}

function saveEdit(task) {
  if (editText.value.trim()) {
    task.content = editText.value.trim();
    editTask.value = null;
    editText.value = "";
  }
}

function cancelEdit() {
  editTask.value = null;
  editText.value = "";
}

function formatDate(ts) {
  const d = new Date(ts);
  return (
    d.toLocaleDateString([], { day: "2-digit", month: "short" }) +
    " " +
    d.toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" })
  );
}

// Load from localStorage on mount
onMounted(() => {
  const saved = localStorage.getItem("tasks");
  if (saved) tasks.value = JSON.parse(saved);
});

// Auto-save whenever tasks change
watch(
  tasks,
  () => localStorage.setItem("tasks", JSON.stringify(tasks.value)),
  { deep: true }
);
</script>

<style>
/* — MAIN LAYOUT — */
.board-bg { min-height: 100vh; background: #fff; }
.board-container {
  max-width: 1100px;
  margin: 36px auto;
  background: #fff;
  border-radius: 22px;
  box-shadow: 0 8px 44px #eef2fa;
  padding: 38px 32px;
}

.board-title {
  color: #2B3B5A;
  font-size: 2.4em;
  font-weight: 700;
  text-align: center;
  margin-bottom: 18px;
  font-family: 'Segoe UI', Arial, sans-serif;
}

.board-row { display: flex; gap: 34px; justify-content: center; }
.board-col {
  flex: 1;
  min-width: 260px;
  max-width: 340px;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.col-title {
  font-size: 1.17em;
  font-weight: 600;
  color: #a1b0c9;
  text-align: center;
  margin-bottom: 12px;
}

/* — TASK CARDS — */
.tasks-col { display: flex; flex-direction: column; gap: 16px; }

.task-card {
  background: #fff;
  border-radius: 12px;
  padding: 14px;
  border: 1.3px solid #f3f5fa;
  box-shadow: 0 2px 18px #e8ecf2;
  display: flex;
  flex-direction: column;
  gap: 6px;
  position: relative;
}

.task-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* Chips */
.chip { padding: 6px 15px; border-radius: 14px; font-size: 0.95em; font-weight: 600; }
.chip.Tugas\ Kuliah { background: #cce4ff; color: #17529B; }
.chip.Kerja { background: #c8eed2; color: #3b7150; }
.chip.Event\/Lomba { background: #ffe8b9; color: #836200; }

.three-dots-btn {
  background: #f5f7fc;
  border: none;
  border-radius: 10px;
  color: #b9c0d3;
  font-size: 1.15em;
  padding: 2px 8px;
  cursor: pointer;
}

/* Menu Popup */
.menu-popup {
  position: absolute;
  top: 32px;
  right: 10px;
  min-width: 115px;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 3px 18px #e0e0eca8;
  display: flex;
  flex-direction: column;
  z-index: 9;
}

.menu-item {
  padding: 10px 19px;
  font-size: 0.95em;
  color: #2b355c;
  cursor: pointer;
  transition: background 0.18s;
}

.menu-item.move { color: #3fa4ee; }
.menu-item.delete { color: #FC8500; }
.menu-item:hover { background: #f2f6fa; }
.menu-item.delete:hover { background: #FFF0E5; }

/* Task Main */
.task-main {
  margin-top: 5px;
  font-size: 1em;
  color: #2b355c;
  font-family: 'Segoe UI', Arial, sans-serif;
}

.task-main.completed { text-decoration: line-through; color: #bbb !important; font-style: italic; }

.edit-input {
  padding: 7px 10px;
  border-radius: 7px;
  background: #f7f9fb;
  border: 1.2px solid #E4E9F7;
  font-size: 1em;
  margin-right: 6px;
  color: #2b355c;
}

.task-meta-row { color: #b3bdd4; font-size: 0.9em; margin-top: 6px; }

/* Add Task Section */
.add-task-row {
  margin-top: 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.add-task-btn {
  background: #e3eaf7;
  color: #8ca3d6;
  border: none;
  border-radius: 10px;
  font-size: 1em;
  padding: 10px 32px;
  width: 100%;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.18s;
}

.add-task-btn:hover { background: #dae6f7; color: #6c96c6; }

.add-form {
  margin-top: 8px;
  padding: 7px 10px;
  background: #f8faff;
  border-radius: 10px;
  box-shadow: 0 2px 7px #eef2fa44;
  width: 92%;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.dropdown-custom,
.add-input {
  padding: 7px 10px;
  border-radius: 7px;
  border: 1.2px solid #E4E9F7;
  background: #fff;
  font-size: 1em;
  color: #2b355c;
  font-weight: 500;
}

.done-btn {
  background: #726EEC;
  color: #fff;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  padding: 7px 0;
}

.cancel-btn {
  background: #eee;
  color: #7076A2;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  padding: 7px 0;
}

@media (max-width: 900px) {
  .board-row {
    flex-direction: column;
    gap: 20px;
  }

  .board-container {
    padding: 21px 4vw;
  }
}
</style>