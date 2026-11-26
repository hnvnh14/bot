// ==UserScript==
// @name         Demolition Bridge V4
// @version      4.0
// @match        https://jeu.video/*
// @run-at       document-start
// @grant        GM_xmlhttpRequest
// @grant        unsafeWindow
// @connect      127.0.0.1
// ==/UserScript==

(() => {
    'use strict';

    let camera = null;
    let actif = false;
    let envoi = false;
    let etat = 'En attente';
    let position = null;

    // Lecture de la camera du jeu
    const P = unsafeWindow.CanvasRenderingContext2D.prototype;
    const arc = P.arc;

    P.arc = function(x, y, r, ...args) {

        if (
            r <= 20 &&
            this.canvas.width > 250 &&
            this.canvas.width !== this.canvas.height
        ) {
            const m = this.getTransform();

            if (m.a && m.d) {
                camera = {
                    a: m.a,
                    d: m.d,
                    e: m.e,
                    f: m.f,
                    w: this.canvas.width,
                    h: this.canvas.height,
                    date: Date.now()
                };
            }
        }

        return arc.call(this, x, y, r, ...args);
    };

    function lirePosition() {

        if (!camera) return null;

        if (Date.now() - camera.date > 2000) {
            return null;
        }

        return {
            x: Math.round(
                (camera.w / 2 - camera.e) / camera.a
            ),
            y: Math.round(
                (camera.h / 2 - camera.f) / camera.d
            )
        };
    }

    // Transmission des coordonnees
    function transmettre() {

        if (!actif || envoi) return;

        position = lirePosition();

        if (!position) {
            etat = 'Camera introuvable';
            return;
        }

        envoi = true;

        GM_xmlhttpRequest({
            method: 'POST',
            url: 'http://127.0.0.1:8080/position',

            headers: {
                'Content-Type': 'application/json'
            },

            data: JSON.stringify(position),
            timeout: 2000,

            onload: response => {
                envoi = false;

                etat = response.status === 200
                    ? 'CONNECTE'
                    : 'Erreur HTTP ' + response.status;
            },

            onerror: () => {
                envoi = false;
                etat = 'ERREUR';
            },

            ontimeout: () => {
                envoi = false;
                etat = 'TIMEOUT';
            }
        });
    }

    // Interface
    const panneau = document.createElement('div');

    panneau.style.cssText = `
        position:fixed;
        top:60px;
        left:20px;
        z-index:2147483647;
        background:#000;
        color:#00ff00;
        border:2px solid #00ff00;
        padding:15px;
        font:14px monospace;
    `;

    const infos = document.createElement('div');

    infos.style.whiteSpace = 'pre-line';

    const bouton = document.createElement('button');

    bouton.style.cssText = `
        margin-top:10px;
        padding:8px;
        width:100%;
        background:#175d28;
        color:white;
        cursor:pointer;
    `;

    bouton.onclick = () => {
        actif = !actif;
        etat = actif ? 'Connexion...' : 'Arrete';
        bouton.blur();
    };

    panneau.appendChild(infos);
    panneau.appendChild(bouton);

    setInterval(() => {

        if (!document.body) return;

        if (!panneau.isConnected) {
            document.body.appendChild(panneau);
        }

        position = lirePosition();

        infos.textContent = [
            'DEMOLITION BRIDGE V4',
            'Node.js : ' + etat,
            'Transmission : ' + (actif ? 'ON' : 'OFF'),
            'X : ' + (position ? position.x : '-'),
            'Y : ' + (position ? position.y : '-')
        ].join('\n');

        bouton.textContent = actif
            ? 'STOP'
            : 'ACTIVER PRINCIPAL';

    }, 250);

    setInterval(transmettre, 200);

})();
