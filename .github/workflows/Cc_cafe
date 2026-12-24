```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CafeOps — Menu & Raw Material Consumption Calculator</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
          colors: {
            espresso: '#2C1E16',
            roast: '#5C4033',
            mocha: '#7A5645',
            cream: '#F4ECE1',
            latte: '#E8DAC8',
            surface: '#FAF7F2',
          }
        }
      }
    }
  </script>
  <style>
    body { background-color: #FAF7F2; color: #2C1E16; }
    /* Custom subtle scrollbars */
    ::-webkit-scrollbar { width: 8px; height: 8px; }
    ::-webkit-scrollbar-track { background: #F4ECE1; border-radius: 4px; }
    ::-webkit-scrollbar-thumb { background: #C4B097; border-radius: 4px; }
    ::-webkit-scrollbar-thumb:hover { background: #7A5645; }
    /* Remove number input arrows */
    input[type=number]::-webkit-inner-spin-button,
    input[type=number]::-webkit-outer-spin-button { -webkit-appearance: none; margin: 0; }
    input[type=number] { -moz-appearance: textfield; }
  </style>
</head>
<body class="font-sans antialiased min-h-screen flex flex-col">

  <!-- Toast Container -->
  <div id="toast-container" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-full px-4 sm:px-0 pointer-events-none"></div>

  <!-- Header -->
  <header class="bg-espresso text-white shadow-md sticky top-0 z-30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <!-- Brand -->
        <div class="flex items-center gap-3">
          <div class="w-9 h-9 rounded-xl bg-roast border border-amber-700/40 flex items-center justify-center shadow-inner">
            <svg class="w-5 h-5 text-cream" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M18 8h1a4 4 0 010 8h-1M2 8h16v9a4 4 0 01-4 4H6a4 4 0 01-4-4V8z"/>
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 1v3M10 1v3M14 1v3"/>
            </svg>
          </div>
          <div>
            <h1 class="text-base sm:text-lg font-bold tracking-tight leading-none">CafeOps</h1>
            <p class="text-[11px] text-latte/80 mt-0.5 hidden sm:block">Menu & Raw Material Consumption Calculator</p>
          </div>
        </div>

        <!-- Admin Status Button -->
        <div class="flex items-center gap-2">
          <button id="admin-status-btn" onclick="handleAdminHeaderClick()"
            class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold transition border border-latte/20 bg-roast/80 hover:bg-roast text-cream">
            <span id="admin-status-icon"></span>
            <span id="admin-status-text">Admin Locked</span>
          </button>
        </div>
      </div>

      <!-- Navigation Tabs -->
      <nav class="flex gap-1 overflow-x-auto pb-0 no-scrollbar" id="main-tabs">
        <button data-tab="sales" onclick="switchTab('sales')"
          class="tab-btn whitespace-nowrap px-3.5 py-2.5 text-xs sm:text-sm font-medium border-b-2 transition flex items-center gap-1.5">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
          Daily Sales & Consumption
        </button>
        <button data-tab="preps" onclick="switchTab('preps')"
          class="tab-btn whitespace-nowrap px-3.5 py-2.5 text-xs sm:text-sm font-medium border-b-2 transition flex items-center gap-1.5">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z"/></svg>
          Prep Bases Breakdown
        </button>
        <button data-tab="menu" onclick="switchTab('menu')"
          class="tab-btn whitespace-nowrap px-3.5 py-2.5 text-xs sm:text-sm font-medium border-b-2 transition flex items-center gap-1.5">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/></svg>
          Menu & Recipes Manager
          <span class="lock-badge"></span>
        </button>
        <button data-tab="settings" onclick="switchTab('settings')"
          class="tab-btn whitespace-nowrap px-3.5 py-2.5 text-xs sm:text-sm font-medium border-b-2 transition flex items-center gap-1.5">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
          Variables & Settings
          <span class="lock-badge"></span>
        </button>
      </nav>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6">

    <!-- TAB 1: DAILY SALES & CONSUMPTION -->
    <section id="tab-sales" class="tab-panel space-y-6">
      <!-- KPI Cards & Quick Actions -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="bg-white rounded-2xl p-4 border border-latte shadow-sm">
          <p class="text-xs font-semibold uppercase tracking-wider text-mocha">Total Items Sold Today</p>
          <p id="kpi-total-items" class="text-2xl sm:text-3xl font-extrabold text-espresso mt-1">0</p>
          <p class="text-xs text-mocha/80 mt-1">Across <span id="kpi-menu-count">78</span> active menu items</p>
        </div>
        <div class="bg-cream rounded-2xl p-4 border border-latte shadow-sm">
          <p class="text-xs font-semibold uppercase tracking-wider text-mocha">Total Daily Revenue</p>
          <p id="kpi-total-revenue" class="text-2xl sm:text-3xl font-extrabold text-espresso mt-1">₹0</p>
          <p class="text-xs text-mocha/80 mt-1">Calculated live from sell qty</p>
        </div>
        <div class="bg-white rounded-2xl p-4 border border-latte shadow-sm">
          <p class="text-xs font-semibold uppercase tracking-wider text-mocha">Active Raw Materials</p>
          <p id="kpi-active-materials" class="text-2xl sm:text-3xl font-extrabold text-espresso mt-1">0</p>
          <p class="text-xs text-mocha/80 mt-1">Ingredients with consumption &gt; 0</p>
        </div>
        <div class="bg-white rounded-2xl p-4 border border-latte shadow-sm flex flex-col justify-between gap-2">
          <p class="text-xs font-semibold uppercase tracking-wider text-mocha">Quick Actions</p>
          <div class="flex flex-col gap-2">
            <button onclick="exportConsumptionCSV()"
              class="w-full inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-xl bg-espresso hover:bg-roast text-white text-xs font-semibold transition">
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/></svg>
              Export Consumption CSV
            </button>
            <button onclick="confirmClearQuantities()"
              class="w-full inline-flex items-center justify-center gap-1.5 px-3 py-2 rounded-xl bg-cream hover:bg-latte text-espresso text-xs font-semibold border border-latte transition">
              Clear All Quantities
            </button>
          </div>
        </div>
      </div>

      <!-- Two-Column Workspace -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- Left Panel: Daily Sales Input -->
        <div class="lg:col-span-7 bg-white rounded-2xl border border-latte shadow-sm overflow-hidden">
          <div class="p-4 border-b border-latte bg-cream/50 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div>
              <h2 class="text-base font-bold text-espresso">Daily Sales Input</h2>
              <p class="text-xs text-mocha">Enter daily quantities in the yellow column</p>
            </div>
            <div class="flex flex-wrap gap-2">
              <input id="sales-search" type="text" placeholder="Search menu item..." oninput="renderSalesTable()"
                class="px-3 py-1.5 text-xs rounded-xl border border-latte bg-white focus:outline-none focus:ring-2 focus:ring-roast/30 w-full sm:w-44" />
              <select id="sales-category-filter" onchange="renderSalesTable()"
                class="px-3 py-1.5 text-xs rounded-xl border border-latte bg-white focus:outline-none focus:ring-2 focus:ring-roast/30 w-full sm:w-44">
                <option value="ALL">All Categories</option>
              </select>
            </div>
          </div>
          <div class="overflow-x-auto max-h-[640px] overflow-y-auto">
            <table class="w-full text-left border-collapse">
              <thead class="sticky top-0 bg-espresso text-cream text-[11px] uppercase tracking-wider z-10">
                <tr>
                  <th class="px-3 py-2.5 w-10 text-center">#</th>
                  <th class="px-3 py-2.5">Item & Category</th>
                  <th class="px-3 py-2.5 text-right w-20">Price</th>
                  <th class="px-3 py-2.5 text-center w-36 bg-amber-900/60">Daily Sell Qty</th>
                  <th class="px-3 py-2.5 text-right w-24">Revenue</th>
                </tr>
              </thead>
              <tbody id="sales-table-body" class="divide-y divide-latte/60 text-sm"></tbody>
            </table>
          </div>
        </div>

        <!-- Right Panel: Raw Material Total Consumption -->
        <div class="lg:col-span-5 bg-white rounded-2xl border border-latte shadow-sm overflow-hidden">
          <div class="p-4 border-b border-latte bg-cream/50 space-y-3">
            <div class="flex items-center justify-between gap-2">
              <div>
                <h2 class="text-base font-bold text-espresso">Raw Material Consumption</h2>
                <p class="text-xs text-mocha">Auto-calculated from daily sales</p>
              </div>
              <label class="inline-flex items-center gap-2 cursor-pointer select-none bg-white px-2.5 py-1.5 rounded-xl border border-latte">
                <input id="only-used-toggle" type="checkbox" onchange="renderConsumptionTable()" class="accent-espresso w-3.5 h-3.5 rounded" />
                <span class="text-[11px] font-semibold text-espresso">Only Used</span>
              </label>
            </div>
            <div class="flex flex-wrap gap-2">
              <input id="cons-search" type="text" placeholder="Search ingredient..." oninput="renderConsumptionTable()"
                class="px-3 py-1.5 text-xs rounded-xl border border-latte bg-white focus:outline-none focus:ring-2 focus:ring-roast/30 flex-1 min-w-[140px]" />
              <select id="cons-category-filter" onchange="renderConsumptionTable()"
                class="px-3 py-1.5 text-xs rounded-xl border border-latte bg-white focus:outline-none focus:ring-2 focus:ring-roast/30 flex-1 min-w-[140px]">
                <option value="ALL">All Ingredient Groups</option>
              </select>
            </div>
          </div>
          <div class="overflow-x-auto max-h-[640px] overflow-y-auto">
            <table class="w-full text-left border-collapse">
              <thead class="sticky top-0 bg-roast text-cream text-[11px] uppercase tracking-wider z-10">
                <tr>
                  <th class="px-3 py-2.5">Raw Material</th>
                  <th class="px-3 py-2.5 text-right w-28">Total Qty</th>
                  <th class="px-3 py-2.5 text-center w-14">Unit</th>
                </tr>
              </thead>
              <tbody id="consumption-table-body" class="divide-y divide-latte/60 text-xs"></tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- TAB 2: PREP BASES BREAKDOWN -->
    <section id="tab-preps" class="tab-panel hidden space-y-6">
      <div class="bg-cream rounded-2xl p-5 border border-latte flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <h2 class="text-lg font-bold text-espresso">Prep Bases Breakdown (Sub-Recipes)</h2>
          <p class="text-xs sm:text-sm text-mocha mt-0.5">Automatically scales batch prep quantities based on your daily sales of cheesy teas, Salt Cream Coffee, Sea Salt Iced Mocha, and Biscoff Latte.</p>
        </div>
        <button onclick="switchTab('sales')" class="px-4 py-2 rounded-xl bg-espresso text-white text-xs font-semibold hover:bg-roast transition self-start sm:self-auto">
          Back to Daily Sales
        </button>
      </div>
      <div id="prep-bases-container" class="grid grid-cols-1 lg:grid-cols-2 gap-6"></div>
    </section>

    <!-- TAB 3: MENU & RECIPES MANAGER (ADMIN) -->
    <section id="tab-menu" class="tab-panel hidden space-y-6">
      <div class="bg-white rounded-2xl p-5 border border-latte shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div>
          <h2 class="text-lg font-bold text-espresso">Menu & Recipes Manager</h2>
          <p class="text-xs text-mocha mt-0.5">Add new beverages, modify prices, or update per-serving recipe ingredient amounts.</p>
        </div>
        <button onclick="openMenuModal()"
          class="inline-flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-xl bg-espresso hover:bg-roast text-white text-xs font-semibold shadow-sm transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4"/></svg>
          Add New Menu Item
        </button>
      </div>

      <div class="bg-white rounded-2xl border border-latte shadow-sm overflow-hidden">
        <div class="p-4 border-b border-latte bg-cream/50 flex flex-wrap gap-3 items-center justify-between">
          <input id="admin-menu-search" type="text" placeholder="Search menu items..." oninput="renderAdminMenuTable()"
            class="px-3 py-2 text-xs rounded-xl border border-latte bg-white w-full sm:w-64 focus:outline-none focus:ring-2 focus:ring-roast/30" />
          <select id="admin-menu-cat" onchange="renderAdminMenuTable()"
            class="px-3 py-2 text-xs rounded-xl border border-latte bg-white w-full sm:w-52 focus:outline-none focus:ring-2 focus:ring-roast/30">
            <option value="ALL">All Categories</option>
          </select>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead class="bg-espresso text-cream text-[11px] uppercase tracking-wider">
              <tr>
                <th class="px-4 py-3 w-12">#</th>
                <th class="px-4 py-3">Item Name</th>
                <th class="px-4 py-3">Category</th>
                <th class="px-4 py-3 text-right">Price</th>
                <th class="px-4 py-3">Ingredients Count</th>
                <th class="px-4 py-3 text-right w-36">Actions</th>
              </tr>
            </thead>
            <tbody id="admin-menu-tbody" class="divide-y divide-latte/60 text-sm"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- TAB 4: VARIABLES & SETTINGS (ADMIN) -->
    <section id="tab-settings" class="tab-panel hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <!-- General & Security Settings -->
        <div class="bg-white rounded-2xl p-5 border border-latte shadow-sm space-y-5">
          <div>
            <h2 class="text-base font-bold text-espresso">General Variables & Security</h2>
            <p class="text-xs text-mocha">Customize currency, batch yields, and admin password.</p>
          </div>
          <div class="space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label class="block text-xs font-semibold text-espresso mb-1">Currency Symbol</label>
                <input id="set-currency" type="text" maxlength="5" class="w-full px-3 py-2 rounded-xl border border-latte text-sm focus:outline-none focus:ring-2 focus:ring-roast/30" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-espresso mb-1">Cheese Foam Batch (ml)</label>
                <input id="set-cheese-yield" type="number" min="1" class="w-full px-3 py-2 rounded-xl border border-latte text-sm focus:outline-none focus:ring-2 focus:ring-roast/30" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-espresso mb-1">Biscoff Foam Batch (ml)</label>
                <input id="set-biscoff-yield" type="number" min="1" class="w-full px-3 py-2 rounded-xl border border-latte text-sm focus:outline-none focus:ring-2 focus:ring-roast/30" />
              </div>
            </div>
            <button onclick="saveGeneralSettings()" class="px-4 py-2 rounded-xl bg-espresso hover:bg-roast text-white text-xs font-semibold transition">
              Save Variables
            </button>
          </div>

          <hr class="border-latte" />

          <div class="space-y-3">
            <h3 class="text-sm font-bold text-espresso">Change Admin Password</h3>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <input id="new-admin-pass" type="password" placeholder="New password (min 4 chars)" class="px-3 py-2 rounded-xl border border-latte text-sm focus:outline-none focus:ring-2 focus:ring-roast/30" />
              <input id="confirm-admin-pass" type="password" placeholder="Confirm new password" class="px-3 py-2 rounded-xl border border-latte text-sm focus:outline-none focus:ring-2 focus:ring-roast/30" />
            </div>
            <button onclick="changeAdminPassword()" class="px-4 py-2 rounded-xl bg-roast hover:bg-espresso text-white text-xs font-semibold transition">
              Update Password
            </button>
          </div>
        </div>

        <!-- Backup & Restore -->
        <div class="bg-white rounded-2xl p-5 border border-latte shadow-sm flex flex-col justify-between space-y-5">
          <div class="space-y-2">
            <h2 class="text-base font-bold text-espresso">Backup, Restore & Reset</h2>
            <p class="text-xs text-mocha">All data is automatically saved in your browser's local storage. Export a JSON backup to move between devices.</p>
          </div>
          <div class="space-y-3">
            <button onclick="exportBackupJSON()"
              class="w-full flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-espresso hover:bg-roast text-white text-xs font-semibold transition">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"/></svg>
              Export Full Menu & Variables (JSON)
            </button>
            <label class="w-full flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-cream hover:bg-latte text-espresso border border-latte text-xs font-semibold transition cursor-pointer">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"/></svg>
              Import JSON Backup
              <input type="file" accept=".json" onchange="importBackupJSON(event)" class="hidden" />
            </label>
            <button onclick="confirmResetDefaults()"
              class="w-full px-4 py-2.5 rounded-xl bg-red-50 hover:bg-red-100 text-red-700 border border-red-200 text-xs font-semibold transition">
              Reset to Default Excel Menu
            </button>
          </div>
        </div>
      </div>

      <!-- Raw Materials Manager -->
      <div class="bg-white rounded-2xl border border-latte shadow-sm overflow-hidden">
        <div class="p-4 border-b border-latte bg-cream/50 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <h2 class="text-base font-bold text-espresso">Raw Materials Catalog</h2>
            <p class="text-xs text-mocha">Add or edit raw material names, categories, units, and notes.</p>
          </div>
          <button onclick="openMaterialModal()"
            class="inline-flex items-center justify-center gap-1.5 px-3.5 py-2 rounded-xl bg-espresso hover:bg-roast text-white text-xs font-semibold transition">
            + Add Raw Material
          </button>
        </div>
        <div class="overflow-x-auto max-h-[420px] overflow-y-auto">
          <table class="w-full text-left border-collapse">
            <thead class="sticky top-0 bg-roast text-cream text-[11px] uppercase tracking-wider">
              <tr>
                <th class="px-4 py-2.5">Material Name</th>
                <th class="px-4 py-2.5">Category</th>
                <th class="px-4 py-2.5 text-center w-20">Unit</th>
                <th class="px-4 py-2.5">Notes</th>
                <th class="px-4 py-2.5 text-right w-24">Action</th>
              </tr>
            </thead>
            <tbody id="admin-materials-tbody" class="divide-y divide-latte/60 text-xs"></tbody>
          </table>
        </div>
      </div>
    </section>
  </main>

  <!-- Footer -->
  <footer class="bg-white border-t border-latte py-4 text-center text-xs text-mocha">
    CafeOps &bull; Local browser storage enabled &bull; All recipes mapped from <span class="font-semibold text-espresso">Cafe_Beverage_Menu_Recipes.xlsx</span>
  </footer>

  <!-- MODAL: Password Login -->
  <div id="login-modal" class="fixed inset-0 bg-espresso/60 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-2xl border border-latte space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-lg font-bold text-espresso">Admin Password Required</h3>
        <button onclick="closeLoginModal()" class="text-mocha hover:text-espresso p-1">&times;</button>
      </div>
      <p class="text-xs text-mocha">Enter the admin password to access Menu & Recipes Manager and Variables & Settings.</p>
      <div class="bg-cream border border-latte rounded-xl px-3 py-2 text-[11px] text-roast">
        Default Password: <strong class="text-espresso">admin123</strong> (you can change it in Settings)
      </div>
      <input id="login-password-input" type="password" placeholder="Enter password..."
        onkeydown="if(event.key==='Enter') submitLogin()"
        class="w-full px-3.5 py-2.5 rounded-xl border border-latte text-sm focus:outline-none focus:ring-2 focus:ring-roast/40" />
      <p id="login-error" class="text-xs text-red-600 font-medium hidden">Incorrect password. Please try again.</p>
      <div class="flex justify-end gap-2 pt-1">
        <button onclick="closeLoginModal()" class="px-4 py-2 rounded-xl text-xs font-semibold text-mocha hover:bg-cream transition">Cancel</button>
        <button onclick="submitLogin()" class="px-5 py-2 rounded-xl bg-espresso hover:bg-roast text-white text-xs font-semibold transition">Unlock</button>
      </div>
    </div>
  </div>

  <!-- MODAL: Add / Edit Menu Item -->
  <div id="menu-modal" class="fixed inset-0 bg-espresso/60 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] flex flex-col shadow-2xl border border-latte overflow-hidden">
      <div class="px-6 py-4 bg-cream/60 border-b border-latte flex items-center justify-between">
        <h3 id="menu-modal-title" class="text-base font-bold text-espresso">Add New Menu Item</h3>
        <button onclick="closeMenuModal()" class="text-mocha hover:text-espresso text-xl leading-none">&times;</button>
      </div>
      <div class="p-6 overflow-y-auto space-y-4 flex-1">
        <input type="hidden" id="edit-menu-id" />
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <div class="sm:col-span-2">
            <label class="block text-xs font-semibold text-espresso mb-1">Item Name *</label>
            <input id="edit-menu-name" type="text" placeholder="e.g., Caramel Iced Latte"
              class="w-full px-3 py-2 rounded-xl border border-latte text-sm focus:outline-none focus:ring-2 focus:ring-roast/30" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-espresso mb-1">Price *</label>
            <input id="edit-menu-price" type="number" min="0" step="1" placeholder="225"
              class="w-full px-3 py-2 rounded-xl border border-latte text-sm focus:outline-none focus:ring-2 focus:ring-roast/30" />
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-espresso mb-1">Category *</label>
          <input id="edit-menu-category" list="category-datalist" type="text" placeholder="Select or type a category"
            class="w-full px-3 py-2 rounded-xl border border-latte text-sm focus:outline-none focus:ring-2 focus:ring-roast/30" />
          <datalist id="category-datalist"></datalist>
        </div>

        <div class="space-y-2 pt-2">
          <div class="flex items-center justify-between">
            <label class="text-xs font-bold uppercase tracking-wider text-roast">Recipe Builder (Per Serving)</label>
            <button type="button" onclick="addRecipeRow()"
              class="text-xs font-semibold text-espresso bg-cream hover:bg-latte border border-latte px-2.5 py-1 rounded-lg transition">
              + Add Ingredient
            </button>
          </div>
          <div id="recipe-rows-container" class="space-y-2"></div>
        </div>
      </div>
      <div class="px-6 py-3.5 bg-cream/40 border-t border-latte flex justify-end gap-2">
        <button onclick="closeMenuModal()" class="px-4 py-2 rounded-xl text-xs font-semibold text-mocha hover:bg-latte/60 transition">Cancel</button>
        <button onclick="saveMenuItem()" class="px-5 py-2 rounded-xl bg-espresso hover:bg-roast text-white text-xs font-semibold transition">Save Menu Item</button>
      </div>
    </div>
  </div>

  <!-- MODAL: Add / Edit Raw Material -->
  <div id="material-modal" class="fixed inset-0 bg-espresso/60 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl border border-latte space-y-4">
      <div class="flex items-center justify-between">
        <h3 id="mat-modal-title" class="text-base font-bold text-espresso">Add Raw Material</h3>
        <button onclick="closeMaterialModal()" class="text-mocha hover:text-espresso text-xl leading-none">&times;</button>
      </div>
      <input type="hidden" id="edit-mat-id" />
      <div class="space-y-3">
        <div>
          <label class="block text-xs font-semibold text-espresso mb-1">Material Name *</label>
          <input id="edit-mat-name" type="text" placeholder="e.g., Almond Milk"
            class="w-full px-3 py-2 rounded-xl border border-latte text-sm focus:outline-none focus:ring-2 focus:ring-roast/30" />
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-espresso mb-1">Category *</label>
            <input id="edit-mat-category" list="mat-cat-datalist" type="text" placeholder="Dairy & Alternatives"
              class="w-full px-3 py-2 rounded-xl border border-latte text-sm focus:outline-none focus:ring-2 focus:ring-roast/30" />
            <datalist id="mat-cat-datalist"></datalist>
          </div>
          <div>
            <label class="block text-xs font-semibold text-espresso mb-1">Unit *</label>
            <input id="edit-mat-unit" type="text" placeholder="ml / gm / pcs"
              class="w-full px-3 py-2 rounded-xl border border-latte text-sm focus:outline-none focus:ring-2 focus:ring-roast/30" />
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-espresso mb-1">Notes</label>
          <input id="edit-mat-notes" type="text" placeholder="Optional reference notes"
            class="w-full px-3 py-2 rounded-xl border border-latte text-sm focus:outline-none focus:ring-2 focus:ring-roast/30" />
        </div>
      </div>
      <div class="flex justify-end gap-2 pt-1">
        <button onclick="closeMaterialModal()" class="px-4 py-2 rounded-xl text-xs font-semibold text-mocha hover:bg-cream transition">Cancel</button>
        <button onclick="saveMaterial()" class="px-5 py-2 rounded-xl bg-espresso hover:bg-roast text-white text-xs font-semibold transition">Save Material</button>
      </div>
    </div>
  </div>

  <!-- MODAL: Confirmation Dialog -->
  <div id="confirm-modal" class="fixed inset-0 bg-espresso/60 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-2xl border border-latte space-y-4">
      <h3 id="confirm-title" class="text-base font-bold text-espresso">Are you sure?</h3>
      <p id="confirm-message" class="text-xs text-mocha"></p>
      <div class="flex justify-end gap-2">
        <button onclick="closeConfirmModal()" class="px-4 py-2 rounded-xl text-xs font-semibold text-mocha hover:bg-cream transition">Cancel</button>
        <button id="confirm-ok-btn" class="px-4 py-2 rounded-xl bg-red-600 hover:bg-red-700 text-white text-xs font-semibold transition">Confirm</button>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = 'cafeops_state_v1';

    // Default Standardized Raw Materials Catalog
    const DEFAULT_MATERIALS = [
      { id: 'espresso', name: 'Espresso (Brewed)', category: 'Coffee & Tea', unit: 'ml', notes: '60 ml per double shot' },
      { id: 'cold_brew', name: 'Cold Brew Concentrate', category: 'Coffee & Tea', unit: 'ml', notes: 'Slow-steeped concentrate' },
      { id: 'coffee_beans', name: 'Filter Coffee Grounds', category: 'Coffee & Tea', unit: 'gm', notes: 'Manual brew medium-fine' },
      { id: 'matcha', name: 'Matcha Powder', category: 'Coffee & Tea', unit: 'gm', notes: 'Midpoint of 2.5–3 gm' },
      { id: 'hojicha', name: 'Hojicha Powder', category: 'Coffee & Tea', unit: 'gm', notes: 'Roasted green tea powder' },
      { id: 'ube', name: 'Ube Powder / Extract', category: 'Coffee & Tea', unit: 'gm', notes: 'Purple yam base' },
      { id: 'black_tea', name: 'Black Tea Decoction', category: 'Coffee & Tea', unit: 'ml', notes: 'Iced tea base' },
      { id: 'darjeeling_tea', name: 'First Flush Darjeeling Tea', category: 'Coffee & Tea', unit: 'gm', notes: 'Loose leaf' },
      { id: 'chamomile_tea', name: 'Chamomile Tea Leaves', category: 'Coffee & Tea', unit: 'gm', notes: 'Loose leaf herbal' },
      { id: 'milk', name: 'Regular Milk', category: 'Dairy & Alternatives', unit: 'ml', notes: 'Full cream / standard' },
      { id: 'milk_foam', name: 'Milk Foam (Extra)', category: 'Dairy & Alternatives', unit: 'ml', notes: 'Steamed/cold foam' },
      { id: 'whip_cream', name: 'Whipping Cream', category: 'Dairy & Alternatives', unit: 'ml', notes: 'Heavy/whipping cream' },
      { id: 'condensed_milk', name: 'Sweetened Condensed Milk', category: 'Dairy & Alternatives', unit: 'gm', notes: 'For Spanish & Vietnamese' },
      { id: 'coconut_milk', name: 'Coconut Milk', category: 'Dairy & Alternatives', unit: 'ml', notes: 'Plant milk' },
      { id: 'ice_cream', name: "Vanilla Ice Cream (Pabrai's)", category: 'Dairy & Alternatives', unit: 'gm', notes: 'Scoop portion' },
      { id: 'dark_choc', name: 'Callebaut 50% Dark Chocolate', category: 'Chocolate & Spreads', unit: 'gm', notes: 'Couverture callets' },
      { id: 'milk_choc', name: 'Callebaut Milk Chocolate', category: 'Chocolate & Spreads', unit: 'gm', notes: 'Light chocolate base' },
      { id: 'cocoa', name: 'Cocoa Powder', category: 'Chocolate & Spreads', unit: 'gm', notes: 'Dusting / mix' },
      { id: 'nutella', name: 'Nutella Spread', category: 'Chocolate & Spreads', unit: 'gm', notes: 'Hazelnut chocolate spread' },
      { id: 'biscoff_spread', name: 'Biscoff Spread', category: 'Chocolate & Spreads', unit: 'gm', notes: 'Caramelized biscuit spread' },
      { id: 'kitkat', name: 'Kit Kat Bar', category: 'Biscuits & Confectionery', unit: 'pcs', notes: 'Standard finger bar' },
      { id: 'butter_cookie', name: 'Butter Cookie', category: 'Biscuits & Confectionery', unit: 'pcs', notes: 'Garnish / Affogato' },
      { id: 'frappe_powder', name: 'Vanilla Frappe Powder', category: 'Powders & Dry Goods', unit: 'gm', notes: 'Blended base stabilizer' },
      { id: 'honey', name: 'Honey', category: 'Syrups & Crushes', unit: 'ml', notes: 'Natural sweetener' },
      { id: 'sugar_syrup', name: 'Simple Sugar Syrup', category: 'Syrups & Crushes', unit: 'ml', notes: '1:1 syrup' },
      { id: 'strawberry_crush', name: 'Strawberry Crush / Puree', category: 'Syrups & Crushes', unit: 'ml', notes: 'Fruit base' },
      { id: 'mango_crush', name: 'Mango Crush / Puree', category: 'Syrups & Crushes', unit: 'ml', notes: 'Fruit base' },
      { id: 'raspberry_syrup', name: 'Raspberry Syrup', category: 'Syrups & Crushes', unit: 'ml', notes: 'Flavor syrup' },
      { id: 'peach_syrup', name: 'Peach Syrup', category: 'Syrups & Crushes', unit: 'ml', notes: 'Iced tea syrup' },
      { id: 'lavender_syrup', name: 'Lavender Syrup', category: 'Syrups & Crushes', unit: 'ml', notes: 'Floral syrup' },
      { id: 'yuzu_syrup', name: 'Yuzu Syrup / Puree', category: 'Syrups & Crushes', unit: 'ml', notes: 'Citrus base' },
      { id: 'lemon_syrup', name: 'Lemon Tea Syrup / Juice', category: 'Syrups & Crushes', unit: 'ml', notes: 'Citrus base' },
      { id: 'orange_juice', name: 'Orange Juice', category: 'Juices & Mixers', unit: 'ml', notes: 'Chilled juice' },
      { id: 'cranberry_juice', name: 'Cranberry Juice', category: 'Juices & Mixers', unit: 'ml', notes: 'Chilled juice' },
      { id: 'coconut_water', name: 'Coconut Water', category: 'Juices & Mixers', unit: 'ml', notes: 'Tender coconut water' },
      { id: 'tonic_water', name: 'Tonic Water', category: 'Juices & Mixers', unit: 'ml', notes: 'Chilled mixer' },
      { id: 'soda_water', name: 'Soda Water', category: 'Juices & Mixers', unit: 'ml', notes: 'Sparkling water' },
      { id: 'water', name: 'Water (Hot/Cold)', category: 'Water & Ice', unit: 'ml', notes: 'Filtered RO water' },
      { id: 'ice', name: 'Ice Cubes', category: 'Water & Ice', unit: 'pcs', notes: 'Standard cafe cubes' },
      { id: 'fresh_mint', name: 'Fresh Mint Leaves', category: 'Produce & Garnishes', unit: 'pcs', notes: 'Leaves / sprig' },
      { id: 'fresh_basil', name: 'Fresh Basil Leaves', category: 'Produce & Garnishes', unit: 'pcs', notes: 'Leaves' },
      { id: 'fresh_lemon', name: 'Fresh Lemon / Lime Juice', category: 'Produce & Garnishes', unit: 'ml', notes: 'Freshly squeezed' },
      { id: 'fresh_ginger', name: 'Fresh Ginger', category: 'Produce & Garnishes', unit: 'gm', notes: 'Sliced / muddled' },
      { id: 'fresh_cucumber', name: 'Fresh Cucumber', category: 'Produce & Garnishes', unit: 'gm', notes: 'Sliced / muddled' },
      { id: 'orange_peel', name: 'Orange Peel / Slice', category: 'Produce & Garnishes', unit: 'pcs', notes: 'Garnish' },
      { id: 'whole_spices', name: 'Whole Spices (Clove/Anise/Cinn)', category: 'Spices & Seasoning', unit: 'gm', notes: 'Aromatic blend' },
      { id: 'sea_salt', name: 'Sea Salt', category: 'Spices & Seasoning', unit: 'gm', notes: 'Pinch ≈ 0.5 gm' },
      { id: 'jalapeno', name: 'Jalapeno / Chili Slice', category: 'Spices & Seasoning', unit: 'pcs', notes: 'For Picante' },
      { id: 'cheese_foam', name: 'Silky Cheese Foam (Prep Base)', category: 'Prep Bases / Foams', unit: 'ml', notes: 'See Prep Bases tab' },
      { id: 'biscoff_foam', name: 'Biscoff Milk Foam (Prep Base)', category: 'Prep Bases / Foams', unit: 'ml', notes: 'See Prep Bases tab' }
    ];

    // Default 78 Cafe Menu Items with complete recipes
    const DEFAULT_MENU = [
      // Espresso & Classics
      { id: 1, name: 'Espresso Doppio', category: 'Espresso & Classics', price: 130, recipe: { espresso: 60 } },
      { id: 2, name: 'Iced Americano', category: 'Espresso & Classics', price: 140, recipe: { espresso: 60, water: 140, ice: 4 } },
      { id: 3, name: 'Americano', category: 'Espresso & Classics', price: 140, recipe: { espresso: 60, water: 120 } },
      { id: 4, name: 'Cappuccino', category: 'Espresso & Classics', price: 150, recipe: { espresso: 60, milk: 60, milk_foam: 60, cocoa: 1 } },
      { id: 5, name: 'Latte', category: 'Espresso & Classics', price: 150, recipe: { espresso: 60, milk: 120 } },
      { id: 6, name: 'Macchiato', category: 'Espresso & Classics', price: 150, recipe: { espresso: 60, milk_foam: 15 } },
      { id: 7, name: 'Cortado', category: 'Espresso & Classics', price: 150, recipe: { espresso: 60, milk: 60 } },
      { id: 8, name: 'Breve', category: 'Espresso & Classics', price: 175, recipe: { espresso: 60, milk: 90, whip_cream: 30 } },
      { id: 9, name: 'Frappe', category: 'Espresso & Classics', price: 250, recipe: { espresso: 60, frappe_powder: 30, milk: 80, ice: 4, whip_cream: 20 } },
      { id: 10, name: 'Mocha', category: 'Espresso & Classics', price: 225, recipe: { espresso: 60, dark_choc: 30, cocoa: 2, milk: 120 } },
      { id: 11, name: 'Iced Mocha', category: 'Espresso & Classics', price: 225, recipe: { espresso: 60, dark_choc: 30, milk: 150, cocoa: 1 } },
      { id: 12, name: 'Spanish Latte', category: 'Espresso & Classics', price: 225, recipe: { espresso: 60, condensed_milk: 30, milk: 120 } },
      { id: 13, name: 'Iced Cappuccino', category: 'Espresso & Classics', price: 200, recipe: { espresso: 60, milk: 80, ice: 4, milk_foam: 30 } },
      { id: 14, name: 'Espresso Freddo', category: 'Espresso & Classics', price: 150, recipe: { espresso: 60, ice: 4 } },
      { id: 15, name: 'Aerocano', category: 'Espresso & Classics', price: 175, recipe: { espresso: 60, ice: 6 } },
      { id: 16, name: 'Alaskan Aerocano', category: 'Espresso & Classics', price: 200, recipe: { espresso: 60, water: 60, ice: 4, milk_foam: 30 } },
      { id: 17, name: 'Affogato', category: 'Espresso & Classics', price: 225, recipe: { espresso: 45, ice_cream: 100, butter_cookie: 1 } },
      { id: 18, name: 'Pantry Latte', category: 'Espresso & Classics', price: 200, recipe: { espresso: 60, honey: 20, milk: 120, whole_spices: 1 } },
      // Signature & Vietnamese
      { id: 19, name: 'Orange Espresso Spritz', category: 'Signature & Vietnamese', price: 250, recipe: { espresso: 60, orange_juice: 100, soda_water: 60, ice: 4, orange_peel: 1 } },
      { id: 20, name: 'Cranberry Espresso Spritz', category: 'Signature & Vietnamese', price: 250, recipe: { espresso: 60, cranberry_juice: 100, soda_water: 60, ice: 4 } },
      { id: 21, name: 'Espresso Mai Tai', category: 'Signature & Vietnamese', price: 275, recipe: { espresso: 60, orange_juice: 60, fresh_lemon: 15, sugar_syrup: 15, ice: 4 } },
      { id: 22, name: 'Espresso Margarita', category: 'Signature & Vietnamese', price: 275, recipe: { espresso: 60, fresh_lemon: 20, sugar_syrup: 15, sea_salt: 0.5, ice: 4 } },
      { id: 23, name: 'Espresso Picante', category: 'Signature & Vietnamese', price: 275, recipe: { espresso: 60, fresh_lemon: 15, honey: 15, jalapeno: 2, ice: 4 } },
      { id: 24, name: 'Basil Smash', category: 'Signature & Vietnamese', price: 275, recipe: { espresso: 60, fresh_basil: 6, fresh_lemon: 15, sugar_syrup: 15, ice: 4 } },
      { id: 25, name: 'Espresso Tonic', category: 'Signature & Vietnamese', price: 225, recipe: { espresso: 60, tonic_water: 150, ice: 4, orange_peel: 1 } },
      { id: 26, name: 'Yuzu Lime Coffee', category: 'Signature & Vietnamese', price: 250, recipe: { espresso: 60, yuzu_syrup: 25, soda_water: 120, fresh_lemon: 10, ice: 4 } },
      { id: 27, name: 'Frozen Coconutty', category: 'Signature & Vietnamese', price: 250, recipe: { espresso: 60, coconut_milk: 100, condensed_milk: 20, ice: 5 } },
      { id: 28, name: 'Coconut Espresso', category: 'Signature & Vietnamese', price: 250, recipe: { espresso: 60, coconut_water: 140, ice: 4 } },
      { id: 29, name: 'Vietnamese Hot', category: 'Signature & Vietnamese', price: 225, recipe: { espresso: 60, condensed_milk: 35, water: 60 } },
      { id: 30, name: 'Vietnamese Cold', category: 'Signature & Vietnamese', price: 225, recipe: { espresso: 60, condensed_milk: 35, ice: 5 } },
      { id: 31, name: 'Salt Cream Coffee*', category: 'Signature & Vietnamese', price: 225, recipe: { espresso: 60, condensed_milk: 25, milk: 60, cheese_foam: 50, ice: 4 } },
      // Matcha, Ube & Specialty
      { id: 32, name: 'Coconut Matcha', category: 'Matcha, Ube & Specialty', price: 250, recipe: { matcha: 2.75, water: 40, coconut_water: 140, ice: 4 } },
      { id: 33, name: 'Coconut Matcha Cream', category: 'Matcha, Ube & Specialty', price: 250, recipe: { matcha: 2.75, water: 40, coconut_milk: 100, whip_cream: 30, ice: 4 } },
      { id: 34, name: 'Matcha Latte Iced', category: 'Matcha, Ube & Specialty', price: 225, recipe: { matcha: 2.75, water: 40, milk: 140, sugar_syrup: 10, ice: 4 } },
      { id: 35, name: 'Strawberry Matcha Latte', category: 'Matcha, Ube & Specialty', price: 250, recipe: { matcha: 2.75, water: 40, strawberry_crush: 30, milk: 120, ice: 4 } },
      { id: 36, name: 'Dirty Matcha Iced', category: 'Matcha, Ube & Specialty', price: 250, recipe: { matcha: 2.75, espresso: 30, water: 40, milk: 130, ice: 4 } },
      { id: 37, name: 'Matcha Latte Hot', category: 'Matcha, Ube & Specialty', price: 200, recipe: { matcha: 2.75, water: 40, milk: 150 } },
      { id: 38, name: 'Coconut Mango Matcha', category: 'Matcha, Ube & Specialty', price: 250, recipe: { matcha: 2.75, water: 40, mango_crush: 30, coconut_milk: 110, ice: 4 } },
      { id: 39, name: 'Matcha Ube', category: 'Matcha, Ube & Specialty', price: 250, recipe: { matcha: 2.75, ube: 15, milk: 130, water: 40, ice: 4 } },
      { id: 40, name: 'Hojicha Matcha', category: 'Matcha, Ube & Specialty', price: 250, recipe: { hojicha: 2.5, matcha: 1.5, water: 40, milk: 130, ice: 4 } },
      { id: 41, name: 'Ube', category: 'Matcha, Ube & Specialty', price: 250, recipe: { ube: 20, milk: 150, water: 30, ice: 4 } },
      { id: 42, name: 'Hojicha', category: 'Matcha, Ube & Specialty', price: 250, recipe: { hojicha: 3, water: 40, milk: 150, ice: 4 } },
      { id: 43, name: 'Iced Strawberry', category: 'Matcha, Ube & Specialty', price: 250, recipe: { strawberry_crush: 40, milk: 150, ice: 4 } },
      { id: 44, name: 'Sea Salt Iced Mocha', category: 'Matcha, Ube & Specialty', price: 250, recipe: { espresso: 60, dark_choc: 30, milk: 120, cheese_foam: 50, sea_salt: 0.5, ice: 4 } },
      { id: 45, name: 'Raspberry Espresso', category: 'Matcha, Ube & Specialty', price: 250, recipe: { espresso: 60, raspberry_syrup: 25, milk: 120, ice: 4 } },
      { id: 46, name: 'Biscoff Latte', category: 'Matcha, Ube & Specialty', price: 250, recipe: { espresso: 60, milk: 110, biscoff_foam: 60, biscoff_spread: 15, ice: 4 } },
      // Cold Brew & Manual Brew
      { id: 47, name: 'Classic Cold Brew (2 Types)', category: 'Cold Brew & Manual Brew', price: 200, recipe: { cold_brew: 120, water: 60, ice: 4 } },
      { id: 48, name: 'Orange Cold Brew', category: 'Cold Brew & Manual Brew', price: 200, recipe: { cold_brew: 100, orange_juice: 90, ice: 4, orange_peel: 1 } },
      { id: 49, name: 'Cranberry Cold Brew', category: 'Cold Brew & Manual Brew', price: 200, recipe: { cold_brew: 100, cranberry_juice: 90, ice: 4 } },
      { id: 50, name: 'AeroPress', category: 'Cold Brew & Manual Brew', price: 200, recipe: { coffee_beans: 15, water: 220 } },
      { id: 51, name: 'Hario Switch', category: 'Cold Brew & Manual Brew', price: 200, recipe: { coffee_beans: 15, water: 240 } },
      { id: 52, name: 'V-60', category: 'Cold Brew & Manual Brew', price: 200, recipe: { coffee_beans: 15, water: 250 } },
      { id: 53, name: 'French Press', category: 'Cold Brew & Manual Brew', price: 200, recipe: { coffee_beans: 18, water: 280 } },
      // Hot & Cold Chocolate
      { id: 54, name: 'Hot Chocolate Bold', category: 'Hot & Cold Chocolate', price: 300, recipe: { dark_choc: 50, milk: 180, cocoa: 2 } },
      { id: 55, name: 'Cold Chocolate Bold', category: 'Hot & Cold Chocolate', price: 300, recipe: { dark_choc: 50, milk: 160, ice: 4, cocoa: 2 } },
      { id: 56, name: 'Hot Chocolate Light', category: 'Hot & Cold Chocolate', price: 300, recipe: { milk_choc: 50, milk: 180, cocoa: 1 } },
      { id: 57, name: 'Sea Salt Hot Chocolate', category: 'Hot & Cold Chocolate', price: 300, recipe: { dark_choc: 50, milk: 180, sea_salt: 0.5, whip_cream: 20 } },
      // Iced & Hot Teas
      { id: 58, name: 'Lemon Iced Tea', category: 'Iced & Hot Teas', price: 185, recipe: { black_tea: 120, lemon_syrup: 25, water: 60, ice: 4 } },
      { id: 59, name: 'Lemon Iced Tea Cheesy', category: 'Iced & Hot Teas', price: 225, recipe: { black_tea: 110, lemon_syrup: 25, cheese_foam: 60, ice: 4 } },
      { id: 60, name: 'Peach Iced Tea', category: 'Iced & Hot Teas', price: 185, recipe: { black_tea: 120, peach_syrup: 25, water: 60, ice: 4 } },
      { id: 61, name: 'Peach Iced Tea Cheesy', category: 'Iced & Hot Teas', price: 225, recipe: { black_tea: 110, peach_syrup: 25, cheese_foam: 60, ice: 4 } },
      { id: 62, name: 'Raspberry Iced Tea', category: 'Iced & Hot Teas', price: 185, recipe: { black_tea: 120, raspberry_syrup: 25, water: 60, ice: 4 } },
      { id: 63, name: 'Raspberry Iced Tea Cheesy', category: 'Iced & Hot Teas', price: 225, recipe: { black_tea: 110, raspberry_syrup: 25, cheese_foam: 60, ice: 4 } },
      { id: 64, name: 'Mango Iced Tea', category: 'Iced & Hot Teas', price: 185, recipe: { black_tea: 120, mango_crush: 25, water: 60, ice: 4 } },
      { id: 65, name: 'Mango Iced Tea Cheesy', category: 'Iced & Hot Teas', price: 225, recipe: { black_tea: 110, mango_crush: 25, cheese_foam: 60, ice: 4 } },
      { id: 66, name: 'Lavender Iced Tea', category: 'Iced & Hot Teas', price: 185, recipe: { black_tea: 120, lavender_syrup: 25, water: 60, ice: 4 } },
      { id: 67, name: 'Lavender Iced Tea Cheesy', category: 'Iced & Hot Teas', price: 225, recipe: { black_tea: 110, lavender_syrup: 25, cheese_foam: 60, ice: 4 } },
      { id: 68, name: 'Orange Mint Tea', category: 'Iced & Hot Teas', price: 175, recipe: { orange_peel: 1, fresh_mint: 6, water: 220, honey: 10 } },
      { id: 69, name: 'Clove, Star Anise & Cinnamon Tea', category: 'Iced & Hot Teas', price: 175, recipe: { whole_spices: 3, water: 220, honey: 10 } },
      { id: 70, name: 'Chamomile Tea', category: 'Iced & Hot Teas', price: 175, recipe: { chamomile_tea: 3, water: 220 } },
      { id: 71, name: 'Lemon & Ginger Tea', category: 'Iced & Hot Teas', price: 175, recipe: { fresh_lemon: 15, fresh_ginger: 10, honey: 15, water: 220 } },
      { id: 72, name: 'First Flush Darjeeling Tea', category: 'Iced & Hot Teas', price: 175, recipe: { darjeeling_tea: 3, water: 220 } },
      // Shakes & Mocktails
      { id: 73, name: 'Vanilla Shake', category: 'Shakes & Mocktails', price: 350, recipe: { ice_cream: 150, milk: 120, frappe_powder: 20, whip_cream: 20 } },
      { id: 74, name: 'Kit Kat Shake', category: 'Shakes & Mocktails', price: 350, recipe: { kitkat: 2, ice_cream: 120, milk: 120, dark_choc: 20, whip_cream: 20 } },
      { id: 75, name: 'Nutella Shake', category: 'Shakes & Mocktails', price: 350, recipe: { nutella: 40, ice_cream: 120, milk: 120, whip_cream: 20 } },
      { id: 76, name: 'Mint Mojito', category: 'Shakes & Mocktails', price: 185, recipe: { fresh_mint: 10, fresh_lemon: 20, sugar_syrup: 20, soda_water: 160, ice: 5 } },
      { id: 77, name: 'Yuzu Fresh Lime', category: 'Shakes & Mocktails', price: 185, recipe: { yuzu_syrup: 25, fresh_lemon: 15, soda_water: 160, ice: 5 } },
      { id: 78, name: 'Cucumber Mint', category: 'Shakes & Mocktails', price: 185, recipe: { fresh_cucumber: 30, fresh_mint: 8, fresh_lemon: 15, sugar_syrup: 15, soda_water: 150, ice: 5 } }
    ];

    const PREP_RECIPES = {
      cheese_foam: {
        title: 'Silky Cheese Foam',
        subtitle: 'Used in Cheesy Iced Teas, Salt Cream Coffee*, Sea Salt Iced Mocha',
        ingredients: [
          { name: 'Cream Cheese', qty: 300, unit: 'ml' },
          { name: 'Fresh Cream', qty: 110, unit: 'ml' },
          { name: 'Regular Milk', qty: 50, unit: 'ml' },
          { name: 'Agar-Agar Powder', qty: 2, unit: 'gm' },
          { name: 'Vanilla Essence', qty: 2, unit: 'drops' },
          { name: 'Icing Sugar', qty: 90, unit: 'gm' },
          { name: 'White Salt', qty: 4, unit: 'gm' }
        ]
      },
      biscoff_foam: {
        title: 'Biscoff Milk Foam',
        subtitle: 'Used in Biscoff Latte',
        ingredients: [
          { name: 'Milk Warm', qty: 100, unit: 'ml' },
          { name: 'Biscoff Spread', qty: 100, unit: 'gm' },
          { name: 'Cold Milk', qty: 150, unit: 'ml' },
          { name: 'Fresh Cream', qty: 60, unit: 'ml' },
          { name: 'Salt', qty: 0.5, unit: 'gm' }
        ]
      }
    };

    const DEFAULT_SETTINGS = {
      currency: '₹',
      adminPassword: 'admin123',
      cheeseYield: 556,
      biscoffYield: 410
    };

    // App State
    let state = {
      materials: [],
      menu: [],
      sales: {}, // { [menuId]: qty }
      settings: { ...DEFAULT_SETTINGS }
    };
    let isAdminUnlocked = false;
    let pendingAdminTab = null;
    let activeTab = 'sales';
    let confirmCallback = null;

    // Load / Save localStorage
    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          state.materials = Array.isArray(parsed.materials) && parsed.materials.length ? parsed.materials : structuredClone(DEFAULT_MATERIALS);
          state.menu = Array.isArray(parsed.menu) && parsed.menu.length ? parsed.menu : structuredClone(DEFAULT_MENU);
          state.sales = parsed.sales || {};
          state.settings = { ...DEFAULT_SETTINGS, ...(parsed.settings || {}) };
          return;
        }
      } catch (e) { console.error('Failed to load state', e); }
      state.materials = structuredClone(DEFAULT_MATERIALS);
      state.menu = structuredClone(DEFAULT_MENU);
      state.sales = {};
      state.settings = { ...DEFAULT_SETTINGS };
    }

    function saveState() {
      try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }
      catch (e) { console.error('Failed to save state', e); }
    }

    // Toast notification
    function showToast(message, type = 'success') {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      const colors = type === 'error'
        ? 'bg-red-700 text-white border-red-800'
        : type === 'info'
          ? 'bg-roast text-cream border-espresso'
          : 'bg-espresso text-cream border-roast';
      el.className = `${colors} px-4 py-2.5 rounded-xl shadow-lg border text-xs font-semibold flex items-center justify-between gap-3 pointer-events-auto transition-all duration-300`;
      el.innerHTML = `<span>${escapeHtml(message)}</span>`;
      container.appendChild(el);
      setTimeout(() => { el.style.opacity = '0'; setTimeout(() => el.remove(), 300); }, 2600);
    }

    function escapeHtml(str) {
      return String(str ?? '').replace(/[&<>"']/g, s => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[s]));
    }

    function formatQty(num) {
      const n = Number(num) || 0;
      return Number.isInteger(n) ? n.toLocaleString('en-IN') : parseFloat(n.toFixed(2)).toLocaleString('en-IN');
    }

    // Confirm Modal
    function openConfirm(title, message, onOk) {
      document.getElementById('confirm-title').textContent = title;
      document.getElementById('confirm-message').textContent = message;
      confirmCallback = onOk;
      document.getElementById('confirm-modal').classList.remove('hidden');
      document.getElementById('confirm-modal').classList.add('flex');
    }
    function closeConfirmModal() {
      document.getElementById('confirm-modal').classList.add('hidden');
      document.getElementById('confirm-modal').classList.remove('flex');
      confirmCallback = null;
    }
    document.getElementById('confirm-ok-btn').addEventListener('click', () => {
      if (confirmCallback) confirmCallback();
      closeConfirmModal();
    });

    // Admin Auth
    function updateAdminUI() {
      const btnText = document.getElementById('admin-status-text');
      const btnIcon = document.getElementById('admin-status-icon');
      const lockBadges = document.querySelectorAll('.lock-badge');
      if (isAdminUnlocked) {
        btnText.textContent = 'Lock Admin';
        btnIcon.innerHTML = `<svg class="w-3.5 h-3.5 text-emerald-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8 11V7a4 4 0 118 0m-4 8v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2z"/></svg>`;
        lockBadges.forEach(b => b.innerHTML = '');
      } else {
        btnText.textContent = 'Admin Locked';
        btnIcon.innerHTML = `<svg class="w-3.5 h-3.5 text-amber-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/></svg>`;
        lockBadges.forEach(b => b.innerHTML = `<svg class="w-3 h-3 text-amber-300/90" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/></svg>`);
      }
    }

    function handleAdminHeaderClick() {
      if (isAdminUnlocked) {
        isAdminUnlocked = false;
        updateAdminUI();
        showToast('Admin locked', 'info');
        if (activeTab === 'menu' || activeTab === 'settings') switchTab('sales');
      } else {
        pendingAdminTab = null;
        openLoginModal();
      }
    }

    function openLoginModal() {
      document.getElementById('login-password-input').value = '';
      document.getElementById('login-error').classList.add('hidden');
      document.getElementById('login-modal').classList.remove('hidden');
      document.getElementById('login-modal').classList.add('flex');
      setTimeout(() => document.getElementById('login-password-input').focus(), 50);
    }
    function closeLoginModal() {
      document.getElementById('login-modal').classList.add('hidden');
      document.getElementById('login-modal').classList.remove('flex');
    }
    function submitLogin() {
      const val = document.getElementById('login-password-input').value;
      if (val === state.settings.adminPassword) {
        isAdminUnlocked = true;
        updateAdminUI();
        closeLoginModal();
        showToast('Admin unlocked!');
        if (pendingAdminTab) {
          switchTab(pendingAdminTab);
          pendingAdminTab = null;
        }
      } else {
        document.getElementById('login-error').classList.remove('hidden');
      }
    }

    // Tab Navigation
    function switchTab(tabId) {
      if ((tabId === 'menu' || tabId === 'settings') && !isAdminUnlocked) {
        pendingAdminTab = tabId;
        openLoginModal();
        return;
      }
      activeTab = tabId;
      document.querySelectorAll('.tab-panel').forEach(p => p.classList.add('hidden'));
      document.getElementById(`tab-${tabId}`).classList.remove('hidden');

      document.querySelectorAll('.tab-btn').forEach(btn => {
        if (btn.dataset.tab === tabId) {
          btn.classList.add('border-amber-300', 'text-white', 'bg-roast/50');
          btn.classList.remove('border-transparent', 'text-latte/75');
        } else {
          btn.classList.remove('border-amber-300', 'text-white', 'bg-roast/50');
          btn.classList.add('border-transparent', 'text-latte/75');
        }
      });

      if (tabId === 'sales') { renderSalesTable(); renderConsumptionTable(); }
      if (tabId === 'preps') { renderPrepBases(); }
      if (tabId === 'menu') { populateCategoryFilters(); renderAdminMenuTable(); }
      if (tabId === 'settings') { loadSettingsInputs(); renderAdminMaterialsTable(); }
    }

    // Populate Dropdowns
    function populateCategoryFilters() {
      const menuCats = [...new Set(state.menu.map(m => m.category))].sort();
      ['sales-category-filter', 'admin-menu-cat'].forEach(id => {
        const sel = document.getElementById(id);
        if (!sel) return;
        const curr = sel.value;
        sel.innerHTML = `<option value="ALL">All Categories</option>` + menuCats.map(c => `<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`).join('');
        if ([...sel.options].some(o => o.value === curr)) sel.value = curr;
      });
      const dl = document.getElementById('category-datalist');
      if (dl) dl.innerHTML = menuCats.map(c => `<option value="${escapeHtml(c)}">`).join('');

      const matCats = [...new Set(state.materials.map(m => m.category))].sort();
      const consSel = document.getElementById('cons-category-filter');
      if (consSel) {
        const curr = consSel.value;
        consSel.innerHTML = `<option value="ALL">All Ingredient Groups</option>` + matCats.map(c => `<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`).join('');
        if ([...consSel.options].some(o => o.value === curr)) consSel.value = curr;
      }
      const matDl = document.getElementById('mat-cat-datalist');
      if (matDl) matDl.innerHTML = matCats.map(c => `<option value="${escapeHtml(c)}">`).join('');
    }

    // Calculations
    function calculateConsumption() {
      const totals = {};
      state.materials.forEach(m => { totals[m.id] = 0; });
      let totalItems = 0;
      let totalRevenue = 0;

      state.menu.forEach(item => {
        const qty = Number(state.sales[item.id] || 0);
        if (qty > 0) {
          totalItems += qty;
          totalRevenue += qty * Number(item.price || 0);
          Object.entries(item.recipe || {}).forEach(([matId, perServing]) => {
            if (totals[matId] === undefined) totals[matId] = 0;
            totals[matId] += qty * Number(perServing || 0);
          });
        }
      });

      const activeMaterials = Object.values(totals).filter(v => v > 0).length;
      return { totals, totalItems, totalRevenue, activeMaterials };
    }

    function updateKPIs() {
      const { totalItems, totalRevenue, activeMaterials } = calculateConsumption();
      const cur = state.settings.currency || '₹';
      document.getElementById('kpi-total-items').textContent = totalItems.toLocaleString('en-IN');
      document.getElementById('kpi-menu-count').textContent = state.menu.length;
      document.getElementById('kpi-total-revenue').textContent = `${cur}${totalRevenue.toLocaleString('en-IN')}`;
      document.getElementById('kpi-active-materials').textContent = activeMaterials;
    }

    // Render Daily Sales Table
    function renderSalesTable() {
      const tbody = document.getElementById('sales-table-body');
      const search = (document.getElementById('sales-search').value || '').toLowerCase();
      const cat = document.getElementById('sales-category-filter').value;
      const cur = state.settings.currency || '₹';

      const filtered = state.menu.filter(m =>
        (cat === 'ALL' || m.category === cat) &&
        (m.name.toLowerCase().includes(search) || m.category.toLowerCase().includes(search))
      );

      if (!filtered.length) {
        tbody.innerHTML = `<tr><td colspan="5" class="px-4 py-8 text-center text-xs text-mocha">No menu items match your search.</td></tr>`;
        updateKPIs();
        return;
      }

      tbody.innerHTML = filtered.map((item, idx) => {
        const qty = Number(state.sales[item.id] || 0);
        const rev = qty * item.price;
        return `
          <tr class="hover:bg-cream/40 transition ${qty > 0 ? 'bg-amber-50/40' : ''}">
            <td class="px-3 py-2 text-center text-xs text-mocha">${idx + 1}</td>
            <td class="px-3 py-2">
              <div class="font-semibold text-espresso text-xs sm:text-sm">${escapeHtml(item.name)}</div>
              <div class="text-[10px] text-mocha/80">${escapeHtml(item.category)}</div>
            </td>
            <td class="px-3 py-2 text-right text-xs font-medium text-roast">${cur}${item.price}</td>
            <td class="px-2 py-2 bg-amber-50/70">
              <div class="flex items-center justify-center gap-1">
                <button onclick="stepQty(${item.id}, -1)" class="w-6 h-6 rounded-lg bg-white border border-amber-300 text-espresso font-bold text-xs hover:bg-amber-100 transition">−</button>
                <input type="number" min="0" value="${qty === 0 ? '' : qty}" placeholder="0"
                  oninput="setQty(${item.id}, this.value)"
                  class="w-12 text-center py-1 rounded-lg bg-amber-100/80 border border-amber-300 text-espresso font-bold text-xs focus:outline-none focus:ring-2 focus:ring-amber-400" />
                <button onclick="stepQty(${item.id}, 1)" class="w-6 h-6 rounded-lg bg-white border border-amber-300 text-espresso font-bold text-xs hover:bg-amber-100 transition">+</button>
              </div>
            </td>
            <td class="px-3 py-2 text-right text-xs font-bold ${rev > 0 ? 'text-espresso' : 'text-mocha/40'}">${cur}${rev.toLocaleString('en-IN')}</td>
          </tr>
        `;
      }).join('');
      updateKPIs();
    }

    function setQty(id, val) {
      const n = Math.max(0, parseInt(val, 10) || 0);
      if (n === 0) delete state.sales[id];
      else state.sales[id] = n;
      saveState();
      updateKPIs();
      renderConsumptionTable();
      // Update revenue cell inline without losing input focus
      renderSalesTableRevenueInline(id);
    }
    function renderSalesTableRevenueInline(id) {
      const item = state.menu.find(m => m.id === id);
      if (!item) return;
      renderSalesTable();
    }
    function stepQty(id, delta) {
      const next = Math.max(0, (Number(state.sales[id] || 0)) + delta);
      if (next === 0) delete state.sales[id];
      else state.sales[id] = next;
      saveState();
      renderSalesTable();
      renderConsumptionTable();
    }

    function confirmClearQuantities() {
      openConfirm('Clear All Quantities', 'This will reset all daily sell quantities back to 0. Your menu and settings will remain intact.', () => {
        state.sales = {};
        saveState();
        renderSalesTable();
        renderConsumptionTable();
        showToast('All daily quantities cleared');
      });
    }

    // Render Raw Material Consumption Table
    function renderConsumptionTable() {
      const tbody = document.getElementById('consumption-table-body');
      const search = (document.getElementById('cons-search').value || '').toLowerCase();
      const cat = document.getElementById('cons-category-filter').value;
      const onlyUsed = document.getElementById('only-used-toggle').checked;
      const { totals } = calculateConsumption();

      const filtered = state.materials.filter(m => {
        const qty = totals[m.id] || 0;
        if (onlyUsed && qty <= 0) return false;
        if (cat !== 'ALL' && m.category !== cat) return false;
        if (search && !m.name.toLowerCase().includes(search) && !m.category.toLowerCase().includes(search)) return false;
        return true;
      });

      if (!filtered.length) {
        tbody.innerHTML = `<tr><td colspan="3" class="px-4 py-8 text-center text-xs text-mocha">${onlyUsed ? 'No active raw materials yet. Enter daily sales quantities to see consumption.' : 'No ingredients found.'}</td></tr>`;
        return;
      }

      tbody.innerHTML = filtered.map(m => {
        const qty = totals[m.id] || 0;
        const active = qty > 0;
        return `
          <tr class="${active ? 'bg-amber-50/60 font-medium' : 'opacity-65'} hover:bg-cream/40 transition">
            <td class="px-3 py-2">
              <div class="${active ? 'text-espresso font-semibold' : 'text-roast'}">${escapeHtml(m.name)}</div>
              <div class="text-[10px] text-mocha/80">${escapeHtml(m.category)}${m.notes ? ' • ' + escapeHtml(m.notes) : ''}</div>
            </td>
            <td class="px-3 py-2 text-right font-bold ${active ? 'text-espresso' : 'text-mocha/50'}">${formatQty(qty)}</td>
            <td class="px-3 py-2 text-center text-[10px] uppercase text-mocha font-semibold">${escapeHtml(m.unit)}</td>
          </tr>
        `;
      }).join('');
    }

    // Export CSV
    function exportConsumptionCSV() {
      const { totals } = calculateConsumption();
      const rows = [['Raw Material', 'Category', 'Total Daily Consumption', 'Unit', 'Notes']];
      state.materials.forEach(m => {
        const qty = totals[m.id] || 0;
        rows.push([m.name, m.category, qty, m.unit, m.notes || '']);
      });
      const csv = rows.map(r => r.map(v => `"${String(v).replace(/"/g, '""')}"`).join(',')).join('\n');
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = `CafeOps_Daily_Consumption_${new Date().toISOString().slice(0, 10)}.csv`;
      a.click();
      showToast('Exported consumption CSV');
    }

    // Render Prep Bases Breakdown
    function renderPrepBases() {
      const { totals } = calculateConsumption();
      const container = document.getElementById('prep-bases-container');
      const cards = [
        { key: 'cheese_foam', requiredMl: totals.cheese_foam || 0, batchYield: Number(state.settings.cheeseYield) || 556 },
        { key: 'biscoff_foam', requiredMl: totals.biscoff_foam || 0, batchYield: Number(state.settings.biscoffYield) || 410 }
      ];

      container.innerHTML = cards.map(c => {
        const info = PREP_RECIPES[c.key];
        const ratio = c.batchYield > 0 ? c.requiredMl / c.batchYield : 0;
        const suggestedBatches = c.requiredMl > 0 ? Math.ceil(ratio) : 0;
        return `
          <div class="bg-white rounded-2xl border border-latte shadow-sm overflow-hidden">
            <div class="p-4 bg-espresso text-cream flex items-center justify-between gap-3">
              <div>
                <h3 class="text-base font-bold">${escapeHtml(info.title)}</h3>
                <p class="text-[11px] text-latte/80 mt-0.5">${escapeHtml(info.subtitle)}</p>
              </div>
              <div class="text-right">
                <div class="text-[10px] uppercase tracking-wider text-amber-200">Required Today</div>
                <div class="text-xl font-extrabold">${formatQty(c.requiredMl)} ml</div>
              </div>
            </div>
            <div class="p-4 bg-cream/50 border-b border-latte grid grid-cols-3 gap-2 text-center">
              <div class="bg-white rounded-xl p-2 border border-latte">
                <div class="text-[10px] text-mocha">Batch Yield</div>
                <div class="text-sm font-bold text-espresso">${c.batchYield} ml</div>
              </div>
              <div class="bg-white rounded-xl p-2 border border-latte">
                <div class="text-[10px] text-mocha">Scale Factor</div>
                <div class="text-sm font-bold text-espresso">${ratio.toFixed(2)}×</div>
              </div>
              <div class="bg-amber-50 rounded-xl p-2 border border-amber-300">
                <div class="text-[10px] text-amber-900">Batches to Prep</div>
                <div class="text-sm font-extrabold text-espresso">${suggestedBatches}</div>
              </div>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead class="bg-roast text-cream text-[10px] uppercase tracking-wider">
                  <tr>
                    <th class="px-4 py-2">Ingredient</th>
                    <th class="px-4 py-2 text-right">1 Batch</th>
                    <th class="px-4 py-2 text-right">Scaled Today</th>
                    <th class="px-4 py-2 text-center">Unit</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-latte/60">
                  ${info.ingredients.map(ing => `
                    <tr class="hover:bg-cream/30">
                      <td class="px-4 py-2 font-medium text-espresso">${escapeHtml(ing.name)}</td>
                      <td class="px-4 py-2 text-right text-mocha">${formatQty(ing.qty)}</td>
                      <td class="px-4 py-2 text-right font-bold ${ratio > 0 ? 'text-espresso' : 'text-mocha/40'}">${formatQty(ing.qty * ratio)}</td>
                      <td class="px-4 py-2 text-center uppercase text-[10px] text-mocha">${escapeHtml(ing.unit)}</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          </div>
        `;
      }).join('');
    }

    // ADMIN: Menu Manager
    function renderAdminMenuTable() {
      const tbody = document.getElementById('admin-menu-tbody');
      const search = (document.getElementById('admin-menu-search').value || '').toLowerCase();
      const cat = document.getElementById('admin-menu-cat').value;
      const cur = state.settings.currency || '₹';

      const filtered = state.menu.filter(m =>
        (cat === 'ALL' || m.category === cat) &&
        (m.name.toLowerCase().includes(search) || m.category.toLowerCase().includes(search))
      );

      tbody.innerHTML = filtered.map((m, idx) => `
        <tr class="hover:bg-cream/40 transition">
          <td class="px-4 py-2.5 text-xs text-mocha">${idx + 1}</td>
          <td class="px-4 py-2.5 font-semibold text-espresso">${escapeHtml(m.name)}</td>
          <td class="px-4 py-2.5 text-xs"><span class="px-2 py-0.5 rounded-full bg-cream border border-latte text-roast">${escapeHtml(m.category)}</span></td>
          <td class="px-4 py-2.5 text-right font-bold text-espresso">${cur}${m.price}</td>
          <td class="px-4 py-2.5 text-xs text-mocha">${Object.keys(m.recipe || {}).length} ingredients</td>
          <td class="px-4 py-2.5 text-right space-x-1">
            <button onclick="openMenuModal(${m.id})" class="px-2.5 py-1 rounded-lg bg-cream hover:bg-latte border border-latte text-espresso text-xs font-semibold transition">Edit</button>
            <button onclick="deleteMenuItem(${m.id})" class="px-2.5 py-1 rounded-lg bg-red-50 hover:bg-red-100 border border-red-200 text-red-700 text-xs font-semibold transition">Delete</button>
          </td>
        </tr>
      `).join('');
    }

    function openMenuModal(id = null) {
      populateCategoryFilters();
      const modal = document.getElementById('menu-modal');
      const rows = document.getElementById('recipe-rows-container');
      rows.innerHTML = '';

      if (id !== null) {
        const item = state.menu.find(m => m.id === id);
        if (!item) return;
        document.getElementById('menu-modal-title').textContent = 'Edit Menu Item';
        document.getElementById('edit-menu-id').value = item.id;
        document.getElementById('edit-menu-name').value = item.name;
        document.getElementById('edit-menu-price').value = item.price;
        document.getElementById('edit-menu-category').value = item.category;
        const entries = Object.entries(item.recipe || {});
        if (entries.length) entries.forEach(([matId, qty]) => addRecipeRow(matId, qty));
        else addRecipeRow();
      } else {
        document.getElementById('menu-modal-title').textContent = 'Add New Menu Item';
        document.getElementById('edit-menu-id').value = '';
        document.getElementById('edit-menu-name').value = '';
        document.getElementById('edit-menu-price').value = '';
        document.getElementById('edit-menu-category').value = '';
        addRecipeRow();
      }
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeMenuModal() {
      document.getElementById('menu-modal').classList.add('hidden');
      document.getElementById('menu-modal').classList.remove('flex');
    }

    function addRecipeRow(selectedId = '', qty = '') {
      const container = document.getElementById('recipe-rows-container');
      const row = document.createElement('div');
      row.className = 'flex items-center gap-2 recipe-row';
      const opts = state.materials.map(m => `<option value="${escapeHtml(m.id)}" ${m.id === selectedId ? 'selected' : ''}>${escapeHtml(m.name)} (${escapeHtml(m.unit)})</option>`).join('');
      row.innerHTML = `
        <select class="flex-1 px-3 py-2 rounded-xl border border-latte text-xs bg-white focus:outline-none focus:ring-2 focus:ring-roast/30 mat-select">
          <option value="">-- Select Raw Material --</option>
          ${opts}
        </select>
        <input type="number" step="0.01" min="0" value="${qty}" placeholder="Qty"
          class="w-24 px-3 py-2 rounded-xl border border-latte text-xs text-right focus:outline-none focus:ring-2 focus:ring-roast/30 mat-qty" />
        <button type="button" onclick="this.parentElement.remove()" class="p-2 rounded-xl text-red-600 hover:bg-red-50 transition">&times;</button>
      `;
      container.appendChild(row);
    }

    function saveMenuItem() {
      const idStr = document.getElementById('edit-menu-id').value;
      const name = document.getElementById('edit-menu-name').value.trim();
      const price = parseFloat(document.getElementById('edit-menu-price').value);
      const category = document.getElementById('edit-menu-category').value.trim();

      if (!name || !category || isNaN(price) || price < 0) {
        showToast('Please enter valid name, category, and price', 'error');
        return;
      }

      const recipe = {};
      document.querySelectorAll('#recipe-rows-container .recipe-row').forEach(row => {
        const matId = row.querySelector('.mat-select').value;
        const qty = parseFloat(row.querySelector('.mat-qty').value);
        if (matId && qty > 0) recipe[matId] = qty;
      });

      if (idStr) {
        const id = Number(idStr);
        const idx = state.menu.findIndex(m => m.id === id);
        if (idx >= 0) state.menu[idx] = { ...state.menu[idx], name, category, price, recipe };
        showToast('Menu item updated');
      } else {
        const newId = state.menu.reduce((max, m) => Math.max(max, m.id), 0) + 1;
        state.menu.push({ id: newId, name, category, price, recipe });
        showToast('New menu item added');
      }

      saveState();
      populateCategoryFilters();
      renderAdminMenuTable();
      renderSalesTable();
      closeMenuModal();
    }

    function deleteMenuItem(id) {
      const item = state.menu.find(m => m.id === id);
      if (!item) return;
      openConfirm('Delete Menu Item', `Are you sure you want to delete "${item.name}"?`, () => {
        state.menu = state.menu.filter(m => m.id !== id);
        delete state.sales[id];
        saveState();
        populateCategoryFilters();
        renderAdminMenuTable();
        renderSalesTable();
        showToast('Menu item deleted', 'info');
      });
    }

    // ADMIN: Variables & Settings
    function loadSettingsInputs() {
      document.getElementById('set-currency').value = state.settings.currency || '₹';
      document.getElementById('set-cheese-yield').value = state.settings.cheeseYield || 556;
      document.getElementById('set-biscoff-yield').value = state.settings.biscoffYield || 410;
    }

    function saveGeneralSettings() {
      state.settings.currency = document.getElementById('set-currency').value.trim() || '₹';
      state.settings.cheeseYield = Math.max(1, parseFloat(document.getElementById('set-cheese-yield').value) || 556);
      state.settings.biscoffYield = Math.max(1, parseFloat(document.getElementById('set-biscoff-yield').value) || 410);
      saveState();
      updateKPIs();
      showToast('Variables updated successfully');
    }

    function changeAdminPassword() {
      const p1 = document.getElementById('new-admin-pass').value;
      const p2 = document.getElementById('confirm-admin-pass').value;
      if (p1.length < 4) { showToast('Password must be at least 4 characters', 'error'); return; }
      if (p1 !== p2) { showToast('Passwords do not match', 'error'); return; }
      state.settings.adminPassword = p1;
      saveState();
      document.getElementById('new-admin-pass').value = '';
      document.getElementById('confirm-admin-pass').value = '';
      showToast('Admin password updated!');
    }

    // Raw Materials Manager
    function renderAdminMaterialsTable() {
      const tbody = document.getElementById('admin-materials-tbody');
      tbody.innerHTML = state.materials.map(m => `
        <tr class="hover:bg-cream/40">
          <td class="px-4 py-2 font-semibold text-espresso">${escapeHtml(m.name)}</td>
          <td class="px-4 py-2 text-roast">${escapeHtml(m.category)}</td>
          <td class="px-4 py-2 text-center uppercase text-[10px] font-bold text-mocha">${escapeHtml(m.unit)}</td>
          <td class="px-4 py-2 text-mocha/80">${escapeHtml(m.notes || '')}</td>
          <td class="px-4 py-2 text-right">
            <button onclick="openMaterialModal('${escapeHtml(m.id)}')" class="px-2.5 py-1 rounded-lg bg-cream hover:bg-latte border border-latte text-espresso font-semibold transition">Edit</button>
          </td>
        </tr>
      `).join('');
    }

    function openMaterialModal(id = '') {
      populateCategoryFilters();
      const modal = document.getElementById('material-modal');
      if (id) {
        const m = state.materials.find(x => x.id === id);
        if (!m) return;
        document.getElementById('mat-modal-title').textContent = 'Edit Raw Material';
        document.getElementById('edit-mat-id').value = m.id;
        document.getElementById('edit-mat-name').value = m.name;
        document.getElementById('edit-mat-category').value = m.category;
        document.getElementById('edit-mat-unit').value = m.unit;
        document.getElementById('edit-mat-notes').value = m.notes || '';
      } else {
        document.getElementById('mat-modal-title').textContent = 'Add Raw Material';
        document.getElementById('edit-mat-id').value = '';
        document.getElementById('edit-mat-name').value = '';
        document.getElementById('edit-mat-category').value = '';
        document.getElementById('edit-mat-unit').value = 'ml';
        document.getElementById('edit-mat-notes').value = '';
      }
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }
    function closeMaterialModal() {
      document.getElementById('material-modal').classList.add('hidden');
      document.getElementById('material-modal').classList.remove('flex');
    }
    function saveMaterial() {
      const existingId = document.getElementById('edit-mat-id').value;
      const name = document.getElementById('edit-mat-name').value.trim();
      const category = document.getElementById('edit-mat-category').value.trim();
      const unit = document.getElementById('edit-mat-unit').value.trim();
      const notes = document.getElementById('edit-mat-notes').value.trim();

      if (!name || !category || !unit) {
        showToast('Name, category, and unit are required', 'error');
        return;
      }
      if (existingId) {
        const idx = state.materials.findIndex(m => m.id === existingId);
        if (idx >= 0) state.materials[idx] = { ...state.materials[idx], name, category, unit, notes };
        showToast('Raw material updated');
      } else {
        const newId = 'mat_' + Date.now();
        state.materials.push({ id: newId, name, category, unit, notes });
        showToast('Raw material added');
      }
      saveState();
      populateCategoryFilters();
      renderAdminMaterialsTable();
      renderConsumptionTable();
      closeMaterialModal();
    }

    // Backup / Restore / Reset
    function exportBackupJSON() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = `CafeOps_Backup_${new Date().toISOString().slice(0, 10)}.json`;
      a.click();
      showToast('Backup JSON downloaded');
    }

    function importBackupJSON(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const parsed = JSON.parse(e.target.result);
          if (!Array.isArray(parsed.menu) || !Array.isArray(parsed.materials)) throw new Error('Invalid format');
          state = {
            materials: parsed.materials,
            menu: parsed.menu,
            sales: parsed.sales || {},
            settings: { ...DEFAULT_SETTINGS, ...(parsed.settings || {}) }
          };
          saveState();
          populateCategoryFilters();
          loadSettingsInputs();
          renderAdminMaterialsTable();
          renderAdminMenuTable();
          renderSalesTable();
          renderConsumptionTable();
          showToast('Backup restored successfully!');
        } catch (err) {
          showToast('Invalid JSON backup file', 'error');
        }
        event.target.value = '';
      };
      reader.readAsText(file);
    }

    function confirmResetDefaults() {
      openConfirm('Reset to Default Excel Menu', 'This will overwrite your current menu, raw materials, and settings with the original 78-item cafe workbook defaults.', () => {
        state = {
          materials: structuredClone(DEFAULT_MATERIALS),
          menu: structuredClone(DEFAULT_MENU),
          sales: {},
          settings: { ...DEFAULT_SETTINGS }
        };
        saveState();
        populateCategoryFilters();
        loadSettingsInputs();
        renderAdminMaterialsTable();
        renderAdminMenuTable();
        renderSalesTable();
        renderConsumptionTable();
        showToast('Reset to default menu complete', 'info');
      });
    }

    // Initialize
    window.addEventListener('DOMContentLoaded', () => {
      loadState();
      updateAdminUI();
      populateCategoryFilters();
      switchTab('sales');
    });
  </script>
</body>
</html>
```
