A note splits in to two sections: the text, followed by the subject(s) and tag(s) mixed up together. A subject is a URL, possibly followed by other URLs linked with the keyword `via`. 

## Examples

This one has text an no subjects:

    Hello, world

This has subject and hashtags:

    Awesome cat pictures!

    #cat #piano 

    https://example.com/cats/303.jpeg

Subjects can be qualified by via URLs:
    Awesome cat pictures!

    #cat #piano 

    https://example.com/cats/303.jpeg via https://someblog.example.com/entry122345

This indicates the first URL was found via the second.

Subjects can also be tagged as NSFW; on Mastodon this marks the image as sensitive, so it is hidden by default. 


## Syntax

A sketch in a variation on EBNF:

> *note* ::= *text*? `\s`\* ( *subject* | *hashtag* )\*
> 
> *text* ::= *line* ( `\n\n` *line* )\* 
> 
> *subject* ::= *url*  `(nsfw)`? ( `via` *url* )\*
> 
> *hashtag* ::= `#` [`A-Za-z0-9`]+