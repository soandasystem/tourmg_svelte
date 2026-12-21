<script>
    import { onMount, onDestroy } from "svelte";
    import { DataTable } from "simple-datatables";
    import "simple-datatables/dist/style.css";
    import { secureStorage } from "../../lib/secureStore";
    import { tenantStore } from "../../stores/tenant";
    import api from "../../lib/apis.js";
    import dayjs from "dayjs";
    import Swal from "sweetalert2";
    import {
        hasPermissionPrograms,
        createCardRowRenderer,
    } from "../../lib/utils";

    let viewMode = "list";
    let displayMode = "cards"; // "cards" | "table"
    let isEditing = false;
    let showDeleteModal = false;
    let loading = false;

    $: idcl = $tenantStore;
    const userData = secureStorage.getItem("_us_") || {};
    const schemaName = userData.schema || "";
    const author = userData.username || "";
    const company_id = userData.company || "";
    const rol = userData.rol_id || 0;

    const getInitialForm = () => ({
        id: null,
        program_id: "",
        day_number: 1,
        activity_order: 1,
        activity_date: dayjs().format("YYYY-MM-DD"),
        start_time: "09:00",
        name: "",
        description: "",
        location: "",
        latitude: "",
        longitude: "",
        mandatory: false,
        active: true,
    });

    let activityForm = getInitialForm();
    let activityToDelete = null;
    let activities = [];
    let programs = [];
    let selectedProgramFilter = "";

    // Permisos (usa permisos de 'activities' si existen en el rol; fallback a 'programas' o habilitado)
    $: hasExplicitPerms = Boolean(userData?.permissions?.activities);
    $: isCreate = hasExplicitPerms
        ? hasPermissionPrograms(rol, "activities", "INSERT")
        : true;
    $: isUpdate = hasExplicitPerms
        ? hasPermissionPrograms(rol, "activities", "UPDATE")
        : true;
    $: isDelete = hasExplicitPerms
        ? hasPermissionPrograms(rol, "activities", "DELETE")
        : true;

    function normalizeBool(val, fallback = false) {
        if (val === undefined || val === null) return fallback;
        if (typeof val === "boolean") return val;
        if (typeof val === "number") return val === 1;
        const s = String(val).trim().toLowerCase();
        return s === "true" || s === "1" || s === "si" || s === "sí";
    }

    function normalizeActivity(raw) {
        if (!raw) return null;
        const rawDate = raw.activity_date ?? raw.ActivityDate ?? "";
        return {
            id: raw.id ?? raw.ID ?? null,
            program_id: raw.program_id ?? raw.ProgramID ?? "",
            day_number: Number(raw.day_number ?? raw.DayNumber ?? 1),
            activity_order: Number(
                raw.activity_order ?? raw.ActivityOrder ?? 1,
            ),
            activity_date: rawDate ? dayjs(rawDate).format("YYYY-MM-DD") : "",
            start_time: raw.start_time ?? raw.StartTime ?? "",
            name: raw.name ?? raw.Name ?? "",
            description: raw.description ?? raw.Description ?? "",
            location: raw.location ?? raw.Location ?? "",
            latitude: raw.latitude ?? raw.Latitude ?? 0,
            longitude: raw.longitude ?? raw.Longitude ?? 0,
            mandatory: normalizeBool(raw.mandatory ?? raw.Mandatory, false),
            active: normalizeBool(raw.active ?? raw.Active, true),
            program_name:
                raw.program?.name ??
                raw.programs?.name ??
                raw.program_name ??
                "",
        };
    }

    $: programsMap = programs.reduce((acc, p) => {
        acc[String(p.id)] = p.code ? `${p.code} - ${p.name}` : p.name || "";
        return acc;
    }, {});

    function getProgramLabel(act) {
        const key = String(act.program_id || "");
        return programsMap[key] || act.program_name || (key ? `#${key}` : "-");
    }

    $: filteredActivities = selectedProgramFilter
        ? activities.filter(
              (a) => String(a.program_id) === String(selectedProgramFilter),
          )
        : activities;

    $: dtData = filteredActivities.map((a) => {
        let acciones = `<div class="action-buttons-mini">`;
        if (isUpdate) {
            acciones += `<button type="button" class="btn-mini-custom edit" data-id="${a.id}" data-action="edit" title="Editar">
                <i class="fa fa-pencil" style="pointer-events: none"></i>
            </button>`;
        }
        if (isDelete) {
            acciones += `<button type="button" class="btn-mini-custom delete" data-id="${a.id}" data-action="delete" title="Eliminar">
                <i class="fa fa-trash" style="pointer-events: none"></i>
            </button>`;
        }
        acciones += `</div>`;

        const fechaFmt = a.activity_date
            ? dayjs(a.activity_date).format("DD/MM/YYYY")
            : "-";

        const mandatoryBadge = a.mandatory
            ? `<span class="badge bg-warning-soft text-warning">Obligatoria</span>`
            : `<span class="badge bg-secondary-soft text-secondary">Opcional</span>`;

        const activeBtn = `<button type="button" class="btn-status-toggle ${a.active ? "active" : "inactive"}"
            data-id="${a.id}" data-action="toggle-status" ${!isUpdate ? "disabled" : ""}>
            ${a.active ? "Activo" : "Inactivo"}
        </button>`;

        return [
            a.name || "-",
            getProgramLabel(a),
            `Día ${a.day_number}`,
            `#${a.activity_order}`,
            fechaFmt,
            a.start_time || "-",
            a.location || "-",
            mandatoryBadge,
            activeBtn,
            acciones,
        ];
    });

    let dataTableInstance = null;

    const dtHeadings = [
        "Actividad",
        "Programa",
        "Día",
        "Orden",
        "Fecha",
        "Hora Inicio",
        "Ubicación",
        "Obligatoria",
        "Estado",
        "Acciones",
    ];

    function initDataTable(node, dataConfig) {
        if (dataTableInstance) dataTableInstance.destroy();
        dataTableInstance = new DataTable(node, {
            searchable: true,
            sortable: true,
            fixedColumns: false,
            perPage: 10,
            labels: {
                placeholder: "Buscar actividades...",
                perPage: "por página",
                noRows: "No se encontraron actividades",
                info: "Mostrando {start} a {end} de {rows} actividades",
                noResults: "No se encontraron actividades",
            },
            data: {
                headings: dtHeadings,
                data: dataConfig,
            },
            rowRender: createCardRowRenderer(
                dtHeadings,
                [0, 1, 2, 3, 4, 5, 6, 7],
            ),
        });
        if (dataTableInstance.wrapperDOM) {
            dataTableInstance.wrapperDOM.style.fontSize = "12px";
        }
        return {
            destroy() {
                if (dataTableInstance) {
                    dataTableInstance.destroy();
                    dataTableInstance = null;
                }
            },
        };
    }

    const fetchPrograms = async () => {
        try {
            const res = await api.getData(
                "programs",
                "",
                `company_id=${company_id}`,
                "",
                schemaName,
            );
            if (res.status === "success") {
                programs = Array.isArray(res.data) ? res.data : [];
            }
        } catch (error) {
            console.error("Error fetching programs:", error);
        }
    };

    const fetchActivities = async () => {
        loading = true;
        try {
            const res = await api.getData(
                "activity",
                "",
                `company_id=${company_id}`,
                "",
                schemaName,
            );
            if (res.status === "success") {
                const list = Array.isArray(res.data) ? res.data : [];
                activities = list
                    .map(normalizeActivity)
                    .filter(Boolean)
                    .sort(
                        (a, b) =>
                            Number(a.program_id) - Number(b.program_id) ||
                            a.day_number - b.day_number ||
                            a.activity_order - b.activity_order,
                    );
            } else {
                activities = [];
            }
        } catch (error) {
            console.error("Error fetching activities:", error);
        } finally {
            loading = false;
        }
    };

    function handleTableClick(e) {
        const target = e.target.closest("button");
        if (!target) return;
        const id = target.getAttribute("data-id");
        const action = target.getAttribute("data-action");
        if (!id || !action) return;

        if (action === "edit") handleEdit(id);
        if (action === "delete") handleDelete(id);
        if (action === "toggle-status") handleToggleStatus(id);
    }

    const handleEdit = async (id) => {
        try {
            const res = await api.getData("activity", "", "", id, schemaName);
            if (res.status === "success" && res.data) {
                const raw = Array.isArray(res.data) ? res.data[0] : res.data;
                const act = normalizeActivity(raw);
                if (act) {
                    activityForm = {
                        ...act,
                        program_id: String(act.program_id || ""),
                        latitude:
                            act.latitude !== null && act.latitude !== undefined
                                ? act.latitude
                                : "",
                        longitude:
                            act.longitude !== null &&
                            act.longitude !== undefined
                                ? act.longitude
                                : "",
                    };
                    isEditing = true;
                    viewMode = "form";
                }
            }
        } catch (error) {
            console.error("Error loading activity for edit:", error);
        }
    };

    function handleDelete(id) {
        const act = activities.find((item) => String(item.id) === String(id));
        if (act) {
            activityToDelete = act;
            showDeleteModal = true;
        }
    }

    async function confirmDelete() {
        if (!activityToDelete) return;
        const data = await api.deleteData(
            "activity",
            "",
            "",
            activityToDelete.id,
            schemaName,
        );
        if (data.status === "success") {
            Swal.fire(
                "Eliminado",
                "La actividad se eliminó correctamente.",
                "success",
            );
            showDeleteModal = false;
            activityToDelete = null;
            fetchActivities();
        } else {
            Swal.fire("Error", "Error al eliminar: " + data.message, "error");
        }
    }

    const handleToggleStatus = async (id) => {
        const act = activities.find((item) => String(item.id) === String(id));
        if (!act) return;
        const newStatus = !act.active;
        try {
            const res = await api.updateData(
                "activity",
                { active: newStatus },
                "",
                id,
                schemaName,
            );
            if (res.status === "success") {
                fetchActivities();
            } else {
                Swal.fire(
                    "Error",
                    res.message || "No se pudo cambiar el estado.",
                    "error",
                );
            }
        } catch (error) {
            console.error("Error toggling activity status:", error);
        }
    };

    function openCreateForm() {
        activityForm = getInitialForm();
        if (selectedProgramFilter) {
            activityForm.program_id = String(selectedProgramFilter);
        }
        isEditing = false;
        viewMode = "form";
    }

    const saveActivity = async () => {
        if (!activityForm.program_id) {
            Swal.fire("Atención", "Debe seleccionar un programa.", "warning");
            return;
        }

        const payload = {
            program_id: Number(activityForm.program_id),
            day_number: parseInt(activityForm.day_number, 10) || 1,
            activity_order: parseInt(activityForm.activity_order, 10) || 1,
            activity_date: activityForm.activity_date
                ? `${dayjs(activityForm.activity_date).format("YYYY-MM-DD")}T00:00:00Z`
                : null,
            start_time: String(activityForm.start_time || "").trim() + ":00",
            end_time: String(activityForm.start_time || "").trim() + ":00",
            name: String(activityForm.name || "").trim(),
            description: String(activityForm.description || "").trim(),
            location: String(activityForm.location || "").trim(),
            latitude:
                activityForm.latitude === "" || activityForm.latitude === null
                    ? 0
                    : parseFloat(activityForm.latitude),
            longitude:
                activityForm.longitude === "" || activityForm.longitude === null
                    ? 0
                    : parseFloat(activityForm.longitude),
            mandatory: Boolean(activityForm.mandatory),
            active: Boolean(activityForm.active),
            company_id: Number(company_id),
            author: author,
        };
        console.log("activity", payload);
        try {
            let res;
            if (isEditing && activityForm.id) {
                res = await api.updateData(
                    "activity",
                    payload,
                    "",
                    activityForm.id,
                    schemaName,
                );
            } else {
                res = await api.setData(
                    "activity",
                    payload,
                    "",
                    "",
                    schemaName,
                );
            }

            if (res.status === "success") {
                Swal.fire(
                    "Guardado",
                    "La actividad se guardó correctamente.",
                    "success",
                );
                viewMode = "list";
                fetchActivities();
            } else {
                Swal.fire("Error", res.message, "error");
            }
        } catch (error) {
            console.error("Error saving activity:", error);
            Swal.fire(
                "Error",
                "Ocurrió un error al guardar la actividad.",
                "error",
            );
        }
    };

    onMount(() => {
        fetchPrograms();
        fetchActivities();
    });

    onDestroy(() => {
        if (dataTableInstance) dataTableInstance.destroy();
    });
</script>

<div class="page-wrapper">
    {#if viewMode === "list"}
        <div class="card main-card shadow-sm border-0 mb-4">
            <div class="card-header-flex p-4">
                <div class="title-group">
                    <div class="title-with-icon">
                        <i class="fa fa-calendar-check-o icon-main text-primary"
                        ></i>
                        <h2 class="m-0">Gestión de Actividades</h2>
                    </div>
                    <p class="subtitle mt-1 mb-0">
                        Administra las actividades, horarios y ubicaciones de
                        cada programa.
                    </p>
                </div>
                <div class="header-actions-group">
                    <div
                        class="view-switch"
                        role="group"
                        aria-label="Modo de vista"
                    >
                        <button
                            type="button"
                            class="view-switch-btn {displayMode === 'cards'
                                ? 'active'
                                : ''}"
                            on:click={() => (displayMode = "cards")}
                            title="Vista en tarjetas"
                        >
                            <i class="fa fa-th-large"></i> Tarjetas
                        </button>
                        <button
                            type="button"
                            class="view-switch-btn {displayMode === 'table'
                                ? 'active'
                                : ''}"
                            on:click={() => (displayMode = "table")}
                            title="Vista en tabla"
                        >
                            <i class="fa fa-table"></i> Tabla
                        </button>
                    </div>
                    {#if isCreate}
                        <button
                            type="button"
                            class="btn-new"
                            on:click={openCreateForm}
                        >
                            <i class="fa fa-plus"></i> Nueva Actividad
                        </button>
                    {/if}
                </div>
            </div>

            <!-- Filtro por Programa -->
            <div class="card-body px-4 pt-0 pb-1">
                <div class="section-title mb-2">Filtro por Programa</div>
                <div class="row g-2 align-items-end mb-2">
                    <div class="col-md-5 col-sm-6 col-xs-12">
                        <div class="form-group-custom">
                            <label for="program_filter">Programa</label>
                            <select
                                id="program_filter"
                                class="form-select-custom"
                                bind:value={selectedProgramFilter}
                            >
                                <option value="">Todos los programas</option>
                                {#each programs as prog}
                                    <option value={String(prog.id)}>
                                        {prog.code
                                            ? `${prog.code} - `
                                            : ""}{prog.name}
                                    </option>
                                {/each}
                            </select>
                        </div>
                    </div>
                </div>
                <hr
                    class="mt-2 mb-1"
                    style="border-top: 1px solid #e3e6f0; opacity: 0.8;"
                />
            </div>

            <!-- svelte-ignore a11y_click_events_have_key_events -->
            <!-- svelte-ignore a11y_no_static_element_interactions -->
            <div
                on:click={handleTableClick}
                class="table-container dt-saas-table px-4 pb-3 pt-0 {displayMode ===
                'cards'
                    ? 'dt-cards-mode'
                    : 'overflow-auto'}"
            >
                {#key dtData}
                    <table
                        use:initDataTable={dtData}
                        class="table table-hover w-100"
                    ></table>
                {/key}
            </div>
        </div>
    {:else}
        <div class="card main-card shadow-sm border-0">
            <div class="card-header-flex p-4 border-bottom">
                <div class="title-with-icon">
                    <i
                        class="fa {isEditing
                            ? 'fa-pencil'
                            : 'fa-plus'} icon-main text-primary"
                    ></i>
                    <h2 class="m-0">
                        {isEditing ? "Editar" : "Nueva"} Actividad
                    </h2>
                </div>
                <button
                    type="button"
                    class="btn-back"
                    on:click={() => (viewMode = "list")}
                >
                    <i class="fa fa-arrow-left"></i> Volver
                </button>
            </div>

            <div class="card-body p-4">
                <form on:submit|preventDefault={saveActivity}>
                    <div class="section-title mb-3">Información General</div>
                    <div class="row g-2 mb-3">
                        <div class="col-md-5">
                            <div class="form-group-custom">
                                <label for="program_id">Programa</label>
                                <select
                                    id="program_id"
                                    class="form-select-custom"
                                    bind:value={activityForm.program_id}
                                    required
                                >
                                    <option value="">
                                        Seleccionar programa
                                    </option>
                                    {#each programs as prog}
                                        <option value={String(prog.id)}>
                                            {prog.code
                                                ? `${prog.code} - `
                                                : ""}{prog.name}
                                        </option>
                                    {/each}
                                </select>
                            </div>
                        </div>
                        <div class="col-md-7">
                            <div class="form-group-custom">
                                <label for="name">Nombre de la Actividad</label>
                                <input
                                    type="text"
                                    id="name"
                                    class="form-control-custom"
                                    bind:value={activityForm.name}
                                    maxlength="150"
                                    required
                                    placeholder="Ej: Visita Museo Histórico"
                                />
                            </div>
                        </div>
                        <div class="col-md-12">
                            <div class="form-group-custom">
                                <label for="description">Descripción</label>
                                <textarea
                                    id="description"
                                    class="form-control-custom form-textarea-custom"
                                    rows="3"
                                    bind:value={activityForm.description}
                                    placeholder="Detalle de la actividad, recomendaciones o notas..."
                                ></textarea>
                            </div>
                        </div>
                    </div>

                    <div class="section-title mb-3">Programación y Orden</div>
                    <div class="row g-2 mb-3">
                        <div class="col-md-3 col-sm-6">
                            <div class="form-group-custom">
                                <label for="day_number">N° de Día</label>
                                <input
                                    type="number"
                                    id="day_number"
                                    class="form-control-custom"
                                    bind:value={activityForm.day_number}
                                    min="1"
                                    step="1"
                                    required
                                    placeholder="1"
                                />
                            </div>
                        </div>
                        <div class="col-md-3 col-sm-6">
                            <div class="form-group-custom">
                                <label for="activity_order">Orden</label>
                                <input
                                    type="number"
                                    id="activity_order"
                                    class="form-control-custom"
                                    bind:value={activityForm.activity_order}
                                    min="1"
                                    step="1"
                                    required
                                    placeholder="1"
                                />
                            </div>
                        </div>
                        <div class="col-md-3 col-sm-6">
                            <div class="form-group-custom">
                                <label for="activity_date">Fecha</label>
                                <input
                                    type="date"
                                    id="activity_date"
                                    class="form-control-custom"
                                    bind:value={activityForm.activity_date}
                                    required
                                />
                            </div>
                        </div>
                        <div class="col-md-3 col-sm-6">
                            <div class="form-group-custom">
                                <label for="start_time">Hora de Inicio</label>
                                <input
                                    type="time"
                                    id="start_time"
                                    class="form-control-custom"
                                    bind:value={activityForm.start_time}
                                    required
                                />
                            </div>
                        </div>
                    </div>

                    <div class="section-title mb-3">
                        Ubicación y Coordenadas
                    </div>
                    <div class="row g-2 mb-3">
                        <div class="col-md-6">
                            <div class="form-group-custom">
                                <label for="location">Ubicación / Lugar</label>
                                <input
                                    type="text"
                                    id="location"
                                    class="form-control-custom"
                                    bind:value={activityForm.location}
                                    maxlength="200"
                                    placeholder="Ej: Plaza de Armas, Santiago"
                                />
                            </div>
                        </div>
                        <div class="col-md-3 col-sm-6">
                            <div class="form-group-custom">
                                <label for="latitude">Latitud</label>
                                <input
                                    type="number"
                                    id="latitude"
                                    class="form-control-custom"
                                    bind:value={activityForm.latitude}
                                    step="any"
                                    min="-90"
                                    max="90"
                                    placeholder="Ej: -33.4372"
                                />
                            </div>
                        </div>
                        <div class="col-md-3 col-sm-6">
                            <div class="form-group-custom">
                                <label for="longitude">Longitud</label>
                                <input
                                    type="number"
                                    id="longitude"
                                    class="form-control-custom"
                                    bind:value={activityForm.longitude}
                                    step="any"
                                    min="-180"
                                    max="180"
                                    placeholder="Ej: -70.6506"
                                />
                            </div>
                        </div>
                    </div>

                    <div class="section-title mb-3">Configuración</div>
                    <div class="row g-3 mb-4">
                        <div class="col-md-4 col-sm-6">
                            <div class="d-flex align-items-center gap-3">
                                <label class="switch-container" for="mandatory">
                                    <input
                                        type="checkbox"
                                        id="mandatory"
                                        bind:checked={activityForm.mandatory}
                                    />
                                    <span class="slider round"></span>
                                </label>
                                <span
                                    class="switch-label fw-semibold text-muted"
                                >
                                    ¿Actividad Obligatoria?
                                </span>
                            </div>
                        </div>
                        <div class="col-md-4 col-sm-6">
                            <div class="d-flex align-items-center gap-3">
                                <label class="switch-container" for="active">
                                    <input
                                        type="checkbox"
                                        id="active"
                                        bind:checked={activityForm.active}
                                    />
                                    <span class="slider round"></span>
                                </label>
                                <span
                                    class="switch-label fw-semibold text-muted"
                                >
                                    ¿Activar Actividad?
                                </span>
                            </div>
                        </div>
                    </div>

                    <div class="form-actions border-top pt-3">
                        <button type="submit" class="btn btn-save">
                            <i class="fa fa-save"></i> Guardar
                        </button>
                        <button
                            type="button"
                            class="btn btn-cancel"
                            on:click={() => (viewMode = "list")}
                        >
                            <i class="fa fa-chevron-left"></i> Cancelar y Volver
                        </button>
                    </div>
                </form>
            </div>
        </div>
    {/if}
</div>

<!-- Modal de Eliminación -->
{#if showDeleteModal && activityToDelete}
    <div class="modal-backdrop fade show"></div>
    <div class="modal show d-block" tabindex="-1">
        <div class="modal-dialog modal-sm modal-dialog-centered">
            <div class="modal-content border-0 shadow">
                <div class="modal-header bg-danger text-white border-0">
                    <h5 class="modal-title">Eliminar Actividad</h5>
                    <button
                        type="button"
                        title="Cerrar"
                        class="btn-close btn-close-white"
                        on:click={() => (showDeleteModal = false)}
                    ></button>
                </div>
                <div class="modal-body text-center p-4">
                    <i class="fa fa-warning fa-3x text-danger mb-3"></i>
                    <p class="mb-0">
                        ¿Eliminar <strong>{activityToDelete.name}</strong>?
                    </p>
                </div>
                <div class="modal-footer border-0 justify-content-center pt-0">
                    <button
                        type="button"
                        class="btn btn-light"
                        on:click={() => (showDeleteModal = false)}
                    >
                        Cancelar
                    </button>
                    <button
                        type="button"
                        class="btn btn-danger px-4"
                        on:click={confirmDelete}
                    >
                        Eliminar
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
    .btn-new {
        background-color: #4e73df;
        color: white;
        border: none;
        padding: 7px 14px;
        border-radius: 8px;
        font-weight: 600;
        font-size: 12.5px;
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
    .btn-back {
        background: #f8f9fc;
        color: #4e73df;
        border: 1px solid #e3e6f0;
        padding: 6px 12px;
        border-radius: 8px;
        font-size: 12.5px;
        font-weight: 600;
        cursor: pointer;
        transition: all 0.2s;
    }
    .btn-back:hover {
        background: #eaecf4;
    }

    /* Form Styles */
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
        margin-bottom: 10px !important;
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
    .page-wrapper .form-control-custom,
    .page-wrapper .form-select-custom {
        border: 1px solid #d1d3e2 !important;
        border-radius: 4px !important;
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
    .page-wrapper .form-textarea-custom {
        height: auto;
        min-height: 74px;
        padding: 8px 10px !important;
        resize: vertical;
    }
    .page-wrapper .form-control-custom:focus,
    .page-wrapper .form-select-custom:focus {
        outline: none;
        border-color: #4e73df !important;
        box-shadow: 0 0 0 2px rgba(78, 115, 223, 0.15) !important;
    }

    /* Switch Custom */
    .switch-container {
        position: relative;
        display: inline-block;
        width: 46px;
        height: 24px;
        margin: 0;
        flex-shrink: 0;
    }
    .switch-container input {
        opacity: 0;
        width: 0;
        height: 0;
    }
    .slider {
        position: absolute;
        cursor: pointer;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background-color: #cbd5e0;
        transition: 0.4s;
    }
    .slider:before {
        position: absolute;
        content: "";
        height: 18px;
        width: 18px;
        left: 3px;
        bottom: 3px;
        background-color: white;
        transition: 0.4s;
    }
    input:checked + .slider {
        background-color: #4e73df;
    }
    input:checked + .slider:before {
        transform: translateX(22px);
    }
    .slider.round {
        border-radius: 34px;
    }
    .slider.round:before {
        border-radius: 50%;
    }
    .switch-label {
        font-size: 12.5px;
    }

    /* Actions */
    .form-actions {
        display: flex;
        justify-content: flex-end;
        gap: 8px;
        padding-top: 16px;
    }
    .btn-save {
        background: #007bff;
        color: white;
        padding: 6px 16px;
        border-radius: 4px;
        font-weight: 600;
        font-size: 12.5px;
        border: 1px solid #0069d9;
        transition: all 0.2s;
        order: 1;
        display: flex;
        align-items: center;
        gap: 6px;
        cursor: pointer;
    }
    .btn-save:hover {
        background: #2e59d9;
        transform: translateY(-1px);
        box-shadow: 0 4px 12px rgba(78, 115, 223, 0.3);
    }
    .btn-cancel {
        order: 2;
        background: #212529;
        color: white;
        padding: 6px 16px;
        border-radius: 4px;
        font-weight: 600;
        font-size: 12.5px;
        border: 1px solid #1a1e21;
        display: flex;
        align-items: center;
        gap: 6px;
        cursor: pointer;
        transition: all 0.2s;
    }
    .btn-cancel:hover {
        background: #1a1e21;
        color: white;
    }

    /* Modal */
    .modal-backdrop {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: rgba(0, 0, 0, 0.5);
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1040;
        backdrop-filter: blur(4px);
    }
    .modal {
        z-index: 1050;
    }

    /* Table & Badges */
    .dt-saas-table :global(.datatable-top) {
        padding: 4px 2px 10px;
    }
    :global(.action-buttons-mini) {
        display: flex;
        gap: 6px;
    }
    :global(.btn-mini-custom) {
        width: 30px;
        height: 30px;
        border-radius: 8px;
        display: flex;
        align-items: center;
        justify-content: center;
        border: 1px solid #e3e6f0;
        background: white;
        cursor: pointer;
        transition: all 0.2s;
        color: #4e73df;
    }
    :global(.btn-mini-custom.edit:hover) {
        background: #4e73df;
        color: white;
        border-color: #4e73df;
    }
    :global(.btn-mini-custom.delete:hover) {
        background: #e53e3e;
        color: white;
        border-color: #e53e3e;
    }
    :global(.btn-status-toggle) {
        padding: 5px 12px;
        border-radius: 20px;
        font-size: 11px;
        font-weight: 700;
        text-transform: uppercase;
        border: none;
        cursor: pointer;
    }
    :global(.btn-status-toggle.active) {
        background: #c6f6d5;
        color: #22543d;
    }
    :global(.btn-status-toggle.inactive) {
        background: #fed7d7;
        color: #822727;
    }
    :global(.badge) {
        padding: 3px 7px;
        border-radius: 4px;
        font-weight: 600;
        font-size: 11px;
        display: inline-flex;
        align-items: center;
        line-height: 1.2;
    }
    :global(.bg-warning-soft) {
        background-color: rgba(246, 194, 62, 0.18) !important;
        color: #b7791f !important;
    }
    :global(.bg-secondary-soft) {
        background-color: rgba(100, 116, 139, 0.12) !important;
        color: #475569 !important;
    }

    /* Tarjetas horizontales para Actividades */
    .dt-cards-mode :global(.datatable-table tbody tr.dt-card-row) {
        grid-template-columns:
            minmax(0, 1.8fr)
            minmax(0, 1.5fr)
            minmax(0, 0.7fr)
            minmax(0, 0.7fr)
            minmax(0, 0.9fr)
            minmax(0, 0.8fr)
            max-content
            max-content;
        grid-template-rows: auto auto;
        gap: 8px 14px;
        padding: 12px 16px;
    }
    /* Fila 1: Actividad, Programa, Día, Orden, Fecha, Hora, Estado, Acciones */
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-0) {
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
        overflow-wrap: anywhere;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-2) {
        grid-column: 3;
        grid-row: 1;
        font-size: 12px;
        font-weight: 600;
        color: #4e73df;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-3) {
        grid-column: 4;
        grid-row: 1;
        font-size: 12px;
        color: #475569;
        font-weight: 600;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-4) {
        grid-column: 5;
        grid-row: 1;
        font-size: 12px;
        color: #334155;
        font-weight: 500;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-5) {
        grid-column: 6;
        grid-row: 1;
        font-size: 12px;
        color: #334155;
        font-weight: 600;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-8) {
        grid-column: 7;
        grid-row: 1;
        align-items: flex-end;
        justify-content: center;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-9) {
        grid-column: 8;
        grid-row: 1;
        align-items: flex-end;
        justify-content: center;
    }
    /* Fila 2: Ubicación y Obligatoria */
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-6),
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-7) {
        grid-row: 2;
        padding-top: 8px !important;
        border-top: 1px dashed #e2e8f0 !important;
        font-size: 11.5px;
        color: #475569;
        font-weight: 500;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-6) {
        grid-column: 1 / 6;
        overflow-wrap: anywhere;
    }
    .dt-cards-mode :global(.datatable-table tbody td.dt-col-7) {
        grid-column: 6 / -1;
        align-items: flex-start;
    }

    @media (max-width: 1100px) {
        .dt-cards-mode :global(.datatable-table tbody tr.dt-card-row) {
            grid-template-columns: repeat(4, minmax(0, 1fr)) max-content max-content;
            grid-template-rows: auto auto auto;
            gap: 8px 12px;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-0) {
            grid-column: 1 / 3;
            grid-row: 1;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-1) {
            grid-column: 3 / 5;
            grid-row: 1;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-8) {
            grid-column: 5;
            grid-row: 1;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-9) {
            grid-column: 6;
            grid-row: 1;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-2) {
            grid-column: 1;
            grid-row: 2;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-3) {
            grid-column: 2;
            grid-row: 2;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-4) {
            grid-column: 3;
            grid-row: 2;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-5) {
            grid-column: 4 / -1;
            grid-row: 2;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-6) {
            grid-column: 1 / 4;
            grid-row: 3;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-7) {
            grid-column: 4 / -1;
            grid-row: 3;
        }
    }

    @media (max-width: 767px) {
        .dt-cards-mode :global(.datatable-table tbody tr.dt-card-row) {
            grid-template-columns: 1fr 1fr;
            grid-template-rows: auto;
            gap: 8px 10px;
            padding: 12px;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-0) {
            grid-column: 1;
            grid-row: 1;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-8) {
            grid-column: 2;
            grid-row: 1;
            justify-self: end;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-1) {
            grid-column: 1 / -1;
            grid-row: 2;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-2) {
            grid-column: 1;
            grid-row: 3;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-3) {
            grid-column: 2;
            grid-row: 3;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-4) {
            grid-column: 1;
            grid-row: 4;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-5) {
            grid-column: 2;
            grid-row: 4;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-6) {
            grid-column: 1;
            grid-row: 5;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-7) {
            grid-column: 2;
            grid-row: 5;
        }
        .dt-cards-mode :global(.datatable-table tbody td.dt-col-9) {
            grid-column: 1 / -1;
            grid-row: 6;
            padding-top: 8px !important;
            border-top: 1px solid #f1f5f9 !important;
            align-items: flex-end;
        }
    }
</style>
