# Pocket Agent Free – eigene Builds für Obtainium

Dieses Repository enthält keinen App-Code. Ein GitHub-Actions-Workflow baut
[Pocket Agent Free](https://github.com/sovereign-edge/pocket-agent) (die `free`-Variante) aus dem
neuesten signierten Upstream-Release. Er signiert die APK mit dem Schlüssel des Repo-Inhabers und
veröffentlicht sie hier als Release. Obtainium auf dem Handy holt die Updates von hier.

Das ist ein inoffizieller Build, nicht vom Upstream-Projekt. Die App steht unter Apache-2.0;
`LICENSE` und `NOTICE` liegen jedem Release bei.

## Ablauf

Der Workflow [`build-free.yml`](.github/workflows/build-free.yml) läuft täglich um 04:23 UTC.
Er lässt sich auch von Hand starten, dann optional mit einem bestimmten Tag.

1. Er ermittelt das neueste Upstream-Release (keine Vorabversionen).
2. Er baut nur, wenn GitHub die Tag-Signatur als gültig verifiziert und der Signierer das
   erwartete Upstream-Konto ist. Unsignierte Tags oder ein fremder Signierer brechen den Build ab.
3. Gibt es das Release hier schon, endet der Lauf nach wenigen Sekunden.
4. Er klont den Tag samt llama.cpp-Submodul und prüft, dass der Commit zum Tag passt.
5. Er prüft `gradle-wrapper.jar` gegen die offizielle Prüfsumme von gradle.org.
6. Er holt JDK 21 von Adoptium und prüft dessen SHA-256.
7. Er führt `:app:testFreeDebugUnitTest` aus und baut `:app:assembleFreeRelease`, ohne `-Pminify`.
8. Er prüft die APK:
   - gültige Signatur
   - genau ein Signer mit dem erwarteten Zertifikat
   - App-ID `com.sovereignedge.pocketagent.free`
   - versionName passend zum Tag
   - native Bibliotheken nur für `arm64-v8a`
   - nicht debuggable
9. Er veröffentlicht `pocket-agent-free-<version>.apk` mit `.sha256`, `LICENSE` und `NOTICE`.
   Ein Prüfbericht steht in den Release-Notizen.

Es werden keine Actions von Dritten verwendet, nur die Shell des Runners, `git`, `curl` und `gh`.

## Einrichtung (einmalig)

1. **Repository anlegen:** Auf GitHub unter *New repository* einen Namen wählen, z. B.
   `pocket-agent-free-builds`, ohne Vorlage. Lege `README.md` und
   `.github/workflows/build-free.yml` hinein. In der Weboberfläche geht das über
   *Add file → Create new file*: Pfad eintippen, Inhalt einfügen, *Commit changes*.
2. **Environment anlegen:** *Settings → Environments → New environment* mit dem Namen `release`.
   Unter *Deployment branches and tags* „Selected branches and tags“ wählen und die Regel `main`
   hinzufügen.
3. **Secrets im Environment `release` anlegen** (*Environment secrets → Add secret*):
   - `PA_KEYSTORE_B64`: der Keystore als Base64
   - `PA_STORE_PASSWORD`: das Keystore-Passwort, bei PKCS12 zugleich das Key-Passwort

   Lege die Secrets nicht als Repository-Secrets an, sonst gilt die Beschränkung auf `main` nicht.
4. **Ersten Build starten:** *Actions → Pocket Agent Free bauen → Run workflow*, das Tag-Feld
   leer lassen. Der erste Lauf dauert etwa 20–40 Minuten.
5. **Release prüfen:** In den Release-Notizen muss der SHA-256 des Signaturzertifikats
   `e6df103b53e914fae7bd4617a84115c28c60f494859337d11d3a4ca3fc703e1c` lauten.

## Obtainium auf dem Handy

1. Obtainium braucht in GrapheneOS die Berechtigung „Unbekannte Apps installieren“.
2. In Obtainium *App hinzufügen* wählen und als Quelle die URL dieses Repos eintragen,
   z. B. `https://github.com/<konto>/pocket-agent-free-builds`, dann hinzufügen und installieren.
3. **Nur bei einem privaten Repo:** In Obtainium unter *Einstellungen → GitHub* einen
   fine-grained Personal Access Token eintragen. Er braucht Zugriff nur auf dieses Repo und nur
   *Contents: Read-only*.

Android installiert ein Update nur, wenn es mit demselben Schlüssel signiert ist wie die
installierte App. Ein falsch signiertes Update scheitert also auch auf dem Handy.

## Pflege und Sicherheit

- **Signierer wechselt upstream:** Der Build bricht mit einer Meldung ab. Prüfe den neuen
  Signierer und passe dann `SIGNER_EMAIL` im Workflow an.
- **Zeitplan deaktiviert:** GitHub schaltet Zeitpläne in öffentlichen Repos nach 60 Tagen ohne
  Aktivität ab. Der Workflow versucht das zu verhindern. Andernfalls kommt eine Warnmail, und ein
  Klick auf *Enable workflow* reicht.
- **Konto absichern:** Das größte Risiko ist eine Übernahme des GitHub-Kontos, denn damit ließen
  sich Updates mit dem eigenen Schlüssel signieren. Schütze das Konto mit 2FA per Passkey oder
  Hardware-Key und lade keine weiteren Mitarbeiter ein.
- **Schlüssel sichern:** Die Secrets in GitHub ersetzen keine Sicherung. Bewahre Keystore und
  Passwort zusätzlich offline auf.
