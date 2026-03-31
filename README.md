Esta es una herramienta de alta precisión diseñada para realizar la "autopsia" financiera que mencionamos. El enfoque es puramente técnico y preventivo.

### Nombre Sugerido: **VIBRAS POSITIVAS HM: SURGICAL FINCHECK**

---

## 1. El Código: Aplicación Web (HTML + Tailwind CSS + JavaScript)

He consolidado la lógica en un solo archivo para que sea fácil de ejecutar. Utiliza el modelo **Z-Score de Altman** y otros indicadores críticos de liquidez.

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Surgical FinCheck - Vibras Positivas HM</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .critical-alert { color: #ff0000; font-weight: 900; font-size: 2.5rem; text-transform: uppercase; border: 4px solid #ff0000; padding: 10px; text-align: center; margin: 20px 0; }
    </style>
</head>
<body class="bg-gray-900 text-gray-100 font-sans p-6">

    <div class="max-w-4xl mx-auto bg-gray-800 p-8 rounded-xl shadow-2xl border border-blue-500">
        <header class="text-center border-b border-gray-700 pb-6 mb-8">
            <h1 class="text-3xl font-bold text-blue-400">SURGICAL FINCHECK</h1>
            <p class="text-sm tracking-widest text-gray-400">APP DESARROLLADA POR VIBRAS POSITIVAS HM - DERECHOS DE AUTOR (3117700431)</p>
        </header>

        <section class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
                <h3 class="text-blue-300 font-semibold mb-4">DATOS DE BALANCE (ESTÁTICOS)</h3>
                <label class="block text-xs mb-1">Activo Corriente ($)</label>
                <input id="activoCorriente" type="number" class="w-full bg-gray-700 border border-gray-600 p-2 rounded mb-3 outline-none focus:border-blue-500">
                
                <label class="block text-xs mb-1">Pasivo Corriente ($)</label>
                <input id="pasivoCorriente" type="number" class="w-full bg-gray-700 border border-gray-600 p-2 rounded mb-3">
                
                <label class="block text-xs mb-1">Activos Totales ($)</label>
                <input id="activosTotales" type="number" class="w-full bg-gray-700 border border-gray-600 p-2 rounded mb-3">
                
                <label class="block text-xs mb-1">Patrimonio Neto ($)</label>
                <input id="patrimonio" type="number" class="w-full bg-gray-700 border border-gray-600 p-2 rounded mb-3">
            </div>

            <div>
                <h3 class="text-blue-300 font-semibold mb-4">DATOS OPERATIVOS (DINÁMICOS)</h3>
                <label class="block text-xs mb-1">Ventas Netas Anuales ($)</label>
                <input id="ventas" type="number" class="w-full bg-gray-700 border border-gray-600 p-2 rounded mb-3">
                
                <label class="block text-xs mb-1">Utilidad Operativa (EBIT) ($)</label>
                <input id="ebit" type="number" class="w-full bg-gray-700 border border-gray-600 p-2 rounded mb-3">
                
                <label class="block text-xs mb-1">Utilidades Retenidas (Acumuladas) ($)</label>
                <input id="utilidadesRetenidas" type="number" class="w-full bg-gray-700 border border-gray-600 p-2 rounded mb-3">
                
                <label class="block text-xs mb-1">Pasivo Total ($)</label>
                <input id="pasivoTotal" type="number" class="w-full bg-gray-700 border border-gray-600 p-2 rounded mb-3">
            </div>
        </section>

        <button onclick="realizarAutopsia()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-4 rounded-lg mt-8 transition duration-300">
            EJECUTAR ANÁLISIS QUIRÚRGICO
        </button>

        <div id="resultadoContenedor" class="mt-10 hidden">
            <h2 class="text-2xl font-bold border-b border-gray-600 mb-4">REPORTE DE DIAGNÓSTICO</h2>
            <div id="analisisDetalle" class="space-y-4"></div>
            <div id="alertaCritica"></div>
            <div id="soluciones" class="mt-6 p-4 bg-gray-900 rounded border-l-4 border-yellow-500"></div>
        </div>
    </div>

    <script>
        function realizarAutopsia() {
            // Captura de datos
            const ac = parseFloat(document.getElementById('activoCorriente').value) || 0;
            const pc = parseFloat(document.getElementById('pasivoCorriente').value) || 0;
            const at = parseFloat(document.getElementById('activosTotales').value) || 0;
            const pat = parseFloat(document.getElementById('patrimonio').value) || 0;
            const v = parseFloat(document.getElementById('ventas').value) || 0;
            const eb = parseFloat(document.getElementById('ebit').value) || 0;
            const ur = parseFloat(document.getElementById('utilidadesRetenidas').value) || 0;
            const pt = parseFloat(document.getElementById('pasivoTotal').value) || 0;

            if(at === 0 || pt === 0) { alert("Los Activos y Pasivos Totales no pueden ser 0."); return; }

            // Cálculos
            const capitalTrabajo = ac - pc;
            const pruebaAcido = ac / pc;
            
            // Altman Z-Score Formula
            const X1 = capitalTrabajo / at;
            const X2 = ur / at;
            const X3 = eb / at;
            const X4 = pat / pt;
            const X5 = v / at;
            const zScore = (1.2 * X1) + (1.4 * X2) + (3.3 * X3) + (0.6 * X4) + (1.0 * X5);

            // Mostrar resultados
            document.getElementById('resultadoContenedor').classList.remove('hidden');
            let detalle = `
                <p><strong>Capital de Trabajo:</strong> $${capitalTrabajo.toLocaleString()}</p>
                <p><strong>Prueba de Ácido:</strong> ${pruebaAcido.toFixed(2)} (Ideal > 1.0)</p>
                <p><strong>Altman Z-Score:</strong> <span class="text-xl font-bold">${zScore.toFixed(2)}</span></p>
            `;
            document.getElementById('analisisDetalle').innerHTML = detalle;

            const alerta = document.getElementById('alertaCritica');
            const solBox = document.getElementById('soluciones');
            
            if (zScore < 1.81) {
                alerta.innerHTML = `<div class="critical-alert">ESTADO CRÍTICO: RIESGO DE QUIEBRA INMINENTE</div>`;
                solBox.innerHTML = `<h4 class="text-yellow-400 font-bold">SOLUCIONES QUIRÚRGICAS:</h4>
                    <ul class="list-disc ml-5 text-sm">
                        <li>Inyección inmediata de capital externo.</li>
                        <li>Liquidación de activos no productivos.</li>
                        <li>Negociación de deuda para extender plazos (reestructuración).</li>
                        <li>Corte radical de gastos operativos no esenciales.</li>
                    </ul>`;
            } else if (zScore >= 1.81 && zScore < 2.99) {
                alerta.innerHTML = `<div class="text-yellow-500 font-bold text-center text-xl p-4 border border-yellow-500 my-4">ZONA GRIS: PRECAUCIÓN OPERATIVA</div>`;
                solBox.innerHTML = `<h4 class="text-yellow-400 font-bold">SOLUCIONES:</h4>
                    <ul class="list-disc ml-5 text-sm">
                        <li>Optimizar el ciclo de cobro a clientes.</li>
                        <li>Mejorar márgenes de contribución.</li>
                    </ul>`;
            } else {
                alerta.innerHTML = `<div class="text-green-500 font-bold text-center text-xl p-4 border border-green-500 my-4">ESTADO SALUDABLE</div>`;
                solBox.innerHTML = `<p class="text-sm">La empresa muestra solidez. Mantener el control de costos.</p>`;
            }
        }
    </script>
</body>
</html>
```

---

## 2. README: Guía de Usuario

### ¿De dónde se sacan los datos?
Para que el análisis sea real, debes extraer estos datos del **Balance General** y del **Estado de Resultados** al cierre del último mes o año:
1.  **ERP / Contabilidad:** Pide un balance de prueba detallado.
2.  **Activo Corriente:** Efectivo + Bancos + Cuentas por cobrar a corto plazo + Inventarios.
3.  **Pasivo Corriente:** Deudas que vencen en menos de 12 meses.
4.  **EBIT:** Es la utilidad antes de impuestos e intereses (se encuentra en el estado de resultados).

### Guía de Significados
* **Prueba de Ácido:** Mide la capacidad de pagar deudas sin vender el inventario. Si es menor a 1, la empresa depende de vender mercancía hoy mismo para no quedar mal.
* **Z-Score de Altman:** Es una combinación de 5 ratios que predicen la bancarrota. Ha demostrado una precisión del **72-80%** en predecir quiebras.
* **Capital de Trabajo:** Es el "pulmón" financiero. Si es negativo, la empresa está operando con dinero de sus proveedores o bancos de forma peligrosa.

---

## 3. Interpretación de Resultados

* **Z < 1.81 (CRÍTICO - ROJO):** La empresa tiene una probabilidad muy alta de entrar en quiebra en menos de 24 meses. Es una emergencia financiera.
* **1.81 < Z < 2.99 (ZONA GRIS):** No hay quiebra inminente, pero hay señales de debilidad. Un mal semestre podría llevarla al colapso.
* **Z > 3.0 (ZONA SEGURA):** Financieramente sana.

### Soluciones Generales:
* **Si falta liquidez:** Factorización de cartera (vender las facturas para tener efectivo ya).
* **Si el Z-Score es bajo:** Evaluar si hay demasiada deuda frente al capital propio (desapalancamiento).
* **Si las ventas son altas pero el EBIT bajo:** Problema de costos operativos. Se requiere un "recorte quirúrgico" de nómina o gastos administrativos.

---
**App desarrollada por Vibras Positivas HM | Derechos de Autor (3117700431)**
