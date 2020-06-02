# This mod contains 4 matchoffer modes for user.

**Note1: Take industrial as an example，if building want to sell something, they will send outgoing offer. If buy something,**
 **will send incoming offer.<br>**
**Note2: Take police server as an example，police car & station will send incoming offer, building with crime will send outgoing offer<br>**
**Note3: resource snow Park&RoadMaintenance use mode3.<br>**
**Note4: police dead fire taxi garbage suggest to use mode4.<br>**
**Note5: garbagemove crimemove deadmove snowmove use mode2.<br>**
**Note6: other transfer will use vanilla mode.<br>**

## 1. Incoming only mode
Incoming offer will search all outgoing offer, get the nearest offer to match.

## 2. outgoing only mode
outgoing offer will search all incoming offer, get the nearest offer to match.

## 3. balanced mode.
First **(one)** Incoming offer will search all **all lower priority** outgoing offer, get the nearest offer to match. Then **(one)** outgoing offer will search all **all lower priority** incoming offer, get the nearest offer to match. Then one bye one.

## 4. Incoming first mode
First **(one)** Incoming offer will search all outgoing offer, get the nearest offer to match. Then **(one)** outgoing offer will search **all lower priority** incoming offer, get the nearest offer to match. Then one bye one.

## Note: Higher priority offer will be satisfy first.

<br>
<br>

# FIX UNROUTED TRANSFER MATCH function

1. In previous description, we know that incoming and outgoing offer may always find the nearest to match.<br>
2. But in some cases, the nearest incoming and outgoing building can not rearch each other(EG: one of the building`s road network is broken). <br>
3. In this case, both building will always match, and can not start transfer.<br>
4. In this case, you can enable FIX UNROUTED TRANSFER MATCH function. if detect this case, in next match, the two building will not match. <br>
5. There is a UNROUTED TRANSFER MATCH list to store those UNROUTED case.<br>

## Note: This Broken network is still very dangerous, if you have lots of buildings which can not reach another lots of buildings. UNROUTED TRANSFER MATCH list will be full and you will still see some buildings always get no transfer.


# Advanced warehouse

1. Warehouse first, offer will first consider warehouse as highest priority.<br>
2. Force Warehouse as a relay bettween I&C building and outside. I&C building can not transfer from/to outside, only warehouse can transfer from/to outside<br>
3. Fix Warehouse Spawn and Unspawn position.<br>
4. Reserve some warehouse cargo for inner-city transfer. warehouse will reserve some cargo trucks for local transfer.<br>