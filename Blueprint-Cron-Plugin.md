Note: Depends on [devcodeabode/MoDiBo#9](https://github.com/devcodeabode/MoDiBo/issues/9)

```js
/**
 * A blueprint for a MoDiBo Cron Plugin.
 * This type of plugin runs things on an interval and DOES NOT handle commands.
 * startCron() is called on bot start. This plugin should then handle intervals.
 */

/**
 * A one stop shop for all things a MoDiBo Plugin could need!
 */
const utils = require("../../utils.js");
/**
 * Provides an Asynchronous alternative to setInverval().
 */
const { AsyncInterval } = require("../../asyncInterval.js");

/**
 * The display name of the plugin.
 */
const NAME = "The Name";
/**
 * Slug used to programmatically refer to the plugin. Lowercase letters, numbers, and dashes only.
 */
const SLUG = "the-name";
/**
 * The author(s) of this plugin.
 */
const AUTHOR = "Some Person";
/**
 * Concise help text explaining what the plugin does.
 */
const SHORT_HELP = `${NAME} (cron) by ${AUTHOR}: Help text here!`;

/**
 * Called to start tasks on an interval.
 * @param {Discord.Client} bot Instantiated Discord Bot object.
 */
function startCron(bot) {}

module.exports = { NAME, SLUG, AUTHOR, SHORT_HELP, startCron };

```