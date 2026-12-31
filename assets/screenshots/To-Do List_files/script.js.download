"use strict";

// Everything is inside one function so no variables leak into the global scope.
(function () {
  // The name under which tasks are stored in LocalStorage
  const STORAGE_KEY = "synent-todo-tasks";

  // ---------- Page elements ----------
  const form = document.getElementById("task-form");
  const input = document.getElementById("task-input");
  const errorMessage = document.getElementById("error-message");
  const taskList = document.getElementById("task-list");
  const emptyMessage = document.getElementById("empty-message");
  const filterButtons = document.querySelectorAll(".filter-button");
  const clearButton = document.getElementById("clear-completed");
  const totalCount = document.getElementById("total-count");
  const pendingCount = document.getElementById("pending-count");
  const completedCount = document.getElementById("completed-count");
  const today = document.getElementById("today");

  // ---------- App state ----------
  // Each task looks like: { id: "abc", text: "Study", completed: false }
  let tasks = loadTasks();
  let currentFilter = "all";

  // ---------- Storage ----------

  // Check that a saved item has the shape we expect
  function isValidTask(task) {
    return (
      task !== null &&
      typeof task === "object" &&
      typeof task.id === "string" &&
      typeof task.text === "string" &&
      typeof task.completed === "boolean"
    );
  }

  // Read tasks from LocalStorage. Returns [] if nothing usable is saved.
  function loadTasks() {
    try {
      const saved = JSON.parse(localStorage.getItem(STORAGE_KEY));
      return Array.isArray(saved) ? saved.filter(isValidTask) : [];
    } catch (error) {
      console.warn("Could not load saved tasks:", error);
      return [];
    }
  }

  // LocalStorage only stores strings, so the array is converted to JSON
  function saveTasks() {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(tasks));
    } catch (error) {
      console.warn("Could not save tasks:", error);
      errorMessage.textContent = "Your browser could not save this change.";
    }
  }

  // ---------- Task actions ----------

  // Time plus a random part gives each task a unique id
  function createId() {
    return Date.now().toString(36) + Math.random().toString(36).slice(2, 8);
  }

  function addTask(text) {
    tasks.push({ id: createId(), text: text, completed: false });

    // A new task is pending, so leave the Completed filter to make it visible
    if (currentFilter === "completed") {
      setFilter("all");
    }
    saveAndRender();
  }

  function toggleTask(id) {
    const task = tasks.find((item) => item.id === id);
    if (task) {
      task.completed = !task.completed;
      saveAndRender();
    }
  }

  function deleteTask(id) {
    // Keep every task except the one with this id
    tasks = tasks.filter((task) => task.id !== id);
    saveAndRender();
  }

  function clearCompleted() {
    if (window.confirm("Delete all completed tasks?")) {
      tasks = tasks.filter((task) => !task.completed);
      saveAndRender();
      input.focus();
    }
  }

  // ---------- Display ----------

  function getFilteredTasks() {
    if (currentFilter === "active") {
      return tasks.filter((task) => !task.completed);
    }
    if (currentFilter === "completed") {
      return tasks.filter((task) => task.completed);
    }
    return tasks;
  }

  // Build one <li> for one task
  function createTaskElement(task) {
    const item = document.createElement("li");
    item.className = task.completed ? "task-item completed" : "task-item";
    item.dataset.id = task.id;

    const label = document.createElement("label");
    label.className = "task-label";

    const checkbox = document.createElement("input");
    checkbox.type = "checkbox";
    checkbox.className = "task-checkbox";
    checkbox.checked = task.completed;

    const text = document.createElement("span");
    text.className = "task-text";
    // textContent shows the input as plain text, never as HTML (safe)
    text.textContent = task.text;

    const deleteButton = document.createElement("button");
    deleteButton.type = "button";
    deleteButton.className = "delete-button";
    deleteButton.textContent = "Delete";
    deleteButton.setAttribute("aria-label", "Delete task: " + task.text);

    label.append(checkbox, text);
    item.append(label, deleteButton);
    return item;
  }

  function getEmptyText() {
    if (tasks.length === 0) {
      return "No tasks yet. Add your first task above.";
    }
    if (currentFilter === "active") {
      return "No active tasks. You're all caught up!";
    }
    return "No completed tasks yet.";
  }

  function updateCounts() {
    const completed = tasks.filter((task) => task.completed).length;
    totalCount.textContent = tasks.length;
    completedCount.textContent = completed;
    pendingCount.textContent = tasks.length - completed;
    clearButton.disabled = completed === 0;
  }

  // Redraw the list from the tasks array
  function render() {
    const visibleTasks = getFilteredTasks();
    taskList.replaceChildren(...visibleTasks.map(createTaskElement));
    emptyMessage.textContent = visibleTasks.length === 0 ? getEmptyText() : "";
    updateCounts();
  }

  function saveAndRender() {
    saveTasks();
    render();
  }

  function setFilter(filter) {
    currentFilter = filter;
    filterButtons.forEach((button) => {
      const isActive = button.dataset.filter === filter;
      button.classList.toggle("active", isActive);
      button.setAttribute("aria-pressed", String(isActive));
    });
    render();
  }

  // Redrawing removes the old elements, so put keyboard focus back
  function restoreFocus(index, selector) {
    const items = taskList.children;
    if (items.length === 0) {
      input.focus();
      return;
    }
    const item = items[Math.min(index, items.length - 1)];
    item.querySelector(selector).focus();
  }

  // Position of a task's <li> in the list
  function getItemIndex(element) {
    return Array.from(taskList.children).indexOf(element.closest(".task-item"));
  }

  // ---------- Event listeners ----------

  form.addEventListener("submit", (event) => {
    event.preventDefault(); // stop the page from reloading
    const text = input.value.trim();

    if (text === "") {
      errorMessage.textContent = "Please type a task first.";
      input.setAttribute("aria-invalid", "true");
      input.focus();
      return;
    }

    errorMessage.textContent = "";
    input.removeAttribute("aria-invalid");
    addTask(text);
    input.value = "";
    input.focus();
  });

  // Hide the error as soon as the user starts typing
  input.addEventListener("input", () => {
    errorMessage.textContent = "";
    input.removeAttribute("aria-invalid");
  });

  // Event delegation: one listener on the list handles every task
  taskList.addEventListener("change", (event) => {
    if (event.target.matches(".task-checkbox")) {
      const index = getItemIndex(event.target);
      toggleTask(event.target.closest(".task-item").dataset.id);
      restoreFocus(index, ".task-checkbox");
    }
  });

  taskList.addEventListener("click", (event) => {
    if (event.target.matches(".delete-button")) {
      const index = getItemIndex(event.target);
      deleteTask(event.target.closest(".task-item").dataset.id);
      restoreFocus(index, ".delete-button");
    }
  });

  filterButtons.forEach((button) => {
    button.addEventListener("click", () => setFilter(button.dataset.filter));
  });

  clearButton.addEventListener("click", clearCompleted);

  // Keep two open tabs in step with each other
  window.addEventListener("storage", (event) => {
    if (event.key === STORAGE_KEY || event.key === null) {
      tasks = loadTasks();
      render();
    }
  });

  // ---------- Start the app ----------
  today.textContent = new Date().toLocaleDateString("en-GB", {
    weekday: "long",
    day: "numeric",
    month: "long"
  });
  render();
})();
