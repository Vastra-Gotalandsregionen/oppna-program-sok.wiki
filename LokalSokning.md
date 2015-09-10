


Det ?r m?jligt att avgr?nsa sin s?kning till endast den avdelning man befinner sig p?. Avgr?nsningen kallas f?r scope.

#API

API:t f?r denna avgr?nsning ?r genom filter-parametern.

    ![](http://<url_to_search_server>/?q#<query>&filterscope:<searchscope>&scoped=true)
    
##Adresser

     ![](http://vgas0313.vgregion.se/?q#<query>&scopedtrue&filter=scope:<)
     ![](http://beta-hitta.vgregion.se/?q#<query>&scopedtrue&filter=scope:<)
    
Exempel p? url f?r fr?gan "diabetes" fr?n webbplatsen "Nu-sjukv?rden" blir: http://beta-hitta.vgregion.se/?q#diabetes&scopedtrue&filter=scope:VGRegionnu

##Avgr?nsning p? huvudniv?
Vissa siter ?r uppdelade i scope p? olika niv?er. Det g?ller exempelvis Sahlgrenska som har huvudniv?n Sahlgrenska och d?refter underniv?er som Sahlgrenska Omr?de 1, Sahlgrenska Omr?de 2, osv. F?r att f? med alla underniv?er vid en scope-avgr?nsning l?gger man till en asterix till filter-parametern.

Exempel f?r Sahlgrenska: http://beta-hitta.vgregion.se/?q#diabetes&scopedtrue&filter=scope:VGIntrasu*

Ovanst?ende s?kning ger tr?ffar i alla sidor med scope som inleds med VGIntrasu