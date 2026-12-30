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
                            <input id="photoInput" type="file" accept="image/*" multiple class="hidden" onchange="handlePhotoUpload(event)">
                        </label>
                        <button type="button" id="detectSerialBtn" onclick="detectSerialFromPhotos()" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-gray-900 hover:bg-black text-white text-xs font-bold transition">
                            <i data-lucide="scan-line" class="w-4 h-4"></i>
                            Ler S/N das fotos (IA)
                        </button>
                    </div>

                    <div id="serialDetectStatus" class="hidden text-xs font-medium px-3 py-2 rounded-xl border"></div>
                </div>

                <!-- Dados Principais -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-bold text-gray-700 mb-1">Nome / Modelo do Produto *</label>
                        <input id="productName" type="text" required placeholder="Ex: Placa-Mãe GT-H110, RX 580 8GB, SSD NVMe 1TB..."
                            class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm focus:outline-none focus:ring-2 focus:ring-[#dc2626]/30 focus:border-[#dc2626]">
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">Plataforma *</label>
                        <select id="platformSelect" required class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-[#dc2626]/30 focus:border-[#dc2626]"></select>
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">Fornecedor</label>
                        <div class="flex gap-2">
                            <select id="supplierSelect" class="flex-1 px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-[#dc2626]/30 focus:border-[#dc2626]"></select>
                            <button type="button" onclick="toggleQuickSupplier()" class="px-3 py-2.5 rounded-xl bg-red-50 hover:bg-red-100 text-[#dc2626] text-xs font-bold whitespace-nowrap transition">+ Novo</button>
                        </div>
                        <div id="quickSupplierBox" class="hidden mt-2 flex gap-2">
                            <input id="quickSupplierInput" type="text" placeholder="Nome do fornecedor..."
                                class="flex-1 px-3 py-2 rounded-lg border border-gray-300 text-xs focus:outline-none focus:border-[#dc2626]">
                            <button type="button" onclick="addQuickSupplier()" class="px-3 py-2 rounded-lg bg-[#dc2626] text-white text-xs font-bold">Salvar</button>
                        </div>
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">Nº do Pedido</label>
                        <input id="orderCode" type="text" placeholder="Ex: #20000084920"
                            class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm focus:outline-none focus:ring-2 focus:ring-[#dc2626]/30 focus:border-[#dc2626]">
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">Número de Série (S/N)</label>
                        <input id="serialNumber" type="text" placeholder="Preenchido automático ou manual"
                            class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm font-mono focus:outline-none focus:ring-2 focus:ring-[#dc2626]/30 focus:border-[#dc2626]">
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">Data da Compra *</label>
                        <input id="purchaseDate" type="date" required
                            class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm focus:outline-none focus:ring-2 focus:ring-[#dc2626]/30 focus:border-[#dc2626]">
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">Quantidade</label>
                        <input id="quantity" type="number" min="1" value="1" oninput="updateLiveFinance()"
                            class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm focus:outline-none focus:ring-2 focus:ring-[#dc2626]/30 focus:border-[#dc2626]">
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">Garantia</label>
                        <select id="warrantyMonths" class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-[#dc2626]/30 focus:border-[#dc2626]">
                            <option value="3">3 meses (90 dias)</option>
                            <option value="6">6 meses</option>
                            <option value="12" selected>12 meses (1 ano)</option>
                            <option value="24">24 meses (2 anos)</option>
                        </select>
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">Status de Recebimento</label>
                        <select id="statusSelect" class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-[#dc2626]/30 focus:border-[#dc2626]">
                            <option value="pending">A Receber (Compra)</option>
                            <option value="available">Recebido (Disponível à Venda)</option>
                        </select>
                    </div>
                </div>

                <!-- Controle Financeiro -->
                <div class="bg-gray-50 rounded-2xl border border-gray-200 p-4 space-y-3">
                    <h3 class="text-xs font-extrabold uppercase tracking-wider text-gray-800">Controle de Custo, Venda &amp; Lucro</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-bold text-gray-600 mb-1">Preço de Custo (Unitário R$)</label>
                            <input id="costPrice" type="number" step="0.01" min="0" placeholder="0.00" oninput="updateLiveFinance()"
                                class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm bg-white focus:outline-none focus:border-[#dc2626]">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-gray-600 mb-1">Preço de Venda (Unitário R$)</label>
                            <input id="salePrice" type="number" step="0.01" min="0" placeholder="0.00" oninput="updateLiveFinance()"
                                class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm bg-white focus:outline-none focus:border-[#dc2626]">
                        </div>
                    </div>
                    <div class="grid grid-cols-3 gap-2 text-center pt-1">
                        <div class="bg-white rounded-xl border border-gray-200 p-2.5">
                            <span class="block text-[10px] font-bold uppercase text-gray-500">Lucro Unit.</span>
                            <span id="liveUnitProfit" class="text-sm font-extrabold text-gray-900">R$ 0,00</span>
                        </div>
                        <div class="bg-white rounded-xl border border-gray-200 p-2.5">
                            <span class="block text-[10px] font-bold uppercase text-gray-500">Markup (%)</span>
                            <span id="liveMarkup" class="text-sm font-extrabold text-[#dc2626]">0,0%</span>
                        </div>
                        <div class="bg-white rounded-xl border border-gray-200 p-2.5">
                            <span class="block text-[10px] font-bold uppercase text-gray-500">Lucro Total</span>
                            <span id="liveTotalProfit" class="text-sm font-extrabold text-gray-900">R$ 0,00</span>
                        </div>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold text-gray-700 mb-1">Observações</label>
                    <textarea id="notes" rows="2" placeholder="Detalhes da garantia, estado do produto, nota fiscal..."
                        class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm focus:outline-none focus:ring-2 focus:ring-[#dc2626]/30 focus:border-[#dc2626]"></textarea>
                </div>

                <div class="flex items-center justify-end gap-2.5 pt-2 border-t border-gray-200">
                    <button type="button" onclick="closePurchaseModal()" class="px-5 py-2.5 rounded-xl border border-gray-300 text-sm font-bold text-gray-700 hover:bg-gray-50">Cancelar</button>
                    <button type="submit" class="px-6 py-2.5 rounded-xl bg-[#dc2626] hover:bg-red-700 text-white text-sm font-bold shadow-sm">Salvar Registro</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal: Seletor Rápido para Nova Venda -->
    <div id="quickSellModal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-lg rounded-2xl shadow-2xl max-h-[85vh] flex flex-col overflow-hidden fade-in">
            <div class="px-6 py-4 border-b border-gray-200 flex items-center justify-between">
                <h2 class="text-lg font-extrabold text-gray-900 flex items-center gap-2">
                    <i data-lucide="shopping-cart" class="w-5 h-5 text-emerald-600"></i>
                    Selecionar Produto para Venda
                </h2>
                <button onclick="closeQuickSellModal()" class="p-2 rounded-lg text-gray-400 hover:bg-gray-100"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <div id="quickSellList" class="p-4 overflow-y-auto space-y-2.5"></div>
        </div>
    </div>

    <!-- Modal: Vender Produto (Dados do Cliente + Garantia) -->
    <div id="sellModal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-lg rounded-2xl shadow-2xl max-h-[92vh] flex flex-col overflow-hidden fade-in">
            <div class="px-6 py-4 border-b border-gray-200 flex items-center justify-between">
                <h2 class="text-lg font-extrabold text-gray-900 flex items-center gap-2">
                    <i data-lucide="receipt" class="w-5 h-5 text-emerald-600"></i>
                    Registrar Venda &amp; Garantia
                </h2>
                <button onclick="closeSellModal()" class="p-2 rounded-lg text-gray-400 hover:bg-gray-100"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <form onsubmit="confirmSale(event)" class="p-6 space-y-4 overflow-y-auto">
                <input type="hidden" id="sellPurchaseId">
                <div class="bg-emerald-50 border border-emerald-200 rounded-xl p-3">
                    <p id="sellProductTitle" class="text-sm font-extrabold text-emerald-900"></p>
                    <p id="sellProductSerial" class="text-xs font-mono text-emerald-700 mt-0.5"></p>
                </div>
                <div>
                    <label class="block text-xs font-bold text-gray-700 mb-1">Nome do Cliente *</label>
                    <input id="customerName" type="text" required placeholder="Nome completo do cliente"
                        class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm focus:outline-none focus:border-emerald-600">
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">CPF / CNPJ</label>
                        <input id="customerDoc" type="text" placeholder="000.000.000-00"
                            class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm focus:outline-none focus:border-emerald-600">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">Telefone / WhatsApp</label>
                        <input id="customerPhone" type="text" placeholder="(85) 99999-9999"
                            class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm focus:outline-none focus:border-emerald-600">
                    </div>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">Data da Venda *</label>
                        <input id="saleDate" type="date" required
                            class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm focus:outline-none focus:border-emerald-600">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">Valor Final (R$) *</label>
                        <input id="finalSalePrice" type="number" step="0.01" min="0" required
                            class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm focus:outline-none focus:border-emerald-600">
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-bold text-gray-700 mb-1">Forma de Pagamento</label>
                    <select id="paymentMethod" class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm bg-white focus:outline-none focus:border-emerald-600">
                        <option value="Pix">Pix</option>
                        <option value="Dinheiro">Dinheiro</option>
                        <option value="Cartão de Crédito">Cartão de Crédito</option>
                        <option value="Cartão de Débito">Cartão de Débito</option>
                        <option value="Transferência">Transferência</option>
                    </select>
                </div>
                <div>
                    <label class="block text-xs font-bold text-gray-700 mb-1">Observações da Venda</label>
                    <textarea id="saleNotes" rows="2" placeholder="Condição do produto, acessórios inclusos..."
                        class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm focus:outline-none focus:border-emerald-600"></textarea>
                </div>
                <div class="flex justify-end gap-2 pt-2 border-t border-gray-200">
                    <button type="button" onclick="closeSellModal()" class="px-4 py-2.5 rounded-xl border border-gray-300 text-sm font-bold text-gray-700">Cancelar</button>
                    <button type="submit" class="px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold">Confirmar &amp; Gerar PDF</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Modal: Configurações & Loja -->
    <div id="settingsModal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-2xl rounded-2xl shadow-2xl max-h-[92vh] flex flex-col overflow-hidden fade-in">
            <div class="px-6 py-4 border-b border-gray-200 flex items-center justify-between">
                <h2 class="text-lg font-extrabold text-gray-900 flex items-center gap-2">
                    <i data-lucide="settings" class="w-5 h-5 text-[#dc2626]"></i>
                    Configurações &amp; Dados da Loja
                </h2>
                <button onclick="closeSettingsModal()" class="p-2 rounded-lg text-gray-400 hover:bg-gray-100"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>

            <div class="flex border-b border-gray-200 px-6 bg-gray-50">
                <button onclick="setSettingsTab('store')" id="stabStore" class="py-3 px-4 text-xs font-bold uppercase tracking-wider border-b-2 border-[#dc2626] text-[#dc2626]">Dados da Loja, Nuvem &amp; IA</button>
                <button onclick="setSettingsTab('lists')" id="stabLists" class="py-3 px-4 text-xs font-bold uppercase tracking-wider border-b-2 border-transparent text-gray-500">Plataformas &amp; Fornecedores</button>
            </div>

            <div class="p-6 overflow-y-auto flex-1 space-y-5">
                <div id="settingsStorePane" class="space-y-4">
                    <div class="flex flex-col sm:flex-row items-center gap-4 bg-gray-50 p-4 rounded-2xl border border-gray-200">
                        <div class="h-20 w-36 rounded-xl bg-white border border-gray-200 flex items-center justify-center overflow-hidden p-2">
                            <img id="settingsLogoPreview" src="" alt="Preview Logo" class="hidden max-h-full max-w-full object-contain">
                            <i id="settingsLogoPlaceholder" data-lucide="image" class="w-8 h-8 text-gray-300"></i>
                        </div>
                        <div class="space-y-2 text-center sm:text-left">
                            <p class="text-sm font-bold text-gray-800">Logomarca da Loja</p>
                            <div class="flex flex-wrap gap-2 justify-center sm:justify-start">
                                <label class="cursor-pointer px-3.5 py-2 rounded-xl bg-[#dc2626] text-white text-xs font-bold">
                                    Enviar Logo
                                    <input type="file" accept="image/*" class="hidden" onchange="handleLogoUpload(event)">
                                </label>
                                <button type="button" onclick="removeStoreLogo()" class="px-3.5 py-2 rounded-xl border border-gray-300 text-xs font-bold text-gray-700 hover:bg-gray-100">Remover</button>
                            </div>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-xs font-bold text-gray-700 mb-1">Nome da Loja</label>
                            <input id="storeName" type="text" class="w-full px-3.5 py-2 rounded-xl border border-gray-300 text-sm">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-gray-700 mb-1">Subtítulo</label>
                            <input id="storeSubtitle" type="text" class="w-full px-3.5 py-2 rounded-xl border border-gray-300 text-sm">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-gray-700 mb-1">CNPJ / CPF</label>
                            <input id="storeCnpj" type="text" class="w-full px-3.5 py-2 rounded-xl border border-gray-300 text-sm">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-gray-700 mb-1">Telefone / WhatsApp</label>
                            <input id="storePhone" type="text" class="w-full px-3.5 py-2 rounded-xl border border-gray-300 text-sm">
                        </div>
                        <div class="sm:col-span-2">
                            <label class="block text-xs font-bold text-gray-700 mb-1">E-mail</label>
                            <input id="storeEmail" type="email" class="w-full px-3.5 py-2 rounded-xl border border-gray-300 text-sm">
                        </div>
                        <div class="sm:col-span-2">
                            <label class="block text-xs font-bold text-gray-700 mb-1">Endereço Completo</label>
                            <input id="storeAddress" type="text" class="w-full px-3.5 py-2 rounded-xl border border-gray-300 text-sm">
                        </div>
                    </div>

                    <!-- URL de Sincronização Google Drive / Sheets -->
                    <div class="bg-emerald-50/70 border border-emerald-200 rounded-2xl p-4 space-y-2">
                        <label class="text-xs font-extrabold uppercase tracking-wider text-emerald-800 flex items-center gap-1.5">
                            <i data-lucide="cloud" class="w-4 h-4"></i>
                            URL de Sincronização (Google Sheets / Drive)
                        </label>
                        <input id="sheetsSyncUrl" type="url" placeholder="https://script.google.com/macros/s/.../exec"
                            class="w-full px-3.5 py-2.5 rounded-xl border border-emerald-200 bg-white text-xs font-mono focus:outline-none focus:border-emerald-600">
                        <p class="text-[11px] text-emerald-900/80">
                            Já configurada com a sua planilha. Todas as compras, vendas, clientes e S/N são salvos automaticamente na nuvem.
                        </p>
                    </div>

                    <!-- Configuração da Chave da API do Gemini -->
                    <div class="bg-red-50/60 border border-red-200 rounded-2xl p-4 space-y-2">
                        <div class="flex items-center justify-between gap-2">
                            <label class="text-xs font-extrabold uppercase tracking-wider text-[#dc2626] flex items-center gap-1.5">
                                <i data-lucide="sparkles" class="w-4 h-4"></i>
                                Chave da API do Gemini (Leitura S/N com IA)
                            </label>
                            <a href="https://aistudio.google.com/apikey" target="_blank" rel="noopener noreferrer" class="text-[11px] font-bold text-[#dc2626] underline">Gerar chave grátis</a>
                        </div>
                        <input id="geminiApiKey" type="password" placeholder="Cole sua chave AIzaSy... aqui"
                            class="w-full px-3.5 py-2.5 rounded-xl border border-red-200 bg-white text-sm font-mono focus:outline-none focus:border-[#dc2626]">
                        <p class="text-[11px] text-gray-600">
                            Salva <strong>somente neste navegador</strong> (`localStorage`) e nunca é enviada para a planilha nem exposta no GitHub.
                        </p>
                    </div>

                    <button onclick="saveStoreSettings()" class="w-full py-3 rounded-xl bg-[#dc2626] hover:bg-red-700 text-white text-sm font-bold transition">Salvar Configurações</button>
                </div>

                <!-- Aba: Plataformas e Fornecedores -->
                <div id="settingsListsPane" class="hidden space-y-5">
                    <div>
                        <h3 class="text-xs font-extrabold uppercase tracking-wider text-gray-700 mb-2">Plataformas de Compra</h3>
                        <div class="flex gap-2 mb-3">
                            <input id="newPlatformInput" type="text" placeholder="Ex: Shopee, AliExpress..." class="flex-1 px-3 py-2 rounded-xl border border-gray-300 text-sm">
                            <button onclick="addPlatform()" class="px-4 py-2 rounded-xl bg-gray-900 text-white text-xs font-bold">Adicionar</button>
                        </div>
                        <div id="platformsList" class="flex flex-wrap gap-2"></div>
                    </div>

                    <div class="pt-4 border-t border-gray-200">
                        <h3 class="text-xs font-extrabold uppercase tracking-wider text-gray-700 mb-2">Fornecedores</h3>
                        <div class="flex gap-2 mb-3">
                            <input id="newSupplierInput" type="text" placeholder="Ex: Distribuidora X..." class="flex-1 px-3 py-2 rounded-xl border border-gray-300 text-sm">
                            <button onclick="addSupplier()" class="px-4 py-2 rounded-xl bg-gray-900 text-white text-xs font-bold">Adicionar</button>
                        </div>
                        <div id="suppliersList" class="flex flex-wrap gap-2"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Modal: Backup / Exportar -->
    <div id="backupModal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-md rounded-2xl shadow-2xl p-6 space-y-4 fade-in">
            <div class="flex items-center justify-between">
                <h2 class="text-lg font-extrabold text-gray-900">Backup &amp; Exportação</h2>
                <button onclick="closeBackupModal()" class="p-2 rounded-lg text-gray-400 hover:bg-gray-100"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <p class="text-xs text-gray-500">Seus dados já sincronizam com o Google Drive, mas você também pode baixar uma cópia local em JSON ou CSV.</p>
            <div class="space-y-2.5">
                <button onclick="syncPushToSheets(true)" class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold flex items-center justify-center gap-2">
                    <i data-lucide="cloud-upload" class="w-4 h-4"></i> Forçar Envio para o Google Sheets
                </button>
                <button onclick="exportBackupJSON()" class="w-full py-3 rounded-xl bg-gray-900 hover:bg-black text-white text-sm font-bold flex items-center justify-center gap-2">
                    <i data-lucide="download" class="w-4 h-4"></i> Baixar Backup JSON
                </button>
                <label class="w-full py-3 rounded-xl border border-gray-300 hover:bg-gray-50 text-gray-800 text-sm font-bold flex items-center justify-center gap-2 cursor-pointer">
                    <i data-lucide="upload" class="w-4 h-4"></i> Restaurar Backup JSON
                    <input type="file" accept=".json" class="hidden" onchange="importBackupJSON(event)">
                </label>
                <button onclick="exportCSV()" class="w-full py-3 rounded-xl border border-gray-300 hover:bg-gray-50 text-gray-800 text-sm font-bold flex items-center justify-center gap-2">
                    <i data-lucide="file-spreadsheet" class="w-4 h-4"></i> Exportar Planilha CSV
                </button>
            </div>
        </div>
    </div>

    <!-- Modal: Foto Ampliada -->
    <div id="lightboxModal" class="hidden fixed inset-0 z-50 bg-black/85 flex items-center justify-center p-4" onclick="closeLightbox()">
        <img id="lightboxImg" src="" class="max-w-full max-h-[90vh] rounded-xl shadow-2xl object-contain">
    </div>

    <!-- Área de Impressão / PDF (Termo de Venda e Garantia) -->
    <div id="printReceiptArea" class="hidden"></div>

    <script>
        const STORAGE_KEY = 'dcn_controle_compras_v5';
        const SYNC_URL_KEY = 'dcn_sheets_sync_url';
        const DEFAULT_SYNC_URL = 'https://script.google.com/macros/s/AKfycbyrXbaN-QZTPlyfaJqAmc143pa46U6_w2HuFfmmu958VnzmOaPLq8tGVeVTrDNGoTzp/exec';

        const DEFAULT_STORE = {
            name: 'DCN Informática',
            subtitle: 'Controle de Compras, Estoque & Garantia',
            cnpj: '',
            phone: '(85) 98740-3422',
            email: '',
            address: 'Rua Rio Araguaia, 862, Jardim Iracema, Fortaleza - CE',
            logo: '',
            geminiApiKey: ''
        };
        const DEFAULT_PLATFORMS = ['Mercado Livre', 'Shopee', 'AliExpress', 'Amazon', 'Kabum', 'Pichau', 'Distribuidor Local', 'OLX'];
        const DEFAULT_SUPPLIERS = ['Não informado', 'Fornecedor Local'];

        let state = {
            purchases: [],
            platforms: [...DEFAULT_PLATFORMS],
            suppliers: [...DEFAULT_SUPPLIERS],
            store: { ...DEFAULT_STORE }
        };
        let currentTab = 'pending';
        let tempPhotos = [];

        function getSyncUrl() {
            const saved = (localStorage.getItem(SYNC_URL_KEY) || '').trim();
            return saved || DEFAULT_SYNC_URL;
        }

        function setSyncUrl(url) {
            localStorage.setItem(SYNC_URL_KEY, (url || '').trim());
        }

        function setSyncBadge(status, label) {
            const badge = document.getElementById('syncBadge');
            const dot = document.getElementById('syncDot');
            const text = document.getElementById('syncText');
            if (!badge || !dot || !text) return;
            text.textContent = label;
            badge.className = 'cursor-pointer inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[11px] font-bold border ';
            dot.className = 'w-2 h-2 rounded-full ';
            if (status === 'ok') {
                badge.className += 'bg-emerald-50 text-emerald-700 border-emerald-200';
                dot.className += 'bg-emerald-500';
            } else if (status === 'loading') {
                badge.className += 'bg-blue-50 text-blue-700 border-blue-200';
                dot.className += 'bg-blue-500 animate-pulse';
            } else {
                badge.className += 'bg-amber-50 text-amber-700 border-amber-200';
                dot.className += 'bg-amber-500';
            }
        }

        async function syncPullFromSheets(showAlert = false) {
            const url = getSyncUrl();
            if (!url) return;
            setSyncBadge('loading', 'Sincronizando...');
            try {
                const res = await fetch(url, { method: 'GET' });
                const json = await res.json();
                if (json && json.ok && json.data && Array.isArray(json.data.purchases)) {
                    const localPhotosMap = {};
                    state.purchases.forEach(p => {
                        if (p.id && Array.isArray(p.photos) && p.photos.length) localPhotosMap[p.id] = p.photos;
                    });
                    state = {
                        purchases: json.data.purchases.map(p => ({
                            ...p,
                            photos: (Array.isArray(p.photos) && p.photos.length) ? p.photos : (localPhotosMap[p.id] || [])
                        })),
                        platforms: Array.isArray(json.data.platforms) && json.data.platforms.length ? json.data.platforms : state.platforms,
                        suppliers: Array.isArray(json.data.suppliers) && json.data.suppliers.length ? json.data.suppliers : state.suppliers,
                        store: {
                            ...DEFAULT_STORE,
                            ...(json.data.store || {}),
                            logo: state.store.logo || '',
                            geminiApiKey: state.store.geminiApiKey || ''
                        }
                    };
                    localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
                    applyStoreBranding();
                    renderPurchases();
                    setSyncBadge('ok', 'Nuvem OK');
                    if (showAlert) alert('Dados sincronizados com o Google Drive!');
                } else {
                    setSyncBadge('ok', 'Nuvem OK');
                    if (showAlert) alert('Conectado ao Google Sheets! A planilha ainda está vazia.');
                }
            } catch (err) {
                console.error('Falha ao puxar da planilha:', err);
                setSyncBadge('warn', 'Offline');
                if (showAlert) alert('Não foi possível conectar ao Google Sheets agora. Verifique sua internet.');
            }
        }

        async function syncPushToSheets(showAlert = false) {
            const url = getSyncUrl();
            if (!url) return;
            setSyncBadge('loading', 'Salvando...');
            const payload = {
                ...state,
                store: { ...state.store, logo: '', geminiApiKey: '' },
                purchases: state.purchases.map(p => ({ ...p, photos: [] }))
            };
            try {
                await fetch(url, {
                    method: 'POST',
                    mode: 'no-cors',
                    headers: { 'Content-Type': 'text/plain;charset=utf-8' },
                    body: JSON.stringify(payload)
                });
                setSyncBadge('ok', 'Nuvem OK');
                if (showAlert) alert('Dados enviados para a sua planilha no Google Drive!');
            } catch (err) {
                console.error('Falha ao enviar para a planilha:', err);
                setSyncBadge('warn', 'Offline');
                if (showAlert) alert('Erro ao enviar para o Google Sheets.');
            }
        }

        function escapeHtml(str) {
            return String(str ?? '')
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#39;');
        }

        function formatBRL(v) {
            return Number(v || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
        }

        function formatDateBR(iso) {
            if (!iso) return '-';
            const [y, m, d] = iso.split('T')[0].split('-');
            if (!y || !m || !d) return iso;
            return `${d}/${m}/${y}`;
        }

        function addMonthsToDate(isoDate, months) {
            if (!isoDate) return '';
            const d = new Date(isoDate + 'T12:00:00');
            d.setMonth(d.getMonth() + Number(months || 3));
            return d.toISOString().split('T')[0];
        }

        function loadData() {
            const raw = localStorage.getItem(STORAGE_KEY)
                || localStorage.getItem('dcn_controle_compras_v4')
                || localStorage.getItem('dcn_controle_compras_v3')
                || localStorage.getItem('dcn_controle_compras_v2')
                || localStorage.getItem('dcn_controle_compras');
            if (raw) {
                try {
                    const parsed = JSON.parse(raw);
                    state.purchases = Array.isArray(parsed.purchases) ? parsed.purchases : [];
                    state.platforms = Array.isArray(parsed.platforms) && parsed.platforms.length ? parsed.platforms : [...DEFAULT_PLATFORMS];
                    state.suppliers = Array.isArray(parsed.suppliers) && parsed.suppliers.length ? parsed.suppliers : [...DEFAULT_SUPPLIERS];
                    state.store = { ...DEFAULT_STORE, ...(parsed.store || {}) };
                } catch (e) {
                    console.error('Erro ao ler localStorage:', e);
                }
            }
            applyStoreBranding();
            renderPurchases();
        }

        function saveData() {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
            syncPushToSheets(false);
        }

        function applyStoreBranding() {
            const s = state.store;
            document.getElementById('headerStoreName').textContent = s.name || 'DCN Informática';
            document.getElementById('headerStoreSubtitle').textContent = s.subtitle || 'Controle de Compras, Estoque & Garantia';
            const logoImg = document.getElementById('headerLogoImg');
            const logoIcon = document.getElementById('headerLogoIcon');
            const wrap = document.getElementById('headerLogoWrap');
            if (s.logo) {
                logoImg.src = s.logo;
                logoImg.classList.remove('hidden');
                logoIcon.classList.add('hidden');
                wrap.classList.remove('bg-[#dc2626]');
                wrap.classList.add('bg-white', 'border', 'border-gray-200');
            } else {
                logoImg.classList.add('hidden');
                logoIcon.classList.remove('hidden');
                wrap.classList.add('bg-[#dc2626]');
                wrap.classList.remove('bg-white', 'border', 'border-gray-200');
            }
        }

        function setTab(tab) {
            currentTab = tab;
            const active = 'px-4 py-2 rounded-xl text-sm font-bold transition flex items-center gap-2 bg-[#dc2626] text-white';
            const inactive = 'px-4 py-2 rounded-xl text-sm font-bold transition flex items-center gap-2 bg-gray-100 text-gray-700 hover:bg-gray-200';
            document.getElementById('tabPending').className = tab === 'pending' ? active : inactive;
            document.getElementById('tabAvailable').className = tab === 'available' ? active : inactive;
            document.getElementById('tabSold').className = tab === 'sold' ? active : inactive;
            renderPurchases();
        }

        function renderPurchases() {
            const q = (document.getElementById('searchInput').value || '').trim().toLowerCase();
            const pending = state.purchases.filter(p => p.status === 'pending');
            const available = state.purchases.filter(p => p.status === 'available');
            const sold = state.purchases.filter(p => p.status === 'sold');

            document.getElementById('badgePending').textContent = pending.length;
            document.getElementById('badgeAvailable').textContent = available.length;
            document.getElementById('badgeSold').textContent = sold.length;

            const stockAndPendingCost = [...pending, ...available].reduce((sum, p) => sum + (Number(p.costPrice || 0) * Number(p.quantity || 1)), 0);
            const totalSoldVal = sold.reduce((sum, p) => sum + Number(p.sale?.finalPrice ?? p.salePrice ?? 0), 0);
            const totalProfitVal = state.purchases.reduce((sum, p) => {
                const cost = Number(p.costPrice || 0) * Number(p.quantity || 1);
                const rev = p.status === 'sold' ? Number(p.sale?.finalPrice ?? p.salePrice ?? 0) : (Number(p.salePrice || 0) * Number(p.quantity || 1));
                return sum + (rev - cost);
            }, 0);

            document.getElementById('statAvailableCount').textContent = available.length;
            document.getElementById('statPendingCount').textContent = `${pending.length} a receber`;
            document.getElementById('statTotalCost').textContent = formatBRL(stockAndPendingCost);
            document.getElementById('statTotalSold').textContent = formatBRL(totalSoldVal);
            document.getElementById('statSoldCount').textContent = `${sold.length} venda(s)`;
            document.getElementById('statTotalProfit').textContent = formatBRL(totalProfitVal);

            let list = currentTab === 'pending' ? pending : currentTab === 'available' ? available : sold;
            if (q) {
                list = list.filter(p =>
                    (p.name || '').toLowerCase().includes(q) ||
                    (p.serial || '').toLowerCase().includes(q) ||
                    (p.supplier || '').toLowerCase().includes(q) ||
                    (p.platform || '').toLowerCase().includes(q) ||
                    (p.sale?.customerName || '').toLowerCase().includes(q)
                );
            }

            const grid = document.getElementById('purchasesGrid');
            const empty = document.getElementById('emptyState');

            if (!list.length) {
                grid.innerHTML = '';
                empty.classList.remove('hidden');
                lucide.createIcons();
                return;
            }
            empty.classList.add('hidden');

            grid.innerHTML = list.map(p => {
                const thumb = p.photos && p.photos.length ? p.photos[0] : '';
                const profit = (Number(p.salePrice || 0) - Number(p.costPrice || 0)) * Number(p.quantity || 1);
                const warrantyEnd = addMonthsToDate(p.sale?.date || p.receivedDate || p.purchaseDate, p.warrantyMonths || 12);

                let actions = '';
                if (p.status === 'pending') {
                    actions = `<button onclick="markAsReceived('${p.id}')" class="flex-1 py-2 px-3 rounded-xl bg-gray-900 hover:bg-black text-white text-xs font-bold">Marcar como Recebido</button>`;
                } else if (p.status === 'available') {
                    actions = `
                        <button onclick="openSellModal('${p.id}')" class="flex-1 py-2 px-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold">Vender</button>
                        <button onclick="markAsPending('${p.id}')" class="py-2 px-3 rounded-xl border border-gray-300 text-gray-700 text-xs font-bold">Desfazer</button>
                    `;
                } else {
                    actions = `<button onclick="printWarrantyReceipt('${p.id}')" class="flex-1 py-2 px-3 rounded-xl bg-[#dc2626] hover:bg-red-700 text-white text-xs font-bold">Gerar PDF / Termo</button>`;
                }

                return `<article class="bg-white rounded-2xl border border-gray-200/80 shadow-sm overflow-hidden flex flex-col">
                    <div class="p-4 flex gap-3">
                        <div class="w-20 h-20 rounded-xl bg-gray-100 border border-gray-200 shrink-0 overflow-hidden flex items-center justify-center cursor-pointer"
                             onclick="${thumb ? `openLightbox('${thumb}')` : ''}">
                            ${thumb ? `<img src="${thumb}" class="w-full h-full object-cover">` : `<i data-lucide="package" class="w-7 h-7 text-gray-300"></i>`}
                        </div>
                        <div class="min-w-0 flex-1">
                            <h3 class="font-extrabold text-sm text-gray-900 truncate">${escapeHtml(p.name)}</h3>
                            <p class="text-xs text-gray-500 mt-0.5 truncate">${escapeHtml(p.platform)} • ${escapeHtml(p.supplier || 'Não informado')}</p>
                            <p class="text-[11px] text-gray-400 mt-0.5">Compra: ${formatDateBR(p.purchaseDate)} • Qtd: ${p.quantity || 1}</p>
                            ${p.serial ? `<div class="mt-1.5 inline-flex items-center gap-1.5 bg-gray-100 px-2 py-0.5 rounded-lg">
                                <span class="text-[11px] font-mono font-bold text-gray-800 truncate max-w-[160px]">S/N: ${escapeHtml(p.serial)}</span>
                                <button onclick="copySerial('${escapeHtml(p.serial)}')" class="text-gray-500 hover:text-[#dc2626]" title="Copiar S/N">
                                    <i data-lucide="copy" class="w-3 h-3"></i>
                                </button>
                            </div>` : ''}
                        </div>
                    </div>

                    <div class="px-4 pb-3 space-y-2 mt-auto">
                        <div class="grid grid-cols-3 gap-2 text-center bg-gray-50 rounded-xl p-2 border border-gray-100">
                            <div><span class="block text-[10px] text-gray-400 font-bold">CUSTO</span><span class="text-xs font-extrabold text-gray-800">${formatBRL(p.costPrice)}</span></div>
                            <div><span class="block text-[10px] text-gray-400 font-bold">VENDA</span><span class="text-xs font-extrabold text-emerald-700">${formatBRL(p.status === 'sold' ? (p.sale?.finalPrice ?? p.salePrice) : p.salePrice)}</span></div>
                            <div><span class="block text-[10px] text-gray-400 font-bold">LUCRO</span><span class="text-xs font-extrabold ${profit >= 0 ? 'text-gray-900' : 'text-red-600'}">${formatBRL(profit)}</span></div>
                        </div>

                        ${p.status === 'sold' && p.sale ? `<div class="text-xs bg-emerald-50 border border-emerald-200 rounded-xl px-3 py-2 text-emerald-900">
                            <strong>Cliente:</strong> ${escapeHtml(p.sale.customerName)}<br>
                            <span class="text-[11px]">Garantia até <strong>${formatDateBR(warrantyEnd)}</strong></span>
                        </div>` : `<div class="text-[11px] text-gray-500 flex items-center justify-between">
                            <span>Garantia: ${p.warrantyMonths || 12} meses</span>
                            ${p.status === 'available' ? `<span class="font-bold text-emerald-700">Até ${formatDateBR(warrantyEnd)}</span>` : ''}
                        </div>`}

                        <div class="flex items-center gap-2 pt-1">
                            ${actions}
                            <button onclick="openPurchaseModal('${p.id}')" class="p-2 rounded-xl border border-gray-200 text-gray-600 hover:bg-gray-50" title="Editar">
                                <i data-lucide="pencil" class="w-4 h-4"></i>
                            </button>
                            <button onclick="deletePurchase('${p.id}')" class="p-2 rounded-xl border border-red-200 text-red-600 hover:bg-red-50" title="Excluir">
                                <i data-lucide="trash-2" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </div>
                </article>`;
            }).join('');

            lucide.createIcons();
        }

        function copySerial(serial) {
            navigator.clipboard?.writeText(serial);
            alert('Número de série copiado: ' + serial);
        }

        function markAsReceived(id) {
            const p = state.purchases.find(x => x.id === id);
            if (!p) return;
            p.status = 'available';
            p.receivedDate = new Date().toISOString().split('T')[0];
            saveData();
            renderPurchases();
        }

        function markAsPending(id) {
            const p = state.purchases.find(x => x.id === id);
            if (!p) return;
            p.status = 'pending';
            saveData();
            renderPurchases();
        }

        function deletePurchase(id) {
            if (!confirm('Deseja realmente excluir este registro?')) return;
            state.purchases = state.purchases.filter(x => x.id !== id);
            saveData();
            renderPurchases();
        }

        function populateSelects() {
            document.getElementById('platformSelect').innerHTML = state.platforms.map(p => `<option value="${escapeHtml(p)}">${escapeHtml(p)}</option>`).join('');
            document.getElementById('supplierSelect').innerHTML = state.suppliers.map(s => `<option value="${escapeHtml(s)}">${escapeHtml(s)}</option>`).join('');
        }

        function toggleQuickSupplier() {
            document.getElementById('quickSupplierBox').classList.toggle('hidden');
        }

        function addQuickSupplier() {
            const input = document.getElementById('quickSupplierInput');
            const name = input.value.trim();
            if (!name) return;
            if (!state.suppliers.includes(name)) {
                state.suppliers.push(name);
                saveData();
            }
            populateSelects();
            document.getElementById('supplierSelect').value = name;
            input.value = '';
            document.getElementById('quickSupplierBox').classList.add('hidden');
        }

        function openPurchaseModal(id = null) {
            populateSelects();
            document.getElementById('purchaseForm').reset();
            document.getElementById('serialDetectStatus').classList.add('hidden');
            tempPhotos = [];

            if (id) {
                const p = state.purchases.find(x => x.id === id);
                if (!p) return;
                document.getElementById('purchaseModalTitle').textContent = 'Editar Registro';
                document.getElementById('editPurchaseId').value = p.id;
                document.getElementById('productName').value = p.name || '';
                document.getElementById('platformSelect').value = p.platform || state.platforms[0];
                document.getElementById('supplierSelect').value = p.supplier || state.suppliers[0];
                document.getElementById('orderCode').value = p.orderCode || '';
                document.getElementById('serialNumber').value = p.serial || '';
                document.getElementById('purchaseDate').value = p.purchaseDate || '';
                document.getElementById('quantity').value = p.quantity || 1;
                document.getElementById('warrantyMonths').value = p.warrantyMonths || 12;
                document.getElementById('statusSelect').value = p.status === 'sold' ? 'available' : (p.status || 'pending');
                document.getElementById('costPrice').value = p.costPrice || '';
                document.getElementById('salePrice').value = p.salePrice || '';
                document.getElementById('notes').value = p.notes || '';
                tempPhotos = Array.isArray(p.photos) ? [...p.photos] : [];
            } else {
                document.getElementById('purchaseModalTitle').textContent = 'Registrar Nova Compra';
                document.getElementById('editPurchaseId').value = '';
                document.getElementById('purchaseDate').value = new Date().toISOString().split('T')[0];
            }
            renderPhotoPreviews();
            updateLiveFinance();
            document.getElementById('purchaseModal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closePurchaseModal() {
            document.getElementById('purchaseModal').classList.add('hidden');
        }

        function updateLiveFinance() {
            const qty = Math.max(1, Number(document.getElementById('quantity').value || 1));
            const cost = Number(document.getElementById('costPrice').value || 0);
            const sale = Number(document.getElementById('salePrice').value || 0);
            const unitProfit = sale - cost;
            const markup = cost > 0 ? ((unitProfit / cost) * 100) : 0;
            document.getElementById('liveUnitProfit').textContent = formatBRL(unitProfit);
            document.getElementById('liveMarkup').textContent = markup.toFixed(1).replace('.', ',') + '%';
            document.getElementById('liveTotalProfit').textContent = formatBRL(unitProfit * qty);
        }

        function compressImage(file, maxW = 1280, quality = 0.82) {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.onload = e => {
                    const img = new Image();
                    img.onload = () => {
                        const scale = Math.min(1, maxW / img.width);
                        const canvas = document.createElement('canvas');
                        canvas.width = Math.round(img.width * scale);
                        canvas.height = Math.round(img.height * scale);
                        canvas.getContext('2d').drawImage(img, 0, 0, canvas.width, canvas.height);
                        resolve(canvas.toDataURL('image/jpeg', quality));
                    };
                    img.onerror = reject;
                    img.src = e.target.result;
                };
                reader.onerror = reject;
                reader.readAsDataURL(file);
            });
        }

        async function handlePhotoUpload(event) {
            const files = Array.from(event.target.files || []);
            const remaining = 4 - tempPhotos.length;
            for (const file of files.slice(0, remaining)) {
                const dataUrl = await compressImage(file);
                tempPhotos.push(dataUrl);
            }
            event.target.value = '';
            renderPhotoPreviews();
            if (tempPhotos.length && !document.getElementById('serialNumber').value.trim()) {
                detectSerialFromPhotos();
            }
        }

        function renderPhotoPreviews() {
            document.getElementById('photoCounter').textContent = `${tempPhotos.length}/4`;
            document.getElementById('photoPreviewGrid').innerHTML = tempPhotos.map((src, i) => `
                <div class="relative w-20 h-20 rounded-xl overflow-hidden border border-gray-300 bg-white">
                    <img src="${src}" class="w-full h-full object-cover cursor-pointer" onclick="openLightbox('${src}')">
                    <button type="button" onclick="removeTempPhoto(${i})" class="absolute top-1 right-1 w-5 h-5 rounded-full bg-black/75 text-white flex items-center justify-center text-xs">&times;</button>
                </div>
            `).join('');
        }

        function removeTempPhoto(idx) {
            tempPhotos.splice(idx, 1);
            renderPhotoPreviews();
        }

        function showDetectStatus(msg, type = 'info') {
            const el = document.getElementById('serialDetectStatus');
            el.className = 'text-xs font-medium px-3 py-2 rounded-xl border ';
            if (type === 'success') el.className += 'bg-emerald-50 border-emerald-200 text-emerald-800';
            else if (type === 'warn') el.className += 'bg-amber-50 border-amber-200 text-amber-800';
            else el.className += 'bg-blue-50 border-blue-200 text-blue-800';
            el.textContent = msg;
            el.classList.remove('hidden');
        }

        async function detectSerialWithGemini(dataUrl, apiKey) {
            const base64Data = dataUrl.split(',')[1];
            const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${encodeURIComponent(apiKey)}`;
            const body = {
                contents: [{
                    parts: [
                        { text: 'Extract ONLY the exact product serial number (S/N or SN) from this label image. Return just the serial number characters without prefixes like "SN:" or "S/N:". If none is visible, reply with NONE.' },
                        { inline_data: { mime_type: 'image/jpeg', data: base64Data } }
                    ]
                }]
            };
            const res = await fetch(url, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(body)
            });
            if (!res.ok) throw new Error('Falha na API do Gemini (' + res.status + ')');
            const data = await res.json();
            const text = (data?.candidates?.[0]?.content?.parts?.[0]?.text || '').trim();
            if (!text || text.toUpperCase() === 'NONE') return null;
            return text.replace(/^(S\/?N|SERIAL)\s*[:\-]?\s*/i, '').trim();
        }

        async function preprocessForOcr(dataUrl) {
            return new Promise((resolve) => {
                const img = new Image();
                img.onload = () => {
                    const canvas = document.createElement('canvas');
                    const scale = Math.max(1, 1600 / Math.max(img.width, img.height));
                    canvas.width = Math.round(img.width * scale);
                    canvas.height = Math.round(img.height * scale);
                    const ctx = canvas.getContext('2d');
                    ctx.filter = 'grayscale(100%) contrast(180%) brightness(110%)';
                    ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
                    resolve(canvas.toDataURL('image/png'));
                };
                img.onerror = () => resolve(dataUrl);
                img.src = dataUrl;
            });
        }

        function cleanSerialCandidate(raw) {
            if (!raw) return '';
            const cleaned = String(raw)
                .replace(/^(?:S\s*\/?\s*N|SN|SERIAL(?:\s+NUMBER)?|N[º°]?\s*(?:DE\s*)?S[ÉE]RIE)\s*[:\-]?\s*/i, '')
                .split(/MADE IN|MODELO|MODEL|PN|P\/N|\n/i)[0]
                .trim()
                .replace(/\s{2,}/g, ' ');
            if (cleaned.length < 6 || !/\d/.test(cleaned)) return '';
            return cleaned;
        }

        async function detectSerialFromPhotos() {
            if (!tempPhotos.length) {
                showDetectStatus('Envie pelo menos uma foto da etiqueta primeiro.', 'warn');
                return;
            }
            const serialInput = document.getElementById('serialNumber');
            const apiKey = (state.store.geminiApiKey || '').trim();

            if (apiKey) {
                showDetectStatus('Analisando etiqueta com IA (Gemini)...', 'info');
                for (const photo of tempPhotos) {
                    try {
                        const found = cleanSerialCandidate(await detectSerialWithGemini(photo, apiKey));
                        if (found) {
                            serialInput.value = found;
                            showDetectStatus(`S/N identificado pela IA: ${found}`, 'success');
                            return;
                        }
                    } catch (err) {
                        console.error('Erro Gemini:', err);
                        showDetectStatus('Falha na API do Gemini. Tentando OCR com alto contraste...', 'warn');
                    }
                }
            } else {
                showDetectStatus('Sem chave do Gemini: usando OCR local (menos preciso em placas).', 'warn');
            }

            if (typeof Tesseract === 'undefined') {
                showDetectStatus('Configure a chave do Gemini em Configurações & Loja para ler etiquetas.', 'warn');
                return;
            }

            for (const photo of tempPhotos) {
                try {
                    const highContrast = await preprocessForOcr(photo);
                    const { data: { text } } = await Tesseract.recognize(highContrast, 'eng');
                    const match = text.match(/(?:S\s*\/?\s*N|SN|SERIAL)\s*[:\-]?\s*([A-Z0-9][A-Z0-9\-\s]{5,32})/i);
                    const candidate = cleanSerialCandidate(match?.[1]);
                    if (candidate) {
                        serialInput.value = candidate;
                        showDetectStatus(`S/N encontrado (OCR): ${candidate}`, 'success');
                        return;
                    }
                } catch (e) {
                    console.error('Erro Tesseract:', e);
                }
            }
            showDetectStatus('Leitura automática imprecisa. Confira/digite o S/N ou cole a chave do Gemini.', 'warn');
        }

        function savePurchase(event) {
            event.preventDefault();
            const id = document.getElementById('editPurchaseId').value || 'id_' + Date.now();
            const existing = state.purchases.find(x => x.id === id);
            const data = {
                id,
                name: document.getElementById('productName').value.trim(),
                platform: document.getElementById('platformSelect').value,
                supplier: document.getElementById('supplierSelect').value,
                orderCode: document.getElementById('orderCode').value.trim(),
                serial: document.getElementById('serialNumber').value.trim(),
                purchaseDate: document.getElementById('purchaseDate').value,
                quantity: Number(document.getElementById('quantity').value || 1),
                warrantyMonths: Number(document.getElementById('warrantyMonths').value || 12),
                status: existing?.status === 'sold' ? 'sold' : document.getElementById('statusSelect').value,
                costPrice: Number(document.getElementById('costPrice').value || 0),
                salePrice: Number(document.getElementById('salePrice').value || 0),
                notes: document.getElementById('notes').value.trim(),
                photos: [...tempPhotos],
                receivedDate: existing?.receivedDate || (document.getElementById('statusSelect').value === 'available' ? new Date().toISOString().split('T')[0] : ''),
                sale: existing?.sale || null
            };
            if (existing) {
                const idx = state.purchases.findIndex(x => x.id === id);
                state.purchases[idx] = data;
            } else {
                state.purchases.unshift(data);
            }
            saveData();
            closePurchaseModal();
            renderPurchases();
        }

        function openQuickSellModal() {
            const avail = state.purchases.filter(p => p.status === 'available');
            const list = document.getElementById('quickSellList');
            if (!avail.length) {
                list.innerHTML = `<p class="text-sm text-gray-500 text-center py-6">Nenhum produto disponível à venda no momento.</p>`;
            } else {
                list.innerHTML = avail.map(p => `
                    <button onclick="closeQuickSellModal(); openSellModal('${p.id}')" class="w-full text-left p-3 rounded-xl border border-gray-200 hover:border-emerald-500 hover:bg-emerald-50 transition flex items-center justify-between gap-3">
                        <div class="min-w-0">
                            <p class="text-sm font-bold text-gray-900 truncate">${escapeHtml(p.name)}</p>
                            <p class="text-xs font-mono text-gray-500">${p.serial ? 'S/N: ' + escapeHtml(p.serial) : 'Sem S/N'}</p>
                        </div>
                        <span class="text-sm font-extrabold text-emerald-700 whitespace-nowrap">${formatBRL(p.salePrice)}</span>
                    </button>
                `).join('');
            }
            document.getElementById('quickSellModal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeQuickSellModal() {
            document.getElementById('quickSellModal').classList.add('hidden');
        }

        function openSellModal(id) {
            const p = state.purchases.find(x => x.id === id);
            if (!p) return;
            document.getElementById('sellPurchaseId').value = p.id;
            document.getElementById('sellProductTitle').textContent = p.name;
            document.getElementById('sellProductSerial').textContent = p.serial ? `Número de Série (S/N): ${p.serial}` : 'Sem Número de Série informado';
            document.getElementById('saleDate').value = new Date().toISOString().split('T')[0];
            document.getElementById('finalSalePrice').value = p.salePrice || '';
            document.getElementById('customerName').value = '';
            document.getElementById('customerDoc').value = '';
            document.getElementById('customerPhone').value = '';
            document.getElementById('saleNotes').value = '';
            document.getElementById('sellModal').classList.remove('hidden');
        }

        function closeSellModal() {
            document.getElementById('sellModal').classList.add('hidden');
        }

        function confirmSale(event) {
            event.preventDefault();
            const id = document.getElementById('sellPurchaseId').value;
            const p = state.purchases.find(x => x.id === id);
            if (!p) return;
            p.status = 'sold';
            p.sale = {
                code: 'VND-' + String(Date.now()).slice(-6),
                customerName: document.getElementById('customerName').value.trim(),
                customerDoc: document.getElementById('customerDoc').value.trim(),
                customerPhone: document.getElementById('customerPhone').value.trim(),
                date: document.getElementById('saleDate').value,
                finalPrice: Number(document.getElementById('finalSalePrice').value || 0),
                paymentMethod: document.getElementById('paymentMethod').value,
                notes: document.getElementById('saleNotes').value.trim()
            };
            saveData();
            closeSellModal();
            setTab('sold');
            printWarrantyReceipt(p.id);
        }

        function printWarrantyReceipt(id) {
            const p = state.purchases.find(x => x.id === id);
            if (!p || !p.sale) return;
            const s = state.store;
            const warrantyEnd = addMonthsToDate(p.sale.date, p.warrantyMonths || 12);
            const area = document.getElementById('printReceiptArea');
            area.innerHTML = `
                <div style="font-family: Arial, sans-serif; color: #111; max-width: 780px; margin: 0 auto; padding: 24px; border: 1px solid #ddd;">
                    <div style="display:flex; justify-content:space-between; align-items:center; border-bottom: 3px solid #dc2626; padding-bottom: 14px; margin-bottom: 18px;">
                        <div style="display:flex; align-items:center; gap: 12px;">
                            ${s.logo ? `<img src="${s.logo}" style="max-height:56px; max-width:140px; object-fit:contain;">` : ''}
                            <div>
                                <h1 style="margin:0; font-size:20px; color:#111;">${escapeHtml(s.name)}</h1>
                                <p style="margin:2px 0; font-size:11px; color:#444;">${escapeHtml(s.address)}</p>
                                <p style="margin:0; font-size:11px; color:#444;">${s.cnpj ? 'CNPJ/CPF: ' + escapeHtml(s.cnpj) + ' • ' : ''}Tel/WhatsApp: ${escapeHtml(s.phone)}</p>
                            </div>
                        </div>
                        <div style="text-align:right;">
                            <strong style="color:#dc2626; font-size:14px;">TERMO DE GARANTIA</strong>
                            <p style="margin:2px 0; font-size:12px;">Código: <strong>${escapeHtml(p.sale.code)}</strong></p>
                            <p style="margin:0; font-size:11px;">Data: ${formatDateBR(p.sale.date)}</p>
                        </div>
                    </div>

                    <h3 style="font-size:13px; margin:0 0 6px; text-transform:uppercase; color:#dc2626;">Dados do Cliente</h3>
                    <p style="font-size:12px; margin:0 0 14px; line-height:1.5;">
                        <strong>Nome:</strong> ${escapeHtml(p.sale.customerName)}<br>
                        <strong>CPF/CNPJ:</strong> ${escapeHtml(p.sale.customerDoc || 'Não informado')} &nbsp;|&nbsp;
                        <strong>Telefone:</strong> ${escapeHtml(p.sale.customerPhone || 'Não informado')}
                    </p>

                    <h3 style="font-size:13px; margin:0 0 6px; text-transform:uppercase; color:#dc2626;">Produto Adquirido</h3>
                    <table style="width:100%; border-collapse:collapse; font-size:12px; margin-bottom:14px;">
                        <thead>
                            <tr style="background:#f3f4f6;">
                                <th style="border:1px solid #d1d5db; padding:8px; text-align:left;">Descrição</th>
                                <th style="border:1px solid #d1d5db; padding:8px; text-align:left;">Nº de Série (S/N)</th>
                                <th style="border:1px solid #d1d5db; padding:8px; text-align:center;">Garantia</th>
                                <th style="border:1px solid #d1d5db; padding:8px; text-align:right;">Valor</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td style="border:1px solid #d1d5db; padding:8px;">${escapeHtml(p.name)}</td>
                                <td style="border:1px solid #d1d5db; padding:8px; font-family:monospace;">${escapeHtml(p.serial || 'N/A')}</td>
                                <td style="border:1px solid #d1d5db; padding:8px; text-align:center;">${p.warrantyMonths || 12} meses<br>(até ${formatDateBR(warrantyEnd)})</td>
                                <td style="border:1px solid #d1d5db; padding:8px; text-align:right;"><strong>${formatBRL(p.sale.finalPrice)}</strong></td>
                            </tr>
                        </tbody>
                    </table>

                    <p style="font-size:12px; margin:0 0 16px;"><strong>Forma de Pagamento:</strong> ${escapeHtml(p.sale.paymentMethod)}${p.sale.notes ? ` &nbsp;|&nbsp; <strong>Obs:</strong> ${escapeHtml(p.sale.notes)}` : ''}</p>

                    <div style="background:#f9fafb; border:1px solid #e5e7eb; padding:12px; font-size:11px; line-height:1.5; margin-bottom:28px;">
                        <strong>CONDIÇÕES GERAIS DE GARANTIA (LEI Nº 8.078/1990 — CÓDIGO DE DEFESA DO CONSUMIDOR):</strong><br>
                        1. O produto acima possui garantia legal de 90 (noventa) dias conforme o Art. 26, inciso II do CDC, acrescida de eventual garantia contratual até completar o prazo total de <strong>${p.warrantyMonths || 12} meses</strong>.<br>
                        2. A garantia cobre exclusivamente defeitos de fabricação constatados em análise técnica.<br>
                        3. A garantia não cobre danos causados por mau uso, quedas, umidade, oxidação, descarga elétrica, pico de energia, violação de lacres, tentativa de reparo por terceiros ou divergência do Número de Série (S/N) registrado neste termo.<br>
                        4. Para acionamento da garantia, é obrigatória a apresentação deste termo juntamente com o produto completo e etiqueta S/N legível.
                    </div>

                    <div style="display:flex; justify-content:space-between; gap:40px; margin-top:40px; font-size:11px; text-align:center;">
                        <div style="flex:1; border-top:1px solid #333; padding-top:6px;">${escapeHtml(s.name)}</div>
                        <div style="flex:1; border-top:1px solid #333; padding-top:6px;">${escapeHtml(p.sale.customerName)}<br><span style="color:#666;">Assinatura do Cliente</span></div>
                    </div>
                </div>`;
            window.print();
        }

        function openSettingsModal() {
            const s = state.store;
            document.getElementById('storeName').value = s.name || '';
            document.getElementById('storeSubtitle').value = s.subtitle || '';
            document.getElementById('storeCnpj').value = s.cnpj || '';
            document.getElementById('storePhone').value = s.phone || '';
            document.getElementById('storeEmail').value = s.email || '';
            document.getElementById('storeAddress').value = s.address || '';
            document.getElementById('sheetsSyncUrl').value = getSyncUrl();
            document.getElementById('geminiApiKey').value = s.geminiApiKey || '';
            const preview = document.getElementById('settingsLogoPreview');
            const ph = document.getElementById('settingsLogoPlaceholder');
            if (s.logo) {
                preview.src = s.logo;
                preview.classList.remove('hidden');
                ph.classList.add('hidden');
            } else {
                preview.classList.add('hidden');
                ph.classList.remove('hidden');
            }
            renderSettingsLists();
            document.getElementById('settingsModal').classList.remove('hidden');
            lucide.createIcons();
        }

        function closeSettingsModal() {
            document.getElementById('settingsModal').classList.add('hidden');
        }

        function setSettingsTab(tab) {
            const isStore = tab === 'store';
            document.getElementById('settingsStorePane').classList.toggle('hidden', !isStore);
            document.getElementById('settingsListsPane').classList.toggle('hidden', isStore);
            document.getElementById('stabStore').className = `py-3 px-4 text-xs font-bold uppercase tracking-wider border-b-2 ${isStore ? 'border-[#dc2626] text-[#dc2626]' : 'border-transparent text-gray-500'}`;
            document.getElementById('stabLists').className = `py-3 px-4 text-xs font-bold uppercase tracking-wider border-b-2 ${!isStore ? 'border-[#dc2626] text-[#dc2626]' : 'border-transparent text-gray-500'}`;
        }

        async function handleLogoUpload(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            const dataUrl = await compressImage(file, 480, 0.9);
            state.store.logo = dataUrl;
            document.getElementById('settingsLogoPreview').src = dataUrl;
            document.getElementById('settingsLogoPreview').classList.remove('hidden');
            document.getElementById('settingsLogoPlaceholder').classList.add('hidden');
        }

        function removeStoreLogo() {
            state.store.logo = '';
            document.getElementById('settingsLogoPreview').classList.add('hidden');
            document.getElementById('settingsLogoPlaceholder').classList.remove('hidden');
        }

        function saveStoreSettings() {
            state.store.name = document.getElementById('storeName').value.trim() || 'DCN Informática';
            state.store.subtitle = document.getElementById('storeSubtitle').value.trim();
            state.store.cnpj = document.getElementById('storeCnpj').value.trim();
            state.store.phone = document.getElementById('storePhone').value.trim();
            state.store.email = document.getElementById('storeEmail').value.trim();
            state.store.address = document.getElementById('storeAddress').value.trim();
            setSyncUrl(document.getElementById('sheetsSyncUrl').value.trim());
            state.store.geminiApiKey = document.getElementById('geminiApiKey').value.trim();
            saveData();
            applyStoreBranding();
            closeSettingsModal();
        }

        function renderSettingsLists() {
            document.getElementById('platformsList').innerHTML = state.platforms.map((p, i) => `
                <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-gray-100 text-xs font-bold text-gray-800">
                    ${escapeHtml(p)}
                    <button onclick="state.platforms.splice(${i},1); saveData(); renderSettingsLists();" class="text-red-500 font-bold">&times;</button>
                </span>`).join('');
            document.getElementById('suppliersList').innerHTML = state.suppliers.map((s, i) => `
                <span class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-gray-100 text-xs font-bold text-gray-800">
                    ${escapeHtml(s)}
                    <button onclick="state.suppliers.splice(${i},1); saveData(); renderSettingsLists();" class="text-red-500 font-bold">&times;</button>
                </span>`).join('');
        }

        function addPlatform() {
            const v = document.getElementById('newPlatformInput').value.trim();
            if (!v || state.platforms.includes(v)) return;
            state.platforms.push(v);
            document.getElementById('newPlatformInput').value = '';
            saveData();
            renderSettingsLists();
        }

        function addSupplier() {
            const v = document.getElementById('newSupplierInput').value.trim();
            if (!v || state.suppliers.includes(v)) return;
            state.suppliers.push(v);
            document.getElementById('newSupplierInput').value = '';
            saveData();
            renderSettingsLists();
        }

        function openBackupModal() { document.getElementById('backupModal').classList.remove('hidden'); lucide.createIcons(); }
        function closeBackupModal() { document.getElementById('backupModal').classList.add('hidden'); }

        function exportBackupJSON() {
            const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob);
            a.download = `backup_dcn_${new Date().toISOString().split('T')[0]}.json`;
            a.click();
        }

        function importBackupJSON(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = e => {
                try {
                    const parsed = JSON.parse(e.target.result);
                    if (Array.isArray(parsed.purchases)) {
                        state = {
                            purchases: parsed.purchases,
                            platforms: parsed.platforms || [...DEFAULT_PLATFORMS],
                            suppliers: parsed.suppliers || [...DEFAULT_SUPPLIERS],
                            store: { ...DEFAULT_STORE, ...(parsed.store || {}) }
                        };
                        saveData();
                        applyStoreBranding();
                        renderPurchases();
                        closeBackupModal();
                        alert('Backup restaurado com sucesso!');
                    }
                } catch {
                    alert('Arquivo JSON inválido.');
                }
            };
            reader.readAsText(file);
        }

        function exportCSV() {
            const header = ['Nome', 'Status', 'Plataforma', 'Fornecedor', 'Serial', 'Compra', 'Custo', 'Venda', 'Garantia(Meses)', 'Cliente'];
            const rows = state.purchases.map(p => [
                p.name, p.status, p.platform, p.supplier, p.serial, p.purchaseDate,
                p.costPrice, p.status === 'sold' ? (p.sale?.finalPrice ?? p.salePrice) : p.salePrice,
                p.warrantyMonths, p.sale?.customerName || ''
            ].map(v => `"${String(v ?? '').replace(/"/g, '""')}"`).join(';'));
            const blob = new Blob(['\uFEFF' + [header.join(';'), ...rows].join('\n')], { type: 'text/csv;charset=utf-8;' });
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob);
            a.download = `estoque_dcn_${new Date().toISOString().split('T')[0]}.csv`;
            a.click();
        }

        function openLightbox(src) {
            document.getElementById('lightboxImg').src = src;
            document.getElementById('lightboxModal').classList.remove('hidden');
        }
        function closeLightbox() {
            document.getElementById('lightboxModal').classList.add('hidden');
        }

        document.addEventListener('DOMContentLoaded', () => {
            loadData();
            lucide.createIcons();
            syncPullFromSheets(false);
        });
    </script>
</body>
</html>
