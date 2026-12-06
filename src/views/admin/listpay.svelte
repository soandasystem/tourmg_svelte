<script>
    import { onMount, onDestroy } from "svelte";
    import { DataTable } from "simple-datatables";
    import "simple-datatables/dist/style.css";
    import api from "../../lib/apis.js";
    import { secureStorage } from "../../lib/secureStore";
    import { tenantStore } from "../../stores/tenant";
    import dayjs from "dayjs";
    import Swal from "sweetalert2";
    import {
        formatRut,
        formatCurrency,
        formatDate,
        hasPermissionPrograms,
        createCardRowRenderer,
    } from "../../lib/utils";

    // Props
    export let title = "Informe de Pagos";

    $: idcl = $tenantStore;
    const userData = secureStorage.getItem("_us_") || {};
    const schemaName = userData.schema || "";
    const author = userData.username || "";
    const CompanyId = String(userData.company || "");
    const rol = userData.rol_id || 0;

    // UI state
    let displayMode = "cards"; // "cards" | "table"
    let sales = [];
    let schools = [];
    let selectedVenta = "";
    let coursesList = [];
    let rawPayments = [];
    let loading = false;

    // Estado de tarjetas expandidas (Mantiene paginado y búsqueda intactos)
    const expandedCards = new Map();
    let tableWrapperEl = null;

    // Modal state (usado en modo Tabla)
    let showDetailModal = false;
    let selectedPassengerDetail = null;
    let passengerPayments = [];
    let loadingModal = false;

    // Permisos
    $: canExport = hasPermissionPrograms(rol, "listpay", "VIEW") || true;

    // Mapeo de escuelas para lookup rápido
    $: schoolsMap = schools.reduce((acc, sch) => {
        acc[sch.id] = sch.nombre || sch.name || "";
        return acc;
    }, {});

    function getSchoolName(sale) {
        if (!sale) return "";
        if (sale.establecimiento_nombre) return sale.establecimiento_nombre;
        if (sale.establecimiento?.nombre) return sale.establecimiento.nombre;
        if (schoolsMap[sale.establecimiento_id])
            return schoolsMap[sale.establecimiento_id];
        return "";
    }

    // Datos filtrados y consolidados
    $: processedData = buildProcessedList(
        coursesList,
        rawPayments,
        sales,
        selectedVenta,
    );

    function buildProcessedList(courses, payments, allSales, filterSaleId) {
        let filteredCourses = courses;
        if (filterSaleId) {
            filteredCourses = courses.filter(
                (c) => String(c.sale_id) === String(filterSaleId),
            );
        }

        const paymentsByPassenger = {};
        (payments || []).forEach((p) => {
            const pid = p.passenger_id || p.curso_id || (p.curso && p.curso.id);
            if (pid) {
                if (!paymentsByPassenger[pid]) {
                    paymentsByPassenger[pid] = [];
                }
                paymentsByPassenger[pid].push(p);
            }
        });

        const salesMap = {};
        (allSales || []).forEach((s) => {
            salesMap[s.id] = s;
        });

        return (filteredCourses || []).map((c) => {
            const sale = salesMap[c.sale_id] || {};
            const pList = paymentsByPassenger[c.id] || [];

            const validPayments = pList.filter(
                (p) =>
                    p.transaction_type !== "reverse" && p.status !== "ANULADO",
            );

            const pagado = validPayments.reduce(
                (sum, p) => sum + parseFloat(p.amount || 0),
                0,
            );

            const apagar = parseFloat(
                c.apagar ?? (c.vpagar ? c.vpagar - (c.descto || 0) : 0),
            );
            const saldo = apagar - pagado;

            let lastPayment = null;
            if (validPayments.length > 0) {
                const sorted = [...validPayments].sort((a, b) => {
                    const dateA = new Date(
                        a.payment_date || a.created_at || 0,
                    ).getTime();
                    const dateB = new Date(
                        b.payment_date || b.created_at || 0,
                    ).getTime();
                    return dateB - dateA || b.id - a.id;
                });
                lastPayment = sorted[0];
            }

            const schoolName = getSchoolName(sale) || c.colegio || "";
            const cursoNombre = (
                sale.curso
                    ? `${sale.curso} - ${sale.idcurso || ""}`
                    : c.curso || ""
            ).trim();

            return {
                id: c.id,
                passenger_id: c.id,
                sale_id: c.sale_id,
                colegio: schoolName,
                curso: cursoNombre,
                rut_apoderado: c.rutapod || c.rutapoderado || "",
                nombre_apoderado: c.nombreapod || c.nombreapoderado || "",
                nombre_alumno: c.nombrealumno || "",
                rut_alumno: c.rutalumno || "",
                apagar: apagar,
                pagado: pagado,
                saldo: saldo,
                last_payment_num: lastPayment
                    ? lastPayment.voucher || lastPayment.id || ""
                    : "",
                last_payment_date:
                    lastPayment && lastPayment.payment_date
                        ? lastPayment.payment_date
                        : "",
                last_payment_amount: lastPayment
                    ? parseFloat(lastPayment.amount || 0)
                    : 0,
                all_payments: pList,
            };
        });
    }

    // Datatable format compatible con el resto del proyecto
    $: dtData = processedData.map((row) => {
        const btnIngresos = `
            <div class="action-buttons-mini justify-content-center">
                <button
                    type="button"
                    class="btn-detail-toggle"
                    data-action="view-payment-detail"
                    data-passenger-id="${row.passenger_id}"
                    data-sale-id="${row.sale_id || ""}"
                    title="Ver Ingresos"
                >
                    <i class="fa fa-eye dt-table-only-icon" style="pointer-events: none"></i>
                    <span class="dt-card-only-label" style="pointer-events: none">
                        <i class="fa fa-credit-card"></i>
                        <span class="btn-detail-text">Pagos</span>
                        <i class="fa fa-chevron-down btn-detail-chevron"></i>
                    </span>
                </button>
            </div>
        `;

        const formattedApagar = formatCurrency(row.apagar);
        const formattedPagado = `<span class="badge bg-success-soft text-success">${formatCurrency(row.pagado)}</span>`;
        const formattedSaldo =
            row.saldo > 0
                ? `<span class="badge bg-danger-soft text-danger">${formatCurrency(row.saldo)}</span>`
                : `<span class="badge bg-success-soft text-success">${formatCurrency(0)}</span>`;
        const formattedUltMonto =
            row.last_payment_amount > 0
                ? formatCurrency(row.last_payment_amount)
                : "-";
        const formattedUltFecha = row.last_payment_date
            ? dayjs(row.last_payment_date).format("DD/MM/YYYY")
            : "-";

        return [
            btnIngresos,
            row.colegio || "-",
            row.curso || "-",
            formatRut(row.rut_apoderado) || "-",
            row.nombre_apoderado || "-",
            row.nombre_alumno || "-",
            formattedApagar,
            formattedPagado,
            formattedSaldo,
            String(row.last_payment_num || "-"),
            formattedUltFecha,
            formattedUltMonto,
            String(row.sale_id || "-"),
            formatRut(row.rut_alumno) || "-",
            row.passenger_id,
        ];
    });

    let dataTableInstance = null;

    const dtHeadings = [
        "Ingresos",
        "Colegio",
        "Curso",
        "Rut Apoderado",
        "Nombre Apoderado",
        "Nombre Alumno",
        "Apagar",
        "Pagado",
        "Saldo",
        "Nro Utl. pago",
        "Fec Utl. pago",
        "Monto Utl. pago",
        "Nro Vta",
        "rut al",
        "pasajero",
    ];

    const baseCardRowRenderer = createCardRowRenderer(
        dtHeadings,
        [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11],
    );

    function getCellText(cell) {
        if (!cell) return "";
        if (cell.text !== undefined && cell.text !== null) return String(cell.text);
        if (cell.data !== undefined && cell.data !== null) return String(cell.data);
        return "";
    }

    function initDataTable(node, dataConfig) {
        if (dataTableInstance) dataTableInstance.destroy();
        dataTableInstance = new DataTable(node, {
            searchable: true,
            sortable: true,
            fixedColumns: false,
            perPage: 10,
            labels: {
                placeholder: "Buscar pagos...",
                perPage: "por página",
                noRows: "No se encontraron registros de pagos",
                info: "Mostrando {start} a {end} de {rows} registros",
                noResults: "No se encontraron registros",
            },
            columns: [{ select: [12, 13, 14], hidden: true }],
            data: {
                headings: dtHeadings,
                data: dataConfig,
            },
            rowRender: (row, tr, index) => {
                const rendered = baseCardRowRenderer(row, tr, index);
                const pid = getCellText(row?.cells?.[14]).trim();
                const sid = getCellText(row?.cells?.[12]).trim();
                rendered.attributes = {
                    ...(rendered.attributes || {}),
                    "data-passenger-id": pid,
                    "data-sale-id": sid,
                };
                return rendered;
            },
        });

        if (dataTableInstance.wrapperDOM) {
            dataTableInstance.wrapperDOM.style.fontSize = "12px";
        }

        const handleSync = () => syncExpandedRowsInDOM();
        dataTableInstance.on("datatable.init", handleSync);
        dataTableInstance.on("datatable.update", handleSync);

        return {
            destroy() {
                if (dataTableInstance) {
                    dataTableInstance.destroy();
                    dataTableInstance = null;
                }
            },
        };
    }

    // ──── API Calls ────
    async function loadSales() {
        try {
            const [salesRes, schoolsRes] = await Promise.all([
                api.getData(
                    "sale/informe",
                    "",
                    "company_id=" + CompanyId,
                    "",
                    schemaName,
                ),
                api.getData(
                    "school",
                    "",
                    "company_id=" + CompanyId,
                    "",
                    schemaName,
                ),
            ]);

            if (salesRes.status === "success") {
                sales = Array.isArray(salesRes.data) ? salesRes.data : [];
            }
            if (schoolsRes.status === "success") {
                schools = Array.isArray(schoolsRes.data) ? schoolsRes.data : [];
            }
        } catch (e) {
            console.error("Error cargando ventas/colegios", e);
        }
    }

    async function loadData() {
        loading = true;
        expandedCards.clear();
        try {
            const [coursesRes, paymentsRes] = await Promise.all([
                api.getData(
                    "curso",
                    "",
                    "company_id=" + CompanyId,
                    "",
                    schemaName,
                ),
                api.getData(
                    "payment",
                    "",
                    "company_id=" + CompanyId,
                    "",
                    schemaName,
                ),
            ]);

            if (coursesRes.status === "success") {
                coursesList = Array.isArray(coursesRes.data)
                    ? coursesRes.data
                    : [];
            } else {
                coursesList = [];
            }

            if (paymentsRes.status === "success") {
                rawPayments = Array.isArray(paymentsRes.data)
                    ? paymentsRes.data
                    : [];
            } else {
                rawPayments = [];
            }
        } catch (e) {
            console.error("Error cargando lista de pagos:", e);
            Swal.fire(
                "Error",
                "Ocurrió un error al cargar la información de pagos.",
                "error",
            );
        } finally {
            loading = false;
        }
    }

    function escapeHtml(value) {
        return String(value ?? "")
            .replace(/&/g, "&amp;")
            .replace(/</g, "&lt;")
            .replace(/>/g, "&gt;")
            .replace(/"/g, "&quot;")
            .replace(/'/g, "&#39;");
    }

    async function fetchPassengerPaidPayments(passengerId, saleId, pass) {
        try {
            let queryParts = [
                `passenger_id=${passengerId}`,
                `company_id=${CompanyId}`,
            ];
            if (saleId || pass?.sale_id) {
                queryParts.push(`sale_id=${saleId || pass.sale_id}`);
            }

            const res = await api.getData(
                "payment",
                "",
                queryParts.join("&"),
                "",
                schemaName,
            );
            let allRows = [];
            if (res.status === "success" && Array.isArray(res.data)) {
                allRows = res.data;
            } else if (pass?.all_payments && Array.isArray(pass.all_payments)) {
                allRows = pass.all_payments;
            }

            return allRows.filter((p) => {
                const stateVal = (p.state || p.status || "")
                    .toString()
                    .trim()
                    .toLowerCase();
                return (
                    stateVal === "pagado" ||
                    p.state === "Pagado" ||
                    p.status === "Pagado"
                );
            });
        } catch (e) {
            console.error("Error al obtener detalle de pagos del pasajero:", e);
            return (pass?.all_payments || []).filter((p) => {
                const stateVal = (p.state || p.status || "")
                    .toString()
                    .trim()
                    .toLowerCase();
                return (
                    stateVal === "pagado" ||
                    p.state === "Pagado" ||
                    p.status === "Pagado"
                );
            });
        }
    }

    function buildExpandedDetailHtml(pass, state) {
        const rutAlumno = formatRut(pass?.rut_alumno) || "-";
        const saleIdText = pass?.sale_id ? `#${escapeHtml(pass.sale_id)}` : "-";
        const count = Array.isArray(state?.payments) ? state.payments.length : 0;

        let bodyHtml = "";
        if (state?.loading) {
            bodyHtml = `
                <div class="card-detail-loading">
                    <span class="spinner-border spinner-border-sm text-primary" role="status"></span>
                    <span>Cargando pagos...</span>
                </div>
            `;
        } else if (count === 0) {
            bodyHtml = `
                <div class="card-detail-empty">
                    <i class="fa fa-info-circle"></i>
                    <span>No se registran ingresos con estado <strong>Pagado</strong> para este pasajero.</span>
                </div>
            `;
        } else {
            const rowsHtml = state.payments
                .map((pay, idx) => {
                    const payDate = pay.payment_date
                        ? dayjs(pay.payment_date).format("DD/MM/YYYY")
                        : pay.created_at
                          ? dayjs(pay.created_at).format("DD/MM/YYYY")
                          : "-";
                    const comp = pay.identifier
                        ? `#${escapeHtml(pay.identifier)}`
                        : "-";
                    const method = escapeHtml(
                        pay.payment_method ||
                            pay.forma_pago ||
                            "Efectivo / Transferencia",
                    );
                    const amount = formatCurrency(pay.amount);
                    const statusText = escapeHtml(
                        pay.state || pay.status || "Pagado",
                    );
                    const obs = escapeHtml(
                        pay.notes || pay.description || "-",
                    );

                    return `
                        <tr>
                            <td>${idx + 1}</td>
                            <td>${payDate}</td>
                            <td><span class="detail-comp-pill">${comp}</span></td>
                            <td>${method}</td>
                            <td class="fw-bold text-success">${amount}</td>
                            <td>
                                <span class="badge bg-success-soft text-success">
                                    <i class="fa fa-check me-1"></i>${statusText}
                                </span>
                            </td>
                            <td class="text-muted">${obs}</td>
                        </tr>
                    `;
                })
                .join("");

            const totalIngresos = formatCurrency(
                state.payments.reduce(
                    (sum, p) => sum + parseFloat(p.amount || 0),
                    0,
                ),
            );

            bodyHtml = `
                <div class="table-responsive detail-inner-table-wrap">
                    <table class="table table-sm align-middle mb-0 detail-inner-table">
                        <thead>
                            <tr>
                                <th>#</th>
                                <th>Fecha</th>
                                <th>Nro Comp</th>
                                <th>Forma de Pago</th>
                                <th>Monto</th>
                                <th>Estado</th>
                                <th>Observación</th>
                            </tr>
                        </thead>
                        <tbody>${rowsHtml}</tbody>
                        <tfoot>
                            <tr>
                                <td colspan="4" class="text-end fw-bold">Total Ingresos:</td>
                                <td class="fw-bold text-success">${totalIngresos}</td>
                                <td colspan="2"></td>
                            </tr>
                        </tfoot>
                    </table>
                </div>
            `;
        }

        return `
            <div class="card-detail-drawer">
                <div class="card-detail-header">
                    <div class="card-detail-title">
                        <i class="fa fa-list-alt text-primary"></i>
                        <span>Detalle de Ingresos</span>
                        ${
                            !state?.loading
                                ? `<span class="detail-count-pill">${count} ${count === 1 ? "pago" : "pagos"}</span>`
                                : ""
                        }
                    </div>
                    <div class="card-detail-meta-chips">
                        <span class="detail-meta-chip"><strong>Venta:</strong> ${saleIdText}</span>
                        <span class="detail-meta-chip"><strong>RUT Alumno:</strong> ${escapeHtml(rutAlumno)}</span>
                    </div>
                </div>
                ${bodyHtml}
            </div>
        `;
    }

    function applyRowExpansionDOM(tr, pid, state) {
        if (!tr) return;
        const btn = tr.querySelector('button[data-action="view-payment-detail"]');
        const isOpen = Boolean(state?.open);

        tr.classList.toggle("is-expanded", isOpen);
        if (btn) {
            btn.classList.toggle("is-open", isOpen);
            const textEl = btn.querySelector(".btn-detail-text");
            const chevEl = btn.querySelector(".btn-detail-chevron");
            if (textEl) textEl.textContent = isOpen ? "Ocultar" : "Pagos";
            if (chevEl) {
                chevEl.className = `fa ${isOpen ? "fa-chevron-up" : "fa-chevron-down"} btn-detail-chevron`;
            }
        }

        let detailTd = tr.querySelector("td.dt-card-detail-cell");
        if (isOpen) {
            const pass = processedData.find(
                (p) =>
                    String(p.passenger_id) === String(pid) ||
                    String(p.id) === String(pid),
            );
            if (!detailTd) {
                detailTd = document.createElement("td");
                detailTd.className = "dt-card-detail-cell";
                detailTd.setAttribute("colspan", "12");
                tr.appendChild(detailTd);
            }
            detailTd.innerHTML = buildExpandedDetailHtml(pass, state);
        } else if (detailTd) {
            detailTd.remove();
        }
    }

    function syncExpandedRowsInDOM() {
        if (!tableWrapperEl || displayMode !== "cards") return;
        const rows = tableWrapperEl.querySelectorAll("tbody tr.dt-card-row");
        rows.forEach((tr) => {
            const pid = tr.getAttribute("data-passenger-id");
            if (!pid) return;
            const state = expandedCards.get(String(pid));
            applyRowExpansionDOM(tr, pid, state);
        });
    }

    async function toggleCardDetail(passengerId, saleId, trEl) {
        const pid = String(passengerId);
        const current = expandedCards.get(pid);

        if (current?.open) {
            expandedCards.set(pid, { ...current, open: false });
            applyRowExpansionDOM(trEl, pid, expandedCards.get(pid));
            return;
        }

        const pass = processedData.find(
            (p) =>
                String(p.passenger_id) === pid || String(p.id) === pid,
        );
        if (!pass) return;

        const loadingState = { open: true, loading: true, payments: [] };
        expandedCards.set(pid, loadingState);
        applyRowExpansionDOM(trEl, pid, loadingState);

        const payments = await fetchPassengerPaidPayments(pid, saleId, pass);
        const latest = expandedCards.get(pid);
        if (latest && latest.open) {
            const loadedState = { open: true, loading: false, payments };
            expandedCards.set(pid, loadedState);
            const currentTr =
                tableWrapperEl?.querySelector(
                    `tbody tr.dt-card-row[data-passenger-id="${CSS.escape(pid)}"]`,
                ) || trEl;
            applyRowExpansionDOM(currentTr, pid, loadedState);
        }
    }

    // Modal de Detalle de Pagos (para modo Tabla)
    async function handleViewDetail(event) {
        const detail = event.detail || {};
        const passengerId = detail.passenger_id || detail.id;
        const saleId = detail.sale_id;

        const pass = processedData.find(
            (p) =>
                String(p.passenger_id) === String(passengerId) ||
                String(p.id) === String(passengerId),
        );

        if (!pass) return;

        selectedPassengerDetail = pass;
        showDetailModal = true;
        loadingModal = true;
        passengerPayments = [];

        passengerPayments = await fetchPassengerPaidPayments(
            passengerId,
            saleId,
            pass,
        );
        loadingModal = false;
    }

    function handleTableActionClick(e) {
        const btn = e.target.closest('button[data-action="view-payment-detail"]');
        if (!btn) return;
        const passengerId = btn.getAttribute("data-passenger-id");
        const saleId = btn.getAttribute("data-sale-id");
        if (!passengerId) return;

        if (displayMode === "cards") {
            const tr = btn.closest("tr.dt-card-row");
            toggleCardDetail(passengerId, saleId, tr);
        } else {
            handleViewDetail({
                detail: {
                    passenger_id: passengerId,
                    sale_id: saleId,
                    id: passengerId,
                },
            });
        }
    }

    function closeDetailModal() {
        showDetailModal = false;
        selectedPassengerDetail = null;
        passengerPayments = [];
    }

    function exportToExcel() {
        if (processedData.length === 0) {
            Swal.fire("Atención", "No hay datos para exportar.", "info");
            return;
        }

        const headers = [
            "Colegio",
            "Curso",
            "Rut Apoderado",
            "Nombre Apoderado",
            "Nombre Alumno",
            "A Pagar",
            "Pagado",
            "Saldo",
            "Nro Utl. Pago",
            "Fec Utl. Pago",
            "Monto Utl. Pago",
            "Nro Vta",
            "Rut Alumno",
        ];

        const rows = processedData.map((row) => [
            `"${(row.colegio || "").replace(/"/g, '""')}"`,
            `"${(row.curso || "").replace(/"/g, '""')}"`,
            `"${row.rut_apoderado || ""}"`,
            `"${(row.nombre_apoderado || "").replace(/"/g, '""')}"`,
            `"${(row.nombre_alumno || "").replace(/"/g, '""')}"`,
            row.apagar || 0,
            row.pagado || 0,
            row.saldo || 0,
            `"${row.last_payment_num || ""}"`,
            `"${row.last_payment_date ? dayjs(row.last_payment_date).format("YYYY-MM-DD") : ""}"`,
            row.last_payment_amount || 0,
            `"${row.sale_id || ""}"`,
            `"${row.rut_alumno || ""}"`,
        ]);

        const csvContent =
            "\uFEFF" +
            [headers.join(";"), ...rows.map((e) => e.join(";"))].join("\r\n");
        const blob = new Blob([csvContent], {
            type: "text/csv;charset=utf-8;",
        });
        const url = URL.createObjectURL(blob);
        const link = document.createElement("a");
        link.setAttribute("href", url);
        link.setAttribute(
            "download",
            `informe_pagos_${selectedVenta ? "venta_" + selectedVenta + "_" : ""}${dayjs().format("YYYYMMDD_HHmmss")}.csv`,
        );
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
        URL.revokeObjectURL(url);
    }

    onMount(async () => {
        await loadSales();
        await loadData();
        document.addEventListener("view-payment-detail", handleViewDetail);
    });

    onDestroy(() => {
        document.removeEventListener("view-payment-detail", handleViewDetail);
        if (dataTableInstance) dataTableInstance.destroy();
    });
</script>

<div class="page-wrapper">
    <div class="card main-card shadow-sm border-0 mb-4">
        <!-- Header -->
        <div class="card-header-flex p-4">
            <div class="title-group">
                <div class="title-with-icon">
                    <i class="fa fa-credit-card icon-main text-primary"></i>
                    <h2 class="m-0">{title}</h2>
                </div>
                <p class="subtitle mt-1 mb-0">
                    Administra y visualiza el informe consolidado de pagos de
                    pasajeros.
                </p>
            </div>
            <div class="header-actions-group">
                <div class="view-switch" role="group" aria-label="Modo de vista">
                    <button
                        type="button"
                        class="view-switch-btn {displayMode === 'cards' ? 'active' : ''}"
                        on:click={() => {
                            displayMode = "cards";
                            setTimeout(syncExpandedRowsInDOM, 0);
                        }}
                        title="Vista en tarjetas"
                    >
                        <i class="fa fa-th-large"></i> Tarjetas
                    </button>
                    <button
                        type="button"
                        class="view-switch-btn {displayMode === 'table' ? 'active' : ''}"
                        on:click={() => (displayMode = "table")}
                        title="Vista en tabla"
                    >
                        <i class="fa fa-table"></i> Tabla
                    </button>
                </div>
                {#if canExport}
                    <button
                        type="button"
                        class="btn-new"
                        id="export-report"
                        on:click={exportToExcel}
                        disabled={loading || processedData.length === 0}
                        style="background-color: #1cc88a; border-color: #17a673;"
                    >
                        <i class="fa fa-file-excel-o"></i> Exportar Informe
                    </button>
                {/if}
            </div>
        </div>

        <!-- Filtros inline -->
        <div class="card-body px-4 pt-0 pb-1">
            <div class="section-title mb-2">Filtro de Ventas</div>
            <div class="row g-2 align-items-end mb-2">
                <div class="col-md-5 col-sm-6 col-xs-12">
                    <div class="form-group-custom">
                        <label for="ventas">Ventas</label>
                        <select
                            id="ventas"
                            name="ventas"
                            class="form-select-custom"
                            bind:value={selectedVenta}
                        >
                            <option value="">Todas</option>
                            {#each sales as sale}
                                <option value={sale.id}>
                                    {getSchoolName(sale)} - {sale.curso} - {sale.idcurso}
                                </option>
                            {/each}
                        </select>
                    </div>
                </div>
            </div>
            <hr class="mt-2 mb-1" style="border-top: 1px solid #e3e6f0; opacity: 0.8;" />
        </div>

        <!-- Grilla Datatable (Tarjetas expandibles o Tabla) -->
        <!-- svelte-ignore a11y_click_events_have_key_events -->
        <!-- svelte-ignore a11y_no_static_element_interactions -->
        <div
            bind:this={tableWrapperEl}
            on:click={handleTableActionClick}
            class="table-container dt-saas-table px-4 pb-3 pt-0 {displayMode === 'cards' ? 'dt-cards-mode' : 'overflow-auto'}"
        >
            {#key dtData}
                <table
                    use:initDataTable={dtData}
                    class="table table-hover w-100"
                ></table>
            {/key}
        </div>
    </div>
</div>

<!-- Modal Detalle de Pagos -->
{#if showDetailModal}
    <!-- svelte-ignore a11y_click_events_have_key_events -->
    <!-- svelte-ignore a11y_no_static_element_interactions -->
    <div class="modal-backdrop fade show" on:click={closeDetailModal}></div>
    <div
        class="modal fade show d-block"
        id="modal-compact-view"
        tabindex="-1"
        role="dialog"
    >
        <div
            class="modal-dialog modal-lg modal-dialog-centered"
            role="document"
        >
            <div class="modal-content border-0 shadow">
                <div class="modal-header bg-primary text-white border-0">
                    <h5
                        class="modal-title m-0 fw-bold d-flex align-items-center gap-2"
                    >
                        <i class="fa fa-list-alt"></i> Detalle de Pagos
                    </h5>
                    <button
                        type="button"
                        class="btn-close-custom"
                        on:click={closeDetailModal}
                        aria-label="Close"
                    >
                        &times;
                    </button>
                </div>

                <div class="modal-body p-4">
                    {#if selectedPassengerDetail}
                        <div class="passenger-summary-box mb-4 p-3 rounded">
                            <div class="row g-2">
                                <div class="col-md-6">
                                    <p class="mb-1">
                                        <strong>Alumno:</strong>
                                        {selectedPassengerDetail.nombre_alumno}
                                    </p>
                                    <p class="mb-1">
                                        <strong>Apoderado:</strong>
                                        {selectedPassengerDetail.nombre_apoderado}
                                    </p>
                                    <p class="mb-0">
                                        <strong>Colegio:</strong>
                                        {selectedPassengerDetail.colegio}
                                    </p>
                                    <p class="mb-0">
                                        <strong>Curso:</strong>
                                        {selectedPassengerDetail.curso}
                                    </p>
                                </div>
                                <div class="col-md-6 text-md-end">
                                    <p class="mb-1">
                                        <strong>Total a Pagar:</strong>
                                        {formatCurrency(
                                            selectedPassengerDetail.apagar,
                                        )}
                                    </p>
                                    <p class="mb-1 text-success">
                                        <strong>Total Pagado:</strong>
                                        {formatCurrency(
                                            selectedPassengerDetail.pagado,
                                        )}
                                    </p>
                                    <p class="mb-0 text-danger">
                                        <strong>Saldo Pendiente:</strong>
                                        {formatCurrency(
                                            selectedPassengerDetail.saldo,
                                        )}
                                    </p>
                                </div>
                            </div>
                        </div>

                        <div class="section-title mb-3">Ingresos</div>

                        {#if loadingModal}
                            <div class="text-center py-4">
                                <div
                                    class="spinner-border spinner-border-sm text-primary"
                                    role="status"
                                ></div>
                                <p class="text-muted mt-2 small">
                                    Cargando pagos...
                                </p>
                            </div>
                        {:else if passengerPayments.length === 0}
                            <div
                                class="alert alert-info text-center py-3 mb-0"
                                role="alert"
                            >
                                No se registran ingresos con estado <strong
                                    >Pagado</strong
                                > para este pasajero.
                            </div>
                        {:else}
                            <div class="table-responsive">
                                <table
                                    class="table table-sm table-hover align-middle mb-0"
                                >
                                    <thead class="table-light">
                                        <tr>
                                            <th>#</th>
                                            <th>Fecha</th>
                                            <th>Nro Comp</th>
                                            <th>Forma de Pago</th>
                                            <th>Monto</th>
                                            <th>Estado</th>
                                            <th>Observación</th>
                                        </tr>
                                    </thead>
                                    <tbody>
                                        {#each passengerPayments as pay, idx}
                                            <tr>
                                                <td>{idx + 1}</td>
                                                <td
                                                    >{pay.payment_date
                                                        ? dayjs(
                                                              pay.payment_date,
                                                          ).format("DD/MM/YYYY")
                                                        : pay.created_at
                                                          ? dayjs(
                                                                pay.created_at,
                                                            ).format(
                                                                "DD/MM/YYYY",
                                                            )
                                                          : "-"}</td
                                                >
                                                <td>
                                                    #{pay.identifier}
                                                </td>
                                                <td
                                                    >{pay.payment_method ||
                                                        pay.forma_pago ||
                                                        "Efectivo / Transferencia"}</td
                                                >
                                                <td
                                                    class="fw-bold text-success"
                                                >
                                                    {formatCurrency(pay.amount)}
                                                </td>
                                                <td>
                                                    <span
                                                        class="badge bg-success-soft text-success"
                                                    >
                                                        <i
                                                            class="fa fa-check me-1"
                                                        ></i>
                                                        {pay.state ||
                                                            pay.status ||
                                                            "Pagado"}
                                                    </span>
                                                </td>
                                                <td class="text-muted small"
                                                    >{pay.notes ||
                                                        pay.description ||
                                                        "-"}</td
                                                >
                                            </tr>
                                        {/each}
                                    </tbody>
                                    <tfoot class="table-light">
                                        <tr>
                                            <td
                                                colspan="5"
                                                class="text-end fw-bold"
                                                >Total Ingresos:</td
                                            >
                                            <td class="fw-bold text-success">
                                                {formatCurrency(
                                                    passengerPayments.reduce(
                                                        (sum, p) =>
                                                            sum +
                                                            parseFloat(
                                                                p.amount || 0,
                                                            ),
                                                        0,
                                                    ),
                                                )}
                                            </td>
                                            <td colspan="2"></td>
                                        </tr>
                                    </tfoot>
                                </table>
                            </div>
                        {/if}
                    {/if}
                </div>

                <div
                    class="modal-footer border-0 justify-content-end p-3 bg-light"
                >
                    <button
                        type="button"
                        class="btn-cancel-modal"
                        on:click={closeDetailModal}
                    >
                        Cerrar
                    </button>
                </div>
            </div>
        </div>
    </div>
{/if}

<style>
    .page-wrapper {
        padding: 20px;
        background-color: #f8f9fc;
        min-height: calc(100vh - 70px);
        font-size: 13px;
    }
    .main-card {
        background: white;
        border-radius: 12px;
        overflow: hidden;
    }
    .card-header-flex {
        display: flex;
        justify-content: space-between;
        align-items: center;
        background-color: white;
    }
    .title-with-icon {
        display: flex;
        align-items: center;
        gap: 12px;
    }
    .icon-main {
        font-size: 22px;
    }
    .title-with-icon h2 {
        font-size: 19px;
        font-weight: 700;
        color: #2d3748;
    }
    .subtitle {
        color: #718096;
        font-size: 12.5px;
    }

    .page-wrapper .view-switch-btn {
        font-size: 12px;
        padding: 5px 10px;
    }

    .section-title {
        font-size: 11.5px;
        font-weight: 700;
        text-transform: uppercase;
        color: #4e73df;
        letter-spacing: 0.5px;
        border-left: 3px solid #4e73df;
        padding-left: 10px;
        display: flex;
        align-items: center;
        margin-bottom: 8px !important;
    }

    .page-wrapper .form-group-custom {
        display: flex;
        flex-direction: column;
        gap: 4px;
        margin-bottom: 0 !important;
    }
    .page-wrapper .form-group-custom label {
        font-weight: 600;
        font-size: 12px !important;
        color: #4a5568;
    }
    .page-wrapper .form-select-custom {
        border: 1px solid #d1d3e2;
        border-radius: 8px !important;
        padding: 5px 10px !important;
        font-size: 12.5px !important;
        transition:
            border-color 0.2s,
            box-shadow 0.2s;
        width: 100%;
        height: 34px;
        background-color: #fff !important;
        color: #1e293b !important;
        color-scheme: light;
    }
    .page-wrapper .form-select-custom:focus {
        border-color: #bac8f3;
        outline: 0;
        box-shadow: 0 0 0 0.2rem rgba(78, 115, 223, 0.25);
    }

    .btn-new {
        background-color: #4e73df;
        color: white;
        border: none;
        padding: 7px 14px;
        border-radius: 8px;
        font-size: 12.5px;
        font-weight: 600;
        display: flex;
        align-items: center;
        gap: 6px;
        cursor: pointer;
        transition: all 0.2s;
    }
    .btn-new:hover {
        background-color: #2e59d9;
        transform: translateY(-1px);
        box-shadow: 0 4px 12px rgba(78, 115, 223, 0.2);
    }

    /* Table Styles */
    .dt-saas-table :global(.datatable-wrapper) {
        font-family: inherit;
        font-size: 12px;
    }
    .dt-saas-table :global(.datatable-top) {
        padding: 4px 2px 10px;
    }
    .dt-saas-table :global(.datatable-dropdown label),
    .dt-saas-table :global(.datatable-info) {
        font-size: 12px;
    }
    .dt-saas-table :global(.datatable-input),
    .dt-saas-table :global(.datatable-selector) {
        font-size: 12px;
        padding: 5px 10px !important;
    }
    .dt-saas-table :global(.datatable-pagination a),
    .dt-saas-table :global(.datatable-pagination button) {
        font-size: 11.5px;
        padding: 4px 9px !important;
    }
    .dt-saas-table:not(.dt-cards-mode) :global(.datatable-table thead th) {
        border-bottom: 2px solid #edf2f7 !important;
        background: #f8f9fc !important;
        padding: 9px 10px !important;
        font-size: 11px !important;
        text-transform: uppercase;
        letter-spacing: 0.4px;
        white-space: nowrap;
    }
    .dt-saas-table:not(.dt-cards-mode) :global(.datatable-table tbody td) {
        padding: 8px 10px !important;
        font-size: 12px !important;
        vertical-align: middle;
    }
    :global(.action-buttons-mini) {
        display: flex;
        gap: 6px;
    }
    :global(.btn-mini-custom) {
        width: 30px;
        height: 30px;
        border-radius: 6px;
        display: flex;
        align-items: center;
        justify-content: center;
        border: 1px solid #e3e6f0;
        background: white;
        cursor: pointer;
        transition: all 0.2s;
        color: #4e73df;
    }
    :global(.btn-mini-custom:hover) {
        background: #f8f9fc;
        transform: translateY(-1px);
    }
    :global(.btn-mini-custom.info) {
        color: #36b9cc;
    }
    :global(.btn-mini-custom.info:hover) {
        background: #36b9cc;
        color: white;
        border-color: #36b9cc;
    }

    /* Badges */
    :global(.badge) {
        padding: 3px 7px;
        border-radius: 4px;
        font-weight: 600;
        font-size: 11px;
        display: inline-flex;
        align-items: center;
        line-height: 1.2;
    }
    :global(.bg-success-soft) {
        background-color: rgba(28, 200, 138, 0.15) !important;
        color: #1cc88a !important;
    }
    :global(.bg-danger-soft) {
        background-color: rgba(231, 74, 59, 0.15) !important;
        color: #e74a3b !important;
    }

    /* Modal Styles */
    .modal-backdrop {
        position: fixed;
        top: 0;
        left: 0;
        width: 100vw;
        height: 100vh;
        background-color: rgba(0, 0, 0, 0.5);
        z-index: 1040;
    }
    .modal {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        z-index: 1050;
        overflow-x: hidden;
        overflow-y: auto;
        outline: 0;
    }
    .modal-dialog {
        margin: 1.75rem auto;
    }
    .modal-content {
        border-radius: 12px;
        overflow: hidden;
    }
    .modal-title {
        font-size: 15px;
    }
    .btn-close-custom {
        background: transparent;
        border: none;
        color: white;
        font-size: 1.5rem;
        line-height: 1;
        opacity: 0.8;
        cursor: pointer;
        padding: 0;
    }
    .btn-close-custom:hover {
        opacity: 1;
    }
    .btn-cancel-modal {
        background: #6c757d;
        color: white;
        border: 1px solid #6c757d;
        padding: 6px 16px;
        border-radius: 6px;
        font-weight: 600;
        font-size: 12.5px;
        cursor: pointer;
        transition: all 0.2s;
    }
    .btn-cancel-modal:hover {
        background: #5a6268;
    }
    .passenger-summary-box {
        background-color: #f8f9fc;
        border: 1px solid #e3e6f0;
        font-size: 12px;
    }
    #modal-compact-view .table th {
        font-size: 11px;
        text-transform: uppercase;
        letter-spacing: 0.03em;
    }
    #modal-compact-view .table td {
        font-size: 12px;
    }

    /* ==================== BOTÓN VER PAGOS (TABLA / TARJETA) ==================== */
    :global(.btn-detail-toggle) {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        gap: 5px;
        height: 28px;
        padding: 0 9px;
        border-radius: 7px;
        border: 1px solid #dbeafe;
        background: #eff6ff;
        color: #2563eb;
        font-size: 11.5px;
        font-weight: 600;
        cursor: pointer;
        transition: all 0.18s ease;
        white-space: nowrap;
    }
    :global(.btn-detail-toggle:hover) {
        background: #2563eb;
        color: #ffffff;
        border-color: #2563eb;
    }
    :global(.btn-detail-toggle.is-open) {
        background: #1e40af;
        color: #ffffff;
        border-color: #1e40af;
    }
    .dt-saas-table:not(.dt-cards-mode) :global(.dt-card-only-label) {
        display: none;
    }
    .dt-cards-mode :global(.dt-table-only-icon) {
        display: none;
    }
    .dt-cards-mode :global(.dt-card-only-label) {
        display: inline-flex;
        align-items: center;
        gap: 5px;
    }
    .dt-saas-table:not(.dt-cards-mode) :global(.dt-card-detail-cell) {
        display: none !important;
    }

    /* ==================== TARJETAS HORIZONTALES LISTPAY ==================== */
    .dt-cards-mode :global(.datatable-table tbody tr.dt-card-row) {
        grid-template-columns:
            minmax(0, 1.8fr)
            minmax(0, 1.4fr)
            minmax(0, 1.1fr)
            minmax(0, 0.9fr)
            minmax(0, 0.9fr)
            minmax(0, 0.9fr)
            max-content;
        grid-template-rows: auto auto;
        gap: 8px 14px;
        padding: 12px 16px;
    }
    .dt-cards-mode :global(.datatable-table tbody tr.dt-card-row.is-expanded) {
        border-color: #93c5fd !important;
        box-shadow: 0 10px 26px rgba(37, 99, 235, 0.09);
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-card-labeled::before) {
        font-size: 10px;
        letter-spacing: 0.04em;
    }

    /* Fila 1 de la tarjeta: Alumno, Colegio, Curso, A Pagar, Pagado, Saldo, Botón */
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-5) {
        grid-column: 1;
        grid-row: 1;
        font-size: 13px;
        font-weight: 700;
        color: #1e293b;
        line-height: 1.25;
        overflow-wrap: anywhere;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-1) {
        grid-column: 2;
        grid-row: 1;
        font-size: 12px;
        font-weight: 600;
        color: #334155;
        line-height: 1.25;
        overflow-wrap: anywhere;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-2) {
        grid-column: 3;
        grid-row: 1;
        font-size: 12px;
        color: #475569;
        font-weight: 500;
        line-height: 1.25;
        overflow-wrap: anywhere;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-6) {
        grid-column: 4;
        grid-row: 1;
        font-size: 12.5px;
        font-weight: 700;
        color: #1e293b;
        line-height: 1.25;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-7) {
        grid-column: 5;
        grid-row: 1;
        align-items: flex-start;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-8) {
        grid-column: 6;
        grid-row: 1;
        align-items: flex-start;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-0) {
        grid-column: 7;
        grid-row: 1;
        min-width: max-content !important;
        align-items: flex-end;
        justify-content: center;
    }

    /* Fila 2 de la tarjeta: Apoderado, RUT, Nro Últ Pago, Fec Últ Pago, Monto Últ Pago */
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-4),
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-3),
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-9),
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-10),
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-11) {
        grid-row: 2;
        padding-top: 8px !important;
        border-top: 1px dashed #e2e8f0 !important;
        font-size: 11.5px;
        color: #475569;
        font-weight: 500;
        line-height: 1.25;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-4) {
        grid-column: 1;
        font-weight: 600;
        color: #334155;
        overflow-wrap: anywhere;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-3) {
        grid-column: 2;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-9) {
        grid-column: 3;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-10) {
        grid-column: 4;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-11) {
        grid-column: 5 / -1;
        font-weight: 600;
        color: #1e293b;
        overflow-wrap: anywhere;
    }

    /* Panel expandido de Detalle de Pagos dentro de la tarjeta */
    .dt-cards-mode :global(td.dt-card-detail-cell) {
        grid-column: 1 / -1;
        grid-row: 3;
        border: none !important;
        padding: 4px 0 0 0 !important;
        background: transparent !important;
        white-space: normal !important;
        min-width: 0;
    }
    .dt-cards-mode :global(.card-detail-drawer) {
        background: #f8fafc;
        border: 1px solid #e2e8f0;
        border-radius: 10px;
        padding: 12px 14px;
        animation: expandDrawer 0.2s ease-out;
    }
    @keyframes expandDrawer {
        from {
            opacity: 0;
            transform: translateY(-4px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }
    .dt-cards-mode :global(.card-detail-header) {
        display: flex;
        flex-wrap: wrap;
        align-items: center;
        justify-content: space-between;
        gap: 6px 12px;
        margin-bottom: 10px;
    }
    .dt-cards-mode :global(.card-detail-title) {
        display: inline-flex;
        align-items: center;
        gap: 7px;
        font-size: 12px;
        font-weight: 700;
        color: #1e293b;
        text-transform: uppercase;
        letter-spacing: 0.03em;
    }
    .dt-cards-mode :global(.detail-count-pill) {
        padding: 2px 7px;
        border-radius: 999px;
        background: #dbeafe;
        color: #1d4ed8;
        font-size: 10.5px;
        font-weight: 700;
        text-transform: none;
    }
    .dt-cards-mode :global(.card-detail-meta-chips) {
        display: flex;
        flex-wrap: wrap;
        gap: 6px;
    }
    .dt-cards-mode :global(.detail-meta-chip) {
        background: #ffffff;
        border: 1px solid #e2e8f0;
        border-radius: 6px;
        padding: 2px 8px;
        font-size: 11px;
        color: #475569;
    }
    .dt-cards-mode :global(.card-detail-loading) {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
        padding: 14px;
        color: #64748b;
        font-size: 12px;
    }
    .dt-cards-mode :global(.card-detail-empty) {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
        padding: 12px;
        background: #eff6ff;
        border: 1px solid #bfdbfe;
        border-radius: 8px;
        color: #1e40af;
        font-size: 12px;
    }
    .dt-cards-mode :global(.detail-inner-table-wrap) {
        background: #ffffff;
        border: 1px solid #e2e8f0;
        border-radius: 8px;
        overflow-x: auto;
    }
    .dt-cards-mode :global(.detail-inner-table) {
        display: table !important;
        width: 100% !important;
        border-collapse: collapse !important;
    }
    .dt-cards-mode :global(.detail-inner-table thead) {
        display: table-header-group !important;
    }
    .dt-cards-mode :global(.detail-inner-table tbody) {
        display: table-row-group !important;
    }
    .dt-cards-mode :global(.detail-inner-table tfoot) {
        display: table-footer-group !important;
        background: #f8fafc;
    }
    .dt-cards-mode :global(.detail-inner-table tr) {
        display: table-row !important;
        border-radius: 0 !important;
        box-shadow: none !important;
        border: none !important;
        border-bottom: 1px solid #f1f5f9 !important;
    }
    .dt-cards-mode :global(.detail-inner-table th) {
        background: #f1f5f9 !important;
        color: #475569 !important;
        font-size: 10.5px !important;
        font-weight: 700 !important;
        text-transform: uppercase;
        letter-spacing: 0.03em;
        padding: 6px 10px !important;
        border-bottom: 1px solid #e2e8f0 !important;
    }
    .dt-cards-mode :global(.detail-inner-table td) {
        display: table-cell !important;
        padding: 6px 10px !important;
        font-size: 11.5px !important;
        border: none !important;
        vertical-align: middle;
        white-space: nowrap;
    }
    .dt-cards-mode :global(.detail-comp-pill) {
        font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
        font-size: 11px;
        font-weight: 600;
        background: #f1f5f9;
        color: #334155;
        padding: 2px 6px;
        border-radius: 5px;
    }

    @media (max-width: 1200px) {
        .dt-cards-mode :global(.datatable-table tbody tr.dt-card-row) {
            grid-template-columns: repeat(4, minmax(0, 1fr)) max-content;
            grid-template-rows: auto auto auto auto;
            gap: 8px 12px;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-5) {
            grid-column: 1 / 3;
            grid-row: 1;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-1) {
            grid-column: 3 / 5;
            grid-row: 1;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-0) {
            grid-column: 5;
            grid-row: 1;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-2) {
            grid-column: 1;
            grid-row: 2;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-6) {
            grid-column: 2;
            grid-row: 2;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-7) {
            grid-column: 3;
            grid-row: 2;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-8) {
            grid-column: 4 / -1;
            grid-row: 2;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-4) {
            grid-column: 1;
            grid-row: 3;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-3) {
            grid-column: 2;
            grid-row: 3;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-9) {
            grid-column: 3;
            grid-row: 3;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-10) {
            grid-column: 4;
            grid-row: 3;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-11) {
            grid-column: 5;
            grid-row: 3;
        }
        .dt-cards-mode :global(td.dt-card-detail-cell) {
            grid-row: 4;
        }
    }

    @media (max-width: 767px) {
        .dt-cards-mode :global(.datatable-table tbody tr.dt-card-row) {
            grid-template-columns: 1fr 1fr;
            grid-template-rows: auto;
            gap: 8px 10px;
            padding: 12px;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-5) {
            grid-column: 1;
            grid-row: 1;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-0) {
            grid-column: 2;
            grid-row: 1;
            justify-self: end;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-1) {
            grid-column: 1;
            grid-row: 2;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-2) {
            grid-column: 2;
            grid-row: 2;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-6) {
            grid-column: 1;
            grid-row: 3;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-7) {
            grid-column: 2;
            grid-row: 3;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-8) {
            grid-column: 1 / -1;
            grid-row: 4;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-4),
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-3),
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-9),
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-10),
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-11) {
            grid-row: auto;
            padding-top: 8px !important;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-4) {
            grid-column: 1;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-3) {
            grid-column: 2;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-9) {
            grid-column: 1;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-10) {
            grid-column: 2;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-11) {
            grid-column: 1 / -1;
        }
        .dt-cards-mode :global(td.dt-card-detail-cell) {
            grid-column: 1 / -1;
            grid-row: auto;
        }
    }
</style>
