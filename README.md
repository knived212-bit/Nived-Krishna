[taskify-complete.html](https://github.com/user-attachments/files/32141639/taskify-complete.html)

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>FlowState</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&family=Fraunces:opsz,wght@9..144,600;9..144,700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #f3f7f6;
      --panel: rgba(255, 255, 255, 0.94);
      --panel-strong: #ffffff;
      --text: #16211d;
      --muted: #62716b;
      --border: rgba(18, 38, 33, 0.12);
      --accent: #ff7957;
      --accent-deep: #d85e42;
      --teal: #0f9f8f;
      --indigo: #4253d8;
      --amber: #f2b84b;
      --success: #27986f;
      --danger: #d8544a;
      --shadow: 0 12px 30px rgba(22, 35, 31, 0.12);
      --wash-a: rgba(15, 159, 143, 0.12);
      --wash-b: rgba(66, 83, 216, 0.08);
      --wash-c: rgba(255, 121, 87, 0.1);
      --grid-line: rgba(22, 33, 29, 0.035);
      --page-start: #f8fbfa;
    }

    body[data-theme="dark"] {
      --bg: #101715;
      --panel: rgba(20, 28, 26, 0.96);
      --panel-strong: #18211f;
      --text: #f0f6f3;
      --muted: #9db0a8;
      --border: rgba(184, 216, 202, 0.14);
      --accent: #ff8a67;
      --accent-deep: #e56f4d;
      --teal: #66c4af;
      --indigo: #8f94ff;
      --amber: #f5c45d;
      --success: #66c49b;
      --danger: #f07468;
      --shadow: 0 18px 42px rgba(0, 0, 0, 0.34);
      --wash-a: rgba(102, 196, 175, 0.12);
      --wash-b: rgba(143, 148, 255, 0.12);
      --wash-c: rgba(255, 138, 103, 0.1);
      --grid-line: rgba(240, 246, 243, 0.035);
      --page-start: #0d1311;
    }

    body[data-color-theme="sunrise"] {
      --accent: #f19a3e;
      --accent-deep: #cf5d2e;
      --teal: #dc6d35;
      --indigo: #bf4c83;
      --wash-a: rgba(220, 109, 53, 0.13);
      --wash-b: rgba(191, 76, 131, 0.09);
      --wash-c: rgba(241, 154, 62, 0.14);
    }

    body[data-theme="dark"][data-color-theme="sunrise"] {
      --accent: #ffad66;
      --accent-deep: #f47d4b;
      --teal: #ff9863;
      --indigo: #ed77ac;
      --wash-a: rgba(255, 152, 99, 0.13);
      --wash-b: rgba(237, 119, 172, 0.1);
      --wash-c: rgba(255, 173, 102, 0.12);
    }

    body[data-color-theme="forest"] {
      --accent: #d49c36;
      --accent-deep: #9a6f1d;
      --teal: #247b5b;
      --indigo: #4f7d3a;
      --wash-a: rgba(36, 123, 91, 0.13);
      --wash-b: rgba(79, 125, 58, 0.1);
      --wash-c: rgba(212, 156, 54, 0.13);
    }

    body[data-theme="dark"][data-color-theme="forest"] {
      --accent: #f0c267;
      --accent-deep: #d29b3e;
      --teal: #75c59f;
      --indigo: #9fce74;
      --wash-a: rgba(117, 197, 159, 0.13);
      --wash-b: rgba(159, 206, 116, 0.1);
      --wash-c: rgba(240, 194, 103, 0.11);
    }

    body[data-color-theme="sky"] {
      --accent: #ef6b82;
      --accent-deep: #c34c67;
      --teal: #168ca8;
      --indigo: #4f73d9;
      --wash-a: rgba(22, 140, 168, 0.13);
      --wash-b: rgba(79, 115, 217, 0.1);
      --wash-c: rgba(239, 107, 130, 0.1);
    }

    body[data-theme="dark"][data-color-theme="sky"] {
      --accent: #ff8da0;
      --accent-deep: #e66580;
      --teal: #6fc8df;
      --indigo: #91a7ff;
      --wash-a: rgba(111, 200, 223, 0.13);
      --wash-b: rgba(145, 167, 255, 0.11);
      --wash-c: rgba(255, 141, 160, 0.1);
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      font-family: "Space Grotesk", sans-serif;
      color: var(--text);
      background:
        linear-gradient(135deg, var(--wash-a), var(--wash-b) 42%, var(--wash-c)),
        repeating-linear-gradient(90deg, var(--grid-line) 0 1px, transparent 1px 64px),
        linear-gradient(180deg, var(--page-start), var(--bg));
    }

    body[data-theme="dark"] {
      background:
        linear-gradient(135deg, var(--wash-a), var(--wash-b) 45%, var(--wash-c)),
        repeating-linear-gradient(90deg, var(--grid-line) 0 1px, transparent 1px 64px),
        linear-gradient(180deg, var(--page-start), var(--bg));
    }

    .app-shell {
      width: min(1180px, calc(100% - 1.5rem));
      margin: 0 auto;
      padding: 14px 0 28px;
      display: grid;
      gap: 12px;
    }

    .header-shell,
    .panel,
    .stat-card,
    .task-card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 8px;
      box-shadow: var(--shadow);
    }

    .header-shell {
      padding: 16px;
      position: relative;
      overflow: hidden;
      background:
        linear-gradient(90deg, var(--wash-a), transparent 28%),
        linear-gradient(135deg, rgba(255, 255, 255, 0.96), rgba(245, 249, 248, 0.92));
    }

    .header-shell::before {
      content: "";
      position: absolute;
      inset: 0 0 auto;
      height: 4px;
      background: linear-gradient(90deg, var(--teal), var(--indigo), var(--accent));
    }

    body[data-theme="dark"] .header-shell {
      background:
        linear-gradient(90deg, var(--wash-a), transparent 28%),
        linear-gradient(135deg, rgba(20, 29, 25, 0.96), rgba(18, 27, 23, 0.92));
    }

    .topbar,
    .panel-top,
    .task-card-top,
    .task-meta-row,
    .tasks-heading {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .header-controls {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      justify-content: flex-end;
    }

    .intro-strip {
      margin-top: 10px;
      display: flex;
      justify-content: space-between;
      align-items: end;
      gap: 12px;
    }

    .brand-chip,
    .intro-badge,
    .theme-toggle,
    .meta-chip,
    .duration-box,
    .calendar-day,
    .current-task-card {
      border: 1px solid var(--border);
    }

    .brand-chip {
      padding: 8px 12px;
      border-radius: 999px;
      background: rgba(15, 159, 143, 0.1);
      color: var(--teal);
      font-size: 12px;
      font-weight: 700;
    }

    .theme-toggle {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 8px;
      border-radius: 999px;
      background: var(--panel);
    }

    .color-theme-control select {
      width: auto;
      min-height: 34px;
      padding: 6px 26px 6px 10px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
    }

    .theme-label,
    .muted-text,
    .task-category,
    .schedule-label,
    .today-date-label,
    .task-time-range {
      color: var(--muted);
    }

    .theme-label,
    .task-category,
    .schedule-label,
    .today-date-label,
    .stat-label {
      font-size: 12px;
    }

    .eyebrow {
      margin: 0 0 6px;
      color: var(--teal);
      text-transform: uppercase;
      letter-spacing: 0;
      font-size: 11px;
      font-weight: 700;
    }

    .app-title,
    h2,
    h3 {
      margin: 0;
      font-family: "Fraunces", serif;
    }

    .app-title {
      font-size: clamp(2.1rem, 4vw, 3.4rem);
      line-height: 0.95;
      background: linear-gradient(135deg, var(--teal), var(--indigo));
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .welcome-text,
    .muted-text,
    .task-details {
      margin: 6px 0 0;
      font-size: 13px;
      line-height: 1.5;
    }

    .today-date-label {
      display: inline-flex;
      margin-top: 4px;
      font-weight: 700;
    }

    .intro-badge {
      min-width: 180px;
      padding: 10px;
      border-radius: 8px;
      text-align: right;
      background: rgba(255, 255, 255, 0.45);
    }

    body[data-theme="dark"] .intro-badge,
    body[data-theme="dark"] .current-task-card,
    body[data-theme="dark"] .meta-chip,
    body[data-theme="dark"] .duration-box,
    body[data-theme="dark"] .calendar-day {
      background: rgba(24, 34, 29, 0.72);
    }

    .intro-badge-label {
      display: block;
      margin-bottom: 4px;
      color: var(--muted);
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0;
    }

    .stats-strip {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .stat-card {
      padding: 12px 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      min-height: 66px;
    }

    .stat-card strong {
      display: block;
      font-size: 28px;
    }

    .stat-card.accent {
      background: linear-gradient(135deg, rgba(15, 159, 143, 0.94), rgba(66, 83, 216, 0.94));
      color: #fff9f5;
    }

    .stat-card.accent .stat-label {
      color: rgba(255, 249, 245, 0.82);
    }

    .dashboard {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 12px;
    }

    .tasks-panel {
      order: 1;
      grid-column: 1 / -1;
    }

    .pomodoro-panel {
      order: 2;
    }

    .add-panel {
      order: 3;
    }

    .panel {
      padding: 14px;
    }

    .panel h2 {
      font-size: 22px;
      line-height: 1.05;
    }

    .priority-panel .task-list {
      margin-top: 12px;
    }

    .filters,
    .button-row,
    .pomodoro-buttons,
    .current-task-meta {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .ghost-button,
    .filter-button,
    .primary-button,
    .delete-button,
    .focus-button,
    .duration-preset-button,
    .timer-pause-button {
      border: none;
      border-radius: 8px;
      font: inherit;
      cursor: pointer;
      min-height: 38px;
      transition: transform 160ms ease, background 160ms ease, color 160ms ease, box-shadow 160ms ease;
    }

    .ghost-button:hover,
    .filter-button:hover,
    .primary-button:hover,
    .focus-button:hover,
    .duration-preset-button:hover,
    .timer-pause-button:hover {
      transform: translateY(-1px);
    }

    .ghost-button,
    .filter-button {
      padding: 9px 12px;
      background: rgba(18, 38, 33, 0.06);
      color: var(--muted);
    }

    body[data-theme="dark"] .ghost-button,
    body[data-theme="dark"] .filter-button {
      background: rgba(182, 211, 196, 0.08);
    }

    .filter-button.active {
      background: var(--teal);
      color: #fff;
      box-shadow: 0 8px 18px rgba(15, 159, 143, 0.22);
    }

    .primary-button {
      padding: 10px 14px;
      background: linear-gradient(135deg, var(--teal), var(--indigo));
      color: #fffaf4;
      font-weight: 700;
      box-shadow: 0 10px 20px rgba(66, 83, 216, 0.18);
    }

    .primary-button:disabled,
    .ghost-button:disabled,
    .timer-pause-button:disabled {
      cursor: not-allowed;
      opacity: 0.55;
      transform: none;
    }

    .stack-field,
    .task-form,
    label,
    .task-check {
      display: grid;
      gap: 8px;
    }

    .task-form {
      margin-top: 14px;
      gap: 12px;
    }

    .task-title-field input {
      min-height: 46px;
      font-size: 16px;
    }

    .form-grid,
    .form-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    input,
    select,
    textarea,
    .duration-box {
      width: 100%;
      padding: 10px 12px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--panel-strong);
      color: var(--text);
      font: inherit;
    }

    input:hover,
    select:hover,
    textarea:hover {
      border-color: rgba(15, 159, 143, 0.34);
    }

    textarea {
      resize: vertical;
      min-height: 78px;
    }

    .duration-box {
      min-height: 42px;
      display: inline-flex;
      align-items: center;
      font-weight: 700;
      color: var(--accent-deep);
    }

    .quick-duration-panel {
      padding: 10px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: rgba(15, 159, 143, 0.06);
    }

    .quick-duration-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 8px;
    }

    .quick-duration-header .duration-box {
      width: auto;
      min-height: auto;
      padding: 4px 8px;
      white-space: nowrap;
    }

    .duration-presets {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
    }

    .duration-preset-button {
      min-height: 36px;
      background: var(--panel-strong);
      color: var(--muted);
      border: 1px solid var(--border);
      font-weight: 700;
    }

    .duration-preset-button.active {
      background: linear-gradient(135deg, var(--teal), var(--indigo));
      color: #fff;
      border-color: transparent;
      box-shadow: 0 8px 16px rgba(66, 83, 216, 0.16);
    }

    .optional-task-fields {
      border: 1px solid var(--border);
      border-radius: 8px;
      background: rgba(18, 38, 33, 0.035);
    }

    .optional-task-fields summary {
      cursor: pointer;
      padding: 10px 12px;
      color: var(--muted);
      font-weight: 700;
    }

    .optional-task-body {
      display: grid;
      gap: 10px;
      padding: 0 12px 12px;
    }

    .task-form > .primary-button {
      width: 100%;
      min-height: 46px;
    }

    .pomodoro-panel.minimized .pomodoro-collapsible {
      display: none;
    }

    .pomodoro-hero {
      display: grid;
      grid-template-columns: 1.2fr auto 0.9fr;
      gap: 12px;
      align-items: center;
    }

    .pomodoro-panel.minimized .pomodoro-hero {
      grid-template-columns: 1fr auto;
    }

    .pomodoro-panel.minimized .pomodoro-text {
      display: none;
    }

    .pomodoro-window-actions {
      display: flex;
      justify-content: end;
      align-self: start;
    }

    .timer-display,
    .pomodoro-display {
      text-align: center;
    }

    .pomodoro-mode,
    .status-pill {
      display: inline-flex;
      align-items: center;
      padding: 6px 10px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
    }

    .pomodoro-mode {
      background: rgba(15, 159, 143, 0.12);
      color: var(--teal);
    }

    .timer-ring {
      position: relative;
      width: 230px;
      height: 230px;
      margin: 12px auto 0;
      display: grid;
      place-items: center;
      transition: transform 220ms ease;
    }

    .pomodoro-panel.minimized .timer-ring {
      width: 118px;
      height: 118px;
    }

    .timer-ring-svg {
      width: 230px;
      height: 230px;
      transform: rotate(-90deg);
    }

    .pomodoro-panel.minimized .timer-ring-svg {
      width: 118px;
      height: 118px;
    }

    .timer-ring-track,
    .timer-ring-progress {
      fill: none;
      stroke-width: 8;
    }

    .timer-ring-track {
      stroke: rgba(18, 38, 33, 0.12);
    }

    body[data-theme="dark"] .timer-ring-track {
      stroke: rgba(182, 211, 196, 0.14);
    }

    .timer-ring-progress {
      stroke: var(--teal);
      stroke-linecap: round;
      stroke-dasharray: 314.16;
      stroke-dashoffset: 0;
      transition: stroke-dashoffset 900ms linear, stroke 220ms ease;
    }

    .timer-ring strong {
      position: absolute;
      inset: 0;
      display: grid;
      place-items: center;
      font-size: 60px;
      line-height: 1;
    }

    .pomodoro-panel.minimized .timer-ring strong {
      font-size: 34px;
    }

    .pomodoro-panel.minimized .timer-display {
      cursor: pointer;
    }

    .pomodoro-panel.spotlight .timer-display {
      cursor: pointer;
    }

    body.timer-popup-open {
      overflow: hidden;
    }

    body.timer-popup-open::before {
      content: "";
      position: fixed;
      inset: 0;
      z-index: 40;
      background: rgba(12, 18, 16, 0.62);
      backdrop-filter: blur(10px);
    }

    .pomodoro-panel.spotlight {
      position: fixed;
      z-index: 50;
      top: 50%;
      left: 50%;
      width: min(900px, calc(100vw - 24px));
      min-height: min(760px, calc(100vh - 24px));
      max-height: calc(100vh - 24px);
      overflow-y: auto;
      padding: 28px;
      border-color: rgba(102, 196, 175, 0.28);
      box-shadow: 0 28px 80px rgba(0, 0, 0, 0.34);
      transform: translate(-50%, -50%);
    }

    .pomodoro-panel.spotlight .panel-top {
      margin-bottom: 8px;
    }

    .pomodoro-panel.spotlight .timer-ring {
      width: 420px;
      height: 420px;
      margin-top: 18px;
      max-width: 72vh;
      max-height: 72vh;
      transform: scale(1);
    }

    .pomodoro-panel.spotlight .timer-ring-svg {
      width: 100%;
      height: 100%;
    }

    .pomodoro-panel.spotlight .timer-ring strong {
      font-size: 96px;
    }

    .pomodoro-panel.spotlight .pomodoro-mode {
      font-size: 14px;
      padding: 8px 14px;
    }

    .pomodoro-panel.spotlight #pomodoroStatus {
      font-size: 16px;
    }

    .timer-pause-button {
      margin: 10px auto 0;
      padding: 10px 18px;
      border-radius: 999px;
      background: linear-gradient(135deg, var(--teal), var(--indigo));
      color: #fff;
      font-weight: 700;
      box-shadow: 0 10px 22px rgba(66, 83, 216, 0.18);
    }

    .pomodoro-panel.spotlight .timer-pause-button {
      min-width: 130px;
      padding: 12px 22px;
      font-size: 16px;
    }

    .pomodoro-panel.spotlight .pomodoro-collapsible {
      width: min(640px, 100%);
      margin: 18px auto 0;
    }

    .pomodoro-collapsible {
      display: grid;
      gap: 12px;
      margin-top: 12px;
    }

    .pomodoro-panel.minimized .pomodoro-collapsible {
      display: none;
    }

    .current-task-card {
      padding: 12px;
      border-radius: 8px;
      background: rgba(15, 159, 143, 0.06);
    }

    .current-task-chip,
    .meta-chip {
      flex: 1;
      min-width: 120px;
      padding: 10px;
      border-radius: 8px;
      background: rgba(18, 38, 33, 0.04);
      border: 1px solid var(--border);
    }

    .calendar-strip {
      width: 100%;
      max-width: 280px;
      justify-self: end;
      padding: 10px;
      border-radius: 8px;
      background: rgba(255, 255, 255, 0.5);
      border: 1px solid var(--border);
    }

    .task-workspace {
      display: grid;
      grid-template-columns: minmax(0, 1fr) minmax(230px, 280px);
      gap: 16px;
      margin-top: 12px;
      align-items: start;
    }

    .calendar-strip-header {
      display: flex;
      justify-content: space-between;
      gap: 8px;
      align-items: baseline;
    }

    .calendar-strip-header h3 {
      font-size: 17px;
    }

    .calendar-strip-header .muted-text {
      font-size: 12px;
    }

    .task-date-tools {
      display: grid;
      grid-template-columns: minmax(260px, 1fr) 190px auto;
      gap: 10px;
      margin-top: 12px;
      align-items: end;
    }

    .compact-field {
      display: grid;
      gap: 6px;
    }

    .calendar-toolbar,
    .calendar-jump {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
    }

    .calendar-toolbar {
      margin-top: 8px;
    }

    .calendar-toolbar strong {
      font-size: 14px;
      text-align: center;
    }

    .calendar-jump {
      margin-top: 8px;
      display: grid;
      grid-template-columns: 1fr 76px;
    }

    .calendar-strip .ghost-button {
      min-height: 30px;
      padding: 6px 8px;
      font-size: 12px;
    }

    .calendar-strip select,
    .calendar-strip input {
      min-height: 34px;
      padding: 7px 8px;
      font-size: 12px;
    }

    .calendar-weekdays {
      margin-top: 8px;
      display: grid;
      grid-template-columns: repeat(7, minmax(0, 1fr));
      gap: 3px;
      color: var(--muted);
      font-size: 9px;
      font-weight: 700;
      text-align: center;
    }

    .calendar-grid {
      margin-top: 6px;
      display: grid;
      grid-template-columns: repeat(7, minmax(0, 1fr));
      gap: 3px;
    }

    .calendar-day {
      min-height: 36px;
      padding: 4px;
      border-radius: 6px;
      background: var(--panel-strong);
      transition: border-color 160ms ease, transform 160ms ease;
      text-align: left;
      color: var(--text);
      cursor: pointer;
      font: inherit;
    }

    .calendar-day strong {
      display: block;
      font-size: 11px;
      line-height: 1;
    }

    .calendar-day:hover {
      transform: translateY(-1px);
      border-color: rgba(15, 159, 143, 0.36);
    }

    .calendar-day.is-today {
      border-color: rgba(15, 159, 143, 0.46);
      box-shadow: inset 3px 0 0 var(--teal);
    }

    .calendar-day.is-selected {
      background: linear-gradient(135deg, var(--teal), var(--indigo));
      color: #fff;
      border-color: transparent;
      box-shadow: 0 10px 24px rgba(66, 83, 216, 0.2);
    }

    .calendar-day.is-muted {
      opacity: 0.48;
    }

    .calendar-day span {
      display: block;
      margin-top: 2px;
      color: var(--muted);
      font-size: 8px;
      line-height: 1.1;
    }

    .calendar-day.is-selected span {
      color: rgba(255, 255, 255, 0.86);
    }

    .task-list {
      display: grid;
      grid-template-columns: 1fr;
      gap: 12px;
    }

    .task-card {
      position: relative;
      padding: 18px;
      overflow: hidden;
      display: grid;
      gap: 12px;
      border-left: 5px solid var(--amber);
      box-shadow: 0 10px 24px rgba(22, 35, 31, 0.1);
      transition: transform 160ms ease, box-shadow 160ms ease, border-color 160ms ease;
    }

    .task-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 16px 30px rgba(22, 35, 31, 0.14);
    }

    .task-card.is-done {
      border-left-color: var(--success);
      opacity: 0.84;
    }

    .task-card.is-overdue {
      border-left-color: var(--danger);
    }

    .task-title {
      font-size: 21px;
      line-height: 1.16;
    }

    .task-meta-row {
      margin-top: 0;
      align-items: center;
    }

    .status-pill {
      background: rgba(242, 184, 75, 0.14);
      color: #7b5a0f;
    }

    .status-done {
      background: rgba(39, 152, 111, 0.14);
      color: var(--success);
    }

    .task-card.is-overdue .status-pill {
      background: rgba(216, 84, 74, 0.14);
      color: var(--danger);
    }

    .task-schedule {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 8px;
      margin-top: 12px;
    }

    .schedule-chip {
      padding: 10px;
      border-radius: 8px;
      background: rgba(255, 255, 255, 0.6);
      border: 1px solid var(--border);
    }

    body[data-theme="dark"] .schedule-chip {
      background: rgba(24, 34, 29, 0.82);
    }

    .task-check {
      grid-template-columns: auto 1fr;
      align-items: center;
      gap: 8px;
      margin-top: 0;
      padding: 8px 10px;
      border-radius: 8px;
      background: rgba(18, 38, 33, 0.04);
      color: var(--muted);
    }

    .task-checkbox {
      width: 18px;
      height: 18px;
      accent-color: var(--teal);
    }

    .focus-button {
      padding: 9px 12px;
      background: rgba(15, 159, 143, 0.12);
      color: var(--teal);
      font-weight: 700;
    }

    .delete-button {
      padding: 8px 10px;
      background: transparent;
      color: var(--accent-deep);
      min-height: auto;
    }

    .empty-state {
      padding: 18px 12px;
      border: 1px dashed rgba(18, 38, 33, 0.18);
      border-radius: 8px;
      text-align: center;
      color: var(--muted);
      background: rgba(255, 255, 255, 0.46);
      grid-column: 1 / -1;
    }

    button:focus-visible,
    input:focus-visible,
    textarea:focus-visible,
    select:focus-visible {
      outline: 3px solid rgba(42, 157, 143, 0.3);
      outline-offset: 2px;
    }

    @media (max-width: 920px) {
      .board,
      .dashboard,
      .form-grid,
      .form-row,
      .task-schedule,
      .stats-strip,
      .task-date-tools,
      .task-workspace,
      .calendar-jump,
      .pomodoro-hero {
        grid-template-columns: 1fr;
      }

      .intro-strip,
      .calendar-strip-header,
      .topbar,
      .tasks-heading {
        flex-direction: column;
        align-items: start;
      }

      .filters,
      .header-controls,
      .pomodoro-buttons,
      .button-row {
        width: 100%;
      }

      .theme-toggle,
      .brand-chip,
      .intro-badge {
        width: 100%;
      }

      .intro-badge {
        text-align: left;
      }

      .calendar-strip {
        max-width: none;
        justify-self: stretch;
      }

      .pomodoro-panel.spotlight .timer-ring {
        width: min(320px, calc(100vw - 64px));
        height: min(320px, calc(100vw - 64px));
        max-width: none;
        max-height: none;
      }

      .pomodoro-panel.spotlight .timer-ring-svg {
        width: 100%;
        height: 100%;
      }

      .pomodoro-panel.spotlight .timer-ring strong {
        font-size: 64px;
      }
    }

    @media (max-width: 560px) {
      .app-title {
        font-size: 2.25rem;
      }

      .panel,
      .header-shell {
        padding: 12px;
      }

      .task-list {
        grid-template-columns: 1fr;
      }

      .stat-card {
        min-height: 58px;
      }

      .stat-card strong {
        font-size: 24px;
      }

      .duration-presets {
        grid-template-columns: repeat(2, 1fr);
      }
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <header class="header-shell">
      <div class="topbar">
        <div class="brand-chip">Flow dashboard</div>
        <div class="header-controls">
          <label class="theme-toggle color-theme-control">
            <span class="theme-label">Color</span>
            <select id="colorThemeSelect" aria-label="Theme color">
              <option value="flow">Flow</option>
              <option value="sunrise">Sunrise</option>
              <option value="forest">Forest</option>
              <option value="sky">Sky</option>
            </select>
          </label>
          <div class="theme-toggle" role="group" aria-label="Theme switcher">
            <span class="theme-label">Theme</span>
            <button id="themeToggleButton" class="filter-button" type="button">Dark mode</button>
          </div>
        </div>
      </div>
      <section class="intro-strip">
        <div>
          <p class="eyebrow">FlowState</p>
          <h1 class="app-title">FlowState</h1>
          <p class="welcome-text">Welcome back. Keep today visible, choose one task, and move through it with focus.</p>
        </div>
        <div class="intro-badge">
          <span class="intro-badge-label">Workspace</span>
          <strong>Tasks, focus, and flow</strong>
        </div>
      </section>
    </header>

    <section class="stats-strip">
      <article class="stat-card accent">
        <span class="stat-label">Completed</span>
        <strong id="completedCount">0</strong>
      </article>
      <article class="stat-card">
        <span class="stat-label">Remaining</span>
        <strong id="remainingCount">0</strong>
      </article>
      <article class="stat-card">
        <span class="stat-label">Today's total</span>
        <strong id="todayCount">0</strong>
      </article>
    </section>

    <main class="dashboard">
      <section id="pomodoroPanel" class="panel pomodoro-panel">
        <div class="panel-top">
          <div>
            <p class="eyebrow">Pomodoro</p>
            <h2>Focus timer</h2>
          </div>
          <button id="pomodoroMinimizeButton" class="ghost-button" type="button">Minimize</button>
        </div>

        <div id="pomodoroExpandZone" class="timer-display" title="Press to enlarge timer">
          <span id="pomodoroMode" class="pomodoro-mode">Focus</span>
          <div class="timer-ring">
            <svg class="timer-ring-svg" viewBox="0 0 120 120" aria-hidden="true">
              <circle class="timer-ring-track" cx="60" cy="60" r="50"></circle>
              <circle id="timerRingProgress" class="timer-ring-progress" cx="60" cy="60" r="50"></circle>
            </svg>
            <strong id="pomodoroTime">25:00</strong>
          </div>
          <p id="pomodoroStatus" class="muted-text">Ready when you are.</p>
          <button id="pomodoroQuickPauseButton" class="timer-pause-button" type="button" disabled>Pause</button>
        </div>

        <div id="pomodoroCollapsible" class="pomodoro-collapsible">
          <div class="current-task-card">
            <div>
              <span class="schedule-label">Current task</span>
              <strong id="currentTaskTitle">No task running</strong>
              <p id="currentTaskDetails" class="muted-text">Start a session to see the active task here.</p>
            </div>
            <div class="current-task-meta">
              <div class="meta-chip">
                <span class="schedule-label">Phase</span>
                <strong id="currentTaskPhase">Idle</strong>
              </div>
              <div class="meta-chip">
                <span class="schedule-label">Timer</span>
                <strong id="currentTaskTimer">25:00</strong>
              </div>
            </div>
          </div>

          <div class="form-grid">
            <label class="stack-field">
              <span>Focus minutes</span>
              <input id="focusMinutesInput" type="number" min="1" max="120" step="1">
            </label>
            <label class="stack-field">
              <span>Break minutes</span>
              <input id="breakMinutesInput" type="number" min="1" max="60" step="1">
            </label>
          </div>

          <label class="stack-field">
            <span>Focus task</span>
            <select id="pomodoroTaskSelect">
              <option value="">Choose a task</option>
            </select>
          </label>

          <div class="button-row">
            <button id="pomodoroStartButton" class="primary-button" type="button">Start</button>
            <button id="pomodoroPauseButton" class="ghost-button" type="button">Pause</button>
            <button id="pomodoroResetButton" class="ghost-button" type="button">Reset</button>
          </div>
        </div>
      </section>

      <section class="panel add-panel">
        <div class="panel-top">
          <div>
            <p class="eyebrow">New task</p>
            <h2>Add a task</h2>
          </div>
        </div>

        <form id="taskForm" class="task-form">
          <label class="stack-field task-title-field">
            <span>Task</span>
            <input id="taskTitle" type="text" maxlength="80" placeholder="What do you want to finish?" required>
          </label>

          <div class="form-grid">
            <label class="stack-field">
              <span>Day</span>
              <input id="taskDate" type="date" required>
            </label>
            <label class="stack-field">
              <span>Start time</span>
              <input id="taskStartTime" type="time" required>
            </label>
          </div>

          <div class="quick-duration-panel">
            <div class="quick-duration-header">
              <span class="schedule-label">Quick duration</span>
              <strong id="durationValue" class="duration-box">0m</strong>
            </div>
            <div class="duration-presets" aria-label="Quick duration presets">
              <button class="duration-preset-button" type="button" data-duration-minutes="25">25m</button>
              <button class="duration-preset-button" type="button" data-duration-minutes="45">45m</button>
              <button class="duration-preset-button active" type="button" data-duration-minutes="60">1h</button>
              <button class="duration-preset-button" type="button" data-duration-minutes="120">2h</button>
            </div>
          </div>

          <label class="stack-field">
            <span>Deadline</span>
            <input id="taskDeadlineTime" type="time" required>
          </label>

          <details class="optional-task-fields">
            <summary>More options</summary>
            <div class="optional-task-body">
              <label class="stack-field">
                <span>Details</span>
                <textarea id="taskDetails" rows="3" maxlength="220" placeholder="Optional note or reminder"></textarea>
              </label>

              <label class="stack-field">
                <span>Category</span>
                <input id="taskCategory" type="text" maxlength="30" placeholder="Work, Health, Study">
              </label>
            </div>
          </details>

          <button class="primary-button" type="submit">Add task</button>
        </form>
      </section>

      <section class="panel tasks-panel">
        <div class="tasks-heading">
          <div>
            <p id="taskViewEyebrow" class="eyebrow">Today</p>
            <h2 id="taskViewTitle">Today's tasks</h2>
            <span id="todayDateLabel" class="today-date-label"></span>
          </div>
          <div id="filters" class="filters">
            <button class="filter-button active" data-filter="all" type="button">All</button>
            <button class="filter-button" data-filter="pending" type="button">Open</button>
            <button class="filter-button" data-filter="done" type="button">Done</button>
          </div>
        </div>

        <div class="task-date-tools">
          <label class="compact-field">
            <span class="schedule-label">Search</span>
            <input id="taskSearchInput" type="search" placeholder="Task, day, month, or year">
          </label>
          <label class="compact-field">
            <span class="schedule-label">Select date</span>
            <input id="taskViewDateInput" type="date">
          </label>
          <button id="todayViewButton" class="ghost-button" type="button">Today</button>
        </div>

        <div class="task-workspace">
          <div id="taskList" class="task-list" aria-live="polite"></div>

          <section class="calendar-strip">
            <div class="calendar-strip-header">
              <h3>Calendar</h3>
              <p class="muted-text">Pick a day.</p>
            </div>
            <div class="calendar-toolbar">
              <button id="calendarPrevMonthButton" class="ghost-button" type="button">Prev</button>
              <strong id="calendarMonthLabel"></strong>
              <button id="calendarNextMonthButton" class="ghost-button" type="button">Next</button>
            </div>
            <div class="calendar-jump">
              <select id="calendarMonthSelect" aria-label="Select month"></select>
              <input id="calendarYearInput" aria-label="Select year" type="number" min="1970" max="2100" step="1">
            </div>
            <div class="calendar-weekdays" aria-hidden="true">
              <span>Sun</span>
              <span>Mon</span>
              <span>Tue</span>
              <span>Wed</span>
              <span>Thu</span>
              <span>Fri</span>
              <span>Sat</span>
            </div>
            <div id="calendarGrid" class="calendar-grid" aria-live="polite"></div>
          </section>
        </div>
      </section>
    </main>
  </div>

  <template id="taskTemplate">
    <article class="task-card">
      <div class="task-card-top">
        <div>
          <p class="task-category"></p>
          <h3 class="task-title"></h3>
        </div>
        <button class="delete-button" type="button">Delete</button>
      </div>
      <p class="task-details"></p>
      <div class="task-meta-row">
        <span class="status-pill"></span>
        <span class="task-time-range"></span>
      </div>
      <label class="task-check">
        <input class="task-checkbox" type="checkbox">
        <span>Mark as done</span>
      </label>
      <button class="focus-button" type="button">Focus on this task</button>
    </article>
  </template>

  <script>
    const STORAGE_KEY = "taskify-complete-tasks";
    const THEME_KEY = "taskify-complete-theme";
    const COLOR_THEME_KEY = "flowstate-color-theme";
    const POMODORO_KEY = "taskify-complete-pomodoro";

    const taskForm = document.getElementById("taskForm");
    const titleInput = document.getElementById("taskTitle");
    const detailsInput = document.getElementById("taskDetails");
    const categoryInput = document.getElementById("taskCategory");
    const taskDateInput = document.getElementById("taskDate");
    const taskStartTimeInput = document.getElementById("taskStartTime");
    const taskDeadlineTimeInput = document.getElementById("taskDeadlineTime");
    const durationValue = document.getElementById("durationValue");
    const durationPresetButtons = document.querySelectorAll("[data-duration-minutes]");
    const taskList = document.getElementById("taskList");
    const taskTemplate = document.getElementById("taskTemplate");
    const filters = document.getElementById("filters");
    const calendarGrid = document.getElementById("calendarGrid");
    const completedCount = document.getElementById("completedCount");
    const remainingCount = document.getElementById("remainingCount");
    const todayCount = document.getElementById("todayCount");
    const todayDateLabel = document.getElementById("todayDateLabel");
    const taskViewEyebrow = document.getElementById("taskViewEyebrow");
    const taskViewTitle = document.getElementById("taskViewTitle");
    const taskSearchInput = document.getElementById("taskSearchInput");
    const taskViewDateInput = document.getElementById("taskViewDateInput");
    const todayViewButton = document.getElementById("todayViewButton");
    const calendarMonthLabel = document.getElementById("calendarMonthLabel");
    const calendarMonthSelect = document.getElementById("calendarMonthSelect");
    const calendarYearInput = document.getElementById("calendarYearInput");
    const calendarPrevMonthButton = document.getElementById("calendarPrevMonthButton");
    const calendarNextMonthButton = document.getElementById("calendarNextMonthButton");
    const pomodoroTaskSelect = document.getElementById("pomodoroTaskSelect");
    const pomodoroStartButton = document.getElementById("pomodoroStartButton");
    const pomodoroPauseButton = document.getElementById("pomodoroPauseButton");
    const pomodoroQuickPauseButton = document.getElementById("pomodoroQuickPauseButton");
    const pomodoroResetButton = document.getElementById("pomodoroResetButton");
    const pomodoroMinimizeButton = document.getElementById("pomodoroMinimizeButton");
    const focusMinutesInput = document.getElementById("focusMinutesInput");
    const breakMinutesInput = document.getElementById("breakMinutesInput");
    const pomodoroPanel = document.getElementById("pomodoroPanel");
    const pomodoroExpandZone = document.getElementById("pomodoroExpandZone");
    const pomodoroTime = document.getElementById("pomodoroTime");
    const pomodoroMode = document.getElementById("pomodoroMode");
    const pomodoroStatus = document.getElementById("pomodoroStatus");
    const timerRingProgress = document.getElementById("timerRingProgress");
    const currentTaskTitle = document.getElementById("currentTaskTitle");
    const currentTaskDetails = document.getElementById("currentTaskDetails");
    const currentTaskPhase = document.getElementById("currentTaskPhase");
    const currentTaskTimer = document.getElementById("currentTaskTimer");
    const themeToggleButton = document.getElementById("themeToggleButton");
    const colorThemeSelect = document.getElementById("colorThemeSelect");

    let activeFilter = "all";
    let selectedTaskDate = getTodayDate();
    let calendarViewDate = new Date(`${selectedTaskDate}T00:00:00`);
    let taskSearchQuery = "";
    let tasks = loadJSON(STORAGE_KEY, []);
    let pomodoro = loadJSON(POMODORO_KEY, {
      taskId: "",
      phase: "focus",
      running: false,
      endTimestamp: null,
      remainingSeconds: 25 * 60,
      minimized: false,
      spotlight: false,
      focusMinutes: 25,
      breakMinutes: 5
    });
    let tickInterval = null;
    const MONTH_NAMES = [
      "January",
      "February",
      "March",
      "April",
      "May",
      "June",
      "July",
      "August",
      "September",
      "October",
      "November",
      "December"
    ];

    function loadJSON(key, fallback) {
      try {
        const raw = localStorage.getItem(key);
        return raw ? JSON.parse(raw) : fallback;
      } catch {
        return fallback;
      }
    }

    function saveJSON(key, value) {
      localStorage.setItem(key, JSON.stringify(value));
    }

    function getTodayDate() {
      const now = new Date();
      return `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, "0")}-${String(now.getDate()).padStart(2, "0")}`;
    }

    function toDateKey(date) {
      return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, "0")}-${String(date.getDate()).padStart(2, "0")}`;
    }

    function formatTaskDate(dateValue) {
      return new Date(`${dateValue}T00:00:00`).toLocaleDateString(undefined, {
        weekday: "short",
        month: "short",
        day: "numeric"
      });
    }

    function formatTime(timeValue) {
      return new Date(`1970-01-01T${timeValue}`).toLocaleTimeString([], {
        hour: "numeric",
        minute: "2-digit"
      });
    }

    function formatTimeInput(date) {
      return `${String(date.getHours()).padStart(2, "0")}:${String(date.getMinutes()).padStart(2, "0")}`;
    }

    function formatClock(totalSeconds) {
      const minutes = Math.floor(totalSeconds / 60);
      const seconds = totalSeconds % 60;
      return `${String(minutes).padStart(2, "0")}:${String(seconds).padStart(2, "0")}`;
    }

    function getDateSearchText(dateValue) {
      const date = new Date(`${dateValue}T00:00:00`);
      return [
        dateValue,
        formatTaskDate(dateValue),
        date.toLocaleDateString(undefined, {
          weekday: "long",
          month: "long",
          day: "numeric",
          year: "numeric"
        }),
        MONTH_NAMES[date.getMonth()],
        String(date.getFullYear())
      ].join(" ").toLowerCase();
    }

    function formatDuration(startTime, deadlineTime) {
      if (!startTime || !deadlineTime) {
        return null;
      }
      const start = new Date(`1970-01-01T${startTime}`);
      const end = new Date(`1970-01-01T${deadlineTime}`);
      const diff = end - start;
      if (diff <= 0) {
        return null;
      }
      const totalMinutes = Math.floor(diff / 60000);
      const hours = Math.floor(totalMinutes / 60);
      const minutes = totalMinutes % 60;
      if (hours && minutes) return `${hours}h ${minutes}m`;
      if (hours) return `${hours}h`;
      return `${minutes}m`;
    }

    function setDeadlineFromDuration(minutes) {
      if (!taskStartTimeInput.value) return;
      const start = new Date(`1970-01-01T${taskStartTimeInput.value}`);
      const end = new Date(start.getTime() + minutes * 60000);
      if (end.getDate() !== start.getDate()) {
        taskDeadlineTimeInput.value = "23:59";
      } else {
        taskDeadlineTimeInput.value = formatTimeInput(end);
      }
      refreshDurationPreview();
    }

    function updateDurationPresetState() {
      const currentDuration = formatDuration(taskStartTimeInput.value, taskDeadlineTimeInput.value);
      durationPresetButtons.forEach((button) => {
        const presetDuration = formatDuration("00:00", formatTimeInput(new Date(1970, 0, 1, 0, Number(button.dataset.durationMinutes))));
        button.classList.toggle("active", currentDuration === presetDuration);
      });
    }

    function getStatus(task) {
      return task.progress >= 100 ? { key: "done", label: "Done" } : { key: "pending", label: "Pending" };
    }

    function getTaskById(taskId) {
      return tasks.find((task) => task.id === taskId);
    }

    function matchesTaskSearch(task, query) {
      if (!query) return true;
      const haystack = [
        task.title,
        task.details,
        task.category,
        task.taskDate,
        getDateSearchText(task.taskDate)
      ].join(" ").toLowerCase();
      return haystack.includes(query);
    }

    function getCountdownText(task) {
      const deadline = new Date(`${task.taskDate}T${task.deadlineTime}`);
      const now = new Date();
      const diff = deadline - now;
      if (task.progress >= 100) return "Completed";
      if (diff <= 0) return "Deadline passed";
      const totalMinutes = Math.floor(diff / 60000);
      const hours = Math.floor(totalMinutes / 60);
      const minutes = totalMinutes % 60;
      return hours > 0 ? `${hours}h ${minutes}m left` : `${minutes}m left`;
    }

    function getPomodoroTotalSeconds() {
      return pomodoro.phase === "focus"
        ? pomodoro.focusMinutes * 60
        : pomodoro.breakMinutes * 60;
    }

    function clampPomodoroMinutes() {
      pomodoro.focusMinutes = Math.min(120, Math.max(1, Number(pomodoro.focusMinutes) || 25));
      pomodoro.breakMinutes = Math.min(60, Math.max(1, Number(pomodoro.breakMinutes) || 5));
    }

    function updateTimerRing() {
      const totalSeconds = getPomodoroTotalSeconds();
      const ratio = Math.max(0, Math.min(1, pomodoro.remainingSeconds / totalSeconds));
      const circumference = 314.16;
      timerRingProgress.style.strokeDashoffset = `${circumference * (1 - ratio)}`;
      if (ratio > 0.5) {
        timerRingProgress.style.stroke = "#52a447";
      } else if (ratio > 0.2) {
        timerRingProgress.style.stroke = "#db8d47";
      } else {
        timerRingProgress.style.stroke = "#db4f47";
      }
    }

    function applyTheme(theme) {
      document.body.dataset.theme = theme;
      themeToggleButton.textContent = theme === "dark" ? "Light mode" : "Dark mode";
    }

    function applyColorTheme(colorTheme) {
      document.body.dataset.colorTheme = colorTheme;
      colorThemeSelect.value = colorTheme;
    }

    function syncPomodoroTaskOptions() {
      const previousValue = pomodoroTaskSelect.value;
      pomodoroTaskSelect.innerHTML = '<option value="">Choose a task</option>';
      tasks
        .slice()
        .sort((a, b) => new Date(`${a.taskDate}T${a.startTime}`) - new Date(`${b.taskDate}T${b.startTime}`))
        .forEach((task) => {
          const option = document.createElement("option");
          option.value = task.id;
          option.textContent = `${task.title} - ${formatTaskDate(task.taskDate)}`;
          pomodoroTaskSelect.appendChild(option);
        });
      if (getTaskById(previousValue)) {
        pomodoroTaskSelect.value = previousValue;
      } else if (getTaskById(pomodoro.taskId)) {
        pomodoroTaskSelect.value = pomodoro.taskId;
      }
    }

    function updatePomodoroUI() {
      const task = getTaskById(pomodoro.taskId);
      clampPomodoroMinutes();
      pomodoroPanel.classList.toggle("minimized", pomodoro.minimized);
      pomodoroPanel.classList.toggle("spotlight", Boolean(pomodoro.spotlight) && !pomodoro.minimized);
      document.body.classList.toggle("timer-popup-open", Boolean(pomodoro.spotlight) && !pomodoro.minimized);
      pomodoroMinimizeButton.textContent = pomodoro.minimized ? "Expand" : "Minimize";
      pomodoroTime.textContent = formatClock(pomodoro.remainingSeconds);
      pomodoroMode.textContent = pomodoro.phase === "focus" ? "Focus" : "Break";
      currentTaskTimer.textContent = formatClock(pomodoro.remainingSeconds);
      pomodoroPauseButton.disabled = !pomodoro.taskId;
      pomodoroQuickPauseButton.disabled = !pomodoro.taskId;
      focusMinutesInput.value = String(pomodoro.focusMinutes);
      breakMinutesInput.value = String(pomodoro.breakMinutes);
      updateTimerRing();

      if (!task) {
        pomodoroStatus.textContent = "Ready when you are.";
        currentTaskTitle.textContent = "No task running";
        currentTaskDetails.textContent = "Start a session to see the active task here.";
        currentTaskPhase.textContent = "Idle";
        pomodoroPauseButton.textContent = "Pause";
        pomodoroQuickPauseButton.textContent = "Pause";
        return;
      }

      pomodoroTaskSelect.value = task.id;
      pomodoroStatus.textContent = pomodoro.phase === "focus"
        ? `${pomodoro.running ? "Focusing on" : "Paused on"} ${task.title}`
        : `${pomodoro.running ? "Break after" : "Break paused after"} ${task.title}`;
      currentTaskTitle.textContent = task.title;
      currentTaskDetails.textContent = `${formatTaskDate(task.taskDate)} at ${formatTime(task.startTime)} - ${formatTime(task.deadlineTime)}`;
      currentTaskPhase.textContent = pomodoro.phase === "focus"
        ? (pomodoro.running ? "Focus" : "Focus paused")
        : (pomodoro.running ? "Break" : "Break paused");
      pomodoroPauseButton.textContent = pomodoro.running ? "Pause" : "Resume";
      pomodoroQuickPauseButton.textContent = pomodoro.running ? "Pause" : "Resume";
    }

    function updateStats() {
      const todayDate = getTodayDate();
      const todaysTasks = tasks.filter((task) => task.taskDate === todayDate);
      const completed = todaysTasks.filter((task) => task.progress >= 100).length;
      completedCount.textContent = completed;
      remainingCount.textContent = todaysTasks.length - completed;
      todayCount.textContent = todaysTasks.length;
    }

    function updateTaskViewHeader(visibleCount) {
      taskViewDateInput.value = selectedTaskDate;
      if (taskSearchQuery) {
        taskViewEyebrow.textContent = "Search";
        taskViewTitle.textContent = "Search results";
        todayDateLabel.textContent = `${visibleCount} ${visibleCount === 1 ? "match" : "matches"} across all dates`;
      } else if (selectedTaskDate === getTodayDate()) {
        taskViewEyebrow.textContent = "Today";
        taskViewTitle.textContent = "Today's tasks";
        todayDateLabel.textContent = formatTaskDate(selectedTaskDate);
      } else {
        taskViewEyebrow.textContent = "Date";
        taskViewTitle.textContent = "Selected date tasks";
        todayDateLabel.textContent = formatTaskDate(selectedTaskDate);
      }
    }

    function populateCalendarMonthSelect() {
      calendarMonthSelect.innerHTML = "";
      MONTH_NAMES.forEach((monthName, index) => {
        const option = document.createElement("option");
        option.value = String(index);
        option.textContent = monthName;
        calendarMonthSelect.appendChild(option);
      });
    }

    function moveCalendarMonth(monthOffset) {
      calendarViewDate = new Date(calendarViewDate.getFullYear(), calendarViewDate.getMonth() + monthOffset, 1);
      renderCalendar();
    }

    function renderCalendar() {
      calendarGrid.innerHTML = "";
      const viewYear = calendarViewDate.getFullYear();
      const viewMonth = calendarViewDate.getMonth();
      calendarMonthLabel.textContent = `${MONTH_NAMES[viewMonth]} ${viewYear}`;
      calendarMonthSelect.value = String(viewMonth);
      calendarYearInput.value = String(viewYear);

      const grouped = tasks.reduce((acc, task) => {
        acc[task.taskDate] = acc[task.taskDate] || [];
        acc[task.taskDate].push(task);
        return acc;
      }, {});

      const firstDay = new Date(viewYear, viewMonth, 1);
      const gridStart = new Date(viewYear, viewMonth, 1 - firstDay.getDay());

      for (let index = 0; index < 42; index += 1) {
        const date = new Date(gridStart);
        date.setDate(gridStart.getDate() + index);
        const dateKey = toDateKey(date);
        const taskCount = grouped[dateKey]?.length || 0;
        const dayButton = document.createElement("button");
        dayButton.type = "button";
        dayButton.className = "calendar-day";
        if (date.getMonth() !== viewMonth) {
          dayButton.classList.add("is-muted");
        }
        if (dateKey === getTodayDate()) {
          dayButton.classList.add("is-today");
        }
        if (dateKey === selectedTaskDate && !taskSearchQuery) {
          dayButton.classList.add("is-selected");
        }

        const dayNumber = document.createElement("strong");
        dayNumber.textContent = String(date.getDate());
        const countLabel = document.createElement("span");
        countLabel.textContent = taskCount ? `${taskCount} ${taskCount === 1 ? "task" : "tasks"}` : "";
        dayButton.append(dayNumber, countLabel);
        dayButton.addEventListener("click", () => {
          selectedTaskDate = dateKey;
          calendarViewDate = new Date(`${dateKey}T00:00:00`);
          taskSearchQuery = "";
          taskSearchInput.value = "";
          renderTasks();
        });
        calendarGrid.appendChild(dayButton);
      }
    }

    function renderTasks() {
      taskList.innerHTML = "";
      const query = taskSearchQuery.trim().toLowerCase();
      const visibleTasks = tasks
        .filter((task) => query || task.taskDate === selectedTaskDate)
        .filter((task) => matchesTaskSearch(task, query))
        .filter((task) => activeFilter === "all" || getStatus(task).key === activeFilter)
        .sort((a, b) => new Date(`${a.taskDate}T${a.startTime}`) - new Date(`${b.taskDate}T${b.startTime}`));

      if (visibleTasks.length === 0) {
        const empty = document.createElement("div");
        empty.className = "empty-state";
        empty.textContent = query
          ? "No tasks match that search."
          : `No tasks planned for ${formatTaskDate(selectedTaskDate)}.`;
        taskList.appendChild(empty);
        updateStats();
        updateTaskViewHeader(0);
        renderCalendar();
        syncPomodoroTaskOptions();
        updatePomodoroUI();
        return;
      }

      visibleTasks.forEach((task) => {
        const fragment = taskTemplate.content.cloneNode(true);
        const status = getStatus(task);
        const card = fragment.querySelector(".task-card");
        const isOverdue = task.progress < 100 && new Date(`${task.taskDate}T${task.deadlineTime}`) < new Date();
        if (task.progress >= 100) {
          card.classList.add("is-done");
        }
        if (isOverdue) {
          card.classList.add("is-overdue");
        }
        fragment.querySelector(".task-category").textContent = task.category || "General";
        fragment.querySelector(".task-title").textContent = task.title;
        fragment.querySelector(".task-details").textContent = task.details || "No extra details added.";
        const pill = fragment.querySelector(".status-pill");
        pill.textContent = isOverdue ? "Overdue" : status.label;
        pill.classList.add(`status-${status.key}`);
        fragment.querySelector(".task-time-range").textContent = `${formatTime(task.startTime)} - ${getCountdownText(task)}`;

        const checkbox = fragment.querySelector(".task-checkbox");
        checkbox.checked = task.progress >= 100;
        checkbox.addEventListener("change", (event) => {
          task.progress = event.target.checked ? 100 : 0;
          saveJSON(STORAGE_KEY, tasks);
          renderTasks();
        });

        fragment.querySelector(".focus-button").addEventListener("click", () => {
          pomodoroTaskSelect.value = task.id;
          startPomodoro(task.id);
        });

        fragment.querySelector(".delete-button").addEventListener("click", () => {
          tasks = tasks.filter((item) => item.id !== task.id);
          if (pomodoro.taskId === task.id) {
            resetPomodoro();
          }
          saveJSON(STORAGE_KEY, tasks);
          renderTasks();
        });

        taskList.appendChild(fragment);
      });

      updateStats();
      updateTaskViewHeader(visibleTasks.length);
      renderCalendar();
      syncPomodoroTaskOptions();
      updatePomodoroUI();
    }

    function tickPomodoro() {
      if (!pomodoro.running || !pomodoro.endTimestamp) return;
      pomodoro.remainingSeconds = Math.max(0, Math.ceil((pomodoro.endTimestamp - Date.now()) / 1000));
      if (pomodoro.remainingSeconds === 0) {
        if (pomodoro.phase === "focus") {
          pomodoro.phase = "break";
          pomodoro.remainingSeconds = pomodoro.breakMinutes * 60;
          pomodoro.endTimestamp = Date.now() + pomodoro.remainingSeconds * 1000;
        } else {
          pomodoro.phase = "focus";
          pomodoro.remainingSeconds = pomodoro.focusMinutes * 60;
          pomodoro.running = false;
          pomodoro.endTimestamp = null;
        }
        saveJSON(POMODORO_KEY, pomodoro);
      }
      updatePomodoroUI();
    }

    function ensurePomodoroInterval() {
      if (tickInterval) clearInterval(tickInterval);
      tickInterval = setInterval(tickPomodoro, 1000);
    }

    function startPomodoro(taskId = pomodoroTaskSelect.value) {
      const task = getTaskById(taskId);
      if (!task) {
        pomodoroStatus.textContent = "Choose a task to begin.";
        return;
      }
      pomodoro.taskId = task.id;
      pomodoro.phase = "focus";
      pomodoro.running = true;
      clampPomodoroMinutes();
      pomodoro.remainingSeconds = pomodoro.focusMinutes * 60;
      pomodoro.endTimestamp = Date.now() + pomodoro.remainingSeconds * 1000;
      saveJSON(POMODORO_KEY, pomodoro);
      updatePomodoroUI();
    }

    function togglePomodoroPause() {
      if (!pomodoro.taskId) {
        startPomodoro();
        return;
      }
      if (pomodoro.running) {
        pomodoro.remainingSeconds = Math.max(0, Math.ceil((pomodoro.endTimestamp - Date.now()) / 1000));
        pomodoro.running = false;
        pomodoro.endTimestamp = null;
      } else {
        pomodoro.running = true;
        pomodoro.endTimestamp = Date.now() + pomodoro.remainingSeconds * 1000;
      }
      saveJSON(POMODORO_KEY, pomodoro);
      updatePomodoroUI();
    }

    function resetPomodoro() {
      pomodoro = {
        taskId: pomodoroTaskSelect.value || "",
        phase: "focus",
        running: false,
        endTimestamp: null,
        remainingSeconds: pomodoro.focusMinutes * 60,
        minimized: pomodoro.minimized,
        spotlight: pomodoro.spotlight,
        focusMinutes: pomodoro.focusMinutes,
        breakMinutes: pomodoro.breakMinutes
      };
      saveJSON(POMODORO_KEY, pomodoro);
      updatePomodoroUI();
    }

    function refreshDurationPreview() {
      durationValue.textContent = formatDuration(taskStartTimeInput.value, taskDeadlineTimeInput.value) || "Choose a later deadline";
      updateDurationPresetState();
    }

    function setDefaultPlanningFields() {
      const now = new Date();
      const dateValue = getTodayDate();
      const start = new Date(now.getTime() + 30 * 60000);
      const end = new Date(start.getTime() + 60 * 60000);
      taskDateInput.value = dateValue;
      taskStartTimeInput.value = start.toTimeString().slice(0, 5);
      taskDeadlineTimeInput.value = end.toTimeString().slice(0, 5);
      refreshDurationPreview();
    }

    taskForm.addEventListener("submit", (event) => {
      event.preventDefault();
      const title = titleInput.value.trim();
      const taskDate = taskDateInput.value;
      const startTime = taskStartTimeInput.value;
      const deadlineTime = taskDeadlineTimeInput.value;
      const duration = formatDuration(startTime, deadlineTime);

      if (!title) {
        titleInput.focus();
        return;
      }
      if (!duration) {
        taskDeadlineTimeInput.focus();
        durationValue.textContent = "Deadline must be after start";
        return;
      }

      tasks.unshift({
        id: crypto.randomUUID ? crypto.randomUUID() : `task-${Date.now()}`,
        title,
        details: detailsInput.value.trim(),
        category: categoryInput.value.trim(),
        taskDate,
        startTime,
        deadlineTime,
        progress: 0,
        createdAt: Date.now()
      });

      saveJSON(STORAGE_KEY, tasks);
      taskForm.reset();
      selectedTaskDate = taskDate;
      calendarViewDate = new Date(`${selectedTaskDate}T00:00:00`);
      taskSearchQuery = "";
      taskSearchInput.value = "";
      setDefaultPlanningFields();
      renderTasks();
    });

    taskStartTimeInput.addEventListener("input", refreshDurationPreview);
    taskDeadlineTimeInput.addEventListener("input", refreshDurationPreview);
    durationPresetButtons.forEach((button) => {
      button.addEventListener("click", () => {
        setDeadlineFromDuration(Number(button.dataset.durationMinutes));
      });
    });

    filters.addEventListener("click", (event) => {
      const button = event.target.closest("[data-filter]");
      if (!button) return;
      activeFilter = button.dataset.filter;
      filters.querySelectorAll(".filter-button").forEach((item) => item.classList.toggle("active", item === button));
      renderTasks();
    });

    taskSearchInput.addEventListener("input", () => {
      taskSearchQuery = taskSearchInput.value.trim().toLowerCase();
      renderTasks();
    });

    taskViewDateInput.addEventListener("change", () => {
      if (!taskViewDateInput.value) return;
      selectedTaskDate = taskViewDateInput.value;
      calendarViewDate = new Date(`${selectedTaskDate}T00:00:00`);
      taskSearchQuery = "";
      taskSearchInput.value = "";
      renderTasks();
    });

    todayViewButton.addEventListener("click", () => {
      selectedTaskDate = getTodayDate();
      calendarViewDate = new Date(`${selectedTaskDate}T00:00:00`);
      taskSearchQuery = "";
      taskSearchInput.value = "";
      renderTasks();
    });

    calendarPrevMonthButton.addEventListener("click", () => moveCalendarMonth(-1));
    calendarNextMonthButton.addEventListener("click", () => moveCalendarMonth(1));
    calendarMonthSelect.addEventListener("change", () => {
      calendarViewDate = new Date(calendarViewDate.getFullYear(), Number(calendarMonthSelect.value), 1);
      renderCalendar();
    });
    calendarYearInput.addEventListener("change", () => {
      const nextYear = Math.min(2100, Math.max(1970, Number(calendarYearInput.value) || calendarViewDate.getFullYear()));
      calendarViewDate = new Date(nextYear, calendarViewDate.getMonth(), 1);
      renderCalendar();
    });

    pomodoroStartButton.addEventListener("click", () => startPomodoro());
    pomodoroPauseButton.addEventListener("click", togglePomodoroPause);
    pomodoroQuickPauseButton.addEventListener("click", (event) => {
      event.stopPropagation();
      togglePomodoroPause();
    });
    pomodoroResetButton.addEventListener("click", resetPomodoro);
    focusMinutesInput.addEventListener("change", () => {
      pomodoro.focusMinutes = Number(focusMinutesInput.value);
      clampPomodoroMinutes();
      if (!pomodoro.running && pomodoro.phase === "focus") {
        pomodoro.remainingSeconds = pomodoro.focusMinutes * 60;
      }
      saveJSON(POMODORO_KEY, pomodoro);
      updatePomodoroUI();
    });
    breakMinutesInput.addEventListener("change", () => {
      pomodoro.breakMinutes = Number(breakMinutesInput.value);
      clampPomodoroMinutes();
      if (!pomodoro.running && pomodoro.phase === "break") {
        pomodoro.remainingSeconds = pomodoro.breakMinutes * 60;
      }
      saveJSON(POMODORO_KEY, pomodoro);
      updatePomodoroUI();
    });
    pomodoroMinimizeButton.addEventListener("click", () => {
      pomodoro.minimized = !pomodoro.minimized;
      saveJSON(POMODORO_KEY, pomodoro);
      updatePomodoroUI();
    });
    pomodoroExpandZone.addEventListener("click", () => {
      if (pomodoro.minimized) {
        pomodoro.minimized = false;
        pomodoro.spotlight = true;
      } else {
        pomodoro.spotlight = !pomodoro.spotlight;
      }
      saveJSON(POMODORO_KEY, pomodoro);
      updatePomodoroUI();
    });

    themeToggleButton.addEventListener("click", () => {
      const nextTheme = document.body.dataset.theme === "dark" ? "light" : "dark";
      applyTheme(nextTheme);
      saveJSON(THEME_KEY, nextTheme);
    });

    colorThemeSelect.addEventListener("change", () => {
      applyColorTheme(colorThemeSelect.value);
      saveJSON(COLOR_THEME_KEY, colorThemeSelect.value);
    });

    applyTheme(loadJSON(THEME_KEY, "light"));
    applyColorTheme(loadJSON(COLOR_THEME_KEY, "flow"));
    clampPomodoroMinutes();
    populateCalendarMonthSelect();
    setDefaultPlanningFields();
    ensurePomodoroInterval();
    tickPomodoro();
    renderTasks();
  </script>
</body>
</html>
