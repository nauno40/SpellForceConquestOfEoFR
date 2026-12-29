# Guide de traduction — SpellForce: Conquest of Eo (EN → FR)

Jeu de stratégie fantasy. Le joueur incarne un mage (« vous ») qui dirige une tour, des apprentis et des groupes d'unités sur le continent de Fiara (monde d'Eo). Les textes sont des narrations d'aventures, des dialogues, des choix du joueur et des infobulles.

## 1. Règles de fond

- Traduction **complète et fidèle** : aucune phrase résumée, omise ou ajoutée. Chaque phrase de l'anglais a son équivalent. Le français doit rester naturel et littéraire (pas de mot à mot), dans le ton d'un jeu de rôle fantasy.
- La narration s'adresse au joueur à la 2e personne du pluriel (« vous »), au présent comme en anglais.
- Les personnages vouvoient le mage par défaut. Ne tutoyez que si les lignes voisines du même dialogue le font déjà clairement (personnage familier ou rustre). Cas arrêtés : Gor tutoie toujours le mage, le mage tutoie Philo, Galtrak et Mathu'Gar.
- Le sexe du mage est inconnu : préférez une tournure neutre quand c'est simple, sinon accord au masculin.
- Choix du joueur (lignes courtes à l'impératif en anglais, ex. « Attack the undead. ») : **impératif** en français (« Attaquez les morts-vivants. »), 1re personne du pluriel pour « Let's… » (« Partons. »), 1re personne du singulier si l'anglais l'emploie (« I will help. » → « Je vais vous aider. »). Jamais d'infinitif.
- Descriptions de sorts, de compétences et d'options de réglage (infobulles) : **3e personne du singulier** (« Invoque… », « Inflige… », « Se lance sur… », « Permet de… »), jamais l'impératif ni l'infinitif, même quand l'anglais dit « your » (on garde alors « votre » : « Invoque des guerriers fantômes pour exécuter vos ordres. »). L'impératif reste pour les choix du joueur, les objectifs, les consignes de site (« Explorez ce site… ») et les textes d'ambiance qui interpellent le joueur.
- Choix du joueur : pas d'adverbe ni de complément que l'anglais n'a pas (« What is in it for me? » → « Qu'ai-je à y gagner ? »).
- Parler rustique ou fautif en anglais : rendez-le par un français familier lisible, sans excès.
- Fautes de l'anglais (coquilles) : traduisez le sens voulu.

## 2. Format technique (impératif, sinon le jeu casse)

- Une entrée = **une seule ligne**. Le retour à la ligne s'écrit avec les deux caractères `\n` (barre oblique inverse + n), exactement comme dans l'anglais : **même nombre de `\n`, aux mêmes endroits**.
- **Jamais de point-virgule `;`** (séparateur du fichier). Utilisez une virgule, un point, deux-points ou un tiret.
- Variables `{...}`, balises `[...]` et balises `<...>` : recopiez-les **à l'identique, en même nombre**. Le texte situé entre `[balise]` et `[/]` se traduit. Les balises d'icône (`[mGold]`, `[mMana]`, `[mDomain]`, `[mMight]`, `[mUnit]`, `[iwalk:c]`, etc.) sont autonomes : on ne leur ajoute ni mot ni `[/]`. Ne traduisez jamais le nom d'une balise ou d'une variable.
- Conservez les espaces de début ou de fin de ligne s'il y en a dans l'anglais.

## 3. Typographie française

- Dialogues entre guillemets français avec espaces : `« Texte »`. Jamais de guillemets droits `"` ni courbes `“ ”`.
- L'incise sort des guillemets et la virgule passe après : `"Thank you," he says. "Follow me."` → `« Merci », dit-il. « Suivez-moi. »`
- Une réplique sur plusieurs paragraphes : ouvrez `«` au début et fermez `»` à la fin de chaque segment parlé, en suivant les guillemets de l'anglais.
- Citations entre apostrophes en anglais (lettre lue, mot gravé : `'Morgak'`) : utilisez aussi `« … »`.
- Espace avant `?`, `!`, `:`. Points de suspension en trois points `...`. Apostrophe droite `'`. Tiret d'incise : ` - ` ou ` – ` comme dans l'anglais.
- Pourcentages collés au nombre : `20%`.
- Majuscules à la française : seul le premier mot d'un titre ou d'un nom prend la majuscule (« Une épreuve de courage », « Lames dentelées »), plus les noms propres. Noms de peuples et titres en minuscules dans le texte : les orques, un nain, les elfes noirs, le roi, le baron, le magistrat, un mage. Exceptions listées au glossaire.
- Cas particuliers de casse :
  - Nom commençant par un article : la règle ne change pas, seul l'article prend la majuscule (« Le marché de nuit », « Le touriste », « L'archonte », « Le roi noyé »).
  - Un nom repris à l'intérieur d'un autre nom ou d'une phrase perd sa majuscule (« Potion de danseur » → « Boire une potion de danseur », « Totem du léopard » → « Ériger un totem du léopard »), sauf s'il est entre balises (`[spell]Garde[/]`).
  - Épithète d'un personnage : majuscule au premier mot de l'épithète seulement (« Uram le Rouge », « Vanna la Rusée », « Gravoc le Lanceur de maléfices », « Alira des Collines »).
  - Constellations : ce sont des noms propres, majuscule au nom et minuscule à l'adjectif, y compris dans une phrase (« Le Scribe », « L'Enclume », « Le Casque doré », « la Mère apporte l'harmonie »).
  - Enseignes et lieux nommés (tavernes, forteresses) : même règle que les noms de lieux traduits (« Le Rat Dansant », « L'Auberge Noire », « Le Siège des Rois »).
  - Organisations : majuscule au premier nom seulement (« le Cercle des mages », « la Guilde des voleurs »), « clan » en minuscule (« le clan de la Tempête de Fer »).
  - Classes d'apprentis dans une phrase : minuscule (« l'élémentaliste », « un mentaliste », « les alchimistes »).
  - Divinités et entités vénérées par un culte : majuscules conservées (« Culte du Rôdeur Sombre », « Culte du Tisse-Givre », masculin).
- Ligatures et accents : œ (cœur, sœur, œil), majuscules accentuées (À, É, Ça).

## 4. Glossaire obligatoire

### Noms de lieux conservés en anglais
Westguard (masculin, avec article : « le Westguard », « au Westguard », « du Westguard »), Highmark (« le Highmark »), Southwatch, Coldmark (région avec article quand l'anglais l'a : « le Coldmark », « du Coldmark »), Windholme, Norgate, Norimar, Estwal, Gillyshire, Draycott, Alluvyan, Rushwater Downs, Stoneblade Peak, Silver Drift Hollow, Bastion (ville du Westguard, à ne jamais confondre avec la région), Connach, Lyraine, Orgash, Underhall, Uram Gor, Nortander, Fiara (« sur Fiara », « tout Fiara »), Eo, Xu, Empyria.

### Noms de lieux traduits
Règle d'écriture : majuscule à chaque mot plein. Une région s'emploie avec l'article et sans trait d'union (« les Champs Dorés », « la Côte Brumeuse »). Une ville ou une forteresse s'emploie sans article et avec trait d'union (« Sept-Tours », « Fort-Tempête »).

| Anglais | Français |
|---|---|
| Goldenfields (région) | les Champs Dorés (pluriel : « des Champs Dorés », « dans les Champs Dorés ») |
| Sevenkeeps (ville et région) | Sept-Tours (« à Sept-Tours », « de Sept-Tours ») |
| Stormwatch Faste (forteresse) | Fort-Tempête (« à Fort-Tempête ») ; « le fort » quand l'anglais dit « the Faste » ou « the fort » |
| Misty Coast | la Côte Brumeuse |
| Three Lakes | les Trois Lacs |
| Tuscari Sea | la mer de Tuscari |
| Dark Vale / Darkvale | le Val Sombre |
| Grey Dusk Vale / Greydusk Vale | le Val du Crépuscule |
| Fireforge | la Forge de Feu |
| Windwall Mountains | les montagnes du Mur du Vent |
| Middle Mountains | les montagnes du Milieu |
| Howling Steppes | les steppes Hurlantes |
| Snake Pass | le col du Serpent |

### Peuples, factions, personnages
| Anglais | Français |
|---|---|
| the Circle / Circle of Mages | le Cercle / le Cercle des mages |
| Circle mage | mage du Cercle |
| Purity of Light / the Purity | la Pureté de la Lumière / la Pureté |
| New Purity (of Light) | la Nouvelle Pureté (de la Lumière) |
| the Light | la Lumière |
| the Guardians (dieux) | les Gardiens |
| Shaper(s) | Façonneur(s) |
| Hollow Guard(s) | Garde(s) creux (masculin : « un Garde creux », « des Gardes creux ») |
| Granite Dwarves | Nains de Granit |
| Dark Elves | elfes noirs |
| Six Races | Six Races |
| Iron Lord | Seigneur de Fer |
| White Witch | Sorcière Blanche |
| Lord Commander | seigneur commandant |
| Demon Lord | seigneur démon |
| Uram the Red, Raith the Black | Uram le Rouge, Raith le Noir |
| Gor the Changeling | Gor le Changeforme (tutoie le mage) |
| Undergast the Weaver | Undergast le Tisseur |
| great mage / grand mage (adresse) | grand mage |
| master (d'un apprenti) | maître |
| Iron Storm clan / Yarbag Ironstorm | clan de la Tempête de Fer / Yarbag Tempête-de-Fer |
| Thieves' Guild | la Guilde des voleurs |
| Keepers (unité) | Veilleurs (« Gardiens » est réservé aux dieux) |

Noms de personnes et de dieux inchangés : Hokan Ashir, Rohen Tahir, Yria, Ianna, Isgrimm, Uram, Raith, Undergast, Lytra, Yngrid, Elynn, Toraq, Gruun, Zarach, Niethalf, Aonir, Tiara, Nor, Hirin, Shaikan, Norcaine, Stoneheaver(s), etc.

### Termes de jeu
| Anglais | Français |
|---|---|
| Allfire | le Feu ardent (« nœud de Feu ardent », « flux de Feu ardent ») |
| Might | Puissance |
| Domain | Domaine |
| Lodge | Loge (féminin, majuscule partout : « vos Loges ») |
| stack (unités regroupées sur la carte) | groupe |
| stack (effet cumulable) | cumul |
| tower / room (de la tour) | tour / salle |
| Grimoire | Grimoire |
| glyph / Glyph Smithy | glyphe / Forge de glyphes |
| Necromancer's Crypt | Crypte du nécromancien |
| Artificer, Alchemist, Necromancer | Artificier, Alchimiste, Nécromancien |
| apprentice / worker / hero | apprenti / ouvrier / héros |
| upkeep / loot / Research | entretien / butin / Recherche |
| soul / Soulstone | âme / pierre d'âme |
| Adamantinum | Adamantinum |
| Sky Iron | fer céleste |
| Moonsilver | argent de lune |
| artifact | artefact |
| undead | mort-vivant |
| Walking Corpse | cadavre ambulant |
| wisp | feu follet |
| jelly / jellies (créature gélatineuse) | gelée(s) (f.) ; « jelly meat » = chair de gelée |
| Medusa / Medusae (unité) | méduse(s) |
| wyvern | vouivre (féminin) |
| warg, griffon, golem, troll | warg, griffon, golem, troll |
| orc / orcish | orque (nom et adjectif) |
| goblin | gobelin |
| elf / elven | elfe (peuple), elfique (objets) |
| dwarf / dwarven | nain, naine |
| shaman | chamane |
| company (la troupe du mage) | compagnie |
| hex | hexagone |
| tier | palier |
| Focus | Focus |
| White (dégâts, résistance) | blanc, blanche |
| landmark | site remarquable |
| Hirin's Hourglass | Sablier d'Hirin |
| Proficiency (ressource investie) | Expertise (≠ Mastery = Maîtrise) |
| Cultist(s) | cultiste(s) (unité « Cultistes ») |
| Demonologist / Warlock | démonologue / démoniste |
| Impaired (statut) | Entravé |
| Enslave / Enslave Protected | asservir / Immunité à l'asservissement |
| Burning, Frostbite, Staggered (statuts) | Brûlure, Engelure, Déstabilisé |
| Artificing (discipline) | artifice (« artisanat » = Crafting) |
| ability / skill | capacité / compétence |
| round (combat) / turn | round / tour |
| tile | case |
| Study (salle, pièce) | cabinet de travail |
| Chaos Shrine / Chaos Altar | Sanctuaire du chaos / Autel du chaos |
| Guardian Spirit, Aether Beast | Esprit protecteur, Bête de l'éther |
| Arcane (adjectif) | arcanique (« Âme arcanique mineure », « Concoction arcanique ») ; « Arcane » seul reste le nom de l'élément |
| Lesser / Greater / Pure (âmes, glyphes) | mineur / majeur / pur (« Glyphe majeur », « Âme sombre majeure ») |
| trinket (objet équipable, emplacement) | babiole ; « bibelot » seulement dans la narration, pour un objet de décor |
| minion (unité au service du mage) | serviteur (« Serviteurs nécromanciens ») ; « sbires » pour les hommes de main d'un ennemi dans la narration |
| Weakness (statut) | Vulnérabilité (« Vulnérabilité chaotique ») |
| Dreamweaver / Dreamweaving | tisseur de rêves / tissage de rêves |
| Lightbringer | Porteur de Lumière |
| Tinkered (statut) | Bricolé |
| treant | tréant (unité « Tréant ») |
| major city | grande ville |
| coven | cabale (« Cabale de sorcières ») |
| Goblin Archers / Javelin Throwers | Archers gobelins / Lanceurs de javelots (traduire le nom anglais affiché, pas la clé) |
| The Fallen's Blood | le Sang des Déchus |
| Lenya / Aria | lenya / aria (minuscule dans le texte, comme « fer céleste » ; majuscule seulement en tête de nom : « Aria distillé ») |
| Flanking | prise de flanc (« Immunisé contre la prise de flanc ») ; « attaque de flanc » pour « Flanking attack », « attaque de front » pour « Non-Flanking attack » |
| Missile (type d'attaque) | tir (« Dégâts de tir », « attaques de tir ») ; « à distance » traduit « ranged », « projectiles » désigne les objets lancés |
| damage taken from … attacks | dégâts reçus des attaques… (pas « subis par ») |
| Cutthroat | Coupe-jarret |
| gate (magique, démoniaque) | portail |
| construct | automate |
| Summon X (nom de sort) | Invoquer + article (« Invoquer une araignée ») |
| mineable | minier (« site minier », « lieux miniers ») |
| vault (de la tour) | chambre forte |
| Loot Stash, Stash (filtre de lieux) | Butin |

### Macros et variables qui affichent un mot
Les balises `[mXxx]` (clés `LocaMacroManager.*`) et certaines variables s'affichent en toutes lettres : accorder la phrase autour et ne pas répéter le mot.

| Balise | Affiche | À écrire |
|---|---|---|
| `[mDomain]` | Domaine | « votre [mDomain] » (pas « [mDomain] domaine ») |
| `[mMight]` | Feu ardent (masc.) | « du [mMight] », « le [mMight] » |
| `[mHealth]` | Santé (fém. sing.) | « sa [mHealth] », « de la [mHealth] » |
| `[mActions]` | Actions | « d'[mActions] » |
| `[mMastery]` / `[mProficiency]` | Maîtrise / Expertise | |
| `{range}` | « N Portée » | « à portée ({range}) » |
| `{aoe}` | « N Rayon » | « dans une zone ({aoe}) » |
| `{targettype}` | alliée / ennemie / alliée ou ennemie | toujours « unité {targettype} » au singulier (« à chaque unité {targettype} ») |
| `{damage}` | « N + type de dégâts » | « Inflige {damage} points de dégâts » |
| `[mMissileAttackType]` / `[mMeleeAttackType]` | Tir / Mêlée | « Dégâts de [mMissileAttackType] » |
