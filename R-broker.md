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

This section briefly describes the behaviors that a broker must implement. For each behavior, there is incoming data, possibly some behavior, and possibly a response. Much of the detail is in the [specification](http://papers.ssrn.com/sol3/papers.cfm?abstract_id=2714236), and the message types are all defined in the [common module](https://github.com/powertac/common) in packages org.powertac.common and org.powertac.common.msg. The xml messages shown here are extracted from the trace log of the sample broker running a solo game in development mode.

### Start of Game
Broker login will presumably be handled by the existing Java code, so there is no need for the R code to see those messages. At SOG (start-of-game), the broker receives several messages that describe the game environment. The first is the `Competition` instance, containing some details of clock setup, the identities of competing brokers, and a list of customer instances and their properties:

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

Next, for each customer, is a record of their energy consumption/production during the 2-week bootstrap period, one value for each timeslot in the bootstrap period (nominally 360 timeslots). Here is part of the data for CentervilleHomes; note that the sign indicates the direction of power flow -- negative is toward the customer, positive is toward the broker:

```
<customer-bootstrap-data id="938315" customerName="CentervilleHomes" powerType="CONSUMPTION">
  <netUsage>-12391.35,-10114.47,-10140.86,-11078.46,-11878.63,-14476.89,-13162.94,-14258.63,-14123.5,-14169.36,-13705.84,-14090.340000000002,...</netUsage>
</customer-bootstrap-data>
```

Next is a record of energy trading and prices in the wholesale market during the bootstrap period, one entry per timeslot; again, the signs indicate the direction of energy and money flow from a broker's viewpoint, and prices are per-MWh:

```
<market-bootstrap-data id="938607">
  <mwh>40.95884800000005,40.328089861100096,43.10454465350664,51.85378530783136,54.49313841123366,60.92061090600654,44.605544455502276,59.36643951972485,...</mwh>
  <marketPrice>-124.12755392710862,-17.709759037038168,-34.78745750315098,-218.34365565481434,-81.44333206309733,-205.4500215178752,-20.06859471666362,-33.03741812546915</marketPrice>
</market-bootstrap-data>
```

Note that prices are quite volatile in the first few timeslots; they tend to settle down a bit later in the bootstrap period.

Next is weather reports for each timeslot during the bootstrap period:

```
<weather-report id="626" currentTimeslot="24" temperature="11.3" windSpeed="3.0" windDirection="250.0" cloudCover="0.5"/>
2127 INFO  core.BrokerMessageReceiver: onMessage(String) - received message:
<weather-report id="627" currentTimeslot="25" temperature="11.7" windSpeed="3.0" windDirection="250.0" cloudCover="0.125"/>
2127 INFO  core.BrokerMessageReceiver: onMessage(String) - received message:
<weather-report id="628" currentTimeslot="26" temperature="10.8" windSpeed="2.0" windDirection="240.0" cloudCover="1.0"/>
2128 INFO  core.BrokerMessageReceiver: onMessage(String) - received message:
<weather-report id="629" currentTimeslot="27" temperature="11.5" windSpeed="2.0" windDirection="230.0" cloudCover="1.0"/>
```

Note that the first timeslot in this set is 24, because data from the first 24h of the bootstrap period is discarded.

The bootstrap data ends with the final timeslot-update message of the bootstrap period:

```
<timeslot-update id="4650" firstEnabled="361" lastEnabled="384">
  <postedTime>
    <iMillis>1256428800000</iMillis>
  </postedTime>
</timeslot-update>
```

Then the game starts:

```
<sim-start>
  <start>
    <iMillis>1458236044364</iMillis>
  </start>
</sim-start>
```

A few seconds later, the first timeslot of the sim starts with a weather report and a 24h forecast:

```
<timeslot-update id="4651" firstEnabled="361" lastEnabled="384">
  <postedTime>
    <iMillis>1256428800000</iMillis>
  </postedTime>
</timeslot-update>
<weather-report id="2" currentTimeslot="360" temperature="13.2" windSpeed="7.0" windDirection="240.0" cloudCover="0.125"/>
<weather-forecast id="602" currentTimeslot="360">
  <prediction id="26" forecastTime="1" temperature="13.3" windSpeed="6.07" windDirection="236.0" cloudCover="0.0"/>
  <prediction id="27" forecastTime="2" temperature="14.4" windSpeed="6.07" windDirection="231.0" cloudCover="0.0"/>
  <prediction id="28" forecastTime="3" temperature="13.2" windSpeed="5.98" windDirection="218.0" cloudCover="0.467"/>
  ...
</weather-forecast>
```

In the first timeslot, the broker receives the tariffs published by the default broker:

```
<tariff-spec id="1878" minDuration="0" powerType="CONSUMPTION" signupPayment="0.0" earlyWithdrawPayment="0.0" periodicPayment="0.0">
  <broker>default broker</broker>
  <rates>
    <rate id="1879" tariffId="1878" weeklyBegin="-1" weeklyEnd="-1" dailyBegin="-1" dailyEnd="-1" tierThreshold="0.0" fixed="true" minValue="-0.5" maxValue="0.0" noticeInterval="0" expectedMean="0.0" maxCurtailment="0.0">
      <rateHistory/>
    </rate>
  </rates>
</tariff-spec>
<tariff-spec id="1881" minDuration="0" powerType="PRODUCTION" signupPayment="0.0" earlyWithdrawPayment="0.0" periodicPayment="0.0">
  <broker>default broker</broker>
  <rates>
    <rate id="1882" tariffId="1881" weeklyBegin="-1" weeklyEnd="-1" dailyBegin="-1" dailyEnd="-1" tierThreshold="0.0" fixed="true" minValue="0.01" maxValue="0.0" noticeInterval="0" expectedMean="0.0" maxCurtailment="0.0">
      <rateHistory/>
    </rate>
  </rates>
</tariff-spec>
<tariff-spec id="1884" minDuration="0" powerType="STORAGE" signupPayment="0.0" earlyWithdrawPayment="0.0" periodicPayment="0.0">
  <broker>default broker</broker>
  <rates>
    <rate id="1885" tariffId="1884" weeklyBegin="-1" weeklyEnd="-1" dailyBegin="-1" dailyEnd="-1" tierThreshold="0.0" fixed="true" minValue="-0.5" maxValue="0.0" noticeInterval="0" expectedMean="0.0" maxCurtailment="0.0">
      <rateHistory/>
    </rate>
    <regulation-rate id="1887" tariffId="1884" response="MINUTES" upRegulationPayment="0.01" downRegulationPayment="-0.5"/>
  </rates>
</tariff-spec>

```

Note that the STORAGE tariff includes a regulation-rate in addition to the standard 0.50/kWh consumption rate. Note also that signs in tariff specifications are given from the customer's viewpoint, so the customer pays 0.50 for down-regulation, and is paid 0.01 for up-regulation.

Next we see the end-of-timeslot messages including distribution and bank transactions, followed by current cash position and the overall distribution report:

```
<distribution-tx id="5610" postedTimeslot="360" kWh="0.0" nSmall="0" nLarge="0" charge="0.0">
  <broker>Sample</broker>
</distribution-tx>
<bank-tx id="5613" postedTimeslot="360" amount="0.0">
  <broker>Sample</broker>
</bank-tx>
<cash id="5614" postedTimeslot="360" balance="0.0">
  <broker>Sample</broker>
</cash>
<ts-done timeslotIndex="360"/>
```

That's the end of timeslot 360. Subsequent timeslots typically have much more information, after the broker has published some tariffs, done some trading in the wholesale market, and possibly issued balancing-orders for its contracted storage and/or interruptible-consumption capacity.
