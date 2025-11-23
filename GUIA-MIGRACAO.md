# 🔧 Guia Prático de Migração - Passo a Passo

Este guia mostra **exatamente o que fazer** para migrar seu código atual para a versão melhorada.

---

## 🎯 ESTRATÉGIA DE MIGRAÇÃO

Você tem **3 opções**:

### Opção 1: Migração Gradual (RECOMENDADO)
- ✅ Menos risco
- ✅ Sistema continua funcionando
- ⏱️ ~2-3 dias
- Aplica correções incrementalmente no código atual

### Opção 2: Reescrita Completa
- ⚠️ Maior risco
- ✅ Código mais limpo
- ⏱️ ~1 semana
- Começa do zero usando `sistema-ativos-melhorado.html` como base

### Opção 3: Híbrido
- ✅ Melhor custo-benefício
- ✅ Código atual + módulos novos
- ⏱️ ~3-4 dias
- Mantém código atual, adiciona módulos de segurança

---

## 📋 MIGRAÇÃO GRADUAL (Opção 1)

### FASE 1: Segurança (CRÍTICO - 3-4 horas)

#### Passo 1.1: Adicionar Módulo de Segurança (10 minutos)

**Localização**: Logo após `"use strict";` no início do script (linha ~400)

```javascript
// ============================================
// MÓDULO DE SEGURANÇA - ADICIONAR AQUI
// ============================================

/**
 * 🛡️ Módulo de segurança para prevenção de XSS
 */
const Security = {
    /**
     * Sanitiza texto para uso seguro em HTML
     * Converte caracteres especiais em entidades HTML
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
     */
    escapeFields(obj, fields) {
        const safe = {};
        fields.forEach(field => {
            safe[field] = this.escapeHtml(obj[field]);
        });
        return safe;
    },

    /**
     * Valida número de processo
     */
    validateProcesso(processo) {
        const pattern = /^\d{7}-\d{2}\.\d{4}\.\d{1,2}\.\d{2}\.\d{4}$/;
        return pattern.test(processo);
    },

    /**
     * Valida valores numéricos
     */
    validateNumber(value, min = 0, max = 1e9) {
        const num = parseFloat(value);
        return !isNaN(num) && isFinite(num) && num >= min && num <= max;
    }
};
```

#### Passo 1.2: Aplicar Sanitização em renderizarCards (1 hora)

**Localização**: Função `renderizarCards()` (linha ~750)

**ANTES**:
```javascript
function renderizarCards() {
    const cardsHTML = casosFiltrados.map(caso => {
        return `
            <div class="card">
                <div class="cedente">${caso.cedente || '-'}</div>
                <div class="devedor">${caso.devedor || '-'}</div>
                <div class="processo">${caso.processo || 'Sem número'}</div>
                <div class="cidade">${caso.cidade || '-'}</div>
            </div>
        `;
    }).join('');

    container.innerHTML = cardsHTML;
}
```

**DEPOIS**:
```javascript
function renderizarCards() {
    const cardsHTML = casosFiltrados.map(caso => {
        // 🛡️ SANITIZAR todos os campos antes de usar
        const safe = Security.escapeFields(caso, [
            'cedente', 'devedor', 'processo', 'cidade',
            'fase', 'advogado', 'statusDetalhado'
        ]);

        return `
            <div class="card" data-id="${caso.id}">
                <div class="cedente">${safe.cedente || '-'}</div>
                <div class="devedor">${safe.devedor || '-'}</div>
                <div class="processo">${safe.processo || 'Sem número'}</div>
                <div class="cidade">${safe.cidade || '-'}</div>
            </div>
        `;
    }).join('');

    container.innerHTML = cardsHTML;
}
```

#### Passo 1.3: Buscar e Substituir TODOS os Usos (1 hora)

**Use a busca do editor (Ctrl+F ou Cmd+F)**:

1. Buscar por: `\${caso\.(\w+)}`
2. Verificar cada ocorrência
3. Substituir por: `${safe.$1}` (onde safe foi sanitizado)

**Locais para verificar** (aproximadamente):
- ✅ `renderizarCards()` - linha ~750
- ✅ `renderCard()` - se existir função separada
- ✅ `abrirDetalhes()` - linha ~1300
- ✅ `abrirModalNovoCaso()` - linha ~1100
- ✅ `editarCaso()` - linha ~1200
- ✅ `renderizarCalculoROI()` - linha ~1400

**Exemplo de padrão**:

```javascript
// ❌ ANTES - INSEGURO
const html = `
    <div class="info-item-value">${caso.processo || '-'}</div>
    <div class="info-item-value">${caso.cidade || '-'}</div>
`;

// ✅ DEPOIS - SEGURO
const safe = Security.escapeFields(caso, ['processo', 'cidade']);
const html = `
    <div class="info-item-value">${safe.processo || '-'}</div>
    <div class="info-item-value">${safe.cidade || '-'}</div>
`;
```

#### Passo 1.4: Remover onclick Inline (1-2 horas)

**PARTE A: Substituir HTML**

Buscar por: `onclick="`

**Padrão de substituição**:

```javascript
// ❌ ANTES
<button onclick="editarCaso(${caso.id})">✏️</button>
<button onclick="toggleAtacar(${caso.id})">🎯</button>

// ✅ DEPOIS
<button class="btn-acao btn-editar" data-id="${caso.id}">✏️</button>
<button class="btn-acao btn-atacar" data-id="${caso.id}">🎯</button>
```

**PARTE B: Adicionar Event Delegation**

**Localização**: Na função `inicializarSistema()` ou após DOM ready

```javascript
/**
 * 🛡️ Event Delegation - Seguro e performático
 * Substituir TODOS os onclick inline
 */
function setupEventListeners() {
    // Cards container (para botões de ação nos cards)
    const cardsContainer = document.getElementById('cardsContainer');
    if (cardsContainer) {
        cardsContainer.addEventListener('click', handleCardAction);
    }

    // Action bar (botões principais)
    document.getElementById('btnNovoCaso')?.addEventListener('click', abrirModalNovoCaso);
    document.getElementById('btnParser')?.addEventListener('click', abrirParser);
    document.getElementById('btnFluxo')?.addEventListener('click', abrirDashboardFluxo);
    document.getElementById('btnSalvar')?.addEventListener('click', salvarDados);
    document.getElementById('btnExportar')?.addEventListener('click', exportarDados);
    document.getElementById('btnImportar')?.addEventListener('click', importarDados);

    // Modal
    document.getElementById('btnFecharModal')?.addEventListener('click', fecharModal);

    // Filtros com debouncing (ver Fase 2)
    const buscaInput = document.getElementById('buscaTexto');
    if (buscaInput) {
        buscaInput.addEventListener('input', debounce(aplicarFiltros, 300));
    }
}

/**
 * Handler centralizado para ações dos cards
 */
function handleCardAction(event) {
    const target = event.target;

    // Encontrar o card pai e obter ID
    const card = target.closest('.card');
    if (!card) return;

    const casoId = parseInt(card.dataset.id);
    if (!casoId) return;

    // Identificar ação pelo class do botão
    if (target.classList.contains('btn-editar')) {
        editarCaso(casoId);
    } else if (target.classList.contains('btn-detalhes')) {
        abrirDetalhes(casoId);
    } else if (target.classList.contains('btn-atacar')) {
        toggleAtacar(casoId);
    } else if (target.classList.contains('btn-comprar')) {
        registrarCompraCaso(casoId);
    } else if (target.classList.contains('btn-receber')) {
        registrarRecebimento(casoId);
    } else if (target.classList.contains('btn-negociar')) {
        toggleNegociando(casoId);
    } else if (target.classList.contains('btn-arquivar')) {
        toggleArquivado(casoId);
    }
}

// Chamar na inicialização
document.addEventListener('DOMContentLoaded', function() {
    // ... código existente ...

    setupEventListeners(); // ⭐ ADICIONAR ESTA LINHA
});
```

**PARTE C: Atualizar renderizarCards para usar data-id**

```javascript
// Dentro de renderizarCards(), garantir que cada card tenha data-id
return `
    <div class="card" data-id="${caso.id}">
        <!-- conteúdo do card -->
        <div class="acoes">
            <!-- Remover onclick, adicionar classes -->
            <button class="btn-acao btn-detalhes" title="Ver Detalhes">📊</button>
            <button class="btn-acao btn-editar" title="Editar">✏️</button>
            <button class="btn-acao btn-atacar ${caso.marcadoAtacar ? 'ativo' : ''}" title="Marcar como Alvo">🎯</button>
            <!-- ... outros botões sem onclick ... -->
        </div>
    </div>
`;
```

#### Passo 1.5: Validação de Formulários (30 minutos)

**Localização**: Funções que processam formulários

```javascript
/**
 * Exemplo: adicionarNovoCaso
 */
function adicionarNovoCaso(event) {
    event.preventDefault();

    const formData = new FormData(event.target);

    // 🛡️ VALIDAÇÕES
    const processo = formData.get('processo');
    if (!Security.validateProcesso(processo)) {
        mostrarNotificacao('Número de processo inválido! Formato: 0000000-00.0000.0.00.0000', 'error');
        return;
    }

    const valorPedido = parseFloat(formData.get('valorPedido'));
    if (!Security.validateNumber(valorPedido, 0, 1e9)) {
        mostrarNotificacao('Valor pedido inválido! Deve ser um número positivo.', 'error');
        return;
    }

    // Criar caso com dados validados
    const novoCaso = {
        id: Date.now(),
        data: new Date().toISOString(),
        processo: processo.trim(),
        cedente: formData.get('cedente').trim(),
        devedor: formData.get('devedor').trim(),
        cidade: formData.get('cidade').trim(),
        valorPedido: valorPedido,
        // ... outros campos ...
    };

    casos.push(novoCaso);
    salvarDados();
    aplicarFiltros();
    fecharModal();
    mostrarNotificacao('Caso adicionado com sucesso!', 'success');
}
```

**Aplicar o mesmo padrão em**:
- ✅ `salvarEdicao()`
- ✅ `confirmarCompraCaso()`
- ✅ `confirmarRecebimento()`
- ✅ `salvarConfiguracoes()`

---

### FASE 2: Performance (2-3 horas)

#### Passo 2.1: Adicionar Debouncing (30 minutos)

**Localização**: Após o módulo Security

```javascript
// ============================================
// MÓDULO DE PERFORMANCE
// ============================================

const Performance = {
    /**
     * Debounce - Reduz chamadas em eventos frequentes
     * @param {Function} func - Função a ser executada
     * @param {number} wait - Tempo de espera em ms
     */
    debounce(func, wait) {
        let timeout;
        return function executedFunction(...args) {
            const later = () => {
                clearTimeout(timeout);
                func(...args);
            };
            clearTimeout(timeout);
            timeout = setTimeout(later, wait);
        };
    },

    /**
     * Throttle - Limita execuções por intervalo
     * @param {Function} func - Função a ser executada
     * @param {number} limit - Intervalo mínimo em ms
     */
    throttle(func, limit) {
        let inThrottle;
        return function(...args) {
            if (!inThrottle) {
                func.apply(this, args);
                inThrottle = true;
                setTimeout(() => inThrottle = false, limit);
            }
        };
    }
};

// Atalho global (compatibilidade)
window.debounce = Performance.debounce;
window.throttle = Performance.throttle;
```

**Aplicar em**:

```javascript
// 1. Busca de texto
const buscaInput = document.getElementById('buscaTexto');
if (buscaInput) {
    // Remover onkeyup do HTML
    buscaInput.addEventListener('input', debounce(aplicarFiltros, 300));
}

// 2. Scroll (se implementar lazy loading)
window.addEventListener('scroll', throttle(checkLazyLoad, 200));

// 3. Resize
window.addEventListener('resize', debounce(ajustarLayout, 300));
```

#### Passo 2.2: Melhorar Armazenamento (1 hora)

**Localização**: Substituir funções de localStorage

```javascript
// ============================================
// MÓDULO DE ARMAZENAMENTO SEGURO
// ============================================

const Storage = {
    /**
     * Salva dados com versionamento e tratamento de erros
     */
    save(key, data) {
        try {
            const dataToSave = {
                version: CONFIG.versao,
                timestamp: new Date().toISOString(),
                data: data
            };

            const serialized = JSON.stringify(dataToSave);

            // Verificar tamanho
            const sizeInMB = new Blob([serialized]).size / 1024 / 1024;
            if (sizeInMB > 5) {
                console.warn(`⚠️ Dados grandes: ${sizeInMB.toFixed(2)}MB`);
            }

            localStorage.setItem(key, serialized);
            console.log(`✅ Salvo: ${key} (${sizeInMB.toFixed(2)}MB)`);

            return { success: true };

        } catch (error) {
            console.error('❌ Erro ao salvar:', error);

            if (error.name === 'QuotaExceededError') {
                // Tentar limpar dados antigos
                this.clearOldBackups();
                return {
                    success: false,
                    error: 'Espaço insuficiente. Tente exportar e limpar dados antigos.'
                };
            }

            return { success: false, error: error.message };
        }
    },

    /**
     * Carrega dados com validação
     */
    load(key) {
        try {
            const stored = localStorage.getItem(key);
            if (!stored) return null;

            const parsed = JSON.parse(stored);

            // Validar estrutura
            if (parsed.version && parsed.data) {
                console.log(`✅ Carregado: ${key} (v${parsed.version})`);
                return parsed.data;
            }

            // Compatibilidade com dados antigos (sem versionamento)
            console.warn('⚠️ Dados sem versionamento detectados');
            return parsed;

        } catch (error) {
            console.error('❌ Erro ao carregar:', error);
            return null;
        }
    },

    /**
     * Limpa backups antigos para liberar espaço
     */
    clearOldBackups() {
        const keysToRemove = [];
        for (let i = 0; i < localStorage.length; i++) {
            const key = localStorage.key(i);
            if (key && (key.includes('_old_') || key.includes('_backup_'))) {
                keysToRemove.push(key);
            }
        }

        keysToRemove.forEach(key => {
            localStorage.removeItem(key);
            console.log(`🗑️ Removido: ${key}`);
        });

        return keysToRemove.length;
    }
};
```

**Substituir chamadas**:

```javascript
// ❌ ANTES
function salvarDados() {
    localStorage.setItem('sistemaAtivos_v7', JSON.stringify({ casos, statusAnterior }));
}

function carregarDados() {
    const dados = JSON.parse(localStorage.getItem('sistemaAtivos_v7') || '{}');
    casos = dados.casos || [];
}

// ✅ DEPOIS
function salvarDados() {
    const result = Storage.save('sistemaAtivos_v73', { casos, statusAnterior });

    if (result.success) {
        mostrarNotificacao('Dados salvos com sucesso!', 'success');
    } else {
        mostrarNotificacao(`Erro ao salvar: ${result.error}`, 'error');
    }
}

function carregarDados() {
    const dados = Storage.load('sistemaAtivos_v73');
    if (dados) {
        casos = dados.casos || [];
        statusAnterior = dados.statusAnterior || {};
    }
}
```

#### Passo 2.3: Auto-Save (30 minutos)

**Localização**: Na inicialização do sistema

```javascript
/**
 * Configurar auto-save periódico
 */
function setupAutoSave() {
    // Auto-save a cada 5 minutos
    setInterval(() => {
        const timestamp = new Date().toLocaleTimeString('pt-BR');
        console.log(`💾 Auto-save executado às ${timestamp}`);
        salvarDados();
    }, 5 * 60 * 1000); // 5 minutos

    // Salvar antes de fechar a página
    window.addEventListener('beforeunload', (event) => {
        salvarDados();

        // Opcional: Avisar se há alterações não salvas
        // (você precisa implementar um flag isDirty)
        // if (isDirty) {
        //     event.preventDefault();
        //     event.returnValue = 'Você tem alterações não salvas. Deseja sair?';
        // }
    });
}

// Chamar na inicialização
function inicializarSistema() {
    // ... código existente ...

    setupAutoSave(); // ⭐ ADICIONAR
}
```

---

### FASE 3: Melhorias Adicionais (Opcional - 2-3 horas)

#### Passo 3.1: Loading States (30 minutos)

```javascript
/**
 * Mostra indicador de loading
 */
function showLoading(message = 'Carregando...') {
    let overlay = document.getElementById('loadingOverlay');
    if (!overlay) {
        overlay = document.createElement('div');
        overlay.id = 'loadingOverlay';
        overlay.className = 'loading-overlay';
        overlay.innerHTML = `
            <div class="spinner"></div>
            <div id="loadingMessage">${message}</div>
        `;
        document.body.appendChild(overlay);
    }

    overlay.classList.add('show');
    document.getElementById('loadingMessage').textContent = message;
}

function hideLoading() {
    const overlay = document.getElementById('loadingOverlay');
    if (overlay) {
        overlay.classList.remove('show');
    }
}

// Uso em operações demoradas
async function exportarRelatorioComplexo() {
    showLoading('Gerando relatório...');

    try {
        await gerarRelatorio(); // operação demorada
        hideLoading();
        mostrarNotificacao('Relatório gerado!', 'success');
    } catch (error) {
        hideLoading();
        mostrarNotificacao('Erro ao gerar relatório', 'error');
    }
}
```

#### Passo 3.2: Confirmações em Operações Críticas (20 minutos)

```javascript
/**
 * Dialog de confirmação melhorado
 */
function confirmar(titulo, mensagem, callback) {
    const html = `
        <div style="padding: 20px;">
            <h3 style="margin-bottom: 15px;">${titulo}</h3>
            <p style="margin-bottom: 20px;">${mensagem}</p>
            <div style="display: flex; gap: 10px; justify-content: flex-end;">
                <button class="btn" id="btnCancelar">Cancelar</button>
                <button class="btn btn-primary" id="btnConfirmar">Confirmar</button>
            </div>
        </div>
    `;

    abrirModal(titulo, html);

    document.getElementById('btnConfirmar').addEventListener('click', () => {
        callback();
        fecharModal();
    });

    document.getElementById('btnCancelar').addEventListener('click', fecharModal);
}

// Uso
function removerCaso(casoId) {
    confirmar(
        'Remover Caso',
        'Tem certeza que deseja remover este caso? Esta ação não pode ser desfeita.',
        () => {
            casos = casos.filter(c => c.id !== casoId);
            salvarDados();
            aplicarFiltros();
            mostrarNotificacao('Caso removido!', 'success');
        }
    );
}
```

---

## ✅ CHECKLIST DE VERIFICAÇÃO

Após aplicar as mudanças, verificar:

### Segurança
- [ ] Todos os campos de usuário são sanitizados antes de `.innerHTML`
- [ ] Não há mais `onclick=` no HTML
- [ ] Formulários validam entrada antes de processar
- [ ] Números de processo validados com regex
- [ ] Valores monetários validados (número, positivo, finito)

### Performance
- [ ] Busca usa debouncing (300ms)
- [ ] Scroll usa throttling se implementou lazy load
- [ ] Auto-save configurado (5 minutos)
- [ ] localStorage tem tratamento de erros

### Funcionalidade
- [ ] Adicionar caso funciona
- [ ] Editar caso funciona
- [ ] Remover caso funciona (com confirmação)
- [ ] Filtros funcionam
- [ ] Busca funciona
- [ ] Exportar funciona
- [ ] Importar funciona
- [ ] Modals abrem e fecham

### UX
- [ ] Notificações aparecem
- [ ] Loading state em operações demoradas
- [ ] Confirmação em operações destrutivas
- [ ] Mensagens de erro claras

---

## 🐛 TROUBLESHOOTING

### Problema: "Security is not defined"

**Causa**: Módulo Security não foi adicionado ou está após o uso

**Solução**: Mover módulo Security para **ANTES** de qualquer função que o use

```javascript
// ✅ CORRETO - Security ANTES das funções
const Security = { /* ... */ };

function renderizarCards() {
    const safe = Security.escapeHtml(...); // ✅ Funciona
}

// ❌ ERRADO
function renderizarCards() {
    const safe = Security.escapeHtml(...); // ❌ Erro!
}

const Security = { /* ... */ }; // Muito tarde!
```

### Problema: Event listeners não funcionam

**Causa**: Elementos não existem quando código executa

**Solução**: Executar após DOM carregar

```javascript
// ✅ CORRETO
document.addEventListener('DOMContentLoaded', function() {
    setupEventListeners(); // Elementos já existem
});

// ❌ ERRADO
setupEventListeners(); // Elementos podem não existir ainda
```

### Problema: Dados não salvam

**Causa**: Quota excedida ou erro de serialização

**Solução**: Verificar console e implementar Storage.clearOldBackups()

```javascript
// Ver mensagens de erro no console
const result = Storage.save('dados', casos);
if (!result.success) {
    console.error('Erro:', result.error);

    if (result.error.includes('Espaço')) {
        Storage.clearOldBackups();
    }
}
```

---

## 📞 PRÓXIMOS PASSOS

1. **Backup**: Fazer cópia do arquivo original
2. **Aplicar Fase 1**: Segurança (CRÍTICO)
3. **Testar**: Verificar todas as funcionalidades
4. **Aplicar Fase 2**: Performance
5. **Testar novamente**
6. **Aplicar Fase 3**: Melhorias (opcional)

**Tempo estimado total**: 6-8 horas (com testes)

**Dúvidas?** Consulte o arquivo `RELATORIO-MELHORIAS.md` para detalhes técnicos.
