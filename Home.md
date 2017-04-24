# HtmlMetaTags Plugin for DokuWiki

Adds some (open graph) meta tags to the html header (e.g. keywords, description or any others)

All documentation for this plugin can be found at http://dokuwiki.org/plugin:htmlmetatags

If you install this plugin manually, make sure it is installed in lib/plugins/htmlmetatags/ - if the folder is called different it will not work!

Please refer to http://www.dokuwiki.org/plugins for additional info on how to install plugins in DokuWiki.

## Description

This plugin enriches the html page with all meta tags what you wont, e.g. keywords, description and any others.
Some meta information are very usefull for web crawlers for indexing and categorizing the page.

Extends with V2.0:
This version allow you to add :
  * open graph metatags like //og:description//, //og:image//...
  * link to media file. tags must start with //media-//
    * //media-og:image=(:wiki:image.jpg)//
  * multiple calls to htmlmetatags all values will be added

**Note:** The Initial version of this plugIn is not compatible to the new V2.xy. The difference of attribute to value splitter is changed from ':' to '='. \\

<code>
  {{htmlmetatags>metatag-keywords=(values) metatag-og:description=(open graph description.)}}
</code>

**Note:** Linebreaks can add inside the <nowiki>{{ }}</nowiki> without any trouble.
<code>
  {{htmlmetatags>metatag-keywords=(values)
    metatag-og:description=(open graph description.)
  }}
</code>

## Syntax

With the string ''%%{{htmlmetatags>...}}%%'' on the page level you activates the plugin. The leading string "metatag-" marks a tag for the web site. After this leading string followed the key from tag. In ''%%=(...)%%'' write the value of the tag.

Also, the plugin is on page level.

Example to activate the plugin on your page write:

<code>
{{htmlmetatags>metatag-mytag=(some usefull text)}}
</code>

The meta tag: //mytag// is any word. This word is the name of the new meta tag, e.g. keyword. Followed on this name is to write ''='' with ''%%('...')%%''. This brackets contains the text required for the value of the new meta tag.

You can write more than once meta tag on the page separate by space.

<code>
{{htmlmetatags>metatag-robots=() 
metatag-keywords=(apfel,bananne,birne) 
metatag-description=(Allgemeiner Obstbauer)
metatag-media-og:image=(:wiki:image.jpg)
metatag-og:description=(anything else)
metatag-og:any=(anything else 2)
}}

</code>

The **result** on web page is:

<code html>
<meta name="robots" content="noindex,nofollow"/>
<meta name="keywords" content="apfel,bananne,birne"/>
<meta name="description" content="Allgemeiner Obstbauer"/>
<meta property="og:image" content="http://localhost/lib/exe/fetch.php?media=wiki:image.jpg"/>
<meta property="og:description" content="anything else"/>
<meta property="og:any" content="anything else 2"/>
</code>