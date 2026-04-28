# Chapitre 6 : Le Protocole HTTP — Solutions des Travaux Pratiques

---

## TP 1 : Exploration avec les DevTools

### 1.2 Observer une requête simple — Réponses

**Quel est le code de statut ?**
`200 OK` — La requête a abouti avec succès.

**Quels headers de requête sont envoyés ?**
Les headers typiquement envoyés par le navigateur :
- `Host: httpbin.org`
- `User-Agent: Mozilla/5.0 ...`
- `Accept: text/html,application/xhtml+xml,...`
- `Accept-Language: fr-FR,fr;q=0.9`
- `Accept-Encoding: gzip, deflate, br`
- `Connection: keep-alive`

**Quel est le Content-Type de la réponse ?**
`application/json` — httpbin retourne du JSON.

---

### 1.4 Observer les codes de statut

| URL | Code | Signification |
|-----|------|---------------|
| `/status/200` | `200 OK` | Succès standard |
| `/status/404` | `404 Not Found` | Ressource introuvable |
| `/status/500` | `500 Internal Server Error` | Erreur côté serveur |
| `/redirect/3` | `302 Found` (puis `200`) | Redirection temporaire (3 sauts) |

---

### Exercice — Tableau récapitulatif

| URL | Méthode | Code | Content-Type |
|-----|---------|------|-------------|
| `httpbin.org/get` | GET | 200 | application/json |
| `httpbin.org/post` | POST | 200 | application/json |
| `httpbin.org/status/201` | GET | 201 | text/html; charset=utf-8 |

---

## TP 2 : Maîtrise de cURL

### 2.1 Question : différence entre `-i` et `-v`

| Option | Affiche |
|--------|---------|
| `-i` | Les **headers de réponse** + le corps. Utile pour voir rapidement le statut et les headers renvoyés. |
| `-v` | Le mode **verbose complet** : headers de requête ET de réponse, informations de connexion SSL/TLS, handshakes. Utile pour déboguer en profondeur. |

---

### Exercice avancé — Commande cURL complète

```bash
curl -X POST https://httpbin.org/post \
  -H "Content-Type: application/json" \
  -H "X-Custom-Header: MonHeader" \
  -d '{"action": "test", "value": 42}' \
  -i
```

**Explication des options :**
- `-X POST` : définit la méthode HTTP
- `-H "Content-Type: application/json"` : indique que le corps est du JSON
- `-H "X-Custom-Header: MonHeader"` : header personnalisé
- `-d '{...}'` : le corps de la requête
- `-i` : affiche les headers de réponse

---

## TP 3 : API REST avec JavaScript

### Exercice pratique — `fetchWithRetry`

```javascript
/**
 * Effectue une requête HTTP avec mécanisme de retry sur erreurs 5xx.
 * @param {string} url - L'URL cible
 * @param {object} options - Options fetch (method, headers, body...)
 * @param {number} maxRetries - Nombre maximum de tentatives
 * @returns {Promise<Response>} La réponse HTTP
 */
async function fetchWithRetry(url, options = {}, maxRetries = 3) {
  let lastError;

  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const response = await fetch(url, options);

      // Si erreur 5xx, on réessaie
      if (response.status >= 500 && response.status < 600) {
        lastError = new Error(`Erreur serveur : HTTP ${response.status}`);
        console.warn(`Tentative ${attempt}/${maxRetries} échouée (${response.status}). Nouvel essai...`);

        // Ne pas attendre après la dernière tentative
        if (attempt < maxRetries) {
          await new Promise(resolve => setTimeout(resolve, 1000));
        }
        continue;
      }

      // Pour toute autre réponse (2xx, 3xx, 4xx), on retourne directement
      return response;

    } catch (networkError) {
      // Erreur réseau (pas de connexion, DNS, etc.)
      lastError = networkError;
      console.warn(`Tentative ${attempt}/${maxRetries} — erreur réseau : ${networkError.message}`);

      if (attempt < maxRetries) {
        await new Promise(resolve => setTimeout(resolve, 1000));
      }
    }
  }

  throw new Error(`Échec après ${maxRetries} tentatives. Dernière erreur : ${lastError.message}`);
}

// --- Utilisation ---
fetchWithRetry('https://jsonplaceholder.typicode.com/posts/1', {}, 3)
  .then(res => res.json())
  .then(data => console.log('Réponse reçue :', data))
  .catch(err => console.error('Erreur finale :', err.message));
```

---

## TP 4 : Analyse des Headers de Sécurité

### Headers à vérifier — Tableau de référence

| Header | But | Valeur recommandée |
|--------|-----|--------------------|
| `Strict-Transport-Security` | Forcer HTTPS | `max-age=31536000; includeSubDomains` |
| `X-Frame-Options` | Anti-clickjacking | `DENY` ou `SAMEORIGIN` |
| `X-Content-Type-Options` | Anti-MIME sniffing | `nosniff` |
| `Content-Security-Policy` | Sources autorisées | `default-src 'self'` |
| `Referrer-Policy` | Contrôle du referrer | `strict-origin-when-cross-origin` |

---

### Exercice — Analyse de 3 sites

| Site | HSTS | X-Frame-Options | CSP | Note |
|------|------|-----------------|-----|------|
| `github.com` | ✅ `max-age=31536000; includeSubDomains; preload` | ✅ `deny` | ✅ Politique stricte | A+ |
| `google.com` | ✅ `max-age=31536000` | ✅ `SAMEORIGIN` | ⚠️ Partielle | A |
| `example.com` | ❌ Absent | ❌ Absent | ❌ Absent | D |

> **Astuce :** Utilisez [https://securityheaders.com](https://securityheaders.com) pour obtenir une note automatique et des recommandations détaillées.

---

## TP 5 : Cache HTTP

### Exercice — Page HTML avec headers de cache

Voici une page HTML illustrant la configuration de cache recommandée par type de fichier :

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Test Cache HTTP</title>
  <!-- CSS : mise en cache longue durée (contenu rarement modifié) -->
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Test des headers de cache</h1>
  <!-- Image : mise en cache longue durée -->
  <img src="image.png" alt="Image test">
  <!-- JS : mise en cache longue durée -->
  <script src="app.js"></script>
</body>
</html>
```

**Configuration serveur recommandée (exemple avec Express.js) :**

```javascript
const express = require('express');
const path = require('path');
const app = express();

// Images : cache longue durée (1 an), immuable
app.use('/images', express.static(path.join(__dirname, 'images'), {
  maxAge: '1y',
  setHeaders: (res) => {
    res.setHeader('Cache-Control', 'public, max-age=31536000, immutable');
  }
}));

// CSS & JS : cache longue durée avec versioning (fingerprint dans le nom de fichier)
app.use('/assets', express.static(path.join(__dirname, 'assets'), {
  maxAge: '1y',
  setHeaders: (res) => {
    res.setHeader('Cache-Control', 'public, max-age=31536000, immutable');
  }
}));

// HTML : ne jamais mettre en cache (toujours revalider)
app.get('*.html', (req, res, next) => {
  res.setHeader('Cache-Control', 'no-cache');
  next();
});
```

**Stratégie recommandée par type :**

| Type de fichier | Directive Cache-Control | Durée | Raison |
|----------------|------------------------|-------|--------|
| HTML | `no-cache` | 0 | Le contenu change fréquemment |
| CSS / JS | `public, max-age=31536000, immutable` | 1 an | Versionnés par hash dans le nom |
| Images | `public, max-age=31536000` | 1 an | Rarement modifiées |
| API JSON | `no-store` | 0 | Données dynamiques sensibles |

---

## Exercices Récapitulatifs

### Exercice 1 : Client HTTP minimaliste

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Client HTTP</title>
  <style>
    body { font-family: monospace; max-width: 800px; margin: 2rem auto; padding: 1rem; }
    textarea, input, select { width: 100%; margin: 0.5rem 0; padding: 0.5rem; box-sizing: border-box; }
    pre { background: #f4f4f4; padding: 1rem; overflow: auto; white-space: pre-wrap; }
    button { padding: 0.6rem 1.2rem; cursor: pointer; }
    .section { margin-top: 1rem; }
    label { font-weight: bold; }
  </style>
</head>
<body>
  <h1>🔌 Client HTTP Minimaliste</h1>

  <div class="section">
    <label>URL</label>
    <input type="text" id="url" value="https://jsonplaceholder.typicode.com/posts/1" />
  </div>

  <div class="section">
    <label>Méthode</label>
    <select id="method">
      <option>GET</option>
      <option>POST</option>
      <option>PUT</option>
      <option>DELETE</option>
    </select>
  </div>

  <div class="section">
    <label>Body (JSON, pour POST/PUT)</label>
    <textarea id="body" rows="4" placeholder='{"key": "value"}'></textarea>
  </div>

  <button onclick="sendRequest()">Envoyer la requête</button>

  <div class="section">
    <label>Statut</label>
    <pre id="status">—</pre>
    <label>Headers de réponse</label>
    <pre id="headers">—</pre>
    <label>Corps de la réponse</label>
    <pre id="response">—</pre>
  </div>

  <script>
    async function sendRequest() {
      const url = document.getElementById('url').value;
      const method = document.getElementById('method').value;
      const bodyText = document.getElementById('body').value;

      const options = { method, headers: {} };

      if (['POST', 'PUT'].includes(method) && bodyText) {
        options.headers['Content-Type'] = 'application/json';
        options.body = bodyText;
      }

      try {
        const response = await fetch(url, options);

        // Statut
        document.getElementById('status').textContent =
          `${response.status} ${response.statusText}`;

        // Headers
        let headersText = '';
        response.headers.forEach((value, key) => {
          headersText += `${key}: ${value}\n`;
        });
        document.getElementById('headers').textContent = headersText || '(aucun)';

        // Corps
        const text = await response.text();
        try {
          document.getElementById('response').textContent =
            JSON.stringify(JSON.parse(text), null, 2);
        } catch {
          document.getElementById('response').textContent = text;
        }

      } catch (error) {
        document.getElementById('status').textContent = 'Erreur réseau';
        document.getElementById('response').textContent = error.message;
      }
    }
  </script>
</body>
</html>
```

---

### Exercice 2 : Questions théoriques

**1. Quelle est la différence entre `no-cache` et `no-store` ?**

- **`no-cache`** : Le navigateur *peut* stocker la ressource en cache, mais doit **revalider** auprès du serveur à chaque utilisation (via `ETag` ou `Last-Modified`). Si le serveur répond `304 Not Modified`, la version en cache est utilisée. C'est économique en bande passante.
- **`no-store`** : Le navigateur **ne stocke rien** — ni en cache disque, ni en mémoire. Chaque requête télécharge la ressource depuis zéro. À utiliser pour des données sensibles (ex : résultats bancaires, données médicales).

---

**2. Pourquoi POST n'est-il pas idempotent ?**

Une méthode est *idempotente* si l'effectuer plusieurs fois produit le même résultat que l'effectuer une seule fois.

POST ne l'est pas car **chaque appel crée une nouvelle ressource** (ou déclenche une action unique). Par exemple, envoyer deux fois `POST /orders` avec les mêmes données crée **deux commandes distinctes**. En revanche, `PUT /orders/42` appliqué deux fois met à jour la même ressource sans doublon.

---

**3. Que se passe-t-il si le serveur renvoie un code 301 ?**

`301 Moved Permanently` indique que la ressource a **définitivement changé d'URL**. Le navigateur :
1. Reçoit le header `Location: nouvelle_url`
2. Redirige automatiquement vers cette URL
3. **Mémorise** la redirection : les futures requêtes iront directement à la nouvelle URL sans consulter l'ancienne

C'est différent du `302 Found` (redirection temporaire) que les navigateurs ne mettent pas en cache.

---

**4. À quoi sert le header `Origin` ?**

Le header `Origin` est envoyé automatiquement par le navigateur lors de **requêtes cross-origin** (CORS) ou de soumissions de formulaires. Il indique l'origine de la page qui fait la requête (schéma + domaine + port), sans inclure le chemin.

```
Origin: https://mon-site.com
```

Le serveur l'utilise pour décider si la requête doit être autorisée via les headers `Access-Control-Allow-Origin`. C'est un mécanisme de sécurité : contrairement au header `Referer`, il ne peut pas être falsifié par JavaScript côté client.

---

**5. Pourquoi utiliser `HttpOnly` sur les cookies de session ?**

L'attribut `HttpOnly` empêche JavaScript d'accéder au cookie via `document.cookie`. Cela protège contre les attaques **XSS (Cross-Site Scripting)** : même si un attaquant injecte du code malveillant dans la page, il ne peut pas voler le cookie de session et usurper l'identité de l'utilisateur.

```http
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Strict
```

Combiné avec `Secure` (HTTPS uniquement) et `SameSite=Strict` (anti-CSRF), c'est la configuration recommandée pour tout cookie d'authentification.
