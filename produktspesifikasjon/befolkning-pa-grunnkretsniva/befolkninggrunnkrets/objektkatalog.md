### Datamodell

**Kilde:** [SOSI UML XMI-fil](https://sosi.geonorge.no/svn/SOSI/SOSI%20Del%203/Statens%20kartverk/BefolkningP%C3%A5Grunnkretser_20190601.xml)

<a href="befolkninggrunnkrets_feature_catalogue.png" title="Klikk for stor visning"><img src="befolkninggrunnkrets_feature_catalogue.png" alt="Datamodell BefolkningGrunnkrets" style="max-width: 100%; height: auto;" /></a>

#### BefolkningPåGrunnkretsGenEgenskaper (abstrakt)

abstrakt objekt som bærer en rekke egenskaper som er fagområde-uavhengige og kan benyttes for alle objekttyper<br /><br />Merknad:<br />Spesielt i produktspesifikasjonsarbeid vil en velge egenskaper og av grensningslinjer fra denne klassen.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database<br /><br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

#### BefolkningPåGrunnkrets

Objekttypen viser befolkningsstatistikk fordelt på grunnkretser

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>total<wbr />Befolkning</td>
      <td>Antall personer totalt innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>antall<wbr />Menn</td>
      <td>Antall menn innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>antall<wbr />Kvinner</td>
      <td>Antall kvinner innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>folketilvekst</td>
      <td>Befolkningsendring i forhold til befolkning pr. 1. januar for fem år siden.<br />For kretser med uoppgitt folketilvekst --&gt; kretsen var ubebodd for fem år siden.<br />For kretser med -100% folketilvekst --&gt; kretsen var bebodd for fem år siden, men er ubebodd i det aktuelle året.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>folketilvekst<wbr />Menn</td>
      <td>Befolkningsendring for menn i forhold til befolkning pr. 1. januar for fem år siden.<br />For kretser med uoppgitt folketilvekst --&gt; kretsen var ubebodd for fem år siden.<br />For kretser med -100% folketilvekst --&gt; kretsen var bebodd for fem år siden, men er ubebodd i det aktuelle året.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>folketilvekst<wbr />Kvinner</td>
      <td>Befolkningsendring for kvinner i forhold til befolkning pr. 1. januar for fem år siden.<br />For kretser med uoppgitt folketilvekst --&gt; kretsen var ubebodd for fem år siden.<br />For kretser med -100% folketilvekst --&gt; kretsen var bebodd for fem år siden, men er ubebodd i det aktuelle året.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning0<wbr />Til04<wbr />År</td>
      <td>Antall personer i alderen null til og med 4 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning05<wbr />Til09<wbr />År</td>
      <td>Antall personer i alderen 5 til og med 9 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning10<wbr />Til14<wbr />År</td>
      <td>Antall personer i alderen 10 til og med 14 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning15<wbr />Til19<wbr />År</td>
      <td>Antall personer i alderen 15 til og med 19 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning20<wbr />Til24<wbr />År</td>
      <td>Antall personer i alderen 20 til og med 24 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning25<wbr />Til29<wbr />År</td>
      <td>Antall personer i alderen 25 til og med 29 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning30<wbr />Til34<wbr />År</td>
      <td>Antall personer i alderen 30 til og med 34 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning35<wbr />Til39<wbr />År</td>
      <td>Antall personer i alderen 35 til og med 39 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning40<wbr />Til44<wbr />År</td>
      <td>Antall personer i alderen 40 til og med 44 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning45<wbr />Til49<wbr />År</td>
      <td>Antall personer i alderen 45 til og med 49 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning50<wbr />Til54<wbr />År</td>
      <td>Antall personer i alderen 50 til og med 54 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning55<wbr />Til59<wbr />År</td>
      <td>Antall personer i alderen 55 til og med 59 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning60<wbr />Til64<wbr />År</td>
      <td>Antall personer i alderen 60 til og med 64 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning65<wbr />Til69<wbr />År</td>
      <td>Antall personer i alderen 65 til og med 69 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning70<wbr />Til74<wbr />År</td>
      <td>Antall personer i alderen 70 til og med 74 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning75<wbr />Til79<wbr />År</td>
      <td>Antall personer i alderen 75 til og med 79 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning80<wbr />Til84<wbr />År</td>
      <td>Antall personer i alderen 80 til og med 84 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning85<wbr />Til89<wbr />År</td>
      <td>Antall personer i alderen 85 til og med 89 år innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>befolkning90<wbr />År<wbr />Og<wbr />Over</td>
      <td>Antall personer i alderen 90 år og over innen et område.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Grunnkrets</th>
    </tr>
    <tr>
      <td>område</td>
      <td>objektets utstrekning</td>
      <td>Flate</td>
      <td>1</td>
    </tr>
    <tr>
      <td>statistikk<wbr />År</td>
      <td>angivelse av årstallsversjon for statistikken</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>grunnkrets<wbr />Id</td>
      <td>angivelse av grunnkretsnummer og navn</td>
      <td>Grunnkrets<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- grunnkretsnummer</td>
      <td>består av 8 siffer, hvor de fire første er kommunenummer, de to neste er delområdenummer og de to siste angir grunnkrets<br /><br />Merknad:<br />Det skal benyttes ledende nuller.<br /><br />Grunnkretskatalogen utgis og ajourføres av SSB, og er den offisielle listen over grunnkretser.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- grunnkretsnavn</td>
      <td>offisielt navn fra grunnkretskatalogen til SSB</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenummer</td>
      <td>nummeret til kommunen grunnkretsen ligger i</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>kommunenavn</td>
      <td>navn på kommunen hvor grunnkretsen befinner seg</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra BefolkningPåGrunnkretsGenEgenskaper</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database<br /><br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Grunnkrets

**Assosiasjoner**
BefolkningPåGrunnkretsGrense – rolle: befolkningPåGrunnkretsGrense – kardinalitet: 0..*

#### BefolkningPåGrunnkretsGrense

avgrensing av et kulturminne<br /><br /><br />-- Definition --<br />delimitation of a cultural heritage site

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>grense</td>
      <td>forløp som følger overgang mellom ulike fenomener<br /><br />-- Definition --<br />course follwing the transition between different real world phenomena</td>
      <td>Kurve</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

#### Grunnkrets (abstrakt)

Grunnkrets er den minste geografiske enhet det blir beregnet statistikk på<br />Landet er delt inn i ca. 14 000 grunnkretser som igjen er gruppert sammen til ca. 1 550 delområder.Formålet med å dele kommunen inn i grunnkretser er å lage små, stabile og geografisk enheter som kan gi et fleksibelt grunnlag for arbeide med og presentere regionalstatistikk. Hensikten med dette er igjen å gi et mer effektivt statistisk grunnlag for kommunal og regional analyse, forvaltning og planlegging.<br /><br />Merknad:<br />En kommune er delt inn i flere grunnkretser.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>område</td>
      <td>objektets utstrekning</td>
      <td>Flate</td>
      <td>1</td>
    </tr>
    <tr>
      <td>statistikk<wbr />År</td>
      <td>angivelse av årstallsversjon for statistikken</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>grunnkrets<wbr />Id</td>
      <td>angivelse av grunnkretsnummer og navn</td>
      <td>Grunnkrets<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- grunnkretsnummer</td>
      <td>består av 8 siffer, hvor de fire første er kommunenummer, de to neste er delområdenummer og de to siste angir grunnkrets<br /><br />Merknad:<br />Det skal benyttes ledende nuller.<br /><br />Grunnkretskatalogen utgis og ajourføres av SSB, og er den offisielle listen over grunnkretser.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- grunnkretsnavn</td>
      <td>offisielt navn fra grunnkretskatalogen til SSB</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenummer</td>
      <td>nummeret til kommunen grunnkretsen ligger i</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>kommunenavn</td>
      <td>navn på kommunen hvor grunnkretsen befinner seg</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra BefolkningPåGrunnkretsGenEgenskaper</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator, tildelt av dataleverendør/dataforvalter. Den lokale identifikatoren er unik innenfor navnerommet, ingen andre objekter har samme identifikator.<br /><br />NOTE: Det er data leverendørens ansvar å sørge for at denne lokale identifikatoren er unik innenfor navnerommet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til objektet, starter med to bokstavs kode jfr ISO 3166. Benytter understreking  ("_") dersom data produsenten ikke er assosiert med bare et land.<br /><br />NOTE 1 : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og vil registreres i "INSPIRE external  Object Identifier Namespaces Register"<br /><br />Eksempel: NO for Norge.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans), maksimum lengde på 25 karakterers. Dersom spesifikasjonen av et geografisk objekt med en identifikasjon inkludererer livsløpssyklusinformasjon, benyttes denne versjonId for å skille mellom ulike versjoner av samme objekt. versjonId er en unik  identifikasjon av versjonen.<br /><br />NOTE Maksimum lengde er valgt for å tillate tidsregistrering i henhold til  ISO 8601, slik som  "2007-02-12T12:12:12+05:30" som versjonId.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database<br /><br />Merknad:<br />Skiller seg fra Kopidato ved at en ikke skiller på om det er uttak fra en originaldatabase eller en kopidatabase.</td>
      <td>Date<wbr />Time</td>
      <td>1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>dato for siste endring på objektetdataene<br /><br />Merknad:<br />Oppdateringsdato kan være forskjellig fra Datafangsdato ved at data som er registrert kan bufres en kortere eller lengre periode før disse legges inn i datasystemet (databasen).<br /><br />-Definition-<br />Date and time at which this version of the spatial object was inserted or changed in the spatial data set.</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde<br /><br />Merknad:<br />Kan også beskrive navn på person og årsak til oppdatering</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
BefolkningPåGrunnkretsGenEgenskaper

### Kodelister

#### <a id="kodeliste-kommunenummer"></a>«CodeList» Kommunenummer

**Definisjon:** nummerering av kommuner i henhold til Statistisk sentralbyrå sin offisielle liste samt et utvalg av utgåtte numre

Merknad: Det presiseres at kommune alltid skal ha 4 sifre, dvs. eventuelt med ledende null. Kommune benyttes for kopling mot en rekke andre registre som også benytter 4 sifre.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/inndelinger/inndelingsbase/kommunenummer">https://register.geonorge.no/sosi-kodelister/inndelinger/inndelingsbase/kommunenummer</a></td>
    </tr>
  </tbody>
</table>
