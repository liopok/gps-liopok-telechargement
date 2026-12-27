# Confidentialité de GPS-Liopok

Application privée de cartes et de traces GPS. Aucun compte GPS-Liopok, aucune publicité, aucune mesure d'audience, aucun serveur du développeur.

## Sur le téléphone

Positions, traces et repères sont enregistrés sur le téléphone.

## Sauvegarde Android (selon le réglage du téléphone)

- Si la sauvegarde Google du téléphone est active, Android copie les traces et les repères dans le compte Google de l'utilisateur, avec ses autres applications, et les rend lors d'une réinstallation ou d'un changement de téléphone. Cette copie ne dépend pas de la connexion à Google Drive dans GPS-Liopok.
- Android la limite à 25 Mo : au-delà, elle n'est plus mise à jour. Elle ne remplace donc pas les autres sauvegardes.
- Pour l'arrêter : réglages du téléphone, rubrique Google ou Système, « Sauvegarde ».

## Google Drive (facultatif)

- Chaque utilisateur se connecte avec son propre compte Google. Ses traces et ses repères (fichiers GPX) sont copiés dans son Drive personnel. L'application ne les envoie à aucun autre service.
- L'application n'accède qu'aux fichiers qu'elle a créés, jamais au reste du Drive.
- Ni le développeur ni les autres utilisateurs n'ont accès à ces fichiers. Ils ne sont ni vendus, ni transmis, ni utilisés à d'autres fins.
- Pour arrêter : « Déconnecter » dans l'application, puis retrait de l'accès dans les réglages du compte Google. Les fichiers restent dans le Drive de l'utilisateur, qui peut les y supprimer.

## Services en ligne

Les recherches, noms de lieux, cartes et relief envoient la zone ou le texte demandé à des services tiers : Nominatim (OpenStreetMap), Photon, Overpass (serveurs allemand et autrichien), Thunderforest, Protomaps, Mapterhorn.

Après un enregistrement, le titre proposé demande un nom de commune : le point de la trace le plus éloigné du départ, arrondi à 100 m, est envoyé au service de noms de lieux du téléphone (celui de Google sur la plupart des téléphones), ou à Nominatim s'il ne répond pas. Pour nommer une carte téléchargée, la position est arrondie à 1 km.

Le texte tapé dans la liste des traces ne part en ligne que sur demande. Les mises à jour sont lues sur GitHub.

## Contact

Page « Issues » du dépôt de téléchargement : <https://github.com/liopok/gps-liopok-telechargement/issues>
