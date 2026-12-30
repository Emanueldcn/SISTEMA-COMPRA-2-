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
                        <input id="productName" type="text" required placeholder="Ex: Placa de Vídeo RX 580 8GB, SSD NVMe 1TB..."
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
            // Remove imagens base64 pesadas para não estourar o limite de
