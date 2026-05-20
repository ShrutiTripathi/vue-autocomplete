  <script setup>
  // ─── IMPORTS ───────────────────────────────────────────
  // ref: creates reactive variables
  // watch: triggers a function when a variable changes
  // computed: calculates a derived value automatically
  // onMounted: runs when component loads (like @PostConstruct)
  // onUnmounted: runs when component is removed (cleanup)
  import { ref, watch, computed, onMounted, onUnmounted } from 'vue'

   // ─── MOCK API ───────────────────────────────────────────
  // Simulates real network latency (100ms - 800ms)
  // Variable latency is intentional to test race conditions
  const ALL_ITEMS = [
    'apple', 'apricot', 'avocado', 'banana', 'blackberry', 'blueberry',
    'cherry', 'coconut', 'cranberry', 'date', 'dragonfruit', 'durian',
    'elderberry', 'fig', 'grape', 'grapefruit', 'guava', 'honeydew',
    'kiwi', 'lemon', 'lime', 'lychee', 'mango', 'melon', 'nectarine',
    'orange', 'papaya', 'passionfruit', 'peach', 'pear', 'persimmon',
    'pineapple', 'plum', 'pomegranate', 'raspberry', 'strawberry',
    'tangerine', 'watermelon'
  ]

  function fetchResults(query) {
    const latency = 100 + Math.random() * 700
    return new Promise((resolve) => {
      setTimeout(() => {
        const lower = query.toLowerCase()
        resolve(ALL_ITEMS.filter(item => item.includes(lower)))
      }, latency)
    })
  }

  // ─── REACTIVE VARIABLES ─────────────────────────────────
  const query = ref('')           // what user is typing
  const results = ref([])         // API results to display
  const loading = ref(false)      // show/hide loading indicator
  const showDropdown = ref(false) // show/hide results dropdown
  const highlightedIndex = ref(-1) // keyboard nav — which item is highlighted (-1 = none)

  // ─── RACE CONDITION + DEBOUNCE VARIABLES ────────────────
  // These are plain variables, not reactive — no need to track them in UI
  let currentRequestId = 0  // increments with every new request
  let debounceTimer = null  // holds the setTimeout reference so we can cancel it

  // ─── COMPUTED ───────────────────────────────────────────
  // Automatically recalculates when results changes
  const totalResults = computed(() => results.value.length)

   // ─── WATCH ──────────────────────────────────────────────
  // Watches query and fires API call when user types
  // Two protections built in:
  //   1. Debounce — waits 300ms after user stops typing before firing
  //   2. Race condition — discards stale responses using requestId counter
  watch(query, (newValue) => {
    // Cancel the previous debounce timer if user is still typing
    clearTimeout(debounceTimer)

    // If input is cleared, hide dropdown and reset results
    if (newValue === '') {
      showDropdown.value = false
      results.value = []
      return
    }

    // Wait 300ms before firing — debounce
    debounceTimer = setTimeout(async () => {
      // Increment global counter and capture MY request id
      currentRequestId++
      const thisRequestId = currentRequestId

      loading.value = true

      const data = await fetchResults(newValue)

      // Only update UI if no newer request has fired since mine
      // If thisRequestId !== currentRequestId, a newer request exists — discard this response
      if (thisRequestId === currentRequestId) {
        results.value = data
        showDropdown.value = true
        loading.value = false
        highlightedIndex.value = -1
      }
    }, 300)
  })

  // ─── CLEANUP ────────────────────────────────────────────
  // Cancel pending debounce timer when component is removed from page
  onUnmounted(() => {
    clearTimeout(debounceTimer)
  })

   // ─── FUNCTIONS ──────────────────────────────────────────

  // Called when user clicks a result or presses Enter on highlighted item
  // Fills the input with selected item and closes dropdown
  function selectResult(item) {
    query.value = item
    showDropdown.value = false
    highlightedIndex.value = -1
  }

  // Handles keyboard navigation inside the dropdown
  // ArrowDown — move highlight down
  // ArrowUp — move highlight up
  // Enter — select highlighted item
  // Escape — close dropdown
  function handleKeydown(event) {
    if (!showDropdown.value) return

    if (event.key === 'ArrowDown') {
      // Math.min prevents going past the last item
      highlightedIndex.value = Math.min(
        highlightedIndex.value + 1,
        results.value.length - 1
      )
    } else if (event.key === 'ArrowUp') {
      // Math.max prevents going above the first item
      highlightedIndex.value = Math.max(
        highlightedIndex.value - 1,
        0
      )
    } else if (event.key === 'Enter' && highlightedIndex.value >= 0) {
      selectResult(results.value[highlightedIndex.value])
    } else if (event.key === 'Escape') {
      showDropdown.value = false
      highlightedIndex.value = -1
    }
  }
  </script>

  <template>
    <!-- Main container -->
    <div class="container">
      <h1>Autocomplete Search</h1>

      <!-- v-model: two-way binding — input updates query, query updates input -->
      <!-- @keydown: listens for keyboard events (ArrowUp/Down, Enter, Escape) -->
      <input
        v-model="query"
        @keydown="handleKeydown"
        placeholder="Search fruits..."
        class="search-input"
      />

      <!-- Show total results count using computed -->
      <p v-if="showDropdown">Total results: {{ totalResults }}</p>

      <!-- Show loading indicator while API call is in progress -->
      <p v-if="loading">Loading...</p>

      <!-- Dropdown — only show when not loading and dropdown is open -->
      <!-- v-show used here instead of v-if because it toggles frequently -->
      <ul v-show="showDropdown && !loading" class="dropdown">

        <!-- Show when API returns empty array -->
        <li v-if="results.length === 0">No results</li>

        <!-- v-for: loop through results -->
        <!-- :key: unique identifier for each item -->
        <!-- :style: highlight background if this index is selected via keyboard -->
        <!-- @click: select item on mouse click -->
        <li
          v-for="(item, index) in results"
          :key="item"
          :style="{ background: index === highlightedIndex ? '#ccc' : '' }"
          @click="selectResult(item)"
          class="dropdown-item"
        >
          {{ item }}
        </li>
      </ul>
    </div>
  </template>

   <style scoped>
  /* Centers everything on the page */
  .container {
    max-width: 400px;
    margin: 40px auto;
    font-family: Arial, sans-serif;
  }

  /* Search input styling */
  .search-input {
    width: 100%;
    padding: 10px;
    font-size: 16px;
    border: 1px solid #ccc;
    border-radius: 4px;
    box-sizing: border-box;
  }

  /* Dropdown list — removes default bullet points */
  .dropdown {
    list-style: none;
    padding: 0;
    margin: 0;
    border: 1px solid #ccc;
    border-radius: 4px;
    background: white;
  }

  /* Each item in dropdown */
  .dropdown-item {
    padding: 10px;
    cursor: pointer;
  }

  /* Hover effect on dropdown items */
  .dropdown-item:hover {
    background: #f0f0f0;
  }
  </style>