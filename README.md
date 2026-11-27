const http = require('http');
const { chromium } = require('playwright');

let position = null;

const CONFIG = {
    port: 8080,
    salon: process.env.DM_SALON?.trim() || 'Démolition',
    nombreBots: 50,
    largeur: 320,
    hauteur: 180,
    distanceArret: 150,
    intervalle: 200,
    intervalleEspace: 100,
    expiration: 2000,
    headless: true,
    delaiRespawn: 1500,
    delaiLancement: 3000
};

// SERVEUR HTTP

const serveur = http.createServer((req, res) => {
    res.setHeader('Content-Type', 'application/json');

    if (req.url === '/test' && req.method === 'GET') {
        return res.end(JSON.stringify({ status: 'OK' }));
    }

    if (req.url === '/position' && req.method === 'POST') {
        let body = '';

        req.on('data', chunk => {
            body += chunk;
            if (body.length > 4096) req.destroy();
        });

        req.on('end', () => {
            try {
                const data = JSON.parse(body);

                if (!Number.isFinite(data.x) ||
                    !Number.isFinite(data.y)) {
                    throw new Error('Position invalide');
                }

                position = {
                    x: data.x,
                    y: data.y,
                    date: Date.now()
                };

                res.end(JSON.stringify({ status: 'OK' }));

            } catch {
                res.statusCode = 400;
                res.end(JSON.stringify({ status: 'ERROR' }));
            }
        });

        return;
    }

    if (req.url === '/position' && req.method === 'GET') {
        return res.end(JSON.stringify(position));
    }

    res.statusCode = 404;
    res.end(JSON.stringify({ status: 'NOT_FOUND' }));
});

function attendre(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}

// AFFICHAGE CMD

function log(id, ...messages) {
    if (messages[0] === 'SUIVI ACTIF') return;
    if (messages[0] === 'En attente des positions...') return;

    console.log(`[BOT ${id}]`, ...messages);
}

// GESTION DES COOKIES

async function gererCookies(page, id) {
    const debut = Date.now();

    while (Date.now() - debut < 20000) {
        for (const frame of page.frames()) {
            try {
                const bouton = frame.getByText(
                    /continuer\s+sans\s+accepter/i
                ).first();

                if (await bouton.isVisible()) {
                    await bouton.click({
                        timeout: 2000
                    });

                    log(id, 'Cookies refuses');

                    await attendre(1000);

                    return true;
                }
            } catch {}
        }

        await attendre(500);
    }

    return false;
}

// CONNEXION AUTOMATIQUE

async function rejoindrePartie(page, id) {
    log(id, 'Ouverture de Agar.io...');

    await page.goto('https://jeu.video/agario/', {
        waitUntil: 'domcontentloaded'
    });

    await gererCookies(page, id);

    // FERMETURE FENETRE BLACK FRIDAY

    log(id, 'Fermeture de la fenetre promotionnelle...');

    await attendre(1500);

    await page.mouse.click(272, 48).catch(() => {});

    await attendre(1500);

    log(id, 'Selection du salon : ' + CONFIG.salon);

    await page.getByText(
        CONFIG.salon,
        { exact: true }
    ).first().click({
        timeout: 30000
    });

    await page.getByRole('button', {
        name: 'JOUER',
        exact: true
    }).click({
        timeout: 30000
    });

    log(id, 'Connexion demandee');

    await attendre(5000);
}

// CALCUL DE DIRECTION

function calculerDirection(moi, cible) {
    const dx = cible.x - moi.x;
    const dy = cible.y - moi.y;

    const distance = Math.hypot(dx, dy);

    const cx = CONFIG.largeur / 2;
    const cy = CONFIG.hauteur / 2;

    if (distance <= CONFIG.distanceArret) {
        return { x: cx, y: cy, distance };
    }

    const rayon = Math.min(
        CONFIG.largeur,
        CONFIG.hauteur
    ) * 0.4;

    return {
        x: cx + dx / distance * rayon,
        y: cy + dy / distance * rayon,
        distance
    };
}

// CLIENT SECONDAIRE

async function lancerBot(navigateur, id) {
    const port = 30000 + ((id - 1) % 10) + 1;

    const contexte = await navigateur.newContext({
        viewport: {
            width: CONFIG.largeur,
            height: CONFIG.hauteur
        },
        proxy: {
            server: `http://127.0.0.1:${port}`
        }
    });

    const page = await contexte.newPage();

    try {
        await page.addInitScript(() => {
            window.botCamera = null;

            const P = CanvasRenderingContext2D.prototype;
            const arc = P.arc;

            P.arc = function(x, y, r, ...args) {
                if (
                    r <= 20 &&
                    this.canvas.width > 250 &&
                    this.canvas.width !== this.canvas.height
                ) {
                    const m = this.getTransform();

                    if (m.a && m.d) {
                        window.botCamera = {
                            x: Math.round(
                                (this.canvas.width / 2 - m.e) / m.a
                            ),
                            y: Math.round(
                                (this.canvas.height / 2 - m.f) / m.d
                            ),
                            date: Date.now()
                        };
                    }
                }

                return arc.call(this, x, y, r, ...args);
            };
        });

        await rejoindrePartie(page, id);

        log(id, 'Client HEADLESS initialise');
        log(id, 'Suivi + ESPACE actifs');

        let dernierRespawn = 0;
        let dernierEspace = 0;

        let nombreMorts = 0;
        let nombreEspaces = 0;

        let enMouvement = false;
        let respawnEnCours = false;

        while (!page.isClosed()) {
            try {
                const maintenant = Date.now();

                // DETECTION DE LA MORT

                let boutonRejouer = page.getByRole(
                    'button',
                    { name: /rejouer/i }
                ).first();

                if (!(await boutonRejouer.isVisible())) {
                    boutonRejouer = page.getByText(
                        /^\s*REJOUER\s*$/i
                    ).first();
                }

                const mort = await boutonRejouer.isVisible();

                if (mort) {
                    if (!respawnEnCours) {
                        nombreMorts++;
                        respawnEnCours = true;

                        log(
                            id,
                            'MORT DETECTEE - Total :',
                            nombreMorts
                        );
                    }

                    if (
                        maintenant - dernierRespawn >=
                        CONFIG.delaiRespawn
                    ) {
                        dernierRespawn = maintenant;

                        await page.mouse.move(
                            CONFIG.largeur / 2,
                            CONFIG.hauteur / 2
                        );

                        enMouvement = false;

                        await page.evaluate(() => {
                            window.botCamera = null;
                        });

                        await boutonRejouer.click({
                            timeout: 3000
                        });

                        await attendre(CONFIG.delaiRespawn);
                    }

                    await attendre(CONFIG.intervalle);

                    continue;
                }

                // RECUPERATION DES COORDONNEES

                const secondaire = await page.evaluate(() => {
                    return window.botCamera;
                });

                const cameraValide =
                    secondaire &&
                    Number.isFinite(secondaire.x) &&
                    Number.isFinite(secondaire.y) &&
                    maintenant - secondaire.date < CONFIG.expiration;

                if (respawnEnCours && cameraValide) {
                    respawnEnCours = false;

                    log(id, 'REAPPARITION DETECTEE');
                }

                // SUIVI AUTOMATIQUE

                const positionsValides =
                    cameraValide &&
                    position &&
                    maintenant - position.date < CONFIG.expiration;

                if (positionsValides) {
                    const direction = calculerDirection(
                        secondaire,
                        position
                    );

                    await page.mouse.move(
                        direction.x,
                        direction.y
                    );

                    enMouvement = true;

                    // ESPACE AUTOMATIQUE

                    if (
                        maintenant - dernierEspace >=
                        CONFIG.intervalleEspace
                    ) {
                        await page.keyboard.press('Space');

                        dernierEspace = maintenant;

                        nombreEspaces++;
                    }

                } else {
                    if (enMouvement) {
                        await page.mouse.move(
                            CONFIG.largeur / 2,
                            CONFIG.hauteur / 2
                        );

                        enMouvement = false;
                    }
                }

            } catch (erreur) {
                log(id, 'Erreur :', erreur.message);
            }

            await attendre(CONFIG.intervalle);
        }

    } catch (erreur) {
        log(id, 'Erreur client :', erreur.message);

        if (!page.isClosed()) {
            await page.screenshot({
                path: `erreur-bot-${id}.png`
            }).catch(() => {});
        }

    } finally {
        await contexte.close();

        log(id, 'Client ferme');
    }
}

// GESTIONNAIRE DES BOTS

async function lancerBots() {
    const navigateur = await chromium.launch({
        headless: CONFIG.headless
    });

    const bots = [];

    for (let id = 1; id <= CONFIG.nombreBots; id++) {
        log(id, 'Lancement...');

        bots.push(
            lancerBot(navigateur, id).catch(erreur => {
                log(id, 'Erreur fatale :', erreur.message);
            })
        );

        if (id < CONFIG.nombreBots) {
            await attendre(CONFIG.delaiLancement);
        }
    }

    await Promise.allSettled(bots);

    await navigateur.close();
}

// DEMARRAGE

serveur.listen(CONFIG.port, '127.0.0.1', () => {
    console.log('================================');
    console.log('      DEMOLITION MANAGER V4');
    console.log('================================');
    console.log('Serveur HTTP actif');
    console.log('Mode HEADLESS active');
    console.log('Salon :', CONFIG.salon);
    console.log('Nombre de bots :', CONFIG.nombreBots);
    console.log('Resolution : 640x360');
    console.log('Mode economique active');
    console.log('================================');

    lancerBots().catch(console.error);
});

serveur.on('error', erreur => {
    console.error('Erreur serveur :', erreur.message);
});

process.on('SIGINT', () => {
    console.log('\nArret du gestionnaire...');
    process.exit(0);
});

c'est où que ça gère l'ouverture de la page ?
