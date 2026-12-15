<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Sunday Premier League v33</title>
    <meta name="theme-color" content="#f0fdf4">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="default">
    <style>
        :root {
            --primary: #ffffff;
            --secondary: #f0fdf4;
            --accent: #059669;
            --accent-hover: #047857;
            --accent-soft: rgba(5, 150, 105, 0.12);
            --danger: #e11d48;
            --warning: #d97706;
            --teal: #0d9488;
            --lime: #65a30d;
            --bg: #eef7f2;
            --card-bg: #ffffff;
            --elevated: #dcfce7;
            --text: #0f172a;
            --text-muted: #475569;
            --border: rgba(15, 23, 42, 0.1);
            --border-strong: rgba(15, 23, 42, 0.18);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background:
                radial-gradient(circle at 12% 0%, rgba(16, 185, 129, 0.18), transparent 45%),
                radial-gradient(circle at 88% 8%, rgba(20, 184, 166, 0.16), transparent 42%),
                radial-gradient(circle at 50% 100%, rgba(132, 204, 22, 0.12), transparent 50%),
                var(--bg);
            color: var(--text);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 8px;
        }

        .container {
            width: 100%;
            max-width: 480px;
            background: linear-gradient(180deg, #ffffff 0%, #f7fef9 100%);
            border-radius: 24px;
            box-shadow: 0 18px 42px rgba(15, 23, 42, 0.12), 0 2px 6px rgba(15, 23, 42, 0.05);
            overflow: hidden;
            border: 1px solid var(--border);
            display: flex;
            flex-direction: column;
            min-height: 95vh;
        }

        header {
            background: linear-gradient(135deg, #ffffff, #ecfdf5);
            padding: 15px 14px;
            text-align: center;
            border-bottom: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        header h1 {
            font-size: 1.18rem;
            background: linear-gradient(90deg, #059669, #0d9488);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-weight: 900;
            letter-spacing: 0.2px;
            text-align: left;
        }

        .header-btns {
            display: flex;
            gap: 6px;
        }

        .icon-btn {
            background: #ffffff;
            border: 1px solid var(--border-strong);
            color: var(--text);
            padding: 7px 10px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 0.92rem;
            font-weight: 700;
            display: inline-flex;
            align-items: center;
            gap: 4px;
            transition: all 0.15s ease;
            box-shadow: 0 2px 5px rgba(15, 23, 42, 0.05);
        }

        .icon-btn:hover {
            border-color: var(--accent);
            background: #f0fdf4;
        }

        .icon-btn:active {
            transform: scale(0.95);
        }

        .content {
            padding: 18px;
            flex: 1;
            overflow-y: auto;
        }

        .screen {
            display: none;
            flex-direction: column;
            gap: 15px;
        }

        .screen.active {
            display: flex;
        }

        h2 {
            font-size: 1.38rem;
            margin-bottom: 6px;
            color: var(--text);
            font-weight: 800;
            letter-spacing: -0.2px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 6px;
            margin-bottom: 13px;
        }

        label {
            font-size: 1.02rem;
            color: var(--text-muted);
            font-weight: 700;
        }

        input, select, textarea {
            width: 100%;
            padding: 13px 14px;
            background: #ffffff;
            border: 1.5px solid var(--border-strong);
            color: var(--text);
            border-radius: 13px;
            font-size: 1.12rem;
            outline: none;
            transition: border-color 0.15s ease, box-shadow 0.15s ease;
        }

        input:focus, select:focus, textarea:focus {
            border-color: var(--accent);
            box-shadow: 0 0 0 3px rgba(5, 150, 105, 0.15);
        }

        .direct-bat-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-top: 4px;
        }

        .direct-bat-btn {
            background: #ffffff;
            border: 1.5px solid var(--border-strong);
            color: var(--text-muted);
            padding: 14px 10px;
            border-radius: 14px;
            font-size: 1.04rem;
            font-weight: 800;
            cursor: pointer;
            text-align: center;
            transition: all 0.15s ease;
            line-height: 1.3;
        }

        .direct-bat-btn.selected {
            background: linear-gradient(135deg, #d1fae5, #ccfbf1);
            border-color: #059669;
            color: #064e3b;
            box-shadow: 0 6px 16px rgba(5, 150, 105, 0.16);
        }

        .suggestion-box {
            display: none;
            flex-wrap: wrap;
            gap: 6px;
            background: #f8fafc;
            border: 1px solid var(--border-strong);
            border-radius: 12px;
            padding: 8px;
            margin-top: 4px;
        }

        .suggestion-chip {
            background: #ffffff;
            border: 1px solid var(--border-strong);
            color: var(--text);
            padding: 6px 12px;
            border-radius: 999px;
            font-size: 0.9rem;
            font-weight: 700;
            cursor: pointer;
        }

        .suggestion-chip:active {
            background: var(--accent);
            color: #ffffff;
        }

        .btn {
            width: 100%;
            padding: 15px;
            background: linear-gradient(135deg, #10b981, #059669);
            color: #ffffff;
            border: none;
            border-radius: 14px;
            font-size: 1.15rem;
            font-weight: 800;
            cursor: pointer;
            transition: all 0.15s ease;
            text-align: center;
            box-shadow: 0 8px 18px rgba(5, 150, 105, 0.24);
        }

        .btn:active {
            transform: scale(0.98);
        }

        .btn-secondary {
            background: #f1f5f9;
            color: var(--text);
            border: 1px solid var(--border-strong);
            box-shadow: 0 2px 6px rgba(15, 23, 42, 0.05);
        }

        .btn-warning {
            background: linear-gradient(135deg, #f59e0b, #ea580c);
            color: #ffffff;
            box-shadow: 0 8px 18px rgba(234, 88, 12, 0.22);
        }

        .btn-danger {
            background: linear-gradient(135deg, #f43f5e, #e11d48);
            color: #ffffff;
            box-shadow: 0 8px 18px rgba(225, 29, 72, 0.22);
        }

        .btn-sync {
            background: linear-gradient(135deg, #0d9488, #0284c7);
            color: #ffffff;
            box-shadow: 0 8px 18px rgba(2, 132, 199, 0.22);
        }

        .score-card-main {
            background: linear-gradient(145deg, #ecfdf5 0%, #f0fdfa 100%);
            border-radius: 20px;
            padding: 18px 16px;
            border: 1.5px solid rgba(5, 150, 105, 0.25);
            text-align: center;
            box-shadow: 0 10px 24px rgba(15, 23, 42, 0.08);
        }

        .team-title {
            font-size: 1.32rem;
            color: var(--text);
            font-weight: 800;
            margin-bottom: 4px;
        }

        .main-score {
            font-size: 3.1rem;
            font-weight: 900;
            color: #047857;
            line-height: 1.08;
            letter-spacing: -1px;
        }

        .match-stats-row {
            display: flex;
            justify-content: space-around;
            margin-top: 12px;
            font-size: 1.02rem;
            color: var(--text-muted);
            flex-wrap: wrap;
            gap: 8px;
            font-weight: 700;
        }

        .extras-pill {
            background: #fef3c7;
            color: #92400e;
            padding: 3px 11px;
            border-radius: 99px;
            font-weight: 700;
            border: 1px solid #f59e0b;
        }

        .players-live-box {
            background: #ffffff;
            border-radius: 16px;
            padding: 12px 16px;
            border: 1.5px solid var(--border);
            box-shadow: 0 4px 12px rgba(15, 23, 42, 0.04);
        }

        .player-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px 0;
            border-bottom: 1px solid var(--border);
            font-size: 1.15rem;
        }

        .player-row:last-child {
            border-bottom: none;
        }

        .p-name {
            font-weight: 800;
            color: var(--text);
            font-size: 1.24rem;
        }

        .p-stats {
            color: #047857;
            font-weight: 800;
            font-size: 1.18rem;
        }

        .recent-balls {
            display: flex;
            gap: 8px;
            overflow-x: auto;
            padding: 6px 0;
            align-items: center;
        }

        .ball-badge {
            min-width: 38px;
            height: 38px;
            border-radius: 50%;
            background: #ffffff;
            border: 1.5px solid var(--border-strong);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 800;
            font-size: 1.02rem;
            flex-shrink: 0;
            color: var(--text);
            box-shadow: 0 2px 5px rgba(15, 23, 42, 0.06);
        }

        .ball-badge.four { background: linear-gradient(135deg, #16a34a, #059669); color: #ffffff; border: none; }
        .ball-badge.six { background: linear-gradient(135deg, #0d9488, #65a30d); color: #ffffff; border: none; }
        .ball-badge.wicket { background: linear-gradient(135deg, #e11d48, #be123c); color: #ffffff; border: none; }
        .ball-badge.extra { background: linear-gradient(135deg, #f59e0b, #d97706); color: #ffffff; border: none; }

        .scoring-pad {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
            margin-top: 8px;
        }

        .score-btn {
            background: #ffffff;
            color: var(--text);
            border: 1.5px solid var(--border-strong);
            padding: 16px 0;
            border-radius: 14px;
            font-size: 1.32rem;
            font-weight: 800;
            cursor: pointer;
            text-align: center;
            transition: transform 0.1s ease, background 0.15s ease, border-color 0.15s ease;
            box-shadow: 0 4px 10px rgba(15, 23, 42, 0.06);
        }

        .score-btn:hover {
            border-color: var(--accent);
            background: #f0fdf4;
        }

        .score-btn:active {
            transform: scale(0.92);
        }

        .score-btn.btn-four {
            background: linear-gradient(135deg, #16a34a, #059669);
            color: #ffffff;
            border: 1px solid #15803d;
            box-shadow: 0 6px 14px rgba(22, 163, 74, 0.3);
        }

        .score-btn.btn-six {
            background: linear-gradient(135deg, #0d9488, #65a30d);
            color: #ffffff;
            border: 1px solid #0f766e;
            box-shadow: 0 6px 14px rgba(13, 148, 136, 0.3);
        }

        .score-btn.danger-btn {
            background: linear-gradient(135deg, #ffe4e6, #fecdd3);
            color: #be123c;
            border: 1.5px solid #fb7185;
        }

        .modal-overlay {
            position: fixed;
            top: 0; left: 0; right: 0; bottom: 0;
            background: rgba(15, 23, 42, 0.48);
            backdrop-filter: blur(5px);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            padding: 20px;
        }

        .modal-content {
            background: linear-gradient(180deg, #ffffff 0%, #f7fef9 100%);
            width: 100%;
            max-width: 420px;
            border-radius: 22px;
            padding: 20px;
            border: 1px solid var(--border-strong);
            box-shadow: 0 22px 48px rgba(15, 23, 42, 0.22);
            display: flex;
            flex-direction: column;
            gap: 14px;
            max-height: 88vh;
            overflow-y: auto;
            color: var(--text);
        }

        .history-item {
            background: #ffffff;
            padding: 14px;
            border-radius: 14px;
            margin-bottom: 10px;
            border: 1.5px solid var(--border-strong);
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 3px 8px rgba(15, 23, 42, 0.05);
        }

        .chip-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 6px;
        }

        .player-chip {
            background: #ffffff;
            border: 1.5px solid var(--border-strong);
            color: var(--text);
            padding: 8px 13px;
            border-radius: 99px;
            font-size: 0.96rem;
            font-weight: 700;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            transition: 0.15s;
        }

        .player-chip.selected {
            background: linear-gradient(135deg, #10b981, #059669);
            color: #ffffff;
            border-color: #059669;
        }

        .player-chip.other-team {
            background: #dcfce7;
            color: #166534;
            border-color: #4ade80;
        }

        .team-chip {
            background: #ffffff;
            border: 1.5px solid var(--border-strong);
            color: var(--text);
            padding: 7px 12px;
            border-radius: 99px;
            font-size: 0.94rem;
            font-weight: 700;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }

        .roster-tag {
            background: #ffffff;
            border: 1.5px solid var(--border-strong);
            color: var(--text);
            padding: 8px 12px;
            border-radius: 12px;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            font-size: 1.02rem;
            font-weight: 600;
        }

        .roster-del {
            background: #ffe4e6;
            color: #be123c;
            border: none;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            font-weight: 800;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
        }

        .roster-edit {
            background: #e0f2fe;
            color: #0369a1;
            border: none;
            border-radius: 50%;
            width: 24px;
            height: 24px;
            font-weight: 800;
            font-size: 0.8rem;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
        }

        .scorecard-box {
            background: #ffffff;
            border-radius: 14px;
            overflow: hidden;
            border: 1.5px solid var(--border-strong);
            margin-bottom: 14px;
            box-shadow: 0 4px 12px rgba(15, 23, 42, 0.05);
        }

        .scorecard-header-bar {
            background: linear-gradient(135deg, #d1fae5, #ccfbf1);
            padding: 11px 13px;
            font-weight: 800;
            font-size: 1.12rem;
            color: #064e3b;
            border-bottom: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .sc-table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
            font-size: 0.95rem;
        }

        .sc-table th {
            background: #f0fdf4;
            color: var(--text-muted);
            padding: 8px 10px;
            font-weight: 700;
            font-size: 0.84rem;
            border-bottom: 1px solid var(--border);
        }

        .sc-table td {
            padding: 9px 10px;
            border-bottom: 1px solid var(--border);
            color: var(--text);
        }

        .sc-table tr:last-child td {
            border-bottom: none;
        }

        .career-card {
            background: #ffffff;
            border: 1.5px solid var(--border-strong);
            border-radius: 16px;
            padding: 14px;
            display: flex;
            flex-direction: column;
            gap: 10px;
            box-shadow: 0 4px 12px rgba(15, 23, 42, 0.05);
        }

        .career-card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid var(--border);
            padding-bottom: 8px;
        }

        .career-player-name {
            font-size: 1.26rem;
            font-weight: 800;
            color: var(--text);
        }

        .career-matches-badge {
            background: #d1fae5;
            color: #065f46;
            padding: 4px 10px;
            border-radius: 99px;
            font-weight: 700;
            font-size: 0.9rem;
            border: 1px solid #6ee7b7;
        }

        .career-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }

        .career-subbox {
            background: #f8fafc;
            padding: 10px;
            border-radius: 12px;
            border: 1px solid var(--border);
        }

        .career-subbox-title {
            font-size: 0.82rem;
            color: var(--text-muted);
            font-weight: 800;
            margin-bottom: 4px;
            text-transform: uppercase;
        }

        .career-stat-line {
            display: flex;
            justify-content: space-between;
            font-size: 0.96rem;
            margin-top: 3px;
        }

        .career-stat-val {
            font-weight: 800;
            color: var(--text);
        }

        .squad-balance-alert {
            background: #fef3c7;
            border: 1.5px solid #f59e0b;
            color: #92400e;
            padding: 10px 12px;
            border-radius: 12px;
            font-size: 0.92rem;
            font-weight: 800;
            line-height: 1.35;
        }

        .squad-balance-ok {
            background: #d1fae5;
            border: 1.5px solid #10b981;
            color: #065f46;
            padding: 10px 12px;
            border-radius: 12px;
            font-size: 0.92rem;
            font-weight: 800;
            line-height: 1.35;
        }

        .sync-info-card {
            background: #f0f9ff;
            border: 1.5px solid #7dd3fc;
            border-radius: 14px;
            padding: 12px;
            font-size: 0.9rem;
            color: #0c4a6e;
            line-height: 1.4;
        }

        .sync-grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
        }

        .sync-status-box {
            background: #ecfdf5;
            border: 1.5px solid #6ee7b7;
            color: #065f46;
            border-radius: 12px;
            padding: 10px 12px;
            font-size: 0.9rem;
            font-weight: 700;
            display: none;
        }

        @keyframes screenSlideIn {
            from { opacity: 0; transform: translateY(12px) scale(0.99); }
            to { opacity: 1; transform: translateY(0) scale(1); }
        }

        .screen.active {
            display: flex;
            animation: screenSlideIn 0.25s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        @keyframes scorePop {
            0% { transform: scale(1); }
            45% { transform: scale(1.14); color: #16a34a; }
            100% { transform: scale(1); color: #047857; }
        }

        .score-pop-anim {
            animation: scorePop 0.35s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        @keyframes strikerPulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(5, 150, 105, 0.55); }
            50% { box-shadow: 0 0 0 6px rgba(5, 150, 105, 0); }
        }

        .striker-dot {
            display: inline-block;
            width: 10px;
            height: 10px;
            background: #059669;
            border-radius: 50%;
            margin-right: 6px;
            vertical-align: middle;
            animation: strikerPulse 1.5s infinite;
        }

        #event-celebration-overlay {
            position: fixed;
            inset: 0;
            pointer-events: none;
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 3000;
        }

        @keyframes broadcastBoom {
            0% { opacity: 0; transform: scale(0.35) rotate(-6deg); }
            22% { opacity: 1; transform: scale(1.08) rotate(2deg); }
            35% { transform: scale(0.98) rotate(0deg); }
            80% { opacity: 1; transform: scale(1) translateY(0); }
            100% { opacity: 0; transform: scale(1.15) translateY(-18px); }
        }

        .event-banner-card {
            padding: 22px 34px;
            border-radius: 24px;
            text-align: center;
            box-shadow: 0 20px 44px rgba(15, 23, 42, 0.32);
            animation: broadcastBoom 1.15s cubic-bezier(0.22, 1, 0.36, 1) forwards;
            border: 2px solid rgba(255, 255, 255, 0.6);
        }

        .event-banner-four { background: linear-gradient(135deg, #16a34a, #059669, #10b981); color: #fff; }
        .event-banner-six { background: linear-gradient(135deg, #0d9488, #16a34a, #84cc16); color: #fff; }
        .event-banner-wicket { background: linear-gradient(135deg, #e11d48, #f43f5e, #fb7185); color: #fff; }

        .event-big-num { font-size: 4rem; font-weight: 900; line-height: 1; letter-spacing: 2px; }
        .event-sub-text { font-size: 1.35rem; font-weight: 800; letter-spacing: 3px; margin-top: 4px; text-transform: uppercase; }

        #confetti-canvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 2900;
        }

        .live-status-pill {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            background: #ffe4e6;
            color: #be123c;
            border: 1px solid #fda4af;
            padding: 4px 10px;
            border-radius: 999px;
            font-size: 0.85rem;
            font-weight: 800;
        }

        .live-status-pill.active-live {
            background: #d1fae5;
            color: #065f46;
            border-color: #6ee7b7;
        }

        .live-dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: #e11d48;
        }

        .live-status-pill.active-live .live-dot { background: #059669; }

        .share-code-box {
            background: #f8fafc;
            border: 1.5px solid var(--border-strong);
            border-radius: 14px;
            padding: 12px;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .share-link-input {
            width: 100%;
            padding: 10px 12px;
            font-size: 0.92rem;
            background: #ffffff;
            border: 1px solid var(--border-strong);
            border-radius: 10px;
            color: var(--text);
        }

        .viewer-match-code {
            font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
            background: #d1fae5;
            color: #065f46;
            border: 1px solid #6ee7b7;
            padding: 4px 10px;
            border-radius: 8px;
            font-weight: 800;
            font-size: 0.95rem;
        }

        .overlog-tabs {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
            background: #f1f5f9;
            padding: 5px;
            border-radius: 13px;
            border: 1px solid var(--border-strong);
        }

        .overlog-tab-btn {
            background: transparent;
            border: none;
            color: var(--text-muted);
            padding: 9px 10px;
            border-radius: 9px;
            font-size: 0.95rem;
            font-weight: 800;
            cursor: pointer;
        }

        .overlog-tab-btn.active {
            background: linear-gradient(135deg, #10b981, #059669);
            color: #ffffff;
        }

        .overlog-over-card, .overlog-bowler-card {
            background: #ffffff;
            border: 1.5px solid var(--border-strong);
            border-radius: 14px;
            padding: 12px 14px;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .overlog-over-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 8px;
        }

        .overlog-over-badge {
            background: #fef3c7;
            color: #92400e;
            border: 1px solid #f59e0b;
            padding: 3px 10px;
            border-radius: 8px;
            font-size: 0.88rem;
            font-weight: 800;
        }

        .overlog-bowler-label { font-size: 1.05rem; font-weight: 800; color: var(--text); }

        .overlog-runs-pill {
            background: #d1fae5;
            color: #065f46;
            border: 1px solid #6ee7b7;
            padding: 3px 10px;
            border-radius: 999px;
            font-size: 0.9rem;
            font-weight: 800;
            white-space: nowrap;
        }

        .overlog-balls-strip { display: flex; flex-wrap: wrap; gap: 7px; align-items: center; }

        .overlog-ball-pill {
            min-width: 34px;
            height: 34px;
            padding: 0 6px;
            border-radius: 50%;
            background: #f1f5f9;
            border: 1px solid var(--border-strong);
            color: var(--text);
            font-size: 0.92rem;
            font-weight: 800;
            display: inline-flex;
            align-items: center;
            justify-content: center;
        }

        .overlog-ball-pill.b-four { background: #16a34a; border-color: #15803d; color: #fff; }
        .overlog-ball-pill.b-six { background: #0d9488; border-color: #0f766e; color: #fff; }
        .overlog-ball-pill.b-wicket { background: #e11d48; border-color: #be123c; color: #fff; }
        .overlog-ball-pill.b-extra { background: #f59e0b; border-color: #d97706; color: #fff; }
        .overlog-ball-pill.b-dot { background: #f1f5f9; color: #64748b; }

        .overlog-bowler-metrics {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 6px;
            background: #f8fafc;
            padding: 8px;
            border-radius: 10px;
            text-align: center;
            border: 1px solid var(--border);
        }

        .overlog-metric-label { font-size: 0.72rem; color: var(--text-muted); font-weight: 700; text-transform: uppercase; }
        .overlog-metric-val { font-size: 1.05rem; font-weight: 900; color: var(--text); margin-top: 1px; }

        .stepper-box {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .stepper-btn {
            width: 42px;
            height: 42px;
            border-radius: 11px;
            border: 1.5px solid var(--border-strong);
            background: #ffffff;
            color: var(--text);
            font-size: 1.35rem;
            font-weight: 800;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .stepper-btn:active {
            background: var(--accent);
            color: #ffffff;
        }

        .nb-run-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
        }

        .nb-run-btn {
            background: #ffffff;
            border: 1.5px solid var(--border-strong);
            color: var(--text);
            padding: 15px 8px;
            border-radius: 14px;
            font-size: 1.15rem;
            font-weight: 800;
            cursor: pointer;
            text-align: center;
            box-shadow: 0 3px 8px rgba(15, 23, 42, 0.05);
        }

        .nb-run-btn:active {
            background: var(--accent);
            color: #ffffff;
            border-color: var(--accent);
        }
    </style>
</head>
<body>
<canvas id="confetti-canvas"></canvas>
<div id="event-celebration-overlay"></div>

<div class="container">
    <header>
        <h1 id="app-title">SPL Cricket v33 🏏</h1>
        <div class="header-btns">
            <button class="icon-btn" onclick="openDataSyncModal()" title="Sync Scores (Date & Time)">🔄 Sync</button>
            <button class="icon-btn" onclick="openCareerStats()" title="Player Career Stats">🏆 Stats</button>
            <button class="icon-btn" onclick="openRosterManager()" title="Saved Players Pool">👥</button>
            <button class="icon-btn" onclick="openHistory()" title="Saved Matches">📂</button>
        </div>
    </header>

    <div class="content">
        <!-- SCREEN 1: TEAM NAMES -->
        <div id="screen-teams" class="screen active">
            <div style="display:flex; justify-content:space-between; align-items:center;">
                <h2 style="margin-bottom:0;">Teams Setup</h2>
                <button class="icon-btn" onclick="openSavedTeamsModal()" style="font-size:0.9rem;">🛡️ Saved Teams (<span id="saved-teams-count">0</span>)</button>
            </div>

            <div class="form-group" style="margin-bottom:6px;">
                <label>Team 1 Name</label>
                <input type="text" id="team1-name" value="Team A" placeholder="Enter Team 1" oninput="renderSavedTeamsUI()">
                <div id="team1-quick-chips" class="chip-grid" style="margin-top:4px;"></div>
            </div>

            <div class="form-group" style="margin-bottom:6px;">
                <label>Team 2 Name</label>
                <input type="text" id="team2-name" value="Team B" placeholder="Enter Team 2" oninput="renderSavedTeamsUI()">
                <div id="team2-quick-chips" class="chip-grid" style="margin-top:4px;"></div>
            </div>

            <div id="resume-match-banner" style="display:none; background:#ecfdf5; border:1.5px solid #34d399; border-radius:16px; padding:12px 14px; flex-direction:column; gap:8px;">
                <div style="display:flex; justify-content:space-between; align-items:center;">
                    <span style="font-size:0.84rem; font-weight:800; color:#047857; letter-spacing:0.4px;">▶ RUNNING MATCH SAVED</span>
                    <span id="resume-match-meta" style="font-size:0.84rem; color:var(--text-muted); font-weight:700;"></span>
                </div>
                <div id="resume-match-title" style="font-size:1.15rem; font-weight:800; color:var(--text);"></div>
                <div id="resume-match-score" style="font-size:1rem; font-weight:700; color:#059669;"></div>
                <div style="display:grid; grid-template-columns: 2fr 1fr; gap:8px; margin-top:2px;">
                    <button class="btn" onclick="resumeRunningMatch()" style="padding:11px; font-size:1.05rem;">▶ Resume Match</button>
                    <button class="btn btn-secondary" onclick="discardRunningMatch()" style="padding:11px; font-size:0.95rem;">Clear</button>
                </div>
            </div>

            <button class="btn" onclick="goToMatchConfig()">Next ➔</button>
            <div style="display:grid; grid-template-columns: 1fr 1fr; gap:10px;">
                <button class="btn btn-secondary" onclick="openCareerStats()" style="font-size:1.08rem; padding:13px 8px;">🏆 Player Stats</button>
                <button class="btn btn-secondary" onclick="openRosterManager()" style="font-size:1.08rem; padding:13px 8px;">👥 Players (<span id="home-roster-count">0</span>)</button>
            </div>
            <button class="btn btn-secondary" onclick="openLiveViewerScreen()" style="font-size:1.05rem; padding:12px;">📡 Watch Live Score (Viewer)</button>
        </div>

        <!-- SCREEN 2: MATCH CONFIG -->
        <div id="screen-config" class="screen">
            <h2>Match Rules</h2>
            <div class="form-group">
                <label>Total Overs</label>
                <input type="number" id="total-overs" value="5" min="1" max="50">
            </div>
            <div class="form-group">
                <label>Players per Team</label>
                <input type="number" id="total-players" value="11" min="1" max="15">
            </div>
            <div class="form-group">
                <label>Who Batting First? (Direct Select)</label>
                <select id="batting-first" style="display:none;">
                    <option value="0">Team 1</option>
                    <option value="1">Team 2</option>
                </select>
                <div class="direct-bat-grid" id="batting-first-buttons">
                    <button type="button" class="direct-bat-btn selected" id="bat-first-btn-0" onclick="selectBattingFirstDirect(0)">🏏 Team A<br><span style="font-size:0.82rem; font-weight:600;">1st Batting</span></button>
                    <button type="button" class="direct-bat-btn" id="bat-first-btn-1" onclick="selectBattingFirstDirect(1)">🏏 Team B<br><span style="font-size:0.82rem; font-weight:600;">1st Batting</span></button>
                </div>
            </div>
            <div class="form-group" style="margin-bottom:8px;">
                <label style="display:flex; align-items:center; gap:10px; cursor:pointer;">
                    <input type="checkbox" id="last-man-check" checked style="width:24px; height:24px; accent-color:var(--accent);">
                    Last Man Batting (Last batter plays alone)
                </label>
            </div>
            <div class="form-group">
                <label style="display:flex; align-items:center; gap:10px; cursor:pointer;">
                    <input type="checkbox" id="single-batting-check" style="width:24px; height:24px; accent-color:var(--accent);" onchange="if(this.checked) document.getElementById('last-man-check').checked = false;">
                    Single Batting Mode (1 Striker always)
                </label>
            </div>
            <button class="btn" onclick="goToSquadSelection()">Next: Select Squads ➔</button>
            <button class="btn btn-warning" onclick="startMatch(false)">⚡ Skip & Start Direct 🚀</button>
            <button class="btn btn-secondary" onclick="showScreen('screen-teams')">⬅ Back</button>
        </div>

        <!-- SCREEN 2B: SQUAD SELECTION -->
        <div id="screen-squads" class="screen">
            <div style="display:flex; justify-content:space-between; align-items:center;">
                <h2 style="margin-bottom:0;">Select Squads</h2>
                <button class="icon-btn" onclick="openRosterManager()" style="font-size:0.9rem;">+ Add Players</button>
            </div>
            <p style="font-size:0.9rem; color:var(--text-muted); margin-top:-6px;">Tap a player name to assign to <span id="squad-active-team-label" style="color:#059669; font-weight:700;">Team 1</span>. Select <b>equal players</b> in both teams to start match (mid-match changes also available).</p>

            <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px;">
                <button type="button" class="direct-bat-btn selected" id="squad-assign-tab-0" onclick="setSquadAssignTeam(0)" style="padding:10px;">Assign: Team 1</button>
                <button type="button" class="direct-bat-btn" id="squad-assign-tab-1" onclick="setSquadAssignTeam(1)" style="padding:10px;">Assign: Team 2</button>
            </div>

            <div style="background:#ffffff; border:1.5px solid var(--border-strong); border-radius:16px; padding:12px;">
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px;">
                    <span style="font-weight:800; font-size:1.05rem; color:#059669;" id="squad-t1-title">Team 1</span>
                    <span style="font-size:0.92rem; color:#047857; font-weight:800;" id="squad-t1-count">0 / 11</span>
                </div>
                <div class="chip-grid" id="squad-t1-selected-chips" style="margin-bottom:10px;"></div>

                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:6px; border-top:1px solid var(--border); padding-top:8px;">
                    <span style="font-weight:800; font-size:1.05rem; color:#15803d;" id="squad-t2-title">Team 2</span>
                    <span style="font-size:0.92rem; color:#15803d; font-weight:800;" id="squad-t2-count">0 / 11</span>
                </div>
                <div class="chip-grid" id="squad-t2-selected-chips" style="margin-bottom:10px;"></div>

                <div style="border-top:1px solid var(--border); padding-top:8px;">
                    <span style="font-size:0.9rem; color:var(--text-muted); font-weight:700;">Available Saved Players Pool:</span>
                    <div class="chip-grid" id="squad-all-master-chips"></div>
                </div>
            </div>

            <div id="squad-balance-status" class="squad-balance-alert">
                ⚠️ Select equal number of players in both teams (e.g., 4 vs 4 or 5 vs 5) to enable Start Match.
            </div>

            <button class="btn" id="btn-start-match-squad" onclick="startMatch(true)" style="display:none;">Start Match 🚀</button>
            <button class="btn btn-secondary" onclick="showScreen('screen-config')">⬅ Back</button>
        </div>

        <!-- SCREEN 3: LIVE SCORING -->
        <div id="screen-scoring" class="screen">
            <div style="display:flex; justify-content:space-between; align-items:center;">
                <div id="match-status-info" style="font-size:1.05rem; color:var(--text); font-weight:800;">1st Innings</div>
                <div style="display:flex; gap:5px; flex-wrap:wrap; justify-content:flex-end;">
                    <button class="icon-btn" id="btn-live-share" onclick="openLiveShareModal()" title="Share Live Score Link">📡 Share</button>
                    <button class="icon-btn" onclick="openPlayerManagement()" title="Player & Squad Management">🔄 Change</button>
                    <button class="icon-btn" onclick="confirmEndInningsEarly()" style="color:#be123c; border-color:#fda4af;" title="End Innings / Match Early">🏁 End</button>
                    <button class="icon-btn" onclick="openSettings()" title="Settings">⚙️</button>
                </div>
            </div>

            <div class="score-card-main">
                <div class="team-title" id="current-batting-team-title">Team A</div>
                <div class="main-score" id="live-score-display">0/0</div>
                <div class="match-stats-row">
                    <span id="live-overs-display">Overs: 0.0 / 5</span>
                    <span id="live-extras-display" class="extras-pill">Extras: 0</span>
                    <span id="live-crr-display">CRR: 0.00</span>
                </div>
                <div id="live-chase-banner" style="margin-top:11px; padding:9px 12px; border-radius:12px; background:#d1fae5; border:1px solid #6ee7b7; color:#065f46; font-weight:800; font-size:1.02rem;">
                    Remaining Balls: 30 / 30
                </div>
            </div>

            <div class="players-live-box">
                <div class="player-row">
                    <div>
                        <span style="font-size:0.96rem; color:var(--text-muted);">Striker 🏏</span>
                        <div class="p-name"><span class="striker-dot"></span><span id="striker-name-display">-</span></div>
                    </div>
                    <div class="p-stats"><span id="striker-runs-display">0</span> (<span id="striker-balls-display">0</span>)</div>
                </div>
                <div class="player-row" id="non-striker-row">
                    <div>
                        <span style="font-size:0.96rem; color:var(--text-muted);">Non-Striker</span>
                        <div class="p-name" id="non-striker-name-display">-</div>
                    </div>
                    <div class="p-stats"><span id="non-striker-runs-display">0</span> (<span id="non-striker-balls-display">0</span>)</div>
                </div>
                <div class="player-row">
                    <div>
                        <span style="font-size:0.96rem; color:var(--text-muted);">Bowler ⚾</span>
                        <div class="p-name" id="bowler-name-display">-</div>
                    </div>
                    <div class="p-stats"><span id="bowler-wickets-display">0</span>-<span id="bowler-runs-conceded">0</span> (<span id="bowler-overs-display">0.0</span>)</div>
                </div>
            </div>

            <div>
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:4px;">
                    <div style="font-size:0.98rem; color:var(--text-muted); font-weight:700;" id="recent-balls-label">Current Over Balls:</div>
                    <button class="icon-btn" onclick="openBowlerOversModal()" style="font-size:0.85rem; padding:4px 10px;" title="Cross-verify bowler overs">⚾ Over Log</button>
                </div>
                <div class="recent-balls" id="recent-balls-container">
                    <div class="ball-badge">-</div>
                </div>
            </div>

            <div class="scoring-pad">
                <button class="score-btn" onclick="recordBall(0)">0</button>
                <button class="score-btn" onclick="recordBall(1)">1</button>
                <button class="score-btn" onclick="recordBall(2)">2</button>
                <button class="score-btn" onclick="recordBall(3)">3</button>
                <button class="score-btn btn-four" onclick="recordBall(4)">4</button>
                <button class="score-btn btn-six" onclick="recordBall(6)">6</button>
                <button class="score-btn" onclick="recordBall('Wd')">Wide</button>
                <button class="score-btn" onclick="openNoBallModal()">No Ball</button>
                <button class="score-btn danger-btn" onclick="openWicketModal()">Wicket</button>
                <button class="score-btn" onclick="swapBatsmenManually()">Swap</button>
                <button class="score-btn" onclick="undoLastBall()" style="grid-column: span 2;">⌫ Undo</button>
            </div>
            
            <div style="display:grid; grid-template-columns: 1.4fr 1fr; gap:8px; margin-top:4px;">
                <button class="btn btn-secondary" onclick="viewScorecard()" style="padding:13px 8px; font-size:1.05rem;">📊 Full Scorecard</button>
                <button class="btn btn-danger" onclick="confirmEndInningsEarly()" style="padding:13px 8px; font-size:1.05rem;">🏁 End Innings</button>
            </div>
        </div>

        <!-- SCREEN 4: SCORECARD -->
        <div id="screen-scorecard" class="screen">
            <h2>Match Scorecard</h2>
            <div id="scorecard-content" style="display:flex; flex-direction:column; gap:14px;"></div>
            <button class="btn" onclick="goBackFromScorecard()">Back ⬅</button>
        </div>

        <!-- SCREEN 5: MATCH RESULT -->
        <div id="screen-result" class="screen" style="text-align: center; gap: 14px;">
            <div class="award-reveal-1" style="background:linear-gradient(135deg, #059669, #0d9488); padding:16px; border-radius:18px; border:1px solid rgba(255,255,255,0.2); box-shadow:0 12px 24px rgba(5,150,105,0.22);">
                <div style="font-size:1.02rem; color:#d1fae5; font-weight:700;">⭐ MAN OF THE MATCH</div>
                <div id="mom-display" style="font-size:1.75rem; font-weight:900; color:#fff; margin-top:4px;">-</div>
            </div>
            <div style="display:grid; grid-template-columns: 1fr 1fr; gap:10px;">
                <div class="award-reveal-2" style="background:linear-gradient(135deg, #16a34a, #15803d); padding:12px; border-radius:16px; border:1px solid rgba(255,255,255,0.18);">
                    <div style="font-size:0.84rem; color:#dcfce7; font-weight:800;">🏏 BEST BATSMAN</div>
                    <div id="best-batsman-display" style="font-size:1.22rem; font-weight:900; color:#fff; margin-top:4px;">-</div>
                    <div id="best-batsman-stats" style="font-size:0.84rem; color:#f0fdf4; margin-top:2px;">-</div>
                </div>
                <div class="award-reveal-3" style="background:linear-gradient(135deg, #65a30d, #0d9488); padding:12px; border-radius:16px; border:1px solid rgba(255,255,255,0.18);">
                    <div style="font-size:0.84rem; color:#ecfccb; font-weight:800;">⚾ BEST BOWLER</div>
                    <div id="best-bowler-display" style="font-size:1.22rem; font-weight:900; color:#fff; margin-top:4px;">-</div>
                    <div id="best-bowler-stats" style="font-size:0.84rem; color:#f7fee7; margin-top:2px;">-</div>
                </div>
            </div>
            <div id="match-result-summary" style="font-size:1.32rem; font-weight:800; color:#047857;"></div>
            
            <div style="background:#ffffff; border:1.5px solid var(--border-strong); border-radius:16px; padding:14px; display:flex; flex-direction:column; gap:10px; text-align:left;">
                <div style="font-size:1.08rem; font-weight:800; color:#059669;">⚡ Next Match (Same Teams & Squads)</div>
                <div style="font-size:0.9rem; color:var(--text-muted);" id="rematch-info-text">
                    Teams, Overs & Squads are ready! Choose who bats first in Next Match:
                </div>
                <div style="display:grid; grid-template-columns: 1fr 1fr; gap:8px;">
                    <button class="btn" id="btn-rematch-t1" onclick="startInstantRematch(0)" style="font-size:1.02rem; padding:12px 6px;">🏏 Team A Bat 1st</button>
                    <button class="btn btn-warning" id="btn-rematch-t2" onclick="startInstantRematch(1)" style="font-size:1.02rem; padding:12px 6px;">🏏 Team B Bat 1st</button>
                </div>
                <button class="btn btn-secondary" onclick="editBeforeNextMatch()" style="font-size:1.02rem; padding:12px;">⚙️ Edit Rules / Players & Next Match</button>
            </div>

            <div id="result-scorecard-preview" style="text-align:left; display:flex; flex-direction:column; gap:12px;"></div>

            <button class="btn btn-secondary" onclick="finishAndGoHome()">🏠 Home / New Setup</button>
        </div>

        <!-- SCREEN 6: PLAYER CAREER STATS -->
        <div id="screen-career" class="screen">
            <div style="display:flex; justify-content:space-between; align-items:center;">
                <h2 style="margin-bottom:0;">🏆 Player Career Stats</h2>
                <span id="career-total-matches-badge" style="font-size:0.95rem; color:#059669; font-weight:700;">0 Matches</span>
            </div>
            <p style="font-size:0.95rem; color:var(--text-muted); margin-top:-8px;">Team win tally at top, followed by players sorted by runs.</p>

            <div id="career-team-wins-box" style="background:#ffffff; border:1.5px solid var(--border-strong); border-radius:16px; padding:12px; display:flex; flex-direction:column; gap:8px;">
                <div style="font-size:0.95rem; font-weight:800; color:#059669; display:flex; justify-content:space-between; align-items:center;">
                    <span>🛡️ Team Wins Tally</span>
                    <span style="font-size:0.8rem; color:var(--text-muted); font-weight:700;">ALL-TIME WINS</span>
                </div>
                <div id="career-team-wins-list" style="display:flex; flex-direction:column; gap:6px;"></div>
            </div>
            
            <div style="display:flex; gap:8px;">
                <input type="text" id="career-search-input" placeholder="🔍 Search player name..." oninput="renderCareerStats()" style="padding:10px 14px; font-size:1.05rem;">
                <select id="career-sort-select" onchange="renderCareerStats()" style="width:auto; padding:10px; font-size:1rem;">
                    <option value="runs" selected>Sort: Runs</option>
                    <option value="wickets">Sort: Wickets</option>
                    <option value="matches">Sort: Matches</option>
                </select>
            </div>

            <div id="career-stats-list" style="display:flex; flex-direction:column; gap:12px;"></div>

            <button class="btn" onclick="goBackFromCareer()">Back ⬅</button>
        </div>

        <!-- SCREEN 7: LIVE SCORE VIEWER -->
        <div id="screen-live-viewer" class="screen">
            <div style="display:flex; justify-content:space-between; align-items:center;">
                <h2 style="margin-bottom:0;">📡 Live Score Viewer</h2>
                <span class="viewer-match-code" id="viewer-code-badge">SPL-LIVE</span>
            </div>
            <div class="share-code-box">
                <label style="font-size:0.95rem; color:var(--text);">Match Code or Share Link</label>
                <div style="display:flex; gap:8px;">
                    <input type="text" id="viewer-code-input" placeholder="e.g. SPL-104 or paste link" style="padding:10px 12px; font-size:1.05rem;">
                    <button class="btn" onclick="loadViewerMatch()" style="width:auto; padding:0 16px; font-size:1rem;">Watch</button>
                </div>
                <div style="display:flex; justify-content:space-between; align-items:center; font-size:0.85rem; color:var(--text-muted);">
                    <span id="viewer-sync-status">Ready to connect</span>
                    <button class="icon-btn" onclick="refreshViewerSnapshot()" style="padding:4px 10px; font-size:0.82rem;">🔄 Refresh</button>
                </div>
            </div>

            <div class="score-card-main" id="viewer-scorecard-hero">
                <div style="display:flex; justify-content:center; margin-bottom:6px;">
                    <span class="live-status-pill" id="viewer-live-pill"><span class="live-dot"></span><span id="viewer-live-label">WAITING FOR LIVE FEED</span></span>
                </div>
                <div class="team-title" id="viewer-bat-team">Team A vs Team B</div>
                <div class="main-score" id="viewer-score">0/0</div>
                <div class="match-stats-row">
                    <span id="viewer-overs">Overs: 0.0 / 5</span>
                    <span id="viewer-crr">CRR: 0.00</span>
                    <span id="viewer-target-info" style="color:#b45309; font-weight:700;"></span>
                </div>
            </div>

            <div class="players-live-box">
                <div class="player-row">
                    <div>
                        <span style="font-size:0.95rem; color:var(--text-muted);">Striker 🏏</span>
                        <div class="p-name"><span class="striker-dot"></span><span id="viewer-striker">-</span></div>
                    </div>
                    <div class="p-stats" id="viewer-striker-stats">0 (0)</div>
                </div>
                <div class="player-row">
                    <div>
                        <span style="font-size:0.95rem; color:var(--text-muted);">Non-Striker</span>
                        <div class="p-name" id="viewer-nonstriker">-</div>
                    </div>
                    <div class="p-stats" id="viewer-nonstriker-stats">0 (0)</div>
                </div>
                <div class="player-row">
                    <div>
                        <span style="font-size:0.95rem; color:var(--text-muted);">Bowler ⚾</span>
                        <div class="p-name" id="viewer-bowler">-</div>
                    </div>
                    <div class="p-stats" id="viewer-bowler-stats">0-0 (0.0)</div>
                </div>
            </div>

            <div>
                <div style="font-size:0.95rem; color:var(--text-muted); margin-bottom:4px;">Recent Balls:</div>
                <div class="recent-balls" id="viewer-recent-balls">
                    <div class="ball-badge">-</div>
                </div>
            </div>

            <button class="btn btn-secondary" onclick="showScreen('screen-teams')">⬅ Back to Home</button>
        </div>
    </div>
</div>

<!-- DATA SYNC MODAL -->
<div class="modal-overlay" id="modal-data-sync" style="z-index: 2200;">
    <div class="modal-content" style="gap:12px;">
        <div style="display:flex; justify-content:space-between; align-items:center;">
            <h3 style="margin-bottom:0;">🔄 Data Sync (Date & Time Wise)</h3>
            <button class="icon-btn" onclick="closeDataSyncModal()">✕</button>
        </div>

        <div class="sync-info-card">
            <b>📅 Date & Time Smart Sync:</b> Sends clean Match, Player, and Team data without undo history bloat. Duplicate matches update by <b>Latest Date/Time</b>.
            <div style="margin-top:6px; font-weight:800;" id="sync-local-summary">Local Matches: 0 • Players: 0 • Teams: 0</div>
        </div>

        <div class="sync-grid-2">
            <button type="button" class="btn btn-sync" onclick="exportSyncFileJSON()" style="padding:11px 8px; font-size:0.96rem;">📥 Save File (.json)</button>
            <button type="button" class="btn" onclick="shareSyncViaShareMenu()" style="padding:11px 8px; font-size:0.96rem;">📤 Share / Bluetooth</button>
        </div>

        <input type="file" id="sync-import-file-input" accept=".json,application/json" style="display:none;" onchange="handleSyncFileUpload(event)">
        <button type="button" class="btn btn-warning" onclick="document.getElementById('sync-import-file-input').click()" style="padding:11px; font-size:1rem;">📂 Pick Sync File to Merge</button>

        <div class="form-group" style="margin-bottom:0;">
            <label style="font-size:0.9rem;">Compact Sync Code:</label>
            <textarea id="sync-packet-textarea" rows="3" placeholder="Tap 'Generate Code' or paste code..." style="font-size:0.85rem; padding:10px; resize:vertical;"></textarea>
            <div class="sync-grid-2" style="margin-top:6px;">
                <button type="button" class="btn btn-secondary" onclick="generateCompactSyncCode()" style="padding:10px; font-size:0.92rem;">📋 Generate Code</button>
                <button type="button" class="btn" onclick="importSyncFromTextarea()" style="padding:10px; font-size:0.92rem;">🔄 Merge Code</button>
            </div>
        </div>

        <div id="sync-result-status" class="sync-status-box"></div>
        <button class="btn btn-secondary" onclick="closeDataSyncModal()">Close</button>
    </div>
</div>

<!-- MODALS -->
<div class="modal-overlay" id="modal-innings-break" style="display:none; z-index: 2000;">
    <div class="modal-content" style="text-align:center; padding: 24px; gap: 16px; border: 1.5px solid #10b981;">
        <div style="font-size: 1.25rem; font-weight: 800; color: #059669;">1st Innings Completed! 🏏</div>
        <div id="break-team-name" style="font-size: 1.5rem; font-weight: 800; color: var(--text);">Team A</div>
        <div id="break-total-score" style="font-size: 3.2rem; font-weight: 900; color: #047857; line-height: 1;">0/0</div>
        <div style="font-size: 1.05rem; color: var(--text-muted);" id="break-overs-info">Overs: 5.0</div>
        
        <div style="background: #fef3c7; border: 1px solid #f59e0b; padding: 14px; border-radius: 14px;">
            <div style="font-size: 1.05rem; color: #92400e; font-weight: 700;">Target for 2nd Innings:</div>
            <div id="break-target-score" style="font-size: 2.4rem; font-weight: 900; color: #b45309;">1 Run</div>
        </div>

        <button class="btn" onclick="startSecondInningsFromModal()" style="font-size: 1.2rem; padding: 15px;">Start 2nd Innings ➔</button>
        <button class="btn btn-warning" onclick="undoLastBallFromBreak()" style="font-size: 1.08rem; padding: 12px;">⌫ Undo Last Ball (1st Innings)</button>
    </div>
</div>

<div class="modal-overlay" id="modal-roster">
    <div class="modal-content">
        <div style="display:flex; justify-content:space-between; align-items:center;">
            <h3>👥 Saved Players List</h3>
            <div style="display:flex; gap:6px;">
                <button class="icon-btn" onclick="openSetPasswordModal()" title="Set / Change App Password" style="font-size:0.85rem;">🔑 Password</button>
                <button class="icon-btn" onclick="closeRosterManager()">✕</button>
            </div>
        </div>
        <p style="font-size:0.95rem; color:var(--text-muted);">Add, rename (✏️), or delete (✕) player names. Renaming updates all match & career stats automatically.</p>
        
        <div style="display:flex; gap:8px;">
            <input type="text" id="new-master-player-input" placeholder="Player name (e.g. Karthik)" oninput="renderNameSuggestions(this.value, 'roster-add-suggestions', (val) => { this.value = val; })" onkeydown="if(event.key==='Enter') addMasterPlayer()">
            <button class="btn" onclick="addMasterPlayer()" style="width:auto; padding:0 18px;">+ Add</button>
        </div>
        <div id="roster-add-suggestions" class="suggestion-box"></div>

        <div class="form-group" style="margin-bottom:0;">
            <label>Bulk Add (Separate multiple names with commas)</label>
            <div style="display:flex; gap:8px;">
                <input type="text" id="bulk-master-player-input" placeholder="Vijay, Surya, Mani, Arun">
                <button class="btn btn-secondary" onclick="addBulkMasterPlayers()" style="width:auto; padding:0 14px; font-size:1rem;">Add All</button>
            </div>
        </div>

        <div>
            <label style="font-size:1rem;">Registered Players (<span id="modal-roster-count">0</span>):</label>
            <div class="chip-grid" id="master-roster-list" style="margin-top:8px;"></div>
        </div>

        <button class="btn" onclick="closeRosterManager()">Done ✔</button>
    </div>
</div>

<!-- RENAME PLAYER MODAL -->
<div class="modal-overlay" id="modal-rename-player" style="z-index: 2650;">
    <div class="modal-content" style="gap:14px;">
        <div style="display:flex; justify-content:space-between; align-items:center;">
            <h3 style="margin-bottom:0; color:#0369a1;">✏️ Rename Player</h3>
            <button class="icon-btn" onclick="closeRenamePlayerModal()">✕</button>
        </div>
        <p style="font-size:0.95rem; color:var(--text-muted); line-height:1.4;">
            Renaming <b id="rename-player-old-label" style="color:var(--text);">-</b> will transfer and merge all career stats, saved matches, and squad records under the new name.
        </p>
        <div class="form-group" style="margin-bottom:0;">
            <label>New Player Name</label>
            <input type="text" id="rename-player-new-input" placeholder="Enter corrected name" onkeydown="if(event.key==='Enter') confirmRenamePlayer()">
        </div>
        <div id="rename-player-error" style="font-size:0.9rem; color:#be123c; font-weight:700; min-height:18px;"></div>
        <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
            <button class="btn" onclick="confirmRenamePlayer()" style="padding:12px; font-size:1.05rem;">Save Name ✔</button>
            <button class="btn btn-secondary" onclick="closeRenamePlayerModal()" style="padding:12px; font-size:1.05rem;">Cancel</button>
        </div>
    </div>
</div>

<div class="modal-overlay" id="modal-teams">
    <div class="modal-content">
        <div style="display:flex; justify-content:space-between; align-items:center;">
            <h3>🛡️ Saved Teams List</h3>
            <button class="icon-btn" onclick="closeSavedTeamsModal()">✕</button>
        </div>
        <div style="display:flex; gap:8px;">
            <input type="text" id="new-master-team-input" placeholder="Team name (e.g. Green Warriors)" onkeydown="if(event.key==='Enter') addMasterTeam()">
            <button class="btn" onclick="addMasterTeam()" style="width:auto; padding:0 18px;">+ Add</button>
        </div>
        <div>
            <label style="font-size:1rem;">Registered Teams (<span id="modal-teams-count">0</span>):</label>
            <div class="chip-grid" id="master-teams-list" style="margin-top:8px;"></div>
        </div>
        <button class="btn" onclick="closeSavedTeamsModal()">Done ✔</button>
    </div>
</div>

<div class="modal-overlay" id="modal-player-input">
    <div class="modal-content">
        <div style="display:flex; justify-content:space-between; align-items:center;">
            <h3 id="player-modal-title">Select / Enter Player</h3>
            <button class="icon-btn" onclick="openRosterManager()" style="font-size:0.9rem;">+ List</button>
        </div>

        <div id="quick-select-section" style="display:none;">
            <label style="font-size:1rem; color:#059669;" id="quick-select-label">⚡ Tap to Select Available Player:</label>
            <div class="chip-grid" id="quick-select-chips"></div>
        </div>

        <div class="form-group" style="margin-top:6px; margin-bottom:4px;">
            <label id="player-label-text" style="font-size:1rem;">Or Type Name (Auto-suggests saved names):</label>
            <input type="text" id="modal-player-name-input" placeholder="Type name..." autocomplete="off" oninput="onPlayerModalInputChange()" onkeydown="if(event.key==='Enter') submitPlayerInput()">
            <div id="player-modal-suggestions" class="suggestion-box"></div>
        </div>
        <button class="btn" onclick="submitPlayerInput()">Confirm ✔</button>
    </div>
</div>

<!-- NO BALL RUNS POPUP MODAL -->
<div class="modal-overlay" id="modal-noball">
    <div class="modal-content" style="gap:14px;">
        <div style="display:flex; justify-content:space-between; align-items:center;">
            <h3 style="margin-bottom:0; color:#b45309;">🟡 No Ball — Select Runs</h3>
            <button class="icon-btn" onclick="closeNoBallModal()">✕</button>
        </div>
        <p id="noball-rule-hint" style="font-size:0.95rem; color:var(--text-muted); line-height:1.4;">
            Select runs scored off this No Ball:
        </p>
        <div class="nb-run-grid">
            <button type="button" class="nb-run-btn" onclick="confirmNoBallRuns(0)">0 Runs</button>
            <button type="button" class="nb-run-btn" onclick="confirmNoBallRuns(1)">+1 Run</button>
            <button type="button" class="nb-run-btn" onclick="confirmNoBallRuns(2)">+2 Runs</button>
            <button type="button" class="nb-run-btn" onclick="confirmNoBallRuns(3)">+3 Runs</button>
            <button type="button" class="nb-run-btn" style="background:#dcfce7; border-color:#16a34a; color:#166534;" onclick="confirmNoBallRuns(4)">+4 Runs</button>
            <button type="button" class="nb-run-btn" style="background:#ccfbf1; border-color:#0d9488; color:#0f766e;" onclick="confirmNoBallRuns(6)">+6 Runs</button>
        </div>
        <button class="btn btn-secondary" onclick="closeNoBallModal()">Cancel</button>
    </div>
</div>

<div class="modal-overlay" id="modal-wicket">
    <div class="modal-content">
        <h3>Wicket Type</h3>
        <div class="form-group">
            <select id="wicket-type-select" onchange="toggleRunoutRuns(this.value)">
                <option value="Bowled">Bowled</option>
                <option value="Caught">Caught</option>
                <option value="Run Out">Run Out</option>
                <option value="Stumped">Stumped</option>
                <option value="Hit Wicket">Hit Wicket</option>
            </select>
        </div>
        <div class="form-group" id="runout-runs-group" style="display:none;">
            <label>Runs completed on Run Out</label>
            <select id="runout-runs-val">
                <option value="0">0 Runs</option>
                <option value="1">1 Run</option>
                <option value="2">2 Runs</option>
                <option value="3">3 Runs</option>
            </select>
        </div>
        <button class="btn btn-danger" onclick="confirmWicket()">Confirm Wicket</button>
        <button class="btn btn-secondary" onclick="closeWicketModal()">Cancel</button>
    </div>
</div>

<div class="modal-overlay" id="modal-history">
    <div class="modal-content">
        <div style="display:flex; justify-content:space-between; align-items:center;">
            <h3 style="margin-bottom:0;">Saved Matches</h3>
            <div style="display:flex; gap:6px;">
                <button class="icon-btn" onclick="openSetPasswordModal()" title="Set / Change Delete Password" style="font-size:0.85rem;">🔑 Password</button>
                <button class="icon-btn" onclick="closeHistory()">✕</button>
            </div>
        </div>
        <div id="history-list-container"></div>
    </div>
</div>

<!-- MID-MATCH PLAYER & SQUAD MANAGEMENT MODAL -->
<div class="modal-overlay" id="modal-management">
    <div class="modal-content" style="gap:12px;">
        <div style="display:flex; justify-content:space-between; align-items:center;">
            <h3 style="margin-bottom:0;">Player & Squad Control 🔄</h3>
            <button class="icon-btn" onclick="closePlayerManagement()">✕</button>
        </div>

        <div class="overlog-tabs">
            <button type="button" class="overlog-tab-btn active" id="mgmt-tab-active" onclick="switchMgmtTab('active')">🏏 Active Player</button>
            <button type="button" class="overlog-tab-btn" id="mgmt-tab-squad" onclick="switchMgmtTab('squad')">👥 Squad (+/-)</button>
        </div>

        <div id="mgmt-panel-active" style="display:flex; flex-direction:column; gap:12px;">
            <p style="font-size:0.9rem; color:var(--text-muted); margin:0;">Tap the active role below to replace a player mid-match. Changing Bowler mid-over updates the entire current over to the new bowler.</p>
            <div class="form-group" style="margin-bottom:0;">
                <label>Tap Role to Change:</label>
                <div id="mgmt-role-buttons" style="display:grid; grid-template-columns:1fr 1fr; gap:8px; margin-top:4px;"></div>
            </div>
            <div id="mgmt-quick-chips-box" style="display:none;">
                <label style="font-size:0.92rem; color:#059669;">Tap Available Player:</label>
                <div class="chip-grid" id="mgmt-quick-chips"></div>
            </div>
            <div class="form-group" style="margin-bottom:0;">
                <label>Or Type Player Name (Auto-suggests saved names)</label>
                <input type="text" id="mgmt-new-name" placeholder="Enter substitute player name" autocomplete="off" oninput="renderNameSuggestions(this.value, 'mgmt-replace-suggestions', (val) => { document.getElementById('mgmt-new-name').value = val; hideSuggestionBox('mgmt-replace-suggestions'); })">
                <div id="mgmt-replace-suggestions" class="suggestion-box"></div>
            </div>
            <button class="btn" onclick="confirmPlayerManagement()">Replace Player ✔</button>
        </div>

        <div id="mgmt-panel-squad" style="display:none; flex-direction:column; gap:10px;">
            <div style="background:#f8fafc; border:1.5px solid var(--border-strong); border-radius:12px; padding:10px 12px; display:flex; justify-content:space-between; align-items:center;">
                <div>
                    <div style="font-size:0.82rem; color:var(--text-muted); font-weight:700;">PLAYERS PER TEAM</div>
                    <div style="font-size:1.1rem; font-weight:800; color:var(--text);" id="mgmt-players-count-label">11 Players</div>
                </div>
                <div class="stepper-box">
                    <button type="button" class="stepper-btn" onclick="adjustMatchPlayersCount(-1)">−</button>
                    <button type="button" class="stepper-btn" onclick="adjustMatchPlayersCount(1)">+</button>
                </div>
            </div>

            <div style="background:#ffffff; border:1.5px solid var(--border-strong); border-radius:12px; padding:10px;">
                <div style="font-weight:800; color:#059669; font-size:0.98rem; margin-bottom:6px;" id="mgmt-sq-t1-title">Team 1</div>
                <div class="chip-grid" id="mgmt-sq-t1-list"></div>
            </div>
            <div style="background:#ffffff; border:1.5px solid var(--border-strong); border-radius:12px; padding:10px;">
                <div style="font-weight:800; color:#15803d; font-size:0.98rem; margin-bottom:6px;" id="mgmt-sq-t2-title">Team 2</div>
                <div class="chip-grid" id="mgmt-sq-t2-list"></div>
            </div>
            <div style="display:flex; gap:6px;">
                <select id="mgmt-sq-add-team" style="width:auto; padding:10px; font-size:0.95rem;">
                    <option value="0">Team 1</option>
                    <option value="1">Team 2</option>
                </select>
                <input type="text" id="mgmt-sq-add-name" placeholder="Add or pick saved player..." autocomplete="off" style="padding:10px; font-size:0.95rem;" oninput="renderNameSuggestions(this.value, 'mgmt-sq-add-suggestions', (val) => { document.getElementById('mgmt-sq-add-name').value = val; hideSuggestionBox('mgmt-sq-add-suggestions'); })">
                <button class="btn" onclick="addMidMatchSquadPlayer()" style="width:auto; padding:0 14px; font-size:0.95rem;">+ Add</button>
            </div>
            <div id="mgmt-sq-add-suggestions" class="suggestion-box"></div>
        </div>

        <button class="btn btn-secondary" onclick="closePlayerManagement()">Close</button>
    </div>
</div>

<!-- SETTINGS MODAL (With Mid-Match Squad Selection & Wide/No-Ball Extra Runs Config) -->
<div class="modal-overlay" id="modal-settings">
    <div class="modal-content" style="gap:12px;">
        <div style="display:flex; justify-content:space-between; align-items:center;">
            <h3 style="margin-bottom:0;">Match Settings ⚙️</h3>
            <button class="icon-btn" onclick="closeSettings()">✕</button>
        </div>
        <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
            <div class="form-group" style="margin-bottom:0;">
                <label>Total Overs</label>
                <input type="number" id="settings-overs" min="1" max="50">
            </div>
            <div class="form-group" style="margin-bottom:0;">
                <label>Total Players</label>
                <input type="number" id="settings-players" min="1" max="15">
            </div>
        </div>

        <div style="background:#fffbeb; border:1.5px solid #fcd34d; border-radius:14px; padding:12px; display:flex; flex-direction:column; gap:10px;">
            <div style="font-size:0.95rem; font-weight:800; color:#92400e;">🟡 Wide & No Ball Extra Runs Rule</div>
            <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
                <div class="form-group" style="margin-bottom:0;">
                    <label style="font-size:0.88rem; color:#78350f;">Wide Extra Runs</label>
                    <select id="settings-wide-runs" style="padding:10px; font-size:1rem;">
                        <option value="0">0 Runs (No Run)</option>
                        <option value="1" selected>1 Run</option>
                        <option value="2">2 Runs</option>
                    </select>
                </div>
                <div class="form-group" style="margin-bottom:0;">
                    <label style="font-size:0.88rem; color:#78350f;">No Ball Penalty</label>
                    <select id="settings-noball-runs" style="padding:10px; font-size:1rem;">
                        <option value="0" selected>0 Runs (Bat Runs Only)</option>
                        <option value="1">1 Run (+ Bat Runs)</option>
                        <option value="2">2 Runs (+ Bat Runs)</option>
                    </select>
                </div>
            </div>
        </div>

        <button type="button" class="btn btn-warning" onclick="openSquadManagerFromSettings()" style="padding:12px; font-size:1.02rem;">👥 Manage / Select Team Squads</button>

        <div class="form-group" style="margin-bottom:0;">
            <label style="display:flex; align-items:center; gap:10px; cursor:pointer;">
                <input type="checkbox" id="settings-last-man" style="width:22px; height:22px; accent-color:var(--accent);">
                Last Man Batting
            </label>
        </div>
        <div class="form-group" style="margin-bottom:0;">
            <label style="display:flex; align-items:center; justify-content:space-between; cursor:pointer; background:#f8fafc; padding:10px 12px; border-radius:12px; border:1.5px solid var(--border-strong);">
                <span style="font-size:0.96rem;">📳 Haptic Vibration (4, 6, Wicket)</span>
                <input type="checkbox" id="settings-vibrate" checked style="width:22px; height:22px; accent-color:var(--accent);">
            </label>
        </div>
        <button class="btn" onclick="saveSettings()">Save Changes</button>
        <button class="btn btn-secondary" onclick="closeSettings()">Cancel</button>
    </div>
</div>

<div class="modal-overlay" id="modal-live-share">
    <div class="modal-content">
        <div style="display:flex; justify-content:space-between; align-items:center;">
            <h3>📡 Share Live Score</h3>
            <button class="icon-btn" onclick="closeLiveShareModal()">✕</button>
        </div>
        <div class="form-group" style="margin-bottom:4px;">
            <label style="display:flex; align-items:center; justify-content:space-between; cursor:pointer; background:#f8fafc; padding:12px 14px; border-radius:12px; border:1.5px solid var(--border-strong);">
                <span>📡 Broadcast Live Score Updates</span>
                <input type="checkbox" id="live-broadcast-toggle" onchange="toggleLiveBroadcast()" style="width:24px; height:24px; accent-color:var(--accent);">
            </label>
        </div>
        <div class="share-code-box">
            <div style="display:flex; justify-content:space-between; align-items:center;">
                <span style="font-size:0.88rem; color:var(--text-muted); font-weight:700;">MATCH CODE</span>
                <span class="viewer-match-code" id="share-match-code">SPL-000</span>
            </div>
            <label style="font-size:0.88rem; color:var(--text-muted);">Viewer Browser Link</label>
            <input type="text" id="share-viewer-url" class="share-link-input" readonly onclick="this.select()">
            <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px; margin-top:4px;">
                <button class="btn" onclick="copyLiveShareLink()" style="padding:11px; font-size:1rem;">📋 Copy Link</button>
                <button class="btn btn-warning" onclick="shareLiveWhatsApp()" style="padding:11px; font-size:1rem;">💬 Share</button>
            </div>
            <div id="share-copy-feedback" style="font-size:0.85rem; color:#059669; font-weight:700; min-height:18px;"></div>
        </div>
        <button class="btn btn-secondary" onclick="closeLiveShareModal()">Done</button>
    </div>
</div>

<div class="modal-overlay" id="modal-confirm" style="z-index: 2500;">
    <div class="modal-content" style="text-align:center; gap:16px;">
        <h3 id="confirm-modal-title" style="color:#d97706;">Confirm Action</h3>
        <p id="confirm-modal-message" style="font-size:1.05rem; color:var(--text); line-height:1.45;"></p>
        <div id="confirm-modal-btns" style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
            <button class="btn btn-danger" id="confirm-modal-yes-btn" style="padding:13px; font-size:1.1rem;">Yes</button>
            <button class="btn btn-secondary" id="confirm-modal-no-btn" style="padding:13px; font-size:1.1rem;">Cancel</button>
        </div>
    </div>
</div>

<div class="modal-overlay" id="modal-delete-password" style="z-index: 2600;">
    <div class="modal-content" style="gap:14px;">
        <div style="display:flex; justify-content:space-between; align-items:center;">
            <h3 id="pw-modal-title" style="margin-bottom:0; color:#be123c;">🔒 Enter App Password</h3>
            <button class="icon-btn" onclick="closeDeletePasswordModal()">✕</button>
        </div>
        <p id="pw-modal-desc" style="font-size:0.95rem; color:var(--text-muted); line-height:1.4;"></p>
        <div class="form-group" style="margin-bottom:0;">
            <label id="pw-modal-label">Password</label>
            <input type="password" id="delete-password-input" placeholder="Enter password" onkeydown="if(event.key==='Enter') submitDeletePasswordModal()">
        </div>
        <div class="form-group" id="pw-modal-confirm-group" style="display:none; margin-bottom:0;">
            <label id="pw-modal-confirm-label">Confirm Password</label>
            <input type="password" id="delete-password-confirm-input" placeholder="Re-enter password" onkeydown="if(event.key==='Enter') submitDeletePasswordModal()">
        </div>
        <div id="pw-modal-error" style="font-size:0.9rem; color:#be123c; font-weight:700; min-height:18px;"></div>
        <div style="display:grid; grid-template-columns:1fr 1fr; gap:10px;">
            <button class="btn btn-danger" id="pw-modal-submit-btn" onclick="submitDeletePasswordModal()" style="padding:12px; font-size:1.05rem;">OK</button>
            <button class="btn btn-secondary" onclick="closeDeletePasswordModal()" style="padding:12px; font-size:1.05rem;">Cancel</button>
        </div>
    </div>
</div>

<div class="modal-overlay" id="modal-bowler-overs">
    <div class="modal-content" style="gap:12px;">
        <div style="display:flex; justify-content:space-between; align-items:center;">
            <div>
                <h3 style="margin-bottom:2px;">⚾ Over-by-Over Log</h3>
                <div id="overlog-innings-subtitle" style="font-size:0.85rem; color:var(--text-muted); font-weight:700;">1st Innings Summary</div>
            </div>
            <button class="icon-btn" onclick="closeBowlerOversModal()">✕</button>
        </div>

        <div class="overlog-tabs">
            <button type="button" class="overlog-tab-btn active" id="overlog-tab-overs" onclick="switchOverLogTab('overs')">📋 Over Wise</button>
            <button type="button" class="overlog-tab-btn" id="overlog-tab-bowlers" onclick="switchOverLogTab('bowlers')">🎯 Bowler Wise</button>
        </div>

        <div id="bowler-overs-content" style="display:flex; flex-direction:column; gap:10px; max-height:60vh; overflow-y:auto; padding-right:2px;"></div>
        <button class="btn" onclick="closeBowlerOversModal()">Close</button>
    </div>
</div>

<script>
    const RUNNING_MATCH_KEY = 'spl_running_match_v1';
    const EXTRAS_RULES_KEY = 'spl_extras_rules_v1';
    let matchInProgress = false;

    function getExtrasRules() {
        try {
            const raw = JSON.parse(localStorage.getItem(EXTRAS_RULES_KEY) || 'null');
            if(raw && typeof raw === 'object') {
                return {
                    wideRuns: (typeof raw.wideRuns === 'number') ? raw.wideRuns : 1,
                    noBallRuns: (typeof raw.noBallRuns === 'number') ? raw.noBallRuns : 0
                };
            }
        } catch(e) {}
        return { wideRuns: 1, noBallRuns: 0 };
    }

    function saveExtrasRules(rules) {
        try { localStorage.setItem(EXTRAS_RULES_KEY, JSON.stringify(rules)); } catch(e) {}
    }

    function hideSuggestionBox(boxId) {
        const el = document.getElementById(boxId);
        if(el) {
            el.innerHTML = '';
            el.style.display = 'none';
        }
    }

    function renderNameSuggestions(query, boxId, onPick, excludeSet = null) {
        const box = document.getElementById(boxId);
        if(!box) return;
        const q = (query || '').trim().toLowerCase();
        const master = getMasterPlayers();
        const matches = master.filter(name => {
            if(excludeSet && excludeSet.has(name.toLowerCase())) return false;
            if(!q) return true;
            return name.toLowerCase().includes(q);
        }).slice(0, 8);

        box.innerHTML = '';
        if(matches.length === 0) {
            box.style.display = 'none';
            return;
        }
        matches.forEach(name => {
            const chip = document.createElement('button');
            chip.type = 'button';
            chip.className = 'suggestion-chip';
            chip.innerText = '💡 ' + name;
            chip.onclick = () => {
                if(typeof onPick === 'function') onPick(name);
            };
            box.appendChild(chip);
        });
        box.style.display = 'flex';
    }

    function onPlayerModalInputChange() {
        const val = document.getElementById('modal-player-name-input').value;
        const inn = match && match.inningsData ? match.inningsData[match.currentInnings - 1] : null;
        const excl = new Set();
        if(inn) {
            if(inn.striker) excl.add(inn.striker.toLowerCase());
            if(inn.nonStriker) excl.add(inn.nonStriker.toLowerCase());
            if(inn.bowler) excl.add(inn.bowler.toLowerCase());
        }
        renderNameSuggestions(val, 'player-modal-suggestions', (pickedName) => {
            document.getElementById('modal-player-name-input').value = pickedName;
            hideSuggestionBox('player-modal-suggestions');
            submitPlayerInput();
        }, excl);
    }

    function selectBattingFirstDirect(teamIdx) {
        const idx = (teamIdx === 1) ? 1 : 0;
        const sel = document.getElementById('batting-first');
        if(sel) sel.value = String(idx);
        const btn0 = document.getElementById('bat-first-btn-0');
        const btn1 = document.getElementById('bat-first-btn-1');
        if(btn0) btn0.classList.toggle('selected', idx === 0);
        if(btn1) btn1.classList.toggle('selected', idx === 1);
    }

    function syncDirectBattingButtonsLabels() {
        const t1 = (document.getElementById('team1-name')?.value || match.teams[0] || 'Team A').trim() || 'Team A';
        const t2 = (document.getElementById('team2-name')?.value || match.teams[1] || 'Team B').trim() || 'Team B';
        const btn0 = document.getElementById('bat-first-btn-0');
        const btn1 = document.getElementById('bat-first-btn-1');
        if(btn0) btn0.innerHTML = `🏏 ${t1}<br><span style="font-size:0.82rem; font-weight:600;">1st Batting</span>`;
        if(btn1) btn1.innerHTML = `🏏 ${t2}<br><span style="font-size:0.82rem; font-weight:600;">1st Batting</span>`;
        const currentVal = parseInt(document.getElementById('batting-first')?.value || '0') || 0;
        selectBattingFirstDirect(currentVal);
    }

    function saveRunningMatchState() {
        if(!matchInProgress || !match || !Array.isArray(match.inningsData) || match.inningsData.length === 0) return;
        try {
            const payload = {
                savedAt: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }),
                match: match,
                preselectedSquad: preselectedSquad
            };
            localStorage.setItem(RUNNING_MATCH_KEY, JSON.stringify(payload));
            renderResumeMatchBanner();
        } catch(e) {}
    }

    function clearRunningMatchState() {
        matchInProgress = false;
        try { localStorage.removeItem(RUNNING_MATCH_KEY); } catch(e) {}
        renderResumeMatchBanner();
    }

    function getSavedRunningMatch() {
        try {
            const raw = localStorage.getItem(RUNNING_MATCH_KEY);
            if(!raw) return null;
            const parsed = JSON.parse(raw);
            if(parsed && parsed.match && Array.isArray(parsed.match.inningsData) && parsed.match.inningsData.length > 0) {
                return parsed;
            }
        } catch(e) {}
        return null;
    }

    function renderResumeMatchBanner() {
        const banner = document.getElementById('resume-match-banner');
        if(!banner) return;
        const saved = getSavedRunningMatch();
        if(!saved) {
            banner.style.display = 'none';
            return;
        }
        const m = saved.match;
        const innIdx = Math.min(Math.max((m.currentInnings || 1) - 1, 0), m.inningsData.length - 1);
        const inn = m.inningsData[innIdx];
        const ovFmt = (Math.floor((inn.balls || 0) / 6) + ((inn.balls || 0) % 6) / 10).toFixed(1);

        banner.style.display = 'flex';
        document.getElementById('resume-match-meta').innerText = `Inn ${m.currentInnings || 1} • ${saved.savedAt || ''}`;
        document.getElementById('resume-match-title').innerText = `${m.teams[0]} vs ${m.teams[1]}`;
        document.getElementById('resume-match-score').innerText = `${inn.batTeam}: ${inn.runs || 0}/${inn.wickets || 0} (${ovFmt} / ${m.totalOvers} Ov)`;
    }

    function resumeRunningMatch() {
        const saved = getSavedRunningMatch();
        if(!saved) return;
        match = saved.match;
        if(Array.isArray(saved.preselectedSquad)) {
            preselectedSquad = saved.preselectedSquad;
        }
        matchInProgress = true;
        showScreen('screen-scoring');
        updateUI();
        const inn = match.inningsData[(match.currentInnings || 1) - 1];
        if(!inn.striker) {
            promptForNextPlayer('striker');
        } else if(!isAloneAtCrease(inn) && !inn.nonStriker) {
            promptForNextPlayer('nonStriker');
        } else if(!inn.bowler) {
            promptForNextPlayer('bowler');
        }
    }

    function discardRunningMatch() {
        openConfirmModal(
            "🗑️ Clear Running Match?",
            "Discard the saved running match? Unfinished match progress will be removed.",
            "Yes, Clear",
            function() { clearRunningMatchState(); }
        );
    }

    function attemptCloseApp() {
        matchInProgress = false;
        try {
            if(window.Android && typeof window.Android.exitApp === 'function') {
                window.Android.exitApp();
                return;
            }
            if(window.Android && typeof window.Android.closeApp === 'function') {
                window.Android.closeApp();
                return;
            }
            if(window.AppInterface && typeof window.AppInterface.exitApp === 'function') {
                window.AppInterface.exitApp();
                return;
            }
            if(navigator && navigator.app && typeof navigator.app.exitApp === 'function') {
                navigator.app.exitApp();
                return;
            }
        } catch(e) {}

        try { window.open('', '_self'); } catch(e) {}
        try { window.close(); } catch(e) {}

        setTimeout(() => {
            if(!document.hidden) {
                openInfoModal(
                    "ℹ️ Browser Tab Restriction",
                    "Due to mobile browser security restrictions, a script cannot close this tab automatically. Please use your browser's Close (✕) or Back button to exit."
                );
            }
        }, 120);
    }

    let handlingPopState = false;
    let screenNavStack = ['screen-teams'];
    let openedScorecardFromHistory = false;

    function pushNavHistoryState(screenId) {
        if(handlingPopState) return;
        if(screenNavStack[screenNavStack.length - 1] !== screenId) {
            screenNavStack.push(screenId);
        }
        try {
            window.history.pushState({ splScreen: screenId, stackLen: screenNavStack.length, ts: Date.now() }, '', window.location.href);
        } catch(e) {}
    }

    function popPreviousScreenFromStack(fallbackScreen) {
        if(screenNavStack.length > 1) {
            screenNavStack.pop();
            return screenNavStack[screenNavStack.length - 1] || fallbackScreen || 'screen-teams';
        }
        return fallbackScreen || 'screen-teams';
    }

    function getActiveOverlayModal() {
        const modalIds = [
            'modal-confirm',
            'modal-rename-player',
            'modal-delete-password',
            'modal-data-sync',
            'modal-innings-break',
            'modal-player-input',
            'modal-noball',
            'modal-wicket',
            'modal-management',
            'modal-settings',
            'modal-live-share',
            'modal-bowler-overs',
            'modal-roster',
            'modal-teams',
            'modal-history'
        ];
        for(const id of modalIds) {
            const el = document.getElementById(id);
            if(el && window.getComputedStyle(el).display !== 'none') {
                return id;
            }
        }
        return null;
    }

    function closeModalById(id) {
        if(id === 'modal-confirm') closeConfirmModal();
        else if(id === 'modal-rename-player') closeRenamePlayerModal();
        else if(id === 'modal-delete-password') closeDeletePasswordModal();
        else if(id === 'modal-data-sync') closeDataSyncModal();
        else if(id === 'modal-innings-break') document.getElementById('modal-innings-break').style.display = 'none';
        else if(id === 'modal-player-input') {
            pendingPlayerRole = null;
            hideSuggestionBox('player-modal-suggestions');
            document.getElementById('modal-player-input').style.display = 'none';
        }
        else if(id === 'modal-noball') closeNoBallModal();
        else if(id === 'modal-wicket') closeWicketModal();
        else if(id === 'modal-management') closePlayerManagement();
        else if(id === 'modal-settings') closeSettings();
        else if(id === 'modal-live-share') closeLiveShareModal();
        else if(id === 'modal-bowler-overs') closeBowlerOversModal();
        else if(id === 'modal-roster') closeRosterManager();
        else if(id === 'modal-teams') closeSavedTeamsModal();
        else if(id === 'modal-history') closeHistory();
    }

    function handleBackNavigationRequest(fromPopState = false) {
        const activeModal = getActiveOverlayModal();
        if(activeModal) {
            if(activeModal === 'modal-innings-break') {
                if(fromPopState) pushNavHistoryState('screen-scoring');
                return;
            }
            closeModalById(activeModal);
            if(fromPopState) pushNavHistoryState(document.querySelector('.screen.active')?.id || 'screen-teams');
            return;
        }

        const activeScreen = document.querySelector('.screen.active')?.id || 'screen-teams';

        if(activeScreen === 'screen-career') {
            goBackFromCareer();
            return;
        }

        if(activeScreen === 'screen-scorecard') {
            goBackFromScorecard();
            return;
        }

        if(activeScreen === 'screen-config' || activeScreen === 'screen-squads' || activeScreen === 'screen-live-viewer') {
            let prev = popPreviousScreenFromStack('screen-teams');
            let wasPop = handlingPopState;
            handlingPopState = true;
            showScreen(prev);
            handlingPopState = wasPop;
            return;
        }

        if(activeScreen === 'screen-result') {
            finishAndGoHome();
            if(fromPopState) pushNavHistoryState('screen-teams');
            return;
        }

        if(activeScreen === 'screen-scoring') {
            if(fromPopState) pushNavHistoryState('screen-scoring');
            openConfirmModal(
                "⬅ Leave Live Scoring?",
                "Leave live scoring now? Unsaved live score is auto-saved so you can resume anytime.",
                "Yes, Go Home",
                function() {
                    saveRunningMatchState();
                    showScreen('screen-teams');
                }
            );
            return;
        }

        if(activeScreen === 'screen-teams') {
            if(fromPopState) pushNavHistoryState('screen-teams');
            openConfirmModal(
                "🚪 Exit App?",
                "Do you want to exit Sunday Premier League?",
                "Yes, Exit",
                attemptCloseApp
            );
        }
    }

    window.addEventListener('popstate', function() {
        handlingPopState = true;
        handleBackNavigationRequest(true);
        handlingPopState = false;
    });

    document.addEventListener('visibilitychange', function() {
        if(document.hidden && matchInProgress) saveRunningMatchState();
    });

    window.addEventListener('pagehide', function() {
        if(matchInProgress) saveRunningMatchState();
    });

    function getMasterTeams() {
        try { return JSON.parse(localStorage.getItem('spl_master_teams') || '[]'); } catch(e) { return []; }
    }

    function saveMasterTeams(list) {
        try { localStorage.setItem('spl_master_teams', JSON.stringify(list)); } catch(e) {}
        renderSavedTeamsUI();
    }

    function ensureInMasterTeams(name) {
        if(!name) return;
        let clean = name.trim();
        if(!clean || clean === "Team A" || clean === "Team B") return;
        let list = getMasterTeams();
        if(!list.some(t => t.toLowerCase() === clean.toLowerCase())) {
            list.push(clean);
            saveMasterTeams(list);
        }
    }

    function autoPopulateSavedTeams() {
        let list = getMasterTeams();
        let t1Input = document.getElementById('team1-name');
        let t2Input = document.getElementById('team2-name');
        if(!t1Input || !t2Input) return;

        let t1Val = t1Input.value.trim();
        let t2Val = t2Input.value.trim();

        if(list.length >= 1 && (!t1Val || t1Val === "Team A")) {
            t1Input.value = list[0];
            t1Val = list[0];
        }
        if(list.length >= 2 && (!t2Val || t2Val === "Team B" || t2Val.toLowerCase() === t1Val.toLowerCase())) {
            let secondTeam = list.find(t => t.toLowerCase() !== t1Val.toLowerCase());
            if(secondTeam) t2Input.value = secondTeam;
        }
    }

    function renderSavedTeamsUI() {
        let list = getMasterTeams();
        let countEl = document.getElementById('saved-teams-count');
        let modalCountEl = document.getElementById('modal-teams-count');
        if(countEl) countEl.innerText = list.length;
        if(modalCountEl) modalCountEl.innerText = list.length;

        let t1Chips = document.getElementById('team1-quick-chips');
        let t2Chips = document.getElementById('team2-quick-chips');
        let t1Input = document.getElementById('team1-name');
        let t2Input = document.getElementById('team2-name');
        if(t1Chips && t2Chips && t1Input && t2Input) {
            let currentT1 = t1Input.value.trim().toLowerCase();
            let currentT2 = t2Input.value.trim().toLowerCase();

            t1Chips.innerHTML = '';
            t2Chips.innerHTML = '';
            list.forEach(teamName => {
                let lowerName = teamName.toLowerCase();
                if(lowerName !== currentT1 && lowerName !== currentT2) {
                    let c1 = document.createElement('button');
                    c1.type = 'button';
                    c1.className = 'team-chip';
                    c1.innerText = teamName;
                    c1.onclick = () => { t1Input.value = teamName; renderSavedTeamsUI(); };
                    t1Chips.appendChild(c1);

                    let c2 = document.createElement('button');
                    c2.type = 'button';
                    c2.className = 'team-chip';
                    c2.innerText = teamName;
                    c2.onclick = () => { t2Input.value = teamName; renderSavedTeamsUI(); };
                    t2Chips.appendChild(c2);
                }
            });
        }

        let modalList = document.getElementById('master-teams-list');
        if(modalList) {
            modalList.innerHTML = '';
            if(list.length === 0) {
                modalList.innerHTML = '<span style="color:var(--text-muted); font-size:0.95rem;">No saved teams yet.</span>';
            } else {
                list.forEach((t, idx) => {
                    let tag = document.createElement('div');
                    tag.className = 'roster-tag';
                    tag.innerHTML = `<span>${t}</span><button class="roster-del" onclick="removeMasterTeam(${idx})" title="Delete">✕</button>`;
                    modalList.appendChild(tag);
                });
            }
        }
    }

    function openSavedTeamsModal() {
        renderSavedTeamsUI();
        document.getElementById('modal-teams').style.display = 'flex';
    }

    function closeSavedTeamsModal() {
        document.getElementById('modal-teams').style.display = 'none';
    }

    function addMasterTeam() {
        let inp = document.getElementById('new-master-team-input');
        let name = inp.value.trim();
        if(!name) return;
        let list = getMasterTeams();
        if(!list.some(t => t.toLowerCase() === name.toLowerCase())) {
            list.push(name);
            saveMasterTeams(list);
        }
        inp.value = "";
        autoPopulateSavedTeams();
        renderSavedTeamsUI();
    }

    function removeMasterTeam(idx) {
        let list = getMasterTeams();
        list.splice(idx, 1);
        saveMasterTeams(list);
        renderSavedTeamsUI();
    }

    function getMasterPlayers() {
        try {
            const raw = JSON.parse(localStorage.getItem('spl_master_players') || '[]');
            if(!Array.isArray(raw)) return [];
            const seen = new Set();
            const cleanList = [];
            raw.forEach(p => {
                if(typeof p !== 'string') return;
                const clean = p.trim();
                if(!clean) return;
                const low = clean.toLowerCase();
                if(!seen.has(low)) {
                    seen.add(low);
                    cleanList.push(clean);
                }
            });
            return cleanList;
        } catch(e) { return []; }
    }

    function saveMasterPlayers(list) {
        const cleanList = [];
        const seen = new Set();
        (list || []).forEach(p => {
            if(typeof p !== 'string') return;
            const clean = p.trim();
            if(!clean) return;
            const low = clean.toLowerCase();
            if(!seen.has(low)) {
                seen.add(low);
                cleanList.push(clean);
            }
        });
        try { localStorage.setItem('spl_master_players', JSON.stringify(cleanList)); } catch(e) {}
        updateRosterCountUI();
    }

    function ensureInMasterPlayers(name) {
        if(!name) return;
        const clean = name.trim();
        if(!clean) return;
        let list = getMasterPlayers();
        if(!list.some(p => p.toLowe
