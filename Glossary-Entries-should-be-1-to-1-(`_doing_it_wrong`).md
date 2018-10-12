Note: This is currently being held back by a duplicate blocking issue in GlotPress which doesn't allow multiple of the same part_of_speech (noun). This will come in GP 3.0 but we'll try and have Meta address earlier to expedite this.
More Details - https://github.com/GlotPress/GlotPress-WP/issues/946

This is a draft post for Make/Polyglots to inform Glossary editors that Glossary Entries should always be 1-to-1 as required by GlotPress.

***

Hello Polyglots;

This post stems from a GlotDict issue (https://github.com/Mte90/GlotDict/issues/188) suggesting support of glossary terms with multiple translations by using regex to split term translations by the slash character. Thankfully this isn't required as GlotPress by default supports multiple translations on terms by entering each translation as a separate Glossary entry.

The GlotPress system along with the GlotDict extension both handle multiple translations on terms elegantly when they're entered as separate entries by separating them in the tooltip and warning.

![GlotPress tooltip](https://i.imgur.com/2jP2dUk.png)  
GlotPress Tooltip

![GlotDict Warning](https://i.imgur.com/6leiHMR.png)  
GlotDict Warning

As the convention for multiple translations is to enter individual glossary translations we decided to review the existing Glossaries to see if others were following the convention of multiple translations within a single glossary entry separated by a slash or comma and found several with this currently in place. We've provided the full list below and decided to make this post to prompt the glossary editors on those locales to correct their entries making each version of the translation a unique entry.

Some reasoning behind our decision not to support a regex handling of multiple translations within a single entry was primarily made to avoid introducing a feature which would introduce a new convention to GlotDict users which would negatively affect GlotPress-only users.

If you are a Glossary editor please check your entries are 1-to-1 where each contains only a single translation. If a original term has multiple translations then please ensure each is a unique glossary entry.

An initial list of potentially affected Glossaries (some may be false positives or overlooked);
* Basque [eu] - https://translate.wordpress.org/locale/eu/default/glossary
* Bulgarian [bg_BG] - https://translate.wordpress.org/locale/bg/default/glossary
* Croatian [hr] - https://translate.wordpress.org/locale/hr/default/glossary
* Czech [cs_CZ] - https://translate.wordpress.org/locale/cs/default/glossary
* Danish [da_DK] - https://translate.wordpress.org/locale/da/default/glossary
* Dutch (Belgium) [nl_BE] - https://translate.wordpress.org/locale/nl-be/default/glossary
* Finnish [fi] - https://translate.wordpress.org/locale/fi/default/glossary
* French (Belgium) [fr_BE] - https://translate.wordpress.org/locale/fr-be/default/glossary
* French (Canada) [fr_CA] - https://translate.wordpress.org/locale/fr-ca/default/glossary 
* French (France) [fr_FR] - https://translate.wordpress.org/locale/fr/default/glossary
* German [de_DE] - https://translate.wordpress.org/locale/de/formal/glossary
* German (Switzerland) [de_CH] - https://translate.wordpress.org/locale/de-ch/informal/glossary
* Italian [it_IT] - https://translate.wordpress.org/locale/it/default/glossary
* Lithuanian [lt_LT] - https://translate.wordpress.org/locale/lt/default/glossary
* Luxembourgish [lb_LU] - https://translate.wordpress.org/locale/lb/default/glossary
* Macedonian [mk_MK] - https://translate.wordpress.org/locale/mk/default/glossary
* Malay [ms_MY] - https://translate.wordpress.org/locale/ms/default/glossary
* Montenegrin [me_ME] - https://translate.wordpress.org/locale/me/default/glossary
* Romanian [ro_RO] - https://translate.wordpress.org/locale/ro/default/glossary
* Serbian [sr_RS] - https://translate.wordpress.org/locale/sr/default/glossary
* Slovak [sk_SK] - https://translate.wordpress.org/locale/sk/default/glossary
* Spanish (Argentina) [es_AR] - https://translate.wordpress.org/locale/es-ar/default/glossary
* Spanish (Colombia) [es_CO] - https://translate.wordpress.org/locale/es-co/default/glossary
* Spanish (Mexico) [es_MX] - https://translate.wordpress.org/locale/es-mx/default/glossary
* Spanish (Spain) [es_ES] - https://translate.wordpress.org/locale/es/default/glossary
* Spanish (Venezuela) [es_VE] - https://translate.wordpress.org/locale/es-ve/default/glossary
* Swedish [sv_SE] - https://translate.wordpress.org/locale/sv/default/glossary
* Tamil [ta_IN] - https://translate.wordpress.org/locale/ta/default/glossary
* Telugu [te] - https://translate.wordpress.org/locale/te/default/glossary

Confused? Feel free to reach out to @garrett-eclipse or @audrasjb