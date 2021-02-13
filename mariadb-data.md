I made a very conventional relational structure for a bussines. 
I have a farm of shops what i handle like a diferent enterprises (Empresa)
Every shop has a own mariadb localserver and make their own list of relations 
My relationships (command (comanda), stockcontrol(inventari), invoices(factura), delivery note (albarà) are mixed in a two tables.
named with $YEAR_Empresa_$ID_empresa_index_relacio and $YEAR_Empresa_$ID_empresa_line
*_index_relacio contain head data (client, client id, uuid (a random identifier for each relation) id, id_tipus_relacio (kind of relationship) relacio_oberta (if you can attach more line in it or not) editable (if you are counted this relationship some where and you can not edit anymore)... 
*_line contain each line into relation ID, ID_tipus_relacio, line, product code, Name of product, lotnumber, units, price, TAX (IVA), equivalency charge, if this line is active or are been deleted
php generate a array with a total amount and total taxes.
scale uses too a others tables like pagaments (kind of payment) tipus_relacio (kind of relationship) $ID_Empresa_Venedor (names of sellers in every shop)

We have a few shops, so we have a central server who take all relationships from all shops, this schema help me to do not mix all relationships form one shop with others. few times every day shops connect to central server for inform about their new relationships and take central information
In central server i have others scrips than scale for fill database about Empresa (shops, other enterprises on our family) people (named client, is intended for supplier too) and products. IVA equivalency_charge (for spanish taxes) and some others. You see all in mariadb sample. 
client are shared with same company shops across syncmaria script, or can be local data for other companies in our family) 
Scale use client (costumer), client_phone,  productnamesurlencoded, tarifes, tarifa, scalelist for properly work.
tarifes contain a product ID, user (who change that price), id_dealer (what supplier have this time), family (kind of product, nuts, species...) cost price, retail price, bool_buck (if we sell in a units or in bulk)  and 4 tarifes plus for wholesale price (b2b), historic (for price changes) ultim (if that price are last one, active one) and TAX type and a datatime for know when this price has been attached
tafifa contain a name's for each kind of tarifs. 
productnamesurlencoded contain a id, a name with urlencode, lang for that name, and few extra data ingredients, and stuff for webshop.
scalelist is a mariadb view for getmanagement  all data in same place for help programming into scale. 
It's a todo list to make a last_tarifes with a table without historic prices for fast replication data across shops. For now with 3000 lines and about 1000 products is far away to be a needed.
syncmaria is a script for recive all needed centralized data from central server and report about relationships in each shop 
syncmaria is more or less like that:
<pre>
#!/bin/bash
empresa=xx #shop code
any=2021 #yes, i dont find year with a bash date
$myuser=user #local admin user in shop
$mypassword=R4nd0M #passord of localadmin
$mycentraluser=user 
$mycentralpassword=otherR4nd0mized 
$database=management

central=x.x.x.x #ip of central server in our VPN
ssh $central mysqldump -u$myscentraluser -p$mycentralpassword $database Empresa $empresa\_Venedor botigues dealers families  Clients Clients_phone tarifes productnames productnamesurlencoded >/tmp/tarifes
mysql -u$myuser -p-p$mypassword -D$database < /tmp/tarifes
mysqldump -u$myuser -p$mypassword $database $any\_Empresa_$empresa\_index_relacio $any\_Empresa_$empresa\_line >/tmp/$any\.$empresa
scp /tmp/$any\.$empresa $central:/tmp
ssh $central mysql -u$mycentraluser -p-p$mycentralpassword -D$database \< /tmp/$any\.$empresa
</pre>