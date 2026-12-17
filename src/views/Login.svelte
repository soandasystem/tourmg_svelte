<script>
    import { onMount, onDestroy } from "svelte";
    import { navigate } from "svelte-routing";
    import CryptoJS from "crypto-js";
    import api, { fetchServiceData, ROOT_URL } from "../lib/apis";
    import { secureStorage } from "../lib/secureStore";
    import { authStore } from "../stores/auth";
    import { tenantStore } from "../stores/tenant";
    import { get } from "svelte/store";
    import { clearOpeningStore, fetchSaleInfo } from "../stores/openingStore";
    import Swal from "sweetalert2";

    // Props
    export let idcl = "";

    // Leer el tenantStore directamente (se llena desde App.svelte con el subdominio)
    $: tenantValue = $tenantStore;

    // Variables de estado
    let username = "";
    let password = "";
    let accesscode = "";
    let currentStep = "selection"; // selection, user, password, accessCode, forgotUser, forgotCode, forgotReset

    // Forgot password flow state
    let forgotUsername = "";
    let forgotEmail = "";
    let generatedCode = "";
    let enteredCode = "";
    let otpDigits = ["", "", "", "", "", ""];
    let otpInputs = [];
    let newPassword = "";
    // Countdown para expiración del código OTP (15 min)
    let otpSecondsLeft = 0;
    let otpCountdownInterval = null;
    let confirmPassword = "";
    let userId = null;
    let resetLoginType = ""; // "user" o "course"

    let errorMessage = "";
    let loading = false;
    let companyImage = "";
    let imageLoaded = false;
    let imageError = false;
    let code_company = "";
    let schema_name = "global";

    // Estado puramente visual para mostrar/ocultar contraseñas
    let showPassword = false;
    let showNewPassword = false;
    let showConfirmPassword = false;

    // Configuración base (como en el PHP)
    const IMAGE_BASE = import.meta.env.VITE_FRURL || "http://localhost:5173";
    const HASH_KEY = "749d50a656fb9";
    //leer la tabla company
    async function fetchData() {
        // Reinciar para que el <img> reintente al cambiar company
        imageLoaded = false;
        imageError = false;

        const rawValue = idcl || tenantValue || "";
        console.debug("[Login] fetchData rawValue:", rawValue);

        const respComp = await api.getData(
            "company",
            "",
            `subdominio=${rawValue}`,
            "",
            "global",
        );

        if (respComp.status === "success" && respComp.data.length > 0) {
            const company = respComp.data[0];
            code_company = company.identificador || "";
            schema_name = company.schema_name || "global";
            secureStorage.setItem("codecompany", company.identificador);
        }

        if (code_company) {
            companyImage = `${IMAGE_BASE}/login_logo_${code_company}.png`;
        }
    }

    // Definimos el código de la compañía en un solo bloque reactivo
    // para garantizar que idcl se procese antes de asignar code_company.

    onMount(() => {
        // Limpiar sesión previa
        secureStorage.removeItem("_tk_");
        secureStorage.removeItem("_us_");
        clearOpeningStore();
        fetchData();
    });

    onDestroy(() => {
        if (otpCountdownInterval) clearInterval(otpCountdownInterval);
    });

    function handleImageError() {
        console.warn("Logotipo no encontrado, se utilizará una alternativa");
        imageError = true;
        // Fallback a una imagen por defecto si existe o un placeholder
        companyImage = "/vite.svg";
    }

    async function handleNextToPassword() {
        if (!username) {
            errorMessage = "Debe ingresar un usuario";
            return;
        }
        errorMessage = "";
        currentStep = "password";
    }

    async function handleLogin() {
        loading = true;
        errorMessage = "";

        try {
            // 1. Buscar parámetros de la compañía
            schema_name = schema_name || "global";
            let plan = 0;
            let company_id = 0;
            if (code_company !== "GRL_999") {
                const queryParams = `identificador=${code_company}`;
                const resp = await api.getData(
                    "company",
                    "",
                    queryParams,
                    "",
                    "global",
                );
                if (resp.status === "success" && resp.data.length > 0) {
                    const company = resp.data[0];
                    company_id = company.id;
                    schema_name = company.schema_name;
                    plan = company.plancode_id;
                }
            }

            let login_status = "invalid";
            let user_data = null;
            let redirect_url = "/admin/index";
            let authToken = "";
            // Si es Login con Usuario y Clave
            if (username && password) {
                // El PHP usa MD5 con una HASH_KEY.
                //       const HASH_KEY = "749d50a656fb9";
                const hashedPassword = CryptoJS.HmacMD5(
                    password,
                    HASH_KEY,
                ).toString();
                //Busca el token para este tipo de registro
                const payload = {
                    login_type: "user",
                    username: username,
                    password: hashedPassword,
                };
                const tokenResponse = await api.setData(
                    "login",
                    payload,
                    "",
                    "",
                    schema_name,
                );
                if (
                    tokenResponse.status === "success" &&
                    tokenResponse.data?.token
                ) {
                    authToken = tokenResponse.data.token;
                    await secureStorage.setItem("_tk_", authToken);
                } else {
                    authToken = "";
                }

                const queryParams = `active=1&username=${username}&password=${hashedPassword}`;
                const resp = await api.getData(
                    "users",
                    "",
                    queryParams,
                    "",
                    schema_name,
                );
                if (
                    authToken &&
                    resp.status === "success" &&
                    resp.data.length > 0
                ) {
                    const user = resp.data[0];
                    user_data = {
                        id: user.id,
                        name: user.name,
                        username: user.username,
                        position: user.rol?.description || "Otro",
                        company: user.company_id,
                        schema: schema_name,
                        plancode: plan,
                        rol_id: user.roles_id,
                        codecompany: code_company,
                        permissions:
                            typeof user.rol?.permissions === "string"
                                ? JSON.parse(user.rol.permissions)
                                : user.rol?.permissions || {},
                    };

                    login_status = "success";
                } else {
                    // Buscar en "curso" (Apoderados)
                    // El PHP limpia el RUT: $RutAp=str_replace('.','',$username);
                    const cleanRut = username.replace(/\./g, "");
                    // El password para apoderados parece ser los primeros 4 dígitos del RUT?
                    // $password=Hash::getHash("md5", substr($RutAp,0,4), HASH_KEY);
                    const apoderadoPass = cleanRut.substring(0, 4);
                    const hashedApoPass =
                        CryptoJS.MD5(apoderadoPass).toString();
                    //Busca el token para este tipo de registro
                    const payload = {
                        login_type: "course",
                        rutapod: username.toUpperCase(),
                        password: hashedApoPass,
                    };
                    const tokenResponse = await api.setData(
                        "login",
                        payload,
                        "",
                        "",
                        schema_name,
                    );
                    if (
                        tokenResponse.status === "success" &&
                        tokenResponse.data?.token
                    ) {
                        authToken = tokenResponse.data.token;
                        await secureStorage.setItem("_tk_", authToken);
                    } else {
                        authToken = "";
                    }
                    const apoQueryParams = `rutapod=${username.toUpperCase()}&password=${hashedApoPass}&company_id=${company_id}`;
                    const apoResp = await api.getData(
                        "curso",
                        "",
                        apoQueryParams,
                        "",
                        schema_name,
                    );

                    if (
                        authToken &&
                        apoResp.status === "success" &&
                        apoResp.data.length > 0
                    ) {
                        const course = apoResp.data[0];
                        user_data = {
                            id: course.id,
                            name: course.nombreapod,
                            position: "Apoderado",
                            company: course.company_id,
                            schema: schema_name,
                            plancode: plan,
                            sale: course.sale_id,
                            userrut: course.rutapod,
                            codecompany: code_company,
                        };

                        login_status = "success";
                        redirect_url = "/payment";
                    } else {
                        errorMessage =
                            "No se ha logrado encontrar el usuario en el sistema.";
                    }
                }
            }
            // Si es Login con Código de Acceso
            else if (accesscode) {
                //Busca el token para este tipo de registro
                const payload = {
                    login_type: "access_code",
                    access_code: accesscode,
                };
                const tokenResponse = await api.setData(
                    "login",
                    payload,
                    "",
                    "",
                    schema_name,
                );
                if (
                    tokenResponse.status === "success" &&
                    tokenResponse.data?.token
                ) {
                    authToken = tokenResponse.data.token;
                    await secureStorage.setItem("_tk_", authToken);
                } else {
                    authToken = "";
                }
                //Buscar por usuario
                const queryParams = `accesscode=${accesscode}&activo=1`;
                const resp = await api.getData(
                    "sale",
                    "",
                    queryParams,
                    "",
                    schema_name,
                );

                if (
                    authToken &&
                    resp.status === "success" &&
                    resp.data.length > 0
                ) {
                    const sale = resp.data[0];
                    user_data = {
                        id: "0",
                        name: sale.encargado,
                        position: "General",
                        company: sale.company_id,
                        schema: schema_name,
                        plancode: plan,
                        sale: sale.id,
                        access_code: sale.accesscode,
                        codecompany: code_company,
                    };

                    // Obtener los detalles de la venta de forma asíncrona
                    await fetchSaleInfo(sale.accesscode, schema_name);

                    login_status = "success";
                    redirect_url = "/opening";
                } else {
                    errorMessage =
                        "No se ha logrado encontrar el código de acceso en el sistema.";
                }
            }

            if (login_status === "success") {
                // Guardar datos del usuario (sin token según pedido)
                secureStorage.setItem("_us_", user_data);

                // Actualizar store (isAuthenticated = true)
                authStore.update((s) => ({
                    ...s,
                    isAuthenticated: true,
                    user: user_data,
                    token: null,
                }));

                navigate(
                    `${redirect_url}`
                        .replace(/\/admin\/$/, "")
                        .replace(/\/admin\/admin\//, "/admin/"),
                );
            }
        } catch (error) {
            console.error("Login error:", error);
            errorMessage = "Ocurrió un error al intentar iniciar sesión.";
        } finally {
            loading = false;
        }
    }

    function resetSteps() {
        currentStep = "selection";
        username = "";
        password = "";
        accesscode = "";
        errorMessage = "";
        forgotUsername = "";
        forgotEmail = "";
        generatedCode = "";
        enteredCode = "";
        otpDigits = ["", "", "", "", "", ""];
        newPassword = "";
        confirmPassword = "";
        userId = null;
        resetLoginType = "";
        showPassword = false;
        showNewPassword = false;
        showConfirmPassword = false;
        if (otpCountdownInterval) {
            clearInterval(otpCountdownInterval);
            otpCountdownInterval = null;
        }
        otpSecondsLeft = 0;
    }

    function handleOtpInput(event, index) {
        const value = event.target.value;
        const digit = value.replace(/\D/g, "").slice(-1);
        otpDigits[index] = digit;
        otpDigits = [...otpDigits];

        if (digit && index < 5) {
            otpInputs[index + 1]?.focus();
        }
    }

    function handleOtpKeyDown(event, index) {
        if (event.key === "Backspace") {
            if (!otpDigits[index] && index > 0) {
                otpInputs[index - 1]?.focus();
                otpDigits[index - 1] = "";
                otpDigits = [...otpDigits];
                event.preventDefault();
            } else {
                otpDigits[index] = "";
                otpDigits = [...otpDigits];
            }
        } else if (event.key === "ArrowLeft" && index > 0) {
            otpInputs[index - 1]?.focus();
        } else if (event.key === "ArrowRight" && index < 5) {
            otpInputs[index + 1]?.focus();
        }
    }

    function handleOtpPaste(event) {
        event.preventDefault();
        const pasteData = (event.clipboardData || window.clipboardData).getData(
            "text",
        );
        const digitsOnly = pasteData.replace(/\D/g, "").slice(0, 6);
        if (!digitsOnly) return;

        for (let i = 0; i < 6; i++) {
            otpDigits[i] = digitsOnly[i] || "";
        }
        otpDigits = [...otpDigits];

        const targetIndex = Math.min(digitsOnly.length, 5);
        otpInputs[targetIndex]?.focus();
    }

    // Acción para manejar el foco de forma accesible (reemplaza autofocus)
    function focus(node) {
        node.focus();
    }

    // Forgot password: request code
    async function handleForgotUser() {
        if (!forgotUsername || !forgotUsername.trim()) {
            errorMessage = "Por favor ingresa tu usuario o rut.";
            return;
        }

        errorMessage = "";
        loading = true;
        try {
            const schema = schema_name || "global";
            const cleanUser = forgotUsername.trim();

            // 1. Validar en tabla 'users' (Usuarios del sistema)
            const userPayload = {
                login_type: "user",
                username: cleanUser,
            };
            const userResp = await api.setData(
                "restore",
                userPayload,
                "",
                "",
                schema,
            );
            console.log("userResp restore:", userResp);

            if (userResp.status === "success" && userResp.data?.id) {
                userId = Number(userResp.data.id);
                forgotEmail = userResp.data.email || "";
                resetLoginType = userResp.data.type || "user";
                if (userResp.data.token) {
                    await secureStorage.setItem("_tk_", userResp.data.token);
                }
            } else {
                // 2. Si no es usuario, validar en tabla 'curso' (Apoderados por rutapod)
                const cursoPayload = {
                    login_type: "course",
                    rutapod: cleanUser.toUpperCase(),
                };
                const cursoResp = await api.setData(
                    "restore",
                    cursoPayload,
                    "",
                    "",
                    schema,
                );
                console.log("cursoResp restore:", cursoResp);

                if (cursoResp.status === "success" && cursoResp.data?.id) {
                    userId = Number(cursoResp.data.id);
                    forgotEmail = cursoResp.data.email || "";
                    resetLoginType = cursoResp.data.type || "course";
                    if (cursoResp.data.token) {
                        await secureStorage.setItem(
                            "_tk_",
                            cursoResp.data.token,
                        );
                    }
                } else {
                    errorMessage = "Usuario o rut de apoderado no encontrado.";
                    loading = false;
                    return;
                }
            }

            // 3. Generar código de 6 dígitos, guardarlo con expiración de 3 min
            generatedCode = String(Math.floor(100000 + Math.random() * 900000));
            const expiresAt = Date.now() + 3 * 60 * 1000; // 3 minutos en ms
            await secureStorage.setItem("_reset_code_", generatedCode);
            await secureStorage.setItem("_reset_code_exp_", String(expiresAt));

            // 4. Enviar código por correo
            console.log("forgotEmail", forgotEmail);
            const emailPayload = {
                email: forgotEmail,
                code: generatedCode,
            };
            try {
                const emailResp = await api.setData(
                    "send-code",
                    emailPayload,
                    "",
                    "",
                    schema,
                );
                console.log("emailResp restore:", emailResp);
            } catch (errMail) {
                console.warn("send-code no configurado o falló:", errMail);
            }
            try {
                const codePaylaod = {
                    code: generatedCode,
                    email: forgotEmail,
                };
                const emailResp = await api.setData(
                    "send-code",
                    codePaylaod,
                    "",
                    "",
                    schema,
                );
                console.log("emailResp restore:", emailResp);
            } catch (errMail) {
                console.warn("send-code no configurado o falló:", errMail);
            }

            const maskedEmail =
                forgotEmail && forgotEmail.includes("@")
                    ? forgotEmail.replace(/(.{2})(.*)(@.*)/, "$1****$3")
                    : "tu correo registrado";

            Swal.fire({
                icon: "info",
                title: "Código enviado",
                text: `Se ha enviado un código de 6 dígitos a ${maskedEmail}. El código es válido por 3 minutos.`,
                confirmButtonColor: "#4e73df",
            });

            otpDigits = ["", "", "", "", "", ""];
            currentStep = "forgotCode";

            // Iniciar contador regresivo de 3 minutos
            if (otpCountdownInterval) clearInterval(otpCountdownInterval);
            otpSecondsLeft = 3 * 60;
            otpCountdownInterval = setInterval(() => {
                otpSecondsLeft -= 1;
                if (otpSecondsLeft <= 0) {
                    clearInterval(otpCountdownInterval);
                    otpSecondsLeft = 0;
                }
            }, 1000);

            setTimeout(() => {
                otpInputs[0]?.focus();
            }, 100);
        } catch (e) {
            console.error(e);
            errorMessage = "Error al solicitar el código de recuperación.";
        } finally {
            loading = false;
        }
    }

    // Verify code entered by user
    async function handleVerifyCode() {
        enteredCode = otpDigits.join("").trim();
        if (!enteredCode || enteredCode.length < 6) {
            errorMessage = "Ingresa el código completo de 6 dígitos recibido.";
            return;
        }

        // Verificar expiración del código (15 minutos)
        const expStored = await secureStorage.getItem("_reset_code_exp_");
        if (!expStored || Date.now() > Number(expStored)) {
            await secureStorage.removeItem("_reset_code_");
            await secureStorage.removeItem("_reset_code_exp_");
            if (otpCountdownInterval) clearInterval(otpCountdownInterval);
            otpSecondsLeft = 0;
            errorMessage =
                "El código ha expirado. Por favor solicita uno nuevo.";
            return;
        }

        const storedCode = await secureStorage.getItem("_reset_code_");
        if (storedCode && enteredCode === String(storedCode).trim()) {
            // Eliminar de secureStorage luego de la comparación exitosa
            await secureStorage.removeItem("_reset_code_");
            await secureStorage.removeItem("_reset_code_exp_");
            if (otpCountdownInterval) clearInterval(otpCountdownInterval);
            currentStep = "forgotReset";
            errorMessage = "";
        } else {
            errorMessage = "El código ingresado es incorrecto.";
        }
    }

    // Reset password: guardar según corresponda ('users' o 'course')
    async function handleResetPassword() {
        if (!newPassword) {
            errorMessage = "Ingresa la nueva contraseña.";
            return;
        }
        if (newPassword.length < 4) {
            errorMessage = "La contraseña debe tener al menos 4 caracteres.";
            return;
        }
        if (newPassword !== confirmPassword) {
            errorMessage = "Las contraseñas no coinciden.";
            return;
        }

        loading = true;
        errorMessage = "";
        try {
            const schema = schema_name || "global";
            let updateResult = null;

            if (resetLoginType === "user") {
                // Usuarios del sistema usan HMAC-MD5 con HASH_KEY
                const hashedPassword = CryptoJS.HmacMD5(
                    newPassword,
                    HASH_KEY,
                ).toString();
                updateResult = await api.updateData(
                    "users",
                    { password: hashedPassword },
                    "",
                    userId,
                    schema,
                );
            } else if (resetLoginType === "course") {
                // Apoderados usan MD5 estándar
                const hashedApoPass = CryptoJS.MD5(newPassword).toString();
                updateResult = await api.updateData(
                    "curso",
                    { password: hashedApoPass },
                    "",
                    userId,
                    schema,
                );
            } else {
                errorMessage = "No se pudo determinar el tipo de cuenta.";
                loading = false;
                return;
            }

            if (updateResult && updateResult.status === "success") {
                // Limpiar tokens temporales de recuperación
                await secureStorage.removeItem("_tk_");
                await secureStorage.removeItem("_reset_code_");

                resetSteps();

                await Swal.fire({
                    icon: "success",
                    title: "¡Contraseña actualizada!",
                    text: "Tu contraseña se ha cambiado exitosamente. Por favor inicia sesión.",
                    confirmButtonColor: "#0d6efd",
                });
            } else {
                errorMessage =
                    updateResult?.message ||
                    "No se pudo actualizar la contraseña. Inténtalo nuevamente.";
            }
        } catch (e) {
            console.error(e);
            errorMessage = "Error al actualizar la contraseña.";
        } finally {
            loading = false;
        }
    }
</script>

<svelte:head>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link
        rel="preconnect"
        href="https://fonts.gstatic.com"
        crossorigin="anonymous"
    />
    <link
        href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap"
        rel="stylesheet"
    />
    <link
        href="https://cdn.jsdelivr.net/npm/bootstrap-icons/font/bootstrap-icons.css"
        rel="stylesheet"
    />
</svelte:head>

<div class="saas-login-shell">
    <!-- Panel izquierdo: Identidad corporativa & SaaS Showcase -->
    <aside class="brand-panel">
        <div class="brand-bg-grid" aria-hidden="true"></div>
        <div class="brand-glow brand-glow-top" aria-hidden="true"></div>
        <div class="brand-glow brand-glow-bottom" aria-hidden="true"></div>

        <div class="brand-content">
            <div class="brand-top-bar">
                <span class="saas-pill">
                    <span class="saas-pill-dot"></span>
                    <span>TourManager Cloud</span>
                </span>
            </div>

            <div class="brand-hero">
                <div
                    class="logo-stage {imageLoaded ||
                    !companyImage ||
                    imageError
                        ? 'loaded'
                        : ''}"
                >
                    {#if companyImage && !imageError}
                        <div class="logo-card">
                            <img
                                src={companyImage}
                                alt="Logo Empresa"
                                class="logo-img"
                                on:load={() => (imageLoaded = true)}
                                on:error={handleImageError}
                            />
                        </div>
                    {:else}
                        <div class="fallback-logo-card">
                            <div class="fallback-icon-box">
                                <i class="bi bi-compass"></i>
                            </div>
                            <div class="fallback-brand-text">
                                <span class="fallback-brand-name">
                                    {code_company && code_company !== "GRL_999"
                                        ? code_company
                                        : "TourManager"}
                                </span>
                                <span class="fallback-brand-tag">
                                    Travel Operations Platform
                                </span>
                            </div>
                        </div>
                    {/if}
                </div>

                <div class="brand-copy">
                    <h2 class="brand-headline">
                        Gestión integral para viajes y giras de estudio
                    </h2>
                    <p class="brand-subcopy">
                        Centraliza reservas, pagos en línea, fichas médicas y
                        operación en terreno desde un único entorno seguro.
                    </p>
                </div>

                <div class="brand-features">
                    <div class="feature-item">
                        <span class="feature-icon">
                            <i class="bi bi-shield-check"></i>
                        </span>
                        <div class="feature-text">
                            <strong>Acceso multi-perfil</strong>
                            <span>Operadores, apoderados y encargados</span>
                        </div>
                    </div>
                    <div class="feature-item">
                        <span class="feature-icon">
                            <i class="bi bi-key"></i>
                        </span>
                        <div class="feature-text">
                            <strong>Ingreso ágil y verificado</strong>
                            <span>Credenciales, código de acceso y OTP</span>
                        </div>
                    </div>
                </div>
            </div>

            <div class="brand-footer">
                <span class="security-note">
                    <i class="bi bi-lock-fill"></i>
                    Sesión cifrada y protegida
                </span>
                {#if code_company}
                    <span class="tenant-badge">{code_company}</span>
                {/if}
            </div>
        </div>
    </aside>

    <!-- Panel derecho: Flujo de autenticación -->
    <main class="auth-panel">
        <div class="auth-wrapper">
            <!-- Encabezado contextual -->
            <header class="auth-header">
                {#if currentStep === "selection"}
                    <h1 class="auth-title">Bienvenido</h1>
                    <p class="auth-subtitle">
                        Selecciona el método para ingresar a tu cuenta o viaje
                        asignado.
                    </p>
                {:else if currentStep === "user"}
                    <span class="step-badge">Paso 1 de 2 • Credenciales</span>
                    <h1 class="auth-title">Iniciar sesión</h1>
                    <p class="auth-subtitle">
                        Ingresa tu nombre de usuario o RUT de apoderado para
                        continuar.
                    </p>
                {:else if currentStep === "password"}
                    <h1 class="auth-title">Ingresa tu clave</h1>
                    <p class="auth-subtitle">
                        Confirma tu contraseña para acceder a la plataforma.
                    </p>
                {:else if currentStep === "accessCode"}
                    <span class="step-badge">Acceso Directo</span>
                    <h1 class="auth-title">Código de acceso</h1>
                    <p class="auth-subtitle">
                        Introduce el código asignado a tu viaje o grupo.
                    </p>
                {:else if currentStep === "forgotUser"}
                    <span class="step-badge step-badge-amber">
                        Recuperación • 1 de 3
                    </span>
                    <h1 class="auth-title">Recuperar clave</h1>
                    <p class="auth-subtitle">
                        Te enviaremos un código de verificación de 6 dígitos a
                        tu correo registrado.
                    </p>
                {:else if currentStep === "forgotCode"}
                    <span class="step-badge step-badge-amber">
                        Recuperación • 2 de 3
                    </span>
                    <h1 class="auth-title">Verifica tu correo</h1>
                    <p class="auth-subtitle">
                        Ingresa el código de 6 dígitos que enviamos a tu bandeja
                        de entrada.
                    </p>
                {:else if currentStep === "forgotReset"}
                    <span class="step-badge step-badge-amber">
                        Recuperación • 3 de 3
                    </span>
                    <h1 class="auth-title">Nueva contraseña</h1>
                    <p class="auth-subtitle">
                        Define una nueva clave segura para restablecer tu
                        acceso.
                    </p>
                {/if}
            </header>

            {#if errorMessage}
                <div class="saas-alert fade-in" role="alert">
                    <i class="bi bi-exclamation-circle-fill"></i>
                    <span>{errorMessage}</span>
                </div>
            {/if}

            <!-- Selección inicial -->
            {#if currentStep === "selection"}
                <div id="selectionCard" class="auth-card fade-in">
                    <p class="selection-prompt">¿Cómo deseas ingresar?</p>
                    <div class="method-list">
                        <button
                            type="button"
                            class="method-option method-option-primary"
                            on:click={() => {
                                errorMessage = "";
                                currentStep = "user";
                            }}
                        >
                            <span class="method-icon method-icon-primary">
                                <i class="bi bi-person-badge"></i>
                            </span>
                            <span class="method-body">
                                <span class="method-title">
                                    Ingresar con Usuario y Clave
                                </span>
                                <span class="method-desc">
                                    Equipo administrativo, vendedores y
                                    apoderados
                                </span>
                            </span>
                            <i class="bi bi-chevron-right method-arrow"></i>
                        </button>

                        <button
                            type="button"
                            class="method-option"
                            on:click={() => {
                                errorMessage = "";
                                currentStep = "accessCode";
                            }}
                        >
                            <span class="method-icon method-icon-neutral">
                                <i class="bi bi-key"></i>
                            </span>
                            <span class="method-body">
                                <span class="method-title">
                                    Ingresar con Código de Acceso
                                </span>
                                <span class="method-desc">
                                    Acceso rápido para encargados y apertura de
                                    viaje
                                </span>
                            </span>
                            <i class="bi bi-chevron-right method-arrow"></i>
                        </button>
                    </div>
                </div>
            {/if}

            <!-- Formulario usuario -->
            {#if currentStep === "user"}
                <form on:submit|preventDefault={handleNextToPassword}>
                    <div id="userCard" class="auth-card fade-in">
                        <div class="field-group">
                            <label for="username" class="field-label">
                                Usuario o RUT
                            </label>
                            <div class="saas-input-wrap">
                                <span class="saas-input-icon">
                                    <i class="bi bi-person"></i>
                                </span>
                                <input
                                    type="text"
                                    class="saas-input"
                                    id="username"
                                    bind:value={username}
                                    placeholder="Ingresa tu usuario"
                                    autocomplete="username"
                                    required
                                    use:focus
                                />
                            </div>
                        </div>

                        <div class="actions-stack">
                            <button
                                type="submit"
                                class="btn-saas btn-saas-primary"
                            >
                                <span>Siguiente</span>
                                <i class="bi bi-arrow-right"></i>
                            </button>
                            <button
                                type="button"
                                class="btn-saas btn-saas-ghost"
                                on:click={resetSteps}
                            >
                                <i class="bi bi-arrow-left"></i>
                                <span>Volver</span>
                            </button>
                        </div>
                    </div>
                </form>
            {/if}

            <!-- Formulario clave -->
            {#if currentStep === "password"}
                <form on:submit|preventDefault={handleLogin}>
                    <div id="passwordCard" class="auth-card fade-in">
                        <div class="identity-chip">
                            <div class="identity-chip-left">
                                <span class="identity-avatar">
                                    <i class="bi bi-person-fill"></i>
                                </span>
                                <span class="identity-name">{username}</span>
                            </div>
                            <button
                                type="button"
                                class="identity-change"
                                on:click={() => {
                                    errorMessage = "";
                                    currentStep = "user";
                                }}
                            >
                                Cambiar
                            </button>
                        </div>

                        <div class="field-group">
                            <div class="field-label-row">
                                <label for="password" class="field-label mb-0">
                                    Clave
                                </label>
                                <button
                                    type="button"
                                    class="forgot-inline-link"
                                    on:click={() => {
                                        errorMessage = "";
                                        currentStep = "forgotUser";
                                    }}
                                >
                                    ¿Olvidaste tu clave?
                                </button>
                            </div>
                            <div class="saas-input-wrap">
                                <span class="saas-input-icon">
                                    <i class="bi bi-lock"></i>
                                </span>
                                {#if showPassword}
                                    <input
                                        type="text"
                                        class="saas-input"
                                        id="password"
                                        bind:value={password}
                                        placeholder="Ingresa tu clave"
                                        autocomplete="current-password"
                                        required
                                        use:focus
                                    />
                                {:else}
                                    <input
                                        type="password"
                                        class="saas-input"
                                        id="password"
                                        bind:value={password}
                                        placeholder="Ingresa tu clave"
                                        autocomplete="current-password"
                                        required
                                        use:focus
                                    />
                                {/if}
                                <button
                                    type="button"
                                    class="password-toggle"
                                    on:click={() =>
                                        (showPassword = !showPassword)}
                                    aria-label={showPassword
                                        ? "Ocultar clave"
                                        : "Mostrar clave"}
                                    tabindex="-1"
                                >
                                    <i
                                        class="bi {showPassword
                                            ? 'bi-eye-slash'
                                            : 'bi-eye'}"
                                    ></i>
                                </button>
                            </div>
                        </div>

                        <div class="actions-stack">
                            <button
                                type="submit"
                                class="btn-saas btn-saas-emerald"
                                disabled={loading}
                            >
                                {#if loading}
                                    <span
                                        class="spinner-border spinner-border-sm"
                                        role="status"
                                        aria-hidden="true"
                                    ></span>
                                    <span>Ingresando...</span>
                                {:else}
                                    <span>Ingresar</span>
                                    <i class="bi bi-box-arrow-in-right"></i>
                                {/if}
                            </button>
                            <button
                                type="button"
                                class="btn-saas btn-saas-ghost"
                                on:click={() => {
                                    errorMessage = "";
                                    currentStep = "user";
                                }}
                            >
                                <i class="bi bi-arrow-left"></i>
                                <span>Volver</span>
                            </button>
                        </div>
                    </div>
                </form>
            {/if}

            <!-- Formulario código de acceso -->
            {#if currentStep === "accessCode"}
                <form on:submit|preventDefault={handleLogin}>
                    <div id="accessCodeCard" class="auth-card fade-in">
                        <div class="field-group">
                            <label for="accesscode" class="field-label">
                                Código de acceso
                            </label>
                            <div class="saas-input-wrap">
                                <span class="saas-input-icon">
                                    <i class="bi bi-key"></i>
                                </span>
                                <input
                                    type="text"
                                    class="saas-input saas-input-code"
                                    id="accesscode"
                                    bind:value={accesscode}
                                    placeholder="Ingresa tu código de acceso"
                                    required
                                    use:focus
                                />
                            </div>
                        </div>

                        <div class="actions-stack">
                            <button
                                type="submit"
                                class="btn-saas btn-saas-emerald"
                                disabled={loading}
                            >
                                {#if loading}
                                    <span
                                        class="spinner-border spinner-border-sm"
                                        role="status"
                                        aria-hidden="true"
                                    ></span>
                                    <span>Ingresando...</span>
                                {:else}
                                    <span>Ingresar</span>
                                    <i class="bi bi-arrow-right"></i>
                                {/if}
                            </button>
                            <button
                                type="button"
                                class="btn-saas btn-saas-ghost"
                                on:click={resetSteps}
                            >
                                <i class="bi bi-arrow-left"></i>
                                <span>Volver</span>
                            </button>
                        </div>
                    </div>
                </form>
            {/if}

            <!-- Pasos de recuperación de contraseña: Paso 1 -->
            {#if currentStep === "forgotUser"}
                <form on:submit|preventDefault={handleForgotUser}>
                    <div class="auth-card fade-in">
                        <div class="field-group">
                            <label class="field-label" for="forgotUser">
                                Usuario o RUT de Apoderado
                            </label>
                            <div class="saas-input-wrap">
                                <span class="saas-input-icon">
                                    <i class="bi bi-person"></i>
                                </span>
                                <input
                                    id="forgotUser"
                                    class="saas-input"
                                    placeholder="Ingresa tu usuario o rut"
                                    bind:value={forgotUsername}
                                    required
                                    use:focus
                                />
                            </div>
                        </div>

                        <div class="actions-stack">
                            <button
                                type="submit"
                                class="btn-saas btn-saas-primary"
                                disabled={loading}
                            >
                                {#if loading}
                                    <span
                                        class="spinner-border spinner-border-sm"
                                        role="status"
                                        aria-hidden="true"
                                    ></span>
                                    <span>Enviando...</span>
                                {:else}
                                    <i class="bi bi-envelope"></i>
                                    <span>Enviar código</span>
                                {/if}
                            </button>
                            <button
                                type="button"
                                class="btn-saas btn-saas-ghost"
                                on:click={resetSteps}
                            >
                                <i class="bi bi-arrow-left"></i>
                                <span>Volver</span>
                            </button>
                        </div>
                    </div>
                </form>
            {/if}

            <!-- Pasos de recuperación de contraseña: Paso 2 (OTP 6 dígitos) -->
            {#if currentStep === "forgotCode"}
                <form on:submit|preventDefault={handleVerifyCode}>
                    <div class="auth-card fade-in">
                        <div class="field-group">
                            <label class="field-label" for="otp-0">
                                Código de verificación
                            </label>
                            <p class="otp-helper-text">
                                Ingresa el código de 6 dígitos enviado a tu
                                correo:
                            </p>
                            <div
                                class="otp-container"
                                on:paste={handleOtpPaste}
                            >
                                {#each otpDigits as digit, i}
                                    <input
                                        id={"otp-" + i}
                                        type="text"
                                        inputmode="numeric"
                                        pattern="[0-9]*"
                                        maxlength="1"
                                        class="otp-input {digit
                                            ? 'filled'
                                            : ''}"
                                        bind:this={otpInputs[i]}
                                        value={digit}
                                        on:input={(e) => handleOtpInput(e, i)}
                                        on:keydown={(e) =>
                                            handleOtpKeyDown(e, i)}
                                        autocomplete="one-time-code"
                                    />
                                {/each}
                            </div>

                            <!-- Contador regresivo de expiración -->
                            <div class="otp-timer">
                                {#if otpSecondsLeft > 0}
                                    <span
                                        class="otp-timer-text {otpSecondsLeft <
                                        120
                                            ? 'expiring'
                                            : ''}"
                                    >
                                        <i class="bi bi-clock"></i>
                                        El código expira en
                                        <strong>
                                            {String(
                                                Math.floor(otpSecondsLeft / 60),
                                            ).padStart(2, "0")}:{String(
                                                otpSecondsLeft % 60,
                                            ).padStart(2, "0")}
                                        </strong>
                                    </span>
                                {:else}
                                    <span class="otp-timer-text expired">
                                        <i class="bi bi-x-circle"></i>
                                        El código ha expirado.
                                    </span>
                                {/if}
                            </div>
                        </div>

                        <div class="actions-stack">
                            {#if otpSecondsLeft > 0}
                                <button
                                    type="submit"
                                    class="btn-saas btn-saas-primary"
                                >
                                    <span>Verificar código</span>
                                    <i class="bi bi-check2-circle"></i>
                                </button>
                            {:else}
                                <button
                                    type="button"
                                    class="btn-saas btn-saas-amber"
                                    on:click={resetSteps}
                                >
                                    <i class="bi bi-arrow-clockwise"></i>
                                    <span>Solicitar nuevo código</span>
                                </button>
                            {/if}
                            <button
                                type="button"
                                class="btn-saas btn-saas-ghost"
                                on:click={resetSteps}
                            >
                                <i class="bi bi-arrow-left"></i>
                                <span>Volver</span>
                            </button>
                        </div>
                    </div>
                </form>
            {/if}

            <!-- Pasos de recuperación de contraseña: Paso 3 -->
            {#if currentStep === "forgotReset"}
                <form on:submit|preventDefault={handleResetPassword}>
                    <div class="auth-card fade-in">
                        <div class="field-group">
                            <label class="field-label" for="newPassword">
                                Nueva contraseña
                            </label>
                            <div class="saas-input-wrap">
                                <span class="saas-input-icon">
                                    <i class="bi bi-lock"></i>
                                </span>
                                {#if showNewPassword}
                                    <input
                                        type="text"
                                        id="newPassword"
                                        class="saas-input"
                                        bind:value={newPassword}
                                        placeholder="Nueva contraseña"
                                        autocomplete="new-password"
                                        required
                                        use:focus
                                    />
                                {:else}
                                    <input
                                        type="password"
                                        id="newPassword"
                                        class="saas-input"
                                        bind:value={newPassword}
                                        placeholder="Nueva contraseña"
                                        autocomplete="new-password"
                                        required
                                        use:focus
                                    />
                                {/if}
                                <button
                                    type="button"
                                    class="password-toggle"
                                    on:click={() =>
                                        (showNewPassword = !showNewPassword)}
                                    aria-label={showNewPassword
                                        ? "Ocultar contraseña"
                                        : "Mostrar contraseña"}
                                    tabindex="-1"
                                >
                                    <i
                                        class="bi {showNewPassword
                                            ? 'bi-eye-slash'
                                            : 'bi-eye'}"
                                    ></i>
                                </button>
                            </div>
                        </div>

                        <div class="field-group">
                            <label class="field-label" for="confirmPassword">
                                Confirmar contraseña
                            </label>
                            <div class="saas-input-wrap">
                                <span class="saas-input-icon">
                                    <i class="bi bi-shield-lock"></i>
                                </span>
                                {#if showConfirmPassword}
                                    <input
                                        type="text"
                                        id="confirmPassword"
                                        class="saas-input"
                                        bind:value={confirmPassword}
                                        placeholder="Confirmar contraseña"
                                        autocomplete="new-password"
                                        required
                                    />
                                {:else}
                                    <input
                                        type="password"
                                        id="confirmPassword"
                                        class="saas-input"
                                        bind:value={confirmPassword}
                                        placeholder="Confirmar contraseña"
                                        autocomplete="new-password"
                                        required
                                    />
                                {/if}
                                <button
                                    type="button"
                                    class="password-toggle"
                                    on:click={() =>
                                        (showConfirmPassword =
                                            !showConfirmPassword)}
                                    aria-label={showConfirmPassword
                                        ? "Ocultar contraseña"
                                        : "Mostrar contraseña"}
                                    tabindex="-1"
                                >
                                    <i
                                        class="bi {showConfirmPassword
                                            ? 'bi-eye-slash'
                                            : 'bi-eye'}"
                                    ></i>
                                </button>
                            </div>
                        </div>

                        <div class="actions-stack">
                            <button
                                type="submit"
                                class="btn-saas btn-saas-emerald"
                                disabled={loading}
                            >
                                {#if loading}
                                    <span
                                        class="spinner-border spinner-border-sm"
                                        role="status"
                                        aria-hidden="true"
                                    ></span>
                                    <span>Actualizando...</span>
                                {:else}
                                    <i class="bi bi-check-lg"></i>
                                    <span>Cambiar contraseña</span>
                                {/if}
                            </button>
                            <button
                                type="button"
                                class="btn-saas btn-saas-ghost"
                                on:click={resetSteps}
                            >
                                <i class="bi bi-arrow-left"></i>
                                <span>Volver</span>
                            </button>
                        </div>
                    </div>
                </form>
            {/if}

            <footer class="auth-footer">
                <span>Acceso seguro • TourManager SaaS</span>
            </footer>
        </div>
    </main>
</div>

<style>
    :global(html),
    :global(body) {
        height: 100%;
        margin: 0;
        overflow-x: hidden;
        background-color: #f8fafc;
        color: #0f172a;
        font-family:
            "Inter",
            -apple-system,
            BlinkMacSystemFont,
            "Segoe UI",
            Roboto,
            sans-serif;
        -webkit-font-smoothing: antialiased;
    }

    .saas-login-shell {
        min-height: 100vh;
        width: 100%;
        display: flex;
        flex-direction: row;
        background-color: #f8fafc;
    }

    /* ==================== PANEL IZQUIERDO (BRAND SAAS) ==================== */
    .brand-panel {
        position: relative;
        flex: 0 0 46%;
        background: linear-gradient(
            155deg,
            #0b1120 0%,
            #0f172a 55%,
            #111c33 100%
        );
        color: #f8fafc;
        display: flex;
        flex-direction: column;
        padding: 40px 48px;
        overflow: hidden;
    }

    .brand-bg-grid {
        position: absolute;
        inset: 0;
        background-image: linear-gradient(
                rgba(148, 163, 184, 0.06) 1px,
                transparent 1px
            ),
            linear-gradient(
                90deg,
                rgba(148, 163, 184, 0.06) 1px,
                transparent 1px
            );
        background-size: 36px 36px;
        mask-image: radial-gradient(
            ellipse at center,
            black 40%,
            transparent 85%
        );
        -webkit-mask-image: radial-gradient(
            ellipse at center,
            black 40%,
            transparent 85%
        );
        pointer-events: none;
    }

    .brand-glow {
        position: absolute;
        border-radius: 999px;
        filter: blur(80px);
        pointer-events: none;
        opacity: 0.45;
    }

    .brand-glow-top {
        width: 360px;
        height: 360px;
        top: -110px;
        left: -90px;
        background: radial-gradient(
            circle,
            rgba(56, 189, 248, 0.45),
            transparent 70%
        );
    }

    .brand-glow-bottom {
        width: 400px;
        height: 400px;
        bottom: -140px;
        right: -120px;
        background: radial-gradient(
            circle,
            rgba(37, 99, 235, 0.45),
            transparent 70%
        );
    }

    .brand-content {
        position: relative;
        z-index: 1;
        flex: 1;
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        gap: 32px;
    }

    .brand-top-bar {
        display: flex;
        align-items: center;
        justify-content: space-between;
    }

    .saas-pill {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        padding: 6px 14px;
        border-radius: 999px;
        background: rgba(255, 255, 255, 0.06);
        border: 1px solid rgba(148, 163, 184, 0.18);
        font-size: 0.78rem;
        font-weight: 600;
        letter-spacing: 0.02em;
        color: #e2e8f0;
        backdrop-filter: blur(8px);
    }

    .saas-pill-dot {
        width: 7px;
        height: 7px;
        border-radius: 50%;
        background-color: #38bdf8;
        box-shadow: 0 0 0 3px rgba(56, 189, 248, 0.22);
    }

    .brand-hero {
        display: flex;
        flex-direction: column;
        gap: 28px;
        max-width: 460px;
        margin: auto 0;
    }

    .logo-stage {
        opacity: 0;
        transform: translateY(10px) scale(0.98);
        transition: all 0.7s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .logo-stage.loaded {
        opacity: 1;
        transform: translateY(0) scale(1);
    }

    .logo-card {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        background: rgba(255, 255, 255, 0.96);
        padding: 20px 28px;
        border-radius: 18px;
        box-shadow:
            0 20px 40px rgba(2, 6, 23, 0.35),
            0 0 0 1px rgba(255, 255, 255, 0.14);
        max-width: 100%;
    }

    .logo-img {
        max-width: 240px;
        max-height: 110px;
        width: auto;
        height: auto;
        object-fit: contain;
        display: block;
    }

    .fallback-logo-card {
        display: inline-flex;
        align-items: center;
        gap: 14px;
        padding: 14px 20px;
        border-radius: 16px;
        background: rgba(255, 255, 255, 0.06);
        border: 1px solid rgba(148, 163, 184, 0.2);
        backdrop-filter: blur(10px);
    }

    .fallback-icon-box {
        width: 46px;
        height: 46px;
        border-radius: 12px;
        background: linear-gradient(135deg, #2563eb, #38bdf8);
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 1.4rem;
        color: #ffffff;
        box-shadow: 0 8px 20px rgba(37, 99, 235, 0.35);
    }

    .fallback-brand-text {
        display: flex;
        flex-direction: column;
    }

    .fallback-brand-name {
        font-size: 1.1rem;
        font-weight: 700;
        color: #ffffff;
        letter-spacing: -0.02em;
    }

    .fallback-brand-tag {
        font-size: 0.76rem;
        color: #94a3b8;
    }

    .brand-copy {
        display: flex;
        flex-direction: column;
        gap: 10px;
    }

    .brand-headline {
        margin: 0;
        font-size: 1.85rem;
        font-weight: 700;
        line-height: 1.22;
        letter-spacing: -0.03em;
        color: #ffffff;
    }

    .brand-subcopy {
        margin: 0;
        font-size: 0.95rem;
        line-height: 1.6;
        color: #94a3b8;
    }

    .brand-features {
        display: grid;
        grid-template-columns: 1fr;
        gap: 12px;
        padding-top: 8px;
    }

    .feature-item {
        display: flex;
        align-items: center;
        gap: 14px;
        padding: 12px 16px;
        border-radius: 14px;
        background: rgba(255, 255, 255, 0.04);
        border: 1px solid rgba(148, 163, 184, 0.12);
    }

    .feature-icon {
        width: 36px;
        height: 36px;
        border-radius: 10px;
        background: rgba(56, 189, 248, 0.12);
        color: #38bdf8;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 1.05rem;
        flex-shrink: 0;
    }

    .feature-text {
        display: flex;
        flex-direction: column;
        gap: 1px;
    }

    .feature-text strong {
        font-size: 0.86rem;
        font-weight: 600;
        color: #f1f5f9;
    }

    .feature-text span {
        font-size: 0.78rem;
        color: #94a3b8;
    }

    .brand-footer {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 12px;
        padding-top: 16px;
        border-top: 1px solid rgba(148, 163, 184, 0.12);
        font-size: 0.78rem;
        color: #64748b;
    }

    .security-note {
        display: inline-flex;
        align-items: center;
        gap: 6px;
        color: #94a3b8;
    }

    .tenant-badge {
        padding: 3px 10px;
        border-radius: 6px;
        background: rgba(148, 163, 184, 0.1);
        color: #cbd5e1;
        font-weight: 600;
        font-size: 0.72rem;
        letter-spacing: 0.04em;
    }

    /* ==================== PANEL DERECHO (FORMULARIO) ==================== */
    .auth-panel {
        flex: 1;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 40px 24px;
        background: radial-gradient(
                circle at top right,
                rgba(37, 99, 235, 0.04),
                transparent 45%
            ),
            #f8fafc;
    }

    .auth-wrapper {
        width: 100%;
        max-width: 440px;
        display: flex;
        flex-direction: column;
    }

    .auth-header {
        margin-bottom: 22px;
        text-align: left;
    }

    .step-badge {
        display: inline-flex;
        align-items: center;
        padding: 4px 10px;
        border-radius: 999px;
        background: #eff6ff;
        border: 1px solid #dbeafe;
        color: #1d4ed8;
        font-size: 0.73rem;
        font-weight: 600;
        letter-spacing: 0.02em;
        margin-bottom: 12px;
    }

    .step-badge-amber {
        background: #fffbeb;
        border-color: #fde68a;
        color: #b45309;
    }

    .auth-title {
        margin: 0 0 6px 0;
        font-size: 1.75rem;
        font-weight: 700;
        color: #0f172a;
        letter-spacing: -0.025em;
        line-height: 1.2;
    }

    .auth-subtitle {
        margin: 0;
        font-size: 0.9rem;
        color: #64748b;
        line-height: 1.5;
    }

    .saas-alert {
        display: flex;
        align-items: flex-start;
        gap: 10px;
        padding: 12px 14px;
        margin-bottom: 18px;
        border-radius: 12px;
        background-color: #fef2f2;
        border: 1px solid #fecaca;
        color: #b91c1c;
        font-size: 0.86rem;
        font-weight: 500;
        line-height: 1.4;
    }

    .saas-alert i {
        font-size: 1rem;
        margin-top: 1px;
        flex-shrink: 0;
    }

    .auth-card {
        width: 100%;
        padding: 28px;
        border-radius: 18px;
        background: #ffffff;
        border: 1px solid #e2e8f0;
        box-shadow:
            0 1px 2px rgba(15, 23, 42, 0.04),
            0 12px 32px -4px rgba(15, 23, 42, 0.06);
    }

    .fade-in {
        animation: fadeIn 0.35s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    @keyframes fadeIn {
        from {
            opacity: 0;
            transform: translateY(8px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    /* ==================== SELECCIÓN INICIAL ==================== */
    .selection-prompt {
        margin: 0 0 16px 0;
        font-size: 0.85rem;
        font-weight: 600;
        color: #475569;
    }

    .method-list {
        display: flex;
        flex-direction: column;
        gap: 12px;
    }

    .method-option {
        width: 100%;
        display: flex;
        align-items: center;
        gap: 14px;
        padding: 15px 16px;
        border-radius: 14px;
        background: #ffffff;
        border: 1px solid #e2e8f0;
        text-align: left;
        cursor: pointer;
        transition: all 0.18s ease;
    }

    .method-option:hover {
        border-color: #93c5fd;
        background: #f8faff;
        transform: translateY(-1px);
        box-shadow: 0 6px 16px rgba(37, 99, 235, 0.08);
    }

    .method-option:active {
        transform: translateY(0);
    }

    .method-option-primary {
        border-color: #dbeafe;
        background: #f8faff;
    }

    .method-icon {
        width: 42px;
        height: 42px;
        border-radius: 11px;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 1.15rem;
        flex-shrink: 0;
    }

    .method-icon-primary {
        background: #2563eb;
        color: #ffffff;
        box-shadow: 0 4px 10px rgba(37, 99, 235, 0.25);
    }

    .method-icon-neutral {
        background: #f1f5f9;
        color: #334155;
        border: 1px solid #e2e8f0;
    }

    .method-body {
        flex: 1;
        display: flex;
        flex-direction: column;
        gap: 2px;
        min-width: 0;
    }

    .method-title {
        font-size: 0.93rem;
        font-weight: 600;
        color: #0f172a;
        line-height: 1.3;
    }

    .method-desc {
        font-size: 0.78rem;
        color: #64748b;
        line-height: 1.35;
    }

    .method-arrow {
        color: #94a3b8;
        font-size: 1rem;
        transition:
            transform 0.18s ease,
            color 0.18s ease;
        flex-shrink: 0;
    }

    .method-option:hover .method-arrow {
        color: #2563eb;
        transform: translateX(2px);
    }

    /* ==================== INPUTS & LABELS ==================== */
    .identity-chip {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 10px;
        padding: 8px 12px;
        margin-bottom: 18px;
        border-radius: 10px;
        background: #f8fafc;
        border: 1px solid #e2e8f0;
    }

    .identity-chip-left {
        display: flex;
        align-items: center;
        gap: 8px;
        min-width: 0;
    }

    .identity-avatar {
        width: 26px;
        height: 26px;
        border-radius: 50%;
        background: #dbeafe;
        color: #1d4ed8;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 0.78rem;
        flex-shrink: 0;
    }

    .identity-name {
        font-size: 0.85rem;
        font-weight: 600;
        color: #1e293b;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }

    .identity-change {
        background: none;
        border: none;
        padding: 2px 6px;
        font-size: 0.78rem;
        font-weight: 600;
        color: #2563eb;
        cursor: pointer;
        border-radius: 6px;
        flex-shrink: 0;
    }

    .identity-change:hover {
        background: #eff6ff;
        color: #1d4ed8;
    }

    .field-group {
        margin-bottom: 18px;
        text-align: left;
    }

    .field-label-row {
        display: flex;
        align-items: center;
        justify-content: space-between;
        margin-bottom: 6px;
    }

    .field-label {
        display: block;
        font-size: 0.83rem;
        font-weight: 600;
        color: #334155;
        margin-bottom: 6px;
    }

    .forgot-inline-link {
        background: none;
        border: none;
        padding: 0;
        font-size: 0.8rem;
        font-weight: 500;
        color: #2563eb;
        cursor: pointer;
        transition: color 0.15s ease;
    }

    .forgot-inline-link:hover {
        color: #1d4ed8;
        text-decoration: underline;
    }

    .saas-input-wrap {
        display: flex;
        align-items: center;
        background-color: #f8fafc;
        border: 1px solid #cbd5e1;
        border-radius: 11px;
        transition: all 0.18s ease;
        overflow: hidden;
    }

    .saas-input-wrap:hover {
        border-color: #94a3b8;
    }

    .saas-input-wrap:focus-within {
        background-color: #ffffff;
        border-color: #2563eb;
        box-shadow: 0 0 0 3.5px rgba(37, 99, 235, 0.14);
    }

    .saas-input-icon {
        display: flex;
        align-items: center;
        justify-content: center;
        padding-left: 14px;
        padding-right: 10px;
        color: #64748b;
        font-size: 1rem;
        flex-shrink: 0;
    }

    .saas-input-wrap:focus-within .saas-input-icon {
        color: #2563eb;
    }

    .saas-input {
        width: 100%;
        border: none;
        outline: none;
        background: transparent;
        padding: 11px 14px 11px 0;
        font-size: 0.95rem;
        color: #0f172a;
        font-family: inherit;
    }

    .saas-input::placeholder {
        color: #94a3b8;
    }

    .saas-input-code {
        letter-spacing: 0.04em;
        font-weight: 500;
    }

    .password-toggle {
        background: none;
        border: none;
        padding: 8px 12px;
        color: #64748b;
        cursor: pointer;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 1rem;
        transition: color 0.15s ease;
    }

    .password-toggle:hover {
        color: #0f172a;
    }

    /* ==================== BOTONES SAAS ==================== */
    .actions-stack {
        display: flex;
        flex-direction: column;
        gap: 10px;
        margin-top: 22px;
    }

    .btn-saas {
        width: 100%;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        gap: 8px;
        padding: 11px 18px;
        border-radius: 11px;
        font-size: 0.92rem;
        font-weight: 600;
        font-family: inherit;
        cursor: pointer;
        border: 1px solid transparent;
        transition: all 0.18s ease;
    }

    .btn-saas:disabled {
        opacity: 0.7;
        cursor: not-allowed;
        transform: none !important;
    }

    .btn-saas-primary {
        background: linear-gradient(180deg, #2563eb 0%, #1d4ed8 100%);
        color: #ffffff;
        box-shadow:
            0 1px 2px rgba(15, 23, 42, 0.1),
            0 6px 16px -4px rgba(37, 99, 235, 0.4);
    }

    .btn-saas-primary:hover:not(:disabled) {
        background: linear-gradient(180deg, #1d4ed8 0%, #1e40af 100%);
        transform: translateY(-1px);
        box-shadow:
            0 2px 4px rgba(15, 23, 42, 0.12),
            0 10px 20px -4px rgba(37, 99, 235, 0.45);
    }

    .btn-saas-emerald {
        background: linear-gradient(180deg, #10b981 0%, #059669 100%);
        color: #ffffff;
        box-shadow:
            0 1px 2px rgba(15, 23, 42, 0.08),
            0 6px 16px -4px rgba(16, 185, 129, 0.38);
    }

    .btn-saas-emerald:hover:not(:disabled) {
        background: linear-gradient(180deg, #059669 0%, #047857 100%);
        transform: translateY(-1px);
        box-shadow:
            0 2px 4px rgba(15, 23, 42, 0.1),
            0 10px 20px -4px rgba(16, 185, 129, 0.45);
    }

    .btn-saas-amber {
        background: linear-gradient(180deg, #f59e0b 0%, #d97706 100%);
        color: #ffffff;
        box-shadow: 0 6px 16px -4px rgba(245, 158, 11, 0.38);
    }

    .btn-saas-amber:hover:not(:disabled) {
        background: linear-gradient(180deg, #d97706 0%, #b45309 100%);
        transform: translateY(-1px);
    }

    .btn-saas-ghost {
        background: transparent;
        color: #64748b;
        border-color: transparent;
        padding: 9px 14px;
        font-size: 0.86rem;
        font-weight: 500;
    }

    .btn-saas-ghost:hover:not(:disabled) {
        background: #f1f5f9;
        color: #0f172a;
    }

    /* ==================== OTP 6 DÍGITOS ==================== */
    .otp-helper-text {
        margin: 0 0 12px 0;
        font-size: 0.83rem;
        color: #64748b;
        line-height: 1.45;
    }

    .otp-container {
        display: grid;
        grid-template-columns: repeat(6, 1fr);
        gap: 8px;
        margin: 8px 0 14px 0;
    }

    .otp-input {
        width: 100%;
        height: 52px;
        text-align: center;
        font-size: 1.35rem;
        font-weight: 700;
        color: #0f172a;
        background-color: #f8fafc;
        border: 1.5px solid #cbd5e1;
        border-radius: 12px;
        transition: all 0.18s ease;
        outline: none;
        font-variant-numeric: tabular-nums;
    }

    .otp-input.filled {
        border-color: #93c5fd;
        background-color: #f8faff;
    }

    .otp-input:focus {
        border-color: #2563eb;
        background-color: #ffffff;
        box-shadow: 0 0 0 3.5px rgba(37, 99, 235, 0.15);
        transform: translateY(-1px);
    }

    .otp-timer {
        display: flex;
        justify-content: center;
        margin-top: 4px;
        font-size: 0.8rem;
    }

    .otp-timer-text {
        display: inline-flex;
        align-items: center;
        gap: 6px;
        padding: 5px 12px;
        border-radius: 999px;
        background-color: #f1f5f9;
        color: #475569;
        font-weight: 500;
    }

    .otp-timer-text.expiring {
        background-color: #fff7ed;
        color: #c2410c;
        font-weight: 600;
        animation: pulse-warning 1.2s ease-in-out infinite;
    }

    .otp-timer-text.expired {
        background-color: #fef2f2;
        color: #dc2626;
        font-weight: 600;
    }

    @keyframes pulse-warning {
        0%,
        100% {
            opacity: 1;
        }
        50% {
            opacity: 0.7;
        }
    }

    .auth-footer {
        margin-top: 22px;
        text-align: center;
        font-size: 0.76rem;
        color: #94a3b8;
    }

    /* ==================== RESPONSIVE ==================== */
    @media (max-width: 991px) {
        .saas-login-shell {
            flex-direction: column;
        }

        .brand-panel {
            flex: none;
            padding: 24px 20px;
        }

        .brand-content {
            gap: 18px;
        }

        .brand-hero {
            gap: 16px;
            max-width: 100%;
            align-items: center;
            text-align: center;
        }

        .brand-headline {
            font-size: 1.35rem;
        }

        .brand-subcopy,
        .brand-features,
        .brand-footer {
            display: none;
        }

        .logo-card {
            padding: 14px 20px;
            border-radius: 14px;
        }

        .logo-img {
            max-width: 180px;
            max-height: 76px;
        }

        .auth-panel {
            padding: 28px 16px 36px;
            align-items: flex-start;
        }

        .auth-header {
            text-align: center;
        }

        .auth-title {
            font-size: 1.5rem;
        }

        .auth-card {
            padding: 22px 18px;
        }

        .otp-input {
            height: 46px;
            font-size: 1.15rem;
        }
    }
</style>
