FESTfr est une voix française clustergen 
rapidement fonctionnelle puisqu'il suffit de

* installer festival et festival-freebsoft-utils et de 
* glisser les fichiers proposés dans 
` /usr/share/festival`
* de lancer
`festival --libdir /usr/share/festival`
* et à l'invite de festival: 
`(voice_INST_INST_LANG_VOX_cg")`
`(SayText "y a encore du boulot")`

Actuellement, elle est basée sur un faible nombre de prompts, le répertoire festival/trees de la voix a une taille de l'ordre de 1Mo.
La lts est loin d'être optimum.
La priorité étant donnée à l'amélioration des règles  **INST_LANG_token_to_words** notamment
le système qu'on a mis au point peut être d'un intérêt pour une autre langue : on utilise en effet des règles facilement "débrayables" (ce qui permet de voir leur réél impact) et on tente de pallier l'insuffisance des expressions régulières sous SIOD à la manière de ims_german

On n'a pas cru bon de recourir à grapheme et on utilise **utf8**, en contournant les difficultés des characters codés sur 2 bytes.

Notre voix peut servir aussi de piste quant à l'utilisation d'un hook optionnel INST_LANG_lex_pre_hook: le fait que nos verbes conjugués peuvent avoir jusqu'à 4 lettres muettes posait problème. Il aurait peut être fallu augmenter le nombre de features au moins pour les verbes (par défaut pris à 5)

On a construit antérieurement en suivant l'exemple de festival-ca, un lexique **INST_LANG_freeling.poslex**, aujourd'hui on le construirait peut-être différemment, mais on tire vraiment parti : on n'utilise d'ailleurs pos à la place de gpos dans nos fichiers *.desc

Le français ne fait pas partie des langues pour lesquelles il suffit de connaitre la fonction grammaticale d'un mot et quelques règles
pour lire nimporte quel mot, on a un gros problème à résoudre avec nos liaisons.

On a mis au point un certain nombre de règles basés sur le *pos* des mots à lier ou pas, assez flexibles (peut-être trop !)

le hook postlex est sans doute à reprendre (correction et allègement): actuellement par exemple cinq, six ne sont pas bien prononcés

Prends en cinq.
Les cinq pommes
les cinq abricots

prenez 1/2 cuillère sera lu *un* demi 


