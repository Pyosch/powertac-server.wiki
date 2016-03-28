[_up_](Architecture)

There is considerable interest in a Power TAC broker that can be programmed in the R language. R is an interpreted language implemented in C++ and Fortran. It can be integrated with Java through a "native interface," but Java classes are quite different in structure than the data types available in R. This page intends to outline some basic goals and principles, and explore possible approaches.

## Architectural goals

* The R programmer should see incoming data as vectors, lists, and data frames, and not have to pick apart java structures element-by-element.
* The R programmer should be able to develop a working broker using a standard interactive IDE. This means that during development, the messages for a timeslot should arrive, and the server should pause while the developer inspects the data, analyzes it, and implements/modifies the R code. The developer should then be able to formulate and send responses back to the server and allow the next timeslot to proceed.
* A sample R broker should handle all the message types, and should perform at least as well as the existing sample Java broker.

## Possible approaches

### rJava/JRI

This is a low-level R-to-Java interface, and a callback interface from Java to R. The rJava package is used to implement an interactive graphing system for R using the Java awt GUI library. R code can call arbitrary methods as long as the correct arg types can be constructed, but the set of types usable in the interface seems quite limited. So if you have a few hundred TariffTransaction instances to analyze, you would have to read off individual fields from the Java objects and construct R lists or some other structure before you could use the information. It seems that R code would have to be written to translate each Java message type into something R can work with. This will be a major effort.

### XML stream

All the incoming and outgoing data from a Power TAC broker is serialized as XML messages by the XStream package. The translation between XML and Java objects is the responsibility of XStream, as directed by annotations in the code. But there appears to be a very decent XML library for R, called "XML". If the raw XML messages are handed directly to the R process, they could be sorted by type and directly turned into a data frame for each message type. In turn, the R process can compose frames that can be turned into XML and passed back to the Java back end. One challenge might be formatting the outgoing messages correctly.

If we are to use this approach, we need a way to pass individual XML messages to the R process. This might be done using rJava, but that might require some very large character arrays. Two other approaches that might be tried:

* Run R and Java in separate processes, connected by a pair of fifos (named pipes).
* Use the Redis key-value database (through the rredis library) as an interchange buffer.

Ultimately, it may be important to keep R and Java in the same process because otherwise the features of broker-core are lost to the broker, such as the time service.

## Broker behaviors

This section briefly describes the behaviors that a broker must implement. For each behavior, there is incoming data, possibly some behavior, and possibly a response. Much of the detail is in the [specification](http://papers.ssrn.com/sol3/papers.cfm?abstract_id=2714236), and the message types are all defined in the [common module](https://github.com/powertac/common) in packages org.powertac.common and org.powertac.common.msg.

### Start of Game
Broker login will presumably be handled by the existing Java code, so there is no need for the R code to see those messages. At SOG (start-of-game), the broker receives several messages that describe the game environment. The first is the `Competition` instance:

```
<competition id="0" name="t2b" pomId="1.3.1-SNAPSHOT" timeslotLength="60" bootstrapTimeslotCount="336" bootstrapDiscardedTimeslots="24" timeslotsOpen="24" deactivateTimeslotsAhead="1" minimumOrderQuantity="0.01" timezoneOffset="-6" latitude="45" simulationRate="720" simulationModulo="3600000">
  <description></description>
  <simulationBaseTime>
    <iMillis>1255132800000</iMillis>
  </simulationBaseTime>
  <broker>default broker</broker>
  <broker>Sample</broker>
  <customer id="3840" name="b12" population="1" powerType="BATTERY_STORAGE" customerClass="SMALL" controllableKW="-40.0
" upRegulationKW="-40.0" downRegulationKW="40.0" storageCapacity="90.0" multiContracting="false" canNegotiate="false"/>
  <customer id="4096" name="HighIncome-2_10" population="1" powerType="ELECTRIC_VEHICLE" customerClass="SMALL" controllableKW="-6.6" upRegulationKW="-6.6" downRegulationKW="6.6" storageCapacity="24.0" multiContracting="false" canNegotiate="false"/>
  <customer id="4099" name="HighIncome-2_11" population="1" powerType="ELECTRIC_VEHICLE" customerClass="SMALL" controllableKW="-6.6" upRegulationKW="-6.6" downRegulationKW="6.6" storageCapacity="24.0" multiContracting="false" canNegotiate="false"/>
  <customer id="3332" name="DowntownOffices" population="30" powerType="CONSUMPTION" customerClass="SMALL" controllableKW="0.0" upRegulationKW="0.0" downRegulationKW="0.0" storageCapacity="0.0" multiContracting="true" canNegotiate="false"/>
  ...
</competition>
```

Next is a set of name-value pairs that describe details of the simulation configuration:

```
<properties>
  <property name="distributionutility.distributionUtilityService.useMeterFee" value="true"/>
  <property name="balancemkt.balancingMarketService.rmPremium" value="2.0"/>
  <property name="distributionutility.distributionUtilityService.mSmall" value="-0.015"/>
  <property name="distributionutility.distributionUtilityService.stdCoefficient" value="1.2"/>
  <property name="auctioneer.auctionService.sellerSurplusRatio" value="0.5"/>
  <property name="balancemkt.balancingMarketService.settlementProcess" value="static"/>
  <property name="distributionutility.distributionUtilityService.balancingCost" value="-0.00437436129385552"/>
  <property name="tariffmarket.tariffMarketService.publicationFee" value="-4347.774248121315"/>
  <property name="distributionutility.distributionUtilityService.defaultSpotPrice" value="-50.0"/>
  <property name="tariffmarket.tariffMarketService.revocationFee" value="-154.62122614659103"/>
  <property name="distributionutility.distributionUtilityService.useCapacityFee" value="true"/>
  <property name="distributionutility.distributionUtilityService.assessmentInterval" value="168"/>
  <property name="balancemkt.balancingMarketService.balancingCost" value="-0.00437436129385552"/>
  <property name="distributionutility.distributionUtilityService.distributionFee" value="0.0"/>
  <property name="balancemkt.balancingMarketService.pMinusPrime" value="-1.0E-6"/>
  <property name="distributionutility.distributionUtilityService.feePerPoint" value="-180.0"/>
  <property name="balancemkt.balancingMarketService.defaultSpotPrice" value="-50.0"/>
  <property name="distributionutility.distributionUtilityService.pPlusPrime" value="1.0E-6"/>
  <property name="balancemkt.balancingMarketService.pPlusPrime" value="1.0E-6"/>
  <property name="accounting.accountingService.bankInterest" value="0.1025742002067474"/>
  <property name="auctioneer.auctionService.defaultMargin" value="0.2"/>
  <property name="distributionutility.distributionUtilityService.mLarge" value="-0.05"/>
  <property name="distributionutility.distributionUtilityService.pMinusPrime" value="-1.0E-6"/>
  <property name="distributionutility.distributionUtilityService.useTransportFee" value="false"/>
  <property name="auctioneer.auctionService.defaultClearingPrice" value="40.0"/>
</properties>
```

