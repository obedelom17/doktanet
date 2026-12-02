# Envoyer des emails gratuitement (sans domaine)

Resend exige un domaine à vous. Sans domaine ni budget, utilisez un relais **Google Apps Script** : les emails partent de votre compte Gmail.
Limite Google : **100 destinataires par jour** (compte gmail.com). Suffisant pour démarrer ; au-delà, achetez un domaine et passez à Resend.

## 1. Créer le relais
1. Ouvrir https://script.google.com avec le Gmail qui enverra les emails > **Nouveau projet**.
2. Remplacer tout le code par :

```javascript
const SECRET = 'COLLEZ_ICI_UNE_CHAINE_SECRETE_LONGUE';

function doPost(e) {
  let sent = 0;
  try {
    const data = JSON.parse(e.postData.contents);
    if (data.secret !== SECRET) return out({ ok: false });
    for (const m of (data.mails || []).slice(0, 100)) {
      if (MailApp.getRemainingDailyQuota() < 1) break;
      try {
        MailApp.sendEmail({ to: m.to, subject: m.subject, htmlBody: m.html, name: 'DoktaNet' });
        sent++;
      } catch (err) { /* adresse invalide : on continue */ }
    }
    return out({ ok: true, sent });
  } catch (err) { return out({ ok: false }); }
}
function out(o) { return ContentService.createTextOutput(JSON.stringify(o)).setMimeType(ContentService.MimeType.JSON); }
```

3. Cliquer **Déployer > Nouveau déploiement > Application Web** : exécuter en tant que **Moi**, accès **Tout le monde**. Autoriser les permissions (Gmail), copier l'URL `https://script.google.com/macros/s/.../exec`.

## 2. Configurer DoktaNet (Cloudflare Pages > Variables)
- `MAIL_RELAY_URL` = l'URL copiée
- `MAIL_RELAY_SECRET` = la même chaîne que `SECRET` dans le script

Redéployer. Ne pas définir `RESEND_API_KEY` (s'il est défini, Resend est utilisé à la place).

## 3. Tester
Créer un compte patient avec une autre adresse email : l'email de bienvenue doit arriver (vérifier les spams).

## Limites
- Les emails peuvent arriver dans les spams (expéditeur Gmail, pas de domaine d'envoi dédié).
- 100 destinataires/jour au total : les annonces admin à beaucoup d'utilisateurs seront tronquées. Les notifications dans l'application ne sont pas limitées.
- Si vous modifiez le script, redéployer en **nouvelle version**.
