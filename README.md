<!DOCTYPE html>
<html lang="vi" data-theme="light">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <title>Franz Clone | Messaging Hub</title>
    <style>
        :root {
            --bg: #f4f5f7;
            --card: #fff;
            --rail: #171b25;
            --text: #1a1d24;
            --muted: #667085;
            --line: #e1e5ed;
            --brand: #4b6bfb;
            --soft: #edf0ff;
            --in: #eef0f5
        }

        html[data-theme=dark] {
            --bg: #14161c;
            --card: #1b1e26;
            --text: #e8ebf2;
            --muted: #a0aabd;
            --line: #333846;
            --soft: #252d47;
            --in: #303542
        }

        * {
            box-sizing: border-box
        }

        body {
            margin: 0;
            font: 13px 'Segoe UI', Arial, sans-serif;
            background: var(--bg);
            color: var(--text)
        }

        button,
        input,
        textarea,
        select {
            font: inherit
        }

        button {
            cursor: pointer;
            border: 0;
            background: none;
            color: inherit
        }

        button:focus-visible,
        input:focus-visible,
        textarea:focus-visible {
            outline: 2px solid var(--brand)
        }

        .app {
            height: 100dvh;
            display: grid;
            grid-template-rows: 52px minmax(0, 1fr) 30px
        }

        .top,
        .bottom {
            background: var(--rail);
            color: #e9edf6;
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 0 12px
        }

        .top b {
            font-size: 15px
        }

        .top input {
            background: #292e3a;
            color: white;
            border: 1px solid #40485b;
            border-radius: 9px;
            padding: 9px;
            flex: 1;
            max-width: 470px
        }

        .top .end,
        .bottom .end {
            margin-left: auto;
            display: flex;
            gap: 8px
        }

        .top button,
        .bottom button {
            color: #d5dceb
        }

        .shell {
            display: flex;
            min-width: 0;
            min-height: 0
        }

        .rail {
            background: var(--rail);
            width: 72px;
            flex: none;
            padding: 10px;
            overflow: auto;
            display: flex;
            flex-direction: column;
            gap: 9px
        }

        .ws {
            height: 48px;
            width: 48px;
            border-radius: 13px;
            color: white;
            font-weight: bold;
            position: relative;
            flex: none
        }

        .ws.active {
            outline: 2px solid white;
            outline-offset: 2px
        }

        .badge {
            position: absolute;
            right: -5px;
            top: -5px;
            background: #ef476f;
            border-radius: 12px;
            font-size: 10px;
            padding: 2px 5px
        }

        .side {
            width: 260px;
            flex: none;
            display: flex;
            flex-direction: column;
            background: var(--card);
            border-right: 1px solid var(--line);
            min-height: 0
        }

        .side.hide {
            display: none
        }

        .sidehead {
            padding: 14px;
            border-bottom: 1px solid var(--line)
        }

        .sidehead h3 {
            margin: 0 0 10px
        }

        .sidehead input {
            width: 100%;
            padding: 8px;
            border: 1px solid var(--line);
            border-radius: 8px;
            background: var(--bg);
            color: var(--text)
        }

        .convs {
            overflow: auto;
            flex: 1;
            padding: 7px
        }

        .conv {
            width: 100%;
            display: flex;
            gap: 10px;
            align-items: center;
            text-align: left;
            padding: 9px;
            border-radius: 10px
        }

        .conv.active {
            background: var(--soft)
        }

        .conv:hover {
            background: var(--bg)
        }

        .av {
            display: grid;
            place-items: center;
            flex: none;
            width: 38px;
            height: 38px;
            border-radius: 11px;
            color: white;
            font-weight: 700
        }

        .conv .meta {
            min-width: 0;
            flex: 1
        }

        .conv .meta b,
        .conv .meta small {
            display: block;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap
        }

        .conv small {
            color: var(--muted);
            margin-top: 4px
        }

        .sidefoot {
            border-top: 1px solid var(--line);
            padding: 12px;
            color: var(--muted)
        }

        .main {
            display: flex;
            flex: 1;
            min-width: 0
        }

        .pane {
            display: flex;
            flex: 1;
            min-width: 0;
            flex-direction: column;
            background: var(--card);
            border-right: 1px solid var(--line)
        }

        .chathead {
            padding: 12px;
            display: flex;
            align-items: center;
            gap: 10px;
            border-bottom: 1px solid var(--line);
            min-height: 60px
        }

        .chathead small {
            color: var(--muted)
        }

        .chathead button {
            margin-left: auto
        }

        .thread {
            flex: 1;
            min-height: 0;
            overflow: auto;
            padding: 16px;
            display: flex;
            flex-direction: column;
            gap: 12px
        }

        .bubble {
            background: var(--in);
            border-radius: 12px;
            padding: 10px 12px;
            max-width: 78%;
            align-self: flex-start;
            line-height: 1.5;
            white-space: pre-wrap;
            overflow-wrap: anywhere
        }

        .bubble.me {
            align-self: flex-end;
            background: var(--brand);
            color: white
        }

        .bubble small {
            display: block;
            font-size: 10px;
            opacity: .7;
            text-align: right
        }

        .composer {
            display: flex;
            gap: 8px;
            padding: 12px;
            border-top: 1px solid var(--line)
        }

        textarea {
            background: var(--bg);
            border: 1px solid var(--line);
            border-radius: 9px;
            color: var(--text);
            padding: 10px;
            resize: none
        }

        .composer textarea {
            flex: 1;
            height: 40px;
            min-width: 0
        }

        .primary {
            background: var(--brand);
            color: white;
            border-radius: 9px;
            padding: 10px 14px
        }

        .right {
            width: 340px;
            flex: none;
            background: var(--card);
            border-left: 1px solid var(--line);
            display: flex;
            flex-direction: column;
            min-height: 0
        }

        .right.hide {
            display: none
        }

        .righthead {
            height: 46px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 12px;
            border-bottom: 1px solid var(--line);
            font-weight: 600
        }

        .tabs,
        .subtabs {
            display: flex;
            border-bottom: 1px solid var(--line);
            padding: 7px 8px 0;
            gap: 3px
        }

        .tabs button,
        .subtabs button {
            flex: 1;
            font-size: 12px;
            padding: 9px 3px;
            border-bottom: 2px solid transparent;
            white-space: nowrap
        }

        .tabs button.active,
        .subtabs button.active {
            border-color: var(--brand);
            color: var(--brand);
            font-weight: 700
        }

        .rightbody {
            flex: 1;
            min-height: 0;
            display: flex;
            flex-direction: column
        }

        .section {
            display: none;
            flex: 1;
            min-height: 0
        }

        .section.active {
            display: flex;
            flex-direction: column
        }

        .info-scroll {
            overflow: auto;
            flex: 1;
            padding: 12px
        }

        .hero {
            text-align: center;
            padding: 8px 0 16px
        }

        .hero .av {
            width: 68px;
            height: 68px;
            margin: 0 auto 9px;
            font-size: 22px;
            border-radius: 20px
        }

        .hero h3 {
            margin: 5px
        }

        .hero small {
            color: var(--muted)
        }

        .info-row {
            display: flex;
            gap: 8px;
            border-top: 1px solid var(--line);
            padding: 10px 0;
            overflow-wrap: anywhere
        }

        .info-row label {
            width: 90px;
            flex: none;
            color: var(--muted)
        }

        .actions {
            display: grid;
            gap: 6px;
            margin: 12px 0
        }

        .action {
            border: 1px solid var(--line);
            padding: 9px;
            border-radius: 8px;
            text-align: left
        }

        .action:hover {
            border-color: var(--brand)
        }

        .subcontent {
            padding: 10px 0
        }

        .empty {
            color: var(--muted);
            text-align: center;
            padding: 18px
        }

        .member {
            display: flex;
            gap: 7px;
            align-items: center;
            border-bottom: 1px solid var(--line);
            padding: 8px 0
        }

        .member .av {
            width: 31px;
            height: 31px;
            border-radius: 50%;
            font-size: 11px
        }

        .member .who {
            flex: 1;
            min-width: 0
        }

        .member .who b,
        .member .who small {
            display: block;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap
        }

        .member .who small {
            color: var(--muted);
            font-size: 11px
        }

        .member button {
            border: 1px solid var(--line);
            padding: 5px;
            border-radius: 6px;
            font-size: 11px
        }

        .member button:hover {
            background: var(--soft)
        }

        .addmember {
            border: 1px dashed var(--brand);
            color: var(--brand);
            border-radius: 8px;
            padding: 9px;
            width: 100%;
            margin-bottom: 8px
        }

        .ai {
            padding: 10px 12px;
            overflow: hidden
        }

        .ai-status {
            background: var(--bg);
            border: 1px solid var(--line);
            padding: 9px;
            border-radius: 8px;
            flex: none
        }

        .ai-chat {
            flex: 1;
            min-height: 0;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 8px;
            padding: 10px 0
        }

        .ai-msg {
            background: var(--in);
            border-radius: 10px;
            padding: 9px 10px;
            max-width: 90%;
            line-height: 1.5;
            white-space: pre-wrap;
            overflow-wrap: anywhere
        }

        .ai-msg.me {
            align-self: flex-end;
            background: var(--brand);
            color: white
        }

        .ai-quick {
            display: flex;
            gap: 4px;
            flex-wrap: wrap;
            padding-bottom: 8px;
            flex: none
        }

        .ai-quick button {
            border: 1px solid var(--line);
            border-radius: 15px;
            padding: 5px 7px;
            font-size: 11px
        }

        .ai-form {
            display: flex;
            align-items: flex-end;
            gap: 7px;
            flex: none
        }

        .ai-form textarea {
            height: 180px;
            min-height: 180px;
            max-height: 180px;
            flex: 1;
            min-width: 0;
            overflow-y: auto
        }

        .ai-form button {
            height: 38px
        }

        .ai-config {
            border: 1px solid var(--line);
            border-radius: 9px;
            margin-top: 8px;
            flex: none;
            max-height: 38px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: max-height .2s
        }

        .ai-config.open {
            max-height: 60%
        }

        .config-toggle {
            background: var(--bg);
            padding: 11px;
            text-align: left;
            flex: none;
            font-weight: 600
        }

        .config-body {
            padding: 10px;
            overflow-y: auto;
            display: none
        }

        .ai-config.open .config-body {
            display: block
        }

        .config-body label {
            display: block;
            margin: 8px 0 4px;
            color: var(--muted)
        }

        .config-body input,
        .config-body select {
            width: 100%;
            padding: 8px;
            border: 1px solid var(--line);
            border-radius: 7px;
            background: var(--bg);
            color: var(--text)
        }

        .config-actions {
            display: flex;
            gap: 5px;
            margin-top: 10px
        }

        .config-actions button {
            border: 1px solid var(--line);
            border-radius: 7px;
            padding: 7px;
            flex: 1
        }

        .notice {
            font-size: 11px;
            color: var(--muted);
            line-height: 1.4
        }

        .modalbg {
            position: fixed;
            inset: 0;
            background: #0008;
            display: none;
            align-items: center;
            justify-content: center;
            padding: 16px;
            z-index: 5
        }

        .modalbg.show {
            display: flex
        }

        .modal {
            background: var(--card);
            padding: 20px;
            border-radius: 14px;
            max-width: 450px;
            width: 100%;
            max-height: 80vh;
            overflow: auto
        }

        .modalhead {
            display: flex;
            justify-content: space-between
        }

        .services {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
            margin-top: 15px
        }

        .services button {
            border: 1px solid var(--line);
            border-radius: 8px;
            padding: 12px;
            text-align: left
        }

        .services button.selected {
            border-color: var(--brand);
            background: var(--soft)
        }

        .bottom {
            font-size: 11px
        }

        .hide {
            display: none !important
        }

        @media(max-width:1000px) {
            .side {
                width: 220px
            }

            .right {
                width: 310px
            }
        }

        @media(max-width:760px) {
            .side {
                position: absolute;
                top: 52px;
                bottom: 30px;
                left: 60px;
                z-index: 2;
                box-shadow: 0 8px 25px #0002
            }

            .rail {
                width: 60px;
                padding: 7px
            }

            .ws {
                width: 45px;
                height: 45px
            }

            .right {
                position: absolute;
                right: 0;
                top: 52px;
                bottom: 30px;
                z-index: 3;
                box-shadow: 0 8px 25px #0002;
                width: min(340px, calc(100vw - 60px))
            }

            .top b {
                display: none
            }
        }
    </style>
    <style id="layout-upgrade-v3">
        html,
        body {
            width: 100%;
            height: 100%;
            max-width: 100%;
            max-height: 100%;
            overflow: hidden !important;
            overscroll-behavior: none
        }

        .app {
            width: 100%;
            height: 100vh;
            height: 100dvh;
            max-height: 100dvh;
            overflow: hidden;
            min-width: 0
        }

        .shell,
        .main,
        .pane,
        .right,
        .rightbody,
        .section,
        .side {
            min-width: 0;
            min-height: 0;
            max-height: 100%;
            overflow: hidden
        }

        .top,
        .bottom {
            min-width: 0;
            overflow: hidden
        }

        .top input {
            min-width: 40px
        }

        .top .end {
            flex-shrink: 0
        }

        .rail {
            overflow-x: hidden;
            overflow-y: auto;
            transition: width .18s ease;
            align-items: center;
            scrollbar-width: none
        }

        .rail::-webkit-scrollbar {
            width: 0;
            height: 0
        }

        .rail.expanded {
            width: 188px;
            align-items: stretch;
            padding: 10px 9px
        }

        .rail.expanded .ws {
            width: 100%;
            height: 44px;
            display: flex;
            align-items: center;
            gap: 11px;
            padding: 0 11px;
            text-align: left;
            white-space: nowrap
        }

        .rail .ws-label {
            display: none;
            overflow: hidden;
            text-overflow: ellipsis;
            font-size: 12.5px;
            font-weight: 600
        }

        .rail.expanded .ws-label {
            display: inline
        }

        .rail.expanded .ws-icon {
            width: 25px;
            height: 25px;
            display: grid;
            place-items: center;
            flex: none;
            border-radius: 7px;
            background: rgba(255, 255, 255, .16)
        }

        .rail .ws-icon {
            display: grid;
            place-items: center;
            width: 100%;
            height: 100%
        }

        .rail.expanded .rail-expand {
            width: 100%;
            justify-content: flex-start;
            padding: 0 12px
        }

        .rail-expand {
            height: 34px;
            width: 46px;
            flex: none;
            display: flex;
            justify-content: center;
            align-items: center;
            border: 1px solid #454d60;
            border-radius: 9px;
            color: #e6eaf5;
            margin-bottom: 5px
        }

        .rail-expand:hover {
            background: #303748
        }

        .thread,
        .ai-chat,
        .convs,
        .info-scroll,
        .config-body {
            scrollbar-width: none;
            overscroll-behavior: contain
        }

        .thread::-webkit-scrollbar,
        .ai-chat::-webkit-scrollbar,
        .convs::-webkit-scrollbar,
        .info-scroll::-webkit-scrollbar,
        .config-body::-webkit-scrollbar {
            width: 0;
            height: 0
        }

        .thread:hover,
        .thread:focus-within,
        .ai-chat:hover,
        .ai-chat:focus-within,
        .convs:hover,
        .info-scroll:hover,
        .config-body:hover {
            scrollbar-width: thin;
            scrollbar-color: #9ba6ba transparent
        }

        .thread:hover::-webkit-scrollbar,
        .ai-chat:hover::-webkit-scrollbar,
        .convs:hover::-webkit-scrollbar,
        .info-scroll:hover::-webkit-scrollbar,
        .config-body:hover::-webkit-scrollbar {
            width: 5px
        }

        .thread:hover::-webkit-scrollbar-thumb,
        .ai-chat:hover::-webkit-scrollbar-thumb,
        .convs:hover::-webkit-scrollbar-thumb,
        .info-scroll:hover::-webkit-scrollbar-thumb,
        .config-body:hover::-webkit-scrollbar-thumb {
            background: #9ba6ba;
            border-radius: 8px
        }

        .ai-form {
            position: relative;
            display: block;
            padding: 0;
            min-height: 180px
        }

        .ai-form textarea {
            display: block;
            width: 100%;
            height: 180px !important;
            min-height: 180px;
            max-height: 180px;
            padding: 12px 50px 12px 12px;
            overflow-y: auto;
            scrollbar-width: none
        }

        .ai-form button {
            position: absolute;
            right: 10px;
            bottom: 10px;
            width: 34px;
            height: 34px;
            padding: 0;
            display: grid;
            place-items: center;
            border-radius: 9px
        }

        .ai-form button:disabled {
            opacity: .38;
            cursor: not-allowed;
            filter: grayscale(.6)
        }

        .ai-form button:not(:disabled) {
            opacity: 1;
            cursor: pointer
        }

        @media(max-width:760px) {
            .rail.expanded {
                width: 170px
            }

            .side {
                left: 60px
            }

            .rail.expanded~.side:not(.hide) {
                left: 170px
            }

            .top .end {
                gap: 2px
            }

            .top .end button {
                font-size: 11px
            }
        }
    </style>
</head>

<body>
    <div class="app">
        <header class="top"><b>🟦 Franz Clone</b><button id="sideToggle" title="Toggle sidebar">☰</button><input
                id="globalSearch" placeholder="Search workspaces and messages…"><span class="end"><button
                    id="themeToggle">☾ Theme</button><button id="settingsBtn">⚙ Settings</button><button
                    id="panelToggle">▣ Info / AI</button></span></header>
        <div class="shell">
            <nav class="rail" id="rail"></nav>
            <aside class="side" id="side">
                <div class="sidehead">
                    <h3 id="sideTitle">Conversations</h3><input id="convFilter" placeholder="Filter conversations…">
                </div>
                <div class="convs" id="convs"></div>
                <div class="sidefoot">👤 An Nguyen <button id="newConv" style="float:right">+ New</button></div>
            </aside>
            <main class="main" id="main"></main>
            <aside class="right" id="right">
                <div class="righthead"><span id="rightTitle">Chat info</span><button id="rightClose">✕</button></div>
                <div class="tabs"><button class="active" data-tab="info">Chat info</button><button data-tab="ai">✦ AI
                        assistant</button></div>
                <div class="rightbody">
                    <section class="section active" id="info">
                        <div class="info-scroll">
                            <div class="hero"><span class="av" id="profileAv">?</span>
                                <h3 id="profileName">No conversation</h3><small id="profileStatus">Select a chat</small>
                            </div>
                            <div id="profileRows"></div>
                            <div class="actions"><button class="action" id="askAi">✦ Ask AI about this
                                    chat</button><button class="action" id="mute">🔕 Mute notifications</button><button
                                    class="action" id="block">🚫 Block user</button><button class="action" id="clear">🗑
                                    Clear conversation</button></div>
                            <div class="subtabs" id="subtabs"><button class="active" data-sub="images">📷
                                    Images</button><button data-sub="links">🔗 Links</button><button data-sub="files">📁
                                    Files</button><button data-sub="members" id="membersTab">👥 Members</button></div>
                            <div class="subcontent" id="subcontent"></div>
                        </div>
                    </section>
                    <section class="section ai" id="ai">
                        <div class="ai-status" id="aiStatus">⚪ No API key set · offline demo</div>
                        <div class="ai-chat" id="aiChat"></div>
                        <div class="ai-quick"><button data-ask="Summarize this conversation">Summarize</button><button
                                data-ask="List action items">Action items</button><button
                                data-ask="Translate the latest message">Translate</button><button
                                data-ask="Find contacts and links">Find contacts</button></div>
                        <form class="ai-form" id="aiForm"><textarea id="aiInput"
                                placeholder="Ask about this conversation…"></textarea><button class="primary"
                                title="Send">➤</button></form>
                        <div class="ai-config" id="aiConfig"><button class="config-toggle" id="configToggle">⚙ AI
                                connection settings ▴</button>
                            <div class="config-body"><label>Provider</label><select id="provider">
                                    <option value="openai">OpenAI</option>
                                    <option value="claude">Claude (Anthropic)</option>
                                    <option value="gemini">Gemini (Google)</option>
                                    <option value="custom">Custom endpoint</option>
                                </select><label>Model</label><select id="model"></select>
                                <div id="customField" class="hide"><label>Custom endpoint URL</label><input
                                        id="customUrl" type="url"
                                        placeholder="https://api.example.com/v1/chat/completions"></div><label>API
                                    key</label><input id="apiKey" type="password" placeholder="Paste API key">
                                <div class="config-actions"><button id="testAi" type="button">Test</button><button
                                        id="saveAi" type="button">Save</button><button id="clearAi"
                                        type="button">Clear</button></div>
                                <p class="notice" id="configMsg">Key is kept in browser localStorage. Direct API calls
                                    may be restricted by provider CORS rules. Do not use this browser demo for sensitive
                                    production keys.</p>
                            </div>
                        </div>
                    </section>
                </div>
            </aside>
        </div>
        <footer class="bottom"><button id="presence">🟢 Online</button><span id="barService">Zalo</span><span
                id="unread">0 unread</span><span class="end"><button id="split">Split view</button><button
                    id="shortcuts">Shortcuts</button></span></footer>
    </div>
    <div class="modalbg" id="modalbg">
        <div class="modal">
            <div class="modalhead">
                <h3 id="modalTitle">Services</h3><button id="modalClose">✕</button>
            </div>
            <div id="modalContent"></div>
        </div>
    </div>
    <script>
        (() => {'use strict'; const $ = s => document.querySelector(s), $$ = s => [...document.querySelectorAll(s)]; const KEY = 'franz-complete-v2', AIKEY = 'franz-complete-ai-v2'; const SERVICES = [['zalo', 'Zalo', '#0068ff', 'Z'], ['messenger', 'Messenger', '#0084ff', 'M'], ['telegram', 'Telegram', '#2aabee', 'T'], ['whatsapp', 'WhatsApp', '#25d366', 'W'], ['slack', 'Slack', '#611f69', 'S'], ['discord', 'Discord', '#5865f2', 'D'], ['instagram', 'Instagram', '#e1306c', 'I'], ['gmail', 'Gmail', '#ea4335', 'G']]; const seed = {zalo: [['Linh Tran', ['Chào An! Bạn đã xem bản thiết kế mới chưa?', 'Chiều nay họp review 3 giờ nhé?']], ['Team Thiết kế', ['Mình đã push file Figma mới nhất.', 'Nhớ review bản thiết kế nhé.']], ['Huy Pham', ['Đã gửi qua email rồi đó.']]], messenger: [['Mai Le', ['Tối nay đi cà phê không?']], ['Gia đình', ['Cuối tuần về nhà ăn cơm nhé con.']]], telegram: [['Dev Channel', ['Bản build 1.0.0 đã lên staging.', 'Ai test giúp luồng split view với?']], ['Anh Tuan', ['Gửi mình lại tài liệu API nhé.']]], whatsapp: [['Chi Nguyen', ['Mình đã chuyển khoản rồi nha.']], ['Nhóm dự án Franz', ['Mọi người xem mock chat trong workspace nhé.', 'Nhớ test cả dark mode.']]], slack: [['#design-review', ['Đề xuất giảm radius từ 16 xuống 14 cho rail.']], ['Duy Bui', ['Standup 9h30 sáng mai nhé.']]], discord: [['web-devs', ['Ai gặp lỗi hydration thì báo mình.']]], instagram: [['Bao Anh', ['Story mới của bạn đẹp đó!']]], gmail: [['Inbox', ['Báo cáo tuần đã được gửi tới hộp thư của bạn.']]]}; const groupNames = /^(team\b|nhóm\b|gia đình\b|#|.*\b(group|channel|team|nhóm|dự án)\b)/i; const fresh = () => ({theme: 'light', enabled: ['zalo', 'messenger', 'telegram', 'whatsapp', 'slack', 'discord'], active: 'zalo', selected: {}, split: false, panel: true, side: true, sub: 'images', tab: 'info', presence: 'Online', threads: Object.fromEntries(Object.entries(seed).map(([id, arr]) => [id, arr.map(([name, texts], i) => ({id: id + i, name, isGroup: groupNames.test(name), messages: texts.map((text, j) => ({me: false, text, time: '09:' + String(12 + j).padStart(2, '0')})), unread: i === 0 ? 2 : 0, members: groupNames.test(name) ? [{id: 'self', name: 'An Nguyen', role: 'You', blocked: false}, {id: 'admin', name: 'Group Admin', role: 'Admin', blocked: false}, {id: 'm1', name: 'Member 1', role: 'Member', blocked: false}, {id: 'm2', name: 'Member 2', role: 'Member', blocked: false}] : [], flags: {}}))]))}); let state; try {state = JSON.parse(localStorage.getItem(KEY)) || fresh()} catch (e) {state = fresh()} let ai; try {ai = JSON.parse(localStorage.getItem(AIKEY)) || {provider: 'openai', model: 'gpt-4o-mini', key: '', url: '', history: []}} catch (e) {ai = {provider: 'openai', model: 'gpt-4o-mini', key: '', url: '', history: []}} const save = () => localStorage.setItem(KEY, JSON.stringify(state)), saveAi = () => localStorage.setItem(AIKEY, JSON.stringify(ai)); const service = id => SERVICES.find(s => s[0] === id) || SERVICES[0], initial = n => n.split(/\s+/).map(x => x[0] || '').slice(0, 2).join('').toUpperCase(), color = n => ['#4b6bfb', '#14a38b', '#7a5cf0', '#f2a33c', '#e1306c'][[...n].reduce((a, c) => a + c.charCodeAt(0), 0) % 5], time = () => new Date().toLocaleTimeString('vi-VN', {hour: '2-digit', minute: '2-digit'}), el = (tag, cls, text) => {let x = document.createElement(tag); if (cls) x.className = cls; if (text !== undefined) x.textContent = text; return x}, current = (sid = state.active) => {const list = state.threads[sid] || []; return list.find(t => t.id === state.selected[sid]) || list[0] || null}, isGroup = t => !!t && (t.isGroup === true || groupNames.test(t.name)); function ensure() {for (const id of state.enabled) {if (!state.threads[id]) state.threads[id] = []; if (!state.selected[id] && state.threads[id][0]) state.selected[id] = state.threads[id][0].id} if (!state.enabled.includes(state.active)) state.active = state.enabled[0]; document.documentElement.dataset.theme = state.theme || 'light'} function renderRail() {const rail = $('#rail'); rail.replaceChildren(); const expand = el('button', 'rail-expand', rail.classList.contains('expanded') ? '«' : '»'); expand.type = 'button'; expand.title = 'Expand / collapse workspaces'; expand.setAttribute('aria-label', 'Expand or collapse workspace names'); expand.setAttribute('aria-expanded', String(rail.classList.contains('expanded'))); expand.onclick = () => {rail.classList.toggle('expanded'); localStorage.setItem('franz-rail-expanded', String(rail.classList.contains('expanded'))); renderRail()}; rail.append(expand); state.enabled.forEach(id => {const s = service(id), b = el('button', 'ws' + (id === state.active ? ' active' : ''), s[3]); b.style.background = s[2]; b.title = s[1]; const n = (state.threads[id] || []).reduce((a, t) => a + (t.unread || 0), 0); if (n) b.append(el('span', 'badge', n)); b.onclick = () => {state.active = id; save(); render()}; rail.append(b)}); const add = el('button', 'ws', '+'); add.style.border = '1px dashed #596276'; add.title = 'Add workspace'; add.onclick = openServices; rail.append(add); $('#barService').textContent = service(state.active)[1]; $('#unread').textContent = state.enabled.reduce((a, id) => a + (state.threads[id] || []).reduce((b, t) => b + (t.unread || 0), 0), 0) + ' unread'} function renderSidebar() {const side = $('#side'); side.classList.toggle('hide', !state.side); $('#sideTitle').textContent = service(state.active)[1] + ' chats'; const box = $('#convs'), term = $('#convFilter').value.toLowerCase(); box.replaceChildren(); (state.threads[state.active] || []).filter(t => !term || t.name.toLowerCase().includes(term) || t.messages.some(m => m.text.toLowerCase().includes(term))).forEach(t => {const b = el('button', 'conv' + (current()?.id === t.id ? ' active' : '')); const a = el('span', 'av', initial(t.name)); a.style.background = color(t.name); const m = el('span', 'meta'); m.append(el('b', '', t.name), el('small', '', t.messages.at(-1)?.text || 'No messages')); b.append(a, m); if (t.unread) b.append(el('span', 'badge', t.unread)); b.onclick = () => {state.selected[state.active] = t.id; t.unread = 0; save(); render()}; box.append(b)})} function pane(sid) {const t = current(sid), p = el('section', 'pane'); if (!t) {p.append(el('div', 'empty', 'No conversation selected')); return p} const h = el('div', 'chathead'), a = el('span', 'av', initial(t.name)); a.style.background = color(t.name); const title = el('div'); title.append(el('b', '', t.name), el('br'), el('small', '', service(sid)[1] + ' · ' + t.messages.length + ' messages')); const clear = el('button', '', '🗑'); clear.title = 'Clear conversation'; clear.onclick = () => clearThread(t); h.append(a, title, clear); const body = el('div', 'thread'); t.messages.forEach(m => {const b = el('div', 'bubble' + (m.me ? ' me' : ''), m.text); b.append(el('small', '', m.time)); body.append(b)}); const form = el('form', 'composer'), input = el('textarea'); input.placeholder = 'Message ' + t.name + '…'; const send = el('button', 'primary', '➤'); form.append(input, send); form.onsubmit = e => {e.preventDefault(); const text = input.value.trim(); if (!text) return; t.messages.push({me: true, text, time: time()}); save(); render();}; input.onkeydown = e => {if (e.key === 'Enter' && !e.shiftKey) {e.preventDefault(); form.requestSubmit()} }; p.append(h, body, form); requestAnimationFrame(() => body.scrollTop = body.scrollHeight); return p} function renderMain() {const m = $('#main'); m.replaceChildren(pane(state.active)); if (state.split) {const id = state.enabled.find(id => id !== state.active); if (id) m.append(pane(id))} } function clearThread(t) {if (!confirm('Clear all messages in ' + t.name + '?')) return; t.messages = []; save(); render()} function renderInfo() {const t = current(); $('#rightTitle').textContent = t?.name || 'Chat info'; $('#profileName').textContent = t?.name || 'No conversation'; $('#profileStatus').textContent = t ? (isGroup(t) ? 'Group · ' : 'Chat · ') + service(state.active)[1] : 'Select a conversation'; const av = $('#profileAv'); av.textContent = t ? initial(t.name) : '?'; av.style.background = t ? color(t.name) : '#777'; const rows = $('#profileRows'); rows.replaceChildren(); if (t) {const info = [...(isGroup(t) ? [['Members', (t.members || []).length + ' members']] : []), ['Service', service(state.active)[1]], ['Messages', t.messages.length], ['Last message', t.messages.at(-1)?.text || 'No messages']]; info.forEach(([k, v]) => {const r = el('div', 'info-row'); r.append(el('label', '', k), el('span', '', String(v))); rows.append(r)})} $('#membersTab').classList.toggle('hide', !isGroup(t)); if (!isGroup(t) && state.sub === 'members') state.sub = 'images'; $('#mute').textContent = t?.flags?.muted ? '🔔 Unmute notifications' : '🔕 Mute notifications'; $('#block').textContent = t?.flags?.blocked ? '✅ Unblock user' : '🚫 Block user'; $$('[data-sub]').forEach(b => b.classList.toggle('active', b.dataset.sub === state.sub)); renderSub(t)} function renderSub(t) {const box = $('#subcontent'); box.replaceChildren(); if (!t) {box.append(el('p', 'empty', 'No chat selected')); return } if (state.sub === 'members' && isGroup(t)) {const add = el('button', 'addmember', '+ Add member'); add.onclick = () => {const name = prompt('Member name:'); if (!name?.trim()) return; t.members = t.members || []; t.members.push({id: 'm' + Date.now(), name: name.trim(), role: 'Member', blocked: false}); save(); renderInfo()}; box.append(add); (t.members || []).forEach(m => {const row = el('div', 'member'), a = el('span', 'av', initial(m.name)); a.style.background = color(m.name); const who = el('span', 'who'); who.append(el('b', '', m.name), el('small', '', m.role + (m.blocked ? ' · Blocked' : ''))); row.append(a, who); if (m.role !== 'You') {const block = el('button', '', m.blocked ? 'Unblock' : 'Block'); block.onclick = () => {m.blocked = !m.blocked; save(); renderInfo()}; const remove = el('button', '', '✕'); remove.title = 'Remove member'; remove.onclick = () => {if (confirm('Remove ' + m.name + ' from this demo group?')) {t.members = t.members.filter(x => x.id !== m.id); save(); renderInfo()} }; row.append(block, remove)} box.append(row)}); return } const text = t.messages.map(m => m.text).join('\n'); let matches = []; if (state.sub === 'links') matches = [...text.matchAll(/https?:\/\/[^\s<>"']+/g)].map(m => m[0]); else if (state.sub === 'images') matches = [...text.matchAll(/https?:\/\/[^\s<>"']+\.(?:png|jpg|jpeg|gif|webp)(?:\?[^\s]*)?/gi)].map(m => m[0]); else matches = [...text.matchAll(/[\w.-]+\.(?:pdf|docx?|xlsx?|pptx?|zip|csv|txt|json)/gi)].map(m => m[0]); matches = [...new Set(matches)]; if (!matches.length) {box.append(el('p', 'empty', 'No ' + state.sub + ' found in this conversation.')); return } matches.forEach(x => {if (state.sub === 'images') {const img = el('img'); img.src = x; img.alt = 'Shared image'; img.style.cssText = 'max-width:100%;max-height:160px;border-radius:8px;display:block;margin-bottom:8px'; box.append(img)} else if (state.sub === 'links') {const a = el('a', '', x); a.href = x; a.target = '_blank'; a.rel = 'noopener noreferrer'; a.style.cssText = 'display:block;padding:9px;overflow-wrap:anywhere'; box.append(a)} else box.append(el('p', '', x))})} function renderTabs() {$$('[data-tab]').forEach(b => b.classList.toggle('active', b.dataset.tab === state.tab)); $$('.section').forEach(x => x.classList.toggle('active', x.id === state.tab)); $('#right').classList.toggle('hide', !state.panel)} function render() {ensure(); renderRail(); renderSidebar(); renderMain(); renderInfo(); renderTabs(); renderAiChat(); renderAiStatus(); save()} function openServices() {const c = $('#modalContent'); c.replaceChildren(); const grid = el('div', 'services'); SERVICES.forEach(s => {const b = el('button', state.enabled.includes(s[0]) ? 'selected' : '', s[1]); b.onclick = () => {if (state.enabled.includes(s[0])) {if (state.enabled.length === 1) return alert('Keep at least one workspace'); state.enabled = state.enabled.filter(id => id !== s[0])} else {state.enabled.push(s[0]); if (!state.threads[s[0]]) state.threads[s[0]] = (seed[s[0]] || []).map(([name, texts], i) => ({id: s[0] + i, name, isGroup: groupNames.test(name), messages: texts.map(text => ({me: false, text, time: '09:12'})), members: [], flags: {}, unread: 0}))} state.active = state.enabled[0]; save(); openServices(); render()}; grid.append(b)}); c.append(grid); $('#modalTitle').textContent = 'Choose services'; $('#modalbg').classList.add('show')} const models = {openai: ['gpt-4o-mini', 'gpt-4o', 'gpt-4.1-mini'], claude: ['claude-3-5-haiku-latest', 'claude-3-5-sonnet-latest'], gemini: ['gemini-2.0-flash', 'gemini-1.5-flash'], custom: ['custom-model']}; function syncModels() {const sel = $('#model'); sel.replaceChildren(); (models[ai.provider] || models.openai).forEach(m => {const o = el('option', '', m); o.value = m; sel.append(o)}); if (!(models[ai.provider] || []).includes(ai.model)) ai.model = sel.value; sel.value = ai.model; $('#customField').classList.toggle('hide', ai.provider !== 'custom')} function renderAiStatus() {$('#aiStatus').textContent = ai.key ? '🟡 ' + ai.provider + ' · API key saved' : '⚪ No API key set · offline demo'} function renderAiChat() {const box = $('#aiChat'); box.replaceChildren(); if (!ai.history.length) box.append(el('div', 'ai-msg', 'Hi! I can summarize conversations, identify action items, translate and find contacts.')); else ai.history.forEach(m => box.append(el('div', 'ai-msg' + (m.role === 'user' ? ' me' : ''), m.text))); requestAnimationFrame(() => box.scrollTop = box.scrollHeight)} function offlineAnswer(q, t) {if (!t) return 'Select a conversation first.'; if (!t.messages.length) return 'This conversation is empty.'; const x = q.toLowerCase(); if (/summar|tóm tắt/.test(x)) return 'Summary (' + t.messages.length + ' messages):\n• ' + t.messages.slice(-3).map(m => m.text).join('\n• '); if (/action|todo|việc/.test(x)) {const a = t.messages.filter(m => /[?？]|nhé|please|giúp/i.test(m.text)); return a.length ? 'Possible action items:\n• ' + a.map(m => m.text).join('\n• ') : 'No clear action items found.'} if (/translate|dịch/.test(x)) return 'Latest message: ' + t.messages.at(-1).text + '\nOffline demo cannot translate. Configure an AI provider.'; if (/contact|link|phone|email/.test(x)) return 'Links: ' + (t.messages.map(m => m.text).join(' ').match(/https?:\/\/\S+/g) || []).join(', ') + '\nNo verified contact details.'; return 'Latest messages:\n• ' + t.messages.slice(-2).map(m => m.text).join('\n• ') + '\n\nOffline demo response.'} let busy = false; async function requestAi(q, t) {const system = 'Answer concisely about this conversation with ' + t.name + ':\n' + t.messages.map(m => (m.me ? 'You' : t.name) + ': ' + m.text).join('\n'); let url, headers = {'Content-Type': 'application/json'}, body; if (ai.provider === 'claude') {url = 'https://api.anthropic.com/v1/messages'; headers['x-api-key'] = ai.key; headers['anthropic-version'] = '2023-06-01'; body = {model: ai.model, max_tokens: 512, system, messages: [{role: 'user', content: q}]}} else if (ai.provider === 'gemini') {url = 'https://generativelanguage.googleapis.com/v1beta/models/' + encodeURIComponent(ai.model) + ':generateContent'; headers['x-goog-api-key'] = ai.key; body = {systemInstruction: {parts: [{text: system}]}, contents: [{role: 'user', parts: [{text: q}]}]}} else {url = ai.provider === 'custom' ? ai.url : 'https://api.openai.com/v1/chat/completions'; headers.Authorization = 'Bearer ' + ai.key; body = {model: ai.model, messages: [{role: 'system', content: system}, {role: 'user', content: q}]}} if (!url) throw Error('Missing endpoint URL'); const res = await fetch(url, {method: 'POST', headers, body: JSON.stringify(body)}), json = await res.json(); if (!res.ok) throw Error(json.error?.message || 'HTTP ' + res.status); return ai.provider === 'claude' ? json.content?.[0]?.text : ai.provider === 'gemini' ? json.candidates?.[0]?.content?.parts?.[0]?.text : json.choices?.[0]?.message?.content} async function ask(q) {const t = current(); q = q.trim(); if (!q || !t || busy) return; busy = true; syncAiSend(); ai.history.push({role: 'user', text: q}, {role: 'assistant', text: 'Thinking…'}); renderAiChat(); $('#aiInput').value = ''; syncAiSend(); try {const answer = ai.key ? await requestAi(q, t) : offlineAnswer(q, t); ai.history.at(-1).text = answer || '(empty response)'} catch (e) {ai.history.at(-1).text = 'API error: ' + e.message + '\n\n' + offlineAnswer(q, t)} finally {busy = false; syncAiSend(); ai.history = ai.history.slice(-40); saveAi(); renderAiChat()} } $$('[data-tab]').forEach(b => b.onclick = () => {state.tab = b.dataset.tab; save(); renderTabs()}); $$('[data-sub]').forEach(b => b.onclick = () => {state.sub = b.dataset.sub; save(); renderInfo()}); $$('[data-ask]').forEach(b => b.onclick = () => ask(b.dataset.ask)); $('#askAi').onclick = () => {state.tab = 'ai'; state.panel = true; save(); renderTabs(); $('#aiInput').focus()}; $('#mute').onclick = () => {const t = current(); if (!t) return; t.flags = t.flags || {}; t.flags.muted = !t.flags.muted; save(); renderInfo()}; $('#block').onclick = () => {const t = current(); if (!t) return; t.flags = t.flags || {}; t.flags.blocked = !t.flags.blocked; save(); renderInfo()}; $('#clear').onclick = () => {const t = current(); if (t) clearThread(t)}; function syncAiSend() {const btn = $('#aiForm button'); btn.disabled = busy || !$('#aiInput').value.trim(); btn.setAttribute('aria-disabled', String(btn.disabled))} $('#aiInput').addEventListener('input', syncAiSend); $('#aiForm').onsubmit = e => {e.preventDefault(); ask($('#aiInput').value)}; $('#aiInput').onkeydown = e => {if (e.key === 'Enter' && !e.shiftKey) {e.preventDefault(); $('#aiForm').requestSubmit()} }; $('#configToggle').onclick = () => $('#aiConfig').classList.toggle('open'); $('#provider').onchange = e => {ai.provider = e.target.value; syncModels()}; $('#model').onchange = e => ai.model = e.target.value; $('#saveAi').onclick = () => {ai.provider = $('#provider').value; ai.model = $('#model').value; ai.key = $('#apiKey').value || ai.key; ai.url = $('#customUrl').value; saveAi(); renderAiStatus(); $('#configMsg').textContent = 'Settings saved locally.'}; $('#clearAi').onclick = () => {ai.key = ''; $('#apiKey').value = ''; saveAi(); renderAiStatus(); $('#configMsg').textContent = 'API key removed.'}; $('#testAi').onclick = async () => {const key = $('#apiKey').value || ai.key; if (!key) return $('#configMsg').textContent = 'Enter API key first.'; ai.provider = $('#provider').value; ai.model = $('#model').value; ai.url = $('#customUrl').value; ai.key = key; $('#configMsg').textContent = 'Testing…'; try {$('#configMsg').textContent = 'Connection OK: ' + (await requestAi('Reply OK', {name: 'test', messages: [{me: false, text: 'Ping'}]})).slice(0, 80)} catch (e) {$('#configMsg').textContent = 'Connection failed: ' + e.message} }; $('#provider').value = ai.provider; syncModels(); $('#customUrl').value = ai.url || ''; $('#sideToggle').onclick = () => {state.side = !state.side; save(); renderSidebar()}; $('#panelToggle').onclick = () => {state.panel = !state.panel; save(); renderTabs()}; $('#rightClose').onclick = () => {state.panel = false; save(); renderTabs()}; $('#themeToggle').onclick = () => {state.theme = state.theme === 'dark' ? 'light' : 'dark'; save(); render()}; $('#convFilter').oninput = renderSidebar; $('#globalSearch').oninput = e => {const q = e.target.value.trim().toLowerCase(); if (!q) return; for (const sid of state.enabled) {const t = (state.threads[sid] || []).find(t => t.name.toLowerCase().includes(q) || t.messages.some(m => m.text.toLowerCase().includes(q))); if (t) {state.active = sid; state.selected[sid] = t.id; render(); break} } }; $('#newConv').onclick = () => {const name = prompt('Name of new conversation:'); if (!name?.trim()) return; const isGroupChat = confirm('Create as a group chat? (Cancel = individual chat)'); const t = {id: 'c' + Date.now(), name: name.trim(), isGroup: isGroupChat, messages: [], unread: 0, flags: {}, members: isGroupChat ? [{id: 'self', name: 'An Nguyen', role: 'You', blocked: false}] : []}; state.threads[state.active].unshift(t); state.selected[state.active] = t.id; save(); render()}; $('#split').onclick = () => {state.split = !state.split; save(); renderMain()}; $('#presence').onclick = () => {const vals = ['Online', 'Busy', 'Away']; state.presence = vals[(vals.indexOf(state.presence) + 1) % 3]; $('#presence').textContent = (state.presence === 'Online' ? '🟢' : state.presence === 'Busy' ? '🟠' : '⚪') + ' ' + state.presence; save()}; $('#settingsBtn').onclick = openServices; $('#shortcuts').onclick = () => {$('#modalTitle').textContent = 'Keyboard shortcuts'; $('#modalContent').textContent = 'Ctrl+B: Toggle sidebar · Ctrl+I: Toggle info panel · Ctrl+F: Search · Ctrl+,: Settings · Esc: Close dialog · Enter: Send · Shift+Enter: New line'; $('#modalbg').classList.add('show')}; $('#modalClose').onclick = () => $('#modalbg').classList.remove('show'); $('#modalbg').onclick = e => {if (e.target.id === 'modalbg') e.target.classList.remove('show')}; document.addEventListener('keydown', e => {if (e.key === 'Escape') $('#modalbg').classList.remove('show'); if (!(e.ctrlKey || e.metaKey)) return; if (e.key === 'b') {e.preventDefault(); $('#sideToggle').click()} if (e.key === 'i') {e.preventDefault(); $('#panelToggle').click()} if (e.key === 'f') {e.preventDefault(); $('#globalSearch').focus()} if (e.key === ',') {e.preventDefault(); openServices()} }); ensure(); $('#rail').classList.toggle('expanded', localStorage.getItem('franz-rail-expanded') === 'true'); render(); syncAiSend()})();
    </script>
</body>

</html>
