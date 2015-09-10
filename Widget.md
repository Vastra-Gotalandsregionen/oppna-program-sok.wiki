
##Introduktion

Det h?r dokumentet beskriver hur man l?gger s?kwidget p? olika websidor. S?kwidgeten kommer att l?gga en s?kruta och en s?k knapp p? sidan. S?ket kommer vara kopplat till hitta.vgregion.se. Dokumentet beskriver ?ven hur man aktiverar olika funktioner som querycompletion och scope filtrering.


##S?k Widget

Standard har widgeten en s?kruta och en s?k knapp. F?ljande html kod kan l?ggas p? en sida och s?kwidgeten aktiveras.

           <div id="search-column">
                <div id="header-input-field-container">
                    <div class="boxinside">
                        <div id="forms-container">
                            <form  id#"sf" action"http://hitta.vgregion.se/search.xhtml" method="get">
                                <h2>S?k i k?lla</h2>
    
                                <input id#"search_bar" class"searchField searchWidth " type#"text" name"q" value#"" style"float: left;"/>
                                <div class="clear">                             
    <input type#"submit" value"Hitta" class#"standardButton" id"submitButton"/>
                                </div>
                            </form>
                        </div>
                    </div>
                </div>
            </div>
    

CSS klasser f?r hur widgeten ska se ut, m?ste skapas eller redigeras f?r att passa websidan. Som exempel kan man l?gga f?ljande CSS f?r att se hur det kan se ut.


    .boxinside {
        border: 0.2em solid #FFFFFF;
        overflow: visible;
        width: 24.4em;
    }
    
    .standardButton {
        background: none repeat scroll 0 0 #FFFFFF;
        border: 3px double #999999;
        color: #333333;
        margin-top: 0.3em;
        padding: 0 3px;
         cursor: pointer;
        font-size: 1.1em;
        font-weight: bold;
    }
    
    1. header-input-field-container {
        background: none repeat scroll 0 0 #F3F1F2;
        border: 0.1em solid #91ADB4;
        float: left;
        margin: 0;
        width: 24.8em;
    }
    
    1. forms-container {
        background-color: #F3F1F2;
        font-weight: bold;
        margin: -0.5em 0.7em 0.4em 1.2em;
    }
    .searchWidth{
        width: 190px;
    }
    .vardval{
    
        width: 100px;
        height: 30px;
        float: right;
        background-image: url('../images/vardval.png');
    
    }
    .dropDown{
        width: 195px;
        clear: right;
        margin-top: 10px;
    }
    

##Scope Filtrering
Om s?ket beh?ver filtreras s? ska denna kod l?ggas till ist?llet:


            <div id="search-column">
                <div id="header-input-field-container">
                    <div class="boxinside">
                        <div id="forms-container">
                            <form  id#"sf" action"http://hitta.vgregion.se/search.xhtml" method="get">
                                <h2>S?k i k?lla</h2>
    	             <input type#"hidden" name"filter" value="scope:VGRegionvardportalenhittavard" />
    	             <input type#"hidden" name"scoped" value="true" />
    <input id#"search_bar" class"searchField searchWidth " type#"text" name"q" value#"" style"float: left;"/>
                                <div class="clear">                             
    <input type#"submit" value"Hitta" class#"standardButton" id"submitButton"/>
                                </div>
                            </form>
                        </div>
                    </div>
                </div>
            </div>
    

Input-taggen med name=*"filter"* anv?nds f?r att filtrera p? organisation. V?rdet anges i value-attributet. Det b?rjar alltid med *scope:*
P? l?nken nedan kan man se vilka scope som finns tillg?ngliga. Om det ?r f?rsta g?ngen man bes?ker sidan s? ska man trycka p? l?nken tv? g?nger.
![](http://apelon.vgregion.se/dtstreebrowser/detail_configure.do?detail_action_type#get_detail&getDetailId98&namespaceId=32768)

##Ut?kad filtrering

Nedan finns kod f?r hur man kan filtrera med fler parametrar ?n bara scope. Koden nedan ?r f?r en dropbox med exempelv?rde. Dropboxen kan sen antingen fyllas i manuellt eller kopplas mot en k?lla. Koden m?ste ligga inom formtaggen i widgeten. 


    <select id#"filterDropdown" class"dropDown" name ="1facet_infotype" >
    <option value=""></option>
    <option value="Nyhet">Nyheter</option>
    <option value="Dokument">Dokument</option>
    <option value="V?rdinformation">V?rdinformation</option>
    </select>
    
Till exempel kan den vara after s?kruta enligt nedan:

                           <form  id#"sf" action"http://hitta.vgregion.se/search.xhtml" method="get">
                                <h2>S?k i k?lla</h2>
                                <input id#"search_bar" class"searchField searchWidth " type#"text" name"q" value#"" style"float: left;"/>
                                <div class="clear">                             
                                    <p>
                                        <select id#"filterDropdown" class"dropDown" name ="1facet_infotype" >
                                            <option value=""></option>
                                            <option value="Nyhet">Nyheter</option>
                                            <option value="Dokument">Dokument</option>
                                            <option value="V?rdinformation">V?rdinformation</option>
                                        </select>
                                    </p>
                                    <input type#"submit" value"Hitta" class#"standardButton" id"submitButton"/>
                                </div>
                            </form>
    

Den fetstilade texten (facetNAme) ska fyllas i med r?tt facettyp. Till exempel om man ska facetera p? format s? ska facetName ?ndras till "facet5_format" och v?rden i dropboxen ska fylla med de olika format som finns enligt nedan:

'<option value="PDF">PDF dokument</option>'

Det som ?r viktig ?r det som finns p? value (value="PDF"). Det ?r v?rdet man faceterar p? och det v?rdet m?ste vara r?tt. Det andra v?rdet (PDF dokument) ?r display namn och kan vara vad som helst.

Vilken typ av facetter som finns kan delas i tre kategorier:

  * Generella facetter (alltid tillg?ngliga)
     * 1facet_infotype
  * Interna facetter
     * 1facet_infotype
  * Scope specifika facetter f?r hitta r?tt i v?rden
     * facet6_verksamhet
     * facet7_kommun
  * Scope specifika facetter f?r v?rd i v?stra g?taland
     * 2facet_healthcarecat

Om man vill ha ytterligare ut?kad filtrering ska man st?mma av med s?kgruppen f?r att verifiera att de f?lten finns i Solr och kan faceteras p?.

### Query completion 

Querycompletion anv?nds f?r att ge anv?ndaren f?rslag p? s?kord medans den skriver s?kfr?gan. Det kr?ver flera komponenter f?r att fungera. Dessa m?ste vara tillg?ngliga. F?r det f?rsta m?ste en query completion modul vilket ?r en war fil ligga i en applikation server (till exempel tomcat). Den brukar heta fwqc.war. Andra komponenter som kr?vs och m?ste vara tillg?ngliga ?r f?ljande:

Java script filer:

  *jquery-ui-1.8.6.custom.min.js
  *jquery-1.4.1.min.js

men ocks? stylesheet:

  *jquery-ui-1.8.6.custom.min.css

Om komponenterna ovan (war filen och JavaScript filer) ?r tillg?ngliga, s? ska f?ljande kod l?ggas i sidans header tag (sidan som har s?kwidgeten i sig):


    
    <script type#"text/javascript" src"scripts/jquery-ui-1.8.6.custom.min.js"></script>  
    <script type#"text/javascript" src"scripts/jquery-1.4.1.min.js"></script>
    
    

Den sista script taggarna refererar till scriptfiler i querycompletion war filen. *fwqc* ?r namnet p? sj?lva war filen. Om war filen finns i en annan applikation server eller p? ngn annan URL s? ska hela urlen skrivas in. S?kmotorns querycompletion modul finns p? http://hitta.vgregion.se/fwqc 
Scriptet nedan ska d? l?ggas till antingen direkt p? sidan eller i n?gon javaScript fil:


    <script type="text/javascript">
                 $(document).ready(function(){
                     $("#search_bar").autocomplete({
                        source: function(request,response) {
                            $.getJSON("http://hitta.vgregion.se/fwqc/complete.do?format#opensearch&q"+encodeURIComponent(request.term)+"&callback=?",
                            function(data) {
                                response(data [ 1 ]  ( 1 ) );
                            });
                        }
                    });
    );
                 });
    	</script>
    

*search_bar* ?r namnet p? s?krutan (input taggen i html koden).

F?r att query completion endast ska ge f?rslag p? den aktuella sajten kr?vs att adressen kompletteras med ett filter. F?ljande ska d? l?ggas till adressen i anropet: '&filter=scope:VGRegionvardportalenhittavard', d?r v?rdet efter scope: ?r scopet f?r den aktuella sidan. Den kompletta adressen blir d? http://hitta.vgregion.se/fwqc/complete.do?format#opensearch&filterscope:VGRegionvardportalenhittavard&q#"+encodeURIComponent(request.term)+"&callback?

P? l?nken nedan kan man se vilka scope som finns tillg?ngliga. Om det ?r f?rsta g?ngen man bes?ker sidan s? ska man trycka p? l?nken tv? g?nger.
![](http://apelon.vgregion.se/dtstreebrowser/detail_configure.do?detail_action_type#get_detail&getDetailId98&namespaceId=32768)