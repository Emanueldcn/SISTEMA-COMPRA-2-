<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>DCN Informática — Controle de Compras</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Tesseract.js v5 (OCR local gratuito para leitura automática de S/N) -->
    <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
    <style>
        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #f6f7f9;
            color: #111827;
        }
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f3f4f6;
        }
        ::-webkit-scrollbar-thumb {
            background: #d1d5db;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #dc2626;
        }
        .fade-in {
            animation: fadeIn 0.2s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @media print {
            body > *:not(#printReceiptArea) {
                display: none !important;
            }
            #printReceiptArea {
                display: block !important;
                position: static !important;
                width: 100% !important;
                padding: 0 !important;
                margin: 0 !important;
                background: #fff !important;
            }
            @page {
                size: A4;
                margin: 12mm;
            }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col pb-24 md:pb-10">

    <!-- Cabeçalho Superior -->
    <header class="sticky top-0 z-30 bg-white/95 backdrop-blur-md border-b border-[#e5e7eb] border-t-4 border-t-[#dc2626] shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between min-h-[76px] py-2.5 gap-4">
                <!-- Logo / Identidade Visual -->
                <div class="flex items-center gap-3.5 min-w-0">
                    <div id="headerLogoWrap" class="h-12 w-12 rounded-2xl bg-[#dc2626] flex items-center justify-center shadow-md shadow-red-600/20 overflow-hidden shrink-0 transition-all">
                        <img id="headerLogoImg" src="" alt="Logo da loja" class="hidden h-full w-auto max-w-[180px] object-contain">
                        <i id="headerLogoIcon" data-lucide="cpu" class="w-6 h-6 text-white"></i>
                    </div>
                    <div class="min-w-0">
                        <h1 id="headerStoreName" class="font-extrabold text-xl leading-tight tracking-tight text-[#111827] truncate">
                            DCN <span class="text-[#dc2626]">Informática</span>
                        </h1>
                        <p id="headerStoreSubtitle" class="text-xs text-[#6b7280] font-medium truncate mt-0.5">Controle de Compras, Custos & S/N</p>
                    </div>
                </div>

                <!-- Ações Rápidas (Desktop) -->
                <div class="hidden md:flex items-center gap-2.5">
                    <button onclick="openSettingsModal()" class="flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold bg-white hover:bg-gray-50 hover:border-red-200 border border-[#e5e7eb] text-[#374151] shadow-sm transition">
                        <i data-lucide="settings" class="w-4 h-4 text-[#dc2626]"></i>
                        Configurações & Loja
                    </button>
                    <button onclick="openBackupModal()" class="flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold bg-white hover:bg-gray-50 hover:border-red-200 border border-[#e5e7eb] text-[#374151] shadow-sm transition">
                        <i data-lucide="database" class="w-4 h-4 text-[#dc2626]"></i>
                        Backup / Exportar
                    </button>
                    <button onclick="openNewSalePicker()" class="flex items-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold bg-emerald-600 hover:bg-emerald-700 text-white shadow-md shadow-emerald-600/20 transition">
                        <i data-lucide="shopping-cart" class="w-4 h-4"></i>
                        Nova Venda
                    </button>
                    <button onclick="openPurchaseModal()" class="flex items-center gap-2 px-5 py-2.5 rounded-xl text-sm font-semibold bg-[#dc2626] hover:bg-[#b91c1c] text-white shadow-md shadow-red-600/20 transition">
                        <i data-lucide="plus" class="w-4 h-4"></i>
                        Registrar Compra
                    </button>
                </div>

                <!-- Ações Rápidas (Mobile) -->
                <div class="flex md:hidden items-center gap-1.5">
                    <button onclick="openSettingsModal()" aria-label="Configurações" class="p-2.5 rounded-xl bg-white border border-[#e5e7eb] text-[#374151] hover:text-[#dc2626] shadow-sm">
                        <i data-lucide="settings" class="w-5 h-5"></i>
                    </button>
                    <button onclick="openBackupModal()" aria-label="Backup" class="p-2.5 rounded-xl bg-white border border-[#e5e7eb] text-[#374151] hover:text-[#dc2626] shadow-sm">
                        <i data-lucide="database" class="w-5 h-5"></i>
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Conteúdo Principal -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 pt-6 space-y-6">

        <!-- Dashboard Financeiro -->
        <section class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
            <div class="bg-white border border-[#e5e7eb] rounded-2xl p-4 sm:p-5 shadow-sm">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-semibold text-[#6b7280] uppercase tracking-wider">Produtos</span>
                    <div class="w-8 h-8 rounded-lg bg-red-50 flex items-center justify-center">
                        <i data-lucide="package" class="w-4 h-4 text-[#dc2626]"></i>
                    </div>
                </div>
                <p id="statTotalProducts" class="text-2xl sm:text-3xl font-extrabold text-[#111827]">0</p>
                <p id="statTotalUnits" class="text-xs text-[#6b7280] mt-1">0 unidades nesta aba</p>
            </div>

            <div class="bg-white border border-[#e5e7eb] rounded-2xl p-4 sm:p-5 shadow-sm">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-semibold text-[#6b7280] uppercase tracking-wider">Investido (Custo)</span>
                    <div class="w-8 h-8 rounded-lg bg-gray-100 flex items-center justify-center">
                        <i data-lucide="arrow-down-right" class="w-4 h-4 text-[#111827]"></i>
                    </div>
                </div>
                <p id="statTotalCost" class="text-xl sm:text-2xl font-extrabold text-[#111827]">R$ 0,00</p>
                <p class="text-xs text-[#6b7280] mt-1">Soma dos custos</p>
            </div>

            <div class="bg-white border border-[#e5e7eb] rounded-2xl p-4 sm:p-5 shadow-sm">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-semibold text-[#6b7280] uppercase tracking-wider">Potencial Venda</span>
                    <div class="w-8 h-8 rounded-lg bg-gray-100 flex items-center justify-center">
                        <i data-lucide="tag" class="w-4 h-4 text-[#111827]"></i>
                    </div>
                </div>
                <p id="statTotalSale" class="text-xl sm:text-2xl font-extrabold text-[#111827]">R$ 0,00</p>
                <p class="text-xs text-[#6b7280] mt-1">Preço de venda total</p>
            </div>

            <div class="bg-white border border-[#e5e7eb] border-l-4 border-l-[#dc2626] rounded-2xl p-4 sm:p-5 shadow-sm">
                <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-semibold text-[#6b7280] uppercase tracking-wider">Lucro Estimado</span>
                    <div class="w-8 h-8 rounded-lg bg-red-50 flex items-center justify-center">
                        <i data-lucide="trending-up" class="w-4 h-4 text-[#dc2626]"></i>
                    </div>
                </div>
                <p id="statTotalProfit" class="text-xl sm:text-2xl font-extrabold text-[#dc2626]">R$ 0,00</p>
                <p id="statAvgMargin" class="text-xs text-[#6b7280] mt-1">Markup médio: 0%</p>
            </div>
        </section>

        <!-- Abas de Status: Compras / A Receber vs Disponíveis à Venda vs Vendidos -->
        <section class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div class="inline-flex flex-wrap bg-white border border-[#e5e7eb] p-1 rounded-2xl shadow-sm w-full sm:w-auto">
                <button id="viewTabPending" onclick="switchViewTab('pending')" class="flex-1 sm:flex-none flex items-center justify-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold bg-[#dc2626] text-white transition">
                    <i data-lucide="clock" class="w-4 h-4"></i>
                    <span>Compras / A Receber</span>
                    <span id="badgePendingCount" class="px-2 py-0.5 text-xs rounded-full bg-white/20 text-white">0</span>
                </button>
                <button id="viewTabAvailable" onclick="switchViewTab('available')" class="flex-1 sm:flex-none flex items-center justify-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold text-[#6b7280] hover:text-[#111827] transition">
                    <i data-lucide="check-circle-2" class="w-4 h-4"></i>
                    <span>Disponíveis à Venda</span>
                    <span id="badgeAvailableCount" class="px-2 py-0.5 text-xs rounded-full bg-gray-100 text-[#374151]">0</span>
                </button>
                <button id="viewTabSold" onclick="switchViewTab('sold')" class="flex-1 sm:flex-none flex items-center justify-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold text-[#6b7280] hover:text-[#111827] transition">
                    <i data-lucide="receipt" class="w-4 h-4"></i>
                    <span>Vendidos</span>
                    <span id="badgeSoldCount" class="px-2 py-0.5 text-xs rounded-full bg-gray-100 text-[#374151]">0</span>
                </button>
            </div>
        </section>

        <!-- Barra de Busca e Filtros -->
        <section class="bg-white border border-[#e5e7eb] rounded-2xl p-3 sm:p-4 shadow-sm flex flex-col sm:flex-row gap-3">
            <div class="relative flex-1">
                <i data-lucide="search" class="w-4 h-4 text-[#9ca3af] absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                <input type="text" id="searchInput" oninput="renderPurchases()" placeholder="Buscar por produto, S/N, nº do pedido ou fornecedor..." class="w-full pl-10 pr-4 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] placeholder-[#9ca3af] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
            </div>
            <div class="flex gap-2">
                <select id="filterPlatform" onchange="renderPurchases()" class="flex-1 sm:w-48 px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                    <option value="">Todas as plataformas</option>
                </select>
                <select id="sortSelect" onchange="renderPurchases()" class="flex-1 sm:w-44 px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                    <option value="newest">Mais recentes</option>
                    <option value="oldest">Mais antigos</option>
                    <option value="cost_desc">Maior custo</option>
                    <option value="profit_desc">Maior lucro</option>
                </select>
            </div>
        </section>

        <!-- Lista / Grade de Produtos -->
        <section id="purchasesGrid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4">
            <!-- Cards gerados via JS -->
        </section>

        <!-- Estado Vazio -->
        <div id="emptyState" class="hidden bg-white border border-dashed border-[#d1d5db] rounded-2xl p-10 text-center">
            <div class="w-14 h-14 rounded-2xl bg-red-50 text-[#dc2626] flex items-center justify-center mx-auto mb-3">
                <i data-lucide="package-open" class="w-7 h-7"></i>
            </div>
            <h3 id="emptyStateTitle" class="font-bold text-[#111827] text-lg">Nenhum produto encontrado</h3>
            <p id="emptyStateSubtitle" class="text-sm text-[#6b7280] mt-1 max-w-md mx-auto">Registre sua primeira compra para controlar custos, preços de venda, número de série e garantia.</p>
            <button onclick="openPurchaseModal()" class="mt-4 inline-flex items-center gap-2 px-5 py-2.5 rounded-xl text-sm font-semibold bg-[#dc2626] hover:bg-[#b91c1c] text-white shadow-sm shadow-red-600/20 transition">
                <i data-lucide="plus" class="w-4 h-4"></i>
                Registrar Compra
            </button>
        </div>
    </main>

    <!-- Botão Flutuante (Mobile) -->
    <div class="md:hidden fixed bottom-5 right-5 z-30 flex items-center gap-2">
        <button onclick="openNewSalePicker()" class="flex items-center gap-1.5 px-4 py-3.5 rounded-full bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-semibold shadow-lg shadow-emerald-600/30 transition">
            <i data-lucide="shopping-cart" class="w-4 h-4"></i>
            <span>Nova Venda</span>
        </button>
        <button onclick="openPurchaseModal()" class="flex items-center gap-1.5 px-4 py-3.5 rounded-full bg-[#dc2626] hover:bg-[#b91c1c] text-white text-sm font-semibold shadow-lg shadow-red-600/30 transition">
            <i data-lucide="plus" class="w-4 h-4"></i>
            <span>Compra</span>
        </button>
    </div>

    <!-- Modal: Selecionar Produto para Nova Venda -->
    <div id="newSalePickerModal" class="hidden fixed inset-0 z-50 bg-black/50 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
        <div class="bg-white w-full sm:max-w-lg sm:rounded-2xl rounded-t-3xl max-h-[85vh] flex flex-col shadow-2xl fade-in">
            <div class="flex items-center justify-between px-5 py-4 border-b border-[#e5e7eb]">
                <div class="flex items-center gap-2.5">
                    <div class="w-9 h-9 rounded-xl bg-emerald-50 text-emerald-700 flex items-center justify-center">
                        <i data-lucide="shopping-cart" class="w-4 h-4"></i>
                    </div>
                    <div>
                        <h2 class="font-bold text-[#111827] text-base">Nova Venda</h2>
                        <p class="text-xs text-[#6b7280]">Selecione um produto disponível em estoque</p>
                    </div>
                </div>
                <button onclick="closeNewSalePicker()" class="p-2 rounded-xl text-[#6b7280] hover:bg-gray-100 hover:text-[#111827] transition">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div class="p-4 border-b border-[#e5e7eb]">
                <input type="text" id="newSaleSearchInput" oninput="renderNewSalePicker()" placeholder="Buscar produto ou S/N..." class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-emerald-600/20 focus:border-emerald-600">
            </div>
            <div id="newSalePickerList" class="flex-1 overflow-y-auto p-4 space-y-2.5"></div>
        </div>
    </div>

    <!-- Modal: Registrar / Editar Compra -->
    <div id="purchaseModal" class="hidden fixed inset-0 z-50 bg-black/50 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
        <div class="bg-white w-full sm:max-w-2xl sm:rounded-2xl rounded-t-3xl max-h-[92vh] flex flex-col shadow-2xl fade-in">
            <div class="flex items-center justify-between px-5 py-4 border-b border-[#e5e7eb]">
                <div class="flex items-center gap-2.5">
                    <div class="w-9 h-9 rounded-xl bg-red-50 text-[#dc2626] flex items-center justify-center">
                        <i data-lucide="shopping-bag" class="w-4 h-4"></i>
                    </div>
                    <h2 id="purchaseModalTitle" class="font-bold text-[#111827] text-base">Registrar Nova Compra</h2>
                </div>
                <button onclick="closePurchaseModal()" class="p-2 rounded-xl text-[#6b7280] hover:bg-gray-100 hover:text-[#111827] transition">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <form id="purchaseForm" onsubmit="savePurchase(event)" class="flex-1 overflow-y-auto p-5 space-y-5">
                <input type="hidden" id="editId">

                <!-- Fotos do Produto (até 4) + Leitura de S/N -->
                <div class="bg-[#f9fafb] border border-[#e5e7eb] rounded-2xl p-4 space-y-3">
                    <div class="flex items-center justify-between gap-2">
                        <div>
                            <label class="block text-xs font-bold text-[#111827] uppercase tracking-wider">Fotos do Produto / Etiqueta S/N</label>
                            <p class="text-[11px] text-[#6b7280]">Envie até 4 fotos. A leitura automática busca por S/N, SN ou Número de Série.</p>
                        </div>
                        <span id="photoCounter" class="text-xs font-bold px-2.5 py-1 rounded-full bg-white border border-[#e5e7eb] text-[#374151]">0/4</span>
                    </div>

                    <div id="photosPreviewGrid" class="grid grid-cols-4 gap-2.5">
                        <!-- Miniaturas preenchidas via JS -->
                    </div>

                    <input type="file" id="photoInput" accept="image/*" multiple class="hidden" onchange="handlePhotoUpload(event)">

                    <div class="flex flex-wrap items-center gap-2">
                        <button type="button" id="addPhotoBtn" onclick="document.getElementById('photoInput').click()" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-white hover:bg-red-50 hover:text-[#dc2626] border border-[#e5e7eb] hover:border-red-200 text-xs font-semibold text-[#374151] transition">
                            <i data-lucide="camera" class="w-4 h-4"></i>
                            Adicionar Fotos
                        </button>
                        <button type="button" id="scanSerialBtn" onclick="detectSerialFromPhotos(true)" class="hidden inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-[#111827] hover:bg-[#374151] text-white text-xs font-semibold transition">
                            <i data-lucide="scan-line" class="w-4 h-4"></i>
                            Ler S/N das fotos
                        </button>
                    </div>

                    <div id="serialScanStatus" class="hidden text-xs font-medium px-3 py-2 rounded-xl"></div>
                    <div id="serialScanProgressWrap" class="hidden w-full bg-gray-200 rounded-full h-1.5 overflow-hidden">
                        <div id="serialScanProgressBar" class="bg-[#dc2626] h-1.5 rounded-full transition-all duration-150" style="width: 0%"></div>
                    </div>
                </div>

                <!-- Dados Principais -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Nome / Modelo do Produto *</label>
                        <input type="text" id="productName" required placeholder="Ex: SSD NVMe Kingston 1TB, Placa-Mãe B550M..." class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Plataforma *</label>
                        <select id="platformSelect" required class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]"></select>
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Fornecedor</label>
                        <div class="flex gap-2">
                            <select id="supplierSelect" class="flex-1 min-w-0 px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]"></select>
                            <button type="button" onclick="toggleQuickAddSupplier()" title="Adicionar novo fornecedor" class="px-3 py-2.5 rounded-xl bg-red-50 hover:bg-[#dc2626] text-[#dc2626] hover:text-white border border-red-200 text-xs font-semibold transition flex items-center gap-1 shrink-0">
                                <i data-lucide="plus" class="w-4 h-4"></i>
                                <span class="hidden sm:inline">Novo</span>
                            </button>
                        </div>
                        <div id="quickSupplierBox" class="hidden mt-2 flex gap-2">
                            <input type="text" id="quickSupplierInput" placeholder="Nome do novo fornecedor..." onkeydown="if(event.key==='Enter'){event.preventDefault();saveQuickSupplier();}" class="flex-1 min-w-0 px-3 py-2 bg-white border border-[#e5e7eb] rounded-xl text-xs text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                            <button type="button" onclick="saveQuickSupplier()" class="px-3 py-2 rounded-xl bg-[#111827] hover:bg-[#374151] text-white text-xs font-semibold transition shrink-0">Salvar</button>
                        </div>
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Nº do Pedido</label>
                        <input type="text" id="orderNumber" placeholder="Ex: #20000084920" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Número de Série (S/N)</label>
                        <input type="text" id="serialNumber" placeholder="Preenchido automático ou manual" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm font-mono text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Data da Compra *</label>
                        <input type="date" id="purchaseDate" required class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Quantidade</label>
                        <input type="number" id="quantity" min="1" value="1" oninput="updateLiveProfit()" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Garantia</label>
                        <select id="warrantyMonths" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                            <option value="0">Sem garantia</option>
                            <option value="3">3 meses (90 dias)</option>
                            <option value="6">6 meses</option>
                            <option value="12" selected>12 meses (1 ano)</option>
                            <option value="24">24 meses (2 anos)</option>
                            <option value="36">36 meses (3 anos)</option>
                        </select>
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Status de Recebimento</label>
                        <select id="receivedStatus" onchange="toggleReceivedDateInput()" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                            <option value="false">A Receber (Compra)</option>
                            <option value="true">Recebido (Disponível à Venda)</option>
                        </select>
                    </div>

                    <div id="receivedDateWrapper" class="hidden sm:col-span-2">
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Data de Recebimento (início da garantia)</label>
                        <input type="date" id="receivedDateInput" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                    </div>
                </div>

                <!-- Valores Financeiros -->
                <div class="bg-[#f9fafb] border border-[#e5e7eb] rounded-2xl p-4 space-y-3">
                    <h3 class="text-xs font-bold text-[#111827] uppercase tracking-wider">Controle de Custo, Venda & Lucro</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-semibold text-[#374151] mb-1">Preço de Custo (Unitário R$)</label>
                            <input type="number" id="costPrice" step="0.01" min="0" placeholder="0.00" oninput="updateLiveProfit()" class="w-full px-3.5 py-2.5 bg-white border border-[#e5e7eb] rounded-xl text-sm font-semibold text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-[#374151] mb-1">Preço de Venda (Unitário R$)</label>
                            <input type="number" id="salePrice" step="0.01" min="0" placeholder="0.00" oninput="updateLiveProfit()" class="w-full px-3.5 py-2.5 bg-white border border-[#e5e7eb] rounded-xl text-sm font-semibold text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                        </div>
                    </div>

                    <!-- Resumo em Tempo Real -->
                    <div class="grid grid-cols-3 gap-2 pt-1">
                        <div class="bg-white border border-[#e5e7eb] rounded-xl p-2.5 text-center">
                            <p class="text-[10px] font-semibold text-[#6b7280] uppercase">Lucro Unit.</p>
                            <p id="liveUnitProfit" class="text-sm font-extrabold text-[#111827] mt-0.5">R$ 0,00</p>
                        </div>
                        <div class="bg-white border border-[#e5e7eb] rounded-xl p-2.5 text-center">
                            <p class="text-[10px] font-semibold text-[#6b7280] uppercase">Markup (%)</p>
                            <p id="liveMarkup" class="text-sm font-extrabold text-[#dc2626] mt-0.5">0%</p>
                        </div>
                        <div class="bg-white border border-[#e5e7eb] rounded-xl p-2.5 text-center">
                            <p class="text-[10px] font-semibold text-[#6b7280] uppercase">Lucro Total</p>
                            <p id="liveTotalProfit" class="text-sm font-extrabold text-[#111827] mt-0.5">R$ 0,00</p>
                        </div>
                    </div>
                </div>

                <!-- Observações -->
                <div>
                    <label class="block text-xs font-semibold text-[#374151] mb-1">Observações</label>
                    <textarea id="notes" rows="2" placeholder="Detalhes da nota fiscal, rastreio, condição da caixa..." class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]"></textarea>
                </div>

                <div class="flex items-center justify-end gap-2 pt-2 border-t border-[#e5e7eb]">
                    <button type="button" onclick="closePurchaseModal()" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-[#374151] bg-white hover:bg-gray-50 border border-[#e5e7eb] transition">
                        Cancelar
                    </button>
                    <button type="submit" class="px-5 py-2.5 rounded-xl text-sm font-semibold bg-[#dc2626] hover:bg-[#b91c1c] text-white shadow-sm shadow-red-600/20 transition flex items-center gap-2">
                        <i data-lucide="check" class="w-4 h-4"></i>
                        Salvar Registro
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal: Configurações (Plataformas, Fornecedores & Dados da Loja) -->
    <div id="settingsModal" class="hidden fixed inset-0 z-50 bg-black/50 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
        <div class="bg-white w-full sm:max-w-lg sm:rounded-2xl rounded-t-3xl max-h-[88vh] flex flex-col shadow-2xl fade-in">
            <div class="flex items-center justify-between px-5 py-4 border-b border-[#e5e7eb]">
                <h2 class="font-bold text-[#111827] text-base">Configurações & Loja</h2>
                <button onclick="closeSettingsModal()" class="p-2 rounded-xl text-[#6b7280] hover:bg-gray-100 hover:text-[#111827] transition">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <!-- Abas -->
            <div class="flex border-b border-[#e5e7eb] px-5 pt-2 gap-4 bg-white overflow-x-auto">
                <button id="tabBtnPlatforms" onclick="switchSettingsTab('platforms')" class="pb-2.5 text-sm font-semibold border-b-2 border-[#dc2626] text-[#dc2626] transition whitespace-nowrap">
                    Plataformas
                </button>
                <button id="tabBtnSuppliers" onclick="switchSettingsTab('suppliers')" class="pb-2.5 text-sm font-semibold border-b-2 border-transparent text-[#6b7280] hover:text-[#111827] transition whitespace-nowrap">
                    Fornecedores
                </button>
                <button id="tabBtnStore" onclick="switchSettingsTab('store')" class="pb-2.5 text-sm font-semibold border-b-2 border-transparent text-[#6b7280] hover:text-[#111827] transition whitespace-nowrap">
                    Dados da Loja
                </button>
            </div>

            <div class="flex-1 overflow-y-auto p-5">
                <!-- Aba Plataformas -->
                <div id="tabPlatforms" class="space-y-4">
                    <form onsubmit="addPlatform(event)" class="flex gap-2">
                        <input type="text" id="newPlatformInput" placeholder="Ex: Shopee, AliExpress, Loja Física..." class="flex-1 px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                        <button type="submit" class="px-4 py-2.5 bg-[#dc2626] hover:bg-[#b91c1c] text-white rounded-xl text-sm font-semibold transition">Adicionar</button>
                    </form>
                    <ul id="platformsList" class="divide-y divide-[#e5e7eb] border border-[#e5e7eb] rounded-xl overflow-hidden"></ul>
                </div>

                <!-- Aba Fornecedores -->
                <div id="tabSuppliers" class="hidden space-y-4">
                    <form onsubmit="addSupplier(event)" class="flex gap-2">
                        <input type="text" id="newSupplierInput" placeholder="Nome do fornecedor..." class="flex-1 px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                        <button type="submit" class="px-4 py-2.5 bg-[#dc2626] hover:bg-[#b91c1c] text-white rounded-xl text-sm font-semibold transition">Adicionar</button>
                    </form>
                    <ul id="suppliersList" class="divide-y divide-[#e5e7eb] border border-[#e5e7eb] rounded-xl overflow-hidden"></ul>
                </div>

                <!-- Aba Dados da Loja -->
                <div id="tabStore" class="hidden space-y-4">
                    <form onsubmit="saveStoreInfo(event)" class="space-y-4">
                        <div class="flex items-center gap-4 p-3.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-2xl">
                            <div class="w-16 h-16 rounded-xl bg-white border border-[#e5e7eb] flex items-center justify-center overflow-hidden shrink-0">
                                <img id="storeLogoPreview" src="" alt="Logomarca" class="hidden w-full h-full object-contain p-1">
                                <i id="storeLogoPlaceholder" data-lucide="image" class="w-6 h-6 text-[#9ca3af]"></i>
                            </div>
                            <div class="flex-1 min-w-0">
                                <p class="text-xs font-semibold text-[#111827] mb-1">Logomarca da Loja</p>
                                <p class="text-[11px] text-[#6b7280] mb-2">Aparece no cabeçalho do sistema.</p>
                                <div class="flex flex-wrap gap-2">
                                    <input type="file" id="storeLogoInput" accept="image/*" class="hidden" onchange="handleStoreLogoUpload(event)">
                                    <button type="button" onclick="document.getElementById('storeLogoInput').click()" class="px-3 py-1.5 bg-white hover:bg-red-50 hover:text-[#dc2626] border border-[#e5e7eb] hover:border-red-200 rounded-lg text-xs font-semibold text-[#374151] transition">
                                        Enviar Logo
                                    </button>
                                    <button type="button" id="removeStoreLogoBtn" onclick="removeStoreLogo()" class="hidden px-3 py-1.5 bg-red-50 hover:bg-[#dc2626] text-[#dc2626] hover:text-white border border-red-200 rounded-lg text-xs font-semibold transition">
                                        Remover
                                    </button>
                                </div>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <div class="sm:col-span-2">
                                <label class="block text-xs font-semibold text-[#374151] mb-1">Nome da Loja *</label>
                                <input type="text" id="storeNameInput" required placeholder="Ex: DCN Informática" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                            </div>
                            <div class="sm:col-span-2">
                                <label class="block text-xs font-semibold text-[#374151] mb-1">Subtítulo / Slogan</label>
                                <input type="text" id="storeSubtitleInput" placeholder="Ex: Controle de Compras, Custos & S/N" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-[#374151] mb-1">CNPJ / CPF</label>
                                <input type="text" id="storeDocInput" placeholder="00.000.000/0001-00" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-[#374151] mb-1">Telefone / WhatsApp</label>
                                <input type="text" id="storePhoneInput" placeholder="(00) 00000-0000" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                            </div>
                            <div class="sm:col-span-2">
                                <label class="block text-xs font-semibold text-[#374151] mb-1">E-mail</label>
                                <input type="email" id="storeEmailInput" placeholder="contato@dcninformatica.com.br" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                            </div>
                            <div class="sm:col-span-2">
                                <label class="block text-xs font-semibold text-[#374151] mb-1">Endereço</label>
                                <input type="text" id="storeAddressInput" placeholder="Rua, número, bairro, cidade - UF" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                            </div>
                        </div>

                        <div class="flex justify-end pt-2">
                            <button type="submit" class="px-5 py-2.5 bg-[#dc2626] hover:bg-[#b91c1c] text-white rounded-xl text-sm font-semibold shadow-sm shadow-red-600/20 transition flex items-center gap-2">
                                <i data-lucide="check" class="w-4 h-4"></i>
                                Salvar Dados da Loja
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal: Backup / Exportar -->
    <div id="backupModal" class="hidden fixed inset-0 z-50 bg-black/50 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
        <div class="bg-white w-full sm:max-w-md sm:rounded-2xl rounded-t-3xl shadow-2xl fade-in">
            <div class="flex items-center justify-between px-5 py-4 border-b border-[#e5e7eb]">
                <h2 class="font-bold text-[#111827] text-base">Backup & Exportação</h2>
                <button onclick="closeBackupModal()" class="p-2 rounded-xl text-[#6b7280] hover:bg-gray-100 hover:text-[#111827] transition">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div class="p-5 space-y-3">
                <p class="text-xs text-[#6b7280]">Exporte seus registros para não perder nada ao trocar de navegador ou aparelho.</p>
                <button onclick="exportJSON()" class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-[#dc2626] hover:bg-[#b91c1c] text-white text-sm font-semibold transition">
                    <i data-lucide="download" class="w-4 h-4"></i>
                    Baixar Backup Completo (JSON)
                </button>
                <button onclick="exportCSV()" class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-[#111827] hover:bg-[#374151] text-white text-sm font-semibold transition">
                    <i data-lucide="file-spreadsheet" class="w-4 h-4"></i>
                    Exportar Planilha (CSV / Excel)
                </button>
                <div class="pt-2 border-t border-[#e5e7eb]">
                    <input type="file" id="importJsonInput" accept=".json,application/json" class="hidden" onchange="importJSON(event)">
                    <button onclick="document.getElementById('importJsonInput').click()" class="w-full flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-white hover:bg-gray-50 border border-[#e5e7eb] text-[#374151] text-sm font-semibold transition">
                        <i data-lucide="upload" class="w-4 h-4"></i>
                        Restaurar Backup (JSON)
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal: Confirmação -->
    <div id="confirmModal" class="hidden fixed inset-0 z-[70] bg-black/50 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-sm rounded-2xl shadow-2xl p-5 fade-in">
            <h3 id="confirmTitle" class="font-bold text-[#111827] text-base">Confirmar ação</h3>
            <p id="confirmMessage" class="text-sm text-[#6b7280] mt-2"></p>
            <div class="flex justify-end gap-2 mt-5">
                <button onclick="closeConfirmModal()" class="px-4 py-2 rounded-xl text-sm font-semibold text-[#374151] bg-white hover:bg-gray-50 border border-[#e5e7eb] transition">Cancelar</button>
                <button id="confirmActionBtn" class="px-4 py-2 rounded-xl text-sm font-semibold bg-[#dc2626] hover:bg-[#b91c1c] text-white transition">Confirmar</button>
            </div>
        </div>
    </div>

    <!-- Modal: Visualização Ampliada de Foto -->
    <div id="imageModal" class="hidden fixed inset-0 z-[65] bg-black/90 backdrop-blur-sm flex items-center justify-center p-4" onclick="if(event.target===this)closeImageModal()">
        <button onclick="closeImageModal()" class="absolute top-4 right-4 p-2.5 rounded-full bg-white/10 hover:bg-white/20 text-white transition">
            <i data-lucide="x" class="w-6 h-6"></i>
        </button>
        <button id="prevPhotoBtn" onclick="navigateModalPhoto(-1)" class="hidden absolute left-4 p-3 rounded-full bg-white/10 hover:bg-white/20 text-white transition">
            <i data-lucide="chevron-left" class="w-6 h-6"></i>
        </button>
        <div class="max-w-4xl max-h-[85vh] flex flex-col items-center gap-3">
            <img id="modalImage" src="" alt="Foto ampliada" class="max-w-full max-h-[78vh] rounded-xl object-contain shadow-2xl">
            <span id="modalImageCounter" class="text-xs font-semibold text-white/80 bg-black/40 px-3 py-1 rounded-full"></span>
        </div>
        <button id="nextPhotoBtn" onclick="navigateModalPhoto(1)" class="hidden absolute right-4 p-3 rounded-full bg-white/10 hover:bg-white/20 text-white transition">
            <i data-lucide="chevron-right" class="w-6 h-6"></i>
        </button>
    </div>

    <!-- Modal: Registrar Venda -->
    <div id="saleModal" class="hidden fixed inset-0 z-50 bg-black/50 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
        <div class="bg-white w-full sm:max-w-lg sm:rounded-2xl rounded-t-3xl max-h-[92vh] flex flex-col shadow-2xl fade-in">
            <div class="flex items-center justify-between px-5 py-4 border-b border-[#e5e7eb]">
                <div class="flex items-center gap-2.5">
                    <div class="w-9 h-9 rounded-xl bg-emerald-50 text-emerald-700 flex items-center justify-center">
                        <i data-lucide="shopping-cart" class="w-4 h-4"></i>
                    </div>
                    <div>
                        <h2 class="font-bold text-[#111827] text-base">Registrar Venda</h2>
                        <p id="saleProductName" class="text-xs text-[#6b7280] truncate max-w-[260px]"></p>
                    </div>
                </div>
                <button onclick="closeSaleModal()" class="p-2 rounded-xl text-[#6b7280] hover:bg-gray-100 hover:text-[#111827] transition">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <form id="saleForm" onsubmit="confirmSale(event)" class="flex-1 overflow-y-auto p-5 space-y-4">
                <input type="hidden" id="saleProductId">

                <div class="bg-[#f9fafb] border border-[#e5e7eb] rounded-xl p-3 flex flex-wrap items-center justify-between gap-2 text-xs">
                    <span class="font-medium text-[#374151]">S/N: <strong id="saleProductSerial" class="font-mono text-[#111827]">-</strong></span>
                    <span class="font-medium text-[#374151]">Garantia: <strong id="saleProductWarranty" class="text-[#111827]">-</strong></span>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Nome do Cliente *</label>
                        <input type="text" id="customerName" required placeholder="Nome completo do cliente" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-[#374151] mb-1">CPF / CNPJ do Cliente</label>
                        <input type="text" id="customerDoc" placeholder="000.000.000-00" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Telefone / WhatsApp</label>
                        <input type="text" id="customerPhone" placeholder="(00) 00000-0000" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Data da Venda *</label>
                        <input type="date" id="saleDate" required class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Valor Final da Venda (R$) *</label>
                        <input type="number" id="saleFinalPrice" step="0.01" min="0" required class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm font-bold text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                    </div>
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Forma de Pagamento</label>
                        <select id="salePaymentMethod" class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]">
                            <option value="PIX">PIX</option>
                            <option value="Cartão de Crédito">Cartão de Crédito</option>
                            <option value="Cartão de Débito">Cartão de Débito</option>
                            <option value="Dinheiro">Dinheiro</option>
                            <option value="Transferência / Boleto">Transferência / Boleto</option>
                        </select>
                    </div>
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-semibold text-[#374151] mb-1">Observações da Venda</label>
                        <textarea id="saleNotes" rows="2" placeholder="Ex: Entregue na caixa original com cabos e acessórios..." class="w-full px-3.5 py-2.5 bg-[#f9fafb] border border-[#e5e7eb] rounded-xl text-sm text-[#111827] focus:outline-none focus:ring-2 focus:ring-[#dc2626]/20 focus:border-[#dc2626]"></textarea>
                    </div>
                </div>

                <div class="flex items-center justify-end gap-2 pt-2 border-t border-[#e5e7eb]">
                    <button type="button" onclick="closeSaleModal()" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-[#374151] bg-white hover:bg-gray-50 border border-[#e5e7eb] transition">
                        Cancelar
                    </button>
                    <button type="submit" class="px-5 py-2.5 rounded-xl text-sm font-semibold bg-emerald-600 hover:bg-emerald-700 text-white shadow-sm transition flex items-center gap-2">
                        <i data-lucide="file-text" class="w-4 h-4"></i>
                        Confirmar Venda & Gerar PDF
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Área oculta exclusiva para Impressão / PDF do Termo de Garantia -->
    <div id="printReceiptArea" class="hidden"></div>

    <!-- Toast de Notificações -->
    <div id="toast" class="hidden fixed bottom-6 left-1/2 -translate-x-1/2 z-[60] bg-[#111827] text-white px-4 py-2.5 rounded-xl shadow-xl text-sm font-medium flex items-center gap-2">
        <i data-lucide="check-circle" class="w-4 h-4 text-[#dc2626]"></i>
        <span id="toastText"></span>
    </div>

    <script>
        const STORAGE_KEY = 'dcn_informatica_compras_v1';
        const MAX_PHOTOS = 4;

        const DEFAULT_DATA = {
            platforms: ['Mercado Livre', 'Amazon', 'KaBuM!', 'WhatsApp'],
            suppliers: ['Distribuidora Oficial', 'Loja Parceira'],
            storeInfo: {
                name: 'DCN Informática',
                subtitle: 'Controle de Compras, Custos & S/N',
                doc: '',
                phone: '(85) 98740-3422',
                email: '',
                address: 'Rua Rio Araguaia, 862, Jardim Iracema, Fortaleza - CE',
                logo: ''
            },
            purchases: []
        };

        let appData = loadData();
        let currentPhotos = [];
        // Reconhecimento automático de S/N via Tesseract.js v5 (100% no navegador, sem chave de API)
        async function detectSerialFromPhotos(manual = false) {
            if (currentPhotos.length === 0) return;
            const statusEl = document.getElementById('serialScanStatus');
            const snInput = document.getElementById('serialNumber');

            if (typeof Tesseract === 'undefined') {
                statusEl.className = 'text-xs font-medium px-3 py-2 rounded-xl bg-amber-50 text-amber-800 border border-amber-200';
                statusEl.textContent = 'Biblioteca de leitura (Tesseract.js) ainda carregando ou sem internet. Digite o S/N manualmente.';
                statusEl.classList.remove('hidden');
                return;
            }

            statusEl.className = 'text-xs font-medium px-3 py-2 rounded-xl bg-blue-50 text-blue-700 border border-blue-200';
            statusEl.textContent = 'Lendo número de série na(s) foto(s)... aguarde alguns segundos.';
            statusEl.classList.remove('hidden');

            try {
                for (let i = 0; i < currentPhotos.length; i++) {
                    const dataUrl = currentPhotos[i];
                    statusEl.textContent = `Analisando foto ${i + 1} de ${currentPhotos.length}...`;

                    const { data: { text } } = await Tesseract.recognize(dataUrl, 'eng', {
                        logger: m => {
                            if (m.status === 'recognizing text' && typeof m.progress === 'number') {
                                statusEl.textContent = `Lendo foto ${i + 1}/${currentPhotos.length}: ${Math.round(m.progress * 100)}%`;
                            }
                        }
                    });

                    // Procura padrões como: SN:XDS-X8 20230800000745, S/N: ..., Serial: ..., Número de Série: ...
                    const regex = /(?:S\s*\/?\s*N|SERIAL(?:\s+NUMBER)?|SERVICE\s*TAG|N[º°]?\s*(?:DE\s*)?S[ÉE]RIE)\s*[:\-]?\s*([A-Z0-9][A-Z0-9\-\s]{4,35})/i;
                    const match = text.match(regex);

                    if (match && match[1]) {
                        const extracted = match[1]
                            .split(/[\r\n]/)[0]
                            .replace(/[^\w\-\s]/g, ' ')
                            .replace(/\s{2,}/g, ' ')
                            .trim();

                        if (extracted.length >= 5) {
                            snInput.value = extracted;
                            statusEl.className = 'text-xs font-medium px-3 py-2 rounded-xl bg-emerald-50 text-emerald-700 border border-emerald-200';
                            statusEl.textContent = `S/N identificado automaticamente: ${extracted}`;
                            showToast(`S/N preenchido: ${extracted}`);
                            return;
                        }
                    }
                }

                statusEl.className = 'text-xs font-medium px-3 py-2 rounded-xl bg-amber-50 text-amber-800 border border-amber-200';
                statusEl.textContent = 'Não foi possível identificar o S/N com nitidez. Tire uma foto mais próxima da etiqueta ou digite manualmente.';
            } catch (err) {
                console.error('Erro no OCR:', err);
                statusEl.className = 'text-xs font-medium px-3 py-2 rounded-xl bg-amber-50 text-amber-800 border border-amber-200';
                statusEl.textContent = 'Erro ao ler a imagem. Você pode digitar o S/N manualmente.';
            }
        }

        function formatBRL(val) {
            return (Number(val) || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
        }

        function formatDateBR(dateStr) {
            if (!dateStr) return '-';
            const parts = dateStr.split('-');
            if (parts.length !== 3) return dateStr;
            return `${parts[2]}/${parts[1]}/${parts[0]}`;
        }

        function getTodayISO() {
            const d = new Date();
            const offset = d.getTimezoneOffset();
            return new Date(d.getTime() - offset * 60000).toISOString().split('T')[0];
        }

        function getWarrantyInfo(receivedDate, months) {
            const m = parseInt(months, 10) || 0;
            if (!receivedDate || m <= 0) return null;
            const [y, mo, d] = receivedDate.split('-').map(Number);
            const exp = new Date(y, (mo - 1) + m, d);
            const today = new Date();
            today.setHours(0, 0, 0, 0);
            const diffDays = Math.ceil((exp - today) / (1000 * 60 * 60 * 24));
            const expStr = `${String(exp.getDate()).padStart(2, '0')}/${String(exp.getMonth() + 1).padStart(2, '0')}/${exp.getFullYear()}`;
            return {
                expDate: exp,
                expStr,
                expired: diffDays < 0,
                soon: diffDays >= 0 && diffDays <= 30,
                diffDays
            };
        }

        function escapeHtml(str) {
            return String(str ?? '')
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#39;');
        }

        function copySerial(serial) {
            const temp = document.createElement('textarea');
            temp.value = serial;
            document.body.appendChild(temp);
            temp.select();
            try {
                document.execCommand('copy');
                showToast(`S/N copiado: ${serial}`);
            } catch (e) {
                showToast('Não foi possível copiar o S/N.');
            }
            document.body.removeChild(temp);
        }

        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toastText').textContent = msg;
            toast.classList.remove('hidden');
            lucide.createIcons();
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => toast.classList.add('hidden'), 2800);
        }

        function openConfirmModal(title, message, callback) {
            document.getElementById('confirmTitle').textContent = title;
            document.getElementById('confirmMessage').textContent = message;
            confirmCallback = callback;
            document.getElementById('confirmActionBtn').onclick = () => {
                if (confirmCallback) confirmCallback();
                closeConfirmModal();
            };
            document.getElementById('confirmModal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeConfirmModal() {
            document.getElementById('confirmModal').classList.add('hidden');
            confirmCallback = null;
        }

        function applyStoreBranding() {
            const info = appData.storeInfo || DEFAULT_DATA.storeInfo;
            const nameEl = document.getElementById('headerStoreName');
            const subEl = document.getElementById('headerStoreSubtitle');
            const logoImg = document.getElementById('headerLogoImg');
            const logoIcon = document.getElementById('headerLogoIcon');
            const logoWrap = document.getElementById('headerLogoWrap');

            const fullName = (info.name || 'DCN Informática').trim();
            if (fullName === 'DCN Informática') {
                nameEl.innerHTML = 'DCN <span class="text-[#dc2626]">Informática</span>';
            } else {
                nameEl.textContent = fullName;
            }
            subEl.textContent = info.subtitle || 'Controle de Compras, Custos & S/N';

            if (info.logo) {
                logoImg.src = info.logo;
                logoImg.classList.remove('hidden');
                logoIcon.classList.add('hidden');
                logoWrap.className = 'h-12 sm:h-14 w-auto max-w-[180px] rounded-xl bg-white border border-[#e5e7eb] px-2 py-1 flex items-center justify-center shadow-sm overflow-hidden shrink-0 transition-all';
            } else {
                logoImg.src = '';
                logoImg.classList.add('hidden');
                logoIcon.classList.remove('hidden');
                logoWrap.className = 'h-12 w-12 rounded-2xl bg-[#dc2626] flex items-center justify-center shadow-md shadow-red-600/20 overflow-hidden shrink-0 transition-all';
            }
            document.title = `${fullName} — Controle de Compras`;
        }

        function populateSelects() {
            const platformSelect = document.getElementById('platformSelect');
            const filterPlatform = document.getElementById('filterPlatform');
            const supplierSelect = document.getElementById('supplierSelect');

            const currentFilter = filterPlatform.value;
            platformSelect.innerHTML = appData.platforms.map(p => `<option value="${escapeHtml(p)}">${escapeHtml(p)}</option>`).join('');
            filterPlatform.innerHTML = `<option value="">Todas as plataformas</option>` + appData.platforms.map(p => `<option value="${escapeHtml(p)}">${escapeHtml(p)}</option>`).join('');
            filterPlatform.value = currentFilter;

            supplierSelect.innerHTML = `<option value="">Não informado</option>` + appData.suppliers.map(s => `<option value="${escapeHtml(s)}">${escapeHtml(s)}</option>`).join('');
        }

        function getPlatformBadgeClass(platform) {
            const p = (platform || '').toLowerCase();
            if (p.includes('mercado')) return 'bg-yellow-50 text-yellow-800 border-yellow-200';
            if (p.includes('amazon')) return 'bg-blue-50 text-blue-800 border-blue-200';
            if (p.includes('kabum')) return 'bg-orange-50 text-orange-800 border-orange-200';
            if (p.includes('whatsapp')) return 'bg-green-50 text-green-800 border-green-200';
            return 'bg-gray-100 text-[#374151] border-[#e5e7eb]';
        }

        function switchViewTab(tab) {
            currentViewTab = tab;
            const isPending = tab === 'pending';
            const isAvailable = tab === 'available';
            const isSold = tab === 'sold';
            document.getElementById('viewTabPending').className = `flex-1 sm:flex-none flex items-center justify-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold transition ${isPending ? 'bg-[#dc2626] text-white' : 'text-[#6b7280] hover:text-[#111827]'}`;
            document.getElementById('viewTabAvailable').className = `flex-1 sm:flex-none flex items-center justify-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold transition ${isAvailable ? 'bg-[#111827] text-white' : 'text-[#6b7280] hover:text-[#111827]'}`;
            document.getElementById('viewTabSold').className = `flex-1 sm:flex-none flex items-center justify-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold transition ${isSold ? 'bg-emerald-600 text-white' : 'text-[#6b7280] hover:text-[#111827]'}`;
            document.getElementById('badgePendingCount').className = `px-2 py-0.5 text-xs rounded-full ${isPending ? 'bg-white/20 text-white' : 'bg-gray-100 text-[#374151]'}`;
            document.getElementById('badgeAvailableCount').className = `px-2 py-0.5 text-xs rounded-full ${isAvailable ? 'bg-white/20 text-white' : 'bg-gray-100 text-[#374151]'}`;
            document.getElementById('badgeSoldCount').className = `px-2 py-0.5 text-xs rounded-full ${isSold ? 'bg-white/20 text-white' : 'bg-gray-100 text-[#374151]'}`;
            renderPurchases();
        }

        function renderPurchases() {
            const search = document.getElementById('searchInput').value.trim().toLowerCase();
            const platformFilter = document.getElementById('filterPlatform').value;
            const sort = document.getElementById('sortSelect').value;

            const pendingAll = appData.purchases.filter(p => !p.received && !p.sold);
            const availableAll = appData.purchases.filter(p => p.received && !p.sold);
            const soldAll = appData.purchases.filter(p => p.sold);
            document.getElementById('badgePendingCount').textContent = pendingAll.length;
            document.getElementById('badgeAvailableCount').textContent = availableAll.length;
            document.getElementById('badgeSoldCount').textContent = soldAll.length;

            let list = currentViewTab === 'sold' ? [...soldAll] : (currentViewTab === 'available' ? [...availableAll] : [...pendingAll]);

            if (platformFilter) {
                list = list.filter(p => p.platform === platformFilter);
            }
            if (search) {
                list = list.filter(p =>
                    (p.name || '').toLowerCase().includes(search) ||
                    (p.serialNumber || '').toLowerCase().includes(search) ||
                    (p.orderNumber || '').toLowerCase().includes(search) ||
                    (p.supplier || '').toLowerCase().includes(search) ||
                    (p.saleInfo?.customerName || '').toLowerCase().includes(search)
                );
            }

            if (sort === 'newest') list.sort((a, b) => (b.purchaseDate || '').localeCompare(a.purchaseDate || '') || b.id - a.id);
            else if (sort === 'oldest') list.sort((a, b) => (a.purchaseDate || '').localeCompare(b.purchaseDate || '') || a.id - b.id);
            else if (sort === 'cost_desc') list.sort((a, b) => (b.costPrice * b.quantity) - (a.costPrice * a.quantity));
            else if (sort === 'profit_desc') list.sort((a, b) => ((b.salePrice - b.costPrice) * b.quantity) - ((a.salePrice - a.costPrice) * a.quantity));

            updateDashboard(list);

            const grid = document.getElementById('purchasesGrid');
            const empty = document.getElementById('emptyState');

            if (list.length === 0) {
                grid.innerHTML = '';
                empty.classList.remove('hidden');
                if (currentViewTab === 'sold') {
                    document.getElementById('emptyStateTitle').textContent = 'Nenhuma venda registrada ainda';
                    document.getElementById('emptyStateSubtitle').textContent = 'Vá em "Disponíveis à Venda" e clique em "Vender" para registrar o cliente e gerar o termo de garantia em PDF.';
                } else if (currentViewTab === 'available') {
                    document.getElementById('emptyStateTitle').textContent = 'Nenhum produto disponível à venda';
                    document.getElementById('emptyStateSubtitle').textContent = 'Quando você clicar em "Marcar como Recebido" em uma compra, o produto aparecerá aqui com a validade da garantia.';
                } else {
                    document.getElementById('emptyStateTitle').textContent = 'Nenhuma compra encontrada';
                    document.getElementById('emptyStateSubtitle').textContent = 'Registre sua primeira compra para controlar custos, preços de venda, número de série e garantia.';
                }
                lucide.createIcons();
                return;
            }

            empty.classList.add('hidden');
            grid.innerHTML = list.map(p => {
                const qty = p.quantity || 1;
                const cost = p.costPrice || 0;
                const sale = p.salePrice || 0;
                const unitProfit = sale > 0 ? sale - cost : 0;
                const totalProfit = unitProfit * qty;
                const markup = cost > 0 && sale > 0 ? ((unitProfit / cost) * 100).toFixed(1) : '0.0';
                const photos = Array.isArray(p.photos) ? p.photos : [];
                const cover = photos[0];
                const extraCount = photos.length > 1 ? photos.length - 1 : 0;

                const serialHtml = p.serialNumber
                    ? `<button onclick="copySerial('${escapeHtml(p.serialNumber)}')" title="Clique para copiar" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-[#f9fafb] hover:bg-red-50 border border-[#e5e7eb] hover:border-red-200 text-xs font-mono text-[#111827] hover:text-[#dc2626] transition">
                           <i data-lucide="copy" class="w-3 h-3"></i>
                           <span>${escapeHtml(p.serialNumber)}</span>
                       </button>`
                    : `<span class="text-xs text-[#9ca3af] italic">Sem S/N</span>`;

                let warrantyBadge = '';
                if ((p.received || p.sold) && p.warrantyMonths > 0) {
                    const baseDate = p.sold ? (p.saleInfo?.saleDate || p.receivedDate || p.purchaseDate) : (p.receivedDate || p.purchaseDate);
                    const w = getWarrantyInfo(baseDate, p.warrantyMonths);
                    if (w) {
                        const cls = w.expired
                            ? 'bg-red-50 text-[#dc2626] border-red-200'
                            : (w.soon ? 'bg-amber-50 text-amber-800 border-amber-200' : 'bg-emerald-50 text-emerald-700 border-emerald-200');
                        const label = w.expired ? `Venceu em ${w.expStr}` : `Garantia até ${w.expStr}`;
                        warrantyBadge = `<button type="button" onclick="showToast('Garantia de ${p.warrantyMonths} meses — ${label}')" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg border text-xs font-semibold ${cls} transition">
                            <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>
                            ${label}
                        </button>`;
                    }
                }

                const customerBadge = p.sold && p.saleInfo
                    ? `<div class="mx-4 mb-2 px-3 py-2 rounded-xl bg-emerald-50 border border-emerald-200 text-xs text-emerald-900 flex items-center justify-between gap-2">
                           <span class="truncate"><strong>Cliente:</strong> ${escapeHtml(p.saleInfo.customerName)}</span>
                           <span class="font-mono text-[10px] font-bold bg-white px-1.5 py-0.5 rounded border border-emerald-200 shrink-0">${escapeHtml(p.saleInfo.saleCode || '')}</span>
                       </div>`
                    : '';

                const statusActionBtn = p.sold
                    ? `<div class="flex items-center gap-1.5">
                           <button onclick="printWarrantyPDF(${p.id})" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-[#dc2626] hover:bg-[#b91c1c] text-white text-xs font-semibold shadow-sm transition">
                               <i data-lucide="printer" class="w-3.5 h-3.5"></i>
                               Gerar PDF / Termo
                           </button>
                           <button onclick="cancelSale(${p.id})" title="Cancelar venda e voltar ao estoque" class="p-1.5 rounded-lg bg-white hover:bg-gray-100 border border-[#e5e7eb] text-[#374151] transition">
                               <i data-lucide="undo-2" class="w-3.5 h-3.5"></i>
                           </button>
                       </div>`
                    : (p.received
                        ? `<div class="flex items-center gap-1.5">
                               <button onclick="openSaleModal(${p.id})" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-[#111827] hover:bg-[#374151] text-white text-xs font-semibold shadow-sm transition">
                                   <i data-lucide="shopping-cart" class="w-3.5 h-3.5"></i>
                                   Vender
                               </button>
                               <button onclick="toggleReceived(${p.id}, false)" title="Voltar para A Receber" class="p-1.5 rounded-lg bg-white hover:bg-gray-100 border border-[#e5e7eb] text-[#374151] transition">
                                   <i data-lucide="undo-2" class="w-3.5 h-3.5"></i>
                               </button>
                           </div>`
                        : `<button onclick="toggleReceived(${p.id}, true)" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold shadow-sm transition">
                               <i data-lucide="check-circle-2" class="w-3.5 h-3.5"></i>
                               Marcar como Recebido
                           </button>`);

                return `
                <article class="bg-white border border-[#e5e7eb] rounded-2xl shadow-sm hover:shadow-md transition overflow-hidden flex flex-col fade-in">
                    <div class="p-4 flex gap-3.5 items-start">
                        ${cover
                            ? `<button type="button" onclick="openImageModal(${p.id}, 0)" class="relative w-20 h-20 rounded-xl overflow-hidden border border-[#e5e7eb] shrink-0 bg-[#f9fafb] group">
                                   <img src="${cover}" alt="${escapeHtml(p.name)}" class="w-full h-full object-cover group-hover:scale-105 transition">
                                   ${extraCount > 0 ? `<span class="absolute bottom-1 right-1 px-1.5 py-0.5 rounded-md bg-black/75 text-white text-[10px] font-bold">+${extraCount}</span>` : ''}
                               </button>`
                            : `<div class="w-20 h-20 rounded-xl border border-[#e5e7eb] bg-[#f9fafb] text-[#9ca3af] flex items-center justify-center shrink-0">
                                   <i data-lucide="image" class="w-7 h-7"></i>
                               </div>`}
                        <div class="flex-1 min-w-0">
                            <div class="flex items-center justify-between gap-2 mb-1">
                                <span class="inline-flex items-center px-2 py-0.5 rounded-full border text-[10px] font-bold ${getPlatformBadgeClass(p.platform)}">${escapeHtml(p.platform || 'Outros')}</span>
                                <span class="text-[11px] text-[#6b7280] font-medium shrink-0">${formatDateBR(p.purchaseDate)}</span>
                            </div>
                            <h3 class="font-bold text-[#111827] text-sm leading-snug line-clamp-2">${escapeHtml(p.name)}</h3>
                            <p class="text-xs text-[#6b7280] mt-1 truncate">
                                ${p.supplier ? escapeHtml(p.supplier) : 'Fornecedor não informado'}${p.orderNumber ? ` • Pedido ${escapeHtml(p.orderNumber)}` : ''}
                            </p>
                        </div>
                    </div>

                    <div class="px-4 pb-3 flex flex-wrap items-center gap-2">
                        ${serialHtml}
                        ${warrantyBadge}
                    </div>

                    ${customerBadge}

                    <div class="mx-4 mb-3 grid grid-cols-3 gap-2 p-2.5 rounded-xl bg-[#f9fafb] border border-[#e5e7eb] text-center">
                        <div>
                            <p class="text-[10px] font-semibold text-[#6b7280] uppercase">Custo (${qty}x)</p>
                            <p class="text-xs font-bold text-[#111827] mt-0.5">${formatBRL(cost)}</p>
                        </div>
                        <div>
                            <p class="text-[10px] font-semibold text-[#6b7280] uppercase">Venda</p>
                            <p class="text-xs font-bold text-[#111827] mt-0.5">${sale > 0 ? formatBRL(sale) : '-'}</p>
                        </div>
                        <div>
                            <p class="text-[10px] font-semibold text-[#6b7280] uppercase">Lucro (${markup}%)</p>
                            <p class="text-xs font-extrabold ${totalProfit >= 0 ? 'text-[#dc2626]' : 'text-[#111827]'} mt-0.5">${sale > 0 ? formatBRL(totalProfit) : '-'}</p>
                        </div>
                    </div>

                    <div class="mt-auto px-4 py-3 border-t border-[#e5e7eb] bg-[#fcfcfd] flex items-center justify-between gap-2">
                        ${statusActionBtn}
                        <div class="flex items-center gap-1">
                            <button onclick="openPurchaseModal(${p.id})" title="Editar" class="p-2 rounded-lg text-[#6b7280] hover:bg-gray-100 hover:text-[#111827] transition">
                                <i data-lucide="pencil" class="w-4 h-4"></i>
                            </button>
                            <button onclick="deletePurchase(${p.id})" title="Excluir" class="p-2 rounded-lg text-[#6b7280] hover:bg-red-50 hover:text-[#dc2626] transition">
                                <i data-lucide="trash-2" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </div>
                </article>`;
            }).join('');

            lucide.createIcons();
        }

        function updateDashboard(list) {
            let totalUnits = 0;
            let totalCost = 0;
            let totalSale = 0;
            let totalProfit = 0;
            let costWithSale = 0;

            list.forEach(p => {
                const qty = p.quantity || 1;
                const cost = p.costPrice || 0;
                const sale = p.salePrice || 0;
                totalUnits += qty;
                totalCost += cost * qty;
                totalSale += sale * qty;
                if (sale > 0) {
                    totalProfit += (sale - cost) * qty;
                    costWithSale += cost * qty;
                }
            });

            const avgMargin = costWithSale > 0 ? ((totalProfit / costWithSale) * 100).toFixed(1) : '0.0';
            document.getElementById('statTotalProducts').textContent = list.length;
            document.getElementById('statTotalUnits').textContent = `${totalUnits} ${totalUnits === 1 ? 'unidade' : 'unidades'} nesta aba`;
            document.getElementById('statTotalCost').textContent = formatBRL(totalCost);
            document.getElementById('statTotalSale').textContent = formatBRL(totalSale);
            document.getElementById('statTotalProfit').textContent = formatBRL(totalProfit);
            document.getElementById('statAvgMargin').textContent = `Markup médio: ${avgMargin}%`;
        }

        function toggleReceived(id, status) {
            const item = appData.purchases.find(p => p.id === id);
            if (!item) return;
            item.received = status;
            item.receivedDate = status ? getTodayISO() : '';
            saveData();
            renderPurchases();
            if (status) {
                showToast('Produto movido para "Disponíveis à Venda"!');
            } else {
                showToast('Produto retornado para "Compras / A Receber".');
            }
        }

        // ===== Fluxo de Venda & Termo de Garantia em PDF (CDC) =====
        function openNewSalePicker() {
            const available = appData.purchases.filter(p => p.received && !p.sold);
            if (available.length === 0) {
                showToast('Nenhum produto disponível à venda. Marque uma compra como recebida primeiro!');
                return;
            }
            document.getElementById('newSaleSearchInput').value = '';
            renderNewSalePicker();
            document.getElementById('newSalePickerModal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeNewSalePicker() {
            document.getElementById('newSalePickerModal').classList.add('hidden');
        }

        function renderNewSalePicker() {
            const q = document.getElementById('newSaleSearchInput').value.trim().toLowerCase();
            const list = appData.purchases.filter(p => p.received && !p.sold && (
                !q ||
                (p.name || '').toLowerCase().includes(q) ||
                (p.serialNumber || '').toLowerCase().includes(q)
            ));
            const container = document.getElementById('newSalePickerList');
            if (list.length === 0) {
                container.innerHTML = `<p class="text-center text-sm text-[#6b7280] py-6">Nenhum produto encontrado para essa busca.</p>`;
                return;
            }
            container.innerHTML = list.map(p => `
                <button type="button" onclick="closeNewSalePicker(); openSaleModal(${p.id});" class="w-full text-left p-3 rounded-xl border border-[#e5e7eb] hover:border-emerald-400 hover:bg-emerald-50/40 flex items-center justify-between gap-3 transition">
                    <div class="min-w-0">
                        <p class="font-bold text-sm text-[#111827] truncate">${escapeHtml(p.name)}</p>
                        <p class="text-xs text-[#6b7280] font-mono mt-0.5">${p.serialNumber ? 'S/N: ' + escapeHtml(p.serialNumber) : 'Sem S/N'}</p>
                    </div>
                    <div class="text-right shrink-0">
                        <p class="font-extrabold text-sm text-emerald-700">${formatBRL(p.salePrice > 0 ? p.salePrice : p.costPrice)}</p>
                        <span class="text-[11px] font-semibold text-[#6b7280]">Selecionar →</span>
                    </div>
                </button>
            `).join('');
        }

        function openSaleModal(id) {
            const p = appData.purchases.find(x => x.id === id);
            if (!p) return;
            document.getElementById('saleForm').reset();
            document.getElementById('saleProductId').value = p.id;
            document.getElementById('saleProductName').textContent = p.name || '';
            document.getElementById('saleProductSerial').textContent = p.serialNumber || 'Não informado';
            document.getElementById('saleProductWarranty').textContent = p.warrantyMonths > 0 ? `${p.warrantyMonths} meses` : 'Sem garantia contratual (apenas legal)';
            document.getElementById('saleDate').value = getTodayISO();
            document.getElementById('saleFinalPrice').value = p.salePrice > 0 ? p.salePrice.toFixed(2) : (p.costPrice > 0 ? p.costPrice.toFixed(2) : '');
            document.getElementById('saleModal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeSaleModal() {
            document.getElementById('saleModal').classList.add('hidden');
        }

        function confirmSale(event) {
            event.preventDefault();
            const id = Number(document.getElementById('saleProductId').value);
            const p = appData.purchases.find(x => x.id === id);
            if (!p) return;

            const finalPrice = parseFloat(document.getElementById('saleFinalPrice').value) || 0;
            const saleCode = 'VND-' + String(Date.now()).slice(-6);

            p.sold = true;
            p.received = true;
            p.salePrice = finalPrice;
            p.saleInfo = {
                saleCode,
                customerName: document.getElementById('customerName').value.trim(),
                customerDoc: document.getElementById('customerDoc').value.trim(),
                customerPhone: document.getElementById('customerPhone').value.trim(),
                saleDate: document.getElementById('saleDate').value || getTodayISO(),
                saleFinalPrice: finalPrice,
                paymentMethod: document.getElementById('salePaymentMethod').value,
                notes: document.getElementById('saleNotes').value.trim()
            };

            saveData();
            closeSaleModal();
            switchViewTab('sold');
            showToast('Venda registrada! Abrindo termo de garantia para PDF...');
            setTimeout(() => printWarrantyPDF(id), 350);
        }

        function cancelSale(id) {
            openConfirmModal(
                'Cancelar Venda',
                'Deseja cancelar esta venda e devolver o produto para "Disponíveis à Venda"?',
                () => {
                    const p = appData.purchases.find(x => x.id === id);
                    if (!p) return;
                    p.sold = false;
                    p.saleInfo = null;
                    saveData();
                    renderPurchases();
                    showToast('Venda cancelada. Produto voltou para o estoque.');
                }
            );
        }

        function printWarrantyPDF(id) {
            const p = appData.purchases.find(x => x.id === id);
            if (!p || !p.saleInfo) return;

            const store = appData.storeInfo || DEFAULT_DATA.storeInfo;
            const sale = p.saleInfo;
            const warrantyMonths = p.warrantyMonths || 0;
            const wInfo = warrantyMonths > 0 ? getWarrantyInfo(sale.saleDate, warrantyMonths) : null;
            const totalSale = (sale.saleFinalPrice || p.salePrice || 0) * (p.quantity || 1);

            const logoHtml = store.logo
                ? `<img src="${store.logo}" alt="Logo" style="max-height:60px;max-width:180px;object-fit:contain;">`
                : `<div style="font-size:20px;font-weight:800;color:#111827;">${escapeHtml(store.name || 'DCN Informática')}</div>`;

            const receiptHtml = `
                <div style="font-family:Inter,Arial,sans-serif;color:#111827;max-width:800px;margin:0 auto;padding:20px;border:1px solid #d1d5db;border-radius:12px;">
                    <div style="display:flex;justify-content:space-between;align-items:center;border-bottom:3px solid #dc2626;padding-bottom:14px;margin-bottom:18px;">
                        <div>
                            ${logoHtml}
                            <div style="font-size:11px;color:#4b5563;margin-top:6px;line-height:1.5;">
                                <strong>${escapeHtml(store.name || 'DCN Informática')}</strong>
                                ${store.doc ? ` • CNPJ/CPF: ${escapeHtml(store.doc)}` : ''}<br>
                                ${store.address ? `${escapeHtml(store.address)}<br>` : ''}
                                ${store.phone ? `Tel/WhatsApp: ${escapeHtml(store.phone)}` : ''}
                                ${store.email ? ` • E-mail: ${escapeHtml(store.email)}` : ''}
                            </div>
                        </div>
                        <div style="text-align:right;">
                            <div style="font-size:16px;font-weight:800;color:#dc2626;">COMPROVANTE & TERMO DE GARANTIA</div>
                            <div style="font-size:12px;font-family:monospace;font-weight:700;margin-top:4px;">Código: ${escapeHtml(sale.saleCode)}</div>
                            <div style="font-size:12px;color:#4b5563;margin-top:2px;">Data da Venda: ${formatDateBR(sale.saleDate)}</div>
                        </div>
                    </div>

                    <div style="background:#f9fafb;border:1px solid #e5e7eb;border-radius:8px;padding:12px;margin-bottom:16px;">
                        <div style="font-size:11px;font-weight:700;text-transform:uppercase;color:#dc2626;margin-bottom:6px;">Dados do Cliente</div>
                        <div style="font-size:12px;line-height:1.7;">
                            <strong>Nome:</strong> ${escapeHtml(sale.customerName)}<br>
                            ${sale.customerDoc ? `<strong>CPF/CNPJ:</strong> ${escapeHtml(sale.customerDoc)} &nbsp;&nbsp;` : ''}
                            ${sale.customerPhone ? `<strong>Telefone:</strong> ${escapeHtml(sale.customerPhone)}` : ''}
                        </div>
                    </div>

                    <table style="width:100%;border-collapse:collapse;margin-bottom:16px;font-size:12px;">
                        <thead>
                            <tr style="background:#111827;color:#ffffff;">
                                <th style="padding:8px;text-align:left;border:1px solid #111827;">Produto</th>
                                <th style="padding:8px;text-align:left;border:1px solid #111827;">Número de Série (S/N)</th>
                                <th style="padding:8px;text-align:center;border:1px solid #111827;">Qtd</th>
                                <th style="padding:8px;text-align:right;border:1px solid #111827;">Valor Unit.</th>
                                <th style="padding:8px;text-align:right;border:1px solid #111827;">Total</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td style="padding:8px;border:1px solid #d1d5db;"><strong>${escapeHtml(p.name)}</strong></td>
                                <td style="padding:8px;border:1px solid #d1d5db;font-family:monospace;">${escapeHtml(p.serialNumber || 'Não informado')}</td>
                                <td style="padding:8px;border:1px solid #d1d5db;text-align:center;">${p.quantity || 1}</td>
                                <td style="padding:8px;border:1px solid #d1d5db;text-align:right;">${formatBRL(sale.saleFinalPrice || p.salePrice || 0)}</td>
                                <td style="padding:8px;border:1px solid #d1d5db;text-align:right;font-weight:700;">${formatBRL(totalSale)}</td>
                            </tr>
                        </tbody>
                    </table>

                    <div style="display:flex;justify-content:space-between;gap:12px;margin-bottom:16px;font-size:12px;">
                        <div style="flex:1;background:#f9fafb;border:1px solid #e5e7eb;border-radius:8px;padding:10px;">
                            <strong>Forma de Pagamento:</strong> ${escapeHtml(sale.paymentMethod || 'PIX')}
                            ${sale.notes ? `<br><strong>Obs:</strong> ${escapeHtml(sale.notes)}` : ''}
                        </div>
                        <div style="flex:1;background:#fef2f2;border:1px solid #fecaca;border-radius:8px;padding:10px;">
                            <strong style="color:#b91c1c;">Prazo de Garantia:</strong>
                            ${warrantyMonths > 0 ? `${warrantyMonths} meses` : 'Garantia Legal (90 dias)'}<br>
                            <strong>Válida até:</strong> ${wInfo ? wInfo.expStr : 'Conforme CDC (90 dias da venda)'}
                        </div>
                    </div>

                    <div style="border:1px solid #e5e7eb;border-radius:8px;padding:12px;margin-bottom:28px;font-size:10.5px;color:#374151;line-height:1.55;text-align:justify;">
                        <div style="font-size:11px;font-weight:700;text-transform:uppercase;color:#111827;margin-bottom:6px;">
                            Termo de Garantia — Código de Defesa do Consumidor (Lei nº 8.078/1990)
                        </div>
                        <p style="margin:0 0 6px 0;">
                            1. <strong>Garantia Legal e Contratual:</strong> Conforme o art. 26, inciso II, do Código de Defesa do Consumidor (CDC), fica assegurada ao comprador a <strong>garantia legal de 90 (noventa) dias</strong> para bens duráveis, contados a partir da data de entrega efetiva do produto, acrescida da garantia contratual eventualmente concedida acima pela loja ou pelo fabricante, nos termos do art. 50 do CDC.
                        </p>
                        <p style="margin:0 0 6px 0;">
                            2. <strong>Identificação e Acionamento:</strong> Para acionar a garantia, o cliente deverá apresentar este termo juntamente com o produto contendo seu <strong>Número de Série (S/N)</strong> intacto e legível, sem violações no lacre de garantia.
                        </p>
                        <p style="margin:0 0 6px 0;">
                            3. <strong>Prazo de Reparo:</strong> Em caso de vício/defeito de fabricação constatado dentro do prazo de garantia, a loja/fabricante terá o prazo legal de até <strong>30 (trinta) dias</strong> para sanar o defeito, nos termos do art. 18, §1º, do CDC.
                        </p>
                        <p style="margin:0;">
                            4. <strong>Exclusões de Garantia:</strong> A garantia não cobre defeitos decorrentes de mau uso, quedas, impactos físicos, oxidação ou contato com líquidos, descarga elétrica/oscilação de energia, instalação incorreta, uso de acessórios inadequados, violação do lacre ou alteração do número de série.
                        </p>
                    </div>

                    <div style="display:flex;justify-content:space-between;gap:40px;margin-top:34px;font-size:11px;text-align:center;">
                        <div style="flex:1;border-top:1px solid #374151;padding-top:6px;">
                            <strong>${escapeHtml(store.name || 'DCN Informática')}</strong><br>
                            Assinatura da Loja
                        </div>
                        <div style="flex:1;border-top:1px solid #374151;padding-top:6px;">
                            <strong>${escapeHtml(sale.customerName)}</strong><br>
                            Assinatura do Cliente (Li e concordo)
                        </div>
                    </div>
                </div>
            `;

            const area = document.getElementById('printReceiptArea');
            area.innerHTML = receiptHtml;
            window.print();
        }

        function toggleReceivedDateInput() {
            const isRec = document.getElementById('receivedStatus').value === 'true';
            document.getElementById('receivedDateWrapper').classList.toggle('hidden', !isRec);
            if (isRec && !document.getElementById('receivedDateInput').value) {
                document.getElementById('receivedDateInput').value = getTodayISO();
            }
        }

        function updateLiveProfit() {
            const cost = parseFloat(document.getElementById('costPrice').value) || 0;
            const sale = parseFloat(document.getElementById('salePrice').value) || 0;
            const qty = parseInt(document.getElementById('quantity').value, 10) || 1;
            const unitProfit = sale > 0 ? sale - cost : 0;
            const totalProfit = unitProfit * qty;
            const markup = cost > 0 && sale > 0 ? ((unitProfit / cost) * 100).toFixed(1) : '0.0';

            document.getElementById('liveUnitProfit').textContent = formatBRL(unitProfit);
            document.getElementById('liveMarkup').textContent = `${markup}%`;
            document.getElementById('liveTotalProfit').textContent = formatBRL(totalProfit);
        }

        function openPurchaseModal(id = null) {
            document.getElementById('purchaseForm').reset();
            document.getElementById('serialScanStatus').classList.add('hidden');
            currentPhotos = [];

            if (id) {
                const p = appData.purchases.find(x => x.id === id);
                if (!p) return;
                document.getElementById('purchaseModalTitle').textContent = 'Editar Registro';
                document.getElementById('editId').value = p.id;
                document.getElementById('productName').value = p.name || '';
                document.getElementById('platformSelect').value = p.platform || appData.platforms[0];
                document.getElementById('supplierSelect').value = p.supplier || '';
                document.getElementById('orderNumber').value = p.orderNumber || '';
                document.getElementById('serialNumber').value = p.serialNumber || '';
                document.getElementById('purchaseDate').value = p.purchaseDate || getTodayISO();
                document.getElementById('quantity').value = p.quantity || 1;
                document.getElementById('warrantyMonths').value = p.warrantyMonths || 0;
                document.getElementById('receivedStatus').value = p.received ? 'true' : 'false';
                document.getElementById('receivedDateInput').value = p.receivedDate || getTodayISO();
                document.getElementById('costPrice').value = p.costPrice || '';
                document.getElementById('salePrice').value = p.salePrice || '';
                document.getElementById('notes').value = p.notes || '';
                currentPhotos = Array.isArray(p.photos) ? [...p.photos] : [];
            } else {
                document.getElementById('purchaseModalTitle').textContent = 'Registrar Nova Compra';
                document.getElementById('editId').value = '';
                document.getElementById('purchaseDate').value = getTodayISO();
                document.getElementById('quantity').value = 1;
                document.getElementById('warrantyMonths').value = 12;
                document.getElementById('receivedStatus').value = 'false';
                document.getElementById('receivedDateInput').value = getTodayISO();
            }

            toggleReceivedDateInput();
            renderPhotosPreview();
            updateLiveProfit();
            document.getElementById('purchaseModal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closePurchaseModal() {
            document.getElementById('purchaseModal').classList.add('hidden');
            document.getElementById('quickSupplierBox').classList.add('hidden');
            document.getElementById('quickSupplierInput').value = '';
        }

        function toggleQuickAddSupplier() {
            const box = document.getElementById('quickSupplierBox');
            const input = document.getElementById('quickSupplierInput');
            const isHidden = box.classList.toggle('hidden');
            if (!isHidden) {
                input.focus();
            }
        }

        function saveQuickSupplier() {
            const input = document.getElementById('quickSupplierInput');
            const val = input.value.trim();
            if (!val) {
                input.focus();
                return;
            }
            if (!appData.suppliers.includes(val)) {
                appData.suppliers.push(val);
                saveData();
                populateSelects();
                showToast('Fornecedor adicionado e selecionado!');
            } else {
                showToast('Fornecedor já existe na lista — selecionado!');
            }
            document.getElementById('supplierSelect').value = val;
            input.value = '';
            document.getElementById('quickSupplierBox').classList.add('hidden');
        }

        function savePurchase(event) {
            event.preventDefault();
            const editId = document.getElementById('editId').value;
            const isReceived = document.getElementById('receivedStatus').value === 'true';

            const record = {
                id: editId ? Number(editId) : Date.now(),
                name: document.getElementById('productName').value.trim(),
                platform: document.getElementById('platformSelect').value,
                supplier: document.getElementById('supplierSelect').value,
                orderNumber: document.getElementById('orderNumber').value.trim(),
                serialNumber: document.getElementById('serialNumber').value.trim(),
                purchaseDate: document.getElementById('purchaseDate').value,
                quantity: parseInt(document.getElementById('quantity').value, 10) || 1,
                warrantyMonths: parseInt(document.getElementById('warrantyMonths').value, 10) || 0,
                received: isReceived,
                receivedDate: isReceived ? (document.getElementById('receivedDateInput').value || getTodayISO()) : '',
                costPrice: parseFloat(document.getElementById('costPrice').value) || 0,
                salePrice: parseFloat(document.getElementById('salePrice').value) || 0,
                notes: document.getElementById('notes').value.trim(),
                photos: [...currentPhotos]
            };

            if (editId) {
                const idx = appData.purchases.findIndex(p => p.id === Number(editId));
                if (idx !== -1) appData.purchases[idx] = record;
            } else {
                appData.purchases.unshift(record);
            }

            if (saveData()) {
                closePurchaseModal();
                renderPurchases();
                showToast(editId ? 'Registro atualizado com sucesso!' : 'Compra registrada com sucesso!');
            }
        }

        function deletePurchase(id) {
            openConfirmModal(
                'Excluir Registro',
                'Tem certeza que deseja excluir este produto? Essa ação não pode ser desfeita.',
                () => {
                    appData.purchases = appData.purchases.filter(p => p.id !== id);
                    saveData();
                    renderPurchases();
                    showToast('Registro excluído.');
                }
            );
        }

        // Upload e Compressão de Fotos (até 4)
        function handlePhotoUpload(event) {
            const files = Array.from(event.target.files || []);
            if (!files.length) return;

            const remaining = MAX_PHOTOS - currentPhotos.length;
            if (remaining <= 0) {
                showToast(`Limite máximo de ${MAX_PHOTOS} fotos atingido.`);
                event.target.value = '';
                return;
            }

            const toProcess = files.slice(0, remaining);
            let processed = 0;

            toProcess.forEach(file => {
                const reader = new FileReader();
                reader.onload = function(e) {
                    const img = new Image();
                    img.onload = function() {
                        const maxDim = 1600;
                        let w = img.width;
                        let h = img.height;
                        if (w > h && w > maxDim) {
                            h = Math.round((h * maxDim) / w);
                            w = maxDim;
                        } else if (h > maxDim) {
                            w = Math.round((w * maxDim) / h);
                            h = maxDim;
                        }
                        const canvas = document.createElement('canvas');
                        canvas.width = w;
                        canvas.height = h;
                        const ctx = canvas.getContext('2d');
                        ctx.drawImage(img, 0, 0, w, h);
                        const dataUrl = canvas.toDataURL('image/jpeg', 0.85);
                        if (currentPhotos.length < MAX_PHOTOS) {
                            currentPhotos.push(dataUrl);
                        }
                        processed++;
                        if (processed === toProcess.length) {
                            renderPhotosPreview();
                            if (!document.getElementById('serialNumber').value.trim()) {
                                detectSerialFromPhotos(false);
                            }
                        }
                    };
                    img.src = e.target.result;
                };
                reader.readAsDataURL(file);
            });

            event.target.value = '';
        }

        function removePhoto(index) {
            currentPhotos.splice(index, 1);
            renderPhotosPreview();
        }

        function renderPhotosPreview() {
            const grid = document.getElementById('photosPreviewGrid');
            document.getElementById('photoCounter').textContent = `${currentPhotos.length}/${MAX_PHOTOS}`;
            document.getElementById('addPhotoBtn').classList.toggle('hidden', currentPhotos.length >= MAX_PHOTOS);
            document.getElementById('scanSerialBtn').classList.toggle('hidden', currentPhotos.length === 0);

            grid.innerHTML = currentPhotos.map((src, idx) => `
                <div class="relative aspect-square rounded-xl overflow-hidden border border-[#e5e7eb] bg-white group">
                    <img src="${src}" alt="Foto ${idx + 1}" class="w-full h-full object-cover">
                    <button type="button" onclick="removePhoto(${idx})" class="absolute top-1 right-1 w-6 h-6 rounded-full bg-black/70 hover:bg-[#dc2626] text-white flex items-center justify-center transition">
                        <i data-lucide="x" class="w-3.5 h-3.5"></i>
                    </button>
                </div>
            `).join('');

            lucide.createIcons();
        }

        // Extrai o Número de Série (S/N) do texto lido pelo OCR
        function extractSerialFromText(rawText) {
            if (!rawText) return '';
            // Remove caracteres chineses/asiáticos e normaliza quebras de linha
            const sanitized = rawText
                .replace(/[\u4e00-\u9fff\u3000-\u303f\uff00-\uffef]/g, ' ')
                .replace(/\r/g, '\n');

            const lines = sanitized.split('\n').map(l => l.trim()).filter(Boolean);
            const labelRegex = /(?:n[º°o]?\s*de\s*s[eé]rie|serial\s*number|service\s*tag|s\s*\/\s*n|serial|\bsn\b)\s*[:\-]?\s*([A-Z0-9][A-Z0-9\-\s]{3,40})/i;

            // 1. Procura linha por linha por um rótulo explícito (ex: SN: XDS-X8 20230800000745)
            for (const line of lines) {
                const match = line.match(labelRegex);
                if (match && match[1]) {
                    const candidate = match[1]
                        .replace(/\s{2,}.*$/, '') // para ao encontrar grande espaço de separação
                        .replace(/[^A-Z0-9\-\s]/gi, '')
                        .trim();
                    if (candidate.length >= 4 && /\d/.test(candidate)) {
                        return candidate.toUpperCase();
                    }
                }
            }

            // 2. Fallback no texto inteiro caso o OCR tenha misturado a quebra de linha
            const flat = sanitized.replace(/\s+/g, ' ');
            const flatMatch = flat.match(labelRegex);
            if (flatMatch && flatMatch[1]) {
                const candidate = flatMatch[1]
                    .replace(/[^A-Z0-9\-\s]/gi, '')
                    .trim();
                if (candidate.length >= 4 && /\d/.test(candidate)) {
                    return candidate.toUpperCase();
                }
            }

            return '';
        }

        // Reconhecimento automático de S/N 100% local via Tesseract.js (funciona no GitHub Pages)
        async function detectSerialFromPhotos(manual = false) {
            if (currentPhotos.length === 0) return;
            const statusEl = document.getElementById('serialScanStatus');
            const progressWrap = document.getElementById('serialScanProgressWrap');
            const progressBar = document.getElementById('serialScanProgressBar');
            const snInput = document.getElementById('serialNumber');
            const scanBtn = document.getElementById('scanSerialBtn');

            if (typeof Tesseract === 'undefined') {
                statusEl.className = 'text-xs font-medium px-3 py-2 rounded-xl bg-amber-50 text-amber-800 border border-amber-200';
                statusEl.textContent = 'Biblioteca de leitura (Tesseract.js) não carregou. Verifique a internet ou digite o S/N manualmente.';
                statusEl.classList.remove('hidden');
                return;
            }

            statusEl.className = 'text-xs font-medium px-3 py-2 rounded-xl bg-blue-50 text-blue-700 border border-blue-200';
            statusEl.textContent = `Iniciando leitura da etiqueta (foto 1/${currentPhotos.length})...`;
            statusEl.classList.remove('hidden');
            progressWrap.classList.remove('hidden');
            progressBar.style.width = '5%';
            if (scanBtn) scanBtn.disabled = true;

            try {
                let foundSerial = '';

                for (let i = 0; i < currentPhotos.length; i++) {
                    const photoIndex = i + 1;
                    const result = await Tesseract.recognize(currentPhotos[i], 'eng', {
                        logger: m => {
                            if (m.status === 'recognizing text') {
                                const pct = Math.round((m.progress || 0) * 100);
                                statusEl.textContent = `Lendo etiqueta da foto ${photoIndex}/${currentPhotos.length}... ${pct}%`;
                                progressBar.style.width = `${Math.max(5, pct)}%`;
                            } else if (m.status) {
                                statusEl.textContent = `Preparando leitura da foto ${photoIndex}/${currentPhotos.length}...`;
                            }
                        }
                    });

                    const text = result?.data?.text || '';
                    const extracted = extractSerialFromText(text);
                    if (extracted) {
                        foundSerial = extracted;
                        break;
                    }
                }

                progressWrap.classList.add('hidden');
                progressBar.style.width = '0%';

                if (foundSerial) {
                    snInput.value = foundSerial;
                    statusEl.className = 'text-xs font-medium px-3 py-2 rounded-xl bg-emerald-50 text-emerald-700 border border-emerald-200';
                    statusEl.textContent = `✓ S/N identificado automaticamente: ${foundSerial}`;
                    showToast(`S/N preenchido: ${foundSerial}`);
                } else {
                    statusEl.className = 'text-xs font-medium px-3 py-2 rounded-xl bg-amber-50 text-amber-800 border border-amber-200';
                    statusEl.textContent = 'Não foi possível identificar o S/N com nitidez. Tire uma foto mais próxima da etiqueta ou digite manualmente.';
                }
            } catch (err) {
                console.warn('Erro no OCR local:', err);
                progressWrap.classList.add('hidden');
                progressBar.style.width = '0%';
                if (manual) {
                    statusEl.className = 'text-xs font-medium px-3 py-2 rounded-xl bg-amber-50 text-amber-800 border border-amber-200';
                    statusEl.textContent = 'Não foi possível ler a imagem neste momento. Digite o S/N manualmente.';
                } else {
                    statusEl.classList.add('hidden');
                }
            } finally {
                if (scanBtn) scanBtn.disabled = false;
            }
        }

        // Visualização Ampliada de Fotos
        function openImageModal(purchaseId, index = 0) {
            const p = appData.purchases.find(x => x.id === purchaseId);
            if (!p || !Array.isArray(p.photos) || p.photos.length === 0) return;
            activeModalPhotos = p.photos;
            activeModalIndex = index;
            updateImageModal();
            document.getElementById('imageModal').classList.remove('hidden');
            lucide.createIcons();
        }

        function updateImageModal() {
            document.getElementById('modalImage').src = activeModalPhotos[activeModalIndex];
            document.getElementById('modalImageCounter').textContent = `Foto ${activeModalIndex + 1} de ${activeModalPhotos.length}`;
            const hasMulti = activeModalPhotos.length > 1;
            document.getElementById('prevPhotoBtn').classList.toggle('hidden', !hasMulti);
            document.getElementById('nextPhotoBtn').classList.toggle('hidden', !hasMulti);
        }

        function navigateModalPhoto(dir) {
            if (activeModalPhotos.length <= 1) return;
            activeModalIndex = (activeModalIndex + dir + activeModalPhotos.length) % activeModalPhotos.length;
            updateImageModal();
        }

        function closeImageModal() {
            document.getElementById('imageModal').classList.add('hidden');
        }

        // Modal de Configurações (Plataformas, Fornecedores & Loja)
        function openSettingsModal() {
            renderSettingsLists();
            populateStoreForm();
            document.getElementById('settingsModal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeSettingsModal() {
            document.getElementById('settingsModal').classList.add('hidden');
        }

        function switchSettingsTab(tab) {
            const isPlat = tab === 'platforms';
            const isSup = tab === 'suppliers';
            const isStore = tab === 'store';
            document.getElementById('tabPlatforms').classList.toggle('hidden', !isPlat);
            document.getElementById('tabSuppliers').classList.toggle('hidden', !isSup);
            document.getElementById('tabStore').classList.toggle('hidden', !isStore);

            document.getElementById('tabBtnPlatforms').className = `pb-2.5 text-sm font-semibold border-b-2 transition whitespace-nowrap ${isPlat ? 'border-[#dc2626] text-[#dc2626]' : 'border-transparent text-[#6b7280] hover:text-[#111827]'}`;
            document.getElementById('tabBtnSuppliers').className = `pb-2.5 text-sm font-semibold border-b-2 transition whitespace-nowrap ${isSup ? 'border-[#dc2626] text-[#dc2626]' : 'border-transparent text-[#6b7280] hover:text-[#111827]'}`;
            document.getElementById('tabBtnStore').className = `pb-2.5 text-sm font-semibold border-b-2 transition whitespace-nowrap ${isStore ? 'border-[#dc2626] text-[#dc2626]' : 'border-transparent text-[#6b7280] hover:text-[#111827]'}`;
        }

        function renderSettingsLists() {
            document.getElementById('platformsList').innerHTML = appData.platforms.map((p, i) => `
                <li class="flex items-center justify-between px-4 py-2.5 bg-white text-sm">
                    <span class="font-medium text-[#111827]">${escapeHtml(p)}</span>
                    <button onclick="removePlatform(${i})" class="p-1.5 text-[#9ca3af] hover:text-[#dc2626] rounded-lg transition">
                        <i data-lucide="trash-2" class="w-4 h-4"></i>
                    </button>
                </li>
            `).join('');

            document.getElementById('suppliersList').innerHTML = appData.suppliers.length
                ? appData.suppliers.map((s, i) => `
                    <li class="flex items-center justify-between px-4 py-2.5 bg-white text-sm">
                        <span class="font-medium text-[#111827]">${escapeHtml(s)}</span>
                        <button onclick="removeSupplier(${i})" class="p-1.5 text-[#9ca3af] hover:text-[#dc2626] rounded-lg transition">
                            <i data-lucide="trash-2" class="w-4 h-4"></i>
                        </button>
                    </li>
                `).join('')
                : `<li class="px-4 py-4 text-center text-xs text-[#6b7280]">Nenhum fornecedor cadastrado.</li>`;

            lucide.createIcons();
        }

        function addPlatform(event) {
            event.preventDefault();
            const val = document.getElementById('newPlatformInput').value.trim();
            if (!val) return;
            if (!appData.platforms.includes(val)) {
                appData.platforms.push(val);
                saveData();
                populateSelects();
                renderSettingsLists();
                showToast('Plataforma adicionada!');
            }
            document.getElementById('newPlatformInput').value = '';
        }

        function removePlatform(index) {
            if (appData.platforms.length <= 1) {
                showToast('Mantenha pelo menos uma plataforma cadastrada.');
                return;
            }
            appData.platforms.splice(index, 1);
            saveData();
            populateSelects();
            renderSettingsLists();
        }

        function addSupplier(event) {
            event.preventDefault();
            const val = document.getElementById('newSupplierInput').value.trim();
            if (!val) return;
            if (!appData.suppliers.includes(val)) {
                appData.suppliers.push(val);
                saveData();
                populateSelects();
                renderSettingsLists();
                showToast('Fornecedor adicionado!');
            }
            document.getElementById('newSupplierInput').value = '';
        }

        function removeSupplier(index) {
            appData.suppliers.splice(index, 1);
            saveData();
            populateSelects();
            renderSettingsLists();
        }

        function populateStoreForm() {
            const info = appData.storeInfo || DEFAULT_DATA.storeInfo;
            document.getElementById('storeNameInput').value = info.name || '';
            document.getElementById('storeSubtitleInput').value = info.subtitle || '';
            document.getElementById('storeDocInput').value = info.doc || '';
            document.getElementById('storePhoneInput').value = info.phone || '';
            document.getElementById('storeEmailInput').value = info.email || '';
            document.getElementById('storeAddressInput').value = info.address || '';
            tempStoreLogo = info.logo || '';
            updateStoreLogoPreview();
        }

        function updateStoreLogoPreview() {
            const img = document.getElementById('storeLogoPreview');
            const placeholder = document.getElementById('storeLogoPlaceholder');
            const removeBtn = document.getElementById('removeStoreLogoBtn');
            if (tempStoreLogo) {
                img.src = tempStoreLogo;
                img.classList.remove('hidden');
                placeholder.classList.add('hidden');
                removeBtn.classList.remove('hidden');
            } else {
                img.src = '';
                img.classList.add('hidden');
                placeholder.classList.remove('hidden');
                removeBtn.classList.add('hidden');
            }
        }

        function handleStoreLogoUpload(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                const img = new Image();
                img.onload = function() {
                    const maxDim = 400;
                    let w = img.width;
                    let h = img.height;
                    if (w > h && w > maxDim) {
                        h = Math.round((h * maxDim) / w);
                        w = maxDim;
                    } else if (h > maxDim) {
                        w = Math.round((w * maxDim) / h);
                        h = maxDim;
                    }
                    const canvas = document.createElement('canvas');
                    canvas.width = w;
                    canvas.height = h;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, w, h);
                    tempStoreLogo = canvas.toDataURL('image/png');
                    updateStoreLogoPreview();
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
            event.target.value = '';
        }

        function removeStoreLogo() {
            tempStoreLogo = '';
            updateStoreLogoPreview();
        }

        function saveStoreInfo(event) {
            event.preventDefault();
            appData.storeInfo = {
                name: document.getElementById('storeNameInput').value.trim() || 'DCN Informática',
                subtitle: document.getElementById('storeSubtitleInput').value.trim(),
                doc: document.getElementById('storeDocInput').value.trim(),
                phone: document.getElementById('storePhoneInput').value.trim(),
                email: document.getElementById('storeEmailInput').value.trim(),
                address: document.getElementById('storeAddressInput').value.trim(),
                logo: tempStoreLogo
            };
            if (saveData()) {
                applyStoreBranding();
                showToast('Dados da loja e logomarca salvos!');
            }
        }

        // Backup & Exportação
        function openBackupModal() {
            document.getElementById('backupModal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeBackupModal() {
            document.getElementById('backupModal').classList.add('hidden');
        }

        function exportJSON() {
            const blob = new Blob([JSON.stringify(appData, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `backup_dcn_compras_${getTodayISO()}.json`;
            a.click();
            URL.revokeObjectURL(url);
            showToast('Backup JSON baixado!');
        }

        function exportCSV() {
            const headers = ['Produto', 'Plataforma', 'Fornecedor', 'Pedido', 'Serial', 'Data Compra', 'Status', 'Data Recebimento', 'Garantia (meses)', 'Qtd', 'Custo Unit', 'Venda Unit', 'Lucro Total'];
            const rows = appData.purchases.map(p => {
                const qty = p.quantity || 1;
                const profit = p.salePrice > 0 ? ((p.salePrice - p.costPrice) * qty).toFixed(2) : '0.00';
                return [
                    `"${(p.name || '').replace(/"/g, '""')}"`,
                    `"${(p.platform || '').replace(/"/g, '""')}"`,
                    `"${(p.supplier || '').replace(/"/g, '""')}"`,
                    `"${(p.orderNumber || '').replace(/"/g, '""')}"`,
                    `"${(p.serialNumber || '').replace(/"/g, '""')}"`,
                    p.purchaseDate || '',
                    p.received ? 'Disponível à Venda' : 'A Receber',
                    p.receivedDate || '',
                    p.warrantyMonths || 0,
                    qty,
                    (p.costPrice || 0).toFixed(2),
                    (p.salePrice || 0).toFixed(2),
                    profit
                ].join(';');
            });
            const csv = '\uFEFF' + [headers.join(';'), ...rows].join('\n');
            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `relatorio_dcn_compras_${getTodayISO()}.csv`;
            a.click();
            URL.revokeObjectURL(url);
            showToast('Planilha CSV exportada!');
        }

        function importJSON(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const imported = JSON.parse(e.target.result);
                    if (!Array.isArray(imported.purchases)) throw new Error('Formato inválido');
                    openConfirmModal(
                        'Restaurar Backup',
                        `Deseja substituir os dados atuais pelos ${imported.purchases.length} registros deste backup?`,
                        () => {
                            appData = {
                                platforms: Array.isArray(imported.platforms) && imported.platforms.length ? imported.platforms : [...DEFAULT_DATA.platforms],
                                suppliers: Array.isArray(imported.suppliers) ? imported.suppliers : [],
                                storeInfo: { ...DEFAULT_DATA.storeInfo, ...(imported.storeInfo || {}) },
                                purchases: imported.purchases.map(p => ({
                                    ...p,
                                    costPrice: p.costPrice !== undefined ? parseFloat(p.costPrice) || 0 : (parseFloat(p.price) || 0),
                                    salePrice: p.salePrice !== undefined ? parseFloat(p.salePrice) || 0 : 0,
                                    quantity: parseInt(p.quantity, 10) || 1,
                                    warrantyMonths: parseInt(p.warrantyMonths, 10) || 0,
                                    photos: Array.isArray(p.photos) ? p.photos : (p.photo ? [p.photo] : []),
                                    received: Boolean(p.received),
                                    receivedDate: p.receivedDate || ''
                                }))
                            };
                            saveData();
                            applyStoreBranding();
                            populateSelects();
                            renderPurchases();
                            closeBackupModal();
                            showToast('Backup restaurado com sucesso!');
                        }
                    );
                } catch (err) {
                    showToast('Arquivo JSON inválido.');
                }
            };
            reader.readAsText(file);
            event.target.value = '';
        }

        // Inicialização
        document.addEventListener('DOMContentLoaded', () => {
            applyStoreBranding();
            populateSelects();
            renderPurchases();
            lucide.createIcons();
        });
    </script>
</body>
</html>
