(In swedish for now, will translate later on)

Jag har provat på fbsd10 (för att den var senaste releasen just då) och fått det att funka med
linux-TSM-klienten. Det “enda” riktigt trista är ju att man kör linux-emul i 32-bitsmode så det blir
32-bits klient med de begränsningar som det medför. I övrigt så är det lite meck att fixa allt, men
efter det så beter den sig som vilken 32-bits maskin som helst vad gäller TSM.

Det som var utan tvekan viktigast var att dsmc hittar filen /etc/mtab, i mitt fall har den fbsd-devicenamn
för root-filsystemet, men filen måste finnas och får inte vara 0 bytes stor. Om den saknas eller är tom så
kommer “dsmc incremental” att påstå “jag fick inte den minnesallokeringen av OSet som jag bad om” och avsluta, medans "dsmc restore" kraschar. Den filen kommer fram under /compat/linux/proc/mtab om man har
monterat linprocfs vilket är en specifik kernel-modul man får lägga in i sin /boot/loader.conf, där man antagligen har lagt in “linux” redan för compat-mode:t.
Min ser ut som följer:

linux_load=“YES”
linprocfs_load=“YES”

I FreeBSD-filsystemets /etc finns en softlänk som heter mtab och pekar in i linux-emul-trädet, och den skapas enklast med:
ln -sf /compat/linux/proc/mtab /etc/mtab
vilket man bara behöver göra en gång. Sen monterar man linprocfs i /etc/fstab med raden:

linprocfs /compat/linux/proc linprocfs rw 0 0

i enlighet med mansidan för linprocfs.

Sist så lät jag packa upp tsm inuti /compat/linux/opt … för att jag hade en halv tanke om att saker som körs under linuxemuleringen kanske tittar under det filträdet först efter språkfiler osv, men eftersom det sitter i fingrarna på mig att kolla i /opt/tivoli … så gjorde jag /opt/tivoli till en softlink in till /compat/linux/opt/tivoli

Jag kör f.n. TSM 6.2.5.4, med gscrypt32-8.0.14.43, allt som RPM:er från TSM och sen uppackade i linux-läget. Tror att jag ev. fick softlänka språkfiler för att språkdetekteringen blev knas, eller om det var nåt annat, men jag har två länkar i /compat/linux/opt/tivoli/tsm/client/ba/bin/dsmclientV3.cat och EN_US i samma folder softlänkade från ../../lang/ där filerna finns. Verkar som om dmsc letar i sitt eget dir om de inte finns där den tänkt sig, så eftersom filerna fanns på annan plats så bara gjorde jag länkar så den slutade klaga på språkfiler.

Det är nog allt jag behövde göra med FBSD för att köra TSM-32bits.
Har man miljoner filer osv så blir man tvungen att köra låg RESOURCEUTILIZATION och MEMORYEFFICIENTBACKUPS=yes så den backar en katalog i taget och inte bygger kompletta fillistor innan den börjar sända över ny data. Som 32-bitsprogram så är den ju begränsad till minsta av (2-eller-3G-ram ELLER minneslimits-för-enskild-process) även om fbsd:n i sig kör i 64bits mode. 
