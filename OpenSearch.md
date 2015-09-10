


# Introduktion 

OpenSearch ?r en standard f?r att p? ett enhetligt s?tt tillg?ngligg?ra s?kresultat. 
En OpenSearch-implementation ska inneh?lla en description-fil som beskriver API:t samt leverera s?kresultat enligt standarden. Genom att l?sa description-filen kan opensearch-klienter konsumera s?kresultat p? ett enhetligt s?tt oavsett k?llan till resultaten.

Specifikation finns att hitta p? http://www.opensearch.org/

# Detaljer 

##API

API:et beskrivs i tj?nstens description.xml fil. Filen f?ljer specifikationen p? http://www.opensearch.org/Specifications/OpenSearch/1.1#OpenSearch_description_document

*OBS!* I dagsl?get ?r endast en delm?ngd av specifikationen implementerad

*Adresser:*
  * http://vgas0313.vgregion.se/opensearch/description.xml
  * http://beta-hitta.vgregion.se/opensearch/description.xml

Tj?nsten st?djer avgr?nsningar beskrivet p? samma s?tt som LokalSokning. Ut?ver att filtrera p? scope kan man ?ven avgr?nsa p? f?ljande:
  * public
  * scope
  * infotype
  * source
  * format
  * authorfacet
  * keywords

Filtreringar som inneh?ller mellanslag m?ste omg?rdas av citattecken.

Multipla filtreringar kan g?ras genom att separera med dubbel-kolon (::). Exempel:

![](http://beta-hitta.vgregion.se/opensearch/search?q#v?rd&filterscope:VGRegionsas::authorfacet:"Lars+Rex")


##Resultat
Resultatet fr?n en OpenSearch implementation kan levereras p? m?nga olika format. Url till de olika formaten hittas i description-filen. S?ktj?nsten st?djer HTML och RSS 2.0 och Atom 1.0

*OBS!* Endast en delm?ngd av RSS 2.0 och Atom 1.0 specifikationen ?r implementerad

  * Om inget format anges, levereras resultatet i Atom.
  * Om ingen sortering anges sorteras p? datum i fallande ordning. Man kan ?ven sortera p? relevans

##Autodiscovery
Genom att placera en l?nk till description-filen p? en sida kan klienter (ex webbl?sare) automatiskt hitta OpenSearch-s?kmotorn f?r sidan. F?r webbl?sare inneb?r det att du kan f? din OpenSearch-s?kmotor i s?krutan uppe till h?ger (D?r Google/Bing brukar ligga).

L?nken kan inkluderas i olika format (HTML,RSS,ATOM etc). F?r specifikation se: http://www.opensearch.org/Specifications/OpenSearch/1.1#Autodiscovery

##Webbl?sarintegration
Via autodiscovery-l?nken kan webbl?saren identifiera och l?gga till S?ktj?nsten i s?kmotor-rutan.
S?ktj?nsten har sin autodiscovery-l?nk p? respektive milj?:
* http://vgas0313.vgregion.se/opensearch/
* http://beta-hitta.vgregion.se/opensearch/

*OBS!* L?nkarna kommer snart finnas p? vanliga s?ksidan ocks?

G?r f?ljande f?r att l?gga till S?ktj?nsten som en s?kmotor i webbl?saren:
  1.  G? in p? en av adresserna ovan
  1.  Klicka p? pilen bredvid s?kmotor-rutan uppe i h?gra h?rnet
  1.  V?lj L?gg till "Hitta p? VGR"

Klart! Nu kan du s?ka p? vgregionen fr?n s?krutan.