<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DCN Informática — Controle de Compras, Estoque e Garantia</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
    <style>
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: #f6f7f9;
            color: #111827;
        }
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #f3f4f6; }
        ::-webkit-scrollbar-thumb { background: #d1d5db; border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: #dc2626; }
        .fade-in { animation: fadeIn 0.2s ease-out forwards; }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @media print {
            body > *:not(#printReceiptArea) { display: none !important; }
            #printReceiptArea {
                display: block !important;
                position: static !important;
                width: 100% !important;
                margin: 0 !important;
                padding: 0 !important;
                background: #ffffff !important;
            }
            @page { size: A4; margin: 12mm; }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- Cabeçalho Superior -->
    <header class="sticky top-0 z-30 bg-white/95 backdrop-blur-md border-b border-gray-200 border-t-4 border-t-[#dc2626] shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between min-h-[82px] py-3 gap-4">
                <!-- Logomarca e Nome da Loja -->
                <div class="flex items-center gap-4 min-w-0">
                    <div id="headerLogoWrap" class="h-12 sm:h-14 min-w-[48px] max-w-[180px] rounded-xl bg-[#dc2626] flex items-center justify-center overflow-hidden shadow-sm shrink-0 px-2">
                        <img id="headerLogoImg" src="" alt="Logo da Loja" class="hidden h-full w-auto max-w-[170px] object-contain">
                        <i id="headerLogoIcon" data-lucide="cpu" class="w-7 h-7 text-white"></i>
                    </div>
                    <div class="min-w-0">
                        <div class="flex items-center gap-2 flex-wrap">
                            <h1 id="headerStoreName" class="font-extrabold text-xl sm:text-2xl leading-tight tracking-tight text-gray-900 truncate">
                                DCN <span class="text-[#dc2626]">Informática</span>
                            </h1>
                            <span id="syncBadge" onclick="syncPullFromSheets(true)" title="Clique para sincronizar agora"
                                class="cursor-pointer inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[11px] font-bold bg-gray-100 text-gray-600 border border-gray-200">
                                <span id="syncDot" class="w-2 h-2 rounded-full bg-gray-400"></span>
                                <span id="syncText">Nuvem</span>
                            </span>
                        </div>
                        <p id="headerStoreSubtitle" class="text-xs text-gray-500 font-medium truncate">
                            Controle de Compras, Estoque &amp; Garantia
                        </p>
                    </div>
                </div>

                <!-- Ações Rápidas (Desktop) -->
                <div class="hidden md:flex items-center gap-2.5">
                    <button onclick="openSettingsModal()" class="flex items-center gap-2 px-3.5 py-2.5 rounded-xl border border-gray-200 bg-white hover:bg-gray-50 text-sm font-semibold text-gray-700 transition">
                        <i data-lucide="settings" class="w-4 h-4 text-[#dc2626]"></i>
                        Configurações &amp; Loja
                    </button>
                    <button onclick="openBackupModal()" class="flex items-center gap-2 px-3.5 py-2.5 rounded-xl border border-gray-200 bg-white hover:bg-gray-50 text-sm font-semibold text-gray-700 transition">
                        <i data-lucide="database" class="w-4 h-4 text-gray-600"></i>
                        Backup
                    </button>
                    <button onclick="openQuickSellModal()" class="flex items-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold shadow-sm transition">
                        <i data-lucide="shopping-cart" class="w-4 h-4"></i>
                        Nova Venda
                    </button>
                    <button onclick="openPurchaseModal()" class="flex items-center gap-2 px-4 py-2.5 rounded-xl bg-[#dc2626] hover:bg-red-700 text-white text-sm font-bold shadow-sm transition">
                        <i data-lucide="plus" class="w-4 h-4"></i>
                        Registrar Compra
                    </button>
                </div>

                <!-- Ações Mobile (Ícones) -->
                <div class="flex md:hidden items-center gap-1.5">
                    <button onclick="syncPullFromSheets(true)" title="Sincronizar com Google Drive" class="p-2.5 rounded-xl border border-gray-200 bg-white text-gray-700">
                        <i data-lucide="refresh-cw" class="w-5 h-5 text-emerald-600"></i>
                    </button>
                    <button onclick="openSettingsModal()" title="Configurações & Loja" class="p-2.5 rounded-xl border border-gray-200 bg-white text-gray-700">
                        <i data-lucide="settings" class="w-5 h-5 text-[#dc2626]"></i>
                    </button>
                    <button onclick="openBackupModal()" title="Backup" class="p-2.5 rounded-xl border border-gray-200 bg-white text-gray-700">
                        <i data-lucide="database" class="w-5 h-5"></i>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Conteúdo Principal -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 pb-28 md:pb-10 space-y-6">

        <!-- Cards de Resumo (Dashboard) -->
        <section class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
            <div class="bg-white rounded-2xl border border-gray-200/80 p-4 sm:p-5 shadow-sm">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-semibold uppercase tracking-wider text-gray-500">Em Estoque</span>
                    <span class="p-2 rounded-lg bg-red-50 text-[#dc2626]"><i data-lucide="package" class="w-4 h-4"></i></span>
                </div>
                <p id="statAvailableCount" class="text-2xl font-extrabold text-gray-900">0</p>
                <p id="statPendingCount" class="text-xs text-gray-500 mt-1">0 a receber</p>
            </div>

            <div class="bg-white rounded-2xl border border-gray-200/80 p-4 sm:p-5 shadow-sm">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-semibold uppercase tracking-wider text-gray-500">Investido (Custo)</span>
                    <span class="p-2 rounded-lg bg-gray-100 text-gray-800"><i data-lucide="wallet" class="w-4 h-4"></i></span>
                </div>
                <p id="statTotalCost" class="text-xl sm:text-2xl font-extrabold text-gray-900">R$ 0,00</p>
                <p class="text-xs text-gray-500 mt-1">Estoque + a receber</p>
            </div>

            <div class="bg-white rounded-2xl border border-gray-200/80 p-4 sm:p-5 shadow-sm">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-semibold uppercase tracking-wider text-gray-500">Vendido (Total)</span>
                    <span class="p-2 rounded-lg bg-emerald-50 text-emerald-700"><i data-lucide="badge-dollar-sign" class="w-4 h-4"></i></span>
                </div>
                <p id="statTotalSold" class="text-xl sm:text-2xl font-extrabold text-emerald-700">R$ 0,00</p>
                <p id="statSoldCount" class="text-xs text-gray-500 mt-1">0 venda(s)</p>
            </div>

            <div class="bg-white rounded-2xl border border-gray-200/80 p-4 sm:p-5 shadow-sm">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-semibold uppercase tracking-wider text-gray-500">Lucro Estimado</span>
                    <span class="p-2 rounded-lg bg-gray-900 text-white"><i data-lucide="trending-up" class="w-4 h-4"></i></span>
                </div>
                <p id="statTotalProfit" class="text-xl sm:text-2xl font-extrabold text-gray-900">R$ 0,00</p>
                <p class="text-xs text-gray-500 mt-1">Margem sobre compras</p>
            </div>
        </section>

        <!-- Abas e Busca -->
        <section class="flex flex-col md:flex-row md:items-center justify-between gap-3 bg-white p-3 rounded-2xl border border-gray-200/80 shadow-sm">
            <div class="flex flex-wrap items-center gap-2">
                <button onclick="setTab('pending')" id="tabPending" class="px-4 py-2 rounded-xl text-sm font-bold transition flex items-center gap-2 bg-[#dc2626] text-white">
                    <i data-lucide="truck" class="w-4 h-4"></i>
                    Compras / A Receber
                    <span id="badgePending" class="px-2 py-0.5 text-xs rounded-full bg-white/20">0</span>
                </button>
                <button onclick="setTab('available')" id="tabAvailable" class="px-4 py-2 rounded-xl text-sm font-bold transition flex items-center gap-2 bg-gray-100 text-gray-700 hover:bg-gray-200">
                    <i data-lucide="check-circle-2" class="w-4 h-4"></i>
                    Disponíveis à Venda
                    <span id="badgeAvailable" class="px-2 py-0.5 text-xs rounded-full bg-gray-300 text-gray-800">0</span>
                </button>
                <button onclick="setTab('sold')" id="tabSold" class="px-4 py-2 rounded-xl text-sm font-bold transition flex items-center gap-2 bg-gray-100 text-gray-700 hover:bg-gray-200">
                    <i data-lucide="receipt" class="w-4 h-4"></i>
                    Vendidos
                    <span id="badgeSold" class="px-2 py-0.5 text-xs rounded-full bg-gray-300 text-gray-800">0</span>
                </button>
            </div>

            <div class="relative w-full md:w-80">
                <i data-lucide="search" class="w-4 h-4 text-gray-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                <input id="searchInput" type="text" oninput="renderPurchases()" placeholder="Buscar produto, S/N, fornecedor ou cliente..."
                    class="w-full pl-10 pr-4 py-2 rounded-xl border border-gray-200 text-sm focus:outline-none focus:ring-2 focus:ring-[#dc2626]/30 focus:border-[#dc2626]">
            </div>
        </section>

        <!-- Lista de Produtos -->
        <section id="purchasesGrid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4"></section>

        <!-- Estado Vazio -->
        <section id="emptyState" class="hidden bg-white rounded-2xl border border-dashed border-gray-300 p-10 text-center">
            <div class="w-14 h-14 mx-auto rounded-2xl bg-red-50 text-[#dc2626] flex items-center justify-center mb-3">
                <i data-lucide="package-open" class="w-7 h-7"></i>
            </div>
            <h3 class="text-base font-bold text-gray-900">Nenhum item encontrado nesta aba</h3>
            <p class="text-sm text-gray-500 mt-1">Cadastre uma nova compra ou altere a aba selecionada.</p>
            <button onclick="openPurchaseModal()" class="mt-4 inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-[#dc2626] hover:bg-red-700 text-white text-sm font-bold transition">
                <i data-lucide="plus" class="w-4 h-4"></i>
                Registrar Primeira Compra
            </button>
        </section>
    </main>

    <!-- Barra Fixa Mobile -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white border-t border-gray-200 px-4 py-3 flex items-center gap-3 shadow-lg">
        <button onclick="openQuickSellModal()" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-emerald-600 text-white text-sm font-bold">
            <i data-lucide="shopping-cart" class="w-4 h-4"></i>
            Nova Venda
        </button>
        <button onclick="openPurchaseModal()" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-[#dc2626] text-white text-sm font-bold">
            <i data-lucide="plus" class="w-4 h-4"></i>
            Nova Compra
        </button>
    </div>

    <!-- Modal: Registrar / Editar Compra -->
    <div id="purchaseModal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-3 sm:p-6">
        <div class="bg-white w-full max-w-2xl rounded-2xl shadow-2xl max-h-[92vh] flex flex-col overflow-hidden fade-in">
            <div class="px-6 py-4 border-b border-gray-200 flex items-center justify-between bg-white">
                <div class="flex items-center gap-3">
                    <span class="p-2 rounded-xl bg-red-50 text-[#dc2626]"><i data-lucide="shopping-bag" class="w-5 h-5"></i></span>
                    <h2 id="purchaseModalTitle" class="text-lg font-extrabold text-gray-900">Registrar Nova Compra</h2>
                </div>
                <button onclick="closePurchaseModal()" class="p-2 rounded-lg text-gray-400 hover:text-gray-700 hover:bg-gray-100">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <form id="purchaseForm" onsubmit="savePurchase(event)" class="flex-1 overflow-y-auto p-6 space-y-5">
                <input type="hidden" id="editPurchaseId">

                <!-- Fotos e Leitura S/N com IA -->
                <div class="bg-gray-50 rounded-2xl border border-gray-200 p-4 space-y-3">
                    <div class="flex items-start justify-between gap-2">
                        <div>
                            <h3 class="text-xs font-extrabold uppercase tracking-wider text-gray-800">Fotos do Produto / Etiqueta S/N</h3>
                            <p class="text-xs text-gray-500 mt-0.5">Envie até 4 fotos. A leitura automática usa a IA do Gemini (se configurada) ou OCR local.</p>
                        </div>
                        <span id="photoCounter" class="text-xs font-bold px-2.5 py-1 rounded-full bg-white border border-gray-200 text-gray-700">0/4</span>
                    </div>

                    <div id="photoPreviewGrid" class="flex flex-wrap gap-2.5"></div>

                    <div class="flex flex-wrap items-center gap-2">
                        <label class="cursor-pointer inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-white border border-gray-300 hover:bg-gray-50 text-xs font-bold text-gray-800 transition">
                            <i data-lucide="camera" class="w-4 h-4 text-[#dc2626]"></i>
                            Adicionar Fotos
                            <input id="photoInput" type="file" accept="image/*" multiple class="hidden" onchange="handlePhotoUpload(event
