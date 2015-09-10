
Hur pubsubhubbub kan anv?ndas f?r s?k

#Pubsubhubbub och RSS-fl?den

Pubsubhubbub kan inte hj?lpa oss med att avlasta RSS:er fr?n s?kmotorn.

I Pubsubhubbub arbetar man med fl?den, d?r ett fl?de har en unik url och inneh?ller ett antal items. N?r ett nytt item producerats i fl?det signaleras detta till pubsubhubbub som trycker ut uppdateringen till alla servrar som lyssnar p? detta fl?de.

EFtersom det ?r content servern som meddelar pubsubhubbbub beh?ver den veta n?r ett item tillh?r ett visst fl?de. Detta ?r l?tt f?r statiska fl?den (ex.vis en blogg) men f?r en s?kfl?de ?r det sv?rare. Eftersom varje nytt dokument som indexeras potentiellt kan st?mma in i ett RSS-fl?de som en anv?ndare satt upp m?ste s?kmotorn kontrollera om det nya dokumentet h?r till ett uppsatt fl?de. Eftersom RSS-fl?den kan s?ttas upp hur som helst av anv?ndarna kommer det finnas ett stort antal unika RSS-fl?den. Det inneb?r att f?r varje dokument som kommer in m?ste s?kmotorn g?ra en s?kning f?r varje uppsatt RSS-fl?de f?r att se om dokumentet passar in och is?fall signalera till pubsubhubbub. Detta blir v?ldigt prestandakr?vande.

Man skulle kunna schemal?gga signaleringen men faktum kvarst?r att s?kmotorn m?ste g?ra en s?kning f?r alla RSS-fl?den och alla dokument och det blir v?ldigt kostsamt.

F?r att avlasta s?kmotorn fr?n RSS-fl?den ?r det b?ttre att implementera en vanlig cache som h?ller RSS-fl?dena.

#Pubsubhubbub och indexering
Se  [ https://github.com/Vastra-Gotalandsregionen/oppna-program-pubsub-service/wiki/PubsubhubbubAnvandning ]  ( https://github.com/Vastra-Gotalandsregionen/oppna-program-pubsub-service/wiki/PubsubhubbubAnvandning ) 