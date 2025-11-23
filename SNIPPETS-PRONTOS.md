# 📝 Snippets Prontos para Copiar e Colar

Copie e cole estes trechos de código diretamente no seu arquivo.

---

## 🛡️ SNIPPET 1: Módulo de Segurança Completo

**Localização**: Logo após `"use strict";` (linha ~400)

```javascript
// ============================================
// 🛡️ MÓDULO DE SEGURANÇA
// ============================================

const Security = {
    /**
     * Sanitiza texto para prevenção de XSS
     * @param {string} text - Texto a ser sanitizado
     * @returns {string} Texto seguro para HTML
     */
    escapeHtml(text) {
        if (text === null || text === undefined) return '';
        if (typeof text !== 'string') return String(text);

        const div = document.createElement('div');
        div.textContent = text;
        return div.innerHTML;
    },

    /**
     * Sanitiza múltiplos campos de uma vez
     * @param {Object} obj - Objeto com campos a sanitizar
     * @param {Array<string>} fields - Lista de campos
     * @returns {Object} Objeto com campos sanitizados
     */
    escapeFields(obj, fields) {
        const safe = {};
        fields.forEach(field => {
            safe[field] = this.escapeHtml(obj[field]);
        });
        return safe;
    },

    /**
     * Valida número de processo judicial
     * @param {string} processo - Número do processo
     * @returns {boolean} True se válido
     */
    validateProcesso(processo) {
        if (!processo) return false;
        const pattern = /^\d{7}-\d{2}\.\d{4}\.\d{1,2}\.\d{2}\.\d{4}$/;
        return pattern.test(processo.trim());
    },

    /**
     * Valida valores numéricos
     * @param {number} value - Valor a validar
     * @param {number} min - Valor mínimo
     * @param {number} max - Valor máximo
     * @returns {boolean} True se válido
     */
    validateNumber(value, min = 0, max = 1e9) {
        const num = parseFloat(value);
        return !isNaN(num) && isFinite(num) && num >= min && num <= max;
    },

    /**
     * Valida percentual (0-100)
     * @param {number} value - Valor a validar
     * @returns {boolean} True se válido
     */
    validatePercentual(value) {
        return this.validateNumber(value, 0, 100);
    }
};

console.log('✅ Módulo de Segurança carregado');
```

---

## ⚡ SNIPPET 2: Módulo de Performance

**Localização**: Logo após o Módulo de Segurança

```javascript
// ============================================
// ⚡ MÓDULO DE PERFORMANCE
// ============================================

const Performance = {
    /**
     * Debounce - Reduz chamadas em eventos frequentes (ex: input)
     * @param {Function} func - Função a ser executada
     * @param {number} wait - Tempo de espera em ms (padrão: 300)
     * @returns {Function} Função com debounce
     */
    debounce(func, wait = 300) {
        let timeout;
        return function executedFunction(...args) {
            const context = this;
            const later = () => {
                clearTimeout(timeout);
                func.apply(context, args);
            };
            clearTimeout(timeout);
            timeout = setTimeout(later, wait);
        };
    },

    /**
     * Throttle - Limita execuções por intervalo (ex: scroll)
     * @param {Function} func - Função a ser executada
     * @param {number} limit - Intervalo mínimo em ms (padrão: 200)
     * @returns {Function} Função com throttle
     */
    throttle(func, limit = 200) {
        let inThrottle;
        return function(...args) {
            const context = this;
            if (!inThrottle) {
                func.apply(context, args);
                inThrottle = true;
                setTimeout(() => inThrottle = false, limit);
            }
        };
    },

    /**
     * Mede tempo de execução de função (debug)
     * @param {Function} func - Função a medir
     * @param {string} label - Label para log
     * @returns {Function} Função instrumentada
     */
    measure(func, label) {
        return function(...args) {
            const start = performance.now();
            const result = func.apply(this, args);
            const end = performance.now();
            console.log(`⏱️ ${label}: ${(end - start).toFixed(2)}ms`);
            return result;
        };
    }
};

// Atalhos globais para compatibilidade
window.debounce = Performance.debounce;
window.throttle = Performance.throttle;

console.log('✅ Módulo de Performance carregado');
```

---

## 💾 SNIPPET 3: Módulo de Storage Seguro

**Localização**: Logo após Módulo de Performance

```javascript
// ============================================
// 💾 MÓDULO DE ARMAZENAMENTO SEGURO
// ============================================

const Storage = {
    /**
     * Salva dados com versionamento e tratamento de erros
     * @param {string} key - Chave para armazenamento
     * @param {*} data - Dados a salvar
     * @returns {Object} {success: boolean, error?: string}
     */
    save(key, data) {
        try {
            const dataToSave = {
                version: CONFIG.versao || '7.3',
                timestamp: new Date().toISOString(),
                data: data
            };

            const serialized = JSON.stringify(dataToSave);

            // Verificar tamanho
            const sizeInBytes = new Blob([serialized]).size;
            const sizeInMB = sizeInBytes / 1024 / 1024;

            if (sizeInMB > 5) {
                console.warn(`⚠️ Dados grandes: ${sizeInMB.toFixed(2)}MB`);
            }

            localStorage.setItem(key, serialized);
            console.log(`✅ Salvo: ${key} (${sizeInMB.toFixed(2)}MB, ${JSON.stringify(data).length} itens)`);

            return { success: true };

        } catch (error) {
            console.error('❌ Erro ao salvar:', error);

            if (error.name === 'QuotaExceededError') {
                console.warn('Quota excedida, tentando limpar dados antigos...');
                const removed = this.clearOldBackups();
                return {
                    success: false,
                    error: `Espaço insuficiente. ${removed} backups removidos. Tente exportar dados.`
                };
            }

            return { success: false, error: error.message };
        }
    },

    /**
     * Carrega dados com validação
     * @param {string} key - Chave do armazenamento
     * @returns {*} Dados carregados ou null
     */
    load(key) {
        try {
            const stored = localStorage.getItem(key);
            if (!stored) {
                console.log(`ℹ️ Nenhum dado encontrado para: ${key}`);
                return null;
            }

            const parsed = JSON.parse(stored);

            // Validar estrutura (dados versionados)
            if (parsed.version && parsed.data) {
                console.log(`✅ Carregado: ${key} (v${parsed.version}, ${parsed.timestamp})`);
                return parsed.data;
            }

            // Compatibilidade com dados antigos (sem versionamento)
            console.warn('⚠️ Dados sem versionamento detectados, carregando em modo compatibilidade');
            return parsed;

        } catch (error) {
            console.error(`❌ Erro ao carregar ${key}:`, error);
            return null;
        }
    },

    /**
     * Remove backups antigos para liberar espaço
     * @returns {number} Quantidade de itens removidos
     */
    clearOldBackups() {
        const keysToRemove = [];
        const patterns = ['_old_', '_backup_', '_bak_', '_temp_'];

        for (let i = 0; i < localStorage.length; i++) {
            const key = localStorage.key(i);
            if (key && patterns.some(pattern => key.includes(pattern))) {
                keysToRemove.push(key);
            }
        }

        keysToRemove.forEach(key => {
            localStorage.removeItem(key);
            console.log(`🗑️ Removido backup: ${key}`);
        });

        return keysToRemove.length;
    },

    /**
     * Retorna estatísticas de uso
     * @returns {Object} Estatísticas
     */
    getStats() {
        let totalSize = 0;
        const items = [];

        for (let i = 0; i < localStorage.length; i++) {
            const key = localStorage.key(i);
            const value = localStorage.getItem(key);
            const size = new Blob([value]).size;

            totalSize += size;
            items.push({ key, size: (size / 1024).toFixed(2) + ' KB' });
        }

        return {
            totalItems: localStorage.length,
            totalSize: (totalSize / 1024 / 1024).toFixed(2) + ' MB',
            items: items.sort((a, b) => parseFloat(b.size) - parseFloat(a.size))
        };
    }
};

console.log('✅ Módulo de Storage carregado');
```

---

## 🎯 SNIPPET 4: Event Listeners Seguros

**Localização**: Criar nova função ou adicionar em `inicializarSistema()`

```javascript
/**
 * 🛡️ Configura event listeners de forma segura (SEM onclick inline)
 */
function setupEventListeners() {
    console.log('🔧 Configurando event listeners...');

    // ============================================
    // BOTÕES PRINCIPAIS (Action Bar)
    // ============================================

    const btnNovoCaso = document.getElementById('btnNovoCaso');
    if (btnNovoCaso) {
        btnNovoCaso.addEventListener('click', abrirModalNovoCaso);
    }

    const btnParser = document.querySelector('[onclick="abrirParser()"]');
    if (btnParser) {
        btnParser.removeAttribute('onclick'); // Remove onclick inline
        btnParser.addEventListener('click', abrirParser);
    }

    const btnFluxo = document.querySelector('[onclick="abrirDashboardFluxo()"]');
    if (btnFluxo) {
        btnFluxo.removeAttribute('onclick');
        btnFluxo.addEventListener('click', abrirDashboardFluxo);
    }

    const btnRelatorio = document.querySelector('[onclick="abrirRelatorioExecutivo()"]');
    if (btnRelatorio) {
        btnRelatorio.removeAttribute('onclick');
        btnRelatorio.addEventListener('click', abrirRelatorioExecutivo);
    }

    const btnSalvar = document.querySelector('[onclick="salvarDados()"]');
    if (btnSalvar) {
        btnSalvar.removeAttribute('onclick');
        btnSalvar.addEventListener('click', salvarDados);
    }

    const btnExportar = document.querySelector('[onclick="exportarDados()"]');
    if (btnExportar) {
        btnExportar.removeAttribute('onclick');
        btnExportar.addEventListener('click', exportarDados);
    }

    const btnImportar = document.querySelector('[onclick="importarDados()"]');
    if (btnImportar) {
        btnImportar.removeAttribute('onclick');
        btnImportar.addEventListener('click', importarDados);
    }

    const btnAnalisePrazo = document.querySelector('[onclick="abrirAnalisePrazo()"]');
    if (btnAnalisePrazo) {
        btnAnalisePrazo.removeAttribute('onclick');
        btnAnalisePrazo.addEventListener('click', abrirAnalisePrazo);
    }

    const btnConfig = document.querySelector('[onclick="abrirModalConfiguracoes()"]');
    if (btnConfig) {
        btnConfig.removeAttribute('onclick');
        btnConfig.addEventListener('click', abrirModalConfiguracoes);
    }

    // ============================================
    // MODAL
    // ============================================

    const modalUniversal = document.getElementById('modalUniversal');
    if (modalUniversal) {
        // Fechar ao clicar fora do conteúdo
        modalUniversal.addEventListener('click', (e) => {
            if (e.target === modalUniversal) {
                fecharModal();
            }
        });
    }

    // Botão fechar modal (se existir no HTML)
    const btnFecharModal = document.querySelector('.btn-fechar');
    if (btnFecharModal) {
        btnFecharModal.addEventListener('click', fecharModal);
    }

    // ============================================
    // FILTROS E BUSCA (com debouncing)
    // ============================================

    const filtroCidade = document.getElementById('filtroCidade');
    if (filtroCidade) {
        filtroCidade.addEventListener('change', aplicarFiltros);
    }

    const filtroDevedor = document.getElementById('filtroDevedor');
    if (filtroDevedor) {
        filtroDevedor.addEventListener('change', aplicarFiltros);
    }

    const ordenacao = document.getElementById('ordenacao');
    if (ordenacao) {
        ordenacao.addEventListener('change', aplicarFiltros);
    }

    const filtroArquivados = document.getElementById('filtroArquivados');
    if (filtroArquivados) {
        filtroArquivados.addEventListener('change', aplicarFiltros);
    }

    const buscaTexto = document.getElementById('buscaTexto');
    if (buscaTexto) {
        // ⚡ DEBOUNCING - Aguarda 300ms após parar de digitar
        const aplicarFiltrosDebounced = debounce(aplicarFiltros, 300);
        buscaTexto.addEventListener('input', aplicarFiltrosDebounced);
    }

    // ============================================
    // TABS
    // ============================================

    const tabs = document.querySelectorAll('.tab');
    tabs.forEach(tab => {
        tab.addEventListener('click', function() {
            const tabName = this.textContent.trim().split(' ')[0].toLowerCase();
            filtrarPorTab(tabName, this);
        });
    });

    // ============================================
    // EVENT DELEGATION - CARDS CONTAINER
    // ============================================

    const cardsContainer = document.getElementById('cardsContainer');
    if (cardsContainer) {
        cardsContainer.addEventListener('click', handleCardClick);
    }

    // ============================================
    // FILE INPUT (Importar)
    // ============================================

    const fileInput = document.getElementById('fileInput');
    if (fileInput) {
        fileInput.addEventListener('change', handleFileImport);
    }

    console.log('✅ Event listeners configurados');
}

/**
 * 🎯 Handler centralizado para cliques nos cards (Event Delegation)
 * Substitui TODOS os onclick inline dos botões de ação
 */
function handleCardClick(event) {
    const target = event.target;

    // Encontrar o card pai
    const card = target.closest('.card');
    if (!card) return;

    // Obter ID do caso
    const casoId = parseInt(card.dataset.id || card.getAttribute('data-id'));
    if (!casoId || isNaN(casoId)) {
        console.warn('Card sem ID válido:', card);
        return;
    }

    // Identificar ação pelo class ou data-action
    if (target.classList.contains('btn-detalhes')) {
        event.preventDefault();
        abrirDetalhes(casoId);
    }
    else if (target.classList.contains('btn-editar')) {
        event.preventDefault();
        editarCaso(casoId);
    }
    else if (target.classList.contains('btn-atacar')) {
        event.preventDefault();
        toggleAtacar(casoId);
    }
    else if (target.classList.contains('btn-comprar')) {
        event.preventDefault();
        registrarCompraCaso(casoId);
    }
    else if (target.classList.contains('btn-receber')) {
        event.preventDefault();
        registrarRecebimento(casoId);
    }
    else if (target.classList.contains('btn-negociar')) {
        event.preventDefault();
        toggleNegociando(casoId);
    }
    else if (target.classList.contains('btn-arquivar')) {
        event.preventDefault();
        toggleArquivado(casoId);
    }
    else if (target.classList.contains('checkbox-select')) {
        // Checkbox já tem comportamento nativo, apenas propagar
        toggleSelectCase(casoId);
    }
}

// ============================================
// INICIALIZAÇÃO
// ============================================

// Chamar após DOM carregar
document.addEventListener('DOMContentLoaded', function() {
    console.log('🚀 Iniciando sistema...');

    // ... código de inicialização existente ...

    // ⭐ ADICIONAR ESTA LINHA
    setupEventListeners();

    console.log('✅ Sistema inicializado');
});
```

---

## 🔄 SNIPPET 5: renderizarCards com Sanitização

**Localização**: Substituir função `renderizarCards()` existente (linha ~750)

```javascript
/**
 * 🛡️ Renderiza cards de forma SEGURA (com sanitização)
 */
function renderizarCards() {
    const container = document.getElementById('cardsContainer');
    if (!container) {
        console.error('Container de cards não encontrado!');
        return;
    }

    if (casosFiltrados.length === 0) {
        container.innerHTML = `
            <div style="text-align: center; padding: 40px; color: var(--text-muted);">
                <h3>Nenhum caso encontrado</h3>
                <p>Ajuste os filtros ou adicione novos casos</p>
            </div>
        `;
        return;
    }

    // Renderizar cards
    const cardsHTML = casosFiltrados.map(caso => {
        // 🛡️ SANITIZAR todos os campos antes de usar
        const safe = Security.escapeFields(caso, [
            'cedente', 'devedor', 'processo', 'cidade',
            'fase', 'advogado', 'statusDetalhado'
        ]);

        const classificacao = getClassificacao(caso);
        const roi = calcularROI(caso);
        const valores = calcularValores(caso);
        const prazo = caso.prazoAlvara || estimarPrazo(caso.fase);
        const prazoUrgente = prazo <= 3 ? 'urgente' : '';

        // Classes de card
        let cardClass = '';
        let indicadorFluxo = '';

        if (caso.arquivado) {
            cardClass = 'arquivado';
        } else if (caso.efetivado) {
            if (caso.statusPagamento === 'recebido') {
                cardClass = 'fluxo-recebido';
                indicadorFluxo = `<span class="indicador-fluxo recebido">💵 Recebido</span>`;
            } else if (caso.statusPagamento === 'aguardando') {
                cardClass = 'fluxo-aguardando';
                const diasRestantes = caso.dataPrevisaoRetorno ?
                    Math.ceil((new Date(caso.dataPrevisaoRetorno) - new Date()) / (1000 * 60 * 60 * 24)) : 0;
                indicadorFluxo = `<span class="indicador-fluxo aguardando">⏳ ${diasRestantes > 0 ? diasRestantes + 'd' : 'Vencido'}</span>`;
            } else {
                cardClass = 'fluxo-comprado';
                indicadorFluxo = `<span class="indicador-fluxo comprado">💰 Comprado</span>`;
            }
        }

        if (caso.marcadoAtacar) cardClass += ' atacar';
        if (caso.status === 'Negociando') cardClass += ' negociando';
        if (caso.prazoAlvara && caso.prazoAlvara <= 3) cardClass += ' prioritario';

        // ⭐ IMPORTANTE: Adicionar data-id para event delegation
        return `
            <div class="card ${cardClass}" data-id="${caso.id}">
                <div class="checkbox-wrapper">
                    <input type="checkbox" class="checkbox-select"
                           ${casosSelected.has(caso.id) ? 'checked' : ''}>
                </div>
                <div class="status ${classificacao}"></div>

                <div class="info-principal">
                    <div class="col-id">
                        <div class="processo" title="${safe.processo}">${safe.processo || 'Sem número'}</div>
                        <div class="cidade">${safe.cidade || '-'}</div>
                        <div class="data-caso">${caso.data ? new Date(caso.data).toLocaleDateString('pt-BR') : '-'}</div>
                        ${indicadorFluxo}
                        ${safe.statusDetalhado ? `<div class="status-detalhado-card" title="${safe.statusDetalhado}">${safe.statusDetalhado}</div>` : ''}
                    </div>

                    <div class="col-partes">
                        <div class="cedente">${safe.cedente || '-'}</div>
                        <div class="devedor-linha">× <span class="devedor">${safe.devedor || '-'}</span>${safe.advogado ? ` • ${safe.advogado}` : ''}</div>
                        ${caso.valorInvestido ? `<div style="font-size: 11px; color: var(--cor-fluxo); margin-top: 4px;">💰 Investido: ${formatarMoeda(caso.valorInvestido)}</div>` : ''}
                    </div>

                    <div class="col-valores">
                        <div class="valor-item">
                            <div class="valor-label">Pedido</div>
                            <div class="valor-num">${formatarValorCompacto(caso.valorPedido)}</div>
                        </div>
                        ${caso.valorReconhecido ? `
                        <div class="valor-item">
                            <div class="valor-label">Reconhecido</div>
                            <div class="valor-num reconhecido">${formatarValorCompacto(caso.valorReconhecido)}</div>
                        </div>
                        ` : ''}
                        <div class="valor-item">
                            <div class="valor-label">Oferta</div>
                            <div class="valor-num oferta">${formatarValorCompacto(valores.oferta)}</div>
                        </div>
                        ${caso.valorRecebido ? `
                        <div class="valor-item">
                            <div class="valor-label">Recebido</div>
                            <div class="valor-num" style="color: var(--cor-fluxo);">${formatarValorCompacto(caso.valorRecebido)}</div>
                        </div>
                        ` : ''}
                        <div class="roi">
                            <div class="roi-valor">${roi}%</div>
                            <div class="roi-label">ROI</div>
                        </div>
                    </div>

                    <div class="col-status">
                        <div class="prazo ${prazoUrgente}">${prazo} meses</div>
                        <div class="fase">${safe.fase || '-'}</div>
                        <div class="score-indicator" title="Score de qualidade: ${calcularScore(caso)}/100">
                            Score: ${calcularScore(caso)}
                        </div>
                    </div>
                </div>

                <!-- ⭐ BOTÕES SEM onclick inline -->
                <div class="acoes">
                    <button class="btn-acao btn-detalhes" data-tooltip="Ver Detalhes">📊</button>
                    <button class="btn-acao btn-editar" data-tooltip="Editar">✏️</button>
                    <button class="btn-acao btn-atacar ${caso.marcadoAtacar ? 'ativo' : ''}"
                            data-tooltip="${caso.marcadoAtacar ? 'Remover dos Alvos' : 'Marcar como Alvo'}">🎯</button>

                    ${!caso.efetivado ?
                        `<button class="btn-acao btn-comprar" data-tooltip="Registrar Compra">💰</button>` :
                        caso.statusPagamento === 'aguardando' ?
                        `<button class="btn-acao btn-receber" data-tooltip="Registrar Recebimento">💵</button>` :
                        `<button class="btn-acao btn-comprar ativo" data-tooltip="Recebido: ${formatarMoeda(caso.valorRecebido || 0)}" style="cursor: default;">✅</button>`
                    }

                    <button class="btn-acao btn-negociar ${caso.status === 'Negociando' ? 'ativo' : ''}"
                            data-tooltip="${caso.status === 'Negociando' ? 'Desmarcar Negociação' : 'Marcar como Negociando'}">💼</button>

                    <button class="btn-acao btn-arquivar ${caso.arquivado ? 'ativo' : ''}"
                            data-tooltip="${caso.arquivado ? 'Desarquivar' : 'Arquivar'}">📦</button>
                </div>
            </div>
        `;
    }).join('');

    container.innerHTML = cardsHTML;

    console.log(`✅ ${casosFiltrados.length} cards renderizados`);
}
```

---

## 💾 SNIPPET 6: Auto-Save

**Localização**: Adicionar em `inicializarSistema()` ou criar função separada

```javascript
/**
 * 💾 Configura auto-save periódico
 */
function setupAutoSave() {
    // Auto-save a cada 5 minutos
    const autoSaveInterval = setInterval(() => {
        const timestamp = new Date().toLocaleTimeString('pt-BR');
        console.log(`💾 Auto-save executado às ${timestamp}`);

        salvarDados();
    }, 5 * 60 * 1000); // 5 minutos

    // Salvar antes de fechar a página
    window.addEventListener('beforeunload', (event) => {
        console.log('💾 Salvando antes de fechar página...');
        salvarDados();

        // Opcional: Avisar se há alterações não salvas
        // (você precisa implementar um sistema de tracking de mudanças)
        /*
        if (window.isDirty) {
            event.preventDefault();
            event.returnValue = 'Você tem alterações não salvas. Deseja sair?';
            return event.returnValue;
        }
        */
    });

    // Salvar ao perder foco (usuário trocou de aba)
    document.addEventListener('visibilitychange', () => {
        if (document.hidden) {
            console.log('💾 Salvando ao trocar de aba...');
            salvarDados();
        }
    });

    console.log('✅ Auto-save configurado (5 minutos)');

    // Retornar função de cleanup (opcional)
    return () => {
        clearInterval(autoSaveInterval);
        console.log('🛑 Auto-save desativado');
    };
}

// Chamar na inicialização
function inicializarSistema() {
    // ... código existente ...

    // ⭐ ADICIONAR
    setupAutoSave();
}
```

---

## ✅ SNIPPET 7: Validação Robusta de Formulários

**Localização**: Substituir função `adicionarNovoCaso()` (linha ~1100)

```javascript
/**
 * 🛡️ Adiciona novo caso com VALIDAÇÃO ROBUSTA
 */
function adicionarNovoCaso(event) {
    event.preventDefault();

    const formData = new FormData(event.target);

    // ============================================
    // VALIDAÇÕES
    // ============================================

    // 1. Validar processo
    const processo = formData.get('processo')?.trim();
    if (!processo) {
        mostrarNotificacao('Número do processo é obrigatório!', 'error');
        return;
    }

    if (!Security.validateProcesso(processo)) {
        mostrarNotificacao(
            'Número de processo inválido! Formato esperado: 0000000-00.0000.0.00.0000',
            'error'
        );
        return;
    }

    // 2. Validar cedente
    const cedente = formData.get('cedente')?.trim();
    if (!cedente || cedente.length < 3) {
        mostrarNotificacao('Cedente deve ter pelo menos 3 caracteres!', 'error');
        return;
    }

    // 3. Validar cidade
    const cidade = formData.get('cidade')?.trim();
    if (!cidade) {
        mostrarNotificacao('Cidade é obrigatória!', 'error');
        return;
    }

    // 4. Validar valor pedido
    const valorPedidoStr = formData.get('valorPedido');
    const valorPedido = parseFloat(valorPedidoStr);

    if (!Security.validateNumber(valorPedido, 1, 1e9)) {
        mostrarNotificacao(
            'Valor pedido inválido! Deve ser um número entre R$ 1 e R$ 1 bilhão.',
            'error'
        );
        return;
    }

    // 5. Validar valor reconhecido (opcional)
    const valorReconhecidoStr = formData.get('valorReconhecido');
    let valorReconhecido = 0;

    if (valorReconhecidoStr && valorReconhecidoStr.trim() !== '') {
        valorReconhecido = parseFloat(valorReconhecidoStr);

        if (!Security.validateNumber(valorReconhecido, 0, valorPedido)) {
            mostrarNotificacao(
                'Valor reconhecido inválido! Deve ser entre 0 e o valor pedido.',
                'error'
            );
            return;
        }
    }

    // 6. Validar honorários
    const honorariosSuc = parseFloat(formData.get('honorariosSucumbenciais') || 0);
    const honorariosContr = parseFloat(formData.get('honorariosContratuais') || 0);

    if (!Security.validatePercentual(honorariosSuc)) {
        mostrarNotificacao('Honorários sucumbenciais devem estar entre 0% e 100%!', 'error');
        return;
    }

    if (!Security.validatePercentual(honorariosContr)) {
        mostrarNotificacao('Honorários contratuais devem estar entre 0% e 100%!', 'error');
        return;
    }

    // 7. Validar percentual oferta
    const percentualOferta = parseFloat(formData.get('percentualOferta') || CONFIG.percentualOfertaPadrao);

    if (!Security.validatePercentual(percentualOferta)) {
        mostrarNotificacao('Percentual de oferta deve estar entre 0% e 100%!', 'error');
        return;
    }

    // 8. Validar fase
    const fase = formData.get('fase');
    if (!fase) {
        mostrarNotificacao('Fase principal é obrigatória!', 'error');
        return;
    }

    // ============================================
    // CRIAR CASO (todos os dados validados)
    // ============================================

    const novoCaso = {
        id: Date.now(),
        data: new Date().toISOString(),
        version: CONFIG.versao,

        // Dados validados
        processo: processo,
        cedente: cedente,
        cidade: cidade,
        devedor: formData.get('devedor')?.trim() || '',
        advogado: formData.get('advogado')?.trim() || '',

        // Valores numéricos
        valorPedido: valorPedido,
        valorReconhecido: valorReconhecido,
        honorariosSucumbenciais: honorariosSuc,
        honorariosContratuais: honorariosContr,
        percentualOferta: percentualOferta,
        prazoAlvara: parseInt(formData.get('prazoAlvara')) || estimarPrazo(fase),

        // Fase e status
        fase: fase,
        statusDetalhado: formData.get('statusDetalhado')?.trim() || '',
        status: 'Novo',

        // Observações
        observacoes: formData.get('observacoes')?.trim() || '',

        // Dados de fluxo (inicializados vazios)
        dataCompra: null,
        valorInvestido: 0,
        dataPrevisaoRetorno: null,
        statusPagamento: 'pendente',
        dataRecebimento: null,
        valorRecebido: 0,
        valorEsperado: 0,
        historicoFluxo: [],
        efetivado: false
    };

    // ============================================
    // ADICIONAR E SALVAR
    // ============================================

    casos.push(novoCaso);
    salvarDados();
    atualizarFiltros();
    aplicarFiltros();
    atualizarMetricas();
    fecharModal();

    mostrarNotificacao('✅ Caso adicionado com sucesso!', 'success');

    console.log('✅ Novo caso adicionado:', {
        id: novoCaso.id,
        processo: novoCaso.processo,
        cedente: novoCaso.cedente
    });
}
```

---

## 🧪 SNIPPET 8: Teste de Segurança

**Localização**: Criar função de teste (remover depois da validação)

```javascript
/**
 * 🧪 Testa proteção contra XSS
 * EXECUTAR NO CONSOLE: testarProtecaoXSS()
 * REMOVER EM PRODUÇÃO
 */
function testarProtecaoXSS() {
    console.log('🧪 TESTANDO PROTEÇÃO CONTRA XSS');

    const payloadsXSS = [
        '<script>alert("XSS")</script>',
        '<img src=x onerror=alert("XSS")>',
        '<svg onload=alert("XSS")>',
        'javascript:alert("XSS")',
        '<iframe src="javascript:alert(\'XSS\')">',
        '"><script>alert(String.fromCharCode(88,83,83))</script>'
    ];

    const casoTeste = {
        id: 999999,
        cedente: payloadsXSS[0],
        devedor: payloadsXSS[1],
        processo: '1234567-89.0123.4.56.7890',
        cidade: payloadsXSS[2],
        fase: 'Inicial',
        valorPedido: 10000
    };

    // Tentar adicionar caso malicioso
    casos.push(casoTeste);
    casosFiltrados = [casoTeste];

    // Renderizar
    renderizarCards();

    // Verificar se scripts foram executados
    setTimeout(() => {
        console.log('✅ Se nenhum alert apareceu, a proteção está funcionando!');
        console.log('🗑️ Removendo caso de teste...');

        // Remover caso de teste
        casos = casos.filter(c => c.id !== 999999);
        aplicarFiltros();
    }, 1000);
}

// Para executar: testarProtecaoXSS()
```

---

## 📊 SNIPPET 9: Estatísticas de Performance

**Localização**: Console do navegador (desenvolvimento)

```javascript
/**
 * 📊 Mostra estatísticas de performance e armazenamento
 * EXECUTAR NO CONSOLE: mostrarEstatisticas()
 */
function mostrarEstatisticas() {
    console.group('📊 ESTATÍSTICAS DO SISTEMA');

    // Storage
    const stats = Storage.getStats();
    console.log('💾 Armazenamento:');
    console.table(stats.items);
    console.log(`Total: ${stats.totalSize}`);

    // Performance
    if (window.performance && window.performance.memory) {
        const memory = window.performance.memory;
        console.log('\n⚡ Memória:');
        console.log(`  Usada: ${(memory.usedJSHeapSize / 1024 / 1024).toFixed(2)} MB`);
        console.log(`  Total: ${(memory.totalJSHeapSize / 1024 / 1024).toFixed(2)} MB`);
        console.log(`  Limite: ${(memory.jsHeapSizeLimit / 1024 / 1024).toFixed(2)} MB`);
    }

    // Casos
    console.log('\n📁 Casos:');
    console.log(`  Total: ${casos.length}`);
    console.log(`  Efetivados: ${casos.filter(c => c.efetivado).length}`);
    console.log(`  Arquivados: ${casos.filter(c => c.arquivado).length}`);
    console.log(`  Marcados como alvo: ${casos.filter(c => c.marcadoAtacar).length}`);

    // Event Listeners
    console.log('\n🎯 Event Listeners:');
    console.log(`  Cards container: ${document.getElementById('cardsContainer') ? 'OK' : 'FALTANDO'}`);
    console.log(`  Busca debounced: ${buscaTexto ? 'OK' : 'FALTANDO'}`);

    console.groupEnd();
}
```

---

## 🎯 ORDEM DE APLICAÇÃO RECOMENDADA

1. ✅ **SNIPPET 1** - Módulo de Segurança (CRÍTICO)
2. ✅ **SNIPPET 2** - Módulo de Performance
3. ✅ **SNIPPET 3** - Módulo de Storage
4. ✅ **SNIPPET 4** - Event Listeners
5. ✅ **SNIPPET 5** - renderizarCards com Sanitização
6. ✅ **SNIPPET 7** - Validação de Formulários
7. ✅ **SNIPPET 6** - Auto-Save
8. 🧪 **SNIPPET 8** - Testar Segurança (remover depois)
9. 📊 **SNIPPET 9** - Estatísticas (desenvolvimento)

**Tempo estimado**: 3-4 horas
**Resultado**: Sistema seguro, performático e robusto

---

## 💡 DICAS FINAIS

1. **Backup primeiro**: Sempre fazer cópia antes de modificar
2. **Testar incrementalmente**: Aplicar um snippet por vez e testar
3. **Usar console**: Abrir DevTools (F12) para ver logs e erros
4. **Validar**: Usar `testarProtecaoXSS()` para confirmar segurança
5. **Monitorar**: Usar `mostrarEstatisticas()` para acompanhar performance

**Boa migração! 🚀**
