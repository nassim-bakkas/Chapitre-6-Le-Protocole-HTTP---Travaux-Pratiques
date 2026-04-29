# Chapitre 6 : Le Protocole HTTP - Travaux Pratiques
**Nom :** _[Votre Nom]_  
**Date :** Avril 2026

---

## TP 1 : Exploration avec les DevTools

### Exercice — Tableau des requêtes

| URL | Méthode | Code | Content-Type |
|---|---|---|---|
| httpbin.org/get | GET | 200 OK | application/json |
| httpbin.org/post | POST | 200 OK | application/json |
| httpbin.org/status/201 | GET | 201 Created | text/html; charset=utf-8 |

### Réponses aux questions

**1.2 — Observer une requête simple (`https://httpbin.org/get`) :**
- **Code de statut :** `200 OK`
- **Headers de requête envoyés :** `Host`, `User-Agent`, `Accept`, `Accept-Encoding`, `Accept-Language`, `Connection`
- **Content-Type de la réponse :** `application/json`

**1.4 — Codes de statut observés :**
| URL | Code | Signification |
|---|---|---|
| httpbin.org/status/200 | 200 OK | Succès |
| httpbin.org/status/404 | 404 Not Found | Ressource introuvable |
| httpbin.org/status/500 | 500 Internal Server Error | Erreur serveur |
| httpbin.org/redirect/3 | 302 → 302 → 302 → 200 | 3 redirections avant succès |

---

## TP 2 : Maîtrise de cURL

### Question 2.1 — Différence entre `-i` et `-v`

- **`-i` (include)** : Affiche uniquement les **headers de réponse** suivis du corps de la réponse. Utile pour voir rapidement les métadonnées HTTP.
- **`-v` (verbose)** : Affiche **tout** — les headers de requête envoyés, les headers de réponse reçus, ainsi que les détails de connexion (handshake TLS, IP, port). Utile pour le débogage complet.

### Exercice avancé 2.5 — Commande cURL complète

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -H "X-Custom-Header: MonHeader" \
  -d '{"action": "test", "value": 42}' \
  -i \
  https://httpbin.org/post
```

**Explication des options :**
- `-X POST` : Spécifie la méthode HTTP
- `-H "Content-Type: application/json"` : Indique le type du body
- `-H "X-Custom-Header: MonHeader"` : Ajoute un header personnalisé
- `-d '{...}'` : Corps de la requête en JSON
- `-i` : Affiche les headers de réponse

---

## TP 3 : API REST avec JavaScript

### Exercice — `fetchWithRetry`

```javascript
async function fetchWithRetry(url, options = {}, maxRetries = 3) {
  let lastError;

  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const response = await fetch(url, options);

      // Si erreur 5xx, on réessaie
      if (response.status >= 500) {
        lastError = new Error(`Erreur serveur: HTTP ${response.status}`);
        console.warn(`Tentative ${attempt}/${maxRetries} échouée (${response.status}). Nouvelle tentative dans 1s...`);

        if (attempt < maxRetries) {
          await new Promise(resolve => setTimeout(resolve, 1000));
        }
        continue;
      }

      // Réponse valide (même 4xx) : on la retourne
      return response;

    } catch (networkError) {
      // Erreur réseau (pas de connexion, etc.)
      lastError = networkError;
      console.warn(`Tentative ${attempt}/${maxRetries} — Erreur réseau: ${networkError.message}`);

      if (attempt < maxRetries) {
        await new Promise(resolve => setTimeout(resolve, 1000));
      }
    }
  }

  throw lastError;
}

// Utilisation
fetchWithRetry('https://jsonplaceholder.typicode.com/posts/1', {}, 3)
  .then(res => res.json())
  .then(data => console.log('Résultat:', data))
  .catch(err => console.error('Échec définitif:', err.message));
```

---

## TP 4 : Analyse des Headers de Sécurité

### Exercice — Analyse de 3 sites

```bash
# Commandes utilisées
curl -s -D - https://github.com -o /dev/null | grep -i "strict\|x-frame\|x-content\|content-security\|referrer"
curl -s -D - https://google.com -o /dev/null | grep -i "strict\|x-frame\|x-content\|content-security\|referrer"
curl -s -D - https://wikipedia.org -o /dev/null | grep -i "strict\|x-frame\|x-content\|content-security\|referrer"
```

| Site | HSTS | X-Frame-Options | CSP | Note |
|---|---|---|---|---|
| github.com | ✅ `max-age=31536000; includeSubdomains; preload` | ✅ `deny` | ✅ Présent et détaillé | A+ |
| google.com | ✅ `max-age=31536000` | ❌ Absent (utilise CSP frame-ancestors) | ✅ Présent | A |
| wikipedia.org | ✅ `max-age=106384710` | ✅ `SAMEORIGIN` | ✅ Présent | A |

**Observations :**
- `github.com` a la configuration la plus complète avec HSTS preload.
- `google.com` n'utilise pas `X-Frame-Options` mais s'appuie sur CSP `frame-ancestors`, ce qui est la méthode moderne recommandée.
- `wikipedia.org` présente une bonne configuration globale.

---

## TP 5 : Cache HTTP

### Exercice — Page HTML avec headers de cache

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Test Cache HTTP</title>
  <!-- CSS avec cache long (1 an) car peu modifié -->
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <h1>Test Cache HTTP</h1>
  <!-- Image avec cache moyen (1 semaine) -->
  <img src="image.png" alt="Image test">
  <!-- JS avec cache court (1 heure) car souvent mis à jour -->
  <script src="app.js"></script>
</body>
</html>
```

**Headers de cache recommandés (configuration serveur) :**

```
# Pour les fichiers CSS (rarement modifiés)
Cache-Control: public, max-age=31536000, immutable
# → 1 an ; "immutable" indique que le contenu ne changera pas

# Pour les images (changements occasionnels)
Cache-Control: public, max-age=604800
# → 7 jours

# Pour les fichiers JavaScript (mises à jour fréquentes)
Cache-Control: public, max-age=3600
# → 1 heure

# Astuce : utiliser le cache-busting avec un hash dans le nom du fichier
# Ex: style.a3f5bc.css → permet max-age très long sans risque de fichier périmé
```

---

## Exercices Récapitulatifs

### Exercice 1 : Client HTTP minimaliste (JavaScript)

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Client HTTP</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 800px; margin: 30px auto; padding: 0 20px; }
    textarea, input, select { width: 100%; margin: 5px 0; padding: 8px; box-sizing: border-box; }
    button { padding: 10px 20px; background: #007bff; color: white; border: none; cursor: pointer; border-radius: 4px; }
    pre { background: #f4f4f4; padding: 15px; overflow-x: auto; border-radius: 4px; white-space: pre-wrap; }
    .status-ok { color: green; } .status-err { color: red; }
  </style>
</head>
<body>
  <h1>🌐 Client HTTP Minimaliste</h1>

  <label>URL :</label>
  <input type="text" id="url" value="https://jsonplaceholder.typicode.com/posts/1" />

  <label>Méthode :</label>
  <select id="method">
    <option>GET</option><option>POST</option><option>PUT</option><option>DELETE</option>
  </select>

  <label>Corps (JSON) :</label>
  <textarea id="body" rows="4" placeholder='{"title": "test"}'></textarea>

  <button onclick="sendRequest()">Envoyer la requête</button>

  <div id="result" style="display:none">
    <h2>Résultat</h2>
    <p><strong>Statut :</strong> <span id="status"></span></p>
    <h3>Headers de réponse :</h3>
    <pre id="headers"></pre>
    <h3>Corps de la réponse :</h3>
    <pre id="responseBody"></pre>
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
        const statusEl = document.getElementById('status');
        statusEl.textContent = `${response.status} ${response.statusText}`;
        statusEl.className = response.ok ? 'status-ok' : 'status-err';

        let headersText = '';
        response.headers.forEach((value, key) => { headersText += `${key}: ${value}\n`; });
        document.getElementById('headers').textContent = headersText;

        const data = await response.text();
        try {
          document.getElementById('responseBody').textContent = JSON.stringify(JSON.parse(data), null, 2);
        } catch {
          document.getElementById('responseBody').textContent = data;
        }
        document.getElementById('result').style.display = 'block';
      } catch (err) {
        alert('Erreur : ' + err.message);
      }
    }
  </script>
</body>
</html>
```

---

### Exercice 2 : Questions théoriques

**1. Quelle est la différence entre `no-cache` et `no-store` ?**

- **`no-cache`** : Le navigateur *peut* mettre la réponse en cache, mais doit **valider** auprès du serveur à chaque utilisation (via ETag ou Last-Modified). Si le contenu n'a pas changé, le serveur répond `304 Not Modified` et le cache local est utilisé.
- **`no-store`** : La réponse **ne doit jamais être mise en cache**, ni en mémoire ni sur disque. Utilisé pour les données sensibles (bancaires, médicales). Chaque requête repart du serveur sans exception.

---

**2. Pourquoi POST n'est-il pas idempotent ?**

Une méthode est **idempotente** si envoyer la même requête plusieurs fois produit le même résultat que l'envoyer une seule fois. `POST` **crée** une nouvelle ressource à chaque appel : envoyer le même formulaire 3 fois crée 3 entrées distinctes dans la base de données. À l'inverse, `PUT` (remplace) et `DELETE` (supprime) sont idempotents car le résultat reste le même quelle que soit la répétition.

---

**3. Que se passe-t-il si le serveur renvoie un code 301 ?**

`301 Moved Permanently` indique que la ressource a été **déplacée définitivement** vers une nouvelle URL fournie dans le header `Location`. Le client (navigateur ou cURL avec `-L`) effectue automatiquement une nouvelle requête vers cette URL. De plus, les navigateurs et moteurs de recherche **mémorisent** cette redirection : les futures requêtes iront directement à la nouvelle URL sans repasser par l'ancienne.

---

**4. À quoi sert le header `Origin` ?**

Le header `Origin` est envoyé automatiquement par le navigateur lors de **requêtes cross-origin** (CORS) — c'est-à-dire lorsqu'une page d'un domaine (ex: `https://monsite.com`) effectue une requête vers un autre domaine (ex: `https://api.autre.com`). Il indique la **source de la requête** (schéma + domaine + port). Le serveur l'utilise pour décider d'autoriser ou non la requête via les headers CORS (`Access-Control-Allow-Origin`). Cela protège contre les attaques CSRF et le vol de données cross-origin.

---

**5. Pourquoi utiliser `HttpOnly` sur les cookies de session ?**

L'attribut `HttpOnly` interdit à JavaScript d'accéder au cookie via `document.cookie`. Cela protège contre les attaques **XSS (Cross-Site Scripting)** : même si un attaquant injecte du code JavaScript malveillant dans la page, il ne pourra pas lire le cookie de session et donc ne pourra pas usurper l'identité de l'utilisateur. Le cookie est alors uniquement transmis par le navigateur dans les headers HTTP, de façon transparente et sécurisée.
