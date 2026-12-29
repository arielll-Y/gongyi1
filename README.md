# gongyi1[code_artifact (1).html](https://github.com/user-attachments/files/36964975/code_artifact.1.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>工蚁家政 GONGYI — 三端极简扁平动态原型</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@300;400;500;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --base: #FAF9F6;
      --surface: #FFFFFF;
      --border: #E5E2DC;
      --ink: #1A1A1A;
      --muted: #6E6A63;
      --accent: #0F3D2E;
      --accent-hover: #1B5E47;
      --accent-soft: #E6F0EC;
      --ease: cubic-bezier(0.22, 1, 0.36, 1);
    }

    [data-role="user"] {
      --accent: #0F3D2E;
      --accent-hover: #1B5E47;
      --accent-soft: #E6F0EC;
    }

    [data-role="worker"] {
      --accent: #1E3A5F;
      --accent-hover: #2A4D7C;
      --accent-soft: #E8EDF4;
    }

    [data-role="merchant"] {
      --accent: #3E274E;
      --accent-hover: #523467;
      --accent-soft: #F0EAF4;
    }

    * {
      box-sizing: border-box;
      box-shadow: none !important;
      text-shadow: none !important;
    }

    html, body {
      margin: 0;
      padding: 0;
      background-color: var(--base);
      color: var(--ink);
      font-family: "Songti SC", "STSong", "Noto Serif SC", "SimSun", Georgia, serif;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    button, input, select, textarea {
      font-family: inherit;
    }

    .accent-bg {
      background-color: var(--accent);
      transition: background-color 0.35s var(--ease), color 0.3s var(--ease), opacity 0.25s var(--ease);
    }
    .accent-bg:hover {
      background-color: var(--accent-hover);
    }
    .accent-text {
      color: var(--accent);
      transition: color 0.35s var(--ease);
    }
    .accent-soft-bg {
      background-color: var(--accent-soft);
      transition: background-color 0.35s var(--ease);
    }
    .accent-border {
      border-color: var(--accent);
      transition: border-color 0.35s var(--ease);
    }

    .flat-card {
      background-color: var(--surface);
      border: 1px solid var(--border);
      transition: border-color 0.3s var(--ease), background-color 0.3s var(--ease);
    }
    .flat-card:hover {
      border-color: #C9C3B8;
    }

    .hairline-b {
      border-bottom: 1px solid var(--border);
    }
    .hairline-t {
      border-top: 1px solid var(--border);
    }

    .fade-in {
      animation: flatFade 0.35s var(--ease) forwards;
    }
    @keyframes flatFade {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    .drawer-backdrop {
      transition: opacity 0.3s var(--ease);
    }
    .drawer-panel {
      transition: transform 0.4s var(--ease);
    }

    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body data-role="user" class="min-h-screen flex flex-col">

  <!-- Top Sticky Minimalist Header -->
  <header class="sticky top-0 z-40 bg-[#FAF9F6] hairline-b">
    <div class="max-w-6xl mx-auto px-5 sm:px-8 h-16 flex items-center justify-between gap-4">
      <!-- Brand Wordmark -->
      <div class="flex items-baseline gap-3 min-w-0">
        <span class="text-base sm:text-lg font-medium tracking-[0.14em] text-[#1A1A1A] whitespace-nowrap">工蚁家政 GONGYI</span>
        <span id="header-date" class="hidden md:inline-block text-[11px] tracking-[0.1em] text-[#6E6A63] truncate"></span>
      </div>

      <!-- Central Flat Role Switcher -->
      <div class="flex items-center gap-3 shrink-0">
        <nav aria-label="角色切换" class="flex items-center p-1 bg-white border border-[#E5E2DC]">
          <button data-switch-role="user" class="role-btn flex items-center gap-2 px-3 sm:px-4 py-1.5 text-xs sm:text-[13px] transition-colors duration-200 cursor-pointer">
            <span class="w-1.5 h-1.5 bg-[#0F3D2E]"></span>
            <span>用户端</span>
          </button>
          <button data-switch-role="worker" class="role-btn flex items-center gap-2 px-3 sm:px-4 py-1.5 text-xs sm:text-[13px] transition-colors duration-200 cursor-pointer">
            <span class="w-1.5 h-1.5 bg-[#1E3A5F]"></span>
            <span>师傅端</span>
          </button>
          <button data-switch-role="merchant" class="role-btn flex items-center gap-2 px-3 sm:px-4 py-1.5 text-xs sm:text-[13px] transition-colors duration-200 cursor-pointer">
            <span class="w-1.5 h-1.5 bg-[#3E274E]"></span>
            <span>商家端</span>
          </button>
        </nav>

        <span class="hidden sm:inline-flex items-center gap-1.5 px-3 py-1.5 text-[11px] bg-white border border-[#E5E2DC] text-[#1A1A1A] whitespace-nowrap">
          待处理 <strong id="nav-pending-count" class="accent-text font-semibold">1</strong>
        </span>
      </div>
    </div>
  </header>

  <!-- Main Content -->
  <main class="flex-1 max-w-6xl w-full mx-auto px-5 sm:px-8 pt-10 sm:pt-14 pb-24">

    <!-- Editorial Hero Section -->
    <section class="pb-10 hairline-b">
      <div class="flex flex-col lg:flex-row lg:items-end lg:justify-between gap-8">
        <div class="max-w-2xl">
          <p id="hero-eyebrow" class="text-[11px] tracking-[0.2em] uppercase accent-text mb-4">
            GONGYI HOME / 01 USER
          </p>
          <h1 id="hero-title" class="text-2xl sm:text-4xl font-normal tracking-[-0.01em] leading-[1.35] text-[#1A1A1A]">
            上门服务与空间微改造，一键预约，三端透明闭环。
          </h1>
          <p id="hero-desc" class="mt-4 text-sm sm:text-[15px] text-[#6E6A63] leading-relaxed max-w-xl">
            所有服务报价公开、流程可追踪。在任意端口操作，另外两端的数据将实时同步更新。
          </p>
        </div>

        <div id="hero-actions" class="flex items-center gap-3 shrink-0 flex-wrap">
          <!-- Populated dynamically by JS -->
        </div>
      </div>

      <!-- Flat Live Loop Indicator Bar -->
      <div class="mt-10 pt-6 hairline-t flex items-center gap-3 sm:gap-5 overflow-x-auto no-scrollbar">
        <span class="text-[10px] tracking-[0.18em] uppercase text-[#6E6A63] shrink-0">闭环流程</span>
        <div class="flex items-center gap-2 sm:gap-3 text-xs shrink-0">
          <span class="flex items-center gap-1.5 text-[#1A1A1A]">
            <span class="w-1.5 h-1.5 bg-[#0F3D2E]"></span>待派单
          </span>
          <span class="text-[#C9C3B8]">—</span>
          <span class="flex items-center gap-1.5 text-[#6E6A63]">
            <span class="w-1.5 h-1.5 bg-[#3E274E]"></span>待接单
          </span>
          <span class="text-[#C9C3B8]">—</span>
          <span class="flex items-center gap-1.5 text-[#6E6A63]">
            <span class="w-1.5 h-1.5 bg-[#1E3A5F]"></span>进行中 / 待核销
          </span>
          <span class="text-[#C9C3B8]">—</span>
          <span class="flex items-center gap-1.5 text-[#6E6A63]">
            <span class="w-1.5 h-1.5 bg-[#1A1A1A]"></span>已完成
          </span>
        </div>
        <span id="loop-live-summary" class="ml-auto text-[11px] text-[#6E6A63] shrink-0">
          当前共享订单：2 单
        </span>
      </div>
    </section>

    <!-- Role-Specific Sub-Navigation -->
    <div class="hairline-b mb-10">
      <div id="sub-nav" class="flex items-center gap-7 sm:gap-9 overflow-x-auto no-scrollbar"></div>
    </div>

    <!-- Dynamic View Container -->
    <section id="view-container" class="fade-in min-h-[380px]"></section>

  </main>

  <!-- Minimalist Flat Footer -->
  <footer class="hairline-t py-8 mt-auto">
    <div class="max-w-6xl mx-auto px-5 sm:px-8 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3 text-[11px] tracking-[0.08em] text-[#6E6A63]">
      <span>工蚁家政 GONGYI — 三端扁平印刷感交互原型</span>
      <span class="flex items-center gap-5">
        <span class="flex items-center gap-1.5"><span class="w-1.5 h-1.5 bg-[#0F3D2E]"></span>用户端</span>
        <span class="flex items-center gap-1.5"><span class="w-1.5 h-1.5 bg-[#1E3A5F]"></span>师傅端</span>
        <span class="flex items-center gap-1.5"><span class="w-1.5 h-1.5 bg-[#3E274E]"></span>商家端</span>
      </span>
    </div>
  </footer>

  <!-- Flat Slide-Over Booking Drawer -->
  <div id="booking-drawer" class="fixed inset-0 z-50 pointer-events-none hidden">
    <div id="drawer-backdrop" class="drawer-backdrop absolute inset-0 bg-[#1A1A1A]/20 opacity-0"></div>
    <aside id="drawer-panel" class="drawer-panel absolute right-0 top-0 bottom-0 w-full max-w-md bg-[#FAF9F6] border-l border-[#E5E2DC] translate-x-full flex flex-col">
      <div class="px-7 py-6 hairline-b flex items-center justify-between">
        <div>
          <p class="text-[10px] tracking-[0.2em] uppercase text-[#6E6A63]">预约上门</p>
          <h2 id="drawer-service-title" class="text-lg font-medium text-[#1A1A1A] mt-1">保洁开荒</h2>
        </div>
        <button id="close-drawer" class="w-9 h-9 border border-[#E5E2DC] bg-white flex items-center justify-center text-[#1A1A1A] hover:border-[#1A1A1A] transition-colors cursor-pointer" aria-label="关闭">
          ✕
        </button>
      </div>

      <form id="booking-form" class="p-7 flex-1 flex flex-col gap-6 overflow-y-auto">
        <div class="p-5 bg-white border border-[#E5E2DC] flex items-baseline justify-between gap-4">
          <div>
            <p class="text-xs text-[#6E6A63]">参考报价</p>
            <p id="drawer-service-desc" class="text-xs text-[#6E6A63] mt-1 leading-relaxed"></p>
          </div>
          <span id="drawer-service-price" class="text-xl font-medium text-[#1A1A1A] shrink-0">¥380</span>
        </div>

        <div>
          <label class="block text-[11px] tracking-[0.12em] text-[#6E6A63] mb-2">预约日期</label>
          <input id="booking-date" type="date" required class="w-full px-4 py-3 bg-white border border-[#E5E2DC] text-sm text-[#1A1A1A] focus:outline-none focus:border-[#0F3D2E] transition-colors" />
        </div>

        <div>
          <label class="block text-[11px] tracking-[0.12em] text-[#6E6A63] mb-2">上门时段</label>
          <select id="booking-slot" class="w-full px-4 py-3 bg-white border border-[#E5E2DC] text-sm text-[#1A1A1A] focus:outline-none focus:border-[#0F3D2E] transition-colors">
            <option value="09:00 - 11:00">09:00 - 11:00</option>
            <option value="13:30 - 15:30">13:30 - 15:30</option>
            <option value="16:00 - 18:00">16:00 - 18:00</option>
          </select>
        </div>

        <div>
          <label class="block text-[11px] tracking-[0.12em] text-[#6E6A63] mb-2">服务地址</label>
          <input id="booking-address" type="text" required value="郑州市二七区升龙城二七中心 A 座 1204" class="w-full px-4 py-3 bg-white border border-[#E5E2DC] text-sm text-[#1A1A1A] focus:outline-none focus:border-[#0F3D2E] transition-colors" />
        </div>

        <div>
          <label class="block text-[11px] tracking-[0.12em] text-[#6E6A63] mb-2">补充说明（选填）</label>
          <textarea id="booking-note" rows="3" placeholder="例如：需要重点清理阳台玻璃或携带梯具" class="w-full px-4 py-3 bg-white border border-[#E5E2DC] text-sm text-[#1A1A1A] focus:outline-none focus:border-[#0F3D2E] transition-colors resize-none"></textarea>
        </div>

        <div class="mt-auto pt-4">
          <button type="submit" class="w-full py-3.5 bg-[#0F3D2E] hover:bg-[#1B5E47] text-white text-sm tracking-[0.06em] transition-colors cursor-pointer">
            提交预约并同步至三端
          </button>
          <p class="text-[11px] text-[#6E6A63] text-center mt-3">提交后将实时进入商家端「待派单」列表</p>
        </div>
      </form>
    </aside>
  </div>

  <!-- Flat Toast Notification -->
  <div id="toast" class="fixed bottom-6 right-6 z-50 pointer-events-none opacity-0 transition-opacity duration-200">
    <div class="bg-[#1A1A1A] text-[#FAF9F6] px-5 py-3 text-xs tracking-[0.04em] flex items-center gap-3 border border-[#1A1A1A]">
      <span id="toast-dot" class="w-1.5 h-1.5 bg-[#0F3D2E]"></span>
      <span id="toast-text">已同步</span>
    </div>
  </div>

  <script>
    (function () {
      const todayStr = new Date().toISOString().split('T')[0];
      document.getElementById('header-date').textContent = todayStr + ' · 在线演示';

      const state = {
        role: 'user',
        tab: {
          user: 'services',
          worker: 'dashboard',
          merchant: 'workbench'
        },
        directoryMode: 'workers', // 'workers' | 'merchants'
        workerFilter: '全部',
        workerOnline: true,
        workerLocation: '二七广场商圈 · 距您 1.2 km',
        selectedServiceId: 'srv-1',

        services: [
          {
            id: 'srv-1',
            code: '01',
            category: '保洁养护',
            name: '保洁开荒',
            desc: '新居深度除尘、全屋玻璃与厨卫精细清洁。',
            price: 380,
            unit: '次起',
            duration: '约 4 小时'
          },
          {
            id: 'srv-2',
            code: '02',
            category: '深度清洗',
            name: '家电清洗',
            desc: '挂机空调、油烟机与滚筒洗衣机高温拆洗。',
            price: 199,
            unit: '台起',
            duration: '约 1.5 小时'
          },
          {
            id: 'srv-3',
            code: '03',
            category: '到家维修',
            name: '到家维修',
            desc: '水电线路、门锁五金与日常家居故障排查。',
            price: 120,
            unit: '次起',
            duration: '约 1 小时'
          },
          {
            id: 'srv-4',
            code: '04',
            category: '收纳整理',
            name: '收纳整理',
            desc: '衣帽间与玄关动线规划，建立可持续秩序。',
            price: 450,
            unit: '次起',
            duration: '约 3 小时'
          }
        ],

        workers: [
          { id: 'w-1', name: '王明', craft: '到家维修', distance: '1.8 km', rating: '5.0', reviews: 42, available: true, initial: '王' },
          { id: 'w-2', name: '林静', craft: '保洁开荒', distance: '2.4 km', rating: '4.9', reviews: 68, available: true, initial: '林' },
          { id: 'w-3', name: '张磊', craft: '收纳整理', distance: '3.1 km', rating: '5.0', reviews: 29, available: true, initial: '张' },
          { id: 'w-4', name: '郭晨', craft: '家电清洗', distance: '2.9 km', rating: '4.8', reviews: 51, available: false, initial: '郭' }
        ],

        merchants: [
          {
            id: 'm-1',
            name: '素净家政工作室',
            rating: '5.0',
            location: '二七区航海西路 118 号',
            distance: '2.1 km',
            tags: ['保洁开荒', '收纳整理'],
            samples: [
              { title: '日常精细保洁（3h）', price: 169 },
              { title: '全屋深度开荒', price: 380 }
            ]
          },
          {
            id: 'm-2',
            name: '李师傅精修中心',
            rating: '4.9',
            location: '二七区升龙城二七中心 A 座',
            distance: '3.4 km',
            tags: ['到家维修', '家电清洗'],
            samples: [
              { title: '上门水电检测', price: 89 },
              { title: '空调高温拆洗', price: 199 }
            ]
          }
        ],

        // Status flow: pending_dispatch -> assigned -> in_progress -> awaiting_verify -> completed
        orders: [
          {
            id: 'GY-20261201',
            serviceName: '家电清洗',
            price: 199,
            date: todayStr,
            slot: '13:30 - 15:30',
            address: '郑州市金水区建业总部港 C 座 902',
            note: '客厅挂机空调一台',
            status: 'assigned',
            workerName: '王明',
            merchantName: '李师傅精修中心'
          },
          {
            id: 'GY-20261202',
            serviceName: '保洁开荒',
            price: 380,
            date: todayStr,
            slot: '09:00 - 11:00',
            address: '郑州市二七区升龙城二七中心 A 座 1204',
            note: '两室一厅新居入住前保洁',
            status: 'completed',
            workerName: '林静',
            merchantName: '素净家政工作室'
          }
        ]
      };

      const roleMeta = {
        user: {
          eyebrow: 'GONGYI HOME / 01 USER',
          title: '上门服务与空间养护，一键预约，三端透明闭环。',
          desc: '报价公开、流程清晰。在任意端口操作，另外两端的状态与数据均将实时同步。',
          color: '#0F3D2E',
          tabs: [
            { id: 'services', label: '精选服务' },
            { id: 'directory', label: '服务者与商家' },
            { id: 'orders', label: '我的订单' }
          ],
          actions: [
            { label: '浏览精选服务', primary: true, action: () => setTab('services') },
            { label: '预约上门', primary: false, action: () => openBookingDrawer('srv-1') }
          ]
        },
        worker: {
          eyebrow: 'GONGYI WORKER / 02 MASTER',
          title: '极简接单工作台，状态清晰，收入与结算一目了然。',
          desc: '实时接收派单，完成服务后一键标记待核销，商家核销后收入自动入账。',
          color: '#1E3A5F',
          tabs: [
            { id: 'dashboard', label: '接单概览' },
            { id: 'pool', label: '订单池与我的订单' }
          ],
          actions: [
            { label: '进入订单池', primary: true, action: () => setTab('pool') }
          ]
        },
        merchant: {
          eyebrow: 'GONGYI MERCHANT / 03 STUDIO',
          title: '订单派发、服务核销与经营统计，在一处保持绝对秩序。',
          desc: '新预约自动进入待派单列表，核销完成后实时更新用户端订单状态与师傅端收入。',
          color: '#3E274E',
          tabs: [
            { id: 'workbench', label: '经营概览' },
            { id: 'manage', label: '订单管理与核销' }
          ],
          actions: [
            { label: '处理派单与核销', primary: true, action: () => setTab('manage') }
          ]
        }
      };

      const statusLabels = {
        pending_dispatch: '待派单',
        assigned: '待接单',
        in_progress: '进行中',
        awaiting_verify: '待核销',
        completed: '已完成'
      };

      let toastTimer = null;
      function showToast(message, color) {
        const toast = document.getElementById('toast');
        document.getElementById('toast-dot').style.backgroundColor = color || roleMeta[state.role].color;
        document.getElementById('toast-text').textContent = message;
        toast.classList.remove('opacity-0');
        toast.classList.add('opacity-100');
        clearTimeout(toastTimer);
        toastTimer = setTimeout(() => {
          toast.classList.remove('opacity-100');
          toast.classList.add('opacity-0');
        }, 2600);
      }

      function setRole(role) {
        if (state.role === role) return;
        state.role = role;
        document.body.setAttribute('data-role', role);
        renderAll();
      }

      function setTab(tabId) {
        state.tab[state.role] = tabId;
        renderSubNav();
        renderView();
      }

      function renderChrome() {
        const meta = roleMeta[state.role];

        document.querySelectorAll('.role-btn').forEach(btn => {
          const r = btn.getAttribute('data-switch-role');
          if (r === state.role) {
            btn.classList.add('bg-[#1A1A1A]', 'text-white');
            btn.classList.remove('text-[#6E6A63]', 'hover:text-[#1A1A1A]');
          } else {
            btn.classList.remove('bg-[#1A1A1A]', 'text-white');
            btn.classList.add('text-[#6E6A63]', 'hover:text-[#1A1A1A]');
          }
        });

        document.getElementById('hero-eyebrow').textContent = meta.eyebrow;
        document.getElementById('hero-title').textContent = meta.title;
        document.getElementById('hero-desc').textContent = meta.desc;

        const actionsEl = document.getElementById('hero-actions');
        actionsEl.innerHTML = meta.actions.map((a, idx) => `
          <button data-hero-action="${idx}" class="text-xs sm:text-[13px] tracking-[0.06em] px-6 py-3 cursor-pointer ${
            a.primary
              ? 'accent-bg text-white'
              : 'bg-white border border-[#1A1A1A] text-[#1A1A1A] hover:bg-[#1A1A1A] hover:text-white transition-colors'
          }">${a.label}</button>
        `).join('');
        actionsEl.querySelectorAll('button').forEach((btn, idx) => {
          btn.addEventListener('click', meta.actions[idx].action);
        });

        const activeCount = state.orders.filter(o => o.status !== 'completed').length;
        document.getElementById('nav-pending-count').textContent = activeCount;
        document.getElementById('loop-live-summary').textContent =
          `当前共享订单：${state.orders.length} 单（${activeCount} 单待处理）`;
      }

      function renderSubNav() {
        const subNav = document.getElementById('sub-nav');
        const tabs = roleMeta[state.role].tabs;
        const currentTab = state.tab[state.role];

        subNav.innerHTML = tabs.map(t => {
          const active = t.id === currentTab;
          return `
            <button data-tab="${t.id}" class="py-4 text-[13px] tracking-[0.04em] whitespace-nowrap border-b-2 transition-colors duration-200 cursor-pointer ${
              active
                ? 'accent-border text-[#1A1A1A] font-medium'
                : 'border-transparent text-[#6E6A63] hover:text-[#1A1A1A]'
            }">${t.label}</button>
          `;
        }).join('');

        subNav.querySelectorAll('button[data-tab]').forEach(btn => {
          btn.addEventListener('click', () => setTab(btn.getAttribute('data-tab')));
        });
      }

      function renderView() {
        const container = document.getElementById('view-container');
        container.classList.remove('fade-in');
        void container.offsetWidth;
        container.classList.add('fade-in');

        const role = state.role;
        const tab = state.tab[role];

        if (role === 'user') {
          if (tab === 'services') return renderUserServices(container);
          if (tab === 'directory') return renderUserDirectory(container);
          if (tab === 'orders') return renderUserOrders(container);
        } else if (role === 'worker') {
          if (tab === 'dashboard') return renderWorkerDashboard(container);
          if (tab === 'pool') return renderWorkerPool(container);
        } else if (role === 'merchant') {
          if (tab === 'workbench') return renderMerchantWorkbench(container);
          if (tab === 'manage') return renderMerchantManage(container);
        }
      }

      // ---------------- USER VIEWS ----------------
      function renderUserServices(container) {
        container.innerHTML = `
          <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
            ${state.services.map(s => `
              <article class="flat-card p-8 flex flex-col justify-between min-h-[220px]">
                <div>
                  <div class="flex items-center justify-between text-[11px] tracking-[0.14em] text-[#6E6A63] mb-5">
                    <span>${s.code} / ${s.category}</span>
                    <span>${s.duration}</span>
                  </div>
                  <h3 class="text-xl font-normal text-[#1A1A1A]">${s.name}</h3>
                  <p class="mt-3 text-[13px] text-[#6E6A63] leading-relaxed">${s.desc}</p>
                </div>
                <div class="pt-6 mt-8 hairline-t flex items-center justify-between">
                  <div class="flex items-baseline gap-1">
                    <span class="text-xl font-normal text-[#1A1A1A]">¥${s.price}</span>
                    <span class="text-xs text-[#6E6A63]">/ ${s.unit}</span>
                  </div>
                  <button data-book="${s.id}" class="text-xs px-5 py-2 border border-[#0F3D2E] text-[#0F3D2E] hover:bg-[#0F3D2E] hover:text-white transition-colors duration-200 cursor-pointer">
                    立即预约
                  </button>
                </div>
              </article>
            `).join('')}
          </div>
        `;

        container.querySelectorAll('button[data-book]').forEach(btn => {
          btn.addEventListener('click', () => openBookingDrawer(btn.getAttribute('data-book')));
        });
      }

      function renderUserDirectory(container) {
        const crafts = ['全部', '保洁开荒', '家电清洗', '到家维修', '收纳整理'];
        const workersList = state.workerFilter === '全部'
          ? state.workers
          : state.workers.filter(w => w.craft === state.workerFilter);

        container.innerHTML = `
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-8">
            <div class="inline-flex border border-[#E5E2DC] bg-white self-start">
              <button data-dir="workers" class="px-5 py-2 text-xs cursor-pointer ${state.directoryMode === 'workers' ? 'bg-[#1A1A1A] text-white' : 'text-[#6E6A63]'}">附近服务者</button>
              <button data-dir="merchants" class="px-5 py-2 text-xs cursor-pointer ${state.directoryMode === 'merchants' ? 'bg-[#1A1A1A] text-white' : 'text-[#6E6A63]'}">入驻商家</button>
            </div>

            ${state.directoryMode === 'workers' ? `
              <div class="flex items-center gap-2 overflow-x-auto no-scrollbar">
                ${crafts.map(c => `
                  <button data-filter="${c}" class="px-3.5 py-1.5 text-xs border whitespace-nowrap cursor-pointer ${
                    state.workerFilter === c
                      ? 'border-[#0F3D2E] bg-[#E6F0EC] text-[#0F3D2E]'
                      : 'border-[#E5E2DC] bg-white text-[#6E6A63] hover:border-[#1A1A1A]'
                  }">${c}</button>
                `).join('')}
              </div>
            ` : ''}
          </div>

          ${state.directoryMode === 'workers' ? `
            <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
              ${workersList.map(w => `
                <div class="flat-card p-6 flex items-center justify-between gap-4">
                  <div class="flex items-center gap-4">
                    <div class="w-11 h-11 bg-[#FAF9F6] border border-[#E5E2DC] flex items-center justify-center text-sm text-[#1A1A1A]">
                      ${w.initial}
                    </div>
                    <div>
                      <div class="flex items-center gap-2.5">
                        <span class="text-[15px] text-[#1A1A1A]">${w.name}</span>
                        <span class="text-[11px] px-2 py-0.5 bg-[#FAF9F6] border border-[#E5E2DC] text-[#6E6A63]">${w.craft}</span>
                      </div>
                      <p class="text-xs text-[#6E6A63] mt-1.5">${w.distance} · 评分 ${w.rating}（${w.reviews} 评价）</p>
                    </div>
                  </div>
                  <div class="flex flex-col items-end gap-2 shrink-0">
                    <span class="text-[11px] ${w.available ? 'text-[#0F3D2E]' : 'text-[#6E6A63]'}">
                      ${w.available ? '可接单' : '休息中'}
                    </span>
                    <button ${w.available ? 'data-book-worker="true"' : 'disabled'} class="text-xs px-4 py-1.5 border ${
                      w.available
                        ? 'border-[#1A1A1A] text-[#1A1A1A] hover:bg-[#0F3D2E] hover:border-[#0F3D2E] hover:text-white cursor-pointer'
                        : 'border-[#E5E2DC] text-[#A8A29E] cursor-not-allowed'
                    }">预约</button>
                  </div>
                </div>
              `).join('')}
            </div>
          ` : `
            <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
              ${state.merchants.map(m => `
                <article class="flat-card p-7 flex flex-col justify-between">
                  <div>
                    <div class="flex items-center justify-between text-[11px] text-[#6E6A63] mb-3">
                      <span>${m.distance}</span>
                      <span class="text-[#1A1A1A]">评分 ${m.rating}</span>
                    </div>
                    <h3 class="text-lg font-normal text-[#1A1A1A]">${m.name}</h3>
                    <p class="text-xs text-[#6E6A63] mt-1.5">${m.location}</p>
                    <div class="flex flex-wrap gap-2 mt-4">
                      ${m.tags.map(t => `<span class="text-[11px] px-2.5 py-0.5 bg-[#FAF9F6] border border-[#E5E2DC] text-[#6E6A63]">${t}</span>`).join('')}
                    </div>
                  </div>
                  <div class="mt-6 pt-5 hairline-t space-y-2.5">
                    ${m.samples.map(sp => `
                      <div class="flex items-center justify-between text-xs">
                        <span class="text-[#1A1A1A]">${sp.title}</span>
                        <span class="text-[#1A1A1A]">¥${sp.price}</span>
                      </div>
                    `).join('')}
                  </div>
                </article>
              `).join('')}
            </div>
          `}
        `;

        container.querySelectorAll('button[data-dir]').forEach(btn => {
          btn.addEventListener('click', () => {
            state.directoryMode = btn.getAttribute('data-dir');
            renderUserDirectory(container);
          });
        });
        container.querySelectorAll('button[data-filter]').forEach(btn => {
          btn.addEventListener('click', () => {
            state.workerFilter = btn.getAttribute('data-filter');
            renderUserDirectory(container);
          });
        });
        container.querySelectorAll('button[data-book-worker]').forEach(btn => {
          btn.addEventListener('click', () => openBookingDrawer('srv-1'));
        });
      }

      function renderUserOrders(container) {
        container.innerHTML = `
          <div class="space-y-4">
            ${state.orders.map(o => `
              <div class="flat-card p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div class="space-y-1.5">
                  <div class="flex items-center gap-3 flex-wrap">
                    <span class="text-[11px] tracking-[0.1em] text-[#6E6A63]">${o.id}</span>
                    <span class="text-[11px] px-2.5 py-0.5 ${
                      o.status === 'completed'
                        ? 'bg-[#FAF9F6] text-[#6E6A63] border border-[#E5E2DC]'
                        : 'accent-soft-bg accent-text'
                    }">${statusLabels[o.status]}</span>
                  </div>
                  <h3 class="text-base font-normal text-[#1A1A1A]">${o.serviceName}</h3>
                  <p class="text-xs text-[#6E6A63]">${o.date} ${o.slot} · ${o.address}</p>
                  <p class="text-xs text-[#6E6A63]">执行师傅：${o.workerName || '等待商家派单'}</p>
                </div>
                <div class="flex sm:flex-col items-center sm:items-end justify-between gap-1 shrink-0">
                  <span class="text-lg text-[#1A1A1A]">¥${o.price}</span>
                  <span class="text-[11px] text-[#6E6A63]">${o.merchantName}</span>
                </div>
              </div>
            `).join('')}
          </div>
        `;
      }

      // ---------------- WORKER VIEWS ----------------
      function renderWorkerDashboard(container) {
        const assignedCount = state.orders.filter(o => o.status === 'assigned').length;
        const inProgressCount = state.orders.filter(o => o.status === 'in_progress' || o.status === 'awaiting_verify').length;
        const completedCount = state.orders.filter(o => o.status === 'completed').length;
        const income = state.orders.filter(o => o.status === 'completed').reduce((sum, o) => sum + Math.round(o.price * 0.8), 0);

        container.innerHTML = `
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-5 mb-6">
            <div class="flat-card p-6">
              <p class="text-xs text-[#6E6A63]">待接单</p>
              <p class="text-3xl font-normal text-[#1E3A5F] mt-3">${assignedCount}</p>
            </div>
            <div class="flat-card p-6">
              <p class="text-xs text-[#6E6A63]">进行中</p>
              <p class="text-3xl font-normal text-[#1A1A1A] mt-3">${inProgressCount}</p>
            </div>
            <div class="flat-card p-6">
              <p class="text-xs text-[#6E6A63]">已完成</p>
              <p class="text-3xl font-normal text-[#1A1A1A] mt-3">${completedCount}</p>
            </div>
            <div class="flat-card p-6">
              <p class="text-xs text-[#6E6A63]">累计收入</p>
              <p class="text-3xl font-normal text-[#1A1A1A] mt-3">¥${income}</p>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
            <div class="flat-card p-7 flex items-center justify-between gap-4">
              <div>
                <p class="text-[11px] tracking-[0.14em] text-[#6E6A63]">当前状态</p>
                <p class="text-xl text-[#1A1A1A] mt-2">${state.workerOnline ? '接单中' : '休息中'}</p>
              </div>
              <button id="toggle-online" class="px-5 py-2.5 text-xs cursor-pointer ${
                state.workerOnline
                  ? 'bg-[#1E3A5F] text-white'
                  : 'bg-white border border-[#E5E2DC] text-[#6E6A63]'
              }">${state.workerOnline ? '切换为休息中' : '恢复接单'}</button>
            </div>

            <div class="flat-card p-7 flex items-center justify-between gap-4">
              <div>
                <p class="text-[11px] tracking-[0.14em] text-[#6E6A63]">当前定位</p>
                <p class="text-sm text-[#1A1A1A] mt-2">${state.workerLocation}</p>
              </div>
              <button id="refresh-loc" class="px-5 py-2.5 border border-[#1E3A5F] text-[#1E3A5F] text-xs hover:bg-[#1E3A5F] hover:text-white transition-colors cursor-pointer shrink-0">
                更新定位
              </button>
            </div>
          </div>
        `;

        document.getElementById('toggle-online').addEventListener('click', () => {
          state.workerOnline = !state.workerOnline;
          showToast(state.workerOnline ? '已切换为「接单中」' : '已切换为「休息中」', '#1E3A5F');
          renderWorkerDashboard(container);
        });

        document.getElementById('refresh-loc').addEventListener('click', () => {
          state.workerLocation = '二七区航海西路 · 刚刚更新';
          showToast('定位已同步更新', '#1E3A5F');
          renderWorkerDashboard(container);
        });
      }

      function renderWorkerPool(container) {
        container.innerHTML = `
          <div class="space-y-4">
            ${state.orders.map(o => `
              <div class="flat-card p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div class="space-y-1.5">
                  <div class="flex items-center gap-3">
                    <span class="text-[11px] tracking-[0.1em] text-[#6E6A63]">${o.id}</span>
                    <span class="text-[11px] px-2.5 py-0.5 ${
                      o.status === 'completed'
                        ? 'bg-[#FAF9F6] text-[#6E6A63] border border-[#E5E2DC]'
                        : 'bg-[#E8EDF4] text-[#1E3A5F]'
                    }">${statusLabels[o.status]}</span>
                  </div>
                  <h3 class="text-base font-normal text-[#1A1A1A]">${o.serviceName}</h3>
                  <p class="text-xs text-[#6E6A63]">${o.date} ${o.slot} · ${o.address}</p>
                </div>
                <div class="flex items-center gap-3 shrink-0">
                  <span class="text-lg text-[#1A1A1A] mr-2">¥${Math.round(o.price * 0.8)}</span>
                  ${o.status === 'assigned' ? `
                    <button data-accept="${o.id}" class="px-5 py-2 bg-[#1E3A5F] text-white text-xs cursor-pointer hover:opacity-90">
                      接单
                    </button>
                  ` : ''}
                  ${o.status === 'in_progress' ? `
                    <button data-done="${o.id}" class="px-5 py-2 border border-[#1E3A5F] text-[#1E3A5F] text-xs cursor-pointer hover:bg-[#1E3A5F] hover:text-white transition-colors">
                      标记完成（待核销）
                    </button>
                  ` : ''}
                </div>
              </div>
            `).join('')}
          </div>
        `;

        container.querySelectorAll('button[data-accept]').forEach(btn => {
          btn.addEventListener('click', () => {
            const o = state.orders.find(x => x.id === btn.getAttribute('data-accept'));
            if (o) {
              o.status = 'in_progress';
              o.workerName = '王明';
              showToast(`已接单 ${o.id}，状态同步为「进行中」`, '#1E3A5F');
              renderAll();
            }
          });
        });

        container.querySelectorAll('button[data-done]').forEach(btn => {
          btn.addEventListener('click', () => {
            const o = state.orders.find(x => x.id === btn.getAttribute('data-done'));
            if (o) {
              o.status = 'awaiting_verify';
              showToast(`已标记完成 ${o.id}，等待商家端核销`, '#1E3A5F');
              renderAll();
            }
          });
        });
      }

      // ---------------- MERCHANT VIEWS ----------------
      function renderMerchantWorkbench(container) {
        const pendingDispatch = state.orders.filter(o => o.status === 'pending_dispatch').length;
        const totalOrders = state.orders.length;
        const completed = state.orders.filter(o => o.status === 'completed').length;
        const revenue = state.orders.filter(o => o.status === 'completed').reduce((sum, o) => sum + o.price, 0);

        container.innerHTML = `
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-5 mb-6">
            <div class="flat-card p-6">
              <p class="text-xs text-[#6E6A63]">待派单</p>
              <p class="text-3xl font-normal text-[#3E274E] mt-3">${pendingDispatch}</p>
            </div>
            <div class="flat-card p-6">
              <p class="text-xs text-[#6E6A63]">今日订单</p>
              <p class="text-3xl font-normal text-[#1A1A1A] mt-3">${totalOrders}</p>
            </div>
            <div class="flat-card p-6">
              <p class="text-xs text-[#6E6A63]">今日完成</p>
              <p class="text-3xl font-normal text-[#1A1A1A] mt-3">${completed}</p>
            </div>
            <div class="flat-card p-6">
              <p class="text-xs text-[#6E6A63]">今日收入</p>
              <p class="text-3xl font-normal text-[#1A1A1A] mt-3">¥${revenue}</p>
            </div>
          </div>

          <div class="flat-card p-7 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div>
              <h3 class="text-base font-normal text-[#1A1A1A]">派单与核销工作台</h3>
              <p class="text-xs text-[#6E6A63] mt-1">待核销订单：${state.orders.filter(o => o.status === 'awaiting_verify').length} 单；待派单：${pendingDispatch} 单。</p>
            </div>
            <button id="go-manage" class="px-6 py-2.5 bg-[#3E274E] text-white text-xs cursor-pointer shrink-0 hover:opacity-90">
              前往处理订单
            </button>
          </div>
        `;

        document.getElementById('go-manage').addEventListener('click', () => setTab('manage'));
      }

      function renderMerchantManage(container) {
        container.innerHTML = `
          <div class="space-y-4">
            ${state.orders.map(o => `
              <div class="flat-card p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div class="space-y-1.5">
                  <div class="flex items-center gap-3">
                    <span class="text-[11px] tracking-[0.1em] text-[#6E6A63]">${o.id}</span>
                    <span class="text-[11px] px-2.5 py-0.5 ${
                      o.status === 'completed'
                        ? 'bg-[#FAF9F6] text-[#6E6A63] border border-[#E5E2DC]'
                        : 'bg-[#F0EAF4] text-[#3E274E]'
                    }">${statusLabels[o.status]}</span>
                  </div>
                  <h3 class="text-base font-normal text-[#1A1A1A]">${o.serviceName}</h3>
                  <p class="text-xs text-[#6E6A63]">${o.date} ${o.slot} · 师傅：${o.workerName || '未指派'}</p>
                </div>
                <div class="flex items-center gap-3 shrink-0">
                  <span class="text-lg text-[#1A1A1A] mr-2">¥${o.price}</span>
                  ${o.status === 'pending_dispatch' ? `
                    <button data-dispatch="${o.id}" class="px-5 py-2 bg-[#3E274E] text-white text-xs cursor-pointer hover:opacity-90">
                      一键派单
                    </button>
                  ` : ''}
                  ${o.status !== 'completed' ? `
                    <button data-verify="${o.id}" class="px-5 py-2 border border-[#3E274E] text-[#3E274E] text-xs cursor-pointer hover:bg-[#3E274E] hover:text-white transition-colors">
                      核销完成
                    </button>
                  ` : ''}
                </div>
              </div>
            `).join('')}
          </div>
        `;

        container.querySelectorAll('button[data-dispatch]').forEach(btn => {
          btn.addEventListener('click', () => {
            const o = state.orders.find(x => x.id === btn.getAttribute('data-dispatch'));
            if (o) {
              o.status = 'assigned';
              o.workerName = '王明';
              showToast(`订单 ${o.id} 已一键派单给王明师傅`, '#3E274E');
              renderAll();
            }
          });
        });

        container.querySelectorAll('button[data-verify]').forEach(btn => {
          btn.addEventListener('click', () => {
            const o = state.orders.find(x => x.id === btn.getAttribute('data-verify'));
            if (o) {
              o.status = 'completed';
              if (!o.workerName) o.workerName = '林静';
              showToast(`订单 ${o.id} 已核销完成，用户端与师傅端收入已更新`, '#3E274E');
              renderAll();
            }
          });
        });
      }

      // ---------------- BOOKING DRAWER ----------------
      const drawer = document.getElementById('booking-drawer');
      const backdrop = document.getElementById('drawer-backdrop');
      const panel = document.getElementById('drawer-panel');

      function openBookingDrawer(serviceId) {
        const srv = state.services.find(s => s.id === serviceId) || state.services[0];
        state.selectedServiceId = srv.id;
        document.getElementById('drawer-service-title').textContent = srv.name;
        document.getElementById('drawer-service-desc').textContent = srv.desc;
        document.getElementById('drawer-service-price').textContent = `¥${srv.price}`;
        document.getElementById('booking-date').value = todayStr;

        drawer.classList.remove('hidden', 'pointer-events-none');
        requestAnimationFrame(() => {
          backdrop.classList.remove('opacity-0');
          panel.classList.remove('translate-x-full');
        });
      }

      function closeBookingDrawer() {
        backdrop.classList.add('opacity-0');
        panel.classList.add('translate-x-full');
        setTimeout(() => {
          drawer.classList.add('hidden', 'pointer-events-none');
        }, 320);
      }

      document.getElementById('close-drawer').addEventListener('click', closeBookingDrawer);
      backdrop.addEventListener('click', closeBookingDrawer);

      document.getElementById('booking-form').addEventListener('submit', (e) => {
        e.preventDefault();
        const srv = state.services.find(s => s.id === state.selectedServiceId);
        const newOrder = {
          id: 'GY-' + String(20261200 + state.orders.length + 1),
          serviceName: srv.name,
          price: srv.price,
          date: document.getElementById('booking-date').value,
          slot: document.getElementById('booking-slot').value,
          address: document.getElementById('booking-address').value,
          note: document.getElementById('booking-note').value,
          status: 'pending_dispatch',
          workerName: '',
          merchantName: '素净家政工作室'
        };
        state.orders.unshift(newOrder);
        document.getElementById('booking-note').value = '';
        closeBookingDrawer();
        state.tab.user = 'orders';
        showToast(`预约成功 ${newOrder.id}，已同步至商家端待派单`, '#0F3D2E');
        renderAll();
      });

      function renderAll() {
        renderChrome();
        renderSubNav();
        renderView();
      }

      document.querySelectorAll('.role-btn').forEach(btn => {
        btn.addEventListener('click', () => setRole(btn.getAttribute('data-switch-role')));
      });

      renderAll();
    })();
  </script>
</body>
</html>
