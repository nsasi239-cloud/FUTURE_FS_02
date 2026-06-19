/* ==========================================================================
   VERTEX CRM CSS DESIGN SYSTEM
   ========================================================================== */
/* 1. CSS VARIABLES & RESET */
:root {
  --font-family: 'Outfit', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  
  /* Color Palette - Vibrant Dark Theme */
  --bg-main: #0a0d16;
  --bg-sidebar: #070910;
  --bg-card: rgba(18, 22, 37, 0.7);
  --bg-card-hover: rgba(26, 32, 53, 0.85);
  --border-color: rgba(255, 255, 255, 0.06);
  --border-focus: rgba(124, 58, 237, 0.5);
  
  --text-primary: #f3f4f6;
  --text-secondary: #9ca3af;
  --text-muted: #6b7280;
  
  /* Brand Gradients & Accents */
  --color-primary: #7c3aed; /* Deep purple */
  --color-secondary: #06b6d4; /* Cyan */
  --grad-primary: linear-gradient(135deg, #7c3aed 0%, #a855f7 100%);
  --grad-cyan: linear-gradient(135deg, #06b6d4 0%, #0891b2 100%);
  --grad-green: linear-gradient(135deg, #10b981 0%, #059669 100%);
  --grad-yellow: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
  --grad-red: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
  
  /* Status Colors */
  --status-new-bg: rgba(245, 158, 11, 0.15);
  --status-new-text: #fbbf24;
  --status-contacted-bg: rgba(124, 58, 237, 0.15);
  --status-contacted-text: #a78bfa;
  --status-converted-bg: rgba(16, 185, 129, 0.15);
  --status-converted-text: #34d399;
  --status-lost-bg: rgba(239, 68, 68, 0.15);
  --status-lost-text: #f87171;
  
  /* Box Shadows */
  --shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.15);
  --shadow-md: 0 8px 30px rgba(0, 0, 0, 0.3);
  --shadow-lg: 0 12px 40px rgba(0, 0, 0, 0.4);
  --shadow-glow: 0 0 15px rgba(124, 58, 237, 0.3);
  
  /* Transition speeds */
  --transition-fast: 0.2s cubic-bezier(0.4, 0, 0.2, 1);
  --transition-normal: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
body {
  font-family: var(--font-family);
  background-color: var(--bg-main);
  color: var(--text-primary);
  min-height: 100vh;
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}
/* Custom Scrollbar */
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}
::-webkit-scrollbar-track {
  background: var(--bg-main);
}
::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.1);
  border-radius: 4px;
}
::-webkit-scrollbar-thumb:hover {
  background: var(--color-primary);
}
/* Helper Utilities */
.hidden { display: none !important; }
.text-right { text-align: right; }
.text-center { text-align: center; }
.py-4 { padding-top: 1.5rem; padding-bottom: 1.5rem; }
.mt-1 { margin-top: 0.25rem; }
.mt-3 { margin-top: 1rem; }
.mt-4 { margin-top: 1.5rem; }
.full-width { grid-column: span 2 !important; }
/* 2. BASE COMPONENT STYLES: Glassmorphism & Inputs */
.glass {
  background: var(--bg-card);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid var(--border-color);
  border-radius: 16px;
  box-shadow: var(--shadow-md);
  transition: transform var(--transition-fast), border-color var(--transition-fast), background-color var(--transition-fast);
}
.glass:hover {
  background: var(--bg-card-hover);
  border-color: rgba(255, 255, 255, 0.1);
}
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-family: var(--font-family);
  font-size: 0.9rem;
  font-weight: 600;
  padding: 10px 18px;
  border-radius: 10px;
  border: none;
  cursor: pointer;
  transition: all var(--transition-fast);
  text-decoration: none;
}
.btn-primary {
  background: var(--grad-primary);
  color: #fff;
  box-shadow: 0 4px 15px rgba(124, 58, 237, 0.3);
}
.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(124, 58, 237, 0.5), var(--shadow-glow);
}
.btn-primary:active { transform: translateY(0); }
.btn-secondary {
  background: rgba(255, 255, 255, 0.05);
  color: var(--text-primary);
  border: 1px solid var(--border-color);
}
.btn-secondary:hover {
  background: rgba(255, 255, 255, 0.1);
  border-color: rgba(255, 255, 255, 0.2);
}
.btn-danger {
  background: var(--grad-red);
  color: #fff;
}
.btn-danger:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 15px rgba(239, 68, 68, 0.4);
}
.btn-sm {
  padding: 6px 12px;
  font-size: 0.8rem;
  border-radius: 8px;
}
.btn-block { width: 100%; }
.btn-link {
  background: none;
  border: none;
  color: var(--color-secondary);
  font-weight: 500;
  cursor: pointer;
  padding: 4px;
}
.btn-link:hover { text-decoration: underline; color: #22d3ee; }
/* Form inputs styling */
label {
  display: block;
  font-size: 0.85rem;
  font-weight: 500;
  color: var(--text-secondary);
  margin-bottom: 6px;
  letter-spacing: 0.5px;
}
input, textarea, select {
  width: 100%;
  padding: 10px 14px;
  background: rgba(7, 9, 16, 0.6);
  border: 1px solid var(--border-color);
  border-radius: 10px;
  color: var(--text-primary);
  font-family: var(--font-family);
  font-size: 0.9rem;
  transition: all var(--transition-fast);
}
input::placeholder, textarea::placeholder {
  color: var(--text-muted);
}
input:focus, textarea:focus, select:focus {
  outline: none;
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(124, 58, 237, 0.15);
  background: rgba(7, 9, 16, 0.8);
}
.input-with-icon {
  position: relative;
}
.input-with-icon i {
  position: absolute;
  left: 14px;
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-muted);
  font-size: 0.95rem;
}
.input-with-icon input {
  padding-left: 40px;
}
.select-wrapper {
  position: relative;
}
.select-wrapper select {
  appearance: none;
  -webkit-appearance: none;
  padding-right: 40px;
}
.select-wrapper::after {
  content: '\f107';
  font-family: 'FontAwesome';
  position: absolute;
  right: 14px;
  bottom: 11px;
  color: var(--text-muted);
  pointer-events: none;
  font-size: 0.85rem;
}
.required { color: #ef4444; }
/* 3. LOGIN SCREEN */
.login-screen {
  position: fixed;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: var(--bg-main);
  z-index: 1000;
  padding: 20px;
  overflow: hidden;
}
.login-background-glow {
  position: absolute;
  width: 600px;
  height: 600px;
  background: radial-gradient(circle, rgba(124, 58, 237, 0.12) 0%, rgba(6, 182, 212, 0.05) 50%, rgba(0,0,0,0) 100%);
  border-radius: 50%;
  filter: blur(80px);
  animation: float-glow 10s ease-in-out infinite alternate;
}
@keyframes float-glow {
  0% { transform: translate(-5%, -5%) scale(1); }
  100% { transform: translate(5%, 5%) scale(1.1); }
}
.login-card {
  width: 100%;
  max-width: 440px;
  padding: 40px;
  position: relative;
  z-index: 10;
}
.login-header {
  text-align: center;
  margin-bottom: 30px;
}
.logo {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 16px;
}
.logo-icon {
  width: 38px;
  height: 38px;
  background: var(--grad-primary);
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fff;
  font-size: 1.1rem;
}
.logo span {
  font-size: 1.3rem;
  font-weight: 800;
  letter-spacing: 1px;
  background: linear-gradient(135deg, #fff 0%, var(--text-secondary) 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
.login-header h2 {
  font-size: 1.6rem;
  font-weight: 700;
  margin-bottom: 6px;
}
.login-header p {
  color: var(--text-secondary);
  font-size: 0.85rem;
}
.login-form .form-group {
  margin-bottom: 20px;
}
.login-error {
  background: rgba(239, 68, 68, 0.1);
  border: 1px solid rgba(239, 68, 68, 0.2);
  padding: 10px 14px;
  border-radius: 8px;
  color: #f87171;
  font-size: 0.85rem;
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 20px;
}
.login-footer {
  margin-top: 30px;
  text-align: center;
  font-size: 0.8rem;
  color: var(--text-muted);
  border-top: 1px solid var(--border-color);
  padding-top: 20px;
}
.login-footer p:first-of-type {
  margin-bottom: 4px;
}
/* 4. APP LAYOUT SHELL */
.app-shell {
  display: flex;
  min-height: 100vh;
}
/* SIDEBAR */
.sidebar {
  width: 260px;
  background: var(--bg-sidebar);
  border-right: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  position: fixed;
  top: 0;
  bottom: 0;
  left: 0;
  z-index: 100;
}
.sidebar-header {
  padding: 24px;
  border-bottom: 1px solid var(--border-color);
}
.sidebar-menu {
  flex-grow: 1;
  padding: 24px 16px;
}
.sidebar-menu ul {
  list-style: none;
}
.sidebar-menu li {
  margin-bottom: 8px;
}
.menu-item {
  display: flex;
  align-items: center;
  gap: 12px;
  color: var(--text-secondary);
  padding: 12px 16px;
  border-radius: 10px;
  font-weight: 500;
  font-size: 0.95rem;
  transition: all var(--transition-fast);
}
.menu-item i {
  font-size: 1.05rem;
  transition: transform var(--transition-fast);
}
.menu-item:hover {
  color: var(--text-primary);
  background: rgba(255, 255, 255, 0.03);
}
.menu-item:hover i { transform: scale(1.1); }
.menu-item.active {
  color: #fff;
  background: rgba(124, 58, 237, 0.15);
  border-left: 3px solid var(--color-primary);
  box-shadow: inset 5px 0 15px rgba(124, 58, 237, 0.05);
}
.sidebar-footer {
  padding: 16px;
  border-top: 1px solid var(--border-color);
}
.admin-user-info {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
  padding: 8px;
}
.admin-user-info .avatar {
  font-size: 2.2rem;
  color: var(--color-primary);
  background: rgba(124, 58, 237, 0.1);
  width: 42px;
  height: 42px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}
.user-details {
  display: flex;
  flex-direction: column;
}
.user-name {
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--text-primary);
}
.user-role {
  font-size: 0.75rem;
  color: var(--text-muted);
}
.btn-logout {
  background: rgba(239, 68, 68, 0.05);
  color: #ef4444;
  border: 1px solid rgba(239, 68, 68, 0.15);
}
.btn-logout:hover {
  background: rgba(239, 68, 68, 0.15);
  border-color: rgba(239, 68, 68, 0.3);
}
/* MAIN CONTENT PANEL */
.main-content {
  flex-grow: 1;
  margin-left: 260px; /* same as sidebar width */
  padding: 32px 40px;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}
.content-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 28px;
  padding-bottom: 16px;
  border-bottom: 1px solid var(--border-color);
}
.header-left h1 {
  font-size: 1.8rem;
  font-weight: 700;
  letter-spacing: -0.5px;
}
.header-right {
  display: flex;
  align-items: center;
  gap: 20px;
}
.live-indicator-container {
  display: flex;
  align-items: center;
  gap: 8px;
}
.pulse-dot {
  width: 8px;
  height: 8px;
  background-color: #10b981;
  border-radius: 50%;
  box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.7);
  animation: pulse 1.6s infinite;
}
@keyframes pulse {
  0% {
    transform: scale(0.95);
    box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.7);
  }
  70% {
    transform: scale(1);
    box-shadow: 0 0 0 6px rgba(16, 185, 129, 0);
  }
  100% {
    transform: scale(0.95);
    box-shadow: 0 0 0 0 rgba(16, 185, 129, 0);
  }
}
.indicator-text {
  font-size: 0.78rem;
  font-weight: 500;
  color: var(--text-secondary);
  letter-spacing: 0.5px;
}
.content-body {
  flex-grow: 1;
}
.content-view {
  animation: fadeIn 0.4s ease;
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(6px); }
  to { opacity: 1; transform: translateY(0); }
}
/* 5. VIEW: DASHBOARD (ANALYTICS & METRICS) */
.metrics-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 20px;
  margin-bottom: 28px;
}
.metric-card {
  padding: 20px;
  display: flex;
  align-items: center;
  gap: 16px;
}
.metric-icon {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.25rem;
}
.metric-icon.blue { background: rgba(59, 130, 246, 0.1); color: #60a5fa; }
.metric-icon.yellow { background: rgba(245, 158, 11, 0.1); color: #fbbf24; }
.metric-icon.purple { background: rgba(124, 58, 237, 0.1); color: #a78bfa; }
.metric-icon.green { background: rgba(16, 185, 129, 0.1); color: #34d399; }
.metric-icon.cyan { background: rgba(6, 182, 212, 0.1); color: #22d3ee; }
.metric-details {
  display: flex;
  flex-direction: column;
}
.metric-label {
  font-size: 0.78rem;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 2px;
}
.metric-val {
  font-size: 1.4rem;
  font-weight: 700;
}
/* CHARTS GRID */
.charts-grid {
  display: grid;
  grid-template-columns: 3fr 2fr;
  gap: 24px;
  margin-bottom: 28px;
}
.chart-card {
  padding: 24px;
}
.chart-header {
  margin-bottom: 20px;
}
.chart-header h3 {
  font-size: 1.05rem;
  font-weight: 600;
}
.chart-header p {
  font-size: 0.8rem;
  color: var(--text-muted);
}
.chart-container {
  height: 240px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}
.loading-placeholder {
  color: var(--text-muted);
  font-size: 0.85rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
}
/* SVG Chart Specific Styles */
svg.analytics-chart {
  width: 100%;
  height: 100%;
}
.chart-grid-line {
  stroke: rgba(255, 255, 255, 0.04);
  stroke-dasharray: 4 4;
}
.chart-axis-line {
  stroke: rgba(255, 255, 255, 0.1);
}
.chart-axis-text {
  fill: var(--text-secondary);
  font-size: 9px;
  font-family: var(--font-family);
}
.chart-line {
  stroke: url(#chart-gradient);
  stroke-width: 3;
  stroke-linecap: round;
  fill: none;
}
.chart-area {
  fill: url(#area-gradient);
}
.chart-point {
  fill: var(--color-secondary);
  stroke: var(--bg-main);
  stroke-width: 2;
  transition: r var(--transition-fast);
}
.chart-point:hover {
  r: 6;
  fill: var(--text-primary);
  cursor: pointer;
}
.chart-bar {
  fill: url(#bar-gradient);
  rx: 4;
  transition: opacity var(--transition-fast);
}
.chart-bar:hover {
  opacity: 0.85;
}
/* DASHBOARD LISTS GRID */
.dashboard-lists-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 24px;
}
.list-card {
  padding: 24px;
}
.list-card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 18px;
}
.list-card-header h3 {
  font-size: 1.05rem;
  font-weight: 600;
}
.recent-leads-list, .recent-notes-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.recent-lead-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid var(--border-color);
  transition: all var(--transition-fast);
  cursor: pointer;
}
.recent-lead-item:hover {
  background: rgba(255, 255, 255, 0.05);
  transform: translateX(4px);
}
.lead-item-left {
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.lead-item-name {
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--text-primary);
}
.lead-item-company {
  font-size: 0.78rem;
  color: var(--text-muted);
}
.lead-item-right {
  display: flex;
  align-items: center;
  gap: 12px;
}
/* Status badge styling */
.status-badge {
  display: inline-flex;
  padding: 4px 10px;
  font-size: 0.75rem;
  font-weight: 600;
  border-radius: 20px;
  text-transform: capitalize;
}
.status-badge.new { background: var(--status-new-bg); color: var(--status-new-text); }
.status-badge.contacted { background: var(--status-contacted-bg); color: var(--status-contacted-text); }
.status-badge.converted { background: var(--status-converted-bg); color: var(--status-converted-text); }
.status-badge.lost { background: var(--status-lost-bg); color: var(--status-lost-text); }
.recent-note-item {
  padding: 12px 16px;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.01);
  border: 1px solid var(--border-color);
  font-size: 0.82rem;
}
.note-item-header {
  display: flex;
  justify-content: space-between;
  color: var(--text-muted);
  font-size: 0.75rem;
  margin-bottom: 6px;
}
.note-item-author {
  font-weight: 600;
  color: var(--text-secondary);
}
.note-item-content {
  color: var(--text-primary);
  line-height: 1.4;
}
/* 6. VIEW: LEADS LIST */
.filters-card {
  padding: 20px 24px;
  margin-bottom: 24px;
}
.filter-group-row {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1fr;
  gap: 16px;
  align-items: flex-end;
}
.search-input-wrapper {
  position: relative;
}
.search-input-wrapper i {
  position: absolute;
  left: 14px;
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-muted);
}
.search-input-wrapper input {
  padding-left: 40px;
}
.table-card {
  padding: 12px;
  overflow: hidden;
}
.table-responsive {
  width: 100%;
  overflow-x: auto;
}
.leads-table {
  width: 100%;
  border-collapse: collapse;
  text-align: left;
}
.leads-table th {
  padding: 14px 20px;
  font-size: 0.8rem;
  font-weight: 600;
  text-transform: uppercase;
  color: var(--text-secondary);
  letter-spacing: 0.5px;
  border-bottom: 1px solid var(--border-color);
}
.leads-table td {
  padding: 16px 20px;
  font-size: 0.88rem;
  color: var(--text-primary);
  border-bottom: 1px solid rgba(255, 255, 255, 0.02);
}
.leads-table tr {
  transition: background-color var(--transition-fast);
}
.leads-table tbody tr {
  cursor: pointer;
}
.leads-table tbody tr:hover {
  background-color: rgba(255, 255, 255, 0.02);
}
.leads-table tr:last-child td {
  border-bottom: none;
}
.lead-table-name-cell {
  display: flex;
  flex-direction: column;
}
.lead-table-email {
  font-size: 0.78rem;
  color: var(--text-muted);
}
.lead-company-name {
  font-weight: 500;
}
.lead-source-label {
  font-size: 0.82rem;
  color: var(--text-secondary);
  background: rgba(255, 255, 255, 0.04);
  padding: 2px 8px;
  border-radius: 6px;
  display: inline-block;
}
.btn-actions-cell {
  background: rgba(255, 255, 255, 0.04);
  width: 32px;
  height: 32px;
  border-radius: 8px;
  border: 1px solid var(--border-color);
  color: var(--text-secondary);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: all var(--transition-fast);
}
.btn-actions-cell:hover {
  background: var(--color-primary);
  color: #fff;
  border-color: var(--color-primary);
}
.table-footer {
  padding: 14px 20px;
  border-top: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  font-size: 0.8rem;
  color: var(--text-muted);
}
/* 7. VIEW: ADD LEAD FORM */
.form-container-card {
  max-width: 800px;
  margin: 0 auto;
  padding: 36px;
}
.form-card-header {
  margin-bottom: 28px;
}
.form-card-header h2 {
  font-size: 1.4rem;
  font-weight: 700;
  margin-bottom: 4px;
}
.form-card-header p {
  color: var(--text-secondary);
  font-size: 0.85rem;
}
.crm-form .form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}
.border-input select {
  background-color: rgba(7, 9, 16, 0.6);
  border-radius: 10px;
}
.form-actions {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  border-top: 1px solid var(--border-color);
  padding-top: 24px;
}
/* 8. VIEW: CONTACT FORM SIMULATION */
.sim-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 32px;
  align-items: start;
}
.sim-info-card {
  padding: 32px;
}
.api-tag {
  display: inline-block;
  background: rgba(6, 182, 212, 0.12);
  color: #22d3ee;
  font-size: 0.7rem;
  font-weight: 700;
  padding: 4px 8px;
  border-radius: 6px;
  letter-spacing: 1px;
  margin-bottom: 12px;
}
.sim-header h2 {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 8px;
}
.sim-header p {
  font-size: 0.88rem;
  color: var(--text-secondary);
  line-height: 1.5;
  margin-bottom: 24px;
}
.code-snippet-box {
  background: #03050a;
  border: 1px solid var(--border-color);
  border-radius: 12px;
  overflow: hidden;
  margin-bottom: 24px;
}
.snippet-header {
  background: rgba(255,255,255,0.02);
  padding: 8px 16px;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.72rem;
  color: var(--text-muted);
}
.btn-copy-code {
  background: none;
  border: none;
  color: var(--text-secondary);
  cursor: pointer;
}
.btn-copy-code:hover { color: #fff; }
.code-snippet-box pre {
  padding: 16px;
  overflow-x: auto;
}
.code-snippet-box code {
  font-family: 'Consolas', 'Monaco', monospace;
  font-size: 0.8rem;
  color: #a78bfa;
}
.integration-features {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.feature-item {
  display: flex;
  gap: 16px;
  align-items: flex-start;
}
.feature-item .f-icon {
  width: 36px;
  height: 36px;
  background: rgba(124, 58, 237, 0.1);
  color: var(--color-primary);
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
  flex-shrink: 0;
}
.f-text h4 {
  font-size: 0.88rem;
  font-weight: 600;
  margin-bottom: 2px;
}
.f-text p {
  font-size: 0.78rem;
  color: var(--text-muted);
  line-height: 1.4;
}
/* Simulated browser client container */
.sim-form-card {
  background: #f8fafc;
  color: #1e293b;
  border-radius: 16px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.5);
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.05);
}
.sim-form-header {
  background: #e2e8f0;
  border-bottom: 1px solid #cbd5e1;
}
.sim-browser-bar {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 10px 16px;
}
.sim-browser-bar .dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
}
.sim-browser-bar .dot.red { background-color: #ef4444; }
.sim-browser-bar .dot.yellow { background-color: #eab308; }
.sim-browser-bar .dot.green { background-color: #22c55e; }
.address-bar {
  background: #ffffff;
  padding: 4px 16px;
  border-radius: 6px;
  font-size: 0.72rem;
  color: #64748b;
  flex-grow: 1;
  margin-left: 14px;
  display: flex;
  align-items: center;
  gap: 6px;
}
.mock-website-hero {
  padding: 30px;
  text-align: center;
  background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
  color: #fff;
}
.mock-website-hero h3 {
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 6px;
}
.mock-website-hero p {
  font-size: 0.8rem;
  color: #94a3b8;
}
.sim-form-body {
  padding: 30px;
}
.sim-form-body label {
  color: #475569;
}
.sim-form-body input, .sim-form-body textarea {
  background: #ffffff;
  border: 1px solid #cbd5e1;
  color: #1e293b;
}
.sim-form-body input:focus, .sim-form-body textarea:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.15);
  background: #ffffff;
}
.sim-form-body .form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}
.sim-form-body .form-group {
  margin-bottom: 16px;
}
.mock-btn {
  background: linear-gradient(135deg, #2563eb 0%, #1d4ed8 100%);
  color: #fff;
  box-shadow: 0 4px 10px rgba(37, 99, 235, 0.2);
  margin-top: 10px;
}
.mock-btn:hover {
  background: linear-gradient(135deg, #1d4ed8 0%, #1e40af 100%);
  transform: translateY(-1px);
  box-shadow: 0 6px 15px rgba(37, 99, 235, 0.4);
}
/* Success Form animation */
.success-overlay {
  text-align: center;
  padding: 40px 20px;
  animation: scaleUp 0.3s ease;
}
@keyframes scaleUp {
  from { transform: scale(0.9); opacity: 0; }
  to { transform: scale(1); opacity: 1; }
}
.success-icon {
  width: 60px;
  height: 60px;
  background: rgba(34, 197, 94, 0.1);
  color: #22c55e;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 2rem;
  margin-bottom: 18px;
}
.success-overlay h4 {
  font-size: 1.2rem;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 8px;
}
.success-overlay p {
  font-size: 0.85rem;
  color: #64748b;
  margin-bottom: 20px;
}
/* 9. SLIDE-OVER LEAD DETAIL DRAWER MODAL */
.drawer-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.6);
  backdrop-filter: blur(4px);
  z-index: 1000;
  display: flex;
  justify-content: flex-end;
  animation: fadeInOverlay 0.3s ease;
}
@keyframes fadeInOverlay {
  from { opacity: 0; }
  to { opacity: 1; }
}
.detail-drawer {
  width: 100%;
  max-width: 520px;
  height: 100vh;
  border-radius: 0;
  border-left: 1px solid var(--border-color);
  border-top: none;
  border-bottom: none;
  border-right: none;
  display: flex;
  flex-direction: column;
  box-shadow: -10px 0 40px rgba(0, 0, 0, 0.5);
  animation: slideInDrawer 0.35s cubic-bezier(0.16, 1, 0.3, 1);
  overflow-y: auto;
}
@keyframes slideInDrawer {
  from { transform: translateX(100%); }
  to { transform: translateX(0); }
}
.drawer-header {
  padding: 30px;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}
.drawer-header-left {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.drawer-lead-id {
  font-size: 0.72rem;
  font-weight: 700;
  color: var(--text-muted);
  letter-spacing: 1px;
}
.drawer-header h2 {
  font-size: 1.35rem;
  font-weight: 700;
}
.drawer-meta-row {
  display: flex;
  gap: 16px;
  margin-top: 4px;
}
.drawer-meta-item {
  font-size: 0.78rem;
  color: var(--text-secondary);
  display: flex;
  align-items: center;
  gap: 6px;
}
.btn-close-drawer {
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid var(--border-color);
  color: var(--text-secondary);
  width: 36px;
  height: 36px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all var(--transition-fast);
}
.btn-close-drawer:hover {
  background: rgba(255,255,255,0.1);
  color: #fff;
}
.drawer-body {
  padding: 30px;
  flex-grow: 1;
  display: flex;
  flex-direction: column;
  gap: 24px;
  overflow-y: auto;
}
.drawer-section {
  display: flex;
  flex-direction: column;
}
.drawer-section.border-top {
  border-top: 1px solid var(--border-color);
  padding-top: 24px;
}
.drawer-section h3 {
  font-size: 0.95rem;
  font-weight: 600;
  margin-bottom: 4px;
}
.section-desc {
  font-size: 0.78rem;
  color: var(--text-muted);
  margin-bottom: 16px;
}
.contact-details-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}
.contact-detail-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
  background: rgba(0, 0, 0, 0.15);
  padding: 12px;
  border-radius: 8px;
  border: 1px solid rgba(255, 255, 255, 0.02);
}
.detail-label {
  font-size: 0.75rem;
  color: var(--text-muted);
}
.detail-val {
  font-size: 0.85rem;
  font-weight: 500;
}
.link-email {
  color: var(--color-secondary);
  text-decoration: none;
}
.link-email:hover { text-decoration: underline; }
/* Status changing button set */
.status-change-buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 8px;
}
.btn-status-change {
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid var(--border-color);
  color: var(--text-secondary);
  padding: 8px;
  font-size: 0.75rem;
  font-weight: 500;
  border-radius: 8px;
  cursor: pointer;
  transition: all var(--transition-fast);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}
.btn-status-change i { font-size: 0.9rem; }
.btn-status-change:hover {
  background: rgba(255, 255, 255, 0.06);
}
.btn-status-change.status-new.active { background: rgba(245, 158, 11, 0.15); color: #fbbf24; border-color: rgba(245, 158, 11, 0.3); }
.btn-status-change.status-contacted.active { background: rgba(124, 58, 237, 0.15); color: #a78bfa; border-color: rgba(124, 58, 237, 0.3); }
.btn-status-change.status-converted.active { background: rgba(16, 185, 129, 0.15); color: #34d399; border-color: rgba(16, 185, 129, 0.3); }
.btn-status-change.status-lost.active { background: rgba(239, 68, 68, 0.15); color: #f87171; border-color: rgba(239, 68, 68, 0.3); }
/* Timeline design */
.add-note-form {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 20px;
}
.add-note-form textarea {
  resize: none;
}
.timeline-container {
  display: flex;
  flex-direction: column;
  gap: 16px;
  position: relative;
  padding-left: 18px;
  margin-top: 8px;
}
.timeline-container::after {
  content: '';
  position: absolute;
  left: 5px;
  top: 6px;
  bottom: 6px;
  width: 1px;
  background: var(--border-color);
}
.timeline-item {
  position: relative;
}
.timeline-item::before {
  content: '';
  position: absolute;
  left: -17px;
  top: 4px;
  width: 9px;
  height: 9px;
  background: var(--text-muted);
  border-radius: 50%;
  border: 2px solid var(--bg-main);
  z-index: 10;
}
.timeline-item.system-log::before {
  background: var(--color-primary);
}
.timeline-date {
  font-size: 0.72rem;
  color: var(--text-muted);
  display: block;
  margin-bottom: 4px;
}
.timeline-content {
  font-size: 0.8rem;
  color: var(--text-primary);
  line-height: 1.4;
  background: rgba(255, 255, 255, 0.01);
  border: 1px solid var(--border-color);
  padding: 10px 14px;
  border-radius: 8px;
}
.danger-zone {
  margin-top: auto;
  padding-bottom: 10px;
}
/* 10. TOAST SYSTEM */
.toast-container {
  position: fixed;
  top: 24px;
  right: 24px;
  z-index: 2000;
  display: flex;
  flex-direction: column;
  gap: 10px;
  pointer-events: none;
}
.toast {
  pointer-events: auto;
  min-width: 300px;
  max-width: 400px;
  padding: 14px 18px;
  background: rgba(21, 26, 43, 0.95);
  backdrop-filter: blur(8px);
  border: 1px solid var(--border-color);
  border-radius: 12px;
  box-shadow: var(--shadow-lg);
  color: var(--text-primary);
  display: flex;
  align-items: flex-start;
  gap: 12px;
  animation: toastIn 0.3s cubic-bezier(0.16, 1, 0.3, 1);
  transition: all 0.2s ease;
}
@keyframes toastIn {
  from { transform: translateY(-20px) scale(0.9); opacity: 0; }
  to { transform: translateY(0) scale(1); opacity: 1; }
}
.toast.toast-success { border-left: 4px solid #10b981; }
.toast.toast-error { border-left: 4px solid #ef4444; }
.toast.toast-info { border-left: 4px solid #06b6d4; }
.toast-icon {
  font-size: 1.1rem;
}
.toast-success .toast-icon { color: #10b981; }
.toast-error .toast-icon { color: #ef4444; }
.toast-info .toast-icon { color: #06b6d4; }
.toast-body {
  flex-grow: 1;
}
.toast-title {
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 2px;
}
.toast-msg {
  font-size: 0.78rem;
  color: var(--text-secondary);
  line-height: 1.3;
}
.toast-close {
  background: none;
  border: none;
  color: var(--text-muted);
  cursor: pointer;
  font-size: 0.85rem;
}
.toast-close:hover { color: var(--text-primary); }
/* 11. RESPONSIVENESS */
@media (max-width: 1200px) {
  .metrics-grid {
    grid-template-columns: repeat(3, 1fr);
  }
  .charts-grid {
    grid-template-columns: 1fr;
  }
}
@media (max-width: 768px) {
  .sidebar {
    width: 70px;
  }
  .sidebar-header .logo span, 
  .sidebar-menu span, 
  .admin-user-info .user-details,
  .btn-logout span {
    display: none;
  }
  .sidebar-menu {
    padding: 24px 8px;
  }
  .menu-item {
    justify-content: center;
    padding: 12px;
  }
  .main-content {
    margin-left: 70px;
    padding: 20px;
  }
  .metrics-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  .dashboard-lists-grid {
    grid-template-columns: 1fr;
  }
  .filter-group-row {
    grid-template-columns: 1fr;
  }
  .crm-form .form-grid {
    grid-template-columns: 1fr;
  }
  .sim-grid {
    grid-template-columns: 1fr;
  }
  .detail-drawer {
    max-width: 100%;
  }
}
