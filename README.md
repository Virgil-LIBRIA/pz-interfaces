# PZ Interfaces — Interfaces web du systeme Point Zero

Collection d'interfaces HTML standalone pour interagir avec le systeme philosophique Point Zero. Chaque fichier est autonome (un seul .html, zero build).

## Outils

| Fichier | Description | Statut |
|---------|-------------|--------|
| `nexus_pz.html` | Hub de synthese unifiee — canvas interactif, portails vers les piliers, synthese IA | Necessite API Anthropic pour la synthese IA |
| `architecte_pz.html` | Generateur de structures PZ — effet CRT retro, multi-modeles | Necessite API Anthropic ou Ollama |
| `espace_pensant.html` | Espace de reflexion ontologique — streaming IA, exploration de concepts | Necessite API Anthropic |
| `cmdbook.html` | Livre de commandes — reference PowerShell, Python, Ollama, scripts du projet | Fonctionnel standalone (chemins specifiques a l'environnement original) |

## Details

### nexus_pz.html

Hub central du systeme PZ. Portails interactifs vers chaque pilier (PZ, ETH, GQ, Conscience, OSS, INTemple). Canvas pour la synthese visuelle. Mode IA pour generer des syntheses via l'API Anthropic.

### architecte_pz.html

Generateur de code et de structures dans le style Point Zero. Interface avec effet CRT/retro. Supporte plusieurs backends : API Anthropic et Ollama (modeles locaux).

### espace_pensant.html

Espace de reflexion interactif. Streaming de pensees via l'API Anthropic. Interface minimaliste pour explorer les concepts ontologiques en dialogue avec l'IA.

### cmdbook.html

Livre de commandes technique avec 6 onglets : Shell, Python, Scripts, API, Ollama, Systeme. Interface cherchable avec copie en un clic. Les commandes referencent l'environnement original du projet (chemins Windows, scripts Python specifiques).

## API Anthropic

3 des 4 interfaces utilisent l'API Anthropic (`api.anthropic.com/v1/messages`). Pour les faire fonctionner, ajouter votre cle API dans le header `x-api-key` des requetes fetch. Chercher `api.anthropic.com` dans le code source.

## Voir aussi

- [glossaire-point-zero](https://github.com/Virgil-LIBRIA/glossaire-point-zero) — glossaire structure (88 termes) + interface web
- [navigation-point-zero](https://github.com/Virgil-LIBRIA/navigation-point-zero) — carte de navigation du corpus
- [intemple-tools](https://github.com/Virgil-LIBRIA/intemple-tools) — interfaces INTemple (forge, carte, table)
- [cdt-tool](https://github.com/Virgil-LIBRIA/cdt-tool) — analyseur de dimensionnalite textuelle
- [corpus-indexer](https://github.com/Virgil-LIBRIA/corpus-indexer) — CLI d'exploration du corpus

## Auteur

Virgil — Systeme Point Zero

## Licence

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
