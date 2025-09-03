
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Control de Taller - Estado de Mesas</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
        }

        .header {
            text-align: center;
            color: white;
            margin-bottom: 30px;
        }

        .header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .header .timestamp {
            font-size: 1.2rem;
            opacity: 0.9;
        }

        .workshop-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 25px;
            margin-bottom: 40px;
        }

        .table-card {
            background: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .table-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.3);
        }

        .table-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 5px;
        }

        .table-card.available::before {
            background: linear-gradient(90deg, #4CAF50, #8BC34A);
        }

        .table-card.occupied::before {
            background: linear-gradient(90deg, #F44336, #FF5722);
        }

        .table-header {
            display: flex;
            align-items: center;
            margin-bottom: 20px;
        }

        .table-icon {
            width: 50px;
            height: 50px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 15px;
            font-size: 1.5rem;
            color: white;
        }

        .work-table .table-icon { background: linear-gradient(135deg, #2196F3, #1976D2); }
        .lathe-table .table-icon { background: linear-gradient(135deg, #FF9800, #F57C00); }
        .cutting-table .table-icon { background: linear-gradient(135deg, #9C27B0, #7B1FA2); }

        .table-title {
            flex: 1;
        }

        .table-title h3 {
            font-size: 1.4rem;
            color: #333;
            margin-bottom: 5px;
        }

        .table-subtitle {
            color: #666;
            font-size: 0.9rem;
        }

        .status-badge {
            padding: 8px 16px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .status-available {
            background: #E8F5E8;
            color: #2E7D32;
        }

        .status-occupied {
            background: #FFEBEE;
            color: #C62828;
        }

        .occupation-info {
            margin-top: 20px;
            padding: 15px;
            background: #F5F5F5;
            border-radius: 10px;
            border-left: 4px solid #FF5722;
        }

        .occupation-info h4 {
            color: #333;
            margin-bottom: 8px;
            font-size: 1rem;
        }

        .occupation-info p {
            color: #666;
            margin-bottom: 5px;
            font-size: 0.9rem;
        }

        .time-info {
            font-size: 0.8rem;
            color: #888;
            font-style: italic;
        }

        .admin-panel {
            background: white;
            border-radius: 15px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            margin-top: 30px;
        }

        .admin-header {
            display: flex;
            align-items: center;
            margin-bottom: 25px;
            padding-bottom: 15px;
            border-bottom: 2px solid #EEE;
        }

        .admin-header h2 {
            color: #333;
            margin-left: 15px;
        }

        .admin-icon {
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.2rem;
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 25px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
        }

        .form-group label {
            margin-bottom: 8px;
            font-weight: 600;
            color: #333;
        }

        .form-group select,
        .form-group input {
            padding: 12px;
            border: 2px solid #DDD;
            border-radius: 8px;
            font-size: 1rem;
            transition: border-color 0.3s ease;
        }

        .form-group select:focus,
        .form-group input:focus {
            outline: none;
            border-color: #667eea;
        }

        .button-group {
            display: flex;
            gap: 15px;
            justify-content: center;
        }

        .btn {
            padding: 12px 30px;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .btn-occupy {
            background: linear-gradient(135deg, #F44336, #D32F2F);
            color: white;
        }

        .btn-occupy:hover {
            background: linear-gradient(135deg, #D32F2F, #B71C1C);
            transform: translateY(-2px);
        }

        .btn-free {
            background: linear-gradient(135deg, #4CAF50, #388E3C);
            color: white;
        }

        .btn-free:hover {
            background: linear-gradient(135deg, #388E3C, #2E7D32);
            transform: translateY(-2px);
        }

        .summary {
            background: rgba(255,255,255,0.1);
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 30px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255,255,255,0.2);
        }

        .summary-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 20px;
            text-align: center;
        }

        .summary-item {
            color: white;
        }

        .summary-number {
            font-size: 2rem;
            font-weight: bold;
            margin-bottom: 5px;
        }

        .summary-label {
            font-size: 0.9rem;
            opacity: 0.9;
        }

        @media (max-width: 768px) {
            .workshop-grid {
                grid-template-columns: 1fr;
            }
            
            .form-grid {
                grid-template-columns: 1fr;
            }
            
            .button-group {
                flex-direction: column;
            }
            
            .header h1 {
                font-size: 2rem;
            }
        }

        .fade-in {
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

<!-- Imagen en esquina superior izquierda -->
        <div style="position: absolute; top: 30px; left: 100px; width: 100px; height: 100px; z-index: 1000;">
                <img src="Solutions_logo.png"
                        alt="Logo de Engineering Solutions"
                        style="width: 100%; height: 100%; object-fit: contain; border-radius: 8px;"
                        onerror="this.src='https://placehold.co/60x60/667eea/ffffff?text=ES+Logo'">
        </div>

<!-- Imagen en esquina superior derecha -->
        <div style="position: absolute; top: 30px; right: 100px; width: 100px; height: 100px; z-index: 1000;">
                <img src="Inventec_logo.png"
                        alt="Logo de Engineering Solutions"
                        style="width: 100%; height: 100%; object-fit: contain; border-radius: 8px;"
                        onerror="this.src='https://placehold.co/60x60/667eea/ffffff?text=ES+Logo'">
        </div>



    <div class="container">
        <div class="header">
            <h1>🔧 SOLUTIONS WORKSHOP CONTROL</h1>
	    <div class="summary-label">POWERED BY ENGINEERING SOLUTIONS</div>
            <div class="timestamp" id="currentTime"></div>
        </div>

        <div class="summary">
            <div class="summary-grid">
                <div class="summary-item">
                    <div class="summary-number" id="availableCount">8</div>
                    <div class="summary-label">Disponibles</div>
                </div>
                <div class="summary-item">
                    <div class="summary-number" id="occupiedCount">0</div>
                    <div class="summary-label">Ocupadas</div>
                </div>
                <div class="summary-item">
                    <div class="summary-number">8</div>
                    <div class="summary-label">Total</div>
                </div>
            </div>
        </div>

        <div class="workshop-grid" id="tablesGrid">
            <!-- Las mesas se generarán dinámicamente -->
        </div>

        <div class="admin-panel">
            <div class="admin-header">
                <div class="admin-icon">⚙️</div>
                <h2>Panel de Control</h2>
            </div>

            <div class="form-grid">
                <div class="form-group">
                    <label for="tableSelect">Mesa:</label>
                    <select id="tableSelect">
                        <option value="">Seleccionar mesa...</option>
                    </select>
                </div>

                <div class="form-group">
                    <label for="workerName">Trabajador:</label>
                    <input type="text" id="workerName" placeholder="Nombre del trabajador">
                </div>

                <div class="form-group">
                    <label for="workDescription">Trabajo:</label>
                    <input type="text" id="workDescription" placeholder="Descripción del trabajo">
                </div>

		<div class="form-group">
                    <label for="Tools">Herramienta prestada:</label>
                    <input type="text" id="Tools" placeholder="Herramienta prestada">
                </div>


            </div>

            <div class="button-group">
                <button class="btn btn-occupy" onclick="occupyTable()">Ocupar Mesa</button>
                <button class="btn btn-free" onclick="freeTable()">Liberar Mesa</button>
            </div>
        </div>
    </div>

    <script>
        // Configuración inicial de las mesas
        const tables = {
            'mesa1': { id: 'mesa1', name: 'Mesa de Trabajo 1', type: 'work-table', icon: '🔨', available: true, worker: '', work: '', tool: '', startTime: null },
            'mesa2': { id: 'mesa2', name: 'Mesa de Trabajo 2', type: 'work-table', icon: '🔨', available: true, worker: '', work: '', startTime: null },
            'mesa3': { id: 'mesa3', name: 'Mesa de Trabajo 3', type: 'work-table', icon: '🔨', available: true, worker: '', work: '', startTime: null },
            'mesa4': { id: 'mesa4', name: 'Mesa de Trabajo 4', type: 'work-table', icon: '🔨', available: true, worker: '', work: '', startTime: null },
	    'mesa5': { id: 'mesa5', name: 'Mesa de Trabajo 5', type: 'work-table', icon: '🔨', available: true, worker: '', work: '', startTime: null },
            'mesa6': { id: 'mesa6', name: 'Mesa de Trabajo 6', type: 'work-table', icon: '🔨', available: true, worker: '', work: '', startTime: null },
            'torno': { id: 'torno', name: 'Mesa de Torno', type: 'lathe-table', icon: '⚙️', available: true, worker: '', work: '', startTime: null },
            'corte': { id: 'corte', name: 'Mesa de Corte', type: 'cutting-table', icon: '✂️', available: true, worker: '', work: '', startTime: null }
        };

        function updateTime() {
            const now = new Date();
            const timeString = now.toLocaleString('es-ES', {
                weekday: 'long',
                year: 'numeric',
                month: 'long',
                day: 'numeric',
                hour: '2-digit',
                minute: '2-digit',
                second: '2-digit'
            });
            document.getElementById('currentTime').textContent = timeString;
        }

        function formatDuration(startTime) {
            if (!startTime) return '';
            const now = new Date();
            const start = new Date(startTime);
            const diff = now - start;
            const hours = Math.floor(diff / (1000 * 60 * 60));
            const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
            return `${hours}h ${minutes}m`;
        }

        function renderTables() {
            const grid = document.getElementById('tablesGrid');
            grid.innerHTML = '';

            Object.values(tables).forEach(table => {
                const tableCard = document.createElement('div');
                tableCard.className = `table-card ${table.type} ${table.available ? 'available' : 'occupied'} fade-in`;
                
                const occupationHtml = table.available ? '' : `
                    <div class="occupation-info">
                        <h4>👤 Trabajador: ${table.worker}</h4>
			<p>📋 Trabajo: ${table.work}</p>
			<p>🔨 Herramienta prestada: ${table.tool}</p>
                        <p class="time-info">⏱️ Tiempo transcurrido: ${formatDuration(table.startTime)}</p>
                    </div>
                `;

                tableCard.innerHTML = `
                    <div class="table-header">
                        <div class="table-icon">${table.icon}</div>
                        <div class="table-title">
                            <h3>${table.name}</h3>
                            <div class="table-subtitle">${getTableTypeLabel(table.type)}</div>
                        </div>
                        <div class="status-badge ${table.available ? 'status-available' : 'status-occupied'}">
                            ${table.available ? 'Disponible' : 'Ocupada'}
                        </div>
                    </div>
                    ${occupationHtml}
                `;

                grid.appendChild(tableCard);
            });

            updateSummary();
            updateTableSelect();
        }

        function getTableTypeLabel(type) {
            switch(type) {
                case 'work-table': return 'Mesa de trabajo general';
                case 'lathe-table': return 'Torno mecánico';
                case 'cutting-table': return 'Mesa de corte';
                default: return 'Mesa de trabajo';
            }
        }

        function updateSummary() {
            const available = Object.values(tables).filter(t => t.available).length;
            const occupied = Object.values(tables).filter(t => !t.available).length;
            
            document.getElementById('availableCount').textContent = available;
            document.getElementById('occupiedCount').textContent = occupied;
        }

        function updateTableSelect() {
            const select = document.getElementById('tableSelect');
            select.innerHTML = '<option value="">Seleccionar mesa...</option>';
            
            Object.values(tables).forEach(table => {
                const option = document.createElement('option');
                option.value = table.id;
                option.textContent = `${table.name} - ${table.available ? 'Disponible' : 'Ocupada'}`;
                select.appendChild(option);
            });
        }

        function occupyTable() {
            const tableId = document.getElementById('tableSelect').value;
            const worker = document.getElementById('workerName').value.trim();
            const work = document.getElementById('workDescription').value.trim();
	    const tool = document.getElementById('Tools').value.trim();

            if (!tableId) {
                alert('Por favor selecciona una mesa');
                return;
            }

            if (!worker || !work || !tool) {
                alert('Por favor completa todos los campos ');
                return;
            }

            if (!tables[tableId].available) {
                alert('Esta mesa ya está ocupada');
                return;
            }

            tables[tableId].available = false;
            tables[tableId].worker = worker;
            tables[tableId].work = work;
	    tables[tableId].tool = tool;

            tables[tableId].startTime = new Date().toISOString();

            // Limpiar formulario
            document.getElementById('tableSelect').value = '';
            document.getElementById('workerName').value = '';
            document.getElementById('workDescription').value = '';
	    document.getElementById('Tools').value = '';

            renderTables();
            
            // Guardar en localStorage
            localStorage.setItem('tablesData', JSON.stringify(tables));
        }

        function freeTable() {
            const tableId = document.getElementById('tableSelect').value;

            if (!tableId) {
                alert('Por favor selecciona una mesa');
                return;
            }

            if (tables[tableId].available) {
                alert('Esta mesa ya está disponible');
                return;
            }

            tables[tableId].available = true;
            tables[tableId].worker = '';
            tables[tableId].work = '';
	    tables[tableId].tool = '';
            tables[tableId].startTime = null;

            // Limpiar formulario
            document.getElementById('tableSelect').value = '';
            document.getElementById('workerName').value = '';
            document.getElementById('workDescription').value = '';
	    document.getElementById('Tools').value = '';

            renderTables();
            
            // Guardar en localStorage
            localStorage.setItem('tablesData', JSON.stringify(tables));
        }

        function loadData() {
            const savedData = localStorage.getItem('tablesData');
            if (savedData) {
                Object.assign(tables, JSON.parse(savedData));
            }
        }

        // Inicialización
        document.addEventListener('DOMContentLoaded', function() {
            loadData();
            renderTables();
            updateTime();
            
            // Actualizar tiempo cada segundo
            setInterval(updateTime, 1000);
            
            // Actualizar duración cada minuto
            setInterval(renderTables, 60000);
        });

        // Manejar cambios en el select de mesa
        document.getElementById('tableSelect').addEventListener('change', function() {
            const tableId = this.value;
            if (tableId && !tables[tableId].available) {
                // Si la mesa está ocupada, llenar los campos con la información actual
                document.getElementById('workerName').value = tables[tableId].worker;
                document.getElementById('workDescription').value = tables[tableId].work;
		document.getElementById('Tools').value = tables[tableId].tool;
            } else {
                // Limpiar campos si la mesa está disponible
                document.getElementById('workerName').value = '';
                document.getElementById('workDescription').value = '';
		document.getElementById('Tools').value = '';
            }
        });
    </script>
</body>
</html>

