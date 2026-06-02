// app.js

// Variáveis globais para armazenar os dados
let bebes = [];
let selectedBebeId = null; // Para controlar qual bebê está selecionado para registro diário/observações

// --- Funções de Armazenamento Local (LocalStorage) ---
function salvarDados() {
    localStorage.setItem('bebesApp_bebes', JSON.stringify(bebes));
    console.log('Dados salvos no LocalStorage.');
}

function carregarDados() {
    const dadosSalvos = localStorage.getItem('bebesApp_bebes');
    if (dadosSalvos) {
        bebes = JSON.parse(dadosSalvos);
        console.log('Dados carregados do LocalStorage.');
    } else {
        console.log('Nenhum dado encontrado no LocalStorage.');
    }
    renderizarListaBebes();
    atualizarSelectBebes();
}

// --- Funções de Manipulação de Bebês ---
function adicionarBebe(nome, dataNascimento) {
    const id = gerarIdBebe(nome);
    const novoBebe = {
        id: id,
        nome: nome,
        dataNascimento: dataNascimento,
        registrosDiarios: [],
        observacoes: []
    };
    bebes.push(novoBebe);
    salvarDados();
    renderizarListaBebes();
    atualizarSelectBebes();
    alert(`Bebê ${nome} adicionado com ID: ${id}`);
}

function gerarIdBebe(nome) {
    const prefixo = nome.substring(0, 2).toUpperCase();
    const numero = Math.floor(Math.random() * 10000); // Número aleatório para evitar colisões
    return `${prefixo}${numero}`;
}

function renderizarListaBebes() {
    const listaBebesUl = document.getElementById('lista-bebes');
    listaBebesUl.innerHTML = ''; // Limpa a lista antes de renderizar

    if (bebes.length === 0) {
        listaBebesUl.innerHTML = '<li style="text-align: center; color: #777;">Nenhum bebê cadastrado.</li>';
        return;
    }

    bebes.forEach(bebe => {
        const li = document.createElement('li');
        li.dataset.bebeId = bebe.id; // Armazena o ID no elemento li
        li.innerHTML = `
            <span class="bebe-info">
                <span class="bebe-id">${bebe.id}</span> - ${bebe.nome} (Nasc: ${bebe.dataNascimento})
            </span>
            <div class="bebe-actions">
                <button class="select-bebe-btn" data-id="${bebe.id}">Selecionar</button>
            </div>
        `;
        listaBebesUl.appendChild(li);
    });
}

function atualizarSelectBebes() {
    const selects = document.querySelectorAll('select[id^="select-bebe"]');
    selects.forEach(select => {
        const selectedValue = select.value; // Mantém o valor selecionado, se houver
        select.innerHTML = '<option value="">Selecione um bebê</option>';
        bebes.forEach(bebe => {
            const option = document.createElement('option');
            option.value = bebe.id;
            option.textContent = `${bebe.nome} (${bebe.id})`;
            select.appendChild(option);
        });
        // Restaura o valor selecionado
        if (selectedValue && Array.from(select.options).some(opt => opt.value === selectedValue)) {
            select.value = selectedValue;
        }
    });
}

// --- Funções de Registro Diário ---
function registrarDiario(bebeId, data, presente, motor, cognitivo, emocional, comportamento, alimentacao, sono) {
    const bebe = bebes.find(b => b.id === bebeId);
    if (bebe) {
        const novoRegistro = {
            data: data,
            presente: presente,
            desenvolvimentoMotor: motor,
            desenvolvimentoCognitivo: cognitivo,
            desenvolvimentoEmocional: emocional,
            comportamento: comportamento,
            alimentacao: alimentacao,
            sono: sono
        };
        bebe.registrosDiarios.push(novoRegistro);
        salvarDados();
        alert(`Registro diário para ${bebe.nome} salvo com sucesso!`);
    } else {
        alert('Bebê não encontrado para registro diário.');
    }
}

// --- Funções de Observações ---
function salvarObservacao(bebeId, data, texto) {
    const bebe = bebes.find(b => b.id === bebeId);
    if (bebe) {
        const novaObservacao = {
            data: data,
            texto: texto
        };
        bebe.observacoes.push(novaObservacao);
        salvarDados();
        alert(`Observação para ${bebe.nome} salva com sucesso!`);
    } else {
        alert('Bebê não encontrado para salvar observação.');
    }
}

// --- Funções de Relatório ---
function gerarRelatorio(bebeId) {
    const bebe = bebes.find(b => b.id === bebeId);
    const relatorioOutput = document.getElementById('relatorio-output');
    relatorioOutput.innerHTML = '';

    if (!bebe) {
        relatorioOutput.textContent = 'Bebê não encontrado.';
        return;
    }

    let relatorioTexto = `Relatório Descritivo Individual para: ${bebe.nome} (ID: ${bebe.id})\n`;
    relatorioTexto += `Data de Nascimento: ${bebe.dataNascimento}\n\n`;

    relatorioTexto += '--- Registros Diários ---\n';
    if (bebe.registrosDiarios.length === 0) {
        relatorioTexto += 'Nenhum registro diário.\n';
    } else {
        bebe.registrosDiarios.forEach(reg => {
            relatorioTexto += `\nData: ${reg.data} - Presente: ${reg.presente ? 'Sim' : 'Não'}\n`;
            if (reg.desenvolvimentoMotor) relatorioTexto += `  Motor: ${reg.desenvolvimentoMotor}\n`;
            if (reg.desenvolvimentoCognitivo) relatorioTexto += `  Cognitivo: ${reg.desenvolvimentoCognitivo}\n`;
            if (reg.desenvolvimentoEmocional) relatorioTexto += `  Emocional: ${reg.desenvolvimentoEmocional}\n`;
            if (reg.comportamento) relatorioTexto += `  Comportamento: ${reg.comportamento}\n`;
            if (reg.alimentacao) relatorioTexto += `  Alimentação: ${reg.alimentacao}\n`;
            if (reg.sono) relatorioTexto += `  Sono: ${reg.sono}\n`;
        });
    }

    relatorioTexto += '\n--- Observações ---\n';
    if (bebe.observacoes.length === 0) {
        relatorioTexto += 'Nenhuma observação.\n';
    } else {
        bebe.observacoes.forEach(obs => {
            relatorioTexto += `\nData: ${obs.data}\n  ${obs.texto}\n`;
        });
    }

    relatorioOutput.textContent = relatorioTexto;
}


// --- Funções de Interação com a Interface (Event Listeners) ---

// Gerenciar Abas
document.querySelectorAll('.tab-button').forEach(button => {
    button.addEventListener('click', () => {
        document.querySelectorAll('.tab-button').forEach(btn => btn.classList.remove('active'));
        document.querySelectorAll('.tab-pane').forEach(pane => pane.classList.remove('active'));

        button.classList.add('active');
        document.getElementById(button.dataset.tab).classList.add('active');

        // Atualiza os selects de bebês sempre que mudar de aba
        atualizarSelectBebes();
    });
});

// Formulário Adicionar Bebê
document.getElementById('form-bebe').addEventListener('submit', (event) => {
    event.preventDefault();
    const nome = document.getElementById('nome-bebe').value;
    const dataNascimento = document.getElementById('data-nascimento').value;
    adicionarBebe(nome, dataNascimento);
    event.target.reset(); // Limpa o formulário
});

// Selecionar Bebê para Registro/Observação
document.getElementById('lista-bebes').addEventListener('click', (event) => {
    if (event.target.classList.contains('select-bebe-btn')) {
        const bebeId = event.target.dataset.id;
        selectedBebeId = bebeId; // Define o bebê selecionado globalmente

        // Remove a classe 'selected' de todos os itens e adiciona ao clicado
        document.querySelectorAll('#lista-bebes li').forEach(li => li.classList.remove('selected'));
        event.target.closest('li').classList.add('selected');

        // Atualiza os selects de bebês para o bebê selecionado
        document.querySelectorAll('select[id^="select-bebe"]').forEach(select => {
            select.value = bebeId;
        });

        alert(`Bebê ${bebeId} selecionado para registros.`);
    }
});


// Formulário Registro Diário
document.getElementById('form-registro-diario').addEventListener('submit', (event) => {
    event.preventDefault();
    const bebeId = document.getElementById('select-bebe-diario').value;
    if (!bebeId) {
        alert('Por favor, selecione um bebê.');
        return;
    }
    const data = document.getElementById('data-registro').value;
    const presente = document.getElementById('presente-diario').checked;
    const motor = document.getElementById('desenvolvimento-motor').value;
    const cognitivo = document.getElementById('desenvolvimento-cognitivo').value;
    const emocional = document.getElementById('desenvolvimento-emocional').value;
    const comportamento = document.getElementById('comportamento').value;
    const alimentacao = document.getElementById('alimentacao').value;
    const sono = document.getElementById('sono').value;

    registrarDiario(bebeId, data, presente, motor, cognitivo, emocional, comportamento, alimentacao, sono);
    event.target.reset(); // Limpa o formulário
    document.getElementById('select-bebe-diario').value = bebeId; // Mantém o bebê selecionado
});

// Formulário Observações
document.getElementById('form-observacoes').addEventListener('submit', (event) => {
    event.preventDefault();
    const bebeId = document.getElementById('select-bebe-observacao').value;
    if (!bebeId) {
        alert('Por favor, selecione um bebê.');
        return;
    }
    const data = document.getElementById('data-observacao').value;
    const texto = document.getElementById('texto-observacao').value;

    salvarObservacao(bebeId, data, texto);
    event.target.reset(); // Limpa o formulário
    document.getElementById('select-bebe-observacao').value = bebeId; // Mantém o bebê selecionado
});

// Formulário Relatório
document.getElementById('form-relatorio').addEventListener('submit', (event) => {
    event.preventDefault();
    const bebeId = document.getElementById('select-bebe-relatorio').value;
    if (!bebeId) {
        alert('Por favor, selecione um bebê para gerar o relatório.');
        return;
    }
    gerarRelatorio(bebeId);
});


// --- Inicialização ---
document.addEventListener('DOMContentLoaded', () => {
    carregarDados(); // Carrega os dados ao iniciar o aplicativo
    // Define a data atual como padrão para os campos de data
    const hoje = new Date().toISOString().split('T')[0];
    document.getElementById('data-nascimento').value = hoje;
    document.getElementById('data-registro').value = hoje;
    document.getElementById('data-observacao').value = hoje;
});
