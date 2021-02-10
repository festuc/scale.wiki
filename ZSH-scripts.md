# ZSH scripts on server and clients
My recomendation is mariadb server and PoS and everything are in the same localnetwork for avoid delays in weight. It weight every 0.15 seconds and wrote data in a mariadb memory table. 

For interact with a commercial scale i do it across a serial port.
I configure DS400 as a ANKER protocol what allow me to set a KG/€ price for product, read weight KG and cost of weighed product in €.
In central scale i have 3 files for save weight into mariadb database. I run it from a screen program for work in background at rc.local program.
mariadb database for this project is named Preus (prices in catalan) if you chosse other, remember to change there.

## MASTER scripts 
My rc.local in my test PoS Master is that
<pre>

ssh s2 "systemctl restart lightdm.service" # this restart s2 system s2 is a slave system
nohup screen -dmS bascula /bin/pesa1r & #this start a background script for weigth
nohup screen -dmS etiquetes /bin/etiquetes & this start a backgorund script for printing stikers

</pre>

In pesa1r (weight first) i have this code
<PRE>
#!/bin/bash
source /home/bin/claus.sh #conte $mysqluser mypass master (tpv que fa de master) idbascula 
screen -S pesa -X quit >> /dev/null
#screen -S insert -X quit >> /dev/null
q="INSERT INTO \`ultimpes\` (\`pes\`,\`preu\`,\`ID\`) VALUES (0,0,$idbascula);"
q2="INSERT INTO \`ultimpes\` (\`pes\`,\`preu\`,\`ID\`) VALUES (0,0,2);"
q3="INSERT INTO \`ultimpes\` (\`pes\`,\`preu\`,\`ID\`) VALUES (0,0,3);"
q4="INSERT INTO \`ultimpes\` (\`pes\`,\`preu\`,\`ID\`) VALUES (0,0,4);"
echo $q
mysql -u$mysqluser -p$mypass -h$master Preus -e "$q"
mysql -u$mysqluser -p$mypass -h$master Preus -e "$q2"
mysql -u$mysqluser -p$mypass -h$master Preus -e "$q3"
mysql -u$mysqluser -p$mypass -h$master Preus -e "$q4"
 while [ true ]
 do 
         /bin/pesa
done
</PRE>
so in /home/bin/claus.sh we have this lines:
<pre>
#!/bin/bash
export mysqluser=mysqluser
export mypass=mypassword
export master=mariadbserver
export idbascula=number for identify scale in a farm. 
</pre>
In /bin/pesa we have the real connection with scale
<pre>
#!/bin/zsh
source /home/bin/claus.sh #conte $mysqluser mypass master (tpv que fa de master) idbascula 
screen -S pesa -X quit >> /dev/null
screen -S pesa -dm zsh -c "grabserial -d /dev/ttyACM0 -e 1 -o /tmp/ultimpes -Q"
PREU=`mysql -u$mysqluser -p$mypass -h$master Preus -e "select LPAD(preu,5,0) as preu from ultimpes where ID=$idbascula\G" | grep preu| cut -d ':' -f2|xargs`
#echo PREU=$PREU
echo -en '\x02\x30\x31\0x1B'$PREU'\x03' >/dev/ttyACM0; sleep 0.15; echo -en '\x05' >/dev/ttyACM0
#echo -en '\x02\x30\x31\0x1B'$PREU'\x03'|hexdump 
sleep 0.1 
#cat /tmp/ultimpes
#echo "ultimpes "
#hexdump /tmp/ultimpes
if [ -s /tmp/ultimpes ]
then
                pes=$(rev /tmp/ultimpes |cut -d `echo -e '\x1b'` -f 3 |rev)
                preub=$(rev /tmp/ultimpes |cut -d `echo -e '\x1b'` -f 2 |rev)
                pes2=$(cat /tmp/ultimpes |cut -d `echo -e '3'` -f 2|cut -d `echo -e '\x1b'` -f 2)
                q="UPDATE ultimpes set pes='$pes' WHERE ID='$idbascula'"
                if [ $PREU = $preub ] #this comparation is for serial return is the correct, so if you know weight and cost price need to be equal
                then
                        mysql -u$mysqluser -p$mypass -h$master Preus -e "$q"
                fi
else 
        pes=0
        q="UPDATE ultimpes set pes='$pes' WHERE ID='$idbascula'"
        echo $q
        mysql -u$mysqluser -p$mypass -h$master Preus -e "$q"
fi
</pre>
## SLAVE scripts
My recomentation is 
 