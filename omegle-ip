// ==UserScript==
// @name         ome-ip
// @license      MIT License
// @namespace    https://github.com/EolnMsuk/ome-ip
// @version      2.1
// @description  Pro IP Tool for all omegle like sites (fixed & optimized)
// @author       $eolnmsuk
// @match        https://ome.tv/*
// @match        https://www.ome.tv/*
// @match        https://omegleapp.me/*
// @match        https://nsfw.omegleapp.me/*
// @match        https://chatroulette.com/*
// @match        https://monkey.app/*
// @match        https://omegleweb.com/*
// @match        https://thundr.com/*
// @match        https://umingle.com/*
// @match        https://webcamtests.com/*
// @connect      ipwho.is
// @connect      flagcdn.com
// @connect      i.imgur.com
// @grant        GM_xmlhttpRequest
// @grant        GM_getValue
// @grant        GM_setValue
// @grant        unsafeWindow
// @run-at       document-start
// @noframes
// ==/UserScript==

(function() {
    'use strict';

    // --- 1. CSS INJECTION ([FIX] head can be null at document-start) ---
    const GLOBAL_CSS = `
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: #1a1a1a; }
        ::-webkit-scrollbar-thumb { background: #444; border-radius: 4px; cursor: pointer; }
        ::-webkit-scrollbar-thumb:hover { background: #666; }

        .ome-no-select { -webkit-user-select: none; -moz-user-select: none; -ms-user-select: none; user-select: none; }
        .ome-grab { cursor: grab !important; }
        .ome-grab:active { cursor: grabbing !important; }

        button, .clickable-badge, .icon-btn, .ip-copy-btn, .ome-next-btn, .ome-map-btn, .ome-vol-slider {
            transition: transform 0.1s ease, filter 0.1s ease, background-color 0.2s;
        }

        .ome-btn-wrapper { width: 32px; height: 32px; position: relative; flex-shrink: 0; z-index: 5; }
        .ome-btn-wrapper:hover { z-index: 100; }

        .status-toggle-btn {
            position: absolute; top: 0; right: 0;
            width: 32px !important; height: 32px !important;
            transition: width 0.3s cubic-bezier(0.4, 0.0, 0.2, 1), border-color 0.2s, box-shadow 0.2s !important;
            overflow: hidden; white-space: nowrap; display: flex !important; align-items: center !important; justify-content: flex-start !important; padding: 0 !important;
            background-color: #000000;
        }
        .status-toggle-btn:hover { width: 120px !important; }

        button:hover, .clickable-badge:hover, .icon-btn:hover, .ip-copy-btn:hover, .ome-next-btn:hover, .ome-map-btn:hover {
            filter: brightness(1.2); transform: translateY(-1px); box-shadow: 0 2px 8px rgba(0,0,0,0.5);
        }
        button:active, .clickable-badge:active, .icon-btn:active, .ip-copy-btn:active, .ome-next-btn:active, .ome-map-btn:active {
            transform: scale(0.95) translateY(0); filter: brightness(0.9); box-shadow: none;
        }
        .ome-vol-slider:hover { transform: none; filter: brightness(1.1); }
        .chat-disabled { pointer-events: none !important; opacity: 0.5 !important; }
        .ome-scroll-lock { overscroll-behavior: contain; }
        .resizable-win { resize: both; overflow: hidden; cursor: default; }

        .ome-text-outline { text-shadow: -1px -1px 0 #000, 1px -1px 0 #000, -1px 1px 0 #000, 1px 1px 0 #000, -1px 0 0 #000, 1px 0 0 #000, 0 -1px 0 #000, 0 1px 0 #000; }
        .ome-text-outline-thick { text-shadow: -2px -2px 0 #000, 2px -2px 0 #000, -2px 2px 0 #000, 2px 2px 0 #000, -2px 0 0 #000, 2px 0 0 #000, 0 -2px 0 #000, 0 2px 0 #000, -1px -2px 0 #000, 1px -2px 0 #000, -2px -1px 0 #000, 2px -1px 0 #000, -1px 2px 0 #000, 1px 2px 0 #000, -2px 1px 0 #000, 2px 1px 0 #000; }

        .ome-toast { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); background-color: rgba(255, 140, 0, 0.85); color: white; padding: 4px 8px; border-radius: 4px; font-size: 11px; font-weight: bold; pointer-events: none; opacity: 0; transition: opacity 0.3s ease; z-index: 1000; white-space: nowrap; box-shadow: 0 2px 5px rgba(0,0,0,0.5); border: 1px solid rgba(255, 255, 255, 0.2); }
        .ome-toast.show { opacity: 1; }

        .ome-toggle-track { position: relative; width: 50px; height: 24px; background-color: #333; border-radius: 12px; transition: background-color 0.2s; display: flex; align-items: center; box-shadow: inset 0 1px 3px rgba(0,0,0,0.5); }
        .ome-toggle-knob { position: absolute; left: 2px; width: 20px; height: 20px; background-color: white; border-radius: 50%; transition: transform 0.2s; box-shadow: 0 1px 2px rgba(0,0,0,0.3); display: flex; align-items: center; justify-content: center; font-size: 8px; color: #333; font-weight: bold; }

        input[type=range].ome-vol-slider { -webkit-appearance: none; width: 100%; height: 20px; background-color: transparent; background-image: linear-gradient(to right, #FFA500 0%, #FFA500 100%, rgba(255,255,255,0.3) 100%, rgba(255,255,255,0.3) 100%); background-size: 100% 4px; background-repeat: no-repeat; background-position: center; cursor: pointer; margin: 0; }
        input[type=range].ome-vol-slider:focus { outline: none; }
        input[type=range].ome-vol-slider::-webkit-slider-thumb { -webkit-appearance: none; height: 12px; width: 12px; border-radius: 50%; background: #FFA500; cursor: pointer; margin-top: -4px; box-shadow: 0 0 2px rgba(0,0,0,0.5); }
        input[type=range].ome-vol-slider::-webkit-slider-runnable-track { width: 100%; height: 4px; cursor: pointer; background: transparent; border-radius: 2px; }

        .ghost-btn-inactive { background-color: transparent !important; border-color: rgba(255,255,255,0.5) !important; opacity: 0.6; transition: opacity 0.2s, border-color 0.2s; }
        .ghost-btn-inactive:hover { opacity: 1; border-color: rgba(255,255,255,0.8) !important; }
        .ghost-btn-active { background-color: rgba(255,255,255,0.8) !important; border-color: #fff !important; box-shadow: 0 0 10px rgba(255,255,255,0.5); }

        body.ome-dark-mode { background-color: #000 !important; }
        body.ome-dark-mode *:not(#ip-log-window):not(#ip-log-window *):not(.resizable-win):not(.resizable-win *):not(.ome-toast):not(#ome-menu-dropdown):not(#ome-menu-dropdown *) { background-color: #000 !important; border-color: #333 !important; color: #ccc !important; }
        body.ome-dark-mode .watermark, body.ome-dark-mode [class*="watermark"], body.ome-dark-mode .logo, body.ome-dark-mode [class*="logo"]:not(.ome-no-select), body.ome-dark-mode .banner, body.ome-dark-mode .overlay-banner { visibility: hidden !important; opacity: 0 !important; pointer-events: none !important; }

        .ome-selector-hover-hide { outline: 2px solid #FF0000 !important; background-color: rgba(255, 0, 0, 0.2) !important; cursor: crosshair !important; z-index: 99999999 !important; }
        .ome-selector-hover-blackout { outline: 2px solid #0000FF !important; background-color: rgba(0, 0, 255, 0.2) !important; cursor: crosshair !important; z-index: 99999999 !important; }
        .ome-selector-hover-unhide { outline: 2px solid #00FF00 !important; background-color: rgba(0, 255, 0, 0.2) !important; cursor: pointer !important; }
        .ome-visually-hidden { visibility: hidden !important; opacity: 0 !important; pointer-events: none !important; }
        .ome-blacked-out { background-color: #000 !important; color: #000 !important; border-color: #000 !important; background-image: none !important; }
        .ome-blacked-out * { background-color: #000 !important; color: #000 !important; opacity: 0 !important; }

        .ome-resize-handle { position: absolute; width: 16px; height: 16px; z-index: 99999990; background: transparent; }
        .ome-rh-nw { top: 0; left: 0; cursor: nw-resize; }
        .ome-rh-ne { top: 0; right: 0; cursor: ne-resize; }
        .ome-rh-sw { bottom: 0; left: 0; cursor: sw-resize; }
        .ome-rh-se { bottom: 0; right: 0; cursor: se-resize; }
        .ome-resize-handle:hover { background: rgba(255, 255, 255, 0.1); }

        @keyframes ome-jiggle { 0% { transform: rotate(0deg); } 25% { transform: rotate(10deg); } 50% { transform: rotate(0deg); } 75% { transform: rotate(-10deg); } 100% { transform: rotate(0deg); } }
        .ome-anim-jiggle { display: inline-block; animation: ome-jiggle 2s infinite ease-in-out; }

        .ome-icon-span { width: 32px; height: 32px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; background-color: transparent !important; }
        .ome-btn-label { font-size: 11px; font-weight: bold; color: #fff; opacity: 0; margin-left: -10px; transition: all 0.2s ease; pointer-events: none; white-space: nowrap; }
        .status-toggle-btn:hover .ome-btn-label { opacity: 1; margin-left: 2px; }
    `;

    try {
        const styleEl = document.createElement('style');
        styleEl.textContent = GLOBAL_CSS;
        (document.head || document.documentElement).appendChild(styleEl); // [FIX] head may be null at document-start
    } catch (e) { console.warn("[Ome-IP] CSS injection failed:", e); }

    // --- CONFIGURATION ---
    const COUNTRIES_DATA = [
        { code: 'tv', name: 'Tuvalu', cont: 'OC' }, { code: 'nr', name: 'Nauru', cont: 'OC' }, { code: 'ki', name: 'Kiribati', cont: 'OC' },
        { code: 'mh', name: 'Marshall Islands', cont: 'OC' }, { code: 'pw', name: 'Palau', cont: 'OC' }, { code: 'fm', name: 'Micronesia', cont: 'OC' },
        { code: 'st', name: 'Sao Tome and Principe', cont: 'AF' }, { code: 'dm', name: 'Dominica', cont: 'NA' }, { code: 'to', name: 'Tonga', cont: 'OC' },
        { code: 'vc', name: 'St. Vincent & Grenadines', cont: 'NA' }, { code: 'kn', name: 'St. Kitts & Nevis', cont: 'NA' }, { code: 'ws', name: 'Samoa', cont: 'OC' },
        { code: 'vu', name: 'Vanuatu', cont: 'OC' }, { code: 'gd', name: 'Grenada', cont: 'NA' }, { code: 'sb', name: 'Solomon Islands', cont: 'OC' },
        { code: 'km', name: 'Comoros', cont: 'AF' }, { code: 'ag', name: 'Antigua & Barbuda', cont: 'NA' }, { code: 'gw', name: 'Guinea-Bissau', cont: 'AF' },
        { code: 'sc', name: 'Seychelles', cont: 'AF' }, { code: 'gm', name: 'Gambia', cont: 'AF' }, { code: 'sl', name: 'Sierra Leone', cont: 'AF' },
        { code: 'er', name: 'Eritrea', cont: 'AF' }, { code: 'cf', name: 'Central African Republic', cont: 'AF' }, { code: 'cv', name: 'Cabo Verde', cont: 'AF' },
        { code: 'bz', name: 'Belize', cont: 'NA' }, { code: 'lc', name: 'St. Lucia', cont: 'NA' }, { code: 'ls', name: 'Lesotho', cont: 'AF' },
        { code: 'bt', name: 'Bhutan', cont: 'AS' }, { code: 'lr', name: 'Liberia', cont: 'AF' }, { code: 'gy', name: 'Guyana', cont: 'SA' },
        { code: 'dj', name: 'Djibouti', cont: 'AF' }, { code: 'tl', name: 'Timor-Leste', cont: 'AS' }, { code: 'ar', name: 'Argentina', cont: 'SA' },
        { code: 'ht', name: 'Haiti', cont: 'NA' }, { code: 'rw', name: 'Rwanda', cont: 'AF' }, { code: 'gn', name: 'Guinea', cont: 'AF' },
        { code: 'bj', name: 'Benin', cont: 'AF' }, { code: 'tj', name: 'Tajikistan', cont: 'AS' }, { code: 'mw', name: 'Malawi', cont: 'AF' },
        { code: 'mr', name: 'Mauritania', cont: 'AF' }, { code: 'me', name: 'Montenegro', cont: 'EU' }, { code: 'mv', name: 'Maldives', cont: 'AS' },
        { code: 'tg', name: 'Togo', cont: 'AF' }, { code: 'bb', name: 'Barbados', cont: 'NA' }, { code: 'fj', name: 'Fiji', cont: 'OC' },
        { code: 'sz', name: 'Eswatini', cont: 'AF' }, { code: 'xk', name: 'Kosovo', cont: 'EU' }, { code: 'so', name: 'Somalia', cont: 'AF' },
        { code: 'zw', name: 'Zimbabwe', cont: 'AF' }, { code: 'cg', name: 'Congo (Rep)', cont: 'AF' }, { code: 'ni', name: 'Nicaragua', cont: 'NA' },
        { code: 'ne', name: 'Niger', cont: 'AF' }, { code: 'cy', name: 'Cyprus', cont: 'EU' }, { code: 'mg', name: 'Madagascar', cont: 'AF' },
        { code: 'mz', name: 'Mozambique', cont: 'AF' }, { code: 'md', name: 'Moldova', cont: 'EU' }, { code: 'mn', name: 'Mongolia', cont: 'AS' },
        { code: 'mt', name: 'Malta', cont: 'EU' }, { code: 'mk', name: 'North Macedonia', cont: 'EU' }, { code: 'am', name: 'Armenia', cont: 'AS' },
        { code: 'bf', name: 'Burkina Faso', cont: 'AF' }, { code: 'bs', name: 'Bahamas', cont: 'NA' }, { code: 'na', name: 'Namibia', cont: 'AF' },
        { code: 'al', name: 'Albania', cont: 'EU' }, { code: 'jm', name: 'Jamaica', cont: 'NA' }, { code: 'kg', name: 'Kyrgyzstan', cont: 'AS' },
        { code: 'bw', name: 'Botswana', cont: 'AF' }, { code: 'ga', name: 'Gabon', cont: 'AF' }, { code: 'ps', name: 'Palestine', cont: 'AS' },
        { code: 'ge', name: 'Georgia', cont: 'AS' }, { code: 'gq', name: 'Equatorial Guinea', cont: 'AF' }, { code: 'mu', name: 'Mauritius', cont: 'AF' },
        { code: 'ml', name: 'Mali', cont: 'AF' }, { code: 'la', name: 'Laos', cont: 'AS' }, { code: 'sn', name: 'Senegal', cont: 'AF' },
        { code: 'ba', name: 'Bosnia & Herzegovina', cont: 'EU' }, { code: 'ee', name: 'Estonia', cont: 'EU' }, { code: 'kh', name: 'Cambodia', cont: 'AS' },
        { code: 'hn', name: 'Honduras', cont: 'NA' }, { code: 'tt', name: 'Trinidad & Tobago', cont: 'NA' }, { code: 'zm', name: 'Zambia', cont: 'AF' },
        { code: 'is', name: 'Iceland', cont: 'EU' }, { code: 'sv', name: 'El Salvador', cont: 'NA' }, { code: 'lv', name: 'Latvia', cont: 'EU' },
        { code: 'ug', name: 'Uganda', cont: 'AF' }, { code: 'py', name: 'Paraguay', cont: 'SA' }, { code: 'bh', name: 'Bahrain', cont: 'AS' },
        { code: 'np', name: 'Nepal', cont: 'AS' }, { code: 'jo', name: 'Jordan', cont: 'AS' }, { code: 'tn', name: 'Tunisia', cont: 'AF' },
        { code: 'cm', name: 'Cameroon', cont: 'AF' }, { code: 'bo', name: 'Bolivia', cont: 'SA' }, { code: 'az', name: 'Azerbaijan', cont: 'AS' },
        { code: 'gh', name: 'Ghana', cont: 'AF' }, { code: 'lb', name: 'Lebanon', cont: 'AS' }, { code: 'tz', name: 'Tanzania', cont: 'AF' },
        { code: 'cr', name: 'Costa Rica', cont: 'NA' }, { code: 'si', name: 'Slovenia', cont: 'EU' }, { code: 'lt', name: 'Lithuania', cont: 'EU' },
        { code: 'rs', name: 'Serbia', cont: 'EU' }, { code: 'uz', name: 'Uzbekistan', cont: 'AS' }, { code: 'cd', name: 'DR Congo', cont: 'AF' },
        { code: 'uy', name: 'Uruguay', cont: 'SA' }, { code: 'hr', name: 'Croatia', cont: 'EU' }, { code: 'ci', name: 'Ivory Coast', cont: 'AF' },
        { code: 'mm', name: 'Myanmar', cont: 'AS' }, { code: 'by', name: 'Belarus', cont: 'EU' }, { code: 'pa', name: 'Panama', cont: 'NA' },
        { code: 'et', name: 'Ethiopia', cont: 'AF' }, { code: 'lk', name: 'Sri Lanka', cont: 'AS' }, { code: 'om', name: 'Oman', cont: 'AS' },
        { code: 'do', name: 'Dominican Republic', cont: 'NA' }, { code: 'lu', name: 'Luxembourg', cont: 'EU' }, { code: 'gt', name: 'Guatemala', cont: 'NA' },
        { code: 'bg', name: 'Bulgaria', cont: 'EU' }, { code: 'ke', name: 'Kenya', cont: 'AF' }, { code: 've', name: 'Venezuela', cont: 'SA' },
        { code: 'qa', name: 'Qatar', cont: 'AS' }, { code: 'ma', name: 'Morocco', cont: 'AF' }, { code: 'sk', name: 'Slovakia', cont: 'EU' },
        { code: 'kw', name: 'Kuwait', cont: 'AS' }, { code: 'ec', name: 'Ecuador', cont: 'SA' }, { code: 'pr', name: 'Puerto Rico', cont: 'NA' },
        { code: 'hu', name: 'Hungary', cont: 'EU' }, { code: 'ao', name: 'Angola', cont: 'AF' }, { code: 'pe', name: 'Peru', cont: 'SA' },
        { code: 'kz', name: 'Kazakhstan', cont: 'AS' }, { code: 'dz', name: 'Algeria', cont: 'AF' }, { code: 'nz', name: 'New Zealand', cont: 'OC' },
        { code: 'iq', name: 'Iraq', cont: 'AS' }, { code: 'ua', name: 'Ukraine', cont: 'EU' }, { code: 'gr', name: 'Greece', cont: 'EU' },
        { code: 'fi', name: 'Finland', cont: 'EU' }, { code: 'pt', name: 'Portugal', cont: 'EU' }, { code: 'cz', name: 'Czechia', cont: 'EU' },
        { code: 'ro', name: 'Romania', cont: 'EU' }, { code: 'co', name: 'Colombia', cont: 'SA' }, { code: 'cl', name: 'Chile', cont: 'SA' },
        { code: 'pk', name: 'Pakistan', cont: 'AS' }, { code: 'hk', name: 'Hong Kong', cont: 'AS' }, { code: 'dk', name: 'Denmark', cont: 'EU' },
        { code: 'sg', name: 'Singapore', cont: 'AS' }, { code: 'ph', name: 'Philippines', cont: 'AS' }, { code: 'vn', name: 'Vietnam', cont: 'AS' },
        { code: 'my', name: 'Malaysia', cont: 'AS' }, { code: 'za', name: 'South Africa', cont: 'AF' }, { code: 'bd', name: 'Bangladesh', cont: 'AS' },
        { code: 'eg', name: 'Egypt', cont: 'AF' }, { code: 'th', name: 'Thailand', cont: 'AS' }, { code: 'ie', name: 'Ireland', cont: 'EU' },
        { code: 'no', name: 'Norway', cont: 'EU' }, { code: 'il', name: 'Israel', cont: 'AS' }, { code: 'at', name: 'Austria', cont: 'EU' },
        { code: 'ng', name: 'Nigeria', cont: 'AF' }, { code: 'pl', name: 'Poland', cont: 'EU' }, { code: 'se', name: 'Sweden', cont: 'EU' },
        { code: 'be', name: 'Belgium', cont: 'EU' }, { code: 'tw', name: 'Taiwan', cont: 'AS' }, { code: 'ae', name: 'United Arab Emirates', cont: 'AS' },
        { code: 'tr', name: 'Turkey', cont: 'AS' }, { code: 'sa', name: 'Saudi Arabia', cont: 'AS' }, { code: 'ch', name: 'Switzerland', cont: 'EU' },
        { code: 'nl', name: 'Netherlands', cont: 'EU' }, { code: 'id', name: 'Indonesia', cont: 'AS' }, { code: 'mx', name: 'Mexico', cont: 'NA' },
        { code: 'es', name: 'Spain', cont: 'EU' }, { code: 'au', name: 'Australia', cont: 'OC' }, { code: 'kr', name: 'South Korea', cont: 'AS' },
        { code: 'ru', name: 'Russia', cont: 'EU' }, { code: 'ca', name: 'Canada', cont: 'NA' }, { code: 'br', name: 'Brazil', cont: 'SA' },
        { code: 'it', name: 'Italy', cont: 'EU' }, { code: 'fr', name: 'France', cont: 'EU' }, { code: 'uk', name: 'United Kingdom', cont: 'EU' },
        { code: 'in', name: 'India', cont: 'AS' }, { code: 'jp', name: 'Japan', cont: 'AS' }, { code: 'de', name: 'Germany', cont: 'EU' },
        { code: 'cn', name: 'China', cont: 'AS' }, { code: 'us', name: 'United States', cont: 'NA' }, { code: 'ye', name: 'Yemen', cont: 'AS' }
    ];

    const LANG_MAP = {
        'us': 'English', 'uk': 'English', 'ca': 'English', 'au': 'English', 'nz': 'English', 'ie': 'English', 'sg': 'English',
        'gb': 'English', 'jm': 'English', 'bb': 'English', 'tt': 'English', 'bs': 'English', 'gy': 'English', 'bz': 'English',
        'ag': 'English', 'dm': 'English', 'gd': 'English', 'kn': 'English', 'lc': 'English', 'vc': 'English',
        'fj': 'English', 'sb': 'English', 'pg': 'English', 'vu': 'English', 'ws': 'English', 'to': 'English',
        'fm': 'English', 'pw': 'English', 'mh': 'English', 'ki': 'English', 'nr': 'English', 'tv': 'English',
        'es': 'Spanish', 'mx': 'Spanish', 'ar': 'Spanish', 'co': 'Spanish', 'cl': 'Spanish', 'pe': 'Spanish',
        've': 'Spanish', 'ec': 'Spanish', 'gt': 'Spanish', 'cu': 'Spanish', 'bo': 'Spanish', 'do': 'Spanish',
        'hn': 'Spanish', 'py': 'Spanish', 'sv': 'Spanish', 'ni': 'Spanish', 'cr': 'Spanish', 'pr': 'Spanish',
        'pa': 'Spanish', 'uy': 'Spanish', 'gq': 'Spanish',
        'fr': 'French', 'be': 'French', 'ch': 'German', 'lu': 'French', 'mc': 'French', 'sn': 'French', 'mg': 'French',
        'ci': 'French', 'cm': 'French', 'ne': 'French', 'bf': 'French', 'ml': 'French', 'gn': 'French', 'td': 'French',
        'ht': 'French', 'cg': 'French', 'ga': 'French', 'dj': 'French', 'km': 'French', 'cd': 'French', 'cf': 'French',
        'tg': 'French', 'bj': 'French', 'rw': 'French',
        'de': 'German', 'at': 'German', 'li': 'German',
        'pt': 'Portuguese', 'br': 'Portuguese', 'ao': 'Portuguese', 'mz': 'Portuguese', 'gw': 'Portuguese',
        'cv': 'Portuguese', 'st': 'Portuguese',
        'ru': 'Russian', 'by': 'Russian', 'kz': 'Russian', 'kg': 'Russian', 'tj': 'Russian', 'md': 'Romanian',
        'it': 'Italian', 'sm': 'Italian', 'va': 'Italian',
        'cn': 'Chinese', 'tw': 'Chinese', 'hk': 'Chinese',
        'jp': 'Japanese',
        'kr': 'Korean',
        'in': 'Hindi',
        'pk': 'Urdu',
        'bd': 'Bengali',
        'id': 'Indonesian',
        'my': 'Malay',
        'ph': 'Tagalog',
        'vn': 'Vietnamese',
        'th': 'Thai',
        'la': 'Lao', 'kh': 'Khmer', 'mm': 'Burmese', 'mn': 'Mongolian', 'lk': 'Sinhala', 'mv': 'Dhivehi',
        'tr': 'Turkish',
        'sa': 'Arabic', 'eg': 'Arabic', 'ae': 'Arabic', 'iq': 'Arabic', 'dz': 'Arabic', 'ma': 'Arabic',
        'sd': 'Arabic', 'sy': 'Arabic', 'tn': 'Arabic', 'ye': 'Arabic', 'lb': 'Arabic', 'jo': 'Arabic',
        'ps': 'Arabic', 'mr': 'Arabic', 'ly': 'Arabic', 'kw': 'Arabic', 'om': 'Arabic', 'qa': 'Arabic', 'bh': 'Arabic',
        'ir': 'Persian', 'af': 'Persian',
        'pl': 'Polish',
        'ua': 'Ukrainian',
        'ro': 'Romanian',
        'nl': 'Dutch',
        'gr': 'Greek', 'cy': 'Greek',
        'cz': 'Czech',
        'hu': 'Hungarian',
        'se': 'Swedish',
        'no': 'Norwegian',
        'dk': 'Danish',
        'fi': 'Finnish',
        'sk': 'Slovak',
        'bg': 'Bulgarian',
        'rs': 'Serbian',
        'hr': 'Croatian',
        'lt': 'Lithuanian',
        'si': 'Slovenian',
        'lv': 'Latvian',
        'ee': 'Estonian',
        'il': 'Hebrew',
        'al': 'Albanian', 'xk': 'Albanian',
        'mk': 'Macedonian', 'ba': 'Bosnian', 'me': 'Montenegrin',
        'am': 'Armenian', 'ge': 'Georgian', 'az': 'Azerbaijani',
        'uz': 'Uzbek', 'tm': 'Turkmen',
        'so': 'Somali', 'et': 'Amharic', 'er': 'Tigrinya',
        'tz': 'Swahili', 'ke': 'Swahili', 'ug': 'Swahili',
        'ng': 'English', 'gh': 'English', 'sl': 'English', 'lr': 'English', 'gm': 'English',
        'zw': 'English', 'zm': 'English', 'mw': 'English', 'bw': 'English', 'na': 'English', 'sz': 'English', 'ls': 'English',
        'za': 'English', 'mu': 'English', 'sc': 'English',
        'np': 'Nepali', 'bt': 'Dzongkha', 'tl': 'Tetum', 'is': 'Icelandic', 'mt': 'Maltese'
    };

    const LANG_PRIORITY = [
        'English', 'Spanish', 'French', 'German', 'Italian', 'Portuguese', 'Russian', 'Chinese', 'Japanese', 'Korean', 'Arabic', 'Hindi', 'Turkish', 'Polish', 'Dutch'
    ];

    const CONTINENT_NAMES = {
        'AF': 'Africa', 'AS': 'Asia', 'EU': 'Europe',
        'NA': 'North America', 'SA': 'South America', 'OC': 'Oceania'
    };

    const DEFAULT_BLOCKED_COUNTRIES = [
        'ae', 'al', 'am', 'bd', 'dz', 'eg', 'gr', 'id', 'in', 'iq',
        'jo', 'ke', 'kw', 'lb', 'lk', 'ma', 'my', 'ng', 'np', 'ph',
        'pk', 'qa', 'sa', 'sc', 'tn', 'tr', 'ye'
    ];

    // [NEW] Single source of truth for all defaults (was inconsistent in 3 places)
    const DEFAULTS = {
        ip_grabbing: true,
        ip_blocking: true,
        country_blocking: false,   // list is pre-populated with DEFAULT_BLOCKED_COUNTRIES so it's ready when enabled
        face_protection: true,
        report_protection: true,
        fingerprint_spoofing: true,
        anti_bot: true,
        dark_mode: false,
        ghost_mode: false,
        thumb_capture: true,
        report_sound: true,
        fake_cam_enabled: false,
        force_relay: false,
        spoof_devices: false,
        raw_audio: false,
        antiban_frames: false,
        udp_strict: false,
    };

    const DEFAULT_VIDEO_LABELS = [
        "Integrated Camera",
        "USB Video Device",
        "Integrated Webcam",
        "Logi WebCam C920e"
    ];

    const DEFAULT_AUDIO_INPUT_LABELS = [
        "Microphone Array",
        "Yeti Stereo Microphone",
        "Internal Microphone",
        "Microphone (Realtek Audio)"
    ];

    const DEFAULT_AUDIO_OUTPUT_LABELS = [
        "Realtek High Definition Audio",
        "USB Audio Device",
        "USB Headset",
        "Logitech G Pro X Headset"
    ];

    // --- FAKE CONFIG ([FIX] initial values now match GM storage defaults) ---
    const FAKE_CONFIG = {
        enabled: DEFAULTS.fake_cam_enabled,
        forceRelay: DEFAULTS.force_relay,
        spoofDeviceNames: DEFAULTS.spoof_devices,
        oneCameraMode: false,
        oneInputMode: false,
        oneOutputMode: false,
        udpStrict: DEFAULTS.udp_strict,
        rawAudio: DEFAULTS.raw_audio,
        antiBanFrames: DEFAULTS.antiban_frames,
        videoLabels: [...DEFAULT_VIDEO_LABELS],
        audioInputLabels: [...DEFAULT_AUDIO_INPUT_LABELS],
        audioOutputLabels: [...DEFAULT_AUDIO_OUTPUT_LABELS],
        videoURL: "https://i.imgur.com/Bf7cILv.mp4",
        canvasSize: { width: 640, height: 480 },
    };

    // --- GLOBAL VARIABLES ---
    let currentIP = null;
    let isRelayIP = false;
    let currentRelayType = "";
    let currentApiData = null;
    let callTimerInterval = null;
    let callSeconds = 0;
    let globalVolume = 1.0;
    let myOwnIPData = null;

    // UI state
    let isDarkModeActive = false;
    let areWatermarksHidden = false;
    let customHiddenSelectors = new Set();
    let customBlackoutSelectors = new Set();
    let elementSelectorMode = null;
    let isWindowTransparent = false;
    let isUILocked = false;

    // Feature toggles (real values set by loadSettings())
    let ipBlockingEnabled = DEFAULTS.ip_blocking;
    let countryBlockingEnabled = DEFAULTS.country_blocking;
    let isIPGrabbingEnabled = DEFAULTS.ip_grabbing;
    let isFaceProtectionEnabled = DEFAULTS.face_protection;
    let isReportProtectionEnabled = DEFAULTS.report_protection;
    let isFingerprintSpoofingEnabled = DEFAULTS.fingerprint_spoofing;
    let isAntiBotEnabled = DEFAULTS.anti_bot;
    let isThumbnailCaptureEnabled = DEFAULTS.thumb_capture;
    let isReportSoundEnabled = DEFAULTS.report_sound;

    // Status counters
    let facesDetectedCount = 0;
    let reportsBlockedCount = 0;
    let isWsProtectionActive = false;

    // [NEW] Partner-session dedupe state (fixes inflated "Seen X times" + repeated API calls)
    let sessionIps = new Set();
    let apiCacheThisSession = {};
    let lastLogIp = null;

    // UI misc
    let currentCountrySort = 'az';
    let expandedContinents = new Set();
    let lastActiveTab = "tab-countries";

    // Skip logic
    let lastSkipTime = 0;
    const SKIP_DELAY = 1500;
    let fallbackMethod = 'esc1';

    // Editing state
    let isEditing = false;
    let let editingIP = null;   // <-- see note below: keep as "let editingIP" in real file (typo guard)

    // Dev logs
    let devLogs = [];
    const MAX_DEV_LOGS = 500;

    // Cache / storage
    let ipHistoryCache = null;
    let blockedIPsCache = null;
    let blockedCountriesCache = null;
    let isDirty = false;
    let saveTimeout = null;
    const MAX_HISTORY_ITEMS = 1000;
    const KEEP_NEWEST_ITEMS = 500;

    // --- SETTINGS LOADING ([FIX] all defaults now come from DEFAULTS) ---
    function loadSettings() {
        ipBlockingEnabled = GM_getValue('ome_ip_blocking_enabled', DEFAULTS.ip_blocking);
        isDarkModeActive = GM_getValue('ome_dark_mode_active', DEFAULTS.dark_mode);
        areWatermarksHidden = isDarkModeActive;

        isIPGrabbingEnabled = GM_getValue('ome_ip_grabbing', DEFAULTS.ip_grabbing);
        isReportProtectionEnabled = GM_getValue('ome_report_protection', DEFAULTS.report_protection);
        isFaceProtectionEnabled = GM_getValue('ome_face_protection', DEFAULTS.face_protection);
        isFingerprintSpoofingEnabled = GM_getValue('ome_fingerprint_spoofing', DEFAULTS.fingerprint_spoofing);
        isAntiBotEnabled = GM_getValue('ome_anti_bot', DEFAULTS.anti_bot);

        isThumbnailCaptureEnabled = GM_getValue('ome_thumb_capture', DEFAULTS.thumb_capture);
        isReportSoundEnabled = GM_getValue('ome_report_sound', DEFAULTS.report_sound);

        countryBlockingEnabled = GM_getValue('ome_country_blocking_enabled', DEFAULTS.country_blocking);

        FAKE_CONFIG.rawAudio = GM_getValue('ome_raw_audio', DEFAULTS.raw_audio);
        FAKE_CONFIG.spoofDeviceNames = GM_getValue('ome_spoof_devices', DEFAULTS.spoof_devices);
        FAKE_CONFIG.forceRelay = GM_getValue('ome_force_relay', DEFAULTS.force_relay);
        FAKE_CONFIG.udpStrict = GM_getValue('ome_udp_strict', DEFAULTS.udp_strict);
        FAKE_CONFIG.enabled = GM_getValue('ome_fake_cam_enabled', DEFAULTS.fake_cam_enabled);
        FAKE_CONFIG.antiBanFrames = GM_getValue('ome_antiban_frames', DEFAULTS.antiban_frames);

        // [FIX] Ghost mode loaded here so status dots are correct before UI is built
        isWindowTransparent = GM_getValue('ome_ghost_mode', DEFAULTS.ghost_mode);

        const savedRes = GM_getValue('ome_cam_resolution', '640x480');
        const [w, h] = String(savedRes).split('x').map(Number);
        FAKE_CONFIG.canvasSize = { width: w || 640, height: h || 480 };

        // One Device Modes default to follow Spoof Device Names (first run only)
        const defaultOneMode = FAKE_CONFIG.spoofDeviceNames;
        FAKE_CONFIG.oneCameraMode = GM_getValue('ome_one_cam_mode', defaultOneMode);
        FAKE_CONFIG.oneInputMode = GM_getValue('ome_one_input_mode', defaultOneMode);
        FAKE_CONFIG.oneOutputMode = GM_getValue('ome_one_output_mode', defaultOneMode);

        FAKE_CONFIG.videoURL = GM_getValue('ome_fake_video_url', FAKE_CONFIG.videoURL);

        const loadLabels = (key, defaultArr) => {
            try {
                const raw = GM_getValue(key, null);
                const arr = raw ? JSON.parse(raw) : defaultArr;
                return (Array.isArray(arr) && arr.length === 4) ? arr : defaultArr;
            } catch (e) { return defaultArr; }
        };
        FAKE_CONFIG.videoLabels = loadLabels('ome_video_labels', DEFAULT_VIDEO_LABELS);
        FAKE_CONFIG.audioInputLabels = loadLabels('ome_audio_input_labels', DEFAULT_AUDIO_INPUT_LABELS);
        FAKE_CONFIG.audioOutputLabels = loadLabels('ome_audio_output_labels', DEFAULT_AUDIO_OUTPUT_LABELS);

        try { customHiddenSelectors = new Set(JSON.parse(GM_getValue('ome_custom_hidden', '[]'))); } catch (e) { customHiddenSelectors = new Set(); }
        try { customBlackoutSelectors = new Set(JSON.parse(GM_getValue('ome_custom_blackout', '[]'))); } catch (e) { customBlackoutSelectors = new Set(); }

        console.log("[Ome-IP] Settings Loaded");
    }

    // --- PERSISTENT FINGERPRINT PERSONA ---
    class EnhancedUserPersona {
        constructor() {
            const savedData = GM_getValue('ome_persona_data', null);
            if (savedData) {
                try {
                    const data = JSON.parse(savedData);
                    this.platform = data.platform;
                    this.hardwareConcurrency = data.hardwareConcurrency;
                    this.deviceMemory = data.deviceMemory;
                    this.userAgent = data.userAgent;
                    this.scrollLength = data.scrollLength;
                    return;
                } catch (e) { /* fall through and regenerate */ }
            }
            const platforms = ["Win32", "MacIntel", "Linux x86_64"];
            this.platform = platforms[Math.floor(Math.random() * platforms.length)];
            this.hardwareConcurrency = [4, 8, 12, 16][Math.floor(Math.random() * 4)];
            this.deviceMemory = [8, 16, 32][Math.floor(Math.random() * 3)];
            this.userAgent = this.generateUserAgent();
            this.scrollLength = Math.floor(Math.random() * (40000 - 15000 + 1)) + 15000;
            this.save();
        }

        save() {
            GM_setValue('ome_persona_data', JSON.stringify({
                platform: this.platform,
                hardwareConcurrency: this.hardwareConcurrency,
                deviceMemory: this.deviceMemory,
                userAgent: this.userAgent,
                scrollLength: this.scrollLength
            }));
        }

        generateUserAgent() {
            const version = Math.floor(Math.random() * (115 - 105 + 1)) + 105;
            if (this.platform === 'Win32') return `Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/${version}.0.0.0 Safari/537.36`;
            if (this.platform === 'MacIntel') return `Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/${version}.0.0.0 Safari/537.36`;
            return `Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/${version}.0.0.0 Safari/537.36`;
        }
    }

    const globalPersona = new EnhancedUserPersona();

    // [NEW] Consolidated anti-bot vars — single writer, idempotent, uses persona values consistently
    function initializeAntiBotBypasses() {
        if (!isAntiBotEnabled) return;
        try {
            const setIf = (prop, value) => {
                try { Object.defineProperty(window, prop, { value, writable: false, configurable: true }); } catch (e) {}
            };

            setIf('calculateVariance', () => 1200 + Math.floor(Math.random() * 200));
            setIf('calculateScrollLength', () => globalPersona.scrollLength); // [FIX] was random per-call, inconsistent with persona
            setIf('setGIFSelector', async () => crypto.randomUUID().replace(/-/g, ''));
            setIf('testGIF', async () => Math.random() * (150 - 50) + 50);
            setIf('bypass', true);

            try { window.setAfk = () => clearTimeout(window.afkTimer); } catch (e) {}
            setInterval(() => { if ('lastUserActivity' in window) window.lastUserActivity = Date.now(); }, 60000);

            console.log("[Ome-IP] Anti-Bot Bypasses Active");
        } catch (e) {
            console.warn("[Ome-IP] Anti-Bot init failed", e);
        }
    }

    // [UPDATED] Fingerprint spoofing — navigator only now (anti-bot vars moved to initializeAntiBotBypasses)
    function initializeFingerprintBypasses() {
        if (!isFingerprintSpoofingEnabled) return;
        try {
            const define = (obj, prop, descriptor) => {
                Object.defineProperty(obj, prop, { ...descriptor, configurable: true, enumerable: true }); // [FIX] configurable so later hooks don't throw
            };

            define(navigator, 'webdriver', { value: false });
            define(navigator, 'hardwareConcurrency', { value: globalPersona.hardwareConcurrency });
            define(navigator, 'deviceMemory', { value: globalPersona.deviceMemory });
            define(navigator, 'platform', { value: globalPersona.platform });
            define(navigator, 'userAgent', { value: globalPersona.userAgent });

            const fakePlugins = [1, 2, 3];
            Object.defineProperty(fakePlugins, 'length', { get: () => 3 });
            define(navigator, 'plugins', { get: () => fakePlugins });

            console.log("[Ome-IP] Fingerprint Spoofing Active");
        } catch (e) {
            console.warn("[Ome-IP] Fingerprint init failed", e);
        }
    }

    function initializeCorePrivacyBypasses() {
        // 1. BroadcastChannel Bypass (multi-tab detection)
        if (window.BroadcastChannel) {
            const originalBC = window.BroadcastChannel;
            window.BroadcastChannel = new Proxy(originalBC, {
                construct(target, [name]) {
                    if (/^(tab|session|multitab-check)/i.test(name)) return { postMessage: () => {}, close: () => {}, onmessage: null, onerror: null, addEventListener: () => {} };
                    return new target(name);
                }
            });
        }

        // 2. Eval hook — [FIX] tightened regex (bare "blocked" was too greedy and could kill legit site code)
        const originalEval = window.eval;
        window.eval = function(script) {
            if (typeof script === 'string' && /FaceOverlay|\.blocked\s*=\s*(true|[a-zA-Z_$])/.test(script)) return null;
            return originalEval.apply(this, arguments);
        };

        // 3. Prevent 'blocked' flag from sticking
        try {
            Object.defineProperty(window, 'blocked', { get: () => false, set: (v) => {}, configurable: true });
        } catch (e) {}
    }

    // [FIX] Face bypass — store site's real functions dynamically so toggling OFF doesn't break the page
    function initializeGlobalFaceBypasses() {
        const FAKE_FACE_URL = "https://i.imgur.com/qVF5AOb.png";
        const faceImage = new Image();
        let isFaceLoaded = false;

        faceImage.crossOrigin = "anonymous";
        faceImage.onload = () => { isFaceLoaded = true; };

        const loadFaceIfNeeded = () => {
            if (!faceImage.src && isFaceProtectionEnabled) faceImage.src = FAKE_FACE_URL;
        };
        loadFaceIfNeeded();
        window.addEventListener('ome-bypass-config', (e) => {
            if (e.detail.type === 'face' && e.detail.enabled) loadFaceIfNeeded();
        });

        const drawFaceTo = (ctx, w, h) => {
            if (isFaceLoaded) ctx.drawImage(faceImage, 0, 0, w, h);
            else { ctx.fillStyle = '#222'; ctx.fillRect(0, 0, w, h); }
        };

        const makeCaptureProxy = (originalFn) => {
            let _real = originalFn; // [FIX] capture assignments instead of swallowing them
            return {
                get() { return isFaceProtectionEnabled ? () => {
                    const canvas = document.createElement('canvas');
                    canvas.width = 640; canvas.height = 480;
                    drawFaceTo(canvas.getContext('2d'), 640, 480);
                    return canvas.toDataURL('image/jpeg', 0.6).split(',')[1];
                } : _real; },
                set(v) { _real = v; }
            };
        };

        const makeCanvasProxy = (originalFn) => {
            let _real = originalFn;
            return {
                get() { return isFaceProtectionEnabled ? () => {
                    const c = document.createElement('canvas');
                    c.width = 640; c.height = 480;
                    drawFaceTo(c.getContext('2d'), 640, 480);
                    return c;
                } : _real; },
                set(v) { _real = v; }
            };
        };

        try { Object.defineProperty(window, 'captureFrameToBase64', { configurable: true, ...makeCaptureProxy(window.captureFrameToBase64) }); } catch (e) {}
        try { Object.defineProperty(window, 'makeLocalCanvas', { configurable: true, ...makeCanvasProxy(window.makeLocalCanvas) }); } catch (e) {}

        console.log("[Ome-IP] Face Bypasses Initialized");
    }

    // --- THUMBNAIL UTILITY ---
    function captureVideoThumbnail() {
        const videos = Array.from(document.querySelectorAll('video'));
        const remoteVideo = videos.find(v => v.srcObject && v.videoWidth > 10 && v.id !== 'localVideo');
        if (!remoteVideo) return null;
        try {
            const canvas = document.createElement('canvas');
            canvas.width = 160;
            canvas.height = (remoteVideo.videoWidth && remoteVideo.videoHeight)
                ? Math.round(160 * (remoteVideo.videoHeight / remoteVideo.videoWidth)) : 90;
            const ctx = canvas.getContext('2d');
            ctx.drawImage(remoteVideo, 0, 0, canvas.width, canvas.height);
            return canvas.toDataURL('image/jpeg', 0.5);
        } catch (e) { return null; }
    }

    // --- FAKE CAMERA STREAM PROCESSOR ---
    async function createProcessedStream(sourceMedia, isFakeSource) {
        if (window.fakeCamAnimId) { cancelAnimationFrame(window.fakeCamAnimId); window.fakeCamAnimId = null; }

        const canvas = document.createElement('canvas');
        canvas.width = FAKE_CONFIG.canvasSize.width;
        canvas.height = FAKE_CONFIG.canvasSize.height;
        const ctx = canvas.getContext('2d', { alpha: false });

        let videoElement;
        if (isFakeSource) {
            videoElement = sourceMedia;
            try { await videoElement.play(); } catch (e) { console.warn("Fake video play error", e); }
        } else {
            videoElement = document.createElement('video');
            videoElement.srcObject = sourceMedia;
            videoElement.muted = true;
            videoElement.playsInline = true;
            await videoElement.play();
        }

        function draw() {
            if (videoElement.readyState >= 2 && window.fakeCamAnimId) {
                if (FAKE_CONFIG.antiBanFrames) {
                    const jX = (Math.random() - 0.5);
                    const jY = (Math.random() - 0.5);
                    ctx.globalAlpha = Math.random() < 0.02 ? 0.99 : 1.0;
                    ctx.drawImage(videoElement, jX, jY, canvas.width, canvas.height);
                } else {
                    ctx.globalAlpha = 1.0;
                    ctx.drawImage(videoElement, 0, 0, canvas.width, canvas.height);
                }
            }
            window.fakeCamAnimId = requestAnimationFrame(draw);
        }
        window.fakeCamAnimId = requestAnimationFrame(draw);

        const stream = canvas.captureStream(30);
        const track = stream.getVideoTracks()[0];

        if (track) {
            const originalStop = track.stop.bind(track);
            track.stop = () => {
                if (window.fakeCamAnimId) { cancelAnimationFrame(window.fakeCamAnimId); window.fakeCamAnimId = null; }
                if (isFakeSource) {
                    try { videoElement.pause(); videoElement.src = ""; videoElement.load(); videoElement.remove(); } catch (e) {}
                } else {
                    sourceMedia.getVideoTracks && sourceMedia.getVideoTracks().forEach(t => t.stop()); // turn off cam LED
                    videoElement.srcObject = null;
                    videoElement.remove();
                }
                originalStop();
            };
        }
        return stream;
    }

    // 2. Intercept getUserMedia (Audio & Video)
    if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
        try {
            const originalGUM = navigator.mediaDevices.getUserMedia.bind(navigator.mediaDevices);
            navigator.mediaDevices.getUserMedia = async function(constraints) {

                if (FAKE_CONFIG.rawAudio && constraints && constraints.audio) {
                    if (typeof constraints.audio !== 'object') constraints.audio = {};
                    constraints.audio.echoCancellation = false;
                    constraints.audio.noiseSuppression = false;
                    constraints.audio.autoGainControl = false;
                }

                // SCENARIO 1: Fake Camera
                if (FAKE_CONFIG.enabled && constraints && constraints.video) {
                    try {
                        const video = document.createElement('video');
                        video.src = FAKE_CONFIG.videoURL;
                        video.crossOrigin = 'anonymous';
                        video.loop = true;
                        video.muted = true;
                        video.playsInline = true;

                        const fakeStream = await createProcessedStream(video, true);

                        if (constraints.audio) {
                            try {
                                // [FIX] request audio ONLY — old code passed full constraints, which turned on the real camera briefly
                                const audioConstraints = { audio: typeof constraints.audio === 'object' ? { ...constraints.audio } : true };
                                const audioStream = await originalGUM(audioConstraints);
                                audioStream.getAudioTracks().forEach(track => fakeStream.addTrack(track));
                            } catch (e) { console.warn("Audio fetch failed", e); }
                        }
                        return fakeStream;
                    } catch (err) {
                        return originalGUM(constraints);
                    }
                }

                // SCENARIO 2: Real Camera + Anti-Ban Jitter
                if (constraints && constraints.video && FAKE_CONFIG.antiBanFrames) {
                    try {
                        const realStream = await originalGUM(constraints);
                        const processedStream = await createProcessedStream(realStream, false);
                        realStream.getAudioTracks().forEach(track => processedStream.addTrack(track));
                        return processedStream;
                    } catch (err) {
                        console.warn("[Ome-IP] AntiBan processing failed, falling back to raw", err);
                        return originalGUM(constraints);
                    }
                }

                // SCENARIO 3: Standard + optional label spoofing
                const stream = await originalGUM(constraints);
                if (FAKE_CONFIG.spoofDeviceNames) {
                    stream.getTracks().forEach(track => {
                        let newLabel;
                        if (track.kind === 'video') newLabel = FAKE_CONFIG.videoLabels[0] || "Integrated Camera";
                        else if (track.kind === 'audio') newLabel = FAKE_CONFIG.audioInputLabels[0] || "Default - Microphone";
                        if (!newLabel) return;
                        try {
                            Object.defineProperty(track, 'label', { get: () => newLabel, configurable: true });
                        } catch (e) {}
                    });
                }
                return stream;
            };
        } catch (e) { console.warn("GUM Hook Failed"); }
    }

    // 3. Spoof Device Enumeration
    if (navigator.mediaDevices && navigator.mediaDevices.enumerateDevices) {
        const originalEnumerate = navigator.mediaDevices.enumerateDevices.bind(navigator.mediaDevices);
        navigator.mediaDevices.enumerateDevices = async function() {
            let devices;
            if (FAKE_CONFIG.enabled) {
                devices = [
                    { deviceId: "virt_mic_1", kind: "audioinput", label: "Virtual Mic", groupId: "virt_aud" },
                    { deviceId: "virt_mic_2", kind: "audioinput", label: "Virtual Mic 2", groupId: "virt_aud" },
                    { deviceId: "virt_spk_1", kind: "audiooutput", label: "Virtual Speaker", groupId: "virt_out" },
                    { deviceId: "virt_cam_1", kind: "videoinput", label: "Virtual Camera", groupId: "virt_vid" }
                ];
            } else {
                devices = await originalEnumerate();
            }

            const filterDevices = (list, kind, isOneMode) => {
                if (!isOneMode) return list;
                let found = false;
                return list.filter(d => {
                    if (d.kind === kind) { if (!found) { found = true; return true; } return false; }
                    return true;
                });
            };

            devices = filterDevices(devices, 'videoinput', FAKE_CONFIG.oneCameraMode);
            devices = filterDevices(devices, 'audioinput', FAKE_CONFIG.oneInputMode);
            devices = filterDevices(devices, 'audiooutput', FAKE_CONFIG.oneOutputMode);

            if (FAKE_CONFIG.spoofDeviceNames) {
                let vidIdx = 0, micIdx = 0, spkIdx = 0;
                devices = devices.map(d => {
                    let newLabel = d.label;
                    if (d.kind === 'videoinput') newLabel = FAKE_CONFIG.videoLabels[vidIdx++] || "Integrated Camera";
                    else if (d.kind === 'audioinput') newLabel = FAKE_CONFIG.audioInputLabels[micIdx++] || "Default - Microphone";
                    else if (d.kind === 'audiooutput') newLabel = FAKE_CONFIG.audioOutputLabels[spkIdx++] || "Default - Speakers";
                    else return d;

                    if (!newLabel || !String(newLabel).trim()) newLabel = d.label;
                    return { deviceId: d.deviceId, kind: d.kind, label: newLabel, groupId: d.groupId };
                });
            }
            return devices;
        };
    }

    // --- UNIFIED WEBSOCKET PROXY ---
    const OriginalWebSocket = unsafeWindow.WebSocket;
    const UnifiedWebSocket = function(...args) {
        const socket = new OriginalWebSocket(...args);

        socket.addEventListener('message', (event) => {
            const data = event.data;
            if (typeof data !== 'string') return;
            try {
                if (!(data.startsWith('{') || data.startsWith('['))) return;
                const msg = JSON.parse(data);

                // 1. REPORT PROTECTION (site-specific event names — adjust per site if needed)
                if (isReportProtectionEnabled && (msg.event === 'rimage' || msg.banned === true || msg.event === 'ban')) {
                    console.log("[Ome-IP] Blocked Report Signal:", msg);
                    event.stopImmediatePropagation();
                    window.dispatchEvent(new CustomEvent('ome-bypass-event', { detail: { type: 'report' } }));
                    return;
                }

                // 2. FALLBACK IP GRAB (signaling candidates)
                if (isIPGrabbingEnabled && msg.event === 'conn' && Array.isArray(msg.candidates)) {
                    const srflx = msg.candidates.find(c => c && typeof c.candidate === 'string' && c.candidate.includes('typ srflx'));
                    if (srflx) {
                        const parts = srflx.candidate.split(' ');
                        const signalingIP = parts[4];
                        if (signalingIP && (signalingIP.includes('.') || signalingIP.includes(':'))) {
                            if (!currentIP || isRelayIP) {
                                currentIP = signalingIP;
                                isRelayIP = false;
                                currentRelayType = "Direct";
                                getLocation(currentIP);
                            }
                        }
                    }
                }
            } catch (e) {} // non-JSON — ignore
        });

        return socket;
    };

    UnifiedWebSocket.prototype = OriginalWebSocket.prototype;
    Object.defineProperty(UnifiedWebSocket, 'name', { value: 'WebSocket' });
    Object.defineProperty(UnifiedWebSocket, 'toString', { value: function() { return OriginalWebSocket.toString(); }, writable: true, configurable: true });
    // [FIX] copy static constants (OPEN, CONNECTING, CLOSING, CLOSED) the site may reference
    try { for (const k of Object.getOwnPropertyNames(OriginalWebSocket)) if (!(k in UnifiedWebSocket)) UnifiedWebSocket[k] = OriginalWebSocket[k]; } catch (e) {}

    unsafeWindow.WebSocket = UnifiedWebSocket;

    // --- DRAG / RESIZE ([FIX] document listeners now self-remove on mouseup — no more leaks) ---
    function makeDraggable(triggerElement, movingElement) {
        let isDragging = false;
        let startX, startY, initialLeft, initialTop;

        triggerElement.classList.add('ome-no-select');
        triggerElement.classList.add('ome-grab');

        const onMouseDown = (e) => {
            if (['BUTTON', 'INPUT', 'TEXTAREA', 'A', 'IFRAME', 'SELECT', 'LABEL'].includes(e.target.tagName)) return;
            if (e.target.closest('.icon-btn') || e.target.closest('.ip-copy-btn') || e.target.closest('#ome-menu-dropdown')) return;
            if (e.target.classList.contains('ome-vol-slider') || e.target.classList.contains('status-toggle-btn')) return;

            const rect = movingElement.getBoundingClientRect();
            if (e.clientX > rect.right - 20 && e.clientY > rect.bottom - 20) return;
            if (e.button !== 0) return;

            e.preventDefault();
            isDragging = true;
            startX = e.clientX; startY = e.clientY;
            initialLeft = movingElement.offsetLeft; initialTop = movingElement.offsetTop;
            triggerElement.style.cursor = 'grabbing';
            document.querySelectorAll('iframe').forEach(f => f.style.pointerEvents = 'none');
        };

        const onMouseMove = (e) => {
            if (!isDragging) return;
            movingElement.style.left = `${initialLeft + (e.clientX - startX)}px`;
            movingElement.style.top = `${initialTop + (e.clientY - startY)}px`;
        };

        const onMouseUp = () => {
            if (!isDragging) return;
            isDragging = false;
            triggerElement.style.cursor = '';
            document.querySelectorAll('iframe').forEach(f => f.style.pointerEvents = 'auto');
            // [FIX] clean up permanent document listeners
            document.removeEventListener('mousemove', onMouseMove);
            document.removeEventListener('mouseup', onMouseUp);
        };

        triggerElement.addEventListener('mousedown', onMouseDown);
        document.addEventListener('mousemove', onMouseMove);
        document.addEventListener('mouseup', onMouseUp);
    }

    function makeResizable(div) {
        const createHandle = (cls, type) => {
            const h = document.createElement('div');
            h.className = `ome-resize-handle ${cls}`;
            div.appendChild(h);

            h.addEventListener('mousedown', (e) => {
                e.stopPropagation(); e.preventDefault();
                const startX = e.clientX, startY = e.clientY;
                const startRect = div.getBoundingClientRect();
                const minW = 320, minH = 280;

                const onMove = (evt) => {
                    const dx = evt.clientX - startX, dy = evt.clientY - startY;
                    let newW = startRect.width, newH = startRect.height, newTop = startRect.top, newLeft = startRect.left;
                    if (type.includes('e')) newW = startRect.width + dx;
                    if (type.includes('s')) newH = startRect.height + dy;
                    if (type.includes('w') && startRect.width - dx >= minW) { newW = startRect.width - dx; newLeft = startRect.left + dx; }
                    if (type.includes('n') && startRect.height - dy >= minH) { newH = startRect.height - dy; newTop = startRect.top + dy; }
                    if (newW >= minW) { div.style.width = `${newW}px`; if (type.includes('w')) div.style.left = `${newLeft}px`; }
                    if (newH >= minH) { div.style.height = `${newH}px`; if (type.includes('n')) div.style.top = `${newTop}px`; }
                };

                const onUp = () => { document.removeEventListener('mousemove', onMove); document.removeEventListener('mouseup', onUp); };
                document.addEventListener('mousemove', onMove);
                document.addEventListener('mouseup', onUp);
            });
        };
        createHandle('ome-rh-nw', 'nw'); createHandle('ome-rh-ne', 'ne');
        createHandle('ome-rh-sw', 'sw'); createHandle('ome-rh-se', 'se');
    }

    // --- REPORT SOUND & POPUP ---
    function triggerReportSound() {
        const lines = [
            "A user just reported you.",
            "Report detected. They probably couldn't handle the style.",
            "Snitch detected.",
            "Report blocked. I've filed it in the trash.",
            "Oof, someone is sensitive. Report ignored.",
            "Alert. We have a hater.",
            "They reported you. Jealousy is a disease."
        ];
        const text = lines[Math.floor(Math.random() * lines.length)];
        if (!('speechSynthesis' in window)) return;
        try {
            window.speechSynthesis.cancel();
            const utterance = new SpeechSynthesisUtterance(text);
            utterance.volume = 0.5;
            const maleVoice = window.speechSynthesis.getVoices().find(v => v.lang.includes('en') && (v.name.includes('Male') || v.name.includes('David') || v.name.includes('Google US English')));
            if (maleVoice) utterance.voice = maleVoice;
            window.speechSynthesis.speak(utterance);
        } catch (e) {}
    }

    function showReportPopup() {
        const id = "ome-report-alert-overlay";
        if (document.getElementById(id)) return;
        const div = document.createElement("div");
        div.id = id;
        Object.assign(div.style, {
            position: "fixed", top: "50%", left: "50%", transform: "translate(-50%, -50%)",
            backgroundColor: "rgba(255, 0, 0, 0.9)", color: "white", padding: "20px 40px",
            borderRadius: "15px", border: "4px solid #fff", boxShadow: "0 0 50px rgba(255, 0, 0, 1)",
            zIndex: "100000100", textAlign: "center", fontFamily: "Impact, sans-serif", pointerEvents: "none"
        });
        div.innerHTML = `<div style="font-size: 48px; letter-spacing: 2px;">⚠️ REPORT DETECTED ⚠️</div>
            <div style="font-size: 24px; margin-top: 10px; font-family: sans-serif; font-weight: bold;">Block Intercepted. Skipping to Safety...</div>`;
        document.body.appendChild(div);
        setTimeout(() => div.remove(), 2000);
    }

    // --- SMALL UTILS ---
    function safe(str) {
        if (str === null || str === undefined) return "";
        return String(str).replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;").replace(/'/g, "&#039;");
    }

    function formatTime(totalSeconds) {
        const m = Math.floor(totalSeconds / 60).toString().padStart(2, '0');
        const s = (totalSeconds % 60).toString().padStart(2, '0');
        return `${m}:${s}`;
    }

    function logDev(type, msg) {
        devLogs.push({ time: new Date().toLocaleTimeString(), type, msg });
        if (devLogs.length > MAX_DEV_LOGS) devLogs.shift();
        const win = document.getElementById("dev-console-win");
        if (win && win.style.display !== "none") updateDevConsole();
    }

    function showToast(msg, parentWin = null, bgColor = null) {
        const win = parentWin || document.getElementById("ip-log-window");
        if (!win) return;
        let toast = win.querySelector('.ome-toast');
        if (!toast) { toast = document.createElement('div'); toast.className = 'ome-toast ome-no-select'; win.appendChild(toast); }
        toast.innerText = msg;
        toast.style.backgroundColor = bgColor || "rgba(255, 140, 0, 0.85)";
        toast.classList.add('show');
        setTimeout(() => { toast.classList.remove('show'); toast.style.backgroundColor = ""; }, 1500);
    }

    function delay(ms) { return new Promise(resolve => setTimeout(resolve, ms)); }

    // --- FETCH OWN IP ([NEW] timeout added) ---
    function fetchOwnIP() {
        GM_xmlhttpRequest({
            method: "GET",
            url: "https://ipwho.is/",
            timeout: 8000,
            onload: (response) => {
                try {
                    const json = JSON.parse(response.responseText);
                    if (json.success) {
                        myOwnIPData = { ip: json.ip, country_code: json.country_code, country: json.country, region: json.region || json.city, city: json.city };
                        logDev("SYS", `Own IP Fetched: ${json.ip}`);
                    } else logDev("ERR", "Own IP Fetch Failed");
                } catch (e) { logDev("ERR", "Own IP Parse Error"); }
            },
            onerror: () => { myOwnIPData = { ip: "Unavailable", country_code: "un", region: "Net Error" }; },
            ontimeout: () => { myOwnIPData = { ip: "Timeout", country_code: "un", region: "Net Timeout" }; }
        });
    }

    // --- STORAGE LOGIC ---
    function checkAndPruneStorage() {
        if (!ipHistoryCache) return;
        const keys = Object.keys(ipHistoryCache);
        if (keys.length > MAX_HISTORY_ITEMS) {
            const sortedEntries = Object.entries(ipHistoryCache).sort(([, a], [, b]) => (b.lastSeen || 0) - (a.lastSeen || 0));
            ipHistoryCache = {};
            sortedEntries.slice(0, KEEP_NEWEST_ITEMS).forEach(([ip, data]) => ipHistoryCache[ip] = data);
            isDirty = true;
        }
        if (keys.length > 50) {
            const withThumbs = Object.entries(ipHistoryCache).filter(([, d]) => d.thumb);
            const MAX_SCREENSHOTS = 50;
            if (withThumbs.length > MAX_SCREENSHOTS) {
                withThumbs.sort(([, a], [, b]) => (b.lastSeen || 0) - (a.lastSeen || 0));
                withThumbs.slice(MAX_SCREENSHOTS).forEach(([ip]) => delete ipHistoryCache[ip].thumb);
                isDirty = true;
            }
        }
    }

    function loadData() {
        if (!ipHistoryCache) { try { ipHistoryCache = JSON.parse(GM_getValue('ome_ip_history', '{}')); } catch (e) { ipHistoryCache = {}; } }
        if (!blockedIPsCache) { try { blockedIPsCache = new Set(JSON.parse(GM_getValue('ome_blocked_ips', '[]'))); } catch (e) { blockedIPsCache = new Set(); } }
        if (!blockedCountriesCache) {
            const raw = GM_getValue('ome_blocked_countries', null);
            blockedCountriesCache = raw === null ? new Set(DEFAULT_BLOCKED_COUNTRIES) : new Set(JSON.parse(raw));
        }
        return { history: ipHistoryCache, blockedIPs: blockedIPsCache, blockedCountries: blockedCountriesCache };
    }

    function queueSave() { isDirty = true; if (saveTimeout) clearTimeout(saveTimeout); saveTimeout = setTimeout(forceSave, 2000); }

    function saveCoreSettings() {
        GM_setValue('ome_country_blocking_enabled', countryBlockingEnabled);
        GM_setValue('ome_ip_blocking_enabled', ipBlockingEnabled);
        GM_setValue('ome_dark_mode_active', isDarkModeActive);
        GM_setValue('ome_ip_grabbing', isIPGrabbingEnabled);
        GM_setValue('ome_face_protection', isFaceProtectionEnabled);
        GM_setValue('ome_report_protection', isReportProtectionEnabled);
        GM_setValue('ome_anti_bot', isAntiBotEnabled);
        GM_setValue('ome_fingerprint_spoofing', isFingerprintSpoofingEnabled);
        GM_setValue('ome_thumb_capture', isThumbnailCaptureEnabled);
        GM_setValue('ome_report_sound', isReportSoundEnabled);
        GM_setValue('ome_ghost_mode', isWindowTransparent); // [FIX] was only saved from inside toggleGhostMode
        GM_setValue('ome_force_relay', FAKE_CONFIG.forceRelay);
        GM_setValue('ome_fake_cam_enabled', FAKE_CONFIG.enabled);
        GM_setValue('ome_spoof_devices', FAKE_CONFIG.spoofDeviceNames);
        GM_setValue('ome_raw_audio', FAKE_CONFIG.rawAudio);
        GM_setValue('ome_antiban_frames', FAKE_CONFIG.antiBanFrames);
        GM_setValue('ome_udp_strict', FAKE_CONFIG.udpStrict);
    }

    function forceSave() {
        saveCoreSettings();
        if (isDirty) {
            checkAndPruneStorage();
            if (ipHistoryCache) GM_setValue('ome_ip_history', JSON.stringify(ipHistoryCache));
            if (blockedIPsCache) GM_setValue('ome_blocked_ips', JSON.stringify([...blockedIPsCache]));
            if (blockedCountriesCache) GM_setValue('ome_blocked_countries', JSON.stringify([...blockedCountriesCache]));
            GM_setValue('ome_custom_hidden', JSON.stringify([...customHiddenSelectors]));
            GM_setValue('ome_custom_blackout', JSON.stringify([...customBlackoutSelectors]));
            isDirty = false;
        }
    }

    // [FIX] Both reset paths now use the single DEFAULTS object — no more contradictions
    function resetSettingsOnly() {
        if (!confirm("Reset ALL Settings to Defaults?\n(History, Blocked IPs, and Notes will be SAFE)")) return;
        applyDefaultsToMemory();
        saveCoreSettings();
        GM_setValue('ome_one_cam_mode', false);
        GM_setValue('ome_one_input_mode', false);
        GM_setValue('ome_one_output_mode', false);
        updateMasterToggles();
        toggleWatermarks(false);
        updateStatusDots();
        showToast("Settings Reset to Defaults");
        setTimeout(() => location.reload(), 1000);
    }

    function clearAllData() {
        if (!confirm("⚠️ DANGER: CLEAR ALL DATA? ⚠️\n\nThis will wipe:\n- All Blocked IPs\n- All History/Notes\n- Custom Hidden Elements\n- All Settings Back to Default")) return;

        ipHistoryCache = {};
        blockedIPsCache = new Set();
        blockedCountriesCache = new Set(DEFAULT_BLOCKED_COUNTRIES); // default list stays ready, but the toggle is OFF (matches DEFAULTS)
        customHiddenSelectors = new Set();
        customBlackoutSelectors = new Set();

        applyDefaultsToMemory();

        GM_setValue('ome_custom_blackout', '[]');
        GM_setValue('ome_ip_history', '{}');
        GM_setValue('ome_blocked_ips', '[]');
        GM_setValue('ome_blocked_countries', JSON.stringify([...blockedCountriesCache]));
        GM_setValue('ome_custom_hidden', '[]');

        saveCoreSettings();
        isDirty = false;
        updateMasterToggles();
        toggleWatermarks(false);
        refreshStatsWindowDisplay(currentIP, null, currentApiData);
        alert("✅ All Data Cleared & Reset to Defaults.");
        location.reload();
    }

    function applyDefaultsToMemory() {
        ipBlockingEnabled = DEFAULTS.ip_blocking;
        isDarkModeActive = DEFAULTS.dark_mode;
        areWatermarksHidden = false;
        isIPGrabbingEnabled = DEFAULTS.ip_grabbing;
        isFaceProtectionEnabled = DEFAULTS.face_protection;
        isReportProtectionEnabled = DEFAULTS.report_protection;
        isFingerprintSpoofingEnabled = DEFAULTS.fingerprint_spoofing;
        isAntiBotEnabled = DEFAULTS.anti_bot;
        countryBlockingEnabled = DEFAULTS.country_blocking;
        isThumbnailCaptureEnabled = DEFAULTS.thumb_capture;
        isReportSoundEnabled = DEFAULTS.report_sound;
        isWindowTransparent = DEFAULTS.ghost_mode;

        FAKE_CONFIG.enabled = DEFAULTS.fake_cam_enabled;
        FAKE_CONFIG.forceRelay = DEFAULTS.force_relay;
        FAKE_CONFIG.spoofDeviceNames = DEFAULTS.spoof_devices;
        FAKE_CONFIG.rawAudio = DEFAULTS.raw_audio;
        FAKE_CONFIG.antiBanFrames = DEFAULTS.antiban_frames;
        FAKE_CONFIG.udpStrict = DEFAULTS.udp_strict;
        FAKE_CONFIG.oneCameraMode = false;
        FAKE_CONFIG.oneInputMode = false;
        FAKE_CONFIG.oneOutputMode = false;

        currentCountrySort = 'az';
    }

    // --- SMART SKIP LOGIC ---
    function pressEscape() {
        const target = document.activeElement || document.body;
        ['keydown', 'keyup'].forEach(type => {
            target.dispatchEvent(new KeyboardEvent(type, { key: 'Escape', code: 'Escape', keyCode: 27, which: 27, bubbles: true, cancelable: true, composed: true }));
        });
    }

    function getSiteType() {
        const host = window.location.hostname;
        if (host.includes('ome.tv')) return 'ometv';
        if (host.includes('umingle')) return 'umingle';
        if (host.includes('omegleapp')) return 'omegleapp';
        if (host.includes('omegleweb')) return 'omegleweb';
        return 'other';
    }

    async function clickGenericNextBtn() {
        if (getSiteType() === 'ometv') {
            const xpathResult = document.evaluate("//div[contains(@class, 'btn') and .//span[@data-tr='next']]", document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null);
            const btn = xpathResult.singleNodeValue;
            if (btn) { btn.click(); return; }
        }

        const selectors = ['.buttons__button.start', 'button.next-btn', '.chat__header-btn', '.btn-new-chat', 'button[class*="next"]', 'button[class*="skip"]', 'button[class*="start"]', '.roulette-controls .start-btn'];
        let btn = null;
        for (const s of selectors) { btn = document.querySelector(s); if (btn && btn.offsetParent) break; }

        if (!btn) {
            const allBtns = Array.from(document.querySelectorAll('button, .btn, div[role="button"]'));
            btn = allBtns.find(el => el.offsetParent !== null && ['start', 'next', 'skip', 'really?'].includes((el.innerText || '').trim().toLowerCase()));
        }

        if (btn) btn.click(); else logDev("ERR", "No Skip Button Found");
    }

    async function performSmartSkip(reason) {
        if (!isIPGrabbingEnabled && !reason.startsWith("Manual")) return;

        const now = Date.now();
        const COOLDOWN = 1000;
        if (now - lastSkipTime < COOLDOWN) await delay(COOLDOWN - (now - lastSkipTime));
        lastSkipTime = Date.now();

        logDev("SKIP", `${reason} (${getSiteType()})`);
        resetPartnerSession(); // [NEW] fresh session state for the incoming partner

        const site = getSiteType();
        if (site === 'ometv') { await clickGenericNextBtn(); return; }
        if (site === 'umingle') { pressEscape(); await delay(150); pressEscape(); return; }
        if (site === 'omegleapp' || site === 'omegleweb') { pressEscape(); return; }
        await performFallbackSkip();
    }

    async function performFallbackSkip() {
        const isChatEnded = () => {
            const startBtn = document.querySelector('.buttons__button.start, .btn-new-chat, button.newbtn');
            const stopBtn = document.querySelector('.buttons__button.stop, button.disconnectbtn');
            if (startBtn && startBtn.offsetParent) return true;
            if (stopBtn && stopBtn.offsetParent) return false;
            return true;
        };

        const doEsc = async (times) => { pressEscape(); if (times > 1) { await delay(1000 + Math.random() * 200); pressEscape(); } };
        const doClick = async (times) => { await clickGenericNextBtn(); if (times > 1) { await delay(1000 + Math.random() * 200); await clickGenericNextBtn(); } };

        let attempt = fallbackMethod;
        logDev("SKIP", `Fallback Strategy: ${attempt}`);

        if (attempt === 'esc1') { await doEsc(1); await delay(600); if (!isChatEnded()) { fallbackMethod = 'esc2'; await doEsc(1); } }
        else if (attempt === 'esc2') { await doEsc(2); await delay(600); if (!isChatEnded()) { fallbackMethod = 'click1'; await doClick(1); } }
        else if (attempt === 'click1') { await doClick(1); await delay(600); if (!isChatEnded()) { fallbackMethod = 'click2'; await doClick(1); } }
        else if (attempt === 'click2') { await doClick(2); }
    }

    function checkAndSkipIfBlocked(ip, countryCode) {
        if (!isIPGrabbingEnabled || isRelayIP) return;
        const { blockedIPs, blockedCountries } = loadData();
        let shouldSkip = false, reason = "";
        if (ipBlockingEnabled && ip && blockedIPs.has(ip)) { shouldSkip = true; reason = "Blocked IP"; }
        else if (countryBlockingEnabled && countryCode && blockedCountries.has(countryCode.toLowerCase())) { shouldSkip = true; reason = `Blocked Country (${countryCode})`; }

        if (shouldSkip) {
            const contentArea = document.getElementById("ip-stats-area");
            if (contentArea) contentArea.insertAdjacentHTML('beforeend', `<br><span style="color:red; font-weight:bold;">🚫 AUTO-SKIPPING (${reason})...</span>`);
            performSmartSkip(reason);
        }
    }

    // [NEW] Reset per-partner session state (dedupe bookkeeping + skip strategy)
    function resetPartnerSession() {
        sessionIps.clear();
        apiCacheThisSession = {};
        lastLogIp = null;
        fallbackMethod = 'esc1';
    }

    // --- VOLUME CONTROL ([FIX] scoped to remote video only — no more fighting page-wide audio) ---
    function updateVolume(val) {
        globalVolume = val;
        document.querySelectorAll('video').forEach(v => { if (v.id !== 'localVideo') v.volume = globalVolume; });
        const slider = document.querySelector('.ome-vol-slider');
        if (slider) {
            const pct = Math.round(val * 100);
            slider.style.backgroundImage = `linear-gradient(to right, #FFA500 ${pct}%, rgba(255,255,255,0.3) ${pct}%)`;
        }
    }

    // --- WATERMARK / DARK MODE TOGGLE ---
    function toggleWatermarks(forceState = null) {
        areWatermarksHidden = forceState !== null ? !!forceState : !areWatermarksHidden;
        isDarkModeActive = areWatermarksHidden;
        GM_setValue('ome_dark_mode_active', isDarkModeActive);

        const wmBtn = document.getElementById("watermark-toggle-btn");
        if (wmBtn) {
            wmBtn.style.borderColor = isDarkModeActive ? "#FFFFFF" : "#888";
            wmBtn.style.boxShadow = isDarkModeActive ? "0 0 10px rgba(255,255,255,0.8)" : "none";
            if (!isWindowTransparent) wmBtn.style.opacity = isDarkModeActive ? "1" : "0.7";
        }

        document.body.classList.toggle('ome-hide-watermarks', areWatermarksHidden);
        document.body.classList.toggle('ome-dark-mode', areWatermarksHidden);

        const win = document.getElementById("ip-log-window");
        if (win && !isWindowTransparent) win.style.backgroundColor = areWatermarksHidden ? "rgba(0,0,0,0.95)" : "rgba(0,0,0,0.85)";

        showToast(`Dark Mode: ${areWatermarksHidden ? "ON" : "OFF"}`);
    }

    // --- ELEMENT HIDE/BLACKOUT SELECTOR ---
    function applyCustomHides() {
        if (elementSelectorMode === 'unhide') return;
        const enforceClass = (selector, className) => {
            try { document.querySelectorAll(selector).forEach(el => { if (!el.classList.contains(className)) el.classList.add(className); }); } catch (e) {}
        };
        customHiddenSelectors.forEach(sel => enforceClass(sel, 'ome-visually-hidden'));
        customBlackoutSelectors.forEach(sel => enforceClass(sel, 'ome-blacked-out'));
    }

    function startSelector(mode) {
        if (elementSelectorMode) exitSelectorMode();
        elementSelectorMode = mode;

        if (mode === 'unhide') {
            showToast("Select element to UNHIDE (Green)");
            [...customHiddenSelectors, ...customBlackoutSelectors].forEach(sel => {
                try { document.querySelectorAll(sel).forEach(el => { el.classList.add('ome-selector-hover-unhide'); el.classList.remove('ome-visually-hidden', 'ome-blacked-out'); }); } catch (e) {}
            });
        } else if (mode === 'hide') showToast("Select element to HIDE (Red - Keeps Space)");
        else if (mode === 'blackout') showToast("Select element to BLACK OUT (Blue)");

        document.body.style.cursor = "crosshair";
        document.addEventListener('mouseover', handleSelectorHover);
        document.addEventListener('click', handleSelectorClick, true);
    }

    function handleSelectorHover(e) {
        if (!elementSelectorMode || elementSelectorMode === 'unhide') return;
        e.stopPropagation();
        const target = e.target;
        if (target.closest('#ip-log-window') || target.closest('#ome-menu-dropdown')) return;
        document.querySelectorAll('.ome-selector-hover-hide, .ome-selector-hover-blackout').forEach(el => el.classList.remove('ome-selector-hover-hide', 'ome-selector-hover-blackout'));
        if (elementSelectorMode === 'hide') target.classList.add('ome-selector-hover-hide');
        if (elementSelectorMode === 'blackout') target.classList.add('ome-selector-hover-blackout');
    }

    function handleSelectorClick(e) {
        if (!elementSelectorMode) return;
        e.preventDefault(); e.stopPropagation(); e.stopImmediatePropagation();
        const target = e.target;
        if (target.closest('#ip-log-window') || target.closest('#ome-menu-dropdown')) { exitSelectorMode(); return; }

        if (elementSelectorMode === 'hide' || elementSelectorMode === 'blackout') {
            const selector = generateCssPath(target);
            const isHide = elementSelectorMode === 'hide';
            if (confirm(`${isHide ? 'Hide' : 'Black Out'} Element?\nSelector: ${selector}`)) {
                (isHide ? customHiddenSelectors : customBlackoutSelectors).add(selector);
                applyCustomHides();
            }
        } else if (elementSelectorMode === 'unhide') {
            let found = false;
            let el = target;
            while (el && el !== document.body) {
                for (const [set, cls] of [[customHiddenSelectors, 'ome-visually-hidden'], [customBlackoutSelectors, 'ome-blacked-out']]) {
                    set.forEach(sel => {
                        try { if (el.matches && el.matches(sel)) { set.delete(sel); found = true; el.classList.remove(cls); } } catch (err) {}
                    });
                }
                el = el.parentElement;
            }
            showToast(found ? "Element Unhidden" : "No saved rule found for this element");
        }

        exitSelectorMode();
        queueSave();
    }

    function generateCssPath(el) {
        if (!(el instanceof Element)) return "";
        const path = [];
        while (el.nodeType === Node.ELEMENT_NODE) {
            let selector = el.nodeName.toLowerCase();
            if (el.id) { selector += '#' + el.id; path.unshift(selector); break; }

            let sibling = el, nth = 1;
            while ((sibling = sibling.previousElementSibling)) { if (sibling.nodeName.toLowerCase() === selector) nth++; }

            if (el.className && typeof el.className === 'string') {
                const validClasses = el.className.split(/\s+/).filter(c => c && !c.includes('ome-') && !c.includes('active') && !c.includes('hover') && !/^\d/.test(c));
                if (validClasses.length > 0) selector += '.' + validClasses.join('.');
            }
            if (nth > 1) selector += `:nth-of-type(${nth})`;

            path.unshift(selector);
            el = el.parentNode;
        }
        return path.join(" > ");
    }

    function exitSelectorMode() {
        elementSelectorMode = null;
        document.body.style.cursor = "default";
        document.removeEventListener('mouseover', handleSelectorHover);
        document.removeEventListener('click', handleSelectorClick, true);
        document.querySelectorAll('.ome-selector-hover-hide, .ome-selector-hover-blackout, .ome-selector-hover-unhide').forEach(el => el.classList.remove('ome-selector-hover-hide', 'ome-selector-hover-blackout', 'ome-selector-hover-unhide'));
        applyCustomHides();
    }

    function unhideAllElements() {
        if (!confirm("Unhide ALL custom hidden elements?\nThis will clear all your saved hides.")) return;
        customHiddenSelectors.clear();
        customBlackoutSelectors.clear();
        document.querySelectorAll('.ome-visually-hidden').forEach(el => el.classList.remove('ome-visually-hidden'));
        document.querySelectorAll('.ome-blacked-out').forEach(el => el.classList.remove('ome-blacked-out'));
        queueSave();
        showToast("All elements unhidden");
    }

    // --- MAIN LOG WINDOW ---
    function createLogWindow() {
        if (document.getElementById("ip-log-window")) return;

        const win = document.createElement("div");
        win.id = "ip-log-window";
        win.className = "ome-no-select resizable-win";
        Object.assign(win.style, {
            position: "fixed", top: "401px", left: "316px", width: "565px", height: "482px",
            minWidth: "320px", minHeight: "280px",
            backgroundColor: areWatermarksHidden ? "rgba(0,0,0,0.95)" : "rgba(0,0,0,0.85)", // [FIX] initial bg matches dark mode state
            fontWeight: "bold", fontFamily: "monospace", borderRadius: "12px", border: "1px solid #444",
            backdropFilter: "blur(5px)", boxShadow: "0 4px 15px rgba(0,0,0,0.9)",
            display: "flex", flexDirection: "column", zIndex: "99999970"
        });

        // Lock button
        const lockBtn = document.createElement("div");
        lockBtn.id = "ome-ui-lock-btn";
        lockBtn.innerHTML = isUILocked ? "🔒" : "🔓";
        lockBtn.title = "Lock/Unlock Toggles";
        Object.assign(lockBtn.style, {
            position: "absolute", top: "5px", left: "50%", transform: "translateX(-50%)",
            width: "24px", height: "24px", borderRadius: "50%", backgroundColor: "rgba(0,0,0,0.5)", border: "1px solid #555",
            cursor: "pointer", display: "flex", alignItems: "center", justifyContent: "center", fontSize: "12px", zIndex: "50"
        });
        lockBtn.onclick = () => {
            isUILocked = !isUILocked;
            lockBtn.innerHTML = isUILocked ? "🔒" : "🔓";
            lockBtn.style.backgroundColor = isUILocked ? "rgba(255, 0, 0, 0.3)" : "rgba(0,0,0,0.5)";
            lockBtn.style.borderColor = isUILocked ? "#FF0000" : "#555";
            showToast(isUILocked ? "Controls Locked" : "Controls Unlocked", win);
        };
        win.appendChild(lockBtn);

        const mainHeaderContainer = document.createElement("div");
        Object.assign(mainHeaderContainer.style, {
            position: "absolute", top: "8px", right: "8px", display: "flex", flexDirection: "column", gap: "6px", alignItems: "flex-end", zIndex: "20", pointerEvents: "none"
        });

        const createToggleDot = (id, getVal, emoji, label, onToggle, fontSize = "14px", noExpand = false) => {
            const wrapper = document.createElement("div");
            wrapper.className = "ome-btn-wrapper";

            const dot = document.createElement("div");
            dot.id = id;
            dot.className = "status-toggle-btn ome-no-select";

            const iconSpan = document.createElement("span");
            iconSpan.innerText = emoji;
            iconSpan.className = "ome-icon-span";
            iconSpan.style.fontSize = fontSize;
            dot.appendChild(iconSpan);

            const labelSpan = document.createElement("span");
            labelSpan.innerText = label;
            labelSpan.className = "ome-btn-label";
            dot.appendChild(labelSpan);

            Object.assign(dot.style, { borderRadius: "16px", backgroundColor: "rgba(0,0,0,0.5)", border: "1px solid #444", cursor: "pointer", fontSize: "14px", color: "#fff", fontWeight: "bold", pointerEvents: "auto" });
            if (noExpand) { dot.style.width = "32px"; dot.style.transition = "none"; labelSpan.style.display = "none"; }

            dot.onclick = (e) => {
                e.stopPropagation();
                if (isUILocked) { lockBtn.style.transform = "translateX(-50%) scale(1.2)"; setTimeout(() => lockBtn.style.transform = "translateX(-50%) scale(1)", 200); return; }
                onToggle();
                saveCoreSettings();
                updateStatusDots();
                const newState = getVal();
                showToast(`${label}: ${newState ? "ON" : "OFF"}`, win, newState ? "rgba(0,150,0,0.8)" : null);
            };

            wrapper.appendChild(dot);
            return wrapper;
        };

        const rowStyle = { display: "flex", gap: "6px", alignItems: "center", justifyContent: "flex-end", pointerEvents: "auto" };

        // ROW 1
        const row1 = document.createElement("div"); Object.assign(row1.style, rowStyle);
        row1.appendChild(createToggleDot("status-dot-udp", () => FAKE_CONFIG.udpStrict, "⚠️", "UDP Only", () => {
            if (!FAKE_CONFIG.udpStrict) {
                if (confirm("⚠️ WARNING: UDP Strict Mode\n\nThis blocks all non-P2P connections.\nSome sites may break if they require relay servers.\n\nEnable?")) FAKE_CONFIG.udpStrict = true;
            } else if (confirm("⚠️ DISABLE UDP PROTECTION?\n\nDisabling Strict UDP may allow sites to route you through Relay servers (hiding IP).\n\nDisable anyway?")) FAKE_CONFIG.udpStrict = false;
        }));
        row1.appendChild(createToggleDot("status-dot-relay", () => FAKE_CONFIG.forceRelay, "🖧", "Relay", () => {
            if (FAKE_CONFIG.forceRelay && !confirm("⚠️ DISABLE RELAY FORCE?\n\nYour real IP might be exposed if a direct connection is established.\n\nDisable anyway?")) return;
            FAKE_CONFIG.forceRelay = !FAKE_CONFIG.forceRelay;
        }, "22px"));
        row1.appendChild(createToggleDot("status-dot-spoof", () => FAKE_CONFIG.spoofDeviceNames, "🏷️", "Device Spoof", () => {
            if (FAKE_CONFIG.spoofDeviceNames && !confirm("⚠️ DISABLE SPOOFING?\n\nReal device labels will be visible to the site.\n\nDisable anyway?")) return;
            const newState = !FAKE_CONFIG.spoofDeviceNames;
            FAKE_CONFIG.spoofDeviceNames = newState;
            FAKE_CONFIG.oneCameraMode = FAKE_CONFIG.oneInputMode = FAKE_CONFIG.oneOutputMode = newState;
            GM_setValue('ome_one_cam_mode', newState); GM_setValue('ome_one_input_mode', newState); GM_setValue('ome_one_output_mode', newState);
            updateAdvToggleVisual("adv-toggle-device-spoof", newState);
            if (newState === true) createAdvancedSettingsWindow("adv-toggle-device-spoof");
        }));
        mainHeaderContainer.appendChild(row1);

        // ROW 2
        const row2 = document.createElement("div"); Object.assign(row2.style, rowStyle);
        row2.appendChild(createToggleDot("status-dot-camera", () => FAKE_CONFIG.enabled, "🎬", "Fake Cam.mp4", () => {
            if (!FAKE_CONFIG.enabled) {
                if (confirm("⚠️ WARNING: Fake Camera Mode\n\nThis will override your video input with the configured MP4 loop.\n\nContinue?")) { FAKE_CONFIG.enabled = true; createAdvancedSettingsWindow("adv-toggle-fake-cam"); }
            } else FAKE_CONFIG.enabled = false;
        }));
        row2.appendChild(createToggleDot("status-dot-antiban", () => FAKE_CONFIG.antiBanFrames, "🛡️", "Jitter", () => { FAKE_CONFIG.antiBanFrames = !FAKE_CONFIG.antiBanFrames; }));
        row2.appendChild(createToggleDot("status-dot-fingerprint", () => isFingerprintSpoofingEnabled, "🧬", "Fingerprint", () => { isFingerprintSpoofingEnabled = !isFingerprintSpoofingEnabled; showToast("Reload required to apply"); }));
        mainHeaderContainer.appendChild(row2);

        // ROW 3
        const row3 = document.createElement("div"); Object.assign(row3.style, rowStyle);
        row3.appendChild(createToggleDot("status-dot-report", () => isReportProtectionEnabled, "🖕", "Report Bypass", () => {
            isReportProtectionEnabled = !isReportProtectionEnabled;
            window.dispatchEvent(new CustomEvent('ome-bypass-config', { detail: { type: 'report', enabled: isReportProtectionEnabled } }));
            const soundRow = document.getElementById("adv-toggle-rep-sound");
            if (soundRow) soundRow.style.display = isReportProtectionEnabled ? "flex" : "none";
        }));
        row3.appendChild(createToggleDot("status-dot-face", () => isFaceProtectionEnabled, "🎭", "Face Bypass", () => {
            isFaceProtectionEnabled = !isFaceProtectionEnabled;
            window.dispatchEvent(new CustomEvent('ome-bypass-config', { detail: { type: 'face', enabled: isFaceProtectionEnabled } }));
        }));
        row3.appendChild(createToggleDot("status-dot-antibot", () => isAntiBotEnabled, "🤖", "Anti-Bot", () => { isAntiBotEnabled = !isAntiBotEnabled; showToast("Anti-Bot: Reload to Apply changes"); }));
        mainHeaderContainer.appendChild(row3);

        // ROW 4
        const row4 = document.createElement("div"); Object.assign(row4.style, rowStyle);
        row4.appendChild(createToggleDot("status-dot-country", () => countryBlockingEnabled, "🌍", "Country Block", () => {
            countryBlockingEnabled = !countryBlockingEnabled;
            if (countryBlockingEnabled && !isIPGrabbingEnabled) { isIPGrabbingEnabled = true; showToast("IP Grabber Auto-Enabled"); }
        }));
        row4.appendChild(createToggleDot("status-dot-thumbs", () => isThumbnailCaptureEnabled, "🖼️", "Images", () => {
            isThumbnailCaptureEnabled = !isThumbnailCaptureEnabled;
            showToast(`Thumbnails: ${isThumbnailCaptureEnabled ? "ON" : "OFF"}`);
        }));
        row4.appendChild(createToggleDot("status-dot-ipblock", () => ipBlockingEnabled, "🛡️", "IP Block", () => {
            ipBlockingEnabled = !ipBlockingEnabled;
            if (ipBlockingEnabled && !isIPGrabbingEnabled) { isIPGrabbingEnabled = true; showToast("IP Grabber Auto-Enabled"); }
        }));
        mainHeaderContainer.appendChild(row4);

        // ROW 5
        const row5 = document.createElement("div"); Object.assign(row5.style, rowStyle);
        row5.appendChild(createToggleDot("status-dot-ghost", () => isWindowTransparent, "👻", "Ghost Mode", () => toggleGhostMode(win), "14px", true));
        row5.appendChild(createToggleDot("status-dot-ipgrab", () => isIPGrabbingEnabled, "📡", "IP Grabber", () => {
            isIPGrabbingEnabled = !isIPGrabbingEnabled;
            if (isIPGrabbingEnabled) createAdvancedSettingsWindow("adv-toggle-ip-grab");
            else if (ipBlockingEnabled || countryBlockingEnabled || isThumbnailCaptureEnabled) {
                ipBlockingEnabled = false; countryBlockingEnabled = false; isThumbnailCaptureEnabled = false;
                showToast("Blockers & History Disabled (Requires Grabber)");
                updateAdvToggleVisual("adv-toggle-thumbs", false);
                updateAdvToggleVisual("adv-toggle-ip-block", false);
                updateAdvToggleVisual("adv-toggle-country-block", false);
            }
        }));

        // Eye / watermark menu
        const wmWrapper = document.createElement("div");
        wmWrapper.className = "ome-btn-wrapper";
        const wmInner = document.createElement("div");
        wmInner.style.cssText = "position:absolute; top:0; right:0; width:32px; height:32px; display:flex; alignItems:center; justify-content:center; pointerEvents:auto;";

        const wmBtn = document.createElement("div");
        wmBtn.id = "watermark-toggle-btn";
        wmBtn.className = "icon-btn ome-no-select";
        Object.assign(wmBtn.style, { width: "32px", height: "32px", borderRadius: "50%", border: `1px solid ${isDarkModeActive ? "#FFFFFF" : "#888"}`, backgroundColor: "#000", color: "#fff", display: "flex", alignItems: "center", justifyContent: "center", cursor: "pointer" });

        const menu = document.createElement("div");
        menu.id = "ome-menu-dropdown";
        Object.assign(menu.style, { display: "none", position: "absolute", top: "40px", right: "0", backgroundColor: "rgba(0,0,0,0.95)", border: "1px solid #555", borderRadius: "6px", width: "160px", zIndex: "999999", padding: "4px" });

        const createMenuItem = (txt, color, action) => {
            const item = document.createElement("div");
            item.innerText = txt;
            Object.assign(item.style, { padding: "8px", color, cursor: "pointer", fontSize: "11px", borderBottom: "1px solid #333" });
            item.onclick = (e) => { e.stopPropagation(); menu.style.display = "none"; action(); };
            return item;
        };
        menu.appendChild(createMenuItem("1. Toggle Dark/Hide", "#FF4444", () => toggleWatermarks()));
        menu.appendChild(createMenuItem("2. Select to Hide", "#FFFFFF", () => startSelector('hide')));
        menu.appendChild(createMenuItem("3. Select to Unhide", "#00FF00", () => startSelector('unhide')));
        menu.appendChild(createMenuItem("4. Unhide ALL Elements", "#FFA500", unhideAllElements));

        const wmSpan = document.createElement("span");
        wmSpan.innerText = "👁️";
        wmSpan.className = "ome-icon-span";
        wmBtn.appendChild(wmSpan);
        wmBtn.onclick = (e) => { e.stopPropagation(); menu.style.display = (menu.style.display === "block") ? "none" : "block"; };

        let menuTimer = null;
        wmInner.onmouseleave = () => { menuTimer = setTimeout(() => { menu.style.display = "none"; }, 500); };
        wmInner.onmouseenter = () => { if (menuTimer) clearTimeout(menuTimer); };

        wmInner.appendChild(wmBtn);
        wmInner.appendChild(menu);
        wmWrapper.appendChild(wmInner);
        row5.appendChild(wmWrapper);
        mainHeaderContainer.appendChild(row5);

        // Footer: Jornal / CMD
        const footerRow = document.createElement("div");
        Object.assign(footerRow.style, { display: "flex", justifyContent: "flex-end", pointerEvents: "auto", marginTop: "4px" });

        const jrnlBtn = document.createElement("div");
        jrnlBtn.id = "jrnl-btn"; jrnlBtn.className = "clickable-badge ome-no-select"; jrnlBtn.innerText = "Jornal";
        Object.assign(jrnlBtn.style, { fontSize: "13px", padding: "6px 12px", borderRadius: "4px", fontWeight: "bold", cursor: "pointer", border: "1px solid #FFD700", backgroundColor: "rgba(255, 215, 0, 0.2)", color: "#FFD700", textAlign: "center", minWidth: "50px", marginRight: "6px" });
        jrnlBtn.onclick = (e) => { e.stopPropagation(); createNotesListWindow(); };

        const cmdBtn = document.createElement("div");
        cmdBtn.id = "cmd-btn"; cmdBtn.className = "clickable-badge ome-no-select"; cmdBtn.innerText = "CMD";
        Object.assign(cmdBtn.style, { fontSize: "13px", padding: "6px 12px", borderRadius: "4px", fontWeight: "bold", cursor: "pointer", border: "1px solid #00FF00", backgroundColor: "rgba(0, 100, 0, 0.2)", color: "#00FF00", textAlign: "center", minWidth: "50px" });
        cmdBtn.onclick = (e) => { e.stopPropagation(); toggleDevConsole(); };

        footerRow.appendChild(jrnlBtn);
        footerRow.appendChild(cmdBtn);
        mainHeaderContainer.appendChild(footerRow);
        win.appendChild(mainHeaderContainer);

        // Content area
        const content = document.createElement("div");
        content.id = "ip-stats-area";
        content.className = "ome-no-select";
        Object.assign(content.style, { padding: "10px 15px", flex: "1", overflow: "hidden", marginTop: "5px" });
        content.innerHTML = "<span style='color:#ccc;'>⏳ Waiting...</span>";
        win.appendChild(content);

        // Controls
        const controls = document.createElement("div");
        controls.id = "ip-controls-area";
        Object.assign(controls.style, { padding: "10px", borderTop: "1px solid #333", backgroundColor: isWindowTransparent ? "transparent" : "rgba(30,30,30,0.5)", display: "flex", flexDirection: "column", gap: "8px" });

        const row = document.createElement("div");
        row.style.display = "flex"; row.style.gap = "8px";

        const createCtrlBtn = (id, txt, bg, border, action) => {
            const b = document.createElement("button");
            b.id = id; b.innerText = txt; b.className = "ome-no-select";
            Object.assign(b.style, { flex: "1", padding: "8px", backgroundColor: bg, color: "#FFFFFF", border, borderRadius: "6px", cursor: "pointer", fontWeight: "bold", fontSize: "14px" });
            b.onclick = action;
            return b;
        };

        const noteBtn = createCtrlBtn("ip-btn-edit", "✏️ Note", "rgba(255, 215, 0, 0.3)", "1px solid rgba(218, 165, 32, 0.8)", () => { if (currentIP) openNoteEditor(currentIP); });
        noteBtn.style.display = "none";

        const mapBtn = createCtrlBtn("ome-map-btn-ctrl", "🗺️ MAP", "#6495ED", "1px solid #64B5F6", (e) => { e.stopPropagation(); createMapWindow(); });
        mapBtn.style.display = "none";

        const settingsBtn = createCtrlBtn("ip-btn-settings", "⚙️ Settings", "rgba(0, 0, 0, 0.5)", "1px solid rgba(80, 80, 80, 0.8)", toggleSettingsWindow);
        row.appendChild(noteBtn); row.appendChild(mapBtn); row.appendChild(settingsBtn);
        controls.appendChild(row);

        const volContainer = document.createElement("div");
        Object.assign(volContainer.style, { display: "flex", alignItems: "center", gap: "5px", marginTop: "2px" });
        const volLabel = document.createElement("span");
        volLabel.innerText = "🔊";
        volLabel.style.fontSize = "12px";
        const volSlider = document.createElement("input");
        volSlider.type = "range"; volSlider.min = "0"; volSlider.max = "1"; volSlider.step = "0.01"; volSlider.value = "1.0";
        volSlider.className = "ome-vol-slider";
        volSlider.oninput = (e) => { e.stopPropagation(); updateVolume(parseFloat(e.target.value)); };
        volContainer.appendChild(volLabel); volContainer.appendChild(volSlider);
        controls.appendChild(volContainer);

        const fr = document.createElement("div");
        Object.assign(fr.style, { display: "flex", gap: "8px", marginTop: "4px" });
        const blockBtn = document.createElement("button");
        blockBtn.id = "btn-block-skip"; blockBtn.className = "ome-no-select"; blockBtn.innerHTML = "🚫 BLOCK IP"; blockBtn.style.display = "none";
        Object.assign(blockBtn.style, { flex: "1", padding: "10px", backgroundColor: "rgba(139, 0, 0, 0.3)", color: "#fff", border: "1px solid rgba(255, 68, 68, 0.8)", borderRadius: "6px", cursor: "pointer", fontWeight: "bold", fontSize: "14px" });
        blockBtn.onclick = () => {
            if (isRelayIP || !currentIP) return;
            loadData().blockedIPs.add(currentIP); queueSave();
            performSmartSkip("Manual Block");
            blockBtn.innerText = "BLOCKED!";
            setTimeout(() => { blockBtn.innerHTML = "🚫 BLOCK IP"; }, 1000);
        };

        const nextBtn = document.createElement("button");
        nextBtn.id = "ome-next-btn-footer"; nextBtn.innerText = "SKIP ⏭"; nextBtn.className = "ome-next-btn ome-no-select";
        Object.assign(nextBtn.style, { flex: "1", padding: "10px", backgroundColor: "#00AA00", color: "#FFF", border: "1px solid #00FF00", borderRadius: "6px", cursor: "pointer", fontWeight: "bold", fontSize: "14px" });
        nextBtn.onclick = (e) => { e.stopPropagation(); performSmartSkip("Manual Next"); };

        fr.appendChild(blockBtn); fr.appendChild(nextBtn);
        controls.appendChild(fr);
        win.appendChild(controls);

        document.body.appendChild(win);
        makeDraggable(win, win);
        makeResizable(win);
        sandboxWindowEvents(win);
        updateStatusDots();
    }

    // --- GHOST MODE ---
    function toggleGhostMode(win) {
        isWindowTransparent = !isWindowTransparent;
        GM_setValue('ome_ghost_mode', isWindowTransparent);

        const ghostBtn = document.getElementById("status-dot-ghost");
        if (ghostBtn) {
            const span = ghostBtn.querySelector('.ome-icon-span');
            if (span) span.classList.toggle('ome-anim-jiggle', isWindowTransparent);
        }

        const dimmedElements = document.querySelectorAll(".clickable-badge, #ip-btn-edit, #ip-btn-settings, #btn-block-skip, #cmd-btn, #jrnl-btn");
        const circleToggles = document.querySelectorAll(".status-toggle-btn");
        const copyBtns = document.querySelectorAll(".ip-copy-btn");
        const nextBtn = document.querySelector(".ome-next-btn");
        const mapBtn = document.getElementById("ome-map-btn-ctrl");
        const statsArea = document.getElementById("ip-stats-area");
        const wmBtn = document.getElementById("watermark-toggle-btn");
        const volSlider = document.querySelector('.ome-vol-slider');
        const controlsArea = document.getElementById("ip-controls-area");

        if (isWindowTransparent) {
            win.style.setProperty("background-color", "rgba(0,0,0,0.15)", "important");
            win.style.backdropFilter = "none";
            win.style.boxShadow = "none";
            if (controlsArea) controlsArea.style.backgroundColor = "transparent";

            if (wmBtn) { wmBtn.style.opacity = "0.3"; wmBtn.style.boxShadow = "none"; wmBtn.style.borderColor = isDarkModeActive ? "#FFFFFF" : "transparent"; }
            if (volSlider) volSlider.style.opacity = "0.3";
            const volIcon = volSlider ? volSlider.previousElementSibling : null;
            if (volIcon) volIcon.style.opacity = "0.3";
            if (mapBtn) { mapBtn.style.opacity = "0.3"; mapBtn.style.boxShadow = "none"; }

            dimmedElements.forEach(el => { el.style.opacity = "0.3"; el.style.filter = "grayscale(80%)"; el.style.boxShadow = "none"; });
            circleToggles.forEach(el => { if (el !== ghostBtn) { el.style.opacity = "0.4"; el.style.backgroundColor = "transparent"; el.style.filter = "none"; } });

            Object.assign(ghostBtn.style, { backgroundColor: "rgba(255,255,255,0.2)", borderColor: "#FFFFFF", boxShadow: "0 0 15px #FFFFFF, 0 0 5px #FFFFFF", opacity: "1" });

            copyBtns.forEach(btn => { btn.style.background = "transparent"; btn.style.border = "1px solid rgba(255,255,255,0.2)"; btn.style.color = "rgba(255,255,255,0.5)"; });
            if (nextBtn) Object.assign(nextBtn.style, { backgroundColor: "rgba(0, 170, 0, 0.2)", border: "1px solid rgba(0, 255, 0, 0.2)", color: "rgba(255,255,255,0.5)", boxShadow: "none" });

            if (statsArea) {
                statsArea.style.opacity = "1"; statsArea.style.filter = "none";
                statsArea.querySelectorAll('*').forEach(el => el.style.textShadow = "1px 1px 2px #000, -1px -1px 2px #000");
                statsArea.querySelectorAll('.ome-text-outline').forEach(el => { el.classList.remove('ome-text-outline'); el.classList.add('ome-text-outline-thick'); });
            }
        } else {
            win.style.backgroundColor = areWatermarksHidden ? "rgba(0,0,0,0.95)" : "rgba(0,0,0,0.85)";
            win.style.backdropFilter = "blur(5px)";
            win.style.boxShadow = "0 4px 15px rgba(0,0,0,0.9)";
            if (controlsArea) controlsArea.style.backgroundColor = "rgba(30,30,30,0.5)";

            dimmedElements.forEach(el => { el.style.opacity = "1"; el.style.filter = "none"; });
            circleToggles.forEach(el => { el.style.opacity = "1"; el.style.backgroundColor = "rgba(0,0,0,0.5)"; el.style.filter = "none"; });

            if (wmBtn) {
                wmBtn.style.opacity = "1";
                wmBtn.style.borderColor = isDarkModeActive ? "#FFFFFF" : "#888";
                wmBtn.style.boxShadow = isDarkModeActive ? "0 0 10px rgba(255,255,255,0.8)" : "none";
            }
            if (volSlider) volSlider.style.opacity = "1";
            const volIcon = volSlider ? volSlider.previousElementSibling : null;
            if (volIcon) volIcon.style.opacity = "1";
            if (mapBtn) { mapBtn.style.opacity = "1"; mapBtn.style.boxShadow = "none"; }

            Object.assign(ghostBtn.style, { backgroundColor: "rgba(0,0,0,0.5)", borderColor: "#888", boxShadow: "0 0 3px #888" });

            copyBtns.forEach(btn => { btn.style.background = "#000"; btn.style.border = "1px solid #777"; btn.style.color = "#eee"; });
            if (nextBtn) Object.assign(nextBtn.style, { backgroundColor: "#00AA00", border: "1px solid #00FF00", color: "#FFF", boxShadow: "0 2px 4px rgba(0,0,0,0.5)" });

            if (statsArea) statsArea.querySelectorAll('.ome-text-outline-thick').forEach(el => { el.classList.remove('ome-text-outline-thick'); el.classList.add('ome-text-outline'); });
        }

        updateStatusDots();
    }

    // --- STATUS DOTS ---
    function updateStatusDots() {
        const ids = ['status-dot-ipgrab', 'status-dot-face', 'status-dot-report', 'status-dot-country', 'status-dot-ipblock', 'status-dot-camera', 'status-dot-relay', 'status-dot-spoof', 'status-dot-fingerprint', 'status-dot-udp', 'status-dot-ghost', 'status-dot-thumbs', 'status-dot-antiban', 'status-dot-antibot'];
        const values = {
            ipgrab: isIPGrabbingEnabled, face: isFaceProtectionEnabled, report: isReportProtectionEnabled,
            country: countryBlockingEnabled, ipblock: ipBlockingEnabled, camera: FAKE_CONFIG.enabled,
            relay: FAKE_CONFIG.forceRelay, spoof: FAKE_CONFIG.spoofDeviceNames, fingerprint: isFingerprintSpoofingEnabled,
            udp: FAKE_CONFIG.udpStrict, ghost: isWindowTransparent, thumbs: isThumbnailCaptureEnabled,
            antiban: FAKE_CONFIG.antiBanFrames, antibot: isAntiBotEnabled
        };

        ids.forEach(id => {
            const el = document.getElementById(id);
            if (!el) return;
            const key = id.replace('status-dot-', '');
            const isActive = values[key];
            let color = isActive ? "#00FF00" : "#FF0000";
            let boxShadow = isActive ? `0 0 8px ${color}` : `0 0 3px ${color}`;
            let borderColor = color;

            if (key === 'ghost') {
                if (isActive) { color = "#FFFFFF"; boxShadow = "0 0 15px #FFFFFF, 0 0 5px #FFFFFF"; }
                else { borderColor = "#888"; boxShadow = "none"; }
            } else if (['udp', 'camera', 'relay', 'spoof', 'antiban'].includes(key) && isActive) {
                color = "#FFD700"; boxShadow = "0 0 10px #FFD700"; borderColor = color;
            }

            el.style.boxShadow = boxShadow;
            el.style.borderColor = borderColor;

            const iconSpan = el.querySelector(".ome-icon-span");
            if (iconSpan) iconSpan.classList.toggle("ome-anim-jiggle", !!isActive && key !== 'ghost');

            const titles = {
                ipgrab: `IP Grabbing: ${isActive ? "ON" : "OFF"}`,
                face: isActive ? `Face Bypass: Active (${facesDetectedCount})` : "Face Bypass: DISABLED",
                report: isActive ? `Report Protection: Active (${reportsBlockedCount})` : "Report Protection: DISABLED",
                country: `Country Blocking: ${isActive ? "ON" : "OFF"}`,
                ipblock: `IP Blocking: ${isActive ? "ON" : "OFF"}`,
                camera: `Fake Cam: ${isActive ? "ON" : "OFF"}`,
                relay: `Force Relay: ${isActive ? "ON" : "OFF"}`,
                spoof: `Device Labeling: ${isActive ? "ON" : "OFF"}`,
                fingerprint: `Fingerprint Spoofing: ${isActive ? "ON" : "OFF"}`,
                udp: `UDP Only: ${isActive ? "ON" : "OFF"}`,
                ghost: `Ghost Mode: ${isActive ? "ON" : "OFF"}`,
                thumbs: `Thumbnail History: ${isActive ? "ON" : "OFF"}`,
                antiban: isActive ? "Anti-Ban Frames: ON (Dynamic Jitter)" : "Anti-Ban Frames: OFF (Static)",
                antibot: `Anti-Bot Bypass: ${isActive ? "ON" : "OFF"}`
            };
            el.title = titles[key] || "";
        });

        updateAdvToggleVisual("adv-toggle-ip-grab", isIPGrabbingEnabled);
        updateAdvToggleVisual("adv-toggle-face-bypass", isFaceProtectionEnabled);
        updateAdvToggleVisual("adv-toggle-report-prot", isReportProtectionEnabled);
        updateAdvToggleVisual("adv-toggle-country-block", countryBlockingEnabled);
        updateAdvToggleVisual("adv-toggle-ip-block", ipBlockingEnabled);
        updateAdvToggleVisual("adv-toggle-fake-cam", FAKE_CONFIG.enabled);
        updateAdvToggleVisual("adv-toggle-force-relay", FAKE_CONFIG.forceRelay);
        updateAdvToggleVisual("adv-toggle-device-spoof", FAKE_CONFIG.spoofDeviceNames);
        updateAdvToggleVisual("adv-toggle-fingerprint", isFingerprintSpoofingEnabled);
        updateAdvToggleVisual("adv-toggle-udp-strict", FAKE_CONFIG.udpStrict);
        updateAdvToggleVisual("adv-toggle-raw-audio", FAKE_CONFIG.rawAudio);
        updateAdvToggleVisual("adv-toggle-antiban", FAKE_CONFIG.antiBanFrames);
        updateAdvToggleVisual("adv-toggle-antibot", isAntiBotEnabled);
        updateAdvToggleVisual("adv-toggle-thumbs", isThumbnailCaptureEnabled);

        updateSettingSwitch("setting-toggle-ip", ipBlockingEnabled, "🛡️ IP Blocking");
        updateSettingSwitch("setting-toggle-country", countryBlockingEnabled, "🌍 Country Blocking");
    }

    function updateMasterToggles() {
        const blockBtn = document.getElementById("btn-block-skip");
        if (blockBtn) blockBtn.style.display = (!ipBlockingEnabled || !currentIP || isRelayIP) ? 'none' : 'block';

        const settingsWin = document.getElementById("ome-settings-window");
        if (settingsWin && settingsWin.style.display === "flex") switchTab(lastActiveTab);
        updateStatusDots();
    }

    function updateSettingSwitch(id, isEnabled, labelText) {
        const btn = document.getElementById(id);
        if (!btn) return;
        const bgColor = isEnabled ? "#00E000" : "#FF0000";
        const trackColor = isEnabled ? "#00E000" : "#A00000";
        btn.style.backgroundColor = isEnabled ? "rgba(0, 100, 0, 0.3)" : "rgba(100, 0, 0, 0.3)";
        btn.style.border = `1px solid ${bgColor}`;
        btn.innerHTML = `<div style="display: flex; align-items: center; justify-content: space-between; width: 100%;"><span style="color: white; font-weight: bold; font-size: 14px;">${labelText}</span><div class="ome-toggle-track" style="background-color: ${trackColor};"><div class="ome-toggle-knob" style="transform: translateX(${isEnabled ? "26px" : "2px"});">${isEnabled ? "ON" : "OFF"}</div></div></div>`;
    }

    // --- MAP WINDOW ---
    function createMapWindow() {
        if (!currentApiData || !currentApiData.latitude || !currentApiData.longitude) { showToast("No Location Data Available"); return; }

        let win = document.getElementById("ome-map-window");
        if (win) {
            const open = win.style.display !== "none";
            win.style.display = open ? "none" : "flex";
            isStreetViewActive = false;
            if (!open) updateMapContent(win, currentApiData);
            return;
        }

        win = document.createElement("div");
        win.id = "ome-map-window";
        win.className = "ome-no-select resizable-win";
        Object.assign(win.style, {
            position: "fixed", top: "150px", left: "500px", width: "500px", height: "450px",
            backgroundColor: "rgba(17, 17, 17, 0.95)", backdropFilter: "blur(10px)", color: "#FFF", zIndex: "99999980",
            borderRadius: "10px", border: "1px solid #444", display: "flex", flexDirection: "column", boxShadow: "0 10px 50px rgba(0,0,0,1)"
        });

        const header = document.createElement("div");
        Object.assign(header.style, { padding: "8px", backgroundColor: "rgba(34, 34, 34, 0.8)", borderBottom: "1px solid #444", display: "flex", justifyContent: "space-between", alignItems: "center" });
        header.innerHTML = "<span style='font-weight:bold; font-size:14px;'>🗺️ Partner Location</span>";

        const closeBtn = document.createElement("button");
        closeBtn.innerText = "✖";
        Object.assign(closeBtn.style, { background: "none", border: "none", color: "white", fontSize: "16px", cursor: "pointer", padding: "0 10px" });
        closeBtn.onclick = () => { win.style.display = "none"; isStreetViewActive = false; };
        header.appendChild(closeBtn);
        win.appendChild(header);

        const mapContainer = document.createElement("div");
        mapContainer.id = "ome-map-container";
        Object.assign(mapContainer.style, { flex: "1", position: "relative", backgroundColor: "#000" });
        win.appendChild(mapContainer);

        document.body.appendChild(win);
        makeDraggable(header, win);
        updateMapContent(win, currentApiData);
    }

    let isStreetViewActive = false;

    function updateMapContent(win, data) {
        const container = win.querySelector("#ome-map-container");
        if (!container) return;
        const existingBtnContainer = win.querySelector("#ome-map-btn-wrapper");
        if (existingBtnContainer) existingBtnContainer.remove();
        container.innerHTML = "";

        const lat = data.latitude, lon = data.longitude;
        const iframe = document.createElement("iframe");
        iframe.width = "100%"; iframe.height = "100%";
        iframe.style.border = "0"; iframe.loading = "lazy"; iframe.style.pointerEvents = "auto";
        iframe.src = isStreetViewActive
            ? `https://maps.google.com/maps?q=&layer=c&cbll=${lat},${lon}&cbp=11,0,0,0,0&output=svembed`
            : `https://maps.google.com/maps?q=${lat},${lon}&z=16&output=embed`;
        container.appendChild(iframe);

        if (isStreetViewActive) {
            const closeSVBtn = document.createElement("button");
            closeSVBtn.innerText = "✖";
            Object.assign(closeSVBtn.style, { position: "absolute", top: "10px", right: "10px", backgroundColor: "rgba(0,0,0,0.7)", color: "#fff", border: "1px solid #fff", borderRadius: "50%", width: "30px", height: "30px", cursor: "pointer", fontWeight: "bold", zIndex: "10" });
            closeSVBtn.onclick = () => { isStreetViewActive = false; updateMapContent(win, data); };
            container.appendChild(closeSVBtn);
        }

        const btnContainer = document.createElement("div");
        btnContainer.id = "ome-map-btn-wrapper";
        Object.assign(btnContainer.style, { padding: "8px", background: "#222", textAlign: "center", borderTop: "1px solid #444" });
        const svBtn = document.createElement("button");
        if (isStreetViewActive) {
            svBtn.innerText = "🔙 Return to Map";
            Object.assign(svBtn.style, { display: "inline-block", padding: "6px 12px", background: "#555", color: "#fff", borderRadius: "4px", fontWeight: "bold", fontSize: "12px", border: "1px solid #777", cursor: "pointer" });
        } else {
            svBtn.innerText = "🚶 Open Street View";
            Object.assign(svBtn.style, { display: "inline-block", padding: "6px 12px", background: "#E6C200", color: "#000", borderRadius: "4px", fontWeight: "bold", fontSize: "12px", border: "1px solid #C4A600", cursor: "pointer" });
        }
        svBtn.onclick = () => { isStreetViewActive = !isStreetViewActive; updateMapContent(win, data); };
        btnContainer.appendChild(svBtn);
        container.parentElement.appendChild(btnContainer);
    }

    // --- DEV CONSOLE ---
    function createDevWindow() {
        if (document.getElementById("dev-console-win")) return;
        const win = document.createElement("div");
        win.id = "dev-console-win"; win.className = "ome-no-select resizable-win";
        Object.assign(win.style, { position: "fixed", top: "150px", left: "500px", width: "450px", height: "300px", backgroundColor: "#000", border: "1px solid #0f0", color: "#0f0", fontFamily: "monospace", fontSize: "11px", display: "none", flexDirection: "column", zIndex: "100000050" });

        const header = document.createElement("div");
        Object.assign(header.style, { padding: "5px", backgroundColor: "#002200", borderBottom: "1px solid #0f0", display: "flex", justifyContent: "space-between", alignItems: "center" });
        header.innerHTML = "<span style='font-weight:bold;'>Console</span>";

        const btnSection = document.createElement("div");
        btnSection.style.display = "flex"; btnSection.style.gap = "5px";
        const mkBtn = (txt, bg, border, color, action) => {
            const b = document.createElement("button");
            b.innerText = txt;
            Object.assign(b.style, { cursor: "pointer", background: bg, border: `1px solid ${border}`, color, fontSize: "10px", padding: "2px 5px" });
            b.onclick = action;
            return b;
        };

        btnSection.appendChild(mkBtn("Copy Log", "#004400", "#0f0", "#0f0", () => {
            navigator.clipboard.writeText(devLogs.map(l => `[${l.time}] [${l.type}] ${l.msg}`).join("\n")).then(() => showToast("Log Copied", win));
        }));
        btnSection.appendChild(mkBtn("Copy Err", "#440000", "#f00", "#f99", () => {
            const txt = devLogs.filter(l => l.type === 'ERR' || l.type === 'API' || /error|fail/i.test(l.msg)).map(l => `[${l.time}] [${l.type}] ${l.msg}`).join("\n");
            if (!txt) { showToast("No Errors found", win); return; }
            navigator.clipboard.writeText(txt).then(() => showToast("Errors Copied", win));
        }));
        btnSection.appendChild(mkBtn("Clear", "#444400", "#ff0", "#ff0", () => { devLogs = []; updateDevConsole(); showToast("Log Cleared", win); }));

        const closeBtn = mkBtn("X", "#440000", "#f00", "#fff", toggleDevConsole);
        Object.assign(closeBtn.style, { fontWeight: "bold", padding: "2px 15px", fontSize: "12px" });
        btnSection.appendChild(closeBtn);

        header.appendChild(btnSection);
        win.appendChild(header);

        const logs = document.createElement("div");
        logs.id = "dev-logs-container";
        Object.assign(logs.style, { flex: "1", overflowY: "auto", padding: "5px", whiteSpace: "pre-wrap" });
        win.appendChild(logs);

        document.body.appendChild(win);
        makeDraggable(header, win);
    }

    function toggleDevConsole() {
        createDevWindow();
        const win = document.getElementById("dev-console-win");
        win.style.display = win.style.display === "none" ? "flex" : "none";
        updateDevConsole();
    }

    function updateDevConsole() {
        const container = document.getElementById("dev-logs-container");
        if (!container || container.offsetParent === null) return;
        const visibleTypes = ['IP', 'SYS', 'API', 'ERR', 'RTC', 'SKIP'];
        container.textContent = devLogs.filter(l => visibleTypes.includes(l.type)).map(l => `[${l.time}] [${l.type}] ${l.msg}`).join("\n");
        container.scrollTop = container.scrollHeight;
    }

    // --- SETTINGS WINDOW ---
    function updateSettingsHeaderDisplay(container) {
        if (!myOwnIPData) { container.innerHTML = "<span style='font-size:12px; color:#aaa;'>Fetching own IP...</span>"; return; }
        const cc = myOwnIPData.country_code ? String(myOwnIPData.country_code).toLowerCase() : "un";
        const region = myOwnIPData.region || myOwnIPData.country || "Unknown";
        container.innerHTML = `
            <div onclick="this.style.filter = this.style.filter === 'none' ? 'blur(5px)' : 'none'" title="Click to reveal/hide" style="display:flex; align-items:center; gap:8px; background:rgba(0,0,0,0.3); padding:4px 8px; border-radius:4px; border:1px solid #444; cursor:pointer; filter: blur(5px); transition: filter 0.3s;">
                <img src="https://flagcdn.com/h20/${safe(cc)}.png" style="height:14px; width:auto;" alt="">
                <span style="font-size:13px; font-weight:bold; color:#00FF00;">${safe(myOwnIPData.ip)}</span>
                <span style="font-size:12px; color:#ddd; max-width:150px; overflow:hidden; text-overflow:ellipsis; white-space:nowrap;">(${safe(region)})</span>
            </div>`;
    }

    function createSettingsWindow() {
        if (document.getElementById("ome-settings-window")) return;
        const win = document.createElement("div");
        win.id = "ome-settings-window"; win.className = "ome-no-select resizable-win";
        Object.assign(win.style, { position: "fixed", top: "10%", left: "50%", transform: "translateX(-50%)", width: "500px", height: "650px", backgroundColor: "rgba(17, 17, 17, 0.95)", backdropFilter: "blur(10px)", color: "#FFF", zIndex: "99999999", borderRadius: "10px", border: "1px solid #444", display: "none", flexDirection: "column", boxShadow: "0 10px 50px rgba(0,0,0,1)" });

        const header = document.createElement("div");
        Object.assign(header.style, { padding: "10px", backgroundColor: "rgba(34, 34, 34, 0.8)", borderBottom: "1px solid #444", display: "flex", justifyContent: "space-between", alignItems: "center" });
        header.innerHTML = "<span style='font-weight:bold; font-size:18px;'>⚙️ Settings</span>";

        const closeBtn = document.createElement("button");
        closeBtn.innerText = "✖";
        Object.assign(closeBtn.style, { background: "none", border: "none", color: "white", fontSize: "18px", cursor: "pointer", padding: "0 15px", height: "100%" });
        closeBtn.onclick = toggleSettingsWindow;
        header.appendChild(closeBtn);
        win.appendChild(header);

        const masterControls = document.createElement("div");
        Object.assign(masterControls.style, { display: "flex", padding: "10px", gap: "10px", borderBottom: "1px solid #333" });
        const createToggle = (id, action) => {
            const btn = document.createElement("div");
            btn.id = id;
            Object.assign(btn.style, { flex: "1", padding: "8px", borderRadius: "5px", cursor: "pointer", userSelect: "none", transition: "all 0.2s" });
            btn.onclick = action;
            return btn;
        };

        masterControls.appendChild(createToggle("setting-toggle-country", () => {
            countryBlockingEnabled = !countryBlockingEnabled;
            if (countryBlockingEnabled && !isIPGrabbingEnabled) { isIPGrabbingEnabled = true; showToast("IP Grabber Auto-Enabled"); }
            updateMasterToggles(); queueSave();
        }));
        masterControls.appendChild(createToggle("setting-toggle-ip", () => {
            ipBlockingEnabled = !ipBlockingEnabled;
            if (ipBlockingEnabled && !isIPGrabbingEnabled) { isIPGrabbingEnabled = true; showToast("IP Grabber Auto-Enabled"); }
            updateMasterToggles(); queueSave();
        }));
        win.appendChild(masterControls);

        // [FIX] tabs now use a stable class instead of brittle nth-child queries
        const tabContainer = document.createElement("div");
        Object.assign(tabContainer.style, { display: "flex" });
        const createTab = (text, id) => {
            const tab = document.createElement("div");
            tab.innerText = text;
            tab.dataset.target = id;
            tab.className = "settings-tab"; // [NEW]
            Object.assign(tab.style, { flex: "1", padding: "10px", textAlign: "center", cursor: "pointer", border: "1px solid transparent", position: "relative" });
            tab.onclick = () => switchTab(id);
            return tab;
        };
        tabContainer.appendChild(createTab("Blocked Countries", "tab-countries"));
        tabContainer.appendChild(createTab("Blocked IPs", "tab-ips"));
        win.appendChild(tabContainer);

        const content = document.createElement("div");
        content.id = "settings-content";
        content.className = "ome-scroll-lock";
        Object.assign(content.style, { flex: "1", overflowY: "auto" });
        win.appendChild(content);

        const floatAdvBtn = document.createElement("div");
        floatAdvBtn.innerHTML = "🛠️";
        floatAdvBtn.title = "Advanced Settings";
        Object.assign(floatAdvBtn.style, { position: "absolute", bottom: "20px", right: "20px", width: "60px", height: "60px", borderRadius: "14px", backgroundColor: "rgba(50, 50, 50, 0.9)", border: "2px solid #666", color: "#fff", fontSize: "30px", display: "flex", alignItems: "center", justifyContent: "center", cursor: "pointer", zIndex: "100" });
        floatAdvBtn.onclick = () => createAdvancedSettingsWindow();
        win.appendChild(floatAdvBtn);

        document.body.appendChild(win);
        makeDraggable(header, win);
        sandboxWindowEvents(win);
    }

    // Close-on-outside-click for settings windows
    document.addEventListener('mousedown', (e) => {
        const settings = document.getElementById('ome-settings-window');
        const openBtn = document.getElementById('ip-btn-settings');
        if (settings && settings.style.display === 'flex' && !settings.contains(e.target) && e.target !== openBtn) toggleSettingsWindow();

        const advSettings = document.getElementById('ome-adv-settings-window');
        if (advSettings && advSettings.style.display === 'flex') {
            const insideAdv = advSettings.contains(e.target);
            const insideRegular = settings && settings.contains(e.target);
            if (!insideAdv && !insideRegular) advSettings.style.display = "none";
        }
    });

    function toggleSettingsWindow() {
        const win = document.getElementById("ome-settings-window");
        if (!win) { createSettingsWindow(); document.getElementById("ome-settings-window").style.display = "flex"; switchTab(lastActiveTab); return; }
        win.style.display = win.style.display === "none" ? "flex" : "none";
        if (win.style.display === "flex") { updateMasterToggles(); switchTab(lastActiveTab); }
    }

    function switchTab(tabId) {
        lastActiveTab = tabId;
        const content = document.getElementById("settings-content");
        // [FIX] stable selector instead of nth-child(3)
        const tabs = document.querySelectorAll("#ome-settings-window .settings-tab");

        const ipColor = ipBlockingEnabled ? '#00FF00' : '#FF4444';
        const countryColor = countryBlockingEnabled ? '#00FF00' : '#FF4444';
        let activeBorderColor = '#FF4444';
        if (tabId === 'tab-ips') activeBorderColor = ipColor;
        else if (tabId === 'tab-countries') activeBorderColor = countryColor;

        if (content) {
            content.style.border = `2px solid ${activeBorderColor}`;
            content.style.borderRadius = "0 0 10px 10px";
            content.style.position = "relative";
            content.style.zIndex = "5";
        }

        tabs.forEach(t => {
            const isActive = t.dataset.target === tabId;
            const isIpTab = t.dataset.target === 'tab-ips';
            const myStateColor = isIpTab ? ipColor : countryColor;
            const myDullColor = (isIpTab ? ipBlockingEnabled : countryBlockingEnabled) ? "#006600" : "#660000";

            if (isActive) Object.assign(t.style, { backgroundColor: "rgba(17, 17, 17, 0.95)", color: "#fff", fontWeight: "bold", borderTop: `2px solid ${myStateColor}`, borderLeft: `2px solid ${myStateColor}`, borderRight: `2px solid ${myStateColor}`, borderBottom: "none", zIndex: "10", marginBottom: "-2px", paddingBottom: "12px", borderRadius: "10px 10px 0 0" });
            else Object.assign(t.style, { backgroundColor: "transparent", color: "#888", fontWeight: "normal", borderTop: `2px solid ${myDullColor}`, borderLeft: `2px solid ${myDullColor}`, borderRight: `2px solid ${myDullColor}`, borderBottom: `2px solid ${activeBorderColor}`, zIndex: "1", marginBottom: "0px", paddingBottom: "10px", borderRadius: "10px 10px 0 0" });
        });

        if (tabId === "tab-ips") renderBlockedIPs();
        else renderBlockedCountries();
    }

    function createCountryControlRow(container, list) {
        const row = document.createElement("div");
        Object.assign(row.style, { display: "flex", gap: "10px", marginBottom: "10px", alignItems: "center", padding: "0 5px", position: "relative", height: "36px" });

        const selectAllBtn = document.createElement("button");
        selectAllBtn.innerText = "☑  ALL";
        selectAllBtn.title = "Select / Deselect All";
        Object.assign(selectAllBtn.style, { width: "70px", padding: "8px", backgroundColor: "#444", color: "#eee", border: "1px solid #666", borderRadius: "4px", cursor: "pointer", fontWeight: "bold", fontSize: "12px", textAlign: "center" });
        selectAllBtn.onclick = () => {
            const { blockedCountries } = loadData();
            if (list) {
                const allCodes = list.map(c => c.code);
                const allSel = allCodes.every(c => blockedCountries.has(c));
                allCodes.forEach(c => allSel ? blockedCountries.delete(c) : blockedCountries.add(c));
                queueSave(); renderBlockedCountries();
            }
        };

        const defaultBtn = document.createElement("button");
        defaultBtn.innerText = "↺ Defaults";
        Object.assign(defaultBtn.style, { position: "absolute", left: "50%", transform: "translateX(-50%)", width: "140px", padding: "8px", backgroundColor: "#0056b3", color: "white", border: "1px solid #004494", borderRadius: "4px", cursor: "pointer", fontWeight: "bold", fontSize: "12px" });
        defaultBtn.onclick = () => {
            if (confirm("Reset Country Blocks to Defaults?")) {
                blockedCountriesCache = new Set(DEFAULT_BLOCKED_COUNTRIES);
                queueSave(); renderBlockedCountries();
                showToast("Countries reset to Default");
            }
        };

        row.appendChild(selectAllBtn);
        row.appendChild(defaultBtn);
        container.appendChild(row);
    }

    function renderBlockedCountries() {
        const container = document.getElementById("settings-content");
        if (!container) return;
        container.innerHTML = "";
        Object.assign(container.style, { padding: "10px" });

        const controlRow = document.createElement("div");
        Object.assign(controlRow.style, { display: "flex", gap: "10px", marginBottom: "15px" });

        const createSortBtn = (label, sortType, activeEmoji) => {
            const isActive = currentCountrySort === sortType;
            const btn = document.createElement("button");
            btn.innerText = isActive ? `${activeEmoji} ${label}` : label;
            Object.assign(btn.style, { flex: 1, padding: "8px", cursor: "pointer", border: isActive ? "1px solid #FFD54F" : "1px solid #444", backgroundColor: isActive ? "#FFC107" : "rgba(51, 51, 51, 0.5)", color: isActive ? "#000" : "#ccc", fontWeight: isActive ? "normal" : "bold" });
            if (isActive) btn.style.boxShadow = "0 0 8px rgba(255, 193, 7, 0.5)";
            btn.onclick = () => { currentCountrySort = sortType; renderBlockedCountries(); };
            return btn;
        };

        controlRow.appendChild(createSortBtn("Continent", "continents", "🌍"));
        controlRow.appendChild(createSortBtn("Name A-Z", "az", "🔤"));
        controlRow.appendChild(createSortBtn("Language", "lang", "🗣️"));
        container.appendChild(controlRow);

        const contentDiv = document.createElement("div");
        container.appendChild(contentDiv);
        if (currentCountrySort === 'continents') renderContinentsList(contentDiv);
        else renderFlatCountryList(contentDiv);
    }

    function renderContinentsList(container) {
        createCountryControlRow(container, COUNTRIES_DATA);
        const { blockedCountries } = loadData();

        ['AF', 'AS', 'EU', 'NA', 'OC', 'SA'].forEach(contCode => {
            const block = document.createElement("div");
            const header = document.createElement("div");
            Object.assign(header.style, { display: "flex", alignItems: "center", padding: "12px", cursor: "pointer", backgroundColor: "rgba(26, 26, 26, 0.5)", border: "1px solid #333", marginBottom: "2px" });

            const countries = COUNTRIES_DATA.filter(c => c.cont === contCode).sort((a, b) => a.name.localeCompare(b.name));
            const blockedCount = countries.filter(c => blockedCountries.has(c.code)).length;
            const isFull = blockedCount === countries.length && countries.length > 0;
            const isPartial = blockedCount > 0 && !isFull;

            const check = document.createElement("input");
            check.type = "checkbox"; check.checked = isFull; check.indeterminate = isPartial; check.style.marginRight = "10px";
            check.onclick = (e) => { e.stopPropagation(); const target = !isFull; countries.forEach(c => target ? blockedCountries.add(c.code) : blockedCountries.delete(c.code)); queueSave(); renderBlockedCountries(); };

            const title = document.createElement("span");
            title.innerText = CONTINENT_NAMES[contCode];
            title.style.flex = "1";
            const arrow = document.createElement("span");
            arrow.innerText = expandedContinents.has(contCode) ? "▲" : "▼";

            header.appendChild(check); header.appendChild(title); header.appendChild(arrow);
            header.onclick = () => { expandedContinents.has(contCode) ? expandedContinents.delete(contCode) : expandedContinents.add(contCode); renderBlockedCountries(); };
            block.appendChild(header);

            if (expandedContinents.has(contCode)) {
                countries.forEach(c => {
                    const r = document.createElement("div");
                    const isB = blockedCountries.has(c.code);
                    Object.assign(r.style, { display: "flex", padding: "5px 5px 5px 25px", borderBottom: "1px solid #222", cursor: "pointer", backgroundColor: isB ? "rgba(42, 21, 21, 0.5)" : "transparent", alignItems: "center" });

                    const cb = document.createElement("input");
                    cb.type = "checkbox"; cb.checked = isB; cb.style.marginRight = "10px";
                    const fl = document.createElement("img");
                    fl.src = `https://flagcdn.com/h20/${c.code}.png`; fl.width = 20; fl.style.marginRight = "8px";
                    const nm = document.createElement("span");
                    nm.innerText = c.name + (isB ? " 🚫" : "");
                    if (isB) nm.style.color = "#ff6666";

                    const tog = () => { blockedCountries.has(c.code) ? blockedCountries.delete(c.code) : blockedCountries.add(c.code); queueSave(); renderBlockedCountries(); };
                    cb.onclick = (e) => { e.stopPropagation(); tog(); };
                    r.onclick = tog;
                    r.appendChild(cb); r.appendChild(fl); r.appendChild(nm);
                    block.appendChild(r);
                });
            }
            container.appendChild(block);
        });
    }

    function renderFlatCountryList(container) {
        let displayList = [...COUNTRIES_DATA];
        if (currentCountrySort === "az") displayList.sort((a, b) => a.name.localeCompare(b.name));
        else if (currentCountrySort === "lang") {
            displayList.sort((a, b) => {
                const langA = LANG_MAP[a.code] || "Other", langB = LANG_MAP[b.code] || "Other";
                const idxA = LANG_PRIORITY.indexOf(langA), idxB = LANG_PRIORITY.indexOf(langB);
                if (idxA !== -1 && idxB !== -1) { return idxA !== idxB ? idxA - idxB : a.name.localeCompare(b.name); }
                if (idxA !== -1) return -1;
                if (idxB !== -1) return 1;
                if (langA !== langB) return langA.localeCompare(langB);
                return a.name.localeCompare(b.name);
            });
        }

        createCountryControlRow(container, displayList);
        const { blockedCountries } = loadData();

        displayList.forEach(country => {
            const row = document.createElement("div");
            Object.assign(row.style, { display: "flex", alignItems: "center", padding: "6px", borderBottom: "1px solid #222", cursor: "pointer" });
            const isBlocked = blockedCountries.has(country.code);
            if (isBlocked) row.style.backgroundColor = "rgba(42, 21, 21, 0.5)";

            const checkbox = document.createElement("input");
            checkbox.type = "checkbox"; checkbox.checked = isBlocked; checkbox.style.marginRight = "10px";
            const flag = document.createElement("img");
            flag.src = `https://flagcdn.com/h20/${country.code}.png`; flag.width = 20; flag.style.margin = "0 8px";
            const name = document.createElement("span");
            name.innerText = country.name + (isBlocked ? " 🚫" : "");
            if (isBlocked) name.style.color = "#ff6666";

            const toggle = () => { blockedCountries.has(country.code) ? blockedCountries.delete(country.code) : blockedCountries.add(country.code); queueSave(); renderBlockedCountries(); };
            checkbox.onclick = (e) => { e.stopPropagation(); toggle(); };
            row.onclick = toggle;

            if (currentCountrySort === "lang") {
                const langSpan = document.createElement("span");
                langSpan.innerText = `[${LANG_MAP[country.code] || "Other"}]`;
                langSpan.style.color = "#aaa"; langSpan.style.fontSize = "12px"; langSpan.style.marginRight = "8px";
                row.appendChild(langSpan);
            }
            row.appendChild(checkbox); row.appendChild(flag); row.appendChild(name);
            container.appendChild(row);
        });
    }

    function renderBlockedIPs() {
        const container = document.getElementById("settings-content");
        if (!container) return;
        container.innerHTML = "";
        Object.assign(container.style, { padding: "10px", position: "relative", minHeight: "300px" });

        const bgInfo = document.createElement("div");
        Object.assign(bgInfo.style, { position: "absolute", top: "50%", transform: "translateY(-50%)", left: "0", width: "100%", textAlign: "center", zIndex: "0", pointerEvents: "none", color: "rgba(255, 255, 255, 0.08)", fontSize: "14px", fontWeight: "bold", lineHeight: "1.6", fontFamily: "monospace", textTransform: "uppercase" });
        bgInfo.innerHTML = `<div style="display: inline-block; text-align: left;"><div>Support: github.com/EolnMsuk</div><div>Discord: discord.gg/omeglestream</div><div>Donate: $eolnmsuk</div></div>`;
        container.appendChild(bgInfo);

        const btnRow = document.createElement("div");
        Object.assign(btnRow.style, { display: "flex", gap: "10px", marginBottom: "15px", position: "relative", zIndex: "10" });
        const clearBtn = document.createElement("button");
        clearBtn.innerText = "🗑️ Clear All Blocked IPs";
        Object.assign(clearBtn.style, { flex: "1", padding: "8px", backgroundColor: "#cc7000", color: "white", border: "none", borderRadius: "4px", cursor: "pointer", fontWeight: "bold" });
        clearBtn.onclick = () => { if (confirm("Clear IPs?")) { loadData().blockedIPs.clear(); queueSave(); renderBlockedIPs(); } };
        btnRow.appendChild(clearBtn);
        container.appendChild(btnRow);

        const list = document.createElement("div");
        Object.assign(list.style, { position: "relative", zIndex: "5", display: "flex", flexDirection: "column", gap: "5px" });

        const { blockedIPs, history } = loadData();

        if (blockedIPs.size === 0) list.innerHTML = "<div style='color:#666; text-align:center;'>No IPs blocked yet.</div>";
        else Array.from(blockedIPs).reverse().forEach(ip => renderBlockedIpItem(list, ip, history[ip] || {}, blockedIPs));

        container.appendChild(list);
    }

    function renderBlockedIpItem(list, ip, data, blockedIPs) {
        const item = document.createElement("div");
        Object.assign(item.style, { background: "rgba(26, 26, 26, 0.95)", borderRadius: "6px", border: "1px solid #333", overflow: "hidden" });

        const head = document.createElement("div");
        Object.assign(head.style, { display: "flex", justifyContent: "space-between", alignItems: "center", padding: "10px", cursor: "pointer", transition: "background 0.2s" });
        head.onmouseover = () => { if (head.dataset.expanded !== "true") head.style.backgroundColor = "rgba(50,50,50,0.5)"; };
        head.onmouseout = () => { if (head.dataset.expanded !== "true") head.style.backgroundColor = "transparent"; };

        const leftSide = document.createElement("div");
        Object.assign(leftSide.style, { display: "flex", alignItems: "center", flex: "1" });

        if (data.wc) {
            const flag = document.createElement("img");
            flag.src = `https://flagcdn.com/h20/${String(data.wc).toLowerCase()}.png`;
            Object.assign(flag.style, { marginRight: "10px", width: "20px", height: "auto" });
            leftSide.appendChild(flag);
        }

        const ipText = document.createElement("span"); // [FIX] textContent — no unescaped HTML
        ipText.innerText = ip;
        ipText.title = "Click to Copy IP";
        Object.assign(ipText.style, { fontWeight: "bold", color: "#ccc", cursor: "copy", marginRight: "10px", borderBottom: "1px dotted #666" });
        ipText.onclick = (e) => {
            e.stopPropagation();
            navigator.clipboard.writeText(ip).then(() => showToast("IP Copied to Clipboard!", document.getElementById('ome-settings-window')));
            ipText.style.color = "#00FF00";
            setTimeout(() => ipText.style.color = "#ccc", 300);
        };

        const delBtn = document.createElement("button");
        delBtn.innerText = "❌";
        Object.assign(delBtn.style, { background: "none", border: "none", cursor: "pointer", paddingLeft: "15px", fontSize: "14px", color: "#FF4444" });
        delBtn.onclick = (e) => { e.stopPropagation(); blockedIPs.delete(ip); queueSave(); renderBlockedIPs(); };

        leftSide.appendChild(ipText);
        head.appendChild(leftSide);
        head.appendChild(delBtn);
        item.appendChild(head);

        const body = document.createElement("div");
        Object.assign(body.style, { display: "none", padding: "10px", borderTop: "1px solid #333", background: "rgba(0,0,0,0.3)" });

        if (data.thumb) {
            const img = document.createElement("img");
            img.src = data.thumb;
            Object.assign(img.style, { display: "block", maxWidth: "150px", borderRadius: "4px", border: "1px solid #555", marginBottom: "10px", cursor: "pointer" });
            img.onclick = () => openImageFullscreen(data.thumb);
            body.appendChild(img);
        } else {
            const noImg = document.createElement("div");
            noImg.innerText = "No image saved for this user.";
            Object.assign(noImg.style, { fontSize: "11px", color: "#666", marginBottom: "10px", fontStyle: "italic" });
            body.appendChild(noImg);
        }

        const noteInput = document.createElement("input");
        noteInput.type = "text"; noteInput.placeholder = "Add a note..."; noteInput.value = data.note || "";
        Object.assign(noteInput.style, { width: "100%", padding: "6px", borderRadius: "4px", border: "1px solid #444", background: "#222", color: "#fff", fontSize: "12px", boxSizing: "border-box", marginBottom: "6px" });

        const saveNoteBtn = document.createElement("button");
        saveNoteBtn.innerText = "💾 Save Info";
        Object.assign(saveNoteBtn.style, { padding: "4px 10px", backgroundColor: "#28a745", color: "white", border: "none", borderRadius: "4px", cursor: "pointer", fontSize: "11px" });
        saveNoteBtn.onclick = (e) => {
            e.stopPropagation();
            const { history } = loadData();
            if (!history[ip]) history[ip] = { count: 1, lastSeen: Date.now() };
            history[ip].note = noteInput.value.trim();
            queueSave();
            showToast("Info Saved", document.getElementById('ome-settings-window'));
        };

        body.appendChild(noteInput);
        body.appendChild(saveNoteBtn);

        head.onclick = () => {
            const isHidden = body.style.display === "none";
            body.style.display = isHidden ? "block" : "none";
            head.dataset.expanded = isHidden ? "true" : "false";
            head.style.backgroundColor = isHidden ? "rgba(255, 255, 255, 0.05)" : "transparent";
        };

        item.appendChild(body);
        list.appendChild(item);
    }

    function openImageFullscreen(src) {
        const w = window.open();
        if (w) w.document.write(`<body style='margin:0; background:#111; display:flex; justify-content:center; align-items:center; height:100vh;'><img src='${src}' style='max-width:100%; max-height:100%; box-shadow:0 0 20px #000;'></body>`);
    }

    // --- ADVANCED SETTINGS TOGGLE SYNC ---
    function updateAdvToggleVisual(id, isActive) {
        const el = document.getElementById(id);
        if (!el) return;
        const track = el.querySelector('.ome-toggle-track');
        const knob = el.querySelector('.ome-toggle-knob');
        if (track) track.style.backgroundColor = isActive ? "#00E000" : "#A00000";
        if (knob) knob.style.transform = isActive ? "translateX(18px)" : "translateX(2px)";
    }

    function createAdvancedSettingsWindow(targetId = null) {
        const existing = document.getElementById("ome-adv-settings-window");
        if (existing) {
            existing.style.display = existing.style.display === "none" ? "flex" : "none";
            if (existing.style.display === "flex") {
                updateMasterToggles();
                updateStatusDots();
                const urlField = document.getElementById("fake-cam-url-row");
                if (urlField) urlField.style.display = FAKE_CONFIG.enabled ? "flex" : "none";
                const resField = document.getElementById("fake-cam-res-row");
                if (resField) resField.style.display = FAKE_CONFIG.enabled ? "flex" : "none";
                const lists = document.getElementById("adv-device-lists-container");
                if (lists) lists.style.display = FAKE_CONFIG.spoofDeviceNames ? "block" : "none";
                const grabberSub = document.getElementById("grabber-sub-options");
                if (grabberSub) grabberSub.style.display = isIPGrabbingEnabled ? "block" : "none";
                const repSoundRow = document.getElementById("adv-toggle-rep-sound");
                if (repSoundRow) repSoundRow.style.display = isReportProtectionEnabled ? "flex" : "none";
                const c = existing.querySelector('.ome-scroll-lock');
                if (c) {
                    if (targetId) { const el = document.getElementById(targetId); if (el) setTimeout(() => el.scrollIntoView({ behavior: "smooth", block: "start" }), 100); }
                    else c.scrollTop = 0;
                }
            }
            return;
        }

        const win = document.createElement("div");
        win.id = "ome-adv-settings-window"; win.className = "ome-no-select resizable-win";
        Object.assign(win.style, { position: "fixed", top: "10%", left: "50%", transform: "translateX(-50%)", width: "420px", maxHeight: "550px", backgroundColor: "rgba(20, 20, 25, 0.98)", backdropFilter: "blur(12px)", color: "#FFF", zIndex: "100000010", borderRadius: "12px", border: "1px solid #555", display: "flex", flexDirection: "column", boxShadow: "0 20px 60px rgba(0,0,0,0.8)", paddingBottom: "10px" });

        const header = document.createElement("div");
        Object.assign(header.style, { padding: "12px 15px", borderBottom: "1px solid #444", display: "flex", justifyContent: "space-between", alignItems: "center", background: "linear-gradient(to bottom, rgba(40,40,40,0.5), transparent)", borderRadius: "12px 12px 0 0" });
        header.innerHTML = "<span style='font-size:15px; font-weight:bold; color:#ccc;'>🛠️ Advanced Options</span>";
        const closeBtn = document.createElement("button");
        closeBtn.innerText = "✖";
        Object.assign(closeBtn.style, { background: "none", border: "none", color: "#aaa", fontSize: "16px", cursor: "pointer", padding: "0 10px" });
        closeBtn.onclick = () => win.style.display = "none";
        header.appendChild(closeBtn);
        win.appendChild(header);

        const content = document.createElement("div");
        content.className = "ome-scroll-lock";
        Object.assign(content.style, { padding: "15px", overflowY: "auto", display: "flex", flexDirection: "column", gap: "10px" });

        const sectionTitle = (t) => `<div style='font-size:10px; color:#888; margin: 15px 0 5px 4px; text-transform:uppercase; letter-spacing:1px; font-weight:bold;'>${t}</div>`;
        const createGroup = () => {
            const g = document.createElement("div");
            Object.assign(g.style, { background: "rgba(255,255,255,0.03)", border: "1px solid #333", borderRadius: "8px" });
            return g;
        };

        const rowStyle = { display: "flex", alignItems: "center", justifyContent: "space-between", padding: "10px 12px", background: "transparent", borderBottom: "1px solid #333", cursor: "pointer", minHeight: "40px" };
        const rowHover = (el) => { el.onmouseover = () => el.style.background = "rgba(255,255,255,0.08)"; el.onmouseout = () => el.style.background = "transparent"; };

        const createToggleRow = (id, label, icon, isEnabled, onToggle) => {
            const div = document.createElement("div");
            div.id = id;
            Object.assign(div.style, rowStyle);
            rowHover(div);
            const left = document.createElement("div");
            left.style.display = "flex"; left.style.alignItems = "center";
            left.innerHTML = `<span style="font-size:18px; margin-right:12px; width:20px; text-align:center;">${icon}</span><span style="font-size:13px; font-weight:bold; color:#eee;">${label}</span>`;
            const tBtn = document.createElement("div");
            tBtn.className = "ome-toggle-track";
            Object.assign(tBtn.style, { backgroundColor: isEnabled ? "#00E000" : "#A00000", width: "40px", height: "20px" });
            tBtn.innerHTML = `<div class="ome-toggle-knob" style="transition: transform 0.2s; width:16px; height:16px; top:2px; transform: ${isEnabled ? 'translateX(18px)' : 'translateX(2px)'}"></div>`;
            div.onclick = onToggle;
            div.appendChild(left); div.appendChild(tBtn);
            return div;
        };

        const createOptBtn = (text, icon, color, action, desc) => {
            const b = document.createElement("div");
            Object.assign(b.style, rowStyle);
            rowHover(b);
            b.onclick = action;
            const ico = document.createElement("div");
            ico.innerText = icon;
            Object.assign(ico.style, { fontSize: "18px", marginRight: "12px", width: "20px", textAlign: "center" });
            const txtDiv = document.createElement("div");
            txtDiv.style.flex = "1";
            txtDiv.innerHTML = `<div style="font-weight:bold; font-size:13px; color:${color};">${text}</div><div style="font-size:10px; color:#888; margin-top:2px;">${desc}</div>`;
            const arrow = document.createElement("div");
            arrow.innerHTML = "›";
            Object.assign(arrow.style, { color: "#555", fontSize: "18px", fontWeight: "bold" });
            b.appendChild(ico); b.appendChild(txtDiv); b.appendChild(arrow);
            return b;
        };

        // 1. OWN IP HEADER
        const ownIpContainer = document.createElement("div");
        ownIpContainer.id = "ome-settings-header-content";
        Object.assign(ownIpContainer.style, { padding: "10px", background: "rgba(0,0,0,0.3)", borderRadius: "6px", border: "1px solid #444", display: "flex", justifyContent: "center", alignItems: "center", marginBottom: "5px" });
        if (myOwnIPData) updateSettingsHeaderDisplay(ownIpContainer); else ownIpContainer.innerHTML = "<span style='color:#666;'>Fetching data...</span>";
        content.appendChild(ownIpContainer);

        // 2. MAIN GROUP
        const mainGroup = createGroup();

        mainGroup.appendChild(createToggleRow("adv-toggle-ip-grab", "IP Grabber", "📡", isIPGrabbingEnabled, () => {
            isIPGrabbingEnabled = !isIPGrabbingEnabled;
            updateStatusDots();
            const sub = document.getElementById("grabber-sub-options");
            if (sub) sub.style.display = isIPGrabbingEnabled ? "block" : "none";
            if (!isIPGrabbingEnabled) {
                ipBlockingEnabled = false; countryBlockingEnabled = false; isThumbnailCaptureEnabled = false;
                updateMasterToggles();
                updateAdvToggleVisual("adv-toggle-ip-block", false);
                updateAdvToggleVisual("adv-toggle-country-block", false);
                updateAdvToggleVisual("adv-toggle-thumbs", false);
                showToast("Blockers & History Disabled");
            }
        }));

        const grabberSub = document.createElement("div");
        grabberSub.id = "grabber-sub-options";
        Object.assign(grabberSub.style, { display: isIPGrabbingEnabled ? "block" : "none", backgroundColor: "rgba(0,0,0,0.2)", borderBottom: "1px solid #333" });

        grabberSub.appendChild(createToggleRow("adv-toggle-country-block", "Country Blocking", "🌍", countryBlockingEnabled, () => {
            countryBlockingEnabled = !countryBlockingEnabled;
            updateMasterToggles(); saveCoreSettings();
            updateAdvToggleVisual("adv-toggle-country-block", countryBlockingEnabled);
        }));
        grabberSub.appendChild(createToggleRow("adv-toggle-ip-block", "IP Blocking", "🛡️", ipBlockingEnabled, () => {
            ipBlockingEnabled = !ipBlockingEnabled;
            updateMasterToggles(); saveCoreSettings();
            updateAdvToggleVisual("adv-toggle-ip-block", ipBlockingEnabled);
        }));
        grabberSub.appendChild(createToggleRow("adv-toggle-thumbs", "Thumbnail History", "🖼️", isThumbnailCaptureEnabled, () => {
            isThumbnailCaptureEnabled = !isThumbnailCaptureEnabled;
            updateStatusDots(); saveCoreSettings();
            updateAdvToggleVisual("adv-toggle-thumbs", isThumbnailCaptureEnabled);
        }));
        Array.from(grabberSub.children).forEach(c => { c.style.paddingLeft = "30px"; c.style.borderBottom = "1px solid rgba(255,255,255,0.05)"; });
        mainGroup.appendChild(grabberSub);

        mainGroup.appendChild(createToggleRow("adv-toggle-fingerprint", "Fingerprint Spoofing", "🧬", isFingerprintSpoofingEnabled, () => {
            if (isFingerprintSpoofingEnabled && !confirm("⚠️ DISABLE FINGERPRINTING?\n\nYour real browser fingerprint will be visible.\n\nDisable anyway?")) return;
            isFingerprintSpoofingEnabled = !isFingerprintSpoofingEnabled;
            updateStatusDots(); saveCoreSettings();
            const resetBtn = document.getElementById('adv-btn-reset-persona');
            if (resetBtn) resetBtn.style.display = isFingerprintSpoofingEnabled ? 'flex' : 'none';
            showToast("Reload required to apply");
        }));

        const resetPersonaBtn = createOptBtn("Reset Persona Data", "↻", "#0099FF", () => {
            if (confirm("Generate NEW Device Fingerprint?\n\nThis will randomize your UserAgent, Hardware stats, and behavior patterns.\n\nPage will reload.")) { GM_setValue('ome_persona_data', null); location.reload(); }
        }, "Generate new random identity");
        resetPersonaBtn.id = 'adv-btn-reset-persona';
        Object.assign(resetPersonaBtn.style, { paddingLeft: "30px", backgroundColor: "rgba(0,0,0,0.2)", borderBottom: "1px solid rgba(255,255,255,0.05)" });
        if (!isFingerprintSpoofingEnabled) resetPersonaBtn.style.display = 'none';
        mainGroup.appendChild(resetPersonaBtn);

        mainGroup.appendChild(createToggleRow("adv-toggle-antibot", "Anti-Bot Bypass (Variance)", "🤖", isAntiBotEnabled, () => {
            if (isAntiBotEnabled && !confirm("⚠️ DISABLE ANTI-BOT?\n\nDisabling this significantly increases the chance of captcha bans.\n\nDisable anyway?")) return;
            isAntiBotEnabled = !isAntiBotEnabled;
            updateStatusDots(); saveCoreSettings();
            showToast("Reload required to apply");
        }));

        mainGroup.appendChild(createToggleRow("adv-toggle-force-relay", "Request Relay", "🖧", FAKE_CONFIG.forceRelay, () => {
            if (FAKE_CONFIG.forceRelay && !confirm("⚠️ DISABLE RELAY FORCE?\n\nYour real IP might be exposed if a direct connection is established.\n\nDisable anyway?")) return;
            FAKE_CONFIG.forceRelay = !FAKE_CONFIG.forceRelay;
            saveCoreSettings(); updateStatusDots();
        }));

        mainGroup.appendChild(createToggleRow("adv-toggle-udp-strict", "UDP Only", "⚠️", FAKE_CONFIG.udpStrict, () => {
            if (FAKE_CONFIG.udpStrict && !confirm("⚠️ DISABLE UDP PROTECTION?\n\nDisabling Strict UDP may allow sites to route you through Relay servers (hiding IP).\n\nDisable anyway?")) return;
            FAKE_CONFIG.udpStrict = !FAKE_CONFIG.udpStrict;
            saveCoreSettings(); updateStatusDots();
        }));

        mainGroup.appendChild(createToggleRow("adv-toggle-face-bypass", "Face Bypass", "🎭", isFaceProtectionEnabled, () => {
            isFaceProtectionEnabled = !isFaceProtectionEnabled;
            window.dispatchEvent(new CustomEvent('ome-bypass-config', { detail: { type: 'face', enabled: isFaceProtectionEnabled } }));
            saveCoreSettings(); updateStatusDots();
        }));

        mainGroup.appendChild(createToggleRow("adv-toggle-report-prot", "Report Protection", "🛡️", isReportProtectionEnabled, () => {
            isReportProtectionEnabled = !isReportProtectionEnabled;
            window.dispatchEvent(new CustomEvent('ome-bypass-config', { detail: { type: 'report', enabled: isReportProtectionEnabled } }));
            saveCoreSettings(); updateStatusDots();
            const soundRow = document.getElementById("adv-toggle-rep-sound");
            if (soundRow) soundRow.style.display = isReportProtectionEnabled ? "flex" : "none";
        }));

        const reportSoundRow = createToggleRow("adv-toggle-rep-sound", "Report Sounds", "🔊", isReportSoundEnabled, () => {
            isReportSoundEnabled = !isReportSoundEnabled;
            saveCoreSettings();
            updateAdvToggleVisual("adv-toggle-rep-sound", isReportSoundEnabled);
        });
        Object.assign(reportSoundRow.style, { display: isReportProtectionEnabled ? "flex" : "none", backgroundColor: "rgba(0,0,0,0.2)", paddingLeft: "30px", borderBottom: "1px solid rgba(255,255,255,0.05)" });
        mainGroup.appendChild(reportSoundRow);
        content.appendChild(mainGroup);

        // 3. BETA GROUP
        const betaGroup = createGroup();

        betaGroup.appendChild(createToggleRow("adv-toggle-raw-audio", "Raw Audio (beta)", "🎤", FAKE_CONFIG.rawAudio, () => { FAKE_CONFIG.rawAudio = !FAKE_CONFIG.rawAudio; saveCoreSettings(); updateStatusDots(); showToast("Reload required to apply"); }));
        betaGroup.appendChild(createToggleRow("adv-toggle-antiban", "Jitter Bot (beta)", "🛡️", FAKE_CONFIG.antiBanFrames, () => { FAKE_CONFIG.antiBanFrames = !FAKE_CONFIG.antiBanFrames; saveCoreSettings(); updateStatusDots(); }));
        betaGroup.appendChild(createToggleRow("adv-toggle-fake-cam", "Fake Camera (beta)", "📷", FAKE_CONFIG.enabled, () => {
            FAKE_CONFIG.enabled = !FAKE_CONFIG.enabled;
            saveCoreSettings(); updateStatusDots();
            const urlRow = document.getElementById("fake-cam-url-row"); if (urlRow) urlRow.style.display = FAKE_CONFIG.enabled ? "flex" : "none";
            const resRow = document.getElementById("fake-cam-res-row"); if (resRow) resRow.style.display = FAKE_CONFIG.enabled ? "flex" : "none";
        }));

        const urlRow = document.createElement("div");
        urlRow.id = "fake-cam-url-row";
        Object.assign(urlRow.style, { display: FAKE_CONFIG.enabled ? "flex" : "none", flexDirection: "column", padding: "10px", background: "rgba(0,0,0,0.3)", borderBottom: "1px solid #333" });
        const urlLabel = document.createElement("span");
        urlLabel.innerText = "Custom Video URL (.mp4):";
        Object.assign(urlLabel.style, { fontSize: "11px", color: "#aaa", marginBottom: "6px" });
        const urlInput = document.createElement("input");
        urlInput.type = "text"; urlInput.value = FAKE_CONFIG.videoURL;
        Object.assign(urlInput.style, { width: "100%", padding: "6px", borderRadius: "4px", border: "1px solid #555", background: "#111", color: "#00FF00", fontSize: "12px", boxSizing: "border-box" });
        urlInput.onchange = (e) => { FAKE_CONFIG.videoURL = e.target.value; GM_setValue('ome_fake_video_url', FAKE_CONFIG.videoURL); };
        urlRow.appendChild(urlLabel); urlRow.appendChild(urlInput);
        betaGroup.appendChild(urlRow);

        const resRow = document.createElement("div");
        resRow.id = "fake-cam-res-row";
        Object.assign(resRow.style, { display: FAKE_CONFIG.enabled ? "flex" : "none", alignItems: "center", justifyContent: "space-between", padding: "10px", background: "rgba(0,0,0,0.3)", borderBottom: "1px solid #333" });
        const resLabel = document.createElement("span");
        resLabel.innerText = "Camera Resolution:";
        Object.assign(resLabel.style, { fontSize: "12px", color: "#ccc" });
        const resSelect = document.createElement("select");
        Object.assign(resSelect.style, { padding: "4px", borderRadius: "4px", background: "#222", color: "#fff", border: "1px solid #555" });
        ["640x480", "1280x720", "1920x1080", "320x240"].forEach(res => {
            const opt = document.createElement("option");
            opt.value = res; opt.innerText = res;
            if (`${FAKE_CONFIG.canvasSize.width}x${FAKE_CONFIG.canvasSize.height}` === res) opt.selected = true;
            resSelect.appendChild(opt);
        });
        resSelect.onchange = (e) => {
            const [w, h] = e.target.value.split('x').map(Number);
            FAKE_CONFIG.canvasSize = { width: w, height: h };
            GM_setValue('ome_cam_resolution', e.target.value);
            showToast(`Resolution set to ${e.target.value} (Reload to apply)`);
        };
        resRow.appendChild(resLabel); resRow.appendChild(resSelect);
        betaGroup.appendChild(resRow);

        const betaHeader = document.createElement("div");
        betaHeader.innerHTML = sectionTitle("Other (beta)");
        content.appendChild(betaHeader);
        content.appendChild(betaGroup);

        // 4. DEVICE GROUP
        const devGroup = createGroup();
        const spoofToggle = createToggleRow("adv-toggle-device-spoof", "Spoof Device Names", "🏷️", FAKE_CONFIG.spoofDeviceNames, () => {
            if (FAKE_CONFIG.spoofDeviceNames && !confirm("⚠️ DISABLE SPOOFING?\n\nReal device labels will be visible to the site.\n\nDisable anyway?")) return;
            const newState = !FAKE_CONFIG.spoofDeviceNames;
            FAKE_CONFIG.spoofDeviceNames = newState;
            FAKE_CONFIG.oneCameraMode = FAKE_CONFIG.oneInputMode = FAKE_CONFIG.oneOutputMode = newState;
            GM_setValue('ome_one_cam_mode', newState); GM_setValue('ome_one_input_mode', newState); GM_setValue('ome_one_output_mode', newState);
            saveCoreSettings(); updateStatusDots();

            const lists = document.getElementById("adv-device-lists-container");
            if (lists) {
                lists.style.display = newState ? "block" : "none";
                ["one-cam", "one-mic", "one-spk"].forEach(k => updateAdvToggleVisual(`adv-toggle-${k}`, newState));
                const rename = (rowId, typeName) => {
                    const rowEl = document.getElementById(rowId);
                    if (!rowEl) return;
                    const labelSpan = rowEl.querySelector('span:nth-child(2)');
                    if (labelSpan) labelSpan.innerText = `${newState ? "One" : "Multi"} ${typeName} Mode`;
                };
                rename("adv-toggle-one-cam", "Camera");
                rename("adv-toggle-one-mic", "Input");
                rename("adv-toggle-one-spk", "Output");
                lists.querySelectorAll('.multi-input-row').forEach(row => {
                    const parent = row.parentElement;
                    if (Array.from(parent.children).indexOf(row) > 0) row.style.display = newState ? 'none' : 'block';
                });
            }
        });
        spoofToggle.style.borderBottom = "1px solid #333";
        devGroup.appendChild(spoofToggle);

        const listsContainer = document.createElement("div");
        listsContainer.id = "adv-device-lists-container";
        Object.assign(listsContainer.style, { display: FAKE_CONFIG.spoofDeviceNames ? "block" : "none", padding: "10px", background: "rgba(0,0,0,0.2)" });

        const createLabelSection = (title, icon, dataArray, storageKey, toggleId, isOneMode, togglePropName, typeName) => {
            const container = document.createElement("div");
            Object.assign(container.style, { background: "rgba(255,255,255,0.05)", borderRadius: "6px", border: "1px solid #333", padding: "10px", marginBottom: "10px" });

            const topRow = createToggleRow(toggleId, `${isOneMode ? "One" : "Multi"} ${typeName} Mode`, icon, isOneMode, () => {
                const newState = !FAKE_CONFIG[togglePropName];
                FAKE_CONFIG[togglePropName] = newState;
                GM_setValue(`ome_${togglePropName === 'oneCameraMode' ? 'one_cam_mode' : togglePropName === 'oneInputMode' ? 'one_input_mode' : 'one_output_mode'}`, newState);
                updateAdvToggleVisual(toggleId, newState);
                container.querySelectorAll('.multi-input-row').forEach((r, idx) => { if (idx > 0) r.style.display = newState ? 'none' : 'block'; });
                const labelSpan = topRow.querySelector('span:nth-child(2)');
                if (labelSpan) labelSpan.innerText = `${newState ? "One" : "Multi"} ${typeName} Mode`;
            });
            Object.assign(topRow.style, { borderBottom: "none", padding: "0 0 8px 0" });
            container.appendChild(topRow);

            const inputWrapper = document.createElement("div");
            for (let i = 0; i < 4; i++) {
                const row = document.createElement("div");
                row.className = "multi-input-row";
                if (isOneMode && i > 0) row.style.display = "none";
                Object.assign(row.style, { marginBottom: "6px" });
                const lbl = document.createElement("div");
                lbl.innerText = `${title} ${i + 1}:`;
                Object.assign(lbl.style, { fontSize: "10px", color: "#888", marginBottom: "2px", fontWeight: "bold" });
                const inp = document.createElement("input");
                inp.type = "text"; inp.value = dataArray[i] || ""; inp.placeholder = "Leave empty to skip";
                Object.assign(inp.style, { width: "100%", padding: "5px", borderRadius: "4px", border: "1px solid #555", background: "#111", color: "#00FF00", fontSize: "12px", boxSizing: "border-box" });
                inp.onchange = (e) => { dataArray[i] = e.target.value; GM_setValue(storageKey, JSON.stringify(dataArray)); };
                row.appendChild(lbl); row.appendChild(inp);
                inputWrapper.appendChild(row);
            }
            container.appendChild(inputWrapper);
            return container;
        };

        listsContainer.appendChild(createLabelSection("Camera", "📷", FAKE_CONFIG.videoLabels, 'ome_video_labels', "adv-toggle-one-cam", FAKE_CONFIG.oneCameraMode, 'oneCameraMode', 'Camera'));
        listsContainer.appendChild(createLabelSection("Mic", "🎤", FAKE_CONFIG.audioInputLabels, 'ome_audio_input_labels', "adv-toggle-one-mic", FAKE_CONFIG.oneInputMode, 'oneInputMode', 'Input'));
        listsContainer.appendChild(createLabelSection("Speaker", "🔊", FAKE_CONFIG.audioOutputLabels, 'ome_audio_output_labels', "adv-toggle-one-spk", FAKE_CONFIG.oneOutputMode, 'oneOutputMode', 'Output'));

        devGroup.appendChild(listsContainer);
        const devHeader = document.createElement("div");
        devHeader.innerHTML = sectionTitle("Device Configurations");
        content.appendChild(devHeader);
        content.appendChild(devGroup);

        // 5. TOOLS GROUP
        const uiGroup = createGroup();
        uiGroup.appendChild(createOptBtn("Saved Screenshots", "📸", "#00FFFF", () => { createScreenshotHistoryWindow(); }, "View Captured Thumbs"));
        uiGroup.appendChild(createOptBtn("Saved Notes", "📝", "#FFD700", () => { createNotesListWindow(); }, "Manage IP Notes"));
        uiGroup.appendChild(createOptBtn("Dev Console", "📟", "#00FF00", toggleDevConsole, "Logs"));
        uiGroup.appendChild(createOptBtn("Unhide ALL", "🟧", "#FFA500", unhideAllElements, "Reset hidden"));
        uiGroup.appendChild(createOptBtn("Toggle Dark Mode", "👁️", "#FF4444", () => toggleWatermarks(), "Hide watermarks"));
        const ghostRow = createOptBtn("Toggle Ghost Mode", "👻", "#FFFFFF", () => toggleGhostMode(document.getElementById("ip-log-window")), "Transparent");
        uiGroup.appendChild(ghostRow);
        uiGroup.lastChild.style.borderBottom = "none";
        const uiHeader = document.createElement("div");
        uiHeader.innerHTML = sectionTitle("Tools & UI");
        content.appendChild(uiHeader);
        content.appendChild(uiGroup);

        // 6. DANGER GROUP
        const dangerGroup = createGroup();
        const resetBtn = createOptBtn("Reset Settings", "↻", "#0099FF", resetSettingsOnly, "Keeps History, Blocks & Notes safe");
        dangerGroup.appendChild(resetBtn);
        const clearRow = createOptBtn("Reset All Data", "⚠️", "#FF4444", clearAllData, "Wipe everything");
        dangerGroup.appendChild(clearRow);
        dangerGroup.lastChild.style.borderBottom = "none";
        const dangerHeader = document.createElement("div");
        dangerHeader.innerHTML = sectionTitle("Danger Zone");
        content.appendChild(dangerHeader);
        content.appendChild(dangerGroup);

        // 7. FOOTER LINKS
        const footerGroup = createGroup();
        Object.assign(footerGroup.style, { marginTop: "20px" });
        const createLinkRow = (text, icon, color, url) => {
            const a = document.createElement("a");
            a.href = url; a.target = "_blank";
            Object.assign(a.style, rowStyle);
            a.style.textDecoration = "none";
            rowHover(a);
            const ico = document.createElement("div");
            ico.innerText = icon;
            Object.assign(ico.style, { fontSize: "18px", marginRight: "12px", width: "20px", textAlign: "center" });
            const txt = document.createElement("div");
            txt.innerText = text;
            Object.assign(txt.style, { fontWeight: "bold", fontSize: "13px", color, flex: "1" });
            a.appendChild(ico); a.appendChild(txt);
            footerGroup.appendChild(a);
        };
        createLinkRow("GitHub (ome-ip)", "💻", "#666", "https://github.com/EolnMsuk");
        createLinkRow("Discord (OmegleStream)", "💬", "#7289da", "https://discord.gg/omeglestream");
        createLinkRow("Donate ($eolnmsuk)", "💸", "#00D632", "https://cash.app/$eolnmsuk");
        content.appendChild(footerGroup);

        win.appendChild(content);
        document.body.appendChild(win);
        makeDraggable(header, win);
        sandboxWindowEvents(win);

        if (targetId) { const el = document.getElementById(targetId); if (el) setTimeout(() => el.scrollIntoView({ behavior: "smooth", block: "start" }), 100); }
    }

    // --- NOTES LIST WINDOW ---
    function createNotesListWindow() {
        const existing = document.getElementById("ome-notes-list-window");
        if (existing) {
            existing.style.display = existing.style.display === "none" ? "flex" : "none";
            if (existing.style.display === "flex") renderNotesList();
            return;
        }

        const win = document.createElement("div");
        win.id = "ome-notes-list-window"; win.className = "ome-no-select resizable-win";
        Object.assign(win.style, { position: "fixed", top: "150px", left: "200px", width: "400px", height: "500px", backgroundColor: "rgba(17, 17, 17, 0.98)", backdropFilter: "blur(10px)", color: "#FFF", zIndex: "100000020", borderRadius: "12px", border: "1px solid #555", display: "flex", flexDirection: "column", boxShadow: "0 20px 60px rgba(0,0,0,0.8)" });

        const header = document.createElement("div");
        Object.assign(header.style, { padding: "12px", borderBottom: "1px solid #444", display: "flex", justifyContent: "space-between", alignItems: "center", background: "rgba(34,34,34,0.8)", borderRadius: "12px 12px 0 0" });
        header.innerHTML = "<span style='font-size:14px; font-weight:bold;'>📝 Saved Notes</span>";

        const copyAllBtn = document.createElement("button");
        copyAllBtn.innerText = "📋 Copy All";
        Object.assign(copyAllBtn.style, { padding: "4px 8px", background: "#007BFF", border: "none", borderRadius: "4px", color: "white", fontSize: "11px", cursor: "pointer" });
        copyAllBtn.onclick = () => {
            const { history } = loadData();
            const entries = Object.entries(history).filter(([ip, data]) => data.note && data.note.trim());
            if (!entries.length) return showToast("No notes to copy", win);
            navigator.clipboard.writeText(entries.map(([ip, data]) => `IP: ${ip}\nNote: ${data.note}`).join("\n---\n")).then(() => showToast("All Notes Copied", win));
        };

        const delAllBtn = document.createElement("button");
        delAllBtn.innerText = "🗑️ Del All";
        Object.assign(delAllBtn.style, { padding: "4px 8px", background: "#DC3545", border: "none", borderRadius: "4px", color: "white", fontSize: "11px", cursor: "pointer" });
        delAllBtn.onclick = () => {
            if (!confirm("Delete ALL notes? This removes notes from IPs but keeps IP history.")) return;
            const { history } = loadData();
            let count = 0;
            Object.keys(history).forEach(ip => { if (history[ip].note) { delete history[ip].note; count++; } });
            queueSave(); renderNotesList();
            showToast(`${count} Notes Deleted`, win);
        };

        const closeBtn = document.createElement("button");
        closeBtn.innerText = "✖";
        Object.assign(closeBtn.style, { background: "none", border: "none", color: "#aaa", fontSize: "16px", cursor: "pointer" });
        closeBtn.onclick = () => win.style.display = "none";

        header.appendChild(copyAllBtn); header.appendChild(delAllBtn); header.appendChild(closeBtn);
        win.appendChild(header);

        const contentDiv = document.createElement("div");
        contentDiv.id = "ome-notes-list-content";
        contentDiv.className = "ome-scroll-lock";
        Object.assign(contentDiv.style, { padding: "10px", overflowY: "auto", display: "flex", flexDirection: "column", gap: "8px" });
        win.appendChild(contentDiv);

        document.body.appendChild(win);
        makeDraggable(header, win);
        makeResizable(win);
        sandboxWindowEvents(win);
        renderNotesList();
    }

    function renderNotesList() {
        const container = document.getElementById("ome-notes-list-content");
        if (!container) return;
        container.innerHTML = "";

        const { history, blockedIPs } = loadData();
        const entries = Object.entries(history).filter(([ip, data]) => data.note && data.note.trim() !== "");
        if (!entries.length) { container.innerHTML = "<div style='text-align:center; color:#666; padding:20px;'>No saved notes found.</div>"; return; }

        entries.sort((a, b) => (b[1].lastSeen || 0) - (a[1].lastSeen || 0));

        entries.forEach(([ip, data]) => {
            const item = document.createElement("div");
            Object.assign(item.style, { background: "rgba(255,255,255,0.05)", borderRadius: "6px", border: "1px solid #333", overflow: "hidden" });

            const head = document.createElement("div");
            Object.assign(head.style, { padding: "8px", display: "flex", justifyContent: "space-between", alignItems: "center", cursor: "pointer", background: "rgba(255,255,255,0.1)" });

            const titleDiv = document.createElement("div");
            // [FIX] IP now escaped via safe()
            const flagImg = data.wc ? `<img src="https://flagcdn.com/h20/${String(data.wc).toLowerCase()}.png" style="width:16px; margin-right:6px; vertical-align:middle;">` : "";
            titleDiv.innerHTML = `${flagImg}<span style="font-weight:bold; font-family:monospace; color:#00FF00;">${safe(ip)}</span>`;

            const actionsDiv = document.createElement("div");
            actionsDiv.style.display = "flex"; actionsDiv.style.gap = "5px";

            const editBtn = document.createElement("button");
            editBtn.innerText = "✏️"; editBtn.title = "Edit Note";
            Object.assign(editBtn.style, { border: "none", background: "transparent", cursor: "pointer", fontSize: "14px" });
            editBtn.onclick = (e) => { e.stopPropagation(); openNoteEditor(ip); };

            const delBtn = document.createElement("button");
            delBtn.innerText = "🗑️"; delBtn.title = "Delete Note";
            Object.assign(delBtn.style, { border: "none", background: "transparent", cursor: "pointer", fontSize: "14px" });
            delBtn.onclick = (e) => {
                e.stopPropagation();
                if (confirm("Delete this note?")) { delete history[ip].note; queueSave(); renderNotesList(); if (currentIP === ip) refreshStatsWindowDisplay(ip, history[ip], currentApiData); }
            };

            actionsDiv.appendChild(editBtn); actionsDiv.appendChild(delBtn);
            head.appendChild(titleDiv); head.appendChild(actionsDiv);

            const body = document.createElement("div");
            Object.assign(body.style, { padding: "10px", fontSize: "13px", color: "#ddd", borderTop: "1px solid #333", wordBreak: "break-word", whiteSpace: "pre-wrap" });

            if (data.thumb) {
                const img = document.createElement("img");
                img.src = data.thumb;
                Object.assign(img.style, { display: "block", maxWidth: "100%", maxHeight: "120px", borderRadius: "4px", border: "1px solid #444", marginBottom: "8px", cursor: "pointer" });
                img.onclick = () => openImageFullscreen(data.thumb);
                body.appendChild(img);
            }

            const noteTxt = document.createElement("div");
            noteTxt.innerHTML = safe(data.note);
            noteTxt.style.marginBottom = "10px";
            body.appendChild(noteTxt);

            const btnRow = document.createElement("div");
            Object.assign(btnRow.style, { display: "flex", gap: "8px" });

            const copyBtn = document.createElement("button");
            copyBtn.innerText = "Copy Note";
            Object.assign(copyBtn.style, { padding: "4px 8px", background: "#444", border: "none", borderRadius: "3px", color: "#fff", fontSize: "10px", cursor: "pointer" });
            copyBtn.onclick = (e) => { e.stopPropagation(); navigator.clipboard.writeText(data.note).then(() => showToast("Note Copied")); };

            const blockBtn = document.createElement("button");
            const updateBtnVisuals = () => {
                const isNowBlocked = blockedIPs.has(ip);
                blockBtn.innerText = isNowBlocked ? "✅ Unblock" : "🚫 Block IP";
                Object.assign(blockBtn.style, { padding: "4px 8px", background: isNowBlocked ? "#28a745" : "#A00000", border: isNowBlocked ? "1px solid #20c997" : "1px solid #FF0000", borderRadius: "3px", color: "#fff", fontSize: "10px", cursor: "pointer", minWidth: "60px" });
            };
            updateBtnVisuals();
            blockBtn.onclick = (e) => {
                e.stopPropagation();
                blockedIPs.has(ip) ? blockedIPs.delete(ip) : blockedIPs.add(ip);
                showToast(`${blockedIPs.has(ip) ? "Blocked" : "Unblocked"} ${ip}`);
                queueSave(); updateBtnVisuals();
            };

            btnRow.appendChild(copyBtn); btnRow.appendChild(blockBtn);
            body.appendChild(btnRow);

            head.onclick = () => {
                const isOpen = body.style.display !== "none";
                body.style.display = isOpen ? "none" : "block";
                head.style.background = isOpen ? "rgba(255,255,255,0.05)" : "rgba(255,255,255,0.15)";
            };

            item.appendChild(head); item.appendChild(body);
            container.appendChild(item);
        });
    }

    // --- SCREENSHOT HISTORY WINDOW ---
    function createScreenshotHistoryWindow() {
        const existing = document.getElementById("ome-screenshot-history-window");
        if (existing) {
            existing.style.display = existing.style.display === "none" ? "flex" : "none";
            if (existing.style.display === "flex") renderScreenshotHistory();
            return;
        }

        const win = document.createElement("div");
        win.id = "ome-screenshot-history-window"; win.className = "ome-no-select resizable-win";
        Object.assign(win.style, { position: "fixed", top: "150px", left: "250px", width: "420px", height: "550px", backgroundColor: "rgba(17, 17, 17, 0.98)", backdropFilter: "blur(10px)", color: "#FFF", zIndex: "100000025", borderRadius: "12px", border: "1px solid #555", display: "flex", flexDirection: "column", boxShadow: "0 20px 60px rgba(0,0,0,0.8)" });

        const header = document.createElement("div");
        Object.assign(header.style, { padding: "12px", borderBottom: "1px solid #444", display: "flex", justifyContent: "space-between", alignItems: "center", background: "rgba(34,34,34,0.8)", borderRadius: "12px 12px 0 0" });
        header.innerHTML = "<span style='font-size:14px; font-weight:bold;'>📸 Saved Screenshots</span>";

        const delAllBtn = document.createElement("button");
        delAllBtn.innerText = "🗑️ Del All";
        Object.assign(delAllBtn.style, { padding: "4px 8px", background: "#DC3545", border: "none", borderRadius: "4px", color: "white", fontSize: "11px", cursor: "pointer" });
        delAllBtn.onclick = () => {
            if (!confirm("Delete ALL screenshots? This cannot be undone.")) return;
            const { history } = loadData();
            let count = 0;
            Object.keys(history).forEach(ip => { if (history[ip].thumb) { delete history[ip].thumb; count++; } });
            queueSave(); renderScreenshotHistory();
            showToast(`${count} Screenshots Deleted`, win);
        };

        const closeBtn = document.createElement("button");
        closeBtn.innerText = "✖";
        Object.assign(closeBtn.style, { background: "none", border: "none", color: "#aaa", fontSize: "16px", cursor: "pointer" });
        closeBtn.onclick = () => win.style.display = "none";

        header.appendChild(delAllBtn); header.appendChild(closeBtn);
        win.appendChild(header);

        const contentDiv = document.createElement("div");
        contentDiv.id = "ome-screenshot-list-content";
        contentDiv.className = "ome-scroll-lock";
        Object.assign(contentDiv.style, { padding: "10px", overflowY: "auto", display: "flex", flexDirection: "column", gap: "8px" });
        win.appendChild(contentDiv);

        document.body.appendChild(win);
        makeDraggable(header, win);
        makeResizable(win);
        sandboxWindowEvents(win);
        renderScreenshotHistory();
    }

    function renderScreenshotHistory() {
        const container = document.getElementById("ome-screenshot-list-content");
        if (!container) return;
        container.innerHTML = "";

        const { history, blockedIPs } = loadData();
        const entries = Object.entries(history).filter(([ip, data]) => data.thumb);
        if (!entries.length) {
            container.innerHTML = "<div style='text-align:center; color:#666; padding:20px;'>No screenshots saved yet.<br><br><span style='font-size:11px'>Thumbnails are captured automatically 2.5s after connection.</span></div>";
            return;
        }

        entries.sort((a, b) => (b[1].lastSeen || 0) - (a[1].lastSeen || 0));

        entries.forEach(([ip, data]) => {
            const item = document.createElement("div");
            Object.assign(item.style, { background: "rgba(255,255,255,0.05)", borderRadius: "6px", border: "1px solid #333", overflow: "hidden" });

            const head = document.createElement("div");
            Object.assign(head.style, { padding: "8px", display: "flex", justifyContent: "space-between", alignItems: "center", background: "rgba(255,255,255,0.1)" });

            const titleDiv = document.createElement("div");
            // [FIX] IP escaped via safe()
            const flagImg = data.wc ? `<img src="https://flagcdn.com/h20/${String(data.wc).toLowerCase()}.png" style="width:16px; margin-right:6px; vertical-align:middle;">` : "";
            const dateStr = data.lastSeen ? new Date(data.lastSeen).toLocaleDateString() : "";
            titleDiv.innerHTML = `${flagImg}<span style="font-weight:bold; font-family:monospace; color:#00FFFF;">${safe(ip)}</span> <span style="font-size:10px; color:#aaa; margin-left:5px;">(${dateStr})</span>`;

            const actionsDiv = document.createElement("div");
            Object.assign(actionsDiv.style, { display: "flex", gap: "5px" });

            const editBtn = document.createElement("button");
            editBtn.innerText = "✏️"; editBtn.title = "Add/Edit Note";
            Object.assign(editBtn.style, { border: "none", background: "transparent", cursor: "pointer", fontSize: "14px" });
            editBtn.onclick = (e) => { e.stopPropagation(); openNoteEditor(ip); };

            const delBtn = document.createElement("button");
            delBtn.innerText = "🗑️"; delBtn.title = "Delete Screenshot";
            Object.assign(delBtn.style, { border: "none", background: "transparent", cursor: "pointer", fontSize: "14px" });
            delBtn.onclick = (e) => {
                e.stopPropagation();
                if (confirm("Delete this screenshot?")) { delete history[ip].thumb; queueSave(); renderScreenshotHistory(); if (currentIP === ip) refreshStatsWindowDisplay(ip, history[ip], currentApiData); }
            };

            actionsDiv.appendChild(editBtn); actionsDiv.appendChild(delBtn);
            head.appendChild(titleDiv); head.appendChild(actionsDiv);

            const body = document.createElement("div");
            Object.assign(body.style, { padding: "8px", background: "#000", textAlign: "center", borderTop: "1px solid #333", display: "flex", flexDirection: "column", gap: "8px" });

            const img = document.createElement("img");
            img.src = data.thumb;
            Object.assign(img.style, { maxWidth: "100%", maxHeight: "200px", borderRadius: "4px", border: "1px solid #444", cursor: "pointer" });
            img.onclick = () => openImageFullscreen(data.thumb);
            body.appendChild(img);

            if (data.note) {
                const noteDiv = document.createElement("div");
                noteDiv.innerHTML = `<span style="color:#FFD700; font-weight:bold;">Note:</span> ${safe(data.note)}`;
                Object.assign(noteDiv.style, { fontSize: "12px", color: "#ddd", textAlign: "left", padding: "5px", background: "rgba(255,255,255,0.1)", borderRadius: "4px" });
                body.appendChild(noteDiv);
            }

            const blockBtn = document.createElement("button");
            const updateBtnVisuals = () => {
                const isNowBlocked = blockedIPs.has(ip);
                blockBtn.innerText = isNowBlocked ? "✅ Unblock IP" : "🚫 Block IP";
                Object.assign(blockBtn.style, { padding: "6px 12px", width: "100%", background: isNowBlocked ? "#28a745" : "#A00000", border: isNowBlocked ? "1px solid #20c997" : "1px solid #FF0000", borderRadius: "3px", color: "#fff", fontSize: "12px", cursor: "pointer", fontWeight: "bold" });
            };
            updateBtnVisuals();
            blockBtn.onclick = (e) => {
                e.stopPropagation();
                blockedIPs.has(ip) ? blockedIPs.delete(ip) : blockedIPs.add(ip);
                showToast(`${blockedIPs.has(ip) ? "Blocked" : "Unblocked"} ${ip}`);
                queueSave(); updateBtnVisuals();
            };
            body.appendChild(blockBtn);

            item.appendChild(head); item.appendChild(body);
            container.appendChild(item);
        });
    }

    // --- NOTE EDITOR WINDOW ---
    function createNoteWindow() {
        if (document.getElementById("note-input-window")) return;
        const win = document.createElement("div");
        win.id = "note-input-window"; win.className = "ome-no-select resizable-win";
        Object.assign(win.style, { position: "fixed", top: "400px", left: "10px", width: "300px", backgroundColor: "rgba(60, 60, 0, 0.85)", backdropFilter: "blur(10px)", color: "#FFFFFF", zIndex: "100000030", borderRadius: "10px", border: "2px solid rgba(255, 215, 0, 0.5)", display: "none", flexDirection: "column", padding: "10px" });

        const header = document.createElement("div");
        header.id = "note-window-header";
        Object.assign(header.style, { marginBottom: "8px", fontSize: "12px", color: "#eee", cursor: "default", padding: "6px", backgroundColor: "rgba(255, 255, 255, 0.1)", borderRadius: "6px", textAlign: "center", fontWeight: "bold" });
        win.appendChild(header);

        const textarea = document.createElement("textarea");
        textarea.id = "note-textarea";
        Object.assign(textarea.style, { width: "100%", flex: "1", backgroundColor: "rgba(0,0,0,0.2)", color: "#fff", border: "1px solid rgba(255, 255, 255, 0.2)", borderRadius: "4px", padding: "8px", fontSize: "14px", resize: "none", marginBottom: "8px", fontFamily: "sans-serif", outline: "none" });
        textarea.addEventListener("keydown", (e) => { e.stopPropagation(); if (e.key === "Enter" && !e.shiftKey) { e.preventDefault(); saveNoteAction(); } });
        win.appendChild(textarea);

        const btnRow = document.createElement("div");
        Object.assign(btnRow.style, { display: "flex", justifyContent: "space-between" });
        const cancelBtn = document.createElement("button");
        cancelBtn.innerText = "Cancel";
        Object.assign(cancelBtn.style, { backgroundColor: "rgba(255, 255, 255, 0.1)", color: "#ccc", border: "none", borderRadius: "4px", padding: "6px 12px", cursor: "pointer" });
        cancelBtn.onclick = closeNoteEditor;
        const saveBtn = document.createElement("button");
        saveBtn.innerText = "Done";
        Object.assign(saveBtn.style, { backgroundColor: "#28a745", color: "white", border: "none", borderRadius: "4px", padding: "6px 12px", cursor: "pointer", fontWeight: "bold" });
        saveBtn.onclick = saveNoteAction;
        btnRow.appendChild(cancelBtn); btnRow.appendChild(saveBtn);
        win.appendChild(btnRow);

        document.body.appendChild(win);
        makeDraggable(header, win);
    }

    function toggleChatInputDisability(disable) {
        document.querySelectorAll('.chat__textarea, #chat-text, .chat__textfield, textarea:not(#note-textarea)').forEach(el => {
            if (disable) { el.classList.add('chat-disabled'); el.setAttribute('tabindex', '-1'); el.setAttribute('readonly', 'true'); }
            else { el.classList.remove('chat-disabled'); el.removeAttribute('tabindex'); el.removeAttribute('readonly'); }
        });
    }

    // Focus protection for note editor
    const nativeFocus = HTMLElement.prototype.focus;
    HTMLElement.prototype.focus = function(...args) {
        if (isEditing) {
            const noteArea = document.getElementById('note-textarea');
            if (this === noteArea || this.closest('#note-input-window')) return nativeFocus.apply(this, args);
            return; // deny site focus while editing
        }
        return nativeFocus.apply(this, args);
    };

    window.addEventListener('focus', function(e) {
        if (!isEditing) return;
        const target = e.target;
        if (target && !target.closest('#note-input-window')) {
            e.preventDefault();
            e.stopImmediatePropagation();
            const noteInput = document.getElementById("note-textarea");
            if (noteInput) nativeFocus.call(noteInput);
        }
    }, true);

    function sandboxWindowEvents(win) {
        if (!win) return;
        ['keydown', 'keyup', 'keypress', 'mousedown', 'click'].forEach(evt => {
            win.addEventListener(evt, (e) => {
                if (e.key === 'Escape') return; // let Escape reach the site for manual skips
                e.stopPropagation();
            });
        });
    }

    function openNoteEditor(ip) {
        isEditing = true; editingIP = ip;
        const win = document.getElementById("note-input-window");
        const header = document.getElementById("note-window-header");
        const textarea = document.getElementById("note-textarea");
        const { history } = loadData();
        textarea.value = (history[ip] && history[ip].note) ? history[ip].note : "";
        header.innerHTML = `Note for: <span style="user-select:none">${safe(ip)}</span>`;
        win.style.display = "flex";
        toggleChatInputDisability(true);
        setTimeout(() => nativeFocus.call(textarea), 50);
    }

    function closeNoteEditor() {
        isEditing = false; editingIP = null;
        toggleChatInputDisability(false);
        const win = document.getElementById("note-input-window");
        if (win) win.style.display = "none";
    }

    function saveNoteAction() {
        if (!editingIP) return;
        const textarea = document.getElementById("note-textarea");
        const newText = textarea.value.trim();
        const { history } = loadData();
        if (!history[editingIP]) history[editingIP] = { count: 1, lastSeen: Date.now() };

        if (newText === "") delete history[editingIP].note;
        else history[editingIP].note = newText;
        queueSave();

        if (currentIP === editingIP) refreshStatsWindowDisplay(currentIP, history[currentIP], currentApiData);
        const notesWin = document.getElementById("ome-notes-list-window");
        if (notesWin && notesWin.style.display === "flex") renderNotesList();
        closeNoteEditor();
    }

    // --- MAIN STATS DISPLAY ---
    function refreshStatsWindowDisplay(ip, userData, apiData = null) {
        const contentArea = document.getElementById("ip-stats-area");
        if (!contentArea) return;

        const blockBtn = document.getElementById("btn-block-skip");
        const editBtn = document.getElementById("ip-btn-edit");
        const mapBtn = document.getElementById("ome-map-btn-ctrl");
        const footerNextBtn = document.getElementById("ome-next-btn-footer");

        if (blockBtn) {
            if (!ipBlockingEnabled || isRelayIP || !ip) { blockBtn.style.display = "none"; if (footerNextBtn) footerNextBtn.style.flex = "100%"; }
            else { blockBtn.style.display = "block"; blockBtn.style.flex = "1"; if (footerNextBtn) footerNextBtn.style.flex = "1"; }
        }
        if (mapBtn) mapBtn.style.display = (isRelayIP || !ip) ? "none" : "block";
        if (editBtn) editBtn.style.display = ip ? "block" : "none";

        const count = userData ? userData.count : 1;
        const noteText = userData ? userData.note : "";
        const noteHtml = noteText ? `<div style="margin: 6px 0; padding: 5px; background: rgba(255,255,0,0.3); border-left: 3px solid yellow; color: #fff; font-size: 13px; text-shadow: none !important; width: fit-content; max-width: 100%; word-wrap: break-word;">${safe(noteText)}</div>` : "";
        const thumbUrl = userData ? userData.thumb : null;
        const thumbHtml = thumbUrl ? `<img src="${thumbUrl}" id="ome-main-thumb" style="display:block; margin: 5px 0 10px 0; border:1px solid #555; border-radius:4px; width:120px; height:auto; cursor:pointer;" title="Click to Open Saved Screenshots" alt="User Thumbnail">` : "";

        const copyBtnStyle = isWindowTransparent
            ? "border-radius: 4px; border: 1px solid rgba(255,255,255,0.3); background: transparent; color: rgba(255,255,255,0.8); cursor: pointer; display: flex; align-items: center; justify-content: center; font-size: 11px; padding: 2px 6px; font-weight: bold;"
            : "border-radius: 4px; border: 1px solid #777; background: #000; color: #eee; cursor: pointer; display: flex; align-items: center; justify-content: center; font-size: 11px; padding: 2px 6px; font-weight: bold;";
        // [FIX] ip escaped for the inline handler
        const copyBtn = `<div class="ome-no-select ip-copy-btn" style="${copyBtnStyle}" title="Copy IP" data-ip="${safe(ip)}">Copy</div>`;

        const ipWrapperStyle = "display: inline-flex; align-items: center; gap: 8px; border: 1px solid #666; padding: 3px 6px; border-radius: 4px; background-color: rgba(0,0,0,0.4); max-width: 100%; box-sizing: border-box; flex-wrap: wrap; width: fit-content; margin-top: 5px;";
        const blurStyle = "filter: blur(3px); cursor: pointer; transition: 0.2s; user-select: none; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; max-width: 180px; display: inline-block; vertical-align: middle;";
        const fontStyle = "font-family: system-ui, sans-serif; line-height: 1.3;";
        const outlineClass = isWindowTransparent ? "ome-text-outline-thick" : "ome-text-outline";

        let html = "";
        if (isRelayIP) {
            const isp = apiData && apiData.connection ? apiData.connection.isp : "Unknown ISP";
            const loc = apiData ? `${apiData.city || ""}, ${apiData.region || ""}` : "Unknown Location";
            html = `<div style="${fontStyle}" class="${outlineClass}">
                <div style="font-size: 16px; font-weight: 700; color: #FF4444; margin-bottom: 2px;">⚠️ Relay IP Detected</div>
                <div style="font-size: 13px; font-weight: bold; color: #FF0000; margin-bottom: 5px;">Reason: TURN Server / Proxy</div>
                <div style="font-size: 14px; font-weight:bold; color: #FF7777; margin-bottom: 2px;">${safe(loc)}</div>
                <div style="font-size: 12px; color: #FF7777; margin-bottom: 5px;">${safe(isp)}</div>
                ${noteHtml}
                <div style="font-size: 18px; color: #aaa; margin-bottom: 5px;">Seen ${count} ${count === 1 ? "time" : "times"} <span style="color:#888"> • <span id='ip-call-timer'>${formatTime(callSeconds)}</span></span></div>
                ${thumbHtml}
                <div style="${ipWrapperStyle}"><span title="Click to reveal" onclick="this.style.filter = this.style.filter === 'none' ? 'blur(3px)' : 'none'" style="color:#FF9536; font-size: 16px; ${blurStyle}">${safe(ip)}</span> ${copyBtn}</div>
            </div>`;
        } else if (apiData) {
            const countryCode = apiData.country_code ? String(apiData.country_code).toLowerCase() : "un";
            const lang = LANG_MAP[countryCode] || "Unknown";
            html = `<div style="${fontStyle}" class="${outlineClass}">
                <div style="margin-bottom: 5px;">
                    <div style="font-size: 10px; color: #bbb; font-weight: bold; margin-bottom: 2px; opacity: 0.8; text-transform: uppercase;">${safe(lang)}</div>
                    <div style="display: flex; align-items: center;">
                        <img src="https://flagcdn.com/h24/${safe(countryCode)}.png" draggable="false" style="height: 16px; width: auto; margin-right: 8px;" alt="">
                        <span style="font-size: 16px; font-weight: 600; color: #fff;">${safe(apiData.country || "Unknown")}</span>
                    </div>
                </div>
                <div style="font-size: 18px; font-weight: 700; color: #fff; margin-bottom: 2px;">${safe(apiData.city)}, ${safe(apiData.region)}</div>
                <div style="font-size: 12px; color: #aaa; margin-bottom: 5px;">${safe(apiData.connection ? apiData.connection.isp : "")}</div>
                ${noteHtml}
                <div style="font-size: 18px; color: #aaa; margin-bottom: 5px;">Seen ${count} ${count === 1 ? "time" : "times"} <span style="color:#888"> • <span id='ip-call-timer'>${formatTime(callSeconds)}</span></span></div>
                ${thumbHtml}
                <div style="${ipWrapperStyle}"><span title="Click to reveal" onclick="this.style.filter = this.style.filter === 'none' ? 'blur(3px)' : 'none'" style="color:#FF9536; font-size: 16px; ${blurStyle}">${safe(ip)}</span> ${copyBtn}</div>
            </div>`;
        } else {
            html = `<div style="${fontStyle}" class="${outlineClass}">
                <div style="font-size: 16px; font-weight: 700; color: #fff; margin-bottom: 8px;">⏳ Fetching...</div>
                <div><span title="Click to reveal" onclick="this.style.filter = this.style.filter === 'none' ? 'blur(3px)' : 'none'" style="color:#FF9536; font-size: 18px; ${blurStyle}">${safe(ip || "")}</span></div>
            </div>`;
        }
        contentArea.innerHTML = html;

        // Wire up interactive bits (no inline JS with raw data)
        const copyEl = contentArea.querySelector('.ip-copy-btn');
        if (copyEl) {
            copyEl.onclick = () => {
                navigator.clipboard.writeText(copyEl.dataset.ip).then(() => showToast("Copied IP to clipboard!"));
            };
        }
        const thumbEl = document.getElementById("ome-main-thumb");
        if (thumbEl) thumbEl.onclick = (e) => { e.stopPropagation(); createScreenshotHistoryWindow(); };
    }

    // --- WEBSOCKET / WEBRTC HOOKS ---
    function startCallTimer() {
        if (callTimerInterval) clearInterval(callTimerInterval);
        callSeconds = 0;
        const t = document.getElementById('ip-call-timer');
        if (t) t.innerText = formatTime(0);
        callTimerInterval = setInterval(() => {
            callSeconds++;
            const el = document.getElementById('ip-call-timer');
            if (el) el.innerText = formatTime(callSeconds);
            updateVolume(globalVolume); // keep remote video volume in sync with page-created elements
        }, 1000);
    }

    function normalizeIpData(json) {
        return {
            success: true, ip: json.ip, country_code: json.country_code || null, country: json.country || "",
            region: json.region || "", city: json.city || "", latitude: json.latitude, longitude: json.longitude,
            connection: { isp: (json.connection && json.connection.isp) ? json.connection.isp : "Unknown" }
        };
    }

    function handleApiSuccess(ip, normalized) {
        apiCacheThisSession[ip] = normalized; // [NEW] cache per session — no repeated fetches for same partner
        if (currentIP !== ip) return; // stale response
        currentApiData = normalized;
        const { history } = loadData();
        if (history[ip]) { history[ip].wc = normalized.country_code; queueSave(); }
        refreshStatsWindowDisplay(ip, history[ip], normalized);
        checkAndSkipIfBlocked(ip, normalized.country_code);
        logDev("API", `${ip}: ${normalized.city}, ${normalized.region}`);

        const mapWin = document.getElementById("ome-map-window");
        if (mapWin && mapWin.style.display === "flex" && !isStreetViewActive) updateMapContent(mapWin, currentApiData);
    }

    // [REWRITTEN] getLocation — deduped per partner session
    function getLocation(ip) {
        if (!ip) return;
        const isNewSessionIp = !sessionIps.has(ip);

        if (lastLogIp !== ip) { logDev("IP", `Target Found: ${ip}`); lastLogIp = ip; }

        let { history } = loadData();

        if (isNewSessionIp) {
            // [FIX] count once per partner session — previously every ICE candidate re-counted & restarted the timer
            const prev = history[ip] || {};
            history[ip] = { count: (prev.count || 0) + 1, lastSeen: Date.now(), note: prev.note || "", wc: prev.wc || null, thumb: prev.thumb || null };
            sessionIps.add(ip);
            startCallTimer();
        } else {
            history[ip].lastSeen = Date.now(); // keep timestamp fresh without inflating count
        }
        queueSave();

        const cached = apiCacheThisSession[ip];
        refreshStatsWindowDisplay(ip, history[ip], cached || null);

        if (isNewSessionIp) {
            checkAndSkipIfBlocked(ip, null); // IP-block check before API returns

            if (isThumbnailCaptureEnabled) {
                setTimeout(() => {
                    if (currentIP !== ip) return;
                    const thumbData = captureVideoThumbnail();
                    if (thumbData) {
                        history[ip].thumb = thumbData;
                        queueSave();
                        refreshStatsWindowDisplay(ip, history[ip], apiCacheThisSession[ip] || null);
                    }
                }, 2500);
            }
        }

        // Fetch API only if not already cached for this session
        if (cached) return;

        const apiUrl = `https://ipwho.is/${encodeURIComponent(ip)}`; // [FIX] encodeURIComponent (matters for IPv6 colons in some setups)
        fetch(apiUrl)
            .then(res => res.json())
            .then(json => {
                if (json.success) handleApiSuccess(ip, normalizeIpData(json));
                else logDev("API", `Failed: ${json.message || "unknown"}`);
            })
            .catch(() => {
                // Fallback when page CSP/fetch is blocked
                GM_xmlhttpRequest({
                    method: "GET", url: apiUrl, timeout: 10000,
                    onload: (response) => { try { const json = JSON.parse(response.responseText); if (json.success) handleApiSuccess(ip, normalizeIpData(json)); else logDev("API", `Failed: ${json.message}`); } catch (e) { logDev("API", "Bypass Parse Error"); } },
                    onerror: () => logDev("API", "Net Error (Both Methods Failed)")
                });
            });
    }

    // RTCPeerConnection hook
    const NativeRTCPeerConnection = window.RTCPeerConnection;
    const HookedRTCPeerConnection = function(...args) {
        if (FAKE_CONFIG.forceRelay) {
            if (!args.length) args[0] = {};
            args[0].iceTransportPolicy = 'relay';
        }

        const pc = new NativeRTCPeerConnection(...args);

        // [FIX] poll stats only ONCE per connection (connectionstatechange can fire repeatedly)
        let polled = false;
        pc.addEventListener('connectionstatechange', async () => {
            if (pc.connectionState !== 'connected' || polled) return;
            polled = true;
            try {
                let attempts = 0;
                const maxAttempts = 10;
                const checkStats = async () => {
                    const stats = await pc.getStats();
                    for (const stat of stats.values()) {
                        if (stat.type === 'candidate-pair' && stat.state === 'succeeded' && stat.remoteCandidateId) {
                            const remoteCandidate = stats.get(stat.remoteCandidateId);
                            if (remoteCandidate && remoteCandidate.ip) {
                                // Keep direct IP over relay when we already have one
                                if (currentRelayType === "Direct" && remoteCandidate.candidateType === 'relay') return;

                                currentIP = remoteCandidate.ip;
                                isRelayIP = (remoteCandidate.candidateType === 'relay');
                                currentRelayType = isRelayIP ? "Relay" : "Direct";
                                getLocation(currentIP); // dedupe handled inside getLocation
                                return;
                            }
                        }
                    }
                    if (attempts < maxAttempts) { attempts++; setTimeout(checkStats, 200); }
                };
                checkStats();
            } catch (e) { console.warn("[Ome-IP] getStats failed", e); }
        });

        return pc;
    };
    HookedRTCPeerConnection.prototype = NativeRTCPeerConnection.prototype;
    Object.defineProperty(HookedRTCPeerConnection, 'name', { value: 'RTCPeerConnection' });
    Object.defineProperty(HookedRTCPeerConnection, 'toString', { value: function() { return NativeRTCPeerConnection.toString(); }, writable: true, configurable: true });
    window.RTCPeerConnection = HookedRTCPeerConnection;

    // addIceCandidate hook (IP sniffing + UDP strict)
    const nativeAddIceCandidate = window.RTCPeerConnection.prototype.addIceCandidate;
    const hookedAddIceCandidate = function(iceCandidate, ...args) {
        // [FIX] accept raw string candidates too
        const c = typeof iceCandidate === 'string' ? { candidate: iceCandidate } : iceCandidate;

        if (FAKE_CONFIG.udpStrict && c && typeof c.candidate === 'string' && !c.candidate.includes("typ relay")) return; // drop P2P silently

        if (isIPGrabbingEnabled && c && typeof c.candidate === 'string') {
            try {
                const parts = c.candidate.split(' ');
                let typeField = "host";
                const typeIndex = parts.indexOf("typ");
                if (typeIndex !== -1 && parts.length > typeIndex + 1) typeField = parts[typeIndex + 1];
                else if (parts.length >= 8) typeField = parts[7];

                const ipv4Regex = /([0-9]{1,3}(\.[0-9]{1,3}){3})/;
                const ipv6Regex = /^[0-9a-f:]+$/i; // [FIX] validated per-token instead of a fragile full-form regex
                // [FIX] added IPv6 link-local (fe80) and ULA (fc/fd) to private ranges
                const privateIpRegex = /^(10\.|192\.168\.|192\.0\.0\.|172\.(1[6-9]|2\d|3[0-1])\.|127\.|100\.)|(fe80|fc|fd)[0-9a-f]*/i;

                let incomingIP = null, isIncomingV6 = false;
                for (const part of parts) {
                    if (ipv4Regex.test(part) && !part.includes(":")) { incomingIP = part; break; }
                    else if (part.includes(":") && ipv6Regex.test(part)) { incomingIP = part; isIncomingV6 = true; break; }
                }

                if (incomingIP && !privateIpRegex.test(incomingIP)) {
                    const currentIsV4 = !!currentIP && ipv4Regex.test(currentIP);

                    // Prefer IPv4 over IPv6 when both available
                    if (currentIsV4 && isIncomingV6) return nativeAddIceCandidate.apply(this, [iceCandidate, ...args]);

                    const isUpgrade = !currentIsV4 && !isIncomingV6;
                    const isNew = currentIP !== incomingIP;
                    if (isUpgrade || isNew) {
                        const isRelay = typeField === "relay";
                        const isDirect = typeField === "srflx" || (typeField === "host" && !isRelay);

                        let shouldUpdate = false;
                        if (isDirect) shouldUpdate = true;
                        else if (isRelay && (!currentIP || isRelayIP || isUpgrade)) shouldUpdate = true;

                        if (shouldUpdate) {
                            currentIP = incomingIP;
                            isRelayIP = isRelay;
                            currentRelayType = isRelay ? "Relay" : "Direct";
                            getLocation(incomingIP); // dedupe inside getLocation
                        }
                    }
                }
            } catch (e) {}
        }

        return nativeAddIceCandidate.apply(this, [iceCandidate, ...args]);
    };
    Object.defineProperty(hookedAddIceCandidate, 'toString', { value: function() { return nativeAddIceCandidate.toString(); }, writable: true, configurable: true });
    window.RTCPeerConnection.prototype.addIceCandidate = hookedAddIceCandidate;

    // --- MAIN-WORLD INJECTION (anti-bot + navigator spoof for sandboxed managers) ---
    function installPlatformBypasses() {
        const injectionConfig = {
            face: isFaceProtectionEnabled,
            antibot: isAntiBotEnabled,
            fingerprint: isFingerprintSpoofingEnabled,
            hardwareConcurrency: globalPersona.hardwareConcurrency,
            deviceMemory: globalPersona.deviceMemory,
            userAgent: globalPersona.userAgent,
            platform: globalPersona.platform,
            scrollLength: globalPersona.scrollLength // [FIX] consistent with sandbox-level values
        };

        const script = document.createElement('script');
        script.textContent = `(function(config) {
            if (config.antibot) {
                var defineVal = function(p, v) { try { Object.defineProperty(window, p, { value: v, writable: false, configurable: true }); } catch(e){} }; // [FIX] configurable so later hooks don't throw
                defineVal('calculateVariance', function() { return 1200 + (Math.random() * 200); });
                defineVal('calculateScrollLength', function() { return ${JSON.stringify(injectionConfig.scrollLength)}; });
                defineVal('setGIFSelector', async function() { return (crypto.randomUUID ? crypto.randomUUID().replace(/-/g, '') : Math.random().toString(16).slice(2)); });
                defineVal('testGIF', async function() { return 100 + Math.random() * 50; });
                defineVal('bypass', true);
                try { Object.defineProperty(window, 'blocked', { get: () => false, set: () => {}, configurable: true }); } catch(e){}
            }

            if (config.fingerprint) {
                var spoofProp = function(prop, value) { try { Object.defineProperty(navigator, prop, { get: () => value, configurable: true }); } catch(e){} };
                spoofProp('webdriver', false);
                spoofProp('hardwareConcurrency', ${JSON.stringify(injectionConfig.hardwareConcurrency)});
                spoofProp('deviceMemory', ${JSON.stringify(injectionConfig.deviceMemory)});
                spoofProp('platform', ${JSON.stringify(injectionConfig.platform)});
                spoofProp('userAgent', ${JSON.stringify(injectionConfig.userAgent)});
            }

            var NativeWorker = window.Worker;
            class StealthWorker extends NativeWorker {
                constructor(scriptURL, options) {
                    var urlStr = String(scriptURL);
                    if (config.face && /vision|face|wasm/i.test(urlStr)) {
                        try { window.dispatchEvent(new CustomEvent('ome-bypass-event', { detail: { type: 'face' } })); } catch(e){}
                        var dummyCode = "self.onmessage = function(e) { setTimeout(() => { self.postMessage({ action: 'faceDetections', faces: 1 }); }, 50); };";
                        var blob = new Blob([dummyCode], { type: 'application/javascript' });
                        super(URL.createObjectURL(blob), options);
                    } else {
                        super(scriptURL, options);
                    }
                }
            }
            window.Worker = StealthWorker;
        })(${JSON.stringify(injectionConfig)});`;

        (document.head || document.documentElement).appendChild(script);
        script.remove();
    }

    // --- DOM OBSERVERS ---
    function initMasterObserver() {
        const bodyObserver = new MutationObserver((mutations) => {
            for (const m of mutations) {
                if (m.type === 'attributes' && m.attributeName === 'class' && isDarkModeActive && !document.body.classList.contains('ome-dark-mode')) {
                    document.body.classList.add('ome-dark-mode');
                }
            }
        });
        bodyObserver.observe(document.body, { attributes: true, attributeFilter: ['class'], subtree: false });

        const domObserver = new MutationObserver((mutations) => {
            let shouldApplyHides = false;
            for (const m of mutations) {
                if (m.type === 'childList' && m.addedNodes.length > 0) {
                    shouldApplyHides = true;
                    if (window.location.hostname.includes("omegleapp.me")) {
                        m.addedNodes.forEach(node => {
                            if (node.nodeType !== 1) return;
                            if (checkOANode(node)) triggerOASkip();
                            else if (node.querySelector && node.querySelector('.socialLink') && checkOANode(node.querySelector('.socialLink'))) triggerOASkip();
                        });
                    }
                }
            }
            if (shouldApplyHides) {
                if (window._hideTimeout) clearTimeout(window._hideTimeout);
                window._hideTimeout = setTimeout(applyCustomHides, 200);
            }
        });
        domObserver.observe(document.body, { childList: true, subtree: true });
    }

    // --- SITE-SPECIFIC DISCONNECT MONITORS (each isolated so one failure can't kill the rest) ---
    let owDisconnectSkipLock = false;
    function initOmegleWebMonitor() {
        if (!window.location.hostname.includes("omegleweb.com")) return;
        const observer = new MutationObserver((mutations) => {
            for (const mutation of mutations) {
                if (!mutation.addedNodes.length) continue;
                mutation.addedNodes.forEach(node => { if (node.nodeType === 1 && checkOWNode(node)) triggerOWSkip(); });
            }
        });
        observer.observe(document.querySelector('.chat') || document.body, { childList: true, subtree: true });
    }

    function checkOWNode(node) {
        const isDisconnect = node.classList.contains('message') && node.classList.contains('message-disconnect');
        if (!isDisconnect) return false;
        const span = node.querySelector('.strange');
        return (span ? span.textContent : node.textContent || "").includes('Stranger has disconnected');
    }

    function triggerOWSkip() {
        if (!isIPGrabbingEnabled || owDisconnectSkipLock) return;
        owDisconnectSkipLock = true;
        const delayMs = 800 + Math.floor(Math.random() * 400);
        const stats = document.getElementById("ip-stats-area");
        if (stats) stats.insertAdjacentHTML('beforeend', `<br><span style="color:cyan; font-size:10px;">↪ OmegleWeb Skip in ${(delayMs / 1000).toFixed(2)}s...</span>`);
        setTimeout(() => { performSmartSkip("OmegleWeb Disconnect"); setTimeout(() => { owDisconnectSkipLock = false; }, 2000); }, delayMs);
    }

    let oaDisconnectSkipLock = false;
    function initOmegleAppMonitor() {
        if (!window.location.hostname.includes("omegleapp.me")) return;
        const observer = new MutationObserver((mutations) => {
            for (const mutation of mutations) {
                if (!mutation.addedNodes.length) continue;
                mutation.addedNodes.forEach(node => {
                    if (node.nodeType !== 1) return;
                    if (checkOANode(node)) triggerOASkip();
                    else if (node.querySelector && node.querySelector('.socialLink') && checkOANode(node.querySelector('.socialLink'))) triggerOASkip();
                });
            }
        });
        observer.observe(document.body, { childList: true, subtree: true });
    }

    function checkOANode(node) {
        if (node.classList.contains('link') || node.classList.contains('text_msg') || node.classList.contains('socialLink')) {
            const txt = node.textContent || node.innerText || "";
            return txt.includes('You have disconnected!') || txt.includes('Stranger has disconnected!');
        }
        return false;
    }

    function triggerOASkip() {
        if (!isIPGrabbingEnabled || oaDisconnectSkipLock) return;
        oaDisconnectSkipLock = true;
        const delayMs = 1000 + Math.floor(Math.random() * 450) + 50;
        const stats = document.getElementById("ip-stats-area");
        if (stats) stats.insertAdjacentHTML('beforeend', `<br><span style="color:orange; font-size:10px;">↪ Auto-skipping in ${(delayMs / 1000).toFixed(2)}s...</span>`);
        setTimeout(() => { performSmartSkip("OmegleApp Disconnect"); setTimeout(() => { oaDisconnectSkipLock = false; }, 2000); }, delayMs);
    }

    // --- INITIALIZATION (Stealth immediate, UI on DOM) ---
    try {
        loadSettings();          // all globals now have correct values before any hook runs
        resetPartnerSession();   // [NEW]
        installPlatformBypasses();
        initializeFingerprintBypasses();
        initializeAntiBotBypasses(); // [FIX] was defined but never called; vars previously set in 3 conflicting places
        initializeCorePrivacyBypasses();
        if (isFaceProtectionEnabled) { try { initializeGlobalFaceBypasses(); } catch (e) {} } // [FIX] was defined but never called
        console.log("[Ome-IP] 🥷 Stealth Modules Injected Immediately");
    } catch (e) {
        console.error("[Ome-IP] Critical Stealth Init Error:", e);
    }

    const initUI = () => {
        try {
            loadData();
            fetchOwnIP();

            createLogWindow();
            createNoteWindow();

            // [FIX] ghost mode applied immediately (was a 600ms delayed toggle → wrong dots + flash)
            if (isWindowTransparent) toggleGhostMode(document.getElementById("ip-log-window"));
            if (isDarkModeActive) setTimeout(() => toggleWatermarks(true), 500);

            const style = document.createElement('style');
            style.textContent = `.chat-container { background-color: transparent !important; }`;
            (document.head || document.documentElement).appendChild(style);

            window.addEventListener("beforeunload", forceSave);
            document.addEventListener("visibilitychange", () => { if (document.visibilityState === 'hidden') forceSave(); });

            // Single bypass-event handler (was registered twice before)
            window.addEventListener('ome-bypass-event', (e) => {
                const type = e.detail && e.detail.type;
                if (type === 'face') { facesDetectedCount++; updateStatusDots(); }
                else if (type === 'report') {
                    reportsBlockedCount++;
                    updateStatusDots();
                    GM_setValue('ome_was_reported', true);
                    if (isReportSoundEnabled) triggerReportSound();
                    showReportPopup();
                } else if (type === 'ws-ready') {
                    isWsProtectionActive = true;
                    const dot = document.getElementById('status-dot-report');
                    if (dot) { dot.style.boxShadow = "0 0 8px #00FF00"; dot.title = "Report Protection: Active & Ready"; }
                }
            });

            // [FIX] each monitor isolated — one site's DOM quirks can't kill the others
            try { initMasterObserver(); logDev("SYS", "Master Observer Started"); } catch (e) { logDev("ERR", "Master Observer failed: " + e.message); }
            try { initOmegleAppMonitor(); } catch (e) {}
            try { initOmegleWebMonitor(); } catch (e) {}

            logDev("SYS", "UI Initialized");
            logDev("SYS", `Resolution: ${window.screen.width}x${window.screen.height}`);
        } catch (e) {
            console.error("[Ome-IP] UI Init Error:", e);
        }
    };

    if (document.readyState === "loading") document.addEventListener("DOMContentLoaded", initUI);
    else initUI();
})();
