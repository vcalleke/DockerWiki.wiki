## uitleg
MongoDB is een NoSQL-database die werkt met documenten in plaats van tabellen en rijen, zoals bij relationele databases.

Deze documenten worden opgeslagen in een JSON-achtig formaat (BSON – Binary JSON) en kunnen verschillende velden bevatten zonder dat er een vaste structuur nodig is.

Voorbeeld van een document:                                                                                       
{                                                                                                                                             
"_ID":"4"                                                                                           
"NAME":"KRC-Genk"                                                                         
"Punten_dit_jaar":"1"                                                                                         
}

Omdat MongoDB schema-loos is, kan je eenvoudig nieuwe velden toevoegen of bestaande velden weglaten zonder de hele database aan te breken.

### veschil met relationele databases
* Werkt met Documenten in plaats van tabellen.
* Geen schema
* Makelijk uit te breiden.                                                                                   
## praktische toepassingen
1. Veranderlijke data bv profielen.
2. Live applicaties bv chats.
3. online winkels bv artikkelen
4. Content bv Blogs.