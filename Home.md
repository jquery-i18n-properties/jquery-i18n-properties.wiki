# <a name="About"></a>About[](#About)

**jQuery.i18n.properties** is a lightweight jQuery plugin for providing internationalization to javascript from ‘.properties’ files, just like in Java Resource Bundles. It loads and parses resource bundles (.properties) based on provided language and country codes (ISO-639 and ISO-3166) or language reported by browser. 

Resource bundles are ‘.properties‘ files containing locale specific key-value pairs. The use of ‘.properties‘ files for translation is specially useful when sharing i18n files between Java and Javascript projects. This plugin loads the default file (eg, Messages.properties) first and then locale specific files (Messages_pt.properties, then Messages_pt_PT.properties), so that a default value is always available when there is no translation provided. Translation keys will be available to developer as javascript variables/functions (functions, if translated value contains substitutions (eg, {0}) or as a map. 

This plugin was inspired on the [Localisation assistance for jQuery from Keith Wood](http://keith-wood.name/localisation.html), and is made available under a dual license (GPL and MIT). 

# <a name="Features"></a>Features[](#Features)

*   Use Java standard ‘.properties‘ files for translations*   Use standard ISO-639 for language code and ISO-3166 for country code*   Sequential loading of resource bundles from base language to user-specified/browser-specified so there is always a default value for an untranslated string (eg: msg.properties, msg_pt.properties, msg_pt_PT.properties)*   Use browser reported language if no language was specified*   Placeholder substitution in resource bundle strings (eg, msg_hello = Hello {0}!!)*   Suport for namespaces in keys (eg, com.company.msgs.hello = Hello!)*   Support for multi-line property values*   Resource bundle keys available as Javascript vars/functions or as a map

# <a name="Example"></a>Example[](#Example)

Take as an example the following Messages.properties, Messages_pt.properties and Messages_pt_PT.properties: 

**Messages.properties** 
<pre class="prettyprint"># This line is ignored by the plugin
msg_hello = Hello
msg_world = World
msg_complex = Good morning {0}!</pre>

**Messages_pt.properties** 
<pre class="prettyprint"># We only provide a translation for the &#x27;msg_hello&#x27; key
msg_hello = Bom dia</pre>

**Messages_pt_PT.properties** 
<pre class="prettyprint"># We only provide a translation for the &#x27;msg_hello&#x27; key
msg_hello = Olá</pre>

Now, suppose these files are located on the ‘bundle/‘ folder. One can invoke the plugin like below: 
<pre class="prettyprint">// This will initialize the plugin 
// and show two dialog boxes: one with the text &quot;Olá World&quot;
// and other with the text &quot;Good morning John!&quot; 
jQuery.i18n.properties({
    name:&#x27;Messages&#x27;, 
    path:&#x27;bundle/&#x27;, 
    mode:&#x27;both&#x27;,
    language:&#x27;pt_PT&#x27;, 
    callback: function() {
        // We specified mode: &#x27;both&#x27; so translated values will be
        // available as JS vars/functions and as a map

        // Accessing a simple value through the map
        jQuery.i18n.prop(&#x27;msg_hello&#x27;);
        // Accessing a value with placeholders through the map
        jQuery.i18n.prop(&#x27;msg_complex&#x27;, &#x27;John&#x27;);

        // Accessing a simple value through a JS variable
        alert(msg_hello +&#x27; &#x27;+ msg_world);
        // Accessing a value with placeholders through a JS function
        alert(msg_complex(&#x27;John&#x27;));
    }
});</pre>

This will initialize the plugin (loading bundle files and parsing them) and show a dialog box with the text **“Olá World”** and other with **“Good morning John!”**. The english word “World” is shown because we didn’t provide a translation for the _msg_world_ key. Also notice that keys are available as a **map** and also as **javascript variables** (for simple strings) and **javascript functions** (for strings with placeholders for substitution). 

# <a name="Usage"></a>Usage[](#Usage)

## <a name="Options"></a>Options[](#Options)

<table class="wikitable"><tr><td style="border: 1px solid #ccc; padding: 5px;"> **Option** </td><td style="border: 1px solid #ccc; padding: 5px;"> **Description** </td><td style="border: 1px solid #ccc; padding: 5px;"> **Notes** </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> name </td><td style="border: 1px solid #ccc; padding: 5px;"> Partial name (or names) of files representing resource bundles (eg, ‘Messages’ or [&#x27;Msg1&#x27;,&#x27;Msg2&#x27;]). Defaults to &#x27;Messages&#x27; </td><td style="border: 1px solid #ccc; padding: 5px;"> **Optional** String or String[]() </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> language </td><td style="border: 1px solid #ccc; padding: 5px;"> ISO-639 Language code and, optionally, ISO-3166 country code (eg, ‘en’, ‘en_US’, ‘pt_PT’). If not specified, language reported by the browser will be used instead. </td><td style="border: 1px solid #ccc; padding: 5px;"> **Optional** String </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> path </td><td style="border: 1px solid #ccc; padding: 5px;"> Path to directory that contains ‘.properties‘ files to load. </td><td style="border: 1px solid #ccc; padding: 5px;"> **Optional** String </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> mode </td><td style="border: 1px solid #ccc; padding: 5px;"> Option to have resource bundle keys available as Javascript vars/functions OR as a map. The ‘map’ option is mandatory if your bundle keys contain [Javascript Reserved Words](http://javascript.about.com/library/blreserved.htm). Possible options: ‘vars’ (default), ‘map’ or ‘both’ </td><td style="border: 1px solid #ccc; padding: 5px;"> **Optional** String </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> cache </td><td style="border: 1px solid #ccc; padding: 5px;"> Whether bundles should be cached by the browser, or forcibly reloaded on each page load. Defaults to false (i.e. forcibly reloaded). </td><td style="border: 1px solid #ccc; padding: 5px;"> **Optional** boolean </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> encoding </td><td style="border: 1px solid #ccc; padding: 5px;"> The encoding to request for bundles. Property file resource bundles are specified to be in ISO-8859-1 format. Defaults to UTF-8 for backward compatibility. </td><td style="border: 1px solid #ccc; padding: 5px;"> **Optional** string </td></tr> <tr><td style="border: 1px solid #ccc; padding: 5px;"> callback </td><td style="border: 1px solid #ccc; padding: 5px;"> Callback function to be called uppon script execution completion. </td><td style="border: 1px solid #ccc; padding: 5px;"> **Optional** function() </td></tr> </table>

## <a name="Including_and_invoking_the_plugin"></a>Including and invoking the plugin[](#Including_and_invoking_the_plugin)

1. Load the script: 
<pre class="prettyprint">&lt;script type=&quot;text/javascript&quot; language=&quot;JavaScript&quot;
  src=&quot;js/jquery.i18n.properties-min.js&quot;&gt;&lt;/script&gt;</pre>

2. Initialize the plugin (minimal usage, will use language reported by browser), and access a translated value (assuming a key named ‘org.somekey‘ exists): 
<pre class="prettyprint">jQuery.i18n.properties({
  name: &#x27;Messages&#x27;, 
  callback: function(){ alert( org.somekey ); }
});</pre>

# <a name="Demo"></a>Demo[](#Demo)

See a small [demonstration](http://codingwithcoffee.com/files/trunk/index.html). 

# <a name="Downloads"></a>Downloads[](#Downloads)

*   [Downloads page](http://code.google.com/p/jquery-i18n-properties/downloads/list)*   Read [Change Log](http://code.google.com/p/jquery-i18n-properties/wiki/ChangeLog) first

# <a name="Known_issues"></a>Known issues[](#Known_issues)

*   Cross-site requests not allowed (see [Same Origin policy](http://en.wikipedia.org/wiki/Same_origin_policy))*   Local file requests (file://) may fail in some browsers ([Chrome Issue 40787](http://code.google.com/p/chromium/issues/detail?id=40787))*   Having HTML elements with IDs equal to key values in .properties files will fail on some browsers (IE, Chrome) when values are not accessed through jQuery.i18n.prop() method.

Example: 
<pre class="prettyprint">&lt;!-- on HTML file: --&gt;
&lt;div id=&quot;test123&quot;&gt;ola&lt;/div&gt;

# on .properties file:
test123 = qwerty</pre>

Executing <tt>alert(test123);</tt> will output the div object with id “ola” and not the “qwerty” string! 