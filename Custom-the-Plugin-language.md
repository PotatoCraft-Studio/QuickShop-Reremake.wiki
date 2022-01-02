By default, QuickShop will auto-apply the language file that user client using, but you can override this behavor with [static language system](https://github.com/PotatoCraft-Studio/QuickShop-Reremake/wiki/Use-static-language-for-QuickShop) or [override preset with custom content](https://github.com/PotatoCraft-Studio/QuickShop-Reremake/wiki/Use-translation-override-system).

The item name on the sign also following player client language, if not, install [NBT API](https://www.spigotmc.org/resources/nbt-api.7939/).

Also you can set fallback locale, plugin will use this locale if user's language doesn't support or NBT API not installed by changing option `language` and `game-language` options in `config.yml`.
