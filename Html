<!DOCTYPE html>
<html lang="es" translate="no">
<head>
  <meta charset="UTF-8" />
  <meta name="google" content="notranslate" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SAP PM/MM - Control de Mantenimiento, Flota en Renta e Inventarios</title>
  <style>
    :root {
      --sap-header: #1d2d3e;
      --sap-blue: #0a6ed1;
      --sap-blue-hover: #0854a0;
      --sap-bg: #f3f4f6;
      --sap-card: #ffffff;
      --sap-border: #d9d9d9;
      --sap-text: #1d2d3e;
      --sap-muted: #556b82;
      --danger: #bb0000;
      --danger-bg: #ffebeb;
      --warn: #b45309;
      --warn-bg: #fef3c7;
      --ok: #107e3e;
      --ok-bg: #e5f5ec;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; }
    body { background: var(--sap-bg); color: var(--sap-text); font-size: 13px; }

    /* Login */
    #login-screen {
      display: flex; align-items: center; justify-content: center; min-height: 100vh;
      background: linear-gradient(135deg, #1d2d3e 0%, #0a6ed1 100%); padding: 20px;
    }
    .login-box {
      background: #fff; width: 100%; max-width: 400px; border-radius: 8px;
      box-shadow: 0 12px 30px rgba(0,0,0,0.3); overflow: hidden;
    }
    .login-header { background: var(--sap-header); color: #fff; padding: 22px; }
    .login-header h2 { font-size: 18px; letter-spacing: 0.5px; }
    .login-header p { font-size: 12px; color: #b0c4de; margin-top: 4px; }
    .login-body { padding: 24px; }
    .form-group { margin-bottom: 14px; }
    .form-group label { display: block; font-weight: 600; margin-bottom: 5px; font-size: 12px; color: var(--sap-muted); }
    .form-group input, .form-group select, .form-group textarea {
      width: 100%; padding: 9px 10px; border: 1px solid var(--sap-border); border-radius: 4px; font-size: 13px;
    }
    .form-group input:focus, .form-group select:focus, .form-group textarea:focus { outline: none; border-color: var(--sap-blue); }

    /* Buttons */
    .btn {
      display: inline-flex; align-items: center; justify-content: center; gap: 6px;
      padding: 8px 14px; border: none; border-radius: 4px; cursor: pointer; font-weight: 600; font-size: 12px;
      transition: 0.15s; text-decoration: none;
    }
    .btn-primary { background: var(--sap-blue); color: #fff; }
    .btn-primary:hover { background: var(--sap-blue-hover); }
    .btn-success { background: var(--ok); color: #fff; }
    .btn-danger { background: var(--danger); color: #fff; }
    .btn-secondary { background: #e5e7eb; color: #1f2937; }
    .btn-secondary:hover { background: #d1d5db; }
    .btn-sm { padding: 5px 9px; font-size: 11px; }
    .btn-block { width: 100%; padding: 11px; font-size: 14px; }

    /* App Layout */
    #app-screen { display: none; min-height: 100vh; flex-direction: column; }
    .topbar {
      background: var(--sap-header); color: #fff; padding: 10px 18px;
      display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 10px;
      position: sticky; top: 0; z-index: 100;
    }
    .brand { display: flex; align-items: center; gap: 10px; font-weight: 700; font-size: 15px; }
    .sap-badge { background: var(--sap-blue); padding: 3px 8px; border-radius: 4px; font-size: 12px; }
    .topbar-actions { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }
    .user-pill { background: rgba(255,255,255,0.12); padding: 5px 10px; border-radius: 20px; font-size: 12px; }

    .main-container { display: flex; flex: 1; }
    .sidebar {
      width: 240px; background: #fff; border-right: 1px solid var(--sap-border); padding: 14px 0; flex-shrink: 0;
    }
    .nav-section { font-size: 11px; font-weight: 700; color: var(--sap-muted); padding: 10px 18px 4px; text-transform: uppercase; }
    .nav-item {
      display: flex; align-items: center; justify-content: space-between;
      padding: 10px 18px; color: var(--sap-text); cursor: pointer; font-weight: 500; border-left: 3px solid transparent;
    }
    .nav-item:hover { background: #f0f4f8; }
    .nav-item.active { background: #e8f1fa; color: var(--sap-blue); border-left-color: var(--sap-blue); font-weight: 700; }
    .badge-count { background: var(--danger); color: #fff; border-radius: 10px; padding: 1px 7px; font-size: 11px; font-weight: 700; }
    .badge-count.warn { background: #d97706; }

    .content { flex: 1; padding: 20px; overflow-x: auto; }
    .page-header {
      display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 12px;
      margin-bottom: 18px; padding-bottom: 12px; border-bottom: 1px solid var(--sap-border);
    }
    .page-header h1 { font-size: 19px; color: var(--sap-header); }
    .page-header p { font-size: 12px; color: var(--sap-muted); margin-top: 2px; }
    .toolbar { display: flex; flex-wrap: wrap; gap: 8px; }

    /* KPI Cards */
    .kpi-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 14px; margin-bottom: 20px; }
    .kpi-card {
      background: var(--sap-card); border: 1px solid var(--sap-border); border-radius: 6px; padding: 15px;
      border-top: 4px solid var(--sap-blue);
    }
    .kpi-card.danger { border-top-color: var(--danger); }
    .kpi-card.warn { border-top-color: #d97706; }
    .kpi-card.ok { border-top-color: var(--ok); }
    .kpi-title { font-size: 12px; color: var(--sap-muted); font-weight: 600; }
    .kpi-value { font-size: 26px; font-weight: 700; margin: 6px 0; }
    .kpi-sub { font-size: 11px; color: var(--sap-muted); }

    /* Cards & Tables */
    .card { background: var(--sap-card); border: 1px solid var(--sap-border); border-radius: 6px; padding: 16px; margin-bottom: 18px; }
    .card-header { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 10px; margin-bottom: 12px; }
    .card-header h3 { font-size: 15px; }
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; min-width: 650px; }
    th, td { text-align: left; padding: 9px 10px; border-bottom: 1px solid #ececec; font-size: 12px; }
    th { background: #f8fafc; color: var(--sap-muted); font-weight: 700; text-transform: uppercase; font-size: 11px; }
    tr:hover { background: #f9fbfd; }

    .tag { display: inline-block; padding: 3px 8px; border-radius: 4px; font-size: 11px; font-weight: 700; }
    .tag-danger { background: var(--danger-bg); color: var(--danger); }
    .tag-warn { background: var(--warn-bg); color: var(--warn); }
    .tag-ok { background: var(--ok-bg); color: var(--ok); }
    .tag-info { background: #e0f2fe; color: #0369a1; }

    .client-group-box {
      border: 1px solid #bae6fd; background: #f0f9ff; border-radius: 6px; padding: 12px; margin-bottom: 10px;
    }

    /* Modals */
    .modal-backdrop {
      display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.55);
      align-items: center; justify-content: center; z-index: 999; padding: 16px;
    }
    .modal {
      background: #fff; width: 100%; max-width: 560px; border-radius: 8px; max-height: 90vh; overflow-y: auto;
      box-shadow: 0 15px 35px rgba(0,0,0,0.25);
    }
    .modal-head {
      background: var(--sap-header); color: #fff; padding: 14px 18px;
      display: flex; justify-content: space-between; align-items: center;
    }
    .modal-close { background: none; border: none; color: #fff; font-size: 18px; cursor: pointer; }
    .modal-body { padding: 18px; }
    .modal-foot { padding: 12px 18px; background: #f8fafc; border-top: 1px solid var(--sap-border); display: flex; justify-content: flex-end; gap: 8px; }
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .comp-row { display: grid; grid-template-columns: 2fr 1fr 1fr auto; gap: 6px; margin-bottom: 6px; align-items: center; }

    .section-view { display: none; }
    .section-view.active { display: block; }

    @media (max-width: 820px) {
      .main-container { flex-direction: column; }
      .sidebar { width: 100%; display: flex; overflow-x: auto; padding: 6px; border-right: none; border-bottom: 1px solid var(--sap-border); }
      .nav-section { display: none; }
      .nav-item { white-space: nowrap; border-left: none; border-bottom: 3px solid transparent; padding: 8px 12px; gap: 6px; }
      .nav-item.active { border-bottom-color: var(--sap-blue); }
      .grid-2 { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

  <!-- PANTALLA DE LOGIN -->
  <div id="login-screen">
    <div class="login-box">
      <div class="login-header">
        <h2>SAP PM / MM — FLOTA &amp; RENTA</h2>
        <p>Control de Mantenimiento, Horómetros, Rutas e Inventario</p>
      </div>
      <div class="login-body">
        <div class="form-group">
          <label>Usuario (SU01)</label>
          <input type="text" id="login-user" value="admin" autocomplete="off" />
        </div>
        <div class="form-group">
          <label>Contraseña</label>
          <input type="password" id="login-pass" value="admin123" />
        </div>
        <p id="login-error" style="color:var(--danger); font-size:12px; margin-bottom:10px; display:none;"></p>
        <button type="button" class="btn btn-primary btn-block" onclick="handleLogin()">Iniciar Sesión</button>
        <div style="margin-top:14px; padding:10px; background:#f8fafc; border-radius:4px; font-size:11px; color:var(--sap-muted);">
          <strong>Acceso Inicial Administrador:</strong><br>
          Usuario: <code>admin</code> | Contraseña: <code>admin123</code><br>
          <em>(Dentro del sistema puedes cambiar contraseñas y crear usuarios para tus mecánicos y almacenistas).</em>
        </div>
      </div>
    </div>
  </div>

  <!-- APLICACIÓN PRINCIPAL -->
  <div id="app-screen">
    <header class="topbar">
      <div class="brand">
        <span class="sap-badge">SAP PM/MM</span>
        <span>Gestión de Flota en Renta &amp; Almacén</span>
      </div>
      <div class="topbar-actions">
      
