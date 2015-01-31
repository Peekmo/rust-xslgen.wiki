Welcome to the official documentation of **XSLGen**

# What is it ?

If you already played with XSL templates, you know how painful & boring it is to always write markups.

Let's change it ! With XSLgen you can write your program in a more common syntax and it will be translated into an XSL file.

Amazing isn't it ? Let's have a look on this kind of xslgen file : 
```
?xml [version: "1.0", encoding: "UTF-8"]
@stylesheet [ xsl: "http://xsl", tif: "http://tif", dc: "http://dc", dcterms: "http://dcterms" ] {
    @output [ method: "xml", omit-xml-declaration: "no", indent: "yes", encoding: "UTF-8" ] {
        # Test comment
        dc.DublinCore {
            dc.title : "My title"
            dc.author : "Axel Anceau"
            dc.version: 1.3

            if dc.title = ok {
                dc.title : "salut tout le monde"
            } elseif x = 5 and u = ??? {
                @call-template [name:"test"]
            } else {
                dc.author: "Me"
                tif.multimedia: "What the fuck ?"
            }
        }
    }
}
```

(It doesn't have any meaning)
It will be translated in the following XSL

```XSL
<?xml version="1.0" encoding="UTF-8"/>
<xsl:stylesheet xsl="http://xsl" tif="http://tif" dc="http://dc" dcterms="http://dcterms">
    <xsl:output method="xml" omit-xml-declaration="no" indent="yes" encoding="UTF-8">
        <dc:DublinCore>
            <dc:title>My title</dc:title>
            <dc:author>Axel Anceau</dc:author>
            <dc:version>1.3</dc:version>
            <xsl:choose>
                <xsl:when test="dc.title = ok">
                    <dc:title>salut tout le monde</dc:title>
                </xsl:when>
                <xsl:when test="x = 5 and u = ???">
                    <xsl:call-template name="test"/>
                </xsl:when>
                <xsl:otherwise>
                    <dc:author>Me</dc:author>
                    <tif:multimedia>What the fuck ?</tif:multimedia>
                </xsl:otherwise>
            </xsl:choose>
        </dc:DublinCore>
    </xsl:output>
</xsl:stylesheet>
```

WOW!!!! SO AMAZING !
And you know what is the best thing ? INDENTATION DOESN'T MATTER !!!! NO semilicon, NO indentation !! OH YEAH Peekmo you're so genius !! (I know, I know)

You wan't to know more about XSLGen syntax ? it will come later :) The project is currently in progress ! :)
