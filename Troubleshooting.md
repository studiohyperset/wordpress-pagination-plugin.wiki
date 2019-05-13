# Background

The PLP demo site ([demo.pagelinksplus.com](https://demo.pagelinksplus.com)) always runs the latest WordPress nightly release and the most up-to-date versions of Page-Links Plus and the default WordPress theme. The demo instance is also as “plugin light” as possible. In addition to Page-Links Plus, it runs only a handful of essential plugins, none of which interfere with one another or Page-Links Plus.

As such, if Page-Links Plus works in the demo environment, any issues purchasers face in their own instances can be attributed to plugin conflicts, outdated WordPress core files, theme problems (usually a missing `<?php wp_link_pages(); ?>` function), and/or other local issues.

# Suggestions

First, you’ll want to make sure your site is running an up-to-date version of WordPress. If you’re unsure of how to update WordPress, [this article](https://web.archive.org/web/20181126103034/http://codex.wordpress.org/Managing_Plugins) from the WP codex should help.

Second, you’ll want to make sure your server’s running the latest version of PHP. The demo site runs the “bleeding edge” release, but as long as your environment runs the latest version of 5.3+, PLP will operate as intended.

Third, you’ll want to verify your theme uses this function: [http://codex.wordpress.org/Function_Reference/wp_link_pages](http://codex.wordpress.org/Function_Reference/wp_link_pages), which is the preferred, best-practices WP pagination function. Usually, this function appears in the `single.php` template, but it might also be elsewhere. If your theme doesn’t include this function, you’ll want to swap it in. (Here’s the depreciated function, in case you need to try finding and replacing it: [http://codex.wordpress.org/Template_Tags/link_pages](http://codex.wordpress.org/Template_Tags/link_pages).)

Fourth, if you verify that your theme includes the `wp_link_pages` function and you’re still having issues with PLP, try deactivating all your plugins (save PLP). If PLP works on its own, try reactivating the other plugins until you find the conflicting one.

If PLP still doesn’t work at this point, let us know.