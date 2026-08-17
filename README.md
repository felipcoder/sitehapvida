
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Consulta de Redes Operacionais</title>
    <meta name="description" content="Base de dados consolidada de redes para agentes de IA e consulta operacional.">
    <style>
        * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
        body { margin: 0; padding: 24px 16px; background-color: #f1f5f9; color: #0f172a; }
        .container { max-width: 1200px; margin: 0 auto; background: #ffffff; padding: 24px; border-radius: 8px; box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
        h1 { margin-top: 0; margin-bottom: 6px; font-size: 22px; color: #1e293b; }
        p.subtitle { margin-top: 0; font-size: 14px; color: #64748b; margin-bottom: 20px; }
        
        .filtros { display: flex; gap: 12px; margin-bottom: 16px; flex-wrap: wrap; }
        .search-box { flex: 1; min-width: 260px; padding: 10px 14px; font-size: 14px; border: 1px solid #cbd5e1; border-radius: 6px; outline: none; }
        .search-box:focus { border-color: #2563eb; }
        .select-box { padding: 10px 14px; font-size: 14px; border: 1px solid #cbd5e1; border-radius: 6px; background: #fff; outline: none; }
        
        .status-bar { font-size: 13px; color: #64748b; margin-bottom: 12px; display: flex; justify-content: space-between; align-items: center; }
        .api-link { font-size: 13px; color: #2563eb; text-decoration: none; font-weight: 500; }
        .api-link:hover { text-decoration: underline; }

        .table-responsive { overflow-x: auto; }
        table { width: 100%; border-collapse: collapse; text-align: left; min-width: 800px; }
        th, td { padding: 10px 12px; border-bottom: 1px solid #e2e8f0; font-size: 13px; }
        th { background-color: #f8fafc; color: #334155; font-weight: 600; }
        tr:hover { background-color: #f8fafc; }
        
        .badge-op { padding: 2px 6px; border-radius: 4px; font-size: 11px; font-weight: 700; background: #e0e7ff; color: #3730a3; }
        .badge-sigo { padding: 2px 6px; border-radius: 4px; font-size: 12px; font-weight: 700; background: #fef3c7; color: #92400e; }
        
        .pagination { display: flex; justify-content: center; gap: 8px; margin-top: 20px; align-items: center; }
        .btn-page { padding: 6px 12px; border: 1px solid #cbd5e1; background: #fff; border-radius: 4px; cursor: pointer; font-size: 13px; }
        .btn-page:disabled { opacity: 0.4; cursor: not-allowed; }
    </style>
</head>
<body>
    <main class="container">
        <header>
            <h1>Diretório Central de Redes</h1>
            <p class="subtitle">Base com 11.324 registros consolidados das 5 operadoras.</p>
        </header>

        <div class="filtros">
            <input type="text" id="filtroInput" class="search-box" placeholder="Buscar por Registro ANS, Nome Comercial, Nomenclatura ou Rede SIGO..." oninput="aoDigitar()">
            <select id="filtroOperadora" class="select-box" onchange="aoDigitar()">
                <option value="">Todas as Operadoras</option>
                <option value="HAPVIDA">HAPVIDA</option>
                <option value="NDI SP">NDI SP</option>
                <option value="NDI MINAS">NDI MINAS</option>
                <option value="CINIPAM">CINIPAM</option>
                <option value="CCG">CCG</option>
            </select>
        </div>

        <div class="status-bar">
            <span id="contadorRegistros">Carregando dados...</span>
            <a class="api-link" href="/dados_redes.json" target="_blank">Acessar dados em formato JSON &rarr;</a>
        </div>

        <div class="table-responsive">
            <table>
                <thead>
                    <tr>
                        <th>Operadora</th>
                        <th>Reg. ANS</th>
                        <th>Nome Comercial</th>
                        <th>Nomenclatura</th>
                        <th>Situação</th>
                        <th>Segmentação</th>
                        <th>Rede SIGO</th>
                    </tr>
                </thead>
                <tbody id="tabelaCorpo"></tbody>
            </table>
        </div>

        <div class="pagination">
            <button id="btnAnterior" class="btn-page" onclick="mudarPagina(-1)">Anterior</button>
            <span id="infoPagina" style="font-size: 13px;">Página 1</span>
            <button id="btnProximo" class="btn-page" onclick="mudarPagina(1)">Próxima</button>
        </div>
    </main>

    <script>
        let baseCompleta = [];
        let baseFiltrada = [];
        let paginaAtual = 1;
        const itensPorPagina = 50;

        async function carregarDados() {
            try {
                const res = await fetch('/dados_redes.json');
                baseCompleta = await res.json();
                baseFiltrada = baseCompleta;
                renderizar();
            } catch (err) {
                document.getElementById("contadorRegistros").innerText = "Erro ao carregar os dados JSON.";
            }
        }

        function renderizar() {
            const corpo = document.getElementById("tabelaCorpo");
            const total = baseFiltrada.length;
            document.getElementById("contadorRegistros").innerText = `${total.toLocaleString('pt-BR')} registros encontrados`;

            const totalPaginas = Math.ceil(total / itensPorPagina) || 1;
            if (paginaAtual > totalPaginas) paginaAtual = totalPaginas;

            const inicio = (paginaAtual - 1) * itensPorPagina;
            const fim = inicio + itensPorPagina;
            const itensPagina = baseFiltrada.slice(inicio, fim);

            corpo.innerHTML = itensPagina.map(item => `
                <tr>
                    <td><span class="badge-op">${item.OPERADORA}</span></td>
                    <td><strong>${item['REGISTRO ANS'] || '-'}</strong></td>
                    <td>${item['NOME COMERCIAL'] || '-'}</td>
                    <td>${item['NOMENCLATURA'] || '-'}</td>
                    <td>${item['SITUAÇÃO'] || '-'}</td>
                    <td>${item['SEGMENTACAO'] || '-'}</td>
                    <td><span class="badge-sigo">${item['REDE SIGO'] || '-'}</span></td>
                </tr>
            `).join('');

            document.getElementById("infoPagina").innerText = `Página ${paginaAtual} de ${totalPaginas}`;
            document.getElementById("btnAnterior").disabled = paginaAtual === 1;
            document.getElementById("btnProximo").disabled = paginaAtual >= totalPaginas;
        }

        function aoDigitar() {
            const termo = document.getElementById("filtroInput").value.toLowerCase().trim();
            const op = document.getElementById("filtroOperadora").value;
            paginaAtual = 1;

            baseFiltrada = baseCompleta.filter(i => {
                const matchOp = !op || i.OPERADORA === op;
                const matchTermo = !termo ||
                    (i['REGISTRO ANS'] && i['REGISTRO ANS'].toLowerCase().includes(termo)) ||
                    (i['NOME COMERCIAL'] && i['NOME COMERCIAL'].toLowerCase().includes(termo)) ||
                    (i['NOMENCLATURA'] && i['NOMENCLATURA'].toLowerCase().includes(termo)) ||
                    (i['REDE SIGO'] && i['REDE SIGO'].toLowerCase().includes(termo));
                return matchOp && matchTermo;
            });

            renderizar();
        }

        function mudarPagina(delta) {
            paginaAtual += delta;
            renderizar();
        }

        carregarDados();
    </script>
</body>
</html>
