<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>F1 Manager — Temporada 2025</title>
<style>
/* ===== RESET & BASE ===== */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --red: #E10600;
  --red-dark: #B00500;
  --red-glow: rgba(225,6,0,0.25);
  --neon: #00D2FF;
  --neon-glow: rgba(0,210,255,0.2);
  --gold: #FFD700;
  --silver: #C0C0C0;
  --bronze: #CD7F32;
  --bg: #0A0A0A;
  --bg2: #111111;
  --bg3: #1A1A1A;
  --bg4: #222222;
  --border: rgba(255,255,255,0.08);
  --border2: rgba(255,255,255,0.15);
  --text: #F0F0F0;
  --text2: #A0A0A0;
  --text3: #606060;
  --success: #00C853;
  --danger: #FF1744;
  --warn: #FFAB00;
  --radius: 8px;
  --radius2: 12px;
  --radius3: 16px;
}

html { font-size: 16px; }

body {
  background: var(--bg);
  color: var(--text);
  font-family: 'Courier New', 'Monaco', monospace;
  min-height: 100vh;
  overflow-x: hidden;
  position: relative;
}

/* ===== BACKGROUND GRID ===== */
body::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image:
    linear-gradient(rgba(225,6,0,0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(225,6,0,0.03) 1px, transparent 1px);
  background-size: 40px 40px;
  pointer-events: none;
  z-index: 0;
}

/* ===== SCANLINE EFFECT ===== */
body::after {
  content: '';
  position: fixed;
  inset: 0;
  background: repeating-linear-gradient(
    0deg,
    transparent,
    transparent 2px,
    rgba(0,0,0,0.03) 2px,
    rgba(0,0,0,0.03) 4px
  );
  pointer-events: none;
  z-index: 1;
}

/* ===== SCREENS ===== */
.screen {
  display: none;
  min-height: 100vh;
  position: relative;
  z-index: 2;
  padding: 20px;
  max-width: 900px;
  margin: 0 auto;
}
.screen.active { display: flex; flex-direction: column; }

/* ===== HEADER / LOGO ===== */
.f1-logo {
  font-size: clamp(2rem, 8vw, 4.5rem);
  font-weight: 900;
  letter-spacing: -2px;
  line-height: 1;
  margin-bottom: 4px;
  font-style: italic;
  font-family: 'Arial Black', 'Arial', sans-serif;
}
.f1-logo span.f { color: var(--text); }
.f1-logo span.one { color: var(--red); }

.f1-subtitle {
  font-size: 0.7rem;
  letter-spacing: 0.4em;
  color: var(--text2);
  text-transform: uppercase;
  margin-bottom: 40px;
}

/* ===== NEON LINE ===== */
.neon-line {
  height: 2px;
  background: linear-gradient(90deg, var(--red), var(--neon), transparent);
  margin: 16px 0;
  border-radius: 2px;
}

.neon-line-thin {
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--border2), transparent);
  margin: 12px 0;
}

/* ===== MENU SCREEN ===== */
#screen-menu {
  justify-content: center;
  align-items: flex-start;
  padding-top: 60px;
}

.menu-tagline {
  font-size: 1rem;
  color: var(--text2);
  margin-bottom: 48px;
  max-width: 480px;
  line-height: 1.6;
}

.menu-tagline span { color: var(--red); }

.menu-actions {
  display: flex;
  flex-direction: column;
  gap: 12px;
  width: 100%;
  max-width: 360px;
}

/* ===== BUTTONS ===== */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 14px 28px;
  border: none;
  border-radius: var(--radius);
  font-family: inherit;
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  cursor: pointer;
  transition: all 0.15s;
  position: relative;
  overflow: hidden;
}

.btn::before {
  content: '';
  position: absolute;
  inset: 0;
  background: rgba(255,255,255,0);
  transition: background 0.15s;
}
.btn:hover::before { background: rgba(255,255,255,0.05); }
.btn:active { transform: scale(0.98); }

.btn-primary {
  background: var(--red);
  color: #fff;
  box-shadow: 0 0 24px var(--red-glow);
}
.btn-primary:hover { background: var(--red-dark); box-shadow: 0 0 32px var(--red-glow); }

.btn-secondary {
  background: transparent;
  color: var(--text);
  border: 1px solid var(--border2);
}
.btn-secondary:hover { border-color: var(--red); color: var(--red); }

.btn-ghost {
  background: var(--bg3);
  color: var(--text2);
  border: 1px solid var(--border);
}
.btn-ghost:hover { border-color: var(--border2); color: var(--text); }

.btn-neon {
  background: transparent;
  color: var(--neon);
  border: 1px solid var(--neon);
  box-shadow: 0 0 12px var(--neon-glow);
}
.btn-neon:hover { background: var(--neon-glow); }

.btn-full { width: 100%; }
.btn-lg { padding: 18px 36px; font-size: 0.95rem; }
.btn-sm { padding: 8px 16px; font-size: 0.75rem; }

.btn:disabled { opacity: 0.35; cursor: not-allowed; pointer-events: none; }

/* ===== FORM ===== */
.form-group { margin-bottom: 20px; }
.form-label {
  display: block;
  font-size: 0.7rem;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: var(--text2);
  margin-bottom: 8px;
}
.form-input {
  width: 100%;
  background: var(--bg3);
  border: 1px solid var(--border2);
  border-radius: var(--radius);
  color: var(--text);
  font-family: inherit;
  font-size: 1rem;
  padding: 12px 16px;
  outline: none;
  transition: border-color 0.15s, box-shadow 0.15s;
}
.form-input:focus {
  border-color: var(--red);
  box-shadow: 0 0 0 3px var(--red-glow);
}
.form-input::placeholder { color: var(--text3); }

/* ===== CARDS ===== */
.card {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: var(--radius2);
  padding: 20px;
  transition: border-color 0.15s, box-shadow 0.15s;
}
.card:hover { border-color: var(--border2); }
.card.selected {
  border-color: var(--red);
  box-shadow: 0 0 16px var(--red-glow);
}
.card.selected-neon {
  border-color: var(--neon);
  box-shadow: 0 0 16px var(--neon-glow);
}

/* ===== TEAM GRID ===== */
.team-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 12px;
  margin-top: 20px;
}

.team-card {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: var(--radius2);
  padding: 16px;
  cursor: pointer;
  transition: all 0.15s;
  position: relative;
}
.team-card:hover { border-color: var(--border2); transform: translateY(-2px); }
.team-card.selected { border-color: var(--red); box-shadow: 0 0 16px var(--red-glow); }

.team-color-bar {
  height: 3px;
  border-radius: 2px;
  margin-bottom: 12px;
}

.team-name {
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--text);
  margin-bottom: 6px;
}

.team-strength {
  display: flex;
  gap: 3px;
  margin-bottom: 10px;
}
.strength-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--border2);
}
.strength-dot.active { background: var(--red); }

.team-drivers {
  font-size: 0.72rem;
  color: var(--text2);
  line-height: 1.6;
}

/* ===== DRIVER SELECTION ===== */
.driver-options {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-top: 12px;
}
.driver-btn {
  background: var(--bg3);
  border: 1px solid var(--border2);
  border-radius: var(--radius);
  padding: 14px;
  cursor: pointer;
  transition: all 0.15s;
  text-align: left;
  font-family: inherit;
  color: var(--text);
}
.driver-btn:hover { border-color: var(--red); }
.driver-btn.selected { border-color: var(--red); background: var(--red-glow); }
.driver-btn-name { font-size: 0.9rem; font-weight: 700; }
.driver-btn-num { font-size: 1.8rem; font-weight: 900; color: var(--red); line-height: 1; margin-top: 4px; font-style: italic; }

/* ===== RACE SCREEN ===== */
.race-header {
  background: var(--bg2);
  border: 1px solid var(--border);
  border-radius: var(--radius2);
  padding: 16px 20px;
  margin-bottom: 20px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
}
.race-title { font-size: 0.75rem; letter-spacing: 0.2em; text-transform: uppercase; color: var(--text2); }
.race-name { font-size: 1.4rem; font-weight: 700; font-style: italic; }
.race-stats {
  display: flex;
  gap: 24px;
  flex-wrap: wrap;
}
.race-stat { text-align: center; }
.race-stat-label { font-size: 0.65rem; letter-spacing: 0.2em; text-transform: uppercase; color: var(--text3); }
.race-stat-value { font-size: 1.3rem; font-weight: 700; }
.race-stat-value.pos { color: var(--neon); }
.race-stat-value.gap { color: var(--warn); }

/* ===== PROGRESS BAR ===== */
.progress-bar-wrap {
  background: var(--bg3);
  border-radius: 4px;
  height: 4px;
  margin-bottom: 20px;
  overflow: hidden;
}
.progress-bar-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--red), var(--neon));
  border-radius: 4px;
  transition: width 0.4s ease;
}

/* ===== SCENARIO BOX ===== */
.scenario-box {
  background: var(--bg2);
  border: 1px solid var(--border2);
  border-radius: var(--radius3);
  padding: 24px;
  margin-bottom: 20px;
  position: relative;
  overflow: hidden;
}
.scenario-box::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 2px;
  background: linear-gradient(90deg, var(--red), transparent);
}

.scenario-lap { font-size: 0.65rem; letter-spacing: 0.25em; text-transform: uppercase; color: var(--text3); margin-bottom: 8px; }
.scenario-type { font-size: 0.75rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--red); margin-bottom: 12px; }
.scenario-text { font-size: 1rem; line-height: 1.7; color: var(--text); }
.scenario-text .highlight { color: var(--neon); font-weight: 700; }
.scenario-text .warn-text { color: var(--warn); font-weight: 700; }
.scenario-text .danger-text { color: var(--danger); font-weight: 700; }

/* ===== CHOICES ===== */
.choices-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  margin-bottom: 20px;
}
.choice-btn {
  background: var(--bg3);
  border: 1px solid var(--border2);
  border-radius: var(--radius);
  padding: 16px 14px;
  cursor: pointer;
  transition: all 0.15s;
  text-align: left;
  font-family: inherit;
  color: var(--text);
  position: relative;
  overflow: hidden;
}
.choice-btn::after {
  content: '';
  position: absolute;
  inset: 0;
  background: rgba(255,255,255,0);
  transition: background 0.15s;
}
.choice-btn:hover { border-color: var(--red); transform: translateY(-1px); }
.choice-btn:hover::after { background: rgba(225,6,0,0.05); }
.choice-btn:active { transform: scale(0.99); }

.choice-label { font-size: 0.65rem; letter-spacing: 0.15em; text-transform: uppercase; color: var(--text3); margin-bottom: 6px; }
.choice-text { font-size: 0.88rem; font-weight: 700; line-height: 1.4; }
.choice-risk { font-size: 0.68rem; color: var(--text3); margin-top: 6px; }
.choice-risk span.risk-high { color: var(--danger); }
.choice-risk span.risk-med { color: var(--warn); }
.choice-risk span.risk-low { color: var(--success); }

/* ===== FEEDBACK BOX ===== */
.feedback-box {
  border-radius: var(--radius2);
  padding: 20px 24px;
  margin-bottom: 20px;
  border-left: 4px solid;
  animation: slideIn 0.3s ease;
  position: relative;
}
@keyframes slideIn {
  from { opacity: 0; transform: translateX(-10px); }
  to { opacity: 1; transform: translateX(0); }
}
.feedback-box.success { background: rgba(0,200,83,0.08); border-color: var(--success); }
.feedback-box.danger { background: rgba(255,23,68,0.08); border-color: var(--danger); }
.feedback-box.neutral { background: rgba(255,171,0,0.08); border-color: var(--warn); }

.feedback-tag { font-size: 0.65rem; letter-spacing: 0.2em; text-transform: uppercase; font-weight: 700; margin-bottom: 8px; }
.feedback-box.success .feedback-tag { color: var(--success); }
.feedback-box.danger .feedback-tag { color: var(--danger); }
.feedback-box.neutral .feedback-tag { color: var(--warn); }

.feedback-text { font-size: 0.95rem; line-height: 1.6; }
.feedback-delta { font-size: 0.8rem; margin-top: 8px; color: var(--text2); }
.feedback-delta strong { font-weight: 700; }

/* ===== MINI TIMELINE ===== */
.event-timeline {
  display: flex;
  gap: 4px;
  flex-wrap: wrap;
  margin-bottom: 20px;
}
.event-dot {
  width: 24px; height: 6px;
  border-radius: 3px;
  background: var(--bg4);
  transition: background 0.3s;
}
.event-dot.done-success { background: var(--success); }
.event-dot.done-danger { background: var(--danger); }
.event-dot.done-neutral { background: var(--warn); }
.event-dot.current { background: var(--red); animation: pulse 1s infinite; }
@keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.5} }

/* ===== STANDINGS TABLE ===== */
.standings-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.82rem;
}
.standings-table th {
  text-align: left;
  padding: 8px 12px;
  font-size: 0.65rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--text3);
  border-bottom: 1px solid var(--border);
}
.standings-table td {
  padding: 10px 12px;
  border-bottom: 1px solid var(--border);
  transition: background 0.15s;
}
.standings-table tr:hover td { background: var(--bg3); }
.standings-table tr.player-row td { background: rgba(225,6,0,0.06); }
.standings-table tr.player-row:hover td { background: rgba(225,6,0,0.1); }

.pos-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 26px; height: 26px;
  border-radius: 50%;
  font-weight: 900;
  font-size: 0.75rem;
}
.pos-badge.p1 { background: var(--gold); color: #000; }
.pos-badge.p2 { background: var(--silver); color: #000; }
.pos-badge.p3 { background: var(--bronze); color: #fff; }
.pos-badge.other { background: var(--bg4); color: var(--text2); }
.pos-badge.player { background: var(--red); color: #fff; }

.driver-flag { font-size: 0.9rem; margin-right: 4px; }
.pts-cell { font-weight: 900; color: var(--neon); }
.team-tag {
  display: inline-block;
  font-size: 0.65rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--text3);
  background: var(--bg4);
  padding: 2px 7px;
  border-radius: 3px;
}

/* ===== RESULTS SCREEN ===== */
.podium-wrap {
  display: flex;
  align-items: flex-end;
  justify-content: center;
  gap: 8px;
  margin: 24px 0;
  height: 160px;
}
.podium-slot {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
}
.podium-block {
  width: 90px;
  border-radius: var(--radius) var(--radius) 0 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  font-weight: 900;
  font-style: italic;
}
.podium-block.p1 { height: 100px; background: linear-gradient(180deg, #FFD700, #B8860B); color: #000; }
.podium-block.p2 { height: 72px; background: linear-gradient(180deg, #C0C0C0, #808080); color: #000; }
.podium-block.p3 { height: 52px; background: linear-gradient(180deg, #CD7F32, #8B4513); color: #fff; }
.podium-name { font-size: 0.7rem; font-weight: 700; text-align: center; letter-spacing: 0.05em; max-width: 100px; }
.podium-team { font-size: 0.6rem; color: var(--text2); }

.result-player-box {
  background: var(--bg2);
  border: 1px solid var(--border2);
  border-radius: var(--radius2);
  padding: 24px;
  text-align: center;
  margin-bottom: 20px;
  position: relative;
  overflow: hidden;
}
.result-player-box::before {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0; height: 2px;
  background: linear-gradient(90deg, var(--red), var(--neon));
}
.result-pos-number {
  font-size: 5rem;
  font-weight: 900;
  font-style: italic;
  line-height: 1;
  color: var(--red);
  text-shadow: 0 0 40px var(--red-glow);
}
.result-pos-suffix { font-size: 1.5rem; }
.result-pts { font-size: 1rem; color: var(--text2); margin-top: 8px; }
.result-pts strong { color: var(--neon); font-size: 1.4rem; }

.race-log {
  max-height: 220px;
  overflow-y: auto;
  background: var(--bg3);
  border-radius: var(--radius);
  padding: 12px;
  font-size: 0.75rem;
  line-height: 1.8;
  color: var(--text2);
  scrollbar-width: thin;
  scrollbar-color: var(--border2) transparent;
}
.race-log .log-success { color: var(--success); }
.race-log .log-danger { color: var(--danger); }
.race-log .log-neutral { color: var(--warn); }
.race-log .log-sep { color: var(--text3); }

/* ===== CALENDAR PROGRESS ===== */
.calendar-strip {
  display: flex;
  gap: 3px;
  flex-wrap: wrap;
  margin-bottom: 16px;
}
.cal-dot {
  width: 10px; height: 10px;
  border-radius: 50%;
  background: var(--bg4);
  border: 1px solid var(--border);
}
.cal-dot.done { background: var(--success); border-color: var(--success); }
.cal-dot.current { background: var(--red); border-color: var(--red); animation: pulse 1s infinite; }

/* ===== DNF OVERLAY ===== */
.dnf-screen {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.92);
  z-index: 100;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  text-align: center;
  animation: fadeIn 0.4s ease;
}
.dnf-screen.active { display: flex; }
@keyframes fadeIn { from{opacity:0} to{opacity:1} }
.dnf-title { font-size: 4rem; font-weight: 900; color: var(--danger); font-style: italic; letter-spacing: -2px; }
.dnf-sub { font-size: 0.9rem; color: var(--text2); margin-top: 12px; max-width: 360px; }

/* ===== CHAMPIONSHIP SCREEN ===== */
#screen-championship { padding-top: 30px; }
.season-progress {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 24px;
}
.season-label { font-size: 0.65rem; letter-spacing: 0.2em; text-transform: uppercase; color: var(--text2); white-space: nowrap; }

/* ===== SECTION HEADER ===== */
.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 16px;
}
.section-title {
  font-size: 0.7rem;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: var(--text2);
}

/* ===== ALERT BOX ===== */
.alert-box {
  background: rgba(225,6,0,0.08);
  border: 1px solid rgba(225,6,0,0.3);
  border-radius: var(--radius);
  padding: 12px 16px;
  font-size: 0.82rem;
  line-height: 1.6;
  margin-bottom: 16px;
}

/* ===== TABS ===== */
.tabs {
  display: flex;
  gap: 4px;
  margin-bottom: 20px;
  background: var(--bg2);
  border-radius: var(--radius);
  padding: 4px;
}
.tab-btn {
  flex: 1;
  padding: 8px;
  border: none;
  border-radius: 6px;
  background: transparent;
  color: var(--text2);
  font-family: inherit;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  cursor: pointer;
  transition: all 0.15s;
}
.tab-btn.active { background: var(--red); color: #fff; }
.tab-btn:not(.active):hover { background: var(--bg3); color: var(--text); }

.tab-panel { display: none; }
.tab-panel.active { display: block; }

/* ===== TOOLTIPS for choices ===== */
.choice-odds {
  display: flex;
  gap: 4px;
  margin-top: 8px;
  flex-wrap: wrap;
}
.odds-pill {
  font-size: 0.6rem;
  padding: 2px 6px;
  border-radius: 3px;
  letter-spacing: 0.05em;
}
.odds-pill.up { background: rgba(0,200,83,0.15); color: var(--success); }
.odds-pill.neutral { background: rgba(255,171,0,0.15); color: var(--warn); }
.odds-pill.down { background: rgba(255,23,68,0.15); color: var(--danger); }

/* ===== MODAL ===== */
.modal-overlay {
  display: none;
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.85);
  z-index: 50;
  align-items: center;
  justify-content: center;
  padding: 20px;
}
.modal-overlay.active { display: flex; }
.modal {
  background: var(--bg2);
  border: 1px solid var(--border2);
  border-radius: var(--radius3);
  padding: 28px;
  max-width: 480px;
  width: 100%;
  animation: slideIn 0.25s ease;
}
.modal-title {
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 12px;
}

/* ===== TIRE INDICATOR ===== */
.tire-wrap {
  display: flex;
  align-items: center;
  gap: 8px;
}
.tire-icon {
  width: 32px; height: 32px;
  border-radius: 50%;
  border: 3px solid;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.6rem;
  font-weight: 900;
  letter-spacing: 0;
}
.tire-soft { border-color: #FF1744; color: #FF1744; }
.tire-medium { border-color: #FFD700; color: #FFD700; }
.tire-hard { border-color: #E0E0E0; color: #E0E0E0; }
.tire-inter { border-color: #00C853; color: #00C853; }
.tire-wet { border-color: #2196F3; color: #2196F3; }

/* ===== RESPONSIVE ===== */
@media (max-width: 600px) {
  .choices-grid { grid-template-columns: 1fr; }
  .driver-options { grid-template-columns: 1fr; }
  .team-grid { grid-template-columns: 1fr 1fr; }
  .race-header { flex-direction: column; }
  .race-stats { gap: 16px; }
  .podium-block { width: 70px; }
  .f1-logo { font-size: 2.5rem; }
}

/* ===== SCROLLBAR ===== */
::-webkit-scrollbar { width: 6px; height: 6px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: var(--border2); border-radius: 3px; }
::-webkit-scrollbar-thumb:hover { background: var(--text3); }

/* ===== UTILITY ===== */
.flex { display: flex; }
.flex-between { display: flex; align-items: center; justify-content: space-between; }
.gap-8 { gap: 8px; }
.gap-12 { gap: 12px; }
.mt-8 { margin-top: 8px; }
.mt-16 { margin-top: 16px; }
.mt-24 { margin-top: 24px; }
.mb-8 { margin-bottom: 8px; }
.mb-16 { margin-bottom: 16px; }
.mb-24 { margin-bottom: 24px; }
.text-sm { font-size: 0.82rem; }
.text-xs { font-size: 0.72rem; }
.text-muted { color: var(--text2); }
.text-red { color: var(--red); }
.text-neon { color: var(--neon); }
.text-gold { color: var(--gold); }
.text-success { color: var(--success); }
.text-danger { color: var(--danger); }
.text-warn { color: var(--warn); }
.font-bold { font-weight: 900; }
.italic { font-style: italic; }
.uppercase { text-transform: uppercase; letter-spacing: 0.12em; }
.hidden { display: none !important; }
</style>
</head>
<body>

<!-- ===== SCREEN: MENU ===== -->
<div id="screen-menu" class="screen active">
  <div style="margin-bottom: 8px;">
    <div class="f1-logo"><span class="f">F</span><span class="one">1</span></div>
    <div class="f1-subtitle">Manager · Temporada 2025</div>
  </div>
  <div class="neon-line"></div>
  <p class="menu-tagline">
    Você está no cockpit — mas a batalha é <span>estratégica</span>. Cada decisão define o campeonato. São 22 Grandes Prêmios, 22 chances de fazer história.
  </p>
  <div class="menu-actions">
    <button class="btn btn-primary btn-full btn-lg" onclick="goToSetup()">
      ▶ INICIAR TEMPORADA
    </button>
    <button class="btn btn-ghost btn-full" onclick="showHowToPlay()">
      ? COMO JOGAR
    </button>
  </div>

  <div style="position: absolute; bottom: 24px; left: 20px; right: 20px; max-width: 860px; margin: 0 auto;">
    <div style="font-size: 0.65rem; letter-spacing: 0.1em; color: var(--text3); text-align: center;">
      DADOS: TEMPORADA 2025 · 22 CIRCUITOS · 11 EQUIPES · 22 PILOTOS
    </div>
  </div>
</div>

<!-- ===== SCREEN: SETUP ===== -->
<div id="screen-setup" class="screen">
  <div class="flex-between mb-16">
    <div>
      <div class="f1-logo" style="font-size: 2rem;">F<span style="color:var(--red)">1</span></div>
    </div>
    <button class="btn btn-ghost btn-sm" onclick="goToScreen('screen-menu')">← VOLTAR</button>
  </div>
  <div class="neon-line"></div>

  <div class="form-group mt-16">
    <label class="form-label">Seu nome de piloto</label>
    <input class="form-input" id="player-name" type="text" placeholder="Ex: Ayrton Silva" maxlength="24" autocomplete="off">
  </div>

  <div class="section-header">
    <span class="section-title">Escolha sua equipe</span>
    <span class="text-xs text-muted" id="team-sel-label">Nenhuma selecionada</span>
  </div>
  <div class="team-grid" id="team-grid"></div>

  <div id="driver-selection" class="hidden mt-24">
    <div class="neon-line-thin"></div>
    <div class="section-header mt-16">
      <span class="section-title">Quem você será?</span>
    </div>
    <p class="text-sm text-muted mb-16">Escolha qual assento da equipe você vai assumir.</p>
    <div class="driver-options" id="driver-options"></div>
  </div>

  <div class="mt-24">
    <button class="btn btn-primary btn-full btn-lg" id="start-btn" onclick="startSeason()" disabled>
      CONFIRMAR E IR PARA A PISTA →
    </button>
  </div>
</div>

<!-- ===== SCREEN: RACE ===== -->
<div id="screen-race" class="screen">
  <div class="race-header">
    <div>
      <div class="race-title">GP #<span id="race-num">1</span> DE 22</div>
      <div class="race-name" id="race-name-display">GP da Austrália</div>
    </div>
    <div class="race-stats">
      <div class="race-stat">
        <div class="race-stat-label">POSIÇÃO</div>
        <div class="race-stat-value pos" id="stat-pos">P5</div>
      </div>
      <div class="race-stat">
        <div class="race-stat-label">GAP LÍDER</div>
        <div class="race-stat-value gap" id="stat-gap">+12.4s</div>
      </div>
      <div class="race-stat">
        <div class="race-stat-label">PNEU</div>
        <div id="stat-tire" class="race-stat-value" style="font-size:0.9rem">M</div>
      </div>
      <div class="race-stat">
        <div class="race-stat-label">VOLTA</div>
        <div class="race-stat-value" id="stat-lap">7/58</div>
      </div>
    </div>
  </div>

  <div class="progress-bar-wrap">
    <div class="progress-bar-fill" id="event-progress" style="width: 0%"></div>
  </div>

  <div class="event-timeline" id="event-timeline"></div>

  <div id="scenario-container">
    <div class="scenario-box" id="scenario-box">
      <div class="scenario-lap" id="scenario-lap">VOLTA 1 DE 58</div>
      <div class="scenario-type" id="scenario-type">SITUAÇÃO DE CORRIDA</div>
      <div class="scenario-text" id="scenario-text">Carregando cenário...</div>
    </div>

    <div class="choices-grid" id="choices-grid"></div>
  </div>

  <div id="feedback-container"></div>
  <div id="next-event-wrap" class="hidden mt-16">
    <button class="btn btn-primary btn-full" onclick="nextEvent()">PRÓXIMO EVENTO →</button>
  </div>
</div>

<!-- ===== SCREEN: RESULTS ===== -->
<div id="screen-results" class="screen">
  <div class="flex-between mb-16">
    <div>
      <div class="f1-logo" style="font-size:2rem;">F<span style="color:var(--red)">1</span></div>
    </div>
    <div class="text-xs text-muted" id="result-race-label">GP da Austrália — RESULTADO</div>
  </div>
  <div class="neon-line"></div>

  <div class="result-player-box mt-16">
    <div class="text-xs text-muted uppercase mb-8">Seu resultado</div>
    <div class="result-pos-number" id="result-pos-number">P<span id="result-pos">5</span></div>
    <div class="result-pts mt-8">
      <strong id="result-pts-earned">10</strong> pontos conquistados
    </div>
    <div class="text-sm text-muted mt-8" id="result-summary"></div>
  </div>

  <div class="section-header">
    <span class="section-title">Pódio</span>
  </div>
  <div class="podium-wrap" id="podium-wrap"></div>

  <div class="section-header mt-16">
    <span class="section-title">Top 10 — Resultado da Corrida</span>
  </div>
  <table class="standings-table" id="race-result-table"></table>

  <div class="section-header mt-24">
    <span class="section-title">Log da Corrida</span>
  </div>
  <div class="race-log" id="race-log"></div>

  <div class="mt-24" id="next-race-btn-wrap"></div>
</div>

<!-- ===== SCREEN: CHAMPIONSHIP ===== -->
<div id="screen-championship" class="screen">
  <div class="flex-between mb-16">
    <div>
      <div class="f1-logo" style="font-size:2rem;">F<span style="color:var(--red)">1</span></div>
    </div>
    <div class="text-sm text-muted">CAMPEONATO</div>
  </div>
  <div class="neon-line"></div>

  <div class="season-progress mt-16">
    <span class="season-label">PROGRESSO</span>
    <div class="calendar-strip" id="calendar-strip"></div>
  </div>

  <div class="tabs mt-8">
    <button class="tab-btn active" onclick="switchTab('tab-drivers')">Pilotos</button>
    <button class="tab-btn" onclick="switchTab('tab-calendar')">Calendário</button>
    <button class="tab-btn" onclick="switchTab('tab-teams')">Equipes</button>
  </div>

  <div class="tab-panel active" id="tab-drivers">
    <table class="standings-table" id="champ-table"></table>
  </div>
  <div class="tab-panel" id="tab-calendar">
    <div id="calendar-list"></div>
  </div>
  <div class="tab-panel" id="tab-teams">
    <table class="standings-table" id="teams-table"></table>
  </div>

  <div class="mt-24" id="champ-action-btn"></div>
</div>

<!-- ===== DNF OVERLAY ===== -->
<div class="dnf-screen" id="dnf-overlay">
  <div class="dnf-title">DNF</div>
  <div style="color:var(--red); font-size: 0.7rem; letter-spacing: 0.3em; margin-top: 8px;">ABANDONO</div>
  <div class="dnf-sub" id="dnf-reason">Colisão com barreira no setor 2.</div>
  <button class="btn btn-primary mt-24" onclick="acknowledgeDNF()" style="min-width:200px">VER RESULTADO →</button>
</div>

<!-- ===== MODAL: HOW TO PLAY ===== -->
<div class="modal-overlay" id="how-to-play-modal">
  <div class="modal">
    <div class="modal-title">Como Jogar</div>
    <div class="neon-line-thin"></div>
    <div style="font-size: 0.85rem; line-height: 1.8; color: var(--text2);">
      <p style="margin-bottom:12px"><span style="color:var(--red);font-weight:700">01 / ESCOLHA</span><br>Selecione seu nome, equipe e piloto que vai assumir.</p>
      <p style="margin-bottom:12px"><span style="color:var(--red);font-weight:700">02 / CORRIDA</span><br>Cada GP tem 10-15 eventos. Tome decisões estratégicas em cada um.</p>
      <p style="margin-bottom:12px"><span style="color:var(--red);font-weight:700">03 / PROBABILIDADES</span><br>Cada escolha tem risco diferente. A IA simula resultados com base na força da sua equipe.</p>
      <p style="margin-bottom:12px"><span style="color:var(--red);font-weight:700">04 / PONTOS</span><br>Top 10 pontua: 25-18-15-12-10-8-6-4-2-1. DNF = 0 pontos.</p>
      <p><span style="color:var(--red);font-weight:700">05 / CAMPEÃO</span><br>Acumule mais pontos que todos em 22 corridas e seja campeão mundial.</p>
    </div>
    <button class="btn btn-primary btn-full mt-24" onclick="closeModal('how-to-play-modal')">ENTENDIDO</button>
  </div>
</div>

<script>
/* ================================================================
   F1 MANAGER GAME — JAVASCRIPT ENGINE
   Complete game logic, data, and state management
   ================================================================ */

// ===== GAME DATA =====
const TEAMS = [
  {
    id: 'alpine', name: 'Alpine', strength: 5,
    color: '#FF69B4', colorAlt: '#1A3461',
    drivers: ['Pierre Gasly', 'Franco Colapinto'],
    nums: [10, 43], flags: ['🇫🇷','🇦🇷']
  },
  {
    id: 'aston', name: 'Aston Martin', strength: 6,
    color: '#006F62', colorAlt: '#003D36',
    drivers: ['Fernando Alonso', 'Lance Stroll'],
    nums: [14, 18], flags: ['🇪🇸','🇨🇦']
  },
  {
    id: 'audi', name: 'Audi', strength: 5,
    color: '#BB0A21', colorAlt: '#1A1A1A',
    drivers: ['Nico Hülkenberg', 'Gabriel Bortoleto'],
    nums: [27, 5], flags: ['🇩🇪','🇧🇷']
  },
  {
    id: 'cadillac', name: 'Cadillac', strength: 5,
    color: '#0054A5', colorAlt: '#003068',
    drivers: ['Sergio Pérez', 'Valtteri Bottas'],
    nums: [11, 77], flags: ['🇲🇽','🇫🇮']
  },
  {
    id: 'ferrari', name: 'Ferrari', strength: 9,
    color: '#DC0000', colorAlt: '#8B0000',
    drivers: ['Charles Leclerc', 'Lewis Hamilton'],
    nums: [16, 44], flags: ['🇲🇨','🇬🇧']
  },
  {
    id: 'haas', name: 'Haas', strength: 4,
    color: '#E8002D', colorAlt: '#ffffff',
    drivers: ['Esteban Ocon', 'Oliver Bearman'],
    nums: [31, 87], flags: ['🇫🇷','🇬🇧']
  },
  {
    id: 'mclaren', name: 'McLaren', strength: 9,
    color: '#FF8000', colorAlt: '#CC5500',
    drivers: ['Lando Norris', 'Oscar Piastri'],
    nums: [4, 81], flags: ['🇬🇧','🇦🇺']
  },
  {
    id: 'mercedes', name: 'Mercedes', strength: 8,
    color: '#00D2BE', colorAlt: '#007A6E',
    drivers: ['George Russell', 'Andrea Kimi Antonelli'],
    nums: [63, 12], flags: ['🇬🇧','🇮🇹']
  },
  {
    id: 'racingbulls', name: 'Racing Bulls', strength: 6,
    color: '#1B3A6E', colorAlt: '#C8102E',
    drivers: ['Liam Lawson', 'Arvid Lindblad'],
    nums: [30, 6], flags: ['🇳🇿','🇸🇪']
  },
  {
    id: 'redbull', name: 'Red Bull', strength: 10,
    color: '#3671C6', colorAlt: '#CC1E4A',
    drivers: ['Max Verstappen', 'Isack Hadjar'],
    nums: [1, 22], flags: ['🇳🇱','🇲🇦']
  },
  {
    id: 'williams', name: 'Williams', strength: 6,
    color: '#64C4FF', colorAlt: '#004B8D',
    drivers: ['Carlos Sainz', 'Alexander Albon'],
    nums: [55, 23], flags: ['🇪🇸','🇹🇭']
  }
];

const CALENDAR = [
  { name: 'GP da Austrália', city: 'Melbourne', laps: 58, turns: 16 },
  { name: 'GP da China', city: 'Xangai', laps: 56, turns: 16 },
  { name: 'GP do Japão', city: 'Suzuka', laps: 53, turns: 18 },
  { name: 'GP de Miami', city: 'Miami', laps: 57, turns: 19 },
  { name: 'GP do Canadá', city: 'Montreal', laps: 70, turns: 14 },
  { name: 'GP de Mônaco', city: 'Mônaco', laps: 78, turns: 19 },
  { name: 'GP de Barcelona-Catalunha', city: 'Barcelona', laps: 66, turns: 16 },
  { name: 'GP da Áustria', city: 'Zeltweg', laps: 71, turns: 10 },
  { name: 'GP da Grã-Bretanha', city: 'Silverstone', laps: 52, turns: 18 },
  { name: 'GP da Bélgica', city: 'Spa-Francorchamps', laps: 44, turns: 19 },
  { name: 'GP da Hungria', city: 'Budapeste', laps: 70, turns: 14 },
  { name: 'GP da Holanda', city: 'Zandvoort', laps: 72, turns: 14 },
  { name: 'GP da Itália', city: 'Monza', laps: 53, turns: 11 },
  { name: 'GP da Espanha (Madri)', city: 'Madrid', laps: 55, turns: 20 },
  { name: 'GP do Azerbaijão', city: 'Baku', laps: 51, turns: 20 },
  { name: 'GP de Singapura', city: 'Singapura', laps: 62, turns: 23 },
  { name: 'GP dos Estados Unidos', city: 'Austin', laps: 56, turns: 20 },
  { name: 'GP do México', city: 'Cidade do México', laps: 71, turns: 17 },
  { name: 'GP de São Paulo', city: 'São Paulo', laps: 71, turns: 15 },
  { name: 'GP de Las Vegas', city: 'Las Vegas', laps: 50, turns: 17 },
  { name: 'GP do Catar', city: 'Lusail', laps: 57, turns: 16 },
  { name: 'GP de Abu Dhabi', city: 'Abu Dhabi', laps: 55, turns: 16 }
];

const F1_POINTS = [25, 18, 15, 12, 10, 8, 6, 4, 2, 1];

// ===== SCENARIO TEMPLATES =====
const SCENARIO_TEMPLATES = [
  // DUELO COM RIVAL
  {
    type: 'DUELO — ULTRAPASSAGEM',
    generate: (ctx) => {
      const rival = ctx.rivalAhead;
      const gap = (Math.random() * 1.8 + 0.2).toFixed(3);
      const corner = Math.floor(Math.random() * ctx.turns) + 1;
      return {
        text: `<span class="highlight">${rival}</span> está a sua frente com <span class="warn-text">${gap}s</span> de vantagem. Você avista uma oportunidade na <span class="highlight">Curva ${corner}</span>. A DRS está disponível. É agora ou nunca.`,
        choices: [
          { text: 'Atacar por dentro na freada', label: 'AGRESSIVO', risk: 'high',
            outcomes: [
              { prob: 0.42, type: 'success', text: `Freada perfeita! Você entra por dentro na Curva ${corner}, ${rival} não tem resposta. Ultrapassagem confirmada!`, delta: -1 },
              { prob: 0.38, type: 'neutral', text: `Você tenta por dentro mas ${rival} defende bem. Rodas tocam brevemente — nenhum perde posição, mas você perde tempo.`, delta: +1 },
              { prob: 0.20, type: 'danger', text: `Travamento de rodas! Você vai largo, cede a posição e perde mais uma para o carro atrás.`, delta: +2 }
            ]
          },
          { text: 'Usar DRS na reta principal', label: 'DRS', risk: 'med',
            outcomes: [
              { prob: 0.52, type: 'success', text: `Velocidade máxima! O DRS faz diferença na reta e você sai à frente de ${rival} antes da próxima curva.`, delta: -1 },
              { prob: 0.35, type: 'neutral', text: `Você chega junto mas ${rival} fecha na freada. Empate, aguardando próxima oportunidade.`, delta: 0 },
              { prob: 0.13, type: 'danger', text: `Contato nas rodas traseiras! Dano no assoalho, carro instável. Você perde tempo valioso.`, delta: +2 }
            ]
          },
          { text: 'Conservar e esperar pit stop', label: 'ESTRATÉGIA', risk: 'low',
            outcomes: [
              { prob: 0.55, type: 'success', text: `Paciência recompensada. Sua estratégia de pneus é superior — na janela de pit você sai à frente de ${rival}.`, delta: -1 },
              { prob: 0.45, type: 'neutral', text: `${rival} também cuida dos pneus. O status quo se mantém. Diferença estável.`, delta: 0 }
            ]
          }
        ]
      };
    }
  },
  // DEFESA DE POSIÇÃO
  {
    type: 'DEFESA — SOB PRESSÃO',
    generate: (ctx) => {
      const rival = ctx.rivalBehind;
      const gap = (Math.random() * 0.8 + 0.1).toFixed(3);
      const corner = Math.floor(Math.random() * ctx.turns) + 1;
      return {
        text: `Espelhos acesos! <span class="danger-text">${rival}</span> está a apenas <span class="warn-text">${gap}s</span> atrás com DRS aberto e pneus mais frescos. Ele vai tentar na <span class="highlight">Curva ${corner}</span>.`,
        choices: [
          { text: 'Fechar a porta — defender por dentro', label: 'DEFESA', risk: 'high',
            outcomes: [
              { prob: 0.50, type: 'success', text: `Posição bloqueada! Você fecha perfeitamente a porta na Curva ${corner}. ${rival} não passa.`, delta: 0 },
              { prob: 0.30, type: 'neutral', text: `${rival} tenta mas você aguenta o empurrão. Contato leve, sem consequências. Posição mantida.`, delta: 0 },
              { prob: 0.20, type: 'danger', text: `Fechou demais! ${rival} reclamou de manobra irregular. Os comissários aplicaram penalidade de 5 segundos.`, delta: +1 }
            ]
          },
          { text: 'Deixar espaço e pressionar na saída', label: 'INTELIGENTE', risk: 'med',
            outcomes: [
              { prob: 0.48, type: 'success', text: `Jogada perfeita. Você cede a curva mas sai com KERS máximo e recupera a posição ainda na mesma reta.`, delta: 0 },
              { prob: 0.35, type: 'neutral', text: `${rival} aproveita o espaço e passa. Mas você mantém pressão constante.`, delta: +1 },
              { prob: 0.17, type: 'danger', text: `Saída ruim da curva. ${rival} passa e abre dois segundos de vantagem rapidamente.`, delta: +2 }
            ]
          },
          { text: 'Rádio para box — pedir dados de pneus', label: 'DADOS', risk: 'low',
            outcomes: [
              { prob: 0.60, type: 'success', text: `"Box, box, box." Você entra e sai com pneus novos, saindo à frente de ${rival} no undercut perfeito.`, delta: -1 },
              { prob: 0.40, type: 'neutral', text: `Pit stop limpo mas ${rival} manteve posição por mais uma volta. Será na próxima.`, delta: 0 }
            ]
          }
        ]
      };
    }
  },
  // SAFETY CAR
  {
    type: 'SAFETY CAR — DECISÃO DE PIT',
    generate: (ctx) => {
      const otherDriver = ctx.anyRival;
      return {
        text: `<span class="warn-text">SAFETY CAR NA PISTA</span> — <span class="highlight">${otherDriver}</span> teve um acidente no Setor 2. Todos os carros se aproximam. Você tem <span class="warn-text">1 volta</span> para decidir: entra para pneus novos ou permanece na pista tentando manter posição?`,
        choices: [
          { text: 'Entra agora — pneus novos', label: 'PIT STOP', risk: 'med',
            outcomes: [
              { prob: 0.55, type: 'success', text: `Decisão brilhante! Pit stop em 2.4s. Você saiu à frente de 3 carros que ficaram na pista. Pneus novos fazem a diferença no relançamento!`, delta: -2 },
              { prob: 0.30, type: 'neutral', text: `Pit stop rápido mas a fila da box estava longa. Você voltou na mesma posição com pneus frescos.`, delta: 0 },
              { prob: 0.15, type: 'danger', text: `Mecânicos não estavam prontos — pit stop lento de 5.2s. Você perdeu posições na saída.`, delta: +2 }
            ]
          },
          { text: 'Ficar na pista — manter posição', label: 'TRACK POSITION', risk: 'med',
            outcomes: [
              { prob: 0.45, type: 'success', text: `Posição de pista vale ouro. Os que foram para box não conseguem ultrapassar no relançamento. Você segura!`, delta: 0 },
              { prob: 0.40, type: 'neutral', text: `Você mantém posição mas os pneus mais novos dos rivais farão diferença nas últimas voltas.`, delta: 0 },
              { prob: 0.15, type: 'danger', text: `Erro estratégico! Os rivais com pneus novos passam por você nas primeiras voltas do relançamento.`, delta: +2 }
            ]
          },
          { text: 'Aguardar rádio do engenheiro', label: 'CONFIRMAR', risk: 'low',
            outcomes: [
              { prob: 0.50, type: 'success', text: `"Pit, pit, pit!" — O engenheiro tinha a análise certa. Pit stop perfeito no momento exato.`, delta: -1 },
              { prob: 0.50, type: 'neutral', text: `O engenheiro optou por ficar. Estratégia conservadora, posição mantida.`, delta: 0 }
            ]
          }
        ]
      };
    }
  },
  // CONDIÇÃO DE PISTA
  {
    type: 'CONDIÇÕES — CHUVA CHEGANDO',
    generate: (ctx) => {
      return {
        text: `<span class="warn-text">ALERTA METEOROLÓGICO</span> — O meteorologista reporta <span class="highlight">40% de chance de chuva</span> nos próximos 5 minutos. Você está em pneus médios. O box está pronto para intermediários. Sua posição pode mudar tudo.`,
        choices: [
          { text: 'Trocar para intermediários agora', label: 'INTERMEDIÁRIO', risk: 'high',
            outcomes: [
              { prob: 0.45, type: 'success', text: `Você foi o PRIMEIRO a trocar! A chuva chegou forte 2 voltas depois. Você passou 5 carros que ainda estavam em slicks.`, delta: -3 },
              { prob: 0.30, type: 'neutral', text: `Você trocou mas a chuva foi leve e os slicks ainda funcionavam. Perdeu 2 posições por entrar antes da hora.`, delta: +2 },
              { prob: 0.25, type: 'danger', text: `Chuva que não veio. Você está em inters numa pista semi-seca perdendo 3 segundos por volta.`, delta: +3 }
            ]
          },
          { text: 'Ficar em slicks e monitorar', label: 'AGUARDAR', risk: 'med',
            outcomes: [
              { prob: 0.40, type: 'success', text: `Decisão certa — a chuva não veio com força. Você manteve ritmo e posição enquanto rivais que trocaram perderam tempo.`, delta: -1 },
              { prob: 0.40, type: 'neutral', text: `A chuva veio moderada. Você conseguiu segurar até o box reagir. Situação estável.`, delta: 0 },
              { prob: 0.20, type: 'danger', text: `Aguente, aguente... não deu! Você derrapou na curva molhada e rodou. Perdeu várias posições.`, delta: +3 }
            ]
          },
          { text: 'Pedir mais voltas de dados ao engenheiro', label: 'ANALISAR', risk: 'low',
            outcomes: [
              { prob: 0.55, type: 'success', text: `Dados precisos! A equipe identificou a janela exata. Você trocou no momento perfeito — segunda a trocar, primeira a ganhar.`, delta: -1 },
              { prob: 0.45, type: 'neutral', text: `Os dados não eram conclusivos. Decisão conservadora mantém posição atual.`, delta: 0 }
            ]
          }
        ]
      };
    }
  },
  // GESTÃO DE PNEUS
  {
    type: 'RITMO — GESTÃO DE PNEUS',
    generate: (ctx) => {
      const rival = ctx.rivalAhead;
      const degradation = ['alta', 'crítica', 'moderada'][Math.floor(Math.random() * 3)];
      return {
        text: `Seu engenheiro alerta: <span class="danger-text">"Degradação ${degradation} nos pneus traseiros."</span> Você tem 15 voltas até o próximo pit obrigatório. <span class="highlight">${rival}</span> à frente também está sofrendo, mas talvez menos que você.`,
        choices: [
          { text: 'Forçar ritmo — atacar agora', label: 'ATAQUE', risk: 'high',
            outcomes: [
              { prob: 0.38, type: 'success', text: `Risco valeu! Você forçou, ${rival} não aguentou o ritmo e seu pneu segurou. Ultrapassagem e pit stop mais tarde.`, delta: -1 },
              { prob: 0.35, type: 'neutral', text: `Você forçou mas o pneu começou a bolhar. Ritmo caiu 1.5s por volta. Gerenciamento necessário.`, delta: +1 },
              { prob: 0.27, type: 'danger', text: `Puntura! O pneu traseiro direito estourou no Setor 3. DNF iminente — box de emergência.`, delta: +5 }
            ]
          },
          { text: 'Gerir pneus e esperar a janela', label: 'GERENCIAR', risk: 'low',
            outcomes: [
              { prob: 0.60, type: 'success', text: `Gerenciamento impecável! Você chegou ao pit com os pneus inteiros e saiu com vantagem sobre ${rival} que tinha parado antes.`, delta: -1 },
              { prob: 0.40, type: 'neutral', text: `Pneus sobreviveram mas você perdeu 2 posições ao gerir. Pit stop nos dará os pneus certos.`, delta: +1 }
            ]
          },
          { text: 'Antecipar pit stop — entrar já', label: 'PIT ANTEC.', risk: 'med',
            outcomes: [
              { prob: 0.48, type: 'success', text: `Undercut cirúrgico! Você entrou antes de ${rival}, saiu com pneus novos e tempo para defender. Posição garantida.`, delta: 0 },
              { prob: 0.35, type: 'neutral', text: `Pit antecipado funcionou mas você saiu atrás de um carro que ainda não parou. Posição neutra.`, delta: +1 },
              { prob: 0.17, type: 'danger', text: `Pit antecipado demais — você perdeu posições para carros que ainda não pararam e voltará com desvantagem.`, delta: +2 }
            ]
          }
        ]
      };
    }
  },
  // RETA DE LARGADA
  {
    type: 'LARGADA — PRIMEIRAS CURVAS',
    generate: (ctx) => {
      const n = Math.floor(Math.random() * 3) + 2;
      return {
        text: `<span class="warn-text">LUZES APAGANDO...</span> Largada do GP! Você tem oportunidade de ganhar <span class="highlight">${n} posições</span> até a primeira curva. O lado de fora está aberto. Dentro ou fora?`,
        choices: [
          { text: 'Interior — risco máximo de posições', label: 'POR DENTRO', risk: 'high',
            outcomes: [
              { prob: 0.40, type: 'success', text: `Linha perfeita! Você cortou o interior e ganhou ${n} posições na primeira curva. Largada excepcional!`, delta: -n },
              { prob: 0.35, type: 'neutral', text: `Tocou em outro carro no interior, mas sem dano. Ganhou 1 posição. Poderia ter sido pior.`, delta: -1 },
              { prob: 0.25, type: 'danger', text: `Colisão no interior! Asa dianteira danificada. Pit stop forçado na volta 1.`, delta: +4 }
            ]
          },
          { text: 'Exterior — linha limpa e segura', label: 'POR FORA', risk: 'med',
            outcomes: [
              { prob: 0.50, type: 'success', text: `Trajetória limpa pelo exterior! Você manteve velocidade e ganhou ${Math.floor(n/2)+1} posições sem toque.`, delta: -Math.floor(n/2)-1 },
              { prob: 0.35, type: 'neutral', text: `Linha pelo exterior mas os carros interiores saíram melhor. Posição mantida.`, delta: 0 },
              { prob: 0.15, type: 'danger', text: `Empurrado para além da pista no exterior. Posição perdida para o juízes.`, delta: +1 }
            ]
          },
          { text: 'Conservar — proteger carro e posição', label: 'CONSERVAR', risk: 'low',
            outcomes: [
              { prob: 0.55, type: 'success', text: `Cautela premiada! O caos à frente eliminou 2 carros. Você ganhou posições sem risco.`, delta: -2 },
              { prob: 0.45, type: 'neutral', text: `Largada conservadora. Você saiu ileso do caos inicial. Posição mantida para batalhar adiante.`, delta: 0 }
            ]
          }
        ]
      };
    }
  },
  // VIRTUAL SAFETY CAR
  {
    type: 'VSC — VIRTUAL SAFETY CAR',
    generate: (ctx) => {
      const rival = ctx.anyRival;
      return {
        text: `<span class="warn-text">VSC ATIVADO</span> — Detrito na pista. Velocidade reduzida. Você está perto da entrada dos boxes. <span class="highlight">${rival}</span> já comunicou ao rádio que vai entrar. Você tem 20 segundos para decidir.`,
        choices: [
          { text: 'Entrar no VSC — aproveitar janela', label: 'ENTRAR', risk: 'med',
            outcomes: [
              { prob: 0.58, type: 'success', text: `VSC pit stop perfeito — tempo "livre" sem perda de posição relativa na pista. Pneus novos e sem custo!`, delta: -1 },
              { prob: 0.30, type: 'neutral', text: `Pit stop no VSC foi limpo mas você saiu na mesma posição. Pneus mais frescos é vantagem para o final.`, delta: 0 },
              { prob: 0.12, type: 'danger', text: `Engano na box! O mecânico soltou o carro antes do pneu estar travado. Parada lenta.`, delta: +1 }
            ]
          },
          { text: 'Ficar fora — posição de pista', label: 'FORA', risk: 'med',
            outcomes: [
              { prob: 0.45, type: 'success', text: `Você ficou fora e agora lidera na posição de pista. Os que entraram estão atrás na fila. Vantagem tática.`, delta: -1 },
              { prob: 0.40, type: 'neutral', text: `Você ficou fora mas ${rival} saiu bem do pit e está colado em você. Batalha nas últimas voltas.`, delta: 0 },
              { prob: 0.15, type: 'danger', text: `Você ficou mas o VSC durou mais que o esperado — seus pneus foram comprometidos pela temperatura baixa.`, delta: +1 }
            ]
          }
        ]
      };
    }
  },
  // ERRO DO RIVAL
  {
    type: 'OPORTUNIDADE — ERRO DO RIVAL',
    generate: (ctx) => {
      const rival = ctx.rivalAhead;
      const corner = Math.floor(Math.random() * ctx.turns) + 1;
      return {
        text: `<span class="highlight">${rival}</span> errou a freada na <span class="warn-text">Curva ${corner}</span> e foi além dos limites de pista! Ele está recuperando o controle do carro. Você tem uma janela de <span class="highlight">menos de 2 segundos</span> para agir.`,
        choices: [
          { text: 'Atacar imediatamente', label: 'AGORA!', risk: 'high',
            outcomes: [
              { prob: 0.60, type: 'success', text: `Aproveitou perfeitamente! ${rival} ainda estava se recuperando quando você já passava. Posição conquistada de forma limpa!`, delta: -1 },
              { prob: 0.28, type: 'neutral', text: `Você atacou mas ${rival} se recuperou rápido. Empate por agora.`, delta: 0 },
              { prob: 0.12, type: 'danger', text: `Você se animou demais e também foi além dos limites. Ambos perdem tempo. Empate de erros.`, delta: +1 }
            ]
          },
          { text: 'Manter pressão e esperar próxima', label: 'PRESSIONAR', risk: 'low',
            outcomes: [
              { prob: 0.55, type: 'success', text: `Pressão constante! ${rival} cometeu segundo erro sob sua pressão. Você passou de forma soberba.`, delta: -1 },
              { prob: 0.45, type: 'neutral', text: `${rival} se recuperou bem. Mas sua pressão é constante — será nas próximas curvas.`, delta: 0 }
            ]
          }
        ]
      };
    }
  },
  // ESTRATÉGIA DE COMBUSTÍVEL
  {
    type: 'ESTRATÉGIA — COMBUSTÍVEL',
    generate: (ctx) => {
      return {
        text: `Engenheiro no rádio: <span class="highlight">"Fuel saving mode dois ativado agora, ou você vai ficar sem combustível nas últimas 8 voltas."</span> Mas o carro à frente está a apenas <span class="warn-text">0.4 segundos</span>. Atacar ou economizar?`,
        choices: [
          { text: 'Ativar modo de economia', label: 'ECONOMIZAR', risk: 'low',
            outcomes: [
              { prob: 0.65, type: 'success', text: `Decisão correta. Você economizou combustível e nas últimas voltas passou o rival que ficou sem gasolina!`, delta: -1 },
              { prob: 0.35, type: 'neutral', text: `Modo de economia ativado. Você manteve posição e chegou ao fim sem problemas. Resultado seguro.`, delta: 0 }
            ]
          },
          { text: 'Forçar agora e resolver depois', label: 'FORÇAR', risk: 'high',
            outcomes: [
              { prob: 0.35, type: 'success', text: `Risco calculado! Você ultrapassou e conseguiu equilibrar o combustível nas últimas voltas. Mestre da estratégia!`, delta: -1 },
              { prob: 0.35, type: 'neutral', text: `Você forçou mas não ultrapassou. Agora o combustível está crítico.`, delta: +1 },
              { prob: 0.30, type: 'danger', text: `Ficou sem combustível! O carro parou na reta principal. DNF por combustível insuficiente.`, delta: +10 }
            ]
          },
          { text: 'Pedir cálculo exato ao engenheiro', label: 'CALCULAR', risk: 'med',
            outcomes: [
              { prob: 0.55, type: 'success', text: `"Você tem exatamente 2 voltas de ataque antes do limite." Você aproveitou perfeitamente e ultrapassou!`, delta: -1 },
              { prob: 0.45, type: 'neutral', text: `Os cálculos mostraram margem mínima. Você manteve posição com segurança total.`, delta: 0 }
            ]
          }
        ]
      };
    }
  },
  // VOLTA DE QUALIFICAÇÃO (STINT RÁPIDO)
  {
    type: 'RITMO — VOLTA RÁPIDA',
    generate: (ctx) => {
      const rival = ctx.rivalAhead;
      return {
        text: `Box ativa o modo "push". <span class="highlight">"${rival} está vulnerável — delta positivo de 0.3s por setor."</span> Esta é uma sequência de 5 voltas onde você pode atacar o ritmo máximo. Tudo ou nada?`,
        choices: [
          { text: 'Push máximo — atacar todos os setores', label: 'MÁXIMO', risk: 'high',
            outcomes: [
              { prob: 0.42, type: 'success', text: `Sequência PERFEITA! Você bateu seu melhor tempo pessoal e abriu brecha para atacar ${rival}. Posição garantida!`, delta: -1 },
              { prob: 0.35, type: 'neutral', text: `Ritmo bom mas não suficiente. ${rival} também acelerou. Status quo.`, delta: 0 },
              { prob: 0.23, type: 'danger', text: `Overdrive! Você forçou além do limite — pneus levantaram bolhas, ritmo caiu drasticamente.`, delta: +2 }
            ]
          },
          { text: 'Ritmo controlado — evitar erro', label: 'CONTROLADO', risk: 'low',
            outcomes: [
              { prob: 0.60, type: 'success', text: `Ritmo preciso e consistente. Sua regularidade fez ${rival} errar ao tentar acompanhar.`, delta: -1 },
              { prob: 0.40, type: 'neutral', text: `Volta limpa mas sem ganho de posição. Ritmo estável para o final.`, delta: 0 }
            ]
          },
          { text: 'Testar limites no Setor 2 apenas', label: 'SETOR 2', risk: 'med',
            outcomes: [
              { prob: 0.50, type: 'success', text: `O Setor 2 foi onde você brilhou! Delta ótimo neste setor abriu a diferença necessária.`, delta: -1 },
              { prob: 0.35, type: 'neutral', text: `Setor 2 bom mas perdeu no Setor 3. Ganho parcial.`, delta: 0 },
              { prob: 0.15, type: 'danger', text: `Ultrapassou os limites de pista no Setor 2 — posição investigada pelos comissários. Penalidade.`, delta: +1 }
            ]
          }
        ]
      };
    }
  },
  // BANDEIRA VERMELHA
  {
    type: 'RELANÇAMENTO — BANDEIRA VERMELHA',
    generate: (ctx) => {
      return {
        text: `<span class="danger-text">BANDEIRA VERMELHA!</span> Corrida interrompida por acidente grave. Relançamento em pé — todos podem trocar pneus SEM penalidade. Sua escolha de composto pode mudar o resultado da corrida.`,
        choices: [
          { text: 'Macios — máxima performance', label: 'MACIO (S)', risk: 'high',
            outcomes: [
              { prob: 0.45, type: 'success', text: `Macios foram decisivos! Você voou no relançamento e ganhou 3 posições nas primeiras voltas. Mas durará?`, delta: -2 },
              { prob: 0.35, type: 'neutral', text: `Macios deram velocidade mas começaram a degradar rápido. Vantagem neutralizada.`, delta: 0 },
              { prob: 0.20, type: 'danger', text: `Macios esgotaram em 8 voltas. Pit stop forçado perdeu todo o ganho do relançamento.`, delta: +3 }
            ]
          },
          { text: 'Médios — equilíbrio risco/recompensa', label: 'MÉDIO (M)', risk: 'med',
            outcomes: [
              { prob: 0.55, type: 'success', text: `Médios foram a escolha certa! Equilíbrio perfeito de velocidade e durabilidade. Ganhou 2 posições e manteve ritmo.`, delta: -1 },
              { prob: 0.40, type: 'neutral', text: `Médios estáveis. Posição mantida com conforto. Estratégia sólida para o final.`, delta: 0 },
              { prob: 0.05, type: 'danger', text: `Médios não aqueceram adequadamente no relançamento. Perdeu posição nas primeiras curvas.`, delta: +1 }
            ]
          },
          { text: 'Duros — apostar no longo prazo', label: 'DURO (H)', risk: 'low',
            outcomes: [
              { prob: 0.50, type: 'success', text: `Longa visão! Os duros fizeram a diferença nas últimas 20 voltas quando todos os rivais foram ao box. Você ficou fora!`, delta: -2 },
              { prob: 0.50, type: 'neutral', text: `Duros lentos no começo. Mas você é o único que não vai precisar parar no final. Aguardando...`, delta: 0 }
            ]
          }
        ]
      };
    }
  },
  // MENSAGEM DO ENGENHEIRO
  {
    type: 'RÁDIO — ORDEM DA EQUIPE',
    generate: (ctx) => {
      const teammate = ctx.teammate;
      const p1 = Math.floor(Math.random() * 3) + 1;
      return {
        text: `Engenheiro no rádio: <span class="highlight">"Atenção ${ctx.playerName}, seu companheiro <strong>${teammate}</strong> está no P${p1} e lutando pelo campeonato. A equipe está pedindo para você não atacar a posição dele nas próximas 5 voltas."</span>`,
        choices: [
          { text: 'Obedecer a ordem da equipe', label: 'OBEDECER', risk: 'low',
            outcomes: [
              { prob: 0.70, type: 'success', text: `Você respeitou a ordem. A equipe agradeceu e te deu pneus mais novos no próximo pit, o que permitiu uma ultrapassagem depois!`, delta: -1 },
              { prob: 0.30, type: 'neutral', text: `Você obedeceu. Sua posição foi mantida mas você perdeu chance de avançar no campeonato pessoal.`, delta: 0 }
            ]
          },
          { text: 'Ignorar — atacar companheiro', label: 'IGNORAR', risk: 'high',
            outcomes: [
              { prob: 0.45, type: 'success', text: `Você ignorou a ordem e ultrapassou ${teammate}! Polêmica no box, mas você ganhou uma posição valiosa.`, delta: -1 },
              { prob: 0.30, type: 'neutral', text: `Você tentou mas ${teammate} defendeu bem e não abriu espaço. Tensão no rádio.`, delta: 0 },
              { prob: 0.25, type: 'danger', text: `Contato com o companheiro! Asa dianteira danificada. Pit stop forçado. Relação com equipe deteriorada.`, delta: +3 }
            ]
          },
          { text: '"Entendido. Mas quero discutir depois."', label: 'QUESTIONAR', risk: 'med',
            outcomes: [
              { prob: 0.55, type: 'success', text: `A equipe ouviu seu argumento e reverteu a ordem! Você tem luz verde para atacar ${teammate}.`, delta: -1 },
              { prob: 0.45, type: 'neutral', text: `A equipe manteve a ordem. Você seguiu o protocolo e manteve a harmonia no box.`, delta: 0 }
            ]
          }
        ]
      };
    }
  },
  // PIT STOP PROBLEM
  {
    type: 'PIT STOP — PROBLEMA NA BOX',
    generate: (ctx) => {
      const issue = ['pneu travado', 'dano no assoalho', 'vazamento de óleo', 'ajuste de asa'][Math.floor(Math.random()*4)];
      return {
        text: `<span class="danger-text">PROBLEMA NO PIT STOP!</span> Os mecânicos detectaram <span class="warn-text">${issue}</span> durante a parada. O engenheiro grita: <span class="highlight">"Aguarda! Aguarda! Problema aqui!"</span>. 15 segundos extras. O que fazer?`,
        choices: [
          { text: 'Aguardar correção completa', label: 'CORRIGIR', risk: 'low',
            outcomes: [
              { prob: 0.65, type: 'success', text: `Os mecânicos corrigiram o ${issue} em 12 segundos extras. Carro perfeito para as voltas finais — decisão certa!`, delta: +2 },
              { prob: 0.35, type: 'neutral', text: `Correção demorou 22 segundos. Você perdeu posições mas o carro está confiável agora.`, delta: +3 }
            ]
          },
          { text: 'Sair mesmo com problema', label: 'SAIR', risk: 'high',
            outcomes: [
              { prob: 0.35, type: 'success', text: `Você saiu! O problema era menor do que parecia. Perdeu apenas 1 posição mas o carro está rodando bem.`, delta: +1 },
              { prob: 0.35, type: 'neutral', text: `O carro estava com o problema mas ainda funcional. Ritmo comprometido em 0.8s por volta.`, delta: +2 },
              { prob: 0.30, type: 'danger', text: `Abandono! O ${issue} se agravou e o carro precisou ser retirado na entrada dos boxes. DNF!`, delta: +20 }
            ]
          },
          { text: 'Pedir avaliação rápida ao engenheiro', label: 'AVALIAR', risk: 'med',
            outcomes: [
              { prob: 0.55, type: 'success', text: `"Pode sair, é cosmético." Você saiu em 8 segundos extras — mínimo necessário e carro funcional.`, delta: +1 },
              { prob: 0.45, type: 'neutral', text: `A avaliação confirmou problema real. Correção em 18 segundos. Posições perdidas mas carro confiável.`, delta: +2 }
            ]
          }
        ]
      };
    }
  },
  // CURVA LENDÁRIA
  {
    type: 'DUELO — CURVA ICÔNICA',
    generate: (ctx) => {
      const rival = ctx.rivalAhead;
      const corners = {
        'GP de Mônaco': 'Curva do Casino', 'GP da Itália': 'Curva Parabolica', 'GP do Japão': 'Curva 130R',
        'GP da Grã-Bretanha': 'Copse', 'GP da Bélgica': 'Eau Rouge', 'GP da Holanda': 'Assen Arenacurb'
      };
      const cornerName = corners[ctx.raceName] || `Curva da Pista ${ctx.city}`;
      return {
        text: `Você se aproxima da <span class="warn-text">${cornerName}</span> — uma das mais difíceis do calendário. <span class="highlight">${rival}</span> está 0.8s à frente. Esta curva exige coragem e precisão absolutas para qualquer tentativa.`,
        choices: [
          { text: `Atacar na ${cornerName}`, label: 'ATAQUE TOTAL', risk: 'high',
            outcomes: [
              { prob: 0.38, type: 'success', text: `LENDÁRIO! Você fez uma ultrapassagem que vai para os livros de história da F1. Na ${cornerName}, de todos os lugares!`, delta: -1 },
              { prob: 0.35, type: 'neutral', text: `Tentativa corajosa mas ${rival} fechou perfeitamente. Admiração nos boxes pela tentativa.`, delta: 0 },
              { prob: 0.27, type: 'danger', text: `Muito ambicioso! Você bateu na barreira tentando a ${cornerName}. Dano no carro — pit stop forçado.`, delta: +4 }
            ]
          },
          { text: 'Preparar para curva seguinte', label: 'PRÓXIMA', risk: 'med',
            outcomes: [
              { prob: 0.50, type: 'success', text: `Posicionamento perfeito! Saindo da curva com slingshot ideal, você passou ${rival} na reta seguinte.`, delta: -1 },
              { prob: 0.50, type: 'neutral', text: `Boa posição de saída mas ${rival} também saiu bem. Neutro por agora.`, delta: 0 }
            ]
          },
          { text: 'Carregar DRS para próxima reta', label: 'DRS PREP.', risk: 'low',
            outcomes: [
              { prob: 0.55, type: 'success', text: `DRS activation perfeita! Você completou a ultrapassagem na reta após a curva icônica.`, delta: -1 },
              { prob: 0.45, type: 'neutral', text: `DRS ativo mas ${rival} manteve ritmo na reta. Travado por enquanto.`, delta: 0 }
            ]
          }
        ]
      };
    }
  }
];

// ===== GAME STATE =====
let G = {
  playerName: '',
  team: null,
  driver: null,
  driverNum: null,
  driverFlag: null,
  teammateDriver: null,
  currentRace: 0,
  raceLog: [],
  driverStandings: [],
  teamStandings: {},
  raceEvents: [],
  currentEvent: 0,
  playerPos: 1,
  playerGap: 0,
  raceResults: [],
  dnf: false,
  tire: 'M',
  lap: 1,
  totalLaps: 58,
  totalEvents: 12,
  eventResults: [],
  finalResult: null,
  topFinishers: []
};

// ===== AI DRIVER POOL (all drivers except player) =====
function buildDriverPool() {
  const pool = [];
  TEAMS.forEach(t => {
    t.drivers.forEach((d, i) => {
      pool.push({
        name: d,
        team: t.name,
        teamId: t.id,
        strength: t.strength,
        num: t.nums[i],
        flag: t.flags[i],
        points: 0
      });
    });
  });
  return pool;
}

// ===== INIT STANDINGS =====
function initStandings() {
  G.driverStandings = buildDriverPool();
  // Remove the player's slot — will be replaced
  G.driverStandings = G.driverStandings.filter(d =>
    !(d.team === G.team.name && d.name === G.driver)
  );
  // Add player
  G.driverStandings.push({
    name: G.playerName,
    team: G.team.name,
    teamId: G.team.id,
    strength: G.team.strength,
    num: G.driverNum,
    flag: '🏁',
    points: 0,
    isPlayer: true
  });

  // Team standings
  G.teamStandings = {};
  TEAMS.forEach(t => { G.teamStandings[t.id] = { name: t.name, color: t.color, points: 0 }; });
}

// ===== SIMULATE AI RACE =====
function simulateAIRace(raceIndex) {
  // Create 20-driver race order
  const drivers = [...G.driverStandings];
  
  // Weighted random for AI positions
  const raceOrder = drivers.map(d => {
    const base = d.strength / 10;
    const noise = (Math.random() - 0.5) * 0.6;
    const score = Math.max(0.05, Math.min(1, base + noise));
    return { ...d, score };
  }).sort((a, b) => b.score - a.score);

  return raceOrder;
}

// ===== AWARD POINTS =====
function awardPoints(raceOrder, playerPos) {
  const pts = [25, 18, 15, 12, 10, 8, 6, 4, 2, 1];
  raceOrder.forEach((d, i) => {
    const p = i < 10 ? pts[i] : 0;
    const standing = G.driverStandings.find(s => s.name === d.name);
    if (standing) standing.points += p;
    G.teamStandings[d.teamId].points += p;
  });
  // Sort standings
  G.driverStandings.sort((a, b) => b.points - a.points);
}

// ===== BUILD RACE EVENTS =====
function buildRaceEvents(race) {
  const totalEvents = Math.floor(Math.random() * 6) + 10; // 10-15
  const events = [];
  const otherDrivers = G.driverStandings.filter(d => !d.isPlayer);
  
  // Shuffle templates
  const templates = [...SCENARIO_TEMPLATES].sort(() => Math.random() - 0.5);
  
  for (let i = 0; i < totalEvents; i++) {
    const tmpl = templates[i % templates.length];
    const rivals = [...otherDrivers].sort(() => Math.random() - 0.5);
    const ctx = {
      raceName: race.name,
      city: race.city,
      turns: race.turns,
      rivalAhead: rivals[0]?.name || 'Verstappen',
      rivalBehind: rivals[1]?.name || 'Norris',
      anyRival: rivals[2]?.name || 'Hamilton',
      teammate: G.teammateDriver,
      playerName: G.playerName
    };
    events.push({ template: tmpl, ctx, lapPct: (i + 1) / totalEvents });
  }
  return events;
}

// ===== SCREEN MANAGEMENT =====
function goToScreen(id) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  window.scrollTo(0, 0);
}

// ===== MENU =====
function goToSetup() {
  goToScreen('screen-setup');
  renderTeamGrid();
}

function showHowToPlay() {
  document.getElementById('how-to-play-modal').classList.add('active');
}
function closeModal(id) {
  document.getElementById(id).classList.remove('active');
}

// ===== TEAM GRID =====
function renderTeamGrid() {
  const grid = document.getElementById('team-grid');
  grid.innerHTML = '';
  TEAMS.forEach(team => {
    const div = document.createElement('div');
    div.className = 'team-card';
    div.onclick = () => selectTeam(team);
    const dots = Array.from({length: 10}, (_, i) =>
      `<div class="strength-dot ${i < team.strength ? 'active' : ''}"></div>`
    ).join('');
    div.innerHTML = `
      <div class="team-color-bar" style="background: linear-gradient(90deg, ${team.color}, ${team.colorAlt})"></div>
      <div class="team-name">${team.name}</div>
      <div class="team-strength">${dots}</div>
      <div class="team-drivers">${team.drivers.join('<br>')}</div>
    `;
    grid.appendChild(div);
  });
}

function selectTeam(team) {
  G.team = team;
  G.selectedDriver = null;
  document.querySelectorAll('.team-card').forEach(c => c.classList.remove('selected'));
  document.querySelectorAll('.team-card')[TEAMS.indexOf(team)].classList.add('selected');
  document.getElementById('team-sel-label').textContent = team.name;
  renderDriverOptions(team);
  document.getElementById('driver-selection').classList.remove('hidden');
  document.getElementById('start-btn').disabled = true;
}

function renderDriverOptions(team) {
  const container = document.getElementById('driver-options');
  container.innerHTML = '';
  team.drivers.forEach((driver, i) => {
    const btn = document.createElement('button');
    btn.className = 'driver-btn';
    btn.innerHTML = `
      <div class="driver-btn-num">${team.nums[i]}</div>
      <div class="driver-btn-name">${driver}</div>
      <div style="font-size:0.75rem;color:var(--text2);margin-top:4px">${team.flags[i]}</div>
    `;
    btn.onclick = () => selectDriver(driver, i, btn, team);
    container.appendChild(btn);
  });
}

function selectDriver(driver, idx, btn, team) {
  G.driver = driver;
  G.driverNum = team.nums[idx];
  G.driverFlag = team.flags[idx];
  G.teammateDriver = team.drivers[idx === 0 ? 1 : 0];
  document.querySelectorAll('.driver-btn').forEach(b => b.classList.remove('selected'));
  btn.classList.add('selected');
  checkStartReady();
}

function checkStartReady() {
  const name = document.getElementById('player-name').value.trim();
  document.getElementById('start-btn').disabled = !(name && G.team && G.driver);
}

document.addEventListener('DOMContentLoaded', () => {
  document.getElementById('player-name').addEventListener('input', checkStartReady);
});

// ===== START SEASON =====
function startSeason() {
  const name = document.getElementById('player-name').value.trim();
  if (!name) return;
  G.playerName = name;
  G.currentRace = 0;
  initStandings();
  goToChampionship();
}

// ===== CHAMPIONSHIP SCREEN =====
function goToChampionship() {
  renderCalendarStrip();
  renderChampionshipTable();
  renderCalendarList();
  renderTeamsTable();
  renderChampActionBtn();
  switchTab('tab-drivers');
  goToScreen('screen-championship');
}

function renderCalendarStrip() {
  const strip = document.getElementById('calendar-strip');
  strip.innerHTML = '';
  CALENDAR.forEach((_, i) => {
    const dot = document.createElement('div');
    dot.className = 'cal-dot' +
      (i < G.currentRace ? ' done' : '') +
      (i === G.currentRace ? ' current' : '');
    dot.title = CALENDAR[i].name;
    strip.appendChild(dot);
  });
}

function renderChampionshipTable() {
  const table = document.getElementById('champ-table');
  const sorted = [...G.driverStandings].sort((a,b) => b.points - a.points);
  let html = `<thead><tr>
    <th>P</th><th>Piloto</th><th>Equipe</th><th style="text-align:right">PTS</th>
  </tr></thead><tbody>`;
  sorted.forEach((d, i) => {
    const isPlayer = d.isPlayer;
    const posClass = i === 0 ? 'p1' : i === 1 ? 'p2' : i === 2 ? 'p3' : 'other';
    const badgeClass = isPlayer ? 'player' : posClass;
    html += `<tr class="${isPlayer ? 'player-row' : ''}">
      <td><span class="pos-badge ${badgeClass}">${i+1}</span></td>
      <td>${d.flag || ''} ${isPlayer ? `<strong>${d.name}</strong>` : d.name}${isPlayer ? ' <span style="color:var(--red);font-size:0.65rem">● VOCÊ</span>' : ''}</td>
      <td><span class="team-tag">${d.team}</span></td>
      <td style="text-align:right" class="pts-cell">${d.points}</td>
    </tr>`;
  });
  html += '</tbody>';
  table.innerHTML = html;
}

function renderCalendarList() {
  const container = document.getElementById('calendar-list');
  let html = '';
  CALENDAR.forEach((race, i) => {
    const status = i < G.currentRace ? 'done' : i === G.currentRace ? 'current' : 'upcoming';
    const statusColor = status === 'done' ? 'var(--success)' : status === 'current' ? 'var(--red)' : 'var(--text3)';
    const statusLabel = status === 'done' ? 'CONCLUÍDO' : status === 'current' ? 'PRÓXIMO' : `GP ${i+1}`;
    html += `<div style="display:flex;align-items:center;gap:12px;padding:10px 0;border-bottom:1px solid var(--border)">
      <div style="width:28px;height:28px;border-radius:50%;background:var(--bg3);display:flex;align-items:center;justify-content:center;font-size:0.7rem;font-weight:900;color:${statusColor};flex-shrink:0">${i+1}</div>
      <div style="flex:1">
        <div style="font-size:0.85rem;font-weight:700">${race.name}</div>
        <div style="font-size:0.68rem;color:var(--text3)">${race.city} · ${race.laps} voltas</div>
      </div>
      <div style="font-size:0.65rem;letter-spacing:0.15em;color:${statusColor}">${statusLabel}</div>
    </div>`;
  });
  container.innerHTML = html;
}

function renderTeamsTable() {
  const table = document.getElementById('teams-table');
  const sorted = Object.entries(G.teamStandings).sort((a,b) => b[1].points - a[1].points);
  let html = `<thead><tr><th>P</th><th>Equipe</th><th style="text-align:right">PTS</th></tr></thead><tbody>`;
  sorted.forEach(([id, t], i) => {
    const team = TEAMS.find(x => x.id === id);
    const isPlayerTeam = id === G.team.id;
    html += `<tr class="${isPlayerTeam ? 'player-row' : ''}">
      <td><span class="pos-badge ${i<3?['p1','p2','p3'][i]:'other'}">${i+1}</span></td>
      <td><span style="display:inline-block;width:10px;height:10px;border-radius:50%;background:${team.color};margin-right:8px;vertical-align:middle"></span>${t.name}${isPlayerTeam ? ' <span style="color:var(--red);font-size:0.65rem">● SUA EQUIPE</span>' : ''}</td>
      <td style="text-align:right" class="pts-cell">${t.points}</td>
    </tr>`;
  });
  html += '</tbody>';
  table.innerHTML = html;
}

function renderChampActionBtn() {
  const wrap = document.getElementById('champ-action-btn');
  if (G.currentRace >= CALENDAR.length) {
    wrap.innerHTML = `<div class="card" style="text-align:center;padding:32px">
      <div style="font-size:2rem;font-weight:900;color:var(--gold)">🏆 TEMPORADA ENCERRADA</div>
      <div style="font-size:1rem;color:var(--text2);margin-top:8px">
        ${getChampionText()}
      </div>
      <button class="btn btn-primary btn-full btn-lg mt-24" onclick="newSeason()">NOVA TEMPORADA</button>
    </div>`;
  } else {
    const race = CALENDAR[G.currentRace];
    wrap.innerHTML = `
      <div class="alert-box">
        <strong>PRÓXIMO: GP #${G.currentRace+1}</strong> — ${race.name}<br>
        <span style="color:var(--text2);font-size:0.78rem">${race.city} · ${race.laps} voltas · ${race.turns} curvas</span>
      </div>
      <button class="btn btn-primary btn-full btn-lg" onclick="startRace()">
        ▶ IR PARA A PISTA — ${race.name.toUpperCase()}
      </button>`;
  }
}

function getChampionText() {
  const sorted = [...G.driverStandings].sort((a,b) => b.points - a.points);
  const player = sorted.find(d => d.isPlayer);
  const playerPos = sorted.indexOf(player) + 1;
  if (playerPos === 1) return `🎉 VOCÊ É CAMPEÃO MUNDIAL! ${player.points} pontos!`;
  return `Você terminou em P${playerPos}° com ${player.points} pontos. Campeão: ${sorted[0].name} (${sorted[0].points} pts)`;
}

function switchTab(id) {
  document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
  document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  const idx = ['tab-drivers','tab-calendar','tab-teams'].indexOf(id);
  document.querySelectorAll('.tab-btn')[idx].classList.add('active');
}

// ===== RACE SCREEN =====
function startRace() {
  const race = CALENDAR[G.currentRace];
  G.totalLaps = race.laps;
  G.totalEvents = Math.floor(Math.random() * 6) + 10;
  G.currentEvent = 0;
  G.raceEvents = buildRaceEvents(race);
  G.totalEvents = G.raceEvents.length;
  G.dnf = false;
  G.eventResults = [];
  G.raceLog = [];
  G.tire = ['S','M','M','H'][Math.floor(Math.random()*4)];
  
  // Starting position — weighted by team strength
  const strengthPct = G.team.strength / 10;
  const basePos = Math.floor(20 - (strengthPct * 16)) + 1;
  G.playerPos = Math.max(1, Math.min(20, basePos + Math.floor((Math.random()-0.5) * 6)));
  G.playerGap = G.playerPos === 1 ? 0 : parseFloat((Math.random() * 20 + G.playerPos * 1.2).toFixed(1));
  
  // Render race header
  document.getElementById('race-num').textContent = G.currentRace + 1;
  document.getElementById('race-name-display').textContent = race.name;
  updateRaceStats();
  
  // Timeline
  renderEventTimeline();
  
  // Show race screen
  goToScreen('screen-race');
  
  // Show first event
  showEvent(0);
}

function updateRaceStats() {
  document.getElementById('stat-pos').textContent = `P${G.playerPos}`;
  document.getElementById('stat-gap').textContent = G.playerPos === 1 ? 'LÍDER' : `+${G.playerGap.toFixed(1)}s`;
  document.getElementById('stat-lap').textContent = `${G.lap}/${G.totalLaps}`;
  
  const tireColors = { S:'#FF1744', M:'#FFD700', H:'#E0E0E0', I:'#00C853', W:'#2196F3' };
  const tireEl = document.getElementById('stat-tire');
  tireEl.textContent = G.tire;
  tireEl.style.color = tireColors[G.tire] || 'var(--text)';
}

function renderEventTimeline() {
  const timeline = document.getElementById('event-timeline');
  timeline.innerHTML = '';
  for (let i = 0; i < G.totalEvents; i++) {
    const dot = document.createElement('div');
    dot.className = 'event-dot' + (i === G.currentEvent ? ' current' : '');
    dot.id = `evt-dot-${i}`;
    timeline.appendChild(dot);
  }
}

function updateTimeline(eventIdx, result) {
  const dot = document.getElementById(`evt-dot-${eventIdx}`);
  if (dot) {
    dot.classList.remove('current');
    dot.classList.add(`done-${result}`);
  }
  if (eventIdx + 1 < G.totalEvents) {
    const next = document.getElementById(`evt-dot-${eventIdx + 1}`);
    if (next) next.classList.add('current');
  }
}

function showEvent(idx) {
  const event = G.raceEvents[idx];
  const generated = event.template.generate(event.ctx);
  
  // Update lap display
  G.lap = Math.max(1, Math.floor(event.lapPct * G.totalLaps));
  updateRaceStats();
  
  // Progress bar
  const pct = (idx / G.totalEvents) * 100;
  document.getElementById('event-progress').style.width = pct + '%';
  
  // Scenario
  document.getElementById('scenario-lap').textContent = 
    `VOLTA ${G.lap} DE ${G.totalLaps} · EVENTO ${idx+1}/${G.totalEvents}`;
  document.getElementById('scenario-type').textContent = event.template.type;
  document.getElementById('scenario-text').innerHTML = generated.text;
  
  // Choices
  const grid = document.getElementById('choices-grid');
  grid.innerHTML = '';
  generated.choices.forEach((choice, i) => {
    const riskLevel = choice.risk || 'med';
    const riskLabel = { high: 'ALTO RISCO', med: 'RISCO MÉDIO', low: 'BAIXO RISCO' }[riskLevel];
    const riskClass = { high: 'risk-high', med: 'risk-med', low: 'risk-low' }[riskLevel];
    
    // Build odds pills
    const outcomes = choice.outcomes;
    const successPct = Math.round(outcomes.filter(o => o.type === 'success').reduce((s,o) => s+o.prob, 0) * 100);
    const dangerPct = Math.round(outcomes.filter(o => o.type === 'danger').reduce((s,o) => s+o.prob, 0) * 100);
    const neutralPct = 100 - successPct - dangerPct;
    
    const btn = document.createElement('button');
    btn.className = 'choice-btn';
    btn.innerHTML = `
      <div class="choice-label">${String.fromCharCode(65+i)} — ${choice.label}</div>
      <div class="choice-text">${choice.text}</div>
      <div class="choice-risk"><span class="${riskClass}">${riskLabel}</span></div>
      <div class="choice-odds">
        <span class="odds-pill up">✓ ${successPct}%</span>
        ${neutralPct > 0 ? `<span class="odds-pill neutral">~ ${neutralPct}%</span>` : ''}
        ${dangerPct > 0 ? `<span class="odds-pill down">✗ ${dangerPct}%</span>` : ''}
      </div>
    `;
    btn.onclick = () => resolveChoice(choice, idx, btn);
    grid.appendChild(btn);
  });
  
  // Show scenario, hide feedback
  document.getElementById('scenario-container').style.display = 'block';
  document.getElementById('feedback-container').innerHTML = '';
  document.getElementById('next-event-wrap').classList.add('hidden');
}

function resolveChoice(choice, eventIdx, clickedBtn) {
  // Disable all choice buttons
  document.querySelectorAll('.choice-btn').forEach(b => {
    b.style.pointerEvents = 'none';
    b.style.opacity = '0.5';
  });
  clickedBtn.style.opacity = '1';
  clickedBtn.style.borderColor = 'var(--neon)';

  // Roll the dice
  const roll = Math.random();
  let cumulative = 0;
  let selectedOutcome = null;
  for (const outcome of choice.outcomes) {
    cumulative += outcome.prob;
    if (roll <= cumulative) {
      selectedOutcome = outcome;
      break;
    }
  }
  if (!selectedOutcome) selectedOutcome = choice.outcomes[choice.outcomes.length - 1];
  
  // Check for DNF trigger
  const isDNF = selectedOutcome.delta >= 20 || 
    (selectedOutcome.type === 'danger' && selectedOutcome.text.includes('DNF'));
  
  if (isDNF && !G.dnf) {
    G.dnf = true;
    G.playerPos = Math.floor(Math.random() * 5) + 16;
    const dnfReasons = [
      selectedOutcome.text,
      'Falha mecânica na caixa de câmbio.',
      'Motor explodiu ao ser forçado além do limite.',
      'Acidente na saída dos boxes — carro irreparável.'
    ];
    document.getElementById('dnf-reason').textContent = dnfReasons[0];
    setTimeout(() => {
      document.getElementById('dnf-overlay').classList.add('active');
    }, 800);
    G.raceLog.push(`<span class="log-danger">❌ VOLTA ${G.lap}: ABANDONO — ${selectedOutcome.text}</span>`);
    G.eventResults.push('danger');
    updateTimeline(eventIdx, 'danger');
    return;
  }

  // Apply position delta
  const prevPos = G.playerPos;
  G.playerPos = Math.max(1, Math.min(20, G.playerPos + selectedOutcome.delta));
  if (G.playerPos === 1) {
    G.playerGap = 0;
  } else {
    G.playerGap = Math.max(0, G.playerGap + selectedOutcome.delta * 2.5 + (Math.random() - 0.5) * 2);
    G.playerGap = parseFloat(G.playerGap.toFixed(1));
  }
  
  // Randomize tire change
  if (selectedOutcome.text.includes('pneu') || selectedOutcome.text.includes('Pit') || selectedOutcome.text.includes('pit')) {
    G.tire = ['S','M','M','H'][Math.floor(Math.random()*4)];
  }
  
  updateRaceStats();
  updateTimeline(eventIdx, selectedOutcome.type);
  G.eventResults.push(selectedOutcome.type);
  
  // Delta text
  let deltaText = '';
  if (G.playerPos < prevPos) {
    deltaText = `<strong style="color:var(--success)">▲ +${prevPos - G.playerPos} posição(ões)</strong> — agora em P${G.playerPos}`;
  } else if (G.playerPos > prevPos) {
    deltaText = `<strong style="color:var(--danger)">▼ -${G.playerPos - prevPos} posição(ões)</strong> — agora em P${G.playerPos}`;
  } else {
    deltaText = `<strong style="color:var(--warn)">= Posição mantida</strong> em P${G.playerPos}`;
  }
  
  // Show feedback
  const feedbackContainer = document.getElementById('feedback-container');
  const fb = document.createElement('div');
  fb.className = `feedback-box ${selectedOutcome.type}`;
  fb.innerHTML = `
    <div class="feedback-tag">${selectedOutcome.type === 'success' ? '✓ SUCESSO' : selectedOutcome.type === 'danger' ? '✗ FALHA' : '~ NEUTRO'}</div>
    <div class="feedback-text">${selectedOutcome.text}</div>
    <div class="feedback-delta">${deltaText}</div>
  `;
  feedbackContainer.innerHTML = '';
  feedbackContainer.appendChild(fb);
  
  // Log
  const emoji = selectedOutcome.type === 'success' ? '✓' : selectedOutcome.type === 'danger' ? '✗' : '~';
  G.raceLog.push(`<span class="log-${selectedOutcome.type}">${emoji} VOLTA ${G.lap}: ${selectedOutcome.text}</span>`);
  
  // Hide scenario, show next
  document.getElementById('scenario-container').style.display = 'none';
  document.getElementById('next-event-wrap').classList.remove('hidden');
  
  G.currentEvent++;
}

function nextEvent() {
  if (G.currentEvent >= G.totalEvents) {
    finishRace();
  } else {
    showEvent(G.currentEvent);
  }
}

function acknowledgeDNF() {
  document.getElementById('dnf-overlay').classList.remove('active');
  finishRace();
}

// ===== FINISH RACE =====
function finishRace() {
  const race = CALENDAR[G.currentRace];
  
  // Simulate full race results
  const aiOrder = simulateAIRace(G.currentRace);
  
  // Find player in AI order and replace with player's actual position
  const finalOrder = aiOrder.filter(d => !d.isPlayer);
  
  // Insert player at their final position
  finalOrder.splice(G.playerPos - 1, 0, {
    ...G.driverStandings.find(d => d.isPlayer),
    isPlayer: true
  });
  
  // Clamp to 20 drivers
  const top20 = finalOrder.slice(0, 20);
  G.raceResults = top20;
  
  // Award points
  const pts = [25,18,15,12,10,8,6,4,2,1];
  top20.forEach((d, i) => {
    const p = i < 10 ? pts[i] : 0;
    const standing = G.driverStandings.find(s => s.name === d.name);
    if (standing) standing.points += p;
    if (d.teamId && G.teamStandings[d.teamId]) {
      G.teamStandings[d.teamId].points += p;
    }
  });
  
  G.driverStandings.sort((a,b) => b.points - a.points);
  
  // Player result
  const playerFinish = top20.findIndex(d => d.isPlayer) + 1 || G.playerPos;
  const playerPts = playerFinish <= 10 ? pts[playerFinish - 1] : 0;
  G.finalResult = { pos: playerFinish, pts: playerPts, race: race.name };
  
  // Podium
  G.topFinishers = top20.slice(0, 3);
  
  showResults();
}

// ===== RESULTS SCREEN =====
function showResults() {
  const { pos, pts, race } = G.finalResult;
  
  document.getElementById('result-race-label').textContent = `${race} — RESULTADO`;
  
  // Player result box
  const suffix = pos === 1 ? '°' : pos === 2 ? '°' : pos === 3 ? '°' : '°';
  document.getElementById('result-pos-number').innerHTML = `P<span id="result-pos">${pos}</span>`;
  document.getElementById('result-pos').textContent = pos;
  
  const resultNum = document.querySelector('.result-pos-number');
  if (pos === 1) resultNum.style.color = 'var(--gold)';
  else if (pos === 2) resultNum.style.color = 'var(--silver)';
  else if (pos === 3) resultNum.style.color = 'var(--bronze)';
  else resultNum.style.color = 'var(--red)';
  
  document.getElementById('result-pts-earned').textContent = pts;
  
  let summary = G.dnf ? 'Abandono — 0 pontos nesta corrida.' :
    pos === 1 ? '🏆 VITÓRIA! Desempenho perfeito!' :
    pos <= 3 ? '🥈 Pódio conquistado! Excelente corrida!' :
    pos <= 10 ? `✓ Pontuação garantida no Top 10.` :
    `Fora dos pontos nesta rodada.`;
  document.getElementById('result-summary').textContent = summary;
  
  // Podium
  renderPodium();
  
  // Race result table (top 10)
  renderRaceResultTable();
  
  // Race log
  document.getElementById('race-log').innerHTML = G.raceLog.join('<br>') || '<span class="text-muted">Sem eventos registrados.</span>';
  
  // Next race button
  const wrap = document.getElementById('next-race-btn-wrap');
  G.currentRace++;
  if (G.currentRace >= CALENDAR.length) {
    wrap.innerHTML = `<button class="btn btn-primary btn-full btn-lg" onclick="goToChampionship()">VER RESULTADO FINAL DO CAMPEONATO →</button>`;
  } else {
    wrap.innerHTML = `
      <div class="flex gap-8" style="flex-wrap:wrap">
        <button class="btn btn-primary" style="flex:1" onclick="goToChampionship()">CLASSIFICAÇÃO DO CAMPEONATO →</button>
        <button class="btn btn-secondary" style="flex:1" onclick="startRace()">GP ${G.currentRace+1}: ${CALENDAR[G.currentRace]?.name.split(' ').slice(-1)[0]} →</button>
      </div>`;
  }
  
  goToScreen('screen-results');
}

function renderPodium() {
  const wrap = document.getElementById('podium-wrap');
  const top3 = G.topFinishers;
  if (!top3 || top3.length < 3) { wrap.innerHTML = ''; return; }
  
  wrap.innerHTML = `
    <div class="podium-slot">
      <div class="podium-name">${top3[1]?.flag || ''} ${top3[1]?.name || ''}</div>
      <div class="podium-team">${top3[1]?.team || ''}</div>
      <div class="podium-block p2">2</div>
    </div>
    <div class="podium-slot">
      <div class="podium-name">${top3[0]?.flag || ''} ${top3[0]?.name || ''}</div>
      <div class="podium-team">${top3[0]?.team || ''}</div>
      <div class="podium-block p1">1</div>
    </div>
    <div class="podium-slot">
      <div class="podium-name">${top3[2]?.flag || ''} ${top3[2]?.name || ''}</div>
      <div class="podium-team">${top3[2]?.team || ''}</div>
      <div class="podium-block p3">3</div>
    </div>`;
}

function renderRaceResultTable() {
  const table = document.getElementById('race-result-table');
  const pts = [25,18,15,12,10,8,6,4,2,1];
  const top10 = G.raceResults.slice(0, 10);
  
  let html = `<thead><tr><th>P</th><th>Piloto</th><th>Equipe</th><th style="text-align:right">PTS</th></tr></thead><tbody>`;
  top10.forEach((d, i) => {
    const p = pts[i];
    const isPlayer = d.isPlayer;
    const posClass = i === 0 ? 'p1' : i === 1 ? 'p2' : i === 2 ? 'p3' : 'other';
    const badgeClass = isPlayer ? 'player' : posClass;
    html += `<tr class="${isPlayer ? 'player-row' : ''}">
      <td><span class="pos-badge ${badgeClass}">${i+1}</span></td>
      <td>${d.flag || ''} ${isPlayer ? `<strong>${d.name}</strong>` : d.name}</td>
      <td><span class="team-tag">${d.team || ''}</span></td>
      <td style="text-align:right" class="pts-cell">${p}</td>
    </tr>`;
  });
  html += '</tbody>';
  table.innerHTML = html;
}

// ===== NEW SEASON =====
function newSeason() {
  G.currentRace = 0;
  initStandings();
  goToChampionship();
}

// ===== KEYBOARD SHORTCUTS =====
document.addEventListener('keydown', (e) => {
  if (e.key === 'Escape') {
    document.querySelectorAll('.modal-overlay.active').forEach(m => m.classList.remove('active'));
  }
});

// Close modal on overlay click
document.querySelectorAll('.modal-overlay').forEach(overlay => {
  overlay.addEventListener('click', (e) => {
    if (e.target === overlay) overlay.classList.remove('active');
  });
});
</script>
</body>
</html>
